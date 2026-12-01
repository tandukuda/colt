# Colt Lab coding agent instructions

Read [PRD.md](PRD.md) for scope and acceptance criteria, [DESIGN.md](DESIGN.md) for the visual reference, and [TODO.md](TODO.md) for implementation order.

1. Inspect the target repository for parent instructions, the landing route, project commands, and existing assets, fonts, and tokens. Use Astro with static output and plain CSS as specified in the PRD. Add JavaScript only when a feature needs it.
2. Use the linked Figma frames as the visual reference. Implement with semantic header, main, and footer landmarks and live text. Treat Figma’s generated markup as reference material. Keep the two highlights in reading order and the footer in normal document flow.
3. Reuse exact local asset matches when available. Otherwise export the Figma SVGs and bundle them locally with their original proportions. Load the required Atkinson Hyperlegible Next weights and styles from the project’s font pipeline. Temporary Figma URLs and frame screenshots belong outside production markup.
4. Use the email and Instagram destinations in the PRD. Give the Instagram link an accessible name and visible keyboard focus. Keep the launch status as text.
5. Use the repository’s existing checks. Compare browser renders with both Figma frames after the fonts have loaded. Check narrow and intermediate widths, short heights, keyboard access, and increased zoom. Record the commands and viewport sizes used, any deliberate deviations, and open inputs.

## Hero animation

Use the Animate UI Typing Text primitive if it fits the stack and supports a single naturally wrapping paragraph with inline highlights. Reserve space using the full paragraph layout during playback. Otherwise reproduce the same behavior using the project’s existing tools or minimal JavaScript. Keep the complete statement and launch status in accessible markup from page load. Hide any decorative animated duplicate and caret from assistive technology. Use the static completed state as the fallback and honor reduced motion before starting playback.

This file is in `docs/` as requested. If your agent only discovers instructions at the project root, load this file explicitly or reference it from the root `AGENTS.md`.
