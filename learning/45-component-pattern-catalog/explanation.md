# Theory — Component Pattern Catalog with Glob Imports

Vite expands literal glob patterns at build time. Eager imports return modules immediately, while lazy imports return functions. This is appropriate for trusted source components rather than editorial data. Astro renders component factories on the server. Subgrid inherits track sizing from the parent grid; fallback cards can retain independent rows.

## Interview questions and sample answers
**Why not use a content collection?** Collections are better for validated editorial records; here the records are executable, trusted UI components.

**Does eager import hydrate every preview?** No. Astro renders markup; client scripts or hydration directives are separate decisions.

**Why subgrid?** It aligns internal card rows across siblings without fixed heights.

## Further reading
- [Astro imports](https://docs.astro.build/en/guides/imports/)
- [Astro integration API](https://docs.astro.build/en/reference/integrations-reference/)
- [Astro content collections](https://docs.astro.build/en/guides/content-collections/)
