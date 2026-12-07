# WebTransport reliability attributes

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Adds the WebTransport.reliability instance attribute and static WebTransport.supportsReliableOnly attribute. These APIs indicate whether the user agent supports WebTransport over exclusively reliable connections and whether an established session supports unreliable transport such as datagrams.  In Chromium, reliability initially returns "pending" and changes to "supports-unreliable" after an HTTP/3 WebTransport connection is established.  Since Chromium does not currently support HTTP/2 fallback,  WebTransport.supportsReliableOnly returns false; any successfully established session uses HTTP/3 and supports unreliable datagrams.

### Motivation

WebTransport may operate over connections with different reliability capabilities. Applications such as games, interactive media, and real-time collaboration tools need to know whether unreliable datagrams are available before selecting their transport strategy.  WebTransport.supportsReliableOnly  reports whether the user agent supports WebTransport over exclusively reliable connections. The per-session reliability attribute is "pending" while connecting and becomes "reliable-only" or  "supports-unreliable" once the transport is known.  Chromium currently implements WebTransport over HTTP/3 with unreliable datagram support, so established sessions report "supports-unreliable" and  supportsReliableOnly  returns false.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-09; footprint 170 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The \`WebTransport.reliability\` instance property and \`WebTransport.supportsReliableOnly\` static attribute provide standardized capability detection for WebTransport connections, allowing applications to determine whether high-performance unreliable datagrams are available or if transports are limited to reliable streams. Shipped in Chrome 158 and formalized in the W3C WebTransport specification, the API addresses critical needs for games, live media, and real-time collaboration tools. Cross-engine alignment is strong, with WebKit and Gecko maintaining supportive postures while Chromium currently defaults \`supportsReliableOnly\` to \`false\` pending HTTP/2 fallback support.

### Recommendations
- Actionable Advice: Development teams building real-time applications should adopt \`WebTransport.supportsReliableOnly\` and runtime \`reliability\` state checks as a progressive enhancement strategy to branch between UDP datagrams and reliable streams. Teams must maintain robust WebSocket or WebRTC fallbacks for networks where QUIC traffic is blocked and reliable-only WebTransport fallbacks are not yet implemented.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/webtransport-reliability-attributes) *(chrome-platform-showcase.com)*
  > \*\*\`WebTransport.reliability\` (Instance Attribute):\*\* Indicates whether an established WebTransport session supports unreliable transports (like datagrams over UDP/HTTP/3) or only reliable transports (like HTTP/2 TCP fallbacks) During session setup, i...
- [chromium.org](https://issues.chromium.org/545636884) *(issues.chromium.org)*
  > Established Chromium sessions transition from \`"pending"\` to \`"supports-unreliable"\` \*\*Interop Alignment:\*\* Issue trackers and Blink commit logs reveal that this implementation stems from collaborative Interop standardization initiatives between Micr...
- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport reliability attributes Chromestatus Wed, 07 Oct 2026 10:23:32 -0700 Contact emails \[email&#160;protected\] E...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Alex Russell Mon, 12 Oct 2026 11:57:46 -0700 LGTM1; thanks for closing this ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Mike Taylor Mon, 12 Oct 2026 16:45:55 -0700 LGTM3 On 10/12/26 2:41 p...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17711.html) *(mail-archive.com)*
  > It does not introduce a new &gt;&gt; &lt;strong&gt;API&lt;/strong&gt; design or Chromium-specific extension &gt;&gt; &gt;&gt; \*TAG review status\* &gt;&gt; Not applicable &gt;&gt; &gt;&gt; \*Goals for experimentation\* &gt;&gt; None &gt;&gt; &gt;&gt; \*Risks\* &gt;&g...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > The &lt;strong&gt;reliability&lt;/strong&gt; property of a specific &lt;strong&gt;WebTransport&lt;/strong&gt; instance indicates whether the established session supports unreliable transport, such…
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > These APIs indicate whether the user agent supports &lt;strong&gt;WebTransport&lt;/strong&gt; over exclusively &lt;strong&gt;reliable&lt;/strong&gt; connections and whether an established session…
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > These APIs indicate whether the user agent supports &lt;strong&gt;WebTransport&lt;/strong&gt; over exclusively &lt;strong&gt;reliable&lt;/strong&gt; connections and whether an established session supports…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700 Contact emails \[ema...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport reliability attributes Chromestatus Wed, 07 Oct 2026 10:23:32 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Alex Russell Mon, 12 Oct 2026 11:57:46 -0700 LGTM1; thanks for clo...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Mike Taylor Mon, 12 Oct 2026 16:45:55 -0700 LGTM3 On 10/12...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1656 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1656) *(github.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > …expectations. chrome status entry - &lt;strong&gt;https://chromestatus.com/feature/5094058497277952&lt;/strong&gt; Bug: 545636884 Change-Id…

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/reliability/index.md?plain=1) *(github.com)*
- [WebTransport: supportsReliableOnly static property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/supportsReliableOnly_static) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/supportsreliableonly_static/index.md?plain=1) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1656 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1656) *(github.com)*
- [WebTransport: reliability property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/reliability) *(developer.mozilla.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport http2 idea's suggestions · Issue #518 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/518) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5094058497277952" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport reliability attributes" API` — *Core feature API query* (8 returned)
  - `"WebTransport reliability attributes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.reliability" OR "webtransport.supportsreliableonly" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport reliability attributes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport reliability attributes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport.reliability" OR "supportsReliableOnly" tutorial OR guide OR example` — *Finds developer guides and blog tutorials explaining WebTransport reliability attributes and transport mode detection.* (8 returned)
  - `WebTransport "reliability" "supportsReliableOnly" "supports-unreliable" OR "reliable-only"` — *Locates code snippets, WebIDL interface definitions, and API usage examples for WebTransport reliability properties.* (8 returned)
  - `"WebTransport.reliability" OR "supportsReliableOnly" "Chromium" OR "intent to" OR "spec"` — *Tracks browser implementation status, Chrome intents, and specification updates for WebTransport reliability attributes.* (8 returned)
  - `site:github.com/w3c/webtransport OR site:github.com/whatwg "reliability" OR "supportsReliableOnly"` — *Searches W3C WebTransport GitHub repository discussions and issues regarding reliability status and fallback behavior.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5094058497277952)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5094058497277952)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransport-reliability)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/545636884)
