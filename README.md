# CL0V — Campus Club & Activity Manager

CL0V is a full-stack **Club and Student Activity Management System** built for a university environment. It lets administrators manage clubs, events, activities, resources, reservations, and guests, while letting students browse clubs, request memberships, and register for activities — all from a single Next.js app.

> Built with **Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4 · shadcn/ui · NextAuth v5 · SQLite (better-sqlite3)**.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Authentication & Authorization](#authentication--authorization)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Database Setup](#database-setup)
  - [Running the App](#running-the-app)
- [Available Scripts](#available-scripts)
- [Routes Reference](#routes-reference)
- [Server Actions Reference](#server-actions-reference)
- [Development Guidelines](#development-guidelines)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

### Admin side (`/dashboard`, `/students`, `/clubs`, …)
- **Dashboard** with summary stats (students, clubs, events, activities, etc.).
- **Students management** — create, edit, delete, browse by major (IID, GI, IRIC, GE, GPEE, MGSI).
- **Clubs management** — CRUD over clubs with category (`art et culture`, `sport`, `technologie`, `entrepreneuriat social`).
- **Memberships** — review, accept, or reject student requests to join clubs.
- **Events** — schedule large gatherings with start/end dates.
- **Activities** — workshops, conferences, competitions, trips. Each activity belongs to **either a Club or an Event**, never both (enforced at the database level).
- **Resources** — physical assets that can be reserved (Salle, Amphithéâtre, Buvette, Bibliothèque, Terrain, Labo).
- **Reservations** — link an activity to a resource for a specific time slot (with date validation).
- **Guests** — invited speakers / external participants, with role descriptions and time windows tied to activities.
- **Admins management** — review pending admin signups, accept/reject access.

### Student side (`/student/...`)
- **Personal dashboard** — overview of the student’s clubs and activities.
- **Browse clubs** — request to join (membership goes through `pending → accepted/rejected`).
- **Browse events & activities** — register for activities with capacity checks.
- **Profile** — view and update personal info, change password.

### Cross-cutting
- **Role-based redirects** — Admins land on `/dashboard`, students on `/student/dashboard`.
- **Sidebar navigation** with collapsible icon mode (`components/app-sidebar.tsx`, `components/student-sidebar.tsx`).
- **Form validation** with `react-hook-form` + `zod`.
- **Toast notifications** via `sonner`.
- **Charts** for dashboard stats via `recharts`.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | [Next.js 16](https://nextjs.org/) (App Router, RSC, Server Actions) |
| Language | TypeScript 5 |
| UI | [shadcn/ui](https://ui.shadcn.com/) (style: `new-york`) on top of [Radix UI](https://www.radix-ui.com/) |
| Styling | Tailwind CSS v4 (CSS variables, `@tailwindcss/postcss`) |
| Icons | `lucide-react` |
| Auth | [NextAuth v5 (Auth.js)](https://authjs.dev/) — Credentials provider with JWT sessions |
| Password hashing | `bcryptjs` |
| Database | SQLite via [`better-sqlite3`](https://github.com/WiseLibs/better-sqlite3) (file at `data/cl0v.db`) |
| Forms | `react-hook-form` + `zod` |
| Charts | `recharts` |
| Date utils | `date-fns`, `react-day-picker` |
| Package manager | `pnpm` (lockfile committed) |

> **Note:** the project uses raw SQL through `better-sqlite3` — there is **no ORM**. All queries are written in SQL with parameter bindings.

---

## Project Structure

```
CL0V/
├── actions/                 # Server Actions ('use server') — all DB mutations live here
│   ├── activity-actions.ts
│   ├── admin-actions.ts
│   ├── auth-actions.ts
│   ├── club-actions.ts
│   ├── dashboard-actions.ts
│   ├── event-actions.ts
│   ├── guest-actions.ts
│   ├── membership-actions.ts
│   ├── register-action.ts
│   ├── reservation-actions.ts
│   ├── resource-actions.ts
│   ├── student-actions.ts
│   └── student-portal-actions.ts
│
├── app/                     # Next.js App Router
│   ├── (dashboard)/         # Admin-only route group with shared layout/sidebar
│   │   ├── activities/page.tsx
│   │   ├── admins/page.tsx
│   │   ├── clubs/page.tsx
│   │   ├── dashboard/page.tsx
│   │   ├── events/page.tsx
│   │   ├── guests/page.tsx
│   │   ├── memberships/{page,client}.tsx
│   │   ├── reservations/page.tsx
│   │   ├── resources/page.tsx
│   │   ├── students/page.tsx
│   │   └── layout.tsx
│   ├── api/auth/[...nextauth]/route.ts   # NextAuth route handlers
│   ├── home/page.tsx        # Public landing page
│   ├── login/page.tsx       # Sign in (admin or student)
│   ├── register/page.tsx    # Sign up
│   ├── student/             # Student portal (separate layout)
│   │   ├── activities/page.tsx
│   │   ├── clubs/page.tsx
│   │   ├── dashboard/page.tsx
│   │   ├── events/page.tsx
│   │   ├── profile/page.tsx
│   │   └── layout.tsx
│   ├── globals.css          # Tailwind v4 entry + theme tokens
│   ├── layout.tsx           # Root layout (theme provider, fonts)
│   └── page.tsx             # `/` redirects to `/home`
│
├── components/
│   ├── ui/                  # shadcn/ui components (buttons, dialogs, forms, …)
│   ├── app-sidebar.tsx      # Admin sidebar
│   ├── student-sidebar.tsx  # Student sidebar
│   ├── login-form.tsx
│   ├── register-form.tsx
│   ├── change-password-form.tsx
│   ├── admin-list.tsx
│   ├── detail-card.tsx
│   ├── entity-list-item.tsx
│   ├── stats-card.tsx
│   ├── student-action-buttons.tsx
│   └── theme-provider.tsx
│
├── data/
│   ├── cl0v.db              # SQLite database (gitignored in production setups)
│   └── schema.sql           # Source of truth for the schema
│
├── hooks/                   # Custom React hooks
├── lib/
│   ├── db.ts                # better-sqlite3 singleton with `foreign_keys = ON`
│   └── utils.ts             # `cn()` and other helpers
├── public/                  # Static assets
├── scripts/                 # One-off TS scripts (run with tsx / ts-node)
│   ├── init_db.ts
│   ├── seeds.ts
│   ├── migrate_admins.ts
│   ├── migrate_admins_status.ts
│   ├── add_budget_rating.ts
│   ├── update_rating_scale.ts
│   ├── verify_clubs.ts
│   ├── verify_club_members.ts
│   └── verify_events.ts
├── types/
│   └── db.ts                # Domain types (Admin, Student, Club, Activity, …)
│
├── auth.config.ts           # NextAuth callbacks + route guards (used by middleware)
├── auth.ts                  # NextAuth main config (Credentials provider, DB lookup)
├── middleware.ts            # Wires authConfig as Next.js middleware
├── components.json          # shadcn/ui config
├── next.config.mjs          # `serverExternalPackages: ['better-sqlite3']`
├── postcss.config.mjs
├── tsconfig.json            # Path alias: `@/* -> ./*`
├── package.json
└── README.md
```

---

## Database Schema

SQLite, with `PRAGMA foreign_keys = ON`. Source of truth: [`data/schema.sql`](./data/schema.sql).

### Entities

| Table | Purpose | Key fields |
|---|---|---|
| `admins` | Platform admins (require approval) | `email UNIQUE`, `password`, `status: pending\|accepted\|rejected` |
| `majors` | Static list of academic majors | `majorName: IID\|GI\|IRIC\|GE\|GPEE\|MGSI` |
| `students` | End users / club members | `cne UNIQUE`, `email UNIQUE`, `majorId → majors` |
| `clubs` | Student clubs | `clubName UNIQUE`, `category` (4 values), `createdAt` |
| `events` | Multi-day gatherings | `startDate ≤ endDate` |
| `activities` | Workshops / conferences / competitions / trips | belongs to **club XOR event**, has `budget`, `rating` (0–20) |
| `resources` | Physical assets | `type: Salle\|Amphitheatre\|Buvette\|Bibliotheque\|Terrain\|Labo` |
| `reservations` | Resource bookings tied to activities | `startDate ≥ today`, `endDate ≥ startDate` |
| `clubMemberships` | Students joining clubs | `(clubId, studentId)` unique, `status: pending\|accepted\|rejected` |
| `eventOrganizers` | Many-to-many: events ↔ organizing clubs | unique pair |
| `eventParticipants` | Many-to-many: events ↔ student attendees | unique pair |
| `registrations` | Students registered for activities | `(studentId, activityId)` unique |
| `guests` | External invitees | `fullName`, `phone`, `email` |
| `guestRoles` | A guest’s role on a specific activity | `roleDescription`, time window |

### Key constraint: an activity belongs to a Club **OR** an Event

```sql
CONSTRAINT checkOwner CHECK (
  (clubId IS NULL AND eventId IS NOT NULL) OR
  (clubId IS NOT NULL AND eventId IS NULL)
)
```

This is the most important piece of business logic — UI and server actions assume it holds.

### Cascades
All FK relationships use `ON DELETE CASCADE`, so deleting a parent (e.g. a club) cleans up its activities, memberships, and downstream reservations / registrations.

---

## Authentication & Authorization

CL0V uses **NextAuth v5 (Auth.js)** with a **Credentials provider** and JWT sessions. Sign-in supports two roles:

- **Admin** — looked up in `admins` table, must have `status = 'accepted'`.
- **Student** — looked up in `students` table.

### Flow
1. `app/login/page.tsx` posts email + password (and optional `role`) to the credentials provider in [`auth.ts`](./auth.ts).
2. `bcrypt.compare` validates the password against the hashed value in DB.
3. On success, the session JWT carries `{ id, role }`.
4. [`auth.config.ts`](./auth.config.ts) `authorized` callback enforces guards in `middleware.ts`:
   - Admins-only paths: `/dashboard`, `/students`, `/clubs`, `/memberships`, `/events`, `/activities`, `/resources`, `/guests`, `/reservations`, `/admins`.
   - Students-only paths: anything under `/student`.
   - Logged-in users hitting `/`, `/home`, `/login`, `/register` are redirected to their role’s dashboard.
5. The middleware matcher excludes API routes and static assets (`api`, `_next/static`, `_next/image`, `*.png`).

> Passwords are stored hashed with `bcryptjs` (the seed script uses `bcrypt.hash(plain, 10)`).

---

## Getting Started

### Prerequisites
- **Node.js 20+** (Next 16 / React 19 requirement).
- **pnpm 9+** (recommended; `pnpm-lock.yaml` is committed). npm or yarn also work.
- A C/C++ toolchain for `better-sqlite3` native build:
  - macOS: Xcode Command Line Tools.
  - Linux: `build-essential`, `python3`.
  - Windows: `windows-build-tools` or Visual Studio Build Tools.

### Installation

```bash
git clone https://github.com/daibbar/CL0V.git
cd CL0V
pnpm install
```

### Environment Variables

Create a `.env` (or `.env.local`) at the project root. Only one variable is required:

```env
# 32+ byte random secret used to sign NextAuth JWTs
AUTH_SECRET="replace-me-with-openssl-rand-base64-32"
```

You can generate one with:

```bash
openssl rand -base64 32
```

The repo ships with an example `.env`. **Rotate the secret before deploying anywhere public.**

### Database Setup

The DB is a single file at `data/cl0v.db`. To create the schema and seed sample data:

```bash
# Create tables from data/schema.sql
pnpm exec tsx scripts/init_db.ts

# (Optional) wipe & insert demo data (admins, students, clubs, events, ...)
pnpm exec tsx scripts/seeds.ts
```

The seed script creates a default admin you can sign in with:

| Email | Password | Role |
|---|---|---|
| `admin@cl0v.com` | `123456` | admin (status `accepted`) |
| `ahmed.benali@student.ma` | `123456` | student (major IID) |

> **Change these credentials before any non-local use.**

### Running the App

```bash
pnpm dev      # http://localhost:3000
```

Then visit:
- `/` → redirects to `/home` (public landing).
- `/login` → sign in (auto-redirect by role).
- `/register` → student signup.
- `/dashboard` → admin home (requires admin login).
- `/student/dashboard` → student home (requires student login).

### Production build

```bash
pnpm build
pnpm start
```

`next.config.mjs` declares `serverExternalPackages: ['better-sqlite3']` so the native module is not bundled by Webpack/Turbopack — keep that in place when deploying.

---

## Available Scripts

From `package.json`:

| Command | What it does |
|---|---|
| `pnpm dev` | Start Next.js in dev mode |
| `pnpm build` | Build the production bundle |
| `pnpm start` | Run the built app |
| `pnpm lint` | Run `eslint .` |

One-off TypeScript scripts (run with `pnpm exec tsx <path>` or `pnpm exec ts-node <path>`):

| Script | Purpose |
|---|---|
| `scripts/init_db.ts` | Apply `data/schema.sql` to the SQLite file |
| `scripts/seeds.ts` | Wipe and reseed all tables with demo data |
| `scripts/migrate_admins.ts` | Migrate older admin rows to the current schema |
| `scripts/migrate_admins_status.ts` | Backfill the `admins.status` column |
| `scripts/add_budget_rating.ts` | Add `budget` / `rating` columns to `activities` |
| `scripts/update_rating_scale.ts` | Adjust rating scale (e.g. /5 → /20) |
| `scripts/verify_clubs.ts` | Sanity-check clubs table |
| `scripts/verify_club_members.ts` | Sanity-check memberships |
| `scripts/verify_events.ts` | Sanity-check events |

---

## Routes Reference

### Public
| Path | File | Description |
|---|---|---|
| `/` | `app/page.tsx` | Redirects to `/home` |
| `/home` | `app/home/page.tsx` | Marketing/landing page |
| `/login` | `app/login/page.tsx` | Sign in (admin or student) |
| `/register` | `app/register/page.tsx` | Student registration |

### Admin (route group `(dashboard)`)
| Path | File |
|---|---|
| `/dashboard` | `app/(dashboard)/dashboard/page.tsx` |
| `/students` | `app/(dashboard)/students/page.tsx` |
| `/clubs` | `app/(dashboard)/clubs/page.tsx` |
| `/memberships` | `app/(dashboard)/memberships/page.tsx` (+ `client.tsx`) |
| `/events` | `app/(dashboard)/events/page.tsx` |
| `/activities` | `app/(dashboard)/activities/page.tsx` |
| `/resources` | `app/(dashboard)/resources/page.tsx` |
| `/reservations` | `app/(dashboard)/reservations/page.tsx` |
| `/guests` | `app/(dashboard)/guests/page.tsx` |
| `/admins` | `app/(dashboard)/admins/page.tsx` |

### Student
| Path | File |
|---|---|
| `/student/dashboard` | `app/student/dashboard/page.tsx` |
| `/student/clubs` | `app/student/clubs/page.tsx` |
| `/student/events` | `app/student/events/page.tsx` |
| `/student/activities` | `app/student/activities/page.tsx` |
| `/student/profile` | `app/student/profile/page.tsx` |

### API
| Path | File |
|---|---|
| `/api/auth/*` | `app/api/auth/[...nextauth]/route.ts` (NextAuth handlers) |

---

## Server Actions Reference

All mutations live under [`/actions`](./actions). Each file declares `'use server'`, validates input with `zod` where relevant, runs SQL through `db.prepare(...)`, and calls `revalidatePath(...)` so the affected screens re-render.

| File | Responsibility |
|---|---|
| `auth-actions.ts` | `signIn` / `signOut` wrappers around NextAuth |
| `register-action.ts` | Student self-registration (creates a `students` row) |
| `admin-actions.ts` | CRUD + accept/reject workflow for admins |
| `student-actions.ts` | Admin-side CRUD over students |
| `student-portal-actions.ts` | Student-facing actions (profile updates, password change) |
| `club-actions.ts` | CRUD for clubs |
| `membership-actions.ts` | Request / accept / reject student↔club memberships |
| `event-actions.ts` | CRUD for events + link organizers |
| `activity-actions.ts` | CRUD for activities (with the `club XOR event` constraint) |
| `resource-actions.ts` | CRUD for reservable resources |
| `reservation-actions.ts` | Book a resource for an activity (with date checks) |
| `guest-actions.ts` | CRUD for guests + their roles |
| `dashboard-actions.ts` | Aggregate counts & metrics for the admin dashboard |

A return shape of `{ success: boolean; message: string }` is the convention used across these actions — please follow it for new ones.

---

## Development Guidelines

1. **Database access**
   - Use raw SQL via `db.prepare(...).run() / .all() / .get()` from `lib/db.ts`.
   - **Always** parameterize queries (`?` or named `@param`). No string interpolation into SQL.
   - Wrap multi-statement mutations in `db.transaction(...)` when consistency matters.

2. **Server Actions**
   - Place every mutation under `actions/`.
   - Top of the file: `'use server'`.
   - Validate inputs with `zod` before touching the DB.
   - Hash passwords with `bcrypt.hash(plain, 10)` — never store plaintext.
   - Call `revalidatePath('/...')` (or `revalidateTag`) after writes so RSC pages refresh.

3. **UI**
   - Reuse shadcn/ui components from `components/ui` instead of building from scratch.
   - Style: `new-york`, base color `neutral`, CSS variables enabled (see `components.json`).
   - Keep pages content-focused — they render inside `SidebarInset` already.

4. **Tailwind v4**
   - Theme tokens are CSS variables in `app/globals.css`.
   - Prefer utility classes; co-locate small variants with `class-variance-authority`.

5. **Types**
   - Domain entities live in `types/db.ts`. Add to it when you add a table; SQLite returns dates as `string`, so model them as `string` (ISO/SQLite format) in TS.

6. **Auth**
   - To gate a new route, extend the path lists in `auth.config.ts → authorized`.

---

## Common Tasks

### Add a new entity (end-to-end)
1. **Schema** — add the table in `data/schema.sql` and apply it via a migration script in `scripts/`.
2. **Types** — add an interface in `types/db.ts`.
3. **Actions** — create `actions/<entity>-actions.ts` exporting `'use server'` CRUD functions returning `{ success, message }`.
4. **UI** — create `app/(dashboard)/<entity>/page.tsx` (admin) and/or `app/student/<entity>/page.tsx`.
5. **Navigation** — add an entry in `components/app-sidebar.tsx` (and `student-sidebar.tsx` if needed).
6. **Auth** — if the path is admin-only, add it to the `isOnAdminDashboard` list in `auth.config.ts`.

### Reset the database

```bash
rm data/cl0v.db
pnpm exec tsx scripts/init_db.ts
pnpm exec tsx scripts/seeds.ts
```

### Create a new admin manually

```ts
// scripts/create_admin.ts
import db from '../lib/db';
import bcrypt from 'bcryptjs';

const hash = await bcrypt.hash('strong-password', 10);
db.prepare(`
  INSERT INTO admins (firstName, lastName, email, password, status)
  VALUES (?, ?, ?, ?, 'accepted')
`).run('Jane', 'Doe', 'jane@cl0v.com', hash);
```

Run with `pnpm exec tsx scripts/create_admin.ts`.

---

## Troubleshooting

- **`Error: Cannot find module 'better-sqlite3'` on Vercel / serverless**
  Don’t deploy this app to a read-only serverless environment as-is — `better-sqlite3` needs a writable filesystem and a native binary. Use a long-running Node host (Fly.io, Render, a VM, Docker) or swap the storage layer for a managed DB.
- **Build error about Webpack bundling `better-sqlite3`**
  Make sure `serverExternalPackages: ['better-sqlite3']` is present in `next.config.mjs`.
- **`SQLITE_CONSTRAINT: CHECK constraint failed: checkOwner`**
  You tried to insert an activity with both `clubId` and `eventId`, or with neither. Pick exactly one.
- **`SQLITE_CONSTRAINT: FOREIGN KEY constraint failed`**
  `PRAGMA foreign_keys` must be `ON` (it is, in `lib/db.ts`). Check that you’re passing real parent IDs.
- **NextAuth redirects in a loop**
  Ensure `AUTH_SECRET` is set, and that the role guards in `auth.config.ts` cover the paths you’re visiting.
- **TypeScript build errors swallowed**
  `next.config.mjs` sets `typescript.ignoreBuildErrors: true`. Run `pnpm exec tsc --noEmit` periodically to catch issues early.

---

## License

No license file is included yet — treat the project as **All Rights Reserved** by the repository owner ([daibbar](https://github.com/daibbar)) until a `LICENSE` is added.

If you intend to open-source it, drop a `LICENSE` file (MIT is a common, permissive default) and update this section.
