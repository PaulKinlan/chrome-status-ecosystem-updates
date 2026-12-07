# WebRTC Diagnostic Logging API

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

The Real-time Communication for the Web (\[WebRTC\](https://webrtc.org/)) Diagnostic Logging API allows authorized web applications to trigger the collection of WebRTC diagnostic data so that it can be used for local debugging. It also allows an application to share the WebRTC diagnostic data with the user agent vendor, subject to user authorization, with the purpose of providing information that can help fix bugs in or improve the user agent.  Admins can enable diagnostic logs with the enterprise policy \[WebRtcDiagnosticLogCollectionAllowedForOrigins\](https://chromeenterprise.google/policies/#WebRtcDiagnosticLogCollectionAllowedForOrigins).

### Motivation

WebRTC applications often encounter complex connectivity or media quality issues that are difficult to reproduce in local environments. To debug these issues in production, sometimes it is helpful for developers to have access to internal state and performance metrics. This also applies to issues in the user agent.  The WebRTC Web Diagnostic Logging API allows authorized web applications to trigger the collection of WebRTC diagnostic data so that it can be used for local debugging. It also allows an application to share the WebRTC diagnostic data with the user agent vendor, subject to user authorization, with the purpose of providing information that can help fix bugs in or improve the user agent.

## Ecosystem Status

- **Momentum:** Quiet (-60 points since 2026-11-09; footprint 270 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The WebRTC Diagnostic Logging API allows authorized web applications to trigger internal user-agent diagnostic logging during live media sessions, helping enterprise administrators and browser vendors debug complex connection and media pipeline issues using opaque session UUIDs without exposing sensitive log contents to JavaScript runtime scripts. Shipped enabled by default in Chrome 156, the feature is heavily gated by enterprise policy management (\`WebRtcDiagnosticLogCollectionAllowedForOrigins\`). While W3C WebRTC Working Group representatives approved its inclusion in the WebRTC Extensions specification, cross-browser alignment remains asymmetrical as Firefox and Safari have not implemented the API.

### Recommendations
- Actionable Advice: Web development teams should treat the WebRTC Diagnostic Logging API strictly as a progressive enhancement for enterprise and internal organization deployments where browser policy management can be provisioned. Developers should guard calls behind feature detection on static \`RTCPeerConnection\` logging methods (\`startDiagnosticLogging\`, \`stopDiagnosticLogging\`, \`cancelDiagnosticLogging\`) and rely on \`RTCPeerConnection.getStats()\` for consumer-facing real-time telemetry.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "I think those are pretty weak use cases for adding a web API.  &gt; \* An organization has a custom WebRTC deployment and they want to analyze logs at sca..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebRTC Diagnostic Logging](https://github.com/WebKit/standards-positions/issues/699) [open]
- **Mozilla:** [WebRTC Diagnostic Logging](https://github.com/mozilla/standards-positions/issues/1436) [open]

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 67 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.5% · Firefox 84.6% · Safari 71.9%; experimental: Chrome 73.5% · Edge 73.1% · Firefox 88.8% · Safari 74.2%

## 📰 Ecosystem Blogs & Articles

- [WebRTC Diagnostic Logging API](https://wicg.github.io/webrtc-diagnostic-logging) *(wicg.github.io)*
  > The \*\*WebRTC Diagnostic Logging API\*\* provides a standardized programmatic interface for web applications to start, stop, and cancel the collection of browser-level diagnostic logs during WebRTC sessions The WebRTC Diagnostic Logging API allows autho...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/HeBQEx0dFaY/m/6jAcFPU1CAAJ) *(groups.google.com)*
  > WebRTC applications frequently encounter complex networking, hardware, or media quality issues in production environments that are difficult to reproduce locally The WebRTC Diagnostic Logging API allows authorized web applications to trigger internal...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/webrtc-diagnostic-logging-api/bug-report-companion) *(chrome-platform-showcase.com)*
  > Instead, starting a session returns a unique, opaque \*\*Session UUID\*\* \*\*Bug-Report Integration:\*\* Developers attach the generated session UUID to their application bug reports or telemetry
- [chromeenterprise.google](https://chromeenterprise.google/policies/web-rtc-event-log-collection-allowed) *(chromeenterprise.google)*
  > When shared with browser vendors or internal enterprise IT, the vendor/admin can correlate application reports with browser-level diagnostic traces
- [chromeenterprise.google](https://chromeenterprise.google/policies/web-rtc-diagnostic-log-collection-allowed-for-origins) *(chromeenterprise.google)*
  > \*\*Enterprise Control (\`WebRtcDiagnosticLogCollectionAllowedForOrigins\`):\*\* To prevent malicious or unauthorized logging, the API is gated behind enterprise policy management IT administrators explicitly list authorized origins that are permitted to t...
- [samsung.com](https://developer.samsung.com/browser/policy/web-rtc-diagnostic-log-collection-allowed-for-origins.html) *(developer.samsung.com)*
  > \*\*Key Takeaway:\*\* Administrators use \`WebRtcDiagnosticLogCollectionAllowedForOrigins\` to configure origin match patterns (e.g., \`https://\*.example.com\`)
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ad0118b.bcaae8da.1bd4b2.0015.GAE%40google.com) *(groups.google.com)*
  > \*\*Source:\*\* \*W3C TAG & Browser Standards Positions (Gecko / WebKit)\* \*\*Overview:\*\* Discusses consensus across major browser engines regarding WebRTC debugging extensions
- [\[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17731.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chromestatus Wed, 14 Oct 2026 16:35:06 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17555.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Chromestatus Fri, 25 Sep 2026 08:29:54 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [\[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16832.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Chromestatus Tue, 23 Jun 2026 08:58:45 -0700 Contact emails \[email&#160;protected\] E...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16867.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Thu, 25 Jun 2026 02:57:32 -0700 After discuss...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16865.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Wed, 24 Jun 2026 16:07:36 -0700 Correction: T...
- [Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16877.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Chris Harrelson Thu, 25 Jun 2026 13:13:46 -0700 LGTM On Thu, Jun 25,...
- [Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17816.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chris Harrelson Wed, 21 Oct 2026 08:18:45 -0700 LGTM On Wed, O...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17563.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Philip Jägenstedt Mon, 28 Sep 2026 07:02:18 -0700 LGTM1 On Fri, Sep 25, 2026 at 5:29 PM ...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17571.html) *(mail-archive.com)*
  > LGTM1 &gt; &gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt; \[email protected\]&gt; wrote: &gt; &gt;&gt; Contact emails &gt;&gt; \[email protected\] &gt;&gt; &gt;&gt; &lt;strong&gt;Explainer&lt;/strong&gt; &gt;&gt;…
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17638.html) *(mail-archive.com)*
  > On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt wrote: &gt;&gt; &gt; LGTM1 &gt;&gt;&gt; &gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt; \[email protected\]&gt; wrote: &gt;&gt;&gt; &gt;&gt;&gt;&gt; Contact...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17604.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;WebRTC Diagnostic Logging&lt;/strong&gt; API · Chris Harrelson Wed, 30 Sep 2026 08:25:23 -0700 · LGTM3 On Mon, Sep 28, 2026 at 4:52…
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17642.html) *(mail-archive.com)*
  > On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt &gt;&gt;&gt; wrote: &gt;&gt;&gt; &gt;&gt; LGTM1 &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt;&gt; \[email protected\]&gt; wrote: &gt;...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > Admins can enable &lt;strong&gt;diagnostic&lt;/strong&gt; logs with the enterprise policy &lt;strong&gt;WebRtcDiagnosticLogCollectionAllowedForOrigins&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17731.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chromestatus Wed, 14 Oct 2026 16:35:06 -0700 Contact emails ...
- [\[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17555.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Chromestatus Fri, 25 Sep 2026 08:29:54 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16832.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Chromestatus Tue, 23 Jun 2026 08:58:45 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16867.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Thu, 25 Jun 2026 02:57:32 -0700 Aft...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Wed, 24 Jun 2026 16:07:36 -0700 Cor...
- [Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Chris Harrelson Thu, 25 Jun 2026 13:13:46 -0700 LGTM On Th...
- [Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17816.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chris Harrelson Wed, 21 Oct 2026 08:18:45 -0700 LGTM...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17563.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Philip Jägenstedt Mon, 28 Sep 2026 07:02:18 -0700 LGTM1 On Fri, Sep 25, 2026 a...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17571.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > LGTM1 &gt; &gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt; \[email protected\]&gt; wrote: &gt; &gt;&gt; Contact emails &gt;&gt; \[email protected\] &gt;&gt; &gt;&gt; &lt;strong&gt;Explainer&lt;/strong&gt; &gt;&gt;…
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17638.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt wrote: &gt;&gt; &gt; LGTM1 &gt;&gt;&gt; &gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt; \[email protected\]&gt; wrote: &gt;&gt;&gt; &gt;&gt;&gt;&g...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17604.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;WebRTC Diagnostic Logging&lt;/strong&gt; API · Chris Harrelson Wed, 30 Sep 2026 08:25:23 -0700 · LGTM3 On Mon, Sep 28, 2026 at 4:52…
- [Re: \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17642.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md`)*
  > On Monday, September 28, 2026 at 6:24:40 AM UTC-7 Philip Jägenstedt &gt;&gt;&gt; wrote: &gt;&gt;&gt; &gt;&gt; LGTM1 &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; On Fri, Sep 25, 2026 at 5:29 PM Chromestatus &lt; &gt;&gt;&gt;&gt; \[email protected\]&gt; w...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1343) *(github.com)*
- [WebRTC Diagnostic Logging API · Issue #272 · WICG/proposals · GitHub](https://github.com/WICG/proposals/issues/272) *(github.com)*
- [Web Incubator CG · GitHub](https://github.com/wicg) *(github.com)*
- [WebRTC diagnostic logging · Issue #4531 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4531) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 12 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5091582546149376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/webrtc-diagnostic-logging/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webrtc-extensions" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebRTC Diagnostic Logging API" API` — *Core feature API query* (8 returned)
  - `"WebRTC Diagnostic Logging API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webrtc.org" OR "chromeenterprise.google" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebRTC Diagnostic Logging API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebRTC Diagnostic Logging API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebRTC Diagnostic Logging API" OR "webrtc-diagnostic-logging" tutorial OR guide OR debugging` — *Find developer tutorials, blog posts, and debugging guides for the WebRTC Diagnostic Logging API.* (8 returned)
  - `"WebRtcDiagnosticLogCollectionAllowedForOrigins" OR "webrtc-diagnostic-logging" code OR WebIDL OR example` — *Search for code snippets, WebIDL declarations, and enterprise policy configurations.* (8 returned)
  - `"webrtc-diagnostic-logging" chromestatus OR "intent to" OR enterprise policy` — *Track browser vendor adoption, Chrome status entries, and enterprise policy rollouts.* (8 returned)
  - `"WebRTC Diagnostic Logging" OR "webrtc-diagnostic-logging" site:github.com/WICG OR site:groups.google.com` — *Discover community feedback, design discussions, and privacy/security considerations on WICG and Chromium forums.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 67 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 71.2% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5091582546149376)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5091582546149376)
- [Specification](https://w3c.github.io/webrtc-extensions/#diagnostic-logging)
- [Chromium Tracking Bug](https://crbug.com/481412281)
