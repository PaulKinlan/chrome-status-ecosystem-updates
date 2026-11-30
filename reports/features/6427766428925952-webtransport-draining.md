# WebTransport draining

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

WebTransport.draining is a promise that resolves when the server indicates that the WebTransport session will be gracefully retired. Applications can use this signal to establish a replacement session while existing streams and the current session remain usable.

### Motivation

A WebTransport server may need to retire a session for maintenance, load balancing, deployment, or connection-lifetime management. Without a draining signal, an application learns about this only when the session closes, which can cause an avoidable interruption while a replacement connection is established. The draining promise gives the application advance notice without changing the lifetime or usability of the current session.

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-02; footprint 220 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport draining introduces a stable promise attribute (\`WebTransport.draining\`) that fulfills when a server signals session retirement via \`WT\_DRAIN\_SESSION\` capsules or HTTP/3 \`GOAWAY\` frames. Enabled by default in Chrome 158 and supported across Firefox and Safari, the feature fills a major lifecycle gap by allowing clients to establish replacement connections without interrupting active streams. Vendor consensus is unified, establishing full cross-browser support for graceful session retirement in low-latency web applications.

### Recommendations
- Actionable Advice: Development teams using WebTransport should incorporate \`await transport.draining\` into their client lifecycle handlers to trigger background session rollover before session closure. Because older client builds may lack the property, teams should use feature detection (\`'draining' in WebTransport.prototype\`) and configure backend servers to emit draining signals during graceful shutdown sequences.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%
- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/v158/webtransport-draining) *(gendn.dev)*
  > \`WebTransport.draining\` is a read-only promise attribute (\`Promise&lt;undefined&gt;\`) exposed on \`WebTransport\` instance objects It resolves when the server signals that the current WebTransport session is going to be gracefully retired—such as during serv...
- [gendn.dev](http://gendn.dev/v158/webtransport-draining/critique) *(gendn.dev)*
  > \`WebTransport.draining\` is a read-only promise attribute (\`Promise&lt;undefined&gt;\`) exposed on \`WebTransport\` instance objects
- [appspot.com](https://cr-status.appspot.com/feature/6427766428925952) *(cr-status.appspot.com)*
  > It resolves when the server signals that the current WebTransport session is going to be gracefully retired—such as during server maintenance, rolling updates, or load balancing \*\*Advance Notice for Reconnection:\*\* Rather than waiting for an abrupt s...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/033691e2ca005b97e379e9b43c425be1bf7fda8c) *(chromium.googlesource.com)*
  > \*\*Protocol Signals:\*\* Under the hood, the promise resolves in response to server-originated HTTP/3 signals, such as the \`DRAIN\_WEBTRANSPORT\_SESSION\` capsule or HTTP/3 \`GOAWAY\` frame
- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\] Explainer https://github.com/...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., Chromestatus wrote: \*Contact em...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20 01:36, Alex Russell wrote: LG...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15, 2026 at 5:47:21 PM UTC-7 Mik...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > WebTransport configuration in WebTransport at W3C. The draining property of WebTransport is &lt;strong&gt;a promise that resolves when the server indicates that the WebTransport session will be gracefully retired&lt;/strong&gt;.
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > WebTransport.draining is &lt;strong&gt;a promise that resolves when the server indicates that the WebTransport session will be gracefully retired&lt;/strong&gt;.
- [WebTransport over HTTP/3](https://www.ietf.org/archive/id/draft-ietf-webtrans-http3-12.html) *(ietf.org · 2025-03-03T00:00:00)*
  > After sending or receiving either ... to gracefully terminate the session as soon as possible.¶ · WebTransport over HTTP/3 &lt;strong&gt;supports the use of TLS keying material exporters&lt;/strong&gt; \[RFC8446\], Section 7.5....
- [draft-ietf-webtrans-http3-16](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http3) *(datatracker.ietf.org · 2026-07-06T00:00:00)*
  > The intermediary can convert this ... on that connection.¶ · WebTransport over HTTP/3 &lt;strong&gt;supports the use of TLS keying material exporters Section 7.5 of \[RFC8446\]&lt;/strong&gt;. Since the underlying QUIC connection can be shared by multiple ...
- [draft-ietf-webtrans-http3-12](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http3-12) *(datatracker.ietf.org · 2025-03-03T00:00:00)*
  > The signal is intended for the application using WebTransport, which is expected to attempt to gracefully terminate the session as soon as possible.¶ · WebTransport over HTTP/3 &lt;strong&gt;supports the use of TLS keying material exporters&lt;/strong&gt; \[RFC84...
- [draft-ietf-webtrans-http3-16 - WebTransport over HTTP/3](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3) *(datatracker.ietf.org)*
  > The intermediary can convert this signal to a WT\_DRAIN\_SESSION capsule on the client-facing session, without impacting other requests or sessions carried on that connection. 4.8. Use of Keying Material Exporters WebTransport over HTTP/3 supports the ...
- [WebTransport over HTTP/3](https://ietf-wg-webtrans.github.io/draft-ietf-webtrans-http3/draft-ietf-webtrans-http3.html) *(ietf-wg-webtrans.github.io · 2026-03-02T00:00:00)*
  > The intermediary can convert this signal to a WT\_DRAIN\_SESSION capsule on the client-facing session, without impacting other requests or sessions carried on that connection.¶ · WebTransport over HTTP/3 &lt;strong&gt;supports the use of TLS keying material ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\] Explainer https://g...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., Chromestatus wrote: \*...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20 01:36, Alex Russell...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15, 2026 at 5:47:21 PM...

## 📚 Platform Documentation & Specifications

- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/webtransport) *(w3.org)*
- [WebTransport: draining property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/draining) *(developer.mozilla.org)*
- [WebTransport.draining docs by hamishwillee · Pull Request #45306 · mdn/content · GitHub](https://github.com/mdn/content/pull/45306) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [Draining WebTransport connections · Issue #432 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/432) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 12 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/6427766428925952" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport draining" API` — *Core feature API query* (8 returned)
  - `"WebTransport draining" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.draining" OR "connection-lifetime" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport draining" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport draining" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"WebTransport.draining" OR "session draining" WebTransport tutorial OR guide` — *Find practical guides and articles demonstrating how to handle WebTransport session draining for seamless reconnections.* (0 returned)
  - `"WebTransport.draining" "promise" OR "await" code OR example` — *Search for JavaScript code snippets and API usage patterns involving the WebTransport.draining Promise.* (8 returned)
  - `"WebTransport" "draining" support OR implementation OR "HTTP/3"` — *Track server-side and browser implementation status for WebTransport session draining signals.* (8 returned)
  - `"WebTransport" "draining" site:github.com/w3c/webtransport OR site:bugs.chromium.org OR site:issues.chromium.org` — *Discover specification discussions, standards feedback, and browser bug tracker threads about WebTransport draining.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **3 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 56.4% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 12 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6427766428925952)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6427766428925952)
- [Specification](https://w3c.github.io/webtransport/#dom-webtransport-draining)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/564353368)
