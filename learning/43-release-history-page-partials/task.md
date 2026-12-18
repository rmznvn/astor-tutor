# Release History with Page Partials

## Scenario
Your release notes page becomes long as product updates accumulate. Readers should initially see a small chronological batch and load older updates without navigating away. Use server-rendered HTML fragments instead of downloading an entire JSON collection or hydrating a large list.

## Requirements
- Reuse the releases collection from Task 30. Order entries newest first with a stable tie-breaker; implement a small, bounded page size (2 for the exercise). Add enough fixtures to test at least three pages.
- Make the release archive on-demand (Node adapter from Task 37). Use one pure pagination helper for the full page and a dedicated /partials/releases/ route exporting partial=true and prerender=false.
- Query parameter page must be a positive bounded integer; invalid input returns 400, an out-of-range page 404. Treat an empty collection as a valid empty first page.
- Render identical semantic release items in both responses with a shared markup-only Astro component. Do not rely on styles/scripts being emitted by a partial. Exclude fragment URLs from the sitemap and mark them noindex.
- Full-page links support next/previous navigation with JS disabled; enhance the next link to append a fragment on a normal click. Do not hijack modified clicks. Only one request in flight; prevent duplicate insertion. Handle timeout, network or malformed response without destroying existing rows.
- Announce loaded counts and errors in a polite status; expose busy state on the results and restore focus sensibly. Keep a working full-page fallback link after failure. Abort pending requests when the enhanced component disconnects (including ClientRouter navigation).
- Use global CSS scoped to the archive, with modern CSS @scope for additional timeline decoration and a baseline fallback. Maintain visible focus, no layout overflow and readable native disclosure.
- Preserve the original URL on append (document this choice); full-page navigation uses the page parameter. No React island or third-party request.

## Acceptance criteria
- [ ] At least five fixture entries produce three predictable pages; same date ordering is deterministic.
- [ ] Partial response has HTML markup without a document shell. It renders only requested items and a next-page indicator.
- [ ] First view shows 2 entries; subsequent clicks append 2 then 1; the final next link disappears. No duplicate entries on rapid clicks.
- [ ] With JS disabled, next and previous links navigate to complete pages. Modifier-click can open next page in a new tab.
- [ ] Slow/broken responses leave existing rows intact, announce failure and provide a working full-page link; retry succeeds after recovery.
- [ ] Invalid page=0, decimal, negative, garbage or excessive values return 400; valid but out-of-range page returns 404.
- [ ] Keyboard and screen reader can operate the next link and native disclosure; focus reaches new content without being stolen after navigating elsewhere.
- [ ] Styles remain correct for appended items, at 320px and 200% zoom. Build and runtime smoke test pass.

## Hints
1. Keep paging decisions independent from rendering. What does the helper need to return besides rows?
2. A fragment URL is not the same as a normal HTML document; compare its emitted head, styles and scripts.
3. How do you enhance a genuine link while preserving no-JS and modified-click navigation?
4. Before touching the live DOM, validate the response status and expected wrapper. What if the server responds with a complete error document?
5. A busy flag handles rapid repeated clicks; an AbortController handles lifecycle cancellation. Which element should announce the result?
6. Decide what happens to focus when the final next link is removed.

## Stretch goals
- Add Vitest cases for deterministic pagination, empty data and invalid inputs; Playwright tests for double clicks and network recovery.
- Replace append with URL-aware history and implement back/forward restoration safely.
- For a much larger feed, use stable cursor pagination and measure transfer compared with a JSON client-rendered list.
