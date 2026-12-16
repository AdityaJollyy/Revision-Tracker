# Revision Tracker

A spaced-repetition tracker for DSA problems and concepts. Log what you solved, and the app tells you what to revise each day.

**Live app:** [revision-tracker-lilac.vercel.app](https://revision-tracker-lilac.vercel.app)

## Why

A problem you solved once is easy to forget. Revision Tracker schedules every problem or concept you log for revision on day **1, 3, 7, 15, 30, 60 and 120** after you solved it, so it comes back before it fades. Each day you open the dashboard, see what is due, and tick it off.

## Features

- **Sign in with Clerk.** Every entry is tied to your Clerk user id, so each person only sees their own list.
- **Two kinds of entries.** A *problem* (with a topic tag and an optional link) or a *concept* (no tag).
- **14 topic tags.** Array, String, Tree, Graph, DP, Stack, Queue, Heap, Greedy, Binary Search, Backtracking, Linked List, Math and Other.
- **Automatic schedule.** While you add an entry, the form previews its seven revision dates based on the solved date.
- **Today view.** Everything due today plus anything overdue, with stat cards for *Due today*, *Due tomorrow*, *Total* and *% complete*.
- **Upcoming view.** What comes due tomorrow.
- **All view.** Search by name or tag, expand a row to see all seven revisions, mark each one **Done** or **Undo**, open the problem link, or delete the entry after a confirm step.
- **Works on phone and desktop.** Bottom navigation on mobile, tab navigation on desktop, loading skeletons and a dark theme with a cyan accent.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Auth | Clerk (`@clerk/nextjs`, dark theme from `@clerk/themes`) |
| Database | MongoDB with Mongoose |
| Styling | Tailwind CSS 4, Inter font |
| Hosting | Vercel |

## How it works

```mermaid
flowchart LR
    U[Browser] --> P[proxy.ts: Clerk middleware]
    P --> D[dashboard page, server side]
    D -->|loads your entries| DB[(MongoDB)]
    D --> C[Dashboard client component: Today, Upcoming, All, Add]
    C -->|fetch| API[api/problems routes]
    API -->|filtered by Clerk userId| DB
```

- `src/proxy.ts` runs Clerk's middleware. `/`, `/sign-in` and `/sign-up` are public; every other route needs a signed-in user.
- The dashboard page loads your entries on the server and passes them to a client component that renders the four views.
- Each entry stores its solved date (`YYYY-MM-DD`) and a `completed` array of seven booleans, one per revision. Due dates are calculated from the solved date and the interval list, so they are never stored.

### API

Every route needs a signed-in user and only reads or changes that user's entries.

| Method | Route | What it does |
| --- | --- | --- |
| `GET` | `/api/problems` | List your entries |
| `POST` | `/api/problems` | Add an entry |
| `PATCH` | `/api/problems/[id]` | Update an entry, for example to mark a revision done |
| `DELETE` | `/api/problems/[id]` | Delete an entry |

## Project structure

```
src/
├── app/
│   ├── api/problems/route.ts        # GET, POST
│   ├── api/problems/[id]/route.ts   # PATCH, DELETE
│   ├── dashboard/                   # Signed-in dashboard, layout and loading skeleton
│   ├── sign-in/, sign-up/           # Clerk pages
│   ├── layout.tsx                   # ClerkProvider, font, global styles
│   └── page.tsx                     # Landing page
├── components/                      # Dashboard, AddProblemForm, ProblemRow, RevisionCard, StatCard, ...
├── constants/tracker.ts             # Revision intervals and topic tags
├── lib/
│   ├── mongodb.ts                   # Cached Mongoose connection
│   └── utils.ts                     # Date and schedule helpers
├── models/Problem.ts                # Problem / concept model
└── proxy.ts                         # Clerk middleware and public routes
```

## Run it locally

You need Node.js 20.9 or newer, a MongoDB database (local or Atlas) and a free [Clerk](https://clerk.com) application.

```bash
git clone https://github.com/AdityaJollyy/Revision-Tracker.git
cd Revision-Tracker
npm install
cp .env.example .env.local   # then fill in the values
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

### Environment variables

Put these in `.env.local`. `.env.example` lists all of them.

| Name | What it is |
| --- | --- |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Publishable key from your Clerk dashboard |
| `CLERK_SECRET_KEY` | Secret key from your Clerk dashboard |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | Sign-in route, `/sign-in` |
| `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Sign-up route, `/sign-up` |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL` | Where to land after sign-in, `/dashboard` |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Where to land after sign-up, `/dashboard` |
| `MONGODB_URI` | MongoDB connection string |

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Make a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Author

Built by [Aditya Jolly](https://github.com/AdityaJollyy).
