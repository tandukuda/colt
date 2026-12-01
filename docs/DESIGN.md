# Colt Lab landing page design

[Figma page](https://www.figma.com/design/xKlqnNHdInX3Fe6uQhZSh2/_DEFAULT?node-id=28-2) · [Desktop 1440 × 1000](https://www.figma.com/design/xKlqnNHdInX3Fe6uQhZSh2/_DEFAULT?node-id=28-3) · [Mobile 390 × 844](https://www.figma.com/design/xKlqnNHdInX3Fe6uQhZSh2/_DEFAULT?node-id=28-36)

## Visual tokens

| Element | Value |
| --- | --- |
| Canvas and highlight text | Deep `#202020` |
| Main statement and footer text | Pure `#FFFFFF` |
| Highlight fill | Brave `#FA0B46` |
| Footer divider | 1 px Pure at 22% opacity |
| Typeface | Atkinson Hyperlegible Next |
| Desktop statement | Bold, 96 px size, 100 px line height, −3.36 px tracking |
| Mobile statement | Bold, 40 px size, 44 px line height, −1.4 px tracking |
| Highlight treatment | Bold Italic, square-cornered fill, 8 px horizontal padding desktop and 4 px mobile |
| Footer type | Regular, 14 px desktop and 16 px mobile |

Use locally bundled Figma wordmark and Instagram SVG assets, or verify any existing local equivalents against the frames. Preserve the proportions and complete desktop wordmark artwork. Use real Bold Italic font files for the highlights and underline the email.

## Reference layout

| Element | Desktop | Mobile |
| --- | --- | --- |
| Horizontal inset | 48 px | 20 px |
| Wordmark | 178 × 33.4 px at x48, y40 | 144 × 27.0 px at x20, vertically centered in the 64 px header starting at y12 |
| Statement | The reference starts at y276. | The reference starts near y222. |
| Divider | y914, spans the 1344 px content width | y731, spans the 350 px content width |
| Footer | One 44 px row at y932 with email on the left, then a 24 px Instagram icon and copyright on the right with 20 px gaps | Email and Instagram share a 44 px row. The 24 px icon is centered in a 44 px square. The copyright sits on a separate left-aligned row. The divider, link row, and copyright row are separated by 12 px gaps. |

The table shows how the copy wraps in Figma. Use it as a visual reference for scale and density. Brackets identify the highlighted text and are absent from the page. The braces in the Colt Lab wordmark are part of the artwork.

| Desktop wrap | Mobile wrap |
| --- | --- |
| We’re a studio built on | We’re a studio |
| a belief: the digital experience | built on a belief: the |
| can be [better for everyone.] | digital experience |
| We work across interface, | can be [better for] |
| product, web, and visual | [everyone.] We work |
| systems. [Launching soon] | across interface, |
| | product, web, and |
| | visual systems. |
| | [Launching soon] |

## Hero typing animation

- Type the statement and then “Launching soon” in one pass, at 23 ms per character (roughly 3.7 seconds total). Leave the full copy visible at completion.
- Show a solid decorative caret during typing. At completion, blink it four times beside “Launching soon” and then leave it steady. The caret takes up no layout space.
- Reveal the pink highlights with their italic text, letting the highlight background follow any natural line break. Reserve the final text layout from the start so line wraps and footer placement remain stable.
- Render the final composition immediately with reduced motion or JavaScript disabled.

[Animate UI Typing Text reference](https://animate-ui.com/docs/primitives/animate-ui/typing-text)

## Responsive behavior

Render the full statement and launch status as one live-text paragraph with inline highlights. Start with a max-width of 1344 px and let the paragraph shrink to the available width inside the page gutters (350 px at the mobile reference). Let the browser wrap at word boundaries. Avoid hard-coded line breaks. Use a minimum page height so vertical spacing can compress on short viewports and the footer can follow content.

Deep on Brave measures about 4.04:1. Keep the highlight text large and bold with that palette. When adapting to narrow widths, preserve enough size for large-text contrast or resolve the colors with the designer before introducing a smaller style.
