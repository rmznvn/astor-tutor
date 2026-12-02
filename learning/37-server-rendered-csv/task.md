# Server-rendered CSV Export & Download Controls

## Scenario
Allow readers to export a filtered public glossary as a spreadsheet-friendly CSV without hydrating a UI.

## Requirements
- Use an on-demand Astro endpoint with a validated search query.
- Escape CSV fields and neutralize spreadsheet formula prefixes.
- Build a native GET form with a search field and download button.
- Use CSS fit-content and flex wrapping; provide visible instructions and focus.

## Acceptance criteria
- [ ] Use an on-demand Astro endpoint with a validated search query.
- [ ] Escape CSV fields and neutralize spreadsheet formula prefixes.
- [ ] Build a native GET form with a search field and download button.
- [ ] Use CSS fit-content and flex wrapping; provide visible instructions and focus.
- [ ] Existing routes still work; build and preview succeed.
- [ ] Keyboard and 320px viewport tests pass; no unnecessary hydration.

## Hints
Separate selection, serialization and HTTP response. Consider quotes, line breaks and spreadsheet interpretation separately.

## Stretch goals
Add automated tests for edge cases and document the rendering boundary and measured client JS cost.
