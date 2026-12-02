# Astro Sessions & Study Preferences

## Scenario
Add server-persisted study preferences with a no-JavaScript POST/redirect/GET workflow.

## Requirements
- Configure an Astro session driver for local development and an on-demand page.
- Validate allowed study modes on the server and persist only the chosen mode in the session.
- Reject cross-origin POST requests and redirect after success.
- Use CSS :has() to highlight selected radio cards with a checked-state fallback.
- Keep personalized responses private and uncached.

## Acceptance criteria
- [ ] Configure an Astro session driver for local development and an on-demand page.
- [ ] Validate allowed study modes on the server and persist only the chosen mode in the session.
- [ ] Reject cross-origin POST requests and redirect after success.
- [ ] Use CSS :has() to highlight selected radio cards with a checked-state fallback.
- [ ] Keep personalized responses private and uncached.
- [ ] Existing routes still work; build and preview succeed.
- [ ] Keyboard and 320px viewport tests pass; no unnecessary hydration.

## Hints
Distinguish a session identifier from the stored data. Consider what happens when the user refreshes after a POST.

## Stretch goals
Add automated tests for edge cases and document the rendering boundary and measured client JS cost.
