# 05 – Security and Data Management
Status: UPDATED 2026-12-21 to match the app and database as built.

## Security and Data Management
### Login and Account Recovery
- **Employees and Admin:** registered Gmail with a password, or Google sign-in with the registered Gmail. A Gmail that was not registered is refused. Supabase's own "allow new users to sign up" setting is off, so nobody can create an account by trying to sign in.
- **Super Admin:** Gmail and password in the portal. There is exactly one Super Admin.
- **Password rule for everyone:** at least 12 characters, one capital letter, one special character. A temporary password (14 characters) is created for new and reset accounts, shown once to Ken, emailed to the person, and must be changed at first login. Changing a password later asks for the old one.
- **Forgot password:** the app emails a code; the portal emails a link. Emails come from Ken's Gmail and may arrive in Spam.
- **Wrong tries:** Supabase limits repeated login attempts. A separate 5-try lockout was not built.
- **Shared phones:** no app lock; each phone's own screen lock protects it. Logging out and logging in with another account is possible; the login screen can show recent accounts but always asks for a password or Google again.
- **Automatic log-out:** after 15 days unused. The Super Admin sees such accounts flagged. Logging out manually needs internet.

### Role-Based Access
- Access rules are in the database (row-level security), not only in the screens.
- Only registered, **active** accounts can read data; a deactivated account sees nothing.
- The apps have no direct write access to tables. Every change goes through server functions that check who is calling and whether the action is allowed (for example only the reviewer can change or pay a request, a paid line without a price is refused, a day can be timed out once).
- Employees read only their own days, lines, requests and notices.
- Admins read all employees' output and requests; they cannot manage accounts or prices.
- The Super Admin manages accounts; the database also blocks deleting an account that has history (deactivate instead).
- Server-only secrets (the service key and the Gmail app password) are stored in Supabase and never in the apps or repositories. The three repositories are public, so no passwords, keys or email addresses are kept in them.

### Data Privacy and Retention
- Stored: name, Gmail, mobile, address, payment method and optional GCash number, output, payment requests and notices.
- Admins can see an employee's profile including address; employees see only their own.
- Data travels over HTTPS and is not shared with third parties.
- **Retention (Ken's decision):** nothing is deleted or reset; all history is kept through the year and beyond so the business can learn from it. A full Excel and PDF archive every 3 weeks is planned (not built yet). The test data will be wiped once before launch.

### Audit History and Record Corrections
- Every change Dina makes to a line (edit, delete, added in review) is stored with old and new values, who and when, and the employee is told.
- A paid request that is corrected keeps the previous amount, who adjusted it and when; the original paid date stays.
- Important tables also write to an automatic audit log. Price history and the audit log cannot be edited.
- Accounts and catalog items are deactivated, not deleted, once they have history.

### Backup and Recovery Plan
- Supabase's free tier has no usable automatic backup or restore, and free projects pause when unused.
- Database structure is safe: every change is a migration file in the portal repository, so the structure can be rebuilt.
- **Still to decide before go-live:** a regular export of the data that Ken keeps safely, and a tested restore. The planned 3-weekly Excel and PDF reports will be a readable archive, not a restore.
