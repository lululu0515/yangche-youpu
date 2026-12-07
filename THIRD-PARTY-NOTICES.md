# Dock rendering reference

Earlier versions of the Dock adapted the optical profile and spring behavior of Kyant0/AndroidLiquidGlass (Backdrop).

- Upstream: https://github.com/Kyant0/AndroidLiquidGlass
- Revision: eb4a0ea2e17542ea28c2e71088f7dd9acf77aad5
- Copyright 2025 Kyant
- License: Apache License 2.0, reproduced in `licenses/AndroidLiquidGlass.txt`.
- Reference files: `backdrop/src/commonMain/kotlin/com/kyant/backdrop/internal/Shaders.kt`, `app/src/commonMain/kotlin/com/kyant/backdrop/catalog/components/LiquidBottomTabs.kt`, and `app/src/commonMain/kotlin/com/kyant/backdrop/catalog/utils/DampedDragAnimation.kt`.

Version 1.5 adapts the supplied coolapk_liquid_glass_dock (5).html demo's default stadium geometry, icon silhouettes, centered swell and lens springs, six-band refraction, and bevel lighting. The adaptation samples live WebView content with SVG backdrop filters. Renderers without SVG backdrop support use translucent blur and highlights.

Version 1.6 retains the demo-inspired geometry and spring motion and uses one precomputed displacement map for the moving lens. Its generator is included in scripts/generate-dock-map.py.

Version 1.7 adapts the user-supplied (5).html demo's six spectral offsets and channel weights for the ink inside the moving lens. Its stadium displacement and directional highlights are precomputed by scripts/generate-dock-map.py.

# Card and sheet glass reference

Version 1.11.7 adapts the optical parameters and press motion of bilalgursen/liquid-glass for the card, sheet and control surfaces.

- Upstream: https://github.com/bilalgursen/liquid-glass
- Copyright 2026 bilalgursen
- License: MIT.
- Reference files: `src/components/liquid-glass/glass-card.tsx` (CARD_OPTICS, TINT, SHADOW), `src/components/liquid-glass/controls/glass/tokens.ts` (light theme surface and frost colours), `src/components/liquid-glass/controls/glass/physics.ts` (PRESS spring, hover swell ratios).
- What is used: the clear-glass recipe (tint over a frosted, slightly saturated backdrop), the three-part rim (1px inner light, top highlight, bottom caustic), the two-layer soft drop shadow, and the press-swell timing curve.
- What is not used: the React components and the WebGL2 shader. This project is dependency-free, hand-written HTML/CSS/JS, so the glass is reproduced with CSS `backdrop-filter` and box-shadow layers instead of a WebGL lens.
