# Session Handoff – 2026-12-24 (second one of the day)

For the next Claude session. Read this first, then the newest entries at the bottom of `SECOND_BRAIN.md` and the `CLAUDE.md` of the folder you work in. If two notes disagree, the newest dated one is right. The first handoff of today (`Session-Handoff-2026-12-24.md`) still explains the portal's building blocks; where they differ, this file wins.

## 1. Next step: the audit

**Ken said "start the audit", then stopped it to get this report. Nothing of the audit has been run and there are no findings yet.**

Ken wants, in this order, for both the app and the website (Super Admin portal):

1. **Quality audit**, with a standard process: ISO/IEC 25010, WCAG 2.2 and Ken's own business rules.
2. **Security audit**, with a standard process: OWASP MASVS (app), OWASP ASVS and Top 10 (portal, database, server function), and Supabase's own advisors.

How it was promised to Ken:
- Read and test only. Change nothing until Ken has seen the results.
- A report with the problems ranked by how serious they are, each with evidence, in simple words.
- **The security report must not be committed: all three repos are public.**

Planned checks:

| Area | What to look at |
|---|---|
| Quality | All tests with coverage, analyzer, lint, build and bundle size, outdated packages, texts in both languages, accessibility, error and offline states |
| Database | Supabase security and performance advisors, access rules (RLS) per table and role, functions that signed-out people can call, grants |
| Server function | Who may call it, input checks, what it logs |
| App | Android manifest and backup settings, release signing, what is stored on the phone, logs, sharing of PDF and Excel files |
| Portal | Security headers for Netlify, how the session is kept, reset link, what gets into the built files |
| Repos | Secrets or personal data in the git history of all three, packages with known problems |

## 2. Do not forget

1. **The new sign-in email is NOT live.** The server function `admin-accounts` on Supabase is still version 7 (checked): it emails a temporary password. The new code (no password, Google first) is in the SuperAdmin repo. Ken has been asked and has not said yes yet, so deploy only when he says so. Until then a new user gets the old email; the new app does not ask for that password, but it works, and so does Google.
2. **Commits.**

   | Repo | State |
   |---|---|
   | Application | Ken committed and pushed at 14:22 (`17b2b7e`). **Everything after that is not committed:** 27 changed files plus `blinking_dot.dart`, `lib/features/legal/` and `test/legal_test.dart` |
   | SuperAdmin | Clean. Ken committed and pushed everything at 14:24 (`0f609cd`), with both new migrations |
   | Documentation | Last commit is still Module 3 (`ebbd604`). Not committed: `SECOND_BRAIN.md`, `CLAUDE.md`, this folder, `ChatGPT notes/Redesign UI's/`, two test-case files |

   Commit and push only when Ken asks. He also commits himself: run `git log` and `git status` first.
3. **TEMPORARY, put back before real use:** the 5:00 AM rule for Time in is off (`timeInOpensHour = 0` in the app, `time_in_opens()` in the database). How to restore it is in `20261223000001_time_in_any_hour_for_testing.sql`. "Allow time in again" is also for testing only.
4. **No manual test cases** (Ken, 2026-12-23). Automated tests continue.
5. **Official docs are behind:** Google Doc Tab 1 and `01` to `06` lack Modules 3–6, the redesign and today's rules; they still describe temporary passwords and "Packing". Update them only when Ken says so.
6. Terms and Privacy was written by Claude. Ken and Dina still have to read it, the Filipino too. No lawyer has seen it.

## 3. New rules of today (confirmed by Ken)

- **First sign-in with Google, no generated passwords.** Ken approves, the person signs in with Google, the app makes them set their own password. Later: Gmail and password, Google, or Forgot password.
- **Trimmer/Folder records Trim, Fold, QC and Marking**, with the same screens as other employees. "Packing" was renamed to "Fold" (same price and job roles). Polo Jack keeps only Trim for this role. Live.
- **While a payment request is waiting, the Super Admin can't change that person's role or job role.** Everything else can be edited. Live in the database and in the portal.
- **An Admin has no payment method or GCash number** in the portal, like in the app.

## 4. What was done in this session

**App, both sides**
- Eight fixes from a review with the skill `ui-ux-design-rules`; loading skeletons on every screen (clear grey, no more wrong "0" while loading).
- Loading screen for Log in and Log out (`session_curtain.dart`).
- Terms and Privacy, linked from Log in, Sign up, Make your own password and Profile.
- Page titles have the size of "Hello, ..." (18).
- Navy table for every output list, with bigger column titles (15), bold text and left-aligned columns.
- A red dot blinks at every "Recording"; all dots blink together.
- Every Total has the sky blue of the "Recording today" card.
- Pop-ups with a list are as tall as their list up to 606 dp, then the list scrolls.

**App, employees**
- Today's output is a table (Style, Operation, Pieces, pencil).
- In a History payment the "Days included" are mint green; the Total has a dark label and a navy amount.
- Unsaved Profile changes ask before leaving. A sent payment request shows in the week card.

**App, Dina**
- Paid history of an employee: 3 payments, then See all.
- The day of a request is a table with the ⋯ menu per row. Analytics and Reports show their skeleton at once.

**Portal**
- Graphs on Overview and Analytics grow when the page opens. Ken did NOT want this in the app.
- Skeletons in the app's grey. The rules of section 3.

**Database:** two migrations, both applied live: `20261224000001_packing_is_fold.sql` and `20261224000002_role_locked_while_waiting.sql`.

## 5. Ken's design wishes (keep them)

- Little text, simple words. Filters of 2–3 choices: white bar, the chosen one navy.
- Colours: tables navy heading, Totals sky blue, paid days in History mint, paid amounts green, Recording red.
- Loading must be noticeable: grey shapes, never a spinner on a page.
- Work without a price shows "Pending", never ₱0.00.
- He sends screenshots from his phone; they are sometimes from an older build. Remind him to stop the app and run it again.

## 6. Building blocks added today (app)

| What | Where |
|---|---|
| `Skeleton` (`columns`, `atOnce`) | `lib/core/widgets/skeleton.dart` |
| `BlinkingDot` | `lib/core/widgets/blinking_dot.dart` |
| `EarningsTable` (`menuOf`, `showTotal`), `TotalBox`, `tableTitleStyle` | `lib/features/output/widgets/output_widgets.dart` |
| `_OutputRow` (today's output) | `lib/features/output/screens/record_input_screen.dart` |
| `showRedesignPopup(list: true)`, `ChoiceSwitch(icons:)` | `lib/core/widgets/popups.dart` |
| `SessionCurtain` | `lib/features/auth/session_curtain.dart` |
| `AuthController.makeOwnPassword` | `lib/features/auth/auth_controller.dart` |
| Terms and Privacy text (both languages) | `lib/features/legal/legal_text.dart` |

Portal: `useSeen` (`lib/useSeen.js`), `useAccountCreated` (`components/ui.jsx`), `account.requestWaiting`.

**To see app screens without a phone:** a temporary test that draws the real screens to PNG files (load the Roboto and MaterialIcons fonts from the Flutter cache), then delete the test. Button texts show as blocks in those pictures; that is only the test font.
**To see portal pages without Ken's login:** see section 5 of the first handoff of today (`preview.html` with `createFakeRepo`). The browser pane sometimes stops drawing: take a few screenshots before you conclude that an animation is broken.

## 7. State checked at the end of this session

| What | Result |
|---|---|
| App | Analyzer clean, 195 tests passed |
| Portal | 62 tests passed, lint clean |
| Database rules test (local) | ALL PASSED |
| Server function | Still version 7, the old email (see 2.1) |
| Tab 3 | Nothing new after M4-27 |
| Live database | **Could not be checked: the connection did not answer (tried twice).** Earlier today both new migrations were in place and 1 payment request was waiting. Look again at the start of the next session |

**Not checked:** Claude tried nothing of today on a real phone (pictures with sample data only). The portal was not seen with live data. The Google-first sign-in was not tried with a real new account. No new email was sent.

Commands: `dart analyze` / `flutter test` (app) · `npm test`, `npm run lint`, `npm run build` in `portal` · `npm test` in `supabase\tests`. Flutter is in `C:\Users\pitar\develop\flutter\bin` (not on the Git Bash path).

## 8. After the audit

1. Ken decides which findings to fix first.
2. Deploy the server function when Ken says so, then try a real sign-up with a spare Gmail.
3. Still open: Dina's Catalog screen (3b), Module 7 (outside workers), Module 8 (go-live), the module docs.

**Before launch:** put the 5:00 AM rule back, remove "Allow time in again", wipe the test data (also `report_archives`), deploy the portal on Netlify, make the release APK, plan backups (the free Supabase plan has none).

## 9. Always

- Accounts on the same phone never see each other's data (`signedInUserIdProvider`).
- The Super Admin only monitors and configures: no approving output, entering or paying.
- Ask Ken when the logic is unclear; never invent business rules; say which small choices were yours.
- Free software and services only. English and Filipino for every text. Light mode only.
- When the app starts to keep or show other data, change Terms and Privacy too.
- The repos and the Google Doc are public: no emails, passwords, keys or open security findings.
