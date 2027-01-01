---
name: planning-and-task-breakdown
description: Break substantial work into ordered, independently verifiable tasks when requirements are clear or dependencies make implementation non-obvious.
---

# Planning And Task Breakdown

Concise local adaptation of Addy Osmani's agent-skills 0.6.22 (MIT), source: https://github.com/addyosmani/agent-skills/blob/abeb209c43eb9fff62ab078d48c16d8d11d6257c/skills/planning-and-task-breakdown/SKILL.md (blob a30ecd63ffb7009dc9b4187918fc8838c5697354). No embedded scripts, external services, or mandatory additional dependencies. Follow project rules and user scope alongside Ponytail, Caveman, and Graphify.

- First inspect relevant spec, existing code, patterns, constraints, dependencies and risks. Skip formal planning for obvious single-file fixes. Use the existing plan/progress destination; never overwrite another incomplete plan.
- Order dependencies and risky unknowns first. Slice by complete user-visible outcomes, not by layers; define contracts before independent parallel work. Each task names intended outcome, likely files, dependencies, specific acceptance criteria and the repository's verification checkpoints.
- Keep tasks small enough for one focused session, with checkpoints at meaningful boundaries. Use the user's requested thinking mode; group work by complexity only when appropriate. Reserve approval for consequential scope, design and release decisions rather than routine implementation.
- Record and update actual task status, risks and open decisions. Work to completion within authorized scope; don't require a separate new plan if the user already approved one. Definition of done: correct behavior, focused regression checks, project-required integration/release QC, relevant docs and rollback path for risky changes.
