# Task 34 — Custom Client Directive & Study Timer

## Reference implementation
Install React support in the existing app with npx astro add react (skip if already configured). Create src/integrations/study-idle.ts:
```ts
import type { AstroIntegration } from 'astro';
export default function studyIdle(): AstroIntegration {
  return { name: 'study-idle', hooks: {
    'astro:config:setup': ({ addClientDirective }) => {
      addClientDirective({ name: 'study-idle', entrypoint: new URL('./study-idle-client.ts', import.meta.url) });
    }
  }};
}
```
Create src/integrations/study-idle-client.ts:
```ts
import type { ClientDirective } from 'astro';
const directive: ClientDirective = (load) => {
  const run = async () => { const hydrate = await load(); await hydrate(); };
  if ('requestIdleCallback' in window) window.requestIdleCallback(() => void run(), { timeout: 1500 });
  else setTimeout(() => void run(), 100);
};
export default directive;
```
Import studyIdle in astro.config.mjs and append studyIdle() to integrations. Add to src/env.d.ts:
```ts
declare namespace astroHTML.JSX {
  interface IntrinsicAttributes { 'client:study-idle'?: boolean; }
}
```
Create src/components/StudyTimer.tsx:
```tsx
import { useEffect, useRef, useState } from 'react';
import type { CSSProperties } from 'react';
const limit = 60000;
export default function StudyTimer() {
  const [ready,setReady] = useState(false);
  const [running,setRunning] = useState(false);
  const [elapsed,setElapsed] = useState(0);
  const base = useRef(0);
  const start = useRef(0);
  useEffect(() => { setReady(true); }, []);
  useEffect(() => {
    if (!running) return;
    const id = window.setInterval(() => {
      const next = Math.min(limit, base.current + performance.now() - start.current);
      setElapsed(next);
      if (next === limit) { base.current = limit; setRunning(false); }
    }, 200);
    return () => clearInterval(id);
  }, [running]);
  function toggle() {
    if (running) {
      base.current = Math.min(limit, base.current + performance.now() - start.current);
      setElapsed(base.current); setRunning(false);
    } else if (base.current < limit) { start.current = performance.now(); setRunning(true); }
  }
  function reset() { setRunning(false); base.current = 0; setElapsed(0); }
  return <section aria-label="Study timer">
    <div className="ring" aria-hidden="true" style={{'--angle': (elapsed/limit*360)+'deg'} as CSSProperties}/>
    <p>Elapsed: {Math.floor(elapsed/1000)} / 60 seconds</p>
    <button disabled={!ready || elapsed >= limit} onClick={toggle}>{running?'Pause':'Start'}</button>
    <button disabled={!ready} onClick={reset}>Reset</button>
    <p role="status">{!ready?'Preparing timer':elapsed>=limit?'Complete':running?'Running':'Paused or ready'}</p>
  </section>;
}
```
Create src/pages/study-timer.astro:
```astro
---
import StudyTimer from '../components/StudyTimer';
---
<main><h1>Study timer</h1><StudyTimer client:study-idle /></main>
<style is:global>
.ring { width: 7rem; aspect-ratio: 1; border-radius: 50%; background: conic-gradient(#26734d var(--angle), #bbb 0); }
button:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
</style>
```
The ring is decorative; the text provides equivalent information. No animation is required.

## Verification
Server markup is visible before hydration; controls are disabled until hydrated; pause/resume preserves elapsed time; reset works; timer stops at 60 seconds; no per-second screen reader announcements.
Run npm run build and npm run preview. These examples have not been locally build-tested.

## Alternative
Use built-in client:idle in production unless the custom directive has a distinct scheduling policy; this exercise teaches the integration API.
