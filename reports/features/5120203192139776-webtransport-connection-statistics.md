# WebTransport connection statistics

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

WebTransport.getStats() provides asynchronous statistics for an existing connection: round-trip time measurements when available, an estimated sending rate when available, and counts of expired, lost, and dropped datagrams. Statistics remain accessible after the connection closes. Chromium does not currently expose connection byte or packet totals.

### Motivation

WebTransport applications need to distinguish connection latency, congestion, and datagram loss or expiration from application-side delays. A single asynchronous call exposes a snapshot of the existing connection's health to help developers adapt sending behavior and troubleshoot problems. It does not create a connection or change how application data is transmitted.

## Ecosystem Status

- **Momentum:** Moderate (+110 points since 2026-11-09; footprint 265 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport connection statistics (\`WebTransport.getStats()\`) provides developers with asynchronous diagnostics—such as round-trip time, estimated sending rate, and datagram loss or expiration counts—to monitor transport layer health. Enabled by default in Chrome 160 and backed by positive standards positions from Mozilla and WebKit, the API resolves a longstanding observability gap for low-latency web applications. Ecosystem alignment is strong, with W3C specification work addressing connection privacy and browser engines moving toward interoperable support.

### Recommendations
- Actionable Advice: Web development teams should adopt \`WebTransport.getStats()\` via progressive enhancement by feature-detecting the method before querying connection metrics. Teams should leverage these stats for dynamic client-side bitrate adaptation and telemetry, while maintaining fallback network logging for browsers where full statistic properties are not yet exposed.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > \*\*Key Takeaway:\*\* Real-time WebTransport applications (such as multiplayer games, live media streaming, and high-frequency telemetry) need to differentiate network-level issues (congestion, RTT spikes, datagram loss) from application-side processing ...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \*\*Context:\*\* Ecosystem articles analyze \`WebTransport.getStats()\` as part of a larger suite of WebTransport updates across Chromium and Gecko \*\*Key Takeaway:\*\* The articles highlight how \`getStats()\` pairs with related new features—such as BYOB (Brin...
- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280/activity) *(cr-status.appspot.com)*
  > \*\*Key Takeaway:\*\* The articles highlight how \`getStats()\` pairs with related new features—such as BYOB (Bring Your Own Buffer) datagram reads, \`sendOrder\`/\`sendGroup\` priority scheduling, and \`congestionControl\` hints—to transition WebTransport into ...
- [webrtchacks.com](https://webrtchacks.com/power-up-getstats-for-client-monitoring) *(webrtchacks.com)*
  > \*\*Context:\*\* Prior to standard browser support, developers frequently queried Stack Overflow about missing \`getStats()\` support in \`WebTransport\` compared to WebRTC's \`RTCPeerConnection.getStats()\`
- [stackoverflow.com](https://stackoverflow.com/questions/66540199/webtransport-support-for-getstats-api) *(stackoverflow.com)*
  > \*\*Context:\*\* Prior to standard browser support, developers frequently queried Stack Overflow about missing \`getStats()\` support in \`WebTransport\` compared to WebRTC's \`RTCPeerConnection.getStats()\` \*\*Key Takeaway:\*\* Community feedback pushed browser ...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11:50:15 -0800 LGTM1 From: \[emai...
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM3 On 11/9/26 2:33 p.m., Alex R...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGTM2 On Thursday, November 5, 20...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Statistics remain accessible after the connection closes&lt;/strong&gt;. Chromium does not currently expose connection byte or packet totals.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Docs: https://developer.mozilla.org/en-US/docs/Web/&lt;strong&gt;API/WebTransport&lt;/strong&gt;/getStats https://w3c.github.io/webtransport/#web-transport-&lt;strong&gt;connection&lt;/strong&gt;-stats
- [Firefox 158 adds WebTransport stats: what about HTTP/2 and streaming uploads? - PuppyIP Resource Center](https://puppyip.com/en/resources/firefox-158-webtransport-http2-streaming-upload-guide) *(puppyip.com · 2026-10-14T00:00:00)*
  > &lt;strong&gt;The method returns statistics for the underlying connection and its datagrams&lt;/strong&gt;, helping developers observe an existing transport.
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > &lt;strong&gt;estimatedSendRate = null&lt;/strong&gt;; boolean · atSendCapacity = false; }; The dictionary SHALL have the following attributes: bytesSent, of type unsigned long long, defaulting to 0 ·
- [Talking to an AI Agent over WebTransport \| WebRTC for Developers](https://www.webrtc-developers.com/talking-to-an-ai-agent-over-webtransport) *(webrtc-developers.com · 2026-06-13T00:00:00)*
  > Forget everything you know from WebRTC’s &lt;strong&gt;getStats&lt;/strong&gt;() and its dozens of metric types: this one has nothing in common.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11:50:15 -0800 LGTM1 F...
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM3 On 11/9/26 2:33 p....
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGTM2 On Thursday, Nove...
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#stats`)*
  > &lt;strong&gt;https://github.com/w3c/webtransport/blob/main/explainer.md&lt;/strong&gt; · The discussions on side-channel ... based on WebTransportConnectionStats are a reasonable starting point.

## 📚 Platform Documentation & Specifications

- [content/files/en-us/web/api/webtransport/getstats/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [WebTransportSendStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendStream/getStats) *(developer.mozilla.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)*
- [translated-content-de/files/de/web/api/webtransport/getstats/index.md at main · mdn/translated-content-de · GitHub](https://github.com/mdn/translated-content-de/blob/main/files/de/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2021/WD-webtransport-20210504) *(w3.org)*
- [getStats members might disappear between calls · Issue #808 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/808) *(github.com)*
- [Return the rejected promise from getStats() for failed transports by JinDX · Pull Request #824 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/824) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 12 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/5120203192139776" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport connection statistics" API` — *Core feature API query* (8 returned)
  - `"WebTransport connection statistics" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.getstats" OR "round-trip" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport connection statistics" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport connection statistics" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "getStats" ("estimatedSendRate" OR "minRtt" OR "smoothedRtt")` — *Finds real-world JavaScript implementation examples and WebIDL dictionary property usages for WebTransport.getStats().* (8 returned)
  - `"WebTransport" ("getStats" OR "connection stats") tutorial OR guide OR "how to"` — *Discovers practical guides and blog posts detailing how to monitor WebTransport connection health and datagram loss.* (8 returned)
  - `"WebTransport" "getStats" ("Intent to Ship" OR "Chrome" OR "Chromium")` — *Tracks browser vendor release notes, implementation status, and Intent-to-Ship announcements for the stats API.* (8 returned)
  - `"WebTransport" "getStats" (site:github.com/w3c/webtransport OR site:news.ycombinator.com)` — *Captures community feedback, architectural discussions, and spec evolution around WebTransport statistics.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5120203192139776)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5120203192139776)
- [Specification](https://w3c.github.io/webtransport/#dictdef-webtransportconnectionstats)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/573538454)
