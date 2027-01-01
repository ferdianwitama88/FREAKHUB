---
name: incremental-implementation
description: Implement multi-file changes in small complete slices with focused verification, rollback-friendly scope and checkpoints.
---

# Incremental Implementation

Concise local adaptation of Addy Osmani's agent-skills 0.6.22 (MIT), source: https://github.com/addyosmani/agent-skills/blob/abeb209c43eb9fff62ab078d48c16d8d11d6257c/skills/incremental-implementation/SKILL.md (blob 141010b667e6771779c1cc50a1b7d3b39ad300a3). No embedded scripts, external services, or mandatory additional dependencies. Follow project rules and user scope alongside Ponytail, Caveman, and Graphify.

- Start with the smallest correct slice that delivers an end-to-end outcome; reuse existing patterns and assets via Ponytail. Define contracts first for independent components; prove uncertain dependencies before building on them.
- Make one coherent change at a time. Avoid unrelated cleanup, speculative abstractions, duplicate utilities and unnecessary dependencies. Keep defaults conservative, compatibility intact, and use existing feature flag infrastructure only if needed to hide unfinished behavior.
- After changes run repository-native focused tests and build/type/lint commands when affected; verify the relevant runtime entry point. Run required full checks at project gates, not after every minor edit. Never rerun identical passing checks without relevant changes merely for reassurance.
- Save meaningful checkpoints with verified outcomes and next steps, commit only when authorized. Preserve user edits and avoid publishing incomplete work. Use reversible implementation and state/migration safeguards; no silent data deletion. Continue from completed slices, not from scratch.
