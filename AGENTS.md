# Project instructions

## Shared Codex working standard

- On coding tasks, read and apply the repository-local Ponytail skill (`.agents/skills/ponytail/SKILL.md`) once per session. Reuse existing code and assets where appropriate; prefer the smallest complete change. Never sacrifice correctness, security, accessibility, user requirements, or testing.
- Apply the repository-local Caveman skill (`.agents/skills/caveman/SKILL.md`) to routine chat updates: concise, clear Indonesian sentences, exact errors and code. Use full prose when clarity, safety, or a detailed report requires it.
- Read relevant files, avoid duplicate calls and unnecessary output, save meaningful checkpoints, and resume completed work rather than repeating it. Investigate failures; do not invent test results.
- Follow existing project-specific standards and the user's latest task instructions. Run focused checks while implementing and the project's required final QC before release. Preserve data, security and credentials; do not add paid services, proxies, hooks or unwanted dependencies.
- Use a short plan and targeted review for complex work; parallelize only genuinely independent tasks. Use design or security skills when relevant and installed. Do not install extra skills as a side effect of routine work.

### Vendored skills — upstream source
- Ponytail: https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md (blob d64edd32265ba21cbf5270158f04e97d96925f27; MIT).
- Caveman: https://github.com/JuliusBrussee/caveman/blob/main/skills/caveman/SKILL.md (blob 9a94044529e5ee1576361c891b4a271504518e6f; Apache-2.0; legacy MIT notice retained).
- Instructions only. No executable scripts, hooks, network proxies or API configuration.

## Graphify — efficient project navigation

- On relevant codebase work, apply the local Graphify skill (`.agents/skills/graphify/SKILL.md`) alongside Ponytail and Caveman. Query an existing valid graph first, then verify the relevant source. If no graph exists, initialize a local code-only graph when worthwhile; otherwise use targeted reads and proceed.
- Use the pinned open-source CLI (no hosted service or API keys), refresh only after meaningful code changes, and never commit generated graph artifacts or run paid semantic extraction. Existing QC and project rules still apply.

## Additional engineering skills (on demand)

- Use only the relevant local skill(s) under `.agents/skills/`: `context-engineering` (session/task context), `planning-and-task-breakdown` (complex work), `incremental-implementation` (multi-file change), `debugging-and-error-recovery` (failure), `frontend-ui-engineering` (UI), `test-driven-development` (behavior changes/bugs). Apply together with Ponytail, Caveman and Graphify without loading irrelevant skill bodies. Use existing project tests and checkpoints, avoid repeated passing checks on unchanged code, and preserve all required QC/approval gates. Adapted from addyosmani/agent-skills 0.6.22 (MIT).
