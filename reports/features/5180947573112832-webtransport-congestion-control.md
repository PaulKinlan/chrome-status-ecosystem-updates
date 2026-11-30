# WebTransport congestion control

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the congestionControl constructor option and read-only attribute to WebTransport. Applications can request "default", "throughput", or "low-latency" behavior, allowing the user agent to select suitable congestion-control behavior for each session.

### Motivation

WebTransport applications have different performance requirements. Interactive applications prioritize low latency, while bulk transfers prioritize throughput. This hint lets applications express that preference without selecting or controlling a specific congestion-control algorithm.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-11-02; footprint 320 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** WebTransport congestion control standardizes a high-level \`congestionControl\` hint (\`'default'\`, \`'throughput'\`, or \`'low-latency'\`) on the \`WebTransport\` constructor and instance, shipping by default in Chrome 159. While Chromium maps non-default hints to BBRv2 under the hood, the W3C specification treats these options as non-binding hints that safely fall back to \`'default'\` on platforms without custom algorithms. Ecosystem perception is strong among real-time media, streaming, and telemetry developers, even though full underlying network algorithm selection currently varies across browser engines.

### Recommendations
- Actionable Advice: Web development teams building latency-sensitive or bulk data applications can safely set \`congestionControl: 'low-latency'\` or \`'throughput'\` in production today as a progressive hint. Because standard-compliant engines automatically fall back to \`'default'\` when custom congestion tunings are unavailable, adopting the option introduces no runtime risk or cross-browser errors.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebTransport congestion control option and attribute](https://github.com/WebKit/standards-positions/issues/734) [open]
- **Mozilla:** [WebTransport congestion control option and attribute](https://github.com/mozilla/standards-positions/issues/1472) [open]

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%
- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5180947573112832/activity) *(chromestatus.com)*
  > This feature allows applications to specify a high-level preference hint to the user agent's network stack regarding how data transmission should be optimized over QUIC/HTTP/3 \*\*Interoperability Signal:\*\* Firefox implemented support for the property ...
- [webadb.online](https://webadb.online/blog/2026/11/22/2026-11-22-chrome-159-ships-the-webtransport-stack-that-adb-over-network-needs) *(webadb.online)*
  > \*\*\`"throughput"\`\*\*: Tunes congestion control to maximize overall data volume/bandwidth over time (ideal for large file transfers or bulk asset downloads) \*\*\`"low-latency"\`\*\*: Tunes congestion control to minimize latency and bufferbloat (ideal for rea...
- [videosdk.live](https://www.videosdk.live/developer-hub/webtransport/what-is-webtransport) *(videosdk.live)*
  > \*\*Real-Time & Streaming Communities (VideoSDK, W3C Issue Discussions):\*\* Video and real-time networking developers welcomed the standardized API Developers note that being able to express \`"low-latency"\` intent natively bridges a major gap for WebTra...
- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[email&#160;protected\] Explainer...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/26 6:45 p.m., Chromestatus wrot...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17785.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 13:01:09 -0700 Thank you all. I’ve ...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17784.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Dan Clark' via blink-dev Mon, 19 Oct 2026 11:44:45 -0700 LGTM2 On Monday, October 1...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we update the positions of other br...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17750.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 15 Oct 2026 11:41:47 -0700 Thanks, the existing...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm concerned that shipping this is pre...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17888.html) *(mail-archive.com)*
  > \*Explainer\* https://github.com/w3c/webtransport/blob/main/explainer.md \*Specification\* https://www.w3.org/TR/webtransport/#dom-webtransportoptions-congestioncontrol \*Summary\* &lt;strong&gt;Adds the congestionControl constructor option and read-only attribu...
- [How to Implement WebTransport API using JS?](https://www.videosdk.live/developer-hub/webtransport/webtransport-api) *(videosdk.live)*
  > When creating streams, developers can pass a congestion control hint requesting either throughput-oriented or low-latency behavior. Low-latency mode tells the stack to prioritize timely delivery over maximizing bandwidth, which suits interactive traf...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17857.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Adoption plan\* &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; Adoption is expected to happen organically through existing &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; WebTransport applications ...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17846.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Adoption plan\* &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; Adoption is expected to happen organically through existing &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; WebTransport applications ...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17804.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Adoption plan\* &gt;&gt;&gt;&gt;&gt;&gt;&gt; Adoption is expected to happen organically through existing &gt;&gt;&gt;&gt;&gt;&gt;&gt; WebTransport applications and documentation.
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17847.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Adoption plan\* &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; Adoption is expected to happen organically through existing &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; WebTranspo...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17790.html) *(mail-archive.com)*
  > diagnose connection behavior &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Will this feature be supported on all six Blink platforms (Windows, &gt;&gt;&gt;&gt;&gt;&gt; Mac, Linux, ChromeOS, Android, and Android WebView)?\* &gt;&gt;&gt;&gt;&gt;&gt...
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com · 2026-11-18T14:54:22)*
  > The Chrome 159 beta adds several features from the WebTransport specification, so it is the biggest area of change. Congestion control option: &lt;strong&gt;you can request &quot;default&quot;, &quot;throughput&quot; or &quot;low-latency&quot; behaviour pe...
- [WebTransport congestion control — Chrome 159 — gendn](https://gendn.dev/v159/webtransport-congestion-control) *(gendn.dev)*
  > WebTransport congestion control — Chrome 159 — gendn &larr; Chrome 159 reference &middot; All APIs v159 &middot; network &middot; covered on mdn WebTransport congestion control Adds the congestionControl constructor option on WebTransportOptions and ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/26 6:45 p.m., Chromes...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17785.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 13:01:09 -0700 Thank you ...
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com · 2026-10-21T17:43:58)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17784.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Dan Clark' via blink-dev Mon, 19 Oct 2026 11:44:45 -0700 LGTM2 On Monday,...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we update the positions o...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17750.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 15 Oct 2026 11:41:47 -0700 Thanks, th...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm concerned that shipping t...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17888.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > \*Explainer\* https://github.com/w3c/webtransport/blob/main/explainer.md \*Specification\* https://www.w3.org/TR/webtransport/#dom-webtransportoptions-congestioncontrol \*Summary\* &lt;strong&gt;Adds the congestionControl constructor option and read-on...

## 📚 Platform Documentation & Specifications

- [WebTransport congestion control option and attribute · Issue #1472 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1472) *(github.com)*
- [WebTransport: congestionControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/congestionControl) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/webtransport/issues/365) *(github.com)*
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [content/files/en-us/web/api/webtransport/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/index.md?plain=1) *(github.com)*
- [feat(web-client): ask the browser for the low-latency WebTransport congestion controller by Bluebugs · Pull Request #169 · mountain-reverie/ghostframe · GitHub](https://github.com/mountain-reverie/ghostframe/pull/169) *(github.com)*
- [WebTransport: congestionControl プロパティを新規翻訳 by mfuji09 · Pull Request #40287 · mdn/translated-content · GitHub](https://github.com/mdn/translated-content/pull/40287) *(github.com)*
- [WebTransport API by hamishwillee · Pull Request #26529 · mdn/content · GitHub](https://github.com/mdn/content/pull/26529) *(github.com)*
- [fix(js): type-check against TypeScript 7.1's WebTransport types by kixelated · Pull Request #6625 · moq-dev/moq · GitHub](https://github.com/moq-dev/moq/pull/6625) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 12 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5180947573112832" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport congestion control" API` — *Core feature API query* (8 returned)
  - `"WebTransport congestion control" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"read-only" OR "low-latency" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport congestion control" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport congestion control" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"WebTransport" "congestionControl" tutorial OR guide "low-latency"` — *Find developer guides and tutorials explaining how to use WebTransport congestion control options.* (8 returned)
  - `"new WebTransport" "congestionControl" "throughput" OR "low-latency"` — *Discover practical JavaScript code examples showing WebTransport constructor options with congestionControl.* (8 returned)
  - `"WebTransport" "congestionControl" "Intent to Ship" OR "Chromium" OR status` — *Track browser vendor support, Intent to Ship announcements, and implementation status for WebTransport congestion hints.* (8 returned)
  - `"WebTransport" "congestionControl" site:github.com OR site:news.ycombinator.com OR site:reddit.com` — *Locate community discussions, GitHub issues, and developer feedback regarding WebTransport congestion control hints.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 56.4% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5180947573112832)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5180947573112832)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-congestioncontrol)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/501268547)
