# Reference solution — Legacy Resource Redirects & Recovery

Reuse Task 02 resources collection and existing /resources/[slug] route. This sample assumes the default root deployment and a trailing slash on canonical URLs; adapt the one URL helper if your setup differs. Reference is not locally build-tested.

## 1. Manifest and validation (src/lib/resource-migrations.ts)

```ts
export type Migration = { alias: string; resourceId: string };

// Replace target IDs with real IDs in your own collection.
// Add three real aliases, not sample destinations that do not exist.
export const migrations: Migration[] = [
  { alias: 'intro-to-astro', resourceId: 'astro-routing' },
  { alias: 'learn-react', resourceId: 'react-basics' },
  { alias: 'css-layout-guide', resourceId: 'css-grid' },
];

const validSlug = (s: string) => /^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(s);

export function validateMigrations(rows: Migration[], canonicalIds: Set<string>) {
  const lookup = new Map<string, string>();
  for (const row of rows) {
    if (!validSlug(row.alias) || !validSlug(row.resourceId)) {
      throw new Error('Invalid migration slug');
    }
    if (lookup.has(row.alias)) throw new Error('Duplicate migration alias');
    if (!canonicalIds.has(row.resourceId)) throw new Error('Missing migration target');
    lookup.set(row.alias, row.resourceId);
  }
  return lookup;
}

export const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
export function resourcePath(id: string) {
  return base + '/resources/' + encodeURIComponent(id) + '/';
}
```

The three IDs are illustrative. Inspect the collection (or add real resource files) before running. Nested IDs are outside the scope of this exercise because Task 02 uses a single dynamic segment.

## 2. Route src/pages/learn/[slug].astro

```astro
---
import { getCollection } from 'astro:content';
import { migrations, validateMigrations, resourcePath, base } from '../../lib/resource-migrations';

export const prerender = false;
Astro.response.headers.set('Cache-Control', 'no-store');
Astro.response.headers.set('X-Robots-Tag', 'noindex');

if (!['GET', 'HEAD'].includes(Astro.request.method)) {
  return new Response('Method not allowed', {
    status: 405, headers: { Allow: 'GET, HEAD', 'Cache-Control': 'no-store' },
  });
}

const resources = await getCollection('resources');
let lookup: Map<string, string>;
try {
  lookup = validateMigrations(migrations, new Set(resources.map(r => r.id)));
} catch {
  return new Response('Migration configuration unavailable', {
    status: 503, headers: { 'Cache-Control': 'no-store' },
  });
}
const alias = Astro.params.slug ?? '';
const target = lookup.get(alias);
if (target) {
  // All query parameters are intentionally dropped.
  // Explicit response preserves chosen test cache policy.
  return new Response(null, {
    status: 301,
    headers: { Location: resourcePath(target), 'Cache-Control': 'no-store' },
  });
}
Astro.response.status = 404;
const suggestions = [...resources].sort((a,b) =>
  a.data.title.localeCompare(b.data.title) || a.id.localeCompare(b.id)
).slice(0,3);
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="robots" content="noindex" />
  <title>Resource not found | Astro Tutor</title>
</head>
<body>
  <main class="recovery">
    <header>
      <h1>Resource not found</h1>
      <p>This old link is no longer available.</p>
    </header>
    <section class="browse">
      <h2>Find another guide</h2>
      <a href={base + '/resources/'}>Browse the resource library</a>
    </section>
    {suggestions.length > 0 && (
      <section class="suggestions">
        <h2>Suggested reading</h2>
        <ul>
          {suggestions.map(resource => (
            <li><a href={resourcePath(resource.id)}>{resource.data.title}</a></li>
          ))}
        </ul>
      </section>
    )}
  </main>
</body>
</html>
<style>
  .recovery {
    max-inline-size: 62rem;
    margin-inline: auto;
    padding: 1rem;
    display: grid;
    gap: 1rem;
    grid-template-areas: "header" "browse" "suggestions";
  }
  header { grid-area: header; }
  .browse { grid-area: browse; }
  .suggestions { grid-area: suggestions; }
  section { border: 1px solid currentColor; border-radius: .75rem; padding: 1rem; min-width: 0; overflow-wrap: anywhere; }
  a { display: inline-block; padding-block: .35rem; }
  a:focus-visible { outline: 3px solid currentColor; outline-offset: 3px; }
  @media (min-width: 48rem) {
    .recovery {
      grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
      grid-template-areas: "header header" "browse suggestions";
    }
  }
</style>
```

If you prefer Astro.redirect, use return Astro.redirect(resourcePath(target), 301) and verify headers on the actual adapter. This reference uses Response for explicit cache and status control. Remove the legacy paths from sitemap generation and keep canonical article links pointing to the new routes. Use the existing layout if it can preserve the error status. Suggested reading is a deterministic public fallback, not personalized matching.

## 3. Validate
Build, start the Node adapter output, and use (replace the host/alias with your actual setup):

```bash
curl -I http://localhost:4321/learn/intro-to-astro/
curl -IL http://localhost:4321/learn/intro-to-astro/
curl -I 'http://localhost:4321/learn/intro-to-astro/?next=https://example.com'
curl -i http://localhost:4321/learn/not-a-real-guide/
```

Check 301 / Location, final 200, no query-based redirect, and real 404. Test missing destination and duplicate manifest in development, restore afterwards. Check POST behavior and hosting-level slash redirects; choose the canonical slash format to avoid extra hops. Verify keyboard/zoom and no-JS recovery. Keep no-store for this teaching run; for confirmed production mappings decide a suitable cache policy with the hosting platform.

## Alternative
For a fixed list, use Astro config redirects or CDN redirect rules: simpler and potentially faster. Static hosting without an appropriate adapter may generate an HTML meta refresh rather than a true HTTP 301. Check the deployed response. A temporary 302 is appropriate while destinations are still being verified.
