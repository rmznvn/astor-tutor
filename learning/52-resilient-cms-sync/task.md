# Resilient CMS Content Synchronization

## Scenario
Your knowledge hub is deployed as static HTML, but the editorial team maintains resources in a remote CMS. A temporary outage should not destroy a valid content archive. Invalid data or revoked access must stop publication, not be silently hidden by a cache. A deleted resource must disappear on the next successful sync.

## Requirements
- Add a build-side synchronization command, separate from Astro page rendering. Fetch a single, complete public inventory endpoint with a bounded payload; this contract is not a paginated API. Validate IDs, public records, dates and required fields; reject duplicates, drafts and malformed payloads. Sort records deterministically.
- Store one versioned snapshot containing source identity, ETag, last successful confirmation time, state and normalized records. Send If-None-Match on subsequent requests. A 304 confirms the previous data but is invalid without a matching snapshot.
- Apply two attempts at most with a per-attempt timeout; retry only transport failures, 429 or selected transient 5xx responses. Fallback to a matching last-known-good snapshot confirmed no more than 24 hours ago only after temporary failures. Treat 401/403, invalid JSON/schema, unexpected status and mismatched source as hard failures. Never update the confirmation timestamp on fallback.
- Publish a snapshot by atomic rename, keeping metadata and records together; a failed validation must not change the previous file. Replace the whole inventory on success so deletions are honored. Use one sync writer per deployment workspace.
- Register a new build-time collection using Astro's built-in file loader with a parser, not a request-time CMS call. Preserve existing collections in src/content.config.ts. Render a static /cms-resources/ listing with a visible freshness date and stale warning, if applicable. Enforce maximum snapshot age during the build.
- Design a logical horizontal scroll-snap shelf for up to six featured items, with a normal list of all entries below. Native scrolling and Tab navigation must work without JS; optional Previous/Next buttons are shown only after enhancement and never trap focus. Respect reduced motion.
- Use dependency injection for fetch and clock in the sync logic so tests can simulate timeouts/statuses without real waiting. Include a local mock CMS and a CI-ready build command. Do not send a secret to the browser or write it into the snapshot.

## Acceptance criteria
- [ ] 200 stores a valid normalized inventory; 304 reuses it and renews confirmation time; a removed record is removed from the next build.
- [ ] After a timeout or 503 and the retry, a fresh matching snapshot produces a visible stale warning; no valid snapshot or snapshot older than 24h fails.
- [ ] Duplicate IDs, draft rows, 401/403 and invalid payloads fail without mutating the last valid snapshot.
- [ ] No CMS call occurs from browser or Astro request path. No raw credentials or headers appear in dist/ or tracked files.
- [ ] Successful output has stable record ordering and canonical timestamps; build reads the same snapshot as the collection parser.
- [ ] Shelf scrolls on touch and keyboard; controls are real buttons; focus never moves unexpectedly; at 320px document does not overflow.
- [ ] Automated cases cover 200, 304, deletion, duplicate, transient retry+fallback, expiry, auth failure and atomic snapshot survival. Record request counts, snapshot bytes and build wall time for a normal and stale build.

## Hints
1. How can you distinguish a full authoritative inventory from partial or corrupt data?
2. When is an HTTP 304 meaningful? What else must be persisted with the ETag?
3. Why is a file rename safer than writing a JSON file in place?
4. What happens if an editor deletes an item upstream, and your sync merges rather than replaces?
5. Can a static page communicate the age of data without making a live network request?

## Stretch goals
- Add a consistent revision token across paginated CMS requests; reject mixed revisions.
- Restore a verified snapshot between isolated CI builds using a source-scoped cache key and serialize publication.
- Add an upstream webhook that triggers a build with duplicate event suppression and audit logging.
