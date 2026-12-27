# Dina’s Garments first-launch screen

## Implementation brief

Build the welcome screen shown on the first launch of a fresh app install. Use the app’s existing navigation, theme, and brand assets. The screen has one action, **Get started**, which leads to the redesigned login screen.

Use the files saved alongside this report as the visual reference. Open the HTML in a browser to see the entrance animation. The PNG shows the resting layout.

- [Animated first-launch preview](../First%20Launch%20Preview.html)
- [First-launch reference image](../First%20Launch%20Preview.png)
- [Login preview and destination](../Login%20Preview%20v2.html)
- [Sign-up preview](../Sign%20Up%20Preview%20v2.html)
- [Reset password preview](../Reset%20Password%20Preview.html)
- [Dina’s Garments UI design rules](../UI%20Design%20Rules.md)

## Layout and branding

- Fill the app screen with warm cream `#FFF8EA`. Use soft cream shapes behind the decorative elements. The outer gray preview area, shadow, and rounded phone outline are browser presentation.
- Center the existing Dina’s Garments logo and wordmark in an open space slightly above the screen’s midpoint. The 392 × 818 reference uses an approximately 98 × 103 px logo area and a 34 px navy wordmark. Scale them proportionally for smaller screens. Use the original app logo asset in the implementation.
- Place cropped fabric swatches and a gold thread spool in the upper-left and lower-right corners. The upper illustration is smaller. Use stitched outlines, navy fabric `#123B5D`, teal fabric `#168C88`, and gold thread `#D99A32`. Keep the art decorative and out of the accessibility tree.
- Center the navy **Get started** button near the bottom. The reference uses a 164 px minimum width, 48 px minimum height, 12 px corners, and white semibold text. Respect system insets and keep the target clear of the corner artwork on short screens.

## Entrance animation

Start the sequence once when the welcome screen appears. Use opacity and transforms so the layout stays fixed. Use an ease-out curve such as `cubic-bezier(.22, 1, .36, 1)` for the moving elements.

| Element | Start | Duration | Movement |
| --- | ---: | ---: | --- |
| Upper-left fabric and spool | 60 ms | 580 ms | Fade in while sliding 24 px right and 20 px down from the clipped corner. |
| Lower-right fabric and spool | 110 ms | 580 ms | Fade in while sliding 28 px left and 24 px up from the clipped corner. |
| Dina’s logo and wordmark | 125 ms | 610 ms | Fade in, rise 12 px, and scale from 96% to 100%. |
| Dashed stitch lines | 140 ms | 480 ms | Fade in in place. |
| Get started | 530 ms | 360 ms | Fade in and rise 8 px into position. |

All elements settle by 890 ms. Leave them still after the entrance. Show the final layout immediately when the user has enabled reduced motion. Keep the button in the focus order and show it immediately if it receives keyboard focus.

## First-launch behavior

1. On launch, resolve the existing session and read a device-local first-launch completion flag. Keep the app’s existing authenticated startup flow.
2. For a signed-out user who has yet to complete first launch, show the welcome screen. Leave it visible until they select **Get started**.
3. On **Get started**, record that first launch is complete and replace the welcome route with login. Handle repeated taps as one transition. If the platform supports an animated route transition, use a short fade and respect reduced motion.
4. On later launches, use the app’s normal startup routing. Leaving before tapping **Get started** keeps the welcome screen available on the next launch.

The HTML preview demonstrates the animation and navigation to login. The app needs to implement the first-launch flag, session checks, and route replacement with its own APIs.

## Verify in the app

- A fresh install shows the welcome screen. The screen opens again if the user closes the app before continuing.
- **Get started** opens login. The back action and subsequent launches follow the normal app flow.
- The logo and action remain clear on the smallest supported phone and at larger text sizes. Decorative fabric may crop at screen edges.
- Reduced motion shows the resting design immediately. The accessible name for the action is **Get started**.
