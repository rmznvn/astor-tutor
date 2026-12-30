# Release Manifest & Deployment Integrity Gate

## Scenario
Prevent broken knowledge-hub releases by checking generated routes and immutable assets before publication.

## Requirements
- Extend Task 32 build metrics with a post-build manifest of static HTML and asset hashes; exclude server bundles and private runtime data.
- Validate internal links and fragments in generated HTML using a real parser; handle base paths, percent encoding, duplicate IDs and missing targets. Explicitly classify dynamic routes rather than pretending they are static.
- Fail CI before deployment for broken links, duplicate IDs or asset budget violations. Generate a machine-readable report and a local accessible HTML viewer.
- Use CSS grid with minmax(0,1fr) and :has() for report filter decoration; native checkboxes filter failures without a framework. No essential status communicated by color alone.
- Measure scan time and output bytes on at least 100 pages; target under 3 seconds locally and report actual environment.
- Record architecture decisions, failure cases and actual measurements in your implementation PR.

## Acceptance criteria
A deleted asset, broken fragment, duplicate ID and oversized JS each fail the gate. Dynamic route exceptions are explicit. Report contains no server files or secrets. Clean fixture passes and report works at 320px.

## Hints
Why inspect generated output rather than source links? How do URL resolution and base paths interact? What should happen when a route cannot be verified statically?

## Stretch goals
Add srcset parsing, redirect graph validation, and signed manifests verified by a deployment smoke test.
