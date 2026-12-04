# Product Operating Principles

> **A product manager decides what is worth building, specifies it so people and machines can execute it, and checks that value actually moved.**

---

## Table of Contents

- [The Core Product Management Job](#the-core-product-management-job)
- [The Four Product Risks](#the-four-product-risks)
- [Classical vs. AI-Native Operating Model](#classical-vs-ai-native-operating-model)
- [Five Operating Principles](#five-operating-principles)
- [Keeping Process Lightweight](#keeping-process-lightweight)
- [Where to Go Next](#where-to-go-next)

---

## The Core Product Management Job

Product management is accountable for three things, whether the team writes every line by hand or delegates execution to coding agents:

1. **Choose the problem.** An opportunity is a problem worth solving for a defined user. A solution is a feature, story, or model behavior proposed in response. Shipping a solution that nobody needed is a failed product, even when the build was fast.
2. **Specify the intent.** The specification — the PRD, the stories, and the constraints — is what engineering, design, and any assisting system execute against. Ambiguous intent produces confident work on the wrong thing.
3. **Verify the outcome.** Outputs are what the team produced: stories closed, points burned, commits merged, interviews held. Outcomes are what changed for the user or the business: a job completed, retention held, revenue earned, a risk kept inside an agreed bound.

> [!IMPORTANT]
> Activity is not the result. A week of interviews, a full sprint, or a burst of generated code can all be high output and zero outcome.

### Technical Product Management and Dual-Track Agile

**Technical product management (TPM)** applies this same accountability to products whose success turns on technical decisions — APIs, developer platforms, infrastructure, data pipelines, and machine-learning systems. A TPM is defined less by writing production code than by reasoning clearly enough about architecture, data, and delivery mechanics to evaluate engineering trade-offs against user and business outcomes.

In practice, teams pair **discovery** and **delivery** inside one unit through **dual-track agile**: one continuous track reduces problem and solution uncertainty while the parallel track builds, verifies, and ships items that already cleared discovery.

```mermaid
graph LR
    Problem["Choose the problem"] --> Spec["Specify the intent"]
    Spec --> Build["Execute the work"]
    Build --> Check["Verify the outcome"]
    Check -->|"Evidence changes the problem"| Problem

    style Problem fill:#7c3aed,stroke:#6d28d9,color:#fff
    style Spec fill:#a78bfa,stroke:#7c3aed,color:#fff
    style Build fill:#dc2626,stroke:#b91c1c,color:#fff
    style Check fill:#059669,stroke:#047857,color:#fff
```

---

## The Four Product Risks

Every initiative carries the same questions. The first three apply to every product. The fourth applies when a model or an agent is part of the solution.

| Risk | Question | Where the wiki goes deep |
|:-----|:---------|:-------------------------|
| **Desirability** | Do the target users have this problem, and will they adopt this response to it? | [User Research](../02-discovery/user-research.md) |
| **Viability** | Can the business sustain the cost, the margin, and the legal exposure? | [Market Analysis](../02-discovery/market-analysis.md), [Go-to-Market](../03-strategy/go-to-market.md) |
| **Feasibility** | Can the team build and operate it reliably with the technology, skills, and platform available now? | [Requirements & User Stories](../04-development/requirements-user-stories.md), [Platform as a Product](../04-development/platform-as-product.md) |
| **Data readiness** | When a model is involved: is the data complete, current, consistent, and legal to use — and is there an agreed bar for accuracy, latency, cost, and error? | [User Research](../02-discovery/user-research.md), [Agentic RAG & Data Architecture](../04-development/agentic-rag-data-architecture.md) |

> [!NOTE]
> Data readiness is an AI-era extension of feasibility, not a replacement for desirability or viability. A model that is accurate on the wrong problem is still the wrong product. A model that is desired but too expensive to run is not viable.

---

## Classical vs. AI-Native Operating Model

Classical product practice assumes a deterministic system: given the same inputs and the same code, the behavior is the behavior you specified. AI-era practice keeps that discipline and adds rules for outputs that vary, agents that act, and a supervision cost that story points written for human construction do not capture.

| Dimension | Classical (deterministic) | AI-era (probabilistic and agentic) |
|:----------|:--------------------------|:-----------------------------------|
| **Primary intent artifact** | PRD, stories, and designs that describe exact behavior. Code is the implementation of that intent. | The specification remains the intent, and it must also govern uncertainty: confidence tiers, fallbacks, tool limits, and stop conditions. |
| **Discovery cadence** | Research often arrives in batches before a build, then pauses. | Discovery stays weekly. Evidence from behavior and from conversation is read together. |
| **Requirements** | Functional behavior is specified as inputs, outputs, and rules. | The same structure, plus routing when confidence is high, medium, or low, and degradation when the model has no answer. |
| **Verification** | A test asserts the expected result. | A test asserts properties that must hold. Exact-string matching on a generative result is a false pass or a brittle fail. |
| **Risk posture** | Likelihood and impact, then avoid, mitigate, transfer, or accept. | The same matrix, plus governance built into the platform and the agent lifecycle rather than applied after launch. |
| **Infrastructure** | Application pipelines the team operates. | A product-minded internal platform that application teams consume, including a governed place for agents to run. |

> [!TIP]
> If a feature has no model and no agent, stay on the classical column. Do not add confidence tiers, inference budgets, or agent stop conditions to a deterministic workflow.

> [!NOTE]
> **What empirical evidence actually shows about AI coding speed.** Controlled trials and industry telemetry do not support a uniform speedup claim: isolated, well-specified greenfield tasks have measured large speedups, whereas experienced maintainers working on complex, mature repositories have measured slowdowns alongside an overestimate of perceived speed. Longitudinal industry telemetry (such as the DORA program) frames AI as an **organizational amplifier**: it accelerates throughput in teams with strong specification, testing, and small-batch habits, and increases change failures and rework where those foundations are weak.

---

## Five Operating Principles

These principles are the map. Each one is short on purpose. The linked page holds the technique.

### 1. Discover continuously, and validate data before you commit a model

Replace quarterly research spikes with a weekly loop: surface problems, pick the riskiest assumption, and kill or keep it before engineering spend. When the solution depends on a model, add a data and performance gate before the build. See [User Research](../02-discovery/user-research.md).

### 2. Specify intent, and specify the boundaries of uncertain behavior

Write the problem, the user, the behavior, and the exclusions in the PRD and the stories. When behavior is probabilistic, the spec also states what happens at each confidence level and how an agent is allowed to act. See [Product Document Essentials](product-document-essentials.md) and [Requirements & User Stories](../04-development/requirements-user-stories.md).

### 3. Embed governance in the system

Project risk still uses a matrix and a response plan. Model and agent risk is designed in: who is accountable, what the system may do, how you will notice drift, and what stops a runaway action. See [Risk Management](../07-risk-management/risk-management.md).

### 4. Measure outcomes, and treat delivery speed as system health

Pirate metrics answer whether the product creates value. Sprint velocity and commit counts answer how the build system is moving. Neither score replaces the other, and neither is a target for individual performance. See [Estimations & Velocity](../04-development/estimations-velocity.md) and [Success Metrics](../06-metrics/success-metrics.md).

### 5. Stand on a platform that is itself a product

Application teams should inherit security, audit, and a supported path rather than rebuild infrastructure for every feature. Agents need that path even more, because they must not hold production credentials or spend without a bound. See [Platform as a Product](../04-development/platform-as-product.md).

```mermaid
graph TD
    Job["Core job: problem, intent, outcome"] --> P1["1. Discover continuously"]
    Job --> P2["2. Specify intent and boundaries"]
    Job --> P3["3. Embed governance"]
    Job --> P4["4. Measure outcomes"]
    Job --> P5["5. Stand on a platform"]

    P1 --> UR["02 · User Research"]
    P2 --> PRD["01 · PRD and 04 · Stories"]
    P3 --> Risk["07 · Risk Management"]
    P4 --> Metrics["04 · Velocity and 06 · Success Metrics"]
    P5 --> Plat["04 · Platform as a Product"]

    style Job fill:#7c3aed,stroke:#6d28d9,color:#fff
    style P1 fill:#a78bfa,stroke:#7c3aed,color:#fff
    style P2 fill:#a78bfa,stroke:#7c3aed,color:#fff
    style P3 fill:#a78bfa,stroke:#7c3aed,color:#fff
    style P4 fill:#a78bfa,stroke:#7c3aed,color:#fff
    style P5 fill:#a78bfa,stroke:#7c3aed,color:#fff
    style UR fill:#059669,stroke:#047857,color:#fff
    style PRD fill:#dc2626,stroke:#b91c1c,color:#fff
    style Risk fill:#ea580c,stroke:#c2410c,color:#fff
    style Metrics fill:#0891b2,stroke:#0e7490,color:#fff
    style Plat fill:#dc2626,stroke:#b91c1c,color:#fff
```

---

## Keeping Process Lightweight

Every framework in this wiki — personas, INVEST stories, story points, risk registers — exists to improve a product decision. None of them is valuable as a ritual. When a backlog is packed with compliant user stories tied to no validated problem, or estimation meetings produce numbers no decision consults, the team has traded judgment for ceremony.

Alternative lightweight styles, such as **Shape Up** (shaped pitches, appetite-based scoping instead of fine-grained estimates, and fixed build cycles), reinforce the same lesson: keep the underlying discipline — clear problem framing, testable boundaries, small batches — and drop any ceremony that cannot name the decision it improves.

---

## Where to Go Next

| If you need to… | Start here |
|:----------------|:-----------|
| Share a vocabulary with the team | [Basic Terminology](basic-terminology.md) |
| Write the document that aligns stakeholders | [Product Document Essentials](product-document-essentials.md) |
| Learn who the user is and how to study them | [User Research](../02-discovery/user-research.md) |
| Turn evidence into a backlog | [Requirements Solicitation](../02-discovery/requirements-solicitation.md) |
| Decide what to build and when | [Feature Prioritization](../03-strategy/feature-prioritization.md) |
| Check whether value moved | [Success Metrics](../06-metrics/success-metrics.md) |

---

## Related Pages

- → [Basic Terminology](basic-terminology.md) — Shared vocabulary, including AI-era terms
- → [Product Document Essentials](product-document-essentials.md) — Classical PRD structure and AI-native add-ons
- → [User Research](../02-discovery/user-research.md) — Continuous discovery and the data-readiness gate
- → [Requirements & User Stories](../04-development/requirements-user-stories.md) — Specifying deterministic and probabilistic behavior
- → [Dependency Management](../04-development/dependency-management.md) — Mapping, decoupling, and provider dependencies
- → [Estimations & Velocity](../04-development/estimations-velocity.md) — Story points, flow metrics, and verification cost
- → [Platform as a Product](../04-development/platform-as-product.md) — Internal platform and governed agent execution
- → [Risk Management](../07-risk-management/risk-management.md) — Project risk, technical debt, and AI-era governance
- → [Success Metrics](../06-metrics/success-metrics.md) — Product outcomes versus delivery telemetry

---

## Sources & References

- Research synthesis: `docs/research/From Code to Command.md`
- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`
- NIST AI Risk Management Framework — [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
- Product risk framing adapted from desirability, viability, and feasibility, with data readiness as the model-specific extension

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
