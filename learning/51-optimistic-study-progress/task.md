# Optimistic Study Progress & Conflict Resolution

## Scenario
A learner marks an exercise complete from a laptop and has the dashboard open in another tab. Slow responses and simultaneous changes must not silently overwrite newer progress. The public resource archive should remain prerendered.

## Requirements
- Add an on-demand /study-progress/ page and POST endpoint to the existing Astro app. Use an Astro session to associate requests with a server-generated anonymous learner ID. Do not accept an owner ID from the browser.
- Persist per-learner, per-track completion and a monotonically increasing revision in SQLite. An absent record behaves as incomplete at revision zero. Validate track IDs against a shared public catalog and validate submitted values.
- A write includes the desired boolean and the revision observed by the browser. Atomically update only if the stored revision matches. Return canonical state with HTTP 409 on a conflict; never silently retry with the newer revision.
- Use a real HTML form for every track. With JavaScript disabled, POST/redirect/GET still works, including conflict feedback. With JavaScript enabled, render the desired state immediately, disable duplicate submission while pending, and reconcile after the response. On an ambiguous network error restore the last confirmed UI, explicitly require a refresh before another write.
- Keep per-track messages accessible (status announced politely, button text describes the next action, visible keyboard focus). Use a CSS @starting-style entry transition for feedback, no script-driven animation, and reduce motion when requested.
- Mark personal pages and mutation responses private, no-store. Reject cross-origin and invalid submissions. Never cache progress in a public service worker or a shared CDN.
- Test the update primitive with a temporary database and run browser checks using two tabs in the same session, another browser context, JS disabled and simulated network failure.

## Acceptance criteria
- [ ] The first page visit establishes a session; refreshing preserves saved values.
- [ ] Two updates using revision 0 result in exactly one success and one conflict; the database has revision 1.
- [ ] A stale tab displays the returned canonical state, explains the conflict, and can make a deliberate new choice.
- [ ] A failed/ambiguous request cannot be mistaken for success; the old UI is clearly described as last confirmed, and refresh is available.
- [ ] Other sessions cannot view or modify these records through submitted form data.
- [ ] Invalid or foreign-origin requests do not write; successful no-JS form submission redirects with 303.
- [ ] At 320px and 200% zoom the forms remain usable; keyboard and reduced-motion output work. No framework hydration is added.
- [ ] Unit tests and Astro build pass. Record latency of at least 10 local mutation requests and report median/max (not a production SLA).

## Hints
1. What can happen between a SELECT and a subsequent unconditional UPDATE?
2. Which part of the request identifies the learner, and which fields are untrusted?
3. How could one POST endpoint support both native forms and enhanced forms?
4. Is a timeout evidence that the write did not happen?
5. Which visual states should be independent from a CSS transition?

## Stretch goals
- Add mutation idempotency keys with expiry and same-key/different-payload detection.
- Replace the single-host storage with a transactional managed database; test multiple workers.
- Add an authenticated account migration flow without merging anonymous records accidentally.
