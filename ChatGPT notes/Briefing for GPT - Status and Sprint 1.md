# Briefing for GPT – Project status and Sprint 1 UI drafts
Written by Claude, 2026-12-16. Give this file to GPT before drafting. Where this file and older notes disagree, **this file wins** (it reflects Ken's latest decisions).

## 1. Who does what
| Who | Role |
|---|---|
| Ken | Owner: business logic, QA, system structure. Final say on everything. |
| GPT | **UI drafter**: screen drafts and UI notes for each sprint. |
| Claude | Main developer: builds the backend (Supabase) **and** the frontend (Flutter app + portal) from GPT's drafts and Ken's logic; writes test cases. |

**Sprint flow:** Ken asks GPT for the sprint's UI drafts → GPT saves drafts and notes in `D-Garments-System-Documentation/ChatGPT notes/Sprint N/` → Claude reads GPT's notes, then the drafts → Claude builds backend then frontend → Claude writes test cases (Google Doc, Tab 3) → Ken tests.

## 2. The system in one paragraph
Dina's Garments Piece-Rate Management System replaces a paper logbook. About 31 workers (11 inside the workshop, 20 outside) record the garment operations they finish; Dina (Admin) approves; pay is computed from approved output × the operation's rate; weekly payroll (Mon–Sun, payday Sunday) plus early payouts on request. Two separate apps:
- **Android app** (Flutter) – Employees (inside and outside) and Admin (Dina, several admins possible).
- **Web portal** (React web site, desktop browser – switched from Flutter Web on 2026-12-17; drafts in HTML/CSS stay a good fit) – Super Admin (Ken, exactly one): accounts, prices, monitoring, analytics, audit. The Super Admin never approves, enters output or pays.

## 3. Where we are (2026-12-16)
- Planning: done (docs `01`–`06`, Google Doc).
- **Sprint 0 (setup): built**, Ken is testing it. Both projects run with a placeholder sign-in screen; the database (13 tables, security rules, catalog with Uniform – Polo Straight and its 14 operations) is written and being applied in Supabase.
- **Sprint 1 (Accounts and Login): built 2026-12-17** from GPT's Module 1 drafts and palette; Ken is testing it. Claude's changes to the drafts: bottom menu only after login, one request-status screen, Overview = simple counts.
- **Next for GPT: Module 2 – Garments, operations and price list** (Super Admin edits prices with effective dates; Admin views; employees see only their job role's operations). Save drafts in `ChatGPT notes/Module 2 - Price List/`.

## 4. Sprint 1 rules (decided by Ken – draft the screens to match)
**App – Employees and Admin (same login):**
1. App opens on two choices: **Login** and **Sign up**.
2. **Sign up** = a form sent to the Super Admin: full name, Gmail address, mobile number, address, worker type (Inside / Outside), job role (e.g. Sewer, Trimmer, Folder). GPT may propose extra fields; Ken confirms. Bottom button: **Submit**. After submit: a "request sent" state.
3. Request status the person can see: pending / declined **with the reason** from the Super Admin. A declined person can apply again after the Super Admin deletes the declined request.
4. **Login = "Sign in with Google" only**, with the Gmail the Super Admin registered. Any other Google account is refused (needs an error message). **There is no PIN.**
5. After login the app goes to the screens of the role: **Employee home** or **Admin home** (Sprint 1 only needs simple placeholder homes with the user's name and a **Log out** button).
6. The user **stays signed in** when the app is closed. **Log out** ends it. The Welcome/login screen (laid out like Ken's KinetixFSL login: Email + Password + Forgot password, Log in, or continue with Google) shows **recent accounts** under "Use a saved login" used on this phone; tapping one still asks for Google sign-in again.
7. Accounts not used for **15 days** are logged out automatically (a pop-up on the Welcome screen explains why).
8. **My profile**: the employee can edit **mobile number, address, payment method (Cash / GCash), GCash number, language (English / Filipino)**. Name, role, worker type and job role are shown read-only.

**Portal – Super Admin:**
1. **Login** with email + password (no Google button needed here). Password rule: at least 12 characters, 1 capital letter, 1 special character. "Forgot password" sends a reset link to the email.
2. **Sign-up requests** list (pending / declined) → open a request → **Approve and register** (creates the account; Supabase sends an invite email) or **Decline with a reason**; **Delete** a declined request.
3. **Accounts** list (employees and admins): search/filter by role, worker type, active/inactive; flag accounts **logged out after 15 days without use**.
4. **Create / edit account**: name (username = the person's name, spaces allowed, e.g. "Ken Pitarde"), Gmail, mobile, address, role (Employee / Admin), worker type and job role (employees only), payment method, GCash number.
5. Account actions: **Deactivate**, **Reactivate**, **Delete** (Delete is only possible for accounts with no output/payment history – the screen must explain this when it is refused).

## 5. Design constraints for every draft
- Users are not technical: big, clear buttons and text; one main action per screen; few taps.
- Every label must exist in **English and Filipino** (the user can switch). Please give both texts in your notes.
- App: Android phone, portrait. Portal: desktop browser (wide screen, tables and side menu are fine).
- Built with Flutter **Material 3**; keep to standard components (app bar, cards, list tiles, text fields, filled buttons, chips, dialogs, snackbars) so the build matches the draft.
- Current theme: uniform blue `#1E5AA8` as the main color (GPT may propose a full palette).
- Show states, not only the happy path: loading, empty list, error (e.g. no internet, Google account not registered), success.
- No real personal data, emails or passwords in drafts – the documentation repos are **public**.

## 6. What to deliver for Sprint 1
Save in `ChatGPT notes/Sprint 1/`:
1. `Sprint 1 UI Notes.md` – for each screen: name, who uses it (role), purpose, fields (with EN + FIL labels), buttons/actions, what happens after each action, navigation to/from, states (loading/empty/error/success), and the data it shows or saves.
2. The drafts themselves (images, PDF or exported mockups), one per screen, named like `App-01-Welcome.png`, `Portal-02-SignUpRequests.png`.
3. Update `Claude Handoff.md` so it matches this briefing (it is older: it says backend details are still open and that Claude only does the backend – both are out of date).

## 7. Where to read more (public)
- Documentation repo: https://github.com/pitarde/D-Garments-System-Documentation (`SECOND_BRAIN.md` = full decision log; `02-Requirements.md` FR-1…FR-3b = Sprint 1 rules).
- Google Doc (official documentation): link in `SECOND_BRAIN.md`.
