# 03 – System Design
Status: DRAFT v0.1 (2026-12-15). Technology choices are proposals for Ken's approval.

## 1. Architecture
```
 Android app (Flutter)                Web portal (Flutter Web)
 Employee / Admin                     Super Admin (Ken)
   |  local SQLite (offline)            |
   |  sync queue                        |
   +-----------------+------------------+
                     |  HTTPS
              Supabase (Ken's account)
   Auth  |  Postgres + Row Level Security  |  Edge Functions  |  Storage
```
### Technology choices (proposed)
| Area | Choice | Reason |
|---|---|---|
| App + portal | Flutter (one codebase, Android app + web) | Already decided; shared models and logic. |
| Backend | Supabase (Postgres, Auth, RLS, Edge Functions) | Already decided; Ken manages. |
| State management | Riverpod | Testable, common in Flutter. |
| Local storage (offline) | SQLite via Drift | Reliable queries and a sync outbox. |
| Localization | Flutter `intl` / ARB files (en, fil) | Built-in. |
| Exports | PDF and Excel generated in app/portal (packages `pdf`, `excel`) | No server cost. |
| Environments | One Supabase project during development and testing; data is wiped before launch for a clean start (confirmed 2026-12-15). Note: free projects pause after a period of inactivity, and security rules must be in place from the start because real data comes later. | Simple; avoids managing two projects. |

### Project layout (created in Sprint 0, 2026-12-15)
Flutter 3.50 project `d_garments` in the repo root (same folder as these docs), platforms Android + web. Material and Cupertino widgets come from the `material_ui` / `cupertino_ui` packages. Supabase URL and publishable key are passed at build time from a git-ignored `env.json` (`--dart-define-from-file=env.json`); the secret key is never used in the app.
Single Flutter project with feature folders (`auth`, `catalog`, `output`, `outside`, `payroll`, `analytics`, `admin`), shared `core` (database, sync, i18n, theme). Role decides which UI loads: Employee-Inside, Employee-Outside, Admin, Super Admin.

## 2. Offline and Sync Design
- Every new entry gets a client-generated UUID, stored locally with `sync_status` (pending/synced/failed).
- A background sync pushes pending entries when online; the server upserts by that UUID, so retries never duplicate.
- The server is the source of truth for approvals, rates and payroll; the app pulls updates.
- The rate is **not** trusted from the client: the server computes the rate and amount at approval time.
- Conflict rule: employee edits allowed only while Pending; Admin actions win. **[A]**
- Logout on a shared device requires all of that account's pending entries to be synced first (or a warning); local data of that account is then removed.

## 3. User Workflows

### 3.1 Inside employee records output
```mermaid
sequenceDiagram
  Employee->>App: Login (PIN)
  Employee->>App: Choose garment, operation, date, quantity
  App->>Local DB: Save entry (Pending)
  App-->>Supabase: Sync when online
  Admin->>App: Review pending entries
  Admin->>Supabase: Approve (rate + amount fixed) or Reject (reason)
  Employee->>App: See status and earnings
```

### 3.2 Outside worker and delivery
1. Outside worker logs **input** received and **output** completed in the app.
2. Delivery boy carries work between worker and workshop.
3. Admin counts pieces on delivery and enters the **verified quantity**; the entry becomes Approved with that quantity.
4. For per-dozen roles Admin makes dozens from loose pieces; only whole dozens are paid.
5. Worker sees verified quantity and earnings.

### 3.3 Weekly payroll and early payout
```mermaid
flowchart TD
  A[Approved unpaid entries] --> B{Payout type}
  B -->|Sunday weekly| C[Admin generates weekly payroll Mon-Sun]
  B -->|Employee requests early| D[Request sent] --> E[Admin sets/approves date] --> F[Pay ALL approved unpaid output]
  C --> G[Payroll lines locked to entries]
  F --> G
  G --> H[Admin pays by Cash/GCash and records payment]
  H --> I[Employee sees payslip + payment]
```

### 3.4 Price change
Super Admin sets a new rate with an effective date. Approvals after that use the rate valid on the entry's work date. Past priced entries are untouched.

### 3.5 Admin entry/correction
Admin selects employee, enters or corrects output; saved as Approved, `entered_by = admin`, audit log records old/new values. Paid entries cannot be edited; use an adjustment.

## 4. Use Cases (summary)
| ID | Actor | Use case |
|---|---|---|
| UC-1 | Super Admin | Create/manage accounts, reset PIN |
| UC-2 | Super Admin | Manage garments, operations, rates |
| UC-3 | Employee | Log in, switch account |
| UC-4 | Employee | Record output |
| UC-5 | Outside employee | Record input and output |
| UC-6 | Admin | Approve/reject entries |
| UC-7 | Admin | Verify delivered work (outside) |
| UC-8 | Admin | Enter/correct output for employee |
| UC-9 | Employee | Request early payout |
| UC-10 | Admin | Handle early payout, generate payroll, record payment |
| UC-11 | Employee | View earnings and payslips |
| UC-12 | Admin / Super Admin | View analytics and export PDF/Excel |
| UC-13 | Super Admin | View audit trail and data monitoring |

## 5. Screens (wireframe list; sketches come per module)
- **Employee (Inside):** PIN login/account switcher, Home (today + week earnings), Add output, My entries, Earnings/payslips, Request payout, Settings (language).
- **Employee (Outside):** Login, Home, Log input received, Log output done, Delivery status, Earnings, Request payout.
- **Admin:** Dashboard, Pending review, Verify delivery, Enter output for employee, Employees (view), Payroll (week, early), Payout requests, Payments, Admin analytics, Audit log (own).
- **Super Admin (web):** Dashboard analytics, Accounts, Garments & operations, Price list with history, Reports/export, Data monitor, Audit trail.

## 6. Data Model (Postgres)
```mermaid
erDiagram
  profiles ||--o{ output_entries : records
  garments ||--o{ operations : has
  operations ||--o{ operation_rates : priced_by
  operations ||--o{ output_entries : for
  profiles ||--o{ payout_requests : makes
  profiles ||--o{ payrolls : paid_in
  payrolls ||--o{ payroll_items : contains
  output_entries ||--o| payroll_items : paid_once
  payrolls ||--o{ payments : settled_by
  profiles ||--o{ audit_logs : acts
```
| Table | Key columns |
|---|---|
| `profiles` | id (= auth user), username, full_name, role (employee/admin/super_admin), worker_type (inside/outside), job_role_id, payment_pref (cash/gcash), gcash_no, language, is_active |
| `job_roles` | id, name (Sewer, Trimmer, Folder…), default pay_unit |
| `garments` | id, name (Polo Straight…), is_active |
| `operations` | id, garment_id, name, sequence, pay_unit (piece/dozen), is_active |
| `job_role_operations` | job_role_id, operation_id (operations available to that job role; set by Admin) |
| `operation_rates` | id, operation_id, rate, effective_from, created_by, created_at |
| `output_entries` | id (client UUID), employee_id, operation_id, work_date, input_qty (outside), logged_qty, verified_qty (only set when Admin corrects a wrong count), status (pending/approved/rejected), entered_by, approved_by, approved_at, reject_reason, rate_applied, amount, created_at, updated_at |
| `payout_requests` | id, employee_id, requested_at, requested_date, status (pending/approved/declined/completed), handled_by, payroll_id |
| `payrolls` | id, employee_id, type (weekly/early), period_start, period_end, total_amount, status (draft/finalized/paid), created_by |
| `payroll_items` | payroll_id, entry_id **UNIQUE** (guarantees paid once), amount |
| `payments` | id, payroll_id, amount, method (cash/gcash), paid_at, reference, recorded_by |
| `adjustments` | id, employee_id, entry_id, amount (±), reason, created_by |
| `audit_logs` | id, actor_id, action, table_name, record_id, old_data, new_data, at |

Rate rule: `rate_applied` = latest `operation_rates.rate` with `effective_from <= work_date`; amount = verified/approved qty × rate_applied.

Future-proofing: `output_entries` may later get an optional `boss_ref`/`order_ref` without redesign.

## 7. Integrations
None now. GCash/bank payments are recorded manually. Future: unified system with the Bosses, push notifications.
