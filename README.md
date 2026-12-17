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
   - Translates requirements into a minimal `task_plan.md` with **coarse vertical-slice task granularity** (1–2 cohesive tasks by default to avoid cold-start overhead) and an explicit **Dual-Mode `Original Spec`** field (spec file path or verbatim ad-hoc prompt—never blank or `N/A`).
   - `yagni-reviewer` cross-checks `task_plan.md` verbatim against the original spec to prune YAGNI bloat and unrequested eager rejections before any code is written.
2. **Step 0: Pre-Flight Branch Protection** (`yagni-orchestrator`)
   - Automatically branches off `main`, `master`, or `develop` into `feat/<slug>` so branch-level PR diffs are never empty.
3. **Phase 1: Isolated Worker Execution** (`yagni-worker` / `yagni-runner`)
   - Executes one unchecked task at a time in an isolated context with a **single-pass clean implementation** (no extra post-green prune-and-retest cycle), modified-files-only **Auto Format**, and concise status output (`<= 5` lines on success).
   - On `STATUS: WORKER_FAILURE`, automatically records blockers in `## Active Task Handoff` and runs up to 2 clean `PATCH-ONLY` self-repair retries while preserving locked behaviors.
4. **Phase 2: Target-Scoped Git Commit** (`yagni-orchestrator`)
   - Stages strictly the task's `Target` and test files, commits cleanly, updates `task_plan.md`, and advances to the next task.
5. **Phase 3: Branch-Level Cold-Eyes PR Audit** (`cold-eyes-reviewer`)
   - Runs **blind to `task_plan.md`, commit messages, and planning history**, auditing only **`Original Spec` + filtered `git diff <base>...HEAD`** (excluding lockfiles and minified files) with on-demand `Read`/`Grep` of callers and surrounding code.
   - Outputs a clean **3-field verdict** (eliminating middle-tier classification hesitation):
     - **`BLOCKERS`** (`[spec]`, `[test]`, `[bug]`): All confirmed functional/non-functional spec violations, test-integrity cheating, deterministic defects on realistic/common inputs or target runtimes, and over-inlined `CC > 10` monoliths. Fixed to zero across all passes via **Single-Batch Remediation (`1 Pass = 1 Worker`)**.
     - **`ADVISORY`** (**Piggyback-Only**): Macro YAGNI simplifications, micro-optimizations, readability polish, and low-impact edge-case pedantry. Never triggers a remediation pass on its own (`0 BLOCKERS` converges immediately); high-value items may be piggybacked when a Worker is already spawned for `BLOCKERS`.
     - **`SPEC_AMBIGUITIES`** (non-blocking): Inherent spec ambiguities or suggestions deviating from explicit spec text, surfaced strictly for human decision.
   - Tracks `BLOCKERS` by **repro-trigger fingerprints** (`[file:symbol] <issue_type> | trigger: <minimal repro input>`) and separates true regressions from incomplete fixes:
     - **0-Token Tree-Hash Check**: Halts immediately if `git rev-parse HEAD^{tree}` repeats a prior pass (exact oscillation).
     - **Regression (`HALT`)**: Halts when a previously recorded `trigger` reproduces on current `HEAD` or a remediation commit is reverted.
     - **Incomplete Fix (`REOPENED(k)`)**: When the same `[file:symbol] <issue_type>` reappears with a **new** `trigger`, carries all prior triggers into that pass's consolidated remediation task instead of halting prematurely; halts only if the same fingerprint reaches **`REOPENED(2)`**.
     - **Safety Ceiling**: Hard stop at Pass 5.
   - **Spec-General Remediation**: Spawned tasks must state the general rule from `Original Spec` (turning reviewer triggers into regression tests alongside broader boundary cases), and when an input is valid per spec, fix the underlying behavior rather than merely refining an error message.

---

## Core Guardrails

| Guardrail | Rule |
| :--- | :--- |
| **Zero Trivial Wrappers & `CC <= 10` Ceiling** | Forbids 1–5 line pass-through wrappers and single-implementation abstractions, while explicitly allowing cohesive phase-level helpers so functions never bloat past ~10 decision branches (`CC > 10`). |
| **Spec Violation Precedence (`[spec]` `BLOCKERS`)** | Violating ANY explicit requirement in `Original Spec`—functional contracts OR non-functional constraints (memory caps, arbitrarily large/streaming inputs, complexity bounds, resource cleanup)—is ALWAYS a `[spec]` BLOCKER, even if small inputs pass without crashing. |
| **Minimal Intervention (Spec-Fidelity)** | **External contracts**: strict minimal intervention—never transform untouched fields or invent eager rejections for valid inputs. **Security & crash-safety**: proactive defense allowed as long as valid-input outputs remain unchanged. |
| **Literal Spec Precedence (`SPEC_AMBIGUITIES`)** | When code follows the `Original Spec` literally, suggestions requiring deviation from explicit spec text or resolving inherent spec ambiguities are forbidden from `BLOCKERS` and routed to non-blocking `SPEC_AMBIGUITIES`. |
| **Anti-Hallucination & Signal Gate** | Enforces spec-mandated scale, memory, and performance limits as `[spec]` BLOCKERS. Returning `None` for `BLOCKERS` is expected when no real defects remain; unrequested extreme loads, speculative failures, micro-optimizations, and low-impact edge-case pedantry never escalate into `BLOCKERS`. |
| **Test Integrity (`[test]` `BLOCKERS`)** | Audits test diffs and branches in Phase 3 Cold-Eyes; weakened assertions, deleted/skipped tests, mocked-away core logic, or hardcoded test-specific bypasses are flagged as `[test]` BLOCKERS. |
| **Repro-Based Convergence & Piggyback `ADVISORY`** | Fixes all `BLOCKERS` to zero across passes (`1 Pass = 1 Worker`), distinguishes `Regression` (`HALT`) from `Incomplete Fix` (`REOPENED(k)` up to `REOPENED(2)`) via repro-trigger fingerprints, and converges immediately on `0 BLOCKERS` without spawning passes for `ADVISORY`. |
| **Strict Role Boundaries** | `yagni-planner` stops after writing `task_plan.md`; `yagni-worker` / `yagni-runner` never checks off tasks or runs `git commit`; `yagni-orchestrator` never writes feature code directly. |

---

## Platform Layout

| Platform | Location | Components |
| :--- | :--- | :--- |
| **Claude Code** | `claude/commands/`, `claude/agents/` | Commands: `yagni-planner`, `yagni-reviewer`, `yagni-orchestrator`<br>Agents: `yagni-worker` (`model: sonnet`), `cold-eyes-reviewer` (`model: opus`) |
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
