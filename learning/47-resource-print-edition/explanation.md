# Theory — Server-rendered Resource Print Edition

Astro render returns a component for an entry; its generated heading IDs are normally local to one document. Combining articles creates a new ID namespace problem. Rather than mutate rendered HTML, use separate static print routes per article, plus an index, as the reference architecture: each document keeps its original heading namespace. This also bounds page size and avoids duplicated scripts. Paged media controls page margins and fragmentation; avoid break-inside on entire long articles.

## Interview questions and sample answers
**Why separate print routes?** Each article retains its own heading namespace, smaller HTML and independent print jobs. A combined edition would require explicit ID and fragment rewriting.

**Why static rendering?** Public content changes at deployment, so request-time rendering adds unnecessary cost.

**What is progressive print enhancement?** The button invokes window.print when JS is available; the document remains readable and browser print works independently.

## Further reading
- [Astro imports](https://docs.astro.build/en/guides/imports/)
- [Astro integration API](https://docs.astro.build/en/reference/integrations-reference/)
- [Astro content collections](https://docs.astro.build/en/guides/content-collections/)
