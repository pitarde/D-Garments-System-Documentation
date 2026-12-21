# 06 – Development and Quality
Status: UPDATED 2026-12-21 to match how the project was actually built.

## Development and Quality
### Development Approach and Milestones
Agile development, one module per sprint. Each sprint builds one module's backend and frontend together and is accepted by Ken before the documentation is updated.

#### Team roles (decided by Ken, 2026-12-16)
| Who | Role | Responsible for |
|---|---|---|
| Ken | Owner of logic, QA and structure | Business logic and rules, system structure, acceptance testing in VS Code, final approval of each sprint. |
| GPT (ChatGPT) | UI drafter | Front-end design drafts (screen layouts) for each sprint, made at Ken's request. |
| Claude (Claude Code) | Main developer | Builds the backend and the frontend from GPT's UI drafts and Ken's logic, writes tests, updates the documentation. |

#### Sprint flow
1. **Plan:** Ken confirms the sprint's module, logic and rules.
2. **UI draft:** Ken creates the screen drafts with GPT.
3. **Hand-off:** GPT saves the drafts and notes in the `ChatGPT notes` folder of the Documentation repository; Claude reads the notes first, then the drafts.
4. **Build:** Claude builds the backend first (tables, security rules, server functions), then the frontend from the drafts, and reports any change made to a draft and why.
5. **Test cases and QA:** Claude writes simple test cases for the sprint in Tab 3 of the Google Doc; Ken runs them in VS Code (own phone for the app, Edge for the portal); Claude fixes what Ken reports.
6. **Accept and record:** Ken accepts the sprint; Claude updates the documentation; code is committed and pushed when Ken asks.

#### Project history
| Sprint | Content | Status |
|---|---|---|
| 0 | Supabase project, Flutter app and portal projects, database tables, security rules and business rules | Done, test cases passed |
| 1 | Module 1 – Accounts and Login (app and portal) | Done, test cases passed |
| 2 | Module 2 – Output Recording, Payment Requests and Review (employee and Dina, connected to the database, offline and live) | Done, test cases passed; a few retests pending |
| 3+ | Modules 3 to 8 (see Module Specifications) | To implement |

#### Screen layout check (Ken's rule, 2026-12-16)
Every new or changed screen must pass a layout check before it counts as done.
- **App:** real landscape layout; essentials fit a small phone without scrolling (360×640 dp and 640×360 dp); cards and dialogs about 420 dp wide at most; one main button pinned at the bottom; same look for the same action; destructive actions red and confirmed; Cancel left and confirm right in dialogs; 48 dp touch targets; dropdown lists as wide as their box; status always visible; always light mode; screen-reader labels; English and Filipino.
- **Portal:** works from 360 to 1440 px wide; one card per line under 600 px, two up to 999 px, tables from 1000 px; overview first; one main button; confirmed destructive actions; empty, loading and error states; keyboard use; always light mode; English and Filipino.
- Every change report says which points were checked and whether it was seen on a phone or in a browser.

### Testing Plan and Acceptance Criteria
- **Automatic tests (run before each change is accepted):** the app (about 77 tests, including 360×640 and 640×360 screens in English and Filipino and offline behavior), the portal (about 20 tests plus code checks), and the database rules (117 checks: roles, security, pay rules, price rules).
- **Test cases for Ken (Tab 3 of this document):** Sprint 0 (S0), Sprint 1 (S1) and Module 2 (M2) tables with steps, expected results and a result column. All were run by Ken; failures were fixed and retested.
- **Device tests:** Ken's own Android phone for the app and Edge for the portal.
- **Still to do before go-live:** a parallel run with the paper logbook for a few weeks, a backup and restore test, and security checks with real accounts.
- **Acceptance examples:**
  - An employee's earnings equal pieces times the price of the operation.
  - A price change does not change earlier lines.
  - A request can be paid once; a request with an unpriced line cannot be paid.
  - Offline entries sync without duplicates.
  - Only the reviewer can change or pay a request.
  - Each module is accepted by Ken, and by Dina for admin features.

### Deployment and Environment Setup
- One Supabase project is used for development and testing; its data is wiped before launch so the system starts clean.
- Database changes are migration files in `D-Garments-System-SuperAdmin/supabase/migrations/`, with an automatic rules test run before each change is applied.
- The Android app is installed from an APK (Play Store optional later). The portal is hosted on Netlify's free plan (not deployed yet).
- Three repositories on GitHub: Documentation, Application and Super_Admin; code is committed and pushed when Ken asks.
- Account emails need Ken's Gmail app password set in Supabase and the Edge Function deployed.

### User Training and Support
- A short guide in English and Filipino with screenshots.
- Hands-on sessions for employees, Dina and Ken; new workers are told to check Spam for the account email.
- The paper logbook remains as a fallback during the pilot period.

### Maintenance and Future Enhancements
- Ken maintains the system; setup and recovery steps are written in the repositories' README files and the Sprint 1 setup guide.
- Planned modules are listed in Module Specifications (catalog and prices, oversight, analytics, reports and archive, outside workers, go-live).
- Future ideas: deductions and bonuses, more roles, push notifications, iOS, GCash or bank integration, a link with other business systems.
