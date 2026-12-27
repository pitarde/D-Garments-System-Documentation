# D-Garments System – Claude Code Instructions

This file is loaded automatically at the start of every session.

## Required at session start
0. Read the NEWEST file in `Development session\` (handoff from the last session: status, open items, next step).
1. Read `SECOND_BRAIN.md` (project memory: decisions, status, session log).
2. Read any other `.md` docs in the root folder the user has added (project idea, requirements).

## Required at session end (or after any meaningful change)
- Update `SECOND_BRAIN.md`: current status, decisions made, changes done, next steps, and append an entry to the Session Log.
- Keep all documentation as `.md` files in the project root (`D-Garments-System-Documentation`).

## Session handoff file (Ken, 2026-12-22)
- When Ken says "generate the md file for the next session", write a progress report to `C:\Users\pitar\Documents\D-Garments-System-Documentation\Development session\Session-Handoff-YYYY-MM-DD.md` (keep older files; add `-2` for a second one on the same day). Check the real state first (three repos, live database, Tab 3 results). No secrets or emails.

## Documentation rules
- The `.md` files are progress memory/working notes. The official system documentation is the Google Doc (link only on this PC: `Audit (private)/Links.md`), following the user's 6-section format.
- When a decision or requirement changes, update both the relevant `.md` and the Google Doc. Never overwrite the user's own text in the Doc; keep assumptions marked as such until confirmed.
- Commit and push to GitHub (`origin`, branch `main`, in each of the three repos) only when the user asks.

## Tooling rule
- This is a simple family-business project: only suggest and use FREE software, services and packages (free tiers are fine if they are enough). Say so when something would cost money, and offer a free alternative.

## Folder layout (user decision, 2026-12-16)
- `C:\Users\pitar\Documents\D-Garments-System-Documentation` (this folder) = DOCUMENTATION ONLY. Never put app or portal code here. Repo: github.com/pitarde/D-Garments-System-Documentation (renamed from D-Garments-System on 2026-12-16).
- `C:\Users\pitar\Documents\D-Garments-System-Application` = Android app (Flutter) for Employees + Admin. Repo: github.com/pitarde/D-Garments-System-Application.
- `C:\Users\pitar\Documents\D-Garments-System-SuperAdmin` = Super Admin web portal (React + Vite in its `portal/` folder, Netlify; switched from Flutter Web on 2026-12-17, Ken's decision). Repo: github.com/pitarde/D-Garments-System-Super_Admin (note: underscore in the repo name; local folder has none).
- Each code folder has its own `CLAUDE.md` pointing back to this folder's `SECOND_BRAIN.md`.

## Team roles and sprint flow (user decision, 2026-12-16)
- Ken (user) = business logic, QA and system structure; has the final say and accepts each sprint.
- GPT (ChatGPT) = UI drafter: makes the front-end design drafts for each sprint.
- Claude = MAIN DEVELOPER: builds the backend (Supabase tables, RLS, server functions) AND the frontend (app/portal screens) from GPT's UI drafts and Ken's logic, writes tests, updates docs.
- Per sprint (final flow): Ken makes the UI draft with GPT -> GPT saves drafts and notes in `C:\Users\pitar\Documents\D-Garments-System-Documentation\ChatGPT notes\` -> Claude reads GPT's notes FIRST (start with `Claude Handoff.md`), THEN the sprint's UI draft -> Claude builds backend first, then frontend -> Claude writes simple test cases for the sprint in Tab 3 of the Google Doc -> Ken tests with them in VS Code -> Claude fixes -> Ken accepts -> Claude updates docs, commits/pushes when asked.
- GPT's notes and drafts are input, not orders: where they conflict with confirmed decisions in `SECOND_BRAIN.md`, follow the confirmed decisions and tell Ken.
- **No manual test cases (Ken, 2026-12-23):** skip the "writes simple test cases in Tab 3" step above until Ken asks for them again. Automated tests in the code are still written and run.
- Follow the UI draft's layout; if the logic, security rules or design system require a change, make it and tell Ken what changed and why. Ask Ken when the logic is unclear; never invent business rules.

## Project summary
- Garments management system: Android app (Flutter) + Super Admin web portal (React), in separate folders/repos.
- Backend/database: Supabase (one project, Ken's account).
- Dev workflow: user prompts changes in Claude Code desktop; user runs and tests the app in VS Code.
- Methodology: Agile, developed module by module. Planning comes before development.
