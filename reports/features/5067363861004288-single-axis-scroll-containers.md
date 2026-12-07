# Single-axis scroll containers

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Extends the \`overflow\` property to support scrollable values together with \`clip\` (for example, \`overflow: scroll clip\`). This allows \`position: sticky\` to be constrained by different ancestor scroll containers per axis, and gives authors a way to ensure an axis using \`overflow: clip\` stays in place.

### Motivation

The CSS \`overflow\` property currently allows behavior to be specified per axis, but it does not provide a way to make a scroll container responsible for only a single axis. The affects features that depend on scroll containers, namely \`position: sticky\` and DOM scroll APIs.  For example, authors may want to use \`position: sticky\` to create a table that keeps both the top and left labels in view while the user scrolls through large content. Or they may want to create a carousel that is visually clipped on one axis, while ensuring that \`scrollIntoView()\` does not unexpectedly move that clipped axis.  Please see the explainer for more details.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-11-09; footprint 295 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Single-axis scroll containers extend the CSS overflow property to allow combining scrollable values on one axis with clip on the other (such as overflow: scroll clip), preventing browsers from automatically computing the clipped axis into a 2D scroller. This resolves a long-standing layout issue by enabling position: sticky elements to track separate scroll ancestors per axis and preventing off-axis shifting during DOM scroll operations. Chromium leads deployment with default enablement in Chrome 156, following W3C TAG review satisfaction.

### Recommendations
- Actionable Advice: Web developers should adopt single-axis scroll containers as a progressive enhancement, guarding per-axis sticky layouts with @supports named-feature(single-axis-scroll-container) while maintaining graceful fallbacks for Safari and Firefox until cross-browser interoperability is complete.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @theres-waldo: "&gt; The complexity here seems quite high and it seems it could be rather confusing for authors... Though maybe that's just temporary thing. But I get th..."
- Standards Activity (W3C TAG): Latest discussion from @lukewarlow: "Hi @freedebreuil the TAG has discussed this and we're satisfied with this change.  Thanks for flying TAG..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "New in Chrome 153" / X" (0 points, 0 comments).

## Standards Positions

- **WebKit:** [Single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/680) [open]
- **Mozilla:** [Single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1418) [open]
- **W3C TAG:** [Other Spec Review: Single-Axis Scroll Containers](https://github.com/w3ctag/design-reviews/issues/1222) [closed]

## Web-features Group

*group-level data: web-features [`overflow`](https://webstatus.dev/features/overflow), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `overflow` on [wpt.fyi](https://wpt.fyi/results?q=feature:overflow) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%
- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/190))

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers on X: "New in Chrome 153" / X](https://x.com/ChromiumDev/status/2098134897923658034) — *by @ChromiumDev, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [Ready for developer testing: Single-axis scroll containers  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/single-axis-scroll-containers-ready-for-testing) *(developer.chrome.com)*
  > The \*\*Single-axis scroll containers\*\* feature extends the CSS \`overflow\` property, allowing developers to combine scrollable values (\`auto\`, \`scroll\`, \`hidden\`) on one axis with \`clip\` on the other (e.g., \`overflow: scroll clip\` or \`overflow-x: auto;...
- [Single-axis scroll containers – River Writes - A MediaWiki Blog](https://blog.river.me/single-axis-scroll) *(blog.river.me)*
  > The \*\*Single-axis scroll containers\*\* feature extends the CSS \`overflow\` property, allowing developers to combine scrollable values (\`auto\`, \`scroll\`, \`hidden\`) on one axis with \`clip\` on the other (e.g., \`overflow: scroll clip\` or \`overflow-x: auto;...
- [ics.media](https://ics.media/en/entry/261104) *(ics.media)*
  > Historically, CSS forced both axes to become scrollable whenever one axis was given a scrollable value \*\*Per-axis \`position: sticky\`:\*\* Descendant elements with \`position: sticky\` can now stick to different scroll containers per axis
- [localenhance.com](https://labs.localenhance.com/labs/two-axes) *(labs.localenhance.com)*
  > \*\*LocalEnhance Labs:\*\* \*"TWO AXES: the sticky element that could not pick a scroller"\* \*\*Highlights:\*\* Offers a performance comparison between the traditional JavaScript approach (which required main-thread scroll listeners and forced synchronous lay...
- [\[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg16097.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Chromestatus Mon, 16 Mar 2026 07:3...
- [\[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17194.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Alex Russell Mon, 17 Aug 2026 11:59:23 -0700 Hey Free, Dan and I were reviewing this Int...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17200.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers 'Free Debreuil' via blink-dev Mon, 17 Aug 2026 13:58:22 -0700 Hey Alex, Thank yo...
- [\[blink-dev\] Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17143.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Single-axis scroll containers Chromestatus Tue, 11 Aug 2026 11:26:13 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17374.html) *(mail-archive.com)*
  > &lt;strong&gt;Extends the overflow property to support scrollable values together&lt;/strong&gt; with · clip (for example, overflow: scroll clip).
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17221.html) *(mail-archive.com)*
  > &lt;strong&gt;Extends the overflow property to support scrollable values together&lt;/strong&gt; · with clip (for example, overflow: scroll clip).
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17220.html) *(mail-archive.com)*
  > https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;explainers-by-googlers/single-axis-scroll-containers&lt;/strong&gt; · Yoav Weiss (@Shopify) Wed, 19 Aug 2026 07:28:39 -0700
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > Blink component Blink&gt;Scroll Web Feature ID scroll-snap Motivation This is part of the &lt;strong&gt;single-axis scroll container&lt;/strong&gt; feature…
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > Setting overflow: scroll clip allows an element with position: sticky to be constrained by different &lt;strong&gt;scroll containers per axis&lt;/strong&gt;.
- [Blog  \|  Chrome for Developers](https://developer.chrome.com/blog) *(developer.chrome.com)*
  > &lt;strong&gt;Scroll containers can now be a scroller for only a single axis&lt;/strong&gt;, and that has some side-effects. Latest news from the Chrome Developer Relations team
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > Extends the &lt;strong&gt;overflow&lt;/strong&gt; property to support scrollable values together with clip (for example, overflow: &lt;strong&gt;scroll clip&lt;/strong&gt;).
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > This feature lets a &lt;strong&gt;single-axis scroll&lt;/strong&gt; container (for example, one with &lt;strong&gt;overflow&lt;/strong&gt;: auto clip) handle scroll snap area propagation and alignment…
- [Chrome 153  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/153) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > Extends the &lt;strong&gt;overflow&lt;/strong&gt; property to support scrollable values together with clip (for example, overflow: &lt;strong&gt;scroll clip&lt;/strong&gt;).

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg16097.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Chromestatus Mon, 16 Mar...
- [\[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17194.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Alex Russell Mon, 17 Aug 2026 11:59:23 -0700 Hey Free, Dan and I were reviewin...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers 'Free Debreuil' via blink-dev Mon, 17 Aug 2026 13:58:22 -0700 Hey Alex...
- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Feedback so far: Status/issue trackers for implementations: Chromium: &lt;strong&gt;https://chromestatus.com/feature/5067363861004288&lt;/strong&gt;
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1627 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1627) *(github.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > …Chrome Status: &lt;strong&gt;https://chromestatus.com/feature/5067363861004288&lt;/strong&gt; Fixed: 440038212 Fixed: 552456654 Change-Id…
- [Other Spec Review: Single-Axis Scroll Containers · Issue #1222 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1222) *(github.com · 2026-04-24T21:00:17)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Other Spec Review: Single-Axis Scroll Containers · Issue #1222 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...
- [\[blink-dev\] Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17143.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/single-axis-scroll-containers`)*
  > \[blink-dev\] Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Single-axis scroll containers Chromestatus Tue, 11 Aug 2026 11:26:13 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17374.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/single-axis-scroll-containers`)*
  > &lt;strong&gt;Extends the overflow property to support scrollable values together&lt;/strong&gt; with · clip (for example, overflow: scroll clip).
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17221.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/single-axis-scroll-containers`)*
  > &lt;strong&gt;Extends the overflow property to support scrollable values together&lt;/strong&gt; · with clip (for example, overflow: scroll clip).
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17220.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/single-axis-scroll-containers`)*
  > https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;explainers-by-googlers/single-axis-scroll-containers&lt;/strong&gt; · Yoav Weiss (@Shopify) Wed, 19 Aug 2026 07:28:39 -0700
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/single-axis-scroll-containers`)*
  > Blink component Blink&gt;Scroll Web Feature ID scroll-snap Motivation This is part of the &lt;strong&gt;single-axis scroll container&lt;/strong&gt; feature…

## 📚 Platform Documentation & Specifications

- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1627 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1627) *(github.com)*
- [Other Spec Review: Single-Axis Scroll Containers · Issue #1222 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1222) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [GitHub - explainers-by-googlers/single-axis-scroll-snap: Scroll snap for single axis scroll containers · GitHub](https://github.com/explainers-by-googlers/single-axis-scroll-snap) *(github.com)*
- [\[css-overflow-5\] Scroll Buttons on single-axis scroll containers · Issue #14910 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14910) *(github.com)*
- [\[css-overflow-5\] active scroll markers calculation and single-axis scroll containers · Issue #14923 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14923) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers #14018 by lcdavid94 · Pull Request #14354 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14354) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 12 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5067363861004288" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/explainers-by-googlers/single-axis-scroll-containers" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/w3c/csswg-drafts/pull/13903" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Single-axis scroll containers" API` — *Core feature API query* (8 returned)
  - `"Single-axis scroll containers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"scrollintoview()" OR "single-axis" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Single-axis scroll containers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Single-axis scroll containers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"overflow: scroll clip" OR "overflow: clip scroll" tutorial guide` — *Find developer guides and tutorials explaining how to use single-axis scroll containers with CSS overflow.* (5 returned)
  - `"single-axis scroll containers" OR "overflow: scroll clip" css syntax example` — *Locate CSS syntax examples and code snippets demonstrating single-axis scroll container usage.* (8 returned)
  - `"single-axis scroll" OR "overflow: scroll clip" "Intent to" OR chromestatus` — *Track browser implementation status and intent to ship or prototype announcements across engines.* (8 returned)
  - `"single-axis scroll containers" OR "overflow: scroll clip" site:github.com/w3c/csswg-drafts OR site:github.com/whatwg` — *Discover spec discussions, issues, and working group feedback on single-axis scroll containers.* (5 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **5 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "overflow", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "overflow": Chrome 100% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 9 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5067363861004288)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5067363861004288)
- [Specification](https://github.com/w3c/csswg-drafts/pull/13903)
- [Chromium Tracking Bug](https://issues.chromium.org/440038212)
