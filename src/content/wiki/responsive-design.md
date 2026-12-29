---
title: Responsive design
summary: >-
  Modern responsive design is moving away from viewport breakpoints toward
  intrinsic, component-aware CSS techniques like container queries, fluid
  clamp() values, and scroll-driven styling that adapt to context rather than
  screen size.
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
compiled_at: '2026-12-29T01:44:17.570Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4005
    output_tokens: 707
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
  cost_usd: 0.02262
---
The classic responsive design model centered on viewport-width breakpoints is being quietly retired by practitioners working closer to the CSS platform. [Amit Sheen argues](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) that component-first UIs should use intrinsic layout techniques, container queries, and container units instead, reserving media queries for device capabilities and user preferences rather than layout pivots. The shift reflects a deeper change: layout decisions belong at the component boundary, not at the page level.

Fluid sizing sits at the center of this approach. `clamp()` lets a value scale continuously between a minimum and maximum across any range of viewport or container widths, with no discrete jumps. [Adrian Bece details the math](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) behind calculating the preferred value from two breakpoints and two font sizes, and flags an accessibility concern: using `vw` units directly can break browser zoom, so preferred values should be expressed in `rem` where possible. [Utopia's type scale graph](/reading/2026-05/2026-05-05t183935-type-scale-graphs) makes the relationships within a fluid modular scale visible across min and max viewports, helping designers reason about proportional consistency before writing any code. For implementers who want a shortcut, [a dedicated clamp calculator](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) generates the values directly and checks WCAG 1.4.4 zoom compliance.

Beyond sizing, the CSS platform now offers primitives that previously required JavaScript. [Pavel Laptev catalogs](/reading/2026-04/2026-04-30t231909-the-great-css-expansion) native anchor positioning, scroll-driven animations, view transitions, and custom selects as replacements for libraries like Floating UI and GSAP. [CSS style queries](/reading/2026-06/2026-06-30t213959-why-css-style-queries-are-a-bigger-deal-than-you-think), now at Baseline support, let components react to parent CSS variables as stateful design tokens, removing the need for Sass or PostCSS in many patterns. [Boundary-aware styling via the `view()` function](/reading/2026-07/2026-07-16t052353-boundary-aware-styling-in-css) extends this further, letting elements style themselves based on proximity to container edges without any scroll involvement.

Together these techniques point toward a model where responsiveness is a property of components and their local context, not a set of global breakpoints applied from outside.
