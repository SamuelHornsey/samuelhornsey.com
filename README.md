# samuelhornsey.com

The personal website of Samuel Hornsey — a software and platform engineer. It includes a home page with an overview and skills, plus an about page covering background, projects, and contact links.

## Tech stack

- [Next.js](https://nextjs.org/) 14 (App Router)
- [React](https://react.dev/) 18
- [TypeScript](https://www.typescriptlang.org/)
- CSS Modules for styling
- [`next-themes`](https://github.com/pacocoursey/next-themes) for light/dark mode
- [`@dev.icons/react`](https://www.npmjs.com/package/@dev.icons/react) for technology icons
- Deployed on [Vercel](https://vercel.com/)

## Getting started

This project uses **Node.js** and **npm**. Node.js 18.17 or newer is required by Next.js 14.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The page reloads automatically as you edit source files.

## Available scripts

| Command         | Description                              |
| --------------- | ---------------------------------------- |
| `npm run dev`   | Start the development server             |
| `npm run build` | Create a production build                |
| `npm run start` | Serve the production build locally       |
| `npm run lint`  | Run ESLint via `next lint`               |

There is currently no automated test suite. Verify changes with `npm run lint` and `npm run build`.

## Project structure

```text
src/
├── app/
│   ├── layout.tsx        # Root layout: fonts, metadata, theme provider
│   ├── page.tsx          # Home page
│   ├── globals.css       # Global styles
│   └── about/
│       └── page.tsx      # About page
└── components/
    ├── nav/              # Site navigation and theme toggle
    ├── section/          # Shared section wrapper
    ├── skill/            # Skill card (icon + star rating)
    ├── project/          # Project card
    └── footer/           # Footer
```

Components are grouped by feature and keep their styles in a co-located CSS module (for example `skill.tsx` and `skill.module.css`). The `@/*` path alias maps to `src/*`.

## Routes

- `/` — Home: introduction and skills
- `/about` — About: background, projects, and contact links

## Deployment

The site is deployed on Vercel. No custom configuration is required — Vercel detects Next.js and runs the appropriate build automatically. Pushes to the main branch are deployed to production.

## Documentation

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js deployment documentation](https://nextjs.org/docs/deployment)
