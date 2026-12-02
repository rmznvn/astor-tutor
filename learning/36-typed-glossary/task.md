# Typed Glossary & Native Popovers

## Scenario
Add a glossary to the knowledge hub with static term pages and contextual definitions.

## Requirements
- Create a typed glossary collection with stable IDs and definitions.
- Generate term detail pages with getStaticPaths and render links from a glossary index.
- Add a reusable contextual definition popover with a normal link fallback.
- Use CSS text-wrap: balance and popover backdrop styling; avoid client hydration.

## Acceptance criteria
- [ ] Create a typed glossary collection with stable IDs and definitions.
- [ ] Generate term detail pages with getStaticPaths and render links from a glossary index.
- [ ] Add a reusable contextual definition popover with a normal link fallback.
- [ ] Use CSS text-wrap: balance and popover backdrop styling; avoid client hydration.
- [ ] Existing routes still work; build and preview succeed.
- [ ] Keyboard and 320px viewport tests pass; no unnecessary hydration.

## Hints
Think about which data is available at build time. Keep the definition and navigation usable independently of the overlay.

## Stretch goals
Add automated tests for edge cases and document the rendering boundary and measured client JS cost.
