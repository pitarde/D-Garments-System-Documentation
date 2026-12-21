# 03 – System Design
Status: UPDATED 2026-12-21 to match the app and database as built.

## System Design
### System Architecture and Technology Choices
Three projects, each in its own folder and repository, share one Supabase project (Ken's account). The Android app is for employees and Dina. The web portal is for the Super Admin. The documentation lives in a third repository.

```
 Android app (Flutter)                 Web portal (React + Vite)
 Employees + Admin (Dina)              Super Admin (Ken)
   |  phone queue for offline work       |
   +----------------+--------------------+
                    |  HTTPS
              Supabase (one project)
   Login | Postgres + row-level security | Realtime | Edge Function (account emails)
```

| Area | Choice | Notes |
|---|---|---|
| Android app | Flutter 3.50 with Riverpod 3, `supabase_flutter`, `google_sign_in`, English and Filipino text files | Employees and Admin; Android only for now. |
| Web portal | React 19 + Vite 8 (plain JavaScript and CSS), `supabase-js`, tests with Vitest | Replaced the first Flutter web version on 2026-12-17. Hosted on Netlify (not deployed yet). |
| Backend | Supabase: Auth, Postgres with row-level security, Realtime, one Edge Function (`admin-accounts`) | Free tier. |
| Offline | A queue of actions kept on the phone plus the last server data | Drift was planned but not needed. |
| Emails | Supabase custom SMTP and the Edge Function, both through Ken's Gmail | Account-ready email and password code. |
| Live updates | Supabase Realtime channels | Follow the same access rules as reading. |
| Exports | PDF and Excel | Planned, not built yet. |
| Environment | One Supabase project; test data is wiped before launch | Database changes are migration files in the portal repository. |

### How the app talks to the database
- The apps **read** through two snapshot functions (`employee_snapshot`, `admin_snapshot`) that return everything a screen needs as one JSON answer, and listen to Realtime changes to reload it.
- The apps **write** only through checked server functions (for example `time_in`, `save_line`, `time_out`, `request_payment`, `admin_save_line`, `admin_mark_paid`). The functions enforce the rules, so a changed app cannot break them.
- Prices are never trusted from the app; the server finds the price for the style and operation.

### Offline and Sync
- Employees can time in, add, edit and delete lines, and time out without internet. Each action is saved in a queue on the phone with an id made by the phone, and the screen shows the server data plus the queued actions.
- When internet returns (or every 15 seconds while offline) the queue is sent in order. The ids make a retry safe, so nothing is added twice.
- An action the server refuses is dropped and the employee sees a short message.
- Offline time in and out use the phone's time and the day shows "Saved offline" to Dina.
- Requesting payment, logging out and all of Dina's changes need internet. Dina's app keeps showing the last data offline.
- A dark "You're offline" pill and short floating messages (toasts) appear just under the app bar.

### User Workflows
#### Workflow 1 – Sign-up and account creation
1. The worker opens the app and sends a sign-up request (name, Gmail, mobile, address, where he works, job role).
2. The Super Admin reviews it in the portal: approve (the name may be edited if already taken), or decline with a reason.
3. On approval the server creates the account and emails the worker his Gmail and a temporary password (also shown once to Ken).
4. The worker logs in, must set a new password, and the app opens his screens.
5. A declined worker sees the reason and can apply again after Ken deletes the declined request.

#### Workflow 2 – Login
1. The login screen takes Gmail and password, or Google sign-in with the registered Gmail.
2. A Gmail that is not registered or an account that was deactivated shows a short pop-up.
3. The app stays signed in. After 15 days unused it logs out by itself. Log out needs internet.
4. Forgot password: enter the Gmail, receive a code by email, set a new password.

#### Workflow 3 – Daily recording (employee)
1. **Time in** starts today's work day.
2. **Add output:** choose a style, then an operation (only those of the employee's job role), then the pieces. The same style and operation again adds to the same line. Lines can be edited or deleted until time out.
3. **Time out:** a summary shows the total pieces; with no pieces a reason is required. The day is saved and locked as **Recorded**.
4. Your Output shows each day with its amount, or "Rate pending" when an operation has no price.

#### Workflow 4 – Payment request and review
1. When the employee wants to be paid he presses **Request payment**. The app asks first, then sends all Recorded days as one request; the days become **Awaiting Dina**.
2. Dina sees the request in Requests. Opening it makes her the reviewer.
3. She checks each day and may change, delete or add lines. The employee gets a notice for each change.
4. **Mark as paid** records method (Cash or GCash), GCash number and note, and saves the date. The request and its days become **Paid** and move to the employee's History.
5. If something is wrong after payment, an admin edits the line; the payment total is adjusted and shows "Adjusted by".

#### Workflow 5 – Price change (planned)
The Super Admin sets a new price with an effective date in the portal. Existing lines keep the price valid on their work date. The screen for this is not built yet; prices were loaded by migration.

### Use Case Descriptions
| ID | Actor | Use case | Status |
|---|---|---|---|
| UC-1 | Worker | Send and follow a sign-up request | Built |
| UC-2 | Super Admin | Approve, decline and delete requests | Built |
| UC-3 | Super Admin | Create, edit, deactivate, delete accounts; new password | Built |
| UC-4 | Any user | Log in, forgot password, change password, log out | Built |
| UC-5 | Employee | Time in, add output, time out | Built |
| UC-6 | Employee | See output, earnings, notices | Built |
| UC-7 | Employee | Request payment | Built |
| UC-8 | Employee | See paid history | Built |
| UC-9 | Admin | Review a request and correct lines | Built |
| UC-10 | Admin | Mark a request paid; edit after paid | Built |
| UC-11 | Admin | Watch today's workers and employees | Built |
| UC-12 | Super Admin | Manage styles, operations, prices | Planned |
| UC-13 | Admin, Super Admin | Analytics | Planned |
| UC-14 | Admin, Super Admin | Reports and 3-weekly archive | Planned |
| UC-15 | Super Admin | Audit trail and data monitoring | Planned |

### Screen Layouts (as built)
Bottom navigation is shown only after login.
| User | Tabs and screens |
|---|---|
| Not signed in | Login (logo, Gmail, password, saved logins, Google), Sign up, Forgot password, sign-up request status. |
| Employee | **Record Input** · **Your Output** · **History** · **Profile**. Also: Add/Edit output form with searchable style and operation pickers, Time out and Request payment pop-ups, day details window, notices page, change password, forced password change. |
| Admin (Dina) | **Home** · **Requests** · **Employees** · **Profile**. Also: request review page, day window with line menu (Edit, Delete, Add missing line), Mark as paid pop-up, employee detail page. |
| Super Admin (portal) | Sign in, forgot and set-new-password views; side menu on wide screens or bottom bar on narrow ones: **Overview**, **Sign-up requests**, **Accounts**. |
Wireframe drafts came from GPT and are kept in `ChatGPT notes/`.

### Data Model
Main tables (Postgres). Apps cannot write to them directly.
| Table | Purpose and main fields |
|---|---|
| `profiles` | One per account: username, full name, Gmail, mobile, address, role (employee, admin, super admin), worker type (inside, outside), job role, payment method, GCash number, language, active, must change password, last seen, and a testing-only flag "allow time in again". |
| `registration_requests` | Sign-up requests: details, status (pending, approved, declined), decline reason, reviewer, a status token for the sender's phone. |
| `job_roles` | Sewer, Trimmer/Folder, All Around (the old Folder role is switched off). |
| `garments` | The styles (first: Polo Straight). |
| `operations` | Operations of a style, in order. |
| `job_role_operations` | Which operations each job role can record. |
| `operation_rates` | Price of an operation with an effective date. |
| `work_days` | One per employee per day: date, session number, status (recording, recorded, awaiting, paid), time in and out, zero-output reason, saved-offline flag, the request it belongs to. |
| `output_lines` | Lines of a day: operation, pieces, the original pieces and operation (if Dina changed them), added-in-review flag, removed marker. |
| `payment_requests` | Employee, requested time, status (awaiting, paid), reviewer, paid time, method, note, paid amount, adjusted by and when, previous amount. |
| `output_changes` | Every change by Dina (old and new values, who, when) and the employee's notice (read time). |
| `audit_logs` | Automatic log of changes to important tables. |
Replaced on 2026-12-19 (they were empty): `output_entries`, `payrolls`, `payroll_items`, `payout_requests`, `payments`, `adjustments`.

Rate rule: the price used is the latest rate of that operation whose effective date is on or before the work date. A line without a price is "rate pending" and blocks payment.

Status rules (database-enforced): recording and recorded days belong to no request; awaiting and paid days belong to a request; a request that is awaiting has no paid fields and a paid request has date, method and amount.

### Integrations and External Services
- **Supabase** (login, database, Realtime, Edge Function) – required, free tier.
- **Google Sign-In** – optional quick login for registered Gmails.
- **Gmail SMTP** (Ken's account, app password stored only in Supabase) – account and password-code emails.
- **Netlify** – portal hosting (free).
- Later: nothing external planned. GCash and cash payments are only recorded.
