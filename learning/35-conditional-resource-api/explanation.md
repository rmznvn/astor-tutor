# Task 35 — Conditional HTTP Resource API

## Architecture
Expose the public tool directory from Task 33 as an on-demand JSON endpoint that supports conditional GET, and add a small refreshable dashboard.
Serialize once, hash that exact representation, and distinguish a response without a body from an empty JSON response.

## Interview questions and sample answers
Why weak ETags? They identify semantically equivalent representations without promising byte identity across encodings. Why no body on 304? The client already has a cached representation. Why explicitly opt out of prerendering? Conditional requests need request headers at runtime, not build time.

## Alternative approach
Delegate conditional requests to a CDN for immutable static JSON when deployment supports it; application logic is useful when the representation is generated on demand.

## Verification
First GET returns 200 and ETag; matching tag or wildcard returns 304; changed data changes tag; dashboard preserves previous results on network failure; no private data is exposed.
