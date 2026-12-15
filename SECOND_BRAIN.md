# D-Garments System – Second Brain

Persistent project memory. Read this first in every new session; update it before ending a session.

## Project Overview
- **Product:** Dina's Garments Piece-Rate Management System (app + web portal).
- **Stack:** Flutter (Android app for Employees/Admin, Flutter Web portal for Super Admin), Supabase (Ken's own account) backend. Proposed: Riverpod, Drift (SQLite) offline sync, intl (en/fil), pdf + excel exports.
- **People:** Ken = Super Admin/developer/maintainer (web). Dina = Admin (app, production). Employees: 11 inside + 20 outside (~31).
- **Method:** Agile, per-module. Planning phase first. Docs = numbered `.md` files in root.
- **Workflow:** user prompts in Claude Code desktop; runs/tests in VS Code.

## Current Phase
Planning – first full draft of the system documentation is complete in the Google Doc (title page + all 6 sections) and mirrored in the `.md` files. Repo pushed to GitHub (pitarde/D-Garments-System, branch `main`). Waiting on the user to answer the open questions below before Sprint 0.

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
- Per-dozen roles (Trimmer, Folder): whole dozens only; Admin builds dozens from separated loose pieces. (assumption to confirm)
- Output tied to employee + date + operation only. Future: link to Bosses (unified system).
- Employees choose operations from a fixed in-app list; Admin decides which operations inside/outside employees do.
- Defects: employees separate them, never entered, not paid.
- One standard rate per operation; only Super Admin edits prices, effective-dated; past entries keep old rate.
- Payroll week Mon–Sun, payday Sunday. Early payout: employee requests, Admin manages; always pays ALL approved unpaid output.
- Payment: cash or GCash per employee; system records only.
- Login: 6-digit PIN; strict per-account separation on shared devices.
- Offline-first with later sync. UI English + Filipino. Exports PDF + Excel.
- No deductions/bonuses now (future). First garment: Uniform (Polo Straight), 14 operations: Collar prep to body, Join Shoulder, Attach Sleeve, Side Close, Prep Sleeve, Overlock Placket, Pocket, Hemming, Button Hole, Marking, Button Sew, Trim, Packing, QC. Many more styles later; prices supplied later.

## Open Questions (still to confirm)
- Per-dozen: confirm whole dozens only; how loose pieces get credited later. (affects payroll calc)
- Outside: who enters which quantity first; what if logged vs verified differ (assumed Admin count wins).
- Operations per employee: user said employees pick from a fixed in-app list AND that Admin decides which operations inside/outside employees do. Conflict: which applies? (affects data model `employee_operations`)
- Google Doc: user's "Open Scope Decision" says inventory/orders may be added later, but our Scope lists them as out of scope for now – align wording. Tab 2 of the Doc not yet read.
- PIN strength: lockout rules; stronger password for Admin/Super Admin?
- Exact contents of Admin vs Super Admin analytics and report list.
- Early payout: payout date rules; employee sees pending request.
- Pay for approved entries rejected after payment? (assumed locked + adjustments)
- Data retention period; backup plan (Supabase free tier has no restore).
- Hosting for the web portal; one or two Supabase projects (dev/prod).
- Polo Straight prices (needed before payroll testing).
- Documentation gaps: no wireframes/diagrams yet; "Prepared by" on the title page says "Ken" (full name/logo not given).

## Next Steps
1. User answers the open questions above (per-dozen, outside count, operations per employee first).
2. Read Tab 2 of the Google Doc; align scope wording; keep Doc and `.md` in sync.
3. Add wireframes per module as each module is designed.
4. Sprint 0: Supabase project (dev/prod) + Flutter project setup. Then Sprint 1 (accounts/login).
5. Commit and push to GitHub when the user asks (remote `origin` = https://github.com/pitarde/D-Garments-System, branch `main`).

## Session Log
### 2026-12-15 – Session 1
- Set up `CLAUDE.md` + `SECOND_BRAIN.md`; read outline and ChatGPT notes.
- Q&A rounds 1–3 answered. Wrote/updated docs 01–06 (drafts).
- User shared a Google Doc link for editing; see Docs Index.
- User clarified purpose: .md = session progress memory; Google Doc = system documentation. Appended all remaining sections (per user's 6-section format) to Tab 1 of the Google Doc and verified by export.
- Added a Title page at the top of Tab 1 (title, System Documentation, prepared for Dina's Garments, prepared by Ken, Draft 0.1, 2026-12-15, planning phase, platforms) followed by a page break; original title line was replaced by it. Doc is 16 pages.
- Pushed root folder to GitHub (commit e41219b). Reviewed progress; fixed stale SECOND_BRAIN sections, added the Doc/.md sync rule to CLAUDE.md.
