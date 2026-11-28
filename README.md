# Mathi Vathana S — Developer Portfolio

A modern, responsive, dark-mode personal portfolio built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, and **Lucide React**, ready for zero-friction deployment on **Vercel**.

## Structure

```text
├── src/
│   ├── app/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── AboutSkills.tsx
│   │   ├── ContactFooter.tsx
│   │   ├── Experience.tsx
│   │   ├── Hero.tsx
│   │   ├── Navbar.tsx
│   │   └── Projects.tsx
│   └── data/
│       └── portfolio.ts
├── .eslintrc.json
├── next.config.mjs
├── package.json
├── postcss.config.mjs
├── tailwind.config.ts
└── tsconfig.json
```

## Customize Your Content

Edit [`src/data/portfolio.ts`](src/data/portfolio.ts) to update your bio, tech stack badges, project cards (titles, descriptions, GitHub/Live URLs), and experience timeline.

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Production Build & Vercel Deployment

Verify locally before pushing:

```bash
npm run lint
npm run typecheck
npm run build
```

Push the repository to GitHub and import it into [Vercel](https://vercel.com/new) — Vercel automatically detects Next.js and deploys with zero extra configuration.
