# Task 33 — Custom Content Loader for a Tool Directory

## Scenario
Add a curated tool directory to the knowledge hub from a local JSON feed, using the Content Layer loader contract rather than importing JSON directly in a page.

## Requirements
Validate every record before replacing the store; use stable IDs independent of ordering; render a static directory with native details for notes; use CSS columns for a short directory of independent cards.

## Acceptance criteria
Duplicate IDs and malformed URLs fail the build; removing a record removes its entry on rebuild; notes open by keyboard; no hydration is shipped.

Run npm run build and verify the feature in preview. Preserve existing routes and keyboard focus.

## Hints
Separate parsing from storage. Consider what happens if validation fails halfway through a refresh.

## Stretch goals
Add fixture tests for duplicate IDs and malformed input; add a second source with namespaced IDs.
