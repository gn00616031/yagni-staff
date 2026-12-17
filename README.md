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
   - Executes one unchecked task at a time in an isolated context with a **single-pass clean implementation** (no extra post-green prune-and-retest cycle) and modified-files-only **Auto Format**, and concise status output (<= 5 lines on success).
   - On `STATUS: WORKER_FAILURE`, automatically records blockers in `## Active Task Handoff` and runs up to 2 clean `PATCH-ONLY` self-repair retries while preserving locked behaviors.
4. **Phase 2: Target-Scoped Git Commit** (`yagni-orchestrator`)
   - Stages strictly the task's `Target` and test files, commits cleanly, updates `task_plan.md`, and advances to the next task.
5. **Phase 3: Branch-Level Cold-Eyes PR Audit** (`cold-eyes-reviewer`)
   - Runs **blind to `task_plan.md`, commit messages, and planning history**, auditing only **`Original Spec` + filtered `git diff <base>...HEAD`** (excluding lockfiles and minified files) with on-demand `Read`/`Grep` of callers and surrounding code.
   - Outputs 3-tier severity findings (`CRITICAL_BLOCKERS`, `MEDIUM_RISKS`, `MACRO_YAGNI_SUGGESTIONS`) plus non-blocking **`SPEC_AMBIGUITIES`** surfaced strictly for human decision.
   - Enforces **Spec Violation Precedence** (any violation of an explicit functional OR non-functional spec constraint—including memory caps, streaming/large-input requirements, complexity bounds, and resource cleanup—is ALWAYS `CRITICAL_BLOCKERS`, never downgraded to `MEDIUM_RISKS`), **Pass 2+ `Last Audit SHA` Attribution**, and **Single-Batch Remediation (`1 Pass = 1 Worker`)**:
     - **Pass 1**: Bundles all `CRITICAL_BLOCKERS`, `MEDIUM_RISKS`, and high-value `MACRO_YAGNI_SUGGESTIONS` into one consolidated remediation task and records `Last Audit SHA`.
     - **Pass 2+ (Critical + Remediation-Introduced Medium Gate)**: Checks each `MEDIUM_RISK` against `git diff <PREV_AUDIT_SHA>..HEAD -- <file>`. Any `MEDIUM_RISK` introduced in code modified during the previous remediation pass remains **blocking** alongside `CRITICAL_BLOCKERS`; untouched pre-existing `MEDIUM_RISKS` are downgraded to non-blocking advisory items so the loop converges cleanly once `CRITICAL_BLOCKERS` and Remediation-Introduced `MEDIUM_RISKS` reach zero.
   - Tracks blocking findings by **repro-trigger fingerprints** (`[file:symbol] <issue_type> | trigger: <minimal repro input>`) and separates true regressions from incomplete fixes:
     - **0-Token Tree-Hash Check**: Halts immediately if `git rev-parse HEAD^{tree}` repeats a prior pass (exact oscillation).
     - **Regression (`HALT`)**: Halts when a previously recorded `trigger` reproduces as a blocking finding on current `HEAD` or a remediation commit is reverted.
     - **Incomplete Fix (`REOPENED(k)`)**: When the same `[file:symbol] <issue_type>` reappears with a **new** `trigger`, carries all prior triggers into that pass's consolidated remediation task instead of halting prematurely; halts only if the same fingerprint reaches **`REOPENED(2)`**.
     - **Safety Ceiling**: Hard stop at Pass 5.
   - **Spec-General Remediation**: Spawned tasks must state the general rule from `Original Spec` (turning reviewer triggers into regression tests alongside broader boundary cases), and when an input is valid per spec, fix the underlying behavior rather than merely refining an error message.

---

## Core Guardrails

| Guardrail | Rule |
| :--- | :--- |
| **Zero Trivial Wrappers & `CC <= 10` Ceiling** | Forbids 1–5 line pass-through wrappers and single-implementation abstractions, while explicitly allowing cohesive phase-level helpers so functions never bloat past ~10 decision branches (`CC > 10`). |
| **Spec Violation Precedence (Functional & Non-Functional)** | Violating ANY explicit requirement in `Original Spec`—functional contracts OR non-functional constraints (memory caps, arbitrarily large/streaming inputs, complexity bounds, resource cleanup)—is ALWAYS `CRITICAL_BLOCKERS`, even if small inputs pass without crashing. |
| **Minimal Intervention (Spec-Fidelity)** | **External contracts**: strict minimal intervention—never transform untouched fields or invent eager rejections for valid inputs. **Security & crash-safety**: proactive defense allowed as long as valid-input outputs remain unchanged. |
| **Literal Spec Precedence (`SPEC_AMBIGUITIES`)** | When code follows the `Original Spec` literally, suggestions requiring deviation from explicit spec text or resolving inherent spec ambiguities are forbidden from `CRITICAL_BLOCKERS` / `MEDIUM_RISKS` and routed to non-blocking `SPEC_AMBIGUITIES`. |
| **Conditional Anti-Hallucination Gate (`MEDIUM_RISKS`)** | Strictly enforces spec-mandated scale, memory, and performance limits as `CRITICAL_BLOCKERS`. Limits `MEDIUM_RISKS` strictly to latent defects not explicitly constrained by the spec and reproducible within its normal input domain—excluding only unrequested extreme loads or speculative failures. |
| **Test Integrity (Anti-Cheating)** | Audits test diffs and branches in Phase 3 Cold-Eyes; weakened assertions, deleted/skipped tests, mocked-away core logic, or hardcoded test-specific bypasses are flagged as `CRITICAL_BLOCKERS`. |
| **Repro-Based Convergence & Pass 2+ Attribution Gate** | Uses `[file:symbol] <issue_type> | trigger: <minimal repro input>` fingerprints to distinguish true `Regression` (`HALT`) from `Incomplete Fix` (`REOPENED(k)` up to `REOPENED(2)`), bundles remediation 1 Pass = 1 Worker, and uses `Last Audit SHA` on Pass 2+ to block only `CRITICAL_BLOCKERS` and Remediation-Introduced `MEDIUM_RISKS`. |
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
