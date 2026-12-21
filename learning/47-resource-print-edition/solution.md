# Reference solution — Server-rendered Resource Print Edition

Continue the existing Astro app. Reference code is not locally build-tested.

Reuse your actual public collection name and draft predicate from earlier tasks; the example assumes resources with title and optional draft fields.

Create src/pages/print/index.astro:
```astro
---
import { getCollection } from 'astro:content';
const rows = (await getCollection('resources', ({data}) => !('draft' in data && data.draft === true))).sort((a,b)=>a.id.localeCompare(b.id));
const base = import.meta.env.BASE_URL.replace(/\/$/,'');
---
<html lang="en"><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width"/><title>Print library</title></head><body><main><h1>Print library</h1><ul>{rows.map(row=><li><a href={base+'/print/'+row.id.split('/').map(encodeURIComponent).join('/')+'/'}>{row.data.title}</a></li>)}</ul></main></body></html>
```
Create src/pages/print/[...id].astro:
```astro
---
import { getCollection, render, type CollectionEntry } from 'astro:content';
export async function getStaticPaths() {
  const rows = await getCollection('resources', ({data}) => !('draft' in data && data.draft === true));
  return rows.map(entry=>({params:{id:entry.id},props:{entry}}));
}
const {entry} = Astro.props as {entry:CollectionEntry<'resources'>};
const {Content} = await render(entry);
const index = import.meta.env.BASE_URL.replace(/\/$/,'')+'/print/';
---
<html lang="en"><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width"/><meta name="robots" content="noindex"/><title>{entry.data.title} — print</title></head><body>
<nav><a href={index}>Print library</a> <button type="button" id="print" hidden>Print article</button></nav>
<main><article><h1>{entry.data.title}</h1><Content /></article></main>
<script>
function setup() {
  const button = document.querySelector<HTMLButtonElement>('#print');
  if (button) { button.hidden=false; button.onclick=()=>window.print(); }
}
setup();
document.addEventListener('astro:page-load',setup);
</script>
<style is:global>
body { font:1rem/1.65 system-ui; }
main { max-width:70ch; margin:auto; padding:1rem; overflow-wrap:anywhere; }
img { max-width:100%; height:auto; }
button:focus-visible,a:focus-visible { outline:3px solid currentColor; }
@page { margin:18mm; }
@media print {
  nav { display:none; }
  body { color:#000; background:#fff; font:11pt/1.5 serif; }
  main { max-width:none; padding:0; }
  h1,h2,h3 { break-after:avoid; }
  figure { break-inside:avoid; }
  pre { white-space:pre-wrap; overflow-wrap:anywhere; }
  p { orphans:3; widows:3; }
}
</style></body></html>
```
Use the same publication predicate as the ordinary resource routes, including scheduled publication if applicable. Relative cross-document links in Markdown must be authored as site-root links respecting the configured base, or normalized in your existing remark pipeline; test them. Add a Print edition link to the library. Exclude print routes from the sitemap. Test build, two articles sharing a heading slug, drafts, print preview, long code blocks, keyboard and JS disabled. Alternative: print CSS on the original article route avoids duplicate pages but offers less control over the document shell.
