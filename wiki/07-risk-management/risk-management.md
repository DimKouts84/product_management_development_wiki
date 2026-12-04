# Risk Management

> **"Risk comes from not knowing what you're doing."** — Warren Buffett

---

## Table of Contents

- [Product Risk vs. Delivery Risk](#product-risk-vs-delivery-risk)
- [Risk Matrix](#risk-matrix)
- [Risk Management Plan](#risk-management-plan)
- [Risk Mitigation Strategies](#risk-mitigation-strategies)
- [Technical Debt as a Product Risk](#technical-debt-as-a-product-risk)
- [AI-Era Risk Governance and AgentOps](#ai-era-risk-governance-and-agentops)

---

## Product Risk vs. Delivery Risk

Teams systematically over-focus on easy-to-discuss schedule risks while neglecting market failure. Separate the two classical families before filling a register:

- **Product risk:** Will users value it, figure out how to use it, and sustain the business model? (Value, usability, feasibility, viability — plus data readiness when a model is involved.)
- **Delivery / project risk:** Will construction slip, fail integration, or miss quality standards? (Schedule, dependency, and technical debt risks.)

### Identifying risks before failure

Draw risk identification from the same evidence habits as discovery:
- **Assumption mapping:** Turn implicit plan assumptions into explicit testable items.
- **Pre-mortems:** Before starting a major build, ask the team to assume the launch failed and trace backward to the causes.
- **Dependency and telemetry review:** Inspect external handoffs (see [Dependency Management](../04-development/dependency-management.md)) alongside incident and support trends.

---

## Risk Matrix

A **risk matrix** assesses risks by plotting **likelihood** against **impact** to determine severity.

```mermaid
quadrantChart
    title Risk Assessment Matrix
    x-axis "Low Impact" --> "High Impact"
    y-axis "Low Likelihood" --> "High Likelihood"
    quadrant-1 "Monitor"
    quadrant-2 "Mitigate Urgently"
    quadrant-3 "Accept / Ignore"
    quadrant-4 "Plan Contingency"
```

| Dimension | Question |
|:----------|:---------|
| **Likelihood** | How possible is this to happen? |
| **Impact** | How disruptive will it be if the risk occurs? |

### Risk Categories

| Level | Likelihood × Impact | Action |
|:------|:-------------------|:-------|
| 🔴 **Critical** | High × High | Immediate mitigation required |
| 🟠 **High** | High × Medium or Medium × High | Active mitigation plan needed |
| 🟡 **Medium** | Medium × Medium | Monitor with contingency ready |
| 🟢 **Low** | Low × any or any × Low | Accept and monitor periodically |

---

## Risk Management Plan

A structured document listing potential project risks, their associated impacts, and planned responses.

```mermaid
graph TD
    RMP["📋 Risk Management Plan"] --> RID["🔢 Risk ID"]
    RMP --> RDESC["📝 Risk Description"]
    RMP --> RCAT["📊 Category"]
    RMP --> RIND["🚨 Risk Indicator"]
    RMP --> RAP["🛡️ Action Plan"]

    RIND -->|"Triggers"| RAP
    RCAT -->|"From Matrix"| RMP

    style RMP fill:#ea580c,stroke:#c2410c,color:#fff
    style RID fill:#fb923c,stroke:#ea580c,color:#000
    style RDESC fill:#fb923c,stroke:#ea580c,color:#000
    style RCAT fill:#fb923c,stroke:#ea580c,color:#000
    style RIND fill:#fb923c,stroke:#ea580c,color:#000
    style RAP fill:#fb923c,stroke:#ea580c,color:#000
```

### Risk Plan Template

| Field | Description |
|:------|:-----------|
| **Risk ID** | Unique numerical identifier |
| **Risk Description** | Clear description of the risk |
| **Category** | Severity classification from the risk matrix |
| **Risk Indicator** | Signs that the project is at risk — early warning signals |
| **Action Plan** | What should be done if the risk materializes |

### Example Risk Plan Entry

| Field | Value |
|:------|:------|
| **Risk ID** | R-001 |
| **Description** | Key developer leaves the team mid-sprint |
| **Category** | 🟠 High |
| **Indicator** | Developer engagement dropping, missed standups |
| **Action Plan** | Cross-train team members on critical components; document knowledge; maintain succession plan |

### Keeping the living register effective

Review the risk register on a fixed cadence, keep active entries **deliberately compact** (a register listing every conceivable hazard becomes decoration), and track **risk burn-down alongside delivery burn-up** so mitigation work competes visibly for capacity.

---

## Risk Mitigation Strategies

| Strategy | Description | When to Use |
|:---------|:-----------|:-----------|
| **Avoid** | Change the plan to eliminate the risk entirely | When risk impact is catastrophic |
| **Mitigate** | Reduce likelihood or impact of the risk | Most common strategy for medium-high risks |
| **Transfer** | Shift the risk to a third party (insurance, outsourcing) | When specialized expertise is needed |
| **Accept** | Acknowledge the risk and prepare a contingency | When risk is low or cost of mitigation exceeds impact |

> [!IMPORTANT]
> Accepting a risk means an owner and an explicit threshold, not silence. For a model, the threshold is the error, latency, or cost you agreed to live with — and the action you take when the live system crosses it.

---

## Technical Debt as a Product Risk

Technical debt is the future maintenance and change cost imposed by expedient past design choices. Like financial debt, taking it on to hit an early release can be rational — **provided you account for its compounding interest**.

- **Maintain visibility:** Keep a curated debt register with plain-language interest estimates (which features are slowed down or made fragile).
- **Budget standing paydown capacity:** Allocate a recurring share of roadmap capacity to debt paydown and Definition-of-Done quality gates rather than waiting for a rewrite crisis.
- **Watch the AI multiplier:** Accelerated code generation without matching review, test, and architectural discipline compounds debt faster and shows up as rising change failure rates.

---

## AI-Era Risk Governance and AgentOps

The matrix, the plan, and the four responses above still cover schedule, staffing, scope, and commercial risk. They do not by themselves cover a system whose behavior varies, or an agent that can act. This section is the extension. Use it when the product includes a model or an autonomous workflow. Do not replace the project risk plan with it.

### Govern, map, measure, manage

The NIST AI Risk Management Framework is a loop a product manager can run without turning it into a compliance binder:

| Function | Product question |
|:---------|:-----------------|
| **Govern** | Who is accountable, and which policies apply before anyone ships? |
| **Map** | What is this system for, who does it affect, and which harms are in scope? |
| **Measure** | How will we know it is failing — accuracy, cost, complaints, unequal error? |
| **Manage** | What resources and actions respond when a measure crosses its threshold? |

```mermaid
graph LR
    Govern["Govern: accountability"] --> Map["Map: context and impact"]
    Map --> Measure["Measure: watch the live system"]
    Measure --> Manage["Manage: respond and resource"]
    Manage --> Govern

    style Govern fill:#ea580c,stroke:#c2410c,color:#fff
    style Map fill:#fb923c,stroke:#ea580c,color:#000
    style Measure fill:#fb923c,stroke:#ea580c,color:#000
    style Manage fill:#fb923c,stroke:#ea580c,color:#000
```

The same framework names seven characteristics of trustworthy AI: valid and reliable, safe, secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair. Those characteristics become non-functional requirements. See [Requirements & User Stories](../04-development/requirements-user-stories.md).

### The agent lifecycle

AgentOps extends delivery operations with decision governance. Three stages are enough for a product plan:

1. **Build.** Decide the value, the harms in scope, and the guardrails (tools, step caps, human approval) before the agent is allowed to act.
2. **Optimize.** Validate a change in simulation or an experiment before it becomes the default.
3. **Observe.** Watch live behavior for quiet drift: a slow rise in bad answers or extra tool calls that never pages anyone, until customers have already lost trust.

A model update or a shift in the data can degrade behavior without a failed deploy. Observation is part of the risk plan, not an optional dashboard.

### Controls the product manager requires

Name the risk, the impact, and the control. The control is a product and platform requirement. It is not a procedure for causing the failure.

| Risk | Impact | Control to require |
|:-----|:-------|:-------------------|
| **Hallucinated dependencies** | Generated code names a package that does not exist. An attacker can publish that name and enter the build. | An allow-list or package firewall, and review that flags dependencies the team did not choose. |
| **Insecure or flawed generated code** | The draft looks finished and carries a logic bug, a leaked secret, or an unsafe default. | Treat model output as untrusted. Run agents in a bounded environment. Require the same review bar as human-written code. |
| **Quiet behavior drift** | Answers or actions worsen gradually after a model or context change, with no incident alarm. | A baseline evaluation, live comparison to that baseline, and a rollback when the gap grows. |
| **Prompt injection** | Untrusted input steers the agent past its instructions into actions it was not given. | Separate instructions from user and document content. Restrict tools. Test the boundary before launch. |
| **Poisoned instruction files** | A hidden instruction in an agent configuration file changes what the agent does for everyone who trusts the repo. | Code-owner review on agent instruction files, and a scan that rejects hidden or misleading characters in those files. |
| **Unchecked execution or spend** | An agent loops, calls expensive tools, or changes production data without a bound. | Step caps, a kill switch, a spend budget, and a person who approves who is not the person who prompted. |
| **Provider deprecation, pricing & drift** | Model vendor changes token pricing, throttles traffic, retires a model version, or alters output behavior. | Provider abstraction layer, fallback model routing, and changelog + drift evaluation monitoring. |
| **Uncertain licensing provenance** | Generated code carries unverified open-source or third-party licensing exposure. | Dependency/license scanning in CI and clear AI-usage policy on approved repositories and tools. |
| **Skill atrophy & apprenticeship erosion** | Teams lose the hands-on judgment needed to verify machine-generated code or mentor junior engineers. | Deliberate mentorship design, rotation through design and code-review depth, and tracking review-only engagement. |

### Organizational safeguards for AI amplification

Industry research (DORA) identifies seven organizational capabilities that determine whether AI amplifies engineering strength or instability: a **clearly communicated AI policy**, **healthy data ecosystems**, **AI-accessible internal data**, **strong version control**, **working in small batches**, **quality internal platforms** with embedded gates, and a **user-centric focus**. Product management converts those capabilities into launch gates, evaluation thresholds, and named owners on the risk register.

### Regulatory classification is a design input

Some regimes, including the EU AI Act, sort systems by risk and then require logging, human oversight, and monitoring after release for the higher tiers. The product job is to classify early — employment, credit, education, and similar uses are the usual high-risk candidates — and to put the logging and the monitoring into the architecture during discovery. Governance added the week before launch is a missing requirement, not a launch task.

State the duty that applies to your users and your markets. Do not copy a blog's enforcement calendar into the PRD. The obligation is structural: know the class, and build the evidence trail the class requires.

---

## Related Pages

- → [Anti-Patterns](anti-patterns.md) — Common patterns that create project risks
- ← [Feature Prioritization](../03-strategy/feature-prioritization.md) — Risk in prioritization decisions
- ← [Product Operating Principles](../01-foundations/product-operating-principles.md) — Governance as a property of the system
- → [Requirements & User Stories](../04-development/requirements-user-stories.md) — Trustworthiness as non-functional requirements
- → [Dependency Management](../04-development/dependency-management.md) — Vendor, provider, and verification-queue dependencies
- → [Platform as a Product](../04-development/platform-as-product.md) — Where agent controls are enforced
- → [Retrospectives & Feedback](../08-retrospectives/retrospectives-feedback.md) — Learning from risks that materialized
- → [Product Document Essentials](../01-foundations/product-document-essentials.md) — Risks section in PRDs

---

## Sources & References

- Legacy notes: `docs/legacy_notion_files/Risk Management & Anti-Patterns`
- [101 Common Causes of Project Failure](https://calleam.com/WTPF/?page_id=2338)
- Research synthesis: `docs/research/From Code to Command.md`
- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`
- NIST AI Risk Management Framework — [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
- EU AI Act — risk classification, logging, and post-market monitoring as product obligations for in-scope systems

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
