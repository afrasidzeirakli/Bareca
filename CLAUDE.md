## graphify

The `graphify` CLI is not vendored in this repo and `graphify-out/` is gitignored,
so a fresh checkout (or a fresh Claude Code web container) has neither. Set both up with:

```bash
uv tool install graphifyy      # or: pipx install graphifyy
graphify install --project     # regenerates .claude/settings.json hooks for this machine
```

Then type `/graphify .` in the assistant to build the graph (the semantic pass also
covers docs and HTML; `graphify update .` alone is AST-only and skips them).

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
