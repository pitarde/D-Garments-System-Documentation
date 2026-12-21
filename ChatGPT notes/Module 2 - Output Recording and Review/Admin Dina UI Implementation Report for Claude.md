# Admin (Dina) UI Implementation Report for Claude

**Purpose:** Build the Admin screens in the **Android Flutter app** using the latest GPT UI draft as the visual and interaction reference. Employees also use the Android app. Only Ken's Super Admin interface is a web portal.

**Preview to inspect:** `Admin Dina UI Draft.html` (open with VS Code Live Server).  
**Supporting decisions:** `Admin (Dina) Screens - Needs for UI Draft.md` and `Admin Dina UI Draft - Claude Notes.md` in this folder.  
**Date:** 2026-12-19.

The preview is a concept with fictional people, amounts and catalog data. Use the existing app, schema, and real records. Do not copy demo amounts, dates, or rates into production.

## Screen map and navigation

Bottom navigation: **Home · Requests · Employees · Profile**. Keep the chosen tab visible and preserve list/filter state when returning from a detail screen.

| Screen | Main information | Main interaction |
|---|---|---|
| Home | Waiting payment requests, priced subtotal, today's inside-worker status, warnings for Rate pending and zero-output reasons | Tap a summary to open the matching list |
| Requests | Awaiting/Paid chips with counts; search; each request card shows employee, type, role, sent date, days, pieces, total, payment method, and Rate pending | Open a request |
| Request review | Employee identity, payment method, sent date, reviewer, days, full priced total, pending-rate count | Inspect a day; Mark as paid when eligible |
| Day details pop-up | Date/time, day total, operation cards with Boss/Style, pieces, rate, amount, and change note | Read first; use small per-line menu for Edit/Delete; secondary Add missing line |
| Edit/Add line pop-up | Boss, Style, Operation, pieces | Save a corrected or missing line |
| Mark as paid pop-up | Full total, Cash/GCash (prefilled), GCash number if relevant, optional note | Confirm full payment |
| Employees | Search, worker type/job role filters, today's inside-worker status, unpaid amount, open-request indicator | Open employee detail |
| Employee detail | Read-only profile, unpaid days, open request, paid history | Open a day or request |
| Profile | Dina's account and language settings | Change password or log out |

## Visual direction

- Follow the preview's light Material 3 look: navy `#123B5D` for primary actions and headings, teal `#168C88` for selected navigation and secondary emphasis, gold `#D99A32` as a small accent.
- Status colors: info blue `#2563A6` for Recording/Recorded, warning orange `#A85B00` for Awaiting Dina/Rate pending, green `#287A4B` for Paid, red `#B42318` for destructive actions.
- Keep one strong action per screen. Mark as paid stays pinned at the bottom of Request review. Use at least 48 dp touch targets.
- The revised day pop-up is **information first**. Show day total, then readable operation cards. Edit and Delete belong in a small labeled actions menu on each line. Add missing line is secondary. Do not put large Edit/Delete buttons under every operation.
- Dialogs should scroll internally, stay within about 420 dp width, and fit 360×640 portrait and 640×360 landscape. In confirmation pop-ups, Cancel is left with a red outline; confirm is right in navy. Destructive actions are red and require confirmation.
- Provide English and Filipino strings, including status, empty, error and confirmation text. Icon-only controls need accessible names and long-press labels.

## Workflow and state rules

1. **Payment request timing:** no fixed payday. Employees request payment when ready. One request contains all their timed-out unpaid days. Only one request may be open per employee, and the employee cannot cancel it.
2. **Request states:** employee days are Recording, Recorded, Awaiting Dina, then Paid. Dina reviews and pays; there is no separate Approved step.
3. **Review order:** show Awaiting requests oldest first. Paid requests show newest first; load 10 then See all. Search by employee name. Show an empty state for each filter.
4. **Review ownership:** show which admin is reviewing. Prevent another admin from paying the same request. Enforce this on the server as well as in the UI. The preview's reviewer switch is only a demonstration.
5. **Rate pending:** calculate each line from its Boss + Style + Operation rate. Exclude a missing-rate line from the displayed priced subtotal and clearly flag it. Disable Mark as paid until every line has a valid price; explain that Ken must set the rate.
6. **Corrections:** Dina may change pieces, Boss, Style, or Operation; add a missing line; or delete a line. Re-resolve the rate whenever the Boss/Style/Operation key changes. Show a readable change note in employee day details and notify the employee. Keep old/new values, editor and timestamp in the audit history.
7. **Payment:** always pay the full eligible request. Prefill Cash/GCash from the employee profile and let Dina change it. Show the GCash number when selected. Save the paid date automatically and allow an optional note. Confirm before recording payment.
8. **Paid corrections:** Ken confirmed admins may edit Paid output. Update the Paid request amount and payment record to the recalculated amount, show **Adjusted by [admin name]**, and retain the previous amount and change details in the audit history. Keep the original paid date and record the adjustment time separately. If a changed line has no rate, block finalizing the monetary adjustment until Ken supplies a price.
9. **Outside workers:** do not show time in/out for outside workers. Their output and payment requests still appear in Dina's review. Today's attendance summary applies to inside workers only.
10. **Permissions:** Ken handles accounts, sign-up requests, new Bosses, Styles and rates in the Super Admin portal. Dina's account fields in Employee detail are read-only.

## Implementation states to include

- Loading, no internet, retry, empty requests, empty employee list, and no historical days.
- A request with a Rate pending line and a disabled payment action with a reason.
- Another admin reviewing; payment unavailable to Dina until ownership changes.
- Successful edit/add/delete with recalculated totals and a visible change note.
- Zero-output day with its reason visible.
- Payment confirmation, success, and a clear failure state that cannot create duplicate payment on retry.
- Paid request after adjustment, displaying its updated amount and **Adjusted by [admin name]**.

## Boundaries and unresolved details

The Home counts and people shown in the preview are examples. Ken has not selected final Home metrics. Use the confirmed request and review flow without binding product logic to these sample numbers. The full Boss/Style/Operation catalog and final rates are separate inputs; use real catalog identifiers and prices when available. The draft does not define cash settlement outside the updated payment record, so do not invent a separate transfer/refund flow.

The earlier `Module 2 Implementation Report for Claude.md` predates the request-based payment flow. For the Admin app, use Claude's newer briefing and Ken's subsequent answers summarized here.
