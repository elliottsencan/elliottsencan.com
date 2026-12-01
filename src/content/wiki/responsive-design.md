---
title: Responsive design
summary: >-
  Responsive design is shifting away from viewport breakpoints toward intrinsic,
  component-aware CSS techniques like container queries, fluid clamp() values,
  and scroll-driven animations that let elements adapt to their own context.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp
  - 2026-04/2026-04-30t231909-the-great-css-expansion
  - 2026-04/2026-04-30t231931-50-best-font-combinations-for-graphic-design
  - 2026-05/2026-05-02t145719-micrographics-templates-design-layouts
  - 2026-05/2026-05-05t091632-building-websites-with-llms
  - 2026-05/2026-05-05t183935-type-scale-graphs
  - 2026-05/2026-05-06t163329-multi-stroke-text-effect-in-css
  - >-
    2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with
  - >-
    2026-06/2026-06-30t213959-why-css-style-queries-are-a-bigger-deal-than-you-think
  - 2026-07/2026-07-16t052353-boundary-aware-styling-in-css
  - 2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale
compiled_at: '2026-12-01T08:34:17.758Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4005
    output_tokens: 715
    cache_creation_input_tokens: 0
    cache_read_input_tokens: 0
  model: claude-sonnet-4-6
  pricing:
    model: claude-sonnet-4-6
    input_per_million: 3
    output_per_million: 15
    cache_read_per_million: 0.3
    cache_write_5m_per_million: 3.75
    priced_at: '2026-04-30'
  cost_usd: 0.02274
---
The classical responsive design model centers on viewport breakpoints: at certain screen widths, layouts and type sizes snap to different values. That model is under sustained revision. [Amit Sheen](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) argues that component-first UIs should replace viewport-based media queries almost entirely, using intrinsic layout primitives, container queries, and container units instead. Media queries, in this framing, are reserved for device capabilities and user preferences, not layout thresholds.

Fluid typography is the clearest expression of this shift. Rather than jumping between fixed sizes at breakpoints, `clamp()` interpolates continuously between a minimum and maximum value across a viewport range. [Adrian Bece](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) covers the underlying math and flags an accessibility concern: using `rem` units inside `clamp()` preserves the user's browser font-size preference, while `px` values override it. The [Utopia type scale graph](/reading/2026-05/2026-05-05t183935-type-scale-graphs) makes the relationships within a fluid modular scale visible, plotting every step across the viewport range. A [browser-based clamp calculator](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) goes further, generating ready-to-use values with built-in WCAG 1.4.4 zoom checks and export to CSS, Tailwind, SCSS, or JSON.

Beyond layout and type, the CSS platform itself is expanding to handle interactions that previously required JavaScript. [Pavel Laptev](/reading/2026-04/2026-04-30t231909-the-great-css-expansion) documents native CSS support for anchor positioning, popovers, scroll-driven animations, and view transitions, displacing large JS libraries. [CSS style queries](/reading/2026-06/2026-06-30t213959-why-css-style-queries-are-a-bigger-deal-than-you-think) now have Baseline browser support, letting components react to parent CSS custom properties as stateful design tokens without a build step. The `view()` function can [style elements based on proximity to container edges](/reading/2026-07/2026-07-16t052353-boundary-aware-styling-in-css), and the CSS `::checkmark` pseudo-element offers a [progressively enhanced path to custom dropdown indicators](/reading/2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with) where browser support allows.
