# Soundless Beatbox

A playful on-screen beat maker that lets users compose short rhythmic loops using a grid step-sequencer with “silent” visual instruments (kick, snare, hats, clap) and animated feedback instead of audio. Users can create multiple patterns, adjust tempo/swing, randomize/mutate beats, and save/load their favorite loops to localStorage with shareable preset codes. The UI is split into clear components: pattern grid, transport controls, instrument lanes, animations/visualizer, and a preset library panel—all in a single React + Vite SPA styled with Tailwind and shadcn/ui.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
