# Quoxxon (AI_TEAM_PROJECT)

A platform for a self-operating team of AI agents. Status: planning, no source code yet. The candidate base is Paperclip (Node 24+, pnpm, PostgreSQL, UI/API on :3100); see notes/paperclip.md.

- Windows dev machine: prefer cross-platform scripts and give paths with forward slashes.
- Never commit secrets or `.env`. Use free or local tooling only, with no paid API dependencies.
- Keep the token cost down: answer from the graph or a targeted read, do not rescan the repo, and use a subagent only when a task truly fans out.
- When code lands, add its build, test and lint commands here.

## graphify

**Paused during the planning phase.** The repo is small enough to read directly, so the graph is not worth its build and per-call cost. Ignore the rules below until the graph is re-enabled (planned for week 3–4, pointed at the Paperclip source, not this repo). To re-enable: `mv .claude/settings.graphify-hooks.json.disabled .claude/settings.json` and rebuild with `/graphify`.

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
