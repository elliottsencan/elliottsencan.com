---
title: Responsive design
summary: >-
  Modern responsive design is shifting away from viewport breakpoints toward
  intrinsic layouts, fluid values, and container-aware CSS that lets components
  adapt to their own context rather than the browser window.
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
compiled_at: '2026-12-08T06:12:53.668Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4005
    output_tokens: 725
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
  cost_usd: 0.02289
---
The dominant breakpoint model, where layouts snap at fixed viewport widths, is under sustained pressure from newer CSS primitives. [Building a UI Without Breakpoints](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) argues that component-first UIs should use intrinsic layouts, `clamp()` values, and container queries instead, reserving media queries for device capabilities and user preferences rather than size thresholds.

Fluid typography is a central part of this shift. `clamp()` lets a font size interpolate smoothly between a minimum and maximum across a viewport range, eliminating the staircase effect of discrete type breakpoints. The math behind this is non-trivial; [Modern Fluid Typography Using CSS Clamp](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) covers the formula for deriving the preferred value from known breakpoints and sizes, and flags an accessibility concern: preferred values expressed in `px` rather than `rem` break user font-size preferences. Tools like the [CSS Clamp Calculator](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) automate this math and check against WCAG 1.4.4, while [Utopia's type scale graph](/reading/2026-05/2026-05-05t183935-type-scale-graphs) plots the resulting scale across the viewport range so the relationships between steps are visible at a glance.

Container queries extend the same logic beyond typography. [CSS Style Queries](/reading/2026-06/2026-06-30t213959-why-css-style-queries-are-a-bigger-deal-than-you-think) have reached Baseline support, letting components respond to parent CSS variables as stateful design tokens without Sass or build tooling. [Boundary-aware styling](/reading/2026-07/2026-07-16t052353-boundary-aware-styling-in-css) pushes further, repurposing the `view()` scroll-driven animation function to style elements based on proximity to container edges, enabling dynamic grid and slider behavior with no JavaScript.

The broader context is that the CSS platform now handles patterns that previously required JavaScript libraries. [The Great CSS Expansion](/reading/2026-04/2026-04-30t231909-the-great-css-expansion) catalogs anchor positioning, popovers, scroll-driven animations, and view transitions landing as native primitives, displacing hundreds of kilobytes of dependencies. Jim Nielsen's case for [lots of little HTML pages](/reading/2026-05/2026-05-05t091632-building-websites-with-llms) connected by CSS view transitions fits the same direction: use the platform's own layout and transition model rather than JS-managed state.
