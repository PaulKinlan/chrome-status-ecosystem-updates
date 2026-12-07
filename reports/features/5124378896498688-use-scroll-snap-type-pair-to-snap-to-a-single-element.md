# Use scroll-snap-type: pair to snap to a single element

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

https://github.com/w3c/csswg-drafts/issues/9519  Add a "pair" keyword to scroll-snap-type. If used, when the container scroll snaps to an element on one axis, it should snap to the same element on the other axis. In the existing spec, the "both" keyword allows the scroll container to select snap targets in X and Y axes independently and snap to different targets.

### Motivation

See explainer

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-09; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The \`scroll-snap-type: pair\` keyword resolves a long-standing limitation in 2D CSS scroll snapping by ensuring containers snap to the same element across both axes, eliminating the independent X/Y target selection of the \`both\` keyword. Incubated by Google within the W3C CSS Working Group and enabled by default in Chrome 156, the feature has achieved complete multi-engine alignment. This addition provides native CSS capabilities for spatial maps, 2D photo grids, and scattered layout nodes without needing JavaScript intervention.

### Recommendations
- Actionable Advice: Development teams building 2D scroll containers should adopt \`scroll-snap-type: pair\` using progressive enhancement via CSS cascading or \`@supports (scroll-snap-type: pair mandatory)\` rules. Providing \`scroll-snap-type: both\` as a fallback ensures legacy engines still deliver functional snapping while supporting browsers receive the unified single-element behavior.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fantasai: "Proposing to mark this as "Support" in 1 week unless there are objections...."
- Standards Activity (Mozilla): Latest discussion from @theres-waldo: "&gt; I think this seems reasonable but I'd like \[@hiikezoe\](https://github.com/hiikezoe) / \[@theres-waldo\](https://github.com/theres-waldo) to take a loo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element](https://github.com/WebKit/standards-positions/issues/716) [closed]
- **Mozilla:** [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element](https://github.com/mozilla/standards-positions/issues/1448) [closed]

## Web-features Group

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.9% · Edge 87.6% · Firefox 83.3% · Safari 69.9%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 83.3% · Safari 74.7%
- **Chrome usage:** 0.2% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

## 📰 Ecosystem Blogs & Articles

- [caniuse.com](https://caniuse.com/wf-scroll-snap-type-pair) *(caniuse.com)*
  > In 2D scrolling containers (such as spatial map nodes, photo grids, or scattered points of interest), scrolling diagonally often resulted in the container snapping to \*\*Element A\*\* on the X-axis and \*\*Element B\*\* on the Y-axis \*\*The Solution:\*\* \`scro...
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
  > &lt;strong&gt;Add a &quot;pair&quot; keyword to scroll-snap-type&lt;/strong&gt;. Discover web platform features, deprecations, and developer updates shipped in Google Chrome…
- [CSS Scroll Snap Module Level 1](https://drafts.csswg.org/css-scroll-snap) *(drafts.csswg.org)*
  > Name:: scroll-snap-type · Value:: none \| \[ x \| y \| block \| inline \| &lt;strong&gt;both \| pair&lt;/strong&gt; \] \[ mandatory \| proximity \]? · Initial:: none
- ["scroll snap" \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/?search=scroll+snap) *(caniuse.com)*
  > &lt;strong&gt;css&lt;/strong&gt; property: &lt;strong&gt;scroll-snap-type&lt;/strong&gt;: pair · &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop and mobile web browsers.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chromestatus Thu, 20 Aug 2...
- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue, 22 Sep 2026 09:13:...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17536.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element 'Dan Clark' via blink-dev We...
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Status/issue trackers for implementations: Chromium comments: &lt;strong&gt;https://chromestatus.com/feature/5124378896498688&lt;/strong&gt;
- [Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1271) *(github.com · 2026-08-25T15:03:43)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings Y...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17535.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/scroll-snap-type-pair`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Rick Byers Wed, 23 Sep 2026 ...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17539.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/scroll-snap-type-pair`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chris Harrelson Wed, 23 Sep ...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mozilla/standards-positions/issues/1448) *(github.com)*
- [scroll-snap-type CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-snap-type) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/9519) *(github.com)*
- [scroll-snap-pair · Issue #4461 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4461) *(github.com)*
- [Scroll snap to a single element with scroll-snap-type: pair · Issue #1438 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1438) *(github.com)*
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)*
- [Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1271) *(github.com)*
- [scroll-snap-type: pair · Issue #974 · web-platform-dx/developer-signals · GitHub](https://github.com/web-platform-dx/developer-signals/issues/974) *(github.com)*
- [Explainers by Googlers · GitHub](https://github.com/explainers-by-googlers) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 12 planned queries — **15 verified relevant**
  - `"chromestatus.com/feature/5124378896498688" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/explainers-by-googlers/scroll-snap-type-pair" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"drafts.csswg.org/css-scroll-snap-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" API` — *Core feature API query* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "scroll-snap-type" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Use scroll-snap-type: pair to snap to a single element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"scroll-snap-type: pair" OR ("scroll-snap-type" "pair") tutorial OR guide OR example` — *Find developer guides and blog posts explaining how to use scroll-snap-type: pair for 2D scroll snapping to a single target element.* (8 returned)
  - `"scroll-snap-type: pair" OR "scroll-snap-type: both" "pair" CSS syntax` — *Search for CSS code examples and specification details demonstrating the syntax of scroll-snap-type with the pair keyword.* (8 returned)
  - `"scroll-snap-type: pair" OR "scroll-snap-type-pair" site:chromestatus.com OR site:caniuse.com OR "intent to"` — *Track browser vendor implementation status, intent to prototype or ship, and platform support for scroll-snap-type: pair.* (8 returned)
  - `"scroll-snap-type" "pair" site:github.com/w3c/csswg-drafts OR site:github.com/explainers-by-googlers` — *Discover standards discussions, CSSWG issues, and official explainers regarding snapping to the same element on both axes.* (5 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-snap", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-snap": Chrome 90.9% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 3 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124378896498688)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124378896498688)
- [Specification](https://drafts.csswg.org/css-scroll-snap-1)
- [Chromium Tracking Bug](https://crbug.com/542706103)
