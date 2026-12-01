# Colt Lab implementation checklist

## Setup

- [x] Set up the Astro landing route and define the build and preview commands.
- [x] Check for exact wordmark and Instagram SVGs. Export any missing artwork from the linked Figma frames.
- [x] Verify that Atkinson Hyperlegible Next Regular, Bold, and Bold Italic are available to the page.
- [x] Confirm the official Instagram profile URL.

## Build

- [x] Create the page at `/` with the wordmark, studio statement, launch status, and footer.
- [x] Apply the colors, typography, highlights, and spacing in [DESIGN.md](DESIGN.md). Use one paragraph with a fluid width and a max-width.
- [x] Implement fluid widths and vertical spacing so the footer follows the statement when the viewport is short.
- [x] Wire the email link and style its focus state.
- [x] Add the Instagram link, accessible name, and focus state.

- [x] Implement the one-pass hero typing reveal, inline highlights, decorative caret, reserved layout, and static fallbacks.

## Verify motion

- [x] Check the typing reveal, finishing caret, stable footer, and resize behavior in the browser.
- [x] Verify the complete copy is immediately visible with reduced motion and with JavaScript disabled, and appears in the browser accessibility tree during playback.

## Verify

- [x] Compare loaded-font browser screenshots at 1440 × 1000 and 390 × 844 with Figma for layout, visual styling, and line wraps.
- [x] Check a 320 px viewport, an intermediate width such as 768 px, a short viewport, and simulated 200% zoom for reflow, clipping, and footer access.
- [x] Verify visible keyboard focus, the email destination, and the statement's reading order.
- [x] Run the production build and verify that the preview loads the bundled fonts and artwork.

## Verification notes

- `npm run build` generated `dist/index.html`. Browser checks ran against `npm run preview -- --host 127.0.0.1 --port 4321` in headless Edge.
- Viewports checked were 1440 × 1000, 390 × 844, 320 × 568, 768 × 900, and 1440 × 420. Simulated 200% zoom used 720 × 500 and 195 × 422 CSS viewports at 2× device scale.
- The paragraph uses flexible phrase groups to match the reference wraps. The reveal uses the browser's text geometry to preserve the full paragraph layout during playback.
- The email's `mailto:` destination was verified in the browser. Opening a desktop mail client requires a configured system handler.
