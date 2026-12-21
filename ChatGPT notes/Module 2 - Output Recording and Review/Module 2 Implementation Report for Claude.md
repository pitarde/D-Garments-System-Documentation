# Module 2 Implementation Report for Claude

**Date:** 2026-12-19  
**Status:** Ken requested implementation of the redesigned employee output flow.  
**Primary UI reference:** `Your Output - Daily Recording.html` in this folder. Refresh the browser if it was already open.  
**Related notes:** `Your Output - Claude Notes.md`.

## Purpose

Give employees a fast daily way to record completed garment operations, submit the final day's work to Dina at time out, and see their daily output and earnings. Dina reviews or corrects submissions and uses approved weekly output for payroll. Implement this in the existing Flutter app and Supabase structure; inspect the current schema and Module 1 work before changing data structures.

## Confirmed decisions from Ken

1. The employee bottom navigation has two distinct destinations: **Record Input** and **Your Output**.
2. **Record Input** contains Time in, Add Output, the current day's editable entries, and Time out & Submit.
3. **Your Output** is a day-by-day record. For each day it shows operations, quantities, earnings per operation, and a daily total table.
4. Both inside and outside employees time in and time out.
5. Each employee may have **one session per day**. After time out they cannot time in again that day.
6. A day with zero recorded output can be submitted at time out **only with a reason**. Dina sees that reason.
7. Time out finalizes and submits that day's output to Dina. The employee can no longer edit that submission.
8. Dina can directly correct submitted output. She reviews the employee's final output for the week before payroll.
9. Piece-rate pay is based on output. Time in/out does not introduce hourly pay.
10. The weekly payroll period is Monday–Sunday, with payday Sunday, per the project briefing. Early payouts may exist, but their UI and calculation are outside this Module 2 draft.

## Employee flow to implement

### Record Input

- Before time in, show a clear Time in action and an empty daily record.
- On Time in, create/activate today's session and show the recorded start time. Prevent a duplicate session for the same employee and business day.
- Add Output opens a short form from the same screen. Fields: Boss/work source, garment Style, Operation, completed quantity in pieces. Show clear labels and validation. Quantity must be a positive whole number in the current draft.
- New entries appear immediately in Record Input. The employee may edit their own entries while the session is active.
- Use searchable pickers for Style and Operation. Put recent choices first; show only operations for the chosen style. The full style list will be large, so avoid a long dropdown. Keep the selected Style visible and clear the Operation when Style changes.
- Time out opens one summary of the day's entries and asks for confirmation. If there are zero entries, require a nonempty reason instead.
- On successful Time out, record the end time and submit the day's entries/reason to Dina. Show a submission receipt/status. The employee cannot edit or start another session that day.
- If submission fails, keep the employee's unsent work available, show a retry path, and do not claim success.

### Your Output

- Keep this distinct from Record Input in bottom navigation.
- Show a list of dates. Selecting a date opens or expands its operation table.
- Table columns: Operation, Pieces, Rate, Amount; show a daily total. Include Boss/Style context in row details or a grouped heading where needed.
- Show review state clearly: Recording, Submitted/Awaiting Dina, Corrected/Under Review, Approved, or other real states already supported by the schema.
- Before approval, label any amount as **estimated**. Once Dina approves, label it **approved**. If no valid rate is configured, show **Rate pending** and do not invent an amount.
- For a zero-output day, show 0 pieces, the employee's reason, the time in/out, and the review status.
- The current HTML demo displays one day only. The production screen needs a day-by-day list and should load real historical records.

## Dina's review

- Show submitted daily records with employee, date, time in/out, operation rows, quantities, and zero-output reason when present.
- Dina can correct submitted quantities. Show the corrected result to the employee in Your Output.
- Keep who changed a row, when, and the previous/new values. A correction after approval should not silently change an already finalized payroll amount.
- Dina approves the daily output. Weekly summaries for payroll use **approved quantities** and valid rates.
- Display weekly totals for the Monday–Sunday period by employee, with daily drill-down and operation totals as needed for review.

## Data and integration guidance

Use existing Supabase tables and RLS where possible. The UI needs data equivalent to: employee ID, local work date, time-in and time-out timestamps, session/submission status, zero-output reason, work source/Boss ID, Style ID, Operation ID, quantity, rate/version used for an earnings calculation, approval metadata, and correction history. Keep server-side authority for one-session-per-day, submission, review, and calculation rules. Use idempotent submit behavior so a retry cannot create duplicate daily output. Limit employee access to their own records; Dina/admin access follows the established roles.

Use the garment business timezone consistently when defining the work date and Monday–Sunday week. The current user's timezone is Asia/Manila; confirm that this is also the business timezone if the existing backend has not set it.

## Price and catalog dependency

**Do not copy prices from the HTML preview into production.** They are illustrative sample rates from an earlier image and are not confirmed as the final price list. Ken said he will provide the final rates and formula. Until valid rate data exists, the production UI should show quantities and review states, with Rate pending instead of a monetary amount. The preview has operations for Polo Straight only; other Styles are placeholders. Connect the picker to the real catalog as it becomes available.

## UI and accessibility requirements

Use the established navy/teal theme and Flutter Material 3. Make Time in, Add Output, and Time out prominent but separate. Keep touch targets large, labels visible, keyboard access and focus clear, and status/errors next to the action that caused them. Provide English and Filipino strings. Show loading, empty, offline, validation, retry, submitted, corrected, and approved states. Do not expose sample names or prices from the HTML as real data.

## Open decisions for Ken

- What does **Boss** represent in the data: supervisor, customer, production assignment, or work order? Can it be filled automatically from assigned work?
- Should an employee see only assigned Styles/Operations or the entire searchable catalog?
- What are the complete Style/Operation catalog and final rates, rate effective dates, units, rounding, and exact payroll formula?
- If Dina edits an already approved day, does it require another approval? How should corrections work after payroll is finalized?

These do not block implementation of time in/out, entry capture, submission, searchable catalog UI, and daily history. Keep money calculation and final payroll behavior behind confirmed rates/rules.

## Acceptance checks

- An inside and an outside employee can each time in once, add multiple entries, edit before time out, and submit once.
- A second time in on the same business date is refused after time out, including after app restart or retry.
- Zero-output time out requires a reason and sends that reason to Dina.
- Submitted employee entries are read-only to the employee; Dina can correct them; the employee sees the corrected result.
- Your Output shows each day, its rows, status, and daily total when valid rates exist; no fictional amount appears without a valid rate.
- Dina can review one day and see approved output in a weekly Monday–Sunday view.
- Retry after a network failure does not duplicate a session or submission.
