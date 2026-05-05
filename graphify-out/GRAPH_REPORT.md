# Graph Report - .  (2026-05-05)

## Corpus Check
- Corpus is ~105 words - fits in a single context window. You may not need a graph.

## Summary
- 9 nodes · 10 edges · 3 communities (2 shown, 1 thin omitted)
- Extraction: 70% EXTRACTED · 30% INFERRED · 0% AMBIGUOUS · INFERRED: 3 edges (avg confidence: 0.82)
- Token cost: 350 input · 780 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Knowledge Graph Config|Knowledge Graph Config]]
- [[_COMMUNITY_Graph Query Commands|Graph Query Commands]]
- [[_COMMUNITY_Mobile Programming Project|Mobile Programming Project]]

## God Nodes (most connected - your core abstractions)
1. `graphify` - 7 edges
2. `graphify query` - 3 edges
3. `Mobil-Programlama` - 2 edges
4. `graphify path` - 2 edges
5. `graphify explain` - 2 edges
6. `Örnek mobil programlama soruları ve kod örnekleri` - 1 edges
7. `graphify-out/GRAPH_REPORT.md` - 1 edges
8. `graphify-out/wiki/index.md` - 1 edges
9. `graphify update` - 1 edges

## Surprising Connections (you probably didn't know these)
- `Mobil-Programlama` --governed_by--> `graphify`  [INFERRED]
  README.md → CLAUDE.md

## Hyperedges (group relationships)
- **graphify CLI commands for cross-module queries** — claude_graphify_query, claude_graphify_path, claude_graphify_explain [EXTRACTED 1.00]

## Communities (3 total, 1 thin omitted)

### Community 0 - "Knowledge Graph Config"
Cohesion: 0.5
Nodes (4): graphify-out/GRAPH_REPORT.md, graphify, graphify update, graphify-out/wiki/index.md

### Community 1 - "Graph Query Commands"
Cohesion: 0.67
Nodes (3): graphify explain, graphify path, graphify query

## Knowledge Gaps
- **4 isolated node(s):** `Örnek mobil programlama soruları ve kod örnekleri`, `graphify-out/GRAPH_REPORT.md`, `graphify-out/wiki/index.md`, `graphify update`
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `graphify` connect `Knowledge Graph Config` to `Graph Query Commands`, `Mobile Programming Project`?**
  _High betweenness centrality (0.875) - this node is a cross-community bridge._
- **Why does `Mobil-Programlama` connect `Mobile Programming Project` to `Knowledge Graph Config`?**
  _High betweenness centrality (0.250) - this node is a cross-community bridge._
- **Why does `graphify query` connect `Graph Query Commands` to `Knowledge Graph Config`?**
  _High betweenness centrality (0.018) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `graphify query` (e.g. with `graphify path` and `graphify explain`) actually correct?**
  _`graphify query` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Örnek mobil programlama soruları ve kod örnekleri`, `graphify-out/GRAPH_REPORT.md`, `graphify-out/wiki/index.md` to the rest of the system?**
  _4 weakly-connected nodes found - possible documentation gaps or missing edges._