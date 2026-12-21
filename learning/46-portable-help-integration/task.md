# Portable Help Center Integration

## Scenario
Package a reusable help page with Astro injectRoute and responsive fluid typography.

## Requirements
Create a local Astro integration that injects a static help route at a configurable, validated single-segment path. Keep help content outside src/pages, preserve existing integrations, use native details for FAQs, and use clamp for fluid typography. Avoid collisions with existing routes and avoid global scripts.

## Acceptance criteria
- [ ] Default /help/ works after build; changing the option to support creates /support/ instead. Invalid paths throw during configuration. Existing routes still work. FAQ works with JS disabled, focus is visible and text remains readable at 200% zoom.

## Hints
Which integration hook receives injectRoute? How can a module-relative URL locate an entrypoint? Which native element handles expandable answers?

## Stretch goals
Add configurable FAQ data through a virtual module and test two integration configurations.
