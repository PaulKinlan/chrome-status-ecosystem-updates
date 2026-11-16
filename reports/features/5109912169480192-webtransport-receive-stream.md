# WebTransport receive stream

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 (first listed in Chrome 155) | **Category:** Enabled by default

## Overview

Adds the standardized WebTransportReceiveStream interface, a ReadableStream subclass used for incoming unidirectional streams and the readable side of bidirectional streams. Its getStats() method returns per-stream byte counters: bytesReceived reports bytes received from the network, while bytesRead reports bytes delivered to the application.

### Motivation

Incoming WebTransport streams have historically been exposed as generic ReadableStream objects in Chromium. The WebTransport specification defines a dedicated WebTransportReceiveStream subclass with stream-specific statistics.  Applications that receive large or latency-sensitive streams need to distinguish bytes received by the browser from bytes actually consumed by JavaScript. This helps diagnose application backpressure, buffering, and slow-consumer behavior. Exposing the standardized subclass also aligns the runtime type of incoming streams with the WebTransport specification and other browser engines.

## Ecosystem Status

- **Momentum:** Moderate (+140 points since 2026-10-19; footprint 260 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The WebTransportReceiveStream interface standardizes incoming WebTransport streams as a dedicated ReadableStream subclass, providing a getStats() method to monitor bytes received from the network versus bytes consumed by JavaScript. Enabled by default in Chrome 159, it completes cross-browser runtime alignment following earlier availability in Firefox and Safari. This API enables latency-sensitive web applications to accurately measure client backpressure, buffer lag, and slow consumer behavior.

### Recommendations
- Actionable Advice: Teams utilizing WebTransport for unidirectional or bidirectional streaming should integrate WebTransportReceiveStream.getStats() into their telemetry pipelines to monitor backpressure. Implementation should include standard feature detection on the stream instance to maintain graceful fallback for older browser builds lacking the getStats method.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 50.4% · Edge 51.1% · Firefox 68.1% · Safari 41.8%; experimental: Chrome 87.9% · Edge 87.9% · Firefox 79.4% · Safari 73.8%
- **Chrome usage:** 0.00022% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://2016-01-12-dot-cr-status.appspot.com/feature/5109912169480192) *(2016-01-12-dot-cr-status.appspot.com)*
  > The \*\*WebTransport receive stream\*\* feature introduces the standardized \`WebTransportReceiveStream\` interface to the Web Platform As a specialized subclass of \`ReadableStream\`, it represents incoming unidirectional WebTransport streams as well as the...
- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > \*\*Title:\*\* \*How to use WebTransport (developer.chrome.com / web.dev)\* \*\*Overview:\*\* Chrome’s WebTransport guide covers how incoming server streams (\`incomingUnidirectionalStreams\` and incoming bidirectional streams) are yielded as \`WebTransportReceiv...
- [chromestatus.com](https://chromestatus.com/feature/5120203192139776) *(chromestatus.com)*
  > \*\*Key Takeaways:\*\* The guide emphasizes backpressure handling with Streams API standards and details how stream-level metrics complement connection-level statistics to diagnose network latency vs. main-thread application bottlenecks
- [forasoft.com](https://www.forasoft.com/learn/video-streaming/articles-streaming/webtransport-whip) *(forasoft.com)*
  > \*\*Overview:\*\* Issue threads (such as Issue #804) and Candidate Recommendation drafts outline edge cases in statistic reporting \*\*Ecosystem Impact (Real-time Media & MoQ):\*\* Ecosystem articles (e.g., discussions around Media over QUIC Transport / MoQ)...
- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#160;protected\] Explainer https:/...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17874.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Chris Harrelson Tue, 27 Oct 2026 22:20:40 -0700 LGTM2 On Tue, Oct 27, 2026 at 7:03 P...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to see these practical additions! O...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 10/28/26 5:20 a.m., Chris Harre...
- [Exploring the WebTransport API: A New Era of Web Communication](https://jsdev.space/webtransport-api) *(jsdev.space · 2025-01-16T00:00:00)*
  > This stream contains readable and writable properties that provide references to instances of WebTransportReceiveStream and WebTransportSendStream. These can be used for reading data received from the server and sending data to the server, respective...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Gathers stats specific to this WebTransportReceiveStream’s performance, and reports the result asynchronously. When getStats is called, the user agent MUST run the following steps:
- [Platform - Web documentation \| Deno Docs](https://docs.deno.com/api/web/platform) *(docs.deno.com)*
  > #getStats(): Promise&lt;WebTransportReceiveStreamStats&gt; MDN Reference · The constructor object for WebTransportReceiveStream. Instances are obtained from a WebTransport session rather than constructed directly. #prototype: WebTransportReceiveStrea...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Adds the standardized &lt;strong&gt;WebTransportReceiveStream&lt;/strong&gt; interface, a ReadableStream subclass used for incoming unidirectional streams and the readable side of bidirectional streams.
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > Adds the standardized &lt;strong&gt;WebTransportReceiveStream&lt;/strong&gt; interface, a ReadableStream subclass used for incoming unidirectional streams and the readable side of bidirectional streams.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#160;protected\] Explain...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17874.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Chris Harrelson Tue, 27 Oct 2026 22:20:40 -0700 LGTM2 On Tue, Oct 27, 2026...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to see these practical ad...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 10/28/26 5:20 a.m., C...
- [WebTransport](https://www.w3.org/TR/webtransport) *(w3.org · 2026-07-30T00:00:00)* *(Cites: `https://w3c.github.io/webtransport/#webtransportreceivestream`)*
  > This document was published by the WebTransport Working Group as a Candidate Recommendation Snapshot using the Recommendation track. This document is intended to become a W3C Recommendation. This document will remain a Candidate Recommendat...
- [webtransport/index.bs at main · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/blob/main/index.bs) *(github.com)* *(Cites: `https://w3c.github.io/webtransport/#webtransportreceivestream`)*
  > webtransport/index.bs at main · w3c/webtransport · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out in anoth...
- [WebTransport - W3C Wiki](https://www.w3.org/wiki/WebTransport) *(w3.org)* *(Cites: `https://w3c.github.io/webtransport/#webtransportreceivestream`)*
  > Our current deliverable is the WebTransport specification https://&lt;strong&gt;w3c.github.io/webtransport&lt;/strong&gt;.

## 📚 Platform Documentation & Specifications

- [WebTransportReceiveStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream) *(developer.mozilla.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportreceivestream/getstats/index.md?plain=1) *(github.com)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/incomingunidirectionalstreams/index.md?plain=1) *(github.com)*
- [WebTransportReceiveStreamStats: define where bytes are "received" so bytesRead &lt;= bytesReceived can be guaranteed · Issue #804 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/804) *(github.com)*
- [WebTransport](https://www.w3.org/TR/webtransport) *(w3.org)*
- [webtransport/index.bs at main · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/blob/main/index.bs) *(github.com)*
- [WebTransport - W3C Wiki](https://www.w3.org/wiki/WebTransport) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2024/WD-webtransport-20240531) *(w3.org)*
- [Release merge\_pr\_63745 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63745) *(github.com)*
- [WebTransport: wpt test for WebTransportReceiveStream by chromium-wpt-export-bot · Pull Request #63745 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63745) *(github.com)*
- [content/files/en-us/web/api/webtransport\_api/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport_api/index.md?plain=1) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 13 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/5109912169480192" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/issues/372" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"github.com/w3c/webtransport/pull/395" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport receive stream" API` — *Core feature API query* (6 returned)
  - `"WebTransport receive stream" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"per-stream" OR "stream-specific" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport receive stream" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport receive stream" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportReceiveStream" OR "WebTransport receive stream" tutorial guide` — *Find tutorials and developer guides covering WebTransportReceiveStream usage and stream monitoring.* (8 returned)
  - `"WebTransportReceiveStream" "getStats" "bytesReceived" OR "bytesRead"` — *Discover code snippets and API usage examples for the WebTransportReceiveStream getStats method.* (8 returned)
  - `"WebTransportReceiveStream" site:chromestatus.com OR site:developer.chrome.com OR site:webkit.org` — *Track browser adoption, release notes, and status announcements for WebTransportReceiveStream across web engines.* (8 returned)
  - `"WebTransportReceiveStream" OR "WebTransport" "bytesRead" "backpressure" site:github.com OR site:w3.org` — *Search for specification discussions, issue threads, and feedback regarding WebTransport stream backpressure and receive stream statistics.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 9 result(s) found — **5 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 50.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5109912169480192)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5109912169480192)
- [Specification](https://w3c.github.io/webtransport/#webtransportreceivestream)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/568317222)
