# Super Admin Portal Authentication Redesign

## Deliverables
- `index.html`: interactive sign-in and forgot-password preview. Run with VS Code Live Server.

## Design direction
- Minimal administrative workspace using Dina's shared navy, teal, warm neutral, and gold palette.
- Split desktop layout: concise identity/context panel and focused authentication form; responsive single-column layout on smaller screens.
- Accessible labels, visible keyboard focus, inline validation only when needed, password visibility toggle, clear recovery path, status messaging, and reduced-motion support.
- Forgot password returns a neutral confirmation so the UI does not reveal whether an email is registered.
- English/Filipino text toggle.
- Preview actions are local UI demonstrations only; there is no authentication or backend connection.

## HCI details
- Recognition: explicit field labels and one primary action per state.
- Error prevention/recovery: email validation, password hint, show/hide control, inline errors adjacent to fields, and a clear way back.
- Visibility of system status: sign-in loading state, reset confirmation, and demo sign-in response.
- Accessibility: semantic labels, focus rings, contrast-conscious text, responsive sizing, and reduced motion preference.

## Claude handoff
This is a UI direction draft for the Super Admin portal's login and password recovery screens. Preserve the layout and interaction intent while connecting the real authentication and reset-link flows. Do not treat the mock responses as implemented auth behavior.
