# Theory — Build-time data consistency and failure policy

## Snapshot boundary
Astro collections make normalized records queryable during static generation. A separate acquisition step decouples network reliability from rendering, gives a reproducible artifact for inspection, and avoids external races between pages. The snapshot is a complete, validated inventory, not an incremental merge. When a successful source response omits an item, the next artifact omits it too. The file loader is appropriate because no custom network loader lifecycle is needed.

## HTTP validation and error classification
ETags are opaque server validators. Do not invent or parse them. Send the previous value only to the same configured source; 304 renews confidence in exactly that representation. Distinguish transient unavailability from authentication, validation and contract errors. The latter require intervention. A 24-hour stale bound limits how long a previous successful inventory can remain eligible for builds. This cannot guarantee instant takedowns during upstream outages: sensitive content needs a stricter fail-closed policy or another revocation channel.

## Atomic publication
Validate first, then write a temporary file beside the target and rename it. On typical local filesystems the rename switches readers from one complete file to another. It is not a distributed transaction or guaranteed crash durability without fsync. A metadata sidecar and separately written records could describe different versions. Keep a single writer and one artifact. Source identity must refer to the exact public inventory, not just a hostname.

## Retries, bounds and visibility
Only GET requests are retried. Use an explicit deadline and a small upper bound; fresh stale fallback is allowed solely for designated availability failures. HTTP 429 can carry Retry-After; this exercise caps total attempts and delays rather than blocking indefinitely (production should honor rate-limit contracts and back off). Log state, count and age, not tokens. A failed build leaves the last deployed version intact; the stale window applies to new builds, not already deployed pages. Monitoring and a deployment expiry policy may still be necessary.

## CSS scroll snap
Logical inline-axis snapping works with writing direction and creates usable browsing without a carousel library. Use proximity rather than mandatory to avoid trapping larger items. Keep controls optional because scrolling itself is native, make the shelf focusable and labelled, retain visible focus and use instant scrolling when reduced motion is preferred. Never make all items swipe-only. The reference shelf shows a bounded subset, and a normal list exposes all records.

## Interview questions
1. **Why not fetch the CMS in every Astro page?** A build could see multiple inconsistent versions, waste requests, and fail unpredictably. A single validated snapshot makes the rendering stage deterministic and limits the network boundary.
2. **Why not fallback on 401 or invalid schema?** These are actionable contract/security errors rather than availability errors. Hiding them behind cached data can perpetuate content whose publication should be revoked.
3. **What does an ETag guarantee?** It identifies a representation according to the origin's validator semantics. It is not an integrity signature or a timestamp. A 304 is only meaningful with the matching locally stored representation.
4. **How do you handle deletion?** Replace the authoritative inventory after a successful complete sync. Incremental merging without tombstones preserves stale records. The source must guarantee completeness.
5. **What is atomic rename not solving?** Multiple writers, power-loss durability, distributed coordination and deployment atomicity. Serialize the sync and use a suitable durable artifact store in CI.
6. **How would you monitor this?** Track upstream status, validation failures, attempts, snapshot age, record counts and build duration; alert when stale fallback begins or the cutoff approaches. Avoid logging credentials.

## References
- [Astro Content Layer loaders](https://docs.astro.build/en/reference/content-loader-reference/)
- [Astro content collections](https://docs.astro.build/en/guides/content-collections/)
- [HTTP conditional requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Conditional_requests)
- [CSS scroll snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap)
