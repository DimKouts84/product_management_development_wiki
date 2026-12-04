# Product Document Essentials & Cheatsheet

> A well-structured PRD aligns every stakeholder on **what** to build, **why**, and **how success is measured**.

---

## Table of Contents

- [What is a PRD?](#what-is-a-prd)
- [PRD Structure Overview](#prd-structure-overview)
- [Section-by-Section Guide](#section-by-section-guide)
- [AI-Native PRD Extensions](#ai-native-prd-extensions)
- [PRD Quality Checklist](#prd-quality-checklist)

---

## What is a PRD?

A **Product Requirements Document (PRD)** is the foundational document that captures the purpose, features, functionality, and behavior of a product or feature. It serves as the single source of truth for engineering, design, QA, and business stakeholders.

---

## PRD Structure Overview

```mermaid
graph TD
    PRD["📄 Product Requirements Document"] --> A["1. Introduction & Overview"]
    PRD --> B["2. Objectives"]
    PRD --> C["3. Scope"]
    PRD --> D["4. Functional Requirements"]
    PRD --> E["5. Non-Functional Requirements"]
    PRD --> F["6. UI/UX Requirements"]
    PRD --> G["7. Dependencies"]
    PRD --> H["8. Assumptions & Constraints"]
    PRD --> I["9. Acceptance Criteria"]
    PRD --> J["10. Risks & Mitigation"]
    PRD --> K["11. Timeline & Milestones"]
    PRD --> L["12. Team & Stakeholders"]
    PRD --> M["13. Approval & Sign-off"]
    PRD --> N["14. Version History"]

    A -.->|"Sets context for"| B
    B -.->|"Defines goals for"| C
    C -.->|"Bounds"| D
    D -.->|"Qualified by"| E
    E -.->|"Visualized in"| F
    I -.->|"Tested against"| D

    style PRD fill:#7c3aed,stroke:#6d28d9,color:#fff
    style A fill:#a78bfa,stroke:#7c3aed,color:#fff
    style D fill:#a78bfa,stroke:#7c3aed,color:#fff
    style I fill:#a78bfa,stroke:#7c3aed,color:#fff
```

---

## Section-by-Section Guide

Sections 1–14 are the baseline for every product. A deterministic feature uses only this guide. When a feature includes a model or an autonomous agent, keep this structure and add the fields in [AI-Native PRD Extensions](#ai-native-prd-extensions).

### 1. Introduction & Overview
- Briefly describe the purpose of the software product
- Provide an overview of intended users and stakeholders
- Provide an overview of intended market (TAM, SAM, etc.)

### 2. Objectives
- Clearly state the goals and objectives of the product
- Define what problems the product aims to solve

### 3. Scope
- Define the boundaries of the project
- Specify what features will be included **and excluded**

### 4. Functional Requirements
- Detail specific features and functionalities
- Use [user stories](../04-development/requirements-user-stories.md) or use cases
- Prioritize features based on importance

### 5. Non-Functional Requirements
- Performance, scalability, security, and regulatory compliance
- Usability, accessibility, and localization needs

### 6. UI/UX Requirements
- Describe the look and feel of the software
- Include wireframes, mockups, or prototypes
- See [User Interaction & Design](../05-design/user-interaction-design.md)

### 7. Dependencies
- Identify external systems, APIs, or libraries
- Outline integration points with other systems

### 8. Assumptions & Constraints
- Document assumptions made during requirement gathering
- List constraints: budget, timeline, resources

### 9. Acceptance Criteria
- Define conditions for each requirement to be considered fulfilled
- Provide clear criteria for testing and validation
- See [Acceptance Criteria](../04-development/acceptance-criteria.md)

### 10. Risks & Mitigation Strategies
- Identify potential risks to the project's success
- Propose strategies to mitigate or manage these risks
- See [Risk Management](../07-risk-management/risk-management.md)

### 11. Timeline & Milestones
- Outline project timeline including key milestones
- Specify dependencies affecting the schedule
- See [Roadmap Planning](../03-strategy/roadmap-planning.md)

### 12. Team & Stakeholder Information
- List key stakeholders involved in the project
- Specify roles and responsibilities

### 13. Approval & Sign-off
- Define the review and approval process
- Include space for stakeholder acknowledgement

### 14. Version History
- Maintain a record of changes over time
- Include dates and descriptions of revisions

---

## AI-Native PRD Extensions

> [!NOTE]
> Skip this section when the feature has no model and no agent. Do not add confidence tiers or inference budgets to a deterministic workflow.

These fields extend the numbered sections above. They do not replace them.

### Extending Section 4 — Functional Requirements
State how uncertain output is allowed to behave:

- **Confidence tiers.** High confidence may proceed automatically. Medium confidence is shown as an editable draft. Low confidence routes to a deterministic fallback.
- **Graceful degradation.** Define the safe behavior when the model has no answer, times out, or exceeds its cost budget.
- **Agent bounds.** Name the agent's role, which tools it may call (read versus write), a maximum number of steps, and the condition that stops the run.

### Extending Section 5 — Non-Functional Requirements
Keep performance, security, usability, and compliance. For a model feature, also set:

- **Trustworthiness.** Validity, safety, security, accountability, explainability, privacy, and fairness — each as a checkable constraint, not a slogan. See [Requirements & User Stories](../04-development/requirements-user-stories.md).
- **Cost and latency budgets.** Inference cost and response time are viability constraints. A feature that is accurate and too expensive to run is not viable.
- **Auditability.** Which actions are logged, and who can reconstruct why the system acted.

### Extending Section 7 — Dependencies
Classical dependencies are systems, APIs, and libraries. Add:

- **Prompt and context quality.** The output depends on the instructions and the data the model sees.
- **Agent handoffs.** Shared memory, tool access, and the order of handoff between agents.
- **Governed platform.** The feature depends on an execution layer that injects secrets, records actions, and can roll back. See [Platform as a Product](../04-development/platform-as-product.md).

### Extending Sections 9 and 10 — Acceptance and Risk
- Acceptance criteria assert **properties** of a generative result, not an exact string. See [Acceptance Criteria](../04-development/acceptance-criteria.md).
- Risks include model and agent behavior, not only schedule and staffing. See [Risk Management](../07-risk-management/risk-management.md).

---

## PRD Quality Checklist

| ✅ | Check |
|:--:|:------|
| ☐ | Problem statement is clearly defined |
| ☐ | Target users and personas are identified |
| ☐ | Success metrics are measurable and time-bound |
| ☐ | Scope includes explicit exclusions |
| ☐ | Functional requirements use user story format |
| ☐ | Non-functional requirements specify measurable thresholds |
| ☐ | Dependencies are identified with fallback plans |
| ☐ | Risks are assessed with mitigation strategies |
| ☐ | Acceptance criteria follow Given-When-Then format |
| ☐ | Timeline includes buffer for unknowns |
| ☐ | All stakeholders have reviewed and signed off |

### Additional Checks for AI-Native Features

Apply this second list only when the feature includes a model or an agent.

| ✅ | Check |
|:--:|:------|
| ☐ | Confidence tiers and the fallback path are written |
| ☐ | Degradation behavior is defined for timeout, empty context, and budget breach |
| ☐ | Agent tools, step caps, and stop conditions are explicit |
| ☐ | Cost and latency budgets are numeric |
| ☐ | Acceptance criteria assert properties, not an exact generated string |
| ☐ | Data readiness and the acceptable error bar are recorded, or explicitly out of scope |

---

## Related Pages

- → [Product Operating Principles](product-operating-principles.md) — When a spec is the intent artifact
- → [Basic Terminology](basic-terminology.md) — Terms used throughout PRDs
- → [Requirements & User Stories](../04-development/requirements-user-stories.md) — Writing effective functional requirements
- → [Acceptance Criteria](../04-development/acceptance-criteria.md) — Defining testable completion criteria
- → [Risk Management](../07-risk-management/risk-management.md) — Risk frameworks for PRDs
- → [Platform as a Product](../04-development/platform-as-product.md) — The governed runtime a model feature depends on

---

## Sources & References

- Software Product Management Specialization — Coursera
- Legacy notes: `docs/legacy_notion_files/Product Document Essentials & Cheatsheet`
- Research synthesis: `docs/research/From Code to Command.md`

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
