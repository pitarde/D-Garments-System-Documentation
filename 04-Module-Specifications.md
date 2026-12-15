# 04 – Module Specifications
Status: DRAFT v0.1 (2026-12-15). Modules are the Agile units; each is built, tested by Ken in VS Code, then accepted.

## M1 – Accounts, Login and Profiles
- **Users:** Super Admin (manage), all (login).
- **Inputs:** name, username, role, worker type, job role, payment preference, initial PIN.
- **Process:** create account in Supabase Auth + `profiles`; 6-digit PIN login; account switcher on shared devices; PIN reset by Super Admin; deactivate instead of delete.
- **Outputs:** active accounts, session per account.

## M2 – Garments, Operations and Price List
- **Users:** Super Admin (edit), Admin (view).
- **Inputs:** garment, operations in order, unit (piece/dozen), rate, effective date.
- **Process:** versioned rates; seed first garment Uniform – Polo Straight with its 14 operations (prices to come).
- **Outputs:** catalog used by entry screens, rate history.

## M3 – Output Entry and Review (Inside)
- **Users:** Inside employee (entry), Admin (review).
- **Inputs:** garment, operation, date, quantity.
- **Process:** Pending → Approved/Rejected; rate and amount fixed on approval; employee edits only while Pending; Admin entry/correction auto-approved with audit log.
- **Outputs:** approved entries ready for payroll; employee earnings view.

## M4 – Outside Work and Delivery Verification
- **Users:** Outside employee, Admin.
- **Inputs:** input received, output done, verified quantity, dozens.
- **Process:** outside interface; Admin verifies on delivery; dozen handling for Trimmer/Folder; difference display.
- **Outputs:** verified entries ready for payroll.

## M5 – Payroll, Early Payout and Payments
- **Users:** Admin (manage), Employee (request, view), Super Admin (view).
- **Inputs:** approved unpaid entries, payout requests, payment details.
- **Process:** weekly payroll Mon–Sun with Sunday payday; early payout pays all approved unpaid output; entries locked to payroll once; record payment (cash/GCash); adjustments for corrections.
- **Outputs:** payslips, payment history, payroll totals.

## M6 – Analytics and Reports
- **Users:** Admin (production analytics), Super Admin (oversight analytics).
- **Process:** aggregations by employee, operation, garment, period; export PDF/Excel.
- **Outputs:** dashboards and files. **[TBC: exact charts and report list with Ken and Dina]**

## M7 – Administration and Audit
- **Users:** Super Admin, Admin.
- **Process:** audit trail view, data monitoring (sync failures, inactive accounts), system settings (payday, language defaults).
- **Outputs:** audit lists, monitoring screens.

## Cross-cutting
- **Offline sync** (Drift + outbox) and **localization** (English/Filipino) are built into every module from M1.

## Suggested Build Order (Agile sprints)
| Sprint | Content |
|---|---|
| 0 | Supabase project, Flutter project, CI-free dev setup, theme, i18n, auth skeleton |
| 1 | M1 Accounts and login (PIN, account switching) |
| 2 | M2 Price list and catalog |
| 3 | M3 Inside entry and review (with offline sync) |
| 4 | M4 Outside work and delivery |
| 5 | M5 Payroll and payments |
| 6 | M6 Analytics and exports |
| 7 | M7 Admin/audit, hardening, user acceptance |
