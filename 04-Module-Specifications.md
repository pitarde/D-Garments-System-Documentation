# 04 – Module Specifications
Status: UPDATED 2026-12-21. Modules 1 and 2 are built and tested; modules 3 to 8 are still to be implemented (the order is proposed, Ken decides).

## Module Specifications
The system is built module by module. Each module is planned with Ken, designed by GPT, built by Claude, tested by Ken and then accepted.

### Module Overview
| # | Module | Platform | Status |
|---|---|---|---|
| 1 | Accounts and Login | App + portal | Built, tested |
| 2 | Output Recording, Payment Requests and Review | App (employee and Dina) | Built, tested (a few retests pending) |
| 3 | Catalog and Price Management | Portal | To implement |
| 4 | Super Admin Oversight | Portal | To implement |
| 5 | Analytics | App (Dina) + portal | To implement |
| 6 | Reports and 3-weekly Archive | App + portal | To implement |
| 7 | Outside Workers and Special Cases | App | To implement (Ken to review) |
| 8 | Go-live and Hardening | All | To implement |

### Module 1 – Accounts and Login (built)
| Item | Description |
|---|---|
| Users | Workers and Dina (sign-up, login, profile); Super Admin (approvals, accounts). |
| Inputs | Sign-up form; Gmail and password; Google sign-in; the Super Admin's review decisions and account details. |
| Processes | Request → review → approve (account created, temporary password shown once and emailed) or decline with reason. Forced password change. Login by password or Google. Forgot password by emailed code (app) or emailed link (portal). 15-day automatic log-out. Deactivate, reactivate, delete (only without history). Employees edit their own contact, payment and language details. |
| Outputs | Active accounts and a signed-in session; sign-up request status; accounts list with flags. |

### Module 2 – Output Recording, Payment Requests and Review (built)
| Item | Description |
|---|---|
| Users | Employees (record, request), Admin (review, pay). |
| Inputs | Time in and out; style, operation, pieces; zero-output reason; payment request; Dina's changes; payment method and note. |
| Processes | Daily recording with offline queue; one line per style and operation; time out locks the day; request payment sends all recorded days; one open request at a time; Dina claims, reviews, changes, deletes or adds lines; notices to the employee; mark paid in full; correction after paid adjusts the payment; live updates. |
| Outputs | Work days and lines with status; payment requests and payments; history; notices; Dina's Home and Requests lists. |
Built on a first catalog only: Polo Straight, 14 operations with per-piece prices, and three job roles (Sewer 10 operations, Trimmer/Folder 4, All Around 14).

### Module 3 – Catalog and Price Management (to implement)
- **Users:** Super Admin edits; Admin views.
- **Inputs:** styles; operations in order; price per operation with an effective date; job role to operation assignments.
- **Processes:** add and edit styles and operations; set and change prices (history kept; old lines keep their price); switch items off instead of deleting; **All Around must automatically receive every new operation**; unpriced operations show "Rate pending" in the apps and block payment until priced.
- **Outputs:** the catalog the apps read; a price history list.
- **Why next:** only Polo Straight exists today; no other style can be recorded until this module exists.

### Module 4 – Super Admin Oversight (to implement)
- **Users:** Super Admin.
- **Processes:** read-only views of work days, payment requests and payments; audit trail of Dina's changes and adjustments; data monitoring (accounts unused for 15 days already exist; add offline or failed-sync signs); live updates of profile changes in the portal.
- **Outputs:** lists and filters in the portal.

### Module 5 – Analytics (to implement)
- **Users:** Dina (production analytics) and Ken (oversight analytics), as separate dashboards.
- **Processes:** descriptive, diagnostic, predictive and prescriptive analysis of output, pay and employees; the exact charts are decided with Ken and Dina during development; Dina's Home figures are a first pick and to be confirmed.
- **Outputs:** dashboards.

### Module 6 – Reports and 3-weekly Archive (to implement)
- **Users:** Dina and Ken.
- **Processes:** reports exported as PDF and Excel; every 3 weeks the system saves a full report automatically as an archive (stored in Supabase Storage, assumed) while all data stays in the database.
- **Outputs:** report files and the archive list.

### Module 7 – Outside Workers and Special Cases (to implement)
- Ken reviews the outside-worker screens and the Trimmer/Folder screen; today they use the same screens as inside workers.
- Decide how a worker without a smartphone is handled.
- Decide whether Dina's "Add missing line" should merge into an existing line like the employee side does.

### Module 8 – Go-live and Hardening (to implement)
- Remove testing tools (Dina's "Allow time in again", sample-data helpers).
- Wipe test data and start clean; load real accounts and prices.
- Backup and restore plan; take an export before wiping.
- Close security advisor notes (for example limit the account-history check to the Super Admin).
- Deploy the portal on Netlify; install the app by APK.
- Parallel run with the paper logbook, user training, support.

### Not Scheduled (future ideas)
Deductions and bonuses, more roles, push notifications, an iOS build, GCash or bank payment integration, and a link with other business systems.

### Cross-cutting (every module)
Offline behavior where it applies, English and Filipino, always light mode, the screen layout check, automatic tests, and test cases in Tab 3 of the Google Doc.
