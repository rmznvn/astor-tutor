# Theory — Routing migrations, redirects and recovery

## HTTP response contracts
A redirect is a response with a 3xx code and a Location header. 301 denotes a permanent move; 302 is useful during temporary testing. 307/308 preserve the original request method and body; for legacy article navigation we explicitly restrict methods to GET/HEAD. A 404 communicates unknown content and should not be disguised as a successful home page. Browser and intermediary caching can persist permanent redirects, so verify before deploying.

## Astro routing
On-demand dynamic routes receive URL parameters at runtime, whereas static dynamic routes enumerate paths during build. Keep canonical articles prerendered. The legacy route is special because it needs genuine HTTP response codes and handles unknown aliases. Astro.redirect can return a redirect response from page frontmatter. Config-based redirects are also useful for a finite map; adapterless static output may instead emit a meta refresh, so test hosting behavior.

## Trust boundary
The route parameter is an alias lookup key, not a URL. Restrict syntax and validate the manifest against canonical collection IDs. Construct the target using a known internal route and encoded slug. Ignore query values; never read next or redirect from the URL. Validate all mappings before resolving one. Missing alias is a 404; a broken manifest is a server/configuration error.

## CSS grid-template-areas
Named areas describe layout without relying on absolute positioning. Keep heading, recovery action, and recommendations in logical DOM order. Use a one-column layout first, then adapt with a media query. Grid visual ordering does not change screen reader or keyboard order, so avoid an arrangement that conflicts with logical navigation.

## Interview questions
1. **Why 301 instead of rewriting?** “Visitors and search engines need the new URL to become canonical. An internal rewrite can show the new content at the old address and preserve duplicates.”
2. **What creates a redirect chain?** “A Location points at another redirect rather than the terminal resource. I validate target IDs and test the actual HTTP hop count.”
3. **How prevent an open redirect?** “Look up a fixed allowlisted destination and construct an internal path. Never accept a user-controlled destination or merely check that a string starts with a slash.”
4. **What's a soft 404?** “A response showing missing content while returning 200, or a misleading redirect. Return a real 404 and useful recovery links.”
5. **Why test curl without -L?** “It reveals the original status and Location; following redirects alone hides whether an intermediate 301, chain, or unexpected response occurred.”

## References
- [Astro routing](https://docs.astro.build/en/guides/routing/)
- [Astro redirect configuration](https://docs.astro.build/en/reference/configuration-reference/#redirects)
- [MDN redirections](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections)
