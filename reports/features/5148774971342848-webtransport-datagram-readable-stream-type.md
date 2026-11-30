# WebTransport Datagram readable stream type

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the  WebTransportOptions.datagramsReadableType  constructor option. By default, incoming WebTransport Datagrams are exposed through a default  ReadableStream. Applications that require BYOB reading can request a readable byte stream by setting datagramsReadableType: "bytes" .

### Motivation

WebTransport Datagrams are discrete messages rather than an undifferentiated byte sequence. A readable byte stream can lose empty Datagrams and can lose message boundaries when BYOB reads use a minimum byte count spanning multiple Datagrams.  Making a default  ReadableStream  the default preserves Datagram boundaries and empty Datagrams. Applications that benefit from BYOB allocation control can explicitly opt into the byte-stream behavior.

## Ecosystem Status

- **Momentum:** High (+150 points since 2026-10-26; footprint 290 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`datagramsReadableType\` constructor option refines WebTransport by defaulting incoming datagram streams to non-byte \`ReadableStream\`s, thereby preserving discrete message boundaries and zero-length payloads by default. Applications requiring custom memory buffer management can explicitly opt into BYOB readers using \`datagramsReadableType: "bytes"\`. Browser engines have aligned around this specification change, with Chromium enabling it by default in release 159 alongside implementations progressing in WebKit and Gecko.

### Recommendations
- Actionable Advice: Development teams utilizing WebTransport with BYOB readers (\`getReader({ mode: "byob" })\`) must immediately add \`datagramsReadableType: "bytes"\` to their \`WebTransport\` constructor calls to avoid runtime errors. Teams using standard readers should audit their message-parsing logic to take advantage of preserved datagram boundaries without requiring extra code changes.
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

- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > The \*\*WebTransport Datagram readable stream type\*\* update introduces the \`datagramsReadableType\` option to the \`WebTransportOptions\` dictionary Because datagrams are discrete messages rather than continuous byte streams, the default stream preserves ...
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848/activity) *(chromestatus.com)*
  > \*\*Developer Breaking Change Alert:\*\* Codebases that previously attempted to open a BYOB reader (\`getReader({ mode: "byob" })\`) without explicitly configuring the transport constructor will now throw a \`TypeError\` Developers migrating existing WebTran...
- [appspot.com](https://cr-status.appspot.com/feature/5148774971342848) *(cr-status.appspot.com)*
  > \*\*Firefox:\*\* Positive stance; resolving reader updates via Bug 2007755 \*\*WebKit (Safari):\*\* Implemented in the main branch codebase
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aa86417.edf999b6.71d4e.0a07.GAE%40google.com) *(groups.google.com)*
  > \*\*WebKit (Safari):\*\* Implemented in the main branch codebase
- [\[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17839.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Chromestatus Wed, 21 Oct 2026 13:52:50 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10:13:25 -0700 Is there an upper...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev Wed, 28 Oct 2026 23:20:14 -070...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov 2026 14:42:05 -0800 Thanks fo...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 Nov 2026 08:24:23 -0800 LGTM1 ...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > Update SpeechRecognitionResult ... web-speech-api repo. The WebTransport() constructor now accepts the datagramsReadableType option. &lt;strong&gt;By default, incoming datagrams are exposed through a default ReadableStream&lt;/strong&gt;.
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)*
  > Explainer https://github.com/w... ReadableStream . Applications that require BYOB reading can request a readable byte stream by setting &lt;strong&gt;datagramsReadableType: &quot;bytes&quot;&lt;/strong&gt; ....
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Applications that require BYOB reading can request a readable byte stream by setting &lt;strong&gt;datagramsReadableType: &quot;bytes&quot;&lt;/strong&gt; . Tracking bug #547572475 ↗ (opens in new window) \| ChromeStatus.com entry \| Spec ↗ (opens in new window) \|...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17861.html) *(mail-archive.com)*
  > Best, Alex On Wednesday, October ... Adds the WebTransportOptions.datagramsReadableType constructor option. &gt; &lt;strong&gt;By default, incoming WebTransport Datagrams are exposed through a default &gt; ReadableStream&lt;/strong&gt; . Applications that requir...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17882.html) *(mail-archive.com)*
  > Most &gt;&gt; applications using ordinary readers require no code changes. &gt;&gt; &gt;&gt; \*Adoption plan\* &gt;&gt; Adoption is expected through WebTransport documentation and Interop 2026 &gt;&gt; visibility. Existing Chromium applications using B...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17956.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Adoption plan\* &gt;&gt;&gt;&gt;&gt;&gt; Adoption is expected through WebTransport documentation and Interop &gt;&gt;&gt;&gt;&gt;&gt; 2026 visibility. Existing Chromium applications using BYOB readers...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Let view be datagrams.\[\[Readable\]\]’s current BYOB request view.
- [WebTransport（日本語訳）](https://triple-underscore.github.io/webtransport-ja.html) *(triple-underscore.github.io · 2026-04-01T00:00:00)*
  > \`Datagrams$sl ~SET \`WebTranspo... WebTransportDatagramDuplexStream, with transport, incomingDatagrams and datagramsReadableType. &lt;strong&gt;%流入~datagram群 を %~datagram可読~stream種別 に応じて［ \`bytes^l ならば\`~byte読取り~support付きで設定しておく$RS ／ ~NULL&lt;/strong&gt; ...
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com · 2026-11-18T14:54:22)*
  > Here is a short example that combines the new options: &lt;strong&gt;const wt = new WebTransport(&quot;https://example.com:4433/live&quot;, { congestionControl: &quot;low-latency&quot;, datagramsReadableType: &quot;bytes&quot; });&lt;/strong&gt; await wt.ready; ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17839.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Chromestatus Wed, 21 Oct 2026 13:52:50 -0700 Contact emails ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10:13:25 -0700 Is ther...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev Wed, 28 Oct 2026 23:...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov 2026 14:42:05 -0800...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 Nov 2026 08:24:23 -0...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/readable) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2024/WD-webtransport-20240531) *(w3.org)*
- [\`pullDatagrams\` errors \`datagrams.readable\` on a zero-length datagram when \`datagramsReadableType\` is \`"bytes"\` · Issue #795 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/795) *(github.com)*
- [FF160 WebTransport BYOB datagram readers and datagramsReadableType option by hamishwillee · Pull Request #31030 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31030) *(github.com)*
- [FF160 WebTransport() datagramsReadableType option and BYOB by hamishwillee · Pull Request #46307 · mdn/content · GitHub](https://github.com/mdn/content/pull/46307) *(github.com)*
- [FF160 Relnote: WebTransport BYOB reader by hamishwillee · Pull Request #46306 · mdn/content · GitHub](https://github.com/mdn/content/pull/46306) *(github.com)*
- [GitHub - vmeansdev/webtransport-bun: Production-focused WebTransport for Bun, powered by a Rust napi-rs addon (wtransport). In-process server and client, datagrams + uni/bidi streams, Chromium interop, bounded queues/backpressure defaults, and runnable examples (local, Docker, and Compose) for real-time systems beyond WebSockets. · GitHub](https://github.com/vmeansdev/webtransport-bun) *(github.com)*
- [Releases · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/releases) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 12 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5148774971342848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport Datagram readable stream type" API` — *Core feature API query* (6 returned)
  - `"WebTransport Datagram readable stream type" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransportoptions.datagramsreadabletype" OR "byte-stream" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport Datagram readable stream type" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport Datagram readable stream type" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"datagramsReadableType" OR "WebTransportOptions" tutorial OR guide BYOB` — *Find developer tutorials and blogs explaining WebTransport datagram readable stream types and BYOB reading.* (8 returned)
  - `"datagramsReadableType" "bytes" code example OR WebIDL` — *Discover code snippets, API usage examples, and WebIDL definitions for configuring WebTransport datagram readable byte streams.* (8 returned)
  - `"datagramsReadableType" "Intent to" OR "Chrome Status" OR "caniuse"` — *Track browser vendor implementation plans, intent-to-ship signals, and web platform adoption metrics.* (8 returned)
  - `"datagramsReadableType" site:github.com OR site:issues.chromium.org OR site:w3.org` — *Search standard issue trackers, W3C spec discussions, and browser engine bug reports regarding datagram stream behavior.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 56.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5148774971342848)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5148774971342848)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-datagramsreadabletype)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/547572475)
