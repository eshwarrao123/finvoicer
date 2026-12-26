# FinVoicer 2.0: Security Plan

Draft 0.1, 25 December 2026. Every control names the risk it addresses. Findings C1 to C5 are in the Technical Review. **Do not commit this file to a public repository while V1 is exposed.**

"Phase" refers to the roadmap.

## 1. Authentication and sessions

| Control [R] | Risk it solves | Phase |
|---|---|---|
| Keep JWT, but send it in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie | XSS can read today's `localStorage` token | 2 |
| Expiry up to 7 days, pinned algorithm, check issuer and audience | Long-lived or misused tokens | 2 |
| Put `tokenVersion` in the token and load the user on each request | No way to revoke sessions; broken Pro check | 2 |
| `SameSite`, strict `Origin` check, JSON-only writes, no writes on GET | CSRF introduced by cookies | 2 |
| Minimum 10 characters, block common passwords, cap at bcrypt's 72 bytes, cost 12 | Weak or silently truncated passwords | 2 |
| Login, signup and reset limits by IP and by account, with `trust proxy` set correctly | Password guessing; one user exhausting everyone's limit | 2 |
| Email verification before sending anything | Spam from throwaway accounts | 2 |
| Password reset with hashed, single-use, expiring tokens; uniform responses | Account lockout and enumeration | 2 |

One session cookie with a version check is simpler than access plus refresh tokens and is enough at this size. A strict Content Security Policy on the frontend limits what injected script can do.

## 2. Input and authorisation

| Control | Risk it solves | Phase |
|---|---|---|
| Zod schema on body, params and query; reject unknown fields | NoSQL injection, mass assignment | 1 to 3 |
| Parse first, then sanitise; enable `sanitizeFilter` | Query operator injection | 1 |
| Every query filtered by `userId`; check ownership of referenced client and project | IDOR and cross-tenant writes | 3 |
| Automated test: user B gets 404 on every one of user A's resources | Isolation regressions | 1 onwards |
| Server computes all totals and amounts | Price tampering | 3 |
| Return generic errors with a request ID | Leaking internals | 1 |
| Escape all user text in email templates; fixed sender; subject stripped of line breaks | HTML injection, phishing | 4 |
| Logo upload: type and size checks, no SVG, no server-side fetching of user URLs | Stored XSS, SSRF | 3 |

## 3. Public invoice links

- Token is an HMAC of invoice ID and `linkVersion` with a server secret. Nothing sensitive is stored, the link can be shown again, and raising the version revokes it. **Risk:** guessable or irrevocable links.
- Return only what the invoice shows; no internal IDs or other invoices. **Risk:** data exposure.
- `noindex`, `Referrer-Policy: no-referrer`, no third-party analytics on this page, token redacted from logs. **Risk:** link leakage.
- Rate limit view, PDF and pay. **Risk:** scraping and order spam.
- Show the payee's verified business name, and provide a way to report an invoice. **Risk:** FinVoicer used for fake-invoice scams.

## 4. Payments and webhooks

| Control | Risk it solves |
|---|---|
| Raw-body HMAC check with constant-time comparison | Forged events |
| Unique event IDs and payment IDs; transactional processing | Replays and double credit |
| Re-fetch from Razorpay when order or content is doubtful | Stale or out-of-order state |
| Check connected account, amount and currency against your own record | Payment credited to the wrong tenant or invoice |
| Entitlement only from verified server data | Free Pro through the redirect |
| Encrypted tokens with key versions (Strategy §7) | Database leak exposing merchant access |
| OAuth `state` bound to the signed-in user, single use | Attaching an attacker's account to a victim |
| Re-enter password to connect or change payout details, including UPI ID and bank; email a notice | Account takeover redirecting money |

## 5. Secrets and infrastructure

- Separate secrets per environment, validated at startup, never in the frontend except public keys.
- Separate database users with least privilege; restrict Atlas network access as far as the host allows.
- Secret scanning and dependency alerts in CI. Upgrade the vulnerable packages found in V1.
- 2FA on GitHub, Vercel, Render, Atlas, Razorpay, the email provider and the domain registrar. **Risk:** losing any one of these bypasses all application controls.

## 6. Abuse prevention

Per-user daily email caps (lower for new accounts), per-invoice cooldown on reminders, idempotency keys on sends, bounce and complaint handling, and no SMS at launch. **Risk:** sender suspension and unexpected bills.

## 7. Privacy

- Collect the minimum. PAN and bank details are optional and access-controlled.
- Publish a privacy policy; offer data export and account deletion, keeping financial records as long as tax law requires.
- [A] India's DPDP Act and Rules are phasing in. Get advice on your obligations before public launch.

## 8. Incident basics

Write one page covering: how to rotate each secret, disable payments with a switch, revoke all sessions, restore a backup, and whom to notify.
