# Theory — Portable Help Center Integration

Integration hooks run during Astro configuration/build rather than in the browser. injectRoute registers a route whose implementation can live outside pages. A static route needs no request-time adapter. clamp combines a lower bound, preferred fluid size and upper bound; rem-based bounds preserve zoom better than viewport-only text.

## Interview questions and sample answers
**Why inject a route?** It lets a reusable integration own a feature without requiring consumers to copy a page.

**How do you prevent route collisions?** Reserve and document a route, inspect existing routes before installation and test the final build; validation alone does not detect every collision.

**Why native details?** It provides keyboard interaction and expanded semantics without shipping a framework.

## Further reading
- [Astro imports](https://docs.astro.build/en/guides/imports/)
- [Astro integration API](https://docs.astro.build/en/reference/integrations-reference/)
- [Astro content collections](https://docs.astro.build/en/guides/content-collections/)
