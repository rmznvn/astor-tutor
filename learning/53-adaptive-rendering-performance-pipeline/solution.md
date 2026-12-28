# Reference solution — Adaptive Rendering & Performance Regression Pipeline

Continue the existing Astro project with Task 52's CMS collection and Node standalone adapter from Task 51. The reference uses the six local mock entries, no network credentials. Keep your installed versions pinned and reuse Task 19's test config where possible.

## 1. Install the integration

```bash
npx astro add react
npm install -D @playwright/test
npx playwright install chromium
```

Retain the Node adapter and other integrations. Commit package-lock.json in your implementation branch so CI can use npm ci.

## 2. Compact metrics — src/lib/editorial-metrics.ts

```ts
export type Metric = { id: string; title: string; words: number; characters: number };
export const LIMIT = 12;

export function makeMetrics(rows: { id: string; title: string; summary: string }[]): Metric[] {
  return [...rows].sort((a, b) => a.id < b.id ? -1 : a.id > b.id ? 1 : 0)
    .slice(0, LIMIT).map(row => ({
      id: row.id, title: row.title,
      words: row.summary.trim().split(/\s+/u).filter(Boolean).length,
      characters: Array.from(row.summary).length,
    }));
}
```

The word count is a whitespace-token estimate, not language-aware segmentation; the character count measures Unicode code points, not grapheme clusters. Label them honestly. Task 52 bounds text length and validates unique IDs. For multilingual editorial analytics use Intl.Segmenter and document your counting policy.

## 3. React enhancement — src/components/EditorialComparison.tsx

```tsx
import { useEffect, useState } from 'react';
import type { Metric } from '../lib/editorial-metrics';

type Mode = 'words' | 'characters';
export default function EditorialComparison({ rows }: { rows: Metric[] }) {
  const [ready, setReady] = useState(false);
  const [mode, setMode] = useState<Mode>('words');
  useEffect(() => setReady(true), []);
  const sorted = [...rows].sort((a, b) =>
    b[mode] - a[mode] || (a.id < b.id ? -1 : a.id > b.id ? 1 : 0));
  const max = Math.max(1, ...sorted.map(row => row[mode]));
  const label = mode === 'words' ? 'Estimated words' : 'Unicode code points';
  return (
    <section className="comparison" data-hydrated={String(ready)} aria-labelledby="comparison-heading">
      <h2 id="comparison-heading">Compare summaries</h2>
      <p>First {rows.length} resources by ID. The full inventory is above.</p>
      <label htmlFor="metric-mode">Metric </label>
      <select id="metric-mode" value={mode} disabled={!ready}
        onChange={event => setMode(event.target.value as Mode)}>
        <option value="words">Estimated words</option>
        <option value="characters">Unicode code points</option>
      </select>
      <p>{ready ? 'Select a metric to change the ranking.' : 'Interactive controls are available after loading; the ranking below is readable now.'}</p>
      <p role="status">{label} · {sorted.length} resources</p>
      <ol aria-label={label}>
        {sorted.map(row => (
          <li key={row.id}>
            <div className="rank-label"><strong>{row.title}</strong> <span>{row[mode]}</span></div>
            <div className="rank-track" aria-hidden="true">
              <span className="rank-bar" style={{ width: (row[mode] / max * 100) + '%' }} />
            </div>
          </li>
        ))}
      </ol>
    </section>
  );
}
```

This component can SSR with ready=false, so server/client markup initially agrees and controls cannot mislead readers without JavaScript. State changes are small and the bounded sort is cheap; no useMemo is needed. The existing static list remains the primary content.

## 4. Prerendered route — src/pages/editorial-insights.astro

```astro
---
import { getCollection } from 'astro:content';
import EditorialComparison from '../components/EditorialComparison';
import { makeMetrics } from '../lib/editorial-metrics';
export const prerender = true;
const entries = (await getCollection('cmsResources'))
  .sort((a,b) => a.id < b.id ? -1 : a.id > b.id ? 1 : 0);
const metrics = makeMetrics(entries.map(entry => ({
  id: entry.id, title: entry.data.title, summary: entry.data.summary,
})));
---
<html lang="en"><head>
  <meta charset="utf-8" /><meta name="viewport" content="width=device-width" />
  <title>Editorial insights</title>
</head><body><main class="insights">
  <h1>Editorial insights</h1>
  <p>{entries.length} published resources from the build snapshot.</p>
  <h2>Resource inventory</h2>
  {entries.length === 0 && <p>No published resources to compare.</p>}
  {entries.map(entry => (
    <article data-resource>
      <h3>{entry.data.title}</h3>
      <p>{entry.data.summary}</p>
      <details name="resource-metadata">
        <summary>Metadata for {entry.data.title}</summary>
        <p>Resource ID: {entry.id}. Updated <time datetime={entry.data.updatedAt}>{entry.data.updatedAt.slice(0,10)}</time>.</p>
      </details>
    </article>
  ))}
  {metrics.length > 0 && <EditorialComparison rows={metrics} client:visible />}
</main></body></html>
<style is:global>
  .insights { max-inline-size: 48rem; margin-inline: auto; padding: 1rem; overflow-wrap: anywhere; }
  .insights article { border-block-end: 1px solid #aaa; padding-block: 1.25rem; }
  .insights summary { cursor: pointer; padding-block: .5rem; }
  .insights :is(summary, select):focus-visible { outline: 3px solid #2458a5; outline-offset: 3px; }
  .insights .comparison { margin-block-start: 2rem; border: 1px solid #777; border-radius: .8rem; padding: 1rem; }
  .insights .comparison ol { padding-inline-start: 1.5rem; }
  .insights .rank-label { display: flex; flex-wrap: wrap; justify-content: space-between; gap: .5rem; }
  .insights .rank-track { background: #d6dce4; block-size: .5rem; margin-block: .25rem 1rem; }
  .insights .rank-bar { display: block; block-size: 100%; background: #2458a5; }
  .insights select { max-inline-size: 100%; min-block-size: 2.75rem; }
  @supports (interpolate-size: allow-keywords) and selector(details::details-content) and (transition-behavior: allow-discrete) {
    @media (prefers-reduced-motion: no-preference) {
      .insights details { interpolate-size: allow-keywords; }
      .insights details::details-content {
        block-size: 0;
        overflow: clip;
        transition: block-size 160ms ease, content-visibility 160ms allow-discrete;
      }
      .insights details[open]::details-content { block-size: auto; }
    }
  }
</style>
```

Merge your shared layout if it does not eagerly hydrate unrelated UI. The details name groups disclosures in supporting browsers; native independently open disclosures are an acceptable fallback. Only the small, user-triggered metadata box animates. The inventory has natural content height; do not insert artificial padding to pass a below-fold test.

## 5. Pure view-model test — tests/editorial-metrics.test.ts

```ts
import { test, expect } from 'vitest';
import { makeMetrics, LIMIT } from '../src/lib/editorial-metrics';
test('projection is deterministic, bounded, and omits content', () => {
  const rows = Array.from({length: 20}, (_, i) => ({
    id: String(i).padStart(2, '0'), title: 'Title', summary: 'Two words',
  })).reverse();
  const result = makeMetrics(rows);
  expect(result).toHaveLength(LIMIT);
  expect(result[0]).toEqual({ id: '00', title: 'Title', words: 2, characters: 9 });
  expect(result.at(-1)?.id).toBe('11');
  expect(makeMetrics([])).toEqual([]);
});
```

## 6. Production browser budget

Use a dedicated config rather than replacing earlier Playwright suites. playwright.performance.config.ts:

```ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  testDir: './tests/performance', workers: 1, retries: 0,
  use: { baseURL: 'http://127.0.0.1:4173', browserName: 'chromium',
    viewport: { width: 800, height: 500 }, trace: 'retain-on-failure' },
  webServer: {
    command: 'npm run preview -- --host 127.0.0.1 --port 4173',
    url: 'http://127.0.0.1:4173/editorial-insights/',
    reuseExistingServer: false,
  },
  reporter: [['list'], ['json', { outputFile: 'test-results/performance.json' }]],
});
```

If your adapter requires an explicit standalone server instead, use the equivalent command `HOST=127.0.0.1 PORT=4173 node dist/server/entry.mjs` from Task 51. Build first. The preview route must be served from the real production output, never the dev server.

tests/performance/editorial.spec.ts:

```ts
import { test, expect } from '@playwright/test';
const KiB = 1024;
const path = '/editorial-insights/';

async function decodedJs(page: import('@playwright/test').Page) {
  return page.evaluate(() => performance.getEntriesByType('resource')
    .map(entry => entry as PerformanceResourceTiming)
    .filter(entry => {
      const url = new URL(entry.name);
      return url.origin === location.origin && /\.(?:m?js)$/.test(url.pathname);
    }).reduce((sum, entry) => sum + entry.decodedBodySize, 0));
}

test('cold route defers hydration and obeys byte and stability budgets', async ({ page }, info) => {
  await page.addInitScript(() => {
    const shifts = { sum: 0, supported: PerformanceObserver.supportedEntryTypes.includes('layout-shift') };
    Object.assign(window, { __shifts: shifts });
    if (shifts.supported) {
      new PerformanceObserver(list => {
        for (const entry of list.getEntries()) {
          const shift = entry as PerformanceEntry & { hadRecentInput: boolean; value: number };
          if (!shift.hadRecentInput) shifts.sum += shift.value;
        }
      }).observe({ type: 'layout-shift', buffered: true });
    }
  });
  const response = await page.goto(path, { waitUntil: 'load' });
  expect(response?.status()).toBe(200);
  const htmlBytes = (await response!.body()).byteLength;
  await expect(page.locator('[data-resource]')).toHaveCount(6);
  const chart = page.locator('.comparison');
  const box = await chart.boundingBox();
  expect(box!.y).toBeGreaterThan(500);
  const coldMarker = await chart.getAttribute('data-hydrated');
  // Deliberate bounded observation window; don't use fixed sleeps to await positive hydration.
  await page.waitForTimeout(700);
  const initialHydrated = await chart.getAttribute('data-hydrated');
  const initialJs = await decodedJs(page);
  const initialShift = await page.evaluate(() =>
    (window as unknown as { __shifts: { sum: number; supported: boolean } }).__shifts);
  // Inspect the serialized boundary, not the full HTML (public summaries are legitimate HTML).
  const islandProps = await page.locator('astro-island').filter({ has: chart }).getAttribute('props');
  expect(islandProps).not.toBeNull();
  expect(islandProps).not.toMatch(/summary|CMS_TOKEN|progressOwner|confirmedAt/i);
  expect(new TextEncoder().encode(islandProps!).byteLength).toBeLessThanOrEqual(8 * KiB);
  await chart.scrollIntoViewIfNeeded();
  await expect(chart).toHaveAttribute('data-hydrated', 'true', { timeout: 10000 });
  const mode = page.getByLabel('Metric', { exact: true });
  await expect(mode).toBeEnabled();
  // Include hydration in the pre-input shift sum; scrolling itself is not a layout shift.
  const hydratedShift = await page.evaluate(() =>
    (window as unknown as { __shifts: { sum: number; supported: boolean } }).__shifts);
  await mode.focus();
  await mode.selectOption('characters');
  await expect(chart.getByRole('list', { name: 'Unicode code points' })).toBeVisible();
  await expect(chart.getByRole('status')).toContainText('Unicode code points');
  await expect(mode).toBeFocused();
  const totalJs = await decodedJs(page);
  const measurement = { viewport: '800x500', initialWindowMs: 700,
    htmlBytes, initialDecodedJsBytes: initialJs, totalDecodedJsBytes: totalJs,
    initialShift, hydratedShift, coldMarker, initialHydrated };
  await info.attach('measurements', { body: JSON.stringify(measurement, null, 2), contentType: 'application/json' });
  console.log(measurement);
  expect(coldMarker).toBe('false');
  expect(initialHydrated).toBe('false');
  expect(htmlBytes).toBeLessThanOrEqual(64 * KiB);
  expect(initialJs).toBeLessThanOrEqual(32 * KiB);
  expect(totalJs).toBeLessThanOrEqual(300 * KiB);
  if (hydratedShift.supported) expect(hydratedShift.sum).toBeLessThanOrEqual(.10);
});

test('no-JS inventory and native disclosure at narrow width', async ({ browser }) => {
  const context = await browser.newContext({ javaScriptEnabled: false,
    viewport: { width: 320, height: 640 }, reducedMotion: 'reduce' });
  try {
    const page = await context.newPage();
    await page.goto('http://127.0.0.1:4173' + path);
    await expect(page.locator('[data-resource]')).toHaveCount(6);
    await expect(page.getByLabel('Metric', { exact: true })).toBeDisabled();
    const summary = page.locator('summary').first();
    await summary.focus();
    await page.keyboard.press('Enter');
    await expect(page.locator('details').first()).toHaveAttribute('open', '');
    expect(await page.evaluate(() => document.documentElement.scrollWidth)).toBeLessThanOrEqual(320);
  } finally { await context.close(); }
});
```

The private marker check deliberately inspects serialized props rather than HTML. Astro's internal serialization format can change, so rely on the explicit DTO unit test as the primary boundary invariant and use the HTML attribute inspection as a regression smoke check. The narrow test uses Playwright evaluation only for layout inspection, not application JavaScript. The external JS measurement excludes inline scripts and non-JS resources, and the shift sum is not the standardized session-window CLS measurement.

## 7. CI workflow — .github/workflows/editorial-performance.yml

```yaml
name: Editorial rendering budget
on: [pull_request]
jobs:
  performance:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - name: Sync fixture and build production output
        run: |
          node scripts/mock-cms.mjs > /tmp/mock-cms.log 2>&1 &
          mock_pid=$!
          trap 'kill "$mock_pid" 2>/dev/null || true' EXIT
          curl --fail --retry 5 --retry-connrefused --retry-delay 1 http://127.0.0.1:8787/inventory > /dev/null
          CMS_URL=http://127.0.0.1:8787/inventory npm run build:cms
      - run: npx vitest run tests/editorial-metrics.test.ts
      - run: npx playwright test --config=playwright.performance.config.ts
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: editorial-performance-report
          path: test-results/
```

Use the repository's approved Actions versions/pinned SHAs and runner policies when adopting this workflow. Add test-results/ to .gitignore. The mock inventory is public, so no production CMS credentials are needed. Do not expose Task 51 data in published artifacts.

## 8. Verification and trade-offs

Build with the Task 52 fixture, run `npx vitest run tests/editorial-metrics.test.ts` and `npx playwright test --config=playwright.performance.config.ts`. Record actual values from the report. Temporarily change client:visible to client:load and confirm the initial hydration assertion fails. Temporarily enlarge the props and check the byte contract fails, then restore both changes. Try 320px with JS enabled, 200% zoom and reduced motion, use keyboard to change the select, and verify other routes. In an environment with ClientRouter, navigate away/back and verify island state/listeners are scoped correctly. For reduced-motion animation testing, check computed transition durations on supported Chromium.

The sample budgets are proposed thresholds, not measured results. Adjust only with documented measurements and design review. If a shared layout already ships enough JS to exceed initial budget, isolate or defer that behavior rather than excluding it from the test. The 700ms observation is a bounded smoke test, not proof of never-eager hydration under every condition; use a controlled browser and repeat on the CI runner.

## Alternative
A native select plus an Astro processed script could sort a small list without React. This would likely cut dependency bytes and be a sensible production choice for this limited interaction; compare measured values and keep the same no-JS baseline and CI contracts. React remains useful when the comparison evolves into several coordinated techniques. Do not choose client:only simply to hide server markup.

## Limits
Reference implementation is documentation; run all snippets against the versions in your project. CI gates catch controlled regressions, not field performance, actual assistive-technology behavior or every viewport. Add real-user measurement and browser coverage as the hub grows.
