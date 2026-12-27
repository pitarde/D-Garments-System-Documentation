# Dina’s Garments · History and Notifications implementation report

Implement both screens in the worker app using the existing theme, navigation, payment history, and admin activity data. The previews use sample records to demonstrate the layout and motion.

- [Interactive History preview](../History%20Preview.html)
- [History storyboard](../History%20Preview.png)
- [Interactive Notifications preview](../Notifications%20Preview.html?from=history)
- [Notifications storyboard](../Notifications%20Preview.png)
- [Your Output preview for shared styling](../Your%20Output%20Preview.html)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

## Shared design

- Use the existing Dina’s Garments logo and wordmark, navy `#123B5D` headings and actions, muted slate `#526575` secondary text, and light gray-blue `#F5F7FA` page background. Use white cards with subtle `#D8E1E8` borders and rounded corners.
- Keep the **Input**, **Output**, **History**, and **Profile** bottom tabs on History. Highlight History with a teal icon and label `#106961`. Keep tab backgrounds transparent during pointer and touch interaction, with a visible keyboard focus indicator.
- Use centered white pop-ups up to 350 px wide in the web reference, with 21 px corners, a dim backdrop, and room to scroll on smaller screens. Keep navigation and dismissal controls reachable and support reduced motion.

## History

### Payment list

Show **History** and **What Dina has paid you, newest first.** Sort settled payments by payment timestamp descending. Each tappable row shows **Paid** with the payment date, the payment method and number of included days, the amount in green `#226341`, and a chevron. Preserve distinct payments even when their dates match. Keep the tab bar in place while the list scrolls.

Hide the visible scrollbar in the History list and its pop-up. Keep scrolling available on touch, with a wheel or trackpad, and by keyboard. Preserve the user’s list position when dismissing a pop-up.

### Payment summary and included workday

1. Selecting a payment opens the centered **Paid [date]** summary. Show the **Sent** timestamp, **Days included**, one tappable row per workday, **Total**, and **Payment method**. Each included workday row shows the date, green **Paid** badge, paid amount, and chevron. The top-right **X** closes the summary.
2. Selecting an included workday changes the content **inside the same pop-up**. Show the workday date, green **Paid** badge, and timestamps with **Time in** and **Time out** in bold. Show a table with **Operation**, **Pieces**, **Rate**, and **Amount**, with the style below the operation and total pieces and paid amount at the bottom.
3. The workday view has two controls. The top-right **X** dismisses the entire pop-up and returns to the History list. **‹ Go back**, below the table, returns to the payment summary, with focus and scroll restored to the included workday. System Back and Escape also go back one level while viewing a workday. From the summary, they close the pop-up.
4. Preserve the selected payment and use its settled amounts and breakdown. The storyboard follows a ₱72.00 cash payment into its one included workday. The preview also contains GCash payments and payments with multiple workdays.

### History animation

| Action | Motion |
| --- | --- |
| Open payment summary | Fade the centered pop-up from 0% to 100% opacity over 170 ms with ease-out. Fade the backdrop over 180 ms with ease-out. |
| Open an included workday | Slide the incoming content right to left, from +24 px to 0, and fade it from 35% to 100% opacity over 185 ms with ease-out. Keep the outer modal and backdrop in place. |
| Go back to payment summary | Slide the incoming summary content left to right, from −24 px to 0, and fade it from 35% to 100% opacity over 185 ms with ease-out. |
| Dismiss the whole pop-up | Fade from 100% to 0% opacity over 150 ms with ease-out, then restore focus to the payment row. |

Use opacity only for opening and closing the outer pop-up. The inner slides make one pass with no bounce, zoom, or overshoot. Keep one modal focus scope and one backdrop throughout the History drill-down.

## Notifications

### List and return navigation

- Open Notifications from the bell on **Input**, **Output**, or **History**. Use a full-page view with a white header, a top-left **X**, and the Dina’s Garments brand. Show **Notifications** with **Changes by the admin** below. The bottom tabs are hidden on this view.
- Group admin changes by date, newest first within and across groups. Use compact white rows with a type icon, action title, actor and time, and a chevron. Use **Output updated** with a bell on soft blue, **Output line added** with a plus on pale teal, and **Output line removed** with a minus on pale amber. Read the actor and dates from the existing event records.
- On the Notifications page, X returns to the tab that opened it. Preserve the originating screen’s navigation state where supported.

### Notification detail and animation

1. Tapping any notification opens a centered pop-up. Use the notification type as the title and show a top-right **X**. The detail card shows **Workday**, **Changed by**, and **Updated at**. Use the affected workday and the actual event timestamp for their respective fields.
2. Use a centered pop-in from 97% to 100% scale and 0% to 100% opacity over 190 ms with `cubic-bezier(.22, 1, .36, 1)`. Fade the backdrop in separately over 180 ms with ease-out.
3. X, system Back, or Escape dismisses the detail and returns focus to the notification row. Scale from 100% to 95% and fade to zero over 165 ms with ease-in. Keep the list’s scroll position. Closing a detail keeps the Notifications page open.

With reduced motion enabled, open, close, and change modal views immediately. Keep controls accessible by keyboard and give each pop-up an accessible name from its title.

## Acceptance checks

- History lists payments newest first and keeps the list scrollable with the scrollbar hidden.
- An included workday opens within the existing History pop-up and displays the correct operation, style, pieces, rate, and paid total.
- History **Go back** slides back to the correct payment summary. The workday **X** closes the entire pop-up. System Back goes back one level. Opening and closing the outer pop-up produces a fade with no bounce.
- Each worker tab’s bell opens Notifications and the page’s X returns to the originating tab. All three notification types open the matching workday, actor, and timestamp.
- Verify focus restoration, system Back, reduced motion, and scroll behavior on a narrow phone.
