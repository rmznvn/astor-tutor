# Concepts and interview preparation

Allow readers to export a filtered public glossary as a spreadsheet-friendly CSV without hydrating a UI.

Why on-demand rendering?

Query parameters vary per request, unlike a prerendered file. Why quote every CSV field?

Delimiters and embedded newlines must remain data; quoting alone does not stop spreadsheet formulas.

## Alternative approach
For a fixed full export, prerender a CSV endpoint and use a simple download link.

## Review
Explain the build/request/browser boundary, test failure paths, and inspect the network and generated HTML.
