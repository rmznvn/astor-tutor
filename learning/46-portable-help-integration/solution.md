# Reference solution — Portable Help Center Integration

Continue the existing Astro app. Reference code is not locally build-tested.

Create integrations/help/index.ts:
```ts
import type { AstroIntegration } from 'astro';
export default function helpCenter(path = 'help'): AstroIntegration {
  if (!/^[a-z][a-z0-9-]*$/.test(path)) throw new Error('Help path must be a single lowercase segment');
  return {
    name: 'local-help-center',
    hooks: {
      'astro:config:setup': ({ injectRoute }) => {
        injectRoute({ pattern: '/' + path, entrypoint: new URL('./Help.astro', import.meta.url) });
      }
    }
  };
}
```
Create integrations/help/Help.astro:
```astro
---
export const prerender = true;
const questions = [
  {q:'How do I find resources?',a:'Open the resource library and select a topic.'},
  {q:'Can I read offline?',a:'Save supported public articles using the offline reading pack.'},
  {q:'How do I change preferences?',a:'Open study preferences and submit the form.'}
];
const home = import.meta.env.BASE_URL;
---
<html lang="en"><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width"/><title>Help center</title></head><body>
<main><a href={home}>Home</a><h1>Help center</h1>
{questions.map(({q,a}) => <details><summary>{q}</summary><p>{a}</p></details>)}
</main></body></html>
<style>
main { max-inline-size:65ch; margin:auto; padding:1rem; font:1rem/1.6 system-ui; }
h1 { font-size:clamp(1.75rem,1.25rem + 2vw,3rem); }
details { border-block-end:1px solid currentColor; padding-block:1rem; }
summary { cursor:pointer; padding-block:.5rem; font-weight:600; }
summary:focus-visible,a:focus-visible { outline:3px solid currentColor; outline-offset:3px; }
</style>
```
In astro.config.mjs import helpCenter from './integrations/help/index.ts' and append helpCenter() to the existing integrations array. Ensure /help is unused first. Add a link to the existing navigation, respecting BASE_URL. Change helpCenter('support') and update the link to test configurability. Run build and preview; test invalid path, keyboard, zoom, and no JS. Alternative: a regular page is simpler for a single site; injectRoute pays off for portable features.
