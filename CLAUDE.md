# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This project is a **design specification** for an autonomic multi-agent system for Snowflake query optimization and semantic rewriting. It is currently in the design/planning phase with no implemented code.

The design document (`snowflake_query_optimizer.md`) describes:

- A multi-agent system (MAS) that analyzes Snowflake execution telemetry, applies semantic SQL rewriting via LLMs, and validates equivalence through algebraic proofs and result comparison
- Agents: Orchestrator, Selector, Reasoning, Critical (validation), and Decision agents coordinated via a state machine (LangGraph)
- Integration with Snowflake metadata (GET_QUERY_OPERATOR_STATS, QUERY_HISTORY, OPERATOR_STATISTICS)
- MDP-based query refinement with cost delta reward functions
- Multi-tiered validation: algebraic equivalence (cvc5/Cosette), zero-copy clone result comparison, heuristic LLM validation
- Human-in-the-loop (HITL) framework with Governor Pattern for approval workflows
- Storage-level tuning: automatic clustering, materialized view recommendations, Search Optimization Service

## Planned Tech Stack

- **Language:** Python
- **Snowflake integration:** Snowpark API
- **Agent orchestration:** LangGraph
- **SQL parsing/validation:** SQLGlot, SQLFluff
- **Algebraic solvers:** cvc5, Cosette/Equitas
- **LLM integration:** Snowflake Cortex AI (AI_COMPLETE)
- **Hosting:** Snowflake Notebook or Streamlit
- **Protocols:** MCP (Model Context Protocol), A2A (Agent-to-Agent)

## Skill routing

When the user's request matches an available skill, ALWAYS invoke it using the Skill
tool as your FIRST action. Do NOT answer directly, do NOT use other tools first.
The skill has specialized workflows that produce better results than ad-hoc answers.

Key routing rules:
- Product ideas, "is this worth building", brainstorming → invoke office-hours
- Bugs, errors, "why is this broken", 500 errors → invoke investigate
- Ship, deploy, push, create PR → invoke ship
- QA, test the site, find bugs → invoke qa
- Code review, check my diff → invoke review
- Update docs after shipping → invoke document-release
- Weekly retro → invoke retro
- Design system, brand → invoke design-consultation
- Visual audit, design polish → invoke design-review
- Architecture review → invoke plan-eng-review
- Save progress, checkpoint, resume → invoke checkpoint
- Code quality, health check → invoke health
