# Theory — Content graphs and deterministic build contracts

## Content Layer
A collection schema validates individual records. Cross-record references and graph invariants need a second validation pass. The file loader requires unique IDs; validate raw records before returning them from a parser to prevent duplicate keys disappearing. A static route can fail its build rather than publish an impossible curriculum.

## Graph direction and cycle detection
An edge from prerequisite to dependent means the prerequisite must appear first. Kahn's algorithm counts outstanding incoming edges, emits nodes with zero indegree, then decrements their dependents. A stable input and sorted adjacency make the queue deterministic. If not all nodes are emitted there is a cycle, but the residual set also includes nodes blocked by it. A DFS with active/finished colors over prerequisite edges can produce a concrete back-edge cycle path. Bound the fixture to keep recursion safe; for much larger graphs implement an iterative stack.

## Levels and completion
Level zero represents nodes without prerequisites. For every other node, level = 1 + max(prerequisite levels). Same-level tasks need no prerequisites from their own level. Completion is a set that must be downward closed; derive the canonical set by walking topological order once, retaining a checked node only after all its prerequisites were retained. Recompute available tasks from this set. This makes removing an ancestor invalidate downstream selections without ad hoc event chains.

## CSS and interaction
Named grid lines express meaningful alignment independent of visual card order. The DOM keeps a consistent reading sequence, with prerequisite links and text states. No CSS line or arrow is essential. Use plain browser JS for a bounded simulation; build-time graph validation runs on the server and the client receives only IDs and prerequisite relationships.

## Interview questions
1. **Why not sort by numeric exercise ID?** IDs identify records, not graph order. Dependencies may cross tracks and can change; the graph itself must decide valid order.
2. **What does Kahn's failure prove?** A cyclic graph exists. Unprocessed nodes may depend on a cycle without being part of it, so a residual list is not a cycle path.
3. **Complexity?** Traversal is O(V+E), plus sorting IDs and adjacency lists for determinism. Memory is O(V+E). Avoid Array.shift on a long queue; use an index.
4. **Why validate duplicates before collection insertion?** A keyed store may overwrite one duplicate, hiding the original editorial error. A per-entry schema cannot inspect the entire inventory.
5. **Why derive available states instead of store them?** They are a deterministic projection of the graph and completion set. Persisting redundant flags creates consistency bugs.
6. **How would you scale?** Bound authoring input, use iterative cycle diagnostics, cache immutable graph versions, and keep private completion separate from public prerequisites. Measure actual workload before optimizing.

References: [Astro content collections](https://docs.astro.build/en/guides/content-collections/), [Content loader reference](https://docs.astro.build/en/reference/content-loader-reference/), [Named grid lines](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Grid_layout_using_named_grid_lines).
