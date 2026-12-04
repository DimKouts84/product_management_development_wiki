# Requirements & User Stories

> **"People forget facts, but they remember stories."** — Joseph Campbell

---

## Table of Contents

- [Requirement Types](#requirement-types)
- [User Stories](#user-stories)
- [INVEST Criteria](#invest-criteria)
- [Specifying for AI-Native and Agentic Systems](#specifying-for-ai-native-and-agentic-systems)

---

## Requirement Types

```mermaid
graph TD
    REQ["📋 Requirements"] --> BR["Business Requirements"]
    REQ --> BRL["Business Rules"]
    REQ --> UR["User Requirements"]
    REQ --> FR["Functional Requirements"]
    REQ --> NFR["Non-Functional Requirements"]
    REQ --> ADD["Additional Requirements"]

    ADD --> EI["External Interfaces"]
    ADD --> PSR["Physical Setting Requirements"]

    BR -->|"Why the product\nshould exist"| P["🖥️ Product"]
    FR -->|"What the product\nshould do"| P
    NFR -->|"How well the product\nshould function"| P
    UR -->|"How the user\ninteracts"| P

    style REQ fill:#dc2626,stroke:#b91c1c,color:#fff
    style BR fill:#f87171,stroke:#dc2626,color:#fff
    style FR fill:#f87171,stroke:#dc2626,color:#fff
    style NFR fill:#f87171,stroke:#dc2626,color:#fff
    style UR fill:#f87171,stroke:#dc2626,color:#fff
```

### Business Requirements
**Why** the product should exist — the product's reason for being.

### Business Rules
**How** the product should work under specific restrictions:
- Budgeting constraints
- Government regulations
- Brand uniformity requirements
- Privacy policies

### User Requirements
**How** the end-user should interact with the product — the expected user experience.

### Functional Requirements
**What** functions the product should do or support:
- Expressed with inputs, outputs, and process behavior
- Information flow diagrams provide the logic of the process

### Functional vs. Non-Functional Requirements

Following **ISO/IEC/IEEE 29148**, requirements must be necessary, verifiable, unambiguous, feasible, and traceable **upward** to a validated opportunity/outcome and **downward** to acceptance criteria and tests. Functional and non-functional requirements differ in origin, owner, and how they are verified:

| Dimension | Functional requirements | Non-functional requirements |
|:----------|:------------------------|:----------------------------|
| **Definition** | What the system must do: behaviors, features, and interactions | How the system must behave as a whole: quality attributes and constraints |
| **Typical origin** | User stories, Jobs-to-be-Done, workflow analysis | Quality standards, SLOs, regulation, architecture and platform decisions |
| **Primary owner** | Product manager with designer and engineer | Shared: PM sets targets with engineering, security, and operations |
| **Specification style** | User stories with scenario-based acceptance criteria | Measurable thresholds per quality attribute (SLOs or constraints) |
| **Verification** | Behavioral tests, BDD scenarios, acceptance testing | Load/chaos tests, security scans, accessibility audits, eval suites |
| **Failure consequence** | Users cannot complete the intended job | Outages, slowness, breaches, compliance penalties, loss of trust |

### Non-Functional Requirements
**How well** the product should function — quality attributes grounded in **ISO/IEC 25010** (including safety and flexibility updates). Express every NFR as a **measurable target with a context**, not a vague adjective, and allocate standing roadmap capacity for NFR work as a risk control:

| Quality Attribute | Description | Example measurable target & verification |
|:-----------------|:------------|:-----------------------------------------|
| **Accuracy** | Correctness of outputs | Domain error bounds verified in automated test suites |
| **Dependability** | Reliability and availability | `99.9%` monthly uptime + error budget; uptime & chaos exercises |
| **Security** | Protection of data and access | Zero unresolved high-severity findings; threat models & static/dependency scans |
| **Usability & Accessibility** | Ease of use, learnability, and inclusive access | **WCAG 2.2 Level AA** conformance; automated + assistive-technology testing |
| **Efficiency** | Resource usage optimization | Bounded CPU, memory, and inference cost per transaction |
| **Performance** | Response times and throughput | p95 interaction latency `< 200ms` at peak load; load testing & synthetic monitoring |
| **Maintainability** | Ease of modification and updates | Change lead time & test-coverage policy; delivery analytics & code review |
| **Compatibility & Privacy** | Supported platforms and data governance | Tested browser/API matrices; complete data inventory & retention checks |

### Additional Requirement Types

- **External Interfaces**: Map where the product sits in relation to external systems (use data flow diagrams)
- **Physical Setting Requirements**: Physical requirements for products in relation to their environment

---

## User Stories

A user story clearly outlines a specific software requirement in the product.

### User Story Format

> **As a** *[type of user]*,  
> **I want** *[an action]*,  
> **so that** *[a benefit/value]*.

### Example

> **As a** *new user*,  
> **I want** *to see a guided tutorial on first login*,  
> **so that** *I can quickly understand how to use the app's core features*.

---

## INVEST Criteria

Every well-written user story should satisfy the **INVEST** criteria:

```mermaid
graph LR
    I["🔗 Independent\nNo dependencies\non other stories"]
    N["🤝 Negotiable\nOpen to discussion\nand refinement"]
    V["💎 Valuable\nDelivers value to\nthe user or business"]
    E["📐 Estimatable\nCan be sized\nby the team"]
    S["📦 Small\nFits within a\nsingle sprint"]
    T["✅ Testable\nHas clear\nacceptance criteria"]

    I --> N --> V --> E --> S --> T

    style I fill:#dc2626,stroke:#b91c1c,color:#fff
    style N fill:#dc2626,stroke:#b91c1c,color:#fff
    style V fill:#dc2626,stroke:#b91c1c,color:#fff
    style E fill:#dc2626,stroke:#b91c1c,color:#fff
    style S fill:#dc2626,stroke:#b91c1c,color:#fff
    style T fill:#dc2626,stroke:#b91c1c,color:#fff
```

| Criterion | Meaning | Anti-Pattern |
|:----------|:--------|:-------------|
| **Independent** | Can be developed in any order | Stories that can only work if another is done first |
| **Negotiable** | Details can be discussed and refined | Over-specified stories locked down prematurely |
| **Valuable** | Delivers value to users or business | Technical tasks with no user-visible benefit |
| **Estimatable** | Team can reasonably estimate effort | Vague stories with undefined scope |
| **Small** | Completable within a single sprint | Epics disguised as stories |
| **Testable** | Has clear pass/fail criteria | Stories with ambiguous "done" definitions |

---

## Specifying for AI-Native and Agentic Systems

The requirement types, story format, and INVEST checks above are the classical baseline. They assume that, given the same inputs, the product does the same thing. A model does not. The same prompt can yield different valid answers, and an agent can take actions the story never named. Keep the classical spec, and add the rules in this section when the feature includes a model or an agent.

> [!NOTE]
> A deterministic feature does not need confidence tiers, tool permissions, or an inference budget. Do not paste this section into every story.

### Non-delegable PM specification review

Language models can draft stories from interview notes, expand epics, and suggest edge cases, compressing clerical authoring time. That creates a high-leverage failure mode: **an agent implementing an ambiguous or unvalidated story produces working code for the wrong behavior faster than before**. Specification-first workflows still rely on the classical requirements rule — specify verifiable behavior before building — and **human PM verification of scope, edge cases, and value rationale remains non-delegable**.

### Probabilistic functional rules

Functional requirements still describe inputs, outputs, and behavior. For a model, also define the routing:

| Confidence | What the product does |
|:-----------|:----------------------|
| **High** | The result may proceed automatically, inside the bounds already specified. |
| **Medium** | The result is an editable draft. A person confirms before it is committed. |
| **Low** | The product does not guess. It uses a deterministic fallback or asks for more input. |

Also write the **degradation** state: what the user sees when the model times out, has no supporting context, or would exceed the cost budget.

### Agentic story guardrails

An agent story is still a user story. It also states the bounds of autonomy:

- **Role.** What the agent is for, and what it is not allowed to decide.
- **Tool permissions.** Which tools it may call, and whether each call is read-only or may change data.
- **Step cap.** The maximum number of actions in one run, so a loop cannot continue without a new decision.
- **Stop condition.** The event that ends the run: success, a budget breach, a low-confidence result, or a required human approval.

### Non-functional requirements for a model feature

The quality-attribute table above still applies: accuracy, security, performance, and the rest. A model feature adds constraints that decide whether the feature is trustworthy and whether the business can afford to run it.

| Quality attribute | What to specify |
|:------------------|:----------------|
| **Valid and reliable** | The accuracy and error rate on an evaluation set, not a demo prompt |
| **Safe** | Behavior when the model should refuse, and the fallback when it cannot |
| **Secure and resilient** | What the model and its tools may access, and how a failure is contained |
| **Accountable and transparent** | Who owns the outcome, and which actions are logged |
| **Explainable** | What the user or an auditor can see about why a result was produced |
| **Privacy-enhanced** | Which data may be sent to a model, and what must stay inside the environment |
| **Fair** | Which groups are checked for unequal error, and what happens if a gap appears |
| **Cost budget** | Inference spend allowed per action, per user, or per period |
| **Latency budget** | The response time the experience must hold |
| **Auditability** | The record required to reconstruct a decision after the fact |

These rows come from the trustworthy-AI characteristics in the NIST AI Risk Management Framework, plus the cost and latency limits that decide viability. They do not delete the classical attributes.

### Dependencies that classical API lists miss

- **Prompt and context.** Output quality depends on the instructions and the data in view. A weak prompt is a product dependency, not a private engineering detail.
- **Agent-to-agent handoff.** Shared memory, permitted tools, and the order of handoff.
- **Platform.** The feature depends on a governed place to run. See [Platform as a Product](platform-as-product.md).

Acceptance of these requirements is property-based. See [Acceptance Criteria](acceptance-criteria.md). The PRD home for the same fields is [Product Document Essentials](../01-foundations/product-document-essentials.md).

---

## Related Pages

- ← [Requirements Solicitation](../02-discovery/requirements-solicitation.md) — How to gather requirements
- ← [Product Operating Principles](../01-foundations/product-operating-principles.md) — Why the specification is the intent
- → [Estimations & Velocity](estimations-velocity.md) — Estimating story effort
- → [Acceptance Criteria](acceptance-criteria.md) — Defining testable criteria
- → [Platform as a Product](platform-as-product.md) — The runtime an agent feature depends on
- → [Basic Terminology](../01-foundations/basic-terminology.md) — Core term definitions

---

## Sources & References

- Software Product Management Specialization — Coursera
- Legacy notes: `docs/legacy_notion_files/Requirements and User Stories`
- Research synthesis: `docs/research/From Code to Command.md`
- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`
- Standards: ISO/IEC/IEEE 29148 (Requirements Engineering), ISO/IEC 25010 (Product Quality), W3C WCAG 2.2
- NIST AI Risk Management Framework — [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
