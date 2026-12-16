# D-Garments System – Second Brain

Persistent project memory. Read this first in every new session; update it before ending a session.

## Project Overview
- **Product:** Dina's Garments Piece-Rate Management System (app + web portal).
- **Stack:** Flutter (Android app for Employees/Admin, Flutter Web portal for Super Admin), Supabase (Ken's own account) backend. Proposed: Riverpod, Drift (SQLite) offline sync, intl (en/fil), pdf + excel exports.
- **People:** Ken = Super Admin/developer/maintainer (web). Dina = Admin (app, production). Employees: 11 inside + 20 outside (~31).
- **Method:** Agile, per-module. Planning phase first. Docs = numbered `.md` files in root.
- **Workflow:** user prompts in Claude Code desktop; runs/tests in VS Code.

## Current Phase
SPRINT 0 IN PROGRESS (started 2026-12-15): app and Super Admin portal created as two separate Flutter projects in their own folders, both connected to Supabase (see "Sprint 0 status" below). This folder is documentation only. Planning COMPLETE (gaps closed 2026-12-15). Official docs = Google Doc (title page + all 6 sections), mirrored in the `.md` files. Repos (branch `main`): docs pitarde/D-Garments-System-Documentation (renamed 2026-12-16), app pitarde/D-Garments-System-Application, portal pitarde/D-Garments-System-Super_Admin.

## Purpose of each file (user's rule)
- `.md` files in root = progress memory / working notes for Claude sessions.
- Google Doc = the official system documentation (follows the user's 6-section format).
- When a decision changes, update BOTH the relevant `.md` and the Google Doc (never overwrite the user's own text in the Doc).

## Docs Index
- `01-Project-Overview.md` – intro, problem, objectives, scope, decisions, definitions
- `02-Requirements.md` – roles/permissions, FR, NFR, business rules
- `03-System-Design.md` – architecture, offline sync, workflows, use cases, screens, data model
- `04-Module-Specifications.md` – M1–M7 and sprint order
- `05-Security-and-Data.md` – login, RLS, audit, privacy, backup
- `06-Development-and-Quality.md` – milestones, testing, deployment, training
- `ChatGPT notes/` – GPT's UI drafts and notes (one folder per sprint, e.g. `ChatGPT notes/Sprint 1/`); `Claude Handoff.md` = GPT's own handoff (older); `Briefing for GPT - Status and Sprint 1.md` = Claude's status briefing for GPT (update it when the status or the next sprint changes)
- Google Doc shared by user (editable target): https://docs.google.com/document/d/1cFXqO3YkXVrnt89zsinFhVavJ1ie8eTnu6b9X6KRKYs/edit — opens in the built-in browser without sign-in (anyone-with-link, editable). Tab 1 already holds a short draft by the user (Introduction, Objectives, Project Overview, Project Scope, Open Scope Decision); Tab 2 not yet read. No Google Drive connector exists, so edits would be done by typing in the browser pane. Edited by Claude 2026-12-15 (user's instruction: .md files = progress memory, Google Doc = the real system documentation, following the 6-section format). Method that works: open doc in built-in browser, click body, Ctrl+End, then dispatch a synthetic `paste` ClipboardEvent with text/html on `.docs-texteventtarget-iframe`'s contenteditable (keeps headings/tables/lists); verify via `fetch(.../export?format=txt&tab=t.0)` from the page. Appended to Tab 1 after the user's own draft: Problem Statement, Scope and Limitations, Significance, Definitions, Users and Roles, Requirements, System Design, Module Specifications, Security and Data Management, Development and Quality. Tab 2 not read. Keep the Doc in sync when .md decisions change (append/edit sections, do not overwrite the user's own text).

## Decisions (all 2026-12-15)
- Flutter app + web; Supabase backend on Ken's account (Ken maintains).
- Employee enters output; Admin (Dina) approves. Admin can enter/correct for employees: auto-approved, logged in admin's audit log. Super Admin monitors only (no approve/enter/pay). Separate analytics for Admin (production) and Super Admin (oversight).
- Employees + Admin use the Android app; Super Admin uses the web portal.
- Outside workers: different interface; log input + output; delivery boy carries work (not a system user); Admin counts on delivery; Admin's verified count is paid.
- Per-dozen roles (Trimmer, Folder): whole dozens only; Admin builds dozens from separated loose pieces. (CONFIRMED 2026-12-15)
- Outside count: when logged and verified quantities differ, Dina's verified count is paid; worker sees both. (CONFIRMED 2026-12-15)
- Operations are tied to JOB ROLE (Admin configures which operations each job role has); data model uses `job_role_operations`, not per-employee. (CONFIRMED 2026-12-15)
- Paid entries are locked; errors fixed by a logged adjustment applied in the next payout. (CONFIRMED 2026-12-15)
- Output tied to employee + date + operation only. Future: link to Bosses (unified system).
- Employees choose operations from a fixed in-app list; Admin decides which operations inside/outside employees do.
- Defects: employees separate them, never entered, not paid.
- One standard rate per operation; only Super Admin edits prices, effective-dated; past entries keep old rate.
- Payroll week Mon–Sun, payday Sunday. Early payout: employee requests, Admin manages; always pays ALL approved unpaid output.
- Payment: cash or GCash per employee; system records only.
- Login: see SPRINT 1 LOGIN DECISIONS (Google sign-in, no PIN, stay signed in, Log out to switch; Super Admin Gmail + strong password).
- Offline-first with later sync. UI English + Filipino. Exports PDF + Excel.
- No deductions/bonuses now (future). First garment: Uniform (Polo Straight), 14 operations: Collar prep to body, Join Shoulder, Attach Sleeve, Side Close, Prep Sleeve, Overlock Placket, Pocket, Hemming, Button Hole, Marking, Button Sew, Trim, Packing, QC. Many more styles later; prices supplied later.

- Outside work: Dina's verified-quantity step is ONLY for fixing human error in counts (worker's or Dina's); normally the logged quantity is simply approved. (CONFIRMED 2026-12-15)
- Per-dozen leftovers: not credited to any worker; Dina (admin + owner) handles them. (CONFIRMED 2026-12-15)
- Lockout: 5 wrong tries -> locked 15 min (2026-12-15). Since 2026-12-16 there is no PIN; applies to the Super Admin password only (see SPRINT 1 LOGIN DECISIONS).
- SPRINT 1 LOGIN DECISIONS (Ken, 2026-12-16, FINAL; the PIN is REMOVED – replaces both earlier PIN designs):
  - App (Employees AND Admin/Dina): opens on Login / Sign up. Sign up = form (full name, Gmail, mobile number, address, worker type, job role + GPT's extra fields, Ken confirms) + Submit -> request to Super Admin -> Super Admin registers the account with that Gmail. Login = Google sign-in with the registered Gmail only (others refused). NO PIN. Stays signed in after closing the app; Log out button; other accounts on the same device = log out, log in with another registered Google account. App opens the role's screens (employee / admin).
  - Dina (Admin) is created by the Super Admin and logs in like an employee (Google). Several Admins allowed; exactly ONE Super Admin (enforce in DB).
  - Super Admin (portal): Ken's main Gmail (address kept OUT of docs/repos – all 3 repos and the Google Doc are PUBLIC) + password; rule: >= 12 chars, >= 1 capital, >= 1 special char; reset via email link. Ken proposed a default password; Claude advised NOT to use/store a default (it breaks his own rule and would be public) – Ken sets the first password himself in Supabase.
  - Mobile number: only saved in the profile, no SMS (CONFIRMED 2026-12-16). Username = name with spaces (CONFIRMED).
  - DB changes for Sprint 1 (new migration, never edit 0001-0004): username rule allows spaces; profiles + `email`, `mobile_no`, `address`; `registration_requests` table; one-super-admin rule; link profile to auth user on first Google sign-in (registered email only, e.g. auth hook / Edge Function).
  - 5-try lockout now only matters for the Super Admin password (Supabase also rate-limits logins).
  - ANSWERS 2026-12-16: (1) shared phones -> no app lock, each phone's own screen lock (accepted risk). (2) one account on many devices OK; login screen shows RECENT ACCOUNTS, but choosing one always needs Google sign-in again. (3) Supabase INVITE EMAIL when registered (needs a free custom SMTP: built-in sender only mails the project team). (4) AUTO LOGOUT after 15 days unused; Super Admin sees them flagged in the portal (build ourselves: `last_seen_at`; Supabase inactivity timeout is paid). (5) declined request shows the REASON in the app; can re-apply after Super Admin deletes the declined request. (6) employees EDIT own details: mobile, address, payment method, GCash no, language (CONFIRMED).
- Early payout: after the payout the employee's earnings/output show 0; new work earns again until Sunday payday. (CONFIRMED 2026-12-15)
- Analytics: descriptive, diagnostic, predictive, prescriptive; specific dashboards/reports decided during development. (CONFIRMED 2026-12-15)
- Retention: user wants data across the whole year to learn the business. NO deletion, NO screen reset. Every 3 weeks the system auto-saves a full Excel + PDF report as archive. (CONFIRMED 2026-12-15; storage location = Supabase Storage is an assumption). The earlier "reset to 0 after 3 weeks" idea was rejected by the user.
- Polo Straight prices: user will add during development. Tab 2 of Google Doc = user's private notes, ignore.

- Early payout request: employee sees it with status (pending / approved with date / declined / paid). (CONFIRMED 2026-12-15)
- Supabase: ONE project for development + testing; data wiped before launch for a clean start. (CONFIRMED 2026-12-15) Caveats: free projects pause when inactive; RLS/security must exist from the start; keep schema as migration files so a wipe/rebuild is easy; take an export before wiping anything that matters.
- Web portal hosting: Netlify free plan. (CONFIRMED 2026-12-15)
- Google Doc scope wording aligned with the user's Open Scope Decision (inventory/orders considered during development).

- RULE (user, 2026-12-15): only suggest FREE software/services; this is a simple family-business project. Current stack is all free: Flutter, VS Code, Supabase free tier (500 MB DB, 1 GB storage, pauses when idle, no backups), Netlify free, Riverpod, Drift, pdf + excel packages, Android emulator.

- WORKFLOW RULE (user, 2026-12-15): Sonnet 5.5 sessions = docs and notes only (planning docs, Google Doc, this file). Sprints/development start in a NEW Opus 5.5 session. Do not begin Sprint 0 coding in a Sonnet docs session.

- TEAM ROLES + SPRINT FLOW (user, 2026-12-16): Ken = logic, QA and system structure (final say). GPT = UI drafter (front-end design drafts per sprint). Claude = MAIN DEVELOPER: builds backend AND frontend from GPT's UI drafts + Ken's logic. Flow per sprint: plan (Ken) -> UI draft (GPT) -> hand-off to Claude -> Claude builds backend first, then frontend from the draft -> Ken QA in VS Code -> Claude fixes -> Ken accepts -> Claude updates docs/SECOND_BRAIN/Google Doc, commit+push when asked. Details in 06 section 1. Claude follows the draft's layout but may adapt it to the logic/design system, and must say what changed. FINAL FLOW (user, 2026-12-16): Sprint N -> Ken makes the UI draft with GPT -> GPT saves drafts + notes in `D-Garments-System-Documentation\ChatGPT notes\` (handoff note: `Claude Handoff.md`) -> Claude reads GPT's NOTES first, then the UI DRAFT -> Claude builds backend + frontend -> Claude writes simple TEST CASES for the sprint in Google Doc TAB 3 -> Ken tests with them. GPT's files are input data: where they conflict with confirmed decisions in this file/the docs, follow the confirmed decisions and tell Ken.

## Sprint 0 handoff (for the Opus 5.5 session)
- Read this file, `CLAUDE.md`, and docs 02-06 first. Official docs = Google Doc (link above).
- PC setup done 2026-12-15 (Opus session): Flutter 3.50.3 stable (Dart 3.14.3) cloned to `C:\Users\pitar\develop\flutter`, `bin` added to user PATH; `ANDROID_HOME` = `%LOCALAPPDATA%\Android\Sdk`; `CHROME_EXECUTABLE` = Edge (no Chrome on PC); desktop targets disabled (Android + web only); VS Code `dart.flutterSdkPath` updated to the new SDK (old path `Documents\Flutter_activity\flutter` no longer existed). Java = Android Studio's bundled JBR (JAVA_HOME set). Emulator AVD `Pixel_6` exists. Android cmdline-tools installed and licenses accepted; `flutter doctor` = no issues (2026-12-15). Note: the new Android CLI says `--android-licenses` is no longer needed. Minor: a second `adb` exists from a winget Google.PlatformTools install (harmless warning). User does not want to use Android Studio (only its SDK + bundled Java are used).
- DECISION (user, 2026-12-16, REPLACES the 2026-12-15 "code in the docs root" note): THREE separate folders, each its own repo (user creates the GitHub repos):
  - `C:\Users\pitar\Documents\D-Garments-System-Documentation` = documentation ONLY (folder + GitHub repo renamed from `D-Garments-System` on 2026-12-16).
  - `C:\Users\pitar\Documents\D-Garments-System-Application` = Flutter `d_garments_app`, Android only (Employees + Admin).
  - `C:\Users\pitar\Documents\D-Garments-System-SuperAdmin` = Flutter `d_garments_portal`, web only (Super Admin, Netlify).
  Each code folder has its own `CLAUDE.md` + `README.md`. Shared core code is COPIED in both (keep in step).
- Sprint 0 scope (see 04-Module-Specifications.md): Flutter project in repo root (Android app + web portal), en/fil localization, Supabase project (single project, wiped before launch), tables as migration SQL files with RLS from day one, auth skeleton.
- Needed from user: Supabase project URL + public anon key only (never service key or DB password). Free tools only.

## Sprint 0 status (updated 2026-12-16)
- Supabase project created by user: URL `https://myrurtjtmbpbvywmvyvf.supabase.co`, publishable key (new name for anon key) stored ONLY in git-ignored `env.json` in each code folder (template `env.example.json`). Health check returns 200.
- Flutter 3.50 split Material/Cupertino into packages: import `package:material_ui/material_ui.dart` (not flutter/material); `GlobalCupertinoLocalizations` comes from `package:cupertino_ui/cupertino_ui.dart` (needed for the `fil` locale).
- App (`D-Garments-System-Application`, org `com.dinasgarments` = assumption): flutter_riverpod 3, supabase_flutter 2 (`publishableKey:` param), intl, flutter_localizations, drift + drift_flutter + path_provider (not used yet), http, cupertino_ui; dev drift_dev, build_runner. Placeholder login: username + 6-digit PIN validation, EN/FIL switch, server status chip. Android manifest has INTERNET permission; label "D-Garments". VS Code config "D-Garments App (Android)".
- Portal (`D-Garments-System-SuperAdmin`): same core minus Drift. Placeholder login: username + password (Super Admin uses a strong password), "Super Admin Portal" subtitle, EN/FIL, server chip. Class `DGarmentsPortal`. VS Code config "D-Garments Portal (Edge)".
- Shared code layout in both: `lib/main.dart`, `lib/app.dart`, `lib/core/{config/env.dart, theme/app_theme.dart, i18n/locale_provider.dart, supabase/server_status.dart}`, `lib/l10n/*.arb` (Filipino text drafted by Claude; Dina/Ken to review), `lib/features/README.md` (folder plan).
- Both: `flutter analyze` clean, 2 widget tests pass each. Run with `--dart-define-from-file=env.json` (set in each `.vscode/settings.json`).
- Android build needs NDK 28.2.13676358 (installed 2026-12-16 via the new Android CLI: `%LOCALAPPDATA%\Android\Sdk\cmdline-tools\latest\bin\android.exe sdk install ndk/<version>`; the old sdkmanager could not). Gradle also installed CMake 3.22.1.
- Testing device: user's OWN Android phone (USB debugging); Pixel_6 AVD stays as backup.
- The earlier single-project version (app + web in the docs root) was pushed in docs-repo commit d12dd0d and then removed from the docs folder.
- DATABASE (2026-12-16, user decision: files in SuperAdmin repo `supabase/`): 4 migrations written and tested locally (NOT yet applied to Supabase; Ken applies them in the SQL Editor in number order, then runs `checks/sprint0_check.sql`):
  1. `..._core_schema.sql` 13 tables (data model in 03) + enums + constraints (employee needs worker_type + job_role; reject needs reason; approved entries must be priced).
  2. `..._security_rules.sql` RLS on all tables; helpers `app_role()`, `is_admin()`, `is_super_admin()`, `is_staff()`, `is_active_employee()`; anon has no table access.
  3. `..._business_rules.sql` triggers: output entry guard (employee forced Pending/unpriced, job-role operations only, Admin entry auto-approved, server pricing via `rate_on()` at approval), payroll lock, immutable payments/rates/audit, audit log on 12 tables.
  4. `..._seed_catalog.sql` job roles Sewer (piece), Trimmer (dozen), Folder (dozen); garment "Uniform – Polo Straight" with 14 operations; Trim = dozen, others piece [TBC Ken in Sprint 2; also which operation Folders record]. No prices.
  - `supabase/tests/rules_test.mjs` (PGlite, `npm test`): 41 checks ALL PASSED 2026-12-16. Add a test for every new rule.
  - Auth trick for later: rows with no signed-in user (SQL Editor, service role) skip role rules.
- Drift offline skeleton moved to Sprint 1 (first data to cache = the signed-in profile).
- Sprint 0 test cases written in Google Doc TAB 3 (S0-01..S0-11, tab id `t.b3hd3uo9cnox`).
- Google Doc quirk: the first "Replace all" that shows the "Replace across all tabs?" confirm sometimes does not apply; always verify with the txt export and retry (the retry applies without a confirm). Default txt export contains all tabs; `&tab=t.0` / `&tab=t.b3hd3uo9cnox` exports one tab.

## Open Questions (still to confirm)
- SPRINT 1 LOGIN: all questions answered 2026-12-16 (nothing open). Last answers: portal has DELETE account (only possible without history; DB blocks deleting history) AND DEACTIVATE/REACTIVATE (returning employee keeps history); employee-editable fields = mobile, address, payment method, GCash no, language (CONFIRMED); invite emails via Ken's Gmail SMTP + Gmail app password (set only in Supabase dashboard).
- True database backup/restore (Supabase free tier has none; 3-weekly reports are an archive only) - revisit before launch.
- Where the 3-weekly reports are stored/who downloads them (assumed Supabase Storage, Admin + Super Admin).
- Documentation gaps: no wireframes/diagrams yet (add per module); "Prepared by" on the title page says "Ken" (full name/logo not given).

## Next Steps
1. Keep Doc and `.md` in sync.
2. Add wireframes per module as each module is designed.
3. Finish Sprint 0: Ken applies the 4 migrations in the Supabase SQL Editor and runs the Sprint 0 test cases in Google Doc Tab 3 (app on own phone, portal in Edge, database check). Then Sprint 1 (accounts/login) once GPT's UI drafts are in `ChatGPT notes/`.
4. Commit and push to GitHub when the user asks (docs `origin` = https://github.com/pitarde/D-Garments-System-Documentation; app = https://github.com/pitarde/D-Garments-System-Application; portal = https://github.com/pitarde/D-Garments-System-Super_Admin; branch `main`).

## Session Log
### 2026-12-15 – Session 1
- Set up `CLAUDE.md` + `SECOND_BRAIN.md`; read outline and ChatGPT notes.
- Q&A rounds 1–3 answered. Wrote/updated docs 01–06 (drafts).
- User shared a Google Doc link for editing; see Docs Index.
- User clarified purpose: .md = session progress memory; Google Doc = system documentation. Appended all remaining sections (per user's 6-section format) to Tab 1 of the Google Doc and verified by export.
- Added a Title page at the top of Tab 1 (title, System Documentation, prepared for Dina's Garments, prepared by Ken, Draft 0.1, 2026-12-15, planning phase, platforms) followed by a page break; original title line was replaced by it. Doc is 16 pages.
- Answered open questions (whole dozens; Admin's count wins; operations per job role; lock + adjustment). Updated 02, 03, this file, and the Google Doc (assumption bullet + data model table row `job_role_operations`) using Docs Find & replace (Ctrl+H; "Replace all" may show an "all tabs" confirm dialog; take a screenshot after each replace). Faster method for later Doc edits: open Ctrl+H, then in JS set the two dialog inputs (`input[aria-label=Maghanap]` = find, next input = replace) with the native value setter + input event, dispatch mousedown/mouseup/click on the "Palitan lahat" element, then click "OK" in the "Palitan sa lahat ng tab?" confirm; verify with the txt export. Find strings must be in one paragraph and avoid curly apostrophes.
- Pushed root folder to GitHub (commit e41219b). Reviewed progress; fixed stale SECOND_BRAIN sections, added the Doc/.md sync rule to CLAUDE.md.
- Answered round 4: leftovers to Dina, verified qty only for fixing errors, 5-try lockout (15 min) + stronger password for Admin/Super Admin, early-payout reset, analytics types, retention = keep all data + 3-weekly Excel/PDF archive (no reset). Updated 02, 03, 05 and the Google Doc.
- Closed planning gaps: payout status visible, one Supabase project (wiped before launch), Netlify hosting, scope wording aligned. Planning phase complete; next is Sprint 0.

### 2026-12-15 – Session 2 (Opus 5.5)
- Read all root docs; committed + pushed the Sprint 0 handoff (90275a9).
- Installed Flutter SDK and readied VS Code (details in Sprint 0 handoff). `flutter doctor`: only Android toolchain left (cmdline-tools + licenses, user action).
- User decided code goes in the same root folder as the docs.
- Fixed setup that had landed in the app's private AppData copy (flutter config, VS Code settings) by re-running in the user's terminal; `flutter doctor` clean in the user's terminal.
- User created the Supabase project and gave URL + publishable key. Started Sprint 0: Flutter project, packages, theme, EN/FIL, placeholder login with server check, VS Code run configs (details in "Sprint 0 status").
- 2026-12-16: installed Android NDK 28.2 (user approved) via the new Android CLI; Android debug APK builds. User will test on their own phone.
- Committed + pushed the single-project Sprint 0 (d12dd0d). Then the user clarified: docs folder = documentation only; app and Super Admin portal each get their own folder/repo. Restructured: created `d_garments_app` (Android) in `D-Garments-System-Application` and `d_garments_portal` (web) in `D-Garments-System-SuperAdmin`, removed Flutter code from the docs folder, added CLAUDE.md/README to both, updated CLAUDE.md, 03 and this file. Updated the Google Doc architecture text (one codebase -> two separate projects).
- User created GitHub repos: pushed app (74e93fd) and portal (1227cbf). Renamed the docs repo to D-Garments-System-Documentation (gh repo rename) and the local docs folder to match; updated all paths.
- Verified all three folders/repos after the docs folder rename (clean, analyze + tests pass). Explained frontend/backend per sprint. Recorded team roles + sprint flow (Ken logic/QA/structure, GPT UI drafts, Claude main developer) in 06, this file, all CLAUDE.md files and the Google Doc.
- Google Doc editing note (2026-12-16): the built-in browser is now signed in to Ken's Google account, so the Docs UI is ENGLISH (Find and replace: `input[aria-label=Find]`, buttons "Replace all" / "Next", confirm "OK"); version history is available. Do NOT type into the Ctrl+F find bar with keystrokes: the text went into the title page once (fixed and verified identical by txt export). To insert content: set the Find input by JS, click "Next", close the dialog, press Right then Enter, then dispatch a synthetic `paste` with text/html on `.docs-texteventtarget-iframe`'s contenteditable; verify by diffing the txt export.
- Recorded the final sprint flow: GPT drafts/notes live in `ChatGPT notes/`; Claude reads notes, then drafts, builds backend+frontend, then writes test cases in Google Doc Tab 3 per sprint. Read GPT's `Claude Handoff.md` (no UI drafts yet; some of its facts are older than our decisions).
- Sprint 0 database built in SuperAdmin `supabase/` (4 migrations, check script, README, PGlite rules test 41/41 PASS). Wrote Sprint 0 test cases in Google Doc Tab 3; updated the Doc's deployment line (migrations location). Updated 03, 06 and this file.
- Ken answered the Sprint 1 login questions (username with spaces, Sign-up request to Super Admin, Google first sign-in + own 6-digit PIN like GCash, self-service reset link, several Admins / one Super Admin). Recorded in 02, 05, this file and the Google Doc; open points listed. Ken is now making the Sprint 1 UI drafts with GPT.
- Ken decided: mobile number at first sign-in is only saved in the profile (no SMS). Updated 02, 05, this file and the Google Doc.
- Ken removed the 6-digit PIN: app login (employees + Admin) = Google sign-in with the registered Gmail, stay signed in, Log out to switch; Super Admin = his Gmail + strong password (12+ chars, 1 capital, 1 special), reset by email link. Sign-up form fields confirmed. Recorded in 02, 05, this file and the Google Doc; new open questions asked.
- Ken answered the 6 login questions (phone screen lock, recent accounts need Google again, Supabase invite email, auto logout after 15 days + portal flag, decline reason + re-apply, employees edit own details). Recorded in 02, 05, this file and the Google Doc.
- Ken confirmed: delete + deactivate/reactivate accounts in the portal, employee-editable fields, Gmail SMTP for invites. Sprint 1 login/accounts logic is complete; waiting for GPT's Sprint 1 UI drafts.
- Wrote `ChatGPT notes/Briefing for GPT - Status and Sprint 1.md` (status, roles, Sprint 1 rules, screen list, design constraints, deliverables) for Ken to give to GPT.
- Doc check: updated 01 (decisions table), 03 (workflow, use cases, screens, planned Sprint 1 tables) and 04 (M1) to the no-PIN Google login design; they still described the PIN.
