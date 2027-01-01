# Reference solution — Dependency-aware Learning Paths

Continue the existing Astro project. All data in this exercise is public curriculum metadata; user checkbox state is an in-memory simulation.

## 1. Fixture — src/data/curriculum.json

```json
[
  {"id":"basics","title":"Astro basics","summary":"Learn the rendering model.","prerequisites":[]},
  {"id":"routing","title":"Routing","summary":"Build static routes.","prerequisites":["basics"]},
  {"id":"content","title":"Content Layer","summary":"Validate public content.","prerequisites":["basics"]},
  {"id":"archive","title":"Resource archive","summary":"Compose the content and routes.","prerequisites":["routing","content"]},
  {"id":"release","title":"Release checks","summary":"Verify generated routes.","prerequisites":["archive"]},
  {"id":"css","title":"CSS layout","summary":"Practice responsive design.","prerequisites":[]}
]
```

## 2. Graph — src/lib/curriculum.ts

```ts
export type Node = { id: string; prerequisites: string[] };
export type Positioned = Node & { level: number };
const compare = (a: string, b: string) => a < b ? -1 : a > b ? 1 : 0;

export function validateNodes(input: unknown): Node[] {
  if (!Array.isArray(input) || input.length > 2000) throw Error('Invalid curriculum size');
  const ids = new Set<string>();
  let edges = 0;
  const nodes = input.map((item: unknown) => {
    if (!item || typeof item !== 'object') throw Error('Invalid curriculum node');
    const { id, prerequisites } = item as Node;
    if (typeof id !== 'string' || id.length > 100 || !/^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(id) ||
        ids.has(id) || !Array.isArray(prerequisites) ||
        prerequisites.some(p => typeof p !== 'string' || p.length > 100) ||
        new Set(prerequisites).size !== prerequisites.length || prerequisites.includes(id))
      throw Error('Invalid or duplicate node / prerequisite: ' + String(id));
    ids.add(id); edges += prerequisites.length;
    return { id, prerequisites: [...prerequisites].sort(compare) };
  });
  if (edges > 20000) throw Error('Too many dependency edges');
  for (const node of nodes) for (const p of node.prerequisites)
    if (!ids.has(p)) throw Error('Missing prerequisite ' + p + ' for ' + node.id);
  return nodes.sort((a,b) => compare(a.id,b.id));
}

export function orderCurriculum(input: unknown): Positioned[] {
  const nodes = validateNodes(input);
  const byId = new Map(nodes.map(n => [n.id, n]));
  const indegree = new Map(nodes.map(n => [n.id, n.prerequisites.length]));
  const outgoing = new Map(nodes.map(n => [n.id, [] as string[]]));
  const levels = new Map(nodes.map(n => [n.id, 0]));
  for (const n of nodes) for (const p of n.prerequisites) outgoing.get(p)!.push(n.id);
  const queue = nodes.filter(n => n.prerequisites.length === 0).map(n => n.id);
  const result: Positioned[] = [];
  for (let head = 0; head < queue.length; head++) {
    const id = queue[head], level = levels.get(id)!;
    result.push({ ...byId.get(id)!, level });
    for (const child of outgoing.get(id)!) {
      levels.set(child, Math.max(levels.get(child)!, level + 1));
      const remaining = indegree.get(child)! - 1;
      indegree.set(child, remaining);
      if (!remaining) queue.push(child);
    }
  }
  if (result.length !== nodes.length) {
    // DFS follows dependent -> prerequisite for diagnostics.
    // The active stack identifies an actual cyclic path.
    const active = new Set<string>(), done = new Set<string>(), stack: string[] = [];
    const visit = (id: string): string[] | undefined => {
      if (active.has(id)) return [...stack.slice(stack.indexOf(id)), id];
      if (done.has(id)) return;
      active.add(id); stack.push(id);
      for (const p of byId.get(id)!.prerequisites) {
        const cycle = visit(p); if (cycle) return cycle;
      }
      stack.pop(); active.delete(id); done.add(id);
    };
    for (const node of nodes) {
      const cycle = visit(node.id);
      if (cycle) throw Error('Prerequisite cycle: ' + cycle.join(' -> '));
    }
    throw Error('Graph ordering failed');
  }
  // Levels are valid topological groups; sort for stable authored presentation.
  return result.sort((a,b) => a.level - b.level || compare(a.id,b.id));
}

export function deriveState(ordered: Positioned[], requested: Set<string>) {
  const completed = new Set<string>(), available = new Set<string>();
  for (const node of ordered) {
    if (!node.prerequisites.every(p => completed.has(p))) continue;
    if (requested.has(node.id)) completed.add(node.id);
    else available.add(node.id);
  }
  return { completed, available };
}
```

## 3. Collection — src/content.config.ts

Merge these imports and collection into your existing file.

```ts
import { defineCollection } from 'astro:content';
import { z } from 'astro/zod';
import { file } from 'astro/loaders';
import { orderCurriculum } from './lib/curriculum';

const curriculum = defineCollection({
  loader: file('src/data/curriculum.json', {
    parser: text => {
      const entries = JSON.parse(text);
      orderCurriculum(entries); // Reject duplicate IDs before keyed insertion.
      return entries;
    },
  }),
  schema: z.object({
    title: z.string().trim().min(1).max(180),
    summary: z.string().trim().min(1).max(600),
    prerequisites: z.array(z.string()),
  }),
});
export const collections = { curriculum }; // retain existing collections
```

## 4. Page — src/pages/learning-paths.astro

```astro
---
import { getCollection } from 'astro:content';
import { orderCurriculum } from '../lib/curriculum';
export const prerender = true;
const entries = await getCollection('curriculum');
const byId = new Map(entries.map(e => [e.id, e.data]));
const ordered = orderCurriculum(entries.map(e => ({ id: e.id, prerequisites: e.data.prerequisites })));
const levels = [...new Set(ordered.map(n => n.level))];
---
<html lang="en"><head><meta charset="utf-8" /><meta name="viewport" content="width=device-width" /><title>Learning paths</title></head>
<body><main><h1>Learning paths</h1>
<p>Try the completion simulator. Changes are not saved to your account.</p>
<path-simulator data-graph={JSON.stringify(ordered)}>
  <p role="status" data-status></p>
  {levels.map(level => <section>
    <h2>Level {level + 1}</h2>
    {ordered.filter(n => n.level === level).map(node => <article id={'node-' + node.id}>
      <div class="lesson">
        <h3>{byId.get(node.id)!.title}</h3>
        <p>{byId.get(node.id)!.summary}</p>
      </div>
      <div class="dependencies">
        <p>Prerequisites:
          {node.prerequisites.length === 0 ? ' None' : ''}
        </p>
        {node.prerequisites.length > 0 && <ul>{node.prerequisites.map(p =>
          <li><a href={'#node-' + p}>{byId.get(p)!.title}</a></li>)}</ul>}
        <div hidden data-control={node.id}>
          <label><input type="checkbox" disabled /> Mark complete</label>
          <p data-state></p>
        </div>
      </div>
    </article>)}
  </section>)}
  {entries.length === 0 && <p>No curriculum published.</p>}
</path-simulator>
<noscript>The complete prerequisite list is available above; the simulator needs JavaScript.</noscript>
</main></body></html>
<style>
  main { max-inline-size: 60rem; margin-inline: auto; padding: 1rem; overflow-wrap: anywhere; }
  article { display: grid; grid-template-columns: [lesson-start] minmax(0,1fr) [lesson-end];
    gap: 1rem; padding: 1rem; border: 1px solid #888; border-radius: .75rem; margin-block: .75rem; }
  .lesson,.dependencies { grid-column: lesson-start / lesson-end; min-inline-size: 0; }
  @media (min-width: 46rem) {
    article { grid-template-columns: [lesson-start] minmax(0, 3fr) [lesson-end dependency-start] minmax(0, 2fr) [dependency-end]; }
    .dependencies { grid-column: dependency-start / dependency-end; border-inline-start: 1px solid #aaa; padding-inline-start: 1rem; }
  }
  article:target { outline: 2px solid #2458a5; outline-offset: 2px; }
  :is(a,input):focus-visible { outline: 3px solid #2458a5; outline-offset: 3px; }
  label { display: inline-flex; align-items: center; gap: .5rem; min-block-size: 2.75rem; }
</style>
<script>
  import { deriveState, type Positioned } from '../lib/curriculum';
  class PathSimulator extends HTMLElement {
    connectedCallback() {
      if (this.controller) return;
      this.controller = new AbortController();
      const graph: Positioned[] = JSON.parse(this.dataset.graph!);
      const controls = new Map(Array.from(this.querySelectorAll<HTMLElement>('[data-control]')).map(el => [el.dataset.control!, el]));
      let requested = new Set<string>();
      const update = () => {
        const { completed, available } = deriveState(graph, requested);
        requested = completed; // Drop descendants whose prerequisites were removed.
        for (const node of graph) {
          const el = controls.get(node.id)!;
          const box = el.querySelector<HTMLInputElement>('input')!;
          box.checked = completed.has(node.id);
          box.disabled = !box.checked && !available.has(node.id);
          el.querySelector<HTMLElement>('[data-state]')!.textContent =
            box.checked ? 'Complete' : box.disabled ? 'Blocked by prerequisites' : 'Available';
          el.hidden = false;
        }
        this.querySelector<HTMLElement>('[data-status]')!.textContent =
          completed.size + ' complete; ' + available.size + ' available now.';
      };
      this.addEventListener('change', event => {
        const input = event.target;
        if (!(input instanceof HTMLInputElement) || input.type !== 'checkbox') return;
        const id = input.closest<HTMLElement>('[data-control]')?.dataset.control;
        if (!id || !controls.has(id)) return;
        if (input.checked) requested.add(id); else requested.delete(id);
        update();
      }, { signal: this.controller.signal });
      update();
    }
    private controller?: AbortController;
    disconnectedCallback() { this.controller?.abort(); this.controller = undefined; }
  }
  if (!customElements.get('path-simulator')) customElements.define('path-simulator', PathSimulator);
</script>
```

Use your existing layout if available. The serialized graph contains only IDs, levels and prerequisites; the public title and summary remain static HTML. The enhancer projects state without fetching private progress, and navigation resets this intentionally temporary simulator. For very large collections, paginate the rendered inventory while preserving prerequisite links; this example bounds the graph and uses simple level grouping.

## 5. Tests — tests/curriculum.test.ts

```ts
import { test, expect } from 'vitest';
import { orderCurriculum, deriveState } from '../src/lib/curriculum';
const node = (id: string, ...prerequisites: string[]) => ({ id, prerequisites });
const diamond = [node('a'),node('b','a'),node('c','a'),node('d','b','c'),node('e','d'),node('z')];
test('diamond ordering, levels, determinism and invalidation', () => {
  const sorted = orderCurriculum(diamond);
  expect(sorted).toEqual(orderCurriculum([...diamond].reverse()));
  expect(sorted.map(n => [n.id,n.level])).toEqual([['a',0],['z',0],['b',1],['c',1],['d',2],['e',3]]);
  expect(deriveState(sorted,new Set(['a','b'])).available.has('d')).toBe(false);
  expect(deriveState(sorted,new Set(['a','b','c'])).available.has('d')).toBe(true);
  expect([...deriveState(sorted,new Set(['a','b','c','d','e'])).completed]).toEqual(['a','b','c','d','e']);
  expect([...deriveState(sorted,new Set(['a','b','d','e'])).completed]).toEqual(['a','b']);
});
test('rejects malformed and disconnected cycle', () => {
  expect(() => orderCurriculum([node('a'),node('a')])).toThrow(/duplicate/);
  expect(() => orderCurriculum([node('a','missing')])).toThrow(/Missing/);
  expect(() => orderCurriculum([node('a','a')])).toThrow();
  expect(() => orderCurriculum([node('a','b','b'),node('b')])).toThrow();
  expect(() => orderCurriculum([node('a'),node('b','c'),node('c','b')])).toThrow(/b -> c -> b/);
});
test('1000-node deterministic chain', () => {
  const rows = Array.from({ length: 1000 }, (_,i) => node('n'+i, ...(i ? ['n'+(i-1)] : [])));
  const start = performance.now();
  const result = orderCurriculum(rows);
  console.log('graph ms:', performance.now()-start);
  expect(result.at(-1)?.level).toBe(999);
});
```

Run npx vitest run tests/curriculum.test.ts and npm run build. Temporarily edit the fixture to create an invalid reference and a cycle; verify build failure, then restore. Test no-JS links, checkbox focus, mobile and zoom, and verify that removing an ancestor clears transitive selections. Report actual graph timings for repeated runs (median/max) and device details.

## Alternative
An incremental graph library can simplify large authoring workflows, but a small pure TypeScript implementation is easily tested and minimizes client dependencies. For a strictly linear curriculum, a simple ordered list is sufficient; use directed dependencies only when parallel paths matter.
