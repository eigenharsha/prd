# TODOS

## Phase 0 (before implementation)

### Define PostgreSQL schemas (Pydantic models)
**What:** Write Pydantic model definitions for QOPT_SESSIONS, QOPT_VERSIONS, QOPT_FEEDBACK, QOPT_PATTERNS (with pgvector), QOPT_REPORTS.
**Why:** Engineers can't implement without schema definitions. These become the API contract and database migration source of truth.
**Context:** FastAPI + Pydantic + PostgreSQL stack. QOPT_PATTERNS needs pgvector extension for embedding storage and similarity search. Models should include created_at, updated_at timestamps, user_id foreign keys, and session_id relationships.
**Depends on:** Nothing. Can start immediately.

### Define FastAPI endpoint contracts (OpenAPI spec)
**What:** Define Pydantic request/response schemas for all API endpoints: POST /api/analyze, POST /api/iterate, POST /api/validate, GET /api/report/{id}, GET /api/sessions.
**Why:** Frontend and backend teams can work in parallel if the API contract is locked down. FastAPI auto-generates OpenAPI docs from Pydantic models.
**Context:** Two codepaths for /api/analyze: query_id (returns real operator stats + analysis) vs. SQL text (returns EXPLAIN-based analysis). Response schemas should reflect the quality difference.
**Depends on:** PostgreSQL schemas (shares Pydantic models).

### Security team review: data-in-transit architecture
**What:** Get security team sign-off on SQL text + operator stats traveling through FastAPI server (TLS encrypted) to/from Snowflake Cortex AI.
**Why:** Design originally claimed "data never leaves Snowflake." With FastAPI architecture, SQL text and schema metadata transit through the backend. Need explicit approval before building.
**Context:** Row-level data stays in Snowflake. Only SQL text, schema names, and operator stats transit through the backend. All connections TLS encrypted.
**Blocked by:** Nothing. Should complete before Phase 1 starts.
