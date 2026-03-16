---
description: Spec-First Development - update spec.md first, then tests, then implementation code
---

# Spec-First Development Workflow

When adding a new capability or making a significant change, follow this order strictly:

## Step 1: Update the Spec

Before writing any code, update `app_spec.md` to describe the new behavior:
- What the feature does from the user's perspective
- Any new API endpoints, data models, or UI components
- Edge cases and error handling

## Step 2: Add Features to feature_list.json

Add new entries to `feature_list.json` for the new capability:
- Give each a unique `id` (next available number)
- Write concrete test steps
- Set `"passes": false`
- Set appropriate priority

**NEVER modify existing feature entries** — only add new ones.

## Step 3: Write/Update Tests (if applicable)

If the project has automated tests (Playwright, Jest, etc.):
- Write the test first, before the implementation
- Run the test to confirm it fails (proves the test is meaningful)

## Step 4: Implement

Now write the code to make the tests pass:
- Follow existing patterns
- One feature at a time
- Test after each change

## Step 5: Verify & Commit

- Confirm the new feature passes its test steps
- Confirm existing features still work (no regressions)
- Update `feature_list.json` to mark new features as passing
- Commit with a clear message
