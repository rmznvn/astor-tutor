# Reference solution — Versioned Search Index & Race-safe Retrieval

Use the existing collection and Node adapter, keeping these routes prerendered. The index is intentionally capped at 500 entries; fail the build rather than silently omit records.

src/pages/search-index.json.ts:
```ts
import type { APIRoute } from 'astro';
import { getCollection } from 'astro:content';
export const prerender = true;
export const GET: APIRoute = async () => {
  const entries = await getCollection('cmsResources');
  if (entries.length > 500) throw Error('Search index capacity exceeded');
  const rows = entries.map(e => ({ id: e.id, title: e.data.title, text: e.data.summary.slice(0, 180) }))
    .sort((a,b) => a.id < b.id ? -1 : a.id > b.id ? 1 : 0);
  const body = JSON.stringify({ version: 1, rows });
  if (new TextEncoder().encode(body).length > 256 * 1024) throw Error('Index byte budget exceeded');
  return new Response(body, { headers: { 'Content-Type': 'application/json' } });
};
```
src/lib/search.worker.ts:
```ts
type Row = { id: string; title: string; text: string };
let rows: Row[] = [];
self.onmessage = (event: MessageEvent) => {
  const m = event.data;
  if (m.version !== 1) return;
  if (m.type === 'init') { rows = m.rows; return; }
  if (m.type !== 'query') return;
  const terms = String(m.query).normalize('NFKC').toLowerCase().trim().split(/\s+/).filter(Boolean);
  const start = performance.now();
  const matches = terms.length ? rows.filter(r => {
    const hay = (r.title + ' ' + r.text).normalize('NFKC').toLowerCase();
    return terms.every(t => hay.includes(t));
  }) : [];
  self.postMessage({ version: 1, seq: m.seq, count: matches.length,
    rows: matches.slice(0,50), ms: performance.now() - start });
};
```
src/pages/resource-search.astro:
```astro
---
export const prerender = true;
const base = import.meta.env.BASE_URL.replace(/\/$/, '');
---
<html lang="en"><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width"/><title>Resource search</title></head><body>
<main data-search data-base={base}>
<h1>Resource search</h1><p><a href={base + '/cms-resources/'}>Browse all resources</a></p>
<button data-start hidden>Enable search / retry</button>
<label for="query">Search resources</label><input id="query" type="search" maxlength="100" disabled/>
<p role="status" data-status>Search requires JavaScript. Browse the archive instead.</p><ul data-results></ul>
</main></body></html>
<style>
li { content-visibility: auto; contain-intrinsic-size: auto 3rem; padding: .5rem; overflow-wrap: anywhere; }
a:focus-visible, button:focus-visible, input:focus-visible { outline: 3px solid currentColor; }
</style>
<script>
  const root = document.querySelector<HTMLElement>('[data-search]')!;
  const base = root.dataset.base!;
  const start = root.querySelector<HTMLButtonElement>('[data-start]')!;
  const input = root.querySelector<HTMLInputElement>('input')!;
  const status = root.querySelector<HTMLElement>('[data-status]')!;
  const list = root.querySelector<HTMLUListElement>('ul')!;
  let worker: Worker | undefined;
  let seq = 0;
  let timer: number | undefined;
  function fail() {
    worker?.terminate(); worker = undefined; ++seq;
    clearTimeout(timer); input.disabled = true; start.disabled = false;
    list.replaceChildren(); status.textContent = 'Search unavailable. Retry or browse all resources.';
  }
  start.hidden = false;
  status.textContent = 'Enable search to download the index.';
  start.addEventListener('click', async () => {
    start.disabled = true; status.textContent = 'Loading search…';
    try {
      const response = await fetch(base + '/search-index.json', { signal: AbortSignal.timeout(5000) });
      if (!response.ok) throw Error('Index unavailable');
      const data = await response.json();
      if (data.version !== 1 || !Array.isArray(data.rows) || data.rows.length > 500 ||
          !data.rows.every((r: any) => typeof r.id === 'string' && /^[a-z0-9-]+$/.test(r.id) &&
            typeof r.title === 'string' && r.title.length <= 180 && typeof r.text === 'string' && r.text.length <= 180))
        throw Error('Incompatible index');
      worker = new Worker(new URL('../lib/search.worker.ts', import.meta.url), { type: 'module' });
      worker.onerror = fail;
      worker.onmessage = ({ data: m }) => {
        if (m.version !== 1 || m.seq !== seq) return;
        clearTimeout(timer);
        list.replaceChildren(...m.rows.map((r: {id:string;title:string}) => {
          const li = document.createElement('li'), a = document.createElement('a');
          a.href = base + '/cms-resources/#cms-' + r.id;
          a.textContent = r.title; li.append(a); return li;
        }));
        status.textContent = m.count ? 'Showing ' + m.rows.length + ' of ' + m.count + ' matches' : 'No matches';
        console.debug('Worker query ms', m.ms);
      };
      worker.postMessage({ version: 1, type: 'init', rows: data.rows });
      input.disabled = false; status.textContent = 'Enter a search term.';
      input.focus(); query();
    } catch { fail(); }
  });
  function query() {
    if (!worker) return;
    clearTimeout(timer);
    list.replaceChildren();
    status.textContent = 'Searching…';
    worker.postMessage({ version: 1, type: 'query', seq: ++seq, query: input.value });
    timer = window.setTimeout(fail, 3000);
  }
  input.addEventListener('input', query);
  window.addEventListener('pagehide', e => { if (!e.persisted) worker?.terminate(); });
</script>
```
Use a full document navigation for this isolated page; if integrating ClientRouter, move lifecycle into a custom element with disconnectedCallback and abort pending fetches. The index is same-origin and trusted build output; for an untrusted source enforce a streaming byte cap before parsing. Verify with Playwright: intercept index request, assert none before click, return 503 then retry with fixture, type two queries rapidly and assert final results only, test version 2 failure, no-JS archive link, Tab through results at 320px. For a deterministic stale-message test use a mock Worker delivering seq 2 before seq 1. Measure 20 queries on a 500-row fixture, record median and max from worker messages and actual resource bytes from production network entries. Alternative: use Pagefind for larger static sites with chunked indexes and ranking.

## Verification limits
Run the snippets in your pinned Astro environment and record real measurements. This is a documented reference, not a deployed implementation.
