# FinVoicer 2.0 — Phase 0: Existing Application Discovery & Technical Audit

> **Audit Mode:** Strictly READ-ONLY. No source files, configurations, dependencies, database records, environment files, or deployment settings were modified.
> **Audit Date:** 2026-12-24
> **Repository Root:** `d:\Beta_projects\invoice-app`
> **Git State:** Branch `main` synced with `origin/main` (latest commit `e0992e1 Fix: SPA routing for Vercel`; `README.md` is untracked).
> **Secret Policy:** Only environment variable **names** are recorded; zero secret values were read into this report.

---

## Executive Summary

FinVoicer is a working MERN-stack MVP deployed across Vercel (React/Vite frontend), Render (Node/Express API), and MongoDB Atlas. Core CRUD workflows for user authentication, client management, invoice creation, client-side PDF export, SendGrid email dispatch, and Twilio SMS reminders are implemented end-to-end.

However, deep code inspection uncovered **multiple critical bugs and security vulnerabilities** that must be addressed before FinVoicer can be positioned as a client-ready SaaS 2.0 product:

1. **Critical — Unverified Payment Webhook:** `POST /api/subscription/webhook` in `server/controllers/subscriptionController.js` skips signature verification entirely and trusts raw `req.body`, allowing anyone to forge `checkout.session.completed` or `customer.subscription.deleted` events and arbitrarily upgrade/downgrade accounts.
2. **Critical — Broken Pro Plan Access Check:** `POST /api/invoices` checks `req.user.subscriptionStatus !== 'pro'`, but JWT payloads only contain `{ user: { id } }` and `middleware/auth.js` does not query MongoDB. `req.user.subscriptionStatus` is always `undefined`, so **even paying Pro users are blocked at 10 invoices/day**.
3. **Critical — Incomplete Invoice Payment Workflow:** `POST /api/invoices/:id/pay` omits tax from Stripe line items, requires the **invoice owner's JWT** (clients cannot pay), redirects to a non-existent `/invoices/success` frontend route, and has **no webhook or callback** to mark invoices as `Paid`.
4. **Critical — `mongoSanitize()` Executes Before `express.json()`:** In `server/server.js`, `express-mongo-sanitize` is mounted before `express.json()`, leaving JSON request bodies completely unsanitized against MongoDB operator injection (`$ne`, `$gt`, etc.).
5. **High — Mass Assignment on `PUT /api/invoices/:id`:** `let updateData = { ...req.body }` lets authenticated users overwrite `user` (cross-tenant invoice reassignment), `subTotal`, `taxAmount`, `total`, `status` (marking unpaid invoices `Paid`), and `createdAt` (bypassing daily quotas).
6. **High — Global Unique `invoiceNumber`:** `InvoiceSchema` marks `invoiceNumber` globally `unique: true` across all tenants instead of scoping uniqueness to `{ user, invoiceNumber }`.
7. **High — Hardcoded Developer Business Info in PDFs & Emails:** Every user's generated PDF displays hardcoded sender details (`My Freelance Business`, `ROA Solutions`, `Kurnool, Andhra Pradesh, India - 518003`, `thewizard2164@gmail.com`). There is no business/profile settings page or model.
8. **Medium/High — Missing Essential SaaS Screens & Flows:** No landing page, analytics dashboard, invoice preview/detail view, invoice editing, client-facing payment page, payments history ledger, settings/profile page, 404 route, or automated test suite.

---

## 1. Current Architecture Diagram

### 1.1 High-Level Runtime Architecture

```mermaid
flowchart LR
    U["Browser / Mobile User"] -->|"HTTPS SPA"| V["Vercel (React 19 + Vite 7 + Tailwind v4)"]
    V -->|"Axios + x-auth-token JWT"| R["Render (Node.js + Express 4)"]

    subgraph Backend["Express API (server/server.js)"]
        MW["helmet -> mongoSanitize (BEFORE json!) -> cors -> express.json -> rateLimit(/api)"]
        R1["/api/auth"]
        R2["/api/clients"]
        R3["/api/invoices"]
        R4["/api/subscription"]
        MW --> R1 & R2 & R3 & R4
    end

    R --> Backend
    R1 & R2 & R3 & R4 --> DB[("MongoDB Atlas (Mongoose 9)\nUser | Client | Invoice")]
    R3 -->|"SendGrid SDK (HTML only)"| SG["SendGrid Email API"]
    R3 -->|"Twilio SDK"| TW["Twilio SMS API"]
    R3 -->|"Stripe Checkout (no tax, no webhook)"| ST["Stripe API"]
    R4 -->|"Stripe Subscription + unverified webhook"| ST
    ST -.->|"POST /api/subscription/webhook\n(NO sig check, NO raw body)"| R4
    V -->|"Client-side jsPDF + autoTable"| PDF["Browser PDF Download"]
```

### 1.2 Request & Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React App (AuthContext)
    participant API as Axios (src/api.js)
    participant MW as Express auth Middleware
    participant Ctrl as authController / Routes
    participant DB as MongoDB Atlas

    User->>UI: Submit login / register form
    UI->>API: POST /api/auth/login (or /register)
    API->>Ctrl: JSON { email, password }
    Ctrl->>DB: User.findOne({ email }) / user.save()
    Ctrl->>Ctrl: bcrypt.compare() / bcrypt.hash(salt 10)
    Ctrl-->>UI: { token } (JWT HS256, payload: { user: { id } }, exp: 5d)
    UI->>UI: localStorage.setItem('token', token)
    UI->>UI: setToken(token) + redundant loadUser() call
    UI->>API: GET /api/auth/user (interceptor attaches x-auth-token)
    API->>MW: Verify JWT with process.env.JWT_SECRET
    MW-->>Ctrl: req.user = { id } (no subscriptionStatus, no DB check)
    Ctrl->>DB: User.findById(req.user.id).select('-password')
    DB-->>UI: User document (without password)
```

### 1.3 Data Model Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ CLIENT : "owns (user ref)"
    USER ||--o{ INVOICE : "owns (user ref)"
    CLIENT ||--o{ INVOICE : "billed on (client ref, no cascade)"

    USER {
        ObjectId _id PK
        String name "required"
        String email "required, unique, lowercase"
        String password "required (no select:false)"
        String subscriptionStatus "enum: free|pro, default: free"
        String stripeCustomerId "optional"
        String subscriptionId "optional"
        Date createdAt
    }

    CLIENT {
        ObjectId _id PK
        ObjectId user FK "User, required"
        String name "required"
        String email "required, lowercase, regex"
        String phone "optional"
        String address "optional"
        String logo "unused"
        Date createdAt
    }

    INVOICE {
        ObjectId _id PK
        String invoiceNumber "required, GLOBALLY unique"
        ObjectId user FK "User, required"
        ObjectId client FK "Client, required"
        Array items "description, quantity, rate, section(unused)"
        Number subTotal "required"
        Number taxRate "default: 0"
        Number taxAmount "default: 0"
        Number total "required"
        String currency "default: USD"
        String status "enum: Draft|Sent|Paid|Overdue"
        Date issueDate "default: now (unused in PDF)"
        Date dueDate "required"
        String notes "optional"
        Date createdAt
    }
```

---

## 2. Existing Folder Structure

```text
invoice-app/
├── .gitignore
├── package-lock.json                  # Stray 90-byte lockfile (no root package.json)
├── README.md                          # Untracked in git; claims features beyond MVP code
├── client/
│   ├── .gitignore
│   ├── eslint.config.js
│   ├── index.html                     # Favicon MIME bug: type="image/svg+xml" for one.png
│   ├── package.json                   # React 19.2, Vite 7.2, Tailwind v4, Axios, jsPDF, html2canvas (unused)
│   ├── package-lock.json
│   ├── postcss.config.js
│   ├── README.md                      # Default Vite template README
│   ├── tailwind.config.js             # Legacy v3 config (ignored by Tailwind v4)
│   ├── vercel.json                    # SPA rewrite /* -> /
│   ├── vite.config.js
│   ├── public/
│   │   ├── one.png
│   │   └── vite.svg                   # Unused template asset
│   └── src/
│       ├── api.js                     # Axios instance w/ VITE_API_URL + x-auth-token interceptor
│       ├── App.css                    # Empty (0 bytes), unused
│       ├── App.jsx                    # Router, Layout (sidebar + mobile bottom nav), PrivateRoute
│       ├── config.js                  # Unused duplicate of VITE_API_URL
│       ├── index.css                  # Tailwind v4 @import + @theme (Inter font not loaded)
│       ├── main.jsx
│       ├── assets/
│       │   └── react.svg              # Unused template asset
│       ├── components/
│       │   ├── auth/
│       │   │   ├── Login.css          # Dark 34-stop conic gradient (theme mismatch)
│       │   │   ├── Login.jsx
│       │   │   └── Register.jsx
│       │   ├── ClientForm.jsx         # Create & Edit client
│       │   ├── ClientList.jsx         # Card grid list of clients
│       │   ├── InvoiceForm.jsx        # Create invoice only (no edit mode)
│       │   └── InvoiceList.jsx        # Stats + table + actions (doubles as "/" home)
│       ├── context/
│       │   └── AuthContext.jsx        # Auth state, login/register/logout/loadUser
│       ├── pages/
│       │   └── Subscription.jsx       # Free vs Pro pricing cards
│       └── utils/
│           └── pdfGenerator.js        # Client-side jsPDF + jspdf-autotable generator
└── server/
    ├── .env                           # Ignored by git (only key names audited)
    ├── package.json                   # Express 4.18 (downgraded for mongo-sanitize), Mongoose 9.1, Stripe 20.3
    ├── package-lock.json
    ├── server.js                      # Entry point, middleware, routes, DB connect
    ├── controllers/
    │   ├── authController.js
    │   └── subscriptionController.js
    ├── middleware/
    │   └── auth.js
    ├── models/
    │   ├── Client.js
    │   ├── Invoice.js
    │   └── User.js
    ├── routes/
    │   ├── authRoutes.js
    │   ├── clientRoutes.js
    │   ├── invoiceRoutes.js
    │   └── subscriptionRoutes.js
    ├── scripts/
    │   └── manual_upgrade.js          # Ad-hoc dev script w/ typo'd hardcoded email
    └── services/
        ├── emailService.js            # SendGrid HTML-only email sender
        ├── paymentService.js          # Stripe Checkout Session for invoices
        └── smsService.js              # Twilio SMS sender
```

### Environment Variables Inventory (Names Only)

| Location | Variable Name | Status in Code |
|---|---|---|
| `server/.env` | `PORT` | Used (`server.js`, fallback `5000`) |
| `server/.env` | `MONGODB_URI` | Used (`server.js`, `manual_upgrade.js`) |
| `server/.env` | `JWT_SECRET` | Used (`authController.js`, `middleware/auth.js`) |
| `server/.env` | `CLIENT_URL` | Used (`server.js` CORS, `paymentService.js`, `subscriptionController.js`) |
| `server/.env` | `SENDGRID_API_KEY` | Used (`emailService.js`) |
| `server/.env` | `EMAIL_FROM` | Used (`emailService.js`, fallback `invoices@example.com`) |
| `server/.env` | `TWILIO_ACCOUNT_SID` | Used (`smsService.js`) |
| `server/.env` | `TWILIO_AUTH_TOKEN` | Used (`smsService.js`) |
| `server/.env` | `TWILIO_PHONE_NUMBER` | Used (`smsService.js`) |
| `server/.env` | `STRIPE_SECRET_KEY` | Used (`paymentService.js`, `subscriptionController.js`) |
| `server/.env` | `STRIPE_PRO_PRICE_ID` | Used (`subscriptionController.js`) |
| *(missing from `.env`)* | `STRIPE_WEBHOOK_SECRET` | Referenced only in comment (`subscriptionController.js`); not enforced |
| *(missing from `.env`)* | `NODE_ENV` | Checked in `server.js` global error handler |
| *(Vercel / client env)* | `VITE_API_URL` | Used (`client/src/api.js`, unused `client/src/config.js`); no `client/.env` or `.env.example` in repo |

> No `.env.example` template exists anywhere in the repository.

### Backend API Endpoints Inventory

| Method | Endpoint | Auth | Notes / Issues |
|---|---|---|---|
| `GET` | `/` | Public | Health string: `"Invoice App API is running"` (no DB readiness status) |
| `POST` | `/api/auth/register` | Public | No password strength validation; no lowercase/trim on lookup; returns `{ msg }` |
| `POST` | `/api/auth/login` | Public | No stricter auth rate limit; returns `{ token }` or `{ msg }` |
| `GET` | `/api/auth/user` | JWT | Returns user minus `password` |
| `POST` | `/api/clients` | JWT | Duplicate check `{ email, user }`; returns raw `err.message` on 500 |
| `GET` | `/api/clients` | JWT | Scoped to `req.user.id`; no pagination/search |
| `GET` | `/api/clients/:id` | JWT | Scoped; invalid ObjectId returns 500 CastError |
| `PUT` | `/api/clients/:id` | JWT | Scoped; explicit fields; does not check duplicate email across user's clients |
| `DELETE` | `/api/clients/:id` | JWT | Scoped; leaves orphaned invoices |
| `POST` | `/api/invoices` | JWT | **Broken Pro check** (`req.user.subscriptionStatus` always `undefined`); recalculates totals |
| `GET` | `/api/invoices` | JWT | Scoped; populates `client` (`name`, `email`) only — missing `phone`/`address` for PDF |
| `GET` | `/api/invoices/:id` | JWT | Scoped; populates full `client` |
| `PUT` | `/api/invoices/:id` | JWT | **Mass assignment** (`{ ...req.body }`); `taxRate`-only updates do not recalculate totals |
| `DELETE` | `/api/invoices/:id` | JWT | Scoped; deleting resets daily Free-plan count |
| `POST` | `/api/invoices/:id/send` | JWT | Sends HTML-only email (no PDF attachment); transitions `Draft` → `Sent`; no Paid guard |
| `POST` | `/api/invoices/:id/send-sms` | JWT | Sends Twilio SMS; **Pro-only claim NOT enforced**; no phone validation or quota |
| `POST` | `/api/invoices/:id/pay` | JWT | Owner-only (not client-accessible); Stripe Checkout without tax; no webhook handler |
| `POST` | `/api/subscription/create-checkout-session` | JWT | Creates Stripe Customer + Subscription Checkout session |
| `POST` | `/api/subscription/webhook` | Public | **No signature verification**; accepts arbitrary JSON; rate-limited by `/api` limiter |

---

## 3. Page-by-Page UI/UX Audit

### 3.1 Landing / Dashboard (`/` → `InvoiceList.jsx`)
- **Current state:** No public marketing landing page and no dedicated dashboard. Visiting `/` redirects unauthenticated users straight to `/login`, and authenticated users land directly on `InvoiceList`.
- **Visual/UX issues:**
  - Sidebar/mobile nav link highlighting uses `location.pathname.startsWith('/invoices')`, so `/` leaves **"Invoices" unhighlighted** even though it renders `InvoiceList`.
  - No revenue trend chart, overdue breakdown, recent activity feed, quick-action panel, or client summary.
  - KPI stat cards (`Total Invoiced`, `Total Paid`, `Pending Amount`) **hardcode `$`** regardless of `invoice.currency` and naively sum mixed currencies together.
- **Opportunities:** Build a dedicated public landing page (positioning, pricing, interactive preview, Razorpay trust badges) and an authenticated `/dashboard` overview with currency-aware KPIs, overdue alerts, cashflow charts, and quick actions.

### 3.2 Login & Signup (`Login.jsx`, `Register.jsx`, `Login.css`)
- **Current state:** Clean centered card forms with icon inputs, error banner (auth errors), and submit spinner text.
- **Visual/UX issues:**
  - `Login.css` applies a heavy dark 34-stop conic gradient behind a white card, clashing with the light Slate SaaS identity of the app interior. (`Register.jsx` also redundantly adds `bg-slate-50` alongside `.login`.)
  - `Register.jsx` uses native browser **`alert('Passwords do not match')`** instead of inline validation feedback.
  - `Register.jsx` lacks password strength indicator, show/hide password toggle, and `useEffect` redirect when already authenticated (present in `Login.jsx`, missing in `Register.jsx`).
  - No "Forgot Password?" flow, Terms/Privacy links, or email verification messaging.
  - `Login.jsx` lacks a show/hide password toggle and brand wordmark alongside the logo icon.

### 3.3 Invoices (`InvoiceList.jsx`)
- **Current state:** Search input, non-functional filter button, 3 KPI cards, and 6-column table with icon action bar (`PDF`, `Email`, `SMS`, `Pay`, `Delete`).
- **Visual/UX issues & bugs:**
  - `"Filter"` button (line 144) is completely **non-functional** (no handler, no dropdown).
  - Hardcoded tooltip `"Pay via Stripe"`.
  - Icon-only action cluster lacks clear labels/accessibility `aria-label` attributes; `Delete` sits right next to `Pay` with only a thin divider.
  - Uses blocking browser `window.confirm()` and `alert()` for every action (delete, email, SMS, pay failure).
  - No per-row loading/disabled state during Email/SMS/Payment requests (easy to double-click).
  - **Missing actions:** No View/Preview button (`FaEye` is imported but unused!), no Edit button, no Duplicate button, no Mark as Paid / Status toggle, no Copy Payment Link action.
  - **No error state** if `GET /api/invoices` fails (falls through to `"No invoices found"` empty state).
  - No pagination or sorting (date, amount, status).
  - PDF download from list is broken for client **address/phone** because `GET /api/invoices` only populates `client` with `name email`!

### 3.4 Clients (`ClientList.jsx`, `ClientForm.jsx`)
- **Current state:** Responsive 1–3 column card grid with avatar icon, email, phone, truncated address, and hover edit/delete buttons. Separate create/edit form (`ClientForm.jsx`).
- **Visual/UX issues & bugs:**
  - Edit & Delete buttons use `opacity-0 group-hover:opacity-100` — **completely hidden on touch/mobile devices** without hover.
  - Empty `phone` still renders the phone icon next to blank space.
  - Shows MongoDB ObjectId suffix (`Client ID: a1b2c3`) instead of useful stats (invoice count, total billed, outstanding balance).
  - **No search/filter** on client list.
  - **No error state** on `ClientList.jsx`, and **no error or loading state at all** on `ClientForm.jsx` (duplicate email errors silently fail into `console.error`).
  - No client detail page showing associated invoices and payment history.
  - Client `logo` field exists in DB schema but has no input or preview in UI.

### 3.5 Invoice Creation (`InvoiceForm.jsx`)
- **Current state:** 3-card vertical form: Invoice Details, Line Items, Notes & Totals.
- **Visual/UX issues & bugs:**
  - **No currency selector** — hardcoded to `'USD'`, blocking INR invoicing until changed!
  - `invoiceNumber` is `readOnly` and generated via `INV-${Date.now()}` (ugly 13-digit timestamp, non-customizable, non-sequential).
  - No `issueDate` picker or `status` selector (`Draft` vs `Sent`).
  - No Edit mode (`/invoices/edit/:id` does not exist).
  - No inline "Add Client" modal (users with 0 clients get an empty dropdown and lose form state navigating away).
  - No submit `loading` state or disabled button (double-submit creates duplicate invoices or error).
  - Shallow-copy mutation bug in `handleItemChange` (`newItems[index][name] = ...`).
  - Clearing Qty/Rate snaps immediately to `0` (`parseFloat(value) || 0`).
  - Free-plan limit error renders as plain red text without a link/CTA button to `/subscription`.
  - No tax label (GST/VAT/CGST+SGST) or discount field.
  - No live side-by-side invoice preview.

### 3.6 Invoice Preview
- **Current state:** **Does not exist.** There is no `/invoices/:id` detail/preview route or modal, and no public client-facing invoice view (`/i/:shareToken` or `/pay/:token`). Users can only download a PDF blind.

### 3.7 Payments
- **Current state:** **Does not exist.** No payments ledger page, no transaction status view, no refunds/payouts tracking, no `/invoices/success` or failure callback page (even though backend `paymentService.js` redirects to `/invoices/success?session_id=...`).

### 3.8 Subscription / Billing (`Subscription.jsx`)
- **Current state:** Two-column pricing cards (`Starter $0/mo`, `Pro $10/mo`).
- **Visual/UX issues & bugs:**
  - **`"Manage Subscription"` button for Pro users has NO `onClick` handler** — dead button.
  - Does not read `?canceled=true` or `?subscription=success` query parameters (zero feedback after checkout).
  - Advertises `"Remove Watermark"` (no watermark exists in `pdfGenerator.js`), `"Priority Support"` (no support system), and `"SMS Reminders"` (not gated on backend).
  - Hardcoded USD pricing instead of INR / Razorpay plan pricing and billing toggle (monthly/annual).
  - No usage meter (e.g., `3 / 10 daily invoices used`), renewal date, invoice/receipt history, or cancel/downgrade flow.
  - Uses `alert()` on upgrade failure.

### 3.9 Settings
- **Current state:** **Does not exist.** No profile edit, password change, business details (company name, address, logo, GSTIN/tax ID, default currency, bank/UPI details, invoice prefix/terms), notification settings, or payment gateway configuration.

### 3.10 Mobile Layouts & Global Styling
- **Mobile navigation (`App.jsx`):**
  - Floating `+` button places `<Link>` directly inside a `48x48` circle div without `w-full h-full flex items-center justify-center` — only the tiny icon itself is tappable!
  - No mobile top bar (brand, current page title, active user name, or Free/Pro badge are all invisible on mobile!).
  - Main container uses `mb-16` instead of bottom padding and lacks `env(safe-area-inset-bottom)` for notched iOS/Android screens.
  - `InvoiceList` table forces horizontal scrolling with no mobile card view.
  - `ClientList` hover-only action buttons are unreachable on touch screens.
- **Typography & branding:**
  - `client/src/index.css` sets `--font-display: 'Inter', ...`, **but Inter is never loaded** (no Google Fonts or `@fontsource/inter`).
  - `client/index.html` declares `type="image/svg+xml"` for PNG favicon `/one.png`.
  - Sidebar/auth logos use generic `GiGalaxy` icon instead of a cohesive custom FinVoicer brand mark.

---

## 4. Functional Audit

### 4.1 Working Features
- User registration, login, session persistence on refresh, and logout.
- Full Client CRUD (create, list, fetch single, update, delete) scoped to authenticated user.
- Invoice creation with server-side subtotal/tax/total calculation (on `POST`), listing, and deletion.
- Client-side PDF generation and download via `jsPDF` + `jspdf-autotable` (for invoices with populated client name/email).
- SendGrid email dispatch (`POST /api/invoices/:id/send`) with automatic `Draft` → `Sent` status transition.
- Twilio SMS dispatch (`POST /api/invoices/:id/send-sms`).
- Client-side search across invoice number and client name.
- Vercel SPA routing rewrite (`client/vercel.json`).

### 4.2 Partially Implemented Features
- **Stripe Subscriptions:** Checkout session creation works, but webhook lacks signature verification, raw-body parsing, renewal/failed-payment handling, cancellation flow, and frontend `"Manage Subscription"` action.
- **Stripe Invoice Payments:** Creates Checkout session, but omits tax, lacks webhook/status reconciliation, requires owner auth instead of client link, and redirects to missing `/invoices/success` route.
- **Free vs. Pro Enforcement:** Intended limit of 10 invoices/day exists in code, but fails for Pro users because `req.user.subscriptionStatus` is always `undefined`. SMS gating is advertised in UI only.
- **Invoice PDF Export:** Works mechanically, but lacks business profile, client address/phone (from list view), `issueDate`, `status` badge, logo, pagination safety, and server-side email attachment.
- **SendGrid Email:** HTML-only (no plain-text fallback, no PDF attachment, no Pay Now link, hardcoded sender label).
- **Client `logo` & Invoice `section` / `issueDate` fields:** Present in Mongoose schemas, unused in forms/views.

### 4.3 Broken or Inconsistent Flows
- **Pro users blocked at 10 invoices/day** (`invoiceRoutes.js:28`).
- **Auth double-fetch on login/register:** `AuthContext.jsx` calls `setToken()` (triggering `useEffect([token]) → loadUser()`) AND immediately awaits `loadUser()` with stale React state `token` (early return when logging in from null).
- **Missing `/invoices/success` route** after payment redirect.
- **Orphaned invoices** on client deletion (no guard, cascade, or soft-delete).
- **Invoice PDF missing client address & phone** when triggered from `InvoiceList` (`GET /api/invoices` only selects `name email`).
- **`PUT /api/invoices/:id` taxRate-only update bug:** Updating `taxRate` without sending `items` leaves `taxAmount` and `total` stale.
- **Mixed-currency summation & hardcoded `$`** on `InvoiceList` KPI cards.
- **Inconsistent API error contracts:** Auth returns `{ msg }`; other routes return `{ message }`.
- **Inconsistent `Invoice.createdAt` vs `Invoice.issueDate`:** PDF uses `createdAt` instead of `issueDate`.
- **`manual_upgrade.js` script:** Hardcodes typo'd email `'erao2303@gmai.com'` and depends on cwd being `server/scripts/`.
- **Global unique `invoiceNumber`:** Cross-tenant collision if two users ever enter the same number.

### 4.4 Redundant / Unused Files & Dependencies
- `client/src/config.js` (duplicate unused `VITE_API_URL` export).
- `client/src/App.css` (0-byte empty file).
- `client/tailwind.config.js` (ignored by Tailwind v4).
- `client/src/assets/react.svg` & `client/public/vite.svg` (template leftovers).
- `package-lock.json` at repository root (90 bytes, no root `package.json`).
- `client/package.json` dependency `html2canvas` (never imported).
- Unused imports: `useNavigate` (`AuthContext.jsx`), `FaEye` (`InvoiceList.jsx`), `axios` (`AuthContext.jsx`, `ClientForm.jsx`, `ClientList.jsx`, `InvoiceForm.jsx`, `InvoiceList.jsx`, `Subscription.jsx`).

### 4.5 Performance Concerns
- **No pagination** on `GET /api/invoices` or `GET /api/clients` — payloads and client-side stats/filtering grow unbounded.
- **Missing MongoDB indexes:** No indexes on `Invoice.{ user, createdAt }`, `Invoice.{ user, status }`, `Client.{ user, email }`, or `User.stripeCustomerId` / `User.subscriptionId` (full collection scans on webhooks!).
- **No server-side aggregation** for dashboard/KPI totals (entire invoice list downloaded to compute 3 sums).
- **Render cold start UX:** No retry/timeout handling or friendly wake-up state in Axios for Render free-tier spin-up delays.
- **No bundle splitting / lazy routes** in `App.jsx` (`jsPDF` and `jspdf-autotable` load eagerly on app start).

### 4.6 Missing States Matrix

| Page / Component | Loading | Error | Empty | Success Feedback |
|---|---|---|---|---|
| `Login` | Button text | Auth error banner | N/A | Redirect |
| `Register` | Button text | Auth error banner (`alert` for mismatch) | N/A | Redirect |
| `InvoiceList` | Spinner (initial only; none per-row) | **Missing** | Basic text | Browser `alert()` |
| `InvoiceForm` | **Missing** (no client/submit loading) | Text only (no CTA) | **Missing** (0 clients) | Redirect (no toast) |
| `ClientList` | Spinner | **Missing** | Good empty card | None (silent reload) |
| `ClientForm` | **Missing** (fetch & submit) | **Missing** (`console.error` only) | N/A | Redirect (no toast) |
| `Subscription` | Button text | Browser `alert()` | N/A | **Missing** (ignores `?subscription=success`) |

---

## 5. Security & SaaS Audit

Every finding below is based on direct inspection of the implementation code.

| # | Area | Severity | Verified Status | Finding & Exact Location |
|---|---|---|---|---|
| 1 | Webhook Verification | **CRITICAL** | **FAIL** | `server/controllers/subscriptionController.js:55-58` sets `event = req.body` with zero signature verification. `server/server.js` has no raw-body route parser. Any unauthenticated caller can forge upgrade/downgrade webhooks. |
| 2 | NoSQL Injection Sanitization | **CRITICAL** | **FAIL** | `server/server.js:17` mounts `app.use(mongoSanitize())` **before** `app.use(express.json())` (line 27). JSON request bodies are `undefined` during sanitization and completely bypassed. |
| 3 | Payment Flow Integrity | **CRITICAL** | **FAIL** | `server/services/paymentService.js` omits tax, has no zero-decimal currency guard, and has no webhook/verify endpoint to update `invoice.status = 'Paid'`. |
| 4 | Subscription Access Control | **CRITICAL** | **FAIL** | `server/routes/invoiceRoutes.js:28` reads `req.user.subscriptionStatus`, which is never included in JWT (`authController.js`) or loaded from DB (`middleware/auth.js`). Pro users are locked out at 10/day. SMS Pro gate is unimplemented server-side. Deleting invoices resets daily count. |
| 5 | Mass Assignment | **HIGH** | **FAIL** | `server/routes/invoiceRoutes.js:132` executes `let updateData = { ...req.body }` on `PUT /api/invoices/:id`. Attackers can overwrite `user`, `total`, `subTotal`, `taxAmount`, `status`, and `createdAt`. |
| 6 | Auth / Rate Limiting & Proxy | **HIGH** | **PARTIAL** | `server/server.js` lacks `app.set('trust proxy', 1)` for Render (all clients share proxy IP). No stricter brute-force limit on `/api/auth/login` or `/register`. Webhook path is incorrectly rate-limited by `/api` limiter. |
| 7 | Password Validation & Schema Safety | **MEDIUM** | **PARTIAL** | Hashing uses `bcryptjs` (`saltRounds = 10`) + `bcrypt.compare` (**verified**). However: no minimum length/complexity check in `authController.js:register`, and `User.password` lacks `select: false`. |
| 8 | JWT Hardening & Storage | **MEDIUM** | **PARTIAL** | `middleware/auth.js` verifies signature with `JWT_SECRET` (**verified**), but: uses non-standard `x-auth-token`, no `algorithms: ['HS256']`, no DB existence check (deleted users retain access for 5d), no refresh/revocation, no startup check for missing/weak `JWT_SECRET`, and token stored in `localStorage` (XSS-exposed). No 401 auto-logout interceptor in `api.js`. |
| 9 | User Ownership / IDOR | **MEDIUM** | **PARTIAL** | All `GET`/`PUT`/`DELETE`/action routes in `clientRoutes.js` and `invoiceRoutes.js` filter by `{ _id, user: req.user.id }`, and `POST`/`PUT` invoice verifies client ownership (**verified**). Gaps: `PUT /api/invoices/:id` mass assignment can reassign `user`, and no `ObjectId.isValid()` guard (500 CastError). |
| 10 | Email HTML Injection & Abuse | **MEDIUM** | **FAIL** | `server/services/emailService.js` interpolates `clientName` and `invoiceNumber` directly into HTML without escaping. No per-user email/SMS rate caps (Twilio/SendGrid bill-abuse vector). |
| 11 | Multi-Tenant Isolation | **MEDIUM** | **PARTIAL** | `Invoice.invoiceNumber` is globally `unique: true` across all users (`server/models/Invoice.js:7`), exposing cross-tenant collisions. `Client` uniqueness `{ user, email }` is not backed by a DB compound index or checked on `PUT`. |
| 12 | Error Information Leakage | **LOW** | **PARTIAL** | Global error handler masks `err.message` in production (**verified**), but `clientRoutes.js` and `invoiceRoutes.js` catch blocks return raw `{ message: err.message }` directly to clients. |
| 13 | Secret Handling | **MEDIUM** | **PARTIAL** | `server/.env` is properly listed in `.gitignore`. No secrets hardcoded in inspected source files. Missing `.env.example` and missing `STRIPE_WEBHOOK_SECRET` / `NODE_ENV` configuration. |
| 14 | Security Headers & CORS | **LOW** | **PARTIAL** | `helmet()` enabled with defaults (**verified**). CORS allows single `CLIENT_URL` origin with `credentials: true` (note: cookie-less JWT flow doesn't need `credentials: true` unless switching to `HttpOnly` cookies). |

---

## 6. Stripe-to-Razorpay Migration Assessment

### 6.1 Complete Inventory of Existing Stripe Dependencies

| Layer | File | Stripe Touchpoint | Replacement Action |
|---|---|---|---|
| Dependency | `server/package.json` | `"stripe": "^20.3.0"` | Replace with `razorpay` SDK + Node built-in `crypto` (HMAC-SHA256) |
| Env Config | `server/.env` | `STRIPE_SECRET_KEY`, `STRIPE_PRO_PRICE_ID` (missing `STRIPE_WEBHOOK_SECRET`) | Replace with Razorpay keys, plan IDs, and webhook secret(s) |
| DB Model | `server/models/User.js` | `stripeCustomerId`, `subscriptionId` | Add `razorpayCustomerId`, `razorpaySubscriptionId`, `razorpayPlanId`, expanded `subscriptionStatus`, period dates, `cancelAtCycleEnd` |
| DB Model | *(new)* `Payment` | *(none existed)* | Create collection for one-time invoice payments, refunds, and reconciliation |
| DB Model | *(new)* `WebhookEvent` | *(none existed)* | Create idempotency store (`eventId` unique) for replay protection |
| DB Model | `server/models/Invoice.js` | *(no payment fields)* | Add `paymentStatus`, `amountPaid`, `paidAt`, `razorpayOrderId`, `razorpayPaymentLinkId`, `razorpayPaymentId`, `publicShareToken` |
| Service | `server/services/paymentService.js` | `createCheckoutSession()` for invoices | Replace with Razorpay Orders / Payment Links service |
| Controller | `server/controllers/subscriptionController.js` | Stripe Customer, Checkout Session, unverified webhook | Replace with Razorpay Subscriptions controller + verified webhook handlers |
| Routes | `server/routes/subscriptionRoutes.js` | `/create-checkout-session`, `/webhook` | Replace with `/create`, `/verify`, `/cancel`, `/status` + dedicated webhook router |
| Routes | `server/routes/invoiceRoutes.js` | `POST /api/invoices/:id/pay` | Replace with invoice order/payment-link creation + public `/api/public/invoices/:token/pay` & verify |
| Script | `server/scripts/manual_upgrade.js` | Sets `stripeCustomerId`, `subscriptionId` | Update/retire dev helper |
| Frontend | `client/src/components/InvoiceList.jsx` | `handlePayment()`, `title="Pay via Stripe"` | Replace with Razorpay Checkout / Share Payment Link modal |
| Frontend | `client/src/pages/Subscription.jsx` | `handleUpgrade()` → redirect to Stripe URL, `$10/mo` | Replace with Razorpay Checkout.js modal (`subscription_id`), verify call, INR pricing, real cancel/manage flow |
| Docs | `README.md` | References Stripe Checkout & Webhooks | Update after migration |

### 6.2 Separation into Two Independent Razorpay Integrations

The two payment flows have completely different lifecycles, entities, verification signatures, and webhook events — keep them strictly decoupled in separate services and controllers.

#### Integration A: One-Time Client Invoice Payments
- **Critical SaaS Design Decision (Tenant Settlement):**
  - *Option 1 — BYO Razorpay Keys per Freelancer (Recommended for MVP speed & zero payout liability):* Each freelancer configures their own `keyId` + encrypted `keySecret` + webhook secret in Settings (AES-256-GCM encrypted at rest). Payments settle directly into the freelancer's bank account with zero platform escrow/KYC overhead.
  - *Option 2 — FinVoicer Platform Account + Razorpay Route (Linked Accounts):* FinVoicer collects payments centrally and auto-transfers to onboarded freelancers (supports optional platform fee), but requires Razorpay Route approval, Linked Account KYC, and settlement tracking.
  - *Option 3 — Single Account (Dev/Demo Only):* Acceptable only for internal testing/single-merchant demo — NOT for real multi-tenant freelancers.
- **Recommended Backend Flow:**
  1. Generate cryptographically random `publicShareToken` on invoice (or when sending/sharing).
  2. Client opens public page `/pay/:token` (no login required) → views branded invoice preview.
  3. Server creates **Razorpay Order** (or **Payment Link** for email/SMS sharing):
     - Amount strictly computed **server-side** in smallest currency unit (`Math.round(remainingBalance * 100)` **including tax**; handle zero-decimal currencies properly).
     - `receipt: invoice.invoiceNumber`, `notes: { invoiceId, userId, purpose: 'invoice_payment' }`.
  4. Client completes payment via Razorpay Checkout.js (or Payment Link).
  5. **Primary Verification:** Server verifies `HMAC_SHA256(razorpay_order_id + "|" + razorpay_payment_id, keySecret)` using `crypto.timingSafeEqual()`.
  6. **Webhook Authority (async safety net):** Verify `X-Razorpay-Signature` header against raw request body buffer. Handle: `payment.captured`, `payment.failed`, `payment_link.paid`, `refund.processed`.
  7. Atomically record `Payment` document, mark `Invoice.status = 'Paid'` / `paidAt` / `amountPaid`, and email payment receipt to client + notification to freelancer.

#### Integration B: Recurring FinVoicer SaaS Subscriptions
- **Merchant Account:** FinVoicer's own Razorpay merchant account (strictly separate from client invoice keys).
- **Dashboard Setup:** Create Razorpay Plans (e.g., `Pro Monthly` INR, `Pro Annual` INR) and store plan IDs in env (`RAZORPAY_PRO_MONTHLY_PLAN_ID`, `RAZORPAY_PRO_ANNUAL_PLAN_ID`).
- **Recommended Backend Flow:**
  1. `POST /api/subscription/create`: Ensure Razorpay Customer (`razorpayCustomerId`) exists; call `razorpay.subscriptions.create({ plan_id, customer_notify: 1, total_count, notes: { userId, purpose: 'saas_subscription' } })`.
  2. Save `razorpaySubscriptionId` with initial status `created` (do **not** grant Pro access yet!).
  3. Frontend opens **Razorpay Checkout.js** modal with `subscription_id`.
  4. `POST /api/subscription/verify`: Verify `HMAC_SHA256(razorpay_payment_id + "|" + razorpay_subscription_id, RAZORPAY_KEY_SECRET)` with `crypto.timingSafeEqual()`. Optionally fetch subscription status from Razorpay API before unlocking.
  5. **Webhook Authority (`X-Razorpay-Signature` on raw body):**
     - `subscription.authenticated` → record mandate authorized.
     - `subscription.activated` / `subscription.charged` → set `active`/`pro`, update `currentPeriodStart`, `currentPeriodEnd`, log billing receipt.
     - `subscription.pending` / `subscription.halted` → mark `past_due`/`halted` (grace period banner before downgrade).
     - `subscription.cancelled` / `subscription.completed` / `subscription.expired` → revert to `free` at period end.
     - `subscription.paused` / `subscription.resumed` → sync state.
  6. `POST /api/subscription/cancel`: Call `razorpay.subscriptions.cancel(id, { cancel_at_cycle_end: 1 })` so Pro users keep access until the paid cycle ends.

#### New Environment Variable Names (Target)
- `RAZORPAY_KEY_ID` (server + exposed via backend response or `VITE_RAZORPAY_KEY_ID` public key only)
- `RAZORPAY_KEY_SECRET` (server only — never sent to frontend)
- `RAZORPAY_WEBHOOK_SECRET` (separate webhook secret for subscriptions vs invoice payments recommended: `RAZORPAY_SUBSCRIPTION_WEBHOOK_SECRET`, `RAZORPAY_PAYMENT_WEBHOOK_SECRET`)
- `RAZORPAY_PRO_MONTHLY_PLAN_ID`
- `RAZORPAY_PRO_ANNUAL_PLAN_ID`
- `TENANT_SECRET_ENCRYPTION_KEY` (only if Option 1 BYO Razorpay keys per tenant)

> **Key Migration Detail:** Mount webhook route(s) with `express.raw({ type: 'application/json' })` **before** `express.json()` and **outside** the `/api` IP rate limiter, then parse JSON after verifying `X-Razorpay-Signature` with `crypto.timingSafeEqual()`. Persist `x-razorpay-event-id` in `WebhookEvent` for idempotency.

---

## 7. Recommended FinVoicer 2.0 Architecture

```mermaid
flowchart TB
    subgraph FE["Frontend — Vercel (React + Vite + Tailwind v4)"]
        PUB["Public Routes\nLanding | Pricing | Login | Register | Public Invoice Pay (/pay/:token)"]
        APP["Authenticated App Shell (Sidebar + Topbar + Mobile Nav)\nDashboard | Invoices | Invoice Detail/Preview | Clients | Payments | Billing | Settings"]
        STATE["State & UX Layer\nAuthContext (Bearer + Refresh / HttpOnly) | Toast System | Error Boundary | Modal System | API Client (401 interceptor)"]
        PUB & APP --> STATE
    end

    subgraph BE["Backend — Render (Node.js + Express)"]
        MW["Middleware Stack\ntrust proxy -> helmet -> cors -> raw Webhook Router -> express.json(limit) -> mongoSanitize -> rateLimiters (auth/api/comms)"]
        AUTH["Auth & Profile Service\n(JWT + DB status/role check, Zod validation, password reset)"]
        CORE["Core SaaS API\nDashboard Aggregations | Clients | Invoices | Settings | Public Invoices"]
        PAY["Invoice Payment Service\n(Razorpay Orders / Links + Verify + Refunds)"]
        SUB["Subscription Service\n(Razorpay Subscriptions + Plan Guard + Cancel/Portal)"]
        WH["Webhook Controller\n(HMAC raw-body verify + WebhookEvent idempotency)"]
        DOC["Server Document & Comms Services\nServer PDF Generator | SendGrid (HTML+Text+PDF) | Twilio SMS (quota-gated)"]
        MW --> AUTH & CORE & PAY & SUB & WH
        CORE --> DOC & PAY
        PAY & SUB & WH --> DB
    end

    DB[("MongoDB Atlas\nUser | BusinessProfile | Client | Invoice | Payment | SubscriptionEvent | WebhookEvent")]
    FE --> BE
    PAY & SUB --> RZP["Razorpay API"]
    RZP -.->|"Signed Webhooks"| WH
    DOC --> SG["SendGrid"] & TW["Twilio"]
```

### Key Architectural Upgrades for v2.0
- **Validation & Security Layer:** Introduce `zod` (or `joi`) schemas for every route; move `express-mongo-sanitize` after `express.json()`; add `express-rate-limit` profiles per route class; set `app.set('trust proxy', 1)`; validate `JWT_SECRET` at boot; add strict field whitelisting on all `POST`/`PUT`/`PATCH` routes; enforce `ObjectId.isValid()`.
- **Plan Enforcement Middleware:** Replace stale JWT checks with a `requirePlan('pro')` / `checkInvoiceQuota()` middleware that reads authoritative user subscription state from MongoDB (with optional short TTL cache) and tracks quota via an atomic counter/event log so deleting invoices cannot bypass limits.
- **Business Profile & Branding:** Dedicated `BusinessProfile` fields on `User` (or separate collection): company name, logo URL, address, phone, GSTIN/tax ID, bank/UPI details, default currency (`INR` default), default tax rate/label, invoice number prefix + atomic sequential counter (`INV-2026-0001`), and footer terms.
- **Dedicated Collections:** Add `Payment`, `WebhookEvent`, and `InvoiceActivity` (sent/viewed/paid audit trail) plus compound indexes (`{ user: 1, invoiceNumber: 1 }` unique, `{ user: 1, email: 1 }` unique on `Client`, `{ user: 1, createdAt: -1 }`, `{ razorpaySubscriptionId: 1 }`).
- **Server-Side PDF Generation:** Move PDF generation to backend (`pdfkit` or `pdf-lib`) so emailed invoices attach real PDFs, public links serve downloadable PDFs, and frontend preview matches downloaded output 1:1.
- **Frontend Foundation:** Load `Inter` font, build reusable UI primitives (`Button`, `Input`, `Modal`, `Toast`, `ConfirmDialog`, `StatusBadge`, `EmptyState`, `Skeleton`, `DataTable`), add route-level code splitting (`React.lazy`), add mobile top bar + card views, and replace all `alert()` / `window.confirm()` calls.
- **Standardized Error & API Contract:** Uniform `{ success, data, error: { code, message, fields } }` response structure across all endpoints.

---

## 8. Prioritized Implementation Roadmap

| Phase | Scope | Priority | Key Deliverables |
|---|---|---|---|
| **Phase 1: Security & Correctness Foundation** | Hardening existing backend before new features | P0 (Blocker) | Fix `mongoSanitize()` order; add `trust proxy`; whitelist `PUT /api/invoices/:id` fields; fix Pro plan DB check; compound-index `invoiceNumber` & `Client.email`; add `ObjectId.isValid()` + `zod` validation; mask caught 500 errors; escape email HTML; add per-route rate limits; add `.env.example` & startup env check; remove/fix `manual_upgrade.js` |
| **Phase 2: Data Model & Settings / Business Profile** | Multi-tenant SaaS readiness | P0 | Expand `User` / `BusinessProfile`, `Client` (soft delete/delete guard, GSTIN, company), `Invoice` (sequential counter, `issueDate`, `taxLabel`, `discount`, `publicShareToken`, payment fields), create `Payment` & `WebhookEvent` collections + indexes; build `/settings` page & profile API |
| **Phase 3: Razorpay Migration (Dual Integration)** | Replace Stripe completely | P0 | Remove Stripe SDK/routes; implement Subscription Service (`/create`, `/verify`, `/cancel`, webhook w/ HMAC + idempotency); implement Invoice Payment Service (Orders/Payment Links, public `/pay/:token` page, verify, webhook, receipt emails); build `/payments` ledger & updated `/subscription` page; decide Option 1 (BYO keys) vs Option 2 (Route) |
| **Phase 4: Core Product Polish & Missing Pages** | Client-ready UX | P1 | Public landing page; authenticated `/dashboard` with currency-aware MongoDB aggregations & charts; Invoice Detail/Preview page (`/invoices/:id`); Invoice Edit (`/invoices/edit/:id`); currency selector + inline client creation in `InvoiceForm`; working Invoice filters, sorting, pagination; Client Detail page; toast/confirm UI system; server-side PDF + email attachments; overdue status automation |
| **Phase 5: UI/UX & Mobile Modernization** | Design system & responsiveness | P1 | Load Inter font; cohesive FinVoicer brand identity; redesign Login/Register (remove dark gradient clash, add password toggle, forgot password flow); mobile top bar + card views + safe-area padding + accessible touch targets; empty/loading/error skeletons everywhere; clean unused files/deps |
| **Phase 6: Testing, Observability & Deployment** | Production confidence | P2 | Automated API integration tests (auth, IDOR, mass assignment, quota, Razorpay HMAC signature verification); Playwright E2E smoke tests; structured logging (`pino`) + error tracking (Sentry); health/readiness endpoint `/api/health`; Vercel/Render deployment verification & migration runbook |

---

## 9. Risks & Compatibility Considerations

1. **Existing MongoDB Records Compatibility:**
   - Existing `Invoice` docs lack `paymentStatus`, `amountPaid`, `publicShareToken`, and `taxLabel` — apply safe defaults in Mongoose schemas and write an idempotent backfill script (only when approved).
   - Converting `invoiceNumber` from globally `unique: true` to compound `{ user: 1, invoiceNumber: 1 }` requires **explicitly dropping the old `invoiceNumber_1` index** in MongoDB Atlas; Mongoose `syncIndexes()` will otherwise not fix conflicts cleanly if duplicates exist.
   - Existing `User` docs have `stripeCustomerId`/`subscriptionId` — keep them temporarily as nullable/deprecated during migration cutover so existing Pro records are not silently downgraded.
2. **Express 4 vs. `express-mongo-sanitize`:**
   - Commit `efbaf5b` downgraded Express to v4 specifically because `express-mongo-sanitize` mutates read-only `req.query` in Express 5. Keep Express 4 (or replace `express-mongo-sanitize` with explicit Zod validation + `mongo-sanitize` value helper before upgrading Express).
3. **Mongoose 9 Behavior:**
   - `server/package.json` uses Mongoose `^9.1.5` (very recent major version). Verify any middleware hooks, `findOneAndUpdate` return options (`returnDocument: 'after'` vs `new: true` deprecation warnings), and index sync options before expanding models.
4. **Razorpay Multi-Tenant Settlement Compliance (India):**
   - Collecting payments for third-party freelancers into a single Razorpay account violates marketplace/aggregator guidelines in India unless onboarded on **Razorpay Route** (with Linked Accounts & KYC). Validate Option 1 (BYO Razorpay keys per tenant) vs. Option 2 (Route) **before** writing Phase 3 code.
5. **Razorpay Currency & International Payments:**
   - Razorpay's primary currency is INR; accepting USD/EUR/GBP requires international payment activation on the merchant account. Also ensure smallest-unit multiplier handles zero-decimal currencies (e.g., JPY) accurately and never sends tax-excluded totals.
6. **Webhook Raw Body Parsing on Express:**
   - Mounting `express.json()` globally before the webhook route breaks HMAC signature verification (JSON re-serialization alters whitespace/key order). Webhook route must use `express.raw({ type: 'application/json' })` **first** in middleware order.
7. **Render Cold Starts & Ephemeral Filesystem:**
   - Render free/starter instances spin down after inactivity (15–50s cold starts) and can drop or timeout webhooks if not kept warm or configured with appropriate plan tier. Generate PDFs in memory buffers (never write to local disk) and configure client Axios timeouts + retry UX.
   - User-uploaded logos (company/client) **must** go to object storage (Cloudinary / S3 / Cloudflare R2), never local server disk.
8. **SendGrid Domain Verification & Twilio Trial Restrictions:**
   - Ensure SPF/DKIM domain authentication is configured for `EMAIL_FROM` to avoid spam folders.
   - Twilio trial accounts only send to verified numbers and require valid E.164 formatting + Indian DLT registration for domestic Indian SMS delivery (huge operational gotcha if targeting Indian freelancers!).
9. **Auth Token Migration:**
   - Switching from `localStorage` + `x-auth-token` to `HttpOnly; Secure; SameSite=None` cookies across Vercel + Render requires matching cross-site cookie rules, CSRF protection, and updated CORS config. Alternatively, staying with `Authorization: Bearer` header + short-lived access token + refresh cookie simplifies transition while improving standards compliance.
10. **Strict Test Coverage Gap:**
    - Zero automated tests exist today. Refactoring `invoiceRoutes.js`, auth middleware, and payment webhooks without integration tests risks regressions in multi-tenant isolation. Write security & webhook tests alongside Phase 1 and Phase 3.

---

*End of Phase 0 Read-Only Audit Report.*
