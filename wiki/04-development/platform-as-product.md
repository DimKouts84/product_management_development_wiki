# Platform as a Product

> **The internal platform is a product. Its users are the teams who build, and its job is to make the safe path the easy path.**

---

## Table of Contents

- [Why a Platform Exists](#why-a-platform-exists)
- [The Internal Developer Platform](#the-internal-developer-platform)
- [Shift Down](#shift-down)
- [The Governed Execution Layer for AI and Agents](#the-governed-execution-layer-for-ai-and-agents)
- [What a Product Manager Asks For](#what-a-product-manager-asks-for)

---

## Why a Platform Exists

"You build it, you run it" works while the surface area is small. It stops working when every application team also owns cloud accounts, pipelines, compliance evidence, and secrets. The cognitive load moves onto the people who were hired to solve a customer problem, and each team invents a slightly different path.

Platform engineering pulls that repeated work into one internal product. Application teams consume it. They do not re-implement it per feature.

This section is classical. It applies whether or not the product uses a model. The agent-specific runtime is [a separate section](#the-governed-execution-layer-for-ai-and-agents) below.

```mermaid
graph TD
    Teams["Application teams"] --> Portal["Self-service platform"]
    Portal --> Path["Golden path: build, ship, observe"]
    Path --> Inherit["Security, audit, and rollback included"]
    Teams -.->|"Without a platform"| Shadow["Each team rebuilds the path"]

    style Teams fill:#dc2626,stroke:#b91c1c,color:#fff
    style Portal fill:#f87171,stroke:#dc2626,color:#fff
    style Path fill:#059669,stroke:#047857,color:#fff
    style Inherit fill:#059669,stroke:#047857,color:#fff
    style Shadow fill:#6b7280,stroke:#4b5563,color:#fff
```

---

## The Internal Developer Platform

An **internal developer platform (IDP)** is the curated set of capabilities application teams use to build and run software: pipelines, environments, secrets, observability, and the paved path between them. It is offered through a portal or an API so the default action does not require a ticket.

Treat it as a product:

| Product question | Platform answer |
|:-----------------|:----------------|
| **Who is the user?** | The developers and the teams who ship. Not the platform team itself. |
| **What is the offer?** | A **golden path**: an end-to-end way to build, ship, and observe that already includes the controls the company requires. |
| **What is success?** | Lead time for a supported change, and whether developers would recommend the platform. Adoption of a tool, by itself, is not success. |
| **How does it change?** | A roadmap driven by internal feedback, the same way an external product changes from customer evidence. |

> [!TIP]
> If the compliant path is harder than the shortcut, teams will take the shortcut. The golden path has to be the easy path, or the policy exists only on a slide.

---

## Shift Down

"Shift left" asks every team to learn security, reliability, and compliance earlier in their own cycle. That spreads expertise thin. **Shift down** puts those quality attributes into the platform so a team inherits them by using the path: default identity, default logging, default rollback, default network limits.

The product manager's interest is cognitive load. A feature team should spend its judgment on the customer problem. The platform spends its judgment on the qualities every feature must have.

Shared education and an explicit policy still matter. A platform that hides every decision and never explains it produces teams who cannot debug the path they are on. The technical default and the explanation travel together.

---

## The Governed Execution Layer for AI and Agents

Everything above is true for ordinary services. A model or an agent adds a gap: the model is probabilistic, and production systems are not. Something deterministic has to sit between them.

That layer is still the platform. It is not a script inside the feature repo.

| Control | Why it is a platform concern |
|:--------|:-----------------------------|
| **Access control** | The agent receives only the role the task needs. It does not inherit a developer's production credentials. |
| **Secrets at runtime** | Credentials are injected for the call and are not written into prompts, logs, or generated code. |
| **Audit** | Every action the agent takes is recorded: which tool, which data, which outcome. Reconstruction after the fact is a requirement, not a hope. |
| **Blast radius** | A bad run can touch only the environment and the records it was given. |
| **Rollback** | A change the agent made, or a model version that drifted, can be reversed without a bespoke recovery project. |

### Cost is a viability risk

Unmetered agent and coding-model use spends the budget in the background. A team can exhaust a quarter's inference allowance without shipping a corresponding outcome. The platform is where budgets, rate limits, and visibility live. An application PRD that names a cost budget (see [Requirements & User Stories](requirements-user-stories.md)) needs this layer underneath it, or the budget is a sentence with nothing enforcing it.

### One interface for tools and context

Each agent product that integrates tools by hand recreates the same glue, and each copy is a place policy can be skipped. An open interface — today, the **Model Context Protocol (MCP)** — lets the platform publish tools, data access, and business glossary once. Agents discover what they are allowed to call. The platform keeps the audit trail on those calls.

MCP is a standard to adopt, not a setup guide. The product decision is: tools and context are published by the platform, with permissions, rather than wired privately inside each feature.

> [!WARNING]
> An agent that can call production systems directly, with a long-lived secret and no step cap, is an unowned production change. Require the execution layer before that feature leaves discovery. The risk side of the same decision is in [Risk Management](../07-risk-management/risk-management.md).

---

## What a Product Manager Asks For

Use this when a roadmap item needs infrastructure the feature team does not own, and especially when it includes an agent.

| Ask | Classical platform | Add when an agent or model is involved |
|:----|:-------------------|:---------------------------------------|
| **Path** | Is there a golden path for this kind of service, and is it the easy one? | Does that path include a bounded place for the agent to run? |
| **Identity** | Which role does the service use? | Which role does the agent use, and which tools are read-only? |
| **Evidence** | What logs exist if this fails? | Can we reconstruct each agent action, and roll it back? |
| **Cost** | What does the environment cost to run? | What is the inference or tool-call budget, and what stops a loop? |
| **Exception** | If we leave the path, who accepts the risk? | Leaving the path to give an agent raw credentials is not an exception the feature team grants itself. |

Application teams build the product behavior. They do not invent a private agent runtime, a private secrets store, or a private audit format when the platform already has one. If the platform does not have one yet, the gap is a platform roadmap item, raised with the same seriousness as a missing customer feature.

---

## Related Pages

- ← [Product Operating Principles](../01-foundations/product-operating-principles.md) — The platform as one of the five principles
- ← [Requirements & User Stories](requirements-user-stories.md) — Cost, latency, and auditability as requirements
- ← [Basic Terminology](../01-foundations/basic-terminology.md) — IDP and MCP in the glossary
- → [Risk Management](../07-risk-management/risk-management.md) — Agent controls and why they are structural
- → [Agentic RAG & Data Architecture](agentic-rag-data-architecture.md) — Retrieval architecture that assumes a governed data path
- → [Estimations & Velocity](estimations-velocity.md) — Delivery health when generation outruns the pipeline

---

## Sources & References

- Research synthesis: `docs/research/From Code to Command.md`
- Platform engineering practice: internal platforms as products, golden paths, and shift-down of quality attributes
- Model Context Protocol — open interface for tools and context exposed to agents

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
