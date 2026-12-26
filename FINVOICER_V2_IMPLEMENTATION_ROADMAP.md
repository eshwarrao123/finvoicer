# FinVoicer 2.0: Implementation Roadmap

Draft 0.1, 25 December 2026. All recommendations; sizes are relative (S, M, L), not dates.

## Order and dependencies

```
0 V1 hotfix
1 Foundation -> 2 Auth -> 3 Invoicing core -> 4 Get paid (manual) -> 5 Cutover + private beta
                                                     5 -> 6 Pro subscriptions
                                                     5 -> 7 Online payments (needs approval)
                                                  6, 7 -> 8 Reminders + analytics
Track P (business prerequisites) runs alongside from day one.
```

## Track P: prerequisites (long lead times)

Domain; individual or business identity; Razorpay account and KYC; policy and pricing pages; Partner application and written questions; chartered accountant on GST and your own tax position; email provider; user interviews on pricing.

**Done when:** live keys are issued, Razorpay has answered in writing, and the sending domain is authenticated.

## Phase 0: V1 hotfix (S)

Remove Stripe webhook and payment routes, add the webhook crash fix if any route stays, allow-list invoice updates, fix sanitiser order, restrict send endpoints.

**Accept when:** malformed requests leave the server running; an invoice update cannot change owner, totals, status or creation date; removed routes return 404.
**Test:** one request-level test per item.

## Phase 1: Foundation (M)

Import repository, environments, folder structure, config validation, error format, request IDs, logging, Express 5, dependency upgrades, test harness (Vitest, Supertest, in-memory replica set, Playwright), CI.

**Accept when:** existing register, login, client and invoice behaviour is covered by tests and passes; CI blocks a failing build; no Stripe code in V2.

## Phase 2: Authentication and security (M)

Cookie sessions, revocation, limits, email verification, password reset.

**Accept when:** logout and password change revoke sessions; cross-origin writes fail; login is throttled per account; two users behind one proxy have separate limits; existing users can still sign in with their passwords.

## Phase 3: Invoicing core (L)

Business settings, clients, minimal projects, drafts, edit, preview, issue, cancel, numbering, money in paise, GST fields, server PDF.

**Accept when:** 50 concurrent issues give 50 consecutive unique numbers; numbering restarts on 1 April IST; totals match worked examples for intra-state, inter-state and no-GST; issued invoices cannot be altered; no hardcoded business data; concurrent issues cannot pass the free limit.

## Phase 4: Get paid, manually (M)

Public invoice page, UPI ID, bank details and QR, record full or partial payments, ledger, receipts, email send, activity log, WhatsApp share link, loading, error and success states.

**Accept when:** a client can view and download without an account; revoked links 404; partial payments give the right balance; double-submitting a payment records it once.
**Test (Playwright):** register, set up business, add client, issue, open public link on mobile size, record payment, download receipt.

## Phase 5: Cutover and private beta (M)

Data migration, production hosting, backups, monitoring, V1 retirement.

**Accept when:** the migration has been rehearsed twice with matching counts and totals; a restore has been tested; rollback is written; an alert has been deliberately triggered. Then invite 5 to 10 freelancers.

## Phase 6: Pro subscriptions (L)

**Needs:** Track P live keys, Phase 5.

**Accept when:** test-mode runs cover success, abandoned checkout, renewal failure, grace, halted, recovery, cancel at cycle end and completion; duplicate and out-of-order events change nothing wrongly; a forged signature is rejected; closing the tab after paying still grants Pro. One real low-value live payment and refund.

## Phase 7: Online invoice payments (L)

**Needs:** Partner approval, Phase 5.

**Accept when:** two test merchants each receive only their own payments; partial and repeated payments reconcile; revoking access disables Pay gracefully; a missed webhook is repaired by reconciliation.

## Phase 8: Reminders and analytics (M)

**Accept when:** each reminder is sent once even if the job runs twice; paid or cancelled invoices get none; dashboard figures match the ledger per currency.

## Definition of done for every phase

Tests pass in CI, tenant-isolation tests extended, loading, empty and error states handled, deployed to staging, reviewed.

## Deferred

Teams and agencies, recurring invoices, expenses, credit notes, in-app refunds, international online payments, e-invoicing, SMS.

## How to bring work back for review

One phase at a time: the plan or pull request, test output, and anything that differed from these documents.
