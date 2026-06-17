---
name: resume
description: Use when starting a new session after a gap, or when resuming work on a feature. Rebuilds project context quickly from memory and git state without re-reading source code.
---

# /resume — Session Resume

Execute the following steps in order. Output the final report only — no intermediate commentary.

## Step 1 — Sync With Remote

Pull the latest commits **before** reading memory — the memory files (`.claude/memory/`)
are versioned in the repo and may have been updated by a remote/mobile session. Reading
them first would surface stale state.

```bash
git pull --ff-only
```

`--ff-only` is mandatory: if there are local unpushed commits, divergence, or a dirty tree,
the pull aborts without making any changes. If it aborts, note it in **Blockers / Watch Items**
and continue with the local state (do NOT force, merge, or stash automatically).

## Step 2 — Read Project State

Read `memory/project_state.md` from the project memory directory.  
Note: `MEMORY.md` index is already in context — do not re-read it.

## Step 3 — Read Git State

Run:
```bash
git log --oneline -8
git status
git stash list
```

## Step 4 — Check For Active Plans

List any `*-plan.md` or `implementation_plan.md` files modified in the last 7 days:
```bash
find .claude/docs/ -name "*plan*" -newer .git/index 2>/dev/null
```

If found, note the plan title and last-modified date.

## Step 5 — Output Resume Report

Fill and output this template:

```markdown
# Session Resume — [DATE]

## Current State
<!-- What the app can do right now (pull from project_state.md) -->
<!-- Include: prod URL, active branch, last deploy status -->

## Recent Work
<!-- Last 5 commits from git log in plain language -->

## Open Tasks
<!-- Priority-ordered list from project_state.md "Próximos passos" -->
<!-- Mark any that have an active plan file -->

## Active Plans
<!-- Any *-plan.md files found — title + file path -->

## Risks / Watch Items
<!-- Known fragile areas: DB migrations pending, untested flows, auth edge cases -->

## Blockers
<!-- Anything that cannot proceed until external dependency resolves -->

## Recommended Next Action
<!-- The single most valuable thing to do right now, with file path if applicable -->
```

## Step 6 — Load Relevant Constraints

Silently note (do not output) any `feedback_*.md` entries relevant to the expected work. Apply them automatically in this session — do not re-state them to the user.
