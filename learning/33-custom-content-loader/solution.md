# Task 33 — Custom Content Loader for a Tool Directory

## Reference implementation
Create src/data/tools.json:
```json
[{"id":"astro","title":"Astro","url":"https://astro.build","notes":"Static-first framework"},{"id":"mdn","title":"MDN","url":"https://developer.mozilla.org","notes":"Web platform reference"}]
```
Create src/loaders/tools.ts:
```ts
import type { Loader } from 'astro/loaders';
import { readFile } from 'node:fs/promises';
import { z } from 'astro/zod';
export const toolSchema = z.object({
  id: z.string().regex(/^[a-z0-9-]+$/),
  title: z.string().min(1),
  url: z.string().url().refine(v => /^https?:\/\//i.test(v)),
  notes: z.string()
});
export function toolsLoader(): Loader {
  return {
    name: 'tools-directory',
    async load({ store, parseData, generateDigest }) {
      const raw = JSON.parse(await readFile(new URL('../data/tools.json', import.meta.url), 'utf8'));
      const rows = z.array(toolSchema).parse(raw);
      if (new Set(rows.map(r => r.id)).size !== rows.length) throw new Error('Duplicate tool ID');
      const entries = await Promise.all(rows.map(async row => {
        const data = await parseData({ id: row.id, data: row });
        return { id: row.id, data, digest: generateDigest(data) };
      }));
      store.clear();
      for (const entry of entries) store.set(entry);
    }
  };
}
```
In src/content.config.ts add these imports and collection, preserving existing exports:
```ts
import { toolsLoader, toolSchema } from './loaders/tools';
const tools = defineCollection({ loader: toolsLoader(), schema: toolSchema });
// Include tools in the existing exported collections object.
```
Create src/pages/tools.astro:
```astro
---
import { getCollection } from 'astro:content';
const tools = (await getCollection('tools')).sort((a,b) => a.data.title.localeCompare(b.data.title));
---
<main><h1>Tool directory</h1>
<ul class="directory">
{tools.map(({data}) => <li><a href={data.url}>{data.title}</a><details><summary>Notes</summary><p>{data.notes}</p></details></li>)}
</ul></main>
<style>
.directory { columns: 16rem; column-gap: 2rem; padding-inline-start: 1.5rem; }
li { break-inside: avoid; padding: 1rem; margin-block-end: 1rem; border: 1px solid currentColor; }
summary { cursor: pointer; }
:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
</style>
```
The local feed is read at build time; restart dev after changing it (this loader does not implement file watching). Wrap the page in your existing layout if available.

## Verification
Duplicate IDs and malformed URLs fail the build; removing a record removes its entry on rebuild; notes open by keyboard; no hydration is shipped.
Run npm run build and npm run preview. These examples have not been locally build-tested.

## Alternative
Use the built-in file loader for simple JSON arrays; a custom loader is justified when normalization or multiple sources are needed.
