# AI Interaction Record

We used an AI coding assistant (Claude) during development. This file documents two representative interactions that meaningfully influenced the project, and how we evaluated, verified or corrected the output. It supports the "AI Assistance & Verification" section of [README.md](README.md).

Prompts are copied exactly. Long AI responses are trimmed or summarized, as the course guidelines allow.

---

## Session 1: Implementing sub-tasks and automatic progress, step by step

**Context.** We started the backend from a skeleton (`server.js` with `TO-DO` routes returning 501). Mahmoud chose to implement it **one step at a time with the AI**. This session is Step 5 of 5: sub-tasks and the progress calculation, the core "chunking" feature of ChunkIt.

### Prompt

```
can you make a new file called server2.js that contains the original skeleton code. Once that
is done let me know and then I want to go through each of the tasks/TODOs step by step so I
understand what is going on and testing it step by step
```
…and, after Steps 1–4 (auth, courses, assignments, deadline views) had each passed their tests:
```
all step 4 tests passed, let's do step 5
```

### AI Response (summarized)

The assistant implemented `recalc()`, an ownership helper `ownsAssignment()`, an ownership guard, and the four sub-task routes. It explained each design decision:

- **One query for both counts:** `COUNT(*) FILTER (WHERE is_done)` counts the ticked sub-tasks in the same query as the total.
- **`::int` is required:** Postgres `COUNT` returns a `bigint`, which the `pg` driver gives back as a *string*. Without the cast, `total === 0` compares `"0" === 0`, which is false, so the "no sub-tasks" early return would never run.
- **`sub_assignments` has no `user_id` column:** without an explicit check, user 2 could `PUT /api/assignments/1/subs/1` and tick off user 1's tasks.
  - One `app.use('/api/assignments/:id/subs', …)` guard protects all four methods.
  - Each query also adds `AND assignment_id = $n`.
- **`wrap` had to change:** the skeleton's async wrapper didn't pass `next`, so async middleware couldn't continue the request.
- **`is_done` must be a real boolean:** values like `"yes"` or `1` are ignored.

It then gave a 12-case curl test script, for example:
```bash
# 4. Tick them one at a time: 33 in_progress, 67 in_progress, then 100 done
sub PUT 1 /1 "$T1" '{"is_done":true}'; prog 1
...
# 9. User 2 is blocked by the guard on every method: [404] x4
# 10. Sub-task 1 belongs to assignment 1, so addressing it through assignment 2 gives [404]
#     (you own both, but the query also checks assignment_id)
```

### What Our Team Did With It

- **Useful:** the explanations were the main value.
- **Limitation we accepted:** once an assignment has sub-tasks, its progress is always recalculated, so a manual progress value is overwritten on the next change. We kept this behaviour because, once an assignment is broken into sub-tasks, its progress should reflect them. Assignments without sub-tasks keep their manual progress.
- **How we verified it:**
  - We ran all 12 test cases ourselves in Git Bash before committing (commit `16b7430`).
  - We checked the progress bar in the UI.
---

## Session 2: Reviewing our live-demo plan, where the AI wrongly "corrected" a port

**Context.** Before the in-class presentation, we asked the AI to review our live-demo plan against the course's presentation rubric.

### Prompt

```
I am planning to do these steps for the live demo. Are they good enough?

1) COMMAND: docker compose up -d --build
2) COMMAND: curl http://localhost:8000/api/health
3) GO TO: http://localhost:3000/
4) Register user
5) Login user
6) Create a course
7) Create an assignment
8) Add subtasks
9) Show progress updating
10) Show email reminder
 -> COMMAND: docker compose restart notifier
11) Show persistence data
 -> COMMAND: docker compose down
 -> COMMAND: docker compose up -d
```

### AI Response (trimmed)

> It's a good start, but **not yet enough**. It's heavy on app walkthrough, there's one wrong port, and two of the four core requirements are missing: **orchestration and monitoring**.
>
> **Step 1: don't build live.** `--build` reruns `npm install` and the Vite build, which can eat 30–90 seconds of your 6 minutes. […]
>
> **Step 2: wrong port.** The backend is on **4000**, not 8000. […]
>
> **Steps 4–8: too much tutorial.** The guidelines warn against "using the live demo as a long user tutorial." […]
>
> **Step 10: the email is the riskiest step.** After a restart, the notifier waits **15 s** before its first check […] It only emails assignments that are **not done**, **due within the window** and **not already reminded**.
>
> **Step 11: finish the persistence proof.** After `down`, run `docker compose ps` to show **nothing is running**. […] then **refresh the browser**.

### What Our Team Did With It

- **Useful:**
  - We stopped building live.
  - We created the user and course beforehand.
  - We used a fresh assignment due within the reminder window, and we restated the notifier and waited for the notifier's 15 s start delay.


- **Incorrect:** the "wrong port" correction. The AI checked the `docker-compose.yml` in Mahmoud's local copy of the repo, which still mapped `4000:4000`. Abdul had changed the mapping to `8000:4000` while implementing the notifier; it was pushed later that night in commit `83417c9`. **The plan was right and the AI was wrong.** It stated its correction confidently rather than flagging that the repo might be out of date.
- **How we verified and fixed it:**
  - On Dec 5 we pulled `main` and ran `docker compose ps`, which showed `0.0.0.0:8000->4000/tcp`.
  - `curl http://localhost:8000/api/health` returned `{"status":"ok"}`.
  - We corrected the README's Development Guide to port 8000.
  - Lesson: the AI only sees the files in front of it. Before trusting configuration facts, we should pull first and check the running system.

---