# cybertraverse-web

Personal website of Daniel Košč (https://danielkosc.eu), built as a single-page app with
Vite, React, TypeScript, Tailwind CSS and shadcn/ui. It covers cybersecurity, finance and
travel, with blog posts for each section.

## Stack

- Vite + React 18 + TypeScript
- Tailwind CSS with shadcn/ui components (Radix UI primitives)
- React Router for client-side routing
- framer-motion, three.js and recharts for visuals and animation

## Development

Requires Node.js 18 or newer.

```sh
npm ci           # install dependencies from package-lock.json
npm run dev      # start the dev server
npm run build    # type-check-free production build into dist/
npm run preview  # serve the production build locally
npm run lint     # run ESLint
```

## Project layout

- `src/pages/` – top-level pages (`Index`, `Cybersecurity`, `Finance`, `Travel`, `PageNotFound`)
- `src/pages/cyber/`, `src/pages/finance/` – individual blog post components, loaded by id
- `src/components/` – page sections and shared layout; `src/components/ui/` holds shadcn/ui components
- `public/` – static assets (images, video, `404.html`)

Blog routes follow `/<section>/blog/<id>`. A post id maps to a file in the section's folder.
An id without a matching file shows the "Page Not Available" view.

## Deployment

The site is deployed to GitHub Pages with a custom domain:

```sh
npm run deploy   # builds, then publishes dist/ with gh-pages (CNAME: danielkosc.eu)
```

Client-side routes are handled on GitHub Pages by `public/404.html`, which redirects to
`/?/<path>`, and by the matching script in `index.html` that restores the original path.
