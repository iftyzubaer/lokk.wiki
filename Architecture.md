# Architecture

## System diagram
```
┌──────────────────────────────────────────────────────────────┐

│                      Browser (client)                        │

│       React · Tailwind · shadcn/ui · Pusher client SDK       │

└──────────────┬────────────────────────────┬──────────────────┘

               │ HTTP requests / responses  │ OAuth redirect

               ▼                            ▼

┌──────────────────────────────────────────────────────────────┐

│  Vercel                                                       │

│  ┌───────────────────────────┐   ┌────────────────────────┐   │

│  │      Next.js server       │   │     NextAuth.js        │   │

│  │  API routes · XP logic    │   │  GitHub · Google OAuth  │  │

│  │  session management       │   │  JWT session tokens     │  │

│  └──────────┬────────────────┘   └─────────────────────────┘  │

└─────────────┼─────────────────────────────────────────────────┘

              │ read / write     │ trigger event

              ▼                  ▼

┌─────────────────────┐   ┌──────────────────────────────────┐

│     Supabase        │   │            Pusher                │

│     PostgreSQL      │   │      WebSocket channels          │

│     Prisma ORM      │   │  presence · chat · live events   │

└─────────────────────┘   └──────────────────┬───────────────┘

                                             │ pushes events to browser

                                             ▼

                                    (back to browser above)
```
---

## Key data flows

### User joins a room
1. Browser → POST `/api/rooms/[id]/join`
2. API verifies session token via NextAuth
3. API writes `ROOM_PARTICIPANT` record → Supabase via Prisma
4. API triggers `user-joined` event → Pusher
5. Pusher pushes event to all browsers on `room-[id]` channel
6. Other users' presence lists update instantly — no page refresh

### Session ends + XP awarded
1. Browser → POST `/api/sessions/end`
2. API calculates duration and XP earned
3. API writes `SESSION` record → Supabase
4. API increments `USER.xp`, checks and updates streak → Supabase
5. Dashboard reflects updated XP and streak

### Text message sent in a room
1. User types a message and submits
2. Browser → POST `/api/rooms/[id]/messages`
3. API verifies session token
4. API writes `MESSAGE` record → Supabase
5. API triggers `message-sent` event → Pusher with message content
6. Pusher pushes event to all browsers on `room-[id]` channel
7. All users' chat panels update instantly

---

## Database schema

### USER
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| name | String | From OAuth provider |
| email | String | Unique |
| avatar_url | String? | From OAuth provider |
| xp | Int | Default 0 |
| streak_count | Int | Default 0 |
| last_active | Date? | Date of last completed session |
| created_at | DateTime | Auto |

### ROOM
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| host_id | UUID | FK → USER.id |
| name | String | Room display name |
| subject | String? | Optional subject label |
| is_public | Boolean | Default true |
| status | String | waiting / active / ended |
| created_at | DateTime | Auto |

### ROOM_PARTICIPANT
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| room_id | UUID | FK → ROOM.id |
| user_id | UUID | FK → USER.id |
| joined_at | DateTime | Auto |
| left_at | DateTime? | Null while user is still in room |

### SESSION
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| user_id | UUID | FK → USER.id |
| room_id | UUID | FK → ROOM.id |
| duration_minutes | Int | Calculated on session end |
| xp_earned | Int | Calculated on session end |
| started_at | DateTime | When user joined the room |
| ended_at | DateTime | When user left the room |

### POMODORO
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| session_id | UUID | FK → SESSION.id |
| work_minutes | Int | Default 25 |
| break_minutes | Int | Default 5 |
| status | String | running / completed / cancelled |
| started_at | DateTime | Auto |

### MESSAGE
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| room_id | UUID | FK → ROOM.id |
| user_id | UUID | FK → USER.id |
| content | String | Message text |
| created_at | DateTime | Auto |

### Relationships
- USER hosts many ROOMs
- USER joins many ROOMs through ROOM_PARTICIPANT
- USER has many SESSIONs
- USER sends many MESSAGEs
- ROOM has many ROOM_PARTICIPANTs
- ROOM has many SESSIONs
- ROOM has many MESSAGEs
- SESSION has many POmodoros

### XP calculation
- 10 XP per completed Pomodoro
- 1 XP per minute of study time
- Streak bonus: +20 XP if user studied the previous day

### Streak calculation
- `last_active` is updated to today's date at session end
- If `last_active` was yesterday → increment `streak_count`
- If `last_active` was 2+ days ago → reset `streak_count` to 1

---

## ADRs

| ADR | Decision |
|-----|----------|
| [ADR 001](../blob/main/docs/decisions/001-tech-stack.md) | Tech stack — Next.js, Supabase, Pusher, Vercel |