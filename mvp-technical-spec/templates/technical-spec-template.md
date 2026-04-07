# Technical Spec — {{PROJECT_NAME}}

> Generated from Product Spec. Last updated: {{DATE}}
>
> Input: `{{PRODUCT_SPEC_PATH_OR_SOURCE}}`

---

## 3. System Architecture

### 3.1 Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Client | | |
| API Server | | |
| Database | | |
| External Services | | |

### 3.2 Data Flow

<!-- Trace 2-3 main UCs through components -->

- **UC1**: Client → ... → DB
- **UC2**: Client → ... → External

### 3.3 Architecture Diagram

```mermaid
flowchart LR
  client[Client] --> api[API Server]
  api --> db[(Database)]
  api --> ext[External Service]
```

---

## 4. Data Design

### 4.1 Entities

| Entity | Description |
|--------|-------------|
| | |

### 4.2 Schema

<!-- One table block per entity -->

**`table_name`**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

### 4.3 Relationships

- Entity A `1–N` Entity B
- ...

---

## 5. API Specification

### 5.1 Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| | | | |

### 5.2 Request / Response

<!-- One block per endpoint with JSON examples -->

**`METHOD /path`**

Request:
```json
{}
```

Response 200:
```json
{}
```

### 5.3 Validation Rules

| Field | Rule |
|-------|------|
| | |

### 5.4 Error Codes

| Status | Code | Description |
|--------|------|-------------|
| 400 | VALIDATION_ERROR | Invalid input |
| 401 | UNAUTHORIZED | Missing or invalid token |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | NOT_FOUND | Resource not found |
| 409 | CONFLICT | Duplicate resource |
| 500 | INTERNAL_ERROR | Server error |

### 5.5 Authentication

- Mechanism:
- Token storage:
- Refresh flow:

---

## 6. Core Business Logic

### 6.1 Backend Flows

**Flow A — {{NAME}}:**
1. ...
2. ...

### 6.2 Business Validation

- ...

### 6.3 Processing Steps

```
// Pseudo-code for main flow
1. Validate input
2. Check business rules
3. Persist data
4. Return response
```

### 6.4 State Changes

| State | Trigger | Next State |
|-------|---------|------------|
| | | |

---

## 7. Edge Cases & Error Handling

### 7.1 Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| DB down | | |
| Third-party timeout | | |
| Network error | | |

### 7.2 Retry Strategy

| Operation | Backoff | Max Retries | Notes |
|-----------|---------|-------------|-------|
| | | | |

### 7.3 Timeout Handling

| Layer | Timeout | Action on Timeout |
|-------|---------|-------------------|
| Client | | |
| Server | | |
| External call | | |

### 7.4 Idempotency

- ...

### 7.5 Race Conditions

- ...

---

## 8. Dev Plan

### 8.1 Tasks

| # | Module | Task | Estimate | Blocked by |
|---|--------|------|----------|------------|
| 1 | | | | |

### 8.2 Milestones

| Milestone | Tasks | Target |
|-----------|-------|--------|
| Sprint 1 | | |
| Sprint 2 | | |

### 8.3 Dependencies

```mermaid
flowchart TD
  T1[Task 1] --> T2[Task 2]
```

---

## 9. Tools

| Category | Tool | Rationale |
|----------|------|-----------|
| Documentation | | |
| Diagram | | |
| API Testing | | |
| AI | | |
