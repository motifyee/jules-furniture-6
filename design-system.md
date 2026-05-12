# Damietta Furniture Design System

## 1. Core Principles: Spatial Confidence

Furniture cannot be experienced through a screen. Every decision in this design system exists to replace the tactile and spatial experience of a physical showroom.
- **Visual Context**: Photography must convey scale and spatial fit (lifestyle shots are required).
- **Material Language**: Close-up texture shots required for all surfaces. Swatches must be real photos, not CSS colors.
- **Dimensional Clarity**: Diagrams and explicit doorway/room fit notes are mandatory to remove spatial anxiety.
- **Craft Evidence**: Leverage Damietta provenance and workshop photography as core trust signals.

## 2. Design Tokens (`tokens.css`)

Tokens map directly to CSS custom properties. They form the base of the design, which is fully configurable per personality.
- **Typography Scales**: Fluid types scaling using `clamp()` logic (`--text-xs` through `--text-display`).
- **Colors**: Semantic naming like `--color-background`, `--color-accent`, and specific `--material-*` tokens to guarantee consistency across wood and fabric rendering.
- **Shadows & Radius**: Scales from `xs` to `organic`/`hover` arrays, overridden in specific brand personalities (e.g. sharp corners in Luxe Editorial vs blob-shapes in Mediterranean Warmth).

## 3. Brand Personalities

The base system (`base.css` / `tokens.css`) requires a data-attribute on the HTML tag: `<html data-personality="artisan-heritage">`.
The five provided CSS files map to this attribute to completely override the site's aesthetic without changing DOM structure.

1. **Artisan Heritage**: Warm, craft narrative, serif authority.
2. **Luxe Editorial**: Dark obsidian, high-contrast, slow cinematic motion.
3. **Scandinavian Modern**: Clean, light, minimal whitespace.
4. **Mediterranean Warmth**: Organic curves, terracotta accents, diffused shadows.
5. **Bold Contemporary**: High contrast monochrome, architectural typography.

## 4. Accessibility (WCAG 2.1 AA)

- **Contrast**: Text contrast relies on personality overrides but must test at 4.5:1 minimum.
- **Focus**: `focus-visible` outline mapped globally across personalities.
- **Reduced Motion**: All `--dur-*` tokens zeroed out within `@media (prefers-reduced-motion: reduce)`.
- **Form Semantics**: Full ARIA support for components like the swatch grid (`role="radiogroup"`) and sticky cart bar (`aria-live="polite"`).

## 5. RTL / Arabic Support

- Native logic mapping via CSS logical properties (`margin-inline`, `padding-block`).
- `<html dir="rtl">` engages explicit flips tracked in `rtl.css` for carousels, breadcrumbs, and form alignments.
- Brand personality typefaces fallback properly to Noto Kufi, Cairo, Tajawal, etc., maintaining the character of the design in the Arabic layout.

## 6. Components (`components.css`)

All components use BEM methodology.
- `.product-card`: Contains quick add overlay, alternate lifestyle image swap on hover, and wishlist state.
- `.swatch-grid`: Translates `<input type="radio">` into image-based swatches.
- `.dimension-diagram`: Responsive CSS-styled SVGs mapping out scale.

## 7. Performance & Conversion Architecture

- **Sticky Cart**: Always follows the user to capture intent.
- **LCP Optimization**: Primary hero images use `fetchpriority="high"` and `loading="eager"`.
- **Trust Elements on PDP**: Return policies and delivery times must be strictly proximal to the Add to Cart CTA.
