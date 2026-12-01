---
title: Web accessibility
summary: >-
  Web accessibility spans technical decisions in CSS, typography, and HTML
  structure that determine whether interfaces work for all users — fluid type
  systems, progressive enhancement, and semantic markup each carry direct
  accessibility consequences.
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
compiled_at: '2026-12-01T08:36:34.936Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5047
    output_tokens: 710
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
  cost_usd: 0.025791
---
Accessibility surfaces at every layer of frontend implementation, not just in ARIA attributes or screen reader support. The choices made in fluid typography, layout strategy, and HTML architecture all carry consequences for users who rely on browser settings, assistive technology, or low-bandwidth connections.

Fluid typography is a prominent case. Using `clamp()` for font sizes enables smooth scaling between viewport extremes, but [Adrian Bece's deep-dive on CSS clamp](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) flags that `px`-based clamp arguments break browser zoom for users who rely on it, because pixel values don't respond to the user's default font size setting. Using `rem` units for the minimum and maximum values preserves WCAG 1.4.4 compliance. The [CSS Clamp Calculator by Maniruzzaman Jubayer](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) surfaces this directly, including live WCAG 1.4.4 zoom checks alongside its generated output.

Progressive enhancement is another through-line. [Sunkanmi Fafowora's article on checkmarks in UI](/reading/2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with) contrasts brittle JavaScript-heavy dropdown implementations with the CSS `::checkmark` pseudo-element, which allows styling to layer on top of a functional HTML baseline. The same logic appears in [Jim Nielsen's argument for plain linked HTML pages](/reading/2026-05/2026-05-05t091632-building-websites-with-llms): separating content into discrete HTML documents rather than JS-driven in-page transitions reduces the surface area where accessibility can break.

[Dan Q's post on converting an Android app back to a webpage](/reading/2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you) makes a structural point that connects to accessibility: wrapping plain HTML content in a native app wrapper imposes unnecessary friction on users and excludes those who lack compatible devices. The web's accessibility primitives exist at the HTML level; app culture often buries them.

Layout decisions also matter. [Amit Sheen's case for intrinsic layouts without breakpoints](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) reserves media queries for device capabilities and user preferences — including prefers-reduced-motion and other accessibility-related preference queries — rather than using them purely for viewport width. That framing treats user preference signals as first-class design inputs rather than edge cases.
