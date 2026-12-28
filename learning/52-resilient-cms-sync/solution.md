# Reference solution — Resilient CMS Content Synchronization

Use Node 24 and the existing Astro content config. This solution uses an intentionally small single-inventory JSON contract; a real CMS adapter must implement pagination/completeness, publication filtering and its own credentials. The mock needs no external service.

## 1. Synchronization core — scripts/cms-sync.mjs

```js
import { mkdir, readFile, rename, rm, writeFile } from 'node:fs/promises';
import { dirname, resolve } from 'node:path';
import { randomUUID } from 'node:crypto';
import { pathToFileURL } from 'node:url';

export const MAX_AGE = 24 * 60 * 60 * 1000;
const MAX_BYTES = 512 * 1024;
const transient = new Set([429, 502, 503, 504]);

export function normalize(input) {
  if (!Array.isArray(input) || input.length > 1000) throw Error('Invalid inventory');
  const seen = new Set();
  return input.map(row => {
    if (!row || typeof row.id !== 'string' ||
        !/^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(row.id) || seen.has(row.id) ||
        row.published !== true || typeof row.title !== 'string' ||
        !row.title.trim() || row.title.length > 180 ||
        typeof row.summary !== 'string' || !row.summary.trim() ||
        row.summary.length > 600 || typeof row.updatedAt !== 'string' ||
        !/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z$/.test(row.updatedAt) ||
        !Number.isFinite(Date.parse(row.updatedAt)) ||
        new Date(row.updatedAt).toISOString() !== row.updatedAt)
      throw Error('Invalid or duplicate public record');
    seen.add(row.id);
    return { id: row.id, title: row.title.trim(), summary: row.summary.trim(),
      updatedAt: row.updatedAt, published: true };
  }).sort((a, b) => a.id < b.id ? -1 : a.id > b.id ? 1 : 0);
}

async function readSnapshot(path, source) {
  let raw;
  try { raw = await readFile(path, 'utf8'); }
  catch (e) { if (e.code === 'ENOENT') return null; throw e; }
  let old;
  try { old = JSON.parse(raw); } catch { throw Error('Malformed saved snapshot'); }
  if (old.version !== 1 || old.source !== source ||
      (old.etag !== null && typeof old.etag !== 'string') ||
      !['fresh', 'stale'].includes(old.state) ||
      typeof old.confirmedAt !== 'string' ||
      !Number.isFinite(Date.parse(old.confirmedAt))) throw Error('Incompatible snapshot');
  return { ...old, items: normalize(old.items) };
}

async function atomicWrite(path, snapshot) {
  await mkdir(dirname(path), { recursive: true });
  const temporary = path + '.' + randomUUID() + '.tmp';
  try {
    await writeFile(temporary, JSON.stringify(snapshot, null, 2) + '\n', { flag: 'wx' });
    await rename(temporary, path);
  } finally { await rm(temporary, { force: true }); }
}

async function readBody(response) {
  const reader = response.body?.getReader();
  if (!reader) throw Error('Missing inventory body');
  let size = 0;
  const parts = [];
  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      size += value.byteLength;
      if (size > MAX_BYTES) throw Error('Inventory too large');
      parts.push(value);
    }
  } finally {
    await reader.cancel().catch(() => {});
    reader.releaseLock();
  }
  return new TextDecoder('utf-8', { fatal: true }).decode(Buffer.concat(parts));
}

export async function sync({
  url, path, token, fetcher = fetch, now = Date.now,
  pause = ms => new Promise(r => setTimeout(r, ms)),
  deadline = () => AbortSignal.timeout(2500),
}) {
  const endpoint = new URL(url);
  // Plain HTTP only for the local mock; the source must come from trusted CI config.
  if ((endpoint.protocol !== 'https:' &&
      !(endpoint.protocol === 'http:' && endpoint.hostname === '127.0.0.1')) ||
      endpoint.username || endpoint.password || endpoint.search || endpoint.hash)
    throw Error('Unsafe CMS inventory URL');
  const source = endpoint.href;
  const old = await readSnapshot(path, source);
  const headers = { Accept: 'application/json' };
  if (token) headers.Authorization = 'Bearer ' + token;
  if (old?.etag) headers['If-None-Match'] = old.etag;
  let attempts = 0;
  while (attempts < 2) {
    attempts++;
    let response;
    try {
      // Manual redirects prevent forwarding credentials to another destination.
      response = await fetcher(source, { headers, redirect: 'manual', signal: deadline() });
    } catch {
      // A fetch transport failure is eligible for bounded retry.
      if (attempts < 2) { await pause(200); continue; }
      break;
    }
    if (transient.has(response.status)) {
      await response.body?.cancel();
      if (attempts < 2) { await pause(200); continue; }
      break;
    }
    if (response.status === 304) {
      if (!old?.etag) throw Error('Unexpected 304 without matching validator');
      const snapshot = { ...old, state: 'fresh', confirmedAt: new Date(now()).toISOString(),
        etag: response.headers.get('etag') ?? old.etag };
      await atomicWrite(path, snapshot);
      return { state: 'fresh', attempts, count: snapshot.items.length };
    }
    if (response.status !== 200) {
      await response.body?.cancel();
      throw Error('CMS rejected inventory: HTTP ' + response.status);
    }
    // Malformed or truncated 200 payload is a hard failure, not a stale fallback.
    const body = await readBody(response);
    let parsed;
    try { parsed = JSON.parse(body); } catch { throw Error('Malformed inventory JSON'); }
    const items = normalize(parsed);
    const snapshot = { version: 1, source, etag: response.headers.get('etag'),
      confirmedAt: new Date(now()).toISOString(), state: 'fresh', items };
    await atomicWrite(path, snapshot);
    return { state: 'fresh', attempts, count: items.length };
  }
  const age = old ? now() - Date.parse(old.confirmedAt) : Infinity;
  if (!old || age < 0 || age > MAX_AGE) throw Error('CMS unavailable and no eligible snapshot');
  await atomicWrite(path, { ...old, state: 'stale' });
  return { state: 'stale', attempts, count: old.items.length };
}

// Run only when invoked as a script, not from tests.
if (process.argv[1] && import.meta.url === pathToFileURL(resolve(process.argv[1])).href) {
  try {
    if (!process.env.CMS_URL) throw Error('Set CMS_URL to the trusted inventory endpoint');
    console.log(await sync({
      url: process.env.CMS_URL, path: 'src/data/cms-snapshot.json',
      token: process.env.CMS_TOKEN,
    }));
  } catch (e) {
    // Do not print transport errors containing URL or credentials.
    console.error('CMS sync failed:', e instanceof Error ? e.message : 'Unknown error');
    process.exitCode = 1;
  }
}
```

For a real CI job, sanitize all exception messages before logging (including filesystem or parser errors), set the source via trusted configuration, and scope its token to read-only public inventory. Do not pass arbitrary user-provided URLs. Reject HTTP redirects; a body-stream timeout after receiving a 200 is conservatively treated as invalid content. A single producer is required. The normalized items contain no draft fields or secrets.

## 2. Local fixture — scripts/mock-cms.mjs

```js
import { createServer } from 'node:http';
import { createHash } from 'node:crypto';
const fixtures = ['routing', 'content', 'performance', 'accessibility', 'testing', 'deployment']
  .map(id => ({
    id, title: 'Study ' + id, summary: 'A practical guide to ' + id,
    published: true, updatedAt: '2026-01-01T00:00:00.000Z',
  }));
const items = process.env.MOCK_DELETE === '1' ? fixtures.slice(1) : fixtures;
const body = JSON.stringify(items);
const etag = '"' + createHash('sha256').update(body).digest('hex') + '"';
createServer((req, res) => {
  if (req.method !== 'GET' || req.url !== '/inventory') { res.writeHead(404).end(); return; }
  if (process.env.MOCK_FAIL === '1') { res.writeHead(503).end(); return; }
  if (req.headers['if-none-match'] === etag) { res.writeHead(304, { ETag: etag }).end(); return; }
  res.writeHead(200, { 'Content-Type': 'application/json', ETag: etag }).end(body);
}).listen(8787, '127.0.0.1', () => console.log('Mock CMS on port 8787'));
```

## 3. Collection and publication workflow

Add src/data/cms-snapshot.json and src/data/cms-snapshot.json.*.tmp to .gitignore. The snapshot is a controlled build artifact, not a committed secret or a public file.

Merge into src/content.config.ts (retain previous collection declarations and exports):

```ts
import { defineCollection } from 'astro:content';
import { z } from 'astro/zod';
import { file } from 'astro/loaders';

const cmsResources = defineCollection({
  loader: file('src/data/cms-snapshot.json', {
    parser: (text) => JSON.parse(text).items,
  }),
  schema: z.object({
    title: z.string().min(1),
    summary: z.string().min(1),
    updatedAt: z.string().datetime(),
    published: z.literal(true),
  }),
});
export const collections = { cmsResources }; // merge earlier collections here
```

Astro validates the normalized representation again. Keep the original build script; add scripts "cms:sync": "node scripts/cms-sync.mjs" and "build:cms": "npm run cms:sync && npm run build". Because the file loader needs a snapshot, run the synchronization before the first dev/build session. In separate terminals:

```bash
node scripts/mock-cms.mjs
CMS_URL=http://127.0.0.1:8787/inventory npm run build:cms
CMS_URL=http://127.0.0.1:8787/inventory npm run build:cms
```

The second run should receive 304. Persist the snapshot across deployments only in a restricted cache keyed by inventory identity. Use clean CI workspaces, don't reuse an unrelated snapshot, and serialize builds to prevent older deployments overtaking newer ones.

## 4. Static resource page — src/pages/cms-resources.astro

```astro
---
import { getCollection } from 'astro:content';
import { readFile } from 'node:fs/promises';
export const prerender = true;
const meta = JSON.parse(await readFile('src/data/cms-snapshot.json', 'utf8'));
const age = Date.now() - Date.parse(meta.confirmedAt);
if (meta.version !== 1 || !Number.isFinite(age) || age < 0 || age > 86400000 ||
    !['fresh', 'stale'].includes(meta.state)) throw new Error('Snapshot missing or expired; run CMS sync');
const resources = (await getCollection('cmsResources')).sort((a,b) => a.id < b.id ? -1 : a.id > b.id ? 1 : 0);
const featured = resources.slice(0, 6);
---
<html lang="en"><head>
<meta charset="utf-8" /><meta name="viewport" content="width=device-width" /><title>CMS resources</title>
</head><body><main>
  <h1>CMS resources</h1>
  <p>Last confirmed: <time datetime={meta.confirmedAt}>{meta.confirmedAt.slice(0, 10)} UTC</time>.</p>
  {meta.state === 'stale' && <p class="warning">CMS unavailable at build time. Showing the last confirmed inventory.</p>}
  {featured.length > 0 && <section aria-labelledby="featured-title">
    <h2 id="featured-title">Featured resources</h2>
    <div data-shelf-controls hidden>
      <button type="button" data-previous aria-controls="shelf">Previous</button>
      <button type="button" data-next aria-controls="shelf">Next</button>
    </div>
    <ul id="shelf" class="shelf" tabindex="0" aria-label="Featured resources; scroll horizontally">
      {featured.map(item => <li><a href={'#cms-' + item.id}>{item.data.title}</a><p>{item.data.summary}</p></li>)}
    </ul>
  </section>}
  <h2>All resources</h2>
  {resources.length === 0 && <p>No published resources.</p>}
  <ul class="all">
    {resources.map(item => <li id={'cms-' + item.id}><h3>{item.data.title}</h3><p>{item.data.summary}</p></li>)}
  </ul>
</main></body></html>
<style>
  main { max-inline-size: 70rem; margin-inline: auto; padding: 1rem; overflow-wrap: anywhere; }
  .warning { border-inline-start: .35rem solid #a05b05; padding: .75rem; background: #fff4db; color: #362400; }
  .shelf { display: flex; gap: 1rem; overflow-x: auto; scroll-snap-type: inline proximity;
    scroll-padding-inline: .5rem; padding: .5rem; list-style: none; }
  .shelf li { flex: 0 0 min(75%, 19rem); min-inline-size: 0; scroll-snap-align: start;
    border: 1px solid #777; padding: 1rem; box-sizing: border-box; border-radius: .75rem; }
  .all { padding-inline-start: 1.25rem; }
  button { min-block-size: 2.75rem; }
  :is(button, a, .shelf):focus-visible { outline: 3px solid #2458a5; outline-offset: 3px; }
</style>
<script>
  function setup() {
    const shelf = document.querySelector<HTMLElement>('#shelf');
    const controls = document.querySelector<HTMLElement>('[data-shelf-controls]');
    if (!shelf || !controls || controls.dataset.ready) return;
    controls.dataset.ready = 'true';
    const previous = controls.querySelector<HTMLButtonElement>('[data-previous]')!;
    const next = controls.querySelector<HTMLButtonElement>('[data-next]')!;
    const move = (direction: number) => {
      const sign = getComputedStyle(shelf).direction === 'rtl' ? -1 : 1;
      shelf.scrollBy({ left: sign * direction * shelf.clientWidth * .8,
        behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'instant' : 'smooth' });
    };
    previous.addEventListener('click', () => move(-1));
    next.addEventListener('click', () => move(1));
    controls.hidden = false;
    // Native scrolling remains available; no focus or page-wide key interception.
  }
  setup();
  document.addEventListener('astro:page-load', setup);
</script>
```

Replace the sample document shell with your layout. Run Astro from the project root so the snapshot path resolves consistently. Do not put the snapshot into public/. The full article inventory remains navigable without JS. In vertical writing modes the buttons would need to scroll the corresponding axis; this example supports horizontal LTR/RTL.

## 5. Automated tests — tests/cms-sync.test.mjs

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdtemp, readFile, rm } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { sync, MAX_AGE } from '../scripts/cms-sync.mjs';
const row = id => ({ id, title: id, summary: 'Description', published: true,
  updatedAt: '2026-01-01T00:00:00.000Z' });
const ok = items => new Response(JSON.stringify(items), { headers: { ETag: '"v1"' } });
const http = status => new Response(null, { status });

test('complete snapshot, validation, failure policy and deletion', async () => {
  const dir = await mkdtemp(join(tmpdir(), 'cms-test-'));
  try {
    const path = join(dir, 'snapshot.json');
    let clock = Date.parse('2026-02-01T00:00:00Z');
    let responses = [];
    let sent;
    const run = () => sync({
      url: 'https://cms.example.test/inventory', path, now: () => clock,
      pause: async () => {}, deadline: () => new AbortController().signal,
      fetcher: async (_, options) => {
        sent = options.headers;
        const next = responses.shift();
        if (next instanceof Error) throw next;
        assert.ok(next, 'unexpected request');
        return next;
      },
    });
    const current = async () => JSON.parse(await readFile(path, 'utf8'));
    responses = [http(304)];
    await assert.rejects(run(), /304/);
    responses = [ok([row('b'), row('a')])];
    await run();
    assert.deepEqual((await current()).items.map(x => x.id), ['a', 'b']);
    clock += 1000;
    responses = [http(304)];
    await run();
    assert.equal(sent['If-None-Match'], '"v1"');
    const confirmed = (await current()).confirmedAt;
    clock += 1000;
    responses = [new Error('timeout'), http(503)];
    assert.equal((await run()).state, 'stale');
    assert.equal((await current()).confirmedAt, confirmed);
    const before = await readFile(path, 'utf8');
    responses = [ok([row('a'), row('a')])];
    await assert.rejects(run(), /duplicate/);
    responses = [ok([{ ...row('a'), published: false }])];
    await assert.rejects(run(), /Invalid/);
    responses = [http(401)];
    await assert.rejects(run(), /401/);
    assert.equal(await readFile(path, 'utf8'), before);
    clock = Date.parse(confirmed) + MAX_AGE + 1;
    responses = [http(503), http(503)];
    await assert.rejects(run(), /eligible/);
    assert.equal(await readFile(path, 'utf8'), before);
    responses = [ok([row('b')])];
    await run();
    assert.deepEqual((await current()).items.map(x => x.id), ['b']);
  } finally { await rm(dir, { recursive: true, force: true }); }
});
```

```bash
node --test tests/cms-sync.test.mjs
time CMS_URL=http://127.0.0.1:8787/inventory npm run build:cms
wc -c src/data/cms-snapshot.json
```

Restart the mock with MOCK_FAIL=1, rerun before cutoff, inspect the build warning. Restart with MOCK_DELETE=1 and verify deletion after a successful build. Test no eligible snapshot, malformed JSON, 403, oversized payload and a changed source. Search generated output for a fake test token (not a real secret) and ensure it is absent. Use browser keyboard, touch, 320px and reduced motion to verify the shelf. Record requests, bytes and build duration; never fabricate timings.

## Alternative
A custom Astro loader can fetch remote data and manage cached store entries directly (Task 33). A separate sync stage is preferable when the deployment needs a portable artifact, failure policy, auditability and explicit deletion semantics. For legal or security-critical takedowns, fail closed on all upstream failures instead of stale fallback.

## Limits
The fixture uses a small inventory and a single writer on one filesystem. Add schema version migration, true rate-limit handling, structured sanitized telemetry and a revocation policy before production use. Run the included tests and build against your pinned environment.
