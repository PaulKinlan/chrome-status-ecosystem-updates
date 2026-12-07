# Long Animation Frames style and layout duration

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Add \`styleDuration\` and \`forcedStyleDuration\` information to the Long Animation Frame API, enabling developers to distinguish style and layout times.

### Motivation

Currently performance-conscious developers have no way to distinguish their style time from their layout time, making CSS performance issues less actionable than they can be.  This feature enables developers to make that distinction.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-11-09; footprint 325 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The addition of styleDuration and forcedStyleDuration to the Long Animation Frames (LoAF) API in Chrome 157 closes a critical diagnostic gap by separating style recalculations from layout rendering work. Performance engineers and Real User Monitoring (RUM) providers strongly welcome the fine-grained timing data for pinpointing Interaction to Next Paint (INP) bottlenecks and layout thrashing in production. However, overall cross-browser interoperability remains uneven because the underlying LoAF API is currently shipped only in Chromium browsers.

### Recommendations
- Actionable Advice: Web performance teams should instrument these new duration properties via progressive enhancement inside existing PerformanceObserver handlers today. By checking for the presence of styleDuration and forcedStyleDuration, monitoring tools can immediately surface detailed rendering breakdowns in Chromium browsers without risking errors in non-supporting engines.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Performance timeline - Long Animation Frames](https://github.com/WebKit/standards-positions/issues/283) [open]

## 📰 Ecosystem Blogs & Articles

- [Long Animation Frames Splits Style From Layout in Chrome 157: Finding Layout Thrashing in the Field \| Trade Assistance LLC](https://trade-assistance.com/blog/long-animation-frames-style-layout-duration-chrome-157) *(trade-assistance.com)*
  > The \*\*Long Animation Frames (LoAF) API\*\* update adding \`styleDuration\` and \`forcedStyleDuration\` (alongside \`layoutDuration\` and \`forcedLayoutDuration\`) enhances front-end performance debugging by separating rendering tasks in the browser Historicall...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/qvGqBcSOFTQ/m/mvEiCIGOCAAJ) *(groups.google.com)*
  > \*\*Improves Real User Monitoring (RUM):\*\* Enables developers to detect whether rendering delays—affecting metrics like Interaction to Next Paint (INP)—are driven by heavy CSS selectors, complex layout trees, or layout thrashing in production environme...
- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5171478175809536?gate=6516503656660992) *(img896-dot-cr-status.appspot.com)*
  > \*\*Feature Entry & Intent to Experiment:\*\* The \*Chrome Platform Status\* listing for \*"Long Animation Frames style and layout duration"\*
- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri, 06 Mar 2026 08:58:16 -0800 \*C...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Long Animation ...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Sun, 08 Mar 2026 20:37:04 ...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16020.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri, 06 Mar 2026 09:12:41 ...
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 Sep 2026 06:47:27 -0700 \*Conta...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16023.html) *(mail-archive.com)*
  > &lt;strong&gt;https://chromestatus.com/feature/5171478175809536?gate=5452953152520192&lt;/strong&gt; · Flag name ... &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Flag name ... &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; &gt;&...
- [\[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17610.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Alex Russell Wed, 30 Sep 2026 08:35:51 -0700 LGTM1; ...
- [\[blink-dev\] Intent to Prototype: Long Animation Frames style duration](https://www.mail-archive.com/blink-dev@chromium.org/msg15596.html) *(mail-archive.com)*
  > Yoav Weiss (@Shopify) Mon, 19 Jan 2026 02:27:24 -0800 Contact emails \[email protected\] Explainer &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16018.html) *(mail-archive.com)*
  > Contact emails &gt; \[email protected\] &gt; &gt; Explainer &gt; &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt; &gt; &gt; Specification &gt;…
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16021.html) *(mail-archive.com)*
  > …\[email protected\] &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Explainer &gt;&gt;&gt;&gt; &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt; &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Specification &gt;&gt;&gt;&gt;…
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17738.html) *(mail-archive.com)*
  > Summary &lt;strong&gt;Add styleDuration and forcedStyleDuration information to the Long Animation Frame API&lt;/strong&gt;, enabling developers to distinguish style and layout times.
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17740.html) *(mail-archive.com)*
  > Best, &gt;&gt; &gt;&gt; Alex &gt;&gt; &gt;&gt; On ... &gt;&gt; &lt;strong&gt;Add styleDuration and forcedStyleDuration information to the Long &gt;&gt; Animation Frame API&lt;/strong&gt;, enabling developers to distinguish style and layout &gt;&gt; times.
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17739.html) *(mail-archive.com)*
  > Best, &gt; &gt; Alex &gt; &gt; On Wednesday, ... &gt; &lt;strong&gt;Add styleDuration and forcedStyleDuration information to the Long &gt; Animation Frame API, enabling developers to distinguish style and layout&lt;/strong&gt; &gt; times.
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17667.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration · Rick Byers…
- [Re: \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17762.html) *(mail-archive.com)*
  > …Summary Add styleDuration and forcedStyleDuration information to the &lt;strong&gt;Long Animation Frame&lt;/strong&gt; API, enabling developers to distinguish &lt;strong&gt;style and layout&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17592.html) *(mail-archive.com)*
  > Fair. Does that mean that these style and layout calcs are not · accounted for in the current probes? are they accounted from in the
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > &lt;strong&gt;PerformanceLongAnimationFrameTiming objects have the new styleDuration and layoutDuration properties&lt;/strong&gt;, which report the time that&#x27;s spent…
- [Chrome 148 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-148-beta) *(developer.chrome.com · 2026-04-08T00:00:00)*
  > This feature adds &lt;strong&gt;styleDuration and forcedStyleDuration information to the Long Animation Frame API&lt;/strong&gt;.
- [Chrome 148  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/148) *(developer.chrome.com · 2026-05-05T00:00:00)*
  > &lt;strong&gt;Add styleDuration and forcedStyleDuration information to the Long Animation Frame API&lt;/strong&gt;, enabling developers to distinguish style and…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri, 06 Mar 2026 08:58:1...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Long ...
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to ...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Sun, 08 Mar 2026...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16020.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri, 06 Mar 2026...
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 Sep 2026 06:47:27 -0...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16023.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5171478175809536?gate=5452953152520192&lt;/strong&gt; · Flag name ... &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Flag name ... &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;...
- [\[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17610.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Long Animation Frames style and layout duration Alex Russell Wed, 30 Sep 2026 08:35:51 -07...
- [\[blink-dev\] Intent to Prototype: Long Animation Frames style duration](https://www.mail-archive.com/blink-dev@chromium.org/msg15596.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Yoav Weiss (@Shopify) Mon, 19 Jan 2026 02:27:24 -0800 Contact emails \[email protected\] Explainer &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt;
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > …\* w3c/long-animation-frames (+1/-0/💬0) 1 pull requests submitted: - 30 (by yoavweiss) &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30&lt;/strong&gt; Repositories tracked…
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > (by colelao) https://&lt;strong&gt;github&lt;/strong&gt;.co... - 57 (by tunetheweb) https://github.com/w3c/device-memory/pull/57 \* &lt;strong&gt;w3c/long-animation-frames&lt;/strong&gt; (+0/-0/💬1) 1 pull requests received 1 new comments: - #30…
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16018.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > Contact emails &gt; \[email protected\] &gt; &gt; Explainer &gt; &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt; &gt; &gt; Specification &gt;…
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16021.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369`)*
  > …\[email protected\] &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Explainer &gt;&gt;&gt;&gt; &lt;strong&gt;https://github.com/w3c/long-animation-frames/pull/30#issue-3828859369&lt;/strong&gt; &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Specification &gt;&gt;&gt;&gt;…

## 📚 Platform Documentation & Specifications

- [Long animation frame timing - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Long_animation_frame_timing) *(developer.mozilla.org)*
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)*
- [Long Animation Frames style and Layout duration · Issue #4453 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4453) *(github.com)*
- [Long Animation Frames style and layout duration · Issue #1615 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1615) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [Align existing LoAF tests with spec and expand coverage by noamr · Pull Request #63724 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63724) *(github.com)*
- [Release merge\_pr\_63724 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63724) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 11 planned queries — **29 verified relevant**
  - `"chromestatus.com/feature/5171478175809536" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/long-animation-frames/pull/30" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"Long Animation Frames style and layout duration" API` — *Core feature API query* (8 returned)
  - `"Long Animation Frames style and layout duration" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performance-conscious" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Long Animation Frames style and layout duration" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Long Animation Frames style and layout duration" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Long Animation Frames" OR "LoAF" "styleDuration" OR "forcedStyleDuration" guide OR tutorial` — *Find developer guides and tutorials explaining how to measure style and layout duration using the updated Long Animation Frames API.* (8 returned)
  - `"PerformanceLongAnimationFrameTiming" "styleDuration" "forcedStyleDuration"` — *Search for JavaScript code snippets and WebIDL interface usages of styleDuration and forcedStyleDuration attributes.* (8 returned)
  - `"styleDuration" "forcedStyleDuration" site:developer.chrome.com OR site:web.dev` — *Discover official browser releases and Web Vitals documentation introducing style and layout duration metrics.* (8 returned)
  - `"styleDuration" "forcedStyleDuration" "Long Animation Frames" OR "long-animation-frames"` — *Locate performance engineering discussions, spec proposals, and community feedback regarding LoAF style vs layout timings.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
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
