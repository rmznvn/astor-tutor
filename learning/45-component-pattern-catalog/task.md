# Component Pattern Catalog with Glob Imports

## Scenario
Discover local Astro UI patterns at build time and display an accessible component catalog using CSS subgrid.

## Requirements
Create two local pattern components with typed metadata. Discover them with a literal eager glob, sort by title, render their default exports, and show a native disclosure for usage notes. Use subgrid to align headings, previews and notes across cards, with a normal grid fallback. Keep all previews keyboard usable and avoid hydration.

## Acceptance criteria
- [ ] Adding a third matching component automatically adds a card after rebuild. No browser framework runtime is loaded. At narrow widths cards stack; at wide widths their rows align. Disclosure works without JS. Unknown or missing metadata fails the build with a useful message.

## Hints
What does eager change about a glob result? Which export contains the component? How can nested grids share parent tracks?

## Stretch goals
Add a third pattern with a long title; compare HTML size and add a build-time duplicate-title check.
