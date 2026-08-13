# Repository Usefulness Assessment

**Repository:** oscarhurman39-sys/code-review-graph
**Assessed:** 2026-08-13
**Last commit present:** 2026-08-02
**Tracked files:** 362

## What this repository is

A persistent, local-first knowledge graph for token-efficient code review: Tree-sitter parsing into a SQLite graph, 30 MCP tools plus 5 prompts, incremental git-based updates, hybrid FTS5/vector search, flow and community detection, risk-scored change analysis, a CLI, a VS Code extension, and a GitHub Action renderer.

## Activity and state

Actively developed (packaging and eval fixes within the last two weeks), with serious engineering hygiene: a 4-version pytest CI matrix with a coverage floor, bandit/mypy/ruff gates, documented security invariants (parameterized SQL, path-traversal and prompt-injection defenses), schema migrations to v9, and a beads-based issue tracker.

## Usefulness assessment

**Rating: High**

- A first-party product repo solving a problem this account hits constantly: token cost of letting agents explore codebases. The graph-first workflow (≤5 tool calls, ≤800 tokens of context per task) is a genuine differentiator if the accuracy holds up, and the repo measures that (`eval` command, benchmark docs).
- Dogfooding leverage is unusually good — every other repo in this account is a test corpus, and the heavyweight ones (playwright, t3code) are exactly where token-efficient review matters.
- Main risks: the 30-tool MCP surface is large to maintain, and multi-language parser breadth is a permanent upkeep tax.

## Recommendation

**Keep — core repo.** Highest-leverage next step is dogfooding it on the account's own large repos and feeding results into the eval benchmarks.
