# 02 – Requirements
Status: UPDATED 2026-12-21 to match the app as built. "(not built yet)" marks planned items; everything else exists and was tested by Ken.

## Requirements
### Functional Requirements
#### Super Admin (web portal)
- Sign in with Gmail and password. Forgot password sends an emailed link that opens "Set a new password".
- Overview with simple counts.
- Sign-up requests: search; Pending and Declined lists; a review window with an editable name; **Approve and register** (creates an employee account), **Decline** with a reason the applicant sees, **Delete** a declined request so the person can apply again.
- Accounts: search; filters for role, worker type, status and "unused for 15 days"; create an account (employee or admin); edit; deactivate and reactivate; delete only when the account has no history; **Generate new password**.
- A new or reset password is shown once on screen and emailed to the person. The person must change it at first login.
- Exactly one Super Admin exists.
- Not built yet: manage styles, operations and prices; analytics; reports; payment and audit views; live profile updates in the portal.

#### Admin (Dina, app)
- **Home:** requests waiting and their priced total; today's workers (Recording, Timed out, Not timed in); warnings (requests with an unpriced line, zero-output days).
- **Requests:** Awaiting and Paid lists with search. Awaiting is oldest first; Paid is newest first, 10 at a time then "See all".
- **Review a request:** opening a waiting request makes that admin its reviewer. The review shows the days, lines, prices, the total and the employee's payment method and GCash number.
  - Change a line (style, operation or pieces), delete a line, or add a line the employee forgot.
  - Every change is shown to the employee in the day details ("Changed 30 to 28", "Added in review", "Removed: ...") and sent as a notice.
  - **Mark as paid:** Cash or GCash (pre-filled from the profile), GCash number, optional note of up to 120 characters. The paid date is saved automatically. The full amount is paid.
  - Mark as paid stays off, with a short reason, while any line has no price or while another admin is the reviewer.
- **Edit after paid:** an admin may still correct a paid request. The payment shows "Adjusted by [admin]" with the previous amount; a changed line with no price is refused.
- **Employees:** search, filters (All, Inside, Outside) and job role; each employee's read-only profile (including address), waiting request, days not yet requested and paid history.
- **Testing tool:** "Allow time in again" on an employee (for testing only; to be removed before go-live).
- Live updates, and view-only when offline.

#### Employee (app)
- **Sign up:** a form (full name, Gmail, mobile number, address, where you work, job role); then the status of the request (waiting, declined with a reason, approved).
- **Login:** Gmail with password, or Google sign-in with the registered Gmail; "Use a saved login" fills the Gmail; Forgot password sends an emailed code. The app stays signed in until Log out, which needs internet. Automatic log-out after 15 days unused.
- **First login:** the temporary password must be changed (12+ characters, a capital, a special character). Change password later asks for the old password.
- **Profile:** edit mobile, address, payment method (Cash or GCash), GCash number and language; pull down to refresh.
- **Record Input:** Time in; Add output (round plus button); the day's lines with Edit and Delete; Time out (shows a summary with total pieces, or asks for a reason when there are no pieces) and Submit.
- **Your Output:** the days not yet paid (All, Recording, Recorded, Awaiting Dina), each day's status and amount, a details window with Operation, Pieces, Rate and Amount, and "Rate pending" where there is no price. A bell opens the notices; a round button **Request payment** (asks first, cannot be cancelled).
- **History:** paid requests only (10 newest, then "See all"), with date, amount, method, note and the days included.
- Works offline; updates live.

#### Language and look (all screens)
- English and Filipino. Always light mode. Large touch targets, one main button pinned at the bottom, status always visible, dialogs with Cancel on the left and the confirming action on the right, text boxes with length limits.

### Nonfunctional Requirements
| Area | Requirement |
|---|---|
| Security | Roles enforced in the database (row-level security). Apps cannot write to tables directly; every change goes through checked server functions. Only registered, active accounts can read data. Secret keys and the Gmail app password stay in Supabase, never in the repositories. |
| Usability | Simple screens for non-technical workers; a day can be recorded in a few taps; English and Filipino; layout checked at 360×640 dp, sideways and on larger screens. |
| Performance | About 31 workers now; room to grow. Screens load from one snapshot call and update live. |
| Availability | Employees can record offline and sync later. Dina's app shows the last data offline but changes wait for internet. The portal needs internet. |
| Devices | Android phones (app); desktop and phone browsers (portal, 360 to 1440 px wide). |
| Maintainability | Free tools only; database changes kept as migration files; automatic tests (app, portal and database rules). |

### User Roles and Permissions
| Capability | Employee | Admin (Dina) | Super Admin (Ken) |
|---|---|---|---|
| Time in, record output, time out | Yes | – | – |
| Edit own lines before time out | Yes | – | – |
| Request payment | Yes | – | – |
| See own output, notices, history | Yes | – | – |
| Review requests, change lines, mark paid | – | Yes | No |
| See employees and their output | – | Yes | Overview only (more later) |
| Approve sign-up requests, create and manage accounts | – | – | Yes |
| Generate new passwords | – | – | Yes |
| Manage styles, operations and prices | – | View only | Yes (not built yet) |
| Analytics and reports | – | Yes (not built yet) | Yes (not built yet) |

### Business Rules
1. Pay for a line = pieces × the price of that operation in that style. The price depends only on the style and operation and is the same for every employee. There are no skill levels and no boss prices.
2. Everything is counted and paid per piece. There is no per-dozen pay.
3. Each operation has a price with an effective date. Only the Super Admin can change prices. An earlier line keeps the price that applied on its work date.
4. Defective pieces are separated by the employee and are never entered.
5. The work date uses the business timezone Asia/Manila (assumed).
6. One work day per employee per day. Time out locks it. A day with no pieces needs a reason (up to 200 characters).
7. Pieces are whole numbers from 1 to 99,999. Adding the same style and operation again in a day adds to the existing line.
8. An employee sees only the operations of his job role: Sewer (10 operations), Trimmer/Folder (Marking, Trim, Packing, QC) and All Around (all 14).
9. There is no fixed payday and no weekly payroll. The employee requests payment when he wants it; the request holds all his recorded days. Only one request can be open at a time, it cannot be cancelled, and it needs internet. Days recorded afterwards go to the next request.
10. Dina pays the full amount of the request. Partial payments do not exist.
11. A request with a line that has no price cannot be paid until the Super Admin sets the price.
12. Only the admin who is the reviewer can change or pay a request.
13. Dina does not enter output for an employee outside a review, and she does not send a request back.
14. A paid request can still be corrected; the payment is adjusted, the previous amount is kept, and the original paid date stays.
15. Payment is Cash or GCash and is only recorded by the system.
16. Names must be unique, ignoring capital letters.
17. Offline time in and time out use the phone's time; the server accepts a phone time up to 5 minutes in the future and up to 14 days old; such days show "Saved offline" to Dina.
18. No deductions or bonuses for now.
19. Nothing is deleted or reset. All data is kept for the business to learn from; a full Excel and PDF archive every 3 weeks is planned (not built yet).

### Assumptions and Dependencies
- Supabase free tier hosts the database, login, live updates and the account-email function. Free projects pause when unused for a while and have no automatic backup.
- Account and password-code emails are sent through Ken's Gmail (free); they can land in Spam, so new workers are told to check Spam.
- Google sign-in uses a Google client ID created by Ken.
- The web portal is deployed on Netlify's free plan (not deployed yet).
- Business timezone is Asia/Manila (assumed, not yet confirmed).
- The price list is Ken's "Final Price list for operation in Dina's Garments"; only Polo Straight is loaded so far.

### Open Items
- Workers without a smartphone are not designed yet.
- The final screens for outside workers and Trimmer/Folder are for Ken to review later.
- Which figures Dina's Home should show (a first pick is built).
- Backup and restore before go-live.
