---
description: Apply root cause tracing debugging discipline - trace problems backward through call chain, fix source not symptoms, never give up on complex issues.
---

# Root Cause Tracing Workflow

When debugging a problem, follow this systematic approach instead of guessing.

## Step 1: Reproduce the Problem

Before fixing anything:
- Reproduce the exact error or incorrect behavior
- Note the exact error message, stack trace, or unexpected output
- Identify the **specific file and line** where the symptom appears

## Step 2: Trace Backward

Starting from the symptom, trace backward through the call chain:

1. **Read the error location** — understand what the code is doing at the point of failure
2. **Find the caller** — who calls this function? What data does it pass?
3. **Check the data** — is the input data correct? Add logging if needed
4. **Go one level up** — repeat until you find where correct data becomes incorrect

Use `grep` and code search to trace callers. Add temporary `console.log` / `print` statements if needed.

## Step 3: Identify the Root Cause

The root cause is the **earliest point** in the chain where things go wrong:
- Wrong data being passed to a function
- Missing validation
- Race condition
- Incorrect assumption about API behavior
- Off-by-one error

**The root cause is NOT the symptom.** If a function crashes because it received `null`, the root cause is wherever `null` was introduced — not the crash itself.

## Step 4: Fix at the Source

- Fix the root cause, not the symptom
- Prefer minimal upstream fixes over downstream workarounds
- A single-line fix at the source is better than a 20-line workaround at the symptom

## Step 5: Verify the Fix

- Reproduce the original problem — confirm it's gone
- Check that related features still work
- Remove any temporary logging added during debugging
- Commit the fix with a message explaining what the root cause was

## Anti-Patterns to Avoid

- **Shotgun debugging** — changing random things hoping something works
- **Symptom suppression** — wrapping in try/catch without fixing the cause
- **Premature optimization** — rewriting large sections when a small fix suffices
- **Giving up** — if stuck, add more logging and trace deeper
