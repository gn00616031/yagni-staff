Read `@task_plan.md` in the current project and launch the automated Handoff-Driven Convergence Loop:

## Core Principles (Token & State Isolation)
- The main conversation must NEVER read, edit source code, or run verification commands directly. Delegate all code execution and auditing to subagents.
- **Branch Safety (`feature/` prefix)**: Never execute tasks or commit on `main`, `master`, or `develop`. Feature branches must use `feature/`.
- **One Task, One Target-Scoped Commit**: Stage and commit ONLY the task's `Target` files after convergence. Strictly NEVER run `git add -A` and NEVER commit `task_plan.md` or temporary scripts.
- **Shared Blackboard (`## Active Task Handoff`)**: Orchestrator manages `## Active Task Handoff` in `task_plan.md` to pass `Locked (Do NOT Regress)` and `Open Blockers` between isolated `yagni-worker` and `diff-reviewer` runs. Clear this section on commit or halt.

## Pre-Flight Check (Git Branch Safety)
1. Run `git branch --show-current`.
2. If on `main`, `master`, or `develop`, extract `Recommended Branch` from `task_plan.md` (normalizing to `feature/<slug>`) and run `git checkout -b <branch-name>`.
3. Ensure the working tree is clean (aside from `task_plan.md`) before entering the loop.

## Automated Convergence Loop
Repeat until all items in `task_plan.md` are marked complete (`- [x]`) or a circuit breaker trips:

1. **Find Next Task**:
   - Scan `task_plan.md` for the first unchecked task (`- [ ]`).
   - Record its `Target` files, `Structural Budget`, and initialize `round = 1` (max `3` rounds) and `prev_blocker_count = null`.
   - Ensure no stale `## Active Task Handoff` section exists in `task_plan.md`.
   - **If no unchecked tasks remain**: proceed to **Phase 5 (Branch-Level Cold-Eyes PR Audit)** before terminating.

2. **Phase 1: Initial Worker Implementation (`yagni-worker`)**:
   - Delegate to `yagni-worker` in Initial Mode with the task's `Target`, `References`, `Acceptance Criteria`, `Verification`, and `Structural Budget`.
   - **If `yagni-worker` returns `WORKER_FAILURE` (1x Auto-Retry)**:
     - Log `- [<Task> - Init] WORKER_FAIL: <Error> -> Auto-retrying in-place (1/1).` under `## Execution & Review Log` in `task_plan.md`.
     - Do NOT stash or reset. Delegate 1 recovery attempt to `yagni-worker` with `<Error>` to fix in-place and re-run `Verification`.
     - If retry succeeds -> **Phase 2**. If retry fails -> log halt, stash (`git stash push -u -m "failed-task-backup" -- ':!task_plan.md'`), halt loop, and report to user.

3. **Phase 2: Explain-Before-Audit Convergence Gate (`round = 1..3`)**:
   - Delegate to `diff-reviewer` to read `task_plan.md` (including `## Active Task Handoff` if present), explain the diff, verify `Locked` items, and audit blockers.
   - **If `REVIEW_PASS` (`BLOCKER_COUNT == 0`)**:
     - Remove `## Active Task Handoff` from `task_plan.md`.
     - If `round > 1`, append `- [<Task> - Round <round>] AUDIT_PASS: Re-explained diff and verified 0 blockers.` under `## Execution & Review Log`.
     - Proceed directly to **Phase 4 (Commit & Advance)**.
   - **If `REVIEW_FAIL`**:
     - Append `- [<Task> - Round <round>] AUDIT_FAIL (<BLOCKER_COUNT> blockers): <Concise Blockers> -> Patching in-place.` under `## Execution & Review Log`.
     - **Monotonic & Circuit Breaker Check**:
       - Trip if: `round == 3`, OR (`round > 1` AND `BLOCKER_COUNT >= prev_blocker_count`), OR an identical blocker repeats from the previous round.
       - If tripped: log halt under `## Execution & Review Log`, remove `## Active Task Handoff`, stash (`git stash push -u -m "convergence-failed-backup" -- ':!task_plan.md'`), halt loop, and report to user.
     - Otherwise, update `prev_blocker_count = BLOCKER_COUNT`, write/update `## Active Task Handoff` in `task_plan.md` (promoting `NEWLY_LOCKED` into `Locked (Do NOT Regress)` and listing `OPEN_BLOCKERS`), and proceed to **Phase 3**.

4. **Phase 3: In-Place Patching (`yagni-worker` PATCH-ONLY Mode)**:
   - **Do NOT reset or wipe `Target` files.**
   - Delegate to `yagni-worker` in **PATCH-ONLY mode**, instructing it to read `## Active Task Handoff` in `task_plan.md`, fix ONLY `Open Blockers`, preserve all `Locked` items, add a test case for any logic/edge-case bug fix, and re-run `Verification` until Green.
   - If `WORKER_SUCCESS`: increment `round` (`round = round + 1`) and **loop back to Phase 2**.
   - **If `WORKER_FAILURE` (1x Auto-Retry)**:
     - Log `- [<Task> - Round <round> Patch] WORKER_FAIL: <Error> -> Auto-retrying in-place (1/1).` under `## Execution & Review Log`.
     - Do NOT stash or reset. Delegate 1 recovery attempt to `yagni-worker` in PATCH-ONLY mode with `<Error>`.
     - If retry succeeds -> increment `round` and **loop back to Phase 2**.
     - If retry fails -> log halt, remove `## Active Task Handoff`, stash (`git stash push -u -m "patch-failed-backup" -- ':!task_plan.md'`), halt loop, and report to user.

5. **Phase 4: Mark Complete, Target-Scoped Auto-Commit & Advance**:
   - Mark the task complete (`- [x]`) in `task_plan.md` and ensure `## Active Task Handoff` is cleared.
   - Stage ONLY the current task's `Target` files and commit:
     ```bash
     git add -- <Target_Files> && git commit -m "feat(yagni): complete $(git branch --show-current) task"
     ```
   - Output `"[Progress] Task converged in <round> round(s) and committed"` and **loop back to Step 1**.

6. **Phase 5: Branch-Level Cold-Eyes PR Audit (Zero-Memory Final Gate)**:
   - Triggered once all tasks are `- [x]`.
   - Delegate to `cold-eyes-reviewer` with **zero prior context** (do NOT pass task history or `task_plan.md` content).
   - Append the returned findings under `## Cold-Eyes PR Audit` in `task_plan.md` (separating `Critical Blockers` and `Macro YAGNI Suggestions`).
   - Output the final completion summary highlighting any `Critical Blockers` or `Macro YAGNI Suggestions` for human review, then terminate.
