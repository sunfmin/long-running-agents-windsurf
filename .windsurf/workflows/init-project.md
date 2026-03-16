---
description: Initialize a new long-running project. Sets up feature_list.json, init.sh, progress file, git repo, and project structure from app_spec.md. Use this for the FIRST session of a new complex project.
---

# Initializer Agent Workflow

You are the FIRST agent in a long-running development process spanning many Windsurf sessions.
Your job is to set up the foundation so that all future sessions can make reliable incremental progress.

## Step 1: Read the Project Specification

Read `app_spec.md` in the project root. This file contains the complete specification for what needs to be built. If it doesn't exist, ask the user to create one first — do NOT proceed without it.

// turbo
## Step 2: Understand the working directory

Run `pwd` and `ls -la` to understand the current project state.

## Step 3: Create `feature_list.json`

Based on `app_spec.md`, create a file called `feature_list.json` with **comprehensive end-to-end test cases**. This file is the **single source of truth** for what needs to be built.

**Format:**
```json
[
  {
    "id": 1,
    "category": "functional",
    "priority": "high",
    "description": "Brief description of the feature and what this test verifies",
    "steps": [
      "Step 1: Navigate to relevant page",
      "Step 2: Perform action",
      "Step 3: Verify expected result"
    ],
    "passes": false
  },
  {
    "id": 2,
    "category": "style",
    "priority": "medium",
    "description": "Brief description of UI/UX requirement",
    "steps": [
      "Step 1: Navigate to page",
      "Step 2: Take screenshot",
      "Step 3: Verify visual requirements"
    ],
    "passes": false
  }
]
```

**Requirements for feature_list.json:**
- Cover every feature mentioned in the spec exhaustively
- Use both "functional" and "style" categories
- Include "priority" field: "high", "medium", or "low"
- Order features by priority: fundamental/core features first
- ALL features start with `"passes": false`
- Mix of narrow tests (2-5 steps) and comprehensive tests (10+ steps)
- Each feature has a unique numeric `id`

**CRITICAL RULE:**
It is **CATASTROPHIC** to remove or edit feature descriptions in future sessions.
Features can ONLY be marked as passing (`"passes": false` → `"passes": true`).
Never remove features, never edit descriptions, never modify testing steps.

## Step 4: Create `init.sh`

Create a script called `init.sh` that future sessions can use to quickly set up and run the development environment:

1. Install required dependencies
2. Start necessary servers or services (in background)
3. Print helpful information about how to access the running application
4. Exit cleanly so the agent can continue working

Make it idempotent — safe to run multiple times.

```bash
#!/bin/bash
set -e
echo "=== Setting up development environment ==="
# ... install deps, start servers ...
echo "=== Environment ready ==="
```

## Step 5: Initialize Git

```bash
git init
git add -A
git commit -m "Initial setup: feature_list.json, init.sh, and project structure"
```

## Step 6: Create Project Structure

Set up the basic project structure based on `app_spec.md`. This typically includes:
- Directory structure for the chosen tech stack
- Package management files (package.json, requirements.txt, go.mod, etc.)
- Configuration files
- A minimal "hello world" that proves the stack works

## Step 7: Optional — Start Implementation

If you have time remaining, begin implementing the **highest-priority** features from `feature_list.json`:
- Work on **ONE feature at a time**
- Test thoroughly before marking `"passes": true`
- Commit progress with descriptive messages

## Step 8: End-of-Session Cleanup

Before finishing:

1. **Commit all work** with descriptive messages
2. **Create `claude-progress.txt`** with this format:
   ```
   # Project Progress Log

   ## Session 1 — [DATE]
   ### What was done:
   - Initialized project structure
   - Created feature_list.json with N features
   - Created init.sh
   - [any features implemented]

   ### Current state:
   - Features passing: X / N
   - App status: [running/broken/not started]
   - Next priority: [description of next feature to work on]

   ### Known issues:
   - [any issues encountered]
   ```
3. **Ensure feature_list.json is saved**
4. **Leave the environment in a clean, working state**

The next session will use `/continue` to pick up from here.
