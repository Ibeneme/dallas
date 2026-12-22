# Damarcus Offord for Dallas County Clerk

Campaign website for Damarcus Offord, candidate for Dallas County Clerk.

**Live site:** [dallas-eta.vercel.app](https://dallas-eta.vercel.app)

## What's inside

- Biography, endorsements and voting information
- Contact form and donation pages
- Admin sign-in for reading submissions

## Tech stack

React 19, TypeScript, Vite, Supabase, Framer Motion.

## Run it locally

You need Node.js 22.12 or later.

```bash
npm install
npm run dev
```

Open [localhost:5173](http://localhost:5173).

Set these in a `.env.local` file first:

| Setting | Purpose |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project address |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key |

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Check code style |

## Project structure

```text
src/pages/        Pages
src/components/   Page sections
src/admin/        Submissions admin
src/supabase.ts   Supabase client
```
