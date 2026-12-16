# Accessible Learning Dashboard

## Scenario
Students need a quick overview of their learning tracks, not another long list of articles. Add a dashboard to your existing knowledge hub at `/dashboard/`. Treat the completed-lesson IDs as a supplied progress snapshot; this exercise is about rendering and deriving a reliable view model, not implementing accounts.

## Requirements
- Define a typed curriculum with at least three tracks, stable unique lesson IDs, titles and lesson lists. Include one completed track, one partially completed track, and one with no lessons yet.
- Derive completed and total counts for every track from the lesson IDs and a completion snapshot. Ignore unknown IDs and duplicates in the snapshot; reject duplicate curriculum IDs and track IDs as authoring errors. Never divide by zero.
- Render a reusable Astro track component via typed props. Include an accessible progress element, text count and lesson completion list. Show a meaningful message for an empty track.
- Use Astro `class:list` for status styles. Use named CSS cascade layers for base, component and utility rules; keep styles scoped to the dashboard so earlier exercises stay intact.
- Add a native checkbox labeled “Hide completed tracks”. All tracks remain readable with JS disabled; reveal the filter only after JS initialization. Update a polite status with the visible count. Keep empty tracks visible.
- Keep a clear focus indicator, readable text in every state, and a one-column layout on narrow viewports. Completion must not rely on color alone.
- Reuse the current layout/navigation where available. Do not hydrate React for the entire dashboard.

## Acceptance criteria
- [ ] Three tracks render with correct counts for a 2/2, 1/3 and 0/0 fixture.
- [ ] The empty track has no invalid progress element or NaN percentage.
- [ ] Checkbox hides only the 2/2 track; unchecking restores it. A screen reader can identify progress and hear the visible count.
- [ ] Counts stay correct for duplicate/unknown completion IDs; duplicate curriculum IDs fail clearly during development/build.
- [ ] The complete dashboard works without JS and filter controls are not misleading.
- [ ] Keyboard works after navigation away/back (including ClientRouter if present); no duplicated listeners.
- [ ] No overflow at 320px and 200% zoom. CSS layers override in the intended order. Existing routes still work; build succeeds.

## Hints (in order)
1. What is the smallest source of truth needed to calculate completion? Should you store a percentage separately?
2. Which operation makes duplicate completion IDs harmless?
3. Compare the semantics of a native progress element, a meter, and a decorative div.
4. CSS cascade layer precedence is considered before selector specificity among normal author declarations. Check unlayered global rules too.
5. A filter is only an enhancement. Think about when to expose its control and how to manage event handlers when a page is removed.

## Stretch goals
- Add a “next unfinished lesson” link using the real resource routes from Task 02.
- Replace fixture progress with an authenticated server-side progress snapshot without moving all rendering into client JS.
- Add pure-function tests for counts, duplicate curriculum IDs, and empty tracks, plus a no-JS Playwright test.
