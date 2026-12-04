# Acceptance Criteria

> **Write Acceptance Criteria to align the team with the requested result.**

---

## Table of Contents

- [What Are Acceptance Criteria?](#what-are-acceptance-criteria)
- [Given-When-Then Template](#given-when-then-template)
- [Verification Lists](#verification-lists)
- [Choosing the Right Format](#choosing-the-right-format)
- [Pipeline Gates: Three Amigos, Ready, and Done](#pipeline-gates-three-amigos-ready-and-done)
- [AI-Era Acceptance Criteria](#ai-era-acceptance-criteria)

---

## What Are Acceptance Criteria?

Acceptance Criteria are a set of **predefined requirements** that a software product must meet to be considered complete and acceptable by stakeholders. They define the specific conditions under which a product is deemed satisfactory and ready for use.

```mermaid
graph LR
    US["📝 User Story"] --> AC["✅ Acceptance Criteria"]
    AC --> GWT["Given-When-Then"]
    AC --> VL["Verification List"]

    GWT --> TEST["🧪 Test Cases"]
    VL --> TEST
    TEST --> DONE["✅ Definition of Done"]

    style US fill:#dc2626,stroke:#b91c1c,color:#fff
    style AC fill:#f87171,stroke:#dc2626,color:#fff
    style TEST fill:#059669,stroke:#047857,color:#fff
    style DONE fill:#059669,stroke:#047857,color:#fff
```

---

## Given-When-Then Template

The **Given-When-Then** format provides a clear, structured way to define acceptance criteria using a scenario-based approach.

```mermaid
graph TD
    S["📋 Scenario\nDescribe the context"] --> G["✋ Given\nInitial state or\npreconditions"]
    G --> W["⚡ When\nAction or event\nthat triggers the test"]
    W --> T["✅ Then\nExpected outcome\nor result"]

    style S fill:#7c3aed,stroke:#6d28d9,color:#fff
    style G fill:#2563eb,stroke:#1e40af,color:#fff
    style W fill:#d97706,stroke:#b45309,color:#fff
    style T fill:#059669,stroke:#047857,color:#fff
```

| Section | Purpose | Description |
|:--------|:--------|:------------|
| **Scenario** | Context | Describe the scenario being tested |
| **Given** | Preconditions | Initial state before any action is taken |
| **When** | Trigger | The action or event that triggers the test |
| **Then** | Outcome | The expected result after the trigger |

### Example

```markdown
**Acceptance Criterion: Display User Dashboard**

**Given**
- The user is logged into the application

**When**
- The user navigates to the dashboard

**Then**
- The dashboard should display the user's recent activity
- The dashboard should show a welcome message with the user's name
- The dashboard should have a summary of the user's pending tasks
```

---

## Verification Lists

Verification Lists are a more comprehensive, checklist-based approach to acceptance criteria. They are suitable for **complex systems with numerous detailed requirements**.

### Example

```markdown
**Verification List: User Dashboard Features**

1. The user must be able to log into the application successfully.
2. The dashboard must display a welcome message including the user's name.
3. The dashboard must list the user's recent activity.
4. The dashboard must show a summary of pending tasks.
5. The dashboard must have links to Profile, Settings, and Notifications.
6. The data displayed on the dashboard must be updated in real-time.
```

---

## Choosing the Right Format

| Criterion | Given-When-Then | Verification List |
|:----------|:----------------|:-----------------|
| **Best for** | Behavior-driven scenarios | Complex systems with many requirements |
| **Format** | Narrative, scenario-based | Numbered checklist |
| **Readability** | High for single interactions | High for comprehensive coverage |
| **Testing** | Maps directly to BDD tests | Maps to QA checklists |
| **When to use** | User-facing features | System-level or integration testing |

> [!TIP]
> For most user stories, start with **Given-When-Then** for the primary scenario, then add a **Verification List** for edge cases and non-functional requirements.

The formats above assume a **deterministic** result: the same action produces the same outcome, and the test can name that outcome. Use them as written for classical features. When the result is generated or an agent acts on the user's behalf, add the AI-era section below. Do not replace Given-When-Then. Change what the **Then** is allowed to assert.

---

## Pipeline Gates: Three Amigos, Ready, and Done

Unresolved ambiguity in acceptance criteria is a latent defect — whoever implements or tests the story resolves the ambiguity silently. Three universal practices filter ambiguity before and after implementation:

- **Three Amigos:** Before work starts, the product manager, developer, and tester review the story and its scenarios together to surface missing edge cases and NFR thresholds (such as latency or error handling).
- **Definition of Ready (DoR):** The entry gate for sprint or iteration commitment — the story links to an opportunity, is small enough for one slice, and has unambiguous, testable acceptance criteria.
- **Definition of Done (DoD):** The organization-wide completion bar — acceptance criteria pass, code review, automated tests, documentation, and deployment checks are complete. DoD is what prevents faster implementation from turning into rework.

---

## AI-Era Acceptance Criteria

A generative system can satisfy the user with different wording or different valid records on each run. An acceptance criterion that demands one exact sentence or one exact JSON object will fail on correct answers and pass on a memorized wrong one.

| | Classical criteria | AI-era criteria |
|:---|:-------------------|:----------------|
| **Asserts** | The expected result | Properties that must hold of any acceptable result |
| **Given-When-Then** | Then names the exact outcome | Then names invariants: present, in range, grounded, or a refusal |
| **Agent behavior** | Not applicable | Allowed tools, the environment boundary, and how the run must stop |
| **False confidence** | A green test means the specified behavior happened | An exact-string match on generated text is not evidence of correctness |

```mermaid
graph TD
    Story["User story"] --> Kind{"Model or agent?"}
    Kind -->|"No"| Exact["Classical criteria: expected result"]
    Kind -->|"Yes"| Props["Properties of the output"]
    Props --> Bounds["Tool, environment, and stop conditions"]
    Exact --> Done["Definition of Done"]
    Bounds --> Done

    style Story fill:#dc2626,stroke:#b91c1c,color:#fff
    style Kind fill:#d97706,stroke:#b45309,color:#fff
    style Exact fill:#f87171,stroke:#dc2626,color:#fff
    style Props fill:#7c3aed,stroke:#6d28d9,color:#fff
    style Bounds fill:#7c3aed,stroke:#6d28d9,color:#fff
    style Done fill:#059669,stroke:#047857,color:#fff
```

### Properties, not exact strings

Write the **Then** as invariants:

- The response is present and matches the agreed structure.
- Every value that must be numeric sits in the allowed range.
- Claims that need a source cite one, or the product refuses instead of inventing.
- When the context is insufficient, the product says so and takes the fallback path.

> [!TIP]
> **Flight search, as properties.** Then: the result is not empty; each option has a carrier and a price; every price is greater than zero; no option uses a carrier code outside the approved set. Do not require one specific JSON document or one specific sentence.

### Agent bounds

For a workflow that acts without a person on every step, the criteria also name:

- The exact set of tools the agent may call, and which of those calls may change data.
- The environment it runs in, including what it must not reach.
- The termination condition: success, a step cap, a budget breach, or a handoff to a person.

A run that returns a plausible answer by calling a tool it was not allowed to call has failed, even when the answer looks right.

### Criteria as machine-consumable contracts

When coding agents execute decomposed tasks, acceptance criteria shift from team notes to **machine-consumable contracts**. Three backlog-hygiene rules keep quality intact:

1. **Specify observable outcomes, not implementation steps:** Precise scenario outcomes let an agent iterate until checks pass without overriding engineering judgment.
2. **Name the verification method up front:** State on the story whether verification is a BDD scenario, an evaluation suite, or a manual probe so generated work can be gated automatically.
3. **Plan human review capacity as a constraint:** When agents multiply task output, the bottleneck shifts to review and integration. Unmanaged review queues turn "faster coding" into stalled merges and missed defects.

---

## Related Pages

- ← [Requirements & User Stories](requirements-user-stories.md) — Stories that need acceptance criteria
- ← [Product Document Essentials](../01-foundations/product-document-essentials.md) — Where criteria sit in the PRD
- ← [Estimations & Velocity](estimations-velocity.md) — Acceptance criteria inform estimates
- → [Risk Management](../07-risk-management/risk-management.md) — Identify risks in criteria gaps
- → [Retrospectives & Feedback](../08-retrospectives/retrospectives-feedback.md) — Review criteria effectiveness

---

## Sources & References

- Software Product Management Specialization — Coursera
- Legacy notes: `docs/legacy_notion_files/Acceptance Criteria`
- Research synthesis: `docs/research/From Code to Command.md`
- Integrative review: `docs/research/Technical_Product_Management_Fundamentals_2026_AcademicPaper_2026-11-22.docx`

---

*[← Back to Section Index](index.md) · [← Back to Wiki Home](../index.md)*
