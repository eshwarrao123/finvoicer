# FinVoicer 2.0: Technical Review

Draft 0.1, 25 December 2026. **Not yet reconciled with `FINVOICER_V2_AUDIT.md`, which was not attached.**

Labels used in all five documents: **[V]** verified, **[A]** assumption or not yet verified, **[R]** recommendation.

## 1. What was examined

- [V] V1 source, `eshwarrao123/Invoice-saas-platform`, at commit `c79055d`: all server code, the main client files.
- [V] V2 repo `eshwarrao123/finvoicer` is empty and publicly cloneable.
- [V] A local copy of the V1 server was run with dummy credentials and no database. The live deployment was not touched.
- [V] No matches for common live secret formats in git history. [A] This was a pattern grep; run `gitleaks` too.
- [A] The live V1 deployment runs the same code as the repository.

## 2. Act now: V1 is exposed

| # | Finding | How verified | Risk |
|---|---|---|---|
| C1 | One unauthenticated malformed request to the subscription webhook **terminates the server process**. The async handler has no error handling and Express 4 does not catch the rejection. | Reproduced | Anyone can repeatedly take the API down |
| C2 | The webhook accepts unsigned events. | Reproduced | Forged upgrades and downgrades |
| C3 | Request bodies are not sanitised, and the webhook passes body values into database filters, so an anonymous caller can target users without knowing their IDs. | Sanitiser order reproduced; Mongoose keeps the operator filter; not run against a database | Arbitrary accounts upgraded or downgraded |
| C4 | Invoice update passes the whole request body to the database, including the owner field, status, totals and creation date. | Mongoose accepts the fields; code read | A user can push an invoice into another tenant's account, falsify totals, or bypass the usage limit |
| C5 | Any registered user can send email and SMS to any address or number, with their own text inserted unescaped into the email HTML. No email verification. | Code read | Phishing from your sender, account suspension, SMS cost |

[R] Ship a small V1 hotfix (roadmap Phase 0): remove the Stripe webhook and payment routes, allow-list update fields, fix middleware order, disable send endpoints if you don't need them. If V1 has no real users, taking the API offline is even safer.

## 3. The eleven audit findings you listed

| Audit item | Result against source |
|---|---|
| 1 Webhook signature | [V] Confirmed (worse: C1, C3) |
| 2 Pro entitlement | [V] Confirmed. The token holds only the user ID, so **every user, including Pro, is treated as Free** |
| 3 Payment flow incomplete | [V] Confirmed. Only the freelancer can start checkout, money would go to the platform's Stripe account, tax is omitted, the success page doesn't exist, nothing marks the invoice paid |
| 4 Sanitiser order | [V] Confirmed |
| 5 Mass assignment | [V] Confirmed (C4) |
| 6 Global invoice numbers | [V] Confirmed |
| 7 Hardcoded business info | [V] Confirmed in PDF and email subject. Your personal address and email are in public code |
| 8 No Business Settings | [V] Confirmed |
| 9 Ledger, preview, edit missing | [V] Confirmed |
| 10 Inconsistent UI states | [V] Partly checked: `alert`/`confirm` and console-only errors |
| 11 No tests | [V] Confirmed |

I cannot check the audit's other findings until I have the file.

## 4. Additional findings (may or may not be in the audit)

**Product correctness**
- [V] Currency is fixed at USD; the invoice form has no currency input. Dashboard totals print `$` and add all currencies together.
- [V] Generated numbers (`INV-` plus a millisecond timestamp) are **17 characters and not consecutive**. GST Rule 46(b) requires consecutive numbers of at most 16 characters.
- [V] The enforced free limit is 10 invoices per **day**, not 3 per month. The UI shows Pro at $10.
- [V] The limit counts existing documents, so deleting invoices resets it. Concurrent requests can also pass it.
- [V] Money is stored as floating-point numbers. Line items, quantities and tax rate are barely validated.
- [V] Deleting a client leaves its invoices orphaned.
- [V] No pagination.

**Security and operations**
- [V] No password reset, password policy, email verification or token revocation.
- [V] Errors return internal messages to the client, including database errors.
- [V] `npm audit` on the server lockfile reports 13 advisories (3 critical, 6 high); the client has high and critical ones too (for example jsPDF, axios). [A] Exploitability not assessed; many have automatic fixes.
- [A] No `trust proxy` setting, so behind Render all users may share one limit of 100 requests per 15 minutes. Confirm in Render logs.
- [V] One general rate limit; login has none of its own.
- [V] Vercel restricts its Hobby plan to non-commercial use. Render says its free web services are not for production; they sleep after 15 idle minutes and take about a minute to wake.
- [V] SendGrid retired its free plan in 2025; new accounts get a 60-day trial. [A] V1 email may already be failing.

## 5. Missing decisions

1. How freelancers receive online payments (see Razorpay Strategy).
2. Legal identity you will operate under: individual or registered business.
3. Domain name. Needed for policy pages, email authentication and safe cookies.
4. Whether V1 holds real users' data that must be migrated.
5. What counts towards the free limit, and what Pro actually sells.
6. What happens to data after downgrade or account deletion.

## 6. Challenges to the current plan

- **A 3-invoice limit may rarely convert.** [A] Many solo freelancers bill three or fewer clients a month. Consider selling Pro on reminders, online payments and branding as well. Interview 10 to 15 target users before fixing ₹799.
- **Free competitors.** [A] As far as I know Zoho Invoice is free in India. Check this; your difference has to be more than creating invoices.
- **"Projects" can wait.** A minimal project record is enough until users ask for more.
- **Drop SMS for launch.** Use a "share on WhatsApp" link: no cost and no registration.
- **Online payments should not block launch.** They depend on an external approval you don't control.
