---
name: plan-doc
description: Write a plan document when the conversation already contains a preliminary approach and plan, proposed by the agent or the user, the user has explicitly agreed to it, and the user asks for a plan document, 方案, 需求文档, 详细设计, design doc, or spec; the task covers new functionality, changes to existing functionality, code refactoring, operations and delivery, a new project, or another project task. Do not trigger when the conversation has no preliminary approach and plan, when the user has not explicitly agreed to the one present, or for a quick question. Do not implement the change.
---

# Plan Doc

Create task-specific plan documents; do not implement the planned change.

## Workflow

1. **Confirm entry state.** The conversation must already contain a preliminary approach and plan, proposed by the agent or the user, and the user must have explicitly agreed to it. If either is missing, stop: give or refine the preliminary approach and plan in the conversation, wait for the user's explicit agreement, and write no document in that state.
2. **Identify intent.** Select the primary outcome and read its guide. For mixed tasks, also read the guides for the other requested outcomes. If the intent is unclear, start with the general guide and refine the selection during investigation.
   - [New functionality](reference/new-functionality/guide.md): add a capability, including a new project.
   - [Existing functionality change](reference/existing-functionality/guide.md): change, fix or retire behavior or business rules.
   - [Code refactoring](reference/refactoring/guide.md): change internal structure while preserving behavior.
   - [Operations and delivery](reference/operations/guide.md): change deployment, CI/CD, environment configuration or infrastructure.
   - [General](reference/general/guide.md): a project task outside the four types above.
3. **Investigate and check.** Follow the selected guides to inspect the affected project context, constraints and consumers. Check the request and findings for ambiguity, contradictions and feasibility conflicts. If a blocker prevents identifying the task or its scope, ask before writing; use an interactive question tool when available, with at most four questions, options and a recommended default. After an answer or new finding, refine the intent and scope, load any newly relevant guides, and investigate and check again. Decisions that can wait with a sound default belong in the document. Finish the loop when the task and scope are clear, blockers are resolved, and the information needed to establish feasibility is available.
4. **Read the format and write.** Read the format linked from the selected guide and [writing requirements](reference/writing.md), then apply both to the plan. When recording or resolving a decision, read [Plan Decisions](reference/decisions.md). For mixed tasks, also read the other relevant formats and incorporate their content into the primary type's document without duplicating sections.

## Document Rules

- **Sections**: formats define required sections and their relative order; their content prompts are starting points for investigation, not an exhaustive outline. Include every required section in the plan, keep the required section names as headings and develop task-specific content using [Writing Plan Documents](reference/writing.md).
- **Location**: `docs/plans/<topic>/plan.md` with a short kebab-case topic.
- **Scope**: plan documents are working documents for the task, not persistent project documentation.
- **Header**: title, `Status: Draft` (or `Confirmed`), `Type: <document type>`, and `Tier: single - <reason>`.
- **Language**: follow the user's request.
- **Reply**: link each document using its name as the link text and its path as the target; say what to review and what happens next. Refer to the Decisions section without repeating its rows. Keep the document type and tier in the header only.

## Done

Complete the plan only when its required header and sections are present, its blockers are resolved, and all applicable before-saving checks in the selected format and loaded references pass. Leave nonblocking open questions recorded using Plan Decisions.
