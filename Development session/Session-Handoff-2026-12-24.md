# Session Handoff – 2026-12-24

For the next Claude session. Read this first, then `SECOND_BRAIN.md` (the newest entries are at the bottom) and the `CLAUDE.md` of the folder you work in. If two notes disagree, the newest dated one is right. The handoffs of 2026-12-22 and 2026-12-23 are still useful for older business rules and the app's building blocks; where they differ, this file wins.

## 1. Where we are

**The redesign is done in both projects: the app (from GPT's drafts) and the whole Super Admin portal (designed by Claude, Ken asked for that). Modules 1 to 6 are built.**

| Part | Redesign |
|---|---|
| App, employees: sign-in screens, Record Input, Your Output, History, Notifications, Profile | Done |
| App, Dina: Home, Requests, Employees, Profile, Analytics, Reports | Done (Analytics and Reports in this session) |
| App: sign-up request status, "make your own password" after a temporary one | Old look, no draft yet |
| Portal: sign-in, Overview, Sign-up requests, Accounts, Catalog, Work & pay, Analytics, Reports, Audit trail | Done in this session |

| # | Module | Status |
|---|---|---|
| 1–4 | Accounts, Output and payments, Catalog and prices, Oversight | Built and tested (Tab 3 up to M4-27) |
| 5–6 | Analytics; Reports and 3-week archive | Built. Ken has not reported a full test |
| 3b | Dina's Catalog screen (app, view only) | Not started. Ken said yes, later |
| 7 | Outside workers and special cases | Not started |
| 8 | Go-live and hardening | Not started |

## 2. Do not forget

1. **Today's portal redesign is NOT committed.** Ken was asked at the end of the session and has not answered yet.

   | Repo | State on 2026-12-24 |
   |---|---|
   | Application | Everything committed and pushed by Ken this morning (last: `4480b48`). Clean |
   | SuperAdmin | Last commit `eb0ff9b` (Ken) has the three new migrations and the account form. **Not committed: 26 changed files and the new `portal/src/lib/scrollLock.js`** (the whole portal redesign) |
   | Documentation | Last commit is still Module 3. **Not committed:** `SECOND_BRAIN.md`, `CLAUDE.md`, this folder, `ChatGPT notes/Redesign UI's/`, two test-case files |

   Commit and push only when Ken asks. Ken also commits himself, so run `git log` and `git status` before saying what is saved.
2. **TEMPORARY – put back before real use:** the 5:00 AM rule for Time in is OFF for testing. To restore: a new migration that makes `public.time_in_opens()` return `05:00`, and `timeInOpensHour = 5` in the app's `output_models.dart`. The exact text is in `20261223000001_time_in_any_hour_for_testing.sql`.
3. **No manual test cases** (Ken, 2026-12-23). Automated tests in the code continue.
4. **Official docs are behind:** Google Doc Tab 1 and `01` to `06` lack Modules 3–6 and the redesign. Update them only when Ken says so.
5. The first 3-week archive (Dec 14 – Jan 3) is saved by the database on Jan 4 and will hold TEST records.
6. **Someone else also edits the portal.** During the session `OverviewPage.jsx` and its styles changed without Claude (failed numbers show "—", grey rows). Kept. Read a file again before changing it, and never overwrite such changes.

## 3. What was done in this session

**App**
- Analytics and Reports redesigned. New read-only database function `style_snapshot` (live) for the Styles list.
- Top bars stay solid white while scrolling, everywhere.
- Dina's paid lists (Requests > Paid, an employee's Paid history) also show only the last 10 days. The records are never deleted.
- The four Analytics cards have their own light colour. Employees have the same navy bottom bar as Dina.
- No blank strip around bottom buttons or above the keyboard. A tap outside a text box, or the phone's Back, removes the cursor.

**Portal**
- All pages redesigned, old styles removed. No sign-in, price or payment rule changed.
- Analytics, Output per operation: choose a style, then see its operations with and without output.
- Pop-ups keep the focus: the page behind does not scroll, click or take the focus.
- Pop-ups with a list have one fixed size; only the list scrolls.
- Sign in and Forgot password: a solid slide without fade.

**Skill:** `ui-ux-design-rules` in Ken's personal skills folder (`~/.claude/skills/`), from his 26 do's and 5 UX laws. Use it for every screen; the project's confirmed decisions come first.

## 4. Ken's design wishes (keep them)

- Filters and choices of 2–3: white bar, the chosen one navy with white text (app `ChoiceSwitch`, portal `.segmented` and `ChoiceField`).
- Little text: no subtitle or hint that repeats what is already visible.
- Pop-ups: X at the top right, fixed size when there is a list, the page behind stands still.
- Slides are solid, never with a fade.
- Work without a price shows "Pending", never ₱0.00.
- Lists A–Z, 10 rows and then "See all".

## 5. Building blocks of the portal (`portal/src/`)

| What | Where |
|---|---|
| `Dialog` (`closeX`, `fixed`, `fixed="small"`, `top`), `KpiCards`, `DeltaPill`, `Person`, `ChoiceField`, `SearchBox`, `Skeleton`, `ActionRow`, `useMore` | `components/ui.jsx` |
| `PeriodSelect`, date formats | `pages/oversightParts.jsx` |
| Page lock behind pop-ups | `lib/scrollLock.js` (windows opened with `useDialogs().open` do it by themselves) |
| List page model: `.ov-card.list-section`, `.list-bar`, `.people-table`, `.person-card`, `.empty` | `RequestsPage.jsx`, `AccountsPage.jsx` |
| Page with period and numbers | `WorkPayPage.jsx`, `AnalyticsPage.jsx` |

The rules for these are in the portal's `CLAUDE.md`, "Redesigned Overview and side bar". The app's building blocks are in the app's `CLAUDE.md` and in section 5 of the 2026-12-23 handoff.

**How to look at a portal page without Ken's login:** make a temporary `portal/preview.html` and `src/zz-preview.jsx` that render `App` with `createFakeRepo({ session: true })` from `src/test/fakeRepo.js`, and open it on Ken's running server (`localhost:5500`). A second Vite server does not start beside it. Delete both files afterwards. If a page is blank after an edit, save the file again: the server can read it half written.

## 6. State checked on 2026-12-24

| What | Result |
|---|---|
| App | `flutter analyze` clean, 160 tests passed |
| Portal | 57 tests passed, lint clean, build works |
| Database rules test | ALL PASSED |
| Live database (`myrurtjtmbpbvywmvyvf`) | All migrations applied, `style_snapshot` included. 2 active employees, 1 admin, 32 work days (31 paid), 21 payment requests (none waiting), no sign-up waiting, no archive yet, no operation without a price. Test data only |
| Tab 3 | Nothing new after M4-27 |

**Not checked**
- The portal pages with live data and Ken's real sign-in (seen in a browser with sample data only). Ken has used some of them on his own screen.
- The app changes of this session on a phone by Claude.
- The portal sign-in page on a phone size after its last small change (the seam drawing is hidden there).

Commands: `flutter analyze` / `flutter test` / `flutter build apk --debug --dart-define-from-file=env.json` (app) · `npm test`, `npm run lint`, `npm run build` in `portal` · `npm test` in `supabase\tests`. Flutter is in `C:\Users\pitar\develop\flutter\bin` (not on the Git Bash path).

## 7. Next steps

1. Ask Ken whether to commit and push the portal redesign and the documentation.
2. Fix what Ken finds when he clicks through the portal with his own data.
3. Ken chooses the next work: the two app pages still in the old look, the module docs catch-up, Dina's Catalog screen (3b), Module 7, or Module 8.

**Before launch (Module 8):** put the 5:00 AM rule back, remove "Allow time in again", wipe the test data (also `report_archives`), deploy the portal on Netlify, install the APK, plan backups (the free Supabase plan has none).

## 8. Always

- Accounts on the same phone never see each other's data (`signedInUserIdProvider`).
- The Super Admin only monitors and configures: no approving output, entering or paying.
- Ask Ken when the logic is unclear; never invent business rules; say which small choices were yours.
- Free software and services only. English and Filipino for every text. Light mode only.
- The repos and the Google Doc are public: no emails, passwords or keys.
