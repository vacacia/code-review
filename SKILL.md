---
name: code-review
description: >-
  Run or evaluate AI code reviews with formal contract checks and expected-value triage.
  Prevents infinite review-fix loops caused by unreachable paths and defensive entropy.
  Use when reviewing branches, commits, PRs, uncommitted diffs, or triaging review findings.
---

# Code Review

Filter and converge AI code review findings with two explicit criteria instead of fixing everything a reviewer invents.

## Workflow

1. **Separate discovery from judgment**
   - Let the reviewer (any model, subagent, PR bot, or local CLI such as `codex exec`) inspect the full diff freely for maximum recall.
   - Give the reviewer factual context only: exact diff scope (e.g., `origin/main..HEAD`), real runtime assumptions, and module boundaries.
   - Evaluate every finding in a separate triage pass using the rules and project calibration table below.

2. **Anchor on the project's contract**
   - Use the **Project Calibration** section at the bottom of this skill to ground `P`, `Q`, `p`, `L`, and `K` for this codebase.
   - If the table is still empty, state the module's real preconditions `P` and guarantees `Q` explicitly before judging findings.

## Two Formulas to Decide What Matters

### 1. Validity Check — Hoare-Style Contract `{P} C {Q}`

- **`P` (Real Preconditions)**: Inputs, runtime environment, callers, and trust boundaries the system actually accepts.
- **`Q` (Module Guarantees)**: Behavioral invariants and outcomes this specific module is responsible for upholding.
- A finding is a **real bug** only if there exists a reachable scenario `x ∈ P` under which executing `C` violates `Q`.
- **Drop** if `x ∉ P` (already blocked upstream, or assumes a threat model/environment that does not exist).
- **Drop** if `Q` still holds under `x` (the finding only asks for redundant defensive checks).

### 2. Economics Check — Expected Value `p(x) · L(x) > K`

- **`p(x)`**: Real-world probability of hitting scenario `x`.
- **`L(x)`**: Actual impact if `x` occurs (data loss, security breach, broken core flow, permanent hang).
- **`K`**: Total cost of the patch — added code complexity, state-space expansion, maintenance burden, and risk of secondary bugs.

| Verdict | Condition | Action |
| --- | --- | --- |
| **Fix** | `x ∈ P`, violates `Q`, and `p(x) · L(x) > K` with a clean patch | Apply the fix |
| **Redesign / Delegate** | `p(x) · L(x)` is genuinely high, but patching in place inflates `K` (extra locks, state machines, duplicate guards) | Change the design to lower `K`, or move enforcement to the owning layer |
| **Drop** | `x ∉ P`, `Q` still holds, or `p(x) · L(x) <= K` | Reject the finding; do not patch |

## Four Systematic LLM Reviewer Biases

Expect review models to distort all four variables by default:

1. **Inflating `P` (`P -> P_worst`)**: Replacing real operating assumptions with adversarial worst-case environments and flagging unreachable paths as high severity.
2. **Inflating `Q` (`Q_module -> Q_system`)**: Assuming every upstream and downstream component fails, forcing a thin module to defend the entire stack (violating the end-to-end principle).
3. **Flattening `p(x)` (`p > 0 -> p = 1`)**: Treating any theoretically constructible interleaving or edge case as guaranteed to happen in production.
4. **Ignoring `K` (`K -> 0`)**: Treating patches as free while the codebase pays the entropy cost of extra branches, locks, and secondary race conditions.

Blindly accepting every finding turns defensive patches into the next round's bug source, creating a divergent `review -> patch -> entropy -> new bugs -> review` loop.

## Convergence & Output

- Stop chasing review rounds when a new pass yields only **Drop** items, or findings that only point at defensive code just added in the previous round.
- When summarizing a review or delegating fixes, separate:
  1. **Accepted items** (`Fix` / `Redesign / Delegate`): concise root cause and clean fix scope.
  2. **Dropped items**: each item tagged with its rejection reason (`x ∉ P`, `exceeds module Q`, or `p · L <= K`).

## Project Calibration (Maintain Per Project)

> Replace the placeholder rows below with real review precedents from your own repository to anchor `P`, `Q`, `p`, `L`, and `K`.

### A. Outside Real Preconditions (`x ∉ P` -> Drop)

| # | Reviewer Finding | Verdict | Formula Breakdown |
| --- | --- | --- | --- |
| 1 | *(Example)* Defend an internal CI script against untrusted internet input | Drop | Only runs in controlled CI on trusted repo files (`x ∉ P`) |

### B. Exceeds Module `Q` or Negative Net Value (`p · L <= K` -> Drop / Redesign / Delegate)

| # | Reviewer Finding | Verdict | Formula Breakdown |
| --- | --- | --- | --- |
| 2 | *(Example)* Add an in-process lock in a thin handler when the DB unique constraint already guarantees consistency | Delegate | Pushes system-level `Q_sys` into a thin layer and adds lock complexity (`K`) |
| 3 | *(Example)* Add a custom crash-recovery state machine for a sub-millisecond window that self-heals on retry | Drop | `p · L ≈ 0`, far smaller than state-machine complexity (`K`) |

### C. Secondary Bugs on Previous Defensive Patches (Stop)

| # | Reviewer Finding | Verdict | Formula Breakdown |
| --- | --- | --- | --- |
| 4 | *(Example)* Previous round added a speculative lock; next round flags timeout races and stale-lock cleanup inside that lock | Stop | New findings live entirely on unnecessary defensive code from the previous round |

### D. Reachable Real Bugs (`x ∈ P`, violates `Q`, `p · L > K` -> Fix)

| # | Reviewer Finding | Verdict | Formula Breakdown |
| --- | --- | --- | --- |
| 5 | *(Example)* Untrusted user input interpolated into a file path or shell command | Fix | Untrusted input is in `P`, impact `L` is critical, fix is small and clean |
| 6 | *(Example)* Missing early return leaves a state machine stuck permanently on a normal error path | Fix | Reachable in normal usage, breaks core invariant `Q`, minimal `K` |
