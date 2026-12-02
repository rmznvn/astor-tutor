# Concepts and interview preparation

Add server-persisted study preferences with a no-JavaScript POST/redirect/GET workflow.

Why POST/redirect/GET?

Refreshing the resulting GET does not repeat the mutation. Why private no-store?

Shared caches must not serve one visitor's personalized HTML to another. Why validate radio values?

HTTP requests can bypass the form.

## Alternative approach
Use a small non-sensitive cookie for this single preference; sessions are useful when the state grows or should remain server-side.

## Review
Explain the build/request/browser boundary, test failure paths, and inspect the network and generated HTML.
