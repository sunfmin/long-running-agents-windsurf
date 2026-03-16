---
description: AI Self-Correction Loop - A universal pattern where AI owns the full feedback loop writing automated checks first, implementing to satisfy them, and iterating until all validations pass.
---

# Self-Correction Loop Workflow

Use this pattern when implementing a feature that has clear success criteria.
Instead of "implement and hope it works," own the full feedback loop.

## Step 1: Define Success Criteria

Before writing any implementation code, define what "done" looks like:
- List the concrete, testable conditions that must be true
- These can come from `feature_list.json` test steps, or be derived from the task

Example:
```
Success criteria for "User signup":
1. POST /api/auth/signup returns 201 with valid data
2. POST /api/auth/signup returns 400 with missing email
3. Password is hashed in database (not plaintext)
4. Duplicate email returns 409
5. Signup page form submits and redirects to dashboard
```

## Step 2: Write Automated Checks (if possible)

Write quick validation scripts or test commands:
- `curl` commands for API endpoints
- Simple test scripts
- Browser automation checks
- Database queries to verify state

If the project has a test framework, write proper test cases.

## Step 3: Run Checks — Confirm They Fail

Run your checks before implementing. They should fail.
This proves the checks are meaningful and not vacuously true.

## Step 4: Implement

Write the implementation code to satisfy the checks.

## Step 5: Run Checks — Iterate Until They Pass

Run all checks. For each failure:
1. Read the error carefully
2. Identify what's wrong
3. Fix it
4. Re-run ALL checks (not just the one that failed)

Repeat until all checks pass. **Do not skip this loop.**

## Step 6: Manual Verification

Even after automated checks pass, do a quick manual check:
- For web apps: actually look at it in the browser
- For APIs: make a real request and inspect the response
- For CLI tools: run the actual command

## Step 7: Commit

Only commit when all automated AND manual checks pass.
Update `feature_list.json` if applicable.
