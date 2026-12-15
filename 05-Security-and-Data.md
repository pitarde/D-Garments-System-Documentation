# 05 – Security and Data Management
Status: DRAFT v0.1 (2026-12-15).

## 1. Login and Account Recovery
- Login: username + **6-digit PIN** (mapped to a Supabase Auth account behind the scenes).
- Risk: 6 digits is weak on its own. Mitigations: failed-attempt lockout and rate limiting; PIN checked server-side; Super Admin and Admin should use a stronger password on the web portal **[TBC: Ken to decide]**.
- Recovery: employee asks Super Admin to reset PIN; forced PIN change at next login. No self-service email recovery for employees.
- Super Admin recovery: Supabase account of Ken is the root of trust; keep it secured with strong password and 2FA.

## 2. Role-Based Access (enforced by Supabase Row Level Security)
- Employee: read/write only own entries (write while Pending); read own payroll/payments and operations/rates.
- Admin: read all employees' entries and payroll; approve/reject/enter output; manage payroll and payments; cannot edit rates or accounts.
- Super Admin: manage accounts, catalog and rates; read-only on production data; cannot approve, enter output, or pay.
- All rules live in the database, not only the UI, so a modified app cannot bypass them.

## 3. Shared-Device Separation
- Each account has its own PIN; knowing another's username is not enough.
- Local offline data is stored per account; logging out removes that account's session and local data after unsynced entries are synced (warn if not possible).
- Switching accounts always requires the target account's PIN.

## 4. Audit History and Corrections
- `audit_logs` record who changed what and when (old and new values) for: approvals, rejections, Admin-entered/edited output, rate changes, account changes, payouts, payments, adjustments.
- Admin's changes appear in the Admin's audit log; Super Admin can view all.
- Paid entries are locked; corrections use adjustment records. Audit rows cannot be edited or deleted by app users.
- Soft-delete / deactivate instead of hard delete for accounts and catalog items.

## 5. Data Privacy and Retention
- Data stored: names, usernames, payment preference, GCash number (optional), output and payment records.
- Collect only what's needed; access limited by role; no data shared with third parties.
- Payroll and payment records retained long-term **[TBC retention period, e.g. 5+ years]**.
- Transport over HTTPS; secrets (service keys) never shipped in the app; only the public anon key is used with RLS.

## 6. Backup and Recovery
- Supabase automatic backups depend on plan; the free tier has none usable for restore **[TBC: consider Pro plan or scheduled exports]**.
- Proposed: weekly export of key tables to a file Ken keeps safely (offsite), plus a restore test before go-live.
- Recovery steps documented in 06 and tested once before production.
