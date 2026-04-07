# Technical Spec — FitTrack

> Generated from Product Spec. Last updated: 2026-04-07
>
> Input: `docs/product-spec.md` (FitTrack Product Spec)

---

## 3. System Architecture

### 3.1 Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Client | React Native (Expo) | Mobile app iOS + Android |
| API Server | Go + Fiber | REST API, business logic |
| Database | PostgreSQL | Persistent storage |
| Auth | JWT (access + refresh token) | Authentication |

### 3.2 Data Flow

- **Log workout**: App → POST /workouts → validate → insert DB → return workout summary
- **View history**: App → GET /workouts?from=&to= → query DB → return list + stats

### 3.3 Architecture Diagram

```mermaid
flowchart LR
  app[React Native App] -->|REST API| api[Go API Server]
  api --> db[(PostgreSQL)]
```

---

## 4. Data Design

### 4.1 Entities

| Entity | Description |
|--------|-------------|
| User | Nguoi dung, chua thong tin auth |
| Exercise | Bai tap (pre-seeded + custom) |
| Routine | Template workout co san danh sach exercise |
| Workout | Mot buoi tap thuc te |
| WorkoutSet | Mot set trong workout (exercise + reps + weight) |

### 4.2 Schema

**`users`**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | |
| email | VARCHAR(255) | UNIQUE, NOT NULL | |
| hashed_password | VARCHAR(255) | NOT NULL | bcrypt hash |
| name | VARCHAR(100) | NOT NULL | Display name |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

**`exercises`**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | |
| name | VARCHAR(100) | NOT NULL | Ten bai tap |
| muscle_group | VARCHAR(50) | NOT NULL | Nhom co (chest, leg, back...) |
| is_default | BOOLEAN | DEFAULT true | Pre-seeded hay custom |
| created_by | UUID | FK users, NULLABLE | NULL neu is_default |

**`routines`**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK users, NOT NULL | |
| name | VARCHAR(100) | NOT NULL | "Ngay Chest", "Ngay Leg" |
| exercise_ids | UUID[] | NOT NULL | Ordered list |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

**`workouts`**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK users, NOT NULL | |
| routine_id | UUID | FK routines, NULLABLE | NULL neu tap tu do |
| started_at | TIMESTAMP | NOT NULL | |
| finished_at | TIMESTAMP | NULLABLE | NULL neu dang tap |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'in_progress' | in_progress / completed |

**`workout_sets`**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | |
| workout_id | UUID | FK workouts, NOT NULL | |
| exercise_id | UUID | FK exercises, NOT NULL | |
| set_order | INT | NOT NULL | Thu tu set |
| reps | INT | NOT NULL, >= 0 | |
| weight_kg | DECIMAL(5,1) | NOT NULL, >= 0 | |

### 4.3 Relationships

- User `1-N` Workout
- User `1-N` Routine
- Workout `1-N` WorkoutSet
- Exercise `1-N` WorkoutSet
- Routine `N-N` Exercise (qua exercise_ids array)

---

## 5. API Specification

### 5.1 Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | /auth/register | Dang ky | No |
| POST | /auth/login | Dang nhap | No |
| POST | /auth/refresh | Refresh token | Yes |
| GET | /me | Thong tin user hien tai | Yes |
| GET | /exercises | Danh sach exercise | Yes |
| POST | /exercises | Tao custom exercise | Yes |
| GET | /routines | Danh sach routine cua user | Yes |
| POST | /routines | Tao routine | Yes |
| PUT | /routines/:id | Sua routine | Yes |
| DELETE | /routines/:id | Xoa routine | Yes |
| GET | /workouts | Lich su workout | Yes |
| POST | /workouts | Bat dau workout | Yes |
| PUT | /workouts/:id | Cap nhat workout (them set, finish) | Yes |
| GET | /workouts/:id | Chi tiet workout | Yes |
| GET | /stats/exercise/:id | Tien trinh 1 exercise theo thoi gian | Yes |

### 5.2 Request / Response

**`POST /auth/register`**

Request:
```json
{
  "email": "user@example.com",
  "password": "securepass123",
  "name": "Nguyen Van A"
}
```

Response 201:
```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ...",
  "user": { "id": "uuid", "email": "user@example.com", "name": "Nguyen Van A" }
}
```

**`POST /workouts`**

Request:
```json
{
  "routine_id": "uuid-or-null",
  "started_at": "2026-04-07T08:00:00Z"
}
```

Response 201:
```json
{
  "id": "uuid",
  "status": "in_progress",
  "routine_id": "uuid",
  "started_at": "2026-04-07T08:00:00Z",
  "sets": []
}
```

**`PUT /workouts/:id`** (them set)

Request:
```json
{
  "add_sets": [
    { "exercise_id": "uuid", "reps": 10, "weight_kg": 60.0 }
  ]
}
```

**`PUT /workouts/:id`** (finish)

Request:
```json
{
  "status": "completed",
  "finished_at": "2026-04-07T09:15:00Z"
}
```

### 5.3 Validation Rules

| Field | Rule |
|-------|------|
| email | Required, valid email format, unique |
| password | Required, min 8 chars |
| name | Required, 1-100 chars |
| reps | Required, integer >= 0 |
| weight_kg | Required, decimal >= 0 |
| exercise_ids (routine) | Required, non-empty, all must exist |

### 5.4 Error Codes

| Status | Code | Description |
|--------|------|-------------|
| 400 | VALIDATION_ERROR | Input khong hop le |
| 401 | UNAUTHORIZED | Token missing hoac expired |
| 403 | FORBIDDEN | Khong co quyen (workout/routine cua user khac) |
| 404 | NOT_FOUND | Resource khong ton tai |
| 409 | EMAIL_EXISTS | Email da dang ky |
| 500 | INTERNAL_ERROR | Loi server |

### 5.5 Authentication

- **Mechanism**: JWT (access token 15min, refresh token 7 days)
- **Token storage**: Client luu secure storage (React Native SecureStore)
- **Refresh flow**: Client goi POST /auth/refresh khi access token expired, gui refresh token trong body

---

## 6. Core Business Logic

### 6.1 Backend Flows

**Flow A — Log Workout:**
1. Client POST /workouts → tao workout status=in_progress
2. Client PUT /workouts/:id voi add_sets → append sets, auto-increment set_order
3. Client PUT /workouts/:id voi status=completed → set finished_at, lock workout

**Flow B — View Progress:**
1. Client GET /stats/exercise/:id?from=&to=
2. Server query workout_sets JOIN workouts WHERE exercise_id = :id, ordered by workout.started_at
3. Return array [{date, max_weight, total_volume}]

### 6.2 Business Validation

- User chi co the sua/xoa workout/routine cua chinh minh
- Workout da completed khong the them set
- Routine phai co it nhat 1 exercise
- Custom exercise name phai unique per user

### 6.3 Processing Steps

```
// Log workout set
1. Validate workout belongs to current user
2. Validate workout.status == "in_progress"
3. Validate exercise_id exists
4. Calculate set_order = max(existing set_order) + 1
5. Insert workout_set
6. Return updated workout with all sets
```

### 6.4 State Changes

| State | Trigger | Next State |
|-------|---------|------------|
| (new) | POST /workouts | in_progress |
| in_progress | PUT status=completed | completed |
| completed | (no transition) | — |

---

## 7. Edge Cases & Error Handling

### 7.1 Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| DB down | Khong log duoc workout | Client queue offline, retry khi co mang |
| Token expired mid-workout | Request bi 401 | Auto refresh token, retry request |
| App crash giua workout | Mat du lieu chua sync | Client auto-save moi set ngay khi nhap |

### 7.2 Retry Strategy

| Operation | Backoff | Max Retries | Notes |
|-----------|---------|-------------|-------|
| API calls | Exponential (1s, 2s, 4s) | 3 | Client-side |
| Token refresh | None | 1 | Neu fail → logout |

### 7.3 Timeout Handling

| Layer | Timeout | Action on Timeout |
|-------|---------|-------------------|
| Client HTTP | 10s | Hien toast "Khong the ket noi" |
| Server handler | 30s | Return 504 |
| DB query | 5s | Return 500 |

### 7.4 Idempotency

- POST /workouts: Client gui kem idempotency_key (UUID) → server check duplicate truoc khi insert
- PUT /workouts/:id (add_sets): set_order tu tinh → idempotent neu client gui lai cung request

### 7.5 Race Conditions

- 2 device cung PUT /workouts/:id dong thoi → dung optimistic locking (version field) hoac last-write-wins (acceptable cho MVP)

---

## 8. Dev Plan

### 8.1 Tasks

| # | Module | Task | Estimate | Blocked by |
|---|--------|------|----------|------------|
| 1 | DB | Schema + migrations | 0.5d | — |
| 2 | API | Auth (register/login/refresh) | 1d | 1 |
| 3 | API | Exercise CRUD | 0.5d | 1 |
| 4 | API | Routine CRUD | 1d | 3 |
| 5 | API | Workout + WorkoutSet CRUD | 1.5d | 3 |
| 6 | API | Stats endpoint | 0.5d | 5 |
| 7 | Mobile | Auth screens | 1d | 2 |
| 8 | Mobile | Workout logging UI | 2d | 5 |
| 9 | Mobile | History + progress chart | 1d | 6 |
| 10 | Mobile | Routine management UI | 1d | 4 |
| 11 | Infra | Deploy API + DB | 0.5d | 2 |

### 8.2 Milestones

| Milestone | Tasks | Target |
|-----------|-------|--------|
| Sprint 1 — Backend core | 1, 2, 3, 4, 5, 6 | Week 1-2 |
| Sprint 2 — Mobile app | 7, 8, 9, 10 | Week 3-4 |
| Sprint 3 — Deploy + polish | 11 + bug fixes | Week 5 |

### 8.3 Dependencies

```mermaid
flowchart TD
  T1[1. Schema] --> T2[2. Auth API]
  T1 --> T3[3. Exercise API]
  T3 --> T4[4. Routine API]
  T3 --> T5[5. Workout API]
  T5 --> T6[6. Stats API]
  T2 --> T7[7. Auth UI]
  T5 --> T8[8. Workout UI]
  T6 --> T9[9. History UI]
  T4 --> T10[10. Routine UI]
  T2 --> T11[11. Deploy]
```

---

## 9. Tools

| Category | Tool | Rationale |
|----------|------|-----------|
| Documentation | Notion | De collaborate, embed media |
| Diagram | Mermaid | Inline trong markdown, version control duoc |
| API Testing | Bruno | Open-source, git-friendly, thay Postman |
| AI | Claude Code | Pair programming, generate boilerplate |
