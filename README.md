# Astro Tutor

Practice repository for learning Astro through realistic frontend features.

## Goal

Build one evolving Astro project while practicing production-style functionality, modern CSS, UI interaction, accessibility, performance, React islands, routing, content architecture, and deployment-oriented features.

## Learning structure

Each task lives in `learning/` and contains:

```text
README.md
task.md
explanation.md
solution.md
```

Work in this order:

1. Read `task.md`.
2. Build the feature yourself in `src/`.
3. Commit your attempt.
4. Read `explanation.md`.
5. Compare your implementation with `solution.md`.
6. Refactor only after you understand the differences.

## Current roadmap

- 01 Content Collection
- 02 Dynamic Routes
- 03 React Filtering
- 04 Responsive Images
- 05 Slots and Component API
- 06 Static Pagination
- 07 View Transitions
- 08 JSON Endpoint
- 09 SEO, RSS, Sitemap, and Share UX
- 10 Astro i18n and bilingual landing page

- 11 Global Search & Command Palette
- 12 Middleware & Request Context
- 13 Astro Actions & Feedback Form
- 14 Typed Environment Configuration
- 15 MDX Component Library
- 16 Server Islands & Personalized UI
- 17 Caching, Headers & Performance Budget
- 18 404, Error States & Resilient UX
- 19 Testing with Vitest & Playwright

- 21 URL-first Faceted Resource Filters
- 22 Related Content & Backlinks
- 23 Accessible Screenshot Gallery

- 24 Downloadable Event Calendar Feed
- 25 Accessible Reading Progress & Section Bookmarks
- 26 Build-time Content Quality Audit
- 27 Accessible Code Snippet Toolbar
- 28 Responsive Feature Comparison from Content
- 29 Offline Reading Pack with Service Worker

- 30 Typed Release Notes & Native Disclosure
- 31 Markdown External Link Policy
- 32 Custom Astro Integration & Build Metrics

- 33 Custom Content Loader for a Tool Directory
- 34 Custom Client Directive & Study Timer
- 35 Conditional HTTP Resource API

- 36 Typed Glossary & Native Popovers
- 37 Server-rendered CSV Export & Download Controls
- 38 Astro Sessions & Study Preferences

- 39 Accessible Learning Dashboard
- 40 Internationalized Content Fallbacks
- 41 Secure Content Preview Workflow

- 42 Typed SVG Icon System & Navigation
- 43 Release History with Page Partials
- 44 Live Content Collections & Workshop Availability

- 45 Component Pattern Catalog with Glob Imports
- 46 Portable Help Center Integration
- 47 Server-rendered Resource Print Edition

- 48 Local Variable Fonts & Reading Controls
- 49 Legacy Resource Redirects & Recovery
- 50 Astro Component Contract Tests
- 51 Optimistic Study Progress & Conflict Resolution
- 52 Resilient CMS Content Synchronization
- 53 Adaptive Rendering & Performance Regression Pipeline

- 54 Secure Resource Embed & CSP Boundary
- 55 Versioned Search Index & Race-safe Retrieval
- 56 Release Manifest & Deployment Integrity Gate
- 57 Resumable Learning Drafts & Schema Migration
- 58 Dependency-aware Learning Paths & Cycle Detection
- 59 Privacy-aware Performance Monitoring

New tasks continue the same project rather than creating a new Astro app.

## Local setup

```bash
npm install
npm run dev
```

Before considering a task complete:

```bash
npm run build
```

## Suggested Git workflow

Create a branch per task:

```bash
git switch main
git pull
git switch -c task/04-responsive-images
```

After finishing:

```bash
git add .
git commit -m "Complete task 04 responsive images"
git push -u origin task/04-responsive-images
```

Then open a pull request into `main`.


### Task 20 — URL-synced Reading List
See [learning/20-url-synced-reading-list](learning/20-url-synced-reading-list) for a shareable reading-list exercise.
