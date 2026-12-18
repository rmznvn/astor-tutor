# Reference solution — Typed SVG Icon System & Navigation

This reference uses Astro's SVG import support (5.7+). Continue your existing project. It has not been locally build-tested. Keep prior layout and routes; adapt the link targets if your app uses different paths.

## 1. Create small trusted icons

`src/assets/icons/home.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
  <path d="M3 10.5 12 3l9 7.5V21h-6v-7H9v7H3z"/>
</svg>
```

`src/assets/icons/book.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
  <path d="M12 5c-3-2-6-2-9-1v15c3-1 6-1 9 1 3-2 6-2 9-1V4c-3-1-6-1-9 1zm0 0v15"/>
</svg>
```

`src/assets/icons/dashboard.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
  <rect x="3" y="3" width="7" height="7" rx="1"/>
  <rect x="14" y="3" width="7" height="7" rx="1"/>
  <rect x="3" y="14" width="7" height="7" rx="1"/>
  <rect x="14" y="14" width="7" height="7" rx="1"/>
</svg>
```

## 2. `src/lib/icons.ts`

```ts
import Home from '../assets/icons/home.svg';
import Book from '../assets/icons/book.svg';
import Dashboard from '../assets/icons/dashboard.svg';

export const icons = {
  home: Home,
  book: Book,
  dashboard: Dashboard,
};
export type IconName = keyof typeof icons;
```

## 3. `src/components/Icon.astro`

```astro
---
import { icons, type IconName } from '../lib/icons';
type Props = {
  name: IconName;
  size?: 16 | 20 | 24;
} & (
  | { decorative?: true; label?: never }
  | { decorative: false; label: string }
);
const { name, size = 20, decorative = true, label } = Astro.props;
const Glyph = icons[name];
if (!decorative && !label?.trim()) {
  throw new Error('Informative icons require a nonempty label');
}
---
<span class="icon" aria-hidden={decorative ? 'true' : undefined}
  role={decorative ? undefined : 'img'}
  aria-label={decorative ? undefined : label}>
  <Glyph width={size} height={size} aria-hidden="true" focusable="false" />
</span>
<style>
  .icon {
    display: inline-flex;
    flex: none;
    align-items: center;
    vertical-align: middle;
    line-height: 0;
  }
</style>
```

Example uses:

```astro
<a href="/resources/"><Icon name="book" /> Resource library</a>
<Icon name="dashboard" decorative={false} label="Dashboard overview" size={24} />
```

The latter is suitable for a standalone informative graphic; if it is inside a labeled action, make it decorative instead.

## 4. `src/components/PrimaryNavigation.astro`

```astro
---
import Icon from './Icon.astro';
import type { IconName } from '../lib/icons';

const entries = [
  { path: '/', label: 'Home', icon: 'home' },
  { path: '/resources/', label: 'Resources', icon: 'book' },
  { path: '/dashboard/', label: 'Dashboard', icon: 'dashboard' },
] satisfies { path: string; label: string; icon: IconName }[];

const normalized = (path: string) => path.replace(/\/+$/, '') || '/';
const base = import.meta.env.BASE_URL.replace(/\/+$/, '');
const current = normalized(Astro.url.pathname);
const hrefFor = (path: string) => base + path;
---
<nav aria-label="Primary navigation" class="primary-nav">
  <ul role="list">
    {entries.map(item => {
      const href = hrefFor(item.path);
      const active = normalized(href) === current;
      return (
        <li>
          <a href={href} aria-current={active ? 'page' : undefined}>
            <Icon name={item.icon} size={20} />
            <span>{item.label}</span>
          </a>
        </li>
      );
    })}
  </ul>
</nav>
<style>
  .primary-nav {
    --nav-fg: #24304a;
    --nav-brand: #16499d;
    --nav-bg: #ffffff;
    background: var(--nav-bg);
    color: var(--nav-fg);
  }
  ul {
    display: flex;
    flex-wrap: wrap;
    gap: .4rem;
    padding: .5rem;
    margin: 0;
    list-style: none;
  }
  a {
    display: inline-flex;
    align-items: center;
    gap: .5rem;
    padding: .5rem .75rem;
    min-block-size: 44px;
    box-sizing: border-box;
    color: var(--nav-fg);
    text-decoration: none;
    border-radius: .5rem;
  }
  a:hover, a[aria-current="page"] {
    color: var(--nav-brand);
    background-color: #e8effb;
    background-color: color-mix(in oklab, var(--nav-brand) 12%, var(--nav-bg));
  }
  a[aria-current="page"] {
    font-weight: 700;
    text-decoration: underline;
    text-underline-offset: .3em;
  }
  a:focus-visible {
    outline: 3px solid currentColor;
    outline-offset: 3px;
  }
  @media (forced-colors: active) {
    a[aria-current="page"] { outline: 1px solid LinkText; }
  }
</style>
```

## 5. Integration and verification
Import PrimaryNavigation in your existing BaseLayout (or the starter index.astro) and render it before main. Reuse it across public pages, avoiding a second primary navigation if one already exists. Supply localized routes/labels if using Task 40. Confirm /resources/ and /dashboard/ exist in your cumulative implementation; change entries to actual routes where necessary.

Run npm run build, npm run preview, and npx astro check (install @astrojs/check and TypeScript if not already present). Try an invalid icon name as a temporary negative type test; remove it afterward. Inspect generated HTML and network, compare icon/text color, test keyboard, forced-colors, narrow width, zoom, and disabling color-mix.

## Alternative
For a larger design system, use a curated build-time icon library or a trusted SVG sprite. Measure markup and caching tradeoffs. If an SVG must be loaded via img, provide the appropriate alt and use its own graphic colors; currentColor from the external document does not propagate in the same way. Avoid fetching an entire icon font for three small icons.
