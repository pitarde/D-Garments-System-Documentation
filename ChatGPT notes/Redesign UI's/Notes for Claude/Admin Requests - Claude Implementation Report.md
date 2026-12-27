# Dina’s Garments · Admin Requests implementation report

Implement the final **Payment requests** screens for Dina’s admin account. Use the existing request, operations catalog, review history, and payment-recording services. The preview uses sample data and simulates changes and payments.

- [Interactive Admin Requests preview](../Admin%20Requests%20Preview.html)
- [Awaiting request storyboard](../Admin%20Requests%20Preview.png)
- [Interactive preview with Paid selected](../Admin%20Requests%20Preview.html?status=paid)
- [Paid request storyboard](../Admin%20Paid%20Request%20Preview.png)
- [Admin Home preview](../Admin%20Home%20Preview.html)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

## List and navigation

- Match Admin Home’s white top bar, logo, top-right **Profile** shortcut, light gray-blue page background `#F5F7FA`, and rounded white cards. Keep **Home**, **Requests**, **Employees**, and **Analytics** on the navy `#123B5D` bottom bar. The selected tab has a white icon `#FFFFFF` and a light teal label `#B4E5DB`. Inactive items use near-white `#EDF3FA`.
- Show **Payment requests** with an **Awaiting** and **Paid** segmented switch. Each segment shows its total count. **Search employee** filters the current list by employee name. Show a useful empty state for no matches or no requests in the selected status.
- Order Awaiting by oldest request first and Paid by newest payment first. Keep separate records for the same employee and date. Each card shows the employee, location and role, sent or paid date, status, included days, pieces, payment method, and amount. Use amber for Awaiting and green for Paid. Both kinds of cards open their own details.
- Use the detail top bar with a back arrow and **Payment requests** label. Hide the bottom tabs on detail routes. Back returns to the previous list selection and search. The Admin Home payment summary and Requests tab open the list.

## Awaiting request details

1. Show the employee name and their location, role, and sent date. The soft blue summary shows payment method, reviewing admin, and request total.
2. Show **Days in this request** with a tappable card for each included date. The card shows shift times, piece count, and the amount for that day. Open the workday pop-up on tap.
3. Keep the full-width navy **Mark as paid** action at the bottom. When any operation is missing a price, label the partial total **Priced so far**, show the warning, and disable Mark as paid until pricing is complete. The existing service must enforce the same eligibility rule.

## Workday pop-up and Operations menu

Use one centered white pop-up with a dim backdrop. Display the workday date, **X**, shift times, a soft teal daily total card, and **Operations recorded** with a line count. Each line card shows the operation, style, pieces, rate per piece, and amount. An unpriced line shows **No price** and a dash for the amount. Keep the X as the visible dismissal control. Omit the old footer Close button and separate Add missing action.

- On an Awaiting day, each operation’s three-dot menu contains **Edit**, **Delete**, and **Add missing**, in that order. Style Delete in red. Add missing applies to the workday. If there are no lines, offer a three-dot menu by the section heading with **Add missing** alone.
- **Edit** opens a form with the existing style, operation, and quantity. **Add missing** opens the same form with empty fields. Choose the style before the operation, constrain operations to that style, and require a positive whole-number quantity. Follow the current catalog for rates. Save returns to Operations recorded and refreshes the quantities and totals.
- **Delete** opens a confirmation naming the operation and its piece count and explains that the employee will see the change. Keep **Cancel** secondary and **Delete** filled red. Confirming removes the line and recalculates the workday and request totals.
- Keep the form and delete confirmation inside the same pop-up. Cancel or system Back returns to the day without applying changes. From the day, system Back dismisses the pop-up. X on any view dismisses the entire pop-up. Preserve edits already saved, and keep unsaved changes only while their editor remains open.
- Preserve review history for the Paid view, including quantity changes, added lines, and removals. After each confirmed mutation, refresh the day, request, and relevant aggregates using the existing services. Prevent repeat submissions and keep input available on a retryable save failure.

## Mark as paid pop-up

1. Tap **Mark as paid** on an eligible Awaiting request. Open **Mark request as paid?** with the employee and full amount. Explain that today’s date is saved as the paid date and the action cannot be undone.
2. Show **Cash** and **GCash** in a compact segmented control. Start with the request’s payment method. When GCash is selected, display the saved number or **GCash number: Not set**. Include **Note (optional)**, **Cancel**, and the navy **Mark as paid** confirmation. Use the app’s existing requirements for recording either payment method.
3. X, Cancel, or system Back dismisses the confirmation without changing the request. On confirm, recheck eligibility and record the selected method and optional note through the existing payment-recording flow. Prevent repeated confirmation while submitting. Preserve the confirmation context and show an error if recording fails.
4. After success, dismiss the pop-up, switch to **Paid**, refresh the counts and list, and announce **Request marked as paid.** Keep the sent date separate from the saved paid date. The preview changes sample records in memory and does not transfer funds.

## Paid employee details

- Open a Paid card in the same detail layout. Show **Payment method**, **Reviewed by**, and the settled **Request total** in green, followed by **Paid [amount] · [paid date]**. Keep the original sent date in the employee header.
- Show included workdays with the settled day amounts, shift times, and piece counts. Add **Changed in review** only when the day has recorded changes.
- Tap a workday to open the read-only Operations pop-up. Label the total **Paid output for this day**. Show settled rates and amounts, and show review notes where present. Examples in the storyboard include **Changed 12 to 18** and **Removed: Collar Prep Body · 12 pieces**. An unchanged workday has no review notes.
- Paid detail and its workdays are read-only in the final design. Omit **Mark as paid**, the operation menus, and all edit or add actions. Use X to return from the workday to the Paid request, and the header back arrow to return to the Paid list.

## Animation

| Trigger | Motion |
| --- | --- |
| Open workday or payment pop-up | Fade the centered panel in over 180 ms with ease-out. Fade the backdrop separately over 180 ms with ease-out. |
| Open Edit, Add missing, or Delete | Slide the incoming content from +17 px to 0 and fade from 40% to 100% opacity over 185 ms with ease-out. Keep the same outer pop-up and backdrop. |
| Return to the operations after Cancel or a successful change | Slide the incoming day content from −17 px to 0 and fade from 40% to 100% opacity over 185 ms with ease-out. |
| Dismiss a pop-up | Fade the panel out over 150 ms with ease-out. Restore focus to the opening control or its equivalent after the list refreshes. |
| Switch filters, open the three-dot menu, or change between the list and detail | Apply the view change immediately in the preview. |

Use no bounce or overshoot in the pop-up motions. Honor reduced motion by applying the final state immediately. Keep keyboard focus inside the open pop-up, maintain readable layout on small screens, and announce successful edits, deletions, and payment recording.

## Acceptance checks

- Awaiting and Paid show the correct records and order, and search filters the active list. Returning from a paid or awaiting detail keeps the selected list.
- The operation menu uses the exact three labels. An empty awaiting day still offers Add missing. Edit, add, and delete recalculate pieces and totals, and a missing price prevents marking the request as paid.
- Switching from Cash to GCash reveals the number state. Cancel leaves the request Awaiting. A successful confirmation moves it to Paid once and retains the sent date, paid date, method, and optional note.
- Paid days preserve recorded review changes, paid quantities, and settled amounts. Verify the ₱27.00 sample with review changes and the two-operation ₱48.00 sample.
- Verify X, system Back, inner slide directions, focus restoration, keyboard reachability, and reduced motion.
