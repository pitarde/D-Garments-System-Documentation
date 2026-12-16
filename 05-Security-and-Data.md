# 05 – Security and Data Management
Status: DRAFT v0.1 (2026-12-15).

## 1. Login and Account Recovery (updated 2026-12-16 by Ken's decision: no PIN)
- **Registration:** a new employee sends a Sign-up request from the app (form + Submit). The Super Admin reviews it and registers the account with the employee's Gmail address. Nobody can create their own account.
- **Employees and Admin (app):** Google sign-in only (Supabase Auth Google provider – free; needs a free Google Cloud OAuth client). Only Gmail addresses registered by the Super Admin are accepted; any other Google account is refused. No PIN.
- **Staying signed in:** the session is kept on the device, so reopening the app needs no login; works offline too. **Log out** ends the session and removes that account's local data (after unsynced entries are sent). Another registered account can then log in on the same device.
- **Deactivated accounts** are signed out and refused at the next contact with the server.
- **Super Admin (portal):** Ken's main Gmail + password (min. 12 characters, 1 capital letter, 1 special character). Reset by a link sent to that Gmail. The initial password is set by Ken directly in Supabase and changed by him; it is never written in the docs, code or chat logs. Exactly one Super Admin.
- **Shared phones (decided by Ken 2026-12-16):** no app PIN; each phone's own screen lock protects it. Accepted risk: whoever holds an unlocked, signed-in phone can use that account.
- **Recent accounts:** the login screen lists accounts used before on the phone; choosing one always needs Google sign-in again (no switching without Google).
- **Automatic logout after 15 days without use:** done by our own app and database logic (Supabase's built-in inactivity timeout is a paid feature). The app records the last use (`last_seen_at`); after 15 days it signs out, and the portal flags these accounts for the Super Admin.
- **Invite email:** sent by Supabase when the Super Admin registers an account. Note: Supabase's built-in email sender only delivers to the project team's own addresses and a few emails per hour, so employee invites use a free custom email sender: **Ken's Gmail via SMTP with a Gmail app password** (confirmed 2026-12-16; about 500 emails a day). The app password is entered only in the Supabase dashboard, never in the docs or code.
- Ken's Supabase and Google accounts are the root of trust: strong passwords and 2-step verification.

## 2. Role-Based Access (enforced by Supabase Row Level Security)
- Employee: read/write only own entries (write while Pending); read own payroll/payments and operations/rates.
- Admin: read all employees' entries and payroll; approve/reject/enter output; manage payroll and payments; cannot edit rates or accounts.
- Super Admin: manage accounts, catalog and rates; read-only on production data; cannot approve, enter output, or pay.
- All rules live in the database, not only the UI, so a modified app cannot bypass them.

## 3. Shared-Device Separation
- Each account logs in only with its own registered Google account; knowing another's name or email is not enough.
- Local offline data is stored per account; logging out removes that account's session and local data after unsynced entries are synced (warn if not possible).
- Switching accounts = Log out, then log in with the other registered Google account. Each phone's own screen lock protects a signed-in account (Ken's decision).

## 4. Audit History and Corrections
- `audit_logs` record who changed what and when (old and new values) for: approvals, rejections, Admin-entered/edited output, rate changes, account changes, payouts, payments, adjustments.
- Admin's changes appear in the Admin's audit log; Super Admin can view all.
- Paid entries are locked; corrections use adjustment records. Audit rows cannot be edited or deleted by app users.
- Soft-delete / deactivate instead of hard delete for accounts and catalog items.

## 5. Data Privacy and Retention
- Data stored: names, usernames, payment preference, GCash number (optional), output and payment records.
- Collect only what's needed; access limited by role; no data shared with third parties.
- Retention (confirmed 2026-12-15): all data stays in the database through the year and beyond; nothing is auto-deleted and screens do not reset. Every 3 weeks the system saves a full Excel + PDF report as an archive.
- Transport over HTTPS; secrets (service keys) never shipped in the app; only the public anon key is used with RLS.

## 6. Backup and Recovery
- Supabase automatic backups depend on plan; the free tier has none usable for restore The 3-weekly Excel/PDF reports are a readable archive, not a database restore. **[TBC: consider Pro plan or scheduled database exports for true restore]**.
- Proposed: weekly export of key tables to a file Ken keeps safely (offsite), plus a restore test before go-live.
- Recovery steps documented in 06 and tested once before production.
