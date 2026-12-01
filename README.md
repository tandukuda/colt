# Colt Lab

The pre-launch landing page for Colt Lab, a design studio working across interface, product, web, and visual systems. Astro builds the page as a static site.

## Local development

Use Node.js 22.12 or newer.

```sh
npm ci
npm run dev
```

Run `npm run build` to generate `dist/` and `npm run preview` to serve that build locally.

## Deploy with Vercel

Commit the project and push `main` to [tandukuda/colt](https://github.com/tandukuda/colt). From a checkout with that repository configured as `origin`:

```sh
git push -u origin main
```

In Vercel, import the GitHub repository and select `main` as the production branch. The root-level `vercel.json` sets the Astro preset, runs `npm run build`, and serves `dist/`. The project requires no environment variables.

## Project files

- `src/pages/index.astro` contains the page, responsive CSS, and typing effect.
- `public/assets/` contains the Figma SVGs and favicon.
- `docs/` contains the brief, design references, and verification notes.
