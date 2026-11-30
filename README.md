# Corner Spa Windhoek

The relaxation you deserve — spa and wellness bookings site for Corner Spa, Windhoek.

**Live:** [spa.mendozer.com](https://spa.mendozer.com)  
**Status:** Client production site  
**Visibility:** Public

## What this is

The production website for Corner Spa Windhoek — the first project of Oryx
Institute, a concept by Mendozer Investments. The site carries the treatment
price list (single source of truth, published as a PDF with scan-to-book QR
codes), online booking, careers, brand pages and a chatbot that answers price
questions from the same data.

## Stack

- Next.js (App Router) + TypeScript
- Tailwind CSS + shadcn/ui-style Radix primitives
- Framer Motion
- Prisma ORM (`prisma/schema.prisma`)
- sharp image pipeline
- z-ai-web-dev-sdk (content/chat tooling)

## Getting started

```bash
git clone https://github.com/tangison/corner-spa.git
cd corner-spa
bun install
bun run dev
```

The dev server runs on http://localhost:3000. `scripts/` is a separate
npm package with its own `package.json` (site tooling; install separately
if you need to run it).

## Scripts

| Script | Purpose |
|---|---|
| `bun run dev` | Start the development server. |
| `bun run build` | Production build. |
| `bun run start` | Serve the production build. |
| `bun run lint` | Run ESLint. |
| `bun run db:push` | Push the Prisma schema to the database. |
| `bun run db:generate` | Generate the Prisma client. |
| `bun run db:migrate` | Run Prisma migrations. |
| `bun run db:reset` | Drop and recreate the database. |

## Site sections

`/` home, `/book` (online booking), `/about`, `/careers`, `/brand`,
`/contact`, plus privacy/terms pages.

## Environment

`DATABASE_URL` is required for Prisma. Keep real values in `.env.local`;
`.env*` is git-ignored and must never be committed.

## Deployment

Deployed on Vercel (project `corner-spa`, production domain
`spa.mendozer.com`), deployed from this repository's `main` branch.

## Repository layout

- `src/` — application code
- `prisma/` — database schema
- `scripts/` — site tooling (price PDF, image search, content builders)
- `public/media/` — optimised site imagery

## Maintainer

Built and maintained by **Tangison**, Windhoek, Namibia.

| | |
|---|---|
| Main line | [+264 83 411 522](tel:+264813411522) |
| Email | contact@tangison.com |
| Web | https://tangison.com |

## Licence

Proprietary. Copyright Tangison. All rights reserved.
