# Theory — Release Manifest & Deployment Integrity Gate

Build artifacts are the deployable contract. A manifest hashes bytes for reproducibility, not authenticity unless signed. Parse HTML instead of regex because entities and attributes affect URLs. Resolve URLs relative to the document and distinguish external, static and intentionally dynamic destinations. A CI gate must return nonzero while preserving diagnostics.

## Interview questions and sample answers
Why not crawl production only? Predeployment checks prevent publishing known failures; production smoke tests complement them. Why not hash server output? It can contain private code and runtime configuration. Why allowlist dynamic paths? Static analysis cannot establish their runtime behavior; integration tests must cover them.

## References
- [Astro endpoints](https://docs.astro.build/en/guides/endpoints/)
- [Astro middleware](https://docs.astro.build/en/guides/middleware/)
- [MDN web platform reference](https://developer.mozilla.org/en-US/docs/Web)
