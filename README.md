<p align="center">
  <img src="assets/logo.svg" alt="yagni-staff logo" width="120" />
</p>

# yagni-staff

A multi-platform, subtractive AI agent workflow and skill suite built around **First-Principles YAGNI**, **Spec-Fidelity**, and a **3-phase closed-loop convergence pipeline**.

Supports **Claude Code**, **Google Antigravity**, **Codex CLI**, and **Cursor**.

---

## Architecture: Streamlined 3-Phase Closed Loop

Instead of paying redundant token overhead on per-task diff reviews that inherit planner bias, `yagni-staff` runs a lean execution loop anchored by a blind branch-level PR audit:

1. **Plan & Pre-Execution Audit** (`yagni-planner` -> `yagni-reviewer`)
   - Translates requirements into a minimal `task_plan.md` with an explicit **Dual-Mode `Original Spec`** field (spec file path or verbatim ad-hoc prompt—never blank or `N/A`).
   - `yagni-reviewer` cross-checks `task_plan.md` verbatim against the original spec to prune YAGNI bloat and unrequested eager rejections before any code is written.
2. **Step 0: Pre-Flight Branch Protection** (`yagni-orchestrator`)
   - Automatically branches off `main`, `master`, or `develop` into `feat/<slug>` so branch-level PR diffs are never empty.
3. **Phase 1: Isolated Worker Execution** (`yagni-worker` / `yagni-runner`)
   - Executes one unchecked task at a time in an isolated context, enforcing a **20% Write-Then-Prune pass** and modified-files-only **Auto Format**.
   - On `STATUS: WORKER_FAILURE`, automatically records blockers in `## Active Task Handoff` and runs up to 2 clean `PATCH-ONLY` self-repair retries while preserving locked behaviors.
4. **Phase 2: Target-Scoped Git Commit** (`yagni-orchestrator`)
   - Stages strictly the task's `Target` and test files, commits cleanly, updates `task_plan.md`, and advances to the next task.
5. **Phase 3: Branch-Level Cold-Eyes PR Audit** (`cold-eyes-reviewer`)
   - Runs **blind to `task_plan.md`, commit messages, and planning history**, auditing only **`Original Spec` + `git diff <base>...HEAD`** with on-demand `Read`/`Grep` of callers and surrounding code.
   - Outputs 3-tier severity findings (`CRITICAL_BLOCKERS`, `MEDIUM_RISKS`, `MACRO_YAGNI_SUGGESTIONS`) and spawns remediation tasks until converged.
   - Protected against infinite loops by **0-token Git Tree-Hash cycle detection**, **blocker-fingerprint Deadlock & Oscillation detection**, and a **Pass 5 safety ceiling**.

---

## Core Guardrails

| Guardrail | Rule |
| :--- | :--- |
| **Zero Trivial Wrappers & `CC <= 10` Ceiling** | Forbids 1–5 line pass-through wrappers and single-implementation abstractions, while explicitly allowing cohesive phase-level helpers so functions never bloat past ~10 decision branches (`CC > 10`). |
| **Minimal Intervention (Spec-Fidelity)** | **External contracts**: strict minimal intervention—never transform untouched fields or invent eager rejections for valid inputs. **Security & crash-safety**: proactive defense allowed as long as valid-input outputs remain unchanged. |
| **Test Integrity (Anti-Cheating)** | Audits test diffs and branches in Phase 3 Cold-Eyes; weakened assertions, deleted/skipped tests, mocked-away core logic, or hardcoded test-specific bypasses are flagged as `CRITICAL_BLOCKERS`. |
| **Strict Role Boundaries** | `yagni-planner` stops after writing `task_plan.md`; `yagni-worker` / `yagni-runner` never checks off tasks or runs `git commit`; `yagni-orchestrator` never writes feature code directly. |

---

## Platform Layout

| Platform | Location | Components |
| :--- | :--- | :--- |
| **Claude Code** | `claude/commands/`, `claude/agents/` | Commands: `yagni-planner`, `yagni-reviewer`, `yagni-orchestrator`<br>Agents (`model: opus`): `yagni-worker`, `cold-eyes-reviewer` |
| **Google Antigravity** | `antigravity/skills/` | `yagni-planner`, `yagni-reviewer`, `yagni-runner`, `yagni-orchestrator` |
| **Codex CLI** | `codex/skills/` | `yagni-planner`, `yagni-reviewer`, `yagni-runner`, `yagni-orchestrator` |
| **Cursor** | `cursor/skills/` | `yagni-planner`, `yagni-reviewer`, `yagni-runner`, `yagni-orchestrator` |

---

## Installation

### Option 1: Shell Installer

~~~~bash
curl -fsSL https://raw.githubusercontent.com/gn00616031/yagni-staff/main/install.sh | bash
~~~~

Or from a local clone:

~~~~bash
git clone https://github.com/gn00616031/yagni-staff.git
cd yagni-staff
./install.sh
~~~~

### Option 2: `npx skills`

~~~~bash
npx skills add gn00616031/yagni-staff
~~~~

---

## Quick Start

1. **Generate the plan**: invoke `yagni-planner` with a spec file path or direct prompt to generate `task_plan.md`.
2. **Audit the plan**: invoke `yagni-reviewer` to verify Spec-Fidelity and prune speculative bloat.
3. **Run the closed loop**: invoke `yagni-orchestrator` to execute tasks, commit cleanly, and converge through the Cold-Eyes PR Audit.
