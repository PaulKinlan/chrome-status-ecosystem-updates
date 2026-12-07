# Scroll snap for single-axis scroll containers

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

This feature lets a single-axis scroll container (for example, one with overflow: auto clip) handle scroll snap area propagation and alignment separately for each axis.  Single-axis scroll containers are now supported (https://chromestatus.com/feature/5067363861004288). Without this feature, such a container captures a snap area on both axes, even the axis it can't scroll. The snap area then can't align on that axis.  With this feature, if a snap area sets alignment on both axes, the single-axis container handles only the axis it scrolls. The other axis goes up to the nearest ancestor scroll container that scrolls in that direction.

### Motivation

This is part of the single-axis scroll container feature (https://github.com/explainers-by-googlers/single-axis-scroll-containers) to align the scroll snap behavior with the sticky header in a single-axis scroll container.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-09; footprint 220 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The 'Scroll snap for single-axis scroll containers' feature resolves a long-standing CSS limitation by allowing single-axis scrollers (such as those configured with 'overflow: auto clip') to process scroll snap alignment exclusively along their active scrolling axis. Enabled by default in Chrome 159, the feature allows snap area requirements on the non-scrolling, clipped axis to propagate upward to ancestor scroll containers rather than locking both dimensions. While Chromium is leading implementation as part of the broader CSSWG Scroll Snap Module Level 1 updates, standards positions in Gecko and WebKit remain open as vendors review edge cases like mixed writing modes.

### Recommendations
- Actionable Advice: Development teams should adopt per-axis scroll snap behavior using progressive enhancement techniques today. While Chrome 159+ provides native per-axis snap propagation, teams should thoroughly test nested scrollers in Firefox and Safari to ensure layouts degrade gracefully when non-Chromium engines treat the scroller as a 2D snap area.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open]
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open]

## Web-features Group

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.9% · Edge 87.6% · Firefox 83.3% · Safari 69.9%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 83.3% · Safari 74.7%
- **Chrome usage:** 0.2% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

## 📰 Ecosystem Blogs & Articles

- [Ready for developer testing: Single-axis scroll containers  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/single-axis-scroll-containers-ready-for-testing) *(developer.chrome.com)*
  > \*\*Source:\*\* \`developer.chrome.com\` \*\*Summary:\*\* This article explores the root CSS quirk that previously forced \`overflow-x: scroll\` combined with \`overflow-y: visible\` to compute \`overflow-y\` to \`auto\` or \`scroll\`, unintentionally creating a 2D scro...
- [chrome.com](https://developer.chrome.com/release-notes/153) *(developer.chrome.com)*
  > The post introduces explicit single-axis scroll syntax (\`overflow: auto clip\` / \`overflow: scroll clip\`) and details how scroll-dependent features—such as \`position: sticky\` and \*\*CSS Scroll Snap\*\*—behave per-axis without interfering with parent scro...
- [chromium.org](https://issues.chromium.org/440038212) *(issues.chromium.org)*
  > It details the spec work led by Google engineers (David Liu, Robert Flack, Vladimir Levin, Free Debreuil) and notes the rollout milestones starting across Chrome 153–159 release channels
- [web.dev](https://web.dev/blog/web-platform-09-2026) *(web.dev)*
  > \*\*Source:\*\* \`web.dev\` & \`developer.chrome.com\` \*\*Summary:\*\* Highlighted in release digests (Chrome 153 and Chrome 156 updates), single-axis scroll containers are presented alongside related CSS features such as \`scroll-axis-lock\` (preventing gesture ...
- [web.dev](https://web.dev/blog/web-platform-08-2026) *(web.dev)*
  > \*\*Summary:\*\* Highlighted in release digests (Chrome 153 and Chrome 156 updates), single-axis scroll containers are presented alongside related CSS features such as \`scroll-axis-lock\` (preventing gesture railing) and \`scroll-snap-type: pair\`
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug 2026 14:06:10 -0700 Contact e...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > This feature lets a &lt;strong&gt;single-axis scroll container&lt;/strong&gt; (for example, one with overflow: auto clip) handle &lt;strong&gt;scroll snap&lt;/strong&gt; area propagation and alignment…
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > This feature lets a &lt;strong&gt;single-axis scroll container&lt;/strong&gt; (for example, one with overflow: auto clip) handle &lt;strong&gt;scroll snap&lt;/strong&gt; area propagation and alignment separately for each axis.
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17374.html) *(mail-archive.com)*
  > I have also asked our social team to share the post on our social channels. Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: &lt;strong&gt;Single-axis scroll containers&lt;/strong&gt; ·…
- [CSS Scroll Snap Module Level 1](https://drafts.csswg.org/css-snappoints-1) *(drafts.csswg.org)*
  > A &lt;strong&gt;single-axis scroll container&lt;/strong&gt; only establishes snap positions in its scrollable axis; specifying &lt;strong&gt;scroll-snap&lt;/strong&gt;-type for an axis which is not one of the box’s scrollable axes has no effect.
- [CSS single-axis scroll containers for horizontal tables with sticky headers - ICS MEDIA](https://ics.media/en/entry/261104) *(ics.media)*
  > CSS single-axis scroll containers for horizontal tables with sticky headers - ICS MEDIA ICS MEDIA Japanese / 日本語 English / 英語 CSS single-axis scroll containers for horizontal tables with sticky headers Nov 4 Published / ICS INC. YAMAMOTO Ryuya CSS Po...
- [Single-axis scroll containers – River Writes - A MediaWiki Blog](https://blog.river.me/single-axis-scroll) *(blog.river.me)*
  > Single-axis scroll containers – River Writes - A MediaWiki Blog This page looks best with JavaScript enabled Single-axis scroll containers 📅 Oct 2, 2026 &middot; ☕ 4 min read 🏷️ #css W3C has finally closed Issue #865 , and I couldn&rsquo;t be happi...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug 2026 14:06:10 -0700...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Feedback so far: Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5086608215900160&lt;/strong&gt;

## 📚 Platform Documentation & Specifications

- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #712 · WebKit/standards-positions](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers #14018 by lcdavid94 · Pull Request #14354 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14354) *(github.com)*
- [\[css-scroll-snap\] Clarify snapping behavior with multiple single-axis scrollers · Issue #14018 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14018) *(github.com)*
- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5086608215900160" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/explainers-by-googlers/single-axis-scroll-snap" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (2 returned)
  - `"drafts.csswg.org/css-scroll-snap-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Scroll snap for single-axis scroll containers" API` — *Core feature API query* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromestatus.com" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Scroll snap for single-axis scroll containers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"single-axis scroll" "scroll-snap" tutorial OR guide` — *Searches for developer tutorials and web articles explaining single-axis scroll snap behavior.* (8 returned)
  - `CSS "scroll-snap-align" "single-axis" container syntax` — *Finds CSS code snippets and syntax usage for single-axis scroll snap propagation.* (8 returned)
  - `"single-axis scroll containers" OR "single-axis-scroll-snap" chrome status` — *Tracks browser implementation, shipping announcements, and web platform adoption.* (8 returned)
  - `"single-axis" "scroll-snap" site:github.com/explainers-by-googlers OR site:github.com/w3c/csswg-drafts` — *Discovers standards discussions, explainers, and spec issue threads around single-axis scroll snapping.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-snap", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-snap": Chrome 90.9% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5086608215900160)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5086608215900160)
- [Specification](https://drafts.csswg.org/css-scroll-snap-1)
- [Chromium Tracking Bug](http://crbug.com/473576119)
