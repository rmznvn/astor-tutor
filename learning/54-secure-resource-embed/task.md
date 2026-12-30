# Secure Resource Embed & CSP Boundary

## Scenario
Publish a shareable, isolated resource card for partner websites without exposing private study state.

## Requirements
- Use the Task 52 public collection to create prerendered embed routes with getStaticPaths. Unknown IDs must return 404.
- Project only title and summary; omit sessions, full content and third-party scripts. Provide an accessible iframe title and a plain-link fallback in the host example.
- Enforce a route-specific HTTP CSP including frame-ancestors for one configured partner origin; ordinary pages must not inherit that permission. Explain why a meta tag cannot enforce frame-ancestors.
- Use CSS container query units and clamp() to adapt typography to the embed width. Keep the link visible at 240px and 200% zoom.
- Test production headers, unknown routes, escaped text, allowed and disallowed embedding. Measure HTML bytes and external JS requests; target under 8 KiB HTML and zero JS for a single card.
- Record architecture decisions, failure cases and actual measurements in your implementation PR.

## Acceptance criteria
Allowed partner can frame the card; other origins cannot. No session cookie or private fields in the card. Static link remains usable without JS. Header policy is verified on the actual deployment, not just dev.

## Hints
Where are headers applied to static files? Which CSP directives control who can frame a document versus what it can load? What happens when two policies apply?

## Stretch goals
Add a deployment smoke test for header drift and a partner-origin allowlist generated from validated configuration.
