# QueryOpt — Snowflake Query Optimizer Engine

An internal platform tool that helps SQL users optimize their Snowflake queries through AI-powered bottleneck analysis, semantic rewriting, and interactive feedback.

## What's in this repo

| File | Description |
|------|-------------|
| `design-doc.md` | Full product design doc (approved, reviewed) |
| `test-plan.md` | Test plan from eng review (35 paths, 6 E2E) |
| `DESIGN.md` | Design system tokens (colors, typography, spacing, components) |
| `TODOS.md` | Pre-implementation TODOs (schemas, API spec, security review) |
| `wireframes.html` | Interactive wireframes (empty state, loading state, report view) |
| `snowflake_query_optimizer.md` | Original research/design document |
| `CLAUDE.md` | AI assistant context for this repo |

## Architecture

- **Frontend:** React + TypeScript + shadcn/ui
- **Backend:** FastAPI (Python) + Pydantic + PostgreSQL
- **Intelligence:** Snowflake Cortex AI (`snowflake.cortex.complete()`)
- **Validation:** Two-tier (LIMIT preview + full clone comparison)

## Status

Design phase complete. Next: Phase 0 spike to validate Cortex AI integration.
