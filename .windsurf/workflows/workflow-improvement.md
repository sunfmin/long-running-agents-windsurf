---
description: Summarize conversation issues and blockers, then improve existing ThePlant workflows or create new ones with generalized learnings to prevent future problems.
---

# Workflow Improvement Workflow

Use this at the end of a session where you encountered friction, repeated mistakes,
or discovered better patterns.

## Step 1: Identify Issues

Review the current session and identify:
- **Repeated mistakes** — Things you had to fix multiple times
- **Friction points** — Steps that took too long or were confusing
- **Missing workflows** — Situations where a workflow would have helped
- **Outdated workflows** — Existing workflows that gave wrong or incomplete guidance

## Step 2: Generalize the Learning

For each issue, extract the **general principle** — not just the specific fix:
- Bad: "Add `--legacy-peer-deps` to npm install"
- Good: "When dependency conflicts occur, document the resolution in init.sh so future sessions don't hit the same issue"

## Step 3: Update or Create Workflows

For each generalized learning:

1. **Check existing workflows** — Does an existing workflow in `.windsurf/workflows/` cover this? If so, update it.
2. **Create a new workflow** — If no existing workflow covers it, create a new `.md` file in `.windsurf/workflows/`
3. **Update .windsurfrules** — If it's a universal principle, add it to `.windsurfrules`

Follow the workflow format:
```markdown
---
description: Short description of when to use this workflow
---

# Workflow Title

[Steps...]
```

## Step 4: Update Progress File

Add a note in `claude-progress.txt` about what workflows were improved and why.

## Step 5: Commit

```bash
git add .windsurf/
git add .windsurfrules
git commit -m "chore: improve workflows based on session learnings

- [list of changes]"
```
