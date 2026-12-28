# Theory — Optimistic state with a server authority

## Rendering boundary
Astro frontmatter runs on the server at request time for a route marked prerender=false when an adapter is configured. The public archive stays static. A session is an identity handle, not a transactional data store. The server derives the learner ID; client-provided ownership fields are never authoritative.

## Compare-and-swap
Model the record as (owner, track, completed, revision). A revision is not a wall clock. The database atomically compares the submitted revision while writing a new version. A transaction also keeps the canonical conflict read consistent with the update decision. The primary key scopes operations to a single owner/track. A process-local variable or an unconditional last-write-wins update would lose edits across tabs or workers. The reference uses single-host SQLite, not a distributed database.

## Optimistic interaction
Keep confirmed server state separate from tentative presentation. Immediate UI feedback is useful when changes are small and reversible. A 409 is a normal coordination event, not a retry instruction. The user sees the current value and decides again. A dropped connection is ambiguous: the server may have committed before the response disappeared. Stop writes until reconciliation rather than promising rollback.

## Progressive enhancement and privacy
A standard form works before JS loads. An Astro processed script optionally intercepts enhanced forms; delegated handlers survive ClientRouter swaps. The response varies by Accept, not by trust level. Validate both paths identically. Private, no-store protects personal responses from shared caches; strict same-origin checks complement the framework's CSRF defense. An anonymous session is not account authentication or an authorization system for paid/private resources. Configure session persistence, secure cookies and expiry for the intended deployment.

## CSS and accessibility
@starting-style supplies a starting value when an element begins rendering. A status region already exists for announcements; animate only a decorative feedback marker, not visibility of essential text. Browsers without this feature show the same content instantly. aria-busy exposes a pending form; a native disabled button prevents duplicate submissions. Preserve focus when enabling the control again, without forcibly moving it.

## Interview questions and sample answers
1. **Why not store the entire dashboard in Astro sessions?** Sessions identify the requester and are convenient for preferences, but the revision comparison must be atomic at the durable storage boundary. Two requests can read the same session state.
2. **Why 409 rather than automatically replaying?** A conflict indicates that the submitted precondition is no longer true. Replaying can discard another user's or tab's intent. Supply authoritative data and let the user decide.
3. **Why not roll back on every network exception?** The server could have committed successfully. I can revert tentative presentation to the last confirmed snapshot, but must label it uncertain and reread before trusting it.
4. **What does a 303 achieve?** It instructs the browser to follow the mutation with a GET, avoiding accidental form resubmission on refresh.
5. **How would this scale?** Move the same conditional write and unique composite key to a shared transactional database, use durable session storage, add rate limits and lifecycle management, and test actual cross-worker concurrency.
6. **How does an Astro island differ from this enhancement?** An island is useful for a complex component with managed client state. Here each form has just a bounded state machine, so a delegated script plus server-rendered HTML costs less.

## References
- [Astro sessions](https://docs.astro.build/en/guides/sessions/)
- [Astro endpoints](https://docs.astro.build/en/guides/endpoints/)
- [Node SQLite](https://nodejs.org/api/sqlite.html)
- [CSS @starting-style](https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style)
