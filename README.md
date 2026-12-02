# Mehlivo

Mehlivo helps hosts publish invitations, collect household RSVPs across multiple functions, and turn headcounts into guest lists and catering estimates.

[Live site](https://mehlivo.vercel.app) · [Sample invitation](https://mehlivo.vercel.app/demo) · [Deployment guide](docs/SUPABASE.md)

## What you can do

- **Hosts** can create an event, manage guests and functions, and share either a general invitation or a private household link.
- **Guests** can respond per function, confirm who is attending, and review their answers before submitting.
- **Organizers** can export guest lists as CSV and catering worksheets as Excel files, with costs formatted in INR.

## How it works

Next.js and TypeScript power the host dashboard and guest invitation flow. Better Auth handles sign-in, and Prisma connects to PostgreSQL on Supabase. The server enforces invitation scope, deadlines, capacity, and host ownership. Replacing a private household link rotates its access token in one transaction and preserves the household's RSVP history.

## Run locally

1. Install dependencies with `npm ci`.
2. Follow the [Supabase setup guide](docs/SUPABASE.md) to configure a development database and local environment variables. The guide also covers first-time initialization for an empty database and tester signup.
3. Run `npm run dev` and open <http://localhost:3000>. The sample invitation at `/demo` is a read-only preview.

Run `npm run typecheck`, `npm test`, and `npm run build` for local checks. See the [verification notes](docs/VERIFICATION.md) and the [database guide](docs/SUPABASE.md) for the Playwright and database test scope.

The [backlog](docs/BACKLOG.md) tracks future work.
