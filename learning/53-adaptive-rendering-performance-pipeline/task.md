# Adaptive Rendering & Performance Regression Pipeline

## Scenario
The editorial insights page must remain useful on slow devices. A statistical comparison UI is helpful only once readers reach it. The team needs a reproducible gate that catches a refactor that hydrates a large island on page load, leaks the entire content collection into serialized props, or shifts content on hydration.

## Requirements
- Consume Task 52's published snapshot via its Astro collection; prerender /editorial-insights/ even though Task 51 introduced an adapter for dynamic pages. Render accessible title, summary count and a list of all public resources in static HTML. Native details expose resource metadata.
- Derive a bounded public view model for a comparison of summary word/character counts (max 12 records, deterministic ordering). Do not send the full collection, CMS metadata, or private study progress to the client. Clearly label the sample and metrics.
- Add a small directly imported React island using client:visible. Before hydration its controls are disabled and useful explanatory text is present; the static inventory works without JS. When visible, controls let the user choose word or character count and see an accessible ranked list. Focus remains on the control, and decorative bars are hidden from assistive technology.
- Practice CSS interpolate-size and ::details-content to animate opening/closing information where supported; use @supports, retain native behavior in unsupported browsers, and disable transitions for reduced motion. Explain that animating size can run layout; limit this to one small user-triggered disclosure at a time (do not animate the whole inventory).
- Choose a cold browser viewport in which the comparison is below the fold without fake spacer content. Verify the React component is not hydrated initially and becomes interactive when scrolled into view. Avoid global hydration or duplicated listeners with existing Astro navigation.
- Add production-build Playwright checks for no JS, keyboard, 320px overflow, state switching, privacy of serialized props, decoded JS bytes before scrolling and after hydration, HTML bytes, and layout shifts before interaction. Collect layout-shift entries with hadRecentInput=false, excluding unsupported browsers from this specific measurement.
- Add a dedicated CI job: install pinned dependencies and browser, seed deterministic CMS fixtures, sync/build, serve the production app, run budgets, upload a JSON measurement report/trace on failure. No real CMS secrets required for tests. Fail CI on regressions rather than quietly adjusting thresholds.

## Acceptance criteria
- [ ] Static inventory is useful without JS, with all records, native disclosure, and accessible headings.
- [ ] Public payload is at most 12 compact metric rows; no summaries or credentials in serialized island props. Large fixtures do not grow island data without bound.
- [ ] In a cold desktop-sized test viewport the island is below fold and not hydrated at the initial checkpoint, then hydrates after scrolling. An eager hydration mutation causes the test to fail.
- [ ] Ranking changes correctly and text labels match bar values; sorting ties are deterministic. Empty inventory does not render a misleading chart.
- [ ] 320px mobile, reduced motion and keyboard focus remain usable. Native disclosure still works if CSS features are absent.
- [ ] Initial decoded external JS ≤ 32 KiB, total after deferred interaction ≤ 300 KiB, decoded HTML ≤ 64 KiB on the fixture, pre-input layout shift sum ≤ 0.10. Treat these as exercise budgets, not universal performance standards.
- [ ] CI produces real measured values and fails on exceeded thresholds. Include a short measurement note: device/environment, units, cold cache, route, initial window, and limitations.
- [ ] Existing routes and earlier tests pass; build succeeds with Task 52 mock.

## Hints
1. Which functionality must be visible in HTML before any browser JavaScript runs?
2. What is the difference between an island's server-rendered HTML and its client hydration trigger?
3. Which values cross the server/browser boundary when props are serialized?
4. Why might a hidden element fail to trigger IntersectionObserver? How can you prove the chart is below fold?
5. Which browser measurement reports decoded bytes, and why is that different from download bytes?
6. How could a test catch premature hydration without using flaky real-world network timing?

## Stretch goals
- Compare client:idle, client:load and client:visible using a controlled branch and quantify the trade-offs.
- Add an interaction latency budget under fixed Chromium CPU/network throttling with repeated measurements.
- Add bundle analysis for dependency duplication and a per-route baseline report keyed by commit.
