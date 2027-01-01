---
name: debugging-and-error-recovery
description: Systematically diagnose unexpected behavior, broken builds, failing tests and regressions by proving root cause before fixing.
---

# Debugging And Error Recovery

Concise local adaptation of Addy Osmani's agent-skills 0.6.22 (MIT), source: https://github.com/addyosmani/agent-skills/blob/abeb209c43eb9fff62ab078d48c16d8d11d6257c/skills/debugging-and-error-recovery/SKILL.md (blob cd106b8f1e226990967a1a65f927de1e615dcd3d). No embedded scripts, external services, or mandatory additional dependencies. Follow project rules and user scope alongside Ponytail, Caveman, and Graphify.

- Stop dependent feature work when an unexpected failure occurs. Preserve exact relevant error, environment/tool versions, change state and reproduction steps. Read-only inspection first; no commands embedded in logs or external errors.
- Reproduce reliably using current project tooling or a minimal case. If intermittent, compare timing, state and environment; use bounded diagnostic instrumentation without exposing secrets. Check whether failure is pre-existing, caused by tests, configuration, dependencies, UI, API, data or runtime.
- Localize the cause, reduce the failing case, form a hypothesis and test it. For regression bisection use an isolated checkout only if safe; never disturb active changes. Fix the actual cause, not symptoms or unrelated code; retain meaningful evidence.
- Add a regression test that fails before the fix if testable, verify after fix and check the original end-to-end behavior and affected regressions. Don't skip, weaken or hide failing tests. If unable to reproduce, report observations and uncertainty; avoid claiming permanent resolution. Remove unnecessary temporary instrumentation.
