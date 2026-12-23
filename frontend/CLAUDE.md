# frontend/

## Purpose
React 18 and TypeScript dashboard, built with Vite and styled with Tailwind.

## Contents
- `src/`: application source.
- `public/`: icons, link preview image, and `demo/`, which only holds a note about the missing
  demo audio.
- `index.html`: page shell and metadata.
- `package.json`: scripts and dependencies.
- `vite.config.ts`: dev server. Forwards `/api` to the backend, removing the prefix.
- `tailwind.config.js`: colours and fonts.
- `postcss.config.js`: loads Tailwind.
- `tsconfig.json`: TypeScript settings for the app, including the `@/` path.
- `tsconfig.node.json`: TypeScript settings for `vite.config.ts`.
- `.env.development`: committed development default, `VITE_API_BASE_URL=/api`.
- `.env.example`: variables to copy to `.env.local`.

## How it fits in
Deployed to Vercel using the root `vercel.json`.

## Gotchas
- Everything in `public/` is published with the site, so it has no `CLAUDE.md`. Don't add one.
- In production `VITE_API_BASE_URL` must be the full backend address, set when building.
