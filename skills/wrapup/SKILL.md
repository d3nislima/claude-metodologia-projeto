---
name: wrapup
description: Use when ending any working session to summarize work, capture decisions, record open tasks, update project memory, and prepare the next session.
---

# /wrapup — Session Wrap-Up

Execute the following steps in order. Do not skip any step.

## Step 1 — Gather Session Facts

Run these commands and hold the output:

```bash
git diff --name-only HEAD
git log --oneline -5
git status
```

## Step 2 — Read Current Project State

Read `memory/project_state.md` from the project memory directory.

## Step 3 — Identify What Changed

From the git diff and the conversation, identify:
- Features/fixes shipped this session
- Decisions made (architecture, UX, naming)
- New user corrections or preferences expressed
- Open tasks left incomplete

## Step 4 — Update Memory

For each item identified in Step 3:

- **Shipped feature** → update `project_state.md`: move from "Próximos passos" to "Funcionalidades implementadas"; update CSS version if assets changed
- **New user preference/correction** → write a new `feedback_*.md` file (or update existing) in the memory directory
- **New architectural fact** → write or update a `project_*.md` file
- **Update `MEMORY.md` index** if new files were added

Do NOT write memory for: git history, debug traces, one-session investigation results.

## Step 5 — Bump CSS Version If Assets Changed

If `static/css/style.css` is in the git diff:
- Check current `?v=N` in `templates/base.html`
- Increment the patch number (0.0.X format for dev work)
- Update `project_css_versioning.md` with new version

## Step 6 — Output Wrap-Up Report

Fill and output this template:

```markdown
# Session Wrap-Up — [DATE]

## Summary
<!-- 2-3 sentences: what was worked on and the outcome -->

## Deliverables
<!-- Bullet list: file paths of shipped/changed items -->

## Decisions
<!-- Key decisions made this session with one-line rationale each -->

## Open Tasks
<!-- Numbered priority list — what should be done next -->

## Risks
<!-- Anything fragile, untested, or that could break -->

## Files Modified
<!-- Output of git diff --name-only HEAD -->

## Context To Preserve
<!-- Any insight that future sessions should know; confirm it's in memory -->

## Recommended Next Action
<!-- Single specific task to start next session -->
```

## Step 7 — Suggest Commit If Needed

If there are uncommitted changes that represent stable work, suggest a commit message. Do NOT commit automatically — wait for user confirmation.
