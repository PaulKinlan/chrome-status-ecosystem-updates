# WebTransport reliability attributes

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Adds the WebTransport.reliability instance attribute and static WebTransport.supportsReliableOnly attribute. These APIs indicate whether the user agent supports WebTransport over exclusively reliable connections and whether an established session supports unreliable transport such as datagrams.  In Chromium, reliability initially returns "pending" and changes to "supports-unreliable" after an HTTP/3 WebTransport connection is established.  Since Chromium does not currently support HTTP/2 fallback,  WebTransport.supportsReliableOnly returns false; any successfully established session uses HTTP/3 and supports unreliable datagrams.

### Motivation

WebTransport may operate over connections with different reliability capabilities. Applications such as games, interactive media, and real-time collaboration tools need to know whether unreliable datagrams are available before selecting their transport strategy.  WebTransport.supportsReliableOnly  reports whether the user agent supports WebTransport over exclusively reliable connections. The per-session reliability attribute is "pending" while connecting and becomes "reliable-only" or  "supports-unreliable" once the transport is known.  Chromium currently implements WebTransport over HTTP/3 with unreliable datagram support, so established sessions report "supports-unreliable" and  supportsReliableOnly  returns false.

## Ecosystem Status

- **Momentum:** Quiet (-10 points since 2026-11-16; footprint 150 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Standardized in the W3C WebTransport specification and enabled by default in Chromium 158, the WebTransport.reliability instance attribute and static WebTransport.supportsReliableOnly property provide explicit capability introspection for unreliable datagrams versus reliable-only transports. Because Chromium implements WebTransport exclusively over HTTP/3 without an HTTP/2 fallback, supportsReliableOnly returns false, and connected sessions resolve from pending to supports-unreliable. This additive surface eliminates transport ambiguity and strengthens baseline feature detection across the web platform.

### Recommendations
- Actionable Advice: Adopt transport.reliability after awaiting transport.ready to conditionally branch between datagram streams and reliable streams, while querying WebTransport.supportsReliableOnly before connection attempts to anticipate fallback requirements. Maintain a WebSocket or WebRTC fallback strategy for environments where HTTP/3 UDP traffic remains filtered.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromium.org](https://issues.chromium.org/545636884) *(issues.chromium.org)*
  > The property transitions from \`"pending"\` before the \`transport.ready\` promise settles In Chromium-based browsers (Chrome, Edge), \`supportsReliableOnly\` currently returns \`false\` because Chromium only implements WebTransport over HTTP/3 and lacks HTT...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LICroph4k24/m/1nkIrQ1eAQAJ) *(groups.google.com)*
  > The property transitions from \`"pending"\` before the \`transport.ready\` promise settles \*\*Low Activation Risk:\*\* Considered a clean, additive API that doesn't break backward compatibility or require server-side protocol alterations
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Sources:\*\* \*Chrome 158 Release Notes\* & \*Microsoft Edge 158 Web Platform Release Notes\* The release notes clarify that while the static \`supportsReliableOnly\` is exposed on the global object, Chromium-based engines return \`false\` today because Chro...
- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)*
  > The attributes &lt;strong&gt;report whether an implementation or session supports exclusively reliable&lt;/strong&gt; or &lt;strong&gt;unreliable WebTransport&lt;/strong&gt;, which is already observable through the available WebTransport APIs.
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17711.html) *(mail-archive.com)*
  > It does not introduce a new &gt;&gt; &lt;strong&gt;API&lt;/strong&gt; design or Chromium-specific extension &gt;&gt; &gt;&gt; \*TAG review status\* &gt;&gt; Not applicable &gt;&gt; &gt;&gt; \*Goals for experimentation\* &gt;&gt; None &gt;&gt; &gt;&gt; \*Risks\* &gt;&g...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)*
  > These APIs indicate whether the user agent supports &lt;strong&gt;WebTransport&lt;/strong&gt; over exclusively &lt;strong&gt;reliable&lt;/strong&gt; connections and whether an established session supports unreliable transport such as datagrams.
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)*
  > &lt;strong&gt;WebTransport.supportsReliableOnly reports whether the user agent supports&lt;/strong&gt; &lt;strong&gt;WebTransport over exclusively reliable connections&lt;/strong&gt;. The per-session
- [WebTransport API: reliability \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/mdn-api_webtransport_reliability) *(caniuse.com)*
  > Firefox: ✓ &lt;strong&gt;114 - 147: Supported&lt;/strong&gt; · ✓ 148: Supported · ✓ 149 - 151: Supported · &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700 Contact emails \[ema...

## 📚 Platform Documentation & Specifications

- [WebTransport: supportsReliableOnly static property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/supportsReliableOnly_static) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/supportsreliableonly_static/index.md?plain=1) *(github.com)*
- [WebTransport: reliability property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/reliability) *(developer.mozilla.org)*
- [Weekly hardening: v158 coverage (::highlight(\*), WebTransport reliability) + MDN-shape upgrades by PaulKinlan · Pull Request #18 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/18) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 12 planned queries — **12 verified relevant**
  - `"chromestatus.com/feature/5094058497277952" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport reliability attributes" API` — *Core feature API query* (8 returned)
  - `"WebTransport reliability attributes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.reliability" OR "webtransport.supportsreliableonly" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport reliability attributes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport reliability attributes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "reliability" OR "supportsReliableOnly" tutorial OR guide` — *Find developer tutorials, blog posts, and practical guides explaining how to check WebTransport reliability modes and fallback strategies.* (8 returned)
  - `"WebTransport.supportsReliableOnly" OR "WebTransport.reliability" "supports-unreliable"` — *Search for exact JavaScript code samples and WebIDL definitions using WebTransport reliability attributes.* (8 returned)
  - `"WebTransport" "supportsReliableOnly" OR "reliability" site:chromestatus.com OR site:caniuse.com` — *Track browser vendor implementation status, Intent to Ship threads, and browser support matrix for WebTransport reliability attributes.* (8 returned)
  - `"WebTransport" "reliability" OR "supportsReliableOnly" site:github.com/w3c/webtransport` — *Discover spec discussions, design decisions, and developer feedback around WebTransport transport modes and HTTP/2 fallback.* (7 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5094058497277952)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5094058497277952)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransport-reliability)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/545636884)
