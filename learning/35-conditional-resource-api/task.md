# Task 35 — Conditional HTTP Resource API

## Scenario
Expose the public tool directory from Task 33 as an on-demand JSON endpoint that supports conditional GET, and add a small refreshable dashboard.

## Requirements
Use an SSR-capable adapter; generate a deterministic weak ETag from sorted public records; respond with 304 and no body for matching If-None-Match; provide a manual refresh UI with status and CSS light-dark() tokens.

## Acceptance criteria
First GET returns 200 and ETag; matching tag or wildcard returns 304; changed data changes tag; dashboard preserves previous results on network failure; no private data is exposed.

Run npm run build and verify the feature in preview. Preserve existing routes and keyboard focus.

## Hints
Serialize once, hash that exact representation, and distinguish a response without a body from an empty JSON response.

## Stretch goals
Add HEAD support and automated HTTP tests; measure bytes saved across repeated requests.
