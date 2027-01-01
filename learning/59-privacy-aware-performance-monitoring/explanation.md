# Theory — Field measurement without unnecessary collection

## Lab versus field
Task 53 tests a controlled build and viewport. Real-user metrics vary across devices, network conditions and interactions. LCP measures when the largest eligible content is rendered, INP represents interaction responsiveness, and CLS quantifies unexpected layout shifts using session windows. Use the web-vitals library rather than approximating these definitions with raw observers. Missing INP can mean no qualifying interaction; never replace absence with zero. These buckets are individual observations, not a Core Web Vitals assessment (which commonly uses the 75th percentile); consent and sampling bias affect interpretation.

## Astro integration and consent
An integration injects a processed page bootstrap whose dynamic import splits the measurement implementation from the initial script. A sessionStorage flag is local consent, not a tracking ID. The measurement module checks that flag again before sending. Revocation cannot recall already delivered or in-flight requests. Astro ClientRouter keeps the same document; the reference captures the first document's route category and stops sending after a soft navigation rather than treating soft navigations as separate page loads. A fresh hard load starts a new measurement.

## Minimize and aggregate
Only a broad route category, metric name, bucket and one random event ID cross the boundary. No exact values are retained. The event ID supports deduplication within a finite retention window; it does not identify a learner. An atomic transaction stores the dedupe marker and increments aggregate counts together. The completed-day filter and suppression reduce small-group disclosure but do not prove anonymity or differential privacy. Infrastructure may log IPs and access paths independently; configure logging, retention, access controls and any required consent policy before deployment.

## Reliable delivery and abuse
keepalive lets small requests continue during document teardown but does not guarantee delivery. Bounded batches reduce overhead; failures may lose data and that is preferable to durable sensitive telemetry queues. Exact origin and schema validation reduce unintended writes; they cannot authenticate anonymous client claims. Enforce rate limits, monitor abuse and avoid trusting telemetry for billing/security decisions. Use the server receipt day, not client timestamps.

## CSS
Relative color syntax derives a color from an existing one using channel expressions. Use it only as a progressive decorative enhancement with a concrete fallback. Keep text outside the bar, use readable labels and visible focus, and ensure high-contrast users can distinguish the rows even without fills.

## Interview questions
1. **Why web-vitals rather than three observers?** Correct metric lifecycle, page visibility, bfcache and CLS windows are subtle. The library handles those details; I still need to define what is collected and when.
2. **Is an event UUID anonymous?** It is a random dedupe token, not a user identity, but unique values can still be sensitive if correlated. Retain briefly, do not link to other events or log them.
3. **What is the difference between keepalive and reliable delivery?** keepalive permits bounded requests to outlive the document; it does not guarantee delivery or retries. Monitoring tolerates loss and reports its limitations.
4. **Why bucket on the client?** Minimizes exact data crossing the boundary. The cost is losing precise percentile calculation; choose the smallest data required by the intended dashboard.
5. **What happens when a group has 20 reports but one rare poor bucket?** A small count may reveal an individual. Suppress the entire group under this exercise's policy, not only one bucket from a known total.
6. **Can anonymous telemetry be trusted?** No. Enforce shape, quotas and rate limits, but recognize values are forgeable. Use it as a diagnostic signal, cross-check against lab metrics.
7. **How do you monitor SPA navigation?** Document Web Vitals do not automatically become route-level metrics. Use explicit soft-navigation instrumentation when supported and label it separately, never silently combine them.

References: [Astro Integration API](https://docs.astro.build/en/reference/integrations-reference/), [Web Vitals](https://web.dev/articles/vitals), [web-vitals](https://github.com/GoogleChrome/web-vitals), [relative colors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors/Relative_colors).
