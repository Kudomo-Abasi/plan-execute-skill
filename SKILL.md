---
name: plan-execute
description: "Use when the user invokes `/plan-execute`, says `plan-execute`, or asks for a significant multi-step feature, refactor, audit, or project-wide change. Turns a high-level goal into completed, working code by exploring the repo, decomposing work, writing task CSVs, presenting a plan for approval when required by repo instructions, executing in order, verifying, and reporting. Add `[multi-agent]` for large audit/split workflows."
trigger: /plan-execute
---

# /plan-execute

Use this skill when the user writes `/plan-execute <goal>`, asks to use
`plan-execute`, or requests a significant multi-step goal that needs a formal
plan before implementation.

If the current repository has `AGENTS.md`, `CLAUDE.md`, or other instruction
files, those files take precedence over this generic workflow.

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

1. **Explore**
   - Read project rules, config, and relevant source files before editing.
   - Use fast search tools such as `rg` and `rg --files`.
   - Identify existing patterns and ownership boundaries.

2. **Decompose**
   - Break the goal into ordered tasks.
   - Prefer this order when applicable: database/schema, backend/API,
     frontend, tests/docs.
   - Include dependencies between tasks.

3. **Present the plan**
   - If the repo requires approval before implementation, stop and wait for
     confirmation.
   - Otherwise, proceed unless a critical ambiguity or blocker requires user
     input.

4. Write a task CSV
   - Create it in the project root unless repo instructions specify otherwise.
   - **Name the file based on the goal** — convert the goal to a short kebab-case slug:
     - `"Add dark mode support"` → `dark-mode-tasks.csv`
     - `"Refactor auth to Supabase"` → `auth-refactor-tasks.csv`
     - `"Check for lazy implementation"` → `lazy-check-tasks.csv`
   - Use columns:
     `ID, Feature_Name, Category, Status, Description, Dependencies, Implementation_Notes`
   - Start rows with `Status=Todo`.

5. **Execute in order**
   - Mark each task `In Progress` before editing.
   - Implement the task.
   - Verify with the repo's prescribed commands.
   - Mark the task `Done` only after verification.

6. **Report**
   - Summarize completed work, changed files, verification results, skipped
     items, and any follow-up risks.

## Multi-Agent Flow

Use this for large audits, broad refactors, or goals tagged `[multi-agent]`.

1. **Audit**
   - Run three independent audit rounds when the repo protocol requires it.
   - Split coverage across backend/API/DB/config/security, frontend/pages/hooks,
     and components/mobile/tests.
   - Findings should use format:
     `category,severity,area,file,line,issue,detail,fix_needed`

2. **Deduplicate**
   - Merge by `(file, line, category)` and keep the highest severity.
   - Log unique findings per round.

3. **Compile master CSV**
   - Columns: `category,severity,area,file,line,issue,detail,fix_needed`

4. **Split per-agent CSVs**
   - Assign each file to exactly one agent.
   - Columns: `id,priority,area,file,line,issue,fix,touched_files,status`

5. **Verify zero overlap**
   ```bash
   for i in 1 2 3 4 5; do
     awk -F',' 'NR>1 {print $NF}' "agent$i-"*.csv 2>/dev/null | tr ',' '\n'
   done | sort | uniq -d | grep -v '^$'
   ```

6. **Present the split plan**
   - If required by repo instructions, wait for approval.

7. **Execute**
   - Agents must only touch files listed in their CSV.
   - Mark each row `Done` after implementation and verification.

8. **Report**
   - Provide a structured summary per agent.

## Quality Gates

- Do not edit before reading the relevant files.
- Do not mark CSV rows done until the task is actually verified.
- Use repository typecheck coordination wrappers when present.
- Respect dirty worktrees: never revert user changes unless explicitly asked.
- Keep changes scoped to the task and existing codebase patterns.
