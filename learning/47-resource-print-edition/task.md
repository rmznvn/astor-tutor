# Server-rendered Resource Print Edition

## Scenario
Generate a dedicated static print edition from existing resources with Astro render, scoped print CSS and progressive print controls.

## Requirements
Use getCollection and render to create a static print index and one print route per existing public resource. Apply the existing publication policy, sort deterministically and preserve local heading IDs and fragment links within each document. Add a progressively enhanced print button. Use paged media, break rules and print-specific layout; no hydration. Restrict to trusted Markdown.

## Acceptance criteria
- [ ] Two resources with the same heading slug each have a working local link in their separate print documents. Drafts never appear. Print preview hides controls, uses readable text and allows long articles to span pages. Browser print works without JS. Rebuild updates the index.

## Hints
How can getStaticPaths pass a collection entry to a route? Why are heading IDs scoped to a document? Which CSS rules apply only to print?

## Stretch goals
Implement a combined edition with a tested AST transformation that prefixes heading IDs and rewrites same-document links; test footnotes and duplicate headings.
