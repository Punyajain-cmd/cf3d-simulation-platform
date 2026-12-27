# AI4Simulations — CF3D Simulation Platform

Source snapshot of a web app for setting up, running and browsing simulation jobs ("CF3D Simulation Platform"). It was built as a Replit pnpm workspace:

- **Front end** (React + Vite + Tailwind, shadcn/ui components): dashboard, simulation list, new-simulation form, results viewer and 3D mesh viewer (`App.tsx`, `dashboard.tsx`, `new-simulation.tsx`, `results-viewer.tsx`, `mesh-viewer.tsx`).
- **API server** (Express 5 + pino logging): `/healthz`, `/simulations` (list, create, stats, recent, get, `/:id/run`) and `/templates` routes (`app.ts`, `simulations.ts`, `templates.ts`, `health.ts`).
- **Database**: PostgreSQL via Drizzle ORM (`@workspace/db`, needs `DATABASE_URL`).

## Status

This repository holds the workspace files flattened into one folder, plus compiled server bundles (`index.mjs`, `pino-*.mjs` and their source maps). The workspace packages it imports (`@workspace/db`, `@workspace/api-client-react`, `@workspace/api-zod`) and some pages are not included, so it does **not** build or run from this repo as-is. `replit.md` lists the original workspace commands.

## Author

Punya Malaiya Jain, IIT Madras · https://punya-personal-site.vercel.app
