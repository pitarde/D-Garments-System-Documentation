# 06 – Development and Quality
Status: DRAFT v0.1 (2026-12-15).

## 1. Development Approach and Milestones
- Agile, one module per sprint (see 04-Module-Specifications). Each sprint: plan → build in Claude Code → Ken runs in VS Code → fixes → acceptance → update docs and `SECOND_BRAIN.md`.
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
- Database changes kept as migration SQL files in the repo.
- Git repo for source and docs; commit per sprint.

## 5. User Training and Support
- Short Filipino/English guide with screenshots, a hands-on session for employees, one for Dina, and one for Ken.
- Paper logbook stays as fallback during the pilot.

## 6. Maintenance and Future Enhancements
- Ken maintains the system; document setup and recovery steps.
- Planned future: deductions and bonuses (cash advance, government contributions), more roles, more garments and prices, Boss unified system, push notifications, iOS build, payment integration.
