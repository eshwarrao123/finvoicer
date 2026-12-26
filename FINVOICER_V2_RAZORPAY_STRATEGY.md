# FinVoicer 2.0: Razorpay Strategy

Draft 0.1, researched 25 December 2026. **[V]** verified in a source, **[A]** to be confirmed, **[R]** recommendation. Re-check prices and eligibility before acting.

## 1. Two money flows that never mix

| | SaaS subscription | Freelancer invoice payment |
|---|---|---|
| Payer | Freelancer | Freelancer's client |
| Money settles to | FinVoicer's Razorpay account | Freelancer's own Razorpay account |
| Credentials | Your keys, your webhook secret | The freelancer's authorisation |
| Code | `billing` module, `Subscription` records | `payments` module, `Payment` records |

## 2. Settlement options

| Option | Verdict | Why |
|---|---|---|
| Collect into FinVoicer's account and pay out | **Reject** | You would be handling other people's money. Payment aggregation is RBI-regulated |
| Razorpay Route | **Not available to you now** | [V] Needs turnover above ₹40 lakh domestic or ₹5 lakh export, plus each linked account dealing directly with its own customers |
| Technology Partner with OAuth | **Preferred** | Freelancer authorises FinVoicer on their own account. No API secrets change hands, and access is revocable |
| Bring your own API keys | Last resort | You would store secrets that can create refunds, and each user must set up webhooks by hand |
| No integration: UPI ID, bank details, own payment link | **Launch with this** | No approval, fees or stored secrets. Payment is recorded manually |

### Technology Partner: what is known and unknown

- [V] OAuth gives an access token, refresh token, public checkout token and the merchant's account ID. Merchants can revoke access, and there is a webhook for revocation.
- [V] Steps: become a Partner, request the Technology Partner type, complete KYC, create an application, test.
- [A] Whether an unregistered individual with an invoicing SaaS will be approved. The documentation describes marketplaces and platforms connecting buyers and sellers.
- [A] How payment webhooks for connected accounts are delivered and signed.
- [A] Commission terms, if any, and whether your payment page's domain needs approval.

**Send Razorpay these questions in writing this week:**
1. Is FinVoicer (invoicing SaaS for freelancers, funds settle directly to each freelancer) eligible as a Technology Partner? As an individual?
2. May we create Payment Links on connected accounts, and how are their webhooks delivered?
3. Do freelancers without their own website qualify for activation through this flow?
4. If we are not eligible, is it permitted for a merchant to give us their API keys to create payment links, when our domain is not their registered website?

**If the answer is no:** let freelancers paste their own hosted payment link and UPI ID. Build bring-your-own-keys only if users demand automatic reconciliation and Razorpay confirms it is permitted.

## 3. Onboarding, eligibility and cost

- [V] Razorpay supports freelancers and unregistered individuals: PAN, CKYC or identity and address proof, and a bank account. GST is not mandatory.
- [V] Since 2026, policy pages are not required to sign up. [A] You still need a live site with Terms, Privacy, Refund/Cancellation, Contact and Pricing pages to get live keys for it.
- [A] Recurring billing and international payments need separate enablement.
- [A] Standard fee is 2% plus 18% GST on the fee; third-party sources report subscriptions add about 0.9%. On ₹799 that is roughly ₹27, leaving about ₹772 before any tax of your own.
- Operationally, each freelancer must complete their own Razorpay KYC before accepting online payments. Show connection status and keep manual payment available.

## 4. Subscription billing (Pro)

**Flow**
1. Backend creates a Subscription against a stored Plan ID and saves it.
2. Checkout opens with `subscription_id`.
3. Backend verifies the returned signature (HMAC of `payment_id|subscription_id` with your key secret). The UI shows "activating".
4. A verified `subscription.charged` webhook (or a server-side fetch showing a paid invoice) sets `proUntil` to the end of the paid period.

**Entitlement is one rule:** Pro if `now < proUntil`, plus a grace period while a renewal is retrying. Never infer it from the redirect.

| State or event | Effect |
|---|---|
| created, authenticated | No Pro until money is charged |
| charged / active | Extend `proUntil` |
| pending (renewal failed, retrying) | [R] 7-day grace, show a banner and email |
| halted (retries exhausted) | Free once grace ends; offer payment method update |
| cancelled | [R] Cancel at cycle end; Pro until `proUntil` |
| completed, paused | Free after `proUntil` |

- [V] Failed charges move to pending, then halted when retries run out. A successful method change can reactivate.
- [A] A separate Razorpay Customer object is probably unnecessary for this flow. Confirm in test mode.
- [A] `total_count` is required, so choose a long term and handle completion.
- [A] UPI subscriptions have restrictions on plan changes. Assume "cancel and resubscribe" for upgrades.
- [A] ₹799 is well below the ₹15,000 no-extra-authentication e-mandate limit.
- Downgrading never deletes data. It only blocks issuing beyond the free limit and Pro features.
- Keep every status change in `subscriptionHistory`. Run a daily reconciliation against the API.

## 5. Invoice payments (once OAuth is approved)

**[R] Use Payment Links first**, not embedded Checkout with Orders. Razorpay hosts the payment page, which means less code and a smaller attack surface, and it supports partial payments.

1. Client opens `/i/{token}` on FinVoicer. No account needed.
2. Client presses Pay. The server computes the outstanding amount (never taken from the browser) and creates or reuses one active link on the freelancer's account.
3. A verified webhook records the payment. The return URL only shows "confirming".
4. In one database transaction: insert `Payment` (unique on Razorpay payment ID), increase `amountPaid`, write the activity log.

- If a manual payment or invoice cancellation changes the balance, cancel the old link first.
- Overpayment: record it and flag it to the freelancer. Never discard it.
- If you later need Orders and Checkout: verify HMAC of `order_id|payment_id` server-side.

**Refunds [R]:** first release, the freelancer refunds in their own Razorpay dashboard and FinVoicer records it from the webhook. Add in-app refunds later, with an idempotency record and re-authentication.

**Receipts:** generate from the `Payment` record with its own number series. Call it a payment receipt, not a tax invoice.

**Currency:** INR only for online payments at launch. Other currencies can be invoiced and recorded manually.

## 6. Webhook handling (both flows)

- Separate endpoints: `/webhooks/razorpay/billing` and `/webhooks/razorpay/payments`.
- [V] Verify `X-Razorpay-Signature` (HMAC-SHA256) over the **raw, unparsed** body. Mount the raw parser on these routes before any JSON parser.
- [V] Duplicates are expected; de-duplicate on `x-razorpay-event-id`. Delivery order is not guaranteed.
- Never move state backwards on an older event. When unsure, fetch the object from the API.
- Mark an event processed only after the database work commits; return an error otherwise so it is retried.
- [V] Keep the previous secret valid during rotation, since retries of old events are signed with it.
- [A] Razorpay expects a fast response, so a sleeping free server is unacceptable.

## 7. Storing credentials

- Encrypt OAuth tokens (or keys, if ever used) with AES-256-GCM, a fresh IV per value, and a `keyVersion` for rotation. The master key lives only in the host's secret store.
- Never log them or return them to the browser. Refresh tokens rotate, so save the new pair atomically and allow only one refresh at a time.
- On disconnect or revocation: revoke, delete tokens, deactivate open links, keep payment history.

## Sources

- Route: https://razorpay.com/docs/payments/route/ (read through search excerpts) and https://razorpay.com/terms/
- OAuth: https://razorpay.com/docs/partners/technology-partners/onboard-businesses/integrate-oauth/integration-steps
- Partner programme: https://razorpay.com/docs/partners/technology-partners
- Onboarding: https://razorpay.com/docs/payments/faqs and https://razorpay.com/docs/payments/business-types-kyc-documents
- Retries: https://razorpay.com/docs/payments/subscriptions/payment-retries
- Webhooks: https://razorpay.com/docs/webhooks/validate-test and https://razorpay.com/docs/webhooks/payment-links
