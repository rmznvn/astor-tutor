# Reference solution — Release History with Page Partials

Continue Task 30; keep its releases collection (title, date, category). This replaces the release archive implementation rather than building a new app. Use the existing Node adapter from Task 37 and default static output with the two relevant routes opting out. This is a reference, not a locally executed build.

## 1. Fixtures and paging

If you only have two releases from Task 30, add three Markdown files to src/content/releases. For example, each file has frontmatter title/date/category (Feature or Fix) and one paragraph: “Faster previews” dated 2026-11-17 (Feature), “Improve heading links” dated 2026-11-15 (Fix), “Initial release” dated 2026-11-01 (Feature).

`src/lib/release-pages.ts`

```ts
import { getCollection, type CollectionEntry } from 'astro:content';
const PAGE_SIZE = 2;
const MAX_PAGE = 99999;
type Release = CollectionEntry<'releases'>;
type Result =
  | { ok: false; status: 400 | 404; message: string }
  | { ok: true; page: number; rows: Release[]; total: number; next: number | null; prev: number | null };

export function paginateReleases(entries: Release[], raw: string | null): Result {
  if (raw !== null && !/^[1-9][0-9]{0,4}$/.test(raw)) {
    return { ok: false, status: 400, message: 'Invalid page number.' };
  }
  const page = raw === null ? 1 : Number(raw);
  if (page > MAX_PAGE) return { ok: false, status: 400, message: 'Invalid page number.' };
  const sorted = [...entries].sort((a, b) =>
    b.data.date.getTime() - a.data.date.getTime() || a.id.localeCompare(b.id)
  );
  const pages = Math.max(1, Math.ceil(sorted.length / PAGE_SIZE));
  if (page > pages) return { ok: false, status: 404, message: 'Page not found.' };
  const start = (page - 1) * PAGE_SIZE;
  return { ok: true, page, rows: sorted.slice(start, start + PAGE_SIZE),
    total: sorted.length, next: page < pages ? page + 1 : null,
    prev: page > 1 ? page - 1 : null };
}
export async function releasesAt(raw: string | null) {
  return paginateReleases(await getCollection('releases'), raw);
}
export const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
export const pageHref = (page: number) => base + '/releases/?page=' + page;
export const fragmentHref = base + '/partials/releases/';
```

## 2. Markup shared by both routes

`src/components/ReleaseRows.astro`

```astro
---
import { render, type CollectionEntry } from 'astro:content';
interface Props { rows: CollectionEntry<'releases'>[] }
const records = await Promise.all(Astro.props.rows.map(async entry => ({
  entry, Content: (await render(entry)).Content,
})));
---
{records.map(({ entry, Content }) => (
  <li class="release-row" data-release-id={entry.id}>
    <h2 tabindex="-1">{entry.data.title}</h2>
    <p>
      <time datetime={entry.data.date.toISOString()}>
        {entry.data.date.toISOString().slice(0, 10)}
      </time>
      — {entry.data.category}
    </p>
    <details>
      <summary>Read update: {entry.data.title}</summary>
      <Content />
    </details>
  </li>
))}
```

Keep the Markdown content trusted and markup-only (no client scripts, islands or components whose styles are required). The fragment renders no scoped stylesheet.

## 3. `src/pages/partials/releases.astro`

```astro
---
import ReleaseRows from '../../components/ReleaseRows.astro';
import { releasesAt } from '../../lib/release-pages';

export const partial = true;
export const prerender = false;
Astro.response.headers.set('X-Robots-Tag', 'noindex');
Astro.response.headers.set('Cache-Control', 'no-store');
const result = await releasesAt(Astro.url.searchParams.get('page'));
if (!result.ok) {
  return new Response(result.message, {
    status: result.status,
    headers: { 'X-Robots-Tag': 'noindex', 'Cache-Control': 'no-store' },
  });
}
---
<div data-release-fragment={result.page} data-next-page={result.next ?? ''}>
  <ol data-fragment-rows><ReleaseRows rows={result.rows} /></ol>
</div>
```

## 4. Replace `src/pages/releases.astro`

```astro
---
import ReleaseRows from '../components/ReleaseRows.astro';
import { releasesAt, pageHref, fragmentHref } from '../lib/release-pages';
import '../styles/release-archive.css';
export const prerender = false;
const result = await releasesAt(Astro.url.searchParams.get('page'));
if (!result.ok) Astro.response.status = result.status;
Astro.response.headers.set('Cache-Control', 'no-store');
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Release history | Astro Tutor</title>
</head>
<body>
  <main class="release-archive">
    <h1>Release history</h1>
    {!result.ok ? (
      <><p>{result.message}</p><a href={pageHref(1)}>Back to first page</a></>
    ) : (
      <release-loader data-fragment-url={fragmentHref}>
        {result.prev !== null && <a href={pageHref(result.prev)}>Newer releases</a>}
        {result.rows.length === 0 && <p>No releases published yet.</p>}
        <ol data-list aria-busy="false" role="list"><ReleaseRows rows={result.rows} /></ol>
        <p data-status role="status">{result.rows.length} releases shown on this page.</p>
        {result.next !== null && (
          <>
            <a data-next data-page={result.next} href={pageHref(result.next)}>Load older releases</a>
            <a data-fallback href={pageHref(result.next)} hidden>Open next page instead</a>
          </>
        )}
      </release-loader>
    )}
  </main>
</body>
</html>

<script>
  class ReleaseLoader extends HTMLElement {
    private lifecycle?: AbortController;
    private request?: AbortController;
    private busy = false;

    connectedCallback() {
      this.lifecycle?.abort();
      this.lifecycle = new AbortController();
      this.addEventListener('click', this.onClick, { signal: this.lifecycle.signal });
    }
    disconnectedCallback() {
      this.lifecycle?.abort();
      this.request?.abort();
    }
    private onClick = async (event: MouseEvent) => {
      const link = event.target instanceof Element
        ? event.target.closest<HTMLAnchorElement>('[data-next]') : null;
      if (!link || event.defaultPrevented || event.button !== 0 ||
          event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
      const list = this.querySelector<HTMLOListElement>('[data-list]');
      const status = this.querySelector<HTMLElement>('[data-status]');
      const fallback = this.querySelector<HTMLAnchorElement>('[data-fallback]');
      const endpoint = this.dataset.fragmentUrl;
      if (!list || !status || !fallback || !endpoint) return;

      event.preventDefault();
      if (this.busy) return;
      this.busy = true;
      const page = Number(link.dataset.page);
      const controller = new AbortController();
      this.request = controller;
      const timer = window.setTimeout(() => controller.abort(), 8000);
      fallback.hidden = true;
      link.setAttribute('aria-disabled', 'true');
      list.setAttribute('aria-busy', 'true');
      status.textContent = 'Loading older releases…';

      try {
        const url = new URL(endpoint, location.origin);
        url.searchParams.set('page', String(page));
        const res = await fetch(url, { signal: controller.signal, redirect: 'error' });
        if (!res.ok || !res.headers.get('content-type')?.includes('text/html')) {
          throw new Error('Unexpected response');
        }
        const doc = new DOMParser().parseFromString(await res.text(), 'text/html');
        const fragment = doc.querySelector<HTMLElement>('[data-release-fragment]');
        const rawRows = fragment?.querySelector('[data-fragment-rows]');
        if (!fragment || fragment.dataset.releaseFragment !== String(page) || !rawRows) {
          throw new Error('Invalid fragment');
        }
        const next = fragment.dataset.nextPage;
        if (next !== '' && next !== String(page + 1)) throw new Error('Invalid next page');

        const seen = new Set([...list.querySelectorAll<HTMLElement>('[data-release-id]')]
          .map(row => row.dataset.releaseId));
        const rows = [...rawRows.children];
        if (!rows.length) throw new Error('Empty batch');
        for (const row of rows) {
          const id = (row as HTMLElement).dataset.releaseId;
          if (row.tagName !== 'LI' || !id || seen.has(id)) throw new Error('Invalid row');
          seen.add(id);
        }
        if (controller.signal.aborted || !this.isConnected) return;

        const inserted = rows.map(row => document.importNode(row, true));
        const moveFocus = document.activeElement === link;
        list.append(...inserted);
        if (moveFocus) inserted[0].querySelector<HTMLElement>('h2')?.focus();
        if (next === '') {
          link.hidden = true;
          status.textContent = 'Loaded ' + rows.length + ' releases. End of history.';
        } else {
          const fullPage = new URL(link.href);
          fullPage.searchParams.set('page', next!);
          link.href = fullPage.href;
          link.dataset.page = next;
          fallback.href = fullPage.href;
          status.textContent = 'Loaded ' + rows.length + ' more releases.';
        }
      } catch {
        if (this.isConnected) {
          status.textContent = 'Could not load older releases. Retry or open the next page.';
          fallback.hidden = false;
        }
      } finally {
        clearTimeout(timer);
        this.busy = false;
        list.setAttribute('aria-busy', 'false');
        link.removeAttribute('aria-disabled');
      }
    };
  }
  if (!customElements.get('release-loader')) customElements.define('release-loader', ReleaseLoader);
</script>
```

The page is not a permanent archive of the appended URL state: refresh returns to the original page in the address bar. Previous and modifier-click navigation are normal links. If your BaseLayout already owns the document, reuse it. Keep the script and status outside any repeated release item.

## 5. `src/styles/release-archive.css` (loaded by the full page)

```css
.release-archive {
  max-inline-size: 52rem;
  margin-inline: auto;
  padding: 1rem;
  font: 1rem/1.6 system-ui, sans-serif;
  overflow-wrap: anywhere;
}
.release-archive ol {
  margin: 1.5rem 0;
  padding: 0;
  list-style: none;
}
.release-archive .release-row {
  border-inline-start: 2px solid currentColor;
  padding: 1rem;
  margin-block-end: 1rem;
}
.release-archive .release-row h2 { margin: 0; }
.release-archive :is(a, summary, h2):focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}
.release-archive [aria-disabled="true"] { cursor: progress; }
.release-archive [hidden] { display: none !important; }
@scope (.release-archive) {
  .release-row {
    position: relative;
  }
  .release-row::before {
    content: "";
    position: absolute;
    inset-inline-start: -.35rem;
    inset-block-start: 1.6rem;
    inline-size: .6rem;
    block-size: .6rem;
    border-radius: 50%;
    background: currentColor;
  }
}
```

Essential styling works without @scope; the timeline marker is decorative. Add a sitemap filter excluding /partials/releases/ (and other partial routes) if using Task 09. If the offline worker from Task 29 is installed, keep its allowlist limited to public article URLs, not fragments.

## Verification
Build and preview using your configured adapter. Request the partial directly and inspect the response status and absence of the document shell. With five entries test /releases/?page=1 through 3, 0, 2.5 and 4. On page 1 click twice quickly under network throttling; exactly one batch should append. Simulate an unavailable endpoint, restore it, and retry. Disable JS and follow next/previous. Keyboard-focus the next link and test focus after append, after the final batch, and after moving focus away during a delayed response. Compare the full-page and partial markup, inspect network size, check mobile and reduced motion (no animation necessary).

## Alternative
A library such as htmx can handle fragment fetching and swapping declaratively, including request synchronization and lifecycle events. JSON plus a React island is reasonable if the browser owns complex interactive state, but it duplicates the server template for this particular list. A static paginated page is still the simplest choice where seamless loading is not valuable.
