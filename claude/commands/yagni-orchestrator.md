Read `@task_plan.md` in the current project and launch the automated Handoff-Driven Convergence Loop:

## Core Principles (Token & State Isolation)
- The main conversation must NEVER read, edit source code, or run verification commands directly. Delegate all code execution and auditing to subagents.
- **Branch Safety (`feature/` prefix)**: Never execute tasks or commit on `main`, `master`, or `develop`. Feature branches must use `feature/`.
- **One Task, One Target-Scoped Commit**: Stage and commit ONLY the task's `Target` files after convergence. Strictly NEVER run `git add -A` and NEVER commit `task_plan.md` or temporary scripts.
- **Shared Blackboard (`## Active Task Handoff`)**: Orchestrator manages `## Active Task Handoff` in `task_plan.md` to pass `Locked (Do NOT Regress)` and `Open Blockers` between isolated `yagni-worker` and `diff-reviewer` runs. Clear this section on commit or halt.
- **Fingerprint & Tree-Hash Cold-Eyes Convergence**: Track `cold_eyes_pass = 0` and maintain `## Cold-Eyes Convergence State` (`Seen Tree Hashes` + per-pass blocker fingerprints). Halt immediately on Tree Hash repeat (0-token cycle), adjacent fingerprint repeat (Deadlock), earlier fingerprint repeat (Oscillation), or Pass 5 safety ceiling.

## Pre-Flight Check (Git Branch Safety)
1. Run `git branch --show-current`.
2. If on `main`, `master`, or `develop`, extract `Recommended Branch` from `task_plan.md` (normalizing to `feature/<slug>`) and run `git checkout -b <branch-name>`.
3. Ensure the working tree is clean (aside from `task_plan.md`) before entering the loop. Initialize `cold_eyes_pass = 0`.

## Automated Convergence Loop
Repeat until all items in `task_plan.md` are marked complete (`- [x]`) and Phase 5 terminates, or a circuit breaker trips:

1. **Find Next Task**:
   - Scan `task_plan.md` for the first unchecked task (`- [ ]`).
   - Record its `Target` files, `Structural Budget`, and initialize `round = 1` (max `3` rounds) and `prev_blocker_count = null`.
   - Ensure no stale `## Active Task Handoff` section exists in `task_plan.md`.
   - **If no unchecked tasks remain**: proceed to **Phase 5 (Branch-Level Cold-Eyes PR Audit)**.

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

6. **Phase 5: Branch-Level Cold-Eyes PR Audit (3-Tier Severity, Deadlock & Oscillation Guarded)**:
   - **0-Token Tree-Hash Check**: Run `git rev-parse HEAD^{tree}` via Bash.
     - If this tree hash already exists in `Seen Tree Hashes` under `## Cold-Eyes Convergence State` in `task_plan.md`: log `- [Cold-Eyes] HALT: Git Tree Hash cycle detected (<hash>) -> Oscillation stopped.`, output summary for human review, and terminate immediately without invoking `cold-eyes-reviewer`.
     - Otherwise, record the hash in `Seen Tree Hashes` and increment `cold_eyes_pass = cold_eyes_pass + 1`.
   - Extract `<ORIGINAL_SPEC_PATH>` from the `Original Spec` field in `task_plan.md`, then delegate to `cold-eyes-reviewer` with **ONLY `<ORIGINAL_SPEC_PATH>` and zero prior context** (do NOT pass task history or `task_plan.md` content).
   - Record findings under `## Cold-Eyes PR Audit (Pass <cold_eyes_pass>)` in `task_plan.md`, and record all `[file:symbol] <issue_type>` fingerprints from BOTH `CRITICAL_BLOCKERS` and `MEDIUM_RISKS` under `## Cold-Eyes Convergence State`.
   - **Convergence & Circuit Breaker Decision**:
     - If `CRITICAL_BLOCKERS` is `None` AND `MEDIUM_RISKS` is `None` AND (`cold_eyes_pass >= 2` OR `MACRO_YAGNI_SUGGESTIONS` is `None`):
       - Remove `## Cold-Eyes Convergence State`, log `- [Cold-Eyes Pass <cold_eyes_pass>] Converged with 0 Critical/Medium Risks -> Completed.`, output final summary (noting any advisory suggestions), and terminate cleanly.
     - **Deadlock / Oscillation / Ceiling Check** (when `CRITICAL_BLOCKERS` or `MEDIUM_RISKS` exist):
       - **Deadlock**: Any current Critical/Medium fingerprint semantically matches a fingerprint from `Pass <cold_eyes_pass - 1>`.
       - **Oscillation**: Any current Critical/Medium fingerprint semantically matches a fingerprint from `Pass 1 .. <cold_eyes_pass - 2>`.
       - **Safety Ceiling**: `cold_eyes_pass >= 5`.
       - If ANY of the above triggers: log `- [Cold-Eyes Pass <cold_eyes_pass>] HALT: <Deadlock 5 Ceiling Oscillation Pass |> detected on <fingerprints>.`, output summary for human review, and terminate without spawning further tasks.
     - **Auto-Remediation Spawn**:
       - If `cold_eyes_pass == 1`: append new unchecked `- [ ]` tasks for all `CRITICAL_BLOCKERS`, `MEDIUM_RISKS`, and high-value `MACRO_YAGNI_SUGGESTIONS` (with explicit `Target`, `Acceptance Criteria`, `Verification`).
       - If `cold_eyes_pass` is `2..4`: append new unchecked `- [ ]` tasks ONLY for `CRITICAL_BLOCKERS` and `MEDIUM_RISKS` (ignore `MACRO_YAGNI_SUGGESTIONS`).
       - Log `- [Cold-Eyes Pass <cold_eyes_pass>] Spawned <N> remediation task(s) -> Looping back to Step 1.` and **loop back to Step 1**.

## Fast-Path Commit Rule (Risk-Tiered Routing)
- After Phase 1 (`WORKER_SUCCESS`):
  - If the current task is tagged `Risk: Low` in `task_plan.md` **AND** succeeded on the first attempt (no `WORKER_FAILURE` auto-retry triggered): **skip Phase 2 (`diff-reviewer`)** and proceed directly to **Phase 4 (Target-Scoped Git Commit)**, deferring holistic audit to Phase 5 Cold-Eyes.
  - If the task is tagged `Risk: High` (or untagged), **OR** triggered a `WORKER_FAILURE` retry: execute the full **Phase 2 Explain-Before-Audit** convergence loop.

## Cold-Eyes Spec-Fidelity Input Rule (Phase 5)
- When invoking Phase 5 Cold-Eyes PR Audit, pass the **original spec / requirement file path (or verbatim requirement text)** ONLY—still strictly **forbid** passing or reading `task_plan.md`, commit messages, or planning logs.
- Cold-Eyes must audit `Original Spec + git diff` to catch unrequested transformations, eager over-rejections, and contract mismatches as `CRITICAL_BLOCKERS`.
