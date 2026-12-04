# Dependency Management

> **Dependencies are silent schedule and integration risk until they are mapped, contracted, and owned.**

---

## Table of Contents

- [Dependency Taxonomy](#dependency-taxonomy)
- [Mapping, Sequencing, and Decoupling](#mapping-sequencing-and-decoupling)
- [Organizational Design and Team Topologies](#organizational-design-and-team-topologies)
- [AI-Era Dependencies](#ai-era-dependencies)
- [Related Pages](#related-pages)
- [Sources & References](#sources--references)

---

## Dependency Taxonomy

A dependency exists whenever one team or work item cannot proceed without an action, decision, or output from another. Schedule arrows (`Finish-Start`, `Start-Start`) track task ordering inside a plan (see [Roadmap Planning](../03-strategy/roadmap-planning.md)), whereas product and engineering dependencies fall into six recurring categories that apply to every software product:

| Dependency type | Typical example | Characteristic mitigation |
|:----------------|:----------------|:--------------------------|
| **Product and data** | Feature needs a shared taxonomy or schema migration owned by another team | Shared roadmap negotiation, contract-first data agreements, staged migration |
| **Technical and platform** | Feature blocked on platform API capability or infrastructure upgrade | Platform team investment, self-service golden paths, API versioning and flags |
| **Third-party and vendor** | External API, SDK, or payment processor constraint | Abstraction layers, fallback providers, contractual roadmap visibility |
| **Team and organizational** | Cross-team sequencing, shared component ownership, review bottlenecks | Team Topologies alignment, dependency board, explicit escalation path |
| **Knowledge and skills** | Specialist expertise required, key-person concentration | Enabling teams, documentation, pairing to diffuse expertise |
| **Compliance and approvals** | Legal review, accessibility audit, data protection impact assessment (DPIA) | Shift-left review checklists, standing review slots, pre-approved patterns |

---

## Mapping, Sequencing, and Decoupling

Dependency management starts with visibility and ends with decoupling.

```mermaid
graph LR
    Map["Living dependency map"] --> Sequence["Sequence constraint-bearing path"]
    Map --> Contract["Contract-first interfaces"]
    Map --> Flags["Feature flags"]
    Contract --> Parallel["Parallel team execution"]
    Flags --> SafeShip["Decouple deploy from release"]
    Platform["Platform services and abstractions"] --> Reduce["Fewer point-to-point handoffs"]

    style Map fill:#dc2626,stroke:#b91c1c,color:#fff
    style Sequence fill:#f87171,stroke:#dc2626,color:#fff
    style Contract fill:#059669,stroke:#047857,color:#fff
    style Flags fill:#059669,stroke:#047857,color:#fff
    style Platform fill:#2563eb,stroke:#1e40af,color:#fff
```

- **Maintain a living dependency map:** Track inter-team blockers on a shared board or directly on the roadmap rather than discovering them at integration week.
- **Sequence around the constraint:** Prioritize items on the longest constraint-bearing path, assign an explicit owner and target date to every handoff, and **place schedule slack near high-uncertainty dependencies** instead of spreading buffer evenly.
- **Agree on contract-first interfaces:** Define API shapes, events, and data schemas up front so dependent teams can build and test in parallel against mocks.
- **Use feature flags:** Decouple code deployment from user release so partially dependent work can ship behind a condition without holding up the branch.

> [!TIP]
> Treat dependency reduction as a portfolio investment with a measurable return in cycle time—not as an engineering inconvenience to work around each sprint.

---

## Organizational Design and Team Topologies

Technical decoupling fails when team boundaries create constant handoffs. Following **Team Topologies**, organizations reduce cognitive load and convert unmanaged point-to-point dependencies into deliberate service relationships using four archetypes:

| Team archetype | Role in dependency flow |
|:---------------|:------------------------|
| **Stream-aligned team** | Owns an end-to-end user flow or business domain with minimal handoffs |
| **Platform team** | Internalizes shared infrastructure, CI/CD, and governance as self-service products (see [Platform as a Product](platform-as-product.md)) |
| **Enabling team** | Coaches stream-aligned teams temporarily to close skill gaps (e.g., accessibility, security, evaluations) |
| **Complicated-subsystem team** | Isolates deep specialist components (e.g., custom codecs, pricing engines) behind clean APIs |

---

## AI-Era Dependencies

Classical dependency categories above still hold. AI-native and agent-assisted development adds a distinct dependency layer that fails differently from conventional APIs. Use this section when products call external models or use coding agents in delivery.

| AI-era dependency | Why it behaves differently | Control to require |
|:------------------|:---------------------------|:-------------------|
| **Model provider rate limits, pricing & deprecations** | External vendors can throttle burst traffic, revise token pricing, or retire model versions on short notice | **Provider abstraction layer** isolating product logic, fallback model routing, and contractual visibility |
| **Behavioral drift across updates** | A model weight or prompt change alters output quality without returning an HTTP error | Continuous baseline evaluations (`evals`) wired into CI and live drift monitoring |
| **Evaluation & retrieval infrastructure** | Feature shipping speed is gated by shared benchmark datasets, vector/knowledge freshness, and evaluation runners | Shared evaluation tooling on the internal platform and explicit data freshness contracts |
| **Verification & human review queues** | When coding agents multiply implementation volume, human code review and integration become the binding upstream dependency | Honest review-capacity planning, small vertical slices, and automated quality gates before human review |

> [!WARNING]
> Generating code or content faster than downstream teams can verify does not remove a dependency—it converts an **implementation dependency** into a **verification queue**. See [Estimations & Velocity](estimations-velocity.md) and [Risk Management](../07-risk-management/risk-management.md).

---

## Related Pages

- ← [Product Operating Principles](../01-foundations/product-operating-principles.md) — Feasibility and platform foundations
- ← [Roadmap Planning](../03-strategy/roadmap-planning.md) — Task scheduling dependencies (CPM, PERT, Gantt)
- → [Platform as a Product](platform-as-product.md) — Internal platform services that eliminate point-to-point infrastructure dependencies
- → [Requirements & User Stories](requirements-user-stories.md) — External interfaces and prompt/platform dependencies
- → [Estimations & Velocity](estimations-velocity.md) — Flow metrics, WIP, and review queue bottlenecks
- → [Risk Management](../07-risk-management/risk-management.md) — Provider risk and dependency review

---

## Sources & References

- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`
- Skelton, M., & Pais, M. (2019). *Team Topologies: Organizing Business and Technology Teams for Fast Flow*
- Research synthesis: `docs/research/From Code to Command.md`

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
