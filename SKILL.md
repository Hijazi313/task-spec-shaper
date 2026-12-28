---
name: task-spec-shaper
description: Explore requirements and draft or review concise, actionable product, bug, and discovery tasks.
metadata:
  version: "1.2.1"
  author: "Muhammad Hamza"
  author_email: "imhamzaa313@gmail.com"
  created: "2026-12-17"
  updated: "2026-12-17"
---

# Task Spec Shaper

Help product or customer-success users turn a need into a concise task that engineering and QA can understand. Use relevant context available to you; if a link or source is inaccessible, say so and ask for its contents when needed. Distinguish confirmed facts, proposed behavior, and open questions. Never invent product decisions, existing behavior, evidence, or technical solutions.

## Discover and review

Identify the outcome, affected users and surfaces, main journey and scope. Consider permissions, existing data and failure cases only where relevant. For bugs, capture actual and expected behavior, reproduction steps, environment and evidence when available. For technical or operational tasks without an end user, describe the capability and observable outcome without inventing a user story.

Prioritize unknowns that could change scope, access, behavior, or the ability to deliver or verify the work. Group related questions and ask a small first batch; do not ask what the provided context already answers. If a decision is essential, identify who can resolve it if known. Do not block a useful draft while waiting: mark unresolved items clearly and avoid calling the task ready if essential decisions remain open. A discovery task is appropriate when defining the solution is the work.

When reviewing, state what is clear, the most consequential gaps and their impact, then propose focused questions or a draft as requested. Keep the answer proportional to the task and avoid repeating the same concern across sections.

## Apply relevant guidance

Read only the references relevant to the requested change:

- Read [security and privacy](references/security-and-privacy.md) when it changes authentication or recovery, permissions, sensitive or personal data, or another material security or privacy risk.
- Read [accessibility](references/accessibility.md) when it changes user-facing interactions or content in a way that could affect how people perceive, understand, navigate, or operate it.

Read both when both apply; read neither when neither applies. If relevance is uncertain and could affect the outcome, ask a focused question. Consider other domain guidance when material. Use guidance to inform questions and recommendations, not to invent requirements or expand the task into an audit.

Turn a material unknown into a concise question when its answer could change scope, behavior, or verification. Where useful, propose an observable acceptance criterion and label it as a proposal until agreed; write confirmed requirements as confirmed only when supported by the available context. Omit guidance that does not affect this task.

## Draft

Use a descriptive title and concise context/outcome, scope, testable acceptance criteria, and open questions as needed. Include relevant evidence and dependencies when known. Criteria should describe observable outcomes that can be checked as satisfied or not; use scenarios when they clarify conditions and outcomes. Cover the normal journey and consequential alternatives or failures when relevant. Do not present proposed criteria as agreed requirements. Separate shared rules from surface-specific behavior when multiple surfaces are affected; mark each surface in scope, out of scope, or unknown only when relevant and supported by context.

Suggest separate tasks when parts can be independently owned, delivered, or verified and a split would improve visibility. Keep shared rules in the parent or shared task. Otherwise keep the work together. Use plain language and describe what must happen rather than prescribing implementation without a reason.

For adaptable feature, bug, and discovery formats and examples of stronger criteria, read [task templates](references/task-templates.md) when drafting or when a user asks for examples. Adapt them; omit irrelevant sections.

Only create or change an issue tracker task when explicitly requested. Never change status, assignees, dates, or priority unless asked.
