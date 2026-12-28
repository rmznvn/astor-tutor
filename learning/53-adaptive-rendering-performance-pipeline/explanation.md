# Theory — Rendering strategy as an engineering contract

## Astro rendering and hydration
An Astro page can be prerendered even with a server adapter installed. The server output is ordinary HTML. A directly imported framework component may also render HTML during the build; client:visible controls when its browser runtime hydrates it. This is not lazy server rendering: the HTML and serialized props are present upfront. Use client:visible for enhancements below the fold, client:load for truly critical controls, and no hydration for purely static content.

## Public DTO
Content collections can contain fields that are irrelevant or private. Project the required fields into a compact data transfer object on the server. Validate and cap it before passing props. Astro must serialize props required for hydration; passing complete entries increases page bytes and exposes their contents. The full public inventory is available as HTML, not duplicated into chart data. Personal progress from Task 51 stays in its private route.

## Interaction and intrinsic-size transitions
Use native details/summary for disclosure semantics, no JavaScript height measurement. CSS interpolate-size can enable transitions between a definite length and intrinsic size. ::details-content exposes the expandable content box; discrete transition behavior lets content visibility remain suitable during closing. Because support varies, isolate the enhancement behind a feature query and reduced-motion check. Size animation may trigger layout; keep it limited to small, user-triggered regions. The comparison's bars are visual redundancy, not the only carrier of information.

## Measurement contract
A production build differs from the development server. On a clean browser context, inspect PerformanceResourceTiming for same-origin external JavaScript decodedBodySize. It is the decompressed body size, not network transfer, and does not count inline scripts (HTML budget covers those). Capture the initial checkpoint only after a bounded observation window, then scroll and wait for explicit hydrated state and a user interaction. A cold route fixture makes regressions reproducible, not representative of all users. Chromium's layout-shift entries can approximate a bounded pre-input shift sum; official CLS uses session windows, so this deliberately conservative sum is not a field CLS score.

## CI gates and trade-offs
Budget assertions and a controlled fixture prevent accidental eager loading or unusually large serialized props. Report units, thresholds, and observed values. A test failure should trigger investigation; thresholds only change with an explicit engineering decision. Hydration can still be expensive after scrolling, and users at a large viewport may see the island earlier. Measure interaction time and field Core Web Vitals in the real deployment as well.

## Interview questions and sample answers
1. **Why not client:only?** It omits server-rendered component output and requires JavaScript to render it. Here static HTML plus an SSR island yields usable content and a bounded enhancement.
2. **Is client:visible equivalent to code splitting?** It delays hydration and typically deferred module loading, but does not eliminate initial HTML/props or guarantee exact network timing. I measure actual production assets rather than assume behavior.
3. **How would you prove you avoided eager hydration?** Choose a deterministic below-fold fixture and cold browser, assert a hydration marker remains false during the observation window, then scroll and await it becoming true. Mutate the directive to client:load and ensure the test catches it.
4. **Why two JavaScript budgets?** Initial bytes protect the reading experience; total bytes bound the feature cost after activation. A very large deferred bundle can still cause jank.
5. **What does decodedBodySize not tell you?** Compression, cache reuse, execution cost, network latency, and third-party resources outside the same-origin measurement. Interpret it as a regression signal, not bandwidth or UX alone.
6. **When would you remove React?** If the interaction can be expressed as a small native form and a few DOM updates, a processed Astro script may deliver the same behavior with much less runtime. Keep the same accessibility and budget contract.

## References
- [Astro client directives](https://docs.astro.build/en/reference/directives-reference/#client-directives)
- [Astro React integration](https://docs.astro.build/en/guides/integrations-guide/react/)
- [CSS interpolate-size](https://developer.mozilla.org/en-US/docs/Web/CSS/interpolate-size)
- [PerformanceResourceTiming decodedBodySize](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/decodedBodySize)
- [Playwright web server](https://playwright.dev/docs/test-webserver)
