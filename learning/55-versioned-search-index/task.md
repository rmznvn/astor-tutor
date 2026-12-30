# Versioned Search Index & Race-safe Retrieval

## Scenario
Scale the resource search from Task 11 using a bounded, versioned static index and a worker with stale-response protection.

## Requirements
- Generate a deterministic public search index from Task 52 at build time using a static Astro endpoint; cap records and text lengths.
- Load only on explicit search intent. Move matching to a Web Worker; version messages and reject stale responses when queries change.
- Provide a no-JS link to the complete resource archive. Announce results, empty and failure states; avoid focus stealing.
- Use CSS content-visibility:auto with contain-intrinsic-size for long result lists; verify keyboard navigation and disable the optimization if it causes accessibility issues.
- Measure index bytes, worker response time and initial JS; target 256 KiB index, 10 KiB enhancement script, median query below 50ms on a documented fixture.
- Record architecture decisions, failure cases and actual measurements in your implementation PR.

## Acceptance criteria
Rapid typing cannot render old results; network failure exposes retry; index schema mismatch fails visibly; no private fields; at most 50 displayed results and no initial index request.

## Hints
What is the difference between aborting a fetch and ignoring an obsolete worker message? How can the static endpoint share the build snapshot? What is the cost of indexing every keystroke?

## Stretch goals
Add language-aware tokenization and a benchmark comparing precomputed normalized text with per-query normalization.
