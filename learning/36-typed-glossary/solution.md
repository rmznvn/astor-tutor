# Reference implementation

Merge this collection into your existing src/content.config.ts (create it if absent):
```ts
import { defineCollection, z } from 'astro:content';
import { glob } from 'astro/loaders';
const glossary = defineCollection({
  loader: glob({ pattern: '**/*.json', base: './src/data/glossary' }),
  schema: z.object({ term: z.string().min(1), definition: z.string().min(1) })
});
export const collections = { glossary }; // retain any existing collections
```
Create src/data/glossary/hydration.json:
```json
{"term":"Hydration","definition":"Attaching client-side behavior to server-rendered HTML."}
```
Create src/pages/glossary/[id].astro:
```astro
---
import { getCollection } from 'astro:content';
export async function getStaticPaths() {
  return (await getCollection('glossary')).map(entry => ({
    params: { id: entry.id }, props: { entry }
  }));
}
const { entry } = Astro.props;
---
<main><h1>{entry.data.term}</h1><p>{entry.data.definition}</p><a href="/glossary/">All terms</a></main>
<style>h1 { text-wrap: balance; }</style>
```
Create src/components/GlossaryTerm.astro:
```astro
---
interface Props { id: string; term: string; definition: string; instance: string }
const { id, term, definition, instance } = Astro.props;
const pop = 'term-' + instance;
---
<a href={'/glossary/' + encodeURIComponent(id) + '/'}>{term}</a>
<button type="button" popovertarget={pop} aria-label={'Define ' + term}>?</button>
<div id={pop} popover="auto" aria-label={term}>
  <p>{definition}</p><button popovertarget={pop} popovertargetaction="hide">Close</button>
</div>
<style>
button { min-inline-size: 44px; min-block-size: 44px; }
[popover] { max-inline-size: min(28rem, 90vw); padding: 1rem; }
[popover]::backdrop { background: transparent; }
@supports not selector(:popover-open) { button, [popover] { display: none; } }
</style>
```
Create src/pages/glossary/index.astro:
```astro
---
import { getCollection } from 'astro:content';
import GlossaryTerm from '../../components/GlossaryTerm.astro';
const entries = await getCollection('glossary');
---
<main><h1>Glossary</h1><ul>
{entries.map((entry,i) => <li><GlossaryTerm id={entry.id} instance={String(i)} {...entry.data} /></li>)}
</ul></main>
```
Wrap pages in your existing layout if present. Use flat JSON filenames for this route. Test keyboard opening, Escape, close, direct URL and disabled JavaScript.

## Alternative
Use details/summary for inline definitions when top-layer positioning is unnecessary.

## Verification
Run npm run build and npm run preview; check previous routes. Reference code is not locally build-tested.
