# Theory — Localized content relationships

## Content identity
A collection entry ID identifies one file; the translation key identifies the concept across languages. This distinction is essential because translated titles are mutable and filenames can change. If T is the map from (key, locale) to a validated entry, resolve(key, requested) = T(key, requested) if present, otherwise T(key, en). Enforce one entry per pair and a source variant before resolution. Build-time validation prevents silently choosing one of two translations.

## Content Layer and static generation
A glob loader reads local Markdown and validates frontmatter against a schema. Astro's getCollection returns typed entries; getStaticPaths maps known parameter values to prerendered pages, carrying resolved entries through props. The same view component can render both locale routes. The render utility converts the selected Markdown entry to an Astro Content component. Unlike a dynamic route with on-demand rendering, unknown static paths are not generated.

## Fallback vs localization
The interface locale (Russian in the fallback example) and content locale (English) are distinct. A lang attribute on an article overrides the document language for its subtree, allowing assistive technology to pronounce it correctly. An explicit notice sets expectations. Language switcher links should preserve the translation key and must not hide whether a translated variant is missing. Language tags are not direction: Arabic is RTL, English and Russian are LTR.

## Search indexing
Canonical links identify a preferred URL, while hreflang describes real language alternatives. Alternate declarations should be reciprocal for real variants, including each page's own language. A fallback page is not a Russian translation; this exercise uses noindex for that duplicate and excludes it from sitemap and alternate tags. Keep it crawlable so the noindex directive is visible. When translation arrives, remove the noindex and exclusion. This is a deliberate policy, not the only valid fallback design; a redirect to the source language is also reasonable.

## Logical CSS and native navigation
Use margin-inline, padding-block, border-inline-start and max-inline-size. These adapt to writing mode and direction rather than physical left/right coordinates. A normal anchor changes the page even with scripts disabled, preserves browser navigation and requires no hydration. Only the current page needs aria-current; each language label can have its own lang.

## Interview questions and sample answers
1. **Why not pair translations by translated title?** “Titles are not durable IDs and may be non-unique. I use a stable key shared by every translation and a locale discriminator validated at build time.”
2. **How is a missing localized article handled without SSR?** “Generate the desired locale/key routes from the English source keys. Pass the selected variant and fallback flag via getStaticPaths, then render the same template. The static result needs no runtime database.”
3. **What is the difference between lang and hreflang?** “lang informs language processing for document or element content; hreflang describes a linked URL's language. I don't claim a fallback as a real language alternate.”
4. **How would you avoid indexing duplicate content?** “Pick a policy first: redirect or keep a fallback noindex. The noindex route should remain crawlable and not appear as a genuine translation in the sitemap or hreflang set. Real variants are self-canonical and reciprocal.”
5. **How do logical properties help internationalization?** “They position relative to the flow of text, so a callout's starting border moves from left to right with RTL. They don't translate content or determine the correct dir by themselves.”

## Further reading
- [Astro internationalization](https://docs.astro.build/en/guides/internationalization/)
- [Content collections](https://docs.astro.build/en/guides/content-collections/)
- [Dynamic routes](https://docs.astro.build/en/guides/routing/#dynamic-routes)
- [Logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values)
