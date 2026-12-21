# WebTransport connection statistics

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

WebTransport.getStats() provides asynchronous statistics for an existing connection: round-trip time measurements when available, an estimated sending rate when available, and counts of expired, lost, and dropped datagrams. Statistics remain accessible after the connection closes. Chromium does not currently expose connection byte or packet totals.

### Motivation

WebTransport applications need to distinguish connection latency, congestion, and datagram loss or expiration from application-side delays. A single asynchronous call exposes a snapshot of the existing connection's health to help developers adapt sending behavior and troubleshoot problems. It does not create a connection or change how application data is transmitted.

## Ecosystem Status

- **Momentum:** Moderate (+40 points since 2026-11-30; footprint 215 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The WebTransport.getStats() method brings standardized, transport-level diagnostics to the Web Platform, exposing critical telemetry such as round-trip times, estimated send rates, and datagram loss or expiration. Following Mozilla's rollout in Firefox 158 and WebKit's underlying implementation, Chrome's enablement by default in version 160 solidifies broad cross-engine consensus. However, implementation completeness currently varies across engines, as Chromium ships an initial subset omitting raw connection byte and packet totals.

### Recommendations
- Actionable Advice: Teams should adopt WebTransport.getStats() today as a progressive enhancement to drive adaptive bitrate, dynamic congestion control, and connection health monitoring. Codebases must defensively inspect individual returned dictionary members rather than assuming uniform availability, particularly when querying packet and byte totals that Chromium currently omits.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5120203192139776?gate=6566590270275584) *(chromestatus.com)*
  > \*\*\`WebTransport.getStats()\`\*\* is an asynchronous API designed for real-time web applications (such as low-latency streaming, multiplayer games, and live telemetry) It provides snapshot statistics about the underlying HTTP/3 / QUIC connection
- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > \*\*\`WebTransport.getStats()\`\*\* is an asynchronous API designed for real-time web applications (such as low-latency streaming, multiplayer games, and live telemetry)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/5l8SOjnVXXY) *(groups.google.com)*
  > However, implementation coverage varies: while the W3C spec includes full packet and byte counts, Chromium’s current implementation omits full connection byte/packet totals, requiring developers to inspect optional properties defensively \*\*Summary\*\*:...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Focus\*\*: Ecosystem milestone announcements \*\*Summary\*\*: Highlights browser shipping milestones, noting Firefox 158's release of \`WebTransport.getStats()\`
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
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > &lt;strong&gt;Statistics&lt;/strong&gt; remain accessible after the &lt;strong&gt;connection&lt;/strong&gt;… ... Updates Chromium WebTransportError to match the current WebTransport specification.
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > &lt;strong&gt;Round-trip time measurements&lt;/strong&gt;, such as &lt;strong&gt;smoothedRtt and minRtt&lt;/strong&gt;, when available. The estimated sending rate, estimatedSendRate, when available.
- [Talking to an AI Agent over WebTransport \| WebRTC for Developers](https://www.webrtc-developers.com/talking-to-an-ai-agent-over-webtransport) *(webrtc-developers.com · 2026-06-13T00:00:00)*
  > Forget everything you know from WebRTC’s &lt;strong&gt;getStats&lt;/strong&gt;() and its dozens of metric types: this one has nothing in common.
- [Chrome Platform Status](https://chromestatus.com/feature/4854144902889472) *(chromestatus.com · 2019-10-04T00:00:00)*
  > We cannot provide a description for this page right now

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
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [Return the rejected promise from getStats() for failed transports by JinDX · Pull Request #824 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/824) *(github.com)*
- [getStats members might disappear between calls · Issue #808 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/808) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5120203192139776" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport connection statistics" API` — *Core feature API query* (8 returned)
  - `"WebTransport connection statistics" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.getstats" OR "round-trip" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport connection statistics" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport connection statistics" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "getStats" tutorial OR guide OR "connection statistics"` — *Discovers practical guides and developer tutorials covering how to monitor WebTransport connection health and metrics.* (8 returned)
  - `"transport.getStats()" OR "webTransport.getStats()" "estimatedSendRate" OR "minRtt"` — *Finds code snippets and implementation examples illustrating asynchronous API calls to read WebTransport connection stats.* (8 returned)
  - `site:chromestatus.com OR "Intent to Ship" "WebTransport" "getStats"` — *Tracks browser adoption status, standard approvals, and Chrome implementation updates for WebTransport connection statistics.* (8 returned)
  - `"WebTransport" "getStats" (site:github.com/w3c/webtransport OR site:news.ycombinator.com OR site:reddit.com)` — *Surfaces community feedback, specification debates, and real-world troubleshooting discussions around WebTransport metric reporting.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*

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
