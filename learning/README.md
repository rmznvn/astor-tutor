# Learning roadmap

These tasks are intentionally cumulative.

## How each task is organized

Every task folder contains:

```text
README.md
task.md
explanation.md
solution.md
```

Use them in this order:

1. `task.md` — build it yourself first.
2. `explanation.md` — understand the architecture and concepts.
3. `solution.md` — compare your work with the complete reference solution.

The working Astro application stays in `src/`. The `learning/` folder is your study material and reference.

## Task order

### 01 — Content Collection
Build a reusable Latest Resources section from local content entries.

### 02 — Dynamic Routes
Turn those resources into real detail pages with a sticky TOC, reading progress, and Previous/Next navigation.

### 03 — React Filtering
Build a filterable resource library and use React only for the interactive state.

### 04 — Responsive Images
Use `astro:assets`, collection image schemas, responsive images, loading priority, and performance-friendly image UI.

### 05 — Slots and Component API
Design a reusable section component with default/named slots, optional wrappers, semantic composition, and modern CSS.

### 06 — Static Pagination
Build a paginated archive with `paginate()`, catch-all routes, accessible navigation, and progressive CSS animation.

### 07 — View Transitions
Add `ClientRouter`, shared transitions, and correct page lifecycle handling without turning the project into an SPA.

### 08 — JSON Endpoint
Create a static JSON endpoint from the collection and a browser-side “Surprise me” feature with native dialog UI.

### 09 — SEO, RSS, Sitemap, and Share UX
Add production metadata, canonical URLs, JSON-LD, RSS, sitemap generation, and a lightweight Copy Link interaction.

### 10 — Astro i18n and bilingual landing page
Add English/Russian routes, a language switcher, typed translation dictionaries, accessible language-aware UI, and localized SEO metadata without changing existing resource routes.


### 11 — Global Search & Command Palette
Build an accessible ⌘K/Ctrl+K search overlay using a minimal Astro Content Collection index and a React island, with keyboard navigation, native dialog, modern CSS, and progressive enhancement.


### 12 — Middleware & Request Context
Use Astro middleware, typed locals, request IDs, safe headers, and development diagnostics.

### 13 — Astro Actions & Feedback Form
Build a validated progressively enhanced feedback form with Astro Actions and accessible error/success states.

### 14 — Typed Environment Configuration
Separate public and server environment variables with a type-safe schema and prevent secret leakage.

### 15 — MDX Component Library
Add MDX and build reusable authoring components for callouts, demos, and documentation content.

### 16 — Server Islands & Personalized UI
Use `server:defer` to isolate personalized request-time UI while keeping the surrounding page fast and cacheable.

### 17 — Caching, Headers & Performance Budget
Design cache policies for static/data/dynamic responses and practice rendering-performance techniques.

### 18 — 404, Error States & Resilient UX
Build recovery-oriented 404 and empty/error states with high-contrast and accessibility testing.

### 19 — Testing with Vitest & Playwright
Add unit and end-to-end tests for search logic, keyboard interaction, 404 behavior, and mobile overflow.

### 20 — URL-synced Reading List
Build a shareable, accessible Read Later tray using Astro HTML, localStorage, URLSearchParams, ClientRouter lifecycle, and container queries.

### 21 — URL-first Faceted Resource Filters
Build shareable topic and difficulty filters on the resource library using GET form controls and URLSearchParams.

### 22 — Related Content & Backlinks
Derive a build-time relationship graph from the existing content collection and render related articles and incoming references.

### 23 — Accessible Screenshot Gallery
Create a reusable Astro gallery with optimized thumbnails and a native dialog viewer, keyboard controls and focus restoration.


### 24 — Downloadable Event Calendar Feed
Generate an accessible .ics calendar download from typed events with an Astro static endpoint and responsive CSS Grid.

### 25 — Accessible Reading Progress & Section Bookmarks
Add native progress semantics and shareable heading anchors to articles, with ClientRouter-safe event handling and modern scrolling CSS.

### 26 — Build-time Content Quality Audit
Audit collection-wide metadata and relationships with a pure TypeScript validator, Astro build artifact, CI-friendly checker and container-query checklist.

### 27 — Accessible Code Snippet Toolbar
Documentation readers need copyable code examples with visible language labels, a confirmation message and robust navigation when Astro ClientRouter swaps pages.

### 28 — Responsive Feature Comparison from Content
A frontend knowledge hub needs a comparison matrix for Astro, React and Webflow techniques, authored in typed content and usable on narrow screens.

### 29 — Offline Reading Pack with Service Worker
Users want to save a small set of already-public article pages for offline reading without converting the Astro site into a full PWA.

### 30 — Typed Release Notes & Native Disclosure
Build a release history for the knowledge hub from a dedicated Astro content collection, with expandable details and CSS grid timeline.

### 31 — Markdown External Link Policy
Add a build-time remark plugin that annotates external Markdown links, with a CSS-only visual indicator and accessible link text.

### 32 — Custom Astro Integration & Build Metrics
Create a local Astro integration that reports generated page sizes after a static build, plus a native interactive report viewer using CSS meter styling.

### 33 — Custom Content Loader for a Tool Directory
Add a curated tool directory to the knowledge hub from a local JSON feed, using the Content Layer loader contract rather than importing JSON directly in a page.

### 34 — Custom Client Directive & Study Timer
Create an Astro integration with a custom hydration directive that starts a React study timer only when the browser is idle, with a bounded fallback.

### 35 — Conditional HTTP Resource API
Expose the public tool directory from Task 33 as an on-demand JSON endpoint that supports conditional GET, and add a small refreshable dashboard.

### 36 — Typed Glossary & Native Popovers
Add a glossary to the knowledge hub with static term pages and contextual definitions.

### 37 — Server-rendered CSV Export & Download Controls
Allow readers to export a filtered public glossary as a spreadsheet-friendly CSV without hydrating a UI.

### 38 — Astro Sessions & Study Preferences
Add server-persisted study preferences with a no-JavaScript POST/redirect/GET workflow.

### 39 — Accessible Learning Dashboard
Compose typed progress cards from derived build-time data, organize CSS with cascade layers, and progressively enhance an accessible unfinished-track filter.

### 40 — Internationalized Content Fallbacks
Resolve translated content by stable keys, generate localized routes and honest fallback pages with language-aware metadata and logical CSS.

### 41 — Secure Content Preview Workflow
Add an isolated on-demand editor preview with runtime-only draft data, scoped expiring server authorization, private cache headers, and a reduced-motion entry transition.

### 42 — Typed SVG Icon System & Navigation
Create a typed registry of local SVG components, accessible icon semantics, route-aware navigation and CSS color mixing.

### 43 — Release History with Page Partials
Extend the release archive with bounded server-rendered HTML fragments, progressive load-more links, failure recovery, and scoped decorative CSS.

### 44 — Live Content Collections & Workshop Availability
Use Astro live loaders for request-time workshop data with validation, distinct availability/error states, and a registered CSS percentage property.

### 45 — Component Pattern Catalog with Glob Imports
Discover local Astro UI patterns at build time and display an accessible component catalog using CSS subgrid.

### 46 — Portable Help Center Integration
Package a reusable help page with Astro injectRoute and responsive fluid typography.

### 47 — Server-rendered Resource Print Edition
Generate a dedicated static print edition from existing resources with Astro render, scoped print CSS and progressive print controls.

### 48 — Local Variable Fonts & Reading Controls
Configure Astro Fonts API with a local variable font, fluid reader typography, a native size chooser and measured loading performance.

### 49 — Legacy Resource Redirects & Recovery
Validate old resource aliases, serve true HTTP redirects and meaningful 404 recovery using named CSS Grid areas.

### 50 — Astro Component Contract Tests
Render a shared Astro-only resource preview with the experimental Container API and verify semantic markup, escaped text and optional slots with Vitest.

### 51 — Optimistic Study Progress & Conflict Resolution (Middle+)
Extend the private study dashboard with session-scoped SQLite revisions, atomic compare-and-swap writes, optimistic form enhancement and CSS entry transitions.

### 52 — Resilient CMS Content Synchronization (Advanced)
Separate CMS acquisition from static rendering with validated atomic snapshots, conditional HTTP requests, bounded stale fallback, tests and an accessible scroll-snap shelf.

### 53 — Adaptive Rendering & Performance Regression Pipeline (Advanced / senior-oriented)
Prerender an editorial insights page, hydrate a bounded comparison island on visibility, animate native disclosure with intrinsic-size CSS, and gate production payload and layout stability in CI.

### 54 — Secure Resource Embed & CSP Boundary (Middle+ · 2–3 hours)
Publish a shareable, isolated resource card for partner websites without exposing private study state.

### 55 — Versioned Search Index & Race-safe Retrieval (Advanced · 3–4 hours)
Scale the resource search from Task 11 using a bounded, versioned static index and a worker with stale-response protection.

### 56 — Release Manifest & Deployment Integrity Gate (Advanced / senior-oriented · 3–4 hours)
Prevent broken knowledge-hub releases by checking generated routes and immutable assets before publication.

### 57 — Resumable Learning Drafts & Schema Migration (Middle+ · 2–3 hours)
Add a browser-local editor with IndexedDB upgrades, revision-safe autosaving, recovery interactions and CSS anchor positioning.

### 58 — Dependency-aware Learning Paths & Cycle Detection (Advanced · 3–4 hours)
Validate prerequisite graphs in the Content Layer, derive deterministic learning levels and build an accessible completion simulator with named CSS Grid lines.

### 59 — Privacy-aware Performance Monitoring (Advanced / senior-oriented · 3–4 hours)
Add opt-in Web Vitals collection, bounded deduplicated telemetry, coarse aggregate reporting and relative-color CSS decoration.

## Rule

Try the task before opening `solution.md`.

Each task practices Astro plus a different set of modern CSS, interaction, accessibility, architecture, and performance techniques.
