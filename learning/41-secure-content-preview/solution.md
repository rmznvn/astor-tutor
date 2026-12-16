# Reference solution — Secure Content Preview Workflow

This reference is for local development and controlled staging, NOT a production authentication system. Use a proper identity provider, HTTPS, request/rate limits, trusted reverse proxy, session storage/access controls and monitoring for real editorial data. It has not been locally build-tested.

## 1. Adapter and runtime fixture

If Tasks 37–38 are not installed yet, run `npm install @astrojs/node` and merge the following into the existing `astro.config.mjs` (keep the existing site, i18n and integrations):

```js
import node from '@astrojs/node';
// In defineConfig options:
adapter: node({ mode: 'standalone' }),
// Use default static output, with individual routes opting out.
// The Node adapter provides a default local session driver.
// If Task 38 configured session: { driver: 'fs' }, keep it.
// Keep origin protection and secure session-cookie defaults.
```

Use current Astro/Node versions compatible with each other. Use a TLS-enabled local environment if your browser rejects secure cookies on ordinary local HTTP. Never relax secure cookie settings for production. Keep the private fixture outside the project. In your terminal:

```bash
export ASTRO_PREVIEW_SECRET="$(node -e "process.stdout.write(require('node:crypto').randomBytes(32).toString('hex'))")"
export ASTRO_PREVIEW_FILE="$(mktemp)"
cat > "$ASTRO_PREVIEW_FILE" <<'JSON'
[
  {"key":"next-release","title":"Draft: Next release","paragraphs":["Unpublished release overview. Preview only."]},
  {"key":"testing-guide","title":"Draft: Testing guide","paragraphs":["Work in progress for the knowledge hub."]}
]
JSON
chmod 600 "$ASTRO_PREVIEW_FILE"
# View the locally generated key only in your own terminal, not in Git or chat.
printf '%s\n' "$ASTRO_PREVIEW_SECRET"
npm run dev
```

Do not commit this file or the credential. For the built Node server, supply the same runtime environment in its process (run `npm run build` then `node dist/server/entry.mjs`). The module reads process.env at request time, not a PUBLIC_ variable. In a real deployment, inject the secret and file through private runtime configuration.

## 2. `src/lib/server/editor-preview.ts`

```ts
import { createHash, timingSafeEqual } from 'node:crypto';
import { readFile } from 'node:fs/promises';
import { z } from 'astro/zod';

const schema = z.array(z.object({
  key: z.string().regex(/^[a-z0-9]+(?:-[a-z0-9]+)*$/),
  title: z.string().min(1).max(200),
  paragraphs: z.array(z.string().max(4000)).min(1).max(20),
})).min(1).max(30);
export type Draft = z.infer<typeof schema>[number];

export const previewHeaders = {
  'Cache-Control': 'private, no-store',
  'X-Robots-Tag': 'noindex, nofollow',
  'Referrer-Policy': 'no-referrer',
};
export function config() {
  const secret = process.env.ASTRO_PREVIEW_SECRET;
  const file = process.env.ASTRO_PREVIEW_FILE;
  if (!secret || !/^[a-f0-9]{64}$/.test(secret) || !file) return null;
  return { secret, file };
}
const digest = (s: string) => createHash('sha256').update(s).digest();
export function matches(candidate: string, secret: string) {
  return timingSafeEqual(digest(candidate), digest(secret));
}
export async function readDrafts(file: string): Promise<Draft[]> {
  // file comes only from trusted runtime configuration; never from params.
  const data = schema.parse(JSON.parse(await readFile(file, 'utf8')));
  if (new Set(data.map(d => d.key)).size !== data.length) throw new Error('Duplicate draft keys');
  return data;
}
export async function readSmallForm(request: Request) {
  const type = request.headers.get('content-type')?.split(';')[0].trim();
  if (type !== 'application/x-www-form-urlencoded' || !request.body) throw new Error('Invalid form');
  const reader = request.body.getReader();
  const decoder = new TextDecoder();
  let length = 0;
  let body = '';
  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      length += value.byteLength;
      if (length > 4096) {
        await reader.cancel();
        throw new Error('Form too large');
      }
      body += decoder.decode(value, { stream: true });
    }
    body += decoder.decode();
    return new URLSearchParams(body);
  } finally { reader.releaseLock(); }
}
```

Do not import this module from client-side scripts or public endpoints. The fixture is small and trusted; a real CMS fetch also needs timeouts and size limits.

## 3. `src/pages/editor-preview.astro`

```astro
---
import {
  config, matches, previewHeaders, readDrafts, readSmallForm, type Draft,
} from '../lib/server/editor-preview';
export const prerender = false;
const session = Astro.session;
const settings = config();
const route = Astro.url.pathname; // current fixed route, not a user-provided redirect
for (const [name, value] of Object.entries(previewHeaders)) {
  Astro.response.headers.set(name, value);
}
const response = (message: string, status: number) =>
  new Response(message, { status, headers: previewHeaders });
const redirect = () => new Response(null, {
  status: 303, headers: { ...previewHeaders, Location: route },
});
if (!session || !settings) return response('Preview is unavailable.', 503);

const authKey = 'editorPreviewUntil';
const stored = await session.get(authKey);
let authorized = typeof stored === 'number' && stored > Date.now();
let error = '';
if (Astro.request.method === 'POST') {
  if (Astro.request.headers.get('origin') !== Astro.url.origin) {
    return response('Forbidden', 403);
  }
  let form: URLSearchParams;
  try { form = await readSmallForm(Astro.request); }
  catch { return response('Invalid form', 400); }

  const intent = form.get('intent');
  if (intent === 'exit') {
    session.set(authKey, 0);
    session.regenerate();
    return redirect();
  }
  if (intent !== 'enter') return response('Unknown action', 400);
  const candidate = form.get('key') ?? '';
  if (matches(candidate, settings.secret)) {
    session.regenerate();
    session.set(authKey, Date.now() + 15 * 60 * 1000);
    return redirect();
  }
  if (!authorized) {
    Astro.response.status = 401;
    error = 'Preview key is incorrect. Try again.';
  } else {
    return redirect();
  }
} else if (Astro.request.method !== 'GET' && Astro.request.method !== 'HEAD') {
  return new Response('Method not allowed', {
    status: 405, headers: { ...previewHeaders, Allow: 'GET, HEAD, POST' },
  });
}

// Never read drafts until authorization has been checked.
let drafts: Draft[] = [];
let selected: Draft | undefined;
if (authorized) {
  try {
    drafts = await readDrafts(settings.file);
    const requested = Astro.url.searchParams.get('draft');
    selected = requested === null ? drafts[0] : drafts.find(d => d.key === requested);
    if (!selected) {
      Astro.response.status = 404;
      error = 'Draft not found. Choose an available draft.';
    }
  } catch {
    Astro.response.status = 503;
    error = 'Drafts are temporarily unavailable.';
  }
}
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="robots" content="noindex,nofollow" />
  <title>Editor preview | Astro Tutor</title>
</head>
<body>
  <main>
    <h1>Editor preview</h1>
    {error && <p class="error" role="alert">{error}</p>}
    {!authorized ? (
      <form method="post" action={route} data-astro-reload>
        <input type="hidden" name="intent" value="enter" />
        <label for="key">Preview key</label>
        <input type="password" id="key" name="key" required
          autocomplete="current-password" maxlength="64" />
        <button type="submit">Enter preview</button>
      </form>
    ) : (
      <>
        <aside class="notice" aria-label="Preview mode">
          Private preview — unpublished content, not visible to public readers.
          <form method="post" action={route} data-astro-reload>
            <input type="hidden" name="intent" value="exit" />
            <button type="submit">Exit preview</button>
          </form>
        </aside>
        {drafts.length > 0 && (
          <form method="get" action={route} data-astro-reload>
            <label for="draft">Choose a draft</label>
            <select id="draft" name="draft">
              {drafts.map(d => <option value={d.key} selected={d.key === selected?.key}>{d.title}</option>)}
            </select>
            <button type="submit">Open draft</button>
          </form>
        )}
        {selected && (
          <article>
            <h2>{selected.title}</h2>
            {selected.paragraphs.map(paragraph => <p>{paragraph}</p>)}
          </article>
        )}
      </>
    )}
    <p><a href="/" data-astro-reload>Back to Astro Tutor</a></p>
  </main>
</body>
</html>
<style>
  main {
    max-inline-size: 46rem;
    margin-inline: auto;
    padding: 1rem;
    font: 1rem/1.6 system-ui, sans-serif;
    overflow-wrap: anywhere;
  }
  form {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: .75rem;
    margin-block: 1rem;
  }
  input, select, button { font: inherit; max-inline-size: 100%; }
  button { min-block-size: 44px; padding-inline: .75rem; }
  :is(a, input, select, button):focus-visible {
    outline: 3px solid #185abc;
    outline-offset: 3px;
  }
  .notice {
    padding: 1rem;
    color: #473508;
    background: #fff3cc;
    border: 1px solid #946d00;
    border-radius: .5rem;
    opacity: 1;
    transform: translateY(0);
    transition: opacity 180ms ease-out, transform 180ms ease-out;
  }
  @starting-style {
    .notice { opacity: 0; transform: translateY(-.35rem); }
  }
  @media (prefers-reduced-motion: reduce) {
    .notice { transition: none; }
  }
  .error { color: #9c2020; }
</style>
```

The authoring route is intentionally a separate document without ClientRouter; use full navigation when entering it. Keep the route out of sitemap (add a filter for /editor-preview/ if needed). Do not use global link prefetch for an authoring link. If Task 29's worker currently caches only /resources/, do not broaden that rule to editor preview; explicitly exclude /editor-preview and /editor-preview/ from any custom Cache API strategy and remove any previously cached preview responses.

The secret must be strong, generated once and supplied privately; existing authenticated grants expire within 15 minutes. To revoke access immediately in a production design, invalidate all affected grants server-side; this sample does not implement global revocation. Exit resets only the preview authorization and renews the session ID, preserving preferences from Task 38.

## Alternative
A private staging service with identity-provider middleware is preferable for real teams: issue per-editor grants, verify roles before fetching drafts and make authorization revocable. A signed short-lived URL is another CMS integration pattern but must address URL leakage, replay, and revocation; don't substitute a permanent token in a query parameter.

## Verification
1. Run npm run build, start the built server with runtime env set, and use your browser to visit /editor-preview/. No draft title or text should appear before authentication.
2. Try a wrong key, a foreign Origin POST, an oversized or malformed form, and an unknown draft key. Check 400/401/403/404 as appropriate and generic messages. Test valid login and exit with JS disabled.
3. Inspect response headers on GET, auth redirects and failures; no-store and noindex must be present in route-generated responses. Framework-level failures before the route may require host-level header rules.
4. In a second browser profile, open the authenticated draft URL without login; it must show only the login form. Test expiration (temporarily shorten the authorization duration in development), then restore 15 minutes. Verify after logout that reloading a previously viewed URL requires authentication.
5. Edit the temporary JSON and refresh after login, then corrupt it and verify an unavailable error. Restore it. Unset the secret and restart to verify 503.
6. Search dist/client and all public export/search feeds for the fixture's unique text; inspect Cache Storage. It must not be present. Check sitemap exclusions and normal routes.
7. Test 320px width, keyboard navigation, focus and reduced motion.
8. Clean up after practice: stop the server, remove the temporary file, and unset both runtime variables.
