# TuneBoxd

A music review and listening-diary site inspired by Letterboxd. Search any album, artist or song,
rate and review it, keep a diary of what you listen to, build lists, follow other listeners and
get AI-powered recommendations.

**Live site: https://tuneboxd.onrender.com/**

> The live site runs on Render's free plan. If nobody has used it for a while, the first page load
> can take 30–60 seconds while the server wakes up.

---

## Two ways to use TuneBoxd

### Option 1: Use the live site (no setup)

1. Open https://tuneboxd.onrender.com/.
2. Click **Sign Up** to create an account (or browse reviews, profiles and music while logged out).
3. Search for an album in the top bar, open it, and **Write a Review** or **Add to Diary**.

### Option 2: Run it locally

See [Setup and running locally](#setup-and-running-locally) below.

---

## Key features

| Area | What you can do |
| ---- | --------------- |
| **Accounts** | Sign up, log in and log out. Passwords are hashed with bcrypt and sessions use `HttpOnly` cookies, so a page refresh keeps you logged in. Protected pages redirect logged-out visitors to the login page. |
| **Profiles & following** | Edit your photo, display name and bio. Every member has a public profile (`/u/<username>`) with Reviews, Diary, Lists and Stats tabs. Follow or unfollow members from the **Community** page. |
| **Music search** | Search albums, artists and songs from [MusicBrainz](https://musicbrainz.org/), with cover art from the [Cover Art Archive](https://coverartarchive.org/). |
| **Album, artist & song pages** | Cover art, release info, genres, tracklists, artist discographies, average rating and all reviews. |
| **Reviews & ratings** | Write reviews with half-star ratings (0.5–5), edit or delete your own, and browse every review on the **All Reviews** page (paginated). Each review has its own page. |
| **Comments** | Comment on any review; authors can edit or delete their own comments. |
| **Listening diary** | Log albums or songs with the date you listened and optional notes. The diary can be **public or private**. |
| **Custom lists** | Make public or private lists that mix albums and songs, add items from any album/song page, and reorder them. |
| **Listening statistics** | Totals, diary entries per month (bar chart), most-logged artists and listens by day of the week. |
| **Recommendations & summaries** | The **For You** page recommends albums based on similar members, people you follow and your top artists, and writes saved listening/review summaries for any date range. |
| **Reporting & admin tools** | Report inappropriate reviews. Admins get a report queue (dismiss, remove, restore) and account management (suspend, reactivate, grant admin). |
| **AI: Ask TuneBoxd** | Describe what you want to hear in plain English; Google Gemini suggests albums and every suggestion is verified on MusicBrainz. |
| **AI: Moderation assistant** | Gemini gives admins a verdict, severity score and suggested action for each reported review. |
| **AI: Review digest** | A "What listeners are saying" summary of an album's or song's reviews. |

The AI features use Google Gemini's free tier and need `GEMINI_API_KEY`. Without a key they switch
off cleanly and recommendations/summaries fall back to TuneBoxd's own rule-based text.

A fuller feature list (with where to find each one in the app) is in
[docs/feature-list.md](docs/feature-list.md).

---

## Tech stack and dependencies

| Part | Tech |
| ---- | ---- |
| Frontend | React 19, React Router 7, Vite 6, plain CSS (`frontend/src/styles.css`) |
| Backend | Node.js + Express 5, `express-session` (cookie sessions), `bcryptjs` (password hashing) |
| Database | MySQL 8 (Amazon RDS) via `mysql2` (connection pool, prepared statements) |
| Music data | [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) + [Cover Art Archive](https://coverartarchive.org/) (no API key needed) |
| AI | Google Gemini API (optional, free key) |
| Hosting | [Render](https://render.com/) web service (see [render.yaml](render.yaml)) |

**npm packages**

- Backend ([backend/package.json](backend/package.json)): `express`, `express-session`, `bcryptjs`, `mysql2`
- Frontend ([frontend/package.json](frontend/package.json)): `react`, `react-dom`, `react-router-dom`;
  dev: `vite`, `@vitejs/plugin-react`

Tests use Node's built-in test runner (`node --test`), so there are no extra test dependencies.

---

## Setup and running locally

### Prerequisites

- **Node.js 20.12 or newer** (includes npm). Check with `node -v`.
- **Git**
- **A MySQL 8 database.** Either the team's Amazon RDS instance (ask a teammate for the credentials)
  or your own MySQL server. To use your own, create the schema first:

  ```bash
  mysql -u <user> -p < database/schema.sql
  ```

  This creates the `music_review_app` database and its tables.
- *(Optional)* A free Google Gemini API key from https://aistudio.google.com/apikey for the AI features.

### 1. Clone the repository

```bash
git clone <repository-url>
cd TuneBoxd
```

### 2. Configure environment variables

Copy the example file to `.env` in the **repository root** and fill in your values:

```bash
cp .env.example .env        # macOS / Linux / Git Bash
copy .env.example .env      # Windows Command Prompt / PowerShell
```

`.env` is gitignored. Never commit it or put credentials in code.

| Variable | Default | Notes |
| -------- | ------- | ----- |
| `DB_HOST` | none (**required**) | MySQL / RDS hostname |
| `DB_PORT` | `3306` | |
| `DB_USER` | none (**required**) | |
| `DB_PASSWORD` | none (**required**) | |
| `DB_NAME` | `music_review_app` | |
| `DB_SSL` | unset | `true` uses TLS to the database (set on Render) |
| `SESSION_SECRET` | dev-only placeholder | Signs the session cookie. **Required** when `NODE_ENV=production`. Generate one with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `PORT` | `4000` | Backend port |
| `NODE_ENV` | unset | `production` turns on `Secure` cookies |
| `MUSICBRAINZ_CONTACT` | project GitHub URL | Email or URL sent in the MusicBrainz User-Agent, as MusicBrainz asks |
| `GEMINI_API_KEY` | unset | Optional. Turns on the AI features |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Optional model override |

### 3. Install dependencies

From the repository root:

```bash
npm run setup
```

This runs `npm install` in both `backend/` and `frontend/`.

### 4. Apply database migrations

```bash
npm run migrate
```

Applies `database/migrations/*.sql`. Each migration is additive and safe to re-run.

### 5. Start the app

```bash
npm run dev
```

This starts both servers in one terminal (Ctrl+C stops them):

- Backend API: http://localhost:4000
- Frontend: **http://localhost:5173** ← open this one

The Vite dev server forwards `/api/*` requests to the backend, so the browser sees a single origin
and the session cookie works without any CORS setup.

On startup the backend checks the database and prints either `Database connection successful.` or
`Unable to connect to database (<code>). <hint>` and exits, so connection problems show up right away.

**Prefer two terminals?**

```bash
# Terminal 1: backend
cd backend
npm run dev

# Terminal 2: frontend
cd frontend
npm run dev
```

### 6. (Optional) Make yourself an administrator

Nobody is an admin by default. Promote the first one from the command line; after that, admins can
promote others from the **Admin** page.

```bash
npm --prefix backend run make-admin -- <username>
```

### 7. (Optional) Check the AI key

```bash
npm --prefix backend run check-ai
```

Sends one small request to Gemini and reports whether the key and model work (it never prints the key).

---

## npm scripts (repository root)

| Command | What it does |
| ------- | ------------ |
| `npm run setup` | Install backend and frontend dependencies |
| `npm run dev` | Run backend and frontend together in development mode |
| `npm run dev:backend` / `npm run dev:frontend` | Run just one of them |
| `npm run migrate` | Apply database migrations |
| `npm run build` | Build the frontend for production (`frontend/dist`) |
| `npm run preview` | Preview the production frontend build |
| `npm start` | Start the backend in production mode (also serves the built frontend) |
| `npm test` | Run the backend test suite |

---

## Running in production / deploying

TuneBoxd deploys to Render as **one web service**: Express serves both the API and the built React
app from the same origin. Render reads [render.yaml](render.yaml):

- Build: `npm run render-build` (installs dependencies and builds the frontend)
- Start: `npm start`
- Health check: `/api/health`

`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `MUSICBRAINZ_CONTACT` and `GEMINI_API_KEY` are entered in the
Render dashboard; `SESSION_SECRET` is generated by Render. Pushing to `main` redeploys the live site
automatically. Full steps are in [docs/deployment-render.md](docs/deployment-render.md).

To run a production build locally:

```bash
npm run build
NODE_ENV=production SESSION_SECRET=<long-random-string> npm start   # then open http://localhost:4000
```

> **Note:** the live site and local development share the same RDS database, so data you create
> locally also appears on https://tuneboxd.onrender.com/.

---

## Tests

```bash
npm test
```

Runs unit tests (validation, MusicBrainz mapping, AI helpers) and end-to-end API tests against the
**real database and live MusicBrainz**, so it needs a working `.env` and takes about a minute
(MusicBrainz allows 1 request per second). The API tests create throwaway users named `s3test_*` /
`s4test_*` and delete them at the end. The AI tests use a fake Gemini and never call Google.

---

## Project structure

```
TuneBoxd/
├── .env.example            Template for the repo-root .env
├── package.json            Root scripts (setup, dev, migrate, build, test)
├── render.yaml             Render deployment blueprint
├── scripts/dev.mjs         Starts backend + frontend together
├── database/
│   ├── schema.sql          Full MySQL schema
│   └── migrations/         Additive schema changes (applied by npm run migrate)
├── backend/
│   ├── scripts/            migrate.js, make-admin.js, check-ai.js
│   ├── test/               Unit + end-to-end API tests (node --test)
│   └── src/
│       ├── server.js       Startup: DB check, then listen
│       ├── app.js          Express app, sessions, routes, error handler
│       ├── config.js       Reads .env
│       ├── db.js           MySQL connection pool
│       ├── routes/         URL → controller mapping (/api/*)
│       ├── controllers/    HTTP layer: read request, call service, send JSON
│       ├── services/       Business logic (auth, music, reviews, lists, AI, ...)
│       ├── repositories/   All SQL, one file per table group
│       ├── middleware/     requireAuth, requireAdmin
│       └── utils/          Validation, formatting, errors
├── frontend/
│   ├── index.html
│   └── src/
│       ├── App.jsx         Routes
│       ├── api/            fetch wrappers for each backend area
│       ├── context/        AuthContext (current user, restored via GET /api/me)
│       ├── components/     Reusable UI (ReviewCard, StarRating, CoverArt, ...)
│       ├── pages/          One file per page (Home, AlbumPage, Diary, Lists, Stats, ForYou, Discover, Admin, ...)
│       └── styles.css
└── docs/                   Feature list, database notes, deployment guide
```

Database details (how the backend maps to the tables) are in
[docs/database-integration.md](docs/database-integration.md).

---

## API reference

All endpoints are under `/api`. Errors look like
`{ "error": "Message", "fieldErrors": { "email": "..." } }`.

### Auth and users

| Method | Path | Auth? | Purpose |
| ------ | ---- | ----- | ------- |
| POST | `/api/auth/register` | No | `{ username, email, password, confirmPassword }` |
| POST | `/api/auth/login` | No | `{ identifier, password }` (username or email) |
| POST | `/api/auth/logout` | No | Destroys the session and clears the cookie |
| GET | `/api/me` | Yes | Current user (`401` if not logged in) |
| PATCH | `/api/me` | Yes | Update `{ username, email, displayName?, bio?, avatarUrl? }` |
| GET | `/api/users` | No | Member list (with `isFollowing` when logged in) |
| GET | `/api/users/:username` | No | Public profile + stats |
| GET | `/api/users/:username/followers` \| `following` | No | Followers / following |
| POST / DELETE | `/api/users/:username/follow` | Yes | Follow / unfollow |
| GET | `/api/users/:username/reviews` \| `diary` \| `lists` \| `stats` | No | A member's public content (private diary/stats return 403) |

### Music, reviews, comments, diary

`/api/music/*` (search and album/artist/song details), `/api/reviews/*`, `/api/comments/*` and
`/api/diary/*`. See the route files in [backend/src/routes/](backend/src/routes/) for the full list.

### Lists, insights, AI and admin

| Method | Path | Auth? | Purpose |
| ------ | ---- | ----- | ------- |
| GET | `/api/lists` | Yes | Your lists (public and private) |
| GET | `/api/lists/recent` | No | Newest public lists |
| GET | `/api/lists/for/:targetType/:mbid` | Yes | Your lists, flagged if they contain this album/song |
| GET | `/api/lists/:id` | No | A list and its items (private: owner only, else 404) |
| POST / PATCH / DELETE | `/api/lists[/:id]` | Yes (owner) | `{ title, description?, isPublic? }` |
| POST | `/api/lists/:id/items` | Yes (owner) | `{ targetType, mbid }` |
| DELETE | `/api/lists/:id/items/:key` | Yes (owner) | Remove an item (`album-12`, `song-7`) |
| PUT | `/api/lists/:id/order` | Yes (owner) | `{ keys: [...] }` new order |
| GET | `/api/reviews/report-reasons` | No | Report reason codes and labels |
| POST | `/api/reviews/:id/report` | Yes | `{ reason, details? }` (not your own; once per review) |
| GET | `/api/insights/stats` | Yes | Your listening statistics |
| GET | `/api/insights/recommendations` | Yes | Saved recommendations (generated on first visit) |
| POST | `/api/insights/recommendations/refresh` | Yes | Regenerate recommendations |
| GET / POST | `/api/insights/summaries` | Yes | List / create `{ periodStart, periodEnd }` (max one year) |
| DELETE | `/api/insights/summaries/:id` | Yes (owner) | Delete a summary |
| POST | `/api/insights/discover` | Yes | Ask TuneBoxd `{ prompt }` → verified album suggestions (15/hour per user) |
| GET | `/api/music/albums/:mbid/digest`, `/api/music/songs/:mbid/digest` | No | AI review digest (cached; null under 2 reviews) |
| GET | `/api/admin/reports?status=&sort=` | Admin | `pending` (default), `removed`, `dismissed`, `reviewed`, `all`; `sort=severity` for the AI's most serious first |
| POST | `/api/admin/reports/:id/dismiss` \| `remove` \| `restore` | Admin | Keep, hide or un-hide the reported review |
| POST | `/api/admin/reports/:id/analyze` | Admin | Run the AI moderation assistant |
| GET | `/api/admin/users?q=` | Admin | Accounts with review and flagged counts |
| PATCH | `/api/admin/users/:id` | Admin | `{ accountStatus?, role? }` (not yourself; never the last active admin) |

---

## How sessions and security work

- On login the server checks the bcrypt hash and account status, regenerates the session (preventing
  session fixation) and stores only the user id.
- The browser gets an `HttpOnly`, `SameSite=Lax` cookie named `tuneboxd.sid` (also `Secure` in
  production). Nothing about auth is stored in `localStorage`.
- `requireAuth` re-reads the user from MySQL on every request, so a suspended or deleted account
  loses access immediately. `requireAdmin` checks the admin role the same way.
- Password hashes and other members' emails are never sent to the browser.
- Sessions live in memory, so restarting the backend logs everyone out (accounts are safe in MySQL).

---

## Troubleshooting

| Problem | Fix |
| ------- | --- |
| `Unable to connect to database` on startup | Check the `DB_*` values in `.env`. For RDS, make sure your IP is allowed in the security group and try `DB_SSL=true`. |
| Logged out after restarting the backend | Expected: sessions are kept in memory. Log in again. |
| AI pages say the feature is unavailable | Set `GEMINI_API_KEY` in `.env`, restart, and run `npm --prefix backend run check-ai`. |
| Search is slow | MusicBrainz allows 1 request per second; the backend queues and caches requests. |
| Live site is slow to load the first time | Render's free plan sleeps when idle; wait 30–60 seconds. |

## Not built yet

Review likes, notifications, OAuth sign-in, email verification and password reset.
