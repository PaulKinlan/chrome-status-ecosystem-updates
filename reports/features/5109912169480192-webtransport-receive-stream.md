# WebTransport receive stream

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the standardized WebTransportReceiveStream interface, a ReadableStream subclass used for incoming unidirectional streams and the readable side of bidirectional streams. Its getStats() method returns per-stream byte counters: bytesReceived reports bytes received from the network, while bytesRead reports bytes delivered to the application.

### Motivation

Incoming WebTransport streams have historically been exposed as generic ReadableStream objects in Chromium. The WebTransport specification defines a dedicated WebTransportReceiveStream subclass with stream-specific statistics.  Applications that receive large or latency-sensitive streams need to distinguish bytes received by the browser from bytes actually consumed by JavaScript. This helps diagnose application backpressure, buffering, and slow-consumer behavior. Exposing the standardized subclass also aligns the runtime type of incoming streams with the WebTransport specification and other browser engines.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-09; footprint 220 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`WebTransportReceiveStream\` interface standardizes the incoming stream class for WebTransport unidirectional and bidirectional streams, bringing native \`getStats()\` telemetry (\`bytesReceived\` vs. \`bytesRead\`) to modern web runtimes. With Chrome 159 shipping the specialized subclass by default alongside existing WebKit support, Chromium catches up with the W3C WebTransport specification. Ecosystem consensus is solid, as browser vendors align on providing fine-grained network diagnostics for high-throughput and latency-sensitive web applications.

### Recommendations
- Actionable Advice: Development teams using WebTransport should immediately adopt progressive enhancement by checking \`typeof stream.getStats === 'function'\` before querying per-stream telemetry. While major engines now support or are refining the interface, maintaining fallback monitoring for legacy generic \`ReadableStream\` instances ensures smooth runtime compatibility.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5109912169480192?gate=6345164527370240) *(cr-status.appspot.com)*
  > It handles incoming unidirectional streams (\`WebTransport.incomingUnidirectionalStreams\`) as well as the readable side of bidirectional streams Its core enhancement is the asynchronous \*\*\`getStats()\`\*\* method, which reports per-stream byte statistics
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > This is particularly useful when handling high-throughput WebTransport streams (such as video frames or high-frequency game state objects) where application processing might lag behind network delivery \*\*Key Content\*\*: Developer blogs covering WebTra...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \*\*Key Content\*\*: Chrome Platform Status entries and Microsoft Edge 159 Web Platform Release Notes outline the transition from generic \`ReadableStream\` instances to the specialized \`WebTransportReceiveStream\` class
- [appspot.com](https://chromiumdash.appspot.com/commit/dcf3dc7323729d905934d3d939192c1bf0917ebd) *(chromiumdash.appspot.com)*
  > \*\*Key Content\*\*: Chromium commit notes detail the addition of cross-browser Web Platform Tests for \`WebTransportReceiveStream.getStats()\` \*\*Insights\*\*: Tests verify counter accuracy under various conditions, including full payload delivery, partial B...
- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#160;protected\] Explainer https:/...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 10/28/26 5:20 a.m., Chris Harre...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to see these practical additions! O...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17874.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Chris Harrelson Tue, 27 Oct 2026 22:20:40 -0700 LGTM2 On Tue, Oct 27, 2026 at 7:03 P...
- [Exploring the WebTransport API: A New Era of Web Communication](https://jsdev.space/webtransport-api) *(jsdev.space · 2025-01-16T00:00:00)*
  > Create a function to read from WebTransportReceiveStream. Explore the &lt;strong&gt;WebTransport&lt;/strong&gt; API for efficient, low-latency web communication…
- [Real-Time Video Processing with WebCodecs and Streams: Processing Pipelines (Part 1) - webrtcHacks](https://webrtchacks.com/real-time-video-processing-with-webcodecs-and-streams-processing-pipelines-part-1) *(webrtchacks.com · 2024-05-08T18:32:02)*
  > As such, the &lt;strong&gt;WebTransportReceiveStream will typically contain encoded chunks, to be interpreted as EncodedVideoChunk&lt;/strong&gt;.
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > &lt;strong&gt;unsigned long long bytesReceived = 0&lt;/strong&gt;; &lt;strong&gt;unsigned long long bytesRead = 0&lt;/strong&gt;; · Gathers stats specific to this WebTransportReceiveStream’s performance, and reports the result asynchronously.
- [Platform - Web documentation \| Deno Docs](https://docs.deno.com/api/web/platform) *(docs.deno.com)*
  > …from a WebTransport session rather than constructed directly. #prototype: WebTransportReceiveStream · &lt;strong&gt;#bytesReceived: number · #bytesRead: number&lt;/strong&gt; ·
- [WebTransport（日本語訳）](https://triple-underscore.github.io/webtransport-ja.html) *(triple-underscore.github.io · 2026-04-01T00:00:00)*
  > …This number can only increase, and is &lt;strong&gt;always less than or equal to bytesReceived&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > &lt;strong&gt;Adds the standardized WebTransportReceiveStream interface&lt;/strong&gt;, a ReadableStream subclass used for incoming unidirectional streams and the readable side of…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#160;protected\] Explain...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 10/28/26 5:20 a.m., C...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to see these practical ad...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17874.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Chris Harrelson Tue, 27 Oct 2026 22:20:40 -0700 LGTM2 On Tue, Oct 27, 2026...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream) *(developer.mozilla.org)*
- [w3.org](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [GitHub - dacely-cloud/rwebtransport: A fully-compatible WebTransport client for Node.js, powered by Cloudflare quiche + BoringSSL via neon. · GitHub](https://github.com/dacely-cloud/rwebtransport) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2024/WD-webtransport-20240531) *(w3.org)*
- [GitHub - Lillious-Networks/webtransport: W3C WebTransport for Bun, backed by a Rust QUIC/HTTP-3 stack. Client and server, datagrams and streams. · GitHub](https://github.com/Lillious-Networks/webtransport) *(github.com)*
- [feat(html): WebTransport in &lt;Html scripts&gt;, over quico, and streams to the standard by sidorares · Pull Request #1019 · sidorares/react-x11-components · GitHub](https://github.com/sidorares/react-x11-components/pull/1019) *(github.com)*
- [WebTransportBidirectionalStream](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportBidirectionalStream) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 13 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5109912169480192" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/issues/372" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"github.com/w3c/webtransport/pull/395" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport receive stream" API` — *Core feature API query* (6 returned)
  - `"WebTransport receive stream" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"per-stream" OR "stream-specific" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport receive stream" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport receive stream" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportReceiveStream" ("tutorial" OR "guide" OR "how to use")` — *Finds developer guides and articles explaining how to work with incoming WebTransport receive streams and diagnostics.* (8 returned)
  - `"WebTransportReceiveStream" "getStats()" "bytesReceived" "bytesRead"` — *Surfaces JavaScript code snippets using WebTransportReceiveStream.getStats() to inspect stream byte counters.* (8 returned)
  - `"WebTransportReceiveStream" ("Intent to Ship" OR "Intent to Prototype" OR "release notes" OR "browser support")` — *Tracks browser vendor implementation announcements, shipping timelines, and engine alignment status.* (8 returned)
  - `("WebTransportReceiveStream" OR "WebTransport") "getStats" ("backpressure" OR "slow consumer") site:github.com` — *Discovers GitHub issues and discussions evaluating stream buffering, consumer backpressure, and diagnostic stats.* (3 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 10 result(s) found — **5 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*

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
