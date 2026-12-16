# 06 – Development and Quality
Status: DRAFT v0.1 (2026-12-15).

## 1. Development Approach and Milestones
- Agile, one module per sprint (see 04-Module-Specifications). Each sprint is a vertical slice: backend (Supabase tables, security rules, server functions) and frontend (app and/or portal screens) of one module, built together and tested together.

### Team roles (decided by Ken, 2026-12-16)
| Who | Role | Responsible for |
|---|---|---|
| Ken | Owner of logic, QA and structure | Business logic and rules, system structure, acceptance testing (runs and tests in VS Code), final approval of each sprint. |
| GPT (ChatGPT) | UI drafter | Front-end design drafts (screen layouts) for each sprint, made at Ken's request. |
| Claude (Claude Code) | Main developer | Builds the backend and the frontend from GPT's UI drafts and Ken's logic; writes tests; updates the docs. |

### Sprint flow
1. **Plan:** Ken confirms the sprint's module, logic and rules.
2. **UI draft:** Ken creates the screen drafts with GPT.
3. **Hand-off:** GPT's UI drafts and notes are saved in `ChatGPT notes/` in the Documentation folder (the handoff note is `ChatGPT notes/Claude Handoff.md`).
4. **Read:** Claude reads GPT's notes first, then the sprint's UI drafts.
5. **Build:** Claude builds the backend first (tables, security rules, server functions), then the frontend from the drafts, adapting them where the logic or the design system requires it and saying so.
6. **Test cases:** Claude writes simple test cases for the sprint in **Tab 3 of the Google Doc** (one section per sprint: steps, expected result, a column for Ken's pass/fail).
7. **QA:** Ken runs the test cases in VS Code (own phone for the app, Edge for the portal); Claude fixes what Ken reports.
8. **Accept and record:** Ken accepts the sprint; Claude updates the docs, `SECOND_BRAIN.md` and the Google Doc, then commits and pushes when Ken asks.
- Milestones: M0 setup · M1 login · M2 price list · M3 inside entry/review · M4 outside work · M5 payroll · M6 analytics · M7 hardening and go-live.
- Pilot first with a few employees, then all ~31.

## 2. Testing Plan
- Unit tests: rate lookup by date, payroll totals, dozen handling, paid-once rule, week boundaries (Mon–Sun).
- Offline tests: create entries offline, reconnect, no duplicates; retry after failure.
- Security tests: RLS per role (employee cannot read others, Super Admin cannot approve), shared-device logout.
- UI tests on real Android devices; web portal in Chrome/Edge.
- Parallel run: compare app payroll with the paper logbook for 2–4 weeks before switching fully.

## 3. Acceptance Criteria (examples)
- An employee's approved entries total equals the logbook total for the same week.
- Changing a price does not change already-approved entries.
- No entry appears in two payrolls.
- Early payout pays all approved unpaid output exactly once.
- An app used offline syncs without duplicates.
- Each module accepted by Ken (and Dina for Admin features).

## 4. Deployment and Environments
- One Supabase project is used for development and testing; its data is wiped before launch so the system starts clean (confirmed 2026-12-15). Android app installed via APK (Play Store optional later). Web portal hosted on Netlify (free plan, confirmed 2026-12-15).
- Database changes kept as migration SQL files in `D-Garments-System-SuperAdmin/supabase/migrations/`; run the automatic rules test (`supabase/tests`, `npm test`) before applying a new migration.
- Git repo for source and docs; commit per sprint.

## 5. User Training and Support
- Short Filipino/English guide with screenshots, a hands-on session for employees, one for Dina, and one for Ken.
- Paper logbook stays as fallback during the pilot.

## 6. Maintenance and Future Enhancements
- Ken maintains the system; document setup and recovery steps.
- Planned future: deductions and bonuses (cash advance, government contributions), more roles, more garments and prices, Boss unified system, push notifications, iOS build, payment integration.
