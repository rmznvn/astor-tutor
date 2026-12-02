# Reference implementation

Use the Node adapter from Task 37. In existing astro.config.mjs, merge session: { driver: 'fs' } into defineConfig options. Filesystem sessions are for local/single-instance use; choose shared storage for distributed production. Keep Astro's origin checking enabled.
Create src/pages/study-preferences.astro:
```astro
---
export const prerender = false;
const modes = ['focused', 'balanced', 'explore'] as const;
type Mode = typeof modes[number];
const valid = (v: unknown): v is Mode => modes.some(m => m === v);
const session = Astro.session;
if (!session) throw new Error('Configure Astro sessions first');
Astro.response.headers.set('Cache-Control', 'private, no-store');
let error = '';
if (Astro.request.method === 'POST') {
  if (Astro.request.headers.get('origin') !== Astro.url.origin) {
    return new Response('Forbidden', { status: 403, headers: { 'Cache-Control': 'no-store' } });
  }
  const form = await Astro.request.formData();
  const mode = form.get('mode');
  if (valid(mode)) {
    session.set('studyMode', mode);
    return Astro.redirect('/study-preferences?saved=1', 303);
  }
  Astro.response.status = 400;
  error = 'Choose a valid study mode.';
}
const stored = await session.get('studyMode');
const mode = valid(stored) ? stored : 'balanced';
const saved = Astro.url.searchParams.get('saved') === '1' && !error;
---
<main>
<h1>Study preferences</h1>
{error && <p role="alert">{error}</p>}
{saved && <p role="status">Preferences saved.</p>}
<form method="post" action="/study-preferences" data-astro-reload>
  <fieldset><legend>Study mode</legend>
  {modes.map(m => <label><input type="radio" name="mode" value={m} checked={mode === m} required /><span>{m}</span></label>)}
  </fieldset><button type="submit">Save preferences</button>
</form>
</main>
<style>
fieldset { display: grid; gap: .75rem; border: 0; padding: 0; }
label { display: flex; gap: .75rem; align-items: center; padding: 1rem; border: 1px solid currentColor; border-radius: .5rem; }
input:checked + span { font-weight: bold; }
label:has(input:checked) { outline: 2px solid currentColor; outline-offset: -2px; }
input:focus-visible, button:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
button { margin-block-start: 1rem; min-block-size: 44px; }
</style>
```
Add a link from the existing navigation. Test two separate browser profiles, reload after saving, invalid POST, foreign Origin, keyboard radio navigation and no JavaScript. The saved query flag is cosmetic, not proof of authorization. Do not store credentials in this exercise.

## Alternative
Use a small non-sensitive cookie for this single preference; sessions are useful when the state grows or should remain server-side.

## Verification
Run npm run build and npm run preview; check previous routes. Reference code is not locally build-tested.
