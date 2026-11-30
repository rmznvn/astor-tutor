# Task 34 — Custom Client Directive & Study Timer

## Architecture
Create an Astro integration with a custom hydration directive that starts a React study timer only when the browser is idle, with a bounded fallback.
A custom directive receives a load callback. Separate the elapsed time from the interval used to refresh the display.

## Interview questions and sample answers
What does hydration do? It attaches client behavior to server-rendered markup. Why use a deadline? Idle callbacks may be delayed on busy pages. Why not increment a counter each tick? Timers drift when tabs are throttled; elapsed time should come from a clock.

## Alternative approach
Use built-in client:idle in production unless the custom directive has a distinct scheduling policy; this exercise teaches the integration API.

## Verification
Server markup is visible before hydration; controls are disabled until hydrated; pause/resume preserves elapsed time; reset works; timer stops at 60 seconds; no per-second screen reader announcements.
