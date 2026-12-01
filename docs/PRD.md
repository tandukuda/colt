# Colt Lab pre-launch landing page

## Objective

Give visitors a public page where they can understand what Colt Lab does, see that it is launching soon, and contact the studio by email.

## Scope

- Build a single static landing page at `/` with the Colt Lab wordmark, studio statement, launch status, and colophon.
- Support desktop, mobile, and the viewport widths between them. Use the two Figma frames as the visual references.
- The colophon includes an email link, an Instagram link, and the copyright.
- The handoff includes the landing page, the supplied favicon, and configuration for GitHub and Vercel. Portfolio pages, forms, tracking, and publishing are outside this handoff.

## Technical requirements

- Use Astro with static output. Implement the landing route in `src/pages/index.astro` and use plain CSS.
- Render the complete hero paragraph, inline highlights, and footer into the generated HTML. Use a small client-side script for the typing effect and preserve the full static view for reduced motion and disabled JavaScript.
- Run `astro build` through the project build script and verify the static site in the production preview.

## Approved on-screen copy from Figma

> We’re a studio built on a belief: the digital experience can be better for everyone. We work across interface, product, web, and visual systems.

- Launch status — **Launching soon**
- Email — **design@colt-lab.xyz**
- Instagram — [Colt Lab](https://www.instagram.com/colt__lab)
- Copyright — **© 2026 Colt Lab**

## Hero animation

Reveal the studio statement and “Launching soon” character by character once on page entry. The wordmark and footer are visible and usable during playback. The full copy forms one responsive paragraph with a maximum width. Its line breaks and footer position stay stable during playback. The decorative caret blinks briefly after the reveal and then stays steady. The complete copy is accessible from page load and appears immediately with reduced motion or JavaScript disabled.

## Acceptance criteria

- At 1440 × 1000 and 390 × 844, the page follows the reference layout for typography, highlights, wordmark sizing, and footer order. The paragraph wraps naturally at each width.
- On narrow and short screens and at increased zoom, the text and footer reflow or scroll into view without clipping, overlap, or page-level horizontal scrolling.
- The email is visibly underlined and activates `mailto:design@colt-lab.xyz`. Interactive elements have visible keyboard focus. The Instagram icon link has an accessible name and opens the confirmed profile.
- Assistive technology can read the statement once in its intended order and identify the launch status as text.
- The wordmark, icon, and font styles load in the production build.

[Figma source](https://www.figma.com/design/xKlqnNHdInX3Fe6uQhZSh2/_DEFAULT?node-id=28-2)
