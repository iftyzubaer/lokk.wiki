## How to read this page

Each requirement has a unique ID (REQ-NNN). Every GitHub issue must reference the requirement ID it implements. The Issues column is updated as issues are created. This page is a living document — changes are logged at the bottom with a reason and date.

Requirements follow MoSCoW prioritisation:
- **Must have** — MVP is not shippable without these
- **Should have** — strong value, included if time allows
- **Could have** — nice to have, deferred if under time pressure
- **Won't have (v1)** — explicitly out of scope for this release

---

## Must have

| ID | Requirement | Issues |
|----|-------------|--------|
| REQ-001 | A user can sign up and log in using GitHub or Google OAuth | [#8](https://github.com/iftyzubaer/lokk/issues/8), [#9](https://github.com/iftyzubaer/lokk/issues/9), [#11](https://github.com/iftyzubaer/lokk/issues/11) |
| REQ-002 | On first login, a user profile is created with name, email, and avatar | [#10](https://github.com/iftyzubaer/lokk/issues/10) |
| REQ-003 | An authenticated user can create a named study room with an optional subject | [#18](https://github.com/iftyzubaer/lokk/issues/8), [#19](https://github.com/iftyzubaer/lokk/issues/19), [#20](https://github.com/iftyzubaer/lokk/issues/20) |
| REQ-004 | An authenticated user can join an existing public study room | [#21](https://github.com/iftyzubaer/lokk/issues/21), [#22](https://github.com/iftyzubaer/lokk/issues/22), [#23](https://github.com/iftyzubaer/lokk/issues/23) |
| REQ-005 | Users in a room can see who else is currently present, updated in real time | [#33](https://github.com/iftyzubaer/lokk/issues/33), [#34](https://github.com/iftyzubaer/lokk/issues/34), [#35](https://github.com/iftyzubaer/lokk/issues/35), [#36](https://github.com/iftyzubaer/lokk/issues/36) |
| REQ-006 | A user in a room can run an individual Pomodoro timer (25 min work / 5 min break) | [#46](https://github.com/iftyzubaer/lokk/issues/46), [#48](https://github.com/iftyzubaer/lokk/issues/48) |
| REQ-007 | When a user leaves a room, a session record is created with duration | [#49](https://github.com/iftyzubaer/lokk/issues/49), [#50](https://github.com/iftyzubaer/lokk/issues/50) |
| REQ-008 | A user earns XP based on time spent in a room (1 XP per minute) | [#49](https://github.com/iftyzubaer/lokk/issues/49) |
| REQ-009 | A user has a streak counter that increments on consecutive daily sessions |[#53](https://github.com/iftyzubaer/lokk/issues/53), [#54](https://github.com/iftyzubaer/lokk/issues/54) |
| REQ-010 | A user can view their dashboard showing XP, streak, total hours, and recent sessions | [#12](https://github.com/iftyzubaer/lokk/issues/12)|

## Should have

| ID | Requirement | Issues |
|----|-------------|--------|
| REQ-011 | A user can see a leaderboard of all users ranked by XP | |
| REQ-012 | A user can view their full session history with dates and durations | |
| REQ-013 | A user can send and receive text messages inside a study room in real time | [#37](https://github.com/iftyzubaer/lokk/issues/37), [#38](https://github.com/iftyzubaer/lokk/issues/38) |
| REQ-021 | A user can add personal to-do items while in a room | — |
| REQ-022 | A room has a selectable background wallpaper from a set of presets | — |

## Could have

| ID | Requirement | Issues |
|----|-------------|--------|
| REQ-014 | A user can send a room invite link to a friend | |
| REQ-015 | A room has an optional focus goal set by the host | |

## Won't have (v1)

| ID | Requirement | Notes |
|----|-------------|-------|
| REQ-016 | Mobile app (iOS / Android) | Post-v1 |
| REQ-017 | AI study suggestions | Post-v1 |
| REQ-018 | Calendar and session scheduling | Post-v1 |
| REQ-019 | Email / password authentication | OAuth only for v1 |
| REQ-020 | In-room voice chat | Requires WebRTC — post-v1 |
| REQ-023 | Universal or individual music player | Post-v1 |
| REQ-024 | Shared to-do progress bar visible to all room participants | Post-v1 |

---

## Change log

| Date | Change | Reason |
|------|--------|--------|
| 2025-06 | Initial requirements defined | Project kickoff |
| 2025-06 | Added REQ-013 (text chat) to Should have | Feasible using existing Pusher setup |
| 2025-06 | Split original REQ-019 into REQ-013 (text) and REQ-020 (voice) | Voice chat requires WebRTC — out of scope for v1 |
| 2026-07 | REQ-006 updated — timer is individual per user, not shared/synced across room | Shared timer creates poor UX (mid-session joins, single controller) — individual timers are a better fit |
| 2026-07 | REQ-008 updated — XP is time-based (1 XP per minute) not Pomodoro-completion-based | Simpler to implement, closer to how Studyverse actually worked, removes need for Pusher timer sync |
| 2026-07 | Added REQ-021 (personal to-do), REQ-022 (background wallpaper) to Should have | Achievable in remaining weeks, high visual/UX impact for content and beta |
| 2026-07 | Added REQ-023 (music player), REQ-024 (shared to-do bar) to Won't have (v1) | Out of scope for solo 10-week build |
| 2026-07 | Closed #47 (Pusher timer sync) — won't implement | Individual timers make sync unnecessary |