# ⚙️ 04 · Development

> **Translate strategy into actionable, estimable, and testable work.**

This section covers the mechanics of turning product decisions into development work — writing requirements, estimating effort, defining acceptance criteria, and, when the work needs it, the internal platform those teams run on.

---

## Section Overview

```mermaid
graph TD
    DEV["⚙️ Development"] --> RUS["Requirements & User Stories"]
    DEV --> EV["Estimations & Velocity"]
    DEV --> AC["Acceptance Criteria"]
    DEV --> DEP["Dependency Management"]
    DEV --> PLAT["Platform as a Product"]
    DEV --> ARAG["Agentic RAG & Data Arch"]

    RUS -->|"Stories are estimated by"| EV
    EV -->|"Sprint capacity drives"| AC
    DEP -->|"Decouples & sequences"| RUS
    PLAT -->|"Governed path for"| RUS
    ARAG -->|"Technical specs for"| RUS
    AC -->|"Validates delivery for"| RETRO["08 · Retrospectives"]

    RUS -.->|"Sourced from"| DISC["02 · Discovery"]
    AC -.->|"Tested against"| RISK["07 · Risk Management"]

    style DEV fill:#dc2626,stroke:#b91c1c,color:#fff
    style RUS fill:#f87171,stroke:#dc2626,color:#fff
    style EV fill:#f87171,stroke:#dc2626,color:#fff
    style AC fill:#f87171,stroke:#dc2626,color:#fff
    style DEP fill:#f87171,stroke:#dc2626,color:#fff
    style PLAT fill:#f87171,stroke:#dc2626,color:#fff
    style ARAG fill:#f87171,stroke:#dc2626,color:#fff
    style RETRO fill:#4f46e5,stroke:#4338ca,color:#fff
    style DISC fill:#059669,stroke:#047857,color:#fff
    style RISK fill:#ea580c,stroke:#c2410c,color:#fff
```

---

## Pages in This Section

| Page | Status | Description |
|:-----|:------:|:------------|
| [Requirements & User Stories](requirements-user-stories.md) | 🟢 | Functional vs. NFR (ISO 29148/25010, WCAG 2.2), user stories, INVEST, and AI-era bounds |
| [Estimations & Velocity](estimations-velocity.md) | 🟢 | Story points, flow metrics, Little's Law, Monte Carlo, DORA/SPACE, and AI verification tax |
| [Acceptance Criteria](acceptance-criteria.md) | 🟢 | Given-When-Then, Three Amigos, DoR/DoD gates, and property-based checks |
| [Dependency Management](dependency-management.md) | 🟢 | 6-category taxonomy, contract-first, feature flags, Team Topologies, and provider dependencies |
| [Platform as a Product](platform-as-product.md) | 🟢 | Internal developer platform, golden paths, and a governed runtime for agents |
| [Agentic RAG & Data Architecture](agentic-rag-data-architecture.md) | 🟢 | Enterprise RAG, Knowledge Runtimes, agentic data layers, and bot protocols |


---

## Key Concepts at a Glance

- **User Story Format**: *"As a ____, I want ____, so that ____"*
- **INVEST Criteria**: Independent, Negotiable, Valuable, Estimatable, Small, Testable
- **Story Points**: Relative effort estimation using Fibonacci sequence
- **Velocity**: Work Accomplished ÷ Time
- **Given-When-Then**: Structured acceptance criteria template for deterministic behavior
- **Flow Metrics & DORA/SPACE**: Little's Law, cycle time, Monte Carlo forecasting, stability vs. speed
- **Dependency Management**: Contract-first interfaces, feature flags, Team Topologies, and provider abstraction
- **Platform as a product**: A golden path teams inherit, plus a governed execution layer when agents are involved

---

## Related Sections

- ← [03 · Strategy](../03-strategy/index.md) — Roadmap items become development stories
- ← [02 · Discovery](../02-discovery/index.md) — Requirements sourced from discovery
- → [07 · Risk Management](../07-risk-management/index.md) — Identify risks in development
- → [08 · Retrospectives](../08-retrospectives/index.md) — Review delivery quality

---

*[← Back to Wiki Home](../index.md)*
