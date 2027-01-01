# Dependency-aware Learning Paths & Cycle Detection

## Scenario
The curriculum has grown beyond 57 tasks. Learners need to know which exercises are foundational, which can be tackled in parallel and which are blocked by prerequisites. An editorial mistake must not publish an impossible learning path.

## Requirements
- Define a typed Astro collection of curriculum nodes: stable ID, title, list of prerequisite IDs and summary. Keep existing collection declarations. Use a fixture of at least six lessons including a diamond dependency and an independent node; later connect to your actual resources.
- Validate duplicate IDs before the loader can overwrite them, repeated prerequisites, missing IDs and self-edges. Detect cycles (including disconnected cycles) with a useful cycle path. Cap inputs and edge counts; fail the build on malformed graph.
- Implement a deterministic topological traversal using the dependency direction correctly. Derive a level (longest prerequisite chain) and immediate prerequisites for each node. Avoid assuming numeric task order is the dependency order.
- Render a prerendered /learning-paths/ route with ordered levels and semantic prerequisite links. With no JS, display the complete path. With JS, show a native checkbox per completed task, derive available/blocked/completed states, and announce the number of available tasks. Completion is a local simulation, not a write to Task 51's private database.
- Enforce a consistent completion model: a task cannot be checked with unmet prerequisites; unchecking an ancestor clears its affected descendants. No automatic completion of missing prerequisites. Do not send the entire content body to the browser; project public IDs/dependencies only.
- Use named grid lines for lesson node and dependency details columns on wider viewports; collapse to one column. Decorative connectors must not be the only prerequisite signal. Use semantic headings and visible focus; no drag dependency.
- Add unit tests for graph ordering, validation, cycle path, diamond and completion invalidation. Measure graph calculation for a synthetic 1000-node bounded graph; report actual duration and complexity.

## Acceptance criteria
- [ ] All prerequisites precede their dependents; ordering is deterministic across shuffled inputs.
- [ ] Missing/duplicate/self/cyclic dependencies fail with useful diagnostic text; a disconnected cycle is caught.
- [ ] Diamond join cannot be started until both branches are completed; removing either ancestor invalidates join descendants.
- [ ] All information remains available with JS disabled. Controls become enabled only after enhancer initialization. Status is not conveyed by color alone.
- [ ] At 320px no horizontal document overflow, keyboard works, prerequisite links resolve; no additional framework hydration.
- [ ] Unit tests and production build pass; record timings for 1000 nodes and a trade-off of the chosen algorithm.

## Hints
Which way should edges point for topological sorting? What does an indegree of zero represent? Why do nodes left after a topological traversal include more than cycle members? How can a single traversal invalidate transitive dependents? Which data structures avoid scanning the entire graph for every edge?

## Stretch goals
- Compute the minimal unfinished prerequisite closure for a selected learning goal.
- Visualize independent tracks without making the diagram the only accessible representation.
- Connect the projection to Task 51's private progress server island; decide how to handle inconsistent historical completion.
