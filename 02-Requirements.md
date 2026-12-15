# 02 – Requirements
Status: DRAFT v0.2 (2026-12-15). **[A]** = my assumption, please confirm. **[TBC]** = needs input.

## 1. User Roles and Permissions
Role list is final for now; more may be added later.

| Capability | Employee (Inside) | Employee (Outside) | Admin (Dina) | Super Admin (Ken) |
|---|---|---|---|---|
| Platform | Android app | Android app (different interface) | App | Web portal |
| Log in with 6-digit PIN, switch account on shared device | Yes | Yes | Yes | Yes (web login) |
| Record own output (choose operation, quantity) | Yes | Yes (input received + output done) | – | – |
| View own output, earnings, payment history | Yes | Yes | – | – |
| Request early payout | Yes | Yes | – | – |
| Approve / reject output entries | – | – | Yes | **No** (monitor only) |
| Count and verify delivered work (outside) | – | – | Yes | No |
| Enter / correct output for an employee | – | – | Yes (auto-approved, logged) | No |
| Manage payroll, record payments | – | – | Yes | View only |
| Manage early-payout requests | – | – | Yes | View only |
| Create and manage accounts (employees, admins) | – | – | – | Yes |
| Edit garments, operations, price list | – | – | View | Yes |
| Production analytics (output, employees, operations) | – | – | Yes (Admin analytics) | – |
| Business oversight analytics, data monitoring, reports | – | – | – | Yes (Super Admin analytics) |

Admin and Super Admin analytics are **separate dashboards**. **[TBC exact contents of each; see 04-Modules]**

## 2. Functional Requirements

### Accounts and profiles (Super Admin)
- FR-1 Super Admin creates, edits, deactivates employee and admin accounts, and resets PINs.
- FR-2 Employee profile: name, username, worker type (Inside/Outside), job role (e.g. Sewer, Trimmer, Folder), preferred payment method (Cash/GCash), GCash number (optional), language.
- FR-3 Login with username + 6-digit PIN. Several accounts can be used on one device with fast switching, each protected by its own PIN. Admin and Super Admin sign in with a stronger password instead of a 6-digit PIN. After 5 wrong attempts an account is locked for 15 minutes (Super Admin can unlock employee accounts sooner). **[Confirmed 2026-12-15]**
- FR-4 After logout, nothing of that account is accessible on the device (see 05-Security).

### Garments, operations, price list (Super Admin edits; Admin views)
- FR-5 Manage garment styles (first: Uniform – Polo Straight) and their ordered operations (14 for Polo Straight).
- FR-6 Each operation has one standard rate and a unit (per piece or per dozen). No skill or per-employee rates.
- FR-7 Price changes take effect from a chosen date; old entries keep the rate valid on their work date.
- FR-8 Operations are tied to the **job role** (e.g. Sewer, Trimmer, Folder). Admin decides which operations belong to each job role (inside vs outside); an employee sees and chooses only the operations of their job role. **[Confirmed 2026-12-15]**

### Output entry (Inside employees)
- FR-9 Employee picks a garment and operation from the fixed list and enters date and quantity of **good** pieces. No defect entry; employees physically separate defective pieces and only record good work.
- FR-10 Entry is Pending until Admin approves or rejects (reason required on reject).
- FR-11 Employee sees entry status and amount earned (rate × approved quantity).
- FR-12 Employee may edit or delete own entry only while Pending.

### Outside workers and delivery
- FR-13 Outside employee records **input** (pieces/work received) and **output** (pieces completed) per operation, using an interface designed for outside work.
- FR-14 A delivery boy physically carries input and output between the workshop and outside workers. The delivery boy is not a system user. **[A]**
- FR-15 On delivery, Admin checks the delivered work against the logged quantities. If they match, Admin approves the logged quantity. Only when a count is wrong (worker or Admin error) does Admin enter a corrected **verified quantity**, and that quantity is what is paid. The original and corrected quantities stay visible to Admin and the worker. **[Confirmed 2026-12-15: Admin's count prevails; the verified-quantity step is used only to fix errors]**
- FR-16 Per-dozen roles (Trimmer, Folder): workers record per dozen. Loose pieces that do not make a full dozen are separated; Admin combines them into dozens. A worker is paid only for dozens Admin has counted. Leftover loose pieces are not credited to any worker; Dina, as admin and owner, handles them. **[Confirmed 2026-12-15: whole dozens only]**

### Admin entry and review
- FR-17 Admin can enter or correct output on behalf of any employee (for example a worker without a phone, or an input error). These entries are auto-approved and recorded in the Admin's audit log (who, what, old/new value, when).
- FR-18 Employees without smartphones keep using the paper logbook; Admin enters their output.
- FR-19 Admin dashboard: pending entries, entries by employee/operation/date.

### Payroll and payments (Admin)
- FR-20 Payroll week runs **Monday to Sunday**; payday is **Sunday**.
- FR-21 Weekly payroll per employee = Σ (approved quantity × rate applicable on the work date).
- FR-22 Early payout: an employee requests it; Admin manages the request and the payout date. Early payout always pays **all** approved, not yet paid output of that employee; no custom amount.
- FR-22a The employee can see their early-payout request and its status (pending, approved with payout date, declined, paid). **[Confirmed 2026-12-15]**
- FR-23 Each approved entry can be paid exactly once. After an early payout the employee's earnings and output show 0; work done afterwards earns again and is paid on the next payout or on Sunday. **[Confirmed 2026-12-15]**
- FR-24 Admin records every payment: amount, date, method (Cash or GCash), note/reference. The system records payments; it does not send money.
- FR-25 Paid and locked entries cannot be changed. Mistakes are fixed with a correcting adjustment record applied in the next payout. **[Confirmed 2026-12-15]**
- FR-26 Employees view payslips (weekly or early) and payment history.

### Analytics and reports
- FR-27 Admin analytics (production): output per employee, operation, day/week; pending counts; payroll totals.
- FR-28 Super Admin analytics (oversight): overall output and payroll trends, active employees, data monitoring, audit trail views.
- FR-29 Reports exportable as **PDF and Excel**.
- FR-29a Analytics cover descriptive, diagnostic, predictive and prescriptive analysis. The specific dashboards and reports will be decided during development. **[Confirmed 2026-12-15]**
- FR-29b Every 3 weeks the system automatically saves a full report (Excel and PDF) of that period as an archive. Data is **not** deleted and screens do **not** reset; all data is kept in the database through the year so the business can learn from it. **[Confirmed 2026-12-15; where the files are stored is an assumption: Supabase Storage, downloadable by Admin and Super Admin]**

### Offline and language
- FR-30 App works offline: log entries, view cached data; syncs automatically when internet returns, without duplicates.
- FR-31 UI in **English and Filipino**, switchable per user.

## 3. Nonfunctional Requirements
- **Security:** role-based access enforced in the database; separate account access per PIN; audit logging (see 05).
- **Usability:** simple, big-button flows for non-technical users; entering one output in a few taps.
- **Performance:** ~31 users now; design for several times that.
- **Availability:** mobile app usable offline; web portal needs internet.
- **Devices:** Android phones for employees and Admin (Flutter keeps iOS possible later); modern desktop browsers for Super Admin.
- **Maintainability:** Ken maintains the system; use standard, documented tools; a single Supabase project is used during development and testing; its data is wiped before launch to start clean (confirmed 2026-12-15).

## 4. Business Rules
- BR-1 Only **approved/verified good** pieces are paid.
- BR-2 Defective pieces are separated by the employee and never entered or paid.
- BR-3 One standard rate per operation; no skill-based or employee-based rates.
- BR-4 Only Super Admin changes rates; changes never alter already-priced past entries.
- BR-5 Payroll week Mon–Sun, payday Sunday; early payout only on employee request and always pays all approved unpaid output.
- BR-6 Per-dozen operations are paid in whole dozens counted by Admin; leftover loose pieces are not credited to anyone (Dina handles them).
- BR-12 Data is retained in the database for the whole year and beyond (no automatic deletion or reset); a full Excel/PDF report is saved every 3 weeks.
- BR-13 After an early payout, the employee's earnings restart at 0 and new work is paid at the next payout.
- BR-7 Each entry is paid once (no double payment).
- BR-8 Admin-entered output is auto-approved and logged.
- BR-9 Super Admin does not approve, enter, or pay; monitoring and configuration only.
- BR-10 No deductions or bonuses now (future).
- BR-11 Output is tied to employee, date and operation only (no order/PO/boss field now).

## 5. Assumptions and Dependencies
- Supabase project under Ken's account; Ken maintains it.
- Price list for operations other than Polo Straight comes later; Polo Straight prices to be provided before testing payroll.
- Employees use Android phones; some share devices.
- The "Boss" (clients who give work to Dina) may be connected in a future unified system; design keeps room for a reference field.

## 6. Open Items
See `SECOND_BRAIN.md` – Open Questions.
