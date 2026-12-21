# Module 2 employee screens — Claude handoff

Updated 2026-12-19. Preview: `Your Output - Daily Recording.html` (existing preview path; refresh the browser to see the latest design).

## Confirmed by Ken
- Bottom navigation has **Record Input** and **Your Output** as separate destinations.
- Record Input is where the employee times in, adds/edits work during the day, and times out to submit the daily output.
- Your Output lists the employee's output day by day and shows an operation table, amount by operation, and daily earnings total.
- Both inside and outside employees time in/out; one session per employee per day.
- Zero-output time out is allowed only with a reason, shown to Dina.
- After time out, Dina can directly correct submitted output. Dina reviews final weekly output for payroll.

## Preview behavior
- Record Input is the initial screen. Add Output and Time Out open dialogs so employees do not navigate through many pages.
- Style and Operation use searchable pickers with recent choices. Operations are filtered by style. Only Polo Straight has an operation catalog in this preview.
- Your Output shows the current day's entries and a daily total row. Production should show past days in the day-by-day list.
- The HTML uses **sample rates from an earlier image solely to demonstrate the earnings table**. These are not final prices. It shows estimated earnings until Dina approves, then an approved label. Do not implement these sample rates as business data.
- Time out with no pieces requires a free-text reason; that reason is visible to Dina.
- This is a local UI demo with in-memory data, no backend connection.

## Decisions still needed
- Confirm what “Boss” means, and whether employees select it or an assigned work order supplies it.
- Provide the full style/operation catalog and final prices. Decide whether workers see only assigned choices or the full catalog.
- Define payroll rounding, rate-effective dates, and corrections after payroll finalization.
- Confirm whether a Dina correction after prior approval needs another approval. The preview requires it.

## Implementation notes
Persist work entries and attendance; submit the day's set atomically on time out. Prevent duplicate sessions/submissions. Distinguish estimated from approved pay, and calculate confirmed earnings only with approved quantities and valid rates. Keep a correction audit trail. Add English/Filipino copy, offline/error states, and a proper daily-history view in production.
