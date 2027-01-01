# Privacy-aware Performance Monitoring

## Scenario
The hub passes lab budgets but real devices behave differently. Build a small opt-in measurement pipeline that reports broad performance distributions without collecting URLs, search queries, account data, device identifiers or individual measurements in a persistent analytics table.

## Requirements
- Add a local Astro integration injecting a tiny processed bootstrap. Only dynamically import web-vitals after explicit opt-in stored in sessionStorage. Opting in requires a fresh document load; revocation stops subsequent submissions. Do not enable monitoring by default. Honor Global Privacy Control and Do Not Track when present as an additional exercise policy.
- Measure LCP, INP and CLS via web-vitals (which uses PerformanceObserver and handles metric lifecycle). Unsupported/missing metrics are absent, not zero. Limit to hard-document navigation; do not misattribute measurements to ClientRouter soft routes. Classify the initial route into a small public enum, never transmit URL, referrer, title, selectors or user/session IDs.
- Quantize each metric into good / needs improvement / poor before transmission, using documented thresholds. Send bounded batches of at most three events, using random per-event IDs solely for retry deduplication; no cross-event user ID. Send on callback, coalesce nearby events and flush on visibility hidden using fetch keepalive; retry at most once when still visible. Do not block unloading.
- Implement on-demand Astro POST endpoint with strict origin, content type and streaming byte limits, schema allowlist, duplicate handling, private no-store. Store only daily category/metric/bucket counts and short-lived random dedupe IDs in SQLite (single persistent Node deployment). Atomic aggregate + dedupe transaction; reject malformed entire batches. No raw measurements, cookies or bodies in logs. Add rate limiting at deployment boundary and explain anonymous client data is forgeable.
- Render an on-demand aggregate dashboard that suppresses groups under 20 reports and any group containing a nonzero bucket below 5. Expose only completed UTC days, avoid date ranges that reveal suppressed counts; explain this is a teaching heuristic, not a guarantee of anonymity. No user-level reports. Use relative color syntax with fallback for bar decoration, numerical text labels and semantic headings.
- Verify storage and endpoint policy with unit tests and browser checks for opt-out, opt-in, duplicate delivery, invalid data, missing APIs, payload limits and failed fetch. Measure bootstrap and deferred chunk costs against Task 53; record actual values. No third-party destinations.

## Acceptance criteria
- [ ] Fresh browser makes no telemetry requests and does not load web-vitals until opt-in; opt-out stops future collection.
- [ ] Unsupported metrics do not generate fabricated zeros; soft navigation not separately attributed.
- [ ] Valid duplicate event does not increment aggregate twice; invalid mixed batch stores nothing.
- [ ] Body > 4 KiB, unknown fields, unknown enum and cross-origin requests rejected.
- [ ] Database contains only counts and expiring event IDs, no URLs, exact measurements, IPs or user IDs; small groups suppressed.
- [ ] Dashboard usable at 320px, 200% zoom, reduced motion and high contrast; text conveys counts without colors.
- [ ] Build, tests and privacy inspection pass; report bootstrap bytes, lazy chunk bytes, and monitoring request count in controlled browser.

## Hints
Which performance metrics depend on a user's interaction or page lifecycle? Can a browser measurement be assumed trustworthy? Why quantize before sending? How can a duplicate retry be made idempotent without identifying a person? Which groups could leak information even in an aggregate?

## Stretch goals
- Add a configurable sampling policy and test representativeness without persistent identifiers.
- Design a retention job, access control and suppression review suitable for the deployment.
- Compare lab and field distributions; document consent bias, device mix and sample-size limits.
