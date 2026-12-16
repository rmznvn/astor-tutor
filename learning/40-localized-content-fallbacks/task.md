# Internationalized Content Fallbacks

## Scenario
Your knowledge hub has English source guides; translators publish Russian versions gradually. A Russian reader should get a predictable URL and an honest message if a translation is unavailable. Extend Task 10 without renaming the original resource routes.

## Requirements
- Keep the existing Astro English/Russian i18n configuration, with English unprefixed (Task 10). Add a typed Markdown guide collection using stable translation keys, locales and titles. Separate translation identity from collection entry ID and translated title.
- Add English guides for “routing” and “islands”, and one Russian translation for “routing”. Reject duplicate key/locale pairs and groups without an English source at build time.
- Generate /guides/[key]/ and /ru/guides/[key]/ with static paths using the same view component. Unknown keys must return the real 404.
- Choose the requested locale when available; otherwise render the English content with a visible Russian notice. Set the document language to the UI locale and the article language to its actual language.
- Add a language switcher preserving the stable guide key. Indicate the current route, and distinguish real translations from fallback links. Use locale URL helpers rather than guessing prefixes.
- For real translations, provide self-canonical links and reciprocal hreflang for existing translations only. Mark the Russian fallback page noindex and omit it from the alternate set and sitemap. Configure a real site origin before deployment.
- Style the notice and switcher using logical inline/block properties; test wrapping at narrow widths, readable contrast and focus visibility. Navigation must work without client JS.

## Acceptance criteria
- [ ] English routing and Russian routing show their own text and titles; switching preserves the article.
- [ ] Russian islands shows English content, a Russian notice and the correct nested language attribute.
- [ ] The switcher identifies the current route; a missing translation is not presented as a real alternate.
- [ ] Canonical and hreflang are absolute and consistent; fallback is noindex, excluded from sitemap, and not advertised as a Russian translation.
- [ ] Adding a real Russian islands translation removes the notice after rebuild, switches metadata, and makes the page indexable.
- [ ] Unknown keys 404. Duplicate translations or a Russian-only key fail the build with actionable messages.
- [ ] Keyboard works with JS off. Verify 320px width and temporarily force RTL in devtools to check logical spacing. Existing routes and build still work.

## Hints
1. Do you want to associate translations by filename, title, or immutable key?
2. Build an index of all variants before generating static routes. How could you detect ambiguous variants early?
3. Separate the language of the navigation from the language of the article being read.
4. Think about why a fallback cannot be advertised as a genuine translated page to a search engine.
5. Which CSS properties follow the document's inline direction?

## Stretch goals
- Add an overview of translation coverage and a CI check for translations missing after a deadline.
- Generate sitemap exclusions from the content data rather than a fixture list.
- Add another locale (including a true RTL language only if you can provide correct translations); update locale types, copy, direction, and tests.
