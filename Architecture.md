## System diagram
<img width="full" height="full" alt="lokk_system_architecture_v2" src="https://github.com/user-attachments/assets/c4809f91-b570-4664-a059-a58e681b25b8" />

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

```mermaid
erDiagram
  USER {
    uuid id PK
    string name
    string email
    datetime email_verified
    string image
    int xp
    int streak_count
    date last_active
    timestamp created_at
  }
  ACCOUNT {
    uuid id PK
    uuid user_id FK
    string provider
    string provider_account_id
    string type
  }
  SESSION {
    uuid id PK
    string session_token
    uuid user_id FK
    datetime expires
  }
  ROOM {
    uuid id PK
    uuid host_id FK
    string name
    string subject
    boolean is_public
    string status
    timestamp created_at
  }
  ROOM_PARTICIPANT {
    uuid id PK
    uuid room_id FK
    uuid user_id FK
    timestamp joined_at
    timestamp left_at
  }
  STUDY_SESSION {
    uuid id PK
    uuid user_id FK
    uuid room_id FK
    int duration_minutes
    int xp_earned
    timestamp started_at
    timestamp ended_at
  }
  POMODORO {
    uuid id PK
    uuid study_session_id FK
    int work_minutes
    int break_minutes
    string status
    timestamp started_at
  }
  MESSAGE {
    uuid id PK
    uuid room_id FK
    uuid user_id FK
    string content
    timestamp created_at
  }

  USER ||--o{ ACCOUNT : "has"
  USER ||--o{ SESSION : "has"
  USER ||--o{ ROOM : "hosts"
  USER ||--o{ ROOM_PARTICIPANT : "joins"
  USER ||--o{ STUDY_SESSION : "logs"
  USER ||--o{ MESSAGE : "sends"
  ROOM ||--o{ ROOM_PARTICIPANT : "has"
  ROOM ||--o{ STUDY_SESSION : "contains"
  ROOM ||--o{ MESSAGE : "contains"
  STUDY_SESSION ||--o{ POMODORO : "tracks"
```
_Note:_ Account, Session, and VerificationToken are managed automatically by NextAuth's Prisma adapter; they handle OAuth provider linking and session storage. VerificationToken isn't shown above since it has no relations (used only for email-based flows, which Lokk doesn't use).

### XP calculation
- 10 XP per completed Pomodoro
- 1 XP per minute of study time
- Streak bonus: +20 XP if user studied the previous day

### Streak calculation
- `last_active` is updated to today's date at session end
- If `last_active` was yesterday → increment `streak_count`
- If `last_active` was 2+ days ago → reset `streak_count` to 1

---

## Auth flow

```mermaid
flowchart TD
    A[Browser requests /dashboard] --> B[Edge middleware]
    B --> C{Valid JWT session?}
    C -->|No| D[Redirect to /login]
    C -->|Yes| E[Request continues]
    E --> F[Dashboard page renders<br/>Node runtime — Prisma allowed]
```

Middleware runs in Next.js's Edge runtime, which can't execute Prisma (Node-only APIs). This is why session strategy is JWT, not database — JWT sessions are self-verifying using `AUTH_SECRET`, so middleware can check validity without a database call. Once a request passes the check and reaches the actual page (running in the regular Node runtime, not Edge), Prisma is available again to fetch real user data.

---

## Security

### Row Level Security

All Supabase tables have Row Level Security (RLS) enabled with no permissive policies defined. This blocks all public access via Supabase's PostgREST API.

Lokk does not use the Supabase client SDK or PostgREST API directly — all database access goes through Prisma ORM using the service role connection string, which bypasses RLS entirely. Enabling RLS with no policies is therefore safe and correct — it locks down the public API without affecting the application.

If Lokk ever adopts the Supabase client SDK for client-side queries, RLS policies will need to be defined per table before doing so.

See [ADR 002](../blob/main/docs/decisions/002-row-level-security.md) for the full decision record.

---

### ADRs

| ADR | Decision |
|-----|----------|
| [ADR 001](../blob/main/docs/decisions/001-tech-stack.md) | Tech stack — Next.js, Supabase, Pusher, Vercel |
| [ADR 002](../blob/main/docs/decisions/002-row-level-security.md) | Row Level Security enabled on all tables |
| [ADR 003](../blob/main/docs/decisions/003-timer-and-xp-approach.md) | Individual timers per user, time-based XP (1 XP per minute) |