# Astro Component Contract Tests

## Scenario
Your resource cards appear in multiple places. A small refactor could accidentally remove link text, expose unescaped content, or break the card when an optional badge is absent. Build and test a reusable Astro-only component in isolation before integrating it into the resource list.

## Requirements
- Create a typed ResourcePreview.astro component accepting a stable resource ID, title, description, optional difficulty, and optional named meta slot. Render semantic article markup, a real title link to the canonical resource route, and a visible description.
- Validate slug-safe IDs; reject blank titles. Build internal hrefs from trusted route structure rather than accepting arbitrary external URLs. Keep text escaped; never use set:html for resource content.
- Use CSS :where() for low-specificity default rules, a specific variant modifier, and :focus-within to highlight the card when a link is focused. Keep the link itself visibly focused and avoid a clickable div or nested buttons.
- Install/configure Vitest with Astro getViteConfig (reuse Task 19 configuration). Use experimental_AstroContainer.create and renderToString to render the actual .astro component with props/slots. Parse markup with Cheerio or a DOM-based test helper.
- Assert meaningful markup rather than complete snapshots: semantic article, named link, internal href, optional badge/fallback slot, supplied slot, escaped malicious-looking text, and invalid prop rejection. Use a fresh container for each test.
- Add a real use of the component to your resource archive. Run the component tests and application build. Do not assume the server-markup tests verify computed CSS or keyboard behavior.
- Manually or with Playwright test keyboard focus, zoom, text wrapping, narrow width and reduced motion. Existing routes remain untouched.

## Acceptance criteria
- [ ] Six or more focused tests pass, and each fails for the intended regression when deliberately changed.
- [ ] Card link has a meaningful visible title and only points to the canonical internal resource route.
- [ ] Invalid ID/blank title fails explicitly. Malicious-looking title and description render as text, not markup.
- [ ] Optional difficulty and named slot have sensible output when present or absent.
- [ ] Cards integrate with the existing collection and require no additional client runtime.
- [ ] CSS default selectors are low-specificity; featured variant overrides work; visible keyboard focus is preserved. At 320px no overflow.
- [ ] npm run build passes; include test command in package scripts or documentation.

## Hints
1. Which API can render an Astro component without starting a full development server?
2. The component has a contract beyond visual styling. What can you assert in its HTML?
3. How could you test escaping by supplying characters that would become HTML if interpolated unsafely?
4. Why might you use :where() for defaults and a class modifier for variants?
5. A plain string assertion might match inside an unrelated script or escaped markup. Parse the response and inspect elements and text.

## Stretch goals
- Add a Playwright component demo page test for focus and viewport behavior.
- Add a CI check running vitest and astro build for each PR.
- Test a component containing a React island using the documented renderer setup; explain why it is more complex than Astro-only markup.
