# Typed SVG Icon System & Navigation

## Scenario
Your knowledge hub has grown to include a resource library, dashboard and localized guides. The interface now needs a small, consistent set of icons used by multiple components. Build an icon system instead of pasting SVG markup into every card and link.

## Requirements
- Use local SVGs imported as Astro components (Astro 5.7+). Author at least three simple icons with a consistent 24×24 viewBox and currentColor stroke.
- Create an explicit, typed registry and a reusable Icon.astro component. Accept a valid icon name and a small set of supported sizes. Reject unknown names at type checking.
- Support two semantic uses: decorative (hidden from assistive technology), and informative standalone (requires a meaningful text label). Do not use the filename as an accessible label.
- Add a reusable site navigation to your existing layout with links to the home, dashboard and resource library. Adapt targets if your earlier task routes differ. Derive the exact current page from Astro.url.pathname and use aria-current=page once. Handle optional trailing slash and the configured base path.
- Style active, hover and focus states with CSS color-mix(in oklab, ...), providing a plain color fallback first. Icons inherit the link color, and current page is identifiable without color alone.
- Keep visible link text at narrow widths, wrap when needed, and retain keyboard access without JavaScript. No icon fonts, CDN dependency, hydration or unnecessary requests.
- Use only trusted SVG files; no script, event handler, embedded external resource or raw user-supplied SVG.

## Acceptance criteria
- [ ] Three icon names and sizes are supported; an invalid name fails astro check.
- [ ] Decorative icons are silent to a screen reader; informative icons expose one useful accessible name.
- [ ] Home, resources and dashboard links navigate to the correct existing routes. Exact current page is announced and visually distinguished; a resource detail route does not incorrectly announce its parent as the current page.
- [ ] Hover and active text remain legible with color-mix disabled; focus remains obvious. Icons follow currentColor, including forced-colors mode.
- [ ] At 320px and 200% zoom links wrap without overflow or disappearing labels.
- [ ] Inspect generated HTML: selected SVGs are inline, no icon font or third-party requests; existing build stays valid.

## Hints
1. Compare importing one SVG as a URL and as a component. Which output can inherit the surrounding text color?
2. Which TypeScript operator turns object keys into a union?
3. A decorative graphic beside a link label should not announce the same information twice. What HTML/ARIA semantics already express it?
4. Is a route prefix match the same as the current page? Normalize first.
5. Declare an ordinary CSS color before an enhanced color expression.

## Stretch goals
- Add design-token documentation for stroke, size and spacing; create a tiny icon catalog with accessible names.
- Measure HTML growth if the same icon is repeated hundreds of times; compare local SVG symbols or external SVG images.
- Add automated navigation tests for trailing slashes, configured base path and forced-colors mode.
