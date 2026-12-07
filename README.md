# bAIkilah — AI Property Defect Inspection

The name comes from the Malay word *baikilah* — "get it fixed". The
capitalized **AI** in bAIkilah marks the AI service at the heart of the app.

bAIkilah turns building defect inspection into a five-minute job: photograph a
defect, get an instant AI assessment (category, severity, description,
recommendation), then find contractors who can fix it. Inspections are stored
per user and can be exported as a branded PDF report or shared via a
contractor link.

**Live demo: <https://baikilah-auth-test.vercel.app/>** — running on Vercel
with the real login system and ILMU AI vision APIs.

## Features

- **Email & password authentication** — better-auth sessions via encrypted
  httpOnly cookies; every inspection is scoped to its owner
- **AI photo analysis** — upload a photo of a crack, leak or stain; the AI
  returns a validated defect suggestion you can edit before saving
- **Inspection management** — dashboard with progress tracking, defects
  grouped by room, severity badges, mark-as-fixed workflow
- **Find Contractor** — per-defect contractor matching with tiered price
  estimates (Budget / Standard / Premium), ratings, call links and
  copy-to-clipboard contact numbers. **Note: this feature currently runs on
  mock data for demonstration purposes only.** The listed contractors,
  contact numbers and price estimates are not real. The plan is to connect
  the app with real contractors in the future and monetise those
  connections.
- **PDF report** — server-generated, severity-coded defect register with
  embedded photos
- **Contractor share links** — read-only public view of an inspection so
  contractors can see and mark off the defects they fixed

## Roadmap: real contractor network

The current Find Contractor feature is a **demonstration prototype**. All
contractor listings, contact numbers and price estimates are fake sample
data — none of them represent a real contractor or a real quote. The
matching logic and UI are built so that swapping the mock data for a real
contractor directory (API or Prisma model) requires no UI changes.

The plan is to partner with real contractors, route defect jobs to them
through the app, and monetise the connection (referral fees or lead
generation).

## Stack

- **Next.js 16** (App Router, TypeScript, plain CSS — no Tailwind in the
  screens)
- **better-auth** (email/password, Prisma adapter)
- **PostgreSQL + Prisma** — Inspection, Defect, User, Session, RateLimit
- **Pluggable AI vision** — ILMU APIs;
  built-in `mock` provider for offline development
- **pdf-lib** server-side PDF reports
- **Photo storage** — Vercel Blob in production, local disk in development

## Setup

```bash
npm install
cp .env.example .env   # then fill in your keys (see below)
npx prisma migrate deploy
npm run dev            # http://localhost:3000
```

You need a PostgreSQL database. Any hosted Postgres works (the project was
built against [Neon](https://neon.tech)); put its connection string in
`DATABASE_URL` and `DIRECT_URL`.

### Run fully offline (no cloud, no keys)

```bash
npm install -D embedded-postgres      # once
node scripts/start-local-db.mjs       # starts Postgres on port 5433
cp .env.example .env
```

Then in `.env` set:

```
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/defectai
DIRECT_URL=postgresql://postgres:postgres@localhost:5433/defectai
AI_PROVIDER=mock
PHOTO_STORAGE=local
BETTER_AUTH_SECRET=<any random string ≥ 32 chars>
```

Run `npx prisma migrate deploy` once, `npm run dev`, and create an account at
`/signup`. No AI key, blob token or cloud database needed.

### Sample account (offline setup only)

Log in to the local offline setup without registering your own credentials:

| Field | Value |
| --- | --- |
| Email | `a@a.com` |
| Password | `111111111111` (twelve 1s) |

This account lives in the embedded Postgres used by the offline setup above.
The [live demo](https://baikilah-auth-test.vercel.app/) uses a separate cloud
database — sign up there with your own email, or if you point the app at your
own empty database, create the account via the signup page once.

### Environment variables (`.env` — never commit it)

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string (pooled in production) |
| `DIRECT_URL` | Direct PostgreSQL connection for migrations |
| `BETTER_AUTH_SECRET` | Random string ≥ 32 characters |
| `BETTER_AUTH_URL` | App origin, e.g. `http://localhost:3000` |
| `AI_PROVIDER` | `mock` \| `anthropic` \| `openai` \| `gemini` |
| `AI_BASE_URL` | Provider API base (not needed for `mock`/`gemini`) |
| `AI_API_KEY` | Key for the chosen provider |
| `AI_MODEL` | Vision-capable model name from the provider |
| `PHOTO_STORAGE` | `local` (disk, default for dev) or `blob` (Vercel) |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob token (only when `PHOTO_STORAGE=blob`) |

## User journey

1. **Sign up / log in** — accounts live in PostgreSQL via better-auth
2. **New inspection** — enter property details and upload 1–6 photos
   (JPEG/PNG/WebP, ≤ 4 MB)
3. **AI analysis** — each photo returns a defect suggestion; edit, pick a
   room, remove false positives, then save
4. **Dashboard** — inspections with fixed/open counts and severity breakdown
5. **Inspection detail** — defects grouped by room; edit, mark fixed or
   delete; **Find Contractor** matches trades and price tiers to each defect
6. **Share & export** — PDF report, or a read-only contractor link

## Install on your phone (home screen app)

bAIkilah is a PWA, so for a smoother in-app experience you can add it to your
phone's home screen and use it like a native app — full screen, its own icon,
no browser bar.

**iPhone and iPad (Safari)**

1. Open Safari and go to <https://baikilah-auth-test.vercel.app/>.
2. Tap the Share button (the square with an arrow pointing up).
3. Scroll down and tap **Add to Home Screen**. (If you don't see it, scroll
   to the bottom, tap **Edit Actions**, and add it.)
4. Rename the shortcut if you'd like, then tap **Add**.

**Android (Chrome)**

1. Open Google Chrome and go to <https://baikilah-auth-test.vercel.app/>.
2. Tap the three dots in the top-right corner.
3. Tap **Add to Home screen** (or **Install and create shortcut**).
4. Edit the name if needed and tap **Add** or **Install**.

## Project layout

```
src/
  app/
    (app)/                    dashboard, new inspection, inspection detail,
                               defects/[id]/contractors — contractor matching
    (auth pages)              login, signup
    share/[id]/               public read-only inspection view
    api/analyze/              POST — photo upload + AI analysis
    api/auth/[...all]/        better-auth endpoints
    api/inspections/          CRUD + PDF generation + public contractor view
    api/defects/[id]/         edit / delete a single defect
    api/photos/[filename]     ownership-checked photo serving
  components/                 DefectFields, DefectView, AuthForm, LogoutButton
  lib/
    ai.ts                     provider-agnostic vision engine + validation
    auth.ts / auth-client.ts  better-auth server + client
    contractors.ts            contractor types, seed data, matching logic
    storage.ts                photo validation, disk + Vercel Blob storage
    pdf.ts / image.ts / db.ts / constants.ts / validation.ts / http.ts
prisma/schema.prisma           Inspection, Defect, User, Session, RateLimit
scripts/start-local-db.mjs     embedded PostgreSQL for offline dev
uploads/                       local photo storage (git-ignored)
```

## Security notes

- AI and blob keys are server-only; never shipped to the client
- All API routes are session-guarded; inspections and photos are scoped to
  their owner
- Uploads are validated by magic-byte sniffing (not just the claimed MIME
  type) and size; filenames are UUID-randomized and path-traversal checked
- Auth endpoints are rate-limited (5 sign-up/sign-in attempts per minute)

## API overview

Full route reference is in [BACKEND.md](BACKEND.md). In short:

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/analyze` | Photo upload → AI defect suggestion |
| POST/GET | `/api/inspections` | Create / list inspections |
| GET/PATCH/DELETE | `/api/inspections/:id` | Detail / delete an inspection |
| PATCH/DELETE | `/api/defects/:id` | Edit / delete a defect |
| GET | `/api/inspections/:id/pdf` | Branded PDF report |
| GET | `/api/photos/:filename` | Serve an uploaded photo |

## Tests

```bash
npm run test:backend   # backend flow tests against fake AI servers — no key needed
```
