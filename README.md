# The Gents Games & Entertainment – Venue Website & Admin

**Live:** [gents-games-and-entertainment.vercel.app](https://gents-games-and-entertainment.vercel.app)

Website for a Nairobi games and recreation venue that showcases its games, events, memberships and group packages and turns visitors into enquiries and visits. Content is managed from an admin area backed by Supabase.

## Features
- **Public pages:** games, venue, events, membership, groups, visit/directions, accessibility and legal pages
- **Admin area** (Supabase Auth, protected routes) to manage games, categories, events, memberships, enquiries, users and venue settings, with an audit log
- **Data-accuracy rule:** nothing is shown as available unless it has owner-confirmed data behind it
- Image optimisation (sharp), dynamic Open Graph images, sitemap and robots
- Error monitoring with Sentry

## Tech stack
Next.js (App Router) · React · TypeScript · Supabase (Postgres, Auth, Storage) · Sentry · Vercel

---

## Developer guide

Full specs, decisions, and the implementation plan live in [docs/](docs/) — start with [docs/CLAUDE.md](docs/CLAUDE.md) and [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md).

### Getting Started

1. Copy `.env.example` to `.env.local` and fill in your Supabase project's URL/anon key (and later the service-role key and email provider key — see comments in the file).
2. Install dependencies and run the dev server:

   ```bash
   npm install
   npm run dev
   ```

3. Open [http://localhost:3000](http://localhost:3000).

### Scripts

- `npm run dev` — start the dev server
- `npm run build` — production build
- `npm run lint` — ESLint
- `npx tsc --noEmit` — type-check only

### Database / Migrations

Schema migrations live in `supabase/migrations/` and are applied via the [Supabase CLI](https://supabase.com/docs/guides/cli) (`npx supabase ...`). See [docs/DATABASE.md](docs/DATABASE.md) for the schema and [docs/PHASE_0_DISCOVERY.md](docs/PHASE_0_DISCOVERY.md) for confirmed seed data.

### One Rule That Overrides Everything Else

**Facility accuracy.** Never present a game, price, event, or booking slot as available unless it has verified, owner-confirmed data behind it. See [docs/CLAUDE.md](docs/CLAUDE.md).
