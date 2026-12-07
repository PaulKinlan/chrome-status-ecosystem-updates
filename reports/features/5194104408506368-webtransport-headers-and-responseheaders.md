# WebTransport headers and responseHeaders

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Adds support for passing custom HTTP request headers via WebTransportOptions and inspecting server response headers through the WebTransport instance. This allows web applications to supply metadata, authentication tokens, and custom parameters during the initial CONNECT handshake and access server-provided headers once the connection is established.

### Motivation

The WebTransport constructor requires support for custom HTTP request headers to address several technical limitations in authentication, routing, and capability negotiation.  Without custom headers, developers must pass authentication tokens in URL query strings, which exposes credentials in server logs and telemetry, or authenticate over an initial data stream, which adds an additional round trip before the connection is usable.  Furthermore, API gateways and reverse proxies typically inspect HTTP headers at the CONNECT layer. Without custom headers, these intermediaries cannot authorize or route WebTransport sessions via existing pipelines, forcing servers to accept connections before verifying credentials.  Finally, applications often need to negotiate capabilities, such as supported video codecs, during connection setup. Providing custom request headers in WebTransportOptions and a readable responseHeaders property on the WebTransport instance allows clients and servers to authenticate, route, and negotiate capabilities during the initial handshake. This eliminates the need for custom stream-level initialization protocols.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-09; footprint 220 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** WebTransport custom request headers and responseHeaders complete a critical architectural missing piece in the WebTransport specification by allowing custom HTTP headers during the initial CONNECT handshake and exposing immutable server response headers. Shipping by default in Chrome 156 with fast-following implementations across Firefox and WebKit, the feature resolves major security and infrastructure challenges around handshake authentication and proxy routing. Ecosystem perception is strongly enthusiastic as it brings WebTransport authorization practices in line with established HTTP standards.

### Recommendations
- Actionable Advice: Web development teams should migrate WebTransport authentication logic from URL parameters or stream-level handshakes to standard request headers in the WebTransport options bag. Teams should feature-detect responseHeaders on the transport instance and ensure backend servers validate CONNECT headers before accepting sessions.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X" (0 points, 0 comments).

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X](https://x.com/ChromiumDev/status/2105325011116646507) — *by @ChromiumDev, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Chrome for Developers в X: „Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh“ / X](https://x.com/ChromiumDev/status/2105325011116646507?lang=bg) — *by @ChromiumDev, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/webtransport-headers-and-responseheaders) *(chrome-platform-showcase.com)*
  > Before this feature shipped, WebTransport connections initiated via an HTTP/3 extended \`CONNECT\` handshake had no API mechanism to attach custom headers \*\*Latency & Half-Trusted Connections:\*\* Alternatively, apps connected anonymously and sent creden...
- [\[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17342.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Chromestatus Wed, 02 Sep 2026 07:28:08 -0700 Contact emails \[email&#160;pr...
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > The &lt;strong&gt;responseHeaders&lt;/strong&gt; property on the &lt;strong&gt;WebTransport&lt;/strong&gt; object instance allows you to inspect the HTTP response headers that are sent by the…
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta) *(developer.chrome.com · 2026-09-16T00:00:00)*
  > Adds support for passing custom HTTP request &lt;strong&gt;headers&lt;/strong&gt; using WebTransportOptions and inspecting server response headers through the…
- [Re: \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17475.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;WebTransport heade&lt;/strong&gt;… There&#x27;s an existing issue for WebTransport as a whole here: &gt;&gt;&gt; https://github.com/mozilla/standards-positions/issues/167 &gt;&gt;&gt; &gt;&gt;&gt;…
- [Chrome 156 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/156?hl=ja) *(chromestatus.com)*
  > WebTransportOptions を介して&lt;strong&gt;カスタム HTTP リクエスト ヘッダーを渡す機能と、WebTransport インスタンスを介してサーバー応答ヘッダーを検査する機能を追加&lt;/strong&gt;しました。
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > Adds support for &lt;strong&gt;passing custom HTTP request headers using WebTransportOptions and inspecting server response headers through the&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17435.html) *(mail-archive.com)*
  > Because it is part of interop 2026 &lt;https://web.dev/blog/interop-2026#the\_&lt;strong&gt;webtransport&lt;/strong&gt;\_api&gt;, we are going to &lt;strong&gt;shipping&lt;/strong&gt; a lot of WebTransport features…
- [Firefox 160 ships a breaking change to WebTransport · Azeem Hassni](https://azeemhassni.com/blog/wire-firefox-160-webtransport-breaking-change) *(azeemhassni.com · 2026-11-09T21:47:57)*
  > &lt;strong&gt;const transport = new WebTransport&lt;/strong&gt;(url, { headers: { Authorization: &#x27;Bearer ...&#x27; }, datagramsReadableType: &#x27;bytes&#x27;, });

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17342.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5194104408506368`)*
  > \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Chromestatus Wed, 02 Sep 2026 07:28:08 -0700 Contact emails \[ema...
- [FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31031) *(github.com)* *(Cites: `https://chromestatus.com/feature/5194104408506368`)*
  > FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or ...

## 📚 Platform Documentation & Specifications

- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport: responseHeaders property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/responseHeaders) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/responseheaders/index.md?plain=1) *(github.com)*
- [FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31031) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [\[WebTransport\] Add headers and responseHeaders support by aran · Pull Request #61874 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/61874) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [2081470 - Implement the headers option of the WebTransport constructor](https://bugzilla.mozilla.org/show_bug.cgi?id=2081470) *(bugzilla.mozilla.org)*
- [Headers - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Headers) *(developer.mozilla.org)*
- [webtransport/explainer.md at main · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/blob/main/explainer.md) *(github.com)*
- [Do we want to allow web developers to add headers of the CONNECT request? · Issue #263 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/263) *(github.com)*
- [Exposing headers of the CONNECT response · Issue #264 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/264) *(github.com)*
- [Support for reading http status code of WebTransport connect requests · Issue #777 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/777) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 11 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5194104408506368" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport headers and responseHeaders" API` — *Core feature API query* (8 returned)
  - `"WebTransport headers and responseHeaders" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"server-provided" OR "stream-level" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport headers and responseHeaders" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport headers and responseHeaders" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportOptions" "headers" OR "responseHeaders" tutorial OR guide` — *Searches for developer guides and tutorials explaining how to send custom request headers and read response headers with WebTransport.* (8 returned)
  - `"new WebTransport" headers "responseHeaders" code example` — *Finds JavaScript code snippets demonstrating WebTransport constructor options with custom headers.* (8 returned)
  - `"WebTransport" headers site:chromestatus.com OR "Intent to Ship" OR site:mozilla.org` — *Tracks browser vendor implementation status, intent to ship, and standard adoption of WebTransport headers.* (8 returned)
  - `"WebTransport" authentication headers site:github.com/w3c/webtransport OR site:stackoverflow.com` — *Discovers developer discussions, GitHub issues, and questions regarding WebTransport CONNECT handshake header authentication.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **2 verified relevant**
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
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5194104408506368)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5194104408506368)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-headers)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/551850821)
