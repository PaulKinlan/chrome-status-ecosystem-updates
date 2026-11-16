# Long Animation Frames style and layout duration

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Add \`styleDuration\` and \`forcedStyleDuration\` information to the Long Animation Frame API, enabling developers to distinguish style and layout times.

### Motivation

Currently performance-conscious developers have no way to distinguish their style time from their layout time, making CSS performance issues less actionable than they can be.  This feature enables developers to make that distinction.

## Ecosystem Status

- **Momentum:** Quiet (-70 points since 2026-10-19; footprint 285 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** The Long Animation Frames (LoAF) API enhancement in Chrome 157 introduces styleDuration and forcedStyleDuration to dissect rendering phase delays into distinct CSS style recalculations and layout calculations. Web performance engineers and telemetry platforms have strongly welcomed the addition for making Interaction to Next Paint (INP) debugging far more actionable in production. While Chromium leads with full implementation, engine interoperability remains limited as Gecko and WebKit have not yet shipped these sub-duration fields.

### Recommendations
- Actionable Advice: Frontend engineering teams should adopt progressive enhancement by feature-testing for styleDuration and forcedStyleDuration on PerformanceLongAnimationFrameTiming entries in their RUM scripts. This allows teams to harvest granular layout-thrashing diagnostics in Chromium browsers immediately while safely falling back to styleAndLayoutStart in non-supporting engines.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Performance timeline - Long Animation Frames](https://github.com/WebKit/standards-positions/issues/283) [open]

## 📰 Ecosystem Blogs & Articles

- [Long Animation Frames Splits Style From Layout in Chrome 157: Finding Layout Thrashing in the Field \| Trade Assistance LLC](https://trade-assistance.com/blog/long-animation-frames-style-layout-duration-chrome-157) *(trade-assistance.com)*
  > Historically, LoAF grouped rendering work into a combined \`styleAndLayoutStart\` timestamp, making it difficult to differentiate whether rendering delays were caused by expensive CSS style recalculations or complex DOM layout tree updates The addition...
- [SpeedCurve \| The Definitive Guide to Long Animation Frames (LoAF)](https://www.speedcurve.com/blog/guide-long-animation-frames-loaf) *(speedcurve.com)*
  > Historically, LoAF grouped rendering work into a combined \`styleAndLayoutStart\` timestamp, making it difficult to differentiate whether rendering delays were caused by expensive CSS style recalculations or complex DOM layout tree updates
- [chrome.com](https://developer.chrome.com/docs/web-platform/long-animation-frames) *(developer.chrome.com)*
  > \`forcedStyleDuration\` specifically highlights time spent when JavaScript synchronously forces style recalculations before the browser's scheduled render phase (a major contributor to layout thrashing)
- [github.io](https://w3c.github.io/long-animation-frames) *(w3c.github.io)*
  > \*\*What's covered:\*\* Updates to the \`PerformanceLongAnimationFrameTiming\` and \`PerformanceScriptTiming\` interfaces \*\*Same-Origin Attribution:\*\* The specification explicitly clarifies that \`styleDuration\` and \`forcedStyleDuration\` only measure style up...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17740.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Philip Jägenstedt Thu, 15 Oct 2026 01:30:08 ...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Long Animation Frames ...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16019.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; &gt;&gt; \*Flag name on about://flags\* ... milestones\* &gt;&gt; &gt;&gt; M147-M152 &gt;&gt; &gt;&gt; &gt;&gt; \*Link to entry on the Chrome Platform Status\* &gt;&gt; &lt;strong&gt;https://chromestatus.com/feature/5171478175809536?gate=54529...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16023.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Flag name on about://flags\* &gt;&gt;&gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Finch feature name\* &gt;&gt;&gt;&gt;&gt;&gt;...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)*
  > \*Flag name on about://flags\* \*No ...s/476826067 \*Estimated milestones\* M147-M152 \*Link to entry on the Chrome Platform Status\* https://&lt;strong&gt;chromestatus.com/feature/5171478175809536&lt;/strong&gt;?gate=5452953152520192 \*Links to previous Intent discussi...
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 Sep 2026 06:47:27 -0700 \*Conta...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17738.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Thu, 15 Oct 2026 01:02...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17667.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Rick Byers Wed, 07 Oct 2026 08:18:45 -0700 L...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17762.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Mike Taylor Thu, 15 Oct 2026 17:49:20 -0700 ...
- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)*
  > \*Specification\* https://github.com/w3c/long-animation-frames/pull/30 \*Summary\* &lt;strong&gt;Add \`styleDuration\`, \`forcedStyleDuration\`, \`layoutDuration\` and \`forcedLayoutDuration\` information to the Long Animation Frame API, enabling developers to disting...
- [\[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17610.html) *(mail-archive.com)*
  > Best, Alex On Wednesday, September 30, 2026 at 2:47:22 PM UTC+1 Yoav Weiss wrote: &gt; \*Contact emails\* &gt; \[email protected\] &gt; &gt; \*Explainer\* &gt; https://&lt;strong&gt;github.com/w3c/long-animation-frames/pull/30&lt;/strong&gt;#issue-3828859369 &gt; &gt;...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17739.html) *(mail-archive.com)*
  > &gt; &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, ...ng-animation-frames/pull/30 &gt; &gt; \*Summary\* &gt; &lt;strong&gt;Add \`styleDuration\` and \`forcedStyleDuration\` information to the Long &gt; Animation Frame API, enabling developers to distinguish ...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17592.html) *(mail-archive.com)*
  > Hi all! We collected styleDuration, forcedStyleDuration, layoutDuration and forcedLayoutDuration in RUM across Shopify storefronts during the origin trial and compared shops before and after theme upgrades.
- [Chrome 148 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-148-beta) *(developer.chrome.com · 2026-04-08T00:00:00)*
  > This feature adds styleDuration and forcedStyleDuration information to the Long Animation Frame API.
- [Chrome 148  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/148?hl=en) *(developer.chrome.com · 2026-05-05T19:30:03)*
  > Add styleDuration and forcedStyleDuration information to the Long Animation Frame API, enabling developers to distinguish style and layout times.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17740.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Philip Jägenstedt Thu, 15 Oct 2026...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Long Animati...
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to ...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > &gt;&gt; &gt;&gt; &gt;&gt; \*Flag name on about://flags\* ... milestones\* &gt;&gt; &gt;&gt; M147-M152 &gt;&gt; &gt;&gt; &gt;&gt; \*Link to entry on the Chrome Platform Status\* &gt;&gt; &lt;strong&gt;https://chromestatus.com/feature/5171478175809536?...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16023.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Flag name on about://flags\* &gt;&gt;&gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Finch feature name\* &gt;&gt;&gt;&g...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \*Flag name on about://flags\* \*No ...s/476826067 \*Estimated milestones\* M147-M152 \*Link to entry on the Chrome Platform Status\* https://&lt;strong&gt;chromestatus.com/feature/5171478175809536&lt;/strong&gt;?gate=5452953152520192 \*Links to previous Inten...
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 Sep 2026 06:47:27 -0...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17738.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Thu, 15 Oct ...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17667.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Rick Byers Wed, 07 Oct 2026 08:18:...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17762.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Mike Taylor Thu, 15 Oct 2026 17:49...
- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > \*Specification\* https://github.com/w3c/long-animation-frames/pull/30 \*Summary\* &lt;strong&gt;Add \`styleDuration\`, \`forcedStyleDuration\`, \`layoutDuration\` and \`forcedLayoutDuration\` information to the Long Animation Frame API, enabling developers ...
- [\[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17610.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Best, Alex On Wednesday, September 30, 2026 at 2:47:22 PM UTC+1 Yoav Weiss wrote: &gt; \*Contact emails\* &gt; \[email protected\] &gt; &gt; \*Explainer\* &gt; https://&lt;strong&gt;github.com/w3c/long-animation-frames/pull/30&lt;/strong&gt;#issue-3828859369...
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Issues ------ \* w3c/beacon ... (2 by guohuideng2024, tunetheweb) https://github.com/w3c/device-memory/pull/53 \* w3c/long-animation-frames (+1/-0/💬0) 1 pull requests submitted: - 30 (by yoavweiss) https://&lt;strong&gt;github.com/w3c/long-animati...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/web-platform-tests/interop/issues/1372) *(github.com)*
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)*
- [Long Animation Frames style and Layout duration · Issue #4453 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4453) *(github.com)*
- [Long Animation Frames style and layout duration · Issue #1615 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1615) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [Add bounds to LoAF style and layout durations by yoavweiss · Pull Request #63399 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63399) *(github.com)*
- [Releases · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/releases) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 11 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5171478175809536" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/long-animation-frames/pull/30" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"Long Animation Frames style and layout duration" API` — *Core feature API query* (8 returned)
  - `"Long Animation Frames style and layout duration" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performance-conscious" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Long Animation Frames style and layout duration" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Long Animation Frames style and layout duration" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Long Animation Frames" "styleDuration" OR "forcedStyleDuration" tutorial OR guide` — *Find tutorials and developer guides covering style and layout duration metrics in the Long Animation Frames API.* (8 returned)
  - `"styleDuration" "forcedStyleDuration" "PerformanceLongAnimationFrameTiming" OR "LoAF"` — *Locate JavaScript code examples and WebIDL definitions using styleDuration and forcedStyleDuration attributes.* (8 returned)
  - `"Long Animation Frames" "styleDuration" site:developer.chrome.com OR site:web.dev OR "Intent to Ship"` — *Discover Chrome announcements, intent-to-ship threads, and official web developer platform documentation regarding LoAF style and layout timing.* (8 returned)
  - `"Long Animation Frames" "styleDuration" OR "forcedStyleDuration" site:github.com OR site:chromium.org` — *Search W3C GitHub issues and Chromium tracking bugs regarding distinguishing style vs layout performance in LoAF.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5171478175809536)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5171478175809536)
- [Specification](https://github.com/w3c/long-animation-frames/pull/30)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/476826067)
