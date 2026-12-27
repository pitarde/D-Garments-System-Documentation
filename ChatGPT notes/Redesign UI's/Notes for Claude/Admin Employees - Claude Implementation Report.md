# Dina’s Garments · Admin Employees implementation report

Implement the final **Employees** list and employee record screen. Reuse the final Admin Requests styles and existing employee, attendance, and payment record services.

- [Interactive Admin Employees preview](../Admin%20Employees%20Preview.html)
- [Employees storyboard](../Admin%20Employees%20Preview.png)
- [Admin Requests preview](../Admin%20Requests%20Preview.html)
- [Paid request storyboard](../Admin%20Paid%20Request%20Preview.png)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

The preview uses sample contact details and records. **Allow time in again** is a simulated, testing-only action.

## Employees list

- Match Admin Requests with the white brand header, top-right Profile shortcut, navy `#123B5D` headings and bottom navigation, light gray-blue `#F5F7FA` background, and white bordered cards. The bottom tabs are **Home**, **Requests**, **Employees**, and **Analytics**. The active Employees tab uses a white icon and light teal label `#B4E5DB`.
- Use **Employees** with the line **Find an employee and check their records.** Provide **Search name**, a single-selection **All / Inside / Outside** control, and the Job role filter. Apply the three filters together and show the result count. Match names case-insensitively.
- Show employee name, work location, job role, today’s status, a **Request waiting** badge when applicable, and **Not yet paid** with the amount. Make the full row tappable with a chevron. Include status text so its meaning does not depend on color.
- Show **No employees match these filters.** when the result is empty. Show **Clear filters** when any filter is active. Clearing resets all three and returns focus to search. Preserve filters, list scroll, and focus on the last employee when returning from their details.

## Job role · Sort by

- Put a compact **Sort by** trigger under **Job role**, using the same label-and-chevron treatment as Your Output. The trigger wraps its content. The white dropdown opens beneath it and fits the longest choice.
- Start with **All job roles**, followed by the app’s available roles. The preview shows **All Around** and **Sewer**. Keep numeric counts out of the choices.
- Highlight the current choice in soft blue and expose the selected state to assistive technology. Selecting a role closes the menu and updates the employee results. A tap outside or Escape closes it and Escape returns focus to the trigger.
- Use native button semantics and visible keyboard focus. The menu opens and closes immediately.

## Employee details and linked records

1. Open a details page with an **Employees** back header, employee name, location, and job role. Hide the bottom tabs while viewing details.
2. Use a soft blue profile card (`#E8F0FA`) for **Work location**, **Job role**, **Mobile number**, **Address**, **Payment method**, and **Today**. These values are read-only here. The Super Admin manages account edits.
3. In **Request waiting for payment**, show the awaiting request with the sent date, status, day and piece counts, amount, and payment method. Open that exact request in the existing Admin Requests detail flow. When none is waiting, show **No request waiting.**
4. In **Days not yet requested**, show the date, **Recorded** status, piece count, estimate, and **Auto time out** when applicable. Open the workday pop-up from the card. When the section is empty, show **No days waiting to be requested.**
5. In **Paid history**, show each paid request with paid date, **Paid** badge, days, pieces, settled amount, and method. Open that exact paid request in Admin Requests and reuse its read-only workday flow. Use request IDs so multiple payments on the same date stay distinct. Returning from any linked request should take the user back to the employee detail. Retain employee context and scroll where supported.

## Pop-up flows and animation

### Unrequested workday

Tap the workday to open a centered, read-only pop-up. Show the date, applicable status badges, estimated output, and piece count. The captured auto-time-out example shows **₱0.00**, **0 pieces**, and **No operations recorded.** If other unrequested records have operation details, use the app’s existing read-only breakdown. X and system Back dismiss the pop-up and restore focus to the workday card.

### Allow time in again

- Show **Allow time in again (testing)** for the eligible timed-out employee when the app exposes the testing feature. Keep the **Testing only.** label.
- Open **Allow time in again?** with the employee name, **Cancel**, **Allow time in**, and X. Cancel, X, or system Back keeps the prior status.
- On successful allowance, show **Time in again allowed · waiting for the employee**. The preview changes Today to **Not timed in** and replaces the action with this status. Use the app’s testing-only attendance mechanism and its returned state. The employee still needs to time in.

| Trigger | Motion |
| --- | --- |
| Open either centered pop-up | Fade the panel in over 180 ms with ease-out. Fade the dim backdrop separately over 180 ms with ease-out. |
| Dismiss either centered pop-up | Fade out over 150 ms with ease-out, then restore focus. After a successful time-in allowance, focus the replacement status. |
| Open or close Sort by, update results, or navigate to a detail screen | Apply the view change immediately in the preview. Use the existing app transition for linked routes. |

Use no bounce or scaling for the Employees pop-ups. Honor reduced motion and update the final state immediately. Keep focus within the modal, preserve visible focus, and allow modal content to scroll on narrow screens.

## Acceptance checks

- Name, location, and role filters combine correctly. Job role uses the compact Sort by menu, highlights the active choice, and resets correctly.
- Opening and returning from an employee preserves filters and restores focus. Account fields are read-only.
- Awaiting and Paid cards open the correct request and return to the employee. An auto-time-out badge opens the corresponding unrequested-day details.
- Canceling the testing action leaves the employee timed out. Confirming replaces the action with the waiting-for-employee status.
- Verify keyboard focus, X and system Back, reduced motion, and touch target spacing on a narrow phone.
