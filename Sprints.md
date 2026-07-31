Each week follows the same structure:
- **Plan** — written at the start of the week
- **Review** — written at the end, what actually shipped
- **Retrospective** — honest reflection, what to change

Issues are tagged with `week-N` labels and tracked on the GitHub Projects board.

---

## Week 1 — Architecture + project setup
**Goal:** Repo fully scaffolded, conventions in place, wiki complete, Next.js project initialised, Prisma schema written. No user-facing features yet — this week is foundation only.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| [#1](https://github.com/iftyzubaer/lokk/issues/1) | [Chore] Initial repo scaffold and conventions setup | — |
| [#2](https://github.com/iftyzubaer/lokk/issues/2) | [Chore] Initialise Next.js 15 project with TypeScript and Tailwind | — |
| [#3](https://github.com/iftyzubaer/lokk/issues/3) | [Chore] Configure Prisma with Supabase PostgreSQL | — |
| [#4](https://github.com/iftyzubaer/lokk/issues/4) | [Chore] Write Prisma schema for all tables | — |

### Review

- [#1](https://github.com/iftyzubaer/lokk/issues/1) Done - repo scaffolded, conventions set up, wiki created, labels and board configured, `dev` branch created
- [#2](https://github.com/iftyzubaer/lokk/issues/2) Done - Next.js 15 initialised with TypeScript, Tailwind, shadcn/ui (Vega preset)
- [#3](https://github.com/iftyzubaer/lokk/issues/3) Done - Prisma configured with Supabase PostgreSQL (had to work around Prisma 7's new config-based datasource setup)
- [#4](https://github.com/iftyzubaer/lokk/issues/4) Done - full schema defined and pushed to Supabase, all 6 tables verified in Prisma Studio

All four week 1 issues shipped. `dev` merged into `main`, tagged `v0.1.0`.

### Retrospective

**What went well:**
Repo structure and conventions came together cleanly — having the wiki, templates, and labels planned out before touching code made the actual setup fast. Next.js + shadcn install was smooth. Schema design from the original ERD translated directly into Prisma models with no rework needed.

**What didn't:**
Prisma 7 changed how datasource connection URLs are configured — `url`/`directUrl` in `schema.prisma` are now deprecated in favour of `prisma.config.ts`. This wasn't expected and cost real time debugging authentication and config errors that weren't actually about credentials. Also hit a hanging connection issue on Supabase's pooled connection (port 6543) during `prisma db push` — switched to the direct connection (port 5432) for migrations, which resolved it immediately.

**What to change next week:**
When picking up a new library/tool mid-project, check its current major version docs first rather than assuming older patterns still apply — would have saved time on the Prisma config issue. Otherwise, the planning-first approach worked well and should continue for week 2.

---

## Week 2 — Auth + user creation
**Goal:** A real user can sign in with GitHub or Google, have a profile created in the database, and land on a protected dashboard route.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| [#8](https://github.com/iftyzubaer/lokk/issues/8) | [Feature] User can sign in via GitHub OAuth | REQ-001 |
| [#9](https://github.com/iftyzubaer/lokk/issues/9) | [Feature] User can sign in via Google OAuth | REQ-001 |
| [#10](https://github.com/iftyzubaer/lokk/issues/10) | [Feature] User profile created on first login | REQ-002 |
| [#11](https://github.com/iftyzubaer/lokk/issues/11) | [Feature] Unauthenticated users redirected to login | REQ-001 |
| [#12](https://github.com/iftyzubaer/lokk/issues/12) | [Feature] Basic dashboard shell (protected route) | REQ-010 |

### Review

- [#8](https://github.com/iftyzubaer/lokk/issues/8) Done - GitHub OAuth sign-in working
- [#9](https://github.com/iftyzubaer/lokk/issues/9) Done - Google OAuth sign-in working
- [#10](https://github.com/iftyzubaer/lokk/issues/10) Done - User profile created in database on first login via Prisma adapter, accounts linked across providers by email
- [#11](https://github.com/iftyzubaer/lokk/issues/11) Done - Dashboard routes protected via middleware, unauthenticated users redirected to /login
- [#12](https://github.com/iftyzubaer/lokk/issues/12) Done - Real dashboard shell showing user info and sign-out

All five week 2 issues shipped. `dev` merged into `main`, tagged `v0.2.0`.

### Retrospective

**What went well:**
Both OAuth providers working end to end, including account linking across providers by email. The auth architecture is solid — Prisma adapter creates real database records, sessions work correctly, routes are properly protected. Good vertical slicing meant each issue was independently testable.

**What didn't:**
This was the hardest week so far, technically. Several real obstacles hit one after another: NextAuth v5 requires `AUTH_SECRET` (not `NEXTAUTH_SECRET` from v4 docs), Google OAuth has two separate fields (JavaScript origins vs redirect URIs) that's easy to misconfigure, Prisma's adapter required a schema naming collision fix (`Session` → `StudySession`), and most significantly — Prisma can't run in Next.js Edge middleware at all, requiring a split auth config (`auth.config.ts` for Edge, `auth.ts` for full app) and a switch from database to JWT session strategy to make middleware-based route protection work.

Also had a process slip: merged the [#12](https://github.com/iftyzubaer/lokk/issues/12) PR into `main` instead of `dev` by mistake — caught it, fixed it cleanly by fast-forwarding `dev` to match `main`, no data lost. And ran into a strange editor-not-saving issue mid-session that cost real debugging time before realizing the file on disk wasn't updating.

**What to change next week:**
Before merging any PR, explicitly check the base branch dropdown — don't rely on memory or GitHub's default. When debugging something that "isn't working" despite seemingly correct code, verify the file on disk directly with `cat` before assuming the logic is wrong. Continue checking current major-version docs for any library before assuming older patterns apply (this saved time once we started doing it consistently from week 1's Prisma issue onward).

---

## Week 3 — Rooms (create + join)
**Goal:** A user can create a study room and another user can join it. No real-time yet — just the data layer and basic UI working end to end.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| [#18](https://github.com/iftyzubaer/lokk/issues/18) | [Feature] API route: create study room | REQ-003 |
| [#19](https://github.com/iftyzubaer/lokk/issues/19) | [Feature] UI: create room form and submission | REQ-003 |
| [#20](https://github.com/iftyzubaer/lokk/issues/20) | [Feature] Redirect to room page on successful creation | REQ-003 |
| [#21](https://github.com/iftyzubaer/lokk/issues/21) | [Feature] API route: join a public room | REQ-004 |
| [#22](https://github.com/iftyzubaer/lokk/issues/22) | [Feature] UI: public room listing page | REQ-004 |
| [#23](https://github.com/iftyzubaer/lokk/issues/23) | [Feature] UI: room page shell with participant list | REQ-004 |
| [#30](https://github.com/iftyzubaer/lokk/issues/30) | [Chore] Enable Row Level Security on all Supabase tables | — |

### Review

- [#18](https://github.com/iftyzubaer/lokk/issues/18) Done - API route: create study room
- [#19](https://github.com/iftyzubaer/lokk/issues/19) Done - UI: create room form and submission
- [#20](https://github.com/iftyzubaer/lokk/issues/20) Done - Redirect to room page on successful creation
- [#21](https://github.com/iftyzubaer/lokk/issues/21) Done - API route: join a public room
- [#22](https://github.com/iftyzubaer/lokk/issues/22) Done - UI: public room listing page
- [#23](https://github.com/iftyzubaer/lokk/issues/23) Done - UI: room page shell with participant list
- [#30](https://github.com/iftyzubaer/lokk/issues/30) Done - Enable Row Level Security on all Supabase tables (unplanned — Supabase security alert)

All planned week 3 issues shipped plus one unplanned security fix. `dev` merged into `main`, tagged `v0.3.0`.

### Retrospective

**What went well:**
Vertical slicing paid off clearly this week — each issue delivered something independently testable, so the full create → join → view flow came together cleanly by the end. The API routes were straightforward to build and test with curl before any UI existed. Room participant list with avatars worked first try once remotePatterns was configured.

**What didn't:**
Hit a git workflow slip again — forgot to fetch the branch from GitHub before trying to check it out locally, which caused the [#20](https://github.com/iftyzubaer/lokk/issues/20) commit to accidentally land on dev instead of the feature branch. Recovered cleanly with git reflog + cherry-pick but cost real time. Also received an unexpected Supabase security alert mid-week (RLS not enabled) which added an unplanned issue to the sprint.

**What to change next week:**
Always run `git fetch origin` before checking out any branch created from a GitHub issue — this is now a hard rule before every new issue. Check Supabase Advisors periodically rather than waiting for an email alert.

---

## Week 4 — Real-time presence + text chat (WebSockets)
**Goal:** Users in a room see each other's presence update live. Users can send and receive text messages in the room in real time. Both features run over the same Pusher setup.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| [#32](https://github.com/iftyzubaer/lokk/issues/32) | [Chore] Set up Pusher account and configure env vars | — |
| [#33](https://github.com/iftyzubaer/lokk/issues/33) | [Feature] Server triggers Pusher event on room join | REQ-005 |
| [#34](https://github.com/iftyzubaer/lokk/issues/34) | [Feature] Server triggers Pusher event on room leave | REQ-005 |
| [#35](https://github.com/iftyzubaer/lokk/issues/35) | [Feature] Client subscribes to room Pusher channel | REQ-005 |
| [#36](https://github.com/iftyzubaer/lokk/issues/36) | [Feature] Participant list updates in real time on join/leave | REQ-005 |
| [#37](https://github.com/iftyzubaer/lokk/issues/37) | [Feature] API route: send a message in a room | REQ-013 |
| [#38](https://github.com/iftyzubaer/lokk/issues/38) | [Feature] UI: chat panel in room with real-time messages | REQ-013 |

### Review

- [#32](https://github.com/iftyzubaer/lokk/issues/32) Done — Pusher account set up, env vars configured, packages installed
- [#33](https://github.com/iftyzubaer/lokk/issues/33) Done — Server triggers user-joined event on room join
- [#34](https://github.com/iftyzubaer/lokk/issues/34) Done — Server triggers user-left event on room leave, leave button added
- [#35](https://github.com/iftyzubaer/lokk/issues/35) Done — Client subscribes to room Pusher channel, participant list updates in real time
- [#36](https://github.com/iftyzubaer/lokk/issues/36) Done — Full end-to-end real-time presence validated across two browser windows
- [#37](https://github.com/iftyzubaer/lokk/issues/37) Done — API route to send and fetch room messages
- [#39](https://github.com/iftyzubaer/lokk/issues/39) Done — Real-time chat panel with message history and bubble UI

All seven week 4 issues shipped. `dev` merged into `main`, tagged `v0.4.0`.

### Retrospective

**What went well:**
The Pusher integration came together cleanly once the server/client split was in place. The moment the participant list updated in real time across two browser windows without a refresh was genuinely satisfying — that's the feature that makes Lokk feel like a real product. Chat worked first try after presence was working since it followed the exact same pattern. Vertical slicing again proved its value — having the server events working and confirmed in the Pusher debug console before touching any client code made debugging much easier.

**What didn't:**
Two technical issues cost real time. First, `pusher-js` can't be instantiated on the server side — importing it from a shared `lib/pusher.ts` file caused API routes to crash with a constructor error. Fixed by splitting into separate server and client modules. Second, `pusher-js` has an ES module default export issue that requires `require()` instead of `import` to resolve — not obvious from the docs. Found a stale duplicate participant bug from week 3 testing that caused the same user to appear twice in the participant list — fixed with client-side deduplication as a safety net. Also Supabase paused mid-session, which interrupted testing.

**What to change next week:**
When adding any new library, check immediately whether it's browser-only or Node-only before putting it in a shared module. Supabase free tier pausing is becoming a regular interruption — worth keeping the project active by hitting the dashboard periodically during dev sessions.

---

## Week 5 — Pomodoro timer + session recording
**Goal:** A user can run a Pomodoro timer in a room. When they leave, a session record is written to the database.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| [#46](https://github.com/iftyzubaer/lokk/issues/46) | [Feature] Pomodoro timer UI (25 min work / 5 min break) | REQ-006 |
| [#47](https://github.com/iftyzubaer/lokk/issues/47) | [Feature] Timer state synced via Pusher to all room members | REQ-006 |
| [#48](https://github.com/iftyzubaer/lokk/issues/48) | [Feature] API route: record completed Pomodoro | REQ-006 |
| [#49](https://github.com/iftyzubaer/lokk/issues/49) | [Feature] API route: end session on room leave | REQ-007 |
| [#50](https://github.com/iftyzubaer/lokk/issues/50) | [Feature] Session record written with duration on leave | REQ-007 |

### Review

- [#46](https://github.com/iftyzubaer/lokk/issues/46) Done — Pomodoro timer UI with work/break phases, start/pause/reset
- [#47](https://github.com/iftyzubaer/lokk/issues/47) Closed (won't implement) — shared timer sync abandoned in favour of individual timers per user
- [#48](https://github.com/iftyzubaer/lokk/issues/48) Done — Session recording and time-based XP calculation on room leave
- [#49](https://github.com/iftyzubaer/lokk/issues/49) Done — Session summary banner shown after leaving room
- [#50](https://github.com/iftyzubaer/lokk/issues/50) Closed (covered by [#49](https://github.com/iftyzubaer/lokk/issues/49)) — session summary implemented as part of [#49](https://github.com/iftyzubaer/lokk/issues/49)

All planned week 5 issues resolved. `dev` merged into `main`, tagged `v0.5.0`.

### Retrospective

**What went well:**
The Prisma transaction for session end was clean — three writes in one atomic operation, no risk of partial data. The session summary banner was a small touch that makes leaving a room feel rewarding. Timer component worked well as an individual tool — no real-time sync needed.

**What didn't:**
Spent time building the Pusher timer sync ([#47](https://github.com/iftyzubaer/lokk/issues/47)) before realising the UX approach was wrong — shared timers create too many edge cases (mid-session joins, single controller). Should have thought through the UX more carefully before starting the implementation. Branch checkout failures continue to be a recurring issue — the silent failure pattern keeps causing accidental commits to dev.

**What to change next week:**
Always verify branch checkout succeeded before writing any code — check `git branch` immediately after switching. Think through UX implications of a feature before building it, not after. Week 6 is streaks and dashboard — relatively straightforward after the complexity of weeks 4 and 5.

---

## Week 6 — XP + streaks
**Goal:** XP is calculated and awarded at session end. Streaks increment on consecutive daily sessions. Dashboard reflects both.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| #29 | [Feature] XP calculation logic on session end | REQ-008 |
| #30 | [Feature] USER.xp incremented after each session | REQ-008 |
| #31 | [Feature] Streak calculation on session end | REQ-009 |
| #32 | [Feature] Streak resets if no session previous day | REQ-009 |
| #33 | [Feature] Dashboard shows XP and streak | REQ-010 |

### Review
> Fill in at end of week

### Retrospective

**What went well:**

**What didn't:**

**What to change next week:**

---

## Week 7 — Dashboard + session history + leaderboard
**Goal:** Dashboard fully functional. Session history page live. Leaderboard showing all users ranked by XP.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| #34 | [Feature] Dashboard: total hours studied | REQ-010 |
| #35 | [Feature] Dashboard: recent sessions list | REQ-010 |
| #36 | [Feature] Session history page | REQ-012 |
| #37 | [Feature] Leaderboard page — all users ranked by XP | REQ-011 |

### Review
> Fill in at end of week

### Retrospective

**What went well:**

**What didn't:**

**What to change next week:**

---

## Week 8 — Polish + bug fixes
**Goal:** Everything works end to end. UI is clean and consistent. No major bugs remaining.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| #38 | [Chore] Responsive design audit — mobile layout | — |
| #39 | [Chore] Error handling on all API routes | — |
| #40 | [Chore] Loading states on all async operations | — |
| #41 | [Bug] To be created as bugs are found in weeks 1–7 | — |
| #42 | [Chore] Migrate middleware.ts to proxy.ts convention | — |

### Review
> Fill in at end of week

### Retrospective

**What went well:**

**What didn't:**

**What to change next week:**

---

## Week 9 — Beta launch
**Goal:** App deployed to production. Public beta opens. Real users can sign in and use Lokk.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| #43 | [Chore] Configure production env vars on Vercel | — |
| #44 | [Chore] Verify OAuth redirect URIs for production domain | — |
| #45 | [Chore] Final README and docs pass | — |
| #46 | [Chore] Open public beta — share link in content post | — |

### Review
> Fill in at end of week

### Retrospective

**What went well:**

**What didn't:**

**What to change next week:**

---

## Week 10 — Buffer + retrospective
**Goal:** Fix beta feedback. Write portfolio case study and public retrospective.

### Plan

| Issue | Title | Requirement |
|-------|-------|-------------|
| #47 | [Bug] Beta feedback — round 1 fixes | — |
| #48 | [Docs] Write portfolio case study | — |
| #49 | [Docs] Public retrospective: what I built, what I learned | — |

### Review
> Fill in at end of week

### Retrospective

**What went well:**

**What didn't:**

**Final reflections:**