# Dina’s Garments · Your Output implementation report

Implement the final **Your Output** screen in the worker app. Match the Record Input design and use the app’s existing work records, payment eligibility rules, status values, and navigation.

- [Interactive Your Output preview](../Your%20Output%20Preview.html)
- [Your Output storyboard](../Your%20Output%20Preview.png)
- [Record Input preview](../Record%20Input%20Preview.html)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

The interactive preview uses sample data. Use it to inspect the layout and motion. Tap **Sort by**, open an **Awaiting** workday, then try **Request payment**. The preview simulates submission.

## Screen layout

- Keep the white app bar with the existing logo, **Dina’s Garments** wordmark, and notifications button. Show **Your Output** above the line **Your work and earnings, day by day.**
- Use the shared light gray-blue background `#F5F7FA`, navy headings and primary actions `#123B5D`, and muted slate supporting text `#526575`.
- Use a soft blue weekly summary card with fill `#E8F0FA` and border `#CBDCED`. Show the week range and total pieces across the top. Place **Not yet paid**, the large peso amount, and the smaller **available to request** amount below. Show **No work days available to request.** when there are no eligible days.
- Under **Work days**, show the number of days in the current view. Each row shows the date, status badge, piece count, right-aligned estimated amount, and a chevron. Use shared status colors, including amber for **Awaiting**. The text on this screen is **Awaiting**.
- Place the navy **Request payment** action with a banknote icon at the right above the bottom navigation. Disable it when no days are eligible.
- Keep the white navigation bar with **Input**, **Output**, **History**, and **Profile**. Highlight the active Output icon and label in teal `#106961`. Keep tab backgrounds transparent on tap and hover, and retain visible keyboard focus. Use the existing app destinations and History badge logic.

## Sort by dropdown

- Show a single compact **Sort by** trigger. Size it to its label and chevron. Point the chevron down when closed and up when open.
- Anchor a white dropdown directly below and to the left of the trigger. Size it to its longest label. Use compact rows, a subtle shadow, and soft blue for the current choice.
- Show **All statuses**, **Recording**, **Recorded**, and **Awaiting** in that order. Omit numeric counts from the menu. The default is **All statuses**. Selecting a choice filters work days by status, closes the menu, and updates the visible day count. The weekly summary and payment eligibility cover the whole week and stay independent of the filter.
- If there are no matching days, show only **No days in this status**. A tap outside or Escape closes the menu. Support keyboard access and expose the selected option to assistive technology.

## Workday details pop-up

1. Open a centered pop-up over a dimmed screen when a workday row is selected. Use the shared white modal style with rounded corners, safe-area margins, and internal scrolling for a long breakdown.
2. Use the selected date as the title and put an **X** in the top-right corner. Show the status badge and shift timestamps under the title. Bold **Time in** and **Time out**. Keep the actual timestamps at normal weight.
3. Show a breakdown table with **Operation**, **Pieces**, **Rate**, and **Amount**. Put the style on a secondary line below its operation. Right-align the numerical columns and show **Total** for pieces and amount at the bottom. The sample Awaiting workday contains 12 pieces of Hemming at ₱1.50 and 12 pieces of Trim at ₱1.00, totaling 24 pieces and ₱30.00.
4. End the content at the total row. The top-right X and system Back dismiss the pop-up. Omit the bottom Close button and the old **Estimated until Dina pays it.** line.

## Request payment flow

1. Show the unpaid total separately from the eligible amount. The preview has 36 pieces and ₱102.00 unpaid. Only the recorded day worth ₱72.00 is available to request. The existing Awaiting day worth ₱30.00 remains part of the unpaid total.
2. Open a centered **Request payment?** confirmation. Show the eligible day count and total in a soft blue panel, for example **1 day · ₱72.00**. Explain that the days are sent to Dina for review and the request cannot be canceled after sending. Provide **Cancel**, **Send request**, and the top-right **X**.
3. Cancel, X, and system Back close the confirmation and leave the workdays as they were. Send request submits only the eligible days. Use the app’s eligibility checks and existing request service. Keep the current eligibility and request amount confirmed by the app. Block repeated submission while sending. If the request fails, retain the confirmation context and show a retryable error. Mark workdays as Awaiting only after a successful request.
4. On success, dismiss the confirmation first, update the eligible days to **Awaiting**, and show the green **Payment request sent** message. The balance still counts those days as unpaid. Recalculate the amount available to request and disable the button when eligibility is empty. When the current status filter would hide the updated days, switch to **Awaiting**. If the filter is already **All statuses** or **Awaiting**, keep it.

## Animation details

| Event | Motion | Timing |
| --- | --- | --- |
| Open workday details or payment confirmation | Scale the centered modal from 97% to 100% and fade it in. Fade the dim backdrop in separately. Keep the underlying list stationary. | Modal 190 ms with `cubic-bezier(.22, 1, .36, 1)`. Backdrop 180 ms ease-out. |
| Close or cancel a modal | Pop out from 100% to 95% while fading to zero. Restore focus to the initiating control after dismissal. | 165 ms ease-in. |
| Successful payment request | Play the modal pop-out, then fade the affected rows in as they rise 8 px. Fade the success banner in from 45% to full opacity as it rises 4 px. | Exit 165 ms. Rows 260 ms ease-out. Banner 230 ms ease-out. |
| Open, select, or close Sort by | Toggle the menu and chevron immediately. Update the visible list immediately after selection. | No motion. |

Honor reduced motion by applying final states immediately. Use the existing modal focus handling, announce successful submission to assistive technology, and keep keyboard focus visible. If the payment action is disabled after success, move focus to **Sort by**.

## Acceptance checks

- The compact dropdown shows exactly four labels with no counts. Selecting an empty status shows only **No days in this status**. Selecting All statuses restores the complete list.
- A workday opens the correct dates, timestamps, styles, quantities, rates, and totals. Time in and Time out are bold. The X is the only visible dismissal control.
- The confirmation shows the eligible amount even when a status filter is active. Canceling preserves all statuses and balances. A successful request moves only eligible days to Awaiting and leaves the unpaid total intact.
- Verify both pop-up animations, the successful request feedback, reduced motion, and layout on a narrow phone.
