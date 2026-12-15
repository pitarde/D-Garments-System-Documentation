# D-Garments System – Claude Code Instructions

This file is loaded automatically at the start of every session.

## Required at session start
1. Read `SECOND_BRAIN.md` (project memory: decisions, status, session log).
2. Read any other `.md` docs in the root folder the user has added (project idea, requirements).

## Required at session end (or after any meaningful change)
- Update `SECOND_BRAIN.md`: current status, decisions made, changes done, next steps, and append an entry to the Session Log.
- Keep all documentation as `.md` files in the project root (`D-Garments-System`).

## Documentation rules
- The `.md` files are progress memory/working notes. The official system documentation is the Google Doc (link in `SECOND_BRAIN.md`), following the user's 6-section format.
- When a decision or requirement changes, update both the relevant `.md` and the Google Doc. Never overwrite the user's own text in the Doc; keep assumptions marked as such until confirmed.
- Commit and push to GitHub (`origin`, branch `main`) only when the user asks.

## Tooling rule
- This is a simple family-business project: only suggest and use FREE software, services and packages (free tiers are fine if they are enough). Say so when something would cost money, and offer a free alternative.

## Project summary
- Garments management system: cross-platform app (Flutter) + admin website/portal (Flutter web).
- Backend/database: Supabase (to be discussed after the user's docs are read).
- Dev workflow: user prompts changes in Claude Code desktop; user runs and tests the app in VS Code.
- Methodology: Agile, developed module by module. Planning comes before development.
