# Estimations, Story Points & Velocity

> **Estimation is not a commitment — it is an informed approximation based on experience.**

---

## Table of Contents

- [Story Points](#story-points)
- [Estimation Process](#estimation-process)
- [Velocity](#velocity)
- [Flow Metrics, Probabilistic Forecasting, and System Health](#flow-metrics-probabilistic-forecasting-and-system-health)
- [AI-Era Estimation and the Delivery Paradox](#ai-era-estimation-and-the-delivery-paradox)

---

## Story Points

### What Are Story Points?

A **Story Point** is a unit of measure used to estimate the **relative effort or complexity** of a user story or task in agile development. It helps teams assess the amount of work required without focusing on specific time durations.

### Why Use Story Points?

Story points are used so that **estimates won't be taken as commitments**. They reflect a consensus-driven understanding of the work's scope and difficulty, aiding in project planning and resource allocation.

> [!IMPORTANT]
> Story points measure **relative complexity**, not hours. A 5-point story is not "5 hours" — it is roughly 5× the effort of a 1-point story.

---

## Estimation Process

```mermaid
graph TD
    START["🎯 Start Estimation"] --> PICK["1. Pick a Simple Story\nChoose an easy-to-estimate\nuser story as the baseline"]
    PICK --> ASSIGN["2. Assign Arbitrary Value\nGive it a baseline story\npoint value (e.g., 1 or 2)"]
    ASSIGN --> COMPARE["3. Estimate Relative\nEstimate other stories\nrelative to the baseline"]
    COMPARE --> FIB["4. Use Fibonacci Scale\n1, 2, 3, 5, 8, 13, 21..."]
    FIB --> CONSENSUS["5. Team Consensus\nDiscuss and align\non the estimate"]

    style START fill:#dc2626,stroke:#b91c1c,color:#fff
    style PICK fill:#f87171,stroke:#dc2626,color:#fff
    style ASSIGN fill:#f87171,stroke:#dc2626,color:#fff
    style COMPARE fill:#f87171,stroke:#dc2626,color:#fff
    style FIB fill:#f87171,stroke:#dc2626,color:#fff
    style CONSENSUS fill:#f87171,stroke:#dc2626,color:#fff
```

### Fibonacci Sequence for Story Points

| Points | Relative Effort | Typical Use |
|:------:|:---------------|:------------|
| **1** | Trivial | Config change, text update |
| **2** | Simple | Small bug fix, minor UI tweak |
| **3** | Moderate | Standard feature component |
| **5** | Complex | Multi-component feature |
| **8** | Very Complex | Cross-system integration |
| **13** | Epic-level | Should be broken down further |
| **21+** | Too large | Must be decomposed into smaller stories |

> [!TIP]
> If a story scores **13 or higher**, it's likely too large for a single sprint. Break it down into smaller stories that each fall in the 1–8 range.

---

## Velocity

### What Is Velocity?

**Velocity** measures the progress and how "fast" a project is progressing through its backlog.

> **Velocity** = **Work Accomplished** / **Time**

### Why Track Velocity?

Velocity helps create **meaningful estimates** of the amount of work a team can finish throughout the project. It enables:

- **Sprint planning**: Know how many points the team can realistically commit to
- **Release forecasting**: Predict when a set of features will be complete
- **Trend analysis**: Identify improving or declining team capacity

```mermaid
graph LR
    S1["Sprint 1\n20 pts"] --> S2["Sprint 2\n24 pts"]
    S2 --> S3["Sprint 3\n22 pts"]
    S3 --> S4["Sprint 4\n25 pts"]
    S4 --> AVG["Avg Velocity\n~23 pts/sprint"]

    style S1 fill:#dc2626,stroke:#b91c1c,color:#fff
    style S2 fill:#dc2626,stroke:#b91c1c,color:#fff
    style S3 fill:#dc2626,stroke:#b91c1c,color:#fff
    style S4 fill:#dc2626,stroke:#b91c1c,color:#fff
    style AVG fill:#059669,stroke:#047857,color:#fff
```

> [!WARNING]
> Velocity is a **planning tool**, not a performance metric. Following **Goodhart's / Strathern's Law** (*"when a measure becomes a target, it ceases to be a good measure"*), pressuring teams on velocity inflates story points and corrupts forecasting. **Cross-team velocity comparison is invalid by construction** because point scales are team-relative. The same rule covers activity counts: commits, lines of code, and pull requests measure motion, not value, and they are not individual scores.

---

## Flow Metrics, Probabilistic Forecasting, and System Health

Story points are not the only way to plan delivery. Flow-based measurement and research-backed delivery frameworks work for every engineering team — and they hold up far better than negotiated points when implementation speed fluctuates.

### Little's Law and core flow metrics

Queueing theory (**Little's Law**: `L = λ × W`, where work in progress `L` equals throughput `λ` times cycle time `W`) shows that **controlling Work in Progress (WIP)** — not adding more simultaneous tasks — is the primary lever on delivery speed:

- **Cycle time:** Elapsed time from when work starts to when it completes.
- **Throughput:** Count of items completed per unit time.
- **Work in Progress (WIP):** Active items currently in flight.
- **Flow efficiency:** Fraction of elapsed time spent in active work rather than waiting in queues.

### Probabilistic forecasting (Monte Carlo)

Because cycle time and throughput are empirical timestamps rather than negotiated points, teams can sample historical distributions using **Monte Carlo simulation** to state completion dates as **confidence intervals** (e.g., 85% likelihood by a target date) instead of hiding uncertainty behind a single-point estimate.

| Approach | Unit & basis | Best suited for | Known limitations |
|:---------|:-------------|:----------------|:------------------|
| **Story points & velocity** | Team-relative consensus units | Team-local sprint planning & discussion | Incomparable across teams; corruptible as a target; drifts under AI assistance |
| **T-shirt / bucket sizing** | Coarse buckets (S, M, L) | Early roadmap sizing before decomposition | Too coarse for delivery dates; hides variance |
| **Ideal-time estimation** | Expert estimate of focused hours | Short-horizon task breakdown | Sensitive to interruption; invites clock-watching |
| **Cycle time & throughput** | Empirical workflow timestamps | Probabilistic forecasting & bottleneck discovery | Needs consistent workflow hygiene and item slicing |
| **Monte Carlo simulation** | Resampling historical flow data | Roadmap dates with explicit confidence intervals | Assumes historical distribution stability; needs stakeholder framing |

### DORA Four Keys and SPACE

Two empirical frameworks measure whether the delivery system is healthy without reducing productivity to one number:

- **DORA Four Keys:** Track **Deployment Frequency**, **Lead Time for Changes**, **Change Failure Rate (CFR)**, and **Time to Restore Service** — pairing speed metrics against stability metrics.
- **SPACE Framework:** Evaluates developer productivity across five dimensions — **Satisfaction & well-being**, **Performance** (outcomes/quality), **Activity**, **Communication & collaboration**, and **Efficiency & flow** — warning against single-metric optimization.

---

## AI-Era Estimation and the Delivery Paradox

Story points and sprint velocity above assume the dominant cost is **human construction**: reading the story, writing the code, and checking it. When a model drafts the code, typing shrinks and a different cost grows. Keep the classical method for work the team still builds by hand. Use this section when generated drafts are part of the workflow.

### The verification tax

A large share of the remaining effort is supervision: prompting, reading output that is almost right, correcting it, and integrating it. That supervision is the **verification tax**. An estimate that counts only "the model writes it quickly" will miss the time that decides whether the change is safe to ship.

Split the work before you size it:

| Kind of work | What dominates the estimate |
|:-------------|:----------------------------|
| **Routine generation** | Drafting is cheap. Review, tests, and integration still take time, and they are the estimate. |
| **Judgment-heavy work** | Architecture, novel algorithms, ambiguous product behavior, and safety bounds. Generation helps less. Estimate these as human problem-solving, with a review buffer. |

Calibrate with a short pilot on your own codebase, then watch whether sprint throughput actually changed. A formula copied from another team will not survive contact with your review load.

> [!NOTE]
> Teams often report that the largest frustration is output that is almost right. The time saved on typing is spent on the audit. Put that audit in the estimate.

### Faster coding, same or worse delivery

Individual output can rise — more tasks touched, more code produced — while the team delivers no more value to customers. Coding was one stage. Review, test, security checks, and release did not get faster. The extra drafts pile up there, and production incidents rise because more change reaches the system than the pipeline can judge.

That is a system problem. It is not fixed by asking people to commit more.

### Measurement migration and point-calibration drift

Empirical evidence on AI coding speed is uneven: controlled trials on isolated, well-specified tasks report substantial speedups, whereas studies of experienced maintainers on complex, mature repositories show slowdowns alongside a sharp gap between perceived and actual speed. Industry telemetry further associates higher AI adoption with higher throughput alongside higher **change failures and rework**.

Because agents compress some task classes dramatically while leaving verification-heavy work unchanged, pre-AI story-point baselines drift. Teams should keep relative sizing for intra-team conversation if helpful, but:

- **Migrate forecasting to flow metrics** (cycle time, throughput, WIP) gated by **quality metrics** (Change Failure Rate and rework ratio) that catch hidden instability.
- **Re-baseline rather than extrapolate** old point-velocity trends whenever agent tooling changes the mix of effort.
- **Track specification quality as a leading economic indicator:** in agentic workflows, rework rate is tightly driven by acceptance-criteria clarity before execution begins.

### Diagnostic signals, not quotas

These signals describe whether the delivery system is healthy. They become vanity metrics the moment they are targets for a person.

| Signal | What it tells you |
|:-------|:------------------|
| **Features that reached production** | Value that left the team, as distinct from points burned inside a sprint |
| **Defect density** | Confirmed defects relative to the size of the change |
| **Share of generated lines later reverted** | How often a draft that merged was wrong enough to undo |
| **Suggestions accepted without a rewrite** | Whether assistance is saving integration work or only producing drafts |
| **Revenue or retention tied to the feature** | Whether the speed produced a business result |

Product outcomes — acquisition, activation, retention, revenue — stay on [Success Metrics](../06-metrics/success-metrics.md). The table above does not replace them.

---

## Related Pages

- ← [Requirements & User Stories](requirements-user-stories.md) — Stories that get estimated
- ← [Product Operating Principles](../01-foundations/product-operating-principles.md) — Outcomes over activity
- → [Acceptance Criteria](acceptance-criteria.md) — Defining "done" for estimated work
- → [Success Metrics](../06-metrics/success-metrics.md) — Product outcomes, separate from delivery telemetry
- → [Roadmap Planning](../03-strategy/roadmap-planning.md) — Using velocity for timeline predictions
- → [Basic Terminology](../01-foundations/basic-terminology.md) — Estimates vs. commitments vs. targets

---

## Sources & References

- Software Product Management Specialization — Coursera
- Legacy notes: `docs/legacy_notion_files/Estimations, Story Points & Velocity`
- Research synthesis: `docs/research/From Code to Command.md`
- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`
- Forsgren, N., Humble, J., & Kim, G. (2018). *Accelerate* (DORA); Forsgren, N. et al. (2021). *The SPACE of Developer Productivity*

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
