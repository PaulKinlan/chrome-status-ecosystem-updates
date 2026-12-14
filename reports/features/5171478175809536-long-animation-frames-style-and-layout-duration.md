# Long Animation Frames style and layout duration

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Add \`styleDuration\` and \`forcedStyleDuration\` information to the Long Animation Frame API, enabling developers to distinguish style and layout times.

### Motivation

Currently performance-conscious developers have no way to distinguish their style time from their layout time, making CSS performance issues less actionable than they can be.  This feature enables developers to make that distinction.

## Ecosystem Status

- **Momentum:** Moderate (+40 points since 2026-11-16; footprint 325 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Shipping enabled by default in Chrome 157, the Long Animation Frames style and layout duration update decomposes aggregate rendering and script metrics into granular style and layout durations. The addition is widely praised by web performance specialists for unlocking actionable field diagnostics for Interaction to Next Paint (INP), though it remains Chromium-exclusive without Baseline support. Cross-browser consensus remains unresolved, as peer engine maintainers have raised concerns regarding how cleanly interleaved rendering steps can be decoupled.

### Recommendations
- Actionable Advice: Performance monitoring teams should adopt \`styleDuration\` and \`forcedStyleDuration\` as progressive enhancements, feature-detecting the properties and falling back to aggregate metrics like \`forcedStyleAndLayoutDuration\` for non-supporting browsers. Engineering teams investigating high INP scores can immediately use these metrics in Chromium telemetry to isolate selector recalculation delays from geometry reflows.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Performance timeline - Long Animation Frames](https://github.com/WebKit/standards-positions/issues/283) [open]

## 📰 Ecosystem Blogs & Articles

- [Long Animation Frames Splits Style From Layout in Chrome 157: Finding Layout Thrashing in the Field \| Trade Assistance LLC](https://trade-assistance.com/blog/long-animation-frames-style-layout-duration-chrome-157) *(trade-assistance.com)*
  > The \*\*Long Animation Frames (LoAF) API\*\* helps developers diagnose responsiveness issues and UI jank (critical for metrics like Interaction to Next Paint / INP) by surfacing slow frames exceeding 50ms and attributing delays to individual scripts Prev...
- [Long Animation Frames API](https://w3c.github.io/long-animation-frames) *(w3c.github.io)*
  > The new feature update—\*\*"Long Animation Frames style and layout duration"\*\*—introduces dedicated metrics, primarily \`styleDuration\` and \`forcedStyleDuration\` (alongside corresponding \`layoutDuration\` and \`forcedLayoutDuration\` values) \*\*Source:\*\* \[W...
- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5171478175809536?gate=6516503656660992) *(img896-dot-cr-status.appspot.com)*
  > The new feature update—\*\*"Long Animation Frames style and layout duration"\*\*—introduces dedicated metrics, primarily \`styleDuration\` and \`forcedStyleDuration\` (alongside corresponding \`layoutDuration\` and \`forcedLayoutDuration\` values) \*\*Why it matte...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/qvGqBcSOFTQ/m/mvEiCIGOCAAJ) *(groups.google.com)*
  > \*\*Source:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/5171478175809536) & Chromium \`blink-dev\` Intent discussions
- [chrome.com](https://developer.chrome.com/docs/web-platform/long-animation-frames) *(developer.chrome.com)*
  > Performance tooling vendors emphasize that Chrome DevTools and Lighthouse are lab-only tools that often fail to capture sporadic, real-world user interaction delays Bringing granular style-versus-layout attribution to the browser's native Performance...
- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri, 06 Mar 2026 08:58:16 -0800 \*C...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Long Animation ...
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 Sep 2026 06:47:27 -0700 \*Conta...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16019.html) *(mail-archive.com)*
  > Flag name on about://flags ... milestones &gt;&gt; &gt;&gt; M147-M152 &gt;&gt; &gt;&gt; &gt;&gt; Link to entry on the Chrome Platform Status &gt;&gt; &lt;strong&gt;https://chromestatus.com/feature/5171478175809536?gate=5452953152520192&lt;/strong&gt; &gt;&gt;…
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17762.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Mike Taylor Thu, 15 Oct 2026 17:49:20 -0700 ...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17738.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Thu, 15 Oct 2026 01:02...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17667.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Rick Byers Wed, 07 Oct 2026 08:18:45 -0700 L...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)*
  > &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt; · Where is the implementation for this? On Fri, Mar 6, 2026 at 6:04 PM Ian Kilpatrick &lt;\[email protected\]&gt; wrote: Ah I…
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16018.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Experiment: &lt;strong&gt;Long Animation Frames&lt;/strong&gt; style/layout duration · Ian Kilpatrick Fri, 06 Mar 2026 09:02:38 -0800 · On Fri, Mar 6…
- [\[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17610.html) *(mail-archive.com)*
  > &lt;strong&gt;Add styleDuration and forcedStyleDuration information to the Long &gt; Animation Frame API&lt;/strong&gt;, enabling developers to distinguish style and layout &gt; times.
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17740.html) *(mail-archive.com)*
  > Best, &gt;&gt; &gt;&gt; Alex &gt;&gt; &gt;&gt; On ... &gt;&gt; &lt;strong&gt;Add styleDuration and forcedStyleDuration information to the Long &gt;&gt; Animation Frame API&lt;/strong&gt;, enabling developers to distinguish style and layout &gt;&gt; times.
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17739.html) *(mail-archive.com)*
  > Origin Trial Name · &lt;strong&gt;Long Animation Frames - separate style and layout durations&lt;/strong&gt; · Philip Jägenstedt Thu, 15 Oct 2026 01:28:45 -0700
- [\[blink-dev\] Intent to Prototype: Long Animation Frames style duration](https://www.mail-archive.com/blink-dev@chromium.org/msg15596.html) *(mail-archive.com)*
  > Yoav Weiss (@Shopify) Mon, 19 Jan 2026 02:27:24 -0800

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri, 06 Mar 2026 08:58:1...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Long ...
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to ...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > The spec for &lt;strong&gt;https://chromestatus.com/feature/5171478175809536&lt;/strong&gt; was only merged yesterday, I will have to re-run Collection next week when I have the IDL.
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 Sep 2026 06:47:27 -0...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Flag name on about://flags ... milestones &gt;&gt; &gt;&gt; M147-M152 &gt;&gt; &gt;&gt; &gt;&gt; Link to entry on the Chrome Platform Status &gt;&gt; &lt;strong&gt;https://chromestatus.com/feature/5171478175809536?gate=5452953152520192&lt;/strong&gt; &...
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17762.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Mike Taylor Thu, 15 Oct 2026 17:49...
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > (by colelao) https://&lt;strong&gt;github&lt;/strong&gt;.co... - 57 (by tunetheweb) https://github.com/w3c/device-memory/pull/57 \* &lt;strong&gt;w3c/long-animation-frames&lt;/strong&gt; (+0/-0/ 1) 1 pull requests received 1 new comments: - #30…
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17738.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Thu, 15 Oct ...
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > …\* w3c/long-animation-frames (+1/-0/ 0) 1 pull requests submitted: - 30 (by yoavweiss) &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30&lt;/strong&gt; Repositories tracked…
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17667.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Rick Byers Wed, 07 Oct 2026 08:18:...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt; · Where is the implementation for this? On Fri, Mar 6, 2026 at 6:04 PM Ian Kilpatrick &lt;\[email protected\]&gt; wrote: Ah I…
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16018.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Experiment: &lt;strong&gt;Long Animation Frames&lt;/strong&gt; style/layout duration · Ian Kilpatrick Fri, 06 Mar 2026 09:02:38 -0800 · On Fri, Mar 6…

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceScriptTiming/forcedStyleAndLayoutDuration) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongAnimationFrameTiming) *(developer.mozilla.org)*
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)*
- [Long Animation Frames style and Layout duration · Issue #4453 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4453) *(github.com)*
- [Long Animation Frames style and layout duration · Issue #1615 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1615) *(github.com)*
- [Align existing LoAF tests with spec and expand coverage by noamr · Pull Request #63724 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63724) *(github.com)*
- [Add bounds to LoAF style and layout durations by yoavweiss · Pull Request #63399 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63399) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [Release merge\_pr\_63724 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63724) *(github.com)*
- [style\_layout\_duration\_security\_privacy\_questionnaire.md · GitHub](https://gist.github.com/yoavweiss/18e5c13239c43e34dadeda0fd2846834) *(gist.github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **25 verified relevant**
  - `"chromestatus.com/feature/5171478175809536" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/long-animation-frames/pull/30" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"Long Animation Frames style and layout duration" API` — *Core feature API query* (8 returned)
  - `"Long Animation Frames style and layout duration" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performance-conscious" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Long Animation Frames style and layout duration" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Long Animation Frames style and layout duration" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Long Animation Frames" ("styleDuration" OR "forcedStyleDuration") (tutorial OR guide OR "CSS performance")` — *Finds technical blog posts and guides explaining how to diagnose CSS recalc and layout bottlenecks using the new LoAF properties.* (8 returned)
  - `"PerformanceObserver" "long-animation-frame" "styleDuration"` — *Locates real-world JavaScript code snippets and implementation patterns observing long animation frames with style duration data.* (5 returned)
  - `"styleDuration" "forcedStyleDuration" ("Intent to Prototype" OR "Intent to Ship" OR Chrome)` — *Tracks browser vendor release notes, implementation status, and standard adoption announcements across Chromium and web standards bodies.* (8 returned)
  - `"long-animation-frame" ("styleDuration" OR "forcedStyleDuration") (site:github.com OR site:news.ycombinator.com OR site:reddit.com)` — *Discovers web developer reactions, feedback, and technical discussions in developer communities and spec issue trackers.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 5 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 9 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 12 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5171478175809536)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5171478175809536)
- [Specification](https://github.com/w3c/long-animation-frames/pull/30)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/476826067)
