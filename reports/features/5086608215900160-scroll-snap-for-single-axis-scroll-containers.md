# Scroll snap for single-axis scroll containers

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

This feature lets a single-axis scroll container (for example, one with overflow: auto clip) handle scroll snap area propagation and alignment separately for each axis.  Single-axis scroll containers are now supported (https://chromestatus.com/feature/5067363861004288). Without this feature, such a container captures a snap area on both axes, even the axis it can't scroll. The snap area then can't align on that axis.  With this feature, if a snap area sets alignment on both axes, the single-axis container handles only the axis it scrolls. The other axis goes up to the nearest ancestor scroll container that scrolls in that direction.

### Motivation

This is part of the single-axis scroll container feature (https://github.com/explainers-by-googlers/single-axis-scroll-containers) to align the scroll snap behavior with the sticky header in a single-axis scroll container.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-10-26; footprint 170 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Scroll snap for single-axis scroll containers refines CSS Scroll Snap mechanics so single-axis scrollers (such as overflow: auto clip) capture snap areas exclusively along their active scrolling dimension. Snap requirements on the clipped, non-scrolling axis now propagate upward to ancestor scroll containers, resolving long-standing friction in nested layouts like horizontal sliders and tables with sticky headers. Driven by Google within the W3C CSS Working Group, Chromium has enabled this behavior by default in Chrome 159 while Gecko and WebKit standards positions remain under active review.

### Recommendations
- Actionable Advice: Web development teams should adopt single-axis scroll snap rules as a progressive enhancement, ensuring layout fallbacks remain functional in engines that still treat single-axis containers as 2D snap targets. Test complex nested scrollers in Chrome 159+ and monitor Firefox and Safari tracker updates for cross-browser parity.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open]
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open]

## Web-features Group

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90% · Edge 88.3% · Firefox 83.3% · Safari 70.6%; experimental: Chrome 97.2% · Edge 95% · Firefox 83.3% · Safari 75.6%
- **Chrome usage:** 0.23% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

## 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/blog/single-axis-scroll-containers-ready-for-testing) *(developer.chrome.com)*
  > \*\*Scroll snap for single-axis scroll containers\*\* updates how CSS Scroll Snap interacts with single-axis scrollers—such as elements styled with \`overflow: auto clip\` or \`overflow: scroll clip\` (introduced in CSS Overflow Module Level 4) \*\*Context:\*\* ...
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug 2026 14:06:10 -0700 Contact e...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > &lt;strong&gt;This feature lets a single-axis scroll container (for example, one with overflow: auto clip) handle scroll snap area propagation and alignment separately for each axis&lt;/strong&gt;.
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > With this feature, &lt;strong&gt;if a snap area sets alignment on both axes, the single-axis container handles only the axis it scrolls&lt;/strong&gt;. The other axis goes up to the nearest ancestor scroll container that scrolls in that direction. # This feature...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17374.html) *(mail-archive.com)*
  > As a strawman proposal for rollout, how about: - Two or three releases enabled by default in Dev and Beta channels - Active DevRel outreach in this period soliciting feedback - ...and if all of that comes back &quot;clean&quot;, a rollout with a kill...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17220.html) *(mail-archive.com)*
  > ( &gt;&gt;&gt; https://docs.google.com/document/d/1\_4zPKOQ8S-Ttn-4BTFaIR7YWkkQYNiF\_QlTsOK-k7uE/edit?usp=sharing) &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Gecko\*: No signal ( &gt;&gt;&gt; https://github.com/mozilla/standards-positions/issu...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17200.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers · &#x27;Free Debreuil&#x27; via blink-dev Mon, 17 Aug 2026 13:58:22 -0700 · Hey Alex, Thank you. The plan you outlined sounds good. We could do ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug 2026 14:06:10 -0700...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Status/issue trackers for implementations: https://&lt;strong&gt;chromestatus.com/feature/5086608215900160&lt;/strong&gt; ·

## 📚 Platform Documentation & Specifications

- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers #14018 by lcdavid94 · Pull Request #14354 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14354) *(github.com)*
- [GitHub - explainers-by-googlers/single-axis-scroll-containers: Single-Axis Scroll Containers explainer · GitHub](https://github.com/explainers-by-googlers/single-axis-scroll-containers) *(github.com)*
- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **12 verified relevant**
  - `"chromestatus.com/feature/5086608215900160" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/explainers-by-googlers/single-axis-scroll-snap" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (2 returned)
  - `"drafts.csswg.org/css-scroll-snap-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Scroll snap for single-axis scroll containers" API` — *Core feature API query* (7 returned)
  - `"Scroll snap for single-axis scroll containers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromestatus.com" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"single-axis scroll container" "scroll snap" OR "scroll-snap-align" tutorial OR guide` — *Searches for developer tutorials and guides explaining scroll snap behavior on single-axis scroll containers.* (8 returned)
  - `CSS "scroll-snap-type" "single-axis scroll container" OR "overflow: auto clip" code example` — *Finds CSS code examples and syntax usage for single-axis scroll containers with scroll snap area propagation.* (2 returned)
  - `"single-axis scroll snap" OR "single-axis scroll containers" site:chromestatus.com OR site:caniuse.com` — *Monitors browser support, release status, and standards tracking for single-axis scroll snap features.* (8 returned)
  - `"single-axis-scroll-snap" OR "single-axis scroll container" site:github.com OR site:w3.org issue OR explainer` — *Discovers W3C spec discussions, GitHub explainers, and web developer feedback regarding single-axis scroll snap alignment.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-snap", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-snap": Chrome 90% passing (stable)*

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
