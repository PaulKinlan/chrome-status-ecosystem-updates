# WebRTC Diagnostic Logging API

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

The Real-time Communication for the Web (\[WebRTC\](https://webrtc.org/)) Diagnostic Logging API allows authorized web applications to trigger the collection of WebRTC diagnostic data so that it can be used for local debugging. It also allows an application to share the WebRTC diagnostic data with the user agent vendor, subject to user authorization, with the purpose of providing information that can help fix bugs in or improve the user agent.  Admins can enable diagnostic logs with the enterprise policy \[WebRtcDiagnosticLogCollectionAllowedForOrigins\](https://chromeenterprise.google/policies/#WebRtcDiagnosticLogCollectionAllowedForOrigins).

### Motivation

WebRTC applications often encounter complex connectivity or media quality issues that are difficult to reproduce in local environments. To debug these issues in production, sometimes it is helpful for developers to have access to internal state and performance metrics. This also applies to issues in the user agent.  The WebRTC Web Diagnostic Logging API allows authorized web applications to trigger the collection of WebRTC diagnostic data so that it can be used for local debugging. It also allows an application to share the WebRTC diagnostic data with the user agent vendor, subject to user authorization, with the purpose of providing information that can help fix bugs in or improve the user agent.

## Ecosystem Status

- **Momentum:** Moderate (+120 points since 2026-10-19; footprint 320 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The WebRTC Diagnostic Logging API allows authorized web applications to initiate internal WebRTC log collection for local debugging and browser vendor bug reporting, enabled by default in Chrome 156 with enterprise policy controls. While the W3C TAG satisfied its design review and Chromium is pushing the API to solve complex production media issues, multi-engine adoption remains absent. The API stands as a Chromium-driven capability primarily suited for managed enterprise environments rather than a cross-browser standard.

### Recommendations
- Actionable Advice: Web teams building WebRTC applications should treat this API as a progressive enhancement behind feature detection and enterprise policy enablement in Chromium environments. For cross-browser applications, teams should continue depending on standard \`RTCPeerConnection.getStats()\` telemetries and application-level logging.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "I think those are pretty weak use cases for adding a web API.  &gt; \* An organization has a custom WebRTC deployment and they want to analyze logs at sca..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebRTC Diagnostic Logging](https://github.com/WebKit/standards-positions/issues/699) [open]
- **Mozilla:** [WebRTC Diagnostic Logging](https://github.com/mozilla/standards-positions/issues/1436) [open]

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 66 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 73.2% · Edge 73.2% · Firefox 83.1% · Safari 72.4%; experimental: Chrome 73.2% · Edge 72.8% · Firefox 87.8% · Safari 74.8%

## 📰 Ecosystem Blogs & Articles

- [WebRTC Diagnostic Logging API](https://wicg.github.io/webrtc-diagnostic-logging) *(wicg.github.io)*
  > The \*\*WebRTC Diagnostic Logging API\*\* (incubated as part of the \[W3C WebRTC Extensions specification\](https://w3c.github.io/webrtc-extensions/#diagnostic-logging) The \*\*WebRTC Diagnostic Logging API\*\* (incubated as part of the \[W3C WebRTC Extensions ...
- [samsung.com](https://developer.samsung.com/browser/policy/web-rtc-diagnostic-log-collection-allowed-for-origins.html) *(developer.samsung.com)*
  > \*\*Enterprise Controls\*\*: System administrators can explicitly allow origin-level collection via the enterprise policy \`WebRtcDiagnosticLogCollectionAllowedForOrigins\` \*\*Source\*\*: \*Chrome Enterprise & Samsung Browser Policy Documentation\*
- [\[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17731.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chromestatus Wed, 14 Oct 2026 16:35:06 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16867.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Thu, 25 Jun 2026 02:57:32 -0700 After discuss...
- [\[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16832.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Chromestatus Tue, 23 Jun 2026 08:58:45 -0700 Contact emails \[email&#160;protected\] E...
- [\[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17555.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Chromestatus Fri, 25 Sep 2026 08:29:54 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16865.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Wed, 24 Jun 2026 16:07:36 -0700 Correction: T...
- [Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17816.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chris Harrelson Wed, 21 Oct 2026 08:18:45 -0700 LGTM On Wed, O...
- [Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16877.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Chris Harrelson Thu, 25 Jun 2026 13:13:46 -0700 LGTM On Thu, Jun 25,...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17563.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Philip Jägenstedt Mon, 28 Sep 2026 07:02:18 -0700 LGTM1 On Fri, Sep 25, 2026 at 5:29 PM ...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17571.html) *(mail-archive.com)*
  > &gt; LGTM1 &gt; &gt; On Fri, Sep 25, 2026 ...ostic-logging &gt;&gt; &gt;&gt; \*Summary\* &gt;&gt; &lt;strong&gt;The WebRTC Web Diagnostic Logging API allows authorized web applications &gt;&gt; to trigger the collection of WebRTC diagnostic data so that it c...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17604.html) *(mail-archive.com)*
  > &gt; &gt; On Monday, September 28, 2026 ... &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;The WebRTC Web Diagnostic Logging API allows authorized web applications &gt;&gt;&gt; to trigger the collection of WebRTC diagnostic data so that it ...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17638.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt wrote: &gt;&gt; &gt; LGTM1 &gt;&gt;&gt; &gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt; \[email protected\]&gt; wrote: &gt;&gt;&gt; &gt;&g...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17642.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt &gt;&gt;&gt; wrote: &gt;&gt;&gt; &gt;&gt; LGTM1 &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt;&gt; \[email ...
- [Implement WebRTC diagnostic logging API \[481412281\] - Chromium](https://issues.chromium.org/issues/481412281) *(issues.chromium.org)*
  > This CL introducees an RTCLoggingDispatcher, which handles IPC requests for WebRTC diagnostic logging. The functionality is gated behind a Blink RuntimeEnabledFeature flag.
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > It also allows an application to ... fix bugs in or improve the user agent. &lt;strong&gt;Admins can enable diagnostic logs with the enterprise policy WebRtcDiagnosticLogCollectionAllowedForOrigins&lt;/strong&gt;....
- [Chrome 150  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/150) *(developer.chrome.com · 2026-06-30T00:00:00)*
  > The application gets an ID that can be attached to a bug report, similar to crashes. &lt;strong&gt;Diagnostic logs are enabled with an enterprise policy called WebRtcDiagnosticLogCollectionAllowedForOrigins&lt;/strong&gt;.
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=156) *(chromeenterprise.google)*
  > It also allows an application to ... fix bugs in or improve the user agent. &lt;strong&gt;Admins can enable diagnostic logs with the enterprise policy WebRtcDiagnosticLogCollectionAllowedForOrigins&lt;/strong&gt;....
- [Chrome Platform Status](https://chromestatus.com/feature/5091582546149376/activity) *(chromestatus.com)*
  > Chrome Platform Status

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17731.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chromestatus Wed, 14 Oct 2026 16:35:06 -0700 Contact emails ...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16867.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Thu, 25 Jun 2026 02:57:32 -0700 Aft...
- [\[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16832.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Chromestatus Tue, 23 Jun 2026 08:58:45 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17555.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Chromestatus Fri, 25 Sep 2026 08:29:54 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Wed, 24 Jun 2026 16:07:36 -0700 Cor...
- [Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17816.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chris Harrelson Wed, 21 Oct 2026 08:18:45 -0700 LGTM...
- [Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Chris Harrelson Thu, 25 Jun 2026 13:13:46 -0700 LGTM On Th...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17563.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Philip Jägenstedt Mon, 28 Sep 2026 07:02:18 -0700 LGTM1 On Fri, Sep 25, 2026 a...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17571.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > &gt; LGTM1 &gt; &gt; On Fri, Sep 25, 2026 ...ostic-logging &gt;&gt; &gt;&gt; \*Summary\* &gt;&gt; &lt;strong&gt;The WebRTC Web Diagnostic Logging API allows authorized web applications &gt;&gt; to trigger the collection of WebRTC diagnostic data so...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17604.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > &gt; &gt; On Monday, September 28, 2026 ... &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;The WebRTC Web Diagnostic Logging API allows authorized web applications &gt;&gt;&gt; to trigger the collection of WebRTC diagnostic data s...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17638.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > &gt;&gt; &gt;&gt; On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt wrote: &gt;&gt; &gt; LGTM1 &gt;&gt;&gt; &gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt; \[email protected\]&gt; wrote: &gt;&gt;&...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17642.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > &gt;&gt;&gt; &gt;&gt;&gt; On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt &gt;&gt;&gt; wrote: &gt;&gt;&gt; &gt;&gt; LGTM1 &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt;&g...

## 📚 Platform Documentation & Specifications

- [WebRTC Diagnostic Logging API · Issue #1343 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1343) *(github.com)*
- [w3.org](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1250) *(tag-github-bot.w3.org)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [GitHub - WICG/webrtc-diagnostic-logging · GitHub](https://github.com/WICG/webrtc-diagnostic-logging) *(github.com)*
- [WebRTC diagnostic logging · Issue #4531 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4531) *(github.com)*
- [WebRTC Diagnostic Logging API · Issue #272 · WICG/proposals · GitHub](https://github.com/WICG/proposals/issues/272) *(github.com)*
- [Incubation: WebRTC Diagnostic Logging · Issue #1250 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1250) *(github.com)*
- [GitHub - JinDX/webrtc-diagnostic-logging · GitHub](https://github.com/JinDX/webrtc-diagnostic-logging) *(github.com)*
- [GitHub - foolip/webrtc-diagnostic-logging · GitHub](https://github.com/foolip/webrtc-diagnostic-logging) *(github.com)*
- [WebRTC Diagnostic Logging · Issue #1436 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1436) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/5091582546149376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webrtc-extensions" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebRTC Diagnostic Logging API" API` — *Core feature API query* (8 returned)
  - `"WebRTC Diagnostic Logging API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webrtc.org" OR "chromeenterprise.google" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebRTC Diagnostic Logging API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebRTC Diagnostic Logging API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebRTC Diagnostic Logging API" OR "webrtc-diagnostic-logging" tutorial OR guide OR debugging` — *Find practical developer guides, blog posts, and debugging workflows for the WebRTC Diagnostic Logging API.* (8 returned)
  - `"WebRtcDiagnosticLogCollectionAllowedForOrigins" OR "WICG/webrtc-diagnostic-logging" code OR sample OR webidl` — *Discover JavaScript code examples, policy configuration snippets, and spec definitions for WebRTC diagnostic logs.* (8 returned)
  - `"WebRTC Diagnostic Logging" OR "WebRtcDiagnosticLogCollectionAllowedForOrigins" "intent to" OR chrome policy OR release` — *Track enterprise policy adoption, browser vendor support, and Intent to Ship announcements.* (8 returned)
  - `"webrtc-diagnostic-logging" OR "WebRTC Diagnostic Logging" site:github.com OR site:bugs.chromium.org` — *Locate developer feedback, specification discussions, and browser bug tracker threads about WebRTC diagnostic logging.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 6 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 66 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 73.2% passing (stable)*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5091582546149376)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5091582546149376)
- [Specification](https://w3c.github.io/webrtc-extensions/#diagnostic-logging)
- [Chromium Tracking Bug](https://crbug.com/481412281)
