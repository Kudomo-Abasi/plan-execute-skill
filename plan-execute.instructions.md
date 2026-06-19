---
name: plan-execute
description: "Use when the user invokes `/plan-execute`, says `plan-execute`, or asks for a significant multi-step feature, refactor, audit, or project-wide change. Turns a high-level goal into completed, working code by exploring the repo, decomposing work, writing task CSVs, presenting a plan for approval when required by repo instructions, executing in order, verifying, and reporting. Add `[multi-agent]` for large audit/split workflows."
trigger: /plan-execute
---

# /plan-execute

Use this skill when the user writes `/plan-execute <goal>`, asks to use
`plan-execute`, or requests a significant multi-step goal that needs a formal
plan before implementation.

This is the native Plan -> Execute workflow. If the current repository has
`AGENTS.md`, `CLAUDE.md`, or other instruction files, those files take
precedence over this generic workflow.

## Usage

```text
/plan-execute "Add dark mode support"
/plan-execute "Refactor auth to Supabase [multi-agent]"
plan-execute check for lazy implementation
```

## Mode Selection

| Scope | Mode |
|---|---|
| Single feature, clear file set | Single-agent |
| Large refactor, audit, or project-wide change | Multi-agent |
| Goal includes `[multi-agent]` | Multi-agent |

## Repository Instructions First

Before planning or editing:

1. Read repository instruction files such as `AGENTS.md`, `CLAUDE.md`,
   `.github/copilot-instructions.md`, and package-level instruction files.
2. Read project config files relevant to the task, such as `package.json`,
   `tsconfig*.json`, workspace config, and test config.
3. Follow any repository-specific plan approval, CSV, branch, verification, or
   typecheck coordination rules exactly.

If the repo already defines a Plan -> Execute protocol, follow that protocol
instead of this generic one.

## Single-Agent Flow

1. **Explore** — Read project rules, config, and relevant source files before
   editing. Use fast search tools. Identify existing patterns and ownership
   boundaries.
2. **Decompose** — Break the goal into ordered tasks. Prefer:
   database/schema → backend/API → frontend → tests/docs. Include
   dependencies.
3. **Present the plan** — If the repo requires approval before implementation,
   stop and wait for confirmation. Otherwise proceed unless blocked.
4. **Write a task CSV** — Create in project root. **Name based on the goal** (kebab-case slug):
   `"Add dark mode"` → `dark-mode-tasks.csv`. Columns:
   `ID, Feature_Name, Category, Status, Description, Dependencies, Implementation_Notes`.
   Start rows with `Status=Todo`.
5. **Execute in order** — Mark `In Progress` → implement → verify → mark
   `Done`.
6. **Report** — Summarize completed work, changed files, verification results,
   skipped items, and follow-up risks.

## Multi-Agent Flow

For large audits, broad refactors, or goals tagged `[multi-agent]`.

1. **Audit** — Run 3 independent audit rounds. Split coverage across
   backend/API/DB/config/security, frontend/pages/hooks, and
   components/mobile/tests.
2. **Deduplicate** — Merge by `(file, line, category)`, keep highest severity.
3. **Compile master CSV** — `category,severity,area,file,line,issue,detail,fix_needed`
4. **Split per-agent CSVs** — Assign each file to exactly one agent.
5. **Verify zero overlap** — Run overlap check script.
6. **Present split plan** — Wait for approval if required.
7. **Execute** — Agents touch only their assigned files.
8. **Report** — Structured summary per agent.

## Quality Gates

- Do not edit before reading the relevant files.
- Do not mark CSV rows done until the task is actually verified.
- Use repository typecheck coordination wrappers when present.
- Respect dirty worktrees.
- Keep changes scoped to the task and existing patterns.
