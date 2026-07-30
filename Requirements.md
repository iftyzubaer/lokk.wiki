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
| REQ-006 | A user in a room can start a Pomodoro timer (25 min work / 5 min break) | [#46](https://github.com/iftyzubaer/lokk/issues/46), [#47](https://github.com/iftyzubaer/lokk/issues/47), [#48](https://github.com/iftyzubaer/lokk/issues/48) |
| REQ-007 | When a user leaves a room, a session record is created with duration | [#49](https://github.com/iftyzubaer/lokk/issues/49), [#50](https://github.com/iftyzubaer/lokk/issues/50) |
| REQ-008 | A user earns XP at the end of each session (10 XP per Pomodoro + 1 XP per minute) | |
| REQ-009 | A user has a streak counter that increments on consecutive daily sessions | |
| REQ-010 | A user can view their dashboard showing XP, streak, total hours, and recent sessions | [#12](https://github.com/iftyzubaer/lokk/issues/12)|

## Should have

| ID | Requirement | Issues |
|----|-------------|--------|
| REQ-011 | A user can see a leaderboard of all users ranked by XP | |
| REQ-012 | A user can view their full session history with dates and durations | |
| REQ-013 | A user can send and receive text messages inside a study room in real time | [#37](https://github.com/iftyzubaer/lokk/issues/37), [#38](https://github.com/iftyzubaer/lokk/issues/38) |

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
| REQ-020 | In-room voice chat | Post-v1 |

---

## Change log

| Date | Change | Reason |
|------|--------|--------|
| 2025-06 | Initial requirements defined | Project kickoff |
| 2025-06 | Added REQ-013 (text chat) to Should have | Feasible using existing Pusher setup |
| 2025-06 | Split original REQ-019 into REQ-013 (text) and REQ-020 (voice) | Voice chat requires WebRTC — out of scope for v1 |