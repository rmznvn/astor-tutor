# Reference solution — Privacy-aware Performance Monitoring

Use the existing Node standalone adapter from Task 51 and Node 24 with node:sqlite. Keep Task 53's performance suite. Install `npm install web-vitals`. This is a small educational pipeline for a single host, not a production analytics service or a claim of legal compliance.

## 1. Public contract — src/lib/vitals-contract.ts

```ts
export const routes = ['home','resources','other'] as const;
export const metrics = ['LCP','INP','CLS'] as const;
export const buckets = ['good','needs-improvement','poor'] as const;
export type Route = typeof routes[number];
export type Metric = typeof metrics[number];
export type Bucket = typeof buckets[number];
export type Event = { id: string; route: Route; metric: Metric; bucket: Bucket };

export function classify(path: string, base = '/') : Route {
  const prefix = base.replace(/\/+$/, '');
  const local = prefix && (path === prefix || path.startsWith(prefix + '/')) ? path.slice(prefix.length) : path;
  return local === '/' || local === '' ? 'home' :
    local === '/resources' || local.startsWith('/resources/') ? 'resources' : 'other';
}
export function bucket(metric: Metric, value: number): Bucket {
  const [good, poor] = metric === 'LCP' ? [2500,4000] : metric === 'INP' ? [200,500] : [.1,.25];
  return value <= good ? 'good' : value <= poor ? 'needs-improvement' : 'poor';
}
export function parseBatch(input: unknown): Event[] {
  if (!Array.isArray(input) || input.length < 1 || input.length > 3) throw Error('Invalid batch size');
  return input.map(item => {
    if (!item || typeof item !== 'object' || Object.keys(item).sort().join(',') !== 'bucket,id,metric,route' ||
        typeof item.id !== 'string' ||
        !/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i.test(item.id) ||
        !routes.includes(item.route) || !metrics.includes(item.metric) || !buckets.includes(item.bucket))
      throw Error('Invalid telemetry event');
    return { id: item.id.toLowerCase(), route: item.route, metric: item.metric, bucket: item.bucket };
  });
}
```

Values use milliseconds for LCP/INP, unitless CLS. The SDK reports its document metrics; the client only sends buckets. The endpoint never accepts exact metric values.

## 2. Integration and bootstrap

integrations/vitals.mjs:

```js
export default function vitalsIntegration() {
  return {
    name: 'local-opt-in-vitals',
    hooks: {
      'astro:config:setup': ({ injectScript }) => {
        injectScript('page', "import '/src/lib/vitals-bootstrap.ts';");
      },
    },
  };
}
```

Add vitalsIntegration() to the existing integrations array in astro.config.mjs, retaining Node adapter, React and other integrations. The absolute Vite import refers to the project root, not a public URL.

src/lib/vitals-bootstrap.ts:

```ts
const key = 'vitals-consent';
function allowed() {
  try {
    const nav = navigator as Navigator & { globalPrivacyControl?: boolean };
    return nav.globalPrivacyControl !== true && navigator.doNotTrack !== '1' &&
      sessionStorage.getItem(key) === 'yes';
  } catch { return false; }
}
function syncControls() {
  for (const button of document.querySelectorAll<HTMLButtonElement>('[data-vitals-opt]')) {
    button.textContent = allowed() ? 'Stop performance monitoring' : 'Enable performance monitoring';
    button.hidden = false;
  }
}
document.addEventListener('click', event => {
  const target = event.target;
  if (!(target instanceof Element) || !target.closest('[data-vitals-opt]')) return;
  const button = target.closest<HTMLButtonElement>('[data-vitals-opt]')!;
  const nav = navigator as Navigator & { globalPrivacyControl?: boolean };
  if (nav.globalPrivacyControl || navigator.doNotTrack === '1') {
    button.textContent = 'Monitoring disabled by browser privacy preference'; return;
  }
  try {
    sessionStorage.setItem(key, allowed() ? 'no' : 'yes');
    location.reload(); // opt-in applies only after a fresh document load
  } catch { button.textContent = 'Monitoring unavailable in this browser'; }
});
syncControls();
document.addEventListener('astro:page-load', syncControls);
if (allowed()) void import('./vitals-client').then(module => module.start(allowed)).catch(() => {});
```

Place a hidden-until-ready button in your existing layout/footer (or the home page if no layout):
```astro
<p>Optional performance monitoring sends a page category and metric bucket, not your URL or identity. Revoking stops future submissions.</p>
<button type="button" data-vitals-opt hidden>Enable performance monitoring</button>
<noscript>Performance monitoring is off.</noscript>
```

## 3. Measurement — src/lib/vitals-client.ts

```ts
import { onCLS, onINP, onLCP } from 'web-vitals';
import { bucket, classify, type Event, type Metric } from './vitals-contract';

let started = false;
export function start(allowed: () => boolean) {
  if (started || !allowed() || !('PerformanceObserver' in window) ||
      typeof crypto.randomUUID !== 'function') return;
  started = true;
  const base = import.meta.env.BASE_URL;
  const route = classify(location.pathname, base);
  const endpoint = base.replace(/\/+$/, '') + '/api/vitals';
  let active = true, timer = 0, sent = 0;
  const queue: Event[] = [];
  const reported = new Set<Metric>();
  // No soft-navigation attribution. Stop on a ClientRouter swap.
  document.addEventListener('astro:before-swap', () => {
    active = false; queue.length = 0; clearTimeout(timer);
  }, { once: true });
  const permitted = () => active && allowed();
  const deliver = async (events: Event[], retry = true) => {
    if (!permitted()) return;
    try {
      const response = await fetch(endpoint, {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(events), keepalive: true,
        credentials: 'omit', referrerPolicy: 'no-referrer',
      });
      if (!response.ok && response.status >= 500) throw Error('Temporary failure');
    } catch {
      if (retry && permitted() && document.visibilityState === 'visible')
        setTimeout(() => { if (permitted()) void deliver(events, false); }, 500);
    }
  };
  const flush = () => {
    clearTimeout(timer);
    const events = queue.splice(0, 3);
    if (events.length && permitted()) void deliver(events);
  };
  const record = ({ name, value }: { name: Metric; value: number }) => {
    if (!permitted() || !Number.isFinite(value) || value < 0 ||
        reported.has(name) || sent >= 3) return;
    reported.add(name); sent++;
    queue.push({ id: crypto.randomUUID(), route, metric: name, bucket: bucket(name, value) });
    if (document.visibilityState === 'hidden' || queue.length >= 3) flush();
    else { clearTimeout(timer); timer = window.setTimeout(flush, 250); }
  };
  // Default callbacks are non-continuous. Keep at most one observation per
  // metric per document (including bfcache restorations) for this exercise.
  onLCP(record); onINP(record); onCLS(record);
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'hidden') flush();
  });
}
```

The one-observation limit is an explicit bounded sampling rule, not a full lifecycle analytics SDK. An early reported value may differ from the final value after a bfcache restore; do not present this as a complete field dataset. No persistent retry queue, no user identifiers and no external requests. The module may already have been imported before opt-out, but consent is checked before all submissions. No guarantee about in-flight delivery after revocation.

## 4. Storage — src/lib/vitals-store.ts

```ts
import { DatabaseSync } from 'node:sqlite';
import type { Event } from './vitals-contract';
export function openVitals(path: string) {
  const db = new DatabaseSync(path);
  db.exec(`
    PRAGMA busy_timeout=3000;
    PRAGMA journal_mode=WAL;
    CREATE TABLE IF NOT EXISTS seen (id TEXT PRIMARY KEY, expires INTEGER NOT NULL);
    CREATE INDEX IF NOT EXISTS seen_expiry ON seen(expires);
    CREATE TABLE IF NOT EXISTS totals (
      day TEXT, route TEXT, metric TEXT, bucket TEXT, count INTEGER NOT NULL,
      PRIMARY KEY(day,route,metric,bucket)
    );
  `);
  const prune = db.prepare('DELETE FROM seen WHERE expires <= ?');
  const pruneTotals = db.prepare('DELETE FROM totals WHERE day < ?');
  const seen = db.prepare('INSERT OR IGNORE INTO seen(id,expires) VALUES(?,?)');
  const increment = db.prepare(`
    INSERT INTO totals(day,route,metric,bucket,count) VALUES(?,?,?,?,1)
    ON CONFLICT(day,route,metric,bucket) DO UPDATE SET count=count+1
  `);
  const day = (now: number) => new Date(now).toISOString().slice(0,10);
  function ingest(events: Event[], now = Date.now()) {
    const date = day(now);
    db.exec('BEGIN IMMEDIATE');
    try {
      prune.run(now);
      pruneTotals.run(day(now - 30 * 86400000));
      for (const event of events) {
        if (Number(seen.run(event.id, now+86400000).changes) === 1)
          increment.run(date,event.route,event.metric,event.bucket);
      }
      db.exec('COMMIT');
    } catch (error) { db.exec('ROLLBACK'); throw error; }
  }
  function report(now = Date.now()) {
    // Only yesterday; avoids publishing a changing partial-day total.
    const date = day(now - 86400000);
    const rows = db.prepare('SELECT route,metric,bucket,count FROM totals WHERE day=? ORDER BY route,metric,bucket').all(date);
    const groups = new Map<string,{route:string;metric:string;good:number;needs:number;poor:number}>();
    for (const row of rows) {
      const route = String(row.route), metric = String(row.metric), key = route + ':' + metric;
      const group = groups.get(key) ?? { route,metric,good:0,needs:0,poor:0 };
      if (row.bucket === 'good') group.good = Number(row.count);
      if (row.bucket === 'needs-improvement') group.needs = Number(row.count);
      if (row.bucket === 'poor') group.poor = Number(row.count);
      groups.set(key,group);
    }
    return { date, groups: [...groups.values()].filter(g => {
      const counts = [g.good,g.needs,g.poor];
      return counts.reduce((a,b)=>a+b,0) >= 20 && counts.every(n => n === 0 || n >= 5);
    }) };
  }
  return { ingest, report, close: () => db.close() };
}
```

src/lib/vitals.server.ts:
```ts
import { mkdirSync } from 'node:fs';
import { resolve } from 'node:path';
import { openVitals } from './vitals-store';
let store: ReturnType<typeof openVitals> | undefined;
export function vitalsStore() {
  if (!store) {
    const dir = resolve(process.env.VITALS_DATA_DIR || '.data');
    mkdirSync(dir,{recursive:true});
    store = openVitals(resolve(dir,'vitals.sqlite'));
  }
  return store;
}
```

Ignore .data/ in Git; keep it out of public/. The cleanup is lazy on ingest; schedule a database maintenance job to enforce retention even without traffic. SQLite deletes are not secure physical erasure of WAL/backups. Events after the 24h dedupe window can count again; the client's retry window is only 500ms. Rate limiting is mandatory before internet deployment, not implemented by this single-host demo.

## 5. Endpoint — src/pages/api/vitals.ts

```ts
import type { APIRoute } from 'astro';
import { parseBatch } from '../../lib/vitals-contract';
import { vitalsStore } from '../../lib/vitals.server';
export const prerender = false;
const reply = (status: number) => new Response(null, { status, headers: { 'Cache-Control': 'private, no-store' } });
const MAX = 4096;
async function readBounded(request: Request) {
  const reader = request.body?.getReader();
  if (!reader) throw Error('No body');
  const chunks: Uint8Array[] = []; let size = 0;
  try {
    for (;;) {
      const { done,value } = await reader.read();
      if (done) break;
      size += value.byteLength;
      if (size > MAX) throw new RangeError('Payload too large');
      chunks.push(value);
    }
    const joined = new Uint8Array(size); let offset = 0;
    for (const chunk of chunks) { joined.set(chunk,offset); offset += chunk.byteLength; }
    return JSON.parse(new TextDecoder('utf-8',{fatal:true}).decode(joined));
  } finally { await reader.cancel().catch(()=>{}); reader.releaseLock(); }
}
export const POST: APIRoute = async ({ request,url }) => {
  if (request.headers.get('origin') !== url.origin) return reply(403);
  if (request.headers.get('content-type')?.split(';')[0].trim().toLowerCase() !== 'application/json') return reply(415);
  if (Number(request.headers.get('content-length') || 0) > MAX) return reply(413);
  let events;
  try { events = parseBatch(await readBounded(request)); }
  catch (error) { return reply(error instanceof RangeError ? 413 : 400); }
  try { vitalsStore().ingest(events); }
  catch { return reply(503); }
  return reply(204);
};
```

Preserve the public origin in the reverse proxy. Also enforce request size/time limits and rate limits at the infrastructure boundary; an attacker can forge Origin and metric values outside the browser. Do not log request payloads or use raw IP logs for this feature. Review actual platform logging independently. Never send an authentication cookie with the telemetry request.

## 6. Aggregate view — src/pages/performance-observations.astro

```astro
---
import { vitalsStore } from '../lib/vitals.server';
export const prerender = false;
Astro.response.headers.set('Cache-Control','private, no-store');
const { date,groups } = vitalsStore().report();
---
<html lang="en"><head><meta charset="utf-8" /><meta name="viewport" content="width=device-width" /><title>Performance observations</title></head>
<body><main><h1>Performance observations</h1>
<p>Opt-in reports received on {date} UTC. Small groups are suppressed. Counts are observations, not unique visitors.</p>
{groups.length === 0 && <p>No publishable groups for this day.</p>}
{groups.map(group => {
  const total = group.good + group.needs + group.poor;
  return <section>
    <h2>{group.route} · {group.metric}</h2>
    <ul>{[
      { label:'Good',count:group.good,tone:'good' },
      { label:'Needs improvement',count:group.needs,tone:'needs' },
      { label:'Poor',count:group.poor,tone:'poor' },
    ].map(row => <li class={row.tone}>
      <p>{row.label}: {row.count} of {total}</p>
      <div class="track" aria-hidden="true"><span style={'--amount:' + row.count/total*100 + '%'}></span></div>
    </li>)}</ul>
  </section>;
})}
<p>These coarse observations cannot establish exact percentiles or represent all visitors.</p>
</main></body></html>
<style>
  main { max-inline-size: 42rem; margin-inline: auto; padding: 1rem; overflow-wrap: anywhere; }
  section { padding: 1rem; border: 1px solid #777; margin-block: 1rem; border-radius: .75rem; }
  ul { padding-inline-start: 1.25rem; }
  .good { --tone: #176b35; } .needs { --tone: #925400; } .poor { --tone: #a12332; }
  .track { background: #d8dce1; block-size: .65rem; }
  .track span { display: block; inline-size: var(--amount); block-size: 100%; background: var(--tone); }
  @supports (color: oklch(from red calc(l - .05) c h)) {
    .track span { background: oklch(from var(--tone) calc(l - .05) c h); }
  }
  @media (forced-colors: active) { .track { border: 1px solid CanvasText; } .track span { background: Highlight; } }
</style>
```

The dashboard exposes only aggregates from a fixed completed day; no filtering that reveals small-group counts. For a private operational dashboard add actual authentication and authorization; the sample is a deliberately coarse public demo. Do not treat thresholds as a privacy proof.

## 7. Tests — tests/vitals.test.ts

```ts
import { test,expect } from 'vitest';
import { randomUUID } from 'node:crypto';
import { parseBatch,bucket,classify,type Event } from '../src/lib/vitals-contract';
import { openVitals } from '../src/lib/vitals-store';
const event = (override: Partial<Event> = {}): Event =>
  ({ id:randomUUID(),route:'resources',metric:'LCP',bucket:'good',...override });
test('contract accepts only coarse data', () => {
  expect(bucket('LCP',2500)).toBe('good');
  expect(bucket('INP',501)).toBe('poor');
  expect(bucket('CLS',.25)).toBe('needs-improvement');
  expect(classify('/hub/resources/routing','/hub/')).toBe('resources');
  expect(() => parseBatch([event(),{...event(),url:'/private'}])).toThrow();
  expect(() => parseBatch(Array.from({length:4},()=>event()))).toThrow();
});
test('dedupe, completed day and small group suppression', () => {
  const store=openVitals(':memory:');
  const now=Date.parse('2026-12-30T12:00:00Z');
  const next=now+86400000;
  try {
    const e=event(); store.ingest([e,e],now);
    for(let i=0;i<18;i++) store.ingest([event()],now);
    expect(store.report(next).groups).toHaveLength(0);
    store.ingest([event()],now);
    expect(store.report(now).groups).toHaveLength(0);
    expect(store.report(next).groups[0].good).toBe(20);
    store.ingest([event({bucket:'poor'})],now);
    expect(store.report(next).groups).toHaveLength(0);
    for(let i=0;i<4;i++) store.ingest([event({bucket:'poor'})],now);
    expect(store.report(next).groups[0].poor).toBe(5);
  } finally { store.close(); }
});
```

Run npx vitest run tests/vitals.test.ts, npm run build and the production server. Verify the API via a local request (adjust origin/port to your actual server): POST with Origin: http://localhost:4321, Content-Type: application/json and a valid event array. Change Origin, add an unknown field, send >4096 bytes, and send a duplicate. Inspect the SQLite database in the disposable profile; verify counts and dedupe IDs only. With Playwright use a fresh context, observe Network for no SDK/request before opt-in, then enable and reload, interact, hide the page and inspect payload. Disable the browser API in a test fixture and simulate network errors. Toggle consent off and verify no later posts. Compare decoded JS bytes on cold opt-out/opt-in runs using Task 53's measurement helper; report actual numbers, not estimates. Confirm external requests are absent. Test mobile, reduced motion and forced colors.

## Alternative
An existing privacy-reviewed monitoring vendor could reduce maintenance but adds a data processor and policy considerations. A self-hosted proxy that receives exact values and buckets server-side would improve percentile precision, but sends more data; only choose that after documenting why coarse buckets are insufficient. Lab-only budgets remain appropriate where consent or retention cannot be managed.
