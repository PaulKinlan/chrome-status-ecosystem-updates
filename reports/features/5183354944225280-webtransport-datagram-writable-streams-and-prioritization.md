# WebTransport Datagram writable streams and prioritization

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the modern WebTransport Datagram sending API.  WebTransportDatagramDuplexStream.createWritable() creates independent WebTransportDatagramsWritable streams. Each writable has mutable sendGroup and sendOrder attributes for expressing relative priority among queued WebTransport data in the same send group. Chromium currently applies this ordering among Datagram writables.  The implementation also reports the negotiated maximum outgoing Datagram payload size and discards oversized writes as required by the WebTransport specification.

### Motivation

The original WebTransport Datagram API exposes only a single writable stream, preventing applications from independently scheduling different classes of latency-sensitive messages.  The newer API allows applications such as games, remote-interaction systems, and real-time media applications to create multiple Datagram writables and prioritize urgent data over less time-sensitive data while preserving FIFO ordering within each writable.  Implementing this API also resolves WebTransport Datagram interoperability failures included in Interop 2026.

## Ecosystem Status

- **Momentum:** Moderate (+120 points since 2026-11-09; footprint 370 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The WebTransport Datagram writable streams and prioritization feature modernizes unreliable data sending by replacing the legacy single shared writable stream with independent WebTransportDatagramsWritable instances. This allows applications to assign mutable sendGroup and sendOrder priority levels across queued datagrams while enforcing negotiated maximum payload sizes. Enabled by default in Chrome 159 and shipped in Firefox 160, this specification update directly addresses key Interop 2026 criteria for real-time web platform capabilities.

### Recommendations
- Actionable Advice: Web application teams should adopt progressive enhancement today by feature-detecting typeof transport.datagrams.createWritable === 'function'. When supported, pass sendGroup and sendOrder options to schedule prioritized messages, falling back gracefully to transport.datagrams.writable on legacy browser versions.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/zHAVWwYOEFI/m/i_TGDIZOEAAJ) *(groups.google.com)*
  > The \*\*"WebTransport Datagram writable streams and prioritization"\*\* feature introduces the modernized WebTransport datagram-sending API Previously, the WebTransport Datagram API offered only a single, shared \`writable\` stream property, which prevente...
- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280) *(cr-status.appspot.com)*
  > \*\*Source:\*\* \*developer.chrome.com / Chrome Platform Status\* It documents Chromium’s rollout starting in Chrome Dev Trial and shipping around Chrome 159
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > It documents Chromium’s rollout starting in Chrome Dev Trial and shipping around Chrome 159 Reviews how prioritized datagram writables fit alongside other spec updates (such as BYOB byte-stream datagram readers and congestion control hints)
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \*\*Source:\*\* \*Trade Assistance ("WebTransport Grows Up: Byte-Stream Datagrams, Send Priorities and Congestion Hints")\* Analyzes the dual milestone of Chrome 159 and Firefox 160 updating their WebTransport implementations in lockstep
- [\[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17904.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization 'Viktoriya Bryhider' via blink-dev F...
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Chromestatus Fri, 28 Aug 2026 ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17940.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Alex Russell Wed, 04 Nov 202...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17913.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Philip Jägenstedt Mon, 02 No...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17961.html) *(mail-archive.com)*
  > LGTM1 &gt; &gt; On Fri, Oct 30, 2026 ... WebTransport Datagram writable streams &gt;&gt; and prioritization - Chrome Platform Status &gt;&gt; &lt;&lt;strong&gt;https://chromestatus.com/feature/5183354944225280&lt;/strong&gt;&gt; &gt;&gt; &gt;&gt; On…
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'Monica Chintala' via blink-dev ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Alex Russell Tue, 27 Oct 2026 12...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Chris Harrelson Tue, 27 ...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17848.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Chromestatus Thu, 22 Oct 2026 14:24:47 -...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17881.html) *(mail-archive.com)*
  > …systems, and real-time media applications to &lt;strong&gt;create multiple Datagram writables and prioritize urgent data over less time-sensitive data&lt;/strong&gt; while preserving &lt;strong&gt;FIFO ordering within each&lt;/strong&gt;…
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > You can now assign outgoing WebTransport streams to send groups, and &lt;strong&gt;use the sendOrder property to prioritize streams within each group&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Each &lt;strong&gt;writable&lt;/strong&gt; has mutable sendGroup and sendOrder attributes for expressing relative priority among queued &lt;strong&gt;WebTransport&lt;/strong&gt; data in the same send group.
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > Each writable has &lt;strong&gt;mutable sendGroup and sendOrder attributes for expressing relative priority among queued WebTransport data in the same send group&lt;/strong&gt;.
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > createWritable(): &lt;strong&gt;Creates a WebTransportDatagramsWritable&lt;/strong&gt;. Let transport be WebTransport object associated with this. 5.2. Methods: Let sendGroup be options’s sendGroup.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17904.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization 'Viktoriya Bryhider' via b...
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Chromestatus Fri, 28...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17940.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Alex Russell Wed, ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17913.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Philip Jägenstedt ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17961.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > LGTM1 &gt; &gt; On Fri, Oct 30, 2026 ... WebTransport Datagram writable streams &gt;&gt; and prioritization - Chrome Platform Status &gt;&gt; &lt;&lt;strong&gt;https://chromestatus.com/feature/5183354944225280&lt;/strong&gt;&gt; &gt;&gt; &gt;&gt; On…
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'Monica Chintala' via ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Alex Russell Tue, 27 O...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Chris Harrelso...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17848.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#5-sending-and-receiving-datagrams`)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Chromestatus Thu, 22 Oct 2026 ...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportdatagramduplexstream/createwritable/index.md?plain=1) *(github.com)*
- [WebTransportDatagramDuplexStream: createWritable() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/createWritable) *(developer.mozilla.org)*
- [WebTransportSendGroup - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendGroup) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable: sendOrder property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportsendgroup/index.md?plain=1) *(github.com)*
- [WebTransportDatagramDuplexStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream) *(developer.mozilla.org)*
- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [WebTransportDatagramsWritable: sendGroup property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendGroup) *(developer.mozilla.org)*
- [WebTransport: createSendGroup() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/createSendGroup) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream: maxDatagramSize property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/maxDatagramSize) *(developer.mozilla.org)*
- [Relative send priority between datagrams and streams · Issue #451 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/451) *(github.com)*
- [quic: is stream priority compatible to w3c webtransport sendgroups ? · Issue #63654 · nodejs/node](https://github.com/nodejs/node/issues/63654) *(github.com)*
- [GitHub - Lillious-Networks/webtransport: W3C WebTransport for Bun, backed by a Rust QUIC/HTTP-3 stack. Client and server, datagrams and streams. · GitHub](https://github.com/Lillious-Networks/webtransport) *(github.com)*
- [Datagram vs stream & relative stream prioritization · Issue #62 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/62) *(github.com)*
- [Hierarchical stream scheduling: fair send groups with strict priority inside · Issue #816 · n0-computer/noq · GitHub](https://github.com/n0-computer/noq/issues/816) *(github.com)*
- [Add transport outgoing-datagram queue engine by jesup · Pull Request #3982 · mozilla/neqo · GitHub](https://github.com/mozilla/neqo/pull/3982) *(github.com)*
- [WebTransportDatagramDuplexStream: writable property](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/writable) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 12 planned queries — **29 verified relevant**
  - `"chromestatus.com/feature/5183354944225280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" API` — *Core feature API query* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransportdatagramduplexstream.createwritable" OR "latency-sensitive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport Datagram writable streams and prioritization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "createWritable" "sendOrder" OR "sendGroup" tutorial guide` — *Find developer tutorials and guides explaining how to use WebTransport Datagram prioritization with sendGroup and sendOrder.* (8 returned)
  - `"WebTransportDatagramsWritable" OR "createWritable" "sendOrder" "sendGroup" code example` — *Search for real-world JavaScript code examples demonstrating WebTransport Datagram writable stream creation and priority settings.* (8 returned)
  - `"WebTransport" "Datagram" ("Interop 2026" OR "Chromium") "sendOrder" OR "maxDatagramSize"` — *Track browser implementation status, Chrome/Chromium announcements, and Interop 2026 progress for WebTransport Datagram updates.* (8 returned)
  - `"WebTransport" "datagram" ("prioritization" OR "sendGroup" OR "sendOrder") site:github.com OR site:news.ycombinator.com OR site:discourse.mozilla.org` — *Discover community debates, RFC feedback, and web standard discussions on WebTransport datagram multiplexing and prioritization.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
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
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5183354944225280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5183354944225280)
- [Specification](https://www.w3.org/TR/webtransport/#datagram-writable)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/547572475)
