# .ua — Understand-Anything knowledge graph

This directory holds a committed knowledge graph of this repository, produced with
[Understand-Anything](https://github.com/Egonex-AI/Understand-Anything). It is data, not
source: nothing in the build, the CLI, or the dashboard reads it.

| File | What it is |
| --- | --- |
| `knowledge-graph.json` | The graph itself: nodes (files, functions, types), edges (imports, contains, calls, documents, tests), architectural layers, and a guided tour. |
| `fingerprints.json` | Per-file structural fingerprints, so a re-run only re-analyzes what changed. |
| `meta.json` | The commit the graph was built from, and when. |
| `config.json` | Output language and auto-update preference. |
| `.understandignore` | What was excluded from analysis (vendored CDP protocol JSON, lockfiles). |
| `intermediate/scan-result.json` | The deterministic file inventory and import map, kept so incremental runs can skip a full scan. Not committed. |

## Open the dashboard

No Claude Code, no LLM, no API key — Node.js >= 18 is the only requirement:

```bash
npx https://github.com/Egonex-AI/Understand-Anything/releases/latest/download/understand-anything-viewer.tgz .
```

It prints a tokenized `http://127.0.0.1:5173/?token=…` URL and serves the graph read-only
from local disk. Start on the Overview (twelve architectural layers), click a layer to drill
into its files, or open the Learn tab for the twelve-step tour that walks the codebase in
dependency order — entrypoint, command parsing, the daemon boundary, the CDP layer,
snapshots and refs, then streaming and the dashboard client.

## Refresh it

With the plugin installed in Claude Code (`/plugin marketplace add Egonex-AI/Understand-Anything`
then `/plugin install understand-anything`):

```
/understand           # incremental by default — only changed files are re-analyzed
/understand --full    # full rebuild
```

## How this graph was built

Structure is deterministic: tree-sitter parsed all 305 tracked files and extracted
functions, types, exports, call sites and resolved imports. The semantic layer — file
summaries, layer assignments, the tour — was written by reading the sources. Where a file
carries a doc comment (`//!`, `///`, JSDoc) or a markdown heading, its summary comes from
that text; where a symbol has no doc comment its summary states the signature and says so,
rather than guessing at intent.
