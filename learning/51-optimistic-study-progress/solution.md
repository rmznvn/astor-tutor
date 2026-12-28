# Reference solution — Optimistic Study Progress

Use Node 24 (Node's built-in SQLite is available; consult its stability notes) and the Node standalone adapter. The reference targets one persistent host; it is not a horizontally scaled/serverless storage solution. Keep previous integrations and layouts. The existing repository has only starter application files, so this solution supplies a tiny public catalog that can later be mapped to existing stable track IDs.

## 1. Adapter and catalog

```bash
npx astro add node
mkdir -p .data
```

Merge into astro.config.mjs (retain other integrations; keep static as the default):

```js
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';
export default defineConfig({ adapter: node({ mode: 'standalone' }) });
```

Add .data/ to .gitignore. Deploy with a writable persistent volume; keep this directory outside public/ and never commit learner records. The Node adapter configures a session driver by default; configure durable shared session storage explicitly for multi-instance deployment.

src/lib/study-tracks.ts:

```ts
export const tracks = [
  { id: 'routing', title: 'Astro routing' },
  { id: 'content', title: 'Content architecture' },
  { id: 'performance', title: 'Performance engineering' },
] as const;
export const isTrack = (value: unknown): value is string =>
  typeof value === 'string' && tracks.some(track => track.id === value);
```

## 2. Database boundary — src/lib/progress-store.ts

```ts
import { DatabaseSync } from 'node:sqlite';

export type Progress = { completed: boolean; revision: number };

export function createProgressStore(path: string) {
  const db = new DatabaseSync(path);
  db.exec(`
    PRAGMA busy_timeout = 3000;
    PRAGMA journal_mode = WAL;
    CREATE TABLE IF NOT EXISTS progress (
      owner TEXT NOT NULL, track TEXT NOT NULL,
      completed INTEGER NOT NULL DEFAULT 0 CHECK(completed IN (0,1)),
      revision INTEGER NOT NULL DEFAULT 0,
      PRIMARY KEY(owner, track)
    );
  `);
  const read = db.prepare('SELECT completed, revision FROM progress WHERE owner=? AND track=?');
  const ensure = db.prepare('INSERT OR IGNORE INTO progress(owner, track) VALUES (?, ?)');
  const update = db.prepare(
    'UPDATE progress SET completed=?, revision=revision+1 WHERE owner=? AND track=? AND revision=?'
  );
  function get(owner: string, track: string): Progress {
    const row = read.get(owner, track);
    return row ? { completed: row.completed === 1, revision: Number(row.revision) }
      : { completed: false, revision: 0 };
  }
  function change(owner: string, track: string, desired: boolean, expected: number) {
    // The conflict read and write decision share a database transaction.
    db.exec('BEGIN IMMEDIATE');
    try {
      ensure.run(owner, track);
      const result = update.run(Number(desired), owner, track, expected);
      const state = get(owner, track);
      db.exec('COMMIT');
      return { ok: Number(result.changes) === 1, state };
    } catch (error) {
      db.exec('ROLLBACK');
      throw error;
    }
  }
  return { get, change, close: () => db.close() };
}
```

src/lib/progress.server.ts:

```ts
import { mkdirSync } from 'node:fs';
import { resolve } from 'node:path';
import { createProgressStore } from './progress-store';
let store: ReturnType<typeof createProgressStore> | undefined;
export function progressStore() {
  if (!store) {
    const dir = resolve(process.env.PROGRESS_DATA_DIR || '.data');
    mkdirSync(dir, { recursive: true });
    store = createProgressStore(resolve(dir, 'progress.sqlite'));
  }
  return store;
}
export const privateHeaders = { 'Cache-Control': 'private, no-store', Vary: 'Accept' };
```

Lazy initialization avoids opening the runtime DB while prerendering unrelated pages. Synchronous SQLite is simple for a local bounded workload, but can block the event loop under contention; measure and migrate to an asynchronous DB client if needed.

## 3. Route — src/pages/api/study-progress.ts

```ts
import type { APIRoute } from 'astro';
import { isTrack } from '../../lib/study-tracks';
import { privateHeaders, progressStore } from '../../lib/progress.server';
export const prerender = false;

const json = (body: unknown, status: number) =>
  Response.json(body, { status, headers: privateHeaders });

export const POST: APIRoute = async ({ request, session, url }) => {
  // Deploy behind a proxy configured to preserve the public origin.
  if (request.headers.get('origin') !== url.origin)
    return json({ error: 'Forbidden origin' }, 403);
  const owner = await session?.get('progressOwner');
  if (typeof owner !== 'string') return json({ error: 'Open the dashboard first' }, 401);

  let form: FormData;
  try { form = await request.formData(); }
  catch { return json({ error: 'Invalid form' }, 400); }
  const track = form.get('track');
  const desired = form.get('completed');
  const raw = form.get('revision');
  if (!isTrack(track) || (desired !== 'true' && desired !== 'false') ||
      typeof raw !== 'string' || !/^(0|[1-9][0-9]*)$/.test(raw) ||
      !Number.isSafeInteger(Number(raw))) {
    return json({ error: 'Invalid progress fields' }, 400);
  }
  let result;
  try { result = progressStore().change(owner, track, desired === 'true', Number(raw)); }
  catch { return json({ error: 'Unable to confirm write; refresh before retrying' }, 503); }
  if (request.headers.get('accept')?.includes('application/json'))
    return json(result.state, result.ok ? 200 : 409);

  const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
  const target = base + '/study-progress/?result=' + (result.ok ? 'saved' : 'conflict');
  return new Response(null, {
    status: 303, headers: { ...privateHeaders, Location: target },
  });
};
```

Keep the adapter's CSRF protection enabled. This exercise rejects missing Origin on writes; do not weaken it for a broken proxy. Bound request size and add rate limiting at the deployment boundary before exposing the service to the public.

## 4. Page — src/pages/study-progress.astro

```astro
---
import { randomUUID } from 'node:crypto';
import { tracks } from '../lib/study-tracks';
import { progressStore } from '../lib/progress.server';
export const prerender = false;
Astro.response.headers.set('Cache-Control', 'private, no-store');
if (!Astro.session) throw new Error('Session driver required');
let owner = await Astro.session.get('progressOwner');
if (typeof owner !== 'string') {
  owner = randomUUID();
  Astro.session.set('progressOwner', owner);
}
const learner = owner as string;
const result = Astro.url.searchParams.get('result');
const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
---
<html lang="en">
<head><meta charset="utf-8" /><meta name="viewport" content="width=device-width" /><title>Study progress</title></head>
<body><main>
  <h1>Study progress</h1>
  <p>Mark each track when you finish it.</p>
  {result === 'saved' && <p>Progress saved.</p>}
  {result === 'conflict' && <p>Progress changed in another tab. Current values are shown below.</p>}
  {tracks.map(track => {
    const state = progressStore().get(learner, track.id);
    return (
      <form method="post" action={base + '/api/study-progress'} data-progress>
        <h2>{track.title}</h2>
        <input type="hidden" name="track" value={track.id} />
        <input type="hidden" name="revision" value={state.revision} />
        <input type="hidden" name="completed" value={String(!state.completed)} />
        <p data-value>{state.completed ? 'Complete' : 'Incomplete'}</p>
        <button type="submit">{state.completed ? 'Mark incomplete' : 'Mark complete'}</button>
        <p class="notice" role="status"><span data-indicator aria-hidden="true" hidden>● </span><span data-message></span></p>
        <a data-refresh href={base + '/study-progress/'} hidden>Refresh to reconcile</a>
      </form>
    );
  })}
</main></body></html>
<style>
  main { max-inline-size: 44rem; margin: auto; padding: 1rem; }
  form { border: 1px solid #767676; border-radius: .75rem; padding: 1rem; margin-block: 1rem; overflow-wrap: anywhere; }
  [aria-busy="true"] { border-style: dashed; }
  button { min-block-size: 2.75rem; }
  :is(button, a):focus-visible { outline: 3px solid #2458a5; outline-offset: 3px; }
  [data-indicator]:not([hidden]) { display: inline-block; opacity: 1; transform: scale(1); transition: opacity .2s, transform .2s; }
  @starting-style {
    [data-indicator]:not([hidden]) { opacity: 0; transform: scale(.6); }
  }
  @media (prefers-reduced-motion: reduce) { [data-indicator] { transition: none !important; } }
</style>
<script>
  import type { Progress } from '../lib/progress-store';
  document.addEventListener('submit', async event => {
    const form = event.target;
    if (!(form instanceof HTMLFormElement) || !form.matches('[data-progress]')) return;
    event.preventDefault();
    const button = form.querySelector<HTMLButtonElement>('button')!;
    if (button.disabled || form.dataset.uncertain) return;
    const completed = form.querySelector<HTMLInputElement>('[name=completed]')!;
    const revision = form.querySelector<HTMLInputElement>('[name=revision]')!;
    const value = form.querySelector<HTMLElement>('[data-value]')!;
    const message = form.querySelector<HTMLElement>('[data-message]')!;
    const indicator = form.querySelector<HTMLElement>('[data-indicator]')!;
    const refresh = form.querySelector<HTMLAnchorElement>('[data-refresh]')!;
    const old: Progress = { completed: completed.value !== 'true', revision: Number(revision.value) };
    const payload = new FormData(form);
    const desired = completed.value === 'true';
    function render(state: Progress) {
      value.textContent = state.completed ? 'Complete' : 'Incomplete';
      completed.value = String(!state.completed);
      revision.value = String(state.revision);
      button.textContent = state.completed ? 'Mark incomplete' : 'Mark complete';
    }
    function announce(text: string) {
      indicator.hidden = false;
      message.textContent = text;
    }
    const hadFocus = document.activeElement === button;
    button.disabled = true;
    form.setAttribute('aria-busy', 'true');
    render({ completed: desired, revision: old.revision });
    announce('Saving…');
    const controller = new AbortController();
    const timeout = window.setTimeout(() => controller.abort(), 8000);
    try {
      const response = await fetch(form.action, {
        method: 'POST', body: payload, headers: { Accept: 'application/json' },
        signal: controller.signal,
      });
      if (response.status !== 200 && response.status !== 409) throw new Error('Unconfirmed');
      const state = await response.json() as Progress;
      if (typeof state.completed !== 'boolean' || !Number.isSafeInteger(state.revision) ||
          state.revision < 0) throw new Error('Invalid response');
      render(state);
      announce(response.status === 409
        ? 'Changed elsewhere. Current state shown; choose again if needed.'
        : 'Saved.');
    } catch {
      render(old);
      form.dataset.uncertain = 'true';
      refresh.hidden = false;
      announce('Last confirmed state shown. Write outcome unknown; refresh before trying again.');
    } finally {
      window.clearTimeout(timeout);
      form.removeAttribute('aria-busy');
      button.disabled = Boolean(form.dataset.uncertain);
      if (hadFocus && document.activeElement === document.body && form.isConnected) {
        (button.disabled ? refresh : button).focus();
      }
    }
  });
</script>
```

Use your existing BaseLayout instead of the sample HTML shell if present. Add a navigation link to the dashboard, and exclude the route/API from Task 29 offline caching. No client code imports SQLite at runtime (the Progress import is type-only). Establish the session by navigating to the page before opening a second tab; simultaneous first visits without a cookie can create separate anonymous identities.

## 5. Test — tests/progress-store.test.ts

```ts
import { test, expect } from 'vitest';
import { createProgressStore } from '../src/lib/progress-store';
test('stale write conflicts, owner and track scoped', () => {
  const db = createProgressStore(':memory:');
  try {
    expect(db.get('a', 'routing')).toEqual({ completed: false, revision: 0 });
    expect(db.change('a', 'routing', true, 0)).toEqual({
      ok: true, state: { completed: true, revision: 1 },
    });
    expect(db.change('a', 'routing', false, 0)).toEqual({
      ok: false, state: { completed: true, revision: 1 },
    });
    expect(db.get('b', 'routing').revision).toBe(0);
    expect(db.get('a', 'content').revision).toBe(0);
    expect(db.change('a', 'routing', false, 1).state.revision).toBe(2);
  } finally { db.close(); }
});
```

Reuse Task 19 Vitest configuration or install Vitest. Run `npx vitest run tests/progress-store.test.ts`, `npm run build`, then `node dist/server/entry.mjs` (Node standalone). In two tabs, load before saving, then submit different intentions with the same revision; inspect 409, refresh and repeat. Use another browser context to check isolation. Disable JS and check 303 and conflict notice. Simulate a failed response after a POST (e.g. intercept in Playwright), verify uncertainty and refresh. Inspect Cache-Control and reject a foreign Origin in an integration test. Measure 10 sequential POST responses in DevTools; report median/max with device and DB setup. Also test a real simultaneous race against two connections to a temporary file before deployment.

## Alternative
Astro Actions can provide typed inputs and form enhancement, but the same transactional store and conflict state remain necessary. An HTTP conditional request using If-Match/412 is another good API contract; native forms still need a way to submit the observed revision. For multiple hosts use a shared database with equivalent conditional UPDATE semantics.

## Limits
This is an educational reference; anonymous identity and data retention are intentionally minimal. Add expiry/cleanup, request limits, durable session configuration and authenticated ownership as appropriate. Snippets and tests must be run in your chosen Astro/Node versions before deploying.
