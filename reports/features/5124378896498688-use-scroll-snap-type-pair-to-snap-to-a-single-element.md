# Use scroll-snap-type: pair to snap to a single element

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

https://github.com/w3c/csswg-drafts/issues/9519  Add a "pair" keyword to scroll-snap-type. If used, when the container scroll snaps to an element on one axis, it should snap to the same element on the other axis. In the existing spec, the "both" keyword allows the scroll container to select snap targets in X and Y axes independently and snap to different targets.

### Motivation

See explainer

## Ecosystem Status

- **Momentum:** Quiet (-40 points since 2026-10-19; footprint 260 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`scroll-snap-type: pair\` feature introduces a dedicated CSS keyword that forces a 2D scroll container to snap to the exact same element across both X and Y axes, resolving the historical issue where \`scroll-snap-type: both\` snapped to targets independently. Officially shipping in Chrome 156 and Edge 156, the feature addresses a core architectural gap in the CSS Scroll Snap Module. Cross-engine consensus is strong, with formal support established in WebKit and active positive evaluation underway in Gecko.

### Recommendations
- Actionable Advice: Web development teams should adopt \`scroll-snap-type: pair\` today via progressive enhancement using \`@supports (scroll-snap-type: pair mandatory)\` while providing \`scroll-snap-type: both\` as a baseline fallback for older browser builds. This ensures immediate performance gains on modern Chromium browsers without breaking multi-axis scrolling in legacy environments.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fantasai: "Proposing to mark this as "Support" in 1 week unless there are objections...."
- Standards Activity (Mozilla): Latest discussion from @theres-waldo: "&gt; I think this seems reasonable but I'd like \[@hiikezoe\](https://github.com/hiikezoe) / \[@theres-waldo\](https://github.com/theres-waldo) to take a loo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element](https://github.com/WebKit/standards-positions/issues/716) [closed]
- **Mozilla:** [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element](https://github.com/mozilla/standards-positions/issues/1448) [open]

## Web-features Group

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90% · Edge 88.3% · Firefox 83.3% · Safari 70.6%; experimental: Chrome 97.2% · Edge 95% · Firefox 83.3% · Safari 75.6%
- **Chrome usage:** 0.23% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

## 📰 Ecosystem Blogs & Articles

- [medium.com](https://medium.com/@canozcannn/mastering-css-scroll-snap-smooth-vertical-and-horizontal-experiences-without-javascript-4cd8c03285e7) *(medium.com)*
  > This guarantees 2D pairing for grid galleries, card decks, map interfaces, and paginated 2D viewports without needing JavaScript intervention
- [web.dev](https://web.dev/blog/web-platform-09-2026) *(web.dev)*
  > \*\*Source:\*\* \*Chrome for Developers / Edge Release Notes (October 2026)\* Google and Microsoft officially announced native browser support shipping for \`scroll-snap-type: pair\` in \*\*Chrome 156\*\* and \*\*Microsoft Edge 156\*\*
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com)*
  > \*\*Source:\*\* \*Chrome for Developers / Edge Release Notes (October 2026)\* Google and Microsoft officially announced native browser support shipping for \`scroll-snap-type: pair\` in \*\*Chrome 156\*\* and \*\*Microsoft Edge 156\*\*
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/swipe-to-reveal) *(developer.chrome.com)*
  > Developer guidance highlights how native browser handling of single-element snapping removes the necessity of thread-blocking JavaScript scroll listeners for dual-axis scroll alignment
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-156-css-random) *(stacklumen.com)*
  > \*\*Source:\*\* \*Developer blogs (Stacklumen, Polypane, Web Standards)\* \*\*Developer Sentiment:\*\* Web development blogs and newsletters welcomed \`scroll-snap-type: pair\` as a fix for common visual bugs
- [polypane.app](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > \*\*Source:\*\* \*Developer blogs (Stacklumen, Polypane, Web Standards)\* \*\*Tooling Support:\*\* Web developer tools like \*Polypane\* added experimental feature tracking and audit alerts for \`scroll-snap-type: pair\`, helping developers test dual-axis snap ali...
- [bsky.app](https://bsky.app/profile/web-standards.dev) *(bsky.app)*
  > \*\*Source:\*\* \*Developer blogs (Stacklumen, Polypane, Web Standards)\* \*\*Developer Sentiment:\*\* Web development blogs and newsletters welcomed \`scroll-snap-type: pair\` as a fix for common visual bugs
- [note.com](https://note.com/2gnote/n/n0baa4718adda?hl=en) *(note.com)*
  > \*\*Developer Sentiment:\*\* Web development blogs and newsletters welcomed \`scroll-snap-type: pair\` as a fix for common visual bugs Previously, developers building 2D carousels or table layouts with sticky headers often encountered "split-target snappin...
- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chromestatus Thu, 20 Aug 2026 13:21:...
- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue, 22 Sep 2026 09:13:43 -0700 C...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17536.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element 'Dan Clark' via blink-dev Wed, 23 Sep ...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17535.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Rick Byers Wed, 23 Sep 2026 08:29:51 -...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17539.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chris Harrelson Wed, 23 Sep 2026 12:31...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;Add a &quot;pair&quot; keyword to scroll-snap-type&lt;/strong&gt;. If used, when the container scroll snaps to an element on one axis, it should snap to the same element on the other axis.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chromestatus Thu, 20 Aug 2...
- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue, 22 Sep 2026 09:13:...
- [scroll-snap-pair · Issue #4461 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4461) *(github.com · 2026-10-01T21:55:02)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > scroll-snap-pair · Issue #4461 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17536.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element 'Dan Clark' via blink-dev We...
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Status/issue trackers for implementations: Chromium comments: https://&lt;strong&gt;chromestatus.com/feature/5124378896498688&lt;/strong&gt;
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh ...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17535.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/scroll-snap-type-pair`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Rick Byers Wed, 23 Sep 2026 ...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17539.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/scroll-snap-type-pair`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chris Harrelson Wed, 23 Sep ...

## 📚 Platform Documentation & Specifications

- [scroll-snap-type CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-snap-type) *(developer.mozilla.org)*
- [Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1271) *(github.com)*
- [Scroll snap to a single element with scroll-snap-type: pair · Issue #1438 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1438) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1448) *(github.com)*
- [scroll-snap-pair · Issue #4461 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4461) *(github.com)*
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element · Issue #716 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/716) *(github.com)*
- [\[css-scroll-snap-1\] Why does scroll-snap-align: both snap in each axis independently? · Issue #9519 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/9519) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5124378896498688" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/explainers-by-googlers/scroll-snap-type-pair" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"drafts.csswg.org/css-scroll-snap-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" API` — *Core feature API query* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "scroll-snap-type" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"scroll-snap-type" "pair" tutorial OR guide OR "css scroll snap"` — *Tutorials and practical developer guides on using scroll-snap-type pair to snap to a single element across both axes.* (8 returned)
  - `"scroll-snap-type: pair" OR "scroll-snap-type: both pair"` — *Code snippets and syntax examples demonstrating scroll-snap-type pair property usage in CSS.* (8 returned)
  - `"scroll-snap-type" "pair" site:chromestatus.com OR site:caniuse.com OR "Chrome" OR "WebKit"` — *Browser support status and implementation tracking across major browser engines for scroll-snap-type pair.* (8 returned)
  - `"scroll-snap-type: pair" OR "csswg-drafts/issues/9519" OR "scroll-snap-type-pair"` — *Community discussions, CSSWG spec debates, and explainer feedback regarding the pair keyword in scroll-snap-type.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *found 2 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-snap", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-snap": Chrome 90% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 3 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124378896498688)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124378896498688)
- [Specification](https://drafts.csswg.org/css-scroll-snap-1)
- [Chromium Tracking Bug](https://crbug.com/542706103)
