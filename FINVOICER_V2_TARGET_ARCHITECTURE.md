# FinVoicer 2.0: Target Architecture

Draft 0.1, 25 December 2026. Everything here is a **recommendation [R]** unless marked **[A]** (assumption to confirm).

## 1. Shape

A modular monolith: one React + Vite app, one Express API, one MongoDB Atlas database, plus a scheduled job runner. No microservices, Redis or message broker.

```
server/src/
  app.js  config/            validated environment, fail fast
  middleware/                auth, validate, rate limit, errors, request id
  modules/
    auth business clients projects invoices
    payments billing notifications activity analytics
      each: routes -> controller -> service -> model, plus schema and tests
  integrations/              razorpay, email, pdf
  jobs/                      reminders, outbox, reconciliation
```

- Stay with JavaScript and add Zod schemas at every boundary. TypeScript is optional and should not be mixed into this migration.
- Use Express 5 (async errors reach the error handler). V1 was downgraded to 4 for `express-mongo-sanitize`; replace that package with strict schemas plus Mongoose `sanitizeFilter`.
- Services always take `userId` and include it in every query.
- Frontend: feature folders, one API client, one data-fetching approach (TanStack Query is worth its dependency for loading and error states).

## 2. Data rules

- Money is an integer in minor units (paise). One rounding rule, in one module, with tests.
- Invoices are `draft`, `issued` or `cancelled`. Payment state (`unpaid`, `partial`, `paid`) derives from `amountPaid`. **Overdue is computed**, not stored.
- On issue, copy seller and buyer details into the invoice. Later profile edits must not change old invoices.
- Issued invoices cannot be edited or deleted: cancel and reissue. Credit notes come later.
- Clients with invoices are archived, not deleted.

## 3. Models and indexes

| Collection | Key fields | Indexes |
|---|---|---|
| users | email, passwordHash, emailVerifiedAt, tokenVersion, proUntil | unique `email` |
| businessProfiles | userId, names, address, stateCode, GSTIN, PAN (optional), UPI ID, bank details, logo, series prefix | unique `userId` |
| clients | userId, name, email, phone, address, stateCode, GSTIN, archivedAt | `{userId, archivedAt, createdAt:-1}`, `{userId, email}` |
| projects | userId, clientId, name, status | `{userId, clientId, status}` |
| invoices | userId, clientId, projectId, financialYear, number, legacyNumber, status, snapshots, items, totals, amountPaid, currency, issueDate, dueDate, linkVersion | unique partial `{userId, financialYear, number}`; `{userId, createdAt:-1}`; `{userId, status, dueDate}`; `{userId, clientId}` |
| counters | userId, key, value | unique `{userId, key}` |
| payments | userId, invoiceId, amount, method, source, razorpayPaymentId, refundedAmount | unique partial `razorpayPaymentId`; `{userId, paidAt:-1}`; `{invoiceId}` |
| refunds | paymentId, amount, razorpayRefundId, status | unique partial `razorpayRefundId` |
| paymentConnections | userId, razorpayAccountId, encrypted tokens, status | unique `userId`; `razorpayAccountId` |
| paymentLinks | invoiceId, razorpayLinkId, amount, status | unique `razorpayLinkId`; one active per invoice |
| subscriptions | userId, razorpaySubscriptionId, planId, status, currentEnd, cancelAtCycleEnd | unique `razorpaySubscriptionId`; `{userId}` |
| webhookEvents | source, eventId, status, receivedAt | unique `{source, eventId}` |
| activityLogs | userId, invoiceId, type, meta, at | `{userId, invoiceId, at:-1}` |
| notifications | userId, invoiceId, channel, idempotencyKey, status, attempts | unique `idempotencyKey`; `{status, nextAttemptAt}` |

Check existing data for duplicates before building any unique index.

## 4. Numbering, GST and currency

- Assign numbers **at issue, not at draft**, with an atomic counter inside the same transaction as the invoice. Format such as `FV/26-27/0001`, at most 16 characters, resetting on 1 April in IST.
- "GST-ready": with a GSTIN, produce a Tax Invoice with SAC codes, place of supply, and CGST+SGST or IGST. Without one, produce a plain Invoice with no GST lines.
- Store supplier state, client state and GSTIN from day one.
- Multi-currency: each invoice has one currency. Reports group by currency and never add them together. No conversion at launch.
- Have a chartered accountant review the invoice template and tax logic before customers rely on it.

## 5. Usage limits

Count **invoices issued per calendar month (IST)** in a counter incremented atomically during issue. Drafts are free and unlimited. Cancelling does not give the allowance back. One function, `getEntitlements(user)`, answers every plan question, and the server enforces it.

## 6. API

All under `/api/v2`.

```
/auth        register login logout me verify-email forgot reset
/business    GET PUT
/clients     CRUD (archive)
/projects    CRUD
/invoices    CRUD drafts; POST :id/issue | cancel | send | duplicate; GET :id/pdf | activity
/invoices/:id/payments      list, record manual
/payments    ledger
/payment-connection         start, callback, status, disconnect
/billing     subscribe, verify, cancel, history
/public/invoices/:token     view, pdf, pay
/webhooks/razorpay/billing | payments
/analytics/summary
```

Success: `{ data, meta }`. Failure: `{ error: { code, message, fields, requestId } }`. Cursor pagination with a maximum page size. Update endpoints accept allow-listed fields only, and invoice updates require the current `version` so two tabs can't overwrite each other.

## 7. PDF, email, jobs

- Generate PDFs on the server from the invoice snapshot, so download, email and public page match. jsPDF can be kept; embed a font that renders ₹.
- Email goes through one interface with a `notifications` record, so the provider can be swapped. Choose a provider on current price and deliverability, on your own domain with SPF, DKIM and DMARC.
- Reminders: a scheduled job claims due notifications atomically, so running it twice sends once.
- Dashboard: outstanding, overdue, collected this month, per currency, via aggregation queries.

## 8. Deployment

| Environment | Database | Razorpay |
|---|---|---|
| local | local replica set (transactions need one) | test |
| staging | separate Atlas database and user | test |
| production | dedicated, backed up | live |

- `app.yourdomain` and `api.yourdomain` on one domain.
- Vercel Pro, or move the static frontend to a host whose free tier allows commercial use (Render static sites are one to check).
- A paid, always-on API instance before any live webhook.
- [A] The free Atlas tier has no automated backups. Move to a backed-up tier before real customers and test a restore.
- Structured logs (pino), error tracking (Sentry or similar), an uptime check, and alerts for failed webhooks and jobs. CI runs lint, tests and build on every pull request.

## 9. Repository migration

1. Tag V1 as `v1-final`.
2. Push V1's history into the empty V2 repo, making V2 `main` a copy of V1. Work on short branches from it.
3. [R] Make V2 private first: it will contain security notes while V1 is still exposed.
4. Run `gitleaks` on the history. Rotate anything found.
5. Keep V1's deployments pointing at the V1 repo, and give V2 new projects, secrets and database.

## 10. Data migration

- Back up first. Rehearse on a copy. Make the script safe to run twice, and verify counts and totals.
- Keep old numbers as `legacyNumber`; never renumber issued invoices.
- **Do not convert currency silently.** V1 stored USD even if the user meant rupees. Ask each user.
- Map `Draft` to draft; `Sent` and `Overdue` to issued; `Paid` to issued with a payment marked "migrated".
- Convert money to paise, drop the old global number index, then create the new indexes.
- [A] There are no real Stripe subscribers. Confirm, then drop the Stripe fields after cutover.
- Cutover: short write freeze, migrate, verify, switch. Keep the V1 backup for rollback.
