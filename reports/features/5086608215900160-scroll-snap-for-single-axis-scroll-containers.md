# Scroll snap for single-axis scroll containers

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

This feature lets a single-axis scroll container (for example, one with overflow: auto clip) handle scroll snap area propagation and alignment separately for each axis.  Single-axis scroll containers are now supported (https://chromestatus.com/feature/5067363861004288). Without this feature, such a container captures a snap area on both axes, even the axis it can't scroll. The snap area then can't align on that axis.  With this feature, if a snap area sets alignment on both axes, the single-axis container handles only the axis it scrolls. The other axis goes up to the nearest ancestor scroll container that scrolls in that direction.

### Motivation

This is part of the single-axis scroll container feature (https://github.com/explainers-by-googlers/single-axis-scroll-containers) to align the scroll snap behavior with the sticky header in a single-axis scroll container.

## Ecosystem Status

- **Momentum:** Moderate (+20 points since 2026-11-16; footprint 190 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The 'Scroll snap for single-axis scroll containers' feature enhances CSS Scroll Snap Level 1 by allowing single-axis scrollers (such as \`overflow: auto clip\`) to handle snap alignments independently per axis, propagating unused orthogonal snap requirements up to ancestor containers. Shipping enabled by default in Chrome 159, the feature addresses longstanding layout friction with nested carousels and complex sticky tables. However, while Chromium has pushed the specification forward, cross-engine interoperability remains in its early stages.

### Recommendations
- Actionable Advice: Developers should adopt this feature using progressive enhancement techniques, ensuring layouts gracefully degrade to standard two-axis snapping or un-snapped scrolling in older or non-Chromium engines. Teams building complex components like sticky data tables or nested horizontal carousels should test single-axis snap behavior in Chrome 159+ while tracking Gecko and WebKit progress.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open]
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open]

## Web-features Group

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.4% · Edge 87.2% · Firefox 82.4% · Safari 75%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 90% · Safari 77.1%
- **Chrome usage:** 0.21% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/release-notes/156) *(chromestatus.com)*
  > \*\*"Scroll snap for single-axis scroll containers"\*\* is an enhancement to the CSS Scroll Snap Module (specifically \`css-scroll-snap-1\`) designed to work seamlessly alongside \*\*single-axis scroll containers\*\* (e.g., containers styled with \`overflow-x: ...
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-159-beta) *(stacklumen.com)*
  > \*\*Release Coverage:\*\* The feature formally entered testing in the \*\*Chrome 159 Beta\*\* and is shipping enabled-by-default in \*\*Chrome 159\*\*
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Release Notes Detail:\*\* Chrome's release notes highlight this as a complementary release to single-axis scroll containers (which began rolling out in Chrome 156) The notes clarify that developers no longer have to worry about nested carousels or ho...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*"New to the Web Platform" (web.dev):\*\* Featured in web.dev’s monthly platform roundup covering browser beta features The post categorizes "scroll snap propagation for single-axis scroll containers" alongside foundational layout refinements (such as...
- [web.dev](https://web.dev/blog/web-platform-08-2026) *(web.dev)*
  > The post categorizes "scroll snap propagation for single-axis scroll containers" alongside foundational layout refinements (such as \`overflow: auto clip\`, \`scroll-axis-lock\`, and background layer count independence), emphasizing it as a key fix for c...
- [webkit.org](https://webkit.org/standards-positions) *(webkit.org)*
  > \*\*WebKit Standards Positions:\*\* Issue \*\*#712\*\* on \`WebKit/standards-positions\` \*\*Consensus:\*\* Both Apple (WebKit) and Mozilla generally welcomed the change
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug 2026 14:06:10 -0700 Contact e...
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > This feature lets a &lt;strong&gt;single-axis scroll container&lt;/strong&gt; (for example, one with overflow: auto clip) handle &lt;strong&gt;scroll snap&lt;/strong&gt; area propagation and alignment separately for each axis.
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > &lt;strong&gt;Scroll snap&lt;/strong&gt; now works separately for each &lt;strong&gt;axis in single-axis scroll&lt;/strong&gt; containers, such as an element that has overflow: auto clip.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug 2026 14:06:10 -0700...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Feedback so far: Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5086608215900160&lt;/strong&gt;

## 📚 Platform Documentation & Specifications

- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [w3.org](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #712 · WebKit/standards-positions](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers #14018 by lcdavid94 · Pull Request #14354 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14354) *(github.com)*
- [\[css-scroll-snap\] Clarify snapping behavior with multiple single-axis scrollers · Issue #14018 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14018) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 12 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/5086608215900160" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/explainers-by-googlers/single-axis-scroll-snap" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (2 returned)
  - `"drafts.csswg.org/css-scroll-snap-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Scroll snap for single-axis scroll containers" API` — *Core feature API query* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromestatus.com" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"scroll snap" ("single-axis" OR "single axis") ("overflow: auto clip" OR "overflow: clip auto")` — *Discovers articles, guides, and practical demonstrations explaining how single-axis scroll containers handle independent axis scroll snapping.* (8 returned)
  - `"scroll-snap-type" ("overflow-x: clip" OR "overflow-y: clip" OR "overflow: auto clip") "scroll-snap-align"` — *Surfaces CSS code snippets illustrating single-axis overflow definitions combined with multi-axis scroll snap alignment.* (8 returned)
  - `"single-axis scroll snap" OR "single-axis-scroll-snap" ("Chrome" OR "WebKit" OR "Firefox" OR "Intent to Ship")` — *Tracks browser adoption, implementation status, and release notes across major browser engines.* (8 returned)
  - `"single-axis scroll" ("scroll-snap" OR "scroll snap") site:github.com/w3c/csswg-drafts OR site:github.com/explainers-by-googlers` — *Finds specification discussions, issue threads, and explainer feedback regarding scroll snap propagation behavior.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-snap", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-snap": Chrome 90.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 5 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5086608215900160)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5086608215900160)
- [Specification](https://drafts.csswg.org/css-scroll-snap-1)
- [Chromium Tracking Bug](http://crbug.com/473576119)
