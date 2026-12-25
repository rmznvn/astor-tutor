# Reference solution — Local Variable Fonts & Reading Controls

Use Astro 6+; do not upgrade your earlier project blindly. A compatible adapter and Node version are required. This reference is not locally build-tested.

## 1. Asset setup
Obtain the official Inter variable WOFF2 from the [Inter release](https://github.com/rsms/inter/releases) or your own licensed variable font. Verify its weight range (InterVariable 100–900) and glyph coverage. Save it at src/assets/fonts/InterVariable.woff2 and retain its OFL license alongside it. Do not copy a random font from a commercial website. The file is a prerequisite for the reference, not bundled in this task.

Merge this into your existing astro.config.mjs:

```js
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  // Preserve previous adapter, integrations, i18n, etc.
  fonts: [{
    name: 'Inter',
    cssVariable: '--font-reader',
    provider: fontProviders.local(),
    fallbacks: ['sans-serif'],
    options: {
      variants: [{
        src: ['./src/assets/fonts/InterVariable.woff2'],
        weight: '100 900',
        style: 'normal',
      }],
    },
  }],
});
```

Do not add a second defineConfig export. Keep existing font families only if necessary; remove redundant old remote stylesheet or @font-face declarations after verifying their usages.

## 2. Create src/components/ReadingTypography.astro

```astro
---
interface Props { id: string }
const { id } = Astro.props;
// Use a unique stable ID if more than one instance exists on a page.
---
<section class="reader">
  <fieldset class="reader-options">
    <legend>Text size</legend>
    <label><input type="radio" name={id} value="normal" checked /> Standard</label>
    <label><input type="radio" name={id} value="large" /> Large</label>
  </fieldset>
  <div class="reader-content">
    <slot />
  </div>
</section>
<style>
  .reader {
    font-family: var(--font-reader, system-ui), sans-serif;
    --normal-size: clamp(1rem, .93rem + .35vw, 1.125rem);
    --large-size: clamp(1.2rem, 1.1rem + .5vw, 1.45rem);
    min-inline-size: 0;
  }
  .reader-options {
    border: 1px solid currentColor;
    border-radius: .5rem;
    padding: .75rem;
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
  }
  .reader-options label { display: inline-flex; align-items: center; gap: .4rem; min-height: 44px; }
  .reader-options input { accent-color: #2757a0; }
  .reader-options input:focus-visible { outline: 3px solid currentColor; outline-offset: 3px; }
  .reader-content {
    font-size: var(--normal-size);
    line-height: 1.7;
    font-weight: 400;
    max-inline-size: 68ch;
    overflow-wrap: anywhere;
    margin-inline: auto;
  }
  .reader-options:has(input[value="large"]:checked) + .reader-content {
    font-size: var(--large-size);
  }
  @supports not selector(:has(*)) {
    .reader-options { display: none; }
  }
  .reader-content :global(h2), .reader-content :global(h3) {
    line-height: 1.25;
    font-weight: 650;
  }
  .reader-content :global(pre) {
    max-inline-size: 100%;
    overflow: auto;
    font-size: .9em;
  }
</style>
```

This uses :has() to relate the checked input inside the fieldset to its sibling panel. On browsers without :has(), the default remains readable and the nonfunctional chooser is hidden. No persistence in this exercise.

## 3. Connect to your existing article layout
In the existing layout's frontmatter import Font from astro:assets and ReadingTypography. Inside the existing head:

```astro
<Font cssVariable="--font-reader" preload />
```

Use the component around the article body rather than replacing the page:
```astro
<ReadingTypography id={'reader-' + resource.id}>
  <Content />
</ReadingTypography>
```

If Font is used in a shared layout, preload only when the layout is rendering an article; pass a boolean preload prop or use a dedicated article layout. Keep the actual heading and TOC structure. Do not nest a new html/head/body within the existing document. Add no new client-side script.

## 4. Measure and verify

Run npm run build and npm run preview. Compare before/after with cache disabled and throttling. Check requests (including duplicate preload), transferred bytes, rendered fonts for both English and Russian, and layout shifts. Block the font in DevTools and verify the fallback. Test radios with Space and arrow keys, 320px viewport, 200% zoom, and horizontal scrolling inside long code blocks only. Record actual numbers in your own notes.

## Alternative
Use conventional @font-face with a local WOFF2 and explicit font-display, or Fontsource package CSS in Astro 5. Set the weight range and appropriate fallback manually. Compare transfer and maintenance cost; avoid double-loading both systems.
