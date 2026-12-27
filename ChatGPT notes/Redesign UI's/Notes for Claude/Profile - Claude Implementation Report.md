# Dina’s Garments · Profile implementation report

Implement the final **My profile** screen in the worker app. Use the app’s existing profile, language, payment preference, and authentication services. The related HTML demonstrates the UI with sample contact details and simulated actions.

- [Interactive Profile preview](../Profile%20Preview.html)
- [Profile storyboard](../Profile%20Preview.png)
- [Notifications preview](../Notifications%20Preview.html?from=profile)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

## Layout and controls

- Reuse the white app bar with Dina’s Garments branding and the Notifications bell. Keep **Input**, **Output**, **History**, and **Profile** in the bottom navigation. Use a teal icon and label for the active Profile tab, with no rectangular tap or hover background.
- Use the shared background `#F5F7FA`, navy `#123B5D`, and white surfaces. Start with **My profile** and a soft blue identity card using `#E8F0FA` with a `#CBDCED` border. Show initials, name, email address, role, work location, and job role. These values are read-only on this screen. Keep the card free of the previous Super Admin note.
- Under **Contact & preferences**, provide editable **Mobile number** and **Address** fields. Keep the saved values visible and use a phone-friendly keyboard for Mobile number.
- Use a two-option segmented control for **Payment method**. **Cash** always shows an outlined banknote icon. **GCash** always shows an outlined mobile phone icon. Retain each icon in both states, and indicate selection with a soft teal fill `#E5F4F0` and teal text `#106961`. No selection checkmark is used. Give the control single-selection semantics.
- Order the account actions **Language**, **Change password**, then **Log out**. Show the current language and a chevron on the Language row. Style the Log out label in red `#B42318`.
- Keep a full-width **Save changes** action above the bottom tabs within the safe area. The content above it scrolls. Keep the action visible and ensure the focused field can be reached above the keyboard.

## Save changes

1. Load the saved profile into the form. Treat mobile number, address, payment method, and language as a single editable draft.
2. Enable **Save changes** when the draft differs from the saved values. Selecting Cash or GCash updates the selection immediately. Choosing a language updates the Language row immediately. Persist those preferences only when the worker saves.
3. Validate the fields using the existing app rules. While saving, prevent repeat submissions. If saving fails, preserve the draft and show an error that allows retry. On success, use the returned values as the new saved state, show **Changes saved.** above the button, and disable the button until another change is made.
4. Keep password and sign-out actions separate from profile saving. Apply a saved language through the app’s existing localization system. The HTML preview demonstrates the preference change and keeps the interface text in English.

## Pop-up flows

All three actions use one centered white pop-up style with rounded corners, a dim backdrop, and a top-right **X**. Constrain the height to the available viewport and scroll the body of the pop-up when needed.

### Language

1. Tap **Language**, directly above **Change password**, to open **Choose language**.
2. Show the app’s supported languages as full-width choices. The preview shows **English** and **Filipino**. Highlight the current choice in soft teal and announce it as selected to assistive technology.
3. Selecting a language closes the pop-up, updates the row, and marks the profile as changed when the value differs. **Save changes** persists the choice. X or system Back dismisses the pop-up without changing the draft.

### Change password

1. Open **Change password** with **Current password**, **New password**, and **Confirm new password** fields. Mask the values. Use **Cancel** and **Save password** below the fields.
2. Require all three fields, verify that the new values match, and use the production password policy and authenticated password-change flow. Keep input available while correcting a validation error. On a service error, show relevant feedback and follow the app’s retry behavior.
3. On successful submission, close the pop-up, clear the fields, and announce success. X, Cancel, and system Back dismiss the pop-up and clear its unsaved inputs. This action does not use the main Save changes button.

### Log out

1. Open **Log out?** with the message **You’ll return to the login screen.** Give the pop-up a quiet **Cancel** button and a filled red **Log out** button.
2. X, Cancel, and system Back dismiss the confirmation. Confirming calls the app’s sign-out action. After success, replace the authenticated route with Login. Keep the user on Profile and show the app’s error feedback if sign-out fails.

## Animation specification

| Trigger | Motion | Timing |
| --- | --- | --- |
| Open any Profile pop-up | Fade in and scale the centered panel from 97% to 100% in one motion. Fade the backdrop in separately. | Panel 190 ms with `cubic-bezier(.22, 1, .36, 1)`. Backdrop 180 ms ease-out. |
| Dismiss a pop-up or complete a language or password action | Fade the panel out in place, then dismiss it. | 150 ms ease-out. |
| Confirm a successful profile save | Fade the feedback in while it rises 8 px into place above Save changes. | 230 ms ease-out. |
| Confirm Log out | Proceed to Login when sign-out succeeds, using the app’s normal route transition. | App default. |

Honor reduced motion by applying final states immediately. Keep keyboard focus inside each open pop-up, return it to the opening row on dismissal, and announce successful changes. Use the system’s accessible field labels and errors.

## Acceptance checks

- Cash and GCash keep their individual icons when selected, and selection is conveyed by the soft teal background and accessible state.
- The old Super Admin note is absent. Language sits directly above Change password and opens a centered pop-up.
- Choosing a different language or payment method enables Save changes. Saving updates the stored preference and shows confirmation. Canceling Language leaves the draft unchanged.
- Verify password mismatch handling, cancel and success states, and confirmed versus canceled log out.
- Verify entry and exit motion, reduced motion, keyboard focus, and small-screen reachability for the settings, bottom action, and modal buttons.
