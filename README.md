# Plan-Execute Skill

> **Turn any high-level goal into completed, working code — with structured planning, task decomposition, CSV-driven execution, and optional multi-agent parallel workflows.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What is Plan-Execute?

Plan-Execute is an AI agent skill that bridges the gap between "I want this feature" and working code. It gives coding agents a battle-tested protocol for:

- **Exploring** the codebase and understanding project conventions
- **Decomposing** a high-level goal into ordered, actionable sub-tasks
- **Writing** a task CSV that tracks progress
- **Executing** tasks in dependency order with verification at each step
- **Reporting** what was done, what changed, and what risks remain

For large-scale work, it supports a **multi-agent mode** that runs audits across 3 independent rounds (9 agents total), compiles findings, splits work into conflict-free per-agent CSVs, and orchestrates parallel execution.

## Why Use It?

| Problem | Solution |
|---------|----------|
| Agent jumps into code without understanding context | **Explore phase** forces reading project rules first |
| Unclear what the agent plans to do | **Present the plan** step shows the full breakdown |
| No progress tracking | **CSV-driven execution** with `Todo → In Progress → Done` |
| Multiple agents stepping on each other | **Zero-overlap verification** in multi-agent mode |
| Missed bugs and edge cases | **3-round audit** catches findings that single passes miss |
| Hard to review what changed | **Report phase** summarizes everything |

## Quick Start

### Single-Agent (most common)

1. Tell your agent: `plan-execute "Add dark mode to the app"`
2. The agent will:
   - Read your project rules (`AGENTS.md`, `CLAUDE.md`, etc.)
   - Explore the relevant code
   - Present a plan for your approval
   - Write a goal-named task CSV (e.g. `dark-mode-tasks.csv`)
   - Execute each task in order, verifying as it goes
   - Report the summary

### Multi-Agent (large refactors)

1. Tell your agent: `plan-execute "Refactor auth system [multi-agent]"`
2. The agent will:
   - Run 3 independent audit rounds (9 agent passes)
   - Deduplicate and compile findings
   - Split work into per-agent CSVs with zero-overlap verification
   - Execute through parallel specialist agents
   - Report structured summaries per area

## File Structure

```
plan-execute-skill/
├── SKILL.md                        # Main skill definition (Claude/Codex agents)
├── plan-execute.instructions.md    # Copilot instruction file
├── agents/
│   └── openai.yaml                 # OpenAI agent configuration
└── README.md                       # You are here
```

## Installation

### For Claude/Codex Agent Skills

Copy `SKILL.md` to your project's skill directory (e.g., `.claude/skills/plan-execute/SKILL.md`).

### For VS Code Copilot Instructions

Copy `plan-execute.instructions.md` to `.copilot/instructions/plan-execute.instructions.md`
in your project or your user-level prompts folder.

### For OpenAI Assistants

Use the `agents/openai.yaml` config to register the skill.

## Core Concepts

### Task CSV Format

```csv
ID,Feature_Name,Category,Status,Description,Dependencies,Implementation_Notes
T001,User table schema,database,Todo,Create profiles table with Clerk sync fields,,packages/shared/src/db/schema.ts
T002,Auth middleware,backend,Todo,Add @hono/clerk-auth middleware,T001,apps/api/src/middleware/auth.ts
T003,Login page,frontend,Todo,Build sign-in/sign-up forms,T002,apps/student/src/pages/auth/
```

### Audit Finding Format

```
category,severity,area,file,line,issue,detail,fix_needed
ordering,HIGH,backend,apps/api/src/routes/listings.ts,42,ORDER BY DESC where ASC needed,"Listings sorted newest-last instead of newest-first","Change ORDER BY created_at DESC"
```

### Mode Selection Guide

| When | Mode |
|------|------|
| Adding a single feature (e.g., one page, one API route) | Single-agent |
| Building an entire module (e.g., full auth system) | Single-agent |
| Large refactor spanning many files | Multi-agent |
| Security audit | Multi-agent |
| Goal says `[multi-agent]` | Multi-agent |

## Quality Gates

- **Read before edit** — Never modify files without reading them first
- **Verify before done** — Don't mark a task complete until verification passes
- **Typecheck coordination** — Use project typecheck wrappers when present
- **Respect dirty worktrees** — Don't revert user changes
- **Scoped changes** — Keep edits to the task's target files

## License

MIT — free to use, modify, and distribute.

---

### Made by [Kudomo-Abasi](https://github.com/Kudomo-Abasi)
