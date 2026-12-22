---
title: Web accessibility
summary: >-
  Web accessibility spans technical decisions in CSS, typography, and HTML
  structure that determine whether interfaces remain usable for all users, with
  rem-based units and zoom compliance appearing as recurring practical concerns
  across sources.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp
  - 2026-04/2026-04-30t230919-dmytro-mezhenskyi-udmezhenskyi-on-reddit
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231909-the-great-css-expansion
  - 2026-04/2026-04-30t231931-50-best-font-combinations-for-graphic-design
  - 2026-05/2026-05-05t091632-building-websites-with-llms
  - 2026-05/2026-05-05t183935-type-scale-graphs
  - 2026-05/2026-05-06t163329-multi-stroke-text-effect-in-css
  - >-
    2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - >-
    2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you
  - 2026-07/2026-07-16t052353-boundary-aware-styling-in-css
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale
compiled_at: '2026-12-22T00:20:06.538Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5047
    output_tokens: 656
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
  cost_usd: 0.024981
---
Accessibility in web interfaces is less a separate checklist than a consequence of foundational technical choices. The most direct treatment appears in fluid typography work: [Adrian Bece's guide to CSS clamp](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) flags the rem unit as a critical accessibility concern when setting the minimum and maximum values in `clamp()`. Using `px` for those bounds overrides user browser font-size preferences and breaks WCAG 1.4.4, which requires text to remain readable when zoomed to 200%. The [CSS Clamp Calculator](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) makes this concrete by baking WCAG 1.4.4 zoom checks directly into its output, treating compliance as a default output constraint rather than an afterthought.

The structural argument for plainer HTML also carries accessibility weight. [Jim Nielsen](/reading/2026-05/2026-05-05t091632-building-websites-with-llms) argues that replacing JavaScript-driven in-page interactions with separate linked HTML pages simplifies both build and maintenance, and plain semantic HTML is the foundation most assistive technology depends on. [Dan Q's reverse-engineering of a travel app](/reading/2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you) reinforces this: the original Android app was serving plain HTML over HTTP, and a lightweight webpage replacement stripped the tracking and ads while restoring native browser affordances that the app had buried.

The [CSS `::checkmark` pseudo-element](/reading/2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with) addresses a narrower but persistent accessibility gap: custom dropdown indicators built in JavaScript tend to be fragile and often untested with keyboard or screen-reader interaction. The CSS-native approach via progressive enhancement keeps semantics intact, though the source is careful to note that browser support remains incomplete.

Amit Sheen's piece on [intrinsic layouts without breakpoints](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) positions media queries for user preferences, such as `prefers-reduced-motion` or `prefers-contrast`, rather than purely for viewport width. That framing treats preference queries as the accessibility layer of responsive design, distinct from layout mechanics.
