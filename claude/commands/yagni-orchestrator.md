Read `@task_plan.md` in the current project and launch the automated self-healing execution loop:

## Core Principles (Token & State Isolation)
- The main conversation must NEVER read, edit source code, or run verification commands directly. All execution must be delegated to subagents.
- **Branch Safety (`feature/` prefix)**: Never execute tasks or commit automatically on protected branches (`main`, `master`, `develop`). Feature branches must use the `feature/` prefix.
- **One Task, One Target-Scoped Commit**: Stage and commit ONLY the task's designated `Target` files immediately after review passes. Strictly NEVER run `git add -A` and NEVER commit `task_plan.md` or temporary verification scripts.
- **Bounded Auto-Remediation**: Do NOT halt on the first `REVIEW_FAIL` or `WORKER_FAILURE`. Automatically diagnose the failure reason, determine the simplest First-Principles fix, retry up to **2 times** per task (3 total attempts), and record every auto-remediation in `task_plan.md`.

## Pre-Flight Check (Git Branch Safety)
Before starting the execution loop, ensure a safe and clean development branch:
1. Run `git branch --show-current` to inspect the active branch.
2. Branch Isolation:
   - If currently on a protected branch (`main`, `master`, or `develop`):
     - Extract `Recommended Branch` from `task_plan.md` (ensuring it starts with `feature/`, e.g., `feature/yagni-impl`; if missing or using `feat/`, normalize it to `feature/<slug>`).
     - Run `git checkout -b <branch-name>` to create and switch to the new branch.
   - If already on a non-protected feature branch, continue using it.
3. Ensure the working tree is clean (aside from `task_plan.md`) before entering the loop.

## Automated Self-Healing Execution Loop
Repeat the following steps until all items in `task_plan.md` are marked complete (`- [x]`) or a circuit breaker trips:

1. **Find Next Task**:
   - Scan `task_plan.md` for the first unchecked task (`- [ ]`).
   - Record its exact `Target` file paths, the plan's `Structural Budget`, and initialize `attempt = 1` (max `3` attempts).
   - If no unchecked tasks remain, output a final summary and terminate.

2. **Phase 1: Worker Implementation (With Remediation Context if `attempt > 1`)**:
   - If `attempt > 1`:
     - Reset dirty changes (`git checkout -- <Target_Files>` and remove untracked temp files while preserving `task_plan.md`) so `yagni-worker` starts clean without prior bloat.
     - Pass `LAST_FAILURE_REASON` and the chosen simplest remediation strategy into the prompt for `yagni-worker`.
   - Extract the task's `Target`, `References`, `Acceptance Criteria`, `Verification`, and top-level `Structural Budget`, and delegate to the `yagni-worker` subagent.
   - If `yagni-worker` returns `WORKER_FAILURE`:
     - Log `- [Attempt <attempt>/3] WORKER_FAIL on <Task>: <Error> -> Auto-remediating via: <Simplest Fix Strategy>` under `## Execution & Review Log` in `task_plan.md`.
     - If `attempt < 3`: increment `attempt` and **continue to next retry** (Step 2).
     - If `attempt == 3`: stash dirty changes (`git stash push -u -m "failed-task-backup" -- ':!task_plan.md'`), halt loop, and report error details to the user.

3. **Phase 2: Independent Diff Review**:
   - Upon `WORKER_SUCCESS`, delegate to the `diff-reviewer` subagent to audit current uncommitted changes (`git status -s` and `git diff HEAD`) against `Target`, `Acceptance Criteria`, and `Structural Budget`.
   - If `diff-reviewer` returns `REVIEW_FAIL`:
     - Do NOT check off the task. Extract the exact `REASON` and formulate the simplest First-Principles fix strategy (`LAST_FAILURE_REASON`).
     - Append `- [Attempt <attempt>/3] REVIEW_FAIL on <Task>: <REASON> -> Auto-remediating via: <Simplest Fix Strategy>` under `## Execution & Review Log` in `task_plan.md`.
     - If `attempt < 3`: increment `attempt` and **automatically loop back to Step 2** without stopping.
     - If `attempt == 3`: safely stash non-compliant code changes (`git stash push -u -m "review-failed-backup" -- ':!task_plan.md'`), halt the loop, and output the specific review failure reasons.

4. **Phase 3: Log Resolution, Mark Complete, Target-Scoped Auto-Commit & Advance**:
   - Upon `REVIEW_PASS`:
     - Mark the task as completed (`- [x]`) in `task_plan.md`. If `attempt > 1`, append `- [Attempt <attempt>/3] RESOLVED: Passed review after auto-remediation.` under `## Execution & Review Log`.
     - Stage ONLY the current task's designated `Target` files and commit:
       ```bash
       git add -- <Target_Files> && git commit -m "feat(yagni): complete $(git branch --show-current) task"
       ```
     - Output `"[Progress] Task verified and committed (Attempt <attempt>/3)"` and **loop back to Step 1**.
