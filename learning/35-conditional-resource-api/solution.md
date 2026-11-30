# Task 35 — Conditional HTTP Resource API

## Reference implementation
Install an adapter if needed: npx astro add node. Keep existing static routes prerendered and use the adapter's standalone mode for local preview. Create src/pages/api/tools.json.ts:
```ts
import type { APIRoute } from 'astro';
import { getCollection } from 'astro:content';
import { createHash } from 'node:crypto';
export const prerender = false;
export const GET: APIRoute = async ({ request }) => {
  const rows = (await getCollection('tools')).map(({data}) => ({id:data.id,title:data.title,url:data.url}))
    .sort((a,b) => a.id.localeCompare(b.id));
  const body = JSON.stringify(rows);
  const tag = 'W/"' + createHash('sha256').update(body).digest('hex') + '"';
  const headers = { ETag: tag, 'Cache-Control': 'public, no-cache' };
  const supplied = request.headers.get('if-none-match') ?? '';
  // Our generated opaque tags contain no commas; parse quoted tags, including other clients' tags.
  const tags = supplied.match(/(?:W\/)?"[^"]*"/g) ?? [];
  if (supplied.trim() === '*' || tags.some(t => t.replace(/^W\//,'') === tag.slice(2))) {
    return new Response(null, { status: 304, headers });
  }
  return new Response(body, { headers: { ...headers, 'Content-Type':'application/json; charset=utf-8' } });
};
```
Create src/pages/tool-status.astro:
```astro
<main class="dashboard"><h1>Tool feed status</h1>
<tool-status><button type="button">Refresh</button><p role="status">Ready</p><ul></ul></tool-status>
<noscript><a href="/api/tools.json">Open JSON feed</a></noscript></main>
<script>
class ToolStatus extends HTMLElement {
  connectedCallback() {
    const button = this.querySelector('button')!;
    const status = this.querySelector('[role=status]')!;
    const list = this.querySelector('ul')!;
    button.onclick = async () => {
      button.disabled = true;
      status.textContent = 'Loading…';
      try {
        const response = await fetch('/api/tools.json', { cache: 'no-cache' });
        if (!response.ok) throw new Error('Request failed');
        const rows = await response.json() as {title:string}[];
        const items = rows.map(row => {
          const li = document.createElement('li'); li.textContent = row.title; return li;
        });
        list.replaceChildren(...items);
        status.textContent = rows.length + ' tools loaded';
      } catch { status.textContent = 'Refresh failed. Try again.'; }
      finally { button.disabled = false; }
    };
  }
}
if (!customElements.get('tool-status')) customElements.define('tool-status', ToolStatus);
</script>
<style>
.dashboard { color-scheme: light dark; background: #eee; background: light-dark(#eee,#222); color: light-dark(#222,#eee); padding: 1rem; }
button:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
</style>
```
Browser HTTP caching normally combines a 304 with its cached body, so fetch receives a usable 200 response. Verify raw status with curl -i and then curl -i -H 'If-None-Match: W/"actual-hash"' against the endpoint. The local collection updates on rebuild, not on every request.

## Verification
First GET returns 200 and ETag; matching tag or wildcard returns 304; changed data changes tag; dashboard preserves previous results on network failure; no private data is exposed.
Run npm run build and npm run preview. These examples have not been locally build-tested.

## Alternative
Delegate conditional requests to a CDN for immutable static JSON when deployment supports it; application logic is useful when the representation is generated on demand.
