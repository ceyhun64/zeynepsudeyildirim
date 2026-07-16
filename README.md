# Zeynep ❤ Ceyhun — Valentine's Day Page

A single-page, animation-heavy Next.js site built as a personal Valentine's Day gift/love page for "Zeynep" from "Ceyhun". All copy on the page is in Turkish. The repository's `package.json` name is `zeynepsudeyildirim`.

## Overview

The entire experience lives on one route (`/`, `app/page.tsx`) and renders a single client component tree (`components/home/home.tsx`) stacked in this order:

1. Background ambient animations (floating hearts, particles, glowing orbs) rendered behind everything
2. Hero section with animated title, starfield, and scroll indicator
3. Photo gallery of shared memories
4. A small browser mini-game ("Goril" / gorilla chase)
5. A "hold to unlock" interactive card that reveals a love letter
6. A "send a kiss" click-counter button with on-screen kiss animations
7. Footer with a Spotify playlist link

There is no backend, no database, no authentication, and no API routes — confirmed by the absence of any `app/api` directory. This is a purely client-rendered, static-content Next.js app.

## Features (verified in code)

- **Animated hero section** (`components/home/heroSection.tsx`) — parallax starfield, mouse-tracked glow layers, scroll-linked fade/scale via Framer Motion, animated heading, and a smooth-scroll button.
- **Photo gallery** (`components/home/photoGallery.tsx`) — renders 13 hardcoded images (`/gallery/1.jpeg`–`/gallery/6.jpeg`, `/gallery/8.jpeg`–`/gallery/14.jpeg`; id 7 is intentionally skipped in the source array) via `next/image` in a responsive grid, with hover animations and a gradient fallback if an image fails to load.
- **"Goril" mini-game** (`components/home/gorillaChaseGame.jsx`) — a canvas-free, DOM/emoji-based chase game: move a "princess" with arrow keys/WASD or an on-screen touch joystick while an emoji "gorilla" chases her; score is elapsed frames, high score is persisted to `localStorage` under the key `gck_hs_v2`.
- **"Hold to unlock" love letter card** (`components/home/interactiveLoveCard.tsx`) — press-and-hold button fills a progress ring; on completion it reveals a static love letter. Progress is in-memory only (not persisted).
- **"Send a kiss" button** (`components/home/interactiveLoveButton.tsx`) — click counter (in-memory, resets on reload) that spawns a kiss emoji at a random position on screen, auto-removed after 10 seconds.
- **Background animation layers** (`components/animations/floatingHearts.tsx`, `particleEffect.tsx`, `glowingOrbs.tsx`) — decorative, non-interactive, `fixed` full-screen Framer Motion animations.
- **Footer** (`components/home/footer.tsx`) — animated logo, an external link to a hardcoded Spotify playlist, and a copyright line.
- **Custom Google Fonts** — Inter, Dancing Script, and Playfair Display, loaded via `next/font/google` in `app/layout.tsx`.

### Not currently used

The project was scaffolded with `shadcn`/`radix-ui` (`components.json`, `components/ui/*`, ~50 pre-generated UI primitives such as `button`, `dialog`, `card`, `chart`, `sidebar`, etc.) and `lib/utils.ts`'s `cn()` helper, plus dependencies like `react-hook-form`, `zod`, `recharts`, `embla-carousel-react`, `cmdk`, `vaul`, `next-themes`. None of these are imported by `app/` or `components/home/` — they are installed/generated scaffolding, not active features of the current page. Do not describe them as implemented functionality.

## Screenshots

No screenshot/preview images exist in `public/`. `public/gallery/` contains the 13 personal photos used by the on-page gallery, which are content assets, not documentation screenshots, so they are not embedded here.

## Technology Stack

| Category | Technology |
|---|---|
| Framework | Next.js 16.1.6 (App Router) |
| UI library | React 19.2.3 |
| Language | TypeScript 5 (strict mode) + one JavaScript file (`gorillaChaseGame.jsx`) |
| Styling | Tailwind CSS v4 (`@tailwindcss/postcss`), CSS custom properties for theming, `tw-animate-css` |
| Animation | Framer Motion (`motion` package, v12) |
| Icons | lucide-react |
| Component scaffolding | shadcn (`new-york` style) + `radix-ui` — present but unused by current pages (see above) |
| Fonts | next/font/google: Inter, Dancing Script, Playfair Display |
| Package manager | npm (`package-lock.json` present) |

## Architecture

- **App Router, single route.** `app/page.tsx` renders one component (`Home`) and nothing else — there are no other routes, layouts, or API handlers.
- **Fully client-side page.** `components/home/home.tsx` and every child component are marked `"use client"`; there is no server-rendered data fetching or server actions in use.
- **No state management library.** All state is local `useState`/`useRef` per component; the only persisted state is the gorilla-game high score in `localStorage`.
- **No backend/API/database.** No `app/api` directory, no ORM, no fetch calls to external APIs other than a static outbound link to Spotify.

## Folder Structure

```
ZeynepCeyhun/
├── app/
│   ├── favicon.ico
│   ├── globals.css          # Tailwind v4 theme tokens (CSS variables)
│   ├── layout.tsx           # Root layout, fonts, <html lang="tr">
│   ├── opengraph-image.png
│   └── page.tsx             # The only route; renders <Home />
├── components/
│   ├── animations/          # Decorative background animations
│   │   ├── floatingHearts.tsx
│   │   ├── glowingOrbs.tsx
│   │   └── particleEffect.tsx
│   ├── home/                # Actual page content
│   │   ├── footer.tsx
│   │   ├── gorillaChaseGame.jsx
│   │   ├── heroSection.tsx
│   │   ├── home.tsx
│   │   ├── interactiveLoveButton.tsx
│   │   ├── interactiveLoveCard.tsx
│   │   └── photoGallery.tsx
│   └── ui/                  # shadcn/radix-ui primitives (generated, unused by current page)
├── hooks/
│   └── use-mobile.ts        # useIsMobile() hook (not currently referenced by app/home code)
├── lib/
│   └── utils.ts             # cn() class-merge helper (not currently referenced by app/home code)
├── public/
│   └── gallery/             # 1–6.jpeg, 8–14.jpeg (13 files, no 7.jpeg), used by PhotoGallery
├── components.json          # shadcn config
├── next.config.ts
├── postcss.config.mjs
├── tsconfig.json
└── package.json
```

## Installation

```bash
npm install
```

## Environment Variables

None. No `.env`, `.env.local`, or `.env.example` file exists in this repository, and no code reads `process.env`. Nothing to configure.

## Available Scripts

All scripts are defined in `package.json` and are the unmodified Next.js defaults:

| Script | Command | Description |
|---|---|---|
| `npm run dev` | `next dev` | Starts the Next.js development server (default `http://localhost:3000`) with hot reload. |
| `npm run build` | `next build` | Produces an optimized production build in `.next/`. |
| `npm run start` | `next start` | Serves the production build produced by `npm run build`. Must be run after `build`. |

There is no `test`, `lint`, or `typecheck` script defined in `package.json`.

## Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. All content (names, gallery images, letter text, colors) is hardcoded directly in the component files listed above — there is no CMS or config file for content.

## Build

```bash
npm run build
npm run start
```

## Deployment

Not verifiable from this repository. There is no `vercel.json`, `Dockerfile`, `netlify.toml`, CI workflow, or other deployment configuration present, and no deployment instructions exist elsewhere in the repo.

## Configuration

- **Tailwind CSS v4** is configured via `postcss.config.mjs` (`@tailwindcss/postcss` plugin) and theme tokens declared as CSS custom properties in `app/globals.css` (a maroon/burgundy color theme: `--primary: #8b2942`, etc.).
- **shadcn** is configured via `components.json` (`new-york` style, `zinc` base color, icon library `lucide`, path aliases `@/components`, `@/lib`, `@/ui`, `@/hooks`).
- **TypeScript** path alias `@/*` maps to the project root (`tsconfig.json`). Note: `tsconfig.json`'s `include` array explicitly lists `components/home/gorillaChaseGame.jsx` so that this one `.jsx` file is type-checked alongside the `.ts`/`.tsx` files.
- **next.config.ts** only sets an empty `images.domains` array; no other Next.js configuration (redirects, headers, rewrites, etc.) is present.

## Troubleshooting

- **A gallery tile shows a gradient/icon instead of a photo**: `photoGallery.tsx` falls back to a colored gradient with an icon (via its `onError` handler) whenever an `/gallery/*.jpeg` file referenced in the `photos` array fails to load — check that the corresponding file exists in `public/gallery/`.
- **`npm run start` fails immediately**: `next start` requires a prior `npm run build`; run the build first.
- **Type errors mentioning `gorillaChaseGame.jsx`**: this file is plain JavaScript but is intentionally included in `tsconfig.json`'s `include` list, so TypeScript will still check it under `allowJs`.
- **Fonts fail to load in restricted/offline environments**: `app/layout.tsx` fetches Inter, Dancing Script, and Playfair Display via `next/font/google` at build time, which requires network access to Google Fonts.
- **Game high score doesn't reset**: the gorilla-game high score is stored in the browser's `localStorage` under `gck_hs_v2`; clear it manually via devtools if you need to reset it.

## License

No `LICENSE` file exists in this repository, so no license terms are specified here.
