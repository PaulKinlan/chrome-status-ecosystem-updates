# WebTransport Datagram readable stream type

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the  WebTransportOptions.datagramsReadableType  constructor option. By default, incoming WebTransport Datagrams are exposed through a default  ReadableStream. Applications that require BYOB reading can request a readable byte stream by setting datagramsReadableType: "bytes" .

### Motivation

WebTransport Datagrams are discrete messages rather than an undifferentiated byte sequence. A readable byte stream can lose empty Datagrams and can lose message boundaries when BYOB reads use a minimum byte count spanning multiple Datagrams.  Making a default  ReadableStream  the default preserves Datagram boundaries and empty Datagrams. Applications that benefit from BYOB allocation control can explicitly opt into the byte-stream behavior.

## Ecosystem Status

- **Momentum:** Quiet (-40 points since 2026-11-16; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The datagramsReadableType option in WebTransport brings browser implementations into full alignment with the W3C WebTransport specification by making a default ReadableStream the default for incoming datagrams while requiring an explicit 'bytes' opt-in for byte-stream BYOB reading. This change corrects legacy engine divergences—particularly in Chromium, which previously permitted BYOB readers implicitly—ensuring that discrete message boundaries and zero-length datagrams are not lost or corrupted during stream reads. Shipped enabled by default in Chrome 159 and Microsoft Edge 159, and supported across Firefox and WebKit trunks, this feature provides cross-engine consistency for real-time web transport.

### Recommendations
- Actionable Advice: Audit existing WebTransport applications immediately: if your client code relies on ReadableStreamBYOBReader for zero-copy allocations, explicitly pass datagramsReadableType: 'bytes' into the WebTransport constructor, and implement feature detection to gracefully fall back to a default reader on older browser versions.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > The \`WebTransportOptions.datagramsReadableType\` constructor option allows developers to specify the type of stream exposed by \`transport.datagrams.readable\` \*\*Default Behavior (\`ReadableStream\`):\*\* Incoming WebTransport datagrams are exposed via a st...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > This enables reading via a \`ReadableStreamBYOBReader\` (Bring-Your-Own-Buffer), facilitating zero-copy reads and reducing garbage collection pressure \*\*Browser Alignment:\*\* Shipped in Firefox 160 and Chrome 159 across desktop and mobile platforms
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Chromestatus Mon, 14 Sep 2026 14:16:21 -0700 Contact emails ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10:13:25 -0700 Is there an upper...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev Wed, 28 Oct 2026 23:20:14 -070...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov 2026 14:42:05 -0800 Thanks fo...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 Nov 2026 08:24:23 -0800 LGTM1 ...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > The WebTransport() constructor &lt;strong&gt;now accepts the datagramsReadableType option&lt;/strong&gt;.
- [\[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17839.html) *(mail-archive.com)*
  > &lt;strong&gt;Chromium historically exposed the Datagram readable as a byte stream&lt;/strong&gt;, so enabling the feature changes the default behavior: existing applications using a BYOB reader without specifying…
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17861.html) *(mail-archive.com)*
  > &lt;strong&gt;Chromium &gt; historically exposed the Datagram readable as a byte stream&lt;/strong&gt;, so enabling &gt; the feature changes the default behavior: existing applications using a &gt; BYOB reader without…
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com · 2026-12-08T00:00:00)*
  > &lt;strong&gt;Adds the WebTransportOptions.datagramsReadableType constructor option&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17882.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected through WebTransport documentation and Interop 2026&lt;/strong&gt; · visibility. Existing Chromium applications using BYOB readers will need to
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17956.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected through WebTransport documentation and Interop&lt;/strong&gt; 2026 visibility. Existing Chromium applications using BYOB readers will

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Chromestatus Mon, 14 Sep 2026 14:16:21 -0700 Conta...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10:13:25 -0700 Is ther...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev Wed, 28 Oct 2026 23:...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov 2026 14:42:05 -0800...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 Nov 2026 08:24:23 -0...

## 📚 Platform Documentation & Specifications

- [WebTransportDatagramDuplexStream: readable property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/readable) *(developer.mozilla.org)*
- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream) *(developer.mozilla.org)*
- [FF160 WebTransport BYOB datagram readers and datagramsReadableType option by hamishwillee · Pull Request #31030 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31030) *(github.com)*
- [\`pullDatagrams\` errors \`datagrams.readable\` on a zero-length datagram when \`datagramsReadableType\` is \`"bytes"\` · Issue #795 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/795) *(github.com)*
- [Firefox 160 release notes for developers - Mozilla \| MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/160) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/5148774971342848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport Datagram readable stream type" API` — *Core feature API query* (6 returned)
  - `"WebTransport Datagram readable stream type" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransportoptions.datagramsreadabletype" OR "byte-stream" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport Datagram readable stream type" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport Datagram readable stream type" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"datagramsReadableType" OR "WebTransportOptions" "bytes" readable stream` — *Developer guides and articles explaining how to configure WebTransport datagram readable stream types.* (8 returned)
  - `"datagramsReadableType: \"bytes\"" OR "datagramsReadableType" BYOB reader` — *JavaScript code samples showing how to construct WebTransport with datagramsReadableType and read datagram byte streams.* (8 returned)
  - `"datagramsReadableType" site:chromestatus.com OR site:developer.mozilla.org OR site:caniuse.com` — *Browser implementation status and documentation tracking for the datagramsReadableType option.* (8 returned)
  - `"datagramsReadableType" site:github.com/w3c/webtransport OR site:issues.chromium.org` — *W3C spec discussions, Chromium bug reports, and design rationale for WebTransport datagram stream options.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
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

- [ChromeStatus](https://chromestatus.com/feature/5148774971342848)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5148774971342848)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-datagramsreadabletype)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/547572475)
