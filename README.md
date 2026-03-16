# Long-Running Agents for Windsurf

A harness for using Windsurf (Cascade) to reliably build complex systems across multiple chat sessions, adapted from [Anthropic's "Effective Harnesses for Long-Running Agents"](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).

## The Problem

When building complex systems with AI coding agents, two failure modes dominate:

1. **One-shotting**: The agent tries to build everything at once, runs out of context mid-implementation, and leaves a broken, undocumented mess for the next session.
2. **Premature completion**: After some features are built, a later session sees progress and declares the job done.

## The Solution

A **two-phase workflow** that mirrors how effective human engineering teams work:

### Phase 1: Initialize (`/init-project`)
The first Windsurf session sets up the foundation:
- **`app_spec.md`** — Your project specification (you write this)
- **`feature_list.json`** — Comprehensive feature list with test steps, all starting as `"passes": false`
- **`init.sh`** — Script to set up and run the dev environment
- **`claude-progress.txt`** — Session log tracking what each session accomplished
- **Git repo** — Initialized with the first commit

### Phase 2: Continue (`/continue`)
Every subsequent Windsurf session follows a disciplined routine:
1. Read `claude-progress.txt` and recent git log to understand current state
2. Run `init.sh` to start the dev environment
3. Verify existing features still work (catch regressions)
4. Pick the **next** failing feature from `feature_list.json`
5. Implement and test **one feature** thoroughly
6. Commit with descriptive message, update progress file
7. Leave the codebase in a clean, mergeable state

### Phase 3: Verify (`/verify`)
Dedicated verification sessions that:
1. Run all tests end-to-end
2. Check for regressions
3. Update feature_list.json pass/fail status accurately

## Quick Start

### 1. Write your app spec
Create `app_spec.md` in your project root describing what you want to build. Be detailed — this is the foundation for all feature decomposition. See `templates/app_spec.example.md` for reference.

### 2. First session — Initialize
Open Windsurf and type:
```
/init-project
```
This triggers the initializer workflow. Cascade will:
- Read your `app_spec.md`
- Generate a comprehensive `feature_list.json`
- Create `init.sh`, project structure, and initial git commit

### 3. Subsequent sessions — Continue
Each new Windsurf chat, type:
```
/continue
```
Cascade will pick up where the last session left off, implement the next feature, test it, and leave everything clean.

### 4. Verification sessions
Periodically run:
```
/verify
```
To have Cascade do a thorough end-to-end check of all features.

## Key Principles

- **Incremental progress** — One feature per session, fully tested before moving on
- **Structured artifacts** — `feature_list.json` is the source of truth; never delete or edit feature descriptions, only flip `passes` from `false` to `true`
- **Git discipline** — Commit after every feature, descriptive messages, ability to revert
- **Clean handoffs** — Every session ends with updated `claude-progress.txt` and a clean codebase
- **Test before build** — Each session verifies existing features work before starting new ones

## File Structure

```
your-project/
├── .windsurf/
│   └── workflows/
│       ├── init-project.md    # Initializer workflow
│       ├── continue.md        # Coding session workflow
│       └── verify.md          # Verification workflow
├── .windsurfrules             # Global rules for agent discipline
├── app_spec.md                # Your project specification
├── feature_list.json          # Auto-generated feature tracking (JSON)
├── init.sh                    # Dev environment setup script
├── claude-progress.txt        # Cross-session progress log
└── [your application code]
```

## Adapting to Your Project

The workflows and rules in this repo are designed to be **copied into any project**. Just:

1. Copy `.windsurf/workflows/` and `.windsurfrules` into your project
2. Write your `app_spec.md`
3. Start with `/init-project`

The approach works for any tech stack — web apps, APIs, CLI tools, libraries, etc.
