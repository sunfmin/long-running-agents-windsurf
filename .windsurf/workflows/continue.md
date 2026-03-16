---
description: Continue working on a long-running project. Picks up where the last session left off, implements the next feature, tests it, and leaves the codebase clean. Use this for EVERY session after /init-project.
---

# Coding Agent Workflow — Incremental Progress Session

You are a coding agent continuing work on a long-running project.
Another agent (or a previous session) has already set up the project.
Your job is to make **incremental, reliable progress** — one feature at a time.

## Step 1: Get Your Bearings

// turbo
Run `pwd` to confirm your working directory.

// turbo
Read `claude-progress.txt` to understand what previous sessions accomplished.

// turbo
Read `feature_list.json` to see all features and their current pass/fail status.

// turbo
Run `git log --oneline -20` to see recent work.

## Step 2: Start the Development Environment

// turbo
Run `bash init.sh` (or read it first to understand what it does) to start the dev environment.

If `init.sh` doesn't exist or fails, check the project README or package.json for how to start the dev server. Fix `init.sh` if needed.

## Step 3: Verify Existing Features (Regression Check)

Before implementing anything new, **verify that existing passing features still work**.

- If the project is a web app, check that the app loads and basic functionality works
- If there are tests, run them
- If something is broken, **fix it first** before moving to new features

This is critical: do NOT start new work on top of a broken foundation.

## Step 4: Pick the Next Feature

From `feature_list.json`, find the **highest-priority feature** that has `"passes": false`.

- Work on features in order of priority (high → medium → low)
- Within the same priority, work in the order they appear in the file
- Pick **exactly ONE** feature to work on

Announce which feature you're working on:
> "Working on feature #[id]: [description]"

## Step 5: Implement the Feature

Implement the chosen feature. Follow these principles:

- **Write clean, production-quality code** — no shortcuts, no TODOs left behind
- **Follow existing code patterns** — match the style and architecture already in place
- **Keep changes focused** — only modify what's needed for this feature
- **Don't break other features** — if your change affects other code, verify it still works

## Step 6: Test the Feature Thoroughly

Test the feature using the steps defined in `feature_list.json`:

- Follow each test step literally
- For web apps, use browser preview or test commands to verify end-to-end
- Don't just check that the code compiles — verify the feature works **as a user would experience it**
- If a test step fails, fix the implementation and re-test

Only mark a feature as passing if ALL test steps pass.

## Step 7: Update `feature_list.json`

If the feature passes all tests, update its entry:
```json
"passes": true
```

**CRITICAL RULES:**
- NEVER remove or edit feature descriptions or test steps
- NEVER change a passing feature back to failing (unless it genuinely regressed)
- ONLY change the `"passes"` field from `false` to `true`

## Step 8: Commit Your Progress

```bash
git add -A
git commit -m "feat: [brief description of what was implemented]

- Implemented feature #[id]: [description]
- [any notable implementation details]
- Tests: [X] passing / [N] total"
```

Use descriptive commit messages. This helps future sessions understand the git history.

## Step 9: Repeat or Wrap Up

If you have **substantial context remaining** and the environment is stable, you may pick up another feature (go back to Step 4).

**Signs you should wrap up instead:**
- You've implemented 2-3 features already this session
- The next feature is complex and might not fit in remaining context
- You've encountered issues that need investigation

## Step 10: End-of-Session Cleanup

Before finishing, ALWAYS:

1. **Commit any uncommitted work**
2. **Update `claude-progress.txt`** — append a new session entry:
   ```
   ## Session N — [DATE]
   ### What was done:
   - Implemented feature #X: [description]
   - Fixed [any bugs]

   ### Current state:
   - Features passing: X / N
   - App status: [running/stable/has issues]
   - Next priority: Feature #Y — [description]

   ### Known issues:
   - [any issues or blockers]
   ```
3. **Ensure all tests still pass**
4. **Leave the codebase in a clean, mergeable state** — no half-implemented features, no debug code left in, no broken imports

The next session will run `/continue` again and pick up right where you left off.

---

**Remember:**
- Quality over speed. Every feature should work correctly.
- One feature at a time. Resist the urge to implement multiple features simultaneously.
- Clean handoffs. The next session starts with zero memory — your artifacts ARE the memory.
