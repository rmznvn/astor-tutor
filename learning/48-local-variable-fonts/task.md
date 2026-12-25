# Local Variable Fonts & Reading Controls

## Scenario
Long technical articles should remain readable on mobile, slow networks, and high zoom. Replace inconsistent typography with a local variable font and a reader-controlled text size.

## Requirements
- Use Astro 6+ Fonts API and the local provider. Obtain a licensed Inter variable WOFF2 including needed Latin/Cyrillic glyphs, and retain its license. Confirm actual supported weights; no remote runtime font requests.
- Configure one family with the variable weight range, a generic fallback and one CSS variable. Add Font from astro:assets to the existing article layout head. Preload only this critical font file on article pages; do not duplicate existing preload tags.
- Use font-weight (400–700) and bounded fluid font sizing with clamp. Limit the reading column to a comfortable character width; retain readable line height. Do not override browser zoom.
- Add a reading size choice (normal / large) using native radio controls and a CSS-only sibling selector. Content stays server-rendered; no JS, hydration, storage or layout shift from JS.
- Keep controls visible, labeled and keyboard-operable. Ensure zoom, font blocking, and multilingual content remain usable.
- Compare the cold-load network and visual behavior before/after. Record font bytes, requests and any observed layout shift; don't claim improvement without measuring.

## Acceptance criteria
- [ ] Astro build passes with local asset and license included in own implementation.
- [ ] Font loads from same-origin generated assets; no runtime Google Fonts or CDN requests.
- [ ] Regular and bold weights use the declared variable font; Cyrillic and Latin render correctly (verify rendered fonts).
- [ ] Switching radio changes reading size without JS, remains readable at 200% zoom and 320px width, and does not crop code blocks.
- [ ] With font blocked, fallback text is legible; preload is not duplicated.
- [ ] Existing articles, TOC and navigation still work; no extra script or framework runtime.

## Hints
1. The font config declares a family; how does an Astro page actually request its generated CSS?
2. Which CSS sizing units respect user font preferences? Why combine relative units and a bounded fluid value?
3. Place controls before the reading panel and think about a selector that matches a checked radio and its following sibling.
4. Use DevTools' rendered fonts, Network and Performance panels, not only the computed font-family property.

## Stretch goals
- Compare a subsetted font with a full-glyph font; test missing glyph fallback before changing the asset.
- Compare preload versus no preload under simulated slow network and document tradeoffs.
- If readers need persistence later, add an optional client enhancement that does not introduce layout changes before hydration.
