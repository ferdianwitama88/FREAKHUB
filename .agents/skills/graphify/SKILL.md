---
name: graphify
description: Build and query a private local code graph to navigate source, dependencies and architecture efficiently; use for codebase questions and nontrivial changes when a graph is available.
---

# Graphify — local-only workflow

Safety-focused adaptation of Graphify-Labs/graphify, CLI 0.9.140 (upstream revision 6f8b2d1da28a9b53b7282ea2bfdaa90f1032f770). This is a concise project skill, not the full upstream assistant skill. Retains Apache-2.0 and legacy MIT notices.

1. At the start of relevant coding work, locate the repository root and check for `graphify-out/graph.json`. When a usable graph exists, query it first: `graphify def NAME`, `graphify callers NAME`, `graphify callees NAME`, `graphify outline FILE`, `graphify path "A" "B"` or `graphify query "question" --budget 1500`. Query only what is needed. Verify relevant source lines before editing; graph edges may be inferred, incomplete or stale. Follow Ponytail and Caveman and all required QC.
2. For a first trivial lookup, a missing/stale graph, or unavailable CLI/network, use targeted source reads and proceed; do not block the work. For nontrivial reusable project work, initialize the code graph once when appropriate. Verify the official package source and Python >=3.11.5,<3.15; if the tool is absent and installation is possible within the authorized environment, use isolated `uv tool install graphifyy==0.9.140` (or `pipx install graphifyy==0.9.140`). Do not change app dependencies or install global hooks. Do not overwrite a working compatible tool merely to match the pin.
3. Review scan scope and ignored paths before indexing; exclude secrets, private records, local caches, generated binaries and media. Set GRAPHIFY_BACKEND=none for the graph process (PowerShell syntax: `$env:GRAPHIFY_BACKEND = 'none'`; POSIX: `export GRAPHIFY_BACKEND=none`). Run `graphify extract . --code-only` from the checkout root, or scope to the relevant code directory. Only local deterministic extraction is allowed by default; never let provider auto-detection use existing API keys. Do not collect sensitive contents, use hosted Graphify, upload graphs or connect paid services. Do not commit graphify-out/ artifacts, caches or query logs.
4. After meaningful source changes, refresh an existing graph once per completed work package using the same local-only configuration (`graphify update .`), not after each edit. Rebuild only when justified. Verify graph exists and query returns relevant paths; empty or unsupported sources are not a successful mapping. Record actual validation, not projected savings.
5. Roblox Studio scripts not exported locally are not automatically in the graph. Confirm Luau parser coverage on representative scripts; use MCP Studio and targeted reads where necessary. Preserve live project state.

Upstream documentation: https://github.com/Graphify-Labs/graphify/tree/6f8b2d1da28a9b53b7282ea2bfdaa90f1032f770
