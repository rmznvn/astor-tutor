# Task 34 — Custom Client Directive & Study Timer

## Scenario
Create an Astro integration with a custom hydration directive that starts a React study timer only when the browser is idle, with a bounded fallback.

## Requirements
Register client:study-idle; preserve existing integrations; render a timer with start/pause/reset, elapsed time based on a monotonic clock, and a CSS conic-gradient progress ring.

## Acceptance criteria
Server markup is visible before hydration; controls are disabled until hydrated; pause/resume preserves elapsed time; reset works; timer stops at 60 seconds; no per-second screen reader announcements.

Run npm run build and verify the feature in preview. Preserve existing routes and keyboard focus.

## Hints
A custom directive receives a load callback. Separate the elapsed time from the interval used to refresh the display.

## Stretch goals
Add a duration selector and test background-tab behavior.
