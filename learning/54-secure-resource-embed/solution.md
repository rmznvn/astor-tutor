# Reference solution — Secure Resource Embed & CSP Boundary

Keep Task 52's snapshot and collection. For this reference use a static host supporting Netlify-style _headers; if using the Node adapter, configure the equivalent rules at its reverse proxy. Do not assume _headers is honored by Node. Use a dedicated static deployment for embeds if necessary.

src/pages/embed/[id].astro:
```astro
---
import { getCollection } from 'astro:content';
export const prerender = true;
export async function getStaticPaths() {
  return (await getCollection('cmsResources')).map(e => ({
    params: { id: e.id },
    props: { title: e.data.title, summary: e.data.summary }
  }));
}
const { title, summary } = Astro.props;
const base = import.meta.env.BASE_URL.replace(/\/$/, '');
---
<html lang="en"><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width"/><title>{title}</title></head>
<body><main><article><h1>{title}</h1><p>{summary}</p><a href={base + '/cms-resources/#cms-' + Astro.params.id} target="_blank" rel="noopener noreferrer">Read in the knowledge hub</a></article></main></body></html>
<style>
  body { margin: 0; font: 1rem/1.5 system-ui; }
  main { container-type: inline-size; padding: 1rem; }
  article { overflow-wrap: anywhere; }
  h1 { font-size: clamp(1.2rem, 5cqi, 2rem); }
  a:focus-visible { outline: 3px solid currentColor; outline-offset: 3px; }
</style>
```
For a root-mounted static host, merge public/_headers with existing rules (avoid overlapping frame-ancestors or X-Frame-Options rules; the strictest policy wins):
```text
/embed/*
  Content-Security-Policy: default-src 'none'; style-src 'self' 'unsafe-inline'; frame-ancestors https://partner.example; base-uri 'none'; form-action 'none'
  Referrer-Policy: no-referrer
  X-Content-Type-Options: nosniff
```
Replace partner.example with the actual controlled HTTPS origin. Inline styles are permitted only on this script-free route to accommodate Astro CSS output; use external CSS or hashes to tighten. Configure other HTML routes separately with frame-ancestors 'none'. Do not set a conflicting global X-Frame-Options header on embeds. Host example:
```html
<iframe src="https://hub.example/embed/routing/" title="Study routing resource" width="320" height="320" loading="lazy" sandbox="allow-popups allow-popups-to-escape-sandbox"></iframe>
<p><a href="https://hub.example/cms-resources/#cms-routing">Read the resource directly</a></p>
```
Use a responsive iframe width and enough height for zoom; the iframe may scroll. The sandbox intentionally does not allow scripts. Test with two controlled HTTPS host origins (or local origins explicitly configured in a test policy). In Playwright, check the frame's heading on the allowed host and absence on the denied host, check the console for CSP refusal, and inspect response headers with curl -I. Request a missing ID and assert 404. Use a fixture title containing angle brackets and confirm it is text, not markup. Assert no Set-Cookie on the static response and no script requests in a fresh browser context. Measure response body bytes, not compressed transfer. Run npm run build:cms before deployment. Alternative: use a signed, expiring server endpoint for genuinely private embeds; that requires authorization, private caching and a different threat model.

## Verification limits
Run the snippets in your pinned Astro environment and record real measurements. This is a documented reference, not a deployed implementation.
