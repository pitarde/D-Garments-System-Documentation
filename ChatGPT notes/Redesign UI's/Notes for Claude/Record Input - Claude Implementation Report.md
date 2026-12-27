# Dina’s Garments · Record Input implementation report

Implement the final **Record Input** design in the worker app. The screen covers time-in, adding and editing output, time-out with or without output, and the saved day awaiting Dina’s review. Use the existing app components, shift and output services, translations, and navigation routes.

- [Interactive Record Input preview](../Record%20Input%20Preview.html)
- [Screen states before time-in, after saving an entry, and after time-out](../Record%20Input%20Preview.png)
- [Add Output pop-up storyboard](../Add%20Output%20Pop-up%20Preview.png)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

Open the HTML and select **Time in → Add output** to review the motion. The preview uses sample names, times, styles, and operations. Use the live account, date, shift, and catalog in the app.

## Layout and navigation

| Area | Final design |
| --- | --- |
| App bar | White background, existing Dina’s Garments logo and wordmark on the left, notifications button on the right. |
| Main content | Light gray-blue `#F5F7FA` surface. Show the worker greeting, **Record Input** heading, and local date above the shift card. Use navy `#123B5D` for headings and muted slate `#526575` for supporting text. |
| Shift card | Use the same soft blue `#E8F0FA` fill and `#CBDCED` border for **Not timed in yet** and **Recording today**. Both use a white status badge. The active **Recording** dot and label are steady red `#B42318`. The completed card is white with an amber **Awaiting Dina** badge. |
| Actions | Use navy `#123B5D` with white text for **Time in**, **Add output**, and **Time out**. Time in spans the action area above the navigation. Add output is compact and right-aligned in that same area. Time out spans the inside of the active shift card. |
| Today’s output | Show the entry count and a white empty state or list. Each row shows the operation, style, finished piece count, and **Edit** while the shift is active. Use subtle separators for multiple rows. |
| Bottom navigation | Use a white bar with four evenly spaced tabs labeled **Input**, **Output**, **History**, and **Profile**, with the icon above each label. Use a filled, slightly tilted clipboard with a check for Input, and simple outline icons for the other tabs. Indicate selection with the icon and label color, using teal `#106961` for active Input. Keep tab surfaces transparent on tap, press, and hover. Preserve a visible keyboard focus indicator. |

Keep the content scrollable and the bottom actions and navigation reachable on short screens. Respect safe areas and the on-screen keyboard. Connect the navigation and notifications to their existing app destinations.

## Shift states

1. **Before time-in.** Show **Not timed in yet**, the **Not started** badge, and the Time in action. Guide the user to time in before adding output.
2. **Recording.** After successful time-in, switch to **Recording today**, show the time-in timestamp and the red Recording badge, reveal Time out in the card, and transform the bottom Time in action into Add output.
3. **After saving output.** Close the pop-up, update the count, and animate the affected row into Today’s output. The example is **Collar Prep Body** for **Polo Jack**, **12 pieces**. Show the Edit action and the note that entries can be edited until time-out.
4. **Time-out with entries.** Show a confirmation with **Keep working** and **Time out**. On success, show **Day recorded**, the **Awaiting Dina** badge, both timestamps, and the green **Day saved** confirmation. Keep the list visible and read-only. Direct the worker to **Output** when they are ready to request payment.
5. **Time-out without entries.** Show **Time out with no output?** in a bottom sheet. Ask the worker for a reason and require non-whitespace text before **Submit**. **Keep working**, **X**, and system Back dismiss the sheet and leave the shift active. On successful submission, show the recorded day with an empty output list.

## Add and Edit Output pop-up

Use one centered modal over a dimmed Record Input screen. The form and both pickers are views inside the same modal. In the prototype the pop-up is at most 350 px wide, has 21 px corners, and scrolls when content exceeds the available height.

1. Open **Add output** with **Style**, **Operation**, and **Finished pieces**, plus **Cancel**, **Save output**, and **X**. The Operation control is disabled until a style is selected.
2. Tapping **Style** slides in the searchable style picker from the right. Support an empty search result. **Back to output** returns to the form with the reverse slide and retains the draft. Selecting a style pops out the picker view and returns to the form. Clear the operation if the style changed.
3. Tapping **Operation** slides in the searchable operation picker from the right. Filter the available operations by the selected style. Use the same reverse slide for **Back to output** and the same pop-out when a result is selected. Return to the form with quantity ready to enter.
4. Accept a positive whole number for **Finished pieces**. Enable Save output only when the style, operation, and quantity are valid. Disable repeat saves while the request is pending. Preserve the draft and show an error if the save fails. On success, close the modal, update the list and count, and animate the new row into view.
5. **Edit** opens the same modal with the existing values. Save updates that entry in place and animates the changed row. **X**, **Cancel**, or system Back pops out the modal and discards unsaved changes. Within a picker, **Back to output** is the in-modal navigation action. It retains the draft and uses the reverse slide.

## Animation specification

Use `cubic-bezier(.22, 1, .36, 1)` for the pop-in, picker slides, sheet entrance, and button morph. Use `ease-out` for the saved row and status feedback, and `ease-in` for pop-outs and the sheet dismissal.

| Trigger | Motion | Timing |
| --- | --- | --- |
| Successful Time in | Shrink the full-width navy button toward its right edge until it matches Add output. Fade the new label in while it rises 5 px. Update the shift card with a short upward fade. | Button 300 ms. Label 300 ms with a 75 ms delay. Shift card 230 ms. |
| Open Add output or Edit output | Centered scale and fade from 97% to 100%. Fade in the backdrop independently. | Modal 190 ms. Backdrop 180 ms. |
| Open Style or Operation | Slide picker content right to left, from +24 px to 0, fading from 35% to full opacity. Keep the outer pop-up and backdrop in place. | 185 ms. |
| Picker Back to output | Slide the form content left to right, from −24 px to 0, fading from 35% to full opacity. | 185 ms. |
| Select a style or operation | Pop the picker content out from 100% to 96% while fading it away, then show the form with the selected value. | 165 ms. |
| X, Cancel, or system Back in Add/Edit | Pop the entire modal out from 100% to 95% while fading away, then return focus to the control that opened it. | 165 ms. |
| Save output | Fade the affected row from 0% to 100% opacity as it rises 8 px into place. Use one upward movement with no bounce, overshoot, color flash, or replay on the other rows. Bring the row into view only when needed. | 300 ms. |
| Open time-out confirmation | Slide the sheet up 36 px into place while it fades in. Use the same entrance for the confirmation with entries and the reason sheet without entries. | Sheet 230 ms. Backdrop 180 ms. |
| Dismiss time-out with no output | Slide the sheet down 36 px while it fades out on X, system Back, or Keep working. | 165 ms. |
| Successful time-out | Fade in the completed shift card and Day saved confirmation while each rises 4 px. | 230 ms. |

Honor reduced motion by applying the final state immediately. Keep focus inside the modal and restore it on dismissal. After a save, focus Add output or the updated row’s Edit button without shifting the list. Announce successful time-in, output saves, and time-out to assistive technology.

## Acceptance checks

- The before-time-in and Recording cards use the same soft blue. The active Recording badge uses red, and Time out matches Add output in navy.
- Navigation uses the four exact tab labels and shows no rectangular background on touch or hover.
- Search and selection stay inside the Add/Edit pop-up. Returning from either picker preserves draft values. Changing style clears a previously selected operation.
- An invalid quantity and a blank no-output reason cannot be submitted. Failed saves keep user input available for retry.
- Saving appends one row and plays the upward fade once. Editing changes one row and leaves the count unchanged. Timing out makes existing entries read-only.
- Verify both time-out paths, X and system Back dismissal, keyboard focus, reduced motion, and a narrow screen with the keyboard open.
