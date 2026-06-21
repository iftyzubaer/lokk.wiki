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
> To be filled at end of week

**Notes:**
Next.js 16 deprecated the `middleware.ts` convention in favor of `proxy.ts`. Still functional, not yet migrated — tracked for week 8 polish.

---

## Week 3
> To be filled at end of week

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