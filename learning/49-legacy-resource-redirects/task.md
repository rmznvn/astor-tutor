# Legacy Resource Redirects & Recovery

## Scenario
You moved old /learn/ article URLs into the /resources/ library. Existing inbound links must land on the correct canonical article. Unknown aliases should produce a useful 404, never silently redirect to the homepage.

## Requirements
- Define at least three explicit mappings of old slugs to existing resource IDs. Use a typed data manifest and pure validator; reject duplicate aliases, invalid slug syntax and destinations not present in the resources collection.
- Add an on-demand /learn/[slug].astro route with the existing adapter. Accept GET/HEAD and return 405 for unsupported methods. Resolve only an allowlisted alias and redirect directly to its real /resources/[slug]/ path with HTTP 301. No redirect chains, arbitrary query-controlled redirect destinations or external URLs.
- Set explicit cache policy during testing; explain how to use temporary redirects during uncertain migrations and why production 301 caching needs care.
- Respect the project's base and trailing-slash conventions. Define a policy for old query parameters (drop them in this exercise). Do not generate old routes in the sitemap or canonical metadata.
- For unknown alias return a genuine 404 with a clear message, link to the resource index and up to three public reading suggestions derived from the public resources collection. Avoid echoing raw URL text. Design the recovery layout with CSS grid-template-areas; preserve semantic DOM order and keyboard access.
- Keep known resource pages static from Task 02. Add tests for manifest validation, status, Location, and final destination.

## Acceptance criteria
- [ ] Each configured alias returns 301 and targets a valid 200 resource in one hop.
- [ ] Unknown aliases return 404, not soft 404 or redirect to home. Suggestions and resource link work with JS disabled.
- [ ] Malformed destination/duplicate aliases fail validation; nonexistent target never generates a broken redirect.
- [ ] Query parameter such as ?next=https://example.com cannot change destination; query is dropped.
- [ ] Existing resource routes, sitemap and build stay intact. Test full deployed server status, not only a browser navigation.
- [ ] Recovery layout has no overflow at 320px and 200% zoom; focused links remain visible and tab order matches reading order.

## Hints
1. An alias is not a destination. Why store a resource ID instead of a free-form URL?
2. Which status code indicates a permanent page move? What does the Location header contain?
3. For redirects, the final status is just as important as the first response. Inspect without following, then follow.
4. An unknown alias should be distinguishable from an invalid migration manifest.
5. Named grid areas can rearrange visual presentation while DOM order stays unchanged.

## Stretch goals
- Add a build-time preflight report using your Task 26 audit/integration pattern.
- Add a migration test checking every alias and terminal response in CI.
- Compare Astro config redirects with hosting-level redirects for a completely static deployment.
