# Reference solution — Live Content Collections & Workshop Availability

This reference targets Astro 6+ with a compatible Node adapter, default static output, and a Node version supported by Astro. Check npm list astro @astrojs/node and Node version; upgrade deliberately on a separate task branch if your earlier app uses Astro 5. Do not replace existing build-time content.config.ts or earlier integrations. Code has not been locally build-tested.

## 1. Local mock service

Create `scripts/workshops.json`:

```json
[
  { "id": "astro-routing", "title": "Astro routing lab", "capacity": 12, "reserved": 7 },
  { "id": "accessible-ui", "title": "Accessible UI review", "capacity": 8, "reserved": 8 },
  { "id": "performance", "title": "Performance debugging", "capacity": 10, "reserved": 2 }
]
```

Create `scripts/mock-workshops.mjs`:

```js
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';

const file = new URL('./workshops.json', import.meta.url);
createServer(async (req, res) => {
  if (req.method !== 'GET' || req.url !== '/feed') {
    res.writeHead(404).end();
    return;
  }
  try {
    const body = await readFile(file, 'utf8');
    res.writeHead(200, {
      'Content-Type': 'application/json',
      'Cache-Control': 'no-store',
    }).end(body);
  } catch {
    res.writeHead(503).end('Feed unavailable');
  }
}).listen(4175, '127.0.0.1', () => console.log('Mock feed listening on 4175'));
```

Run node scripts/mock-workshops.mjs in another terminal. It is a local data-source simulator in the existing project, not a second frontend application. You can edit the JSON while it runs, stop the process, or intentionally corrupt the file to test errors. Never deploy this development fixture server publicly.

## 2. `src/lib/server/workshop-loader.ts`

```ts
import type { LiveLoader } from 'astro/loaders';
import { z } from 'astro/zod';

export const workshopSchema = z.object({
  id: z.string().regex(/^[a-z0-9]+(?:-[a-z0-9]+)*$/),
  title: z.string().min(1).max(150),
  capacity: z.number().int().min(1).max(10000),
  reserved: z.number().int().min(0).max(10000),
}).refine(data => data.reserved <= data.capacity, {
  message: 'Reserved must not exceed capacity',
});
type Workshop = z.infer<typeof workshopSchema>;
type ById = { id: string };
type Filter = { availableOnly?: boolean };

async function fetchFeed(): Promise<Workshop[]> {
  // For this exercise the feed address is fixed, not a request value.
  const response = await fetch('http://127.0.0.1:4175/feed', {
    signal: AbortSignal.timeout(2500),
    redirect: 'error',
    cache: 'no-store',
  });
  if (!response.ok || !response.headers.get('content-type')?.includes('application/json')) {
    throw new Error('Invalid upstream response');
  }
  const records = z.array(workshopSchema).max(100).parse(await response.json());
  if (new Set(records.map(record => record.id)).size !== records.length) {
    throw new Error('Duplicate workshop ID');
  }
  return records;
}

const toEntry = (record: Workshop) => ({ id: record.id, data: record });

export function workshopLoader(): LiveLoader<Workshop, ById, Filter> {
  return {
    name: 'workshop-feed',
    async loadCollection({ filter }) {
      try {
        const records = await fetchFeed();
        const filtered = filter?.availableOnly
          ? records.filter(record => record.reserved < record.capacity)
          : records;
        return { entries: filtered.map(toEntry) };
      } catch {
        return { error: new Error('Workshop feed temporarily unavailable') };
      }
    },
    async loadEntry({ filter }) {
      try {
        const records = await fetchFeed();
        const record = records.find(item => item.id === filter.id);
        // undefined is a valid not-found result, not an upstream outage.
        return record ? toEntry(record) : undefined;
      } catch {
        return { error: new Error('Workshop feed temporarily unavailable') };
      }
    },
  };
}
```

The fixture is small and trusted; a real remote fetch must impose response-size and concurrency limits, trusted endpoint configuration, authentication and operational monitoring. This loader deliberately does not cache data.

## 3. `src/live.config.ts`

```ts
import { defineLiveCollection } from 'astro:content';
import { workshopLoader, workshopSchema } from './lib/server/workshop-loader';

const workshops = defineLiveCollection({
  loader: workshopLoader(),
  schema: workshopSchema,
});
export const collections = { workshops };
```

Keep other live definitions in the same exports object if present. Build-time collections stay in content.config.ts. Ensure the Node adapter used in Task 37 remains configured. This exercise doesn't require an experimental feature flag on Astro 6.

## 4. Reusable capacity indicator

`src/components/WorkshopSeats.astro`

```astro
---
interface Props { capacity: number; reserved: number }
const { capacity, reserved } = Astro.props;
const remaining = capacity - reserved;
const percent = 100 * reserved / capacity;
---
<div class="workshop-capacity">
  <p>{reserved} of {capacity} seats reserved</p>
  <div class="seat-bar" style={'--target-fill:' + percent + '%'} aria-hidden="true"></div>
  <p>
    <strong>{remaining === 0 ? 'Full' : 'Available'}</strong>
    — {remaining} {remaining === 1 ? 'seat' : 'seats'} remaining
  </p>
</div>
```

The parent validated the numbers. Do not supply arbitrary strings to the CSS custom property. The textual count provides all information without a graphic.

## 5. `src/pages/workshops/index.astro`

```astro
---
import { getLiveCollection } from 'astro:content';
import WorkshopSeats from '../../components/WorkshopSeats.astro';
import '../../styles/workshops.css';

export const prerender = false;
const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
const listing = base + '/workshops/';
Astro.response.headers.set('Cache-Control', 'no-store');
const raw = Astro.url.searchParams.get('availability');
const valid = raw === null || raw === 'all' || raw === 'available';
let result: Awaited<ReturnType<typeof load>> | undefined;
async function load() {
  return getLiveCollection('workshops', { availableOnly: raw === 'available' });
}
if (valid) result = await load();
if (!valid) Astro.response.status = 400;
else if (result?.error || !result?.entries) {
  Astro.response.status = 503;
  Astro.response.headers.set('Retry-After', '10');
}
const rows = result?.entries ?? [];
const refresh = listing + (raw === 'available' ? '?availability=available' : '');
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Workshops | Astro Tutor</title>
</head>
<body>
  <main class="workshops">
    <h1>Workshop availability</h1>
    <form method="get" action={listing} data-astro-reload>
      <label for="availability">Availability</label>
      <select id="availability" name="availability">
        <option value="all" selected={raw !== 'available'}>All workshops</option>
        <option value="available" selected={raw === 'available'}>Seats available</option>
      </select>
      <button type="submit">Apply filter</button>
    </form>
    <a href={refresh} data-astro-reload>Refresh availability</a>
    {!valid ? <p>Invalid availability filter. Choose an option above.</p> :
      result?.error || !result?.entries ? (
        <p>Availability is temporarily unavailable. Please try refreshing in a moment.</p>
      ) : rows.length === 0 ? (
        <p>{raw === 'available' ? 'No workshops currently have free seats.' : 'No workshops published yet.'}</p>
      ) : (
        <ul class="workshop-grid" role="list">
          {rows.map(({ id, data }) => (
            <li class="workshop-card">
              <h2><a href={listing + encodeURIComponent(id) + '/'}>{data.title}</a></h2>
              <WorkshopSeats capacity={data.capacity} reserved={data.reserved} />
            </li>
          ))}
        </ul>
      )}
  </main>
</body>
</html>
```

No ClientRouter is necessary here; the refresh link uses full navigation. Reuse an existing shared shell if there is one, with links not prefetched when freshness matters.

## 6. `src/pages/workshops/[id].astro`

```astro
---
import { getLiveEntry } from 'astro:content';
import { LiveEntryNotFoundError } from 'astro/content/runtime';
import WorkshopSeats from '../../components/WorkshopSeats.astro';
import '../../styles/workshops.css';

export const prerender = false;
const listing = import.meta.env.BASE_URL.replace(/\/+$/, '') + '/workshops/';
Astro.response.headers.set('Cache-Control', 'no-store');
const id = Astro.params.id;
if (!id || !/^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(id)) {
  return new Response('Workshop not found', {
    status: 404, headers: { 'Cache-Control': 'no-store' },
  });
}
const { entry, error } = await getLiveEntry('workshops', id);
const missing = error instanceof LiveEntryNotFoundError;
if (missing) Astro.response.status = 404;
else if (error || !entry) {
  Astro.response.status = 503;
  Astro.response.headers.set('Retry-After', '10');
}
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{entry?.data.title ?? 'Workshop'} | Astro Tutor</title>
</head>
<body>
  <main class="workshops">
    <a href={listing}>All workshops</a>
    {entry && !error ? (
      <>
        <h1>{entry.data.title}</h1>
        <WorkshopSeats capacity={entry.data.capacity} reserved={entry.data.reserved} />
      </>
    ) : (
      <>
        <h1>{missing ? 'Workshop not found' : 'Availability unavailable'}</h1>
        <p>{missing ? 'Choose another workshop.' : 'Try again in a moment.'}</p>
      </>
    )}
    {!missing && <a href={Astro.url.pathname} data-astro-reload>Refresh availability</a>}
  </main>
</body>
</html>
```

## 7. `src/styles/workshops.css`

```css
@property --seat-fill {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}
.workshops {
  max-inline-size: 64rem;
  margin-inline: auto;
  padding: 1rem;
  font: 1rem/1.6 system-ui, sans-serif;
  overflow-wrap: anywhere;
}
.workshops form {
  display: flex;
  flex-wrap: wrap;
  gap: .75rem;
  align-items: center;
  margin-block-end: 1rem;
}
.workshops :is(select, button) { font: inherit; max-inline-size: 100%; min-height: 44px; }
.workshops :is(a, select, button):focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}
.workshop-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1rem;
  padding: 0;
  list-style: none;
}
.workshop-card {
  min-inline-size: 0;
  padding: 1rem;
  border: 1px solid currentColor;
  border-radius: .75rem;
}
.seat-bar {
  --seat-fill: var(--target-fill);
  background: linear-gradient(90deg, #2456a6 var(--seat-fill), #d7dfed var(--seat-fill));
  block-size: .75rem;
  border: 1px solid #6b7891;
  border-radius: 999px;
}
@keyframes show-seat-fill {
  from { --seat-fill: 0%; }
  to { --seat-fill: var(--target-fill); }
}
@media (prefers-reduced-motion: no-preference) {
  .seat-bar { animation: show-seat-fill 400ms ease-out; }
}
```

With no @property support, the custom property still sets the final gradient; the animation may jump rather than interpolate. For reduced motion the final value renders immediately. Counts and status remain visible independently of the bar.

Add a Workshops link to your existing navigation. Keep public routes that do not need availability static; don't import the live API into those routes. The offline worker must not cache availability pages, and the sitemap should list the public index only if desired (dynamic detail URLs require an explicit sitemap strategy).

## Verification
1. Stop the mock and run npm run build; the live routes should not query it while prerendering other pages. Run the built Node server (node dist/server/entry.mjs for the standalone adapter), then start the mock.
2. Verify /workshops/, /workshops/?availability=available and /workshops/accessible-ui/. Change reserved for accessible-ui to 7, reload, and confirm one seat remains without a new build.
3. Test availability=unknown (400) and a valid nonexisting slug (404). Replace fixture with [] (empty 200), malformed JSON, duplicate IDs, or reserved > capacity (503). Restore the fixture.
4. Stop the mock; reload both listing and detail and verify friendly 503 with retry. Test timeout by temporarily delaying the fixture response longer than 2500 ms; restore afterward.
5. Check browser Network: requests go to Astro routes, never directly to the mock. Inspect no-store, JS-disabled filter, keyboard focus, 320px, zoom and reduced-motion states.
6. Compare page sizes and latency with an ordinary static page. Explain why request-time freshness is justified here.

## Alternative
A function fetching the API in Astro frontmatter or a traditional server endpoint is sufficient for a small project or Astro 5. Live collections unify loading and typed lookup across several pages. If the data rarely changes, a build-time loader plus rebuild webhook is simpler. For production availability, use a real API, bounded requests and measured shared caching; this mock is not a reservation system and does not guarantee a seat.
