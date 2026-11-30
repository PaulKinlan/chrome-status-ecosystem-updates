# WebTransport Datagram writable streams and prioritization

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the modern WebTransport Datagram sending API.  WebTransportDatagramDuplexStream.createWritable() creates independent WebTransportDatagramsWritable streams. Each writable has mutable sendGroup and sendOrder attributes for expressing relative priority among queued WebTransport data in the same send group. Chromium currently applies this ordering among Datagram writables.  The implementation also reports the negotiated maximum outgoing Datagram payload size and discards oversized writes as required by the WebTransport specification.

### Motivation

The original WebTransport Datagram API exposes only a single writable stream, preventing applications from independently scheduling different classes of latency-sensitive messages.  The newer API allows applications such as games, remote-interaction systems, and real-time media applications to create multiple Datagram writables and prioritize urgent data over less time-sensitive data while preserving FIFO ordering within each writable.  Implementing this API also resolves WebTransport Datagram interoperability failures included in Interop 2026.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-02; footprint 280 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport Datagram writable streams and prioritization modernize unreliable HTTP/3 communication by replacing the single legacy datagram stream with \`WebTransportDatagramDuplexStream.createWritable()\`. This capability enables web applications to instantiate multiple independent datagram streams with dynamic \`sendGroup\` and \`sendOrder\` priority scheduling while enforcing standard payload size limits. Driven by Interop 2026 targets, the feature has achieved complete cross-engine consensus, shipping enabled by default in Chrome 159 alongside completed implementations in Firefox and WebKit.

### Recommendations
- Actionable Advice: Engineering teams building latency-sensitive applications should adopt the new API using progressive enhancement by checking for \`typeof transport.datagrams.createWritable === 'function'\`. Applications can leverage \`sendGroup\` and \`sendOrder\` for granular priority scheduling in modern browsers while maintaining a simple fallback to \`transport.datagrams.writable\` for older environments.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%
- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/zHAVWwYOEFI/m/i_TGDIZOEAAJ) *(groups.google.com)*
  > The \*\*"WebTransport Datagram Writable Streams and Prioritization"\*\* feature modernizes the WebTransport Datagram API by replacing the single, legacy \`datagrams.writable\` stream with support for multiple independent writable streams via \`WebTransportD...
- [ably.com](https://ably.com/blog/can-webtransport-replace-websockets) *(ably.com)*
  > \*\*Datagram Size Compliance\*\*: The implementation reports the negotiated maximum outgoing datagram size (\`maxDatagramSize\`) and automatically discards oversized writes, adhering strictly to the W3C WebTransport specification \*\*Source\*\*: \*Developer Blo...
- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280) *(cr-status.appspot.com)*
  > \*\*Source\*\*: \*developer.chrome.com / Chrome Platform Status\*
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Chromestatus Fri, 28 Aug 2026 ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Chris Harrelson Tue, 27 ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Alex Russell Tue, 27 Oct 2026 12...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'Monica Chintala' via blink-dev ...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17848.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Chromestatus Thu, 22 Oct 2026 14:24:47 -...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17881.html) *(mail-archive.com)*
  > \*Blink component\* Blink&gt;Network&gt;WebTransport &lt;https://issues.chromium.org/issues?q=customfield1222907:&quot;Blink&gt;Network&gt;WebTransport&quot;&gt; \*Web Feature ID\* webtransport &lt;https://webstatus.dev/features/webtransport&gt; \*Motivat...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > The createWritable() method of ... to send datagrams. &lt;strong&gt;Each writable stream has mutable sendGroup and sendOrder properties, which express the relative priority of the queued data in the same send group&lt;/strong&gt;....
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > Chromium currently applies this ordering among Datagram writables. The implementation also reports the negotiated maximum outgoing Datagram payload size and discards oversized writes as required by the WebTransport specification. Tracking bug #547572...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > WebTransport already lets sites send data through WritableStreams. &lt;strong&gt;This feature lets applications assign outgoing streams to send groups and use sendOrder to prioritize streams within each group&lt;/strong&gt;.
- [\[blink-dev\] Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17894.html) *(mail-archive.com)*
  > Explainer https://github.com/w... already lets sites send data through WritableStreams. &lt;strong&gt;This feature lets applications assign outgoing streams to send groups and use sendOrder to prioritize streams within each group&lt;/strong&gt;....
- [\[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17905.html) *(mail-archive.com)*
  > On Wednesday, October 28, 2026 ... &gt; https://www.w3.org/TR/webtransport/#webtransportsendstream &gt; &gt; \*Summary\* &gt; &lt;strong&gt;WebTransport already lets sites send data through WritableStreams&lt;/strong&gt;....
- [WEBTRANS WG IETF 122 Hybrid Meeting Thursday, March 20, 2025](https://datatracker.ietf.org/meeting/122/materials/slides-122-webtrans-webtransport-slides-01) *(datatracker.ietf.org · 2025-03-20T00:00:00)*
  > Within the sendGroups strict priorities can still be applied between streams and datagrams ... Our understanding is that the one original reason for CORS was to protect legacy servers in the case of · plain HTTP. Can a request be recognized as a regu...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > The send-order rules are that sending in general MAY be interleaved with sending of previously queued streams and datagrams, as well as streams and datagrams yet to be queued to be sent over this transport, except that sending MUST starve until all b...
- [WebTransport（日本語訳）](https://triple-underscore.github.io/webtransport-ja.html) *(triple-underscore.github.io · 2026-04-01T00:00:00)*
  > ~NOT \`~flow制御$により阻まれた ◎ with the same \[\[SendGroup\]\] and a higher \[\[SendOrder\]\], that are neither errored nor blocked by flow control, have been sent. ◎ Note: the default null sendGroup is a valid sendGroup. \`WebTransportDatagramDuplexStream$I は、 汎用な二...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Chromestatus Fri, 28...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Chris Harrelso...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Alex Russell Tue, 27 O...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'Monica Chintala' via ...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17848.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#5-sending-and-receiving-datagrams`)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Chromestatus Thu, 22 Oct 2026 ...

## 📚 Platform Documentation & Specifications

- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream: createWritable() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/createWritable) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendGroup) *(developer.mozilla.org)*
- [Relative send priority between datagrams and streams · Issue #451 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/451) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [createWritable should throw if the send group is from the wrong Transport object · Issue #700 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/700) *(github.com)*
- [Retransmissions and send order · Issue #523 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/523) *(github.com)*
- [WPT tests are needed for sendOrder · Issue #516 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/516) *(github.com)*
- [WebTransportSendGroup.getStats(): "aggregated stats" is not defined · Issue #802 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/802) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 12 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5183354944225280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" API` — *Core feature API query* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransportdatagramduplexstream.createwritable" OR "latency-sensitive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" datagram "createWritable" sendGroup guide OR tutorial` — *Finds developer guides and tutorials explaining how to use WebTransport Datagram writable streams and prioritization.* (6 returned)
  - `"WebTransportDatagramDuplexStream" "createWritable" "sendOrder"` — *Locates API syntax, code examples, and WebIDL usage for creating and prioritizing WebTransport datagram writable streams.* (8 returned)
  - `"WebTransport" datagrams "Interop 2026" OR "Chromium" prioritization` — *Tracks browser implementation status, Interop 2026 updates, and engine adoption for WebTransport datagram prioritization.* (8 returned)
  - `site:github.com/w3c/webtransport "sendGroup" OR "sendOrder" datagram` — *Discovers standards discussions, spec feedback, and developer issues around WebTransport datagram priorities.* (7 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 56.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5183354944225280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5183354944225280)
- [Specification](https://www.w3.org/TR/webtransport/#datagram-writable)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/547572475)
