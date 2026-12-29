---
title: Web accessibility
summary: >-
  Web accessibility spans technical decisions in typography, layout, and HTML
  semantics that determine whether content remains usable across devices,
  assistive technologies, and user-configured environments.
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
compiled_at: '2026-12-29T01:46:13.664Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5047
    output_tokens: 675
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
  cost_usd: 0.025266
---
Accessibility is not a single feature but a property that emerges from many small technical decisions stacked together. Several of the sources here address it obliquely, embedded inside discussions of typography, layout, and progressive enhancement.

The most direct treatment comes from fluid typography. [Adrian Bece's CSS clamp guide](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) flags a concrete hazard: using `px` units inside `clamp()` values breaks browser zoom, because pixel-based sizes ignore the user's configured base font size. The fix is converting values to `rem`, which respects that preference. The [CSS Clamp Calculator](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) operationalizes this directly, including WCAG 1.4.4 zoom checks in its live preview so authors can verify their fluid scales stay compliant before shipping.

Progressive enhancement is another axis. [Sunkanmi Fafowora's piece on custom dropdown checkmarks](/reading/2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with) frames the `::checkmark` pseudo-element as a progressive enhancement win: native CSS handles the interaction correctly for assistive technologies without the brittle JavaScript workarounds that custom dropdowns have historically required, though current browser support gaps mean fallbacks are still necessary.

At the structural level, the choice between app-style and document-style delivery has accessibility implications. [Dan Q's reverse-engineering of a travel app](/reading/2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you) found the app was simply serving HTML over HTTP and replaced it with a plain webpage, gaining screen-reader compatibility and shedding tracking overhead in the process. [Jim Nielsen's argument for separate linked HTML pages](/reading/2026-05/2026-05-05t091632-building-websites-with-llms) points the same direction: document-native navigation is simpler for browsers and assistive technologies to interpret than JavaScript-mediated in-page state changes.

Font loading also matters. [Linear's performance breakdown](/reading/2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown) covers font-loading best practices in the context of perceived speed, but the same techniques, preloading and appropriate font-display strategies, prevent invisible or mis-rendered text that can disorient users relying on specific display conditions.
