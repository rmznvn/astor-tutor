# Reference solution — Component Pattern Catalog with Glob Imports

Continue the existing Astro app. Reference code is not locally build-tested.

Create src/patterns/Notice.astro:
```astro
---

---
<p style="border-inline-start:4px solid currentColor;padding:1rem">Your reading list is ready.</p>
```
Create src/patterns/Disclosure.astro:
```astro
---

---
<details><summary>Example details</summary><p>Extra information.</p></details>
```
Create Notice.json and Disclosure.json beside the components, containing respectively {"title":"Notice","notes":"Use for nonurgent information."} and {"title":"Disclosure","notes":"Use for optional details."}.

Create src/pages/patterns.astro:
```astro
---
import type { AstroInstance } from 'astro';
const modules = import.meta.glob<AstroInstance>('../patterns/*.astro', { eager: true });
const metadata = import.meta.glob<{default: {title:string;notes:string}}>('../patterns/*.json', { eager: true });
const rows = Object.entries(modules).map(([path, mod]) => {
  const meta = metadata[path.replace(/\.astro$/, '.json')]?.default;
  if (!meta || typeof meta.title !== 'string' || !meta.title.trim() || typeof meta.notes !== 'string') throw new Error('Invalid pattern metadata: ' + path);
  return { path, meta, Preview: mod.default };
}).sort((a,b) => a.meta.title.localeCompare(b.meta.title));
---
<html lang="en"><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width"/><title>UI patterns</title></head><body>
<main><h1>UI patterns</h1><div class="catalog">
{rows.map(({meta, Preview}) => <article><h2>{meta.title}</h2><div><Preview /></div><details><summary>Usage notes</summary><p>{meta.notes}</p></details></article>)}
</div></main></body></html>
<style>
.catalog { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,18rem),1fr)); gap:1rem; }
article { display:grid; gap:1rem; padding:1rem; border:1px solid currentColor; min-width:0; overflow-wrap:anywhere; }
@supports (grid-template-rows:subgrid) { article { grid-row:span 3; grid-template-rows:subgrid; } }
summary:focus-visible { outline:3px solid currentColor; outline-offset:3px; }
</style>
```
Reuse your existing layout in place of the document shell and add a navigation link using BASE_URL. Run astro check and npm run build; test with JS disabled. Alternative: explicit imports for a small fixed catalog; collections for editorial documentation.
