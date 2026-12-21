# Admin (Dina) UI Draft — GPT Handoff

**Source:** `Admin (Dina) Screens - Needs for UI Draft.md` from Claude, plus Ken's answers on 2026-12-19.  
**Preview:** `Admin Dina UI Draft.html` — open with VS Code Live Server. This is a sample interaction draft with no backend connection. Dina and employees use Android applications. Ken alone uses the web portal.

## Confirmed screens and navigation

Bottom tabs: **Home · Requests · Employees · Profile**.

- **Home:** request count/priced subtotal, inside-worker attendance snapshot, and warnings. Figures in the preview are illustrative; Ken's preferred metrics remain open.
- **Requests:** Awaiting and Paid chips, search, employee cards with days, pieces, amount, method, and Rate pending flag. Awaiting oldest first; Paid newest first (10 then See all in production).
- **Request review:** employee identity, payment method, days, priced total, pending-rate count, reviewer name, pinned Mark as paid button.
- **Day details:** output lines grouped by day with Boss, Style, Operation, pieces, rate, and amount. Dina can edit, add, or delete a line, including after payment. Changes must be shown to the employee and trigger a notification.
- **Mark as paid:** full amount, Cash/GCash method, optional note, automatic paid date. Disabled if a rate is pending or another admin is reviewing. Payment is in full.
- **Employees:** list and detail with read-only account fields, unpaid days, open request, and paid history.
- **Profile:** admin account actions and language.

## Confirmed business rules

- No fixed payday. Employee presses Request payment whenever needed. One request contains all timed-out unpaid days, only one open request per employee, and employee cannot cancel it.
- Dina reviews and pays. There is no separate Approved status. Day statuses: Recording, Recorded, Awaiting Dina, Paid.
- Outside workers **do not time in or time out**. Their output and payment request review still follows the same flow. This supersedes the earlier GPT direct-user decision for outside workers.
- Several admins may work. Show who is reviewing a request and prevent two admins from paying it. The preview includes a reviewer switch to demonstrate the disabled action; production needs a server-enforced ownership/transaction rule.
- Admins **may edit paid output**. After an edit, update the Paid request amount and payment record to the recalculated total, and show **Adjusted by [admin name]**. Store adjustment time and before/after values in the audit history so the change can be traced. The preview marks Adjusted by Dina. Keep the original payment date, and record the adjustment time separately.
- Rate = Boss + Style + Operation. Missing rate lines are excluded from the priced subtotal and block Mark as paid until Ken sets the price.
- Job-role operation access: Sewer excludes Marking, Trim, Packing, QC; Trimmer/Folder sees only those four; All Around sees all.
- Accounts, sign-up requests, new Bosses, Styles and prices belong to Super Admin Ken's portal, not Dina's app.

## Draft limitations and implementation guidance

- Preview names and money are fictional; it does not save edits or send notifications.
- Add/Edit line form is simplified. Production must filter Style by Boss, Operation by Style, and resolve the correct rate after any change. Never keep a stale rate when Boss, Style, or Operation changes.
- Production should keep an audit trail for edits and deletion, including changes made after Paid. The current Paid amount is revised; retain the previous amount in the audit trail. Recalculate with the rate for the current Boss + Style + Operation. If the new combination has no rate, do not finalize the adjustment until the Super Admin sets one.
- Complete all English/Filipino labels, 360×640 and 640×360 layouts, loading/empty/error states, 48 dp touch targets, and scrollable pop-ups.
- The earlier `Module 2 Implementation Report for Claude.md` predates the request-based payment flow. Use Claude's newer briefing and these confirmed Ken answers for the Admin module.

## Remaining implementation detail

Ken decided the Paid request amount and payment record are revised. The UI draft does not model any real cash collection or transfer caused by a difference; Claude should record the adjustment clearly and avoid silently changing history. Ask Ken if a later workflow needs to settle a cash difference outside the revised record.

## Day details redesign (2026-12-19)

Ken asked the day pop-up to prioritize employee output over editing controls. The updated `Admin Dina UI Draft.html` displays the date/time and day total first, then one compact card per operation with Boss/Style, pieces, rate, amount and any change note. Edit/Delete live behind a small, labeled actions menu for each line. Add missing line is a secondary footer action. Keep the total and Rate pending count visible while Dina reviews the details. In Flutter, use an accessible 48 dp menu target and do not make destructive buttons visually dominant in the read view.
