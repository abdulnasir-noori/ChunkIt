# ChunkIt: Student Assignment Tracker (ECE1779 Final Project)

ChunkIt helps students break large assignments into small sub-tasks ("chunks"), track real progress, and get reminded before deadlines.
It is a React + Express + PostgreSQL application, containerized with Docker and deployed with Docker Swarm on DigitalOcean.

## Video Demo

**Video:** https://drive.google.com/file/d/1ZNiWY2LyxNNJCUaNe6-zoV2YKSH5Tx3j/view?usp=sharing

---

## 1. Team Information

| Name | Student Number | Email |
|---|---|---|
| Mahmoud Anklis | 1005198313 | mahmoud.anklis@mail.utoronto.ca |
| Abdul Nasir Noori | 1007245009 | nasir.noori@mail.utoronto.ca |

---

## 2. Motivation

**Problem.** Students juggle assignments across four to six courses at once, and the information needed to manage them is scattered. Due dates live on each course's Quercus page, syllabi and announcements, while progress is tracked in spreadsheets, planners or generic to-do apps. No single place answers: *What is due this week? How far along am I? What should I work on next?*

**Intended users.** Undergraduate and graduate students managing several concurrent courses, especially those with large multi-week assignments and projects that need to be broken into smaller steps.

**Why it matters.** Missed or rushed deadlines usually come from poor visibility of upcoming workload rather than lack of ability. Large assignments are especially risky because they look "not due yet" until it is too late. A tool that breaks work into steps, shows real progress and reminds students before deadlines reduces last-minute work and missed submissions.

**Limitations of existing solutions.**
- Quercus lists instructor-posted due dates, but students cannot break assignments into their own sub-tasks or track partial progress.
- Spreadsheets are manual, have no reminders, and are awkward to view as a calendar.
- General to-do apps (e.g. Notion) are not structured around courses and assignments, so students must build that structure themselves.

---

## 3. Objectives

The main objective is to give students one place to organize their assignments, see upcoming deadlines and track completion progress, built as a **stateful cloud-native application** that meets the course's core requirements.

Application objectives:
- **Accounts:** users register and log in; each user's courses, assignments and progress are private to them.
- **Courses:** organize assignments by course.
- **Assignments:** create, update and delete assignments with a title, description, course, due date and priority.
- **Sub-tasks:** break large assignments into smaller steps.
- **Progress tracking:** a completion bar, updated automatically from sub-tasks or set manually.
- **Deadlines:** views of upcoming and overdue assignments, plus a calendar view by week or month.
- **Reminders:** email reminders before an assignment is due.

Cloud objectives:
- Containerize every component and run it locally with Docker Compose.
- Persist all state in PostgreSQL on storage that survives container restarts and redeployments.
- Deploy to DigitalOcean with Docker Swarm, using replication and load balancing.
- Monitor the deployment with DigitalOcean metrics and alerts.
- Implement two advanced features: email notifications (integration with an external service) and security (authentication and authorization).

---

## 4. Technical Stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | **React 18** built with **Vite 5**, served by **nginx 1.27** | UI. nginx also proxies `/api/` to the backend service, so the browser only talks to one origin |
| Backend | **Node.js 20 + Express 4**; `pg`, `jsonwebtoken`, `bcryptjs` | REST API, authentication (JWT + bcrypt hashing), progress logic |
| Notifier | Node.js worker (same image as the backend, different command) | Periodically finds assignments due soon and emails reminders through the **Resend** HTTP API |
| Database | **PostgreSQL 16** (`postgres:16-alpine`) | All application state |
| Containers | **Docker**, **Docker Compose** | Images for frontend/backend; Compose for local multi-container development |
| Cloud provider | **DigitalOcean Droplets** (IaaS) | VMs that host the Swarm cluster |
| Persistent storage | **DigitalOcean Volume** (cloud), named Docker volume (local) | Holds the PostgreSQL data directory |
| Orchestration | **Docker Swarm** | Replication, load balancing, rolling updates, self-healing |
| Monitoring | **DigitalOcean Monitoring** | CPU, memory and disk metrics plus alert policies; container logs |
| Image registry | **Docker Hub** | Swarm nodes pull the backend and frontend images from here |

**Architecture**

![](docs/architecture.png)

*The browser talks only to the nginx frontend, which serves the React app and forwards `/api` requests to the backend replicas. All state is in PostgreSQL, whose data directory sits on a DigitalOcean Volume. The notifier reads PostgreSQL and sends reminders through Resend. DigitalOcean Monitoring watches the Droplets.*

**Why these choices** (from our proposal, confirmed during the project):
- **PostgreSQL:** the data has clear relationships (users → courses → assignments → sub-tasks); foreign keys, constraints and transactions keep it consistent.
- **DigitalOcean:** direct control over VMs and networking, which is what Swarm needs. The trade-off is that we manage more of the infrastructure than with a PaaS.
- **Docker Swarm:** provides replication, load balancing and recovery while being simpler than Kubernetes. The trade-off is fewer advanced features, such as autoscaling.

---

## 5. Features

### 5.1 Application features

- **Accounts:** register and log in. Each user only ever sees their own data.
- **Courses:** create a course with a name, an optional code and a colour, then list and delete courses. Deleting a course also deletes its assignments.
- **Assignments:**
  - create with a title, optional course, due date and time, and priority (low, medium or high);
  - filter the list by course;
  - change the status (not started, in progress, done);
  - delete.

  Each assignment card shows its course colour, priority, due date, sub-task count and a progress bar.
- **Sub-tasks ("chunks"):** add, tick or untick, and delete. **Progress and status are recomputed automatically** whenever a sub-task changes; for example, 2 of 3 done gives 67% and *in progress*. An assignment without sub-tasks has a manual progress slider instead.
- **Dashboard:** *Overdue* and *Due in the next 14 days*. Finished assignments drop off automatically.
- **Calendar:** a month view with assignments shown on their due dates in their course colour, and buttons for the previous and next month.
- **Email reminders:** sent before an assignment is due (§5.3).

The API supports more than the UI currently uses, such as editing courses and assignment details, renaming sub-tasks, and filtering by status or date range (see §7.7).

### 5.2 How the project meets the course requirements

| Requirement | How ChunkIt meets it |
|---|---|
| Docker + Docker Compose | Dockerfiles for backend and frontend (multi-stage build → nginx); `docker-compose.yml` runs db, backend, notifier and frontend |
| PostgreSQL | All state (users, courses, assignments, sub-tasks, sent notifications) is in PostgreSQL 16 |
| Persistent storage | Data directory on a named volume locally and on a **DigitalOcean Volume** in the cloud; Postgres is pinned to that node with a Swarm placement constraint |
| Deployment provider | DigitalOcean Droplets |
| Orchestration (Swarm) | `docker-stack.yml`: frontend ×2, backend ×2, notifier ×1, db ×1; routing-mesh load balancing; `start-first` rolling updates; automatic container replacement |
| Monitoring | DigitalOcean Monitoring with alerts for CPU > 80%, memory > 85%, disk > 80%; `docker service logs`; `/api/health` |

### 5.3 Advanced features

**1. Integration with external services: email reminders.**
A separate notifier service (one replica) periodically finds assignments that are not done, are due within `NOTIFY_WINDOW_HOURS`, and have not been reminded yet, then emails the owner through Resend. Duplicate protection has three layers:
- a single replica;
- a PostgreSQL advisory lock;
- a reservation row in `notifications_sent`, inserted with `ON CONFLICT DO NOTHING` before sending and deleted if sending fails, so the reminder is retried.

Without a Resend API key (or with `EMAIL_MODE=log`), the notifier prints each email to its logs instead of sending it. We verified on a fresh database that a reminder is produced once and not repeated on later runs (see §7.6).

*Known limitation:* the notifier opens its database connection outside its error handling. If PostgreSQL is unreachable at the moment a check starts, the notifier process exits. Under Docker Swarm the service is restarted automatically; under local Compose it has to be restarted with `docker compose up -d notifier`.

**2. Security enhancements: authentication and authorization.**
- Passwords are hashed with bcrypt.
- Login issues a signed JWT with a 7-day expiry.
- Every API route except `/auth/*` and `/health` requires a valid `Bearer` token.
- Every query is scoped to the user ID taken from the token. Sub-tasks are checked through their parent assignment, and other users' items return 404.
- All SQL is parameterized.
- Login gives the same error for an unknown email and a wrong password, so attackers can't tell which accounts exist.

---

## 6. User Guide

### 6.1 Register and log in
1) Click "Need an account? Register".
2) Type your email and create a new password in the corresponding fields.
2) Click "Register".
![](docs/register_login.png)

### 6.2 Manage courses
1) Fill in corresponding fields: course name, course code (optional), and choose a color.
2) Click "Add".
![](docs/manage_courses.png)

### 6.3 Create and edit assignments
1) Fill in the corresponding fields: title, choose course code (optional), set due date, and choose priority.
2) Click "Add".
![](docs/create_assignment.png)

### 6.4 Break an assignment into sub-tasks and track progress
1) Click "Sub-tasks (0/0)".
2) Add subtasks.
3) Check boxes for any subtasks which are done (progress bar should automatically update).
![](docs/assignment_subtasks.png)
![](docs/assignment_subtasks_progress.png)

### 6.5 Dashboard: upcoming and overdue
![](docs/dashboard.png)

### 6.6 Calendar view
![](docs/calendar_view.png)

### 6.7 Email reminders
For any uncompleted assignments which are due less than 48 hours, you should receive an email reminder (Note: this currently only works for an email which has an associated Resend account, and uses that API key inside the .env file. Both emails have to be matching. For real deployment this would be modified.)
![](docs/email_reminder.png)

---

## 7. Development Guide

### 7.1 Prerequisites
- Docker Desktop (or Docker Engine + the Compose plugin)
- Git
- Optional: `curl` (or Git Bash on Windows) for the verification steps below

### 7.2 Environment setup and configuration

```bash
git clone https://github.com/abdulnasir-noori/ChunkIt.git
cd ChunkIt/ChunkIt         # the app (and docker-compose.yml) is in the ChunkIt/ subfolder
cp .env.example .env
```

Edit `.env`:

| Variable | Purpose | Local value |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Database credentials (used by Postgres and the backend) | Any values |
| `JWT_SECRET` | Key used to sign login tokens | Any long random string |
| `EMAIL_MODE` | `log` prints reminder emails to the notifier's logs; `resend` really sends them | `log` |
| `RESEND_API_KEY`, `EMAIL_FROM` | Resend API key and sender (only when `EMAIL_MODE=resend`) | Empty |
| `NOTIFY_WINDOW_HOURS` | Remind about assignments due within this many hours | `48` |
| `NOTIFY_INTERVAL_MINUTES` | How often the notifier checks | `15` |
| `REGISTRY_USER` | Docker Hub username (Swarm deployment only) | Not needed locally |

**No sensitive credentials are needed for local execution and testing.** With `EMAIL_MODE=log` (or an empty `RESEND_API_KEY`), the notifier prints each reminder email to its logs instead of sending it, so every feature can be verified without a Resend account. To send real emails, set `EMAIL_MODE=resend` and a Resend API key. With Resend's test sender (`onboarding@resend.dev`), emails are only delivered to the Resend account owner's address.

### 7.3 Run the application

```bash
docker compose up -d --build
docker compose ps            # db (healthy), backend, notifier, frontend all running
```

- App: http://localhost:3000
- API health (through nginx): http://localhost:3000/api/health
- Backend directly: http://localhost:8000/api/health (Compose maps host port 8000 to the backend's port 4000)

After changing backend code, rebuild with `docker compose up -d --build backend notifier`; after frontend changes, with `--build frontend`.

### 7.4 Database initialization

There is no separate migration step. On startup the backend connects to PostgreSQL (retrying up to 30 times while the database starts) and runs `CREATE TABLE IF NOT EXISTS` for:

| Table | Contents |
|---|---|
| `users` | email (unique), bcrypt password hash |
| `courses` | name, code, colour; owned by a user |
| `assignments` | title, description, due date, priority, status, progress; owned by a user, optional course |
| `sub_assignments` | title, done flag; belongs to an assignment |
| `notifications_sent` | which reminders have been sent (prevents duplicates) |

The schema is in [`backend/server.js`](backend/server.js). Because it uses `IF NOT EXISTS`, restarting never wipes data. There are no separate migration files: schema changes are made in this startup script.

### 7.5 Storage configuration

- **Local:** `docker-compose.yml` mounts the named volume `pgdata` at `/var/lib/postgresql/data`. Docker keeps the volume separately from the container.
- **Cloud:** `docker-stack.yml` bind-mounts `/mnt/pgdata/postgres` on the Droplet where the DigitalOcean Volume is attached, and pins Postgres there with `node.labels.db == true` (see §8).

| Command | Effect on data |
|---|---|
| `docker compose restart` / `stop` + `start` | Kept |
| `docker compose down` then `up -d` | Kept (containers are recreated, volume reattached) |
| `docker compose down -v` | **Deleted** (removes the volume) |

Reset to an empty database without removing the volume:
```bash
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "TRUNCATE users, courses, assignments, sub_assignments, notifications_sent RESTART IDENTITY CASCADE;"'
```

### 7.6 Local testing and verification

There is no automated test suite. Instead, the commands below verify every key workflow manually against a fresh database (`docker compose down -v` first). We last ran them on Dec 5, 2026, and they passed. Run them in Git Bash or any POSIX shell; every response prints its HTTP status in brackets.

```bash
API=http://localhost:3000/api
# 1. Register and log in → 201, then 200 with a token
curl -s -w " [%{http_code}]\n" -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"secret123"}' $API/auth/register
TOKEN=$(curl -s -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"secret123"}' $API/auth/login \
  | sed -E 's/.*"token":"([^"]+)".*/\1/')

# 2. Authentication is enforced → 401
curl -s -w " [%{http_code}]\n" $API/courses

# 3. Create a course and an assignment → 201
curl -s -w " [%{http_code}]\n" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"ECE1779","code":"ECE1779"}' $API/courses
curl -s -w " [%{http_code}]\n" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Final report","due_date":"2027-01-15T23:59:00Z","course_id":1}' $API/assignments

# 4. Sub-tasks drive progress: add 3, tick 2 → assignment progress 67, status in_progress
for t in Outline Draft Edit; do
  curl -s -o /dev/null -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
    -d "{\"title\":\"$t\"}" $API/assignments/1/subs
done
for id in 1 2; do
  curl -s -o /dev/null -X PUT -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
    -d '{"is_done":true}' $API/assignments/1/subs/$id
done
curl -s -H "Authorization: Bearer $TOKEN" $API/assignments/1
```

**Verify persistence:**
```bash
docker compose down        # removes every container
docker compose up -d       # new containers, same volume
curl -s -H "Authorization: Bearer $TOKEN" $API/assignments/1    # still there
```

**Verify that one user can't see another user's data.** Expected: **404** for both requests.
```bash
curl -s -o /dev/null -H "Content-Type: application/json" \
  -d '{"email":"second@example.com","password":"secret123"}' $API/auth/register
T2=$(curl -s -H "Content-Type: application/json" \
  -d '{"email":"second@example.com","password":"secret123"}' $API/auth/login \
  | sed -E 's/.*"token":"([^"]+)".*/\1/')
curl -s -w " [%{http_code}]\n" -H "Authorization: Bearer $T2" $API/assignments/1
curl -s -w " [%{http_code}]\n" -H "Authorization: Bearer $T2" $API/assignments/1/subs
```

**Verify the notifier.** Create an assignment due within `NOTIFY_WINDOW_HOURS` (48 h by default), then restart the notifier and watch its logs:
```bash
DUE=$(date -u -d '+3 hours' +%Y-%m-%dT%H:%M:00Z)   # GNU date; on macOS: date -u -v+3H +%Y-%m-%dT%H:%M:00Z
curl -s -w " [%{http_code}]\n" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "{\"title\":\"Reminder test\",\"due_date\":\"$DUE\",\"course_id\":1}" $API/assignments
docker compose restart notifier
docker compose logs -f notifier    # the first check runs ~15 s after start
```
Expected output:
```
[email:log] to=test@example.com subject="Due soon: Reminder test"
Reminder: "Reminder test" (ECE1779) is due ...
[notifier] reminder sent for assignment 2
```
Later checks don't send the same reminder again, because each one is recorded in `notifications_sent`:
```bash
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT * FROM notifications_sent;"'
```

### 7.7 API reference

All endpoints are under `/api`. Everything except `/auth/*` and `/health` needs `Authorization: Bearer <token>`.

| Method and path | Description |
|---|---|
| `POST /auth/register`, `POST /auth/login` | → `{ token, user }` |
| `GET /health` | Health check (returns the container hostname) |
| `GET, POST /courses` · `PUT, DELETE /courses/:id` | Courses |
| `GET /assignments?course_id&status&from&to` | List with filters |
| `GET /assignments/upcoming?days=14` · `GET /assignments/overdue` | Deadline views |
| `POST /assignments` · `GET, PUT, DELETE /assignments/:id` | Assignments (`GET /:id` includes its sub-tasks) |
| `GET, POST /assignments/:id/subs` · `PUT, DELETE /assignments/:id/subs/:subId` | Sub-tasks (each change recalculates progress) |

### 7.8 Repository structure

All paths are relative to the `ChunkIt/` app folder.

| Path | Contents |
|---|---|
| `README.md` | This report |
| `ai-session.md` | AI interaction record |
| `docs/` | Architecture diagram and screenshots |
| `backend/server.js` | Express API, DB schema and startup |
| `backend/notifier.js` | Reminder worker |
| `backend/Dockerfile` | Backend/notifier image |
| `frontend/src/App.jsx`, `frontend/index.html` | React UI |
| `frontend/Dockerfile`, `frontend/nginx.conf` | Multi-stage build → nginx, `/api` proxy |
| `docker-compose.yml` | Local multi-container setup |
| `docker-stack.yml` | Swarm deployment |
| `.env.example` | Environment template |

---

## 8. Deployment Information

**Live URL:** TODO `http://<droplet-ip>` or a domain

---

## 9. AI Assistance & Verification (Summary)

We used an AI coding assistant (Claude Code). Concrete examples are in [`ai-session.md`](ai-session.md).

- **Where AI meaningfully contributed:**
  - **Exploring project ideas** for the proposal.
  - **Implementing the backend API one step at a time** from the skeleton: auth, courses, assignments, deadline views, sub-tasks and progress. Each step was explained and then tested by us before we moved on.
  - **Explaining our Docker, Compose and Swarm configuration.**
  - **Reviewing code**, including the notifier.
  - **Preparing the presentation**, and **drafting and checking this README**.
- **How we verified correctness:**
  - **Every API step was tested with curl in Git Bash before committing.** This covered success cases, validation errors (400/409), missing or invalid tokens (401) and cross-user access (404).
  - **Before submitting, we re-ran the full §7.6 verification on a freshly wiped database.**
  - **Persistence:** `docker compose down`, confirming no containers were running, then `up`, and the data was still there.
  - **Notifier:** its logs, plus checking the `notifications_sent` table for duplicates.
  - **Configuration facts:** we checked these against the running system (`docker compose ps`) after pulling the latest `main`, rather than trusting the AI's reading of the files.

---

## 10. Individual Contributions

Responsibilities changed somewhat from the proposal. Abdul Nasir set up the backend API template, and Mahmoud then implemented it. Abdul Nasir also implemented the email notifier, while Mahmoud concentrated on the API logic and security. Both worked on the presentation and the final report.

### Mahmoud Anklis (GitHub: `manklis`)

**Backend REST API ([`backend/server.js`](backend/server.js)).** Filled in Abdul Nasir's API template, implementing every route in three commits:
- **Authentication** (`ad20e07`):
  - signs JWTs;
  - the `auth` middleware rejects missing, invalid or expired tokens with 401;
  - register hashes passwords with bcrypt, validates input and returns 409 for a duplicate email;
  - login gives the same error for an unknown email and a wrong password.
- **Courses, assignments and deadline views** (`a36579c`):
  - course and assignment CRUD, with every query scoped to the logged-in user;
  - assignment filters (course, status, date range);
  - the `/upcoming` and `/overdue` endpoints;
  - partial updates with `COALESCE`;
  - a `courseOk` check so assignments can't be attached to another user's course;
  - mapping PostgreSQL error codes to 400/409 responses.
- **Sub-tasks and automatic progress** (`16b7430`):
  - the sub-task routes;
  - an ownership guard, since sub-tasks are owned through their parent assignment;
  - `recalc()`, which recomputes an assignment's progress and status whenever its sub-tasks change.
- **Security:** the authentication and authorization implementation described in §5.3.

**Testing.** Wrote and ran curl test cases for each step, including error and cross-user cases, before committing. Re-ran the full verification on a fresh database before submission (§7.6).

**Presentation (with Abdul Nasir).** Built the slide deck and the Q&A preparation with the help of AI. Presented the problem and how ChunkIt solves it, data persistence, and the security advanced feature.

**Final report (with Abdul Nasir).** Worked on this README's Development Guide, features, technical stack, architecture diagram, AI summary and backend lessons learned, and [`ai-session.md`](ai-session.md).

### Abdul Nasir Noori (GitHub: `abdulnasir-noori`)

**Project setup** (`5c08724`, `264afa0`):
- created the repository and the initial project scaffold: backend and frontend Dockerfiles, `docker-compose.yml`, `docker-stack.yml`, nginx config, the React frontend, and the **backend API template**: route stubs, the database schema, database startup and the health endpoint;
- added `.gitignore`, `.env.example` and the frontend `.dockerignore`.


**Email notifier** (`83417c9`): implemented [`backend/notifier.js`](backend/notifier.js):
- sends email through Resend, with a log-only fallback;
- the deadline check holds a PostgreSQL advisory lock;
- reserves each reminder in `notifications_sent` before sending, and removes the reservation if sending fails so the reminder is retried.

In the same commit he changed the local backend port mapping to `8000:4000`.

**Cloud deployment** (`74992e5`):
- documented the Swarm deployment steps.

TODO (Abdul Nasir): describe the DigitalOcean work, which isn't visible in git:
- Droplets, joining the Swarm;
- attaching the Volume and labelling the database node;
- pushing images to Docker Hub;
- setting up Monitoring and alert policies.

**Documentation** (`aeec31f`): revised the earlier README.

**Presentation (with Mahmoud).** Prepared and presented the live demo. Also presented the architecture, the email notifier advanced feature, and the remaining work and completion plan.

**Final report (with Mahmoud).** Worked on the user guide and filmed the live video demo.

---

## 11. Lessons Learned and Concluding Remarks

### 11.1 Backend and data

- **Data persistence depends on where the state lives.**
  - Containers are disposable: everything written inside one is lost when it is removed.
  - ChunkIt survives restarts and redeployments because *all* state is in PostgreSQL, and PostgreSQL's data directory is on a volume that Docker keeps outside the container.
  - The backend keeps nothing in memory between requests, and logins are signed tokens rather than server sessions, so it can be recreated or replicated freely.
  - The tables are created with `CREATE TABLE IF NOT EXISTS`, so starting a new backend against an existing volume never wipes data.
  - We confirmed this by removing every container (`docker compose down`) and bringing the stack back up: the data was still there.
  - We also learned which commands are dangerous: `docker compose down -v` deletes the volume, and with it all the data.
- **Building one step at a time and testing each step paid off.**
  - We implemented the API from a skeleton in five steps: auth, courses, assignments, deadline views, then sub-tasks and progress.
  - Each step was tested with curl, including error and cross-user cases, before it was committed.
  - The same tests later became the verification guide in §7.6.

**Limitations and future work:**
- **Single database replica:** PostgreSQL runs as one replica tied to one volume, so it is a single point of failure, and there are no automated backups yet.
- **No automated test suite:** the curl checks in §7.6 are manual.
- **Traffic is plain HTTP**, so a token could be intercepted on an untrusted network.
- **Tokens can't be revoked early:** a token stays valid until it expires (7 days).

Next steps would be automated database backups, an automated API test suite, HTTPS, and shorter-lived tokens.

### 11.2 Cloud deployment and notifier

> TODO: lessons from the Swarm deployment, the DigitalOcean Volume, monitoring and the notifier.

### 11.3 Concluding remarks

ChunkIt meets its original goal: one place where a student can break assignments into chunks, see real progress and get reminded before deadlines. It runs as a containerized, stateful system that survives redeployment and runs replicated on Docker Swarm. We deliberately reduced the scope: we dropped the planned CI/CD pipeline so we could make our two advanced features, email reminders and security, work reliably rather than add a third feature that was only half finished. The biggest takeaway was that most of the work in a cloud-native application is about where the state lives and who is allowed to touch it.

> TODO: optional sentence from the deployment side.
