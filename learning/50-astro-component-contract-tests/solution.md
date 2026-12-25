# Reference solution — Astro Component Contract Tests

Use the Astro version installed in your project and check the experimental Container API docs for that version. This sample is not locally executed. Keep earlier Vitest and Playwright settings.

## 1. Component src/components/ResourcePreview.astro

```astro
---
interface Props {
  id: string;
  title: string;
  description: string;
  difficulty?: 'Beginner' | 'Intermediate' | 'Advanced';
  featured?: boolean;
}
const { id, title, description, difficulty, featured = false } = Astro.props;
if (!/^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(id)) throw new Error('Invalid resource ID');
if (!title.trim()) throw new Error('Resource title is required');
const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
const href = base + '/resources/' + encodeURIComponent(id) + '/';
---
<article class:list={['resource-preview', { 'is-featured': featured }]}>
  <h2><a href={href}>{title}</a></h2>
  <p class="description">{description}</p>
  {difficulty && <p class="difficulty">Difficulty: {difficulty}</p>}
  <div class="meta">
    <slot name="meta"><span>Learning resource</span></slot>
  </div>
</article>

<style is:global>
  :where(.resource-preview) {
    border: 1px solid #9ca3af;
    border-radius: .75rem;
    padding: 1rem;
    min-inline-size: 0;
    overflow-wrap: anywhere;
    transition: border-color 160ms ease, box-shadow 160ms ease;
  }
  :where(.resource-preview h2) { margin-block-start: 0; font-size: 1.25rem; }
  :where(.resource-preview .meta) { font-size: .875rem; }
  .resource-preview.is-featured { border-color: #2458a5; }
  .resource-preview:focus-within { box-shadow: 0 0 0 2px #2458a5; }
  .resource-preview a:focus-visible { outline: 3px solid currentColor; outline-offset: 3px; }
  @media (prefers-reduced-motion: reduce) {
    .resource-preview { transition: none; }
  }
</style>
```

Global selectors are deliberately namespaced by the component class. That lets :where() retain its intended zero specificity without depending on Astro's scoped selector strategy. Use the featured style in a meaningful curated context, not every card. If heading hierarchy differs in another section, make heading level part of a future typed contract.

## 2. Test setup

```bash
npm install -D vitest cheerio
```

If Task 19 already installed Vitest, retain that version; ensure Cheerio is compatible with Node and the Astro version. Merge into existing vitest.config.ts:

```ts
import { getViteConfig } from 'astro/config';
export default getViteConfig({
  test: {
    environment: 'node',
    include: ['tests/**/*.test.{ts,js}'],
  },
});
```

Keep existing include patterns, aliases, and test options. Add an npm script such as "test:components": "vitest run tests/resource-preview.test.ts" without removing previous scripts.

## 3. tests/resource-preview.test.ts

```ts
import { describe, it, expect } from 'vitest';
import { experimental_AstroContainer as AstroContainer } from 'astro/container';
import { load } from 'cheerio';
import ResourcePreview from '../src/components/ResourcePreview.astro';

const sample = {
  id: 'astro-routing',
  title: 'Astro routing',
  description: 'Learn how file-based routing works.',
};

async function render(
  overrides: Record<string, unknown> = {},
  slots?: Record<string, string>,
) {
  const container = await AstroContainer.create();
  const html = await container.renderToString(ResourcePreview, {
    props: { ...sample, ...overrides }, slots,
  });
  return load(html);
}

describe('ResourcePreview contract', () => {
  it('renders semantic article, title and description', async () => {
    const $ = await render();
    expect($('article.resource-preview')).toHaveLength(1);
    expect($('article h2 a').text()).toBe(sample.title);
    expect($('article .description').text()).toBe(sample.description);
  });

  it('links to the canonical internal path', async () => {
    const $ = await render();
    const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
    expect($('article h2 a').attr('href')).toBe(base + '/resources/astro-routing/');
  });

  it('omits difficulty and renders meta fallback by default', async () => {
    const $ = await render();
    expect($('.difficulty')).toHaveLength(0);
    expect($('.meta').text().trim()).toBe('Learning resource');
  });

  it('shows the optional difficulty and featured class', async () => {
    const $ = await render({ difficulty: 'Advanced', featured: true });
    expect($('.difficulty').text().trim()).toBe('Difficulty: Advanced');
    expect($('article').hasClass('is-featured')).toBe(true);
  });

  it('accepts trusted named slot content', async () => {
    const $ = await render({}, { meta: '<span>7 min read</span>' });
    expect($('.meta').text().trim()).toBe('7 min read');
    expect($('.meta').text()).not.toContain('Learning resource');
  });

  it('escapes untrusted title and description text', async () => {
    const title = '<img src=x onerror=alert(1)>';
    const description = '<script>bad()</script>';
    const $ = await render({ title, description });
    expect($('article h2 a').text()).toBe(title);
    expect($('.description').text()).toBe(description);
    expect($('article img, article script')).toHaveLength(0);
  });

  it('rejects an unsafe path-like ID', async () => {
    await expect(render({ id: '../private' })).rejects.toThrow();
  });

  it('rejects a blank title', async () => {
    await expect(render({ title: '  ' })).rejects.toThrow();
  });
});
```

The named slot markup is an authored fixture, not raw user input. Tests intentionally pass malformed runtime props despite the compile-time contract. Check current Astro Container API options if your pinned version differs; it is experimental.

## 4. Use the card
In your existing src/pages/resources/index.astro, import ResourcePreview and render the existing collection. For example:

```astro
{resources.map(resource => (
  <ResourcePreview id={resource.id} title={resource.data.title}
    description={resource.data.description}>
    <span slot="meta">{resource.data.readingTime} min read</span>
  </ResourcePreview>
))}
```

Keep existing filters, navigation and other tasks; this is a card refactor, not a replacement for the resource archive. If your resource IDs are nested or do not match the slug contract, adapt validation and href construction together. If readingTime is missing, omit the slot.

## 5. Verification

```bash
npx vitest run tests/resource-preview.test.ts
npm run build
npm run preview
```

Deliberately remove a link, change its URL, or omit slot fallback in separate temporary edits and verify the corresponding tests fail. Restore each change. Inspect the integrated page with keyboard (Tab, Enter), mobile width, 200% zoom and reduced motion. Verify actual visible focus/contrast in the browser. Check no extra JS assets were introduced by this component. Tests do not verify CSS layout or guarantee full accessibility.

## Alternative
Use Playwright against a small existing demo route to test rendered markup and real keyboard/focus behavior together. It is slower but detects browser and integration failures. Keep pure utility tests separately. Use Container API for quick focused component contracts; if upgrading creates an experimental API compatibility issue, browser tests are a stable fallback.
