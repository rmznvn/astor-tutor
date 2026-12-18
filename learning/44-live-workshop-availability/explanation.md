# Theory — Live Content Layer and resilient data fetching

## 1. Build-time vs live collections
A build-time Content Layer loader updates the stored content snapshot during development/build. A live collection instead invokes its loader at request time, which is useful when availability changes independently of a deployment. Stable live collections were introduced in Astro 6; older projects need a compatible upgrade or a conventional server fetch. Live definitions belong in src/live.config.ts, not the existing src/content.config.ts. The public listing is on-demand while ordinary guides can stay static.

## 2. LiveLoader contract
A typed live loader has a name, a collection loader and a single-entry loader. The collection method returns entries with stable id/data pairs; the single-entry method returns an entry or undefined when it does not exist. Explicit errors are returned separately. A string ID passed to getLiveEntry maps to an entry filter with an id. A Zod schema on the definition can add validation/types; the loader also validates the complete response, including cross-record uniqueness. The data source must not silently collapse failures into empty arrays.

## 3. Data invariants and derived information
For capacity c > 0 and reserved r where 0 ≤ r ≤ c:
remaining = c − r; fill percentage = (r / c) × 100.
Validate the inputs before deriving both; otherwise an impossible count could produce a negative width or misleading availability. Do not store a separate remaining field as another source of truth. A valid empty feed is different from an unavailable feed, and known missing entry differs from failing to retrieve the feed.

## 4. Request boundaries and freshness
A server-only upstream URL is controlled configuration, never a request parameter. Use a request timeout, validate status and response data, and return a generic failure. A simple no-store policy guarantees the browser is not instructed to reuse the response; upstream caching and deployment caching must also be considered. Request-time reading increases dependence on upstream latency and reliability. Production might add a short cache, coalescing, rate limits, response-size limits, monitoring and transparent stale fallback. Cache hints alone should not be mistaken for an implemented cache.

## 5. Registered CSS custom properties
Ordinary CSS custom properties are token sequences. @property registers one with a grammar, initial value and inheritance behavior, allowing a percentage to interpolate smoothly between 0% and the real capacity fill. The unanimated rule must always set the final value. A gradient bar can visualize reserved seats, but text communicates the underlying numbers and full/available status. Use reduced-motion preferences and avoid flashing or constant animation. The GET form and links remain useful without JS.

## Interview questions and sample answers
1. **When choose a live collection rather than a static one?** “When the data must reflect changes without deployment, such as capacity or inventory. For mostly static articles, build-time data gives simplicity and performance. I explicitly assess latency, cache and upstream failure.”
2. **How do you handle a missing entry versus an outage?** “Only return not found after successfully retrieving valid data. Transport, timeout and validation errors are unavailable states and should produce a different response and recovery message.”
3. **Why validate at the data boundary?** “TypeScript checks my code, not an external JSON response. A runtime schema catches invalid types/ranges and I check invariants spanning records, like duplicate IDs, before rendering.”
4. **What does no-store guarantee?** “Compliant HTTP caches should not retain the response. It doesn't make upstream data fresh, prevent an independent service worker cache, or eliminate all copies. For production I coordinate the full caching chain.”
5. **How would you avoid overloading an upstream API?** “Use bounded requests, perhaps a shared short TTL cache, request coalescing, upstream pagination and monitoring. If stale data is acceptable, clearly expose freshness and never invent availability.”
6. **What does CSS @property add?** “It defines the value type, default and inheritance of a custom property. Typed percentages can animate continuously. I retain a static end state, reduced motion and a text alternative.”

## Further reading
- [Astro live content collections](https://docs.astro.build/en/guides/content-collections/#live-content-collections)
- [Live loader API](https://docs.astro.build/en/reference/content-loader-reference/#live-loader-api)
- [MDN AbortSignal.timeout](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static)
- [MDN @property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property)
