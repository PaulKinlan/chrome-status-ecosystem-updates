# WebTransport Datagram readable stream type

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the  WebTransportOptions.datagramsReadableType  constructor option. By default, incoming WebTransport Datagrams are exposed through a default  ReadableStream. Applications that require BYOB reading can request a readable byte stream by setting datagramsReadableType: "bytes" .

### Motivation

WebTransport Datagrams are discrete messages rather than an undifferentiated byte sequence. A readable byte stream can lose empty Datagrams and can lose message boundaries when BYOB reads use a minimum byte count spanning multiple Datagrams.  Making a default  ReadableStream  the default preserves Datagram boundaries and empty Datagrams. Applications that benefit from BYOB allocation control can explicitly opt into the byte-stream behavior.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-09; footprint 240 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The \`datagramsReadableType\` constructor option standardizes stream configuration for WebTransport datagrams, making a standard \`ReadableStream\` the default while requiring an explicit \`"bytes"\` setting for Bring Your Own Buffer (BYOB) byte streams. This default protects packet boundary integrity and empty datagrams for standard readers, while still giving high-performance applications allocation control. Browser consensus is firmly unified, with Chromium, Gecko, and WebKit standardizing the API syntax across modern releases.

### Recommendations
- Actionable Advice: Teams currently using BYOB readers with WebTransport datagrams must update their \`WebTransport\` constructor calls to explicitly specify \`datagramsReadableType: "bytes"\` to prevent runtime \`TypeError\` errors in updated engines. For default datagram readers, standard message-oriented reading remains fully backward-compatible.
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

- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > The \*\*\`WebTransportOptions.datagramsReadableType\`\*\* constructor option allows web developers to explicitly specify the type of \`ReadableStream\` used for incoming WebTransport datagrams \*\*Default Behavior (\`datagramsReadableType: "default"\`)\*\*: Incomi...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aa86417.edf999b6.71d4e.0a07.GAE%40google.com) *(groups.google.com)*
  > \*\*Resource\*\*: \*Chrome Platform Status\* & \*Blink Intent to Prototype/Ship\* \*\*Rationale\*\*: WebTransport datagrams are discrete messages rather than raw byte sequences
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848/activity) *(chromestatus.com)*
  > \*\*Compatibility Notice\*\*: Existing Chromium applications that previously acquired BYOB readers without passing constructor options will receive a \`TypeError\` once the feature ships unless updated to pass \`datagramsReadableType: "bytes"\` Standardized ...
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
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17861.html) *(mail-archive.com)*
  > &lt;strong&gt;Chromium &gt; historically exposed the Datagram readable as a byte stream&lt;/strong&gt;, so enabling &gt; the feature changes the default behavior: existing applications using a &gt; BYOB reader without…
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > The &lt;strong&gt;WebTransport&lt;/strong&gt;() constructor now accepts the datagramsReadableType option.
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)*
  > …can request a readable byte stream by setting &lt;strong&gt;datagramsReadableType: &quot;bytes&lt;/strong&gt;&quot; . Blink component Blink&gt;Network&gt;WebTransport Web Feature ID webtransport Motivation WebTransport Datagrams are…
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > &lt;strong&gt;Adds the WebTransportOptions.datagramsReadableType constructor option&lt;/strong&gt;. Applications that require BYOB reading can request a readable byte stream by…
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17956.html) *(mail-archive.com)*
  > …are exposed through a &gt;&gt;&gt;&gt;&gt;&gt; default ReadableStream . Applications that require BYOB reading can &gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;request a readable byte stream by setting datagramsReadableType: &gt;&gt;&gt;&gt;&gt;&gt; &quot;bytes...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17882.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected through WebTransport documentation and Interop 2026&lt;/strong&gt; · visibility. Existing Chromium applications using BYOB readers will need to
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > &lt;strong&gt;Adds the WebTransportOptions.datagramsReadableType constructor option&lt;/strong&gt;. By default, incoming WebTransport Datagrams are exposed through a default…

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

- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [github.com](https://github.com/vmeansdev/webtransport-bun) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [github.com](https://github.com/zoharbabin/webrtc-inspector/issues/95) *(github.com)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [\`pullDatagrams\` errors \`datagrams.readable\` on a zero-length datagram when \`datagramsReadableType\` is \`"bytes"\` · Issue #795 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/795) *(github.com)*
- [FF160 WebTransport BYOB datagram readers and datagramsReadableType option by hamishwillee · Pull Request #31030 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31030) *(github.com)*
- [FF160 WebTransport() datagramsReadableType option and BYOB by hamishwillee · Pull Request #46307 · mdn/content · GitHub](https://github.com/mdn/content/pull/46307) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/5148774971342848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport Datagram readable stream type" API` — *Core feature API query* (6 returned)
  - `"WebTransport Datagram readable stream type" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransportoptions.datagramsreadabletype" OR "byte-stream" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport Datagram readable stream type" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport Datagram readable stream type" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"datagramsReadableType" "WebTransport" tutorial OR guide` — *Find developer guides and tutorials demonstrating how to set datagramsReadableType on WebTransport.* (8 returned)
  - `"datagramsReadableType" "ReadableStream" BYOB "WebTransportOptions"` — *Search for code examples using BYOB readers with WebTransport datagramsReadableType set to bytes.* (8 returned)
  - `"datagramsReadableType" site:github.com/w3c/webtransport OR site:chromestatus.com` — *Track browser implementation status, spec updates, and intent-to-ship threads for the feature.* (8 returned)
  - `"datagramsReadableType" OR "datagrams" "ReadableStream" WebTransport discussion OR issue` — *Discover developer feedback and web standards discussions around datagram message boundaries vs readable byte streams.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*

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
