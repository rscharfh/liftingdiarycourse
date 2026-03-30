# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Important: Next.js Version Warning

**This is NOT the Next.js you know.** Version 16.2.1 has breaking changes — APIs, conventions, and file structure may differ from training data. Before writing any code, read the relevant guide in `node_modules/next/dist/docs/`. Heed deprecation notices.

## Commands

```bash
npm run dev      # Start development server
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

No test runner is configured.

## Architecture

**Stack:** Next.js 16 · React 19 · TypeScript 5 · Tailwind CSS 4

**App Router pattern** — all routes live under `src/app/`. Each folder becomes a route segment; `page.tsx` is the route component, `layout.tsx` wraps children.

**Path alias:** `@/*` resolves to `./src/*` (configured in `tsconfig.json`).

**Styling:** Tailwind CSS v4 via `@tailwindcss/postcss`. Theme CSS variables (`--background`, `--foreground`, font vars) are defined in `src/app/globals.css`. Dark mode uses `prefers-color-scheme`.

**Fonts:** Geist (sans + mono) loaded via `next/font/google` in `src/app/layout.tsx` and exposed as CSS variables.
