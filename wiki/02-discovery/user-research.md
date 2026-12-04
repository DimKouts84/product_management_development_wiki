# User Research

> **Understand the users of the product/feature — who they are, what they need, and how to reach them.**

---

## Table of Contents

- [Define Users](#define-users)
- [Persona Development](#persona-development)
- [User Research Methods](#user-research-methods)
- [User Segment Prioritization](#user-segment-prioritization)
- [Continuous Discovery](#continuous-discovery)
- [AI-Era Discovery](#ai-era-discovery)

---

## Define Users

Before building any product or feature, clearly define who will use it:

- **End-Users**: Are there primary and secondary users?
- **Personas**: Who are the users and what characterizes them?
- **User Journey**: How do users discover, adopt, and use the product?

```mermaid
graph TD
    U["👥 Target Users"] --> EU["End/Primary Users"]
    U --> SU["Secondary Users"]

    EU --> P["🧩 Persona Development"]
    SU --> P

    P --> GEO["🌍 Geography & Restrictions"]
    P --> SEG["📊 User Segmentation"]
    P --> RES["🔬 User Research"]

    SEG --> PRI["⚖️ Segment Prioritization"]
    RES --> PRI

    style U fill:#059669,stroke:#047857,color:#fff
    style P fill:#34d399,stroke:#059669,color:#000
    style PRI fill:#6ee7b7,stroke:#34d399,color:#000
```

---

## Persona Development

Target personas represent the **end users** the product must win—keep them separate from **buyers** and administrative stakeholders whose incentives differ.

### Classical Fictional vs. Hybrid Data-Driven Personas

Classical fictional archetypes can go stale quickly or encode team stereotypes. Modern product teams combine narrative clarity with empirical validation:

| Persona style | Basis | Strength | Guardrail |
|:--------------|:------|:---------|:----------|
| **Classical (fictional archetype)** | Qualitative interviews and team synthesis | Useful for early-stage products or brand-new segments with thin telemetry | Do not treat static slide decks as permanent truth |
| **Hybrid data-driven persona** | Behavioral analytics/CRM clusters + qualitative motivational texture | Grounded in observed behavior while preserving empathy | Attach an explicit **data provenance note**, **review date**, and **authorized decision scope** |

### Geographical Characteristics & Restrictions

- Where is this product launched?
- Are there legal restrictions (e.g., GDPR, regulatory requirements)?
- Cultural considerations for different markets

### User Segmentation

| Dimension | Questions to Answer |
|:----------|:-------------------|
| **Demographics** | Age, gender, other demographic characteristics |
| **Psychographics** | Interests (sports, dietary preferences, pet ownership, family status) |
| **Accessibility** | Technology access, disabilities, tech literacy, platform preference |
| **Influence** | Peer pressure, celebrity endorsements, community trends |

> [!TIP]
> Build a **User Segmentation Matrix** that cross-references demographics with psychographics to identify your most valuable micro-segments.

---

## User Research Methods

```mermaid
graph LR
    UR["🔬 User Research"] --> QT["Quantitative"]
    UR --> QL["Qualitative"]

    QT --> SV["📋 Surveys"]
    QT --> AD["📊 Analytics & App Data"]
    QT --> UT["🧪 Usability Tests"]

    QL --> II["🎤 Individual Interviews"]
    QL --> GI["👥 Group Interviews"]
    QL --> AI["🏢 Association Interviews"]

    QT --> ED["Existing Data"]
    ED --> LG["📈 Logs & App Data"]
    ED --> CRM["🎫 CRM & Support Tickets"]

    style UR fill:#059669,stroke:#047857,color:#fff
    style QT fill:#34d399,stroke:#059669,color:#000
    style QL fill:#34d399,stroke:#059669,color:#000
```

### Quantitative Methods
- **Surveys**: Contact surveys for broad reach
- **Analytics**: Logs, app data, behavioral metrics
- **CRM Data**: Customer support tickets, user feedback

### Qualitative Methods
- **Individual Interviews**: One-on-one deep dives
- **Group Interviews**: Focus groups for shared experiences
- **Association Interviews**: Industry-specific group feedback
- **Usability Testing**: Observing real users with the product

### The 2D Methods Portfolio (Triangulation)

Research methods span two axes: **Attitudinal vs. Behavioral** (what users say vs. what they do) and **Qualitative vs. Quantitative** (why/how vs. how much/how often). Single-quadrant conclusions fail on novel products and unfamiliar segments—triangulate across corners before committing engineering capacity:

| | Qualitative (Why & How) | Quantitative (How Many & How Much) |
|:---|:------------------------|:-----------------------------------|
| **Attitudinal (What users say)** | Individual interviews, contextual inquiry | Surveys, PMF questionnaires |
| **Behavioral (What users do)** | Usability testing, session observation | Product analytics, telemetry, A/B experiments |

### Interview Signal Quality & Research Operations

Three rules keep continuous interviewing reliable:
1. **Ask about past behavior, not future intentions** — hypothetical "would you use X?" questions are weak predictors of behavior.
2. **Screen and log compensation** — recruit from the target population with explicit screening criteria and track incentives to avoid professional-respondent bias.
3. **Synthesize in a shared repository** — insight should compound across the team rather than vanish into personal notes.

Maintain a lightweight **Research Operations Register** recording informed consent, data minimization, retention periods, deletion rights, and whether third-party AI services process transcripts (see GDPR and privacy baselines).

---

## User Segment Prioritization

Rank your user segments to focus resources on the highest-value groups:

| Factor | Description | Weight |
|:-------|:-----------|:------:|
| **Market Size** | Total potential users in this segment | High |
| **Frequency** | How often this segment uses the product | High |
| **Spend** | Willingness and ability to pay | Medium |
| **Goals & Motivations** | Urgency and alignment with product value | High |

> [!NOTE]
> Combine segment prioritization with [Market Analysis](market-analysis.md) data to validate segment sizes and competitive positioning.

---

## Continuous Discovery

The methods above still apply. What changes in a healthy product practice is the **cadence**. Discovery is not a phase that ends when development starts. It is a weekly loop: notice a problem, name the riskiest assumption, test that assumption, and only then spend engineering time.

```mermaid
graph TD
    Signals["Signals: behavior, tickets, interviews"] --> Opp["Opportunity and the riskiest assumption"]
    Opp --> Test["Small test this week"]
    Test --> Decide{"Keep or kill?"}
    Decide -->|"Evidence holds"| Backlog["Candidate for the backlog"]
    Decide -->|"Evidence fails"| Drop["Stop before a build"]
    Backlog --> Signals
    Drop --> Signals

    style Signals fill:#059669,stroke:#047857,color:#fff
    style Opp fill:#34d399,stroke:#059669,color:#000
    style Test fill:#34d399,stroke:#059669,color:#000
    style Decide fill:#d97706,stroke:#b45309,color:#fff
    style Backlog fill:#2563eb,stroke:#1e40af,color:#fff
    style Drop fill:#6b7280,stroke:#4b5563,color:#fff
```

### One evidence picture

Quantitative and qualitative methods are listed separately above because they are different techniques. The product decision needs both in the same view. A drop in retention is a number. The recurring complaint in support tickets or interviews is the explanation. Acting on either alone produces the wrong fix: a metric move with no cause, or a loud anecdote with no scale.

### Product Trio, Opportunity Solution Trees, and Parallel Velocities

Continuous discovery is owned jointly by the **product trio** (Product Manager, Designer, and Engineer), not outsourced to a detached research function. Organize discovery around an **Opportunity Solution Tree (OST)**: link a measurable target outcome at the root to observed user **opportunities** (framed through Jobs-to-be-Done), then to candidate **solutions**, and finally to small **assumption tests**.

Mature teams govern two velocities in parallel: **validated learning velocity** (weekly interviews and assumption tests) and **delivery velocity**—letting validated learning constrain how fast the team points engineering capacity.

### What "weekly" is for

The point of a short cadence is to retire weak ideas before they consume a sprint. Teams that touch customers every week learn which features to not build. Teams that batch research into a quarter often discover the miss after the code is written.

> [!TIP]
> Hand a tested opportunity to [Requirements Solicitation](requirements-solicitation.md). Do not turn an untested request into a user story just because it was easy to write down.

---

## AI-Era Discovery

Continuous discovery above is universal. This section applies only when assistants mediate the research, or when the product itself depends on a model.

### Synthesis still belongs to the PM

Interview agents, transcription, and theme clustering raise the number of conversations a team can hold and shrink the hours spent coding transcripts. That is a capacity gain, not a judgment gain. The product manager still decides what a theme means, which forces are pushing a user away from the current product, which forces pull them toward a new one, and which anxieties block the switch. A larger pile of clustered quotes with no human reading is not stronger evidence.

> [!WARNING]
> **Synthetic Research Participants & Traceability Policy:** Do not use LLM-simulated ("synthetic") users as primary evidence for motivational or contextual roadmap claims—they produce fluent, confident fabrications and amplify prior assumptions. AI may draft interview guides and cluster transcripts, provided every roadmap-shaping claim traces back to a primary human artifact and discovery metrics count **validated interviews**, not raw AI summaries.

### Data readiness and an acceptable performance bar

Desirability, viability, and feasibility apply to every product. A model feature adds **data readiness** before engineering commits to an architecture:

- Inventory the stores the model must use. Note missing records, stale files, and instructions that contradict each other.
- If the data is sensitive (health, finance, personal data), the architecture follows the constraint: what may leave the environment, and what must stay inside it.
- Set **acceptable performance thresholds** in advance: accuracy, latency, cost per action, and how often an unsupported answer is allowed.
- Build an evaluation set that includes hard cases, not only the happy path, so the error rate is measured rather than hoped.

Until that gate is passed, choosing chunking strategies or a vector store is premature. The technical consequences live in [Agentic RAG & Data Architecture](../04-development/agentic-rag-data-architecture.md). Whether the resulting cost can be sustained is a viability question for [Market Analysis](market-analysis.md).

---

## Related Pages

- → [Product Operating Principles](../01-foundations/product-operating-principles.md) — Desirability and data readiness in the product job
- → [Market Analysis](market-analysis.md) — Market sizing for validated segments
- → [Requirements Solicitation](requirements-solicitation.md) — Gather requirements from prioritized segments
- → [Agentic RAG & Data Architecture](../04-development/agentic-rag-data-architecture.md) — What data readiness implies for a retrieval architecture
- → [User Interaction & Design](../05-design/user-interaction-design.md) — Design for your target users
- → [Basic Terminology](../01-foundations/basic-terminology.md) — User type definitions

---

## Sources & References

- Legacy notes: `docs/legacy_notion_files/Product Development and Strategy Wiki` (Users section)
- Research synthesis: `docs/research/From Code to Command.md`
- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
