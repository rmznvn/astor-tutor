# Theory — Request-time preview and trust boundaries

## 1. Static vs on-demand routes
A prerendered route is materialized during build and may be served without running application code. A private page must check access per request, so configure an adapter and opt the preview route out of prerendering. Keep the public pages static for performance. A flag that merely hides a draft in the UI is insufficient if the draft shipped in generated HTML or a public API.

## 2. Data isolation
Separate drafts from the public content loader. This exercise reads a small JSON file outside the repository, public assets and build output, after the authorization check, using a fixed server-configured path. No URL parameter is treated as a path. Validate data before rendering; normal Astro text interpolation escapes HTML. Do not render arbitrary draft HTML from an untrusted source. Production CMS previews need authenticated server-side retrieval and appropriate sanitized/controlled rendering.

## 3. Authentication vs authorization
A credential establishes access; the subsequent requests must still check a scoped authorization grant. Astro sessions store state on the server and use a cookie for the session identifier. Renew that identifier at authentication, use a short server-enforced timestamp, and remove preview access on exit. A high-entropy shared key is a teaching stand-in rather than a real account system. A fixed-length digest comparison avoids early-exit comparisons, but is not a substitute for rate limits, HTTPS, account-level authorization, secure session storage or credential rotation. Never put credentials into a GET query or a PUBLIC_ environment variable.

## 4. Request integrity and caching
Same-origin POST checks and Astro's origin protection limit cross-origin form submissions; keep framework protection enabled. A 303 after successful POST directs the browser to GET the same safe route and avoids reposting on reload. Cache-Control: private, no-store instructs compliant HTTP caches not to store the response. A service worker's own Cache API logic must separately exclude private data. X-Robots-Tag: noindex and a robots meta tag are only indexing hints, never authorization. Previously viewed content can still exist in screenshots, browser history or memory; logout is not remote erasure.

## 5. CSS entry transitions
Normally an element newly inserted into the render tree has no earlier computed style from which a transition can begin. @starting-style can provide that initial state. The ordinary rule must describe the fully visible final state so older browsers work. Prefer opacity/transform instead of layout-changing transitions; remove the transition for users preferring reduced motion. The notice's meaning is in its text, not its animation or color.

## Interview questions and strong sample answers
1. **Why can't drafts be part of a static collection with a hidden button?** “Static output and serialized client data can be downloaded directly. I separate public and private data sources and perform authorization on a server-rendered route before accessing drafts.”
2. **How do authentication and authorization differ?** “Authentication establishes who or what is allowed to enter. Authorization decides whether the requester may read the resource right now. I check the grant and expiry every request, not just at login.”
3. **Why regenerate a session ID?** “To protect against session fixation when privileges change. I use the framework's session renewal API, preserve only intended state and enforce expiration server-side.”
4. **Do noindex or no-store secure a page?** “No. Noindex requests exclusion from search, and no-store concerns cache retention. A server-side authorization check prevents unauthorized access. The service worker must also explicitly avoid private pages.”
5. **How do you prevent a preview key from leaking?** “Use a server-only runtime secret, send credentials only via HTTPS POST, avoid echoing or logging them, and protect the session cookie. No client bundle or URL contains the credential. Production also needs per-user auth and rate limiting.”
6. **Why use @starting-style here?** “It defines the starting visual state for an entry transition without delaying access. The final state is readable even without support, and reduced-motion users get no animation.”

## Further reading
- [Astro on-demand rendering](https://docs.astro.build/en/guides/on-demand-rendering/)
- [Astro sessions](https://docs.astro.build/en/guides/sessions/)
- [Astro environment variables](https://docs.astro.build/en/guides/environment-variables/)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [CSS @starting-style](https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style)
