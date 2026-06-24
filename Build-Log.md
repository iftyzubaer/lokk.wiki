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
> To be filled at end of week

---

## Week 5
> To be filled at end of week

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