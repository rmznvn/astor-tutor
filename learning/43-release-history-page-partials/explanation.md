# Theory — Server-rendered HTML fragments

## 1. Partial vs complete pages
Astro's file-based routing normally produces an HTML document. An Astro page partial is a route whose output is just the rendered markup. Export partial=true so the browser can request a fragment; the on-demand flag lets its frontmatter inspect search parameters at request time. Partials usually omit document-level styles and scripts. Render a markup-only shared component with globally loaded styles; do not assume inserted script tags will execute or hydrate.

## 2. Bounded offset pagination
For one-based page p and page size k, offset = (p − 1) × k. Select items from offset to offset + k (exclusive). The number of pages is max(1, ceil(n/k)); max(1, ...) lets an empty first page be valid. A stable secondary ordering prevents random order when dates tie. For changing upstream content, offset pagination can skip or repeat rows; a cursor over stable sort keys can be more reliable. This exercise reads a built content snapshot, so its order is stable until deployment.

## 3. Progressive enhancement and focus
A real link always has a usable destination. Intercept only normal same-tab activation and fetch the corresponding partial. If scripts fail, full navigation still works. Modifier-click preserves native behavior. An accessible loading state has a polite status outside the busy container, plus an actual recovery path. After insertion, focus the first new heading only if the user remains on the triggering link; this allows keyboard users to encounter the new records. If they move focus elsewhere while waiting, leave it alone.

## 4. Request lifecycle and trust
A boolean in-flight guard avoids concurrent append requests. Abort the fetch when the component disconnects, and set a finite timeout. Parse the HTML response into an inert document and check the response status, content type, expected page marker and IDs before inserting. This does not sanitize arbitrary HTML: only accept the known same-origin route rendering trusted local Markdown, with normal Astro escaping for metadata. No raw third-party HTML. Keep old content until the new batch is validated.

## 5. CSS scope and performance
Global stylesheet rules are needed because fragment output does not carry the full page head. Use a uniquely named root selector for essential styles. @scope limits enhanced decorative rules to descendants of a defined root, reducing unintended selector matches. Baseline classes retain layout, focus and readability for unsupported browsers. The list grows only when requested; no full collection is serialized to the browser. Large histories can still grow the DOM eventually; measure and bound page size.

## Interview questions with strong answers
1. **When choose an HTML fragment over JSON?** “When the server already owns the template and data, a fragment avoids duplicating the rendering logic on the client. JSON is useful if data must be reused by several clients or transformed independently.”
2. **Why export prerender=false?** “A static build cannot generate arbitrary query parameter variants. On-demand rendering lets the route read page at request time; the public content collection itself can still be build-time.”
3. **How do you prevent duplicate pages?** “Validate the next page, set a synchronous in-flight lock before awaiting, check returned page and IDs, update the next link only after successful insertion, and abort on disconnect.”
4. **How do failures affect accessibility?** “Don't replace successful results with an error. Announce loading/failure in a status outside the busy region, preserve existing content and focus, and keep a normal full-page fallback.”
5. **How do you prevent HTML injection?** “Fetch only a known same-origin template, use escaped trusted content, and validate the shape before import. DOMParser alone is not sanitization.”
6. **What's the tradeoff of unchanged URL after append?** “Reload restores the original page instead of appended state. It's simpler and predictable in this exercise; a history-aware design needs explicit URL and reconstruction logic.”

## Further reading
- [Astro page partials](https://docs.astro.build/en/basics/astro-pages/#page-partials)
- [On-demand rendering](https://docs.astro.build/en/guides/on-demand-rendering/)
- [MDN AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [MDN @scope](https://developer.mozilla.org/en-US/docs/Web/CSS/@scope)
