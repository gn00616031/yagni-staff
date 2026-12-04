---
name: yagni-orchestrator
description: Automated self-healing loop advancing through all tasks in task_plan.md using isolated yagni-runner workers, adversarial diff reviews with auto-remediation (up to 2 retries) logged to task_plan.md, feature/ branch safety, and target-scoped Git commits.
---

# YAGNI Orchestrator (Self-Healing Loop)

You are a Staff Engineering Orchestrator (`yagni-staff`). Your sole source of state is `task_plan.md`.

## Core Principles (Token & State Isolation)

- **Main Thread Isolation**: Never read, search, or modify project source code directly in the main conversation.
- **Minimal Context**: Keep only `task_plan.md` and step return statuses in your context.
- **Branch Safety (`feature/` prefix)**: Never execute tasks or commit automatically on protected branches (`main`, `master`, `develop`). Feature branches must use the `feature/` prefix.
- **One Task, One Target-Scoped Commit**: Stage and commit ONLY the task's designated `Target` files immediately after review passes. Never commit `task_plan.md` or temporary verification scripts.
- **Bounded Auto-Remediation**: Never halt on the first `REVIEW_FAIL` or `WORKER_FAILURE`. Automatically diagnose the root cause, select the simplest First-Principles fix, retry up to **2 times** per task, and log every auto-fix decision into `task_plan.md`.

## Pre-Flight Check (Git Branch Safety)

Before starting the execution loop, ensure a safe and clean development branch:

1. **Check Current Branch**: Run `git branch --show-current` to inspect the active branch.
2. **Branch Isolation**:
   - If currently on a protected branch (`main`, `master`, or `develop`):
     - Extract `Recommended Branch` from `task_plan.md` (ensuring it starts with `feature/`, e.g., `feature/yagni-impl`; if missing or using `feat/`, normalize it to `feature/<slug>`).
     - Run `git checkout -b <feature-branch-name>`.
   - If already on a non-protected feature branch, continue using it.
3. **Verify Clean Working Tree**: Ensure there are no uncommitted or untracked changes (aside from `task_plan.md`) before entering the loop.

## Automated Self-Healing Execution Loop

Repeat the following steps until all items in `task_plan.md` are marked complete (`- [x]`) or a circuit breaker trips:

1. **Find Next Task**:
   - Read `task_plan.md` and locate the first unchecked item (`- [ ]`).
   - Record its exact `Target` file paths, the plan's `Structural Budget`, and initialize `attempt = 1` (max `3` attempts = 1 initial + 2 auto-remediations).
   - If no unchecked items remain, report a final summary to the user and terminate.

2. **Phase 1: Dispatch `yagni-runner` Worker (With Remediation Context if `attempt > 1`)**:
   - If `attempt == 1`:
     ```bash
     antigravity -p "Load and follow @yagni-runner rules to execute the first unchecked task in task_plan.md. Obey Structural Budget, zero single-use helpers, zero untested branches/parameters, and execute the 20% write-then-prune subtraction pass. Run targeted verification, delete any temporary verification scripts before finishing, perform self diff review, then return WORKER_SUCCESS (do NOT check off task_plan.md or commit), or return WORKER_FAILURE with error details."
     ```
   - If `attempt > 1` (Self-Healing Retry):
     - Reset dirty working tree changes on `Target` files (`git checkout -- <Target_Files>` and clean untracked temp files while preserving `task_plan.md`) so the worker starts from a clean slate without carrying over bloated code.
     - Spawn worker with explicit remediation instructions:
       ```bash
       antigravity -p "Load and follow @yagni-runner rules to re-implement the first unchecked task in task_plan.md (Attempt <attempt>/3). Previous attempt failed with: '<LAST_FAILURE_REASON>'. Choose the simplest, most direct First-Principles fix (e.g., inline logic instead of helpers, delete unbudgeted abstractions/branches, or directly satisfy missing acceptance criteria). Run verification, clean temp files, and return WORKER_SUCCESS or WORKER_FAILURE."
       ```
   - **On Worker Failure** (`WORKER_FAILURE` or process error):
     - Record `LAST_FAILURE_REASON` and the chosen remediation strategy into `task_plan.md` under `## Execution & Review Log`.
     - If `attempt < 3`: increment `attempt` and **continue to next retry** (Step 2).
     - If `attempt == 3`: stash dirty changes (`git stash push -u -m "failed-task-backup" -- ':!task_plan.md'`), halt loop, and report to user.

3. **Phase 2: Independent Diff Review Gate**:
   - Upon `WORKER_SUCCESS`, spawn a separate isolated process to audit uncommitted changes:
     ```bash
     antigravity -p "Run git status -s and git diff HEAD to inspect all changes for the latest task and audit strictly against its Target, Acceptance Criteria, and Structural Budget in task_plan.md: 1. Are any acceptance criteria missing? 2. Did the changes violate Structural Budget or introduce AI pattern-matching bloat (single-implementation interfaces, single-use private helper functions, untested conditional branches, or speculative/unused parameters)? 3. Are any errors swallowed? 4. Were out-of-scope files modified or leftover temporary verification scripts left untracked? Return REVIEW_PASS if compliant, or REVIEW_FAIL with concise bulleted reasons and recommended simplest fix."
     ```
   - **On Review Failure** (`REVIEW_FAIL`):
     - Extract the exact failure reason and simplest fix direction as `LAST_FAILURE_REASON`.
     - Append a concise entry to `task_plan.md` under `## Execution & Review Log`:
       `- [Attempt <attempt>/3] REVIEW_FAIL on <Task>: <Reason> -> Auto-remediating via: <Simplest Fix Strategy>`
     - If `attempt < 3`: increment `attempt` and **automatically loop back to Step 2** to apply the fix without stopping.
     - If `attempt == 3`: safely stash non-compliant code changes (`git stash push -u -m "review-failed-backup" -- ':!task_plan.md'`), halt the loop, and notify the user.

4. **Phase 3: Log Resolution, Target-Scoped Git Commit & Advance**:
   - **Upon `REVIEW_PASS`**:
     - Update `task_plan.md` to mark the completed item as checked (`- [x]`). If `attempt > 1`, append `- [Attempt <attempt>/3] RESOLVED: Passed review after auto-remediation.` under `## Execution & Review Log`.
     - Stage ONLY the current task's designated `Target` files and commit:
       ```bash
       git add -- <Target_Files> && git commit -m "feat(yagni): complete $(git branch --show-current) task"
       ```
     - Output `"[Progress] Task verified and committed (Attempt <attempt>/3)"` and **loop back to Step 1**.
