# Task templates and examples

Use these as guides, not mandatory forms. Keep small tasks short. Mark unknowns; don't fill them with invented answers.

## Feature or change

**Title:** [Action and outcome]

**Context and outcome:** [Who needs what, in which situation, and why.]

**Scope:** [Affected surfaces and users; meaningful exclusions or unknowns.]

**Acceptance criteria:**
- [Observable normal outcome.]
- [Relevant alternative, permission, or failure outcome.]

**Open questions:** [Decisions needed and owner, if known.]

**References / dependencies:** [Only if known and relevant.]

## Bug

**Title:** [Where and what goes wrong]

**Context:** [Who is affected and where; frequency or impact if known.]

**Steps to reproduce:** [Numbered steps, if known.]

**Actual result:** [What happened.]

**Expected result:** [What should happen, with source or confirmation if uncertain.]

**Environment / evidence:** [Page, role, browser, screenshots, examples, as available.]

**Open questions:** [What remains unknown, including missing reproduction details.]

**Acceptance criteria:** [The observable corrected behavior and any relevant regression scenario.]

## Discovery

**Title:** [Decision or question to investigate]

**Context:** [Problem, affected users, and why a decision is needed.]

**Questions:** [Prioritized questions to answer.]

**Expected output:** [A concrete decision, documented options, or recommendation, as appropriate.]

**Completion:** [How to tell the investigation has produced that output; name decision maker or dependencies if known.]

## Criteria quality

Weak: “Invitation works correctly.”

More testable, if confirmed: “When an authorized inviter submits an invitation for an eligible new user, the user receives an email with an invitation link.”

If delivery timing, eligibility, or expiry is not agreed, do not invent values. Capture the missing decision as a question. For a bug, describe a reproducible expected result rather than assuming the cause. Use Given/When/Then only when it makes a scenario easier to read.
