# Task Spec Shaper

An AI skill that helps product, customer-success, and engineering teams turn rough requests into clear feature, bug, and discovery tasks. It surfaces important unknowns without inventing requirements and applies security or compliance considerations when relevant.

## Example

**Input:** “Invited users shouldn't need a password from an administrator.”

**Refined outcome:** An invited user receives a link and sets their own password.

**Open questions:** What happens if the invitee already has an account? How long does the link remain valid? The assistant should not invent answers or update an issue tracker without a request.

## When to use

Use it to explore a request, improve a vague ticket, or write a bug report. For broad product strategy or a full PRD, use a workflow designed for that purpose.

## Install and use

**Claude Code:** Copy this directory to `~/.claude/skills/task-spec-shaper/` so `SKILL.md` and `references/` sit inside it. Use `/task-spec-shaper` followed by your request.

**Claude web or desktop:** Upload the separately packaged plugin ZIP through Plugins → Add → Upload plugin. Enable it and ask Claude to use Task Spec Shaper.

**ChatGPT:** Attach `SKILL.md` and `references/task-templates.md` to a conversation, or add both to a project. Ask ChatGPT to follow the skill instructions. This is an instruction file, not an automatic ChatGPT skill installation.

Example: “Use Task Spec Shaper to review this request, ask the most important missing questions, and draft a task: [request].”

Review the result and confirm outstanding product decisions before delivery. The skill does not certify compliance with SOC 2, ISO 27001, or any other standard.

## Author

Muhammad Hamza — imhamzaa313@gmail.com
