# Theory — Font delivery and reader preferences

## Astro Fonts API
Astro 6 supports font definitions in astro.config and a Font component in astro:assets. A local provider processes an asset you supply; a provider downloading fonts during a build still differs from a browser fetching them from a third party. A variable font has design axes; the weight axis can represent a range rather than separate files. Declare only the range actually supported.

## Typography and layout
A reading line is more usable when its measure is bounded. ch approximates character width using the zero glyph; it is not an exact character count. clamp(min, preferred, max) selects a bounded value; relative rem components help respect browser preferences. Font fallback metrics differ, which can cause layout shift when the primary font arrives. Measure rather than assume.

## Progressive enhancement
A fieldset and legend group native radios. A checked-state CSS selector can change the reading panel without a script; this is local view state and intentionally does not persist. Never hide the native inputs with display:none. Use visible labels and focus. The standard zoom controls must still work.

## Performance
Preloading tells the browser about a resource earlier, but early downloads compete with other critical resources. Preload the file actually used above the fold, not every variation. A local variable font may reduce distinct files but can be larger than a single static face. Verify cold cache and repeat navigation independently. No invented metric targets.

## Interview questions
1. **What is the difference between variable and static fonts?** “A variable font stores continuous axes such as weight in one resource. Static faces are separate files. The best choice depends on actual variants and measured transfer.”
2. **Why self-host?** “It avoids a runtime third-party connection and gives control over caching and privacy. It still requires correct asset licensing, cache headers and fallback behavior.”
3. **When do you preload?** “When a font is needed early and measurement demonstrates a benefit. Preloading unused subsets or weights competes with critical assets.”
4. **Why use rem rather than only vw?** “Pure viewport sizing can fail to follow user scaling. Relative units and bounds preserve reasonable readable text while still adapting.”
5. **Why not add React for reading size?** “A native radio group and CSS can represent the necessary local state; hydration is not needed. I would add script only for persistent preferences.”

## References
- [Astro Fonts API guide](https://docs.astro.build/en/guides/fonts/)
- [Font provider API](https://docs.astro.build/en/reference/font-provider-reference/)
- [CSS clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)
