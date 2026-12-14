# WebTransport connection statistics

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

WebTransport.getStats() provides asynchronous statistics for an existing connection: round-trip time measurements when available, an estimated sending rate when available, and counts of expired, lost, and dropped datagrams. Statistics remain accessible after the connection closes. Chromium does not currently expose connection byte or packet totals.

### Motivation

WebTransport applications need to distinguish connection latency, congestion, and datagram loss or expiration from application-side delays. A single asynchronous call exposes a snapshot of the existing connection's health to help developers adapt sending behavior and troubleshoot problems. It does not create a connection or change how application data is transmitted.

## Ecosystem Status

- **Momentum:** Moderate (+50 points since 2026-11-09; footprint 205 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** WebTransport.getStats() introduces asynchronous connection telemetry—including round-trip time measurements, estimated sending rates, and granular datagram loss or expiration counters—addressing a critical client-side network observability gap for HTTP/3 and QUIC connections. Contributed through collaboration between Microsoft Edge and Chromium engineers and shipping in Chrome and Edge 160, the API fulfills an essential piece of the W3C Candidate Recommendation specification. While core WebTransport is broadly available across major engines, standardized connection statistics are currently advancing primarily within the Chromium ecosystem.

### Recommendations
- Actionable Advice: Web engineering teams should adopt WebTransport.getStats() progressively through standard feature detection ('getStats' in WebTransport.prototype) to power client telemetry and adaptive bitrate algorithms. Applications must maintain server-side feedback metrics or sensible fallback defaults for clients running in Safari and Firefox until cross-engine parity is achieved.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [stackoverflow.com](https://stackoverflow.com/questions/66540199/webtransport-support-for-getstats-api) *(stackoverflow.com)*
  > The \*\*\`WebTransport.getStats()\`\*\* method addresses a longstanding gap in client-side network observability for HTTP/3 and QUIC connections \*\*Long-Awaited Parity with WebRTC:\*\* Since the early rollout of WebTransport, developers on forums like Stack O...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aecbed8.dafb4d6f.4865.0071.GAE%40google.com) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status / Blink Developer Groups\* \*\*Overview:\*\* Contributed in collaboration with the Microsoft Edge team, Chromium’s Intent to Ship schedules standard support around \*\*Chrome / Edge 160\*\*
- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > Developers transitioning high-frequency games or video ingest from WebSockets or WebRTC have welcomed \`getStats()\` as an essential primitive for production-grade reliability
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact emails \[email&#160;protected\] Exp...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11:50:15 -0800 LGTM1 From: \[emai...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM3 On 11/9/26 2:33 p.m., Alex R...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGTM2 On Thursday, November 5, 20...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Statistics remain accessible after the connection closes&lt;/strong&gt;. Chromium does not currently expose connection byte or packet totals.
- [Firefox 158 adds WebTransport stats: what about HTTP/2 and streaming uploads? - PuppyIP Resource Center](https://puppyip.com/en/resources/firefox-158-webtransport-http2-streaming-upload-guide) *(puppyip.com · 2026-10-14T00:00:00)*
  > &lt;strong&gt;The method returns statistics for the underlying connection and its datagrams&lt;/strong&gt;, helping developers observe an existing transport.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Docs: https://developer.mozilla.org/en-US/docs/Web/&lt;strong&gt;API/WebTransport&lt;/strong&gt;/getStats https://w3c.github.io/webtransport/#web-transport-&lt;strong&gt;connection&lt;/strong&gt;-stats
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > As long as the application send rate is sustained, the &lt;strong&gt;estimatedSendRate will adapt to network conditions&lt;/strong&gt;. However, estimatedSendRate is allowed to be null while atSendCapacity is true.
- [WebTransport](https://pr-preview.s3.amazonaws.com/vasilvv/web-transport/pull/509.html) *(pr-preview.s3.amazonaws.com · 2023-05-09T00:00:00)*
  > &lt;strong&gt;This rate applies to all streams and datagrams that share a WebTransport session and is calculated by the congestion control algorithm&lt;/strong&gt; (potentially chosen by congestionControl).
- [PWebTransport.h - mozsearch](https://searchfox.org/firefox-main/source/__GENERATED__/ipc/ipdl/_ipdlheaders/mozilla/dom/PWebTransport.h) *(searchfox.org)*
  > &lt;strong&gt;estimatedSendRate&lt;/strong&gt;(estimatedSendRate) · MOZ\_IMPLICIT WebTransportStatsData( const uint64\_t&amp; \_bytesSent, const uint64\_t&amp; \_bytesAcknowledged, const uint64\_t&amp; \_packetsSent, const uint64\_t&amp;…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact emails \[email&#160;prot...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11:50:15 -0800 LGTM1 F...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM3 On 11/9/26 2:33 p....
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGTM2 On Thursday, Nove...
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#stats`)*
  > &lt;strong&gt;https://github.com/w3c/webtransport/blob/main/explainer.md&lt;/strong&gt; · The discussions on side-channel ... based on WebTransportConnectionStats are a reasonable starting point.

## 📚 Platform Documentation & Specifications

- [content/files/en-us/web/api/webtransport/getstats/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [WebTransportSendStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendStream/getStats) *(developer.mozilla.org)*
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)*
- [WebTransport](https://www.w3.org/TR/2021/WD-webtransport-20210504) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [2007202 - Implement WebTransport GetStats](https://bugzilla.mozilla.org/show_bug.cgi?id=2007202) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5120203192139776" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport connection statistics" API` — *Core feature API query* (8 returned)
  - `"WebTransport connection statistics" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.getstats" OR "round-trip" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport connection statistics" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport connection statistics" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "getStats" tutorial OR guide OR "connection stats"` — *Developer tutorials and guides explaining how to monitor WebTransport performance using getStats.* (8 returned)
  - `"WebTransport" "getStats" ("estimatedSendRate" OR "minRtt" OR "datagramsLost")` — *JavaScript implementation examples querying WebTransportConnectionStats dictionary fields.* (8 returned)
  - `"WebTransport" "getStats" ("Chrome" OR "Chromium" OR "intent to prototype" OR "intent to ship")` — *Engine release notes, Chromium bug trackers, and browser adoption announcements.* (8 returned)
  - `"WebTransport" "getStats" (site:news.ycombinator.com OR site:reddit.com OR site:github.com/w3c/webtransport/issues)` — *Community feedback, developer discussions, and specification debates concerning network diagnostic capabilities.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5120203192139776)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5120203192139776)
- [Specification](https://w3c.github.io/webtransport/#dictdef-webtransportconnectionstats)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/573538454)
