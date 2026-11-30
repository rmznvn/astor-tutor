# Task 33 — Custom Content Loader for a Tool Directory

## Architecture
Add a curated tool directory to the knowledge hub from a local JSON feed, using the Content Layer loader contract rather than importing JSON directly in a page.
Separate parsing from storage. Consider what happens if validation fails halfway through a refresh.

## Interview questions and sample answers
Why use stable IDs? They preserve identity across reorderings and allow references to survive. Why validate before clearing? A malformed feed should not partially replace a previously valid dataset. Why use a loader instead of a page import? It centralizes ingestion and makes entries available through getCollection.

## Alternative approach
Use the built-in file loader for simple JSON arrays; a custom loader is justified when normalization or multiple sources are needed.

## Verification
Duplicate IDs and malformed URLs fail the build; removing a record removes its entry on rebuild; notes open by keyboard; no hydration is shipped.
