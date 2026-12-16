# Reference solution — Accessible Learning Dashboard

Read after attempting the exercise. Add the following files to the existing project. No extra npm package is needed. The fixture is deliberately independent of the resource schema: adapt lesson IDs to your real entries later. The reference is not locally build-tested.

## 1. `src/data/learning-progress.ts`

```ts
type Lesson = { id: string; title: string };
export type Track = { id: string; title: string; lessons: Lesson[] };

export const tracks: Track[] = [
  { id: 'basics', title: 'Astro fundamentals', lessons: [
    { id: 'routing', title: 'Routing' },
    { id: 'collections', title: 'Content collections' },
  ] },
  { id: 'ui', title: 'Interactive UI', lessons: [
    { id: 'islands', title: 'Islands' },
    { id: 'motion', title: 'Reduced motion' },
    { id: 'testing', title: 'UI testing' },
  ] },
  { id: 'advanced', title: 'Advanced topics', lessons: [] },
];
export const completedIds = ['routing', 'collections', 'islands'];

export function summarize(curriculum: Track[], snapshot: readonly string[]) {
  const done = new Set(snapshot);
  const seenTracks = new Set<string>();
  const seenLessons = new Set<string>();
  return curriculum.map(track => {
    if (seenTracks.has(track.id)) throw new Error('Duplicate track ID: ' + track.id);
    seenTracks.add(track.id);
    const lessons = track.lessons.map(lesson => {
      if (seenLessons.has(lesson.id)) throw new Error('Duplicate lesson ID: ' + lesson.id);
      seenLessons.add(lesson.id);
      return { ...lesson, completed: done.has(lesson.id) };
    });
    const total = lessons.length;
    const completed = lessons.filter(lesson => lesson.completed).length;
    return {
      ...track, lessons, total, completed,
      isComplete: total > 0 && completed === total,
    };
  });
}
export type TrackSummary = ReturnType<typeof summarize>[number];
```

## 2. `src/components/TrackProgress.astro`

```astro
---
import type { TrackSummary } from '../data/learning-progress';
interface Props { track: TrackSummary }
const { track } = Astro.props;
const heading = 'track-' + track.id;
---
<li data-track data-complete={String(track.isComplete)}
    class:list={['track-card', { 'is-complete': track.isComplete }]}>
  <h2 id={heading}>{track.title}</h2>
  {track.total > 0 ? (
    <>
      <p>{track.completed} of {track.total} lessons complete</p>
      <progress aria-labelledby={heading} value={track.completed} max={track.total}>
        {track.completed} / {track.total}
      </progress>
      <ul>
        {track.lessons.map(lesson => (
          <li>{lesson.title} — {lesson.completed ? 'Complete' : 'Not completed'}</li>
        ))}
      </ul>
    </>
  ) : <p>No lessons published yet.</p>}
</li>
```

## 3. `src/pages/dashboard.astro`

```astro
---
import TrackProgress from '../components/TrackProgress.astro';
import { tracks, completedIds, summarize } from '../data/learning-progress';
import '../styles/dashboard.css';
const summaries = summarize(tracks, completedIds);
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Learning dashboard | Astro Tutor</title>
</head>
<body>
  <main class="learning-dashboard">
    <a href="/">Astro Tutor</a>
    <h1>Learning dashboard</h1>
    <learning-dashboard>
      <label data-filter-control hidden>
        <input type="checkbox" data-filter /> Hide completed tracks
      </label>
      <p role="status" data-count>{summaries.length} tracks shown</p>
      <ul class="track-grid" role="list">
        {summaries.map(track => <TrackProgress track={track} />)}
      </ul>
    </learning-dashboard>
  </main>
</body>
</html>

<script>
  class LearningDashboard extends HTMLElement {
    private controller?: AbortController;
    connectedCallback() {
      this.controller?.abort();
      const input = this.querySelector<HTMLInputElement>('[data-filter]');
      const control = this.querySelector<HTMLElement>('[data-filter-control]');
      const output = this.querySelector<HTMLElement>('[data-count]');
      const cards = [...this.querySelectorAll<HTMLElement>('[data-track]')];
      if (!input || !control || !output) return;
      this.controller = new AbortController();
      const apply = () => {
        for (const card of cards) {
          card.hidden = input.checked && card.dataset.complete === 'true';
        }
        const visible = cards.filter(card => !card.hidden).length;
        output.textContent = visible === 0 ? 'No unfinished tracks.' :
          visible + (visible === 1 ? ' track shown' : ' tracks shown');
      };
      input.addEventListener('change', apply, { signal: this.controller.signal });
      // The control becomes available only when the handler exists.
      control.hidden = false;
      apply();
    }
    disconnectedCallback() {
      this.controller?.abort();
    }
  }
  if (!customElements.get('learning-dashboard')) {
    customElements.define('learning-dashboard', LearningDashboard);
  }
</script>
```

If a BaseLayout already exists, use its existing HTML document instead of nesting document tags. Add a link to this route in the current navigation. The custom element handles reconnects; no React island or manual page-load listener is needed.

## 4. `src/styles/dashboard.css`

```css
@layer dashboard-base, dashboard-components, dashboard-utilities;
@layer dashboard-base {
  .learning-dashboard {
    width: min(72rem, calc(100% - 2rem));
    margin: 2rem auto;
    color: #17213a;
    background: #fff;
    font: 1rem/1.5 system-ui, sans-serif;
    overflow-wrap: anywhere;
  }
  .learning-dashboard :focus-visible {
    outline: 3px solid #185abc;
    outline-offset: 3px;
  }
}
@layer dashboard-components {
  .learning-dashboard .track-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
    gap: 1rem;
    padding: 0;
    list-style: none;
  }
  .learning-dashboard .track-card {
    padding: 1rem;
    border: 1px solid #718096;
    border-radius: .75rem;
    min-width: 0;
    background: #f5f7fb;
  }
  .learning-dashboard progress {
    width: 100%;
    accent-color: #244eb0;
  }
  .learning-dashboard label {
    display: inline-flex;
    gap: .5rem;
    align-items: center;
    min-height: 44px;
  }
}
@layer dashboard-utilities {
  .learning-dashboard .is-complete {
    background: #e7f6ef;
    border-color: #23734d;
  }
}
/* Preserve hidden even when the component layer gives an element display. */
.learning-dashboard [hidden] { display: none !important; }
```

Inspect existing unlayered rules and scope or layer them if they override these styles. Don't use !important to resolve unrelated conflicts.

## Alternative
A server-rendered GET filter works without a browser script if the dashboard is on-demand; it introduces a request and URL state for a simple presentation preference. A React island would be appropriate if users can update several real-time progress fields, but a checkbox over server-rendered HTML warrants much less JS.

## Verification
- Run npm run build and npm run preview; open /dashboard/.
- Verify 2/2, 1/3 and 0/0; repeat with duplicated and unknown completed IDs.
- Toggle the checkbox using Space, including after navigating away and back. Disable JS and reload: all cards remain and the filter is hidden.
- Verify native progress accessible names; test 320px width and 200% zoom.
- Inspect Network for the small enhanced script, and confirm no framework runtime was added by this feature.
