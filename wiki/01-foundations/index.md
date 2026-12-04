# 🔤 01 · Foundations

> **Establish a common language, and the job of product management, before building anything.**

This section covers the operating principles, the shared vocabulary, and the document standards that underpin all product management work. Every team member — from product managers to engineers to stakeholders — should share a common vocabulary, and should know which rules are classical and which apply only when a model or an agent is involved.

---

## Section Overview

```mermaid
graph TD
    F["🔤 Foundations"] --> POP["Product Operating Principles"]
    F --> BT["Basic Terminology"]
    F --> PDE["Product Document Essentials"]

    POP -->|"Uses the vocabulary in"| BT
    BT -->|"Defines terms used in"| PDE
    PDE -->|"References terms from"| BT
    POP -->|"Points onward to"| PDE

    BT -.->|"Feeds into"| REQ["04 · Requirements & User Stories"]
    PDE -.->|"Template for"| DISC["02 · Discovery"]

    style F fill:#7c3aed,stroke:#6d28d9,color:#fff
    style POP fill:#a78bfa,stroke:#7c3aed,color:#fff
    style BT fill:#a78bfa,stroke:#7c3aed,color:#fff
    style PDE fill:#a78bfa,stroke:#7c3aed,color:#fff
    style REQ fill:#dc2626,stroke:#b91c1c,color:#fff
    style DISC fill:#059669,stroke:#047857,color:#fff
```

---

## Pages in This Section

| Page | Status | Description |
|:-----|:------:|:------------|
| [Product Operating Principles](product-operating-principles.md) | 🟢 | The product job, four risks, and classical versus AI-era practice |
| [Basic Terminology](basic-terminology.md) | 🟢 | Core glossary — users, delivery terms, and a separate AI-era vocabulary |
| [Product Document Essentials](product-document-essentials.md) | 🟢 | The 14-section PRD, plus AI-native add-ons kept apart from it |

---

## Key Concepts at a Glance

- **Operating principles**: Problem, intent, and outcome — then the specialist pages
- **Users**: End (primary), secondary, and tertiary user classifications
- **Epics & Stories**: Hierarchical requirement decomposition
- **Estimates vs. Commitments**: Critical distinction between approximation and promise
- **PRD**: The foundational document that aligns stakeholders on what to build
- **Classical vs. AI-era**: Deterministic specs stay the default; probabilistic and agent rules are explicit extensions

---

## Related Sections

- → [02 · Discovery](../02-discovery/index.md) — Apply terminology to user and market research
- → [04 · Development](../04-development/index.md) — Use terms in requirements and story writing

---

*[← Back to Wiki Home](../index.md)*
