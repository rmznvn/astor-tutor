# Theory — SVG component imports and icon architecture

## 1. SVG coordinate systems
A viewBox of 0 0 24 24 describes an internal coordinate space. The width and height attributes describe the rendered box. Scaling a 24-unit viewBox to 20 CSS pixels maps each internal unit to 20/24 CSS px. Consistent viewBoxes and stroke weights help icons align across components. currentColor resolves to the element's computed color, allowing icon and text states to stay synchronized.

## 2. Astro SVG imports
A local SVG component is rendered as inline SVG markup by Astro. This is different from an image element pointing to an SVG URL: inline markup permits CSS inheritance and native SVG attributes. The Astro component is not a React component and does not require client hydration. A registry of explicit imports is a small allowlist, not a way to turn untrusted strings into executable markup. Avoid raw SVG HTML injection; graphic files are part of trusted source code.

## 3. Typed component contracts
Given a registry object, keyof typeof registry yields its key names as a TypeScript union. A discriminated union can express that decorative icons do not need a label, whereas informative icons do. This moves an accessibility rule into the component API. Type checking is valuable even though Astro's normal build is not a complete type checker. Run astro check too.

## 4. Accessible navigation and icons
An icon beside a visible link label is decorative. Hide it from assistive technology so the link is announced once. A standalone informative icon needs a meaningful name, and a real button or anchor is required for an action. aria-current=page represents the actual route, not every ancestor. Use text weight or an underline as a non-color indicator. Keyboard focus and forced-colors support are separate from hover.

## 5. Modern color mixing
color-mix blends colors in a specified color space. Oklab is designed for more perceptually uniform interpolation than many legacy spaces, but a mix is not guaranteed to meet contrast requirements. Use deliberate foreground/background colors and measure contrast. Declaration-order fallback keeps the interface usable on older browsers. For repeated small icons inline output avoids a separate network request, at the cost of more HTML; an SVG sprite may be more efficient at scale.

## Interview questions and sample answers
1. **Why prefer SVG over an icon font?** “SVG supports scalable independent shapes, currentColor, and explicit semantics, without shipping a large font or relying on glyph availability. I still measure repeated inline markup and consider a sprite if needed.”
2. **How do you enforce valid icon names?** “Use a static registry and keyof typeof registry. TypeScript catches typos, and only registered trusted files are rendered.”
3. **When should SVG be hidden from screen readers?** “When the adjacent text communicates the same purpose. For standalone information I provide a meaningful name; for actions I label the parent button or link instead.”
4. **How is an Astro SVG different from a React icon?** “Astro renders it to HTML without hydration. I can use it in Astro templates; I can't directly import an Astro component into a React component.”
5. **How do you handle modern CSS support?** “Provide a fallback declaration, enhance it with supported syntax, and verify contrast, keyboard focus and forced-colors rather than assuming a color mix is accessible.”

## Further reading
- [Astro SVG components](https://docs.astro.build/en/guides/images/#svg-components)
- [Astro component props](https://docs.astro.build/en/basics/astro-components/)
- [MDN color-mix](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix)
- [MDN aria-current](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-current)
