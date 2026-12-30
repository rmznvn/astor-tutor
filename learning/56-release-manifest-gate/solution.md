# Reference solution — Release Manifest & Deployment Integrity Gate

Install npm install -D parse5. Use Task 51 Node standalone output dist/client; for a static-only build use dist instead. Run the gate after npm run build:cms. The sample assumes directory-format HTML and root base; set SITE_BASE for a subpath and ensure the deployment matches. The report stays outside public output.

scripts/release-gate.mjs:
```js
import { readdir, readFile, mkdir, writeFile } from 'node:fs/promises';
import { resolve, join, relative, sep } from 'node:path';
import { createHash } from 'node:crypto';
import { performance } from 'node:perf_hooks';
import { parse } from 'parse5';
const root = resolve(process.env.PUBLIC_DIR || 'dist/client');
const base = process.env.SITE_BASE || '/';
if (!/^\/(?:[a-z0-9-]+\/)*$/.test(base)) throw Error('Invalid SITE_BASE');
const origin = 'https://hub.example';
const start = performance.now();
const dynamic = new Set([base + 'study-progress/', base + 'api/study-progress']);
const files = new Map(), pages = new Map(), issues = [];
const issue = (file, message) => issues.push({ file, message });
async function walk(dir) {
  for (const entry of await readdir(dir, { withFileTypes: true })) {
    const path = join(dir, entry.name);
    if (entry.isSymbolicLink()) throw Error('Unexpected symlink');
    if (entry.isDirectory()) await walk(path);
    else if (entry.isFile()) {
      const name = relative(root,path).split(sep).join('/');
      const bytes = await readFile(path);
      files.set(name, { bytes: bytes.length, sha256: createHash('sha256').update(bytes).digest('hex') });
      if (/\.(m?js)$/.test(name) && bytes.length > 300 * 1024) issue(name,'JS asset exceeds 300 KiB');
      if (name.endsWith('.html')) {
        const ids = new Set(), links = [];
        function visit(node) {
          const attrs = Object.fromEntries((node.attrs || []).map(a => [a.name,a.value]));
          if (attrs.id) {
            if (ids.has(attrs.id)) issue(name,'Duplicate ID: ' + attrs.id);
            ids.add(attrs.id);
          }
          if (node.tagName === 'base') issue(name,'Base element unsupported by gate');
          if (['a','link'].includes(node.tagName) && attrs.href) links.push(attrs.href);
          if (['script','img','source','video','audio','iframe'].includes(node.tagName) && attrs.src) links.push(attrs.src);
          for (const child of node.childNodes || []) visit(child);
        }
        visit(parse(bytes.toString('utf8')));
        pages.set(name,{ids,links});
      }
    }
  }
}
await walk(root);
if (!pages.size) throw Error('No HTML output found');
for (const [name,page] of pages) {
  const route = base + name.replace(/(^|\/)index\.html$/, '$1');
  for (const raw of page.links) {
    let url;
    try { url = new URL(raw, origin + route); } catch { issue(name,'Invalid URL'); continue; }
    if (url.origin !== origin) continue;
    if (dynamic.has(url.pathname)) continue;
    if (!url.pathname.startsWith(base)) { issue(name,'Outside deployment base: ' + url.pathname); continue; }
    try {
      const path = decodeURIComponent(url.pathname.slice(base.length));
      const candidates = [path, path.replace(/\/$/,'') + '/index.html', path + '.html'];
      if (!path) candidates.push('index.html');
      const target = candidates.find(p => files.has(p));
      if (!target) { issue(name,'Missing target: ' + url.pathname); continue; }
      if (url.hash && pages.has(target) && !pages.get(target).ids.has(decodeURIComponent(url.hash.slice(1))))
        issue(name,'Missing fragment: ' + url.hash + ' in ' + target);
    } catch { issue(name,'Invalid URL encoding'); }
  }
}
const report = { version: 1, scanMs: performance.now()-start, pages: pages.size,
  assets: Object.fromEntries([...files].sort(([a],[b]) => a < b ? -1 : a > b ? 1 : 0)), issues };
await mkdir('release-report',{recursive:true});
await writeFile('release-report/report.json', JSON.stringify(report,null,2));
const escape = s => String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
await writeFile('release-report/index.html', '<!doctype html><html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width"><title>Release report</title><style>body{font:1rem/1.5 system-ui;margin:1rem}li{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,16rem),1fr));gap:1rem;overflow-wrap:anywhere;padding:.5rem}body:has(#fail:checked) .pass{display:none}label:has(input:checked){font-weight:bold}</style><h1>Release report</h1><p>'+issues.length+' failures across '+pages.size+' pages</p><label><input id="fail" type="checkbox"> Show failures only</label><ul>'+issues.map(i=>'<li><strong>'+escape(i.file)+'</strong><span>FAIL: '+escape(i.message)+'</span></li>').join('')+'<li class="pass">Scanned '+pages.size+' pages</li></ul></html>');
console.log({ pages: pages.size, issues: issues.length, scanMs: report.scanMs });
if (issues.length) process.exitCode = 1;
```
Set origin to the canonical deployment origin to check absolute internal links. The gate covers href/src, not srcset, CSS URLs, redirects, legacy named anchors or text fragments; document these exclusions and cover them with browser tests. It checks individual JS asset size, not route aggregate (Task 53 covers that). Only scan the public output; review the manifest before uploading. Add release-report/ to .gitignore.
In the existing CI workflow, after build and before deployment:
```yaml
- run: node scripts/release-gate.mjs
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: release-report
    path: release-report/
```
Fixture test: create a temporary public directory with index.html linking to /guide/#intro, guide/index.html containing id="intro", and a small JS file. Run PUBLIC_DIR=/path/to/fixture node scripts/release-gate.mjs and expect exit 0. Remove the ID, duplicate it, remove the JS referenced by a script src, then create a 301 KiB JS file; run each mutation separately and assert exit 1 plus the corresponding report issue. Restore clean fixture between mutations. Generate 100 linked pages and record scanMs and report bytes. Verify dynamic allowlist paths separately via Playwright. Alternative: use a dedicated link checker plus a separate asset manifest generator; compare maintenance cost and coverage.

## Verification limits
Run the snippets in your pinned Astro environment and record real measurements. This is a documented reference, not a deployed implementation.
