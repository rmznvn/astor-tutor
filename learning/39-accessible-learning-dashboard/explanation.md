# Theory — Dashboard view models, Astro and cascade layers

## 1. Single source of truth
A curriculum defines which lessons exist; a set of completed IDs defines progress. Derived data is calculated, not stored separately. For a nonempty track, percentage = completed / total × 100. An empty track is not complete and should not produce a percentage. Sets offer expected constant-time membership checks and naturally de-duplicate IDs. Traverse the curriculum once (O(n) time after building the set), and never count arbitrary snapshot IDs as course completion.

## 2. Astro's rendering boundary
The frontmatter of an Astro page or component executes on the build server for a static route. A typed Props interface states the contract between the page and its track components; it adds no browser runtime. A bundled component script can enhance the rendered HTML without hydrating a UI framework. `class:list` conditionally joins CSS class names. A custom element gets lifecycle callbacks when inserted/removed, which helps when Astro ClientRouter swaps pages.

## 3. Cascade layers
Declare the layer order once, before the layer blocks: earlier layers have lower priority for normal declarations of the same origin; unlayered author CSS takes precedence over layered normal author rules. Specificity still matters within each layer. Important declarations reverse layer ordering, so avoid using them to fix ordinary style conflicts. Limit dashboard selectors to its root so they don't leak. Clear component variants and a small utilities layer scale better than making increasingly specific selectors.

## 4. Accessible progress and progressive enhancement
`<progress>` describes advancement toward a task; `<meter>` describes a measurement within a known range. Label progress explicitly and provide a textual count, since a colored bar alone is insufficient. Native checkbox semantics already communicate checked state. Hidden elements should be removed from layout and accessibility navigation; a polite status communicates the new result count without stealing focus. Render all data before installing filtering. With JS disabled, the dashboard is still valid content.

## Interview questions and strong sample answers
1. **Why derive completion instead of persisting percentages?** “A percentage can become stale when curriculum membership changes. Stable IDs are the source of truth; I derive the count and fraction so duplicates and deleted lessons don't corrupt the UI.”
2. **Does an Astro component need hydration to show conditional classes?** “No. Frontmatter and class:list can render conditional HTML at build/request time. Client JS is only required for subsequent interactive changes.”
3. **Can a low-specificity selector win over a high-specificity selector?** “Yes. Origin, importance and cascade layer precedence are evaluated before specificity. An unlayered normal author rule can beat a layered author rule even with lower specificity.”
4. **How do you make a dashboard filter accessible?** “Use native controls with labels, preserve focus, announce the changed result count politely, and keep the original content useful without JS. I test keyboard, screen reader and zoom.”
5. **How would you avoid listener leaks with ClientRouter?** “I would use element lifecycle callbacks and remove listeners on disconnect, or one delegated document listener. I wouldn't blindly attach a new listener after every page load.”

## Further reading
- [Astro components and props](https://docs.astro.build/en/basics/astro-components/)
- [Astro styling and class:list](https://docs.astro.build/en/guides/styling/)
- [CSS cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
- [HTML progress element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)
