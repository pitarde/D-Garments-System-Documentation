# Module 1 — Accounts and Login

Status: screen inventory only. UI drafts have not started. This list follows the briefing dated 2026-12-16 and current decisions. Personal data shown in any future draft will be fictional placeholders only.

## Android app — Employees and Admin

1. **Welcome / Entry** — presents Login and Sign up choices.
2. **Sign-up Form** — collects full name, Gmail address, mobile number, address, worker type (Inside / Outside), and job role. Submit sends a request for Super Admin review.
3. **Request Sent** — confirms the request was submitted and is awaiting review.
4. **Request Status** — shows Pending or Declined; a declined request includes the Super Admin's reason. A person may apply again after the Super Admin deletes the declined request.
5. **Google Sign-in** — registered Gmail only; no PIN flow. An unregistered account receives a clear error.
6. **Session / Recent Accounts** — shows recently used accounts on the device; selecting one still requires Google sign-in. Explain automatic logout after 15 days without use.
7. **Employee Home (placeholder)** — signed-in employee's name and Log out action for Module 1.
8. **Admin Home (placeholder)** — Dina/admin's name and Log out action for Module 1.
9. **My Profile** — editable: mobile number, address, payment method (Cash / GCash), GCash number, language (English / Filipino). Read-only: name, role, worker type, job role.
10. **Log-out Result** — ends the current session and returns to the entry/login state.

## Desktop web portal — Super Admin

1. **Super Admin Login** — email and password, password visibility control, Forgot password link. Password rule: at least 12 characters, one uppercase letter, and one special character.
2. **Forgot Password** — requests a reset link and confirms the request without exposing account details.
3. **Password Reset Result** — confirmation and next-step messaging for the reset-link flow.
4. **Portal Home** — minimal Module 1 landing page with Super Admin identity and account-management navigation.
5. **Sign-up Requests List** — pending and declined views; search/filter as appropriate; loading, empty, and error states.
6. **Sign-up Request Details** — displays submitted fields; Approve and register or Decline with reason. Approval creates the account and triggers an invite email.
7. **Decline Request Dialog** — requires a reason before declining.
8. **Delete Declined Request Confirmation** — explains the action; deleting permits the applicant to apply again.
9. **Accounts List** — employees and admins; search/filter by role, worker type, active/inactive; flag accounts inactive after 15 days without use.
10. **Create Account** — name (username; spaces allowed), Gmail, mobile, address, role (Employee / Admin), employee-only worker type/job role, payment method, and GCash number.
11. **Edit Account** — relevant account fields, with role-specific fields shown conditionally.
12. **Account Actions** — Deactivate, Reactivate, and Delete. Explain when Delete is unavailable because output/payment history exists.
13. **Delete Account Restriction Dialog** — says accounts with output or payment history cannot be deleted.
14. **Portal Log out** — ends the Super Admin session and returns to login.

## Shared states and design requirements

- English and Filipino labels for every screen and user-facing message.
- Loading, empty, success, and error states, including no internet and unregistered Google account cases.
- Large, clear controls with one primary action per screen and few steps.
- Android portrait layout for app screens; wide desktop layout for the portal.
- Material 3 components; use the unified palette draft in `UI Theme Preview`.

## Review before UI drafting

- Confirm whether this inventory includes the right screens and flows.
- Field validation specifics and exact copy for declines/errors can be decided while drafting.
- This file is an inventory only; no visual mockups are included.
