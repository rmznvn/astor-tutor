# Reference solution — Internationalized Content Fallbacks

Continue the existing project. This solution assumes Task 10's routing configuration (en unprefixed, ru prefixed), a recent Astro Content Layer version, and a real `site` value for production. It is not locally build-tested. Merge new config into existing config, never replace your earlier collections, styles, or integrations.

## 1. Collection schema and fixtures

In `src/content.config.ts` add the following collection (merge it into the existing collections export). Current Astro versions expose z from astro/zod; if pinned to an earlier Astro version that exports z from astro:content, use that version's supported import.

```ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';
import { z } from 'astro/zod';

const localizedGuides = defineCollection({
  loader: glob({ base: './src/content/localized-guides', pattern: '**/*.md' }),
  schema: z.object({
    translationKey: z.string().regex(/^[a-z0-9]+(?:-[a-z0-9]+)*$/),
    locale: z.enum(['en', 'ru']),
    title: z.string().min(1),
  }),
});
export const collections = { localizedGuides };
// If resources etc. already exist, include them in this same export.
```

Create `src/content/localized-guides/en/routing.md`:

```md
---
translationKey: routing
locale: en
title: Astro routing
---
Pages in Astro are created from files in the pages directory.
Dynamic routes represent a set of related URLs.
```

Create `src/content/localized-guides/ru/routing.md`:

```md
---
translationKey: routing
locale: ru
title: Маршрутизация Astro
---
Страницы Astro создаются из файлов в каталоге pages.
Динамические маршруты описывают набор связанных URL.
```

Create `src/content/localized-guides/en/islands.md`:

```md
---
translationKey: islands
locale: en
title: Astro islands
---
Most of a page can be static HTML while interactive components
are hydrated independently.
```

If not configured, merge the following in `astro.config.mjs`:

```js
// Keep existing site, integrations and adapter.
i18n: {
  locales: ['en', 'ru'],
  defaultLocale: 'en',
  routing: { prefixDefaultLocale: false },
},
```

## 2. `src/lib/localized-guides.ts`

```ts
import { getCollection, type CollectionEntry } from 'astro:content';
export type Locale = 'en' | 'ru';
type Guide = CollectionEntry<'localizedGuides'>;
type Variants = Partial<Record<Locale, Guide>>;

export type LocalizedGuide = {
  key: string;
  requested: Locale;
  actual: Locale;
  entry: Guide;
  available: Locale[];
};

export async function guidePaths(requested: Locale) {
  const groups = new Map<string, Variants>();
  for (const entry of await getCollection('localizedGuides')) {
    const { translationKey: key, locale } = entry.data;
    const variants = groups.get(key) ?? {};
    if (variants[locale]) throw new Error('Duplicate translation: ' + key + '/' + locale);
    variants[locale] = entry;
    groups.set(key, variants);
  }
  return [...groups].map(([key, variants]) => {
    if (!variants.en) throw new Error('Missing English source: ' + key);
    const entry = variants[requested] ?? variants.en;
    const available = (['en', 'ru'] as const).filter(locale => Boolean(variants[locale]));
    const guide: LocalizedGuide = {
      key, requested, actual: entry.data.locale, entry, available,
    };
    return { params: { key }, props: { guide } };
  });
}
```

## 3. Shared document `src/components/LocalizedGuide.astro`

```astro
---
import { render } from 'astro:content';
import { getRelativeLocaleUrl } from 'astro:i18n';
import type { Locale, LocalizedGuide } from '../lib/localized-guides';
interface Props { guide: LocalizedGuide }
const { guide } = Astro.props;
const { key, requested, actual, available, entry } = guide;
const fallback = requested !== actual;
const { Content } = await render(entry);
const path = (lang: Locale) => getRelativeLocaleUrl(lang, 'guides/' + key);
const absolute = (lang: Locale) => new URL(path(lang), Astro.site ?? Astro.url).href;
const copy = {
  en: { home: 'Astro Tutor', label: 'Article language',
    fallback: 'A translation is not available. The English guide is shown.' },
  ru: { home: 'Astro Tutor', label: 'Язык статьи',
    fallback: 'Перевод пока недоступен. Показана английская версия.' },
}[requested];
---
<!doctype html>
<html lang={requested} dir="ltr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{entry.data.title} | Astro Tutor</title>
  {fallback ? <meta name="robots" content="noindex,follow" /> : (
    <>
      <link rel="canonical" href={absolute(requested)} />
      {available.map(lang => <link rel="alternate" hreflang={lang} href={absolute(lang)} />)}
    </>
  )}
</head>
<body>
  <main class="guide">
    <a href="/">{copy.home}</a>
    <nav aria-label={copy.label}>
      {(['en','ru'] as const).map(lang => (
        <a href={path(lang)} lang={lang}
          hreflang={available.includes(lang) ? lang : undefined}
          aria-current={lang === requested ? 'page' : undefined}>
          {lang === 'en' ? 'English' :
            available.includes('ru') ? 'Русский' : 'Русский (текст на английском)'}
        </a>
      ))}
    </nav>
    {fallback && <p class="notice">{copy.fallback}</p>}
    <article lang={actual} dir="ltr">
      <h1>{entry.data.title}</h1>
      <Content />
    </article>
  </main>
</body>
</html>
<style>
  .guide {
    max-inline-size: 46rem;
    margin-inline: auto;
    padding-inline: 1rem;
    padding-block: 1rem 3rem;
    font: 1rem/1.6 system-ui, sans-serif;
    overflow-wrap: anywhere;
  }
  nav {
    display: flex;
    flex-wrap: wrap;
    gap: .75rem;
    margin-block: 1.25rem;
  }
  nav a {
    padding-block: .6rem;
    padding-inline: .75rem;
    border-radius: .4rem;
  }
  a[aria-current="page"] {
    font-weight: 700;
    text-decoration-thickness: .18em;
  }
  a:focus-visible { outline: 3px solid currentColor; outline-offset: 3px; }
  .notice {
    color: #473508;
    background: #fff3cc;
    padding-block: .75rem;
    padding-inline: 1rem;
    border-inline-start: .25rem solid #946d00;
    margin-block: 1rem;
  }
</style>
```

If your site layout owns the head and document lang, pass these values to it and make the above a body component instead. Don't nest head/html tags or emit duplicate canonical metadata.

## 4. Static route wrappers

`src/pages/guides/[key].astro`:

```astro
---
import LocalizedGuide from '../../components/LocalizedGuide.astro';
import { guidePaths, type LocalizedGuide as Guide } from '../../lib/localized-guides';
export const prerender = true;
export async function getStaticPaths() { return guidePaths('en'); }
interface Props { guide: Guide }
const { guide } = Astro.props;
---
<LocalizedGuide guide={guide} />
```

`src/pages/ru/guides/[key].astro`:

```astro
---
import LocalizedGuide from '../../../components/LocalizedGuide.astro';
import { guidePaths, type LocalizedGuide as Guide } from '../../../lib/localized-guides';
export const prerender = true;
export async function getStaticPaths() { return guidePaths('ru'); }
interface Props { guide: Guide }
const { guide } = Astro.props;
---
<LocalizedGuide guide={guide} />
```

Link to /guides/routing/ from the existing dashboard or navigation. If Task 09 added @astrojs/sitemap, configure its filter to exclude fallback paths, keeping any existing exclusions. For this fixture add the condition below to its existing filter; remove the exclusion when the missing translation is published. In a larger project generate that exclusion list automatically (stretch goal).

```js
// In the existing sitemap integration options:
filter: page => new URL(page).pathname.replace(/\/$/, '') !== '/ru/guides/islands'
```

Configure your real deployment site origin rather than a localhost fallback for the absolute URLs.

## Alternative
Redirect missing translations to the English URL (with a notice on arrival if useful). That removes duplicate documents and reduces build output but loses the requested-locale URL. Another approach is request-time content fetching for frequently published translations; then caching and availability become significant costs.

## Verification
- Build and run the preview; open /guides/routing/, /ru/guides/routing/ and /ru/guides/islands/. Verify /ru/guides/does-not-exist/ returns 404.
- View page source: real routing variants have two reciprocal alternates; the fallback has noindex, not a Russian hreflang. Its article has lang=en, root lang=ru. Confirm sitemap excludes the fallback.
- Add Russian islands with the same stable key and rebuild (remove the fixture sitemap exclusion). Inspect the metadata again.
- Duplicate a key/locale and remove a required English source in separate negative tests; restore files afterward.
- Test links with JS disabled and keyboard only, 320px and 200% zoom. Temporarily test dir=rtl in devtools to verify the callout border moves to inline-start.
