---
name: test-driven-development
description: Use red-green-refactor for new logic, changed behavior and bug fixes; prove tested outcomes without redundant runs.
---

# Test Driven Development

Concise local adaptation of Addy Osmani's agent-skills 0.6.22 (MIT), source: https://github.com/addyosmani/agent-skills/blob/abeb209c43eb9fff62ab078d48c16d8d11d6257c/skills/test-driven-development/SKILL.md (blob 08f5089f56699b921ee2648cbded5a5f9ffd200e). No embedded scripts, external services, or mandatory additional dependencies. Follow project rules and user scope alongside Ponytail, Caveman, and Graphify.

- Discover language, repository test conventions and checked-in commands first, including focused vs full test policy. Do not assume npm or install a new framework just for a check. No TDD needed for nonbehavioral docs/static tweaks.
- RED: express the requested behavior or bug reproduction as a focused deterministic test; confirm it fails for the intended reason before implementing. GREEN: implement minimal correct code and verify the test passes. REFACTOR: improve clarity without changing behavior; rerun affected checks after relevant edits.
- Prefer outcome/state assertions, readable arrange-act-assert, descriptive isolated tests, useful boundary/error cases. Most tests are fast unit tests; add integration tests for real boundaries and E2E only for critical flows. Prefer real implementations, then safe fakes/stubs/mock external effects. Don't mistake a mock for proof of a real rollback or crash recovery.
- For browser/UI work verify runtime behavior, console and relevant interactions; apply frontend skill where appropriate. Use project-required full suite/build at the correct gate. Never disable tests or rerun an unchanged passing suite just for reassurance. Report exact commands, results, missing environment/tool coverage and deferred checks.
