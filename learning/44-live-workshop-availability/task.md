# Live Content Collections & Workshop Availability

## Scenario
Your knowledge hub now offers optional workshops. Seats remaining change independently of website deployments, so static content would be stale. Build a public availability board whose values come from a request-time feed, not from a new Astro build.

## Requirements
- Use Astro 6+ stable live collections (check the installed version and compatible Node adapter before proceeding). Keep the existing build-time collections in content.config.ts. Define a separate live collection in live.config.ts.
- Create a small mock upstream service using a local JSON fixture. Its entries contain a stable ID, title, capacity and reserved count. Edit the fixture without rebuilding Astro; the next request must reflect the change.
- Implement a typed custom LiveLoader with loadCollection and loadEntry, an optional availability filter, and runtime validation. Validate capacity > 0, reserved between 0 and capacity, and unique slug-safe IDs. Use one validation/fetch function; never derive the feed URL from user input.
- Bound the upstream request with a timeout. Distinguish an empty feed, missing entry, unavailable/malformed feed and invalid query; don't report an upstream outage as zero seats. Use generic errors and no-store for exercise responses.
- Add an on-demand /workshops/ listing and /workshops/[id]/ detail route using getLiveCollection/getLiveEntry. Only published public data is present; never expose keys or draft content.
- Add a native GET availability filter (all / available), detail links, manual refresh and recovery states. The refresh should request fresh server data; no hydration or repeated background polling.
- Use @property to register a percentage custom property and animate a decorative capacity fill with a static fallback. Always provide text with reserved/total, seats remaining and available/full status. Respect reduced motion and keyboard focus; no information conveyed by color alone.
- Keep existing public pages prerendered. Document limitations of the local mock and cache policy, and how to reduce upstream load in production.

## Acceptance criteria
- [ ] Run build even with the mock service stopped; start mock and runtime, open the workshops page. Other routes still function.
- [ ] List and detail show the correct capacity and remaining count; a full workshop is labeled Full. Filter works without JS.
- [ ] Change reserved in fixture and reload; updated count appears without rebuilding or restarting Astro.
- [ ] Empty array returns 200 with a helpful empty state; invalid query returns 400, missing ID from valid feed returns 404.
- [ ] Stop mock, return malformed JSON, duplicate IDs, or impossible reserved/capacity in separate tests: show a friendly 503 and retry link, not misleading empty availability.
- [ ] Upstream timeout is bounded and query cannot change the remote host. No private data or API credential appears in public output.
- [ ] CSS bar matches reserved/capacity, text remains accurate with animation unsupported/disabled. 320px, 200% zoom, keyboard and reduced-motion tests pass.
- [ ] Inspect Network: no browser request to the upstream service and no unnecessary framework runtime.

## Hints
1. Compare the lifetime of a build-time loader's store with a live loader's per-request result.
2. Model the data and its invariants before writing the fetch logic. What does a missing ID mean if the upstream request failed?
3. What object shapes do the two live loader methods return? What happens when loadEntry returns undefined?
4. Which layer should own timeout, schema validation and error classification?
5. Derive remaining and percentage from two validated numbers. The visual fill can be decorative if the equivalent text is already visible.
6. A registered CSS custom property has a syntax and an initial value; how would you preserve a valid end state without motion?

## Stretch goals
- Add dependency-injected fetch tests for timeout, malformed JSON, duplicate IDs and missing entries.
- Introduce a short shared cache with explicit freshness and stale labeling; measure the difference in upstream request count and availability delay.
- Replace mock feed with a real public CMS/API using server-only credentials and upstream pagination. Do not mix public live data with private drafts from Task 41.
