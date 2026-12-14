# LYR Connect

A complete, mobile-first financing workflow prototype for the LYR Group of Companies, built with **Expo (SDK 58)**, **React Native**, **TypeScript**, **Expo Router**, and **Supabase-ready SQL**.

> **Disclaimer:** This is an independent prototype. It is not authorized, endorsed, or operated by LYR, and it is **not connected to official LYR records, payment systems, or customer data**. Every account, product, price, application, and payment in the app is sample data stored locally on the device.

---

## What is included

Four role workspaces with automatic sign-in redirects and role-guarded routes:

| Role | Workspace |
| --- | --- |
| **Customer** | Browse catalog, apply in a 4-step wizard, upload documents with camera/files, track application status, monitor simulated payment schedules, notifications, support/FAQ, transaction history. |
| **Agent** | Dashboard, consent-based customer registration and search, assisted applications, document checklist/uploads, application monitoring, follow-ups, product availability, sales & commission tracking. |
| **Employee** | Branch dashboard, application review, document verification, status decisions, customer records, inventory visibility, transaction/payment recording, inquiries, tasks, activity log. |
| **Administrator** | Executive dashboard with charts, user/role/permission management, company-wide applications, product & inventory management, reports with CSV export, audit logs, system settings. |

### Demo accounts

All demo passwords are `Demo1234`.

| Workspace | Email | Name |
| --- | --- | --- |
| Customer | `customer@lyrconnect.ph` | Maria Clara D. Santos |
| Agent | `agent@lyrconnect.ph` | Angelo M. Reyes |
| Employee | `employee@lyrconnect.ph` | Bea T. Dela Cruz |
| Administrator | `admin@lyrconnect.ph` | Lorenzo Y. Rivera |
| Limited administrator | `diana@lyrconnect.ph` | Diana F. Cruz |

The login screen also offers one-tap demo sign-in buttons.

**Limited administrator:** Diana has only `manage_users` and `manage_inventory`. Use her account to verify that financial totals, audit logs, settings, and payment data are hidden or read-only.

**Forgot password:** simulated locally. The demo reset code is **`246810`**.

---

## Getting started

Requirements: Node.js 20+, npm, and the Expo Go app on a phone (or an Android/iOS simulator).

```bash
npm install
npx expo start
```

Scan the QR code with Expo Go. All native modules used here are included in Expo Go (camera, image picker, document picker, clipboard, AsyncStorage).

Useful commands:

```bash
npm run typecheck     # npx tsc --noEmit
npm run lint          # npx expo lint
npx expo-doctor       # dependency/config health check
npx expo install --fix
```

The app persists data with AsyncStorage under the key `lyr-connect:data:v1`. To restore the original sample data, sign in as a full administrator and use **Settings → Reset demo data**, or clear the app's storage.

---

## Project structure

```
src/
  app/                     Expo Router routes
    login.tsx, register.tsx, forgot-password.tsx
    customer/              Customer stack + (tabs)
    agent/                 Agent stack + (tabs)
    employee/              Employee stack + (tabs)
    admin/                 Admin stack + (tabs)
  components/              UI kit, cards, charts, RoleGuard, badges
  data/seed.ts             Branches, products, users, applications, payments…
  lib/                     Formatting, status metadata, validation, storage
  store/AppProvider.tsx    Session + all business actions
  store/selectors.ts       Derived metrics and lookups
  theme/index.ts           Colors, spacing, typography, shadows
  types/index.ts           Domain model shared by the app and SQL schema
supabase/schema.sql        Postgres tables, indexes, triggers, RLS, storage
```

Routes use explicit role folders with nested `(tabs)` groups to avoid path collisions. Each role has its own tab bar; secondary screens are stack routes inside the role folder.

### Tab layout

- **Customer:** Home · Products · My Applications · Transactions · Profile
- **Agent:** Dashboard · Customers · Applications · Sales · Profile
- **Employee:** Dashboard · Applications · Tasks · Transactions · Profile
- **Admin:** Dashboard · Users · Applications · Inventory · Reports

**Admin deviation:** the brief lists Settings as a sixth tab. The implemented admin bar uses five tabs for thumb-friendly spacing, with **Settings** reachable from the dashboard gear icon. All admin functions are still present.

---

## Business rules enforced in the demo

- **Consent before assistance:** agents can only register/search customers they are assigned to, and every assisted application requires a recorded consent entry (`in_person`, `otp`, or `signature`).
- **Role-based access:** `RoleGuard` redirects users away from other role folders. Route pushes are typed as plain strings because typed routes are disabled.
- **Permission-based admin access:** financial figures require `view_financials`; audit logs require `view_audit`; settings changes require `manage_settings`; user changes require `manage_users`; inventory writes require `manage_inventory`.
- **Document gate:** an employee cannot approve an application until all required documents are verified. Missing/rejected documents block the decision.
- **Branch scoping:** employees only see applications, transactions, inventory, and inquiries for their assigned branch.
- **Approval creates the ledger:** approving an application creates the transaction and amortization schedule. Recording payments updates totals, completes the transaction at zero balance, writes notifications, and appends audit logs.
- **No self-service privilege escalation:** the admin UI blocks changing your own role, status, or permissions. The SQL schema also enforces this with a trigger.
- **Payment references:** non-cash payments require a reference number in the employee UI.
- **Auditability:** status changes, verification decisions, stock changes, user changes, settings changes, and payments append activity logs.

Sample business rules are executable code in `src/store/AppProvider.tsx`. The **store is the only place that mutates data**, so its actions are the seam to replace with Supabase queries/Edge Functions later.

---

## Security approach

This prototype runs entirely on-device, so some production controls are necessarily simulated:

| Concern | Demo implementation | Production recommendation |
| --- | --- | --- |
| Passwords | SHA-256 + per-account salt via `expo-crypto`, never stored in plain text | Supabase Auth (bcrypt/Argon2 managed by GoTrue) |
| Sessions | Local `session` record in AsyncStorage | Supabase Auth session + refresh tokens |
| Authorization | UI guards + permission checks in actions | Postgres RLS (included in `supabase/schema.sql`) |
| Documents | Local file URIs from the picker; no upload | Private Supabase Storage bucket with signed URLs |
| Payments | Sample ledger only; no gateway | Server-side payment intents and reconciliation |
| Audit logs | Local append-only array | Insert-only table; service-role writes only |
| Forgot password | Local reset code `246810` | Supabase email/OTP reset flow |

No secrets, service keys, or customer data are logged. The app never claims official LYR authorization.

---

## Supabase schema

`supabase/schema.sql` contains the backend design for:

`profiles`, `branches`, `products`, `inventory`, `agent_assignments`, `applications`, `customer_documents`, `transactions`, `payment_schedule`, `payments`, `notifications`, `customer_inquiries`, `inquiry_replies`, `tasks`, `activity_logs`, and `system_settings`.

It includes:

- Enum types, foreign keys, uniqueness, and non-negative money/stock constraints.
- Indexes for role, branch, status, due-date, unread notification, and audit queries.
- `updated_at` triggers, a new-auth-user → profile trigger, consent enforcement on assisted applications, self-privilege protection, a payment permission trigger, and transaction totals synchronized from recorded payments.
- RLS enabled on every table with role/branch/permission-aware policies.
- A private `customer-documents` storage bucket with path-based policies (`<customer_id>/<application_id>/<file>`).

To use it:

1. Create a Supabase project.
2. Run `supabase/schema.sql` in the SQL editor (fresh project recommended — policy creation is not idempotent).
3. Replace the AsyncStorage store actions with Supabase queries, keeping the same shapes from `src/types/index.ts`.
4. Create auth users, then insert matching `profiles` rows (or let the `handle_new_user` trigger create customers).

The seed dataset lives in `src/data/seed.ts` and is intentionally not included as SQL inserts.

---

## Verification status

Last checked in this repository:

```bash
npx tsc --noEmit   # passes
npx expo lint      # passes
```

All four role flows have real navigation, forms, filtering, status transitions, empty/loading/error/success states, and no placeholder buttons.

---

## Known prototype limits

- Data is local to one device; there is no multi-device sync or real backend.
- Payments, receipts, reminders, and password reset are simulated.
- Product images are generated gradient art with category icons (offline-safe), not official product photography.
- Charts and analytics are computed from the seeded sample dataset, which is generated relative to the first launch date.
- Admin reporting exports CSV text to the clipboard rather than writing a file.
- PIN/biometric login, push notifications, and EAS build profiles are out of scope for this prototype.
