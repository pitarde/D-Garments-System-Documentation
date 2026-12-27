# Session Handoff – 2026-12-23

For the next Claude session. Read this first, then `SECOND_BRAIN.md` (the newest entries are at the bottom) and the `CLAUDE.md` of the folder you work in. If two notes disagree, the newest dated one is right. The 2026-12-22 handoff is still useful for the older business rules; where it differs, this file wins.

## 1. Where we are

**Modules 1 to 6 are built. The current work is the UI REDESIGN of the app, screen by screen, from GPT's drafts.**

| App screen | Redesign |
|---|---|
| Get started, Log in, Sign up, Reset password | Done |
| Employee: Record Input, Your Output, History, Notifications, Profile | Done |
| Dina: Home, Requests, Employees (with details), Profile | Done |
| Dina: Analytics, Reports | Done after this handoff was written (2026-12-23, see the end of `SECOND_BRAIN.md`) |
| Sign-up request status, "make your own password" (after a temporary password) | No draft yet; old look |
| Super Admin portal | Not part of the redesign so far |

| # | Module | Status |
|---|---|---|
| 1–4 | Accounts, Output and payments, Catalog and prices, Oversight | Built, all test cases PASSED in Tab 3 (last one M4-27) |
| 5–6 | Analytics; Reports and 3-week archive | Built 2026-12-22, committed. Ken has not reported any test result |
| 3b | Dina's Catalog screen (app, view only) | Not started. Ken said yes, later |
| 7 | Outside workers and special cases | Not started |
| 8 | Go-live and hardening | Not started |

## 2. Do not forget

1. **TEMPORARY – put back before real use:** the 5:00 AM rule for Time in is OFF so Ken can test at any hour. To restore: a new migration that makes `public.time_in_opens()` return `05:00`, and `timeInOpensHour = 5` in the app's `output_models.dart`. The exact text is in `20261223000001_time_in_any_hour_for_testing.sql`.
2. **Nothing of this session is committed** in any of the three repos. Everything up to Modules 3–6 is committed and pushed for the app and the portal; the Documentation repo's last commit is Module 3. Commit and push only when Ken asks.
   - Application: 41 changed files + 16 new ones
   - SuperAdmin: 8 changed files + `phMobile.test.js` and two migrations
   - Documentation: `SECOND_BRAIN.md`, `CLAUDE.md`, this folder, `ChatGPT notes/Redesign UI's/`, `Module-4-Test-Cases.md`, `UI-Redesign-Test-Cases.md`
3. **No manual test cases any more** (Ken, 2026-12-23): not in Tab 3, not as `.md`, and don't offer them. Automated tests in the code continue.
4. **Official docs are behind:** Google Doc Tab 1 and `01` to `06` lack Modules 3–6 and the redesign. Update them only when Ken says so.
5. The first 3-week archive (Dec 14 – Jan 3) is saved by the database on Jan 4 and will hold TEST records.

## 3. How a redesign step goes

1. Ken says "proceed to the next UI design, the ... screen".
2. Read the newest report in `ChatGPT notes\Redesign UI's\Notes for Claude\`, then the `.png` and `.html` previews beside it.
3. Follow the draft for the look. Where it conflicts with a rule Ken confirmed, keep Ken's rule and tell him.
4. Build, update the tests, make pictures of the screens at 392x810, 360x640 (Filipino) and 640x360, compare with the draft, delete the picture test again.
5. Update `SECOND_BRAIN.md` and the app's `CLAUDE.md` (one section per redesigned screen).
6. Tell Ken what is new, what differs from the draft and why, and that it was not tried on a phone. Ken tests on his own phone from VS Code.

## 4. Ken's decisions in this session

**Look and motion**
- Statuses: light fill, thin border, dark text, no dot. Peach = waiting, mint = paid or approved, lime = recorded, red = recording or declined, blue = information.
- Filters and choices of 2–3: white bar, the chosen one navy with white text (`ChoiceSwitch`).
- Messages are toasts, not green boxes: "Day saved at ...", "Payment request sent ...", "Changes saved."
- Switching tabs: the page pops up. Opening a request or an employee: slides to the left, no fade. Edit, Delete and Add missing in Dina's day pop-up: pop up, no slide.
- Get started shows whenever nobody is logged in, also after Log out, with an animation to Log in. The globe is a switch, no menu.
- Full pages opened over the tabs (Notifications, Dina's Profile): only an X, no logo, no bottom bar.
- Dina's bottom bar is navy with 4 tabs; her Profile is the round button at the top right.

**Rules**
- Employee History keeps **10 days**, counted from the day Dina paid. Only the employee's list; payment records are never deleted.
- Notifications: long press selects, then Delete. The change stays in the audit trail.
- Mobile and GCash numbers: 11 digits, "0917 123 4567" (app and portal). Address: 100 characters, counter always visible in Profile.
- Work location: only Inside / Outside. "Rate pending" is now "Pending".
- The Time out sheet has one fixed size, scrolls, and closes with a tap outside. The Style and Operation lists have no search box, are numbered and scroll.
- Waiting-to-sync counts are not shown to employees; only "You're offline".
- Dina may still correct PAID output (confirmed 2026-12-19). GPT's drafts say view-only. Asked again on 2026-12-23: no direct answer, but Ken's next message described the ⋯ menu in Paid history, so it stays.

## 5. Building blocks for the next screens (app)

| What | Where |
|---|---|
| Pop-ups and sheets, buttons, `ChoiceSwitch`, `SortMenu`, `FieldLabel`, animations | `lib/core/widgets/popups.dart` |
| Top bars (`BrandBar`, `BackBar`, `CloseBar`), `openFullPage` | `lib/core/widgets/brand_bar.dart` |
| Page layout: `ScreenFrame(redesigned: true)` | `lib/core/widgets/screen_frame.dart` |
| `confirmAction`, `StatusBadge`, `MainButton` | `lib/core/widgets/common.dart` |
| `EmptyCard`, `DayList`, day details, a day inside another pop-up (`DayDrillPopup`) | `lib/features/output/widgets/day_widgets.dart` |
| Phone number format | `lib/core/format/ph_mobile.dart` |

- Prices: use `catalog.rateOf(entry)` for recorded lines (the price of the work date), never `rateFor`.
- Filipino plurals: write `{count}` in the `=1{}` part too, or 12 shows as 1.
- Analytics and Reports code: `lib/features/insights/`. They still use the old top bar, `AppDropdown` and chips.

## 6. State checked on 2026-12-23

| What | Result |
|---|---|
| App | `flutter analyze` clean, 150 tests passed, debug APK built |
| Portal | 49 tests passed, lint clean |
| Database rules test | ALL PASSED |
| Live database (`myrurtjtmbpbvywmvyvf`) | Both new migrations applied. 2 active employees, 31 work days (29 paid), 20 payment requests (1 waiting), no operation without a price. Test data only |
| Tab 3 | All results PASSED up to M4-27; no new notes from Ken |

Not checked: the redesigned screens on a real phone by Claude, and the changed portal account form in a browser. Ken does run the app on his phone; 11 notifications are already deleted in the live database, so that feature has been used.

Commands: `flutter analyze` / `flutter test` / `flutter build apk --debug --dart-define-from-file=env.json` (app) · `npm test`, `npm run lint` in `portal` · `npm test` in `supabase\tests`. Flutter is in `C:\Users\pitar\develop\flutter\bin` (not on the Git Bash path).

## 7. Next steps

1. **Dina's Analytics and Reports**, when GPT's draft is there and Ken says so.
2. Then the sign-up request status page and the "make your own password" page, if Ken wants drafts for them.
3. Ask Ken when to commit this session's work.
4. Later: module docs catch-up, Dina's Catalog screen (3b), Module 7, Module 8.

**Before launch (Module 8):** put the 5:00 AM rule back, remove "Allow time in again", wipe the test data (also `report_archives`), deploy the portal on Netlify, install the APK, plan backups (the free Supabase plan has none).

## 8. Always

- Accounts on the same phone never see each other's data (`signedInUserIdProvider`).
- Ask Ken when the logic is unclear; never invent business rules; say which small choices were yours.
- Free software and services only. English and Filipino for every text. Light mode only.
- The repos and the Google Doc are public: no emails, passwords or keys.
