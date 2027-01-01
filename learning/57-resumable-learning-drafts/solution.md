# Reference solution — Resumable Learning Drafts

Add to the same project. Use the existing resource IDs where possible; the two fixtures below make the route runnable in the starter. Install `npm install idb` and `npm install -D vitest fake-indexeddb` (reuse Task 19 setup).

## 1. Storage — src/lib/drafts.ts

```ts
import { openDB, type DBSchema, type IDBPDatabase } from 'idb';

export const MAX_TEXT = 20000;
export type Draft = { id: string; text: string; revision: number; updatedAt: number };
interface DraftDB extends DBSchema {
  drafts: { key: string; value: Draft };
}

function validText(text: unknown): text is string {
  return typeof text === 'string' && text.length <= MAX_TEXT;
}
export function validDraft(value: unknown, id: string): value is Draft {
  if (!value || typeof value !== 'object') return false;
  const d = value as Draft;
  return d.id === id && validText(d.text) && Number.isSafeInteger(d.revision) &&
    d.revision >= 1 && Number.isFinite(d.updatedAt) && d.updatedAt >= 0;
}

export function openDrafts(onBlocked = () => {}, onVersionChange = () => {}) {
  let connection: IDBPDatabase<DraftDB> | undefined;
  return openDB<DraftDB>('knowledge-drafts', 2, {
    upgrade(db, old, _next, tx) {
      if (old === 0) { db.createObjectStore('drafts', { keyPath: 'id' }); return; }
      if (old === 1) {
        void tx.done.catch(() => {});
        // Keep the upgrade transaction active using only IDB operations.
        void (async () => {
          try {
            let cursor = await tx.objectStore('drafts').openCursor();
            while (cursor) {
              const legacy = cursor.value as unknown as { id: unknown; text: unknown };
              if (typeof legacy.id !== 'string' || legacy.id !== cursor.primaryKey ||
                  !validText(legacy.text)) throw Error('Invalid legacy draft');
              await cursor.update({ id: legacy.id, text: legacy.text, revision: 1, updatedAt: 0 });
              cursor = await cursor.continue();
            }
          } catch { try { tx.abort(); } catch { /* already aborted */ } }
        })();
      }
    },
    blocked() { onBlocked(); },
    blocking() { connection?.close(); onVersionChange(); },
    terminated() { onVersionChange(); },
  }).then(db => { connection = db; return db; });
}

export async function readDraft(db: IDBPDatabase<DraftDB>, id: string) {
  const value = await db.get('drafts', id);
  if (value !== undefined && !validDraft(value, id)) throw Error('Invalid stored draft');
  return value ?? { id, text: '', revision: 0, updatedAt: 0 };
}

export async function writeDraft(db: IDBPDatabase<DraftDB>, id: string, text: string, expected: number) {
  if (!validText(text) || !Number.isSafeInteger(expected) || expected < 0 ||
      expected >= Number.MAX_SAFE_INTEGER) throw Error('Invalid draft write');
  const tx = db.transaction('drafts', 'readwrite');
  try {
    const previous = await tx.store.get(id);
    if (previous !== undefined && !validDraft(previous, id)) throw Error('Invalid stored draft');
    if ((previous?.revision ?? 0) !== expected) {
      await tx.done;
      return { ok: false as const };
    }
    const next = { id, text, revision: expected + 1, updatedAt: Date.now() };
    await tx.store.put(next);
    await tx.done;
    return { ok: true as const, value: next };
  } catch (error) {
    try { tx.abort(); } catch { /* already closed */ }
    await tx.done.catch(() => {});
    throw error;
  }
}
```

The old format is deliberately explicit. A v1 database with another store/keyPath is a separate migration contract; do not erase it. Invalid records cause a visible failure and can be recovered by exporting them with a diagnostic tool, not by silently replacing them.

## 2. Static route — src/pages/exercises/[id]/draft.astro

```astro
---
export function getStaticPaths() {
  // Replace with existing validated stable resource IDs.
  return ['astro-routing', 'content-layer'].map(id => ({ params: { id } }));
}
const { id } = Astro.params;
---
<html lang="en"><head><meta charset="utf-8" /><meta name="viewport" content="width=device-width" />
<title>Draft notes</title></head><body><main>
<h1>Draft notes: {id}</h1>
<p>Notes stay in this browser, not in your account. Copy important work elsewhere.</p>
<draft-editor data-id={id}>
  <label for="notes">Exercise notes</label>
  <textarea id="notes" maxlength="20000" rows="12" disabled></textarea>
  <div class="actions">
    <button data-save type="button" disabled>Save</button>
    <span class="marker" aria-hidden="true">●</span>
    <button data-reload type="button" hidden>Reload saved copy</button>
  </div>
  <p role="status" data-status>Opening local storage…</p>
  <noscript>Local autosave needs JavaScript. Use a separate text editor instead.</noscript>
</draft-editor>
</main></body></html>
<style>
  main { max-inline-size: 44rem; margin-inline: auto; padding: 1rem; }
  draft-editor, label, textarea { display: block; }
  textarea { box-sizing: border-box; inline-size: 100%; font: inherit; }
  .actions { position: relative; display: flex; align-items: center; gap: .75rem; flex-wrap: wrap; margin-block: 1rem; }
  button { min-block-size: 2.75rem; }
  :is(button, textarea):focus-visible { outline: 3px solid #2458a5; outline-offset: 3px; }
  .marker { color: #4b5563; }
  draft-editor[data-state="saved"] .marker { color: #137333; }
  draft-editor[data-state="error"] .marker { color: #b42318; }
  @supports (anchor-name: --save) and (position-anchor: --save) and (top: anchor(top)) {
    @media (min-width: 36rem) {
      [data-save] { anchor-name: --save; padding-inline-end: 2rem; }
      .marker { position: absolute; position-anchor: --save; top: anchor(top); left: anchor(right); transform: translate(-130%, 20%); pointer-events: none; }
    }
  }
</style>
<script>
  import { openDrafts, readDraft, writeDraft } from '../../../lib/drafts';

  class DraftEditor extends HTMLElement {
    connectedCallback() {
      if (this.dataset.initialized) return;
      this.dataset.initialized = 'true';
      const id = this.dataset.id!;
      const area = this.querySelector<HTMLTextAreaElement>('textarea')!;
      const save = this.querySelector<HTMLButtonElement>('[data-save]')!;
      const reload = this.querySelector<HTMLButtonElement>('[data-reload]')!;
      const status = this.querySelector<HTMLElement>('[data-status]')!;
      const listeners = new AbortController();
      let db: Awaited<ReturnType<typeof openDrafts>> | undefined;
      let revision = 0, confirmed = '', timer = 0;
      let busy = false, paused = false, disposed = false, ready = false;
      const dirty = () => area.value !== confirmed;
      const tell = (message: string, state = '') => {
        status.textContent = message; this.dataset.state = state;
      };
      const warn = (event: BeforeUnloadEvent) => {
        if (dirty() || busy) { event.preventDefault(); event.returnValue = ''; }
      };
      // Deliberately install only while needed (BFCache friendliness).
      const watch = () => {
        window.removeEventListener('beforeunload', warn);
        if (dirty() || busy) window.addEventListener('beforeunload', warn);
      };
      const schedule = () => {
        window.clearTimeout(timer);
        if (ready && !paused) timer = window.setTimeout(() => void flush(), 350);
        watch();
      };
      const flush = async () => {
        if (!db || !ready || busy || paused || !dirty() || disposed) return;
        window.clearTimeout(timer);
        busy = true; watch();
        const text = area.value;
        tell('Saving…');
        try {
          const result = await writeDraft(db, id, text, revision);
          if (!result.ok) {
            paused = true; reload.hidden = false;
            if (document.activeElement === save) reload.focus();
            save.disabled = true;
            tell('Another tab saved a newer draft. Copy your text before reloading the saved copy.', 'error');
          } else {
            revision = result.value.revision; confirmed = text;
            tell(dirty() ? 'Unsaved changes' : 'Saved locally', dirty() ? '' : 'saved');
          }
        } catch {
          paused = true;
          tell('Not saved. Copy your text or press Save to retry.', 'error');
        } finally {
          busy = false; watch();
          if (!disposed && !paused && dirty()) schedule();
          if (disposed) { db?.close(); window.removeEventListener('beforeunload', warn); }
        }
      };
      const load = async () => {
        if (!db || busy) return;
        try {
          const current = await readDraft(db, id);
          if (disposed) return;
          revision = current.revision; confirmed = current.text;
          area.value = confirmed; area.disabled = false; save.disabled = false;
          paused = false; ready = true; reload.hidden = true; watch();
          tell('Ready. Drafts save locally.', 'saved');
        } catch {
          if (disposed) return;
          area.disabled = false; save.disabled = true; paused = true;
          tell('Stored draft could not be read. Copy new notes manually; existing data was not overwritten.', 'error');
        }
      };
      area.addEventListener('input', () => {
        if (!paused && !busy) tell('Unsaved changes');
        schedule();
      }, { signal: listeners.signal });
      save.addEventListener('click', () => {
        if (!reload.hidden) return;
        paused = false; void flush();
      }, { signal: listeners.signal });
      reload.addEventListener('click', () => {
        if (window.confirm('Replace the editor text with the saved copy? Copy your notes first.')) void load();
      }, { signal: listeners.signal });

      // Keep this route outside ClientRouter; hard navigation uses beforeunload.
      void openDrafts(
        () => tell('Storage upgrade blocked. Close other tabs to continue.'),
        () => { paused = true; ready = false; save.disabled = true; tell('Storage changed. Copy notes and reload this page.', 'error'); },
      ).then(async connection => {
        if (disposed) { connection.close(); return; }
        db = connection; await load();
      }).catch(() => {
        if (disposed) return;
        area.disabled = false; save.disabled = true; paused = true;
        tell('Local storage unavailable. Copy notes manually; no draft has been erased.', 'error');
      });
      this.cleanup = () => {
        disposed = true; listeners.abort(); window.clearTimeout(timer);
        window.removeEventListener('beforeunload', warn);
        if (!busy) db?.close();
        delete this.dataset.initialized;
      };
    }
    private cleanup?: () => void;
    disconnectedCallback() { this.cleanup?.(); }
  }
  if (!customElements.get('draft-editor')) customElements.define('draft-editor', DraftEditor);
</script>
```

To guarantee the navigation policy, use the standalone HTML shell above for draft routes (no ClientRouter component here). In pages using ClientRouter link to these routes with data-astro-reload; if you later add ClientRouter to the editor itself, implement a tested app-level navigation guard first. A hard reload cannot guarantee a final async transaction; a dirty beforeunload warning is best-effort, not an automatic backup. Link from the existing archive via the base-aware URL. Use textContent and textarea.value only; never render notes using set:html.

## 3. Test — tests/drafts.test.ts

```ts
import 'fake-indexeddb/auto';
import { openDB, deleteDB } from 'idb';
import { afterEach, test, expect } from 'vitest';
import { openDrafts, readDraft, writeDraft } from '../src/lib/drafts';
afterEach(async () => { await deleteDB('knowledge-drafts'); });

test('migrates legacy notes, then rejects stale writes', async () => {
  const old = await openDB('knowledge-drafts', 1, {
    upgrade(db) { db.createObjectStore('drafts', { keyPath: 'id' }); },
  });
  await old.put('drafts', { id: 'routing', text: 'old notes' }); old.close();
  const db = await openDrafts();
  try {
    expect(await readDraft(db, 'routing')).toMatchObject({ text: 'old notes', revision: 1 });
    expect((await writeDraft(db, 'routing', 'new', 1)).ok).toBe(true);
    expect((await writeDraft(db, 'routing', 'stale', 1)).ok).toBe(false);
    expect((await readDraft(db, 'routing')).text).toBe('new');
    expect((await readDraft(db, 'other')).revision).toBe(0);
  } finally { db.close(); }
});
test('bad migration rolls back instead of deleting the old draft', async () => {
  const old = await openDB('knowledge-drafts', 1, {
    upgrade(db) { db.createObjectStore('drafts', { keyPath: 'id' }); },
  });
  await old.put('drafts', { id: 'bad', text: 42 }); old.close();
  await expect(openDrafts()).rejects.toThrow();
  const restored = await openDB('knowledge-drafts', 1);
  try { expect(await restored.get('drafts', 'bad')).toEqual({ id: 'bad', text: 42 }); }
  finally { restored.close(); }
});
```

Run npx vitest run tests/drafts.test.ts and npm run build. Test two tabs opened at the same revision; save in one, then edit the other. Confirm the conflict and copy/reload path. Simulate a rejected write (inject a failing store in your test or exhaust a disposable browser profile, not valuable real data). Type a rapid burst, count writes in DevTools and measure their duration. Test hard navigation with unsaved text, a blocked migration in a second tab, storage disabled, no-JS and reduced motion. No timings are claimed here.

## Alternative
A localStorage draft is simpler for small disposable notes, but no transactionally enforced revision exists. A server-backed Astro Action can provide account synchronization and enforce revisions as in Task 51, at the cost of network and authentication. Neither option guarantees recovery of unsaved keystrokes.
