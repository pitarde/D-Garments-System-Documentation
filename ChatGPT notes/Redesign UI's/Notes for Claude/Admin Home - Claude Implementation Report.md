# Dina’s Garments · Admin Home implementation report

Implement the final Home screen for Dina’s admin account using the existing admin routes, worker statuses, payment requests, and operation prices.

- [Interactive Admin Home preview](../Admin%20Home%20Preview.html)
- [Admin Home storyboard](../Admin%20Home%20Preview.png)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

The preview uses sample data. Its external **Preview scenario** control lets reviewers verify all four warning states. The Requests view is a sample list, and the other admin destinations are placeholders. Connect the production controls to the existing screens.

## Home layout

- Use the Dina’s Garments logo and name in the white top bar. Below it, show the greeting, **Home**, and **What needs your attention today.**
- Put **Payment requests waiting** in a soft blue card (`#E8F0FA`) with the waiting-request count, the peso amount **priced so far**, and a chevron. Tapping the card opens **Requests**. Use the app’s existing totals for the priced portion.
- Show **Today · all workers** in a white card with three equal columns for **Recording**, **Timed out**, and **Not timed in**. The figures come from today’s worker statuses.
- Place **Warnings** underneath. Use text-only notices with a leading status icon and the colors specified below.

## Warning rules

Evaluate both warnings using only payment requests that are still waiting to be paid. Exclude paid requests and days for which payment has yet to be requested.

| Condition | Count | Appearance and wording |
| --- | --- | --- |
| A waiting request contains output for an operation without a price | Count each qualifying **request** once, even if it contains several unpriced lines. | Orange background `#FFF1DF` with dark orange `#874400`. Singular copy is **“1 request has a line without a price. It can't be paid until the Super Admin sets the price.”** Use matching plural grammar for multiple requests. |
| A waiting request contains a workday that timed out with zero output and a reason was given | Count qualifying **days**. A request can contribute several days. A blank reason is omitted. | Blue background `#E8F0FA` with dark blue `#275278`. Singular copy is **“1 day with no output (reason given) in waiting requests.”** Use **days** for plural. |
| Neither condition applies | Show one all-clear notice, including when waiting requests exist but none qualify for either warning. | Green background `#E8F5EB` with dark green `#226341`. Copy is **“Nothing needs attention.”** |

Show both notices when both conditions apply, with orange first. Treat notices as static content. They have no tap action and do not open a request. Use the existing domain meaning of a missing price and leave all payment validation in place.

## Admin navigation and Profile

- Use the employee navigation pattern with evenly spaced icon-over-label tabs and a visible keyboard focus indicator. The admin tabs are **Home**, **Requests**, **Employees**, and **Analytics**.
- Use the same navy as the buttons, `#123B5D`, across the entire bottom bar. Use pure white `#FFFFFF` for the selected tab’s icon and light teal `#B4E5DB` for its label. Inactive icons and labels use near-white `#EDF3FA`. Keep the tab surfaces transparent on tap and hover.
- Place a circular **Profile** icon button at the top right of the top bar on **Home**, **Requests**, and **Employees** only. It opens the existing admin Profile screen. Keep Profile out of the bottom bar and omit the shortcut on **Analytics** and **Profile**.
- Respect bottom and top safe areas. Keep the four tabs visible while Home content scrolls.

## Acceptance checks

- A waiting request with two unpriced lines contributes **one** orange warning count. A waiting request with two reason-bearing no-output days contributes **two** blue warning days.
- Paid and unrequested records contribute to neither count. Check the orange-only, blue-only, combined, and all-clear states.
- Tapping a warning has no action. Tapping the payment summary opens Requests.
- Each admin tab renders with a navy bar and a white selected icon. Profile appears at the top right on exactly Home, Requests, and Employees and opens the admin Profile route.
