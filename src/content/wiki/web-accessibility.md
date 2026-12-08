---
title: Web accessibility
summary: >-
  Web accessibility spans font sizing, zoom compatibility, layout flexibility,
  and semantic HTML choices — dimensions touched by fluid typography, intrinsic
  CSS layouts, and the case for plain webpages over app wrappers.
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
compiled_at: '2026-12-08T06:14:57.457Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5047
    output_tokens: 823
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
  cost_usd: 0.027486
---
Accessibility in web interfaces is not a single feature to bolt on but a property that emerges from many compounding decisions: how text scales, how layouts adapt, how markup is structured, and how much JavaScript sits between the user and the content.

Fluid typography is one of the more concrete accessibility pressure points. Using `clamp()` for font sizes introduces a risk: if the minimum or maximum values are set in `px` rather than `rem`, browser-level zoom and user font-size preferences are silently ignored. [Adrian Bece's breakdown of CSS clamp](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) covers this in detail, noting that the preferred (middle) value should be a viewport-relative expression while the min and max bounds should use `rem` so that WCAG 1.4.4 resize requirements are met. The [CSS Clamp Calculator by Maniruzzaman Jubayer](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) surfaces this directly in tooling, running live WCAG 1.4.4 zoom checks alongside the generated values.

Layout flexibility is a parallel concern. [Amit Sheen's argument for breakpoint-free UIs](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) reframes media queries as appropriate only for device capabilities and user preferences — things like `prefers-reduced-motion` or `prefers-contrast` — rather than for viewport width thresholds. That framing puts accessibility preferences at the same level as layout logic, not as an afterthought.

At a structural level, several sources converge on the idea that simpler HTML is more accessible by default. [Jim Nielsen's case for separate linked HTML pages](/reading/2026-05/2026-05-05t091632-building-websites-with-llms) and [Dan Q's demonstration of replacing an Android app with a plain webpage](/reading/2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you) both point to the same principle: when content is delivered as semantic HTML rather than JS-rendered views, assistive technologies have something reliable to parse. The [historical overview of frontend complexity](/reading/2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent) contextualizes why so many sites ended up in the opposite situation, with each layer of tooling adding indirection between markup and the browser.

Progressive enhancement is the thread connecting these concerns. [Sunkanmi Fafowora's piece on the CSS `::checkmark` pseudo-element](/reading/2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with) makes the case explicitly: a JavaScript-dependent custom dropdown is brittle and inaccessible by default, while a CSS-native solution degrades gracefully where browser support is absent. The same logic applies broadly — platform primitives tend to carry accessibility semantics that custom JS components have to reconstruct manually.
