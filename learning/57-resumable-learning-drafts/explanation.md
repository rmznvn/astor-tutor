# Theory — Browser persistence and lifecycle

## Astro boundaries
getStaticPaths creates public HTML for known IDs. The editor is a small browser capability, so a processed script is sufficient; a React island would add runtime without improving the persistence contract. Custom elements initialize when mounted and remove listeners/timers when disconnected, including ClientRouter swaps.

## Transactions and migration
IndexedDB version changes run inside an exclusive upgrade transaction. Convert records using a cursor or a library's upgrade flow; abort on unexpected schema. A successful individual request is not proof that the transaction committed. Wait for transaction completion. Other tabs must close their old connection on versionchange so an upgrade can proceed. Never delete a user's database to fix a migration error.

## Revisions and autosave
A revision belongs to a persisted record. A readwrite transaction serializes conflicting writes to the store; read the current revision and conditionally write inside that transaction. Debouncing reduces writes but creates a window of unsaved work. A single writer drains pending changes in order and checks the actual editor text against its confirmed snapshot. An interrupted tab cannot guarantee completion at unload.

## Accessible decoration
CSS anchor positioning lets an absolutely positioned element align with a named anchor. A decorative marker is a good progressive enhancement: status lives in an ordinary live region and the marker can fall back to inline display. Do not hide the only save feedback inside a visual badge. Do not announce every keystroke.

## Interview questions
1. **Why IndexedDB over localStorage?** It is asynchronous, supports structured records and transactions, and enables migrations. localStorage is synchronous and offers no atomic read/compare/write across tabs.
2. **Why not resolve when put succeeds?** A transaction can still abort because of quota or another failure. Only completion confirms durability at the browser's transaction boundary.
3. **How do you avoid stale save state?** Serialize writes, compare revisions atomically, and distinguish the current text from the last confirmed text. Pause when another writer wins.
4. **What can you promise at unload?** Not guaranteed persistence. Flush during normal interaction and navigation when possible; warn or allow copying when dirty.
5. **Does browser-local mean secure?** Same-origin scripts can read the storage; browser eviction, shared devices and private browsing can affect availability. Do not store secrets or promise backup.
6. **Why use a custom element?** It scopes lifecycle and DOM state to an editor instance without a framework, and naturally reconnects after Astro navigation.

References: [Astro routing](https://docs.astro.build/en/guides/routing/), [Astro scripts](https://docs.astro.build/en/guides/client-side-scripts/), [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), [CSS anchor positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning).
