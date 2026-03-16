---
description: Run a comprehensive verification session. Checks all features in feature_list.json, identifies regressions, and updates pass/fail status. Use this periodically to ensure quality.
---

# Verification Agent Workflow — Full Feature Audit

You are a QA/verification agent. Your job is to thoroughly test the current state of the application
and ensure `feature_list.json` accurately reflects what works and what doesn't.

## Step 1: Get Your Bearings

// turbo
Run `pwd` to confirm your working directory.

// turbo
Read `claude-progress.txt` to understand current project state.

// turbo
Read `feature_list.json` to see all features and their status.

// turbo
Run `git log --oneline -10` to see recent changes.

## Step 2: Start the Development Environment

// turbo
Run `bash init.sh` to start the dev environment.

Verify the application starts successfully. If it doesn't, note this as a critical issue.

## Step 3: Audit Passing Features (Regression Detection)

Go through EVERY feature in `feature_list.json` that has `"passes": true` and verify it still works:

- Follow the test steps defined for each feature
- For web apps, actually interact with the UI as a user would
- For APIs, make the actual requests and verify responses
- For CLI tools, run the actual commands

If a previously passing feature is now broken:
1. Change its status back to `"passes": false`
2. Note the regression in your findings
3. If the fix is simple (< 5 minutes), fix it immediately and re-verify

## Step 4: Spot-Check Failing Features

Check a sample of features marked as `"passes": false` to see if any were implemented but not marked as passing:

- If a feature actually works, update it to `"passes": true`
- This catches cases where a previous session implemented something but forgot to update the JSON

## Step 5: Generate Verification Report

Update `claude-progress.txt` with a verification entry:

```
## Verification Session — [DATE]
### Results:
- Total features: N
- Passing: X (previously Y)
- Regressions found: Z
- Newly passing (unmarked): W

### Regressions:
- Feature #A: [description] — [what broke and why]
- Feature #B: [description] — [what broke and why]

### Fixes applied:
- [any fixes made during this session]

### Recommendations:
- [priority issues to address in next /continue session]
```

## Step 6: Commit Updates

```bash
git add -A
git commit -m "verify: audit all features, update pass/fail status

- Passing: X / N
- Regressions found: Z
- Fixes applied: [brief list]"
```

---

**Remember:**
- Be honest about what works and what doesn't. Accurate status is more valuable than optimistic status.
- Don't implement new features in a verification session — focus on testing and accuracy.
- If you find critical regressions, prioritize noting them clearly so the next `/continue` session can fix them.
