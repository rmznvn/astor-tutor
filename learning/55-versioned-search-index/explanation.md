# Theory — Versioned Search Index & Race-safe Retrieval

A worker isolates CPU work from the main thread but structured cloning and startup still cost time. Build-time indexing makes a public search representation deterministic. Sequence IDs protect against out-of-order replies even when cancellation is unavailable. Content visibility can skip offscreen rendering but must not remove semantic content.

## Interview questions and sample answers
Why not fetch on every keystroke? A bounded static index is reusable and avoids server load. Why version the protocol? Deployments can temporarily mix assets; reject incompatible shapes. Why cap results? DOM rendering can dominate search cost even when matching is fast.

## References
- [Astro endpoints](https://docs.astro.build/en/guides/endpoints/)
- [Astro middleware](https://docs.astro.build/en/guides/middleware/)
- [MDN web platform reference](https://developer.mozilla.org/en-US/docs/Web)
