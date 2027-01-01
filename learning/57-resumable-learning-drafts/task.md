# Resumable Learning Drafts & Schema Migration

## Scenario
Learners write exercise notes before committing their implementation. Refreshing or navigating between Astro pages must not destroy drafts, and a future storage format must preserve old notes. Drafts are intentionally local to this browser, not synced to a user account.

## Requirements
- Generate a static editor route per stable exercise ID using getStaticPaths; link it from existing resources. Reuse your resource catalog or use two explicit fixtures if prior tasks are not implemented.
- Implement an IndexedDB v1 store containing {id,text}; migrate to v2 {id,text,revision,updatedAt}. Migration is transactional; if an old record is malformed, abort, preserve the old database and show a recovery error rather than silently deleting it.
- Keep a bounded text length (20,000 characters); use one serialized autosave writer per editor, a 350ms debounce, and manual Save. Capture the latest text without allowing an older asynchronous completion to mark newer text saved. Commit the write before reporting success.
- Compare the expected revision inside a readwrite transaction; if another tab wrote a new revision, pause autosave, preserve unsaved text, and let the user explicitly reload the saved copy or copy their local text first. Do not silently overwrite.
- Handle quota errors, blocked upgrades, versionchange, unavailable storage and navigation. Use Astro processed script and a custom element lifecycle; clean up timers and warn about unsaved changes on hard navigation. Keep editor routes outside ClientRouter (or implement a tested soft-navigation guard); do not claim pagehide guarantees persistence.
- Use CSS anchor positioning for a decorative save-status marker attached to the Save button, with normal-flow fallback. Keep live status text independent; labels, focus styles and reduced motion are mandatory.
- Test with fake-indexeddb and Vitest; browser checks for two routes, two tabs, reload, blocked upgrades and storage failures.

## Acceptance criteria
- [ ] v1 draft migrates with the same text and a defined revision; malformed v1 upgrade does not delete data.
- [ ] Saving and reloading restore the correct ID only; late completion does not mark newer text saved.
- [ ] Two stale editors produce a conflict, not silent last-write-wins; local text stays available.
- [ ] Failed writes report unsaved state; retry possible; a user can copy notes even when storage is unavailable.
- [ ] Native text input and copy work without custom keyboard shortcuts; no-JS shows an honest fallback; no network sends draft text.
- [ ] 320px, 200% zoom and reduced motion usable; anchor unsupported fallback remains visible.
- [ ] Tests and production build pass; measure autosave transaction duration and number of writes for a burst of typing.

## Hints
What happens if the transaction's request succeeds but the transaction later aborts? Why does a schema upgrade need an exclusive lock? What identifies a stale write? What state survives disconnecting a custom element? Which information should remain readable without CSS enhancement?

## Stretch goals
- Export/import explicitly validated versioned JSON; never import executable HTML.
- Add a merge/diff interface for conflicts and a storage persistence request using navigator.storage.persist().
- Add encrypted account sync as a separate design exercise; explain the threat model.
