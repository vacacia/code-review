# code-review

**Why LLM code review never stops finding "bugs" — and two formulas to make it converge.**

English | [简体中文](./README.zh.md)

---

## The Problem: Why AI Code Review Loops Forever

You have probably lived through this loop:

You ask an AI to review your code. It hands back dozens of alarming, hyper-technical findings you can barely follow. You ask it to explain — it produces paragraphs of fluent jargon, and you still don't understand half of them. Afraid to ignore a supposed "P0", you tell it to fix everything from P0 down to P2.

The diff balloons. You run the review again — **and it hands back dozens of brand-new P0/P1/P2 findings.**

This is not because your code is uniquely broken. It is a structural feedback loop caused by **unreachable paths** and **defensive entropy**:

1. **The reviewer invents unreachable paths.** Given a diff, an LLM can almost always construct a hypothetical failure scenario by assuming a hostile environment, broken upstream layers, or a sub-millisecond timing coincidence — which is why half the list feels alien to how your system actually works.
2. **Patching those paths injects entropy.** To satisfy the reviewer, you add locks, extra state machines, fallback branches, or cleanup routines. Every defensive patch expands the system's state space and adds new uncertainty (`K`).
3. **The next review attacks your new defensive code.** The freshly added defensive code now contains *real* edge cases, deadlocks, or regressions — which the next review promptly flags as "high severity."
4. **The loop diverges.** `review -> defensive patch -> higher entropy -> new bugs -> review`, forever.

```mermaid
flowchart LR
    subgraph Divergent["Uncalibrated AI Review (Divergent Loop)"]
        direction LR
        R1["AI Review"] --> U1["Invents unreachable path<br/>(P_worst, p=1, K=0)"]
        U1 --> P1["Adds defensive patch<br/>(locks, state machines)"]
        P1 --> E1["Defensive entropy rises<br/>(state space expands)"]
        E1 --> B1["New real bugs in patch"]
        B1 --> R1
    end
```

```mermaid
flowchart LR
    subgraph Convergent["Contract & Risk-Gated Review (Convergent)"]
        direction LR
        R2["Free-Form Review<br/>(High Recall)"] --> C1{"Valid bug?<br/>x ∈ P and violates Q"}
        C1 -- No --> D1["Drop"]
        C1 -- Yes --> C2{"Worth fixing?<br/>p(x) · L(x) > K"}
        C2 -- "p · L <= K" --> D1
        C2 -- "High K in place" --> D2["Redesign / Delegate"]
        C2 -- "p · L > K" --> F1["Clean Fix"]
        F1 --> S1["Converge & Stop"]
    end
```

---

## The Theory: Two Formulas to Bound AI Review

Separate **free-form discovery** from **quantitative triage** using two formulas.

### 1. Contract Check: `{P} C {Q}`

Borrowing from Hoare-style contracts:

- **`P`**: The real preconditions — inputs, runtime environment, callers, and trust boundaries your system actually operates under.
- **`Q`**: The guarantees and invariants **this specific module** is responsible for upholding.

A finding is a real bug **only if** there exists a reachable scenario `x ∈ P` under which executing `C` violates `Q`.

- If `x ∉ P` (blocked upstream or outside your threat model) -> **Drop**.
- If `Q` still holds under `x` (merely asking for redundant defense) -> **Drop**.

### 2. Expected-Value Check: `p(x) · L(x) > K`

Even for a theoretically reachable edge case, fixing it only makes sense when expected risk reduction exceeds patch cost:

- **`p(x)`**: Real-world probability of hitting `x`.
- **`L(x)`**: Actual loss when `x` happens.
- **`K`**: Patch cost — long-term complexity, maintenance burden, state-space expansion, and secondary bug risk.

| Verdict | When | Action |
| --- | --- | --- |
| **Fix** | `x ∈ P`, violates `Q`, and `p(x) · L(x) > K` with a clean patch | Fix directly |
| **Redesign / Delegate** | `p(x) · L(x)` is real, but patching locally inflates `K` | Simplify architecture or move to the owning layer |
| **Drop** | `x ∉ P`, `Q` still holds, or `p(x) · L(x) <= K` | Reject the finding |

### The 4 Systematic LLM Reviewer Biases

Almost every annoying AI review comment reduces to one of four distortions:

| Variable | LLM Bias | What It Looks Like |
| --- | --- | --- |
| **`P`** | `P -> P_worst` | Assumes hostile local users, corrupted OS primitives, or impossible upstream inputs |
| **`Q`** | `Q_module -> Q_system` | Forces a thin module to defend against failures already owned by other layers |
| **`p(x)`** | `p > 0 -> p = 1` | Treats any constructible millisecond race or triple-coincidence as inevitable |
| **`K`** | `K -> 0` | Ignores that every defensive lock or recovery state machine breeds new bugs |

---

## Why Every Project Needs to Calibrate Its Own Skill

`SKILL.md` is not a plug-and-play black box — it is meant to evolve alongside your codebase.

Review models keep inflating `P` not necessarily because they are dumb, but because they only see a local diff and lack full-system context and **tacit knowledge** that never lives in code — for example, an upstream layer already guarantees the invariant, or the deployment model simply has no such threat surface. Without that context, the reviewer defaults to the worst case.

On top of that, formulas alone are easy to rationalize around: a model can still inflate `L(x)` into a catastrophe and shrink `K` to near zero to justify over-engineering. And `P`, `Q`, `p`, `L`, and `K` vary wildly across codebases (a single-user local CLI and a multi-tenant public API have opposite threat models).

That is why **this repository intentionally does not ship someone else's project-specific cases.** Instead, treat the **Project Calibration** table at the bottom of [`SKILL.md`](./SKILL.md) as a living record where you accumulate your codebase's tacit assumptions and real review precedents over time:

- **A.** Hypothetical preconditions outside `P` (`Drop`)
- **B.** Cross-boundary overreach or negative net value (`Drop` / `Redesign` / `Delegate`)
- **C.** Secondary issues born on previous defensive patches (`Stop`)
- **D.** Real, reachable, high-value bugs (`Fix`)

LLMs are bad at abstract probability estimation, but great at analogical reasoning. Once your repo's tacit context and precedents live in the table, the model locks onto your exact engineering bar.

---

## Beyond Code Review

The same two formulas apply anywhere defensive patches quietly create entropy:

- **Automated PR bots, SAST, and linters:** Static scanners operate with `P_worst`, `p = 1`, and `K = 0` by design. Use the same contract and expected-value filter before acting on their alerts.
- **Prompt engineering:** Adding a special-case rule to a system prompt to patch one rare bad case trades a tiny `p(x)` for a huge global `K` — burning context, diluting attention, and regressing normal paths.
- **Defensive coding in general:** Every speculative flag, fallback branch, or extra lock that fails `p(x) · L(x) > K` is net entropy.

---

## Usage

```bash
npx skills add vacacia/code-review
```

Then populate the **Project Calibration** section at the bottom of [`SKILL.md`](./SKILL.md) (or [`SKILL.zh.md`](./SKILL.zh.md)) with your project's own review precedents.

---

## License

[MIT + NO CLAUDE (MITNC-1.0)](./LICENSE)
