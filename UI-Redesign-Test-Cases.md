# UI Redesign – Test Cases (2026-12-22)

Working copy. Run the app on the phone from VS Code.

| ID | Test | Steps | Expected |
|---|---|---|---|
| UI-01 | Welcome screen | Clear the app's data (Android Settings > Apps > Dina's Garments > Storage > Clear data). Open the app. | After the loading screen: cream screen; the fabric corners slide in, then the logo, then Get started. |
| UI-02 | Welcome stays until tapped | On the welcome screen close the app fully, open it again. | The welcome screen shows again. |
| UI-03 | Get started | Tap Get started. Press the phone's Back. Open the app again. | Log in opens with a short fade. Back leaves the app. The welcome screen does not come back. |
| UI-04 | Log in look and use | Look at Log in, then sign in with Gmail + password. | Same as the draft. Sign-in works; a wrong password shows a message and keeps the Gmail. |
| UI-05 | Google | Log out. Tap the round G button. | Google's account picker opens; sign-in works. |
| UI-06 | Saved login | Log out. Tap Use a saved login and pick one. | The Gmail is filled in. |
| UI-07 | Sign up | Tap Sign up, fill in the form, send. | Icons in every box; the lists open under their box; Send request stays visible; the request is sent. |
| UI-08 | Check request | Go back to Log in. | "Check my sign-up request" is there and works. |
| UI-09 | Reset password | Tap Forgot password?, send the code, set a new password. | Same look in both steps; the code email arrives; you are signed in. |
| UI-10 | Keyboard | Tap the last box on Sign up and on Reset password. | The typed box stays visible; the button does not jump up. |
| UI-11 | Sideways | Turn the phone on all four screens. | Logo on one side, form on the other; nothing is cut off. |
| UI-12 | Language switch | Tap the globe, open all screens, then tap the globe again. | The first tap turns everything Filipino, the next tap turns it back to English. No list opens. |
| UI-13 | No motion | Turn on Android's "Remove animations", then repeat UI-01. | The welcome screen shows complete at once. |

## Record Input

| ID | Test | Steps | Expected |
|---|---|---|---|
| UI-14 | Look before Time in | Log in as an employee who has not timed in. | Same as the draft: soft-blue card, Not started, wide Time in button, tabs Input, Output, History, Profile. |
| UI-15 | Time in | Tap Time in. | The button shrinks to the right into "+ Add output"; the card shows a red Recording dot, the time and Time out. |
| UI-16 | Add output | Tap Add output, choose a style, an operation, type the pieces, save. | The lists slide inside the same pop-up. Save output turns on only when all three are filled. The new line fades in. |
| UI-17 | Back in a list | In the style list press Back to output, then try the phone's Back. | Both return to the form; what you typed is still there. |
| UI-18 | Edit | Tap Edit, change the pieces, save. | Only that line changes; the count stays the same. Delete entry still asks first. |
| UI-19 | Leave without saving | Open Add output, type something, tap outside, then tap X. | Tapping outside does nothing; X closes and saves nothing. |
| UI-20 | Time out with output | Tap Time out, Keep working; tap Time out again and confirm. | The sheet has the same size for 1 or many outputs; many scroll. Keep working or a tap outside slides it down and changes nothing. Then: Day recorded, badge Recorded, green "Day saved at ...", no Edit. |
| UI-21 | Time out with no output | On a day without output tap Time out. | Submit stays off until a reason is typed. X, Back, Keep working and a tap outside leave the day open. |
| UI-22 | Filipino counts | Switch to Filipino with a line of 12 pieces. | It says "12 piraso" everywhere (it used to say "1 piraso"). |
| UI-23 | Dina's edit | As Dina open a request, a day, Edit line, change and save. | Same new pop-up; the change is saved and marked. |
| UI-24 | Style and Operation lists | Tap Add output, then Style, then Operation. | No search box; the rows are numbered 1, 2, 3 ...; a long list scrolls and shows a scroll bar. |
| UI-25 | Status look | Look at Your Output, History and Dina's requests. | All statuses have the same light label with a thin line: Awaiting Dina peach, Paid mint, Recorded lime, Recording red. |

## Your Output

| ID | Test | Steps | Expected |
|---|---|---|---|
| UI-26 | Look | Open Output with a few unpaid days. | Same as the draft: blue week card, Work days, Sort by, day rows, Request payment at the right. |
| UI-27 | Sort by | Tap Sort by, choose Recorded, then a status without days, then All statuses. | Four choices without numbers. Only days of that status show; the button names the status; an empty one says "No days in this status". The week card does not change. |
| UI-28 | Day details | Tap a day. Close it with the X, Back and a tap outside. | Status, bold Time in and Time out, the table, and Total last. No Close button. |
| UI-29 | Cancel a request | Tap Request payment, then Cancel. | It shows the number of days and the total. After Cancel nothing changed. |
| UI-30 | Send a request | Tap Request payment, Send request. | The pop-up closes, then the days turn to Awaiting and fade in, and a toast at the top says "Payment request sent. Dina will review your request." for a few seconds. The unpaid amount stays; Request payment is off. |
| UI-31 | No internet | Turn off the internet, then send a request. | The pop-up stays open with "Not sent...". Turn the internet on and tap Send request again: it is sent once. |
| UI-32 | New day while waiting | With an open request, record and time out a new day (Dina: Allow time in again). | The card says the new amount can be requested after Dina pays the open request. |

## History and Notifications

| ID | Test | Steps | Expected |
|---|---|---|---|
| UI-33 | History list | Open History. | Newest payment first, green amounts, bell at the top right. With more than 10 payments "See all" shows the rest in the same list. |
| UI-34 | Payment summary | Tap a payment. | Paid date, when it was sent, the days, total, payment method, and Dina's note if there is one. |
| UI-35 | Day inside a payment | Tap a day, then Go back; tap it again and use the phone's Back. | The day slides in inside the same pop-up; both ways return to the payment. |
| UI-36 | Close from a day | Open a day in a payment, tap the X. | Everything closes; the list is where you left it. |
| UI-37 | Notifications | As Dina change, add and remove a line; as the employee tap the bell on Input, Output and History. | Grouped by date with the right title, name and time; new ones have a red dot. The X goes back to the same tab. |
| UI-38 | One notification | Tap a notification, then See this workday. | Workday, Changed by, Updated at; then the day with Dina's change (e.g. "Changed 30 to 28"). |
| UI-39 | Old prices stay | In the portal give an operation a new price from tomorrow; look at a paid day after that. | The paid day still shows the old price and total. |
