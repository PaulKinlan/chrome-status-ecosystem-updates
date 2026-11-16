# WebTransport send groups and send-stream prioritization

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

WebTransport already lets sites send data through WritableStreams. This feature lets applications assign outgoing streams to send groups and use sendOrder to prioritize streams within each group. It also provides sending statistics for streams and groups while preserving WritableStream transfer behavior.

### Motivation

Real-time applications often send multiple independent flows over one WebTransport session. When those flows compete for bandwidth, applications need to keep one flow from dominating while deciding which streams within each flow should go first. They also need visibility into sending progress so they can understand how those flows are performing.

## Ecosystem Status

- **Momentum:** Moderate (+140 points since 2026-10-12; footprint 310 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport send groups and send-stream prioritization provides fine-grained outgoing bandwidth control, enabling developers to assign outgoing streams to prioritized send groups and set explicit stream transmission ordering (\`sendOrder\`). Designed specifically for complex real-time applications such as Media over QUIC (MoQ) and high-frequency multiplayer gaming, the API prevents secondary data flows from dominating active connections. The feature has achieved cross-engine consensus within the W3C WebTransport Working Group and is enabled by default in Chrome 159 alongside corresponding implementations across browser engines.

### Recommendations
- Actionable Advice: Real-time media and gaming development teams should adopt \`WebTransportSendGroup\` and \`sendOrder\` using progressive enhancement by checking for \`createSendGroup\` support on the session object. For unsupported legacy clients, applications can fall back to standard single-stream WritableStream writes or application-level scheduling queues.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 50.4% · Edge 51.1% · Firefox 68.1% · Safari 41.8%; experimental: Chrome 87.9% · Edge 87.9% · Firefox 79.4% · Safari 73.8%
- **Chrome usage:** 0.00022% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://lighthouse-ci-staging-dot-cr-status.appspot.com/feature/5235261159112704) *(lighthouse-ci-staging-dot-cr-status.appspot.com)*
  > \*\*WebTransport send groups and send-stream prioritization\*\* is an enhancement to the WebTransport API designed for complex real-time applications (such as Media over QUIC, multiplayer gaming, and live streaming) While WebTransport already allows site...
- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > While WebTransport already allows sites to send reliable streams via standard \`WritableStream\` interfaces
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17913.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Philip Jägenstedt Mon, 02 No...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17961.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Chris Harrelson Sun, 08 Nov ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17940.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Alex Russell Wed, 04 Nov 202...
- [\[blink-dev\] Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17894.html) *(mail-archive.com)*
  > &lt;strong&gt;Priority is sender-side scheduling&lt;/strong&gt;, and flow control and network conditions still affect delivery. Stream and group getStats() return asynchronous snapshots; bytesWritten, bytesSent, and bytesAcknowledged represent different stages o...
- [\[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17905.html) *(mail-archive.com)*
  > &gt; Low. This is an additive API on existing WebTransport streams and does not &gt; change connection establishment or network behavior. &gt; &gt; &gt; \*Debuggability\* &gt; The stream&#x27;s sendGroup and sendOrder values are directly observable fro...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > WebTransport already lets sites send data through WritableStreams. &lt;strong&gt;This feature lets applications assign outgoing streams to send groups and use sendOrder to prioritize streams within each group&lt;/strong&gt;.
- [WEBTRANS WG IETF 122 Hybrid Meeting Thursday, March 20, 2025](https://datatracker.ietf.org/meeting/122/materials/slides-122-webtrans-webtransport-slides-01) *(datatracker.ietf.org · 2025-03-20T00:00:00)*
  > Within the sendGroups strict priorities can still be applied between streams and datagrams ... Our understanding is that the one original reason for CORS was to protect legacy servers in the case of · plain HTTP. Can a request be recognized as a regu...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17881.html) *(mail-archive.com)*
  > &lt;strong&gt;Applications that need multiple independently prioritized Datagram queues are expected to begin adopting the API within 12 months of broad browser availability&lt;/strong&gt;. \*Adoption plan\* Adoption is expected to happen organically through WebTr...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)*
  > FYI, this feature depends on WebTransport send groups and stream prioritization - Chrome Platform Status &lt;https://nam06.safelinks.protection.outlook.com/?url=https://chromestatus.com/feature/5235261159112704&amp;data=05\|02\|monicach@microsoft.com\|9...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > WebTransportSendStreams can, at their creation or through assignment of their sendGroup attribute, be grouped under at most one WebTransportSendGroup at any time. By default, they are ungrouped. The user agent considers WebTransportSendGroups as equa...
- [Platform - Web documentation \| Deno Docs](https://docs.deno.com/api/web/platform) *(docs.deno.com)*
  > #prototype: WebTransportSendGroup · extends WritableStream&lt;Uint8Array&gt; MDN Reference · #sendOrder: number · MDN Reference · #sendGroup: WebTransportSendGroup · optional · MDN Reference · #getStats(): Promise&lt;WebTransportSendStreamStats&gt; M...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)*
  > &gt; &gt; On Thursday, October 22, 2026 at 3:11:29 PM UTC-7 Monica Chintala wrote: &gt; &gt;&gt; FYI, this feature depends on WebTransport send groups and stream &gt;&gt; prioritization - Chrome Platform Status &gt;&gt; &lt;https://nam06.safelinks.pr...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17913.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5235261159112704`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Philip Jägenstedt ...
- [WebTransport stream/send group getStats(): mark partial implementations by hamishwillee · Pull Request #31011 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31011) *(github.com)* *(Cites: `https://chromestatus.com/feature/5235261159112704`)*
  > WebTransport stream/send group getStats(): mark partial implementations by hamishwillee · Pull Request #31011 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17961.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5235261159112704`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Chris Harrelson Su...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17940.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5235261159112704`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Alex Russell Wed, ...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/hyperium/h3/issues/197) *(github.com)*
- [WebTransportSendGroup - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendGroup) *(developer.mozilla.org)*
- [WebTransport: createSendGroup() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/createSendGroup) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/webtransport/issues/515) *(github.com)*
- [WebTransport stream/send group getStats(): mark partial implementations by hamishwillee · Pull Request #31011 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31011) *(github.com)*
- [WebTransportSendStream: sendGroup property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendStream/sendGroup) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable: sendGroup property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendGroup) *(developer.mozilla.org)*
- [WebTransportSendStream: sendOrder property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendStream/sendOrder) *(developer.mozilla.org)*
- [GitHub - Lillious-Networks/webtransport: W3C WebTransport for Bun, backed by a Rust QUIC/HTTP-3 stack. Client and server, datagrams and streams. · GitHub](https://github.com/Lillious-Networks/webtransport) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [WebTransportDatagramsWritable - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable: sendOrder property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [Status of Webtransport sendOrder and sendGroup implementation · Issue #81 · google/quiche · GitHub](https://github.com/google/quiche/issues/81) *(github.com)*
- [GitHub - colocohen/quico: Pure JavaScript QUIC/HTTP3 implementation for Node.js · GitHub](https://github.com/colocohen/quico) *(github.com)*
- [Hierarchical stream scheduling: fair send groups with strict priority inside · Issue #816 · n0-computer/noq · GitHub](https://github.com/n0-computer/noq/issues/816) *(github.com)*
- [refactor(quic)!: send options for streams and datagrams, private send domains by kixelated · Pull Request #5872 · moq-dev/moq · GitHub](https://github.com/moq-dev/moq/pull/5872) *(github.com)*
- [Release @types/webworker@0.0.85 · microsoft/TypeScript-DOM-lib-generator · GitHub](https://github.com/microsoft/TypeScript-DOM-lib-generator/releases/tag/%40types/webworker%400.0.85) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 13 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/5235261159112704" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport send groups and send-stream prioritization" API` — *Core feature API query* (6 returned)
  - `"WebTransport send groups and send-stream prioritization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"send-stream" OR "real-time" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport send groups and send-stream prioritization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport send groups and send-stream prioritization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"WebTransport" "sendOrder" OR "sendGroup" tutorial OR guide` — *Search for community tutorials, guides, and blog posts explaining how to use sendOrder and sendGroup in WebTransport.* (8 returned)
  - `"WebTransportSendStream" "sendOrder" OR "sendGroup" code OR example` — *Find code snippets and implementation examples using WebTransportSendStream properties like sendOrder and sendGroup.* (8 returned)
  - `"createSendGroup" OR "sendOrder" WebTransport WritableStream` — *Discover WebIDL API usage, method calls, and stream prioritization syntax for WebTransport send groups.* (8 returned)
  - `"WebTransport" "send groups" OR "sendOrder" chromestatus OR "intent to ship"` — *Track browser vendor implementation status, intent to ship, and adoption timelines for WebTransport prioritization features.* (8 returned)
  - `"WebTransport" "sendOrder" OR "sendGroup" site:github.com OR site:news.ycombinator.com` — *Uncover developer discussions, issue tracker feedback, and community sentiment regarding WebTransport stream prioritization.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 50.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 3 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5235261159112704)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5235261159112704)
- [Specification](https://www.w3.org/TR/webtransport/#webtransportsendstream)
- [Chromium Tracking Bug](https://crbug.com/568825278)
