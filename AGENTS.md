# AGENTS.md

Guidance for AI coding agents working on this repository. For setup and an overview, see [README.md](./README.md).

## Project overview

This is the personal website for Samuel Hornsey. It is a **Next.js 14** application using the **App Router**, **React 18**, **TypeScript**, and **CSS Modules**. It uses `next-themes` for light/dark mode and `@dev.icons/react` for technology icons. The site is deployed on **Vercel** and uses **npm** with the committed `package-lock.json`.

## Commands

Run commands from the repository root:

```bash
npm install        # Install dependencies
npm run dev        # Development server at http://localhost:3000
npm run lint       # ESLint (next lint)
npm run build      # Production build (also type-checks)
npm run start      # Serve the production build
```

There is **no automated test suite** and no `test` script. Verify changes with:

```bash
npm run lint
npm run build
```

## Architecture

- `src/app/` contains routes using the App Router:
  - `layout.tsx` — root layout, Inter font, metadata, and the `next-themes` `ThemeProvider`.
  - `page.tsx` — home page (`/`).
  - `about/page.tsx` — about page (`/about`).
  - `globals.css` — global styles.
- `src/components/` contains feature-grouped components. Each component has a co-located `*.module.css` file and imports it as `styles`.
- The `@/*` path alias resolves to `src/*` (see `tsconfig.json`).
- Local images are imported statically (or served from `public/`) and rendered with `next/image`.
- Pages compose `Nav`, `Section`, and `Footer`; shared layout is applied per page rather than in the root layout.

## Conventions

- Write TypeScript with the existing `strict` configuration. Avoid `any`; type props and component return values.
- Use function components with default exports and typed props, matching the surrounding files.
- Style with CSS Modules — there is no Tailwind or CSS-in-JS. Add a `*.module.css` next to new components.
- Follow the existing import order: external packages, then `@/` internal imports, then relative/local assets, then the CSS module.
- Add `'use client'` only to components that use client-only features such as hooks or browser APIs (for example `src/components/nav/nav.tsx`).
- Keep pages and components responsive by following the existing CSS module patterns.

## Guardrails

- Use **npm** only. Do not switch package managers or regenerate/remove `package-lock.json` unnecessarily.
- Do not add remote image hosts without updating `next.config.mjs`; remote images otherwise fail under `next/image`.
- Keep the app Vercel-deployable. Avoid config or dependency changes that could break the build.
- Never commit secrets, tokens, `.env*` files, or credentials. Use local environment files, which are gitignored.
- Keep changes small and focused. Do not commit, push, or open pull requests unless explicitly asked.

## Verification checklist

Before finishing a change:

1. Run `npm run lint`.
2. Run `npm run build`.
3. If UI changed, start `npm run dev` and check the affected routes (`/`, `/about`) in both light and dark themes.
