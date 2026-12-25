# Theory — Testing the Astro rendering boundary

## 1. Test layers
A utility unit test checks pure logic. A component contract test renders real component markup with controlled props. End-to-end tests cover routing and browser behaviors. Use the smallest layer that can reliably catch the failure, and keep a small number of browser checks for things server rendering cannot observe.

## 2. Astro Container API
The experimental Container API can render Astro components in a Vite/Vitest environment. Create a container and call renderToString with props and optional named slots. It returns HTML; parse it to inspect element structure, attributes and text. No full HTTP server is required. The API is experimental, so pin the tested dependency versions or expect adjustments during upgrades. Official UI-framework components require adding the corresponding renderers; this task deliberately uses Astro-only markup.

## 3. Test behavioral contracts
Instead of snapshotting serialized HTML (which may change when CSS hashes change), assert user-facing invariants: the link's text and URL, article semantics, conditional output, and the absence of injected elements. Test both positive and negative input. The DOM parser is an assertion tool, not a sanitizer; normal Astro interpolation escapes text. Slots that contain markup must come from trusted component authors, not raw untrusted strings.

## 4. CSS specificity
:where() always contributes zero specificity, even with complex selectors inside it. This makes base styles easy to override with a variant selector. A focus-within rule highlights an ancestor while a descendant has focus; it does not replace the link's own focus outline. Avoid turning noninteractive wrappers into faux buttons. Native links handle Tab, Enter, and modified clicks naturally.

## 5. Limitations
Rendered strings cannot tell you whether text clips, font contrast is sufficient, or focus actually moves as expected. Use a browser or manual checks for those. Test the final route separately to catch integration defects. Avoid a large brittle snapshot for every style change.

## Interview questions
1. **Why not use only E2E tests?** “They are useful but costlier and diagnose failures less directly. A rendered-component contract test is faster for markup invariants; E2E handles actual user navigation and CSS.”
2. **How would you test optional slots?** “Render default props and assert fallback/absence, then render with a named slot and assert its trusted content. Avoid snapshots that couple unrelated markup.”
3. **What is the significance of escaping?** “Untrusted strings must be rendered as text rather than interpreted as HTML. I test a malicious-looking string and verify no element is created; I do not use set:html.”
4. **Why :where() instead of :is()?** “:where() adds zero specificity; :is() adopts the specificity of its most specific argument. For reusable default rules, zero specificity makes overrides more predictable.”
5. **Can the Container API validate accessibility compliance?** “It verifies markup semantics and attributes. It cannot prove keyboard navigation, computed contrast, or browser accessibility tree behavior; those require browser tests and review.”

## References
- [Astro testing guide](https://docs.astro.build/en/guides/testing/)
- [Experimental Container API](https://docs.astro.build/en/reference/container-reference/)
- [MDN :where()](https://developer.mozilla.org/en-US/docs/Web/CSS/:where)
