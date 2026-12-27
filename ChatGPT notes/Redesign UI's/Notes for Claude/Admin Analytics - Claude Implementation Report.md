# Dina’s Garments · Admin Analytics implementation report

Implement the final **Analytics** and **Reports** screens for Dina’s admin account. Reuse the app’s analytics, style catalog, reporting, and archive data. The preview uses December sample data and simulates sharing.

- [Interactive Admin Analytics preview](../Admin%20Analytics%20Preview.html)
- [Analytics and Styles storyboard](../Admin%20Analytics%20Preview.png)
- [Reports storyboard](../Admin%20Reports%20Preview.png)
- [Admin Home preview](../Admin%20Home%20Preview.html)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

## Analytics layout

- Use the white Dina’s Garments app bar with **Reports** at the top right. Keep the navy `#123B5D` bottom bar with **Home**, **Requests**, **Employees**, and **Analytics**. Use a white selected icon and a light teal selected label `#B4E5DB`.
- Show **Analytics**, the period control, and four summary cards for **Value of work**, **Pieces**, **Work days**, and **Not paid yet (now)**. Put the selected period’s paid amount below the current unpaid balance. Changing the period updates the period metrics and leaves the current unpaid balance tied to the current state.
- Keep **What to do**, **What happened**, **What may come next week**, **Why it changed**, **Employees against their own usual**, and **Styles** in that order. Keep recommendations and comparison states driven by the app’s analytics. Show the insufficient-data message when a prediction has fewer than two complete Monday–Sunday weeks. Use the existing employee comparison rule of 20% or more below the worker’s own prior four-week daily average, excluding days still being recorded.

## Period · Sort by

- On Analytics and Reports, show **Period** above a compact **Sort by** trigger sized around its label and chevron. Anchor the white menu below it, highlight the selected option in soft blue, and display the chosen date range under the control.
- Show **This week (Mon–Sun)**, **Last week (Mon–Sun)**, and **This month**. Open Analytics on This week. Omit **Choose date** and numeric counts.
- Selecting a preset closes the menu, restores focus to Sort by, and updates that screen. A tap outside or Escape closes the menu. Use keyboard-operable choices and expose which one is selected.
- When opening Reports, copy the current Analytics period into its independent selector. A change in Reports applies to its own summary and share actions. Returning to Analytics restores its period, chart selection, and scroll position.

## Charts and production detail

- In **What happened**, provide a segmented control for **Value of work** and **Pieces**. Render a vertical bar chart in teal `#168C88` with a labeled scale and a navy selected bar. The weekly views group by day and the monthly view groups by week.
- Selecting a bar updates the date and exact value in the readout above the chart. Make bars operable by keyboard and expose their date, value, and selection state. Distinguish periods with no recorded output from measured values. When the selected period is empty, show **No output recorded** and hide the plot.
- Omit the visible chart instruction about December and tapping a bar. Accessible labels may still describe the controls.
- Keep **Styles** as the section title. List all styles from Dina’s catalog, including styles with no output in the selected period. The preview catalog contains **Polo Straight**, **Polo Jack**, and **Blouse**. Each card shows the style name, total value, pieces and operation count when available, and a chevron. Use the app’s catalog for the production list.

## Styles pop-up and Operations without output

1. Selecting a style opens a centered pop-up. Show its name, the selected period, and summary totals for **Pieces**, **Value of work**, and **Employees**. Under **Operations**, show recorded operations in descending piece count. Each item shows pieces, value, and the number of contributing employees. Use proportional bars and a text badge for any **Behind** state supplied by the app.
2. When the selected style has catalog operations with no recorded output, show an **Operations without output** button. If the style has no output at all, show **No operations recorded in this period** in the recorded operations area and keep the button available for its catalog entries.
3. Tapping **Operations without output** slides to a new content view inside the same pop-up, using the Add Output picker pattern. Show the style, period, and the operations without output as a readable list. Do not stack a second modal or show an accordion.
4. **‹ Go back** slides back to the style summary and restores its scroll position and focus to the Operations without output button. **X** and system Back dismiss the entire pop-up and return focus to the style card. Opening another style starts on its summary.

## Reports

- **Reports** opens a full screen with a top-left back arrow. Hide the bottom navigation while on Reports. Back returns to Analytics with its view preserved.
- Show **Reports**, its own Period Sort by control, and **Employees**, **Pieces**, **Value of work**, and **Paid** summary cards. Keep the visible inclusion summary for employees, operations, payments, output lines, and workdays.
- Beneath the summary, show **Automatic 3-week archives** and the next archive’s date range and scheduled save date. Archive scheduling and immutability come from the existing service. Use actual archive status in production. The dates in the preview are examples.
- Keep two full-width actions fixed above the bottom safe area, **Share PDF** in navy and **Share Excel** in white with an outline. Each uses the selected Reports period and the app’s existing export and share flow. Prevent duplicate export taps while preparing the file and surface failures with retry feedback. The preview buttons show the selected format and period in a simulated share pop-up.

## Animation and accessibility

| Trigger | Motion |
| --- | --- |
| Open or close a Period menu | Toggle the menu and chevron immediately. Refresh affected content when a choice is selected. |
| Change the chart measure or period | Grow visible bars vertically from their baseline over 250 ms with ease-out. Selecting an individual bar updates the readout and highlight immediately. |
| Open a style or preview share pop-up | Fade the centered panel in over 180 ms with ease-out. Fade the backdrop in separately over 180 ms with ease-out. |
| Open Operations without output | Slide the incoming content right to left, from +17 px to 0, and fade it from 40% to full opacity over 185 ms with ease-out. The outer panel stays in place. |
| Go back to the style summary | Slide the incoming content left to right, from −17 px to 0, with the same 185 ms fade. |
| Dismiss a pop-up | Fade it out over 150 ms with ease-out and restore focus to the initiating control. |
| Enter or leave Reports | Switch views immediately in the preview and preserve Analytics state. |

Honor reduced motion. Use one focus scope per pop-up, visible keyboard focus, descriptive labels, and scrollable content when a list exceeds the available height.

## Acceptance checks

- Both Period menus show the three exact presets and no custom date option. Reports inherits the current Analytics period on entry and keeps its later selections separate.
- Charts switch measures, display exact selected values, and handle a period with no output. Metrics use the same filtered dataset. The week example shows **548 pieces** and **₱1,831.92** of work.
- All catalog styles remain visible. The selected style’s recorded and unrecorded operation lists stay scoped to that style and period. Go back uses the reverse slide, and X returns to the style list.
- Reports summary, export actions, and archive information run from the correct period or service. Share actions follow the existing production flow.
- Verify reduced motion, keyboard operation, focus restoration, and small-screen scrolling for both pop-up flows.
