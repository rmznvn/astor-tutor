# Secure Content Preview Workflow

## Scenario
An editor wants to review an unpublished guide using the site's styling before publishing it. The draft must not appear in generated HTML, the public content collection, search, JSON/RSS/sitemap, or offline caches. Extend the existing Astro site with a private /editor-preview/ route.

## Requirements
- Preserve the existing static public pages. Use the existing Node adapter/session setup from Tasks 37–38; make only the preview route on-demand. Do not copy drafts into public/ or the public content store.
- Read a small JSON draft fixture from a server-only path supplied through a runtime environment variable. Keep the fixture outside the repository and dist. Validate title, key and paragraphs; render plain text, not untrusted HTML.
- Require an unguessable preview key supplied via server-only runtime configuration. Authenticate with POST (not a query token); fail closed if configuration is missing. Compare keys safely and never send the key to the browser in markup or log it.
- Reuse the server session: regenerate its identifier on successful login, set a 15-minute authorization expiry, check that authorization before loading draft data on every request, and let the editor exit preview through POST. Preserve unrelated study preferences.
- Require same-origin POSTs, reject invalid inputs/forms, use explicit no-store and noindex headers for every preview response (including errors and redirects), and use a fixed safe redirect destination. Never include a preview URL in a public sitemap or offline cache.
- Provide accessible login, error, draft selection and exit states. Use meaningful status/banner text and CSS @starting-style for a subtle entry transition, with a working no-animation fallback and reduced-motion handling.
- Implement without a React island. Keep production authentication, rate limiting, TLS, trusted proxy configuration, and shared session storage outside this local exercise's scope; document these limitations.

## Acceptance criteria
- [ ] Public guides, search/export routes and the offline pack still work, and contain no draft fixture text.
- [ ] With configuration missing, the preview returns a generic unavailable response. With configuration set, an unauthenticated GET displays the login form without draft content; direct links cannot bypass it.
- [ ] Invalid credentials or foreign-origin POST do not grant access. Credentials do not appear in the URL or page source.
- [ ] Valid credentials enable request-time preview; changing the external JSON and refreshing updates the preview without rebuilding.
- [ ] Test two isolated browser profiles, expiry, logout, and attempts to open a draft by its key before authentication; no cross-user access.
- [ ] Every preview response is private/no-store and noindex; no route is prerendered or linked in sitemap. Check DevTools Cache Storage and generated client/public files for draft leakage.
- [ ] Error states do not expose filesystem paths, secrets or raw exception messages; unsupported/malformed draft data yields a generic error.
- [ ] With JS disabled, login, draft selection and exit work. Keyboard, visible focus, contrast and 320px layout pass; reduced motion disables animation.
- [ ] npm run build and runtime smoke tests pass. Document local-only security limitations.

## Hints
1. At build time, what content is placed into the collection store or static artifacts? Choose a separate source for nonpublic data.
2. Which parts need to remain secret? Is robots metadata an authorization mechanism?
3. Identify the point where a user's privilege changes. Consider session fixation, a server-enforced expiration and the difference between clearing one authorization flag and destroying all preferences.
4. Think about POST request origins, redirect status codes and the difference between browser caching and a service worker cache.
5. The preview notice must remain visible when animations or scripts are unavailable. Which new CSS at-rule defines a starting style for newly rendered elements?

## Stretch goals
- Replace the shared preview key with an identity provider and per-editor authorization on a private staging deployment.
- Add an automated test proving draft text never appears in dist/client, public endpoint responses, or offline caches.
- Add bounded draft content loading from a real CMS with a server-only credential and an accessible revision comparison. Keep authorization checks and cache restrictions intact.
