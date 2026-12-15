# D-Garments System – Second Brain

Persistent project memory. Read this first in every new session; update it before ending a session.

## Project Overview
- **Product:** Dina's Garments Piece-Rate Management System (app + web portal).
- **Stack:** Flutter (Android app for Employees/Admin, Flutter Web portal for Super Admin), Supabase (Ken's own account) backend. Proposed: Riverpod, Drift (SQLite) offline sync, intl (en/fil), pdf + excel exports.
- **People:** Ken = Super Admin/developer/maintainer (web). Dina = Admin (app, production). Employees: 11 inside + 20 outside (~31).
- **Method:** Agile, per-module. Planning phase first. Docs = numbered `.md` files in root.
- **Workflow:** user prompts in Claude Code desktop; runs/tests in VS Code.

## Current Phase
Planning COMPLETE (gaps closed 2026-12-15); next is Sprint 0 setup. Earlier note: first full draft of the system documentation is complete in the Google Doc (title page + all 6 sections) and mirrored in the `.md` files. Repo pushed to GitHub (pitarde/D-Garments-System, branch `main`). Waiting on the user to answer the open questions below before Sprint 0.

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
- `ChatGPT notes/` – earlier ChatGPT notes (no extra requirements)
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
- Login: 6-digit PIN; strict per-account separation on shared devices.
- Offline-first with later sync. UI English + Filipino. Exports PDF + Excel.
- No deductions/bonuses now (future). First garment: Uniform (Polo Straight), 14 operations: Collar prep to body, Join Shoulder, Attach Sleeve, Side Close, Prep Sleeve, Overlock Placket, Pocket, Hemming, Button Hole, Marking, Button Sew, Trim, Packing, QC. Many more styles later; prices supplied later.

- Outside work: Dina's verified-quantity step is ONLY for fixing human error in counts (worker's or Dina's); normally the logged quantity is simply approved. (CONFIRMED 2026-12-15)
- Per-dozen leftovers: not credited to any worker; Dina (admin + owner) handles them. (CONFIRMED 2026-12-15)
- Lockout: 5 wrong tries -> locked 15 min (Super Admin can unlock sooner). Admin and Super Admin use a stronger password instead of a 6-digit PIN. (CONFIRMED 2026-12-15)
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

## Sprint 0 handoff (for the Opus 5.5 session)
- Read this file, `CLAUDE.md`, and docs 02-06 first. Official docs = Google Doc (link above).
- PC state checked 2026-12-15: Git, Node.js, VS Code (Dart + Flutter extensions) installed; Android SDK + emulator present but no emulator device/phone connected; Flutter SDK and Java NOT found on PATH (user to install Flutter, e.g. via VS Code "Flutter: New Project" which offers to download it, then run `flutter doctor`; ask before downloading anything).
- Sprint 0 scope (see 04-Module-Specifications.md): Flutter project in repo root (Android app + web portal), en/fil localization, Supabase project (single project, wiped before launch), tables as migration SQL files with RLS from day one, auth skeleton.
- Needed from user: Supabase project URL + public anon key only (never service key or DB password). Free tools only.

## Open Questions (still to confirm)
- True database backup/restore (Supabase free tier has none; 3-weekly reports are an archive only) - revisit before launch.
- Where the 3-weekly reports are stored/who downloads them (assumed Supabase Storage, Admin + Super Admin).
- Documentation gaps: no wireframes/diagrams yet (add per module); "Prepared by" on the title page says "Ken" (full name/logo not given).
- Needed from user for Sprint 0: Supabase project URL + public anon key (never the service key/DB password); confirm Flutter SDK / Android device availability.

## Next Steps
1. Keep Doc and `.md` in sync.
2. Add wireframes per module as each module is designed.
3. Sprint 0: Supabase project (dev/prod) + Flutter project setup. Then Sprint 1 (accounts/login).
4. Commit and push to GitHub when the user asks (remote `origin` = https://github.com/pitarde/D-Garments-System, branch `main`).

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
