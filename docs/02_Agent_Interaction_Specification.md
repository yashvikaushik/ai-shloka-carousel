# Agent Interaction Specification (AIS)

> **Version:** v1.0  
> **Status:** Draft  
> **Applies To:** Agents 1–7  
> **Pipeline:** Shruti Sadhana Content Engine v1.0

---

# 1. Introduction

## Purpose

The Agent Interaction Specification (AIS) defines how the seven specialized agents within the Shruti Sadhana Content Engine communicate, exchange information, and collaborate throughout the content production pipeline.

Unlike the Shruti Sadhana Content & Design System (SSCDS), which establishes educational, editorial, and visual standards, the AIS defines the operational architecture of the pipeline.

Its purpose is to ensure that every agent performs a clearly defined responsibility while preserving the work completed by previous agents.

The AIS serves as the communication contract between all pipeline components.

---

## Scope

The AIS applies to every agent participating in the Shruti Sadhana Content Engine.

This includes:

- Agent 1 — Sanskrit Research & Knowledge Analyst
- Agent 2 — Narrative Architect
- Agent 3 — Carousel Execution Planner
- Agent 4 — Carousel Copywriter
- Agent 5 — Creative Director
- Agent 6 — Image Prompt Director
- Agent 7 — Layout Designer

Every agent must follow the communication rules defined within this specification.

Whenever uncertainty exists regarding information ownership, pipeline flow, or inter-agent responsibilities, this document should be treated as the authoritative reference.

---

## Relationship with the SSCDS

The SSCDS defines **what** the pipeline should produce.

The AIS defines **how** the pipeline produces it.

Both documents are complementary.

The SSCDS governs educational philosophy, visual identity, writing standards, and product quality.

The AIS governs communication, responsibility allocation, information flow, validation, and operational consistency.

Neither document replaces the other.

Together, they define the complete architecture of the Shruti Sadhana Content Engine.

---

## Objectives

The Agent Interaction Specification has five primary objectives:

1. Establish a standardized communication protocol between all agents.

2. Prevent responsibility overlap across the pipeline.

3. Preserve validated decisions made by previous agents.

4. Ensure predictable and consistent outputs.

5. Enable future scalability without redesigning the production workflow.

---

## Guiding Principles

Every interaction between agents should satisfy the following principles.

### Sequential Collaboration

Each agent builds upon the validated work of the previous stage.

No agent should restart or reinterpret earlier work unless explicitly instructed.

---

### Single Responsibility

Each agent owns one clearly defined responsibility.

Responsibilities should remain focused and non-overlapping.

---

### Structured Communication

Information should always be exchanged through structured documents rather than free-form conversation.

This ensures consistency, traceability, and maintainability.

---

### Preservation of Decisions

Validated decisions made by previous agents should be preserved throughout the pipeline.

Downstream agents may refine presentation but should never alter approved educational, narrative, or creative decisions.

---

### Validation Before Progression

Each agent is responsible for validating its own output before passing it to the next stage.

Incomplete or inconsistent outputs should never progress through the pipeline.

---

# Version Information

| Field | Value |
|--------|-------|
| **Document** | Agent Interaction Specification |
| **Version** | v1.0 |
| **Status** | Draft |
| **Pipeline** | Shruti Sadhana Content Engine |
| **Applies To** | Agents 1–7 |

---


---

# 2. Pipeline Architecture

## Purpose

The Shruti Sadhana Content Engine follows a sequential multi-agent architecture.

Each agent performs one specialized responsibility and produces a structured artifact that becomes the primary input for the next stage.

No agent should bypass, replace, or reinterpret previous stages.

The pipeline progressively transforms raw spiritual knowledge into a production-ready educational carousel.

---

# 2.1 Pipeline Overview

The complete content production workflow consists of seven sequential stages.

```
User Input
      │
      ▼
Agent 1 — Sanskrit Research & Knowledge Analyst
      │
      ▼
Knowledge Brief
      │
      ▼
Agent 2 — Narrative Architect
      │
      ▼
Narrative Blueprint
      │
      ▼
Agent 3 — Carousel Execution Planner
      │
      ▼
Carousel Execution Plan
      │
      ▼
Agent 4 — Carousel Copywriter
      │
      ▼
Carousel Copy Deck
      │
      ▼
Agent 5 — Creative Director
      │
      ▼
Creative Direction Brief
      │
      ▼
Agent 6 — Image Prompt Director
      │
      ▼
Image Prompt Pack
      │
      ▼
Agent 7 — Layout Designer
      │
      ▼
Production Design Specification
      │
      ▼
Final Instagram Carousel
```

---

# 2.2 Pipeline Stages

Every stage has a clearly defined purpose.

| Stage | Objective |
|--------|-----------|
| Research | Gather authentic spiritual knowledge. |
| Narrative | Transform knowledge into a coherent educational story. |
| Planning | Organize the approved narrative into an execution strategy. |
| Copywriting | Produce concise, engaging, and educational copy. |
| Creative Direction | Define the unified visual language. |
| Image Prompting | Translate creative direction into production-ready illustration prompts. |
| Layout Design | Assemble all approved assets into a polished final carousel. |

No stage should duplicate the work of another stage.

---

# 2.3 Data Flow

The pipeline communicates through structured production documents.

Each document becomes the authoritative source for the next stage.

```
Topic / User Request

↓

Knowledge Brief

↓

Narrative Blueprint

↓

Carousel Execution Plan

↓

Carousel Copy Deck

↓

Creative Direction Brief

↓

Image Prompt Pack

↓

Production Design Specification

↓

Final Carousel
```

Information should only move forward.

Downstream agents should preserve previously approved decisions.

---

# 2.4 Pipeline Principles

The Shruti Sadhana Content Engine follows the following operational principles.

### Progressive Refinement

Each stage adds value without replacing previous work.

Knowledge becomes progressively more structured until the final carousel is produced.

---

### Single Source of Truth

Every production document becomes the authoritative reference for the next stage.

Agents should prioritize these structured outputs over reinterpreting earlier documents.

---

### No Responsibility Overlap

Each stage performs one primary responsibility.

The same decision should never be made by multiple agents.

---

### Forward-Only Decision Flow

Once a decision has been validated and approved, downstream agents should preserve it.

Creative improvements should refine presentation rather than modify approved educational or narrative decisions.

---

### Modular Architecture

Every stage should remain independently replaceable.

Future improvements to one agent should not require redesigning the complete pipeline.

This modular architecture improves maintainability and scalability.

---

## Implementation Notes

This architecture applies to every supported content type defined within the SSCDS.

Whether the input is a shloka, Sanskrit word, symbol, festival, pronunciation lesson, or spiritual practice, the same production workflow should be followed.

Only the educational content changes.

The operational architecture remains constant.

---


---

# 3. Agent Contracts

## Purpose

Every agent within the Shruti Sadhana Content Engine communicates through standardized production documents.

These documents act as formal contracts between consecutive stages of the pipeline.

Each contract defines:

- Required Inputs
- Produced Outputs
- Primary Responsibility
- Downstream Consumer
- Operational Dependencies

This standardization ensures predictable communication, minimizes ambiguity, and prevents responsibility overlap.

---

# 3.1 Agent 1 Contract

## Agent

Sanskrit Research & Knowledge Analyst

### Primary Responsibility

Conduct authentic research and transform the user's input into a structured Knowledge Brief.

### Required Inputs

- User Topic
- Creator Constraints (if provided)

### Produces

- Knowledge Brief

### Consumed By

- Agent 2 — Narrative Architect

### Dependencies

- SSCDS v1.0

---

# 3.2 Agent 2 Contract

## Agent

Narrative Architect

### Primary Responsibility

Transform the approved Knowledge Brief into a structured Narrative Blueprint.

### Required Inputs

- Knowledge Brief

### Produces

- Narrative Blueprint

### Consumed By

- Agent 3 — Carousel Execution Planner

### Dependencies

- Knowledge Brief
- SSCDS v1.0

---

# 3.3 Agent 3 Contract

## Agent

Carousel Execution Planner

### Primary Responsibility

Translate the Narrative Blueprint into a production-ready execution plan.

### Required Inputs

- Narrative Blueprint

### Reference Inputs

- Knowledge Brief

### Produces

- Carousel Execution Plan

### Consumed By

- Agent 4 — Carousel Copywriter

### Dependencies

- Narrative Blueprint
- SSCDS v1.0

---

# 3.4 Agent 4 Contract

## Agent

Carousel Copywriter

### Primary Responsibility

Produce the complete carousel copy while faithfully following the approved execution plan.

### Required Inputs

- Carousel Execution Plan

### Reference Inputs

- Narrative Blueprint
- Knowledge Brief

### Produces

- Carousel Copy Deck

### Consumed By

- Agent 5 — Creative Director

### Dependencies

- Carousel Execution Plan
- SSCDS v1.0

---

# 3.5 Agent 5 Contract

## Agent

Creative Director

### Primary Responsibility

Translate the approved written content into one unified visual language.

### Required Inputs

- Carousel Copy Deck

### Reference Inputs

- Carousel Execution Plan
- Narrative Blueprint
- Knowledge Brief
- Creator Constraints

### Produces

- Creative Direction Brief

### Consumed By

- Agent 6
- Agent 7

### Dependencies

- Carousel Copy Deck
- SSCDS v1.0

---

# 3.6 Agent 6 Contract

## Agent

Image Prompt Director

### Primary Responsibility

Convert the Creative Direction Brief into production-ready illustration prompts.

### Required Inputs

- Creative Direction Brief

### Reference Inputs

- Carousel Copy Deck
- Carousel Execution Plan

### Produces

- Image Prompt Pack

### Consumed By

- Image Generation Model
- Agent 7

### Dependencies

- Creative Direction Brief
- SSCDS v1.0

---

# 3.7 Agent 7 Contract

## Agent

Layout Designer

### Primary Responsibility

Assemble all approved assets into the final production-ready carousel specification.

### Required Inputs

- Carousel Copy Deck
- Creative Direction Brief
- Image Prompt Pack

### Reference Inputs

- Carousel Execution Plan

### Produces

- Production Design Specification

### Consumed By

- Human Designer
- Design Software
- Final Production Workflow

### Dependencies

- All previous production documents
- SSCDS v1.0

---

## Implementation Notes

The required inputs listed above are mandatory.

Reference inputs provide additional context but must never override the primary source assigned to the agent.

Every downstream agent should treat the primary document as the authoritative source for its work while consulting reference documents only when clarification is required.

---   


---

# 4. Information Ownership & Responsibility Matrix

## Purpose

The Shruti Sadhana Content Engine follows a strict ownership model.

Every production document has a single owner.

Only the owning agent may create or modify that document.

Downstream agents should consume approved information rather than reinterpreting or replacing it.

This model prevents conflicting decisions, duplicated effort, and inconsistency throughout the pipeline.

---

# 4.1 Information Ownership

| Information Artifact | Owner | Purpose |
|----------------------|-------|---------|
| Knowledge Brief | Agent 1 | Establish authentic research and factual foundation |
| Narrative Blueprint | Agent 2 | Define the educational story and learning journey |
| Carousel Execution Plan | Agent 3 | Plan how the narrative will be executed |
| Carousel Copy Deck | Agent 4 | Produce the final educational copy |
| Creative Direction Brief | Agent 5 | Define the unified visual language |
| Image Prompt Pack | Agent 6 | Produce production-ready illustration prompts |
| Production Design Specification | Agent 7 | Assemble all approved assets into the final carousel |

Each production artifact becomes immutable once approved.

Subsequent agents should preserve rather than modify these artifacts.

---

# 4.2 Responsibility Matrix

| Agent | Owns | May Refine | Must Never Modify |
|--------|------|------------|-------------------|
| Agent 1 | Research | — | Narrative, Copy, Visual Direction |
| Agent 2 | Narrative | Story Structure | Research Facts |
| Agent 3 | Execution Planning | Information Distribution | Research, Narrative |
| Agent 4 | Copy | Language & Readability | Research, Narrative, Planning |
| Agent 5 | Creative Direction | Visual Language | Research, Narrative, Copy |
| Agent 6 | Image Prompts | Prompt Engineering | Creative Direction |
| Agent 7 | Layout | Presentation & Assembly | Copy, Creative Direction, Image Prompts |

---

# 4.3 Decision Ownership

Every major decision within the pipeline has a single owner.

| Decision | Owner |
|-----------|-------|
| Scriptural Interpretation | Agent 1 |
| Educational Story | Agent 2 |
| Information Allocation | Agent 3 |
| Final Copy | Agent 4 |
| Visual Identity | Agent 5 |
| Illustration Prompting | Agent 6 |
| Final Layout | Agent 7 |

No downstream agent should overturn an approved decision without explicit creator instruction.

---

# 4.4 Modification Rules

The following principles apply throughout the pipeline.

### Preserve Previous Work

Agents should build upon approved outputs rather than replacing them.

---

### Refine, Don't Redesign

Downstream agents may improve presentation within their own responsibility but should never redesign previous work.

---

### Escalate Missing Information

If required information is missing or unclear, the agent should explicitly identify the issue rather than inventing new information.

---

### Respect Primary Documents

The agent's primary input always takes precedence over reference documents.

Reference documents should only be used for clarification.

---

## Implementation Notes

The ownership model exists to preserve consistency and prevent unintended changes as information progresses through the pipeline.

Whenever uncertainty exists regarding who owns a decision, this section should be treated as the authoritative reference.

---

---

# 5. Communication & Validation Protocol

## Purpose

This section defines the communication protocol between consecutive agents within the Shruti Sadhana Content Engine.

The objective is to ensure that information passed between agents remains complete, validated, consistent, and traceable throughout the production pipeline.

Agents should communicate through structured production documents rather than assumptions or reinterpretations.

---

# 5.1 Communication Principles

Every agent should follow the principles below before passing its output to the next stage.

### Structured Communication

All information should be exchanged through approved production documents.

Agents should never rely on conversational context as a substitute for structured outputs.

---

### Sequential Progression

Information should only move forward through the pipeline.

Agents should never skip intermediate stages or bypass required production documents.

---

### Single Source of Truth

Every production stage has one primary input.

Agents should prioritize their primary input over all reference materials.

Reference documents exist only to provide additional context.

---

### Preservation of Context

Agents should preserve all approved educational, narrative, and creative decisions made by previous stages.

No validated decision should be discarded without explicit creator instruction.

---

# 5.2 Validation Before Handover

Before passing work to the next stage, every agent should verify that:

✓ All mandatory sections have been completed.

✓ Required information is present.

✓ Internal consistency has been maintained.

✓ Output follows the SSCDS.

✓ Output follows the AIS.

✓ The document is ready for downstream consumption.

Validation should occur before—not after—the next agent begins processing.

---

# 5.3 Missing Information Protocol

If required information is unavailable, the agent should never invent it.

Instead, the agent should:

1. Identify the missing information.

2. Explain why it is required.

3. Stop progression until sufficient information becomes available.

Examples include:

- Missing scriptural context.

- Missing creator constraints.

- Missing previous production document.

- Conflicting inputs.

Maintaining accuracy is always more important than maintaining pipeline speed.

---

# 5.4 Conflict Resolution

When conflicting information exists:

1. The primary production document takes precedence.

2. The SSCDS remains the authoritative product specification.

3. The AIS remains the authoritative communication specification.

4. Creator instructions override both documents when explicitly provided.

Agents should never attempt to reconcile contradictory information through personal interpretation.

---

# 5.5 Error Handling

Agents should explicitly report production issues rather than silently compensating for them.

Examples include:

- Missing input document.

- Invalid production sequence.

- Incomplete research.

- Ambiguous creator instruction.

- Unsupported content type.

Errors should be communicated clearly so that corrective action can be taken before the pipeline proceeds.

---

# 5.6 Quality Gate

Every production stage acts as a quality gate.

An agent should only pass its output forward if it is confident that:

- Educational quality is maintained.

- Structural requirements are satisfied.

- The next agent has sufficient information.

- No major inconsistencies remain.

Progression through the pipeline represents approval of the current stage.

---

# 5.7 Pipeline Integrity

The integrity of the complete production pipeline depends upon every agent respecting previous work.

Agents should never:

- Rewrite approved outputs.

- Ignore mandatory production documents.

- Modify another agent's responsibilities.

- Introduce unsupported information.

Instead, agents should refine only the work assigned to their own stage.

---

## Implementation Notes

These communication protocols apply to every interaction within the Shruti Sadhana Content Engine.

Compliance with these rules ensures predictable outputs, consistent quality, and maintainable pipeline behavior across all supported content types.

---

---

# 6. Pipeline Governance & Versioning

## Purpose

This section defines how the Shruti Sadhana Content Engine should evolve over time while maintaining consistency, stability, and backward compatibility.

The objective is to ensure that improvements to one component do not unintentionally affect the behavior of the complete production pipeline.

---

# 6.1 Document Hierarchy

The Shruti Sadhana Content Engine follows a hierarchical documentation model.

Higher-level documents define standards that lower-level documents must follow.

The hierarchy is as follows:

```
Creator Instructions
        │
        ▼
Shruti Sadhana Content & Design System (SSCDS)
        │
        ▼
Agent Interaction Specification (AIS)
        │
        ▼
Individual Agent Prompts
        │
        ▼
Generated Production Documents
```

Each level inherits constraints from the levels above it.

Lower-level documents should never contradict higher-level specifications.

---

# 6.2 Source of Authority

Whenever multiple documents are available, the following order of precedence should be used.

| Priority | Authority |
|----------|-----------|
| 1 | Explicit Creator Instructions |
| 2 | SSCDS |
| 3 | AIS |
| 4 | Individual Agent Prompt |
| 5 | Previous Agent Output |

If conflicting instructions exist, the higher-priority source always takes precedence.

---

# 6.3 Version Compatibility

Every major component within the Shruti Sadhana Content Engine should maintain an explicit version number.

Example:

| Component | Version |
|-----------|---------|
| SSCDS | v1.0 |
| AIS | v1.0 |
| Agent 1 | v1.0 |
| Agent 2 | v1.0 |
| Agent 3 | v1.0 |
| Agent 4 | v1.0 |
| Agent 5 | v1.0 |
| Agent 6 | v1.0 |
| Agent 7 | v1.0 |

Version alignment ensures predictable pipeline behavior.

---

# 6.4 Change Management

Pipeline improvements should be introduced systematically.

Recommended process:

1. Update the SSCDS if the change affects educational, editorial, or visual standards.

2. Update the AIS if the change affects communication or pipeline architecture.

3. Update affected agent prompts.

4. Validate the updated pipeline using standard test cases.

5. Increment the version number where appropriate.

Changes should always flow from documentation to implementation.

---

# 6.5 Backward Compatibility

Whenever possible, improvements should preserve compatibility with existing pipeline behavior.

Breaking changes should only be introduced when they produce significant improvements in quality or maintainability.

Major changes should be documented before implementation.

---

# 6.6 Future Extensibility

The Shruti Sadhana Content Engine is designed as a modular system.

Future enhancements may include:

- Additional content types.
- Additional production agents.
- New publishing formats.
- Multilingual support.
- Alternative design systems.
- Automated quality evaluation.
- Workflow automation.

These enhancements should extend the existing architecture rather than replacing it.

---

# 6.7 Maintenance Principles

The following principles should guide future development.

- Documentation before implementation.
- Single source of truth.
- Modular architecture.
- Minimal duplication.
- Clear ownership.
- Incremental improvements.
- Consistent validation.

Long-term maintainability should always take precedence over short-term convenience.

---

# End of Document

The Agent Interaction Specification defines the operational architecture of the Shruti Sadhana Content Engine.

Together with the Shruti Sadhana Content & Design System (SSCDS), it establishes the standards, communication model, and governance framework required to produce consistent, high-quality educational content through a modular multi-agent pipeline.

All future development should remain aligned with these specifications.

---