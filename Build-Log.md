A running log of what shipped each week. Kept honest — includes what didn't ship and why.

---

## Week 1

**Shipped:**
- Full repo scaffold: README, `.env.example`, `.gitignore`, issue templates, PR template, ADR-001
- Complete wiki: Home, Requirements, Conventions, Architecture, Sprints, Build Log, `_Sidebar`, `_Footer`
- Issue labels and GitHub Projects Kanban board set up
- `dev` branch created from `main`
- Next.js 15 project initialised with TypeScript, Tailwind CSS, shadcn/ui (Vega preset)
- Prisma ORM configured and connected to Supabase PostgreSQL
- Full database schema written and pushed — 6 tables (User, Room, RoomParticipant, Session, Pomodoro, Message), all relations defined and verified in Prisma Studio
- `dev` merged into `main`, tagged `v0.1.0`

**Carried over:**
- None — all planned week 1 issues completed

**Notes:**
Prisma 7's new `prisma.config.ts`-based setup (replacing `schema.prisma` datasource URLs) wasn't anticipated and required some debugging. Documented in the week 1 retrospective and in PR #3's notes for future reference. No functional impact on the final result — schema, connection, and data layer all working as expected by end of week.

---

## Week 2

**Shipped:**
- GitHub OAuth sign-in via NextAuth.js v5
- Google OAuth sign-in via NextAuth.js v5, with cross-provider account linking by email
- Prisma adapter wired in — real USER records created on first login, reused on subsequent logins
- Schema updated: added Account, Session, VerificationToken (NextAuth requirements); renamed original Session model to StudySession to avoid collision
- Dashboard routes protected via middleware — unauthenticated users redirected to /login
- Real dashboard shell: shows signed-in user's name, email, working sign-out button
- Homepage simplified to a clean landing page linking to /login or /dashboard based on auth state
- `dev` merged into `main`, tagged `v0.2.0`

**Carried over:**
- None — all planned week 2 issues completed

**Notes:**
This week required solving a real architectural conflict: NextAuth's Prisma adapter can't run in Edge middleware (Prisma needs Node APIs). Fixed by splitting auth config into an Edge-safe version (auth.config.ts, used by middleware) and a full version with the Prisma adapter (auth.ts, used everywhere else) — this is the officially recommended pattern for this exact issue, not a workaround. Also switched session strategy from database to JWT for middleware compatibility, since database sessions need a DB lookup that Edge can't perform.

Next.js 16 deprecated the `middleware.ts` convention in favor of `proxy.ts`. Still functional, not yet migrated — tracked for week 8 polish.

Process note: a PR was accidentally merged into `main` instead of `dev`. Resolved cleanly by fast-forwarding `dev` to match `main` — no commits lost, no conflicts.

---

## Week 3

**Shipped:**
- POST /api/rooms — create room API route with auth and validation
- Create room form on dashboard with client-side validation and loading state
- Dynamic room page at /rooms/[id] showing room name, subject, host info
- POST /api/rooms/[id]/join — join room API route with duplicate prevention
- Public room listing page at /rooms with join button per room
- Participant list on room page showing current users with avatars
- Next.js remotePatterns configured for GitHub and Google image domains
- Row Level Security enabled on all 9 Supabase tables (security fix)
- ADR 002 documenting RLS decision
- Architecture wiki updated with Security section
- `dev` merged into `main`, tagged `v0.3.0`

**Carried over:**
- None — all planned week 3 issues completed

**Notes:**
Supabase sent a critical security alert mid-week — all tables were publicly accessible via the PostgREST API since RLS was not enabled. Fixed immediately, added as an unplanned issue (#30) to keep the traceability chain intact. Prisma unaffected since it uses the service role connection which bypasses RLS.

Git workflow slip: accidentally committed #20's work directly to dev instead of its feature branch — recovered via git reflog and cherry-pick. No data lost.

---

## Week 4

**Shipped:**
- Pusher Channels set up — server SDK (pusher) and client SDK (pusher-js) installed and configured
- lib/pusher-server.ts and lib/pusher-client.ts — split into separate modules to prevent browser-only code running server-side
- POST /api/rooms/[id]/join updated to trigger user-joined Pusher event after database write
- POST /api/rooms/[id]/leave — new route setting leftAt and triggering user-left Pusher event
- Leave room button component
- RoomClient component — Pusher channel subscription, real-time participant list updates
- POST /api/rooms/[id]/messages — send message, write to database, trigger message-sent Pusher event
- GET /api/rooms/[id]/messages — fetch last 50 messages for a room
- RoomChat component — real-time chat panel, bubble UI, message history loaded on page entry, auto-scroll
- Client-side participant deduplication fix
- `dev` merged into `main`, tagged `v0.4.0`

**Carried over:**
- None — all planned week 4 issues completed

**Notes:**
pusher-js is browser-only and can't be imported in server-side API routes — split into separate modules. Also requires require() instead of import due to an ES module default export issue. Stale duplicate participant records from week 3 testing caused a UI bug (same user appearing twice) — fixed with client-side dedup. Supabase project paused mid-session again — resumed manually.

---

## Week 5

**Shipped:**
- Pomodoro timer component — 25 min work / 5 min break, individual per user, progress bar, phase indicator
- Session recording on room leave — StudySession record with duration, startedAt, endedAt
- Time-based XP calculation — 1 XP per minute, USER.xp incremented via Prisma transaction
- Session summary banner on /rooms — duration and XP shown after leaving
- ADR 003 — documents individual timer approach and time-based XP decision
- `dev` merged into `main`, tagged `v0.5.0`

**Carried over:**
- None

**Notes:**
#47 (Pusher timer sync) built partially then abandoned — shared timer UX has too many edge cases. Individual timers per user are the correct approach. Time-based XP simplifies the model significantly vs Pomodoro-completion tracking. Branch checkout silent failure caused two accidental commits to dev — recovered via git branch -b and git reset --hard each time.

---

## Week 6
> To be filled at end of week

---

## Week 7
> To be filled at end of week

---

## Week 8
> To be filled at end of week

---

## Week 9 — Beta launch
> To be filled at end of week

---

## Week 10
> To be filled at end of week