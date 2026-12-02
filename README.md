# Habitual

## Overview

Habitual is a personal habit, task, and milestone tracker built for our Internet Programming capstone. The frontend uses React, Vite, and Tailwind CSS; the backend uses Express and PostgreSQL with cookie-based sessions.

- **Today:** Check off scheduled habits and open tasks, review progress, and open active milestones.
- **Tasks:** Create, rename, complete, reopen, delete, and optionally link one-time tasks to milestones.
- **Habits:** Schedule recurring habits, record check-ins, review history and streaks, and archive or restore habits.
- **Milestones:** Set larger goals with optional target dates and track linked tasks and habits.
- **Appearance:** Responsive navigation, light/dark themes, and reduced-motion support.

Live app: [Habitual](https://habitual-2rmu.onrender.com).

GitHub repository: [haquemm583/Habitual](https://github.com/haquemm583/Habitual).

## Setup instructions

### Local development

Use Docker Desktop with its Linux engine running. Copy `.env.example` to `.env` and fill it in (see [Environment variables](#environment-variables)).

```sh
git clone https://github.com/haquemm583/Habitual.git
cd Habitual
docker compose up --build -d
```

Open http://localhost:9000. Source changes appear automatically. The backend health check is http://localhost:3000/api/health. See [Docker commands](#docker-commands) for container commands.

Vite proxies `/api` to `http://backend:3000` inside Docker. Docker installs Node.js 26 dependencies and runs PostgreSQL 18; a host Node.js installation is not required. Local ports 9000, 3000, and 5432 must be available. Database initialization scripts run when the database volume is first created; backend startup then applies habit/task migrations automatically.

### Production setup

The deployed app uses **Supabase for the PostgreSQL database** and **Render for the React frontend and Express backend**. Express serves the built frontend and API together from the Render app URL. Local development continues to use PostgreSQL in Docker.

Build the frontend with `npm ci && npm run build` from `frontend/`. Install backend dependencies with `npm ci` from `backend/`, then run `npm start` there with `NODE_ENV=production`. Keep `frontend/dist/` at its repository-relative location: Express serves both the built frontend and `/api` from the same origin, including browser route fallback.

Create the PostgreSQL database in Supabase and initialize a new database using `db/init/001_tables.sql` before starting the backend; startup migrations extend that base schema. Set `DATABASE_URL` in Render to the Supabase PostgreSQL connection string, generate a `SESSION_SECRET`, and set `FRONTEND_ORIGIN` to the exact public origin (`https://habitual-2rmu.onrender.com` for the linked deployment). `PORT` defaults to 3000. On Render, `RENDER=true` enables trust for its HTTPS proxy. Production session cookies require HTTPS.

Vite's development proxy is not part of the production build. A Vite preview serves frontend assets only and does not provide the backend API proxy.

## Environment variables

For local Docker development, copy `.env.example` to `.env` and fill in these variables. For production, configure backend environment variables in Render; `DATABASE_URL` points to Supabase instead of the Docker `db` service. `POSTGRES_USER` and `POSTGRES_PASSWORD` configure the local Docker database. Never commit `.env` or share its sensitive values.

| Variable | Description | Example | Modifiable | Sensitive |
| --- | --- | --- | --- | --- |
| `POSTGRES_USER` | Username for the PostgreSQL database. Postgres creates this user when the database volume is first created. | `habitual` | Yes, but changes only take effect after `docker compose down --volumes`, which deletes all data. | Yes |
| `POSTGRES_PASSWORD` | Password for the PostgreSQL user. Postgres sets it when the database volume is first created. | `change-me-to-a-strong-password` | Yes, but changes only take effect after `docker compose down --volumes`, which deletes all data. | Yes |
| `DATABASE_URL` | Connection string the backend uses to reach PostgreSQL. Locally, built from `POSTGRES_USER` and `POSTGRES_PASSWORD`; in production, supplied by Supabase. | `postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/habitual` | Keep the default for Docker; use the Supabase connection string in Render. | Yes, it contains the password |
| `SESSION_SECRET` | Secret used to sign session cookies. Must be a random value of at least 32 characters, or the backend will not start. | Output of the command below | Yes. Changing it signs out every user. | Yes |
| `FRONTEND_ORIGIN` | Frontend origin allowed to send authentication and task requests. Defaults to `http://localhost:9000`. | `http://localhost:9000` | Yes, if the frontend is served from a different URL. | No |

Generate a `SESSION_SECRET` with this command, then paste the output into `.env`. It only needs Docker and works in PowerShell, Command Prompt, and macOS or Linux terminals:

```sh
docker run --rm node:26 node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

It prints a 64-character random hex string. Each person should generate their own secret.

## Docker commands

Run these from the project root. The `exec` and `logs` commands need the containers to be running.

| Command | Description |
| --- | --- |
| `docker compose up --build -d` | Build and start the frontend, backend, and database containers. The frontend and backend dev servers start automatically. |
| `docker compose up --build -d -V` | Rebuild after adding packages. `-V` recreates the `node_modules` volumes and keeps the database. |
| `docker compose exec frontend npm run lint` | Check frontend source code with Oxlint. |
| `docker compose exec frontend npm run build` | Build the frontend into `frontend/dist/`. |
| `docker compose stop frontend` | Stop the frontend dev server so port 9000 is free for a preview. |
| `docker compose run --rm -p 9000:9000 frontend npm run preview -- --port 9000` | Serve the built `frontend/dist/` at http://localhost:9000 to test the production build. Run the build and stop commands first. Press Ctrl+C to stop; `--rm` removes the temporary container. |
| `docker compose start frontend` | Restart the frontend dev server after previewing. |
| `docker compose logs -f frontend` | Follow frontend container logs. |
| `docker compose logs -f backend` | Follow backend container logs. |
| `docker compose down` | Stop and remove the containers. The database volume is kept. |
| `docker compose down --volumes` | Stop and remove the containers and volumes, deleting all database data. |

## Project structure

```text
backend/src/      Express routes, database pool, and session configuration
db/init/          PostgreSQL initialization scripts
frontend/
  public/         Static files, such as the favicon and branding images
  src/
    auth/         Shared auth context and API requests
    components/   Reusable components, including auth provider and route guard
    pages/        Routed pages, such as Home, Dashboard, and Login
    App.jsx       App routes and layout
    index.css     Tailwind CSS entry point
    main.jsx      React root
```

Styling uses Tailwind CSS through its Vite plugin. Add utility classes directly to JSX `className` attributes; `src/index.css` defines the shared palette, theme colors, and motion tokens. No separate Tailwind or PostCSS configuration is needed.

App pages use a compact left sidebar on desktop. Hovering over it or moving keyboard focus inside expands it over the content without shifting the page and reveals text beside the icons. It collapses when the pointer and keyboard focus leave. Pin sidebar open keeps it expanded and reserves space beside the page; Unpin sidebar restores automatic expansion. The pin choice lasts while navigating app pages and resets on reload. Navigation and sidebar controls retain screen-reader names and high-contrast tooltips. Tooltips can be hovered and dismissed with Escape. The current page has a highlighted icon and `aria-current="page"`. Below 768px, Menu opens a navigation drawer with icons and text; selecting a link, pressing Escape, or choosing Close menu dismisses it. Login and registration use a separate layout without the sidebar. Expansion animation respects reduced-motion preferences.

Motion stays brief: pages enter with a subtle fade and 6px movement, the sidebar resizes and crossfades its branding, and the mobile drawer animates on opening. Sidebar hover has a 150ms closing grace period. Form controls and task rows ease their color changes. Route entry effects run when the pathname changes, so ordinary task and form updates do not restart them. Motion effects are disabled when the browser requests reduced motion.

Dark mode is available at the bottom of the sidebar, in the mobile navigation drawer, and above the sign-in and registration forms. The toggle exposes its state to assistive technology and supports keyboard activation. On the first visit, the theme uses the device preference. Choosing a theme saves `habitual-theme` in local storage and applies it before React loads on later visits. The toggle still works for the current visit if browser storage is unavailable.

## API documentation

### Authentication and tasks

The local backend runs at http://localhost:3000, and the development frontend reaches it through the `/api` proxy. Production uses the public app origin with the same `/api` paths. Request bodies are JSON and limited to 16 KB. Endpoints that require authentication need the session cookie set by `POST /api/auth/login` and return `401` without it. Authentication, task, habit, and milestone routes reject non-GET requests with an `Origin` header other than `FRONTEND_ORIGIN` or `http://localhost:3000` with `403`.

| Method | Endpoint | Auth required | Description | Example request body | Expected status |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/api/health` | No | Check that the backend is running and can reach the database. | None | `200` ok, `503` database unavailable |
| `POST` | `/api/auth/register` | No | Create an account. Name must be 1 to 100 characters and password 8 to 128 characters. Returns the new user's `id`, `name`, and `email`. | `{"name": "Test User", "email": "test@example.com", "password": "Test-password-123!"}` | `201` created, `400` invalid fields, `409` email already exists |
| `POST` | `/api/auth/login` | No | Sign in and start a session. Returns the user's `id`, `name`, and `email` and sets the session cookie. | `{"email": "test@example.com", "password": "Test-password-123!"}` | `200` ok, `400` missing fields, `401` wrong email or password |
| `GET` | `/api/auth/me` | Yes | Get the signed-in user's `id`, `name`, and `email`. | None | `200` ok, `401` not signed in |
| `POST` | `/api/auth/logout` | No | End the current session. Deletes the session from the database and clears the session cookie. | None | `204` no content |
| `GET` | `/api/tasks` | Yes | List the signed-in user's tasks, oldest first. | None | `200` ok |
| `POST` | `/api/tasks` | Yes | Create a task. Name must be 1 to 200 characters; `completed` defaults to `false`; optional `milestoneId` links an owned milestone. | `{"name": "Drink water"}` | `201` created, `400` invalid fields |
| `PATCH` | `/api/tasks/:id` | Yes | Update `name`, `completed`, and/or `milestoneId`. `PUT` works the same way. | `{"completed": true}` | `200` ok, `400` invalid ID or fields, `404` task not found |
| `DELETE` | `/api/tasks/:id` | Yes | Delete a task. | None | `204` no content, `400` invalid ID, `404` task not found |

Task responses contain `id`, `name`, `completed`, `milestoneId`, and `createdAt`. For tasks and habits, `milestoneId` must be a positive integer identifying a milestone in the same account, or `null` to leave it unassigned. Omit it on updates to keep the existing link. Invalid or foreign-account milestone assignments return `400`.

Send JSON bodies with `Content-Type: application/json` and retain the `habitual.sid` session cookie after login. Error responses generally contain `{ "error": "message" }`; malformed JSON returns `400`, bodies over 16 KB return `413`, and unexpected server errors return `500`.

### Milestone endpoints

All milestone endpoints require authentication. Responses contain `id`, `name`, `description`, `targetDate`, `completedOn`, and `createdAt`. Optional dates use `YYYY-MM-DD` or `null`. Names must contain 1–200 characters; descriptions allow up to 2000 characters.

| Method | Endpoint | Body / result | Success status |
| --- | --- | --- | --- |
| `GET` | `/api/milestones` | Array of owned milestones, incomplete first, then earliest target date; undated milestones last within each group. | `200` |
| `GET` | `/api/milestones/:id` | One owned milestone. | `200` |
| `POST` | `/api/milestones` | `{ "name": "Run a 5k", "description": "Build endurance", "targetDate": "2027-01-31" }`; only `name` is required. Returns the created milestone. | `201` |
| `PATCH` | `/api/milestones/:id` | Any of `name`, `description`, `targetDate`, `completedOn`. Set `completedOn` to a date to finish or `null` to reopen. Returns the updated milestone. | `200` |
| `DELETE` | `/api/milestones/:id` | Deletes the milestone; linked tasks and habits remain and become unassigned. | `204` |

Invalid IDs/fields return `400`, missing sessions `401`, rejected browser origins `403`, and missing or another account's milestone `404`. Set optional description/date fields to `null` to clear them. Milestone completion is manual and independent of linked item completion.

### Habit endpoints

All habit endpoints require authentication and a valid IANA `timezone` query parameter on every request, including writes, such as `?timezone=America%2FChicago`. Optional `month=2026-12` selects the history/calendar month; otherwise the server uses the current month in that timezone.

| Method | Endpoint | Body / result |
| --- | --- | --- |
| `GET` | `/api/habits` | `{ today, month, habits, summary }`; habits include schedules, active periods, completions, `milestoneId`, and calculated progress/history. |
| `POST` | `/api/habits` | `{ "name": "Walk", "description": "", "startDate": "2026-12-02", "weekdays": [1, 2, 3, 4, 5], "milestoneId": null }`; returns `{ "id": 1 }`. Name, start date, and weekdays are required. Sunday is `0`, Monday is `1`. |
| `PATCH` | `/api/habits/:id` | Any of `name`, `description`, `weekdays`, `milestoneId`. Start-date changes are rejected. |
| `PUT` | `/api/habits/:id/checkins/:date` | `{ "completed": true }` or `{ "completed": false }`; repeated writes are safe. Date uses `YYYY-MM-DD`. |
| `POST` | `/api/habits/:id/archive` | Archive a habit. |
| `POST` | `/api/habits/:id/restore` | Restore an archived habit. |
| `DELETE` | `/api/habits/:id` | Permanently delete the habit and its check-ins. |

Creation returns `201`; successful mutations of existing habits return `204`. Invalid fields/context return `400`, missing sessions `401`, rejected browser origins `403`, another account's or missing habit `404`, and attempts to edit or check in an archived habit `409`. Names allow 1–200 characters, descriptions up to 2000, and weekdays must be a nonempty array of unique integers from 0–6. See [Habit tracking](#habit-tracking) for scheduling and progress rules.

## User roles and workflows

The app has one registered-user permission level. It does not implement administrator roles, team roles, or shared accounts/data.

| Access level | Available actions |
| --- | --- |
| Guest (signed out) | View `/welcome`, register at `/register`, and sign in at `/login`. Protected pages redirect to Login. |
| Registered user (signed in) | Use Today, Tasks, Habits, and Milestones. Read and change only the account's own records. Sign out through Logout. |

### Main workflows

1. **Create an account and sign in:** Register with a name, email, and password of 8–128 characters. Registration returns to Login; sign in to open the requested protected page or Today (`/`).
2. **Review today:** Check off today's scheduled habits and open tasks on `/`. Progress rings summarize habit check-ins today and completion across all tasks. Recently completed tasks remain visible during the current page visit for reopening; completion notices also offer Undo. Open an active milestone or use All tasks/All habits for management.
3. **Manage tasks:** Open `/tasks`, enter a name, optionally choose a milestone, and select Add Task. Edit to rename or reassign a task. Switch between Active and Completed to finish or reopen tasks. Delete from the edit form. Changes persist after reload.
4. **Manage recurring habits:** Open `/habits`, enter a name, and select Add habit. New habits repeat daily starting today. Customize habit exposes schedule, start date, description, and milestone assignment. Use Edit to change details, archive, or permanently delete with confirmation. History opens a dialog for past check-ins; Progress shows overall statistics and a monthly calendar. Archived lists habits available to restore; open History to permanently delete an archived habit with confirmation.
5. **Work toward a milestone:** Open `/milestones` and select New milestone. Supply a name and optional description/target date. Open the milestone to complete linked tasks and today's habits or create linked items directly. Existing items can be assigned from Tasks or Habits. Mark the milestone complete manually or reopen it; use Active/Completed to review it. Deleting a milestone asks for confirmation and keeps its tasks and habits unassigned.
6. **End a session:** Choose Logout. Protected pages then require login. The browser session cookie has a 24-hour expiry; signing in on the same browser survives reloads.

## Authentication

The backend provides `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, and `POST /api/auth/logout`. Open `/register` or follow the Create account link on Login to register with a name, email, and password of 8 to 128 characters. Passwords are hashed with Argon2id. Registration returns to Login with a success message and the account email filled in. Sign in to start a session. Invalid fields and duplicate email addresses display errors; authenticated visitors to `/register` return to Today.

Sessions are stored in PostgreSQL; the session table is created automatically. The browser receives an HTTP-only cookie that expires after 24 hours. `NODE_ENV=production` requires HTTPS for this cookie. `FRONTEND_ORIGIN` defaults to `http://localhost:9000` and controls which frontend origin may submit authentication and task requests.

React checks the current session when the app starts. Home (`/`) is the protected Today page, with interactive task and habit checklists and active milestone links. Management pages live at `/tasks`, `/habits`, and `/milestones`; `/milestones/:id` shows a milestone's linked checklists. The old `/dashboard` URL redirects to `/`. Logged-out visits to these pages redirect to Login; successful login returns to the requested page or defaults to `/`. Logout removes the server session and updates navigation. Session-check failures display an error and retry control. The public landing page remains available at `/welcome`, with a headline, account links, an introductory checklist, and team credit in the footer. Signed-in visitors to `/welcome` go to Today. Each user's tasks are stored in PostgreSQL and loaded through the tasks API.

The Tasks page starts in Active and offers Active/Completed views with counts. Switch to Completed to review finished tasks or uncheck an item to make it active again. Creating, renaming, completing, and deleting tasks are saved to the database, so changes persist across reloads. Task-loading failures show an error and retry control. Required registration fields and password guidance remain visible.

### Manual verification

1. Create a test account through `/register`, verify the Login success message, and check that a duplicate email displays an error.
2. Visit `/`, `/tasks`, and `/habits` while logged out and verify redirection to `/login`.
3. Submit an incorrect password and verify the error message.
4. Sign in correctly, verify Today loads, and refresh to verify the session persists.
5. Use Logout, then revisit `/` and verify login is required again. Open `/tasks` while logged out, sign in, and verify that login returns to Tasks. Verify `/dashboard` redirects to `/`.
6. Check navigation and both authentication forms at a narrow mobile width.
   Verify that Menu opens the navigation drawer, links close it, and Escape returns focus to Menu. On desktop, verify that the sidebar remains beside the page content.
7. On `/tasks`, create a task, rename it, mark it complete, and delete it, reloading the page after each step to verify the change persists. Sign in as a different account and verify the first account's tasks are not shown.
8. Complete a task on Tasks, switch to Completed, and uncheck it to restore it. Check the empty state after completing all tasks. Return to Today and verify the task counts reflect the saved changes.
9. Visit `/welcome` while logged out and verify the introductory checklist, footer team credit, and account links. If task loading fails, verify that the error and retry control stay visible. Verify Today supports task completion and habit check-ins, while full task management remains on Tasks.
10. Toggle Dark mode with the mouse and keyboard. Navigate between app and authentication pages, then reload to verify that the preference persists. Check task rows, inputs, landing page, and sidebar labels in both themes at desktop and mobile widths.

## Habit tracking

Open **Habits** from the sidebar or mobile menu to manage recurring habits. Today shows today's scheduled habits, open tasks, and active milestone links.

Habit creation starts with a name and **Add habit** (or Enter). New habits default to every day, starting today. **Customize habit** exposes specific weekdays, start date, optional description, and milestone assignment. Weekday checkboxes appear after selecting **Specific days**. Each row has a completion control, streak, **History**, and **Edit** (or **Restore** when archived). History opens a calendar dialog; Edit loads the form with archival/deletion controls. Switch between **Active**, **Progress**, and **Archived**. Progress contains overall statistics and the calendar. History and overall calendar month controls share the selected month.

- Create a habit with a name, optional description, start date, and daily or selected-weekday schedule. Names support 1–200 characters and descriptions up to 2000. Supported start dates range from 1900 through 9998 and can be past, today, or future. The start date stays fixed after creation.
- Check off today's habit or open **History** to mark or undo an earlier scheduled date in its history calendar. Future dates, dates before the start, and unscheduled dates cannot be checked off. Dates during an archived interval are also unavailable. Earlier scheduled dates count as missed until completed.
- Editing a schedule changes tomorrow onward, or the start date if later. Historical schedules and check-ins stay intact. The most recent edit replaces pending schedule changes.
- Current and longest streaks count consecutive scheduled completions. Unscheduled days do not break streaks; unfinished today does not break a streak until tomorrow. Correcting past check-ins recalculates progress.
- Archive a habit to preserve its history in read-only form. Restore it to resume tracking with a fresh current streak. The longest streak remains available. Same-day restoration preserves today's check-in while starting a new streak period. Permanent deletion requires confirmation and removes the habit's history.
- Weekly progress starts Monday. Percentages count scheduled dates through today, including unfinished today. Per-habit and overall calendars use the selected month. Overall streak cards show the best current and longest individual streak among active habits. Archived habits are excluded from every overall total, including past dates; archiving can therefore change historical totals.
- The device timezone determines today. Existing check-ins keep their original calendar dates when the device timezone changes. The page refreshes on focus and every 30 seconds while visible, including across midnight. Reminders are deferred.

Backend startup applies the migrations in `backend/src/migrations/` to both existing and new databases. One-time tasks use `tasks` and recurring habits use `recurring_habits`. The startup migration renames the old `habits` task table in place, preserving task IDs, completion status, and milestone links. Existing database volumes can be reused.

Run habit unit tests locally with `node --test backend/test/habit-progress.test.js`. With Docker running, run all regression checks:

```sh
docker compose exec backend node --test test/habit-progress.test.js test/habits-api.test.js tests/test_api.js
```

The habit API tests remove their own test accounts and related data. Existing authentication/task tests retain their test accounts.

Manual checks: create a daily habit starting yesterday; complete yesterday and today and verify streaks and percentages after reload. Change its weekdays and verify today's schedule stays unchanged. Complete/undo a habit on Today. Archive it and verify overall totals exclude it, then restore it and verify history remains. Cancel and confirm permanent deletion. Repeat on mobile and in dark mode, and verify regular tasks still work.

## Milestone tracking

Milestone lists have Active and Completed views, optional target-date tiles, and overdue indicators. Each row summarizes linked task completion and this week's check-ins for linked active habits. Milestone details show all linked tasks and habits, with controls for task completion and scheduled habit check-ins. Archived habits remain visible there without check-in controls. New items created on the detail page are linked automatically.

Milestone completion records a calendar date supplied by the browser. Completing all linked items does not automatically finish a milestone, and completing a milestone does not finish or archive its items. Edit from the milestone list to change its name, description, or target date, or delete it with confirmation.

Manual checks: create a milestone, link an existing task and habit, and create linked items on its detail page. Complete a task and a scheduled habit; verify progress after reload. Mark the milestone complete, reopen it, and check both list views. Delete it and verify linked items remain unassigned. Sign in with another account and verify that the milestone and its records are inaccessible.

## AI Usage Disclosure

AI tools assisted with Habitual's development in the following areas:

- **GPT-6.1sol:** Code reviews, pull request reviews, Tailwind CSS style generation, habit logic and calculations, and assistance with deployment setup.
- **Gemini Hydrogen 4:** Correcting code errors and planning the task database schema.
- **Opus 5.5:** Assistance with unit test creation, database schema planning, code reviews, and app ideas.

## Working together

Pull the latest main before starting work, create a branch for your task, and open a pull request when ready:

```sh
git switch main
git pull
git switch -c feature/your-task
```

Commit `package-lock.json` when dependencies change. Do not commit `node_modules/`, `dist/`, or local `.env` files. Run `docker compose exec frontend npm run lint` and `docker compose exec frontend npm run build` before opening a pull request.
