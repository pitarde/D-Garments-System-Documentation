# Session Handoff – 2026-12-22

For the next Claude session. Read this first, then `SECOND_BRAIN.md` (full history and every decision; the newest entries are at the bottom) and the `CLAUDE.md` of the folder you work in. If two notes disagree, the newest dated one is right.

## 1. Where we are

**Modules 1 to 4 are built. The next module is Module 5 (Analytics), when Ken says to start.**

| # | Module | Status |
|---|---|---|
| 1 | Accounts and Login (app + portal) | Built, tested |
| 2 | Output Recording, Payment Requests, Dina's Review (app) | Built, tested |
| 3 | Catalog and Prices (portal) | Built, tested (M3-00 to M3-26 PASSED) |
| 4 | Super Admin Oversight + time rule (portal + app) | Built, tested (M4-00 to M4-26 PASSED). **M4-27 waits for Ken** |
| 3b | Dina's Catalog screen (app, view only) | Not started. Ken said yes, later. Dina may already read `catalog_admin_snapshot()` |
| 5 | Analytics (Dina's dashboard + Ken's dashboard) | Not started |
| 6 | Reports and 3-weekly Archive (PDF + Excel) | Not started |
| 7 | Outside Workers and Special Cases | Not started |
| 8 | Go-live and Hardening | Not started |

The module order is a proposal; Ken decides.

## 2. Open items

1. **M4-27** (red counts, new rules of 2026-12-22): Ken still has to test it in Tab 3. Read his result and notes first.
2. **Module 4 is NOT committed** in any of the three repos. Modules 1 to 3 are committed and pushed. Commit and push only when Ken asks. New files that are not in git yet:
   - SuperAdmin: 4 migrations (`20261221000003` to `20261222000001`), `lib/oversight.js`, `AuditPage.jsx`, `WorkPayPage.jsx`, `oversightParts.jsx`, `oversight.test.jsx`
   - Application: `lib/features/home/badges.dart`, `test/badges_test.dart`, `test/time_rules_test.dart`
   - Documentation: `Module-4-Test-Cases.md` and this folder
3. **Official docs are behind.** Google Doc Tab 1 and `01` to `06` were last updated on 2026-12-21, before Module 3 was built. They still list Modules 3 and 4 as "to implement" and lack the time rule, red counts, side bar and account separation. Ken wants the docs updated after a module is done; ask him if it is time.
4. **`CLAUDE.md` of the app has an outdated line:** "Module 2 screens (UI test version) ... nothing is saved until the Supabase part is built". It IS saved in Supabase since 2026-12-19.

## 3. What exists now

**App (Flutter, Android): employees and Dina**
- Employee tabs: Record Input, Your Output, History, Profile. Dina's tabs: Home, Requests, Employees, Profile.
- Flow: Time in → add output (style → operation → pieces) → Time out → Request payment → Dina reviews and marks it paid.
- Works offline with a queue on the phone; updates in real time.

**Portal (React + Vite): Ken, the only Super Admin**
- Side bar: Overview · PEOPLE (Sign-up requests, Accounts) · PRODUCTION (Catalog, Work & pay) · RECORDS (Audit trail). Under 840 px it slides in with the ☰ button. There is no bottom menu.
- View and configure only: the portal never records, approves or pays.

**Database (Supabase project `myrurtjtmbpbvywmvyvf`)**
- All 18 migration files in `D-Garments-System-SuperAdmin/supabase/migrations` are applied to the live database.
- A free scheduled job (`auto-time-out`, minute 1 of every hour) closes forgotten days.
- It holds test data only: 2 employees, 1 admin, 1 Super Admin; styles Polo Straight and Polo Jack. It will be wiped before launch.

## 4. Business rules in force

Older notes in `SECOND_BRAIN.md` describe rules that were replaced. **Dropped, do not bring back:** PIN login, bosses, dozens, weekly payroll and Sunday payday, per-entry approval, the delivery boy, manual order arrows in the catalog.

**Work and time**
- Time in opens at **5:00 AM** for everyone, inside and outside workers.
- Forgot to time out: closed automatically at **12:00 AM**, marked "Auto time out". Without output the reason is "Forgot to time out (auto time out at 12:00 AM)".
- One session per day. "Allow time in again" is a testing tool; remove it before launch.
- One line per style + operation in a day: saving the same one again adds the pieces.
- Everything is paid per piece. Job roles: Sewer, Trimmer/Folder, All Around (All Around gets every operation automatically).

**Payment**
- One open request at a time; it covers all recorded unpaid days and is paid in full.
- A line without a price ("Rate pending") blocks payment.
- Only the admin reviewing a request can change or pay it. Editing after payment adjusts the paid amount and shows "Adjusted by".

**Prices and catalog** (Super Admin only)
- The price depends on style + operation, the same for everyone.
- A new price starts today or later; earlier work keeps the old price. The first price also covers work already recorded.
- Styles and operations are switched off, never deleted, and always listed A–Z.

**Red counts** (new things since the page was last opened; opening the page clears it)

| Who | Page | Counts |
|---|---|---|
| Portal | Overview | New auto time outs, requests that passed 3 days, new lines without a price |
| | Sign-up requests | New requests |
| | Accounts | **New accounts only** |
| | Work & pay | New requests, payments, adjustments |
| | Catalog, Audit trail | **No count** |
| Dina | Home / Requests / Employees | Zero-output days and lines without a price / new requests / employee account changes |
| Employee | Record Input / Your Output / History | Catalog changes for their job role / Dina's changes / payments |
| Both | Profile | **Only when the Super Admin changed their details** |

**Portal lists:** 10 rows, then "See all" in a scrolling box. Use `useMore()` for every new list. "Saved offline" is not shown in the portal.

## 5. Rules for working with Ken

- **Security, always:** accounts on the same phone never see each other's data. New per-user data in the app must watch `signedInUserIdProvider`, store phone copies under that person's id, and have a test that switches accounts.
- **Ask when the logic is unclear.** Never invent business rules. Say which small choices you made yourself.
- **Free** software and services only.
- Every screen passes the "Screen layout check" in the code repo's `CLAUDE.md`; every text in English and Filipino; always light mode.
- Icons: Google Material Icons only, same meaning in app and portal (portal: `components/icons.jsx`).
- Documentation folder = documentation only, no code. All repos and the Google Doc are public: no emails, passwords or keys.

**How a module goes:** ask the open questions → database + rules test → app/portal + tests → look at it in the browser → test cases in Tab 3 right away → update `SECOND_BRAIN.md` → Ken tests and writes notes in Tab 3 → build his notes and add retest rows.

## 6. Checks and commands

Last results (2026-12-22): database rules ALL PASSED · portal 40 tests, lint and build OK · app 85 tests. The last app APK build was 2026-12-21; the app's code has not changed since.

| What | Folder | Command |
|---|---|---|
| Database rules | `D-Garments-System-SuperAdmin\supabase\tests` | `npm test` |
| Portal tests / lint / build | `D-Garments-System-SuperAdmin\portal` | `npm test` / `npm run lint` / `npm run build` |
| Run the portal | same | `npm run dev` → http://localhost:5500 |
| App check / tests | `D-Garments-System-Application` | `flutter analyze` / `flutter test` |
| App APK | same | `flutter build apk --debug --dart-define-from-file=env.json` |

The rules test must say ALL PASSED before a migration goes live. Never edit an applied migration; add a new one.

## 7. Where things are

| What | Where |
|---|---|
| Full history and decisions | `SECOND_BRAIN.md` |
| Google Doc (link in `SECOND_BRAIN.md`) | Tab 1 = system documentation, Tab 2 = Ken's private notes (ignore), Tab 3 "Test Cases" |
| Test case copies | `Module-3-Test-Cases.md`, `Module-4-Test-Cases.md` |
| Portal pages / shared parts | `portal/src/pages/` / `portal/src/components/ui.jsx` |
| Portal data calls / oversight logic | `portal/src/lib/repository.js` / `oversight.js` |
| App employee / Dina / red counts | `lib/features/output/` / `lib/features/admin/` / `lib/features/home/badges.dart` |

**Editing Tab 3** (built-in browser, no sign-in needed):
- Read it with the page's own `export?format=html` or `format=txt` link. Save the text before editing and compare after.
- New rows: click in the text, `Ctrl+End`, `Left`, `Tab`; take a screenshot, and type only when the cursor is in the new row. Never type right after `Ctrl+F` (it once went into a test case).
- Never change Ken's results or notes; add a new retest row instead.

**Live migrations** may ask Ken to confirm, for example when they delete data. The prompt expires after 10 minutes, so tell him it is coming.

## 8. Starting Module 5 (Analytics)

What is decided:
- Two separate dashboards: Dina (production, in the app) and Ken (oversight, in the portal).
- Four kinds: descriptive, diagnostic, predictive, prescriptive.

Ask Ken before building:
1. Which questions should each dashboard answer (output per employee, style or operation; pay per week; trends)?
2. Which periods, and what counts as "good" or "low" output?
3. What should prediction and suggestions cover? There is little real data yet, so predictions would be weak now.
4. Are Dina's current Home figures right? They were only a first pick.
5. Is there a GPT draft, or should Claude design from the existing style (as in Modules 3 and 4)?

## 9. Undecided or for later

- Should Dina's "Add missing line" also merge the same style + operation, like the employee side? (Module 7)
- Workers without a smartphone; Ken's review of the outside-worker and Trimmer/Folder screens. (Module 7)
- Backup and restore: the Supabase free plan has none. (before launch)
- Before launch: remove testing tools, wipe test data, deploy on Netlify, install the APK, parallel run with the logbook. (Module 8)
- Known limit: lines saved offline for a day that is already in a payment request are refused when the phone syncs.
