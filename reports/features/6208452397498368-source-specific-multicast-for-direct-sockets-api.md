# Source Specific Multicast for Direct Sockets API

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Adds Source-Specific Multicast (SSM) support to the Direct Sockets API, allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source. Without a source address, joinGroup() uses Any-Source Multicast (ASM), which receives packets from any source sending to the group. SSM is essential to using multicast outside of private networks, simplifying packet routing, and filtering traffic at the network level by source address, which mitigates spoofing and denial-of-service attacks.

### Motivation

RFC 8815 deprecates ASM for inter-domain use due to security vulnerabilities and operational complexity.  Without SSM support, developers building multicast applications in Isolated Web Apps face several problems:  Limited deployment scenarios: Applications are restricted to controlled private networks where all sources are trusted, preventing use cases like internet-wide content distribution or cross-organization IoT systems.  Application-layer filtering overhead: Applications must receive and process all packets sent to a multicast group before validating the source, wasting CPU cycles and bandwidth on potentially malicious traffic.  SSM is the IETF-recommended model for multicast across domains (RFC 4607, RFC 8815) and is supported by many enterprise and ISP networks. Adding SSM support enables more secure multicast communication beyond private network boundaries.

## Ecosystem Status

- **Momentum:** Moderate (+20 points since 2026-11-16; footprint 195 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Shipped in Chrome 158, Source-Specific Multicast (SSM) extends the Direct Sockets UDP API by adding a sourceAddress parameter to multicast group joins in Isolated Web Apps (IWAs). This brings Chromium's socket implementation into compliance with RFC 8815 by replacing vulnerable Any-Source Multicast (ASM) with network-layer filtered multicast, unlocking secure inter-domain media distribution and IoT telemetry. However, it remains entirely confined to Chromium's privileged Isolated Web App architecture with zero adoption across rival browser engines.

### Recommendations
- Actionable Advice: Teams building enterprise, kiosk, or specialized internal tools inside Isolated Web Apps should adopt the sourceAddress option to harden multicast intake against spoofing and reduce CPU processing overhead. For general-audience web deployments, developers must treat this as a non-portable proprietary extension and maintain unicast fallbacks using WebTransport, WebRTC, or standard HTTP streaming.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/461262401) *(issuetracker.google.com)*
  > While Chrome 144 initially introduced basic multicast support via \*\*Any-Source Multicast (ASM)\*\*, ASM receives traffic from any source sending to a multicast group This feature extends \`multicastController.joinGroup()\` to accept a \`sourceAddress\` opt...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/9_85J-eehT8) *(groups.google.com)*
  > \*\*Feature Entry:\*\* \*Source Specific Multicast for Direct Sockets API\* (ChromeStatus Feature \`#6208452397498368\` and Chromium Issue \`#461262401\`)
- [blockcast.network](https://blockcast.network/multicast-to-the-edge.html) *(blockcast.network)*
  > \*\*Milestones:\*\* Dev Trial launched in \*\*Chrome 152\*\*, with official rollout targeted/shipped in \*\*Chrome 158\*\* \*"Multicast to the Browser Across the Open Internet"\* (Blockcast Engineering)
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Develop...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Contact email...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, 01 Dec 2025 12:52:20 -0800 Con...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Chromestatus Fri, 20 Feb 2026 18...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19 Oct 2026 13:57:35 -0700 IWA O...
- [Chrome features](https://niek.github.io/chrome-features) *(niek.github.io · 2026-10-21T00:00:00)*
  > Actual exposure is gated by MulticastController&#x27;s Exposed() clause. &lt;strong&gt;https://chromestatus.com/feature/6208452397498368&lt;/strong&gt; Whether spatial navigation should use cursor inheritance…
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 Oct 2026 08:24:46 -0700 LGTM3 ...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Thu, 15 Oct 2026 07:02:12 -07...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17799.html) *(mail-archive.com)*
  > &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets API&lt;/strong&gt;, · allowing Isolated Web Apps to optionally specify a source address when
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17824.html) *(mail-archive.com)*
  > https://github.com/WICG/&lt;strong&gt;direct-sockets&lt;/strong&gt;/blob/main/docs/multicast-explainer.md#receiving-datagrams-example-&lt;strong&gt;source-specific-multicast&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17832.html) *(mail-archive.com)*
  > leaves. &lt;strong&gt;For SSM, their IPAddress field currently carries &quot;group@source&lt;/strong&gt;&quot; · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct…
- [Chrome 158 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/158?hl=ja) *(chromestatus.com)*
  > &lt;strong&gt;Direct Sockets&lt;/strong&gt; API にソース固有マルチキャスト (&lt;strong&gt;SSM&lt;/strong&gt;) のサポートを追加し、分離された Web アプリケーションがマルチキャスト グループに参加する際に、オプションで送信元アドレスを指定して、その送信元からのみ UDP パケットを受信できるようにします。
- [Multicast support for Direct Sockets API](https://chromestatus.com/feature/5073740211814400) *(chromestatus.com)*
  > We cannot provide a description for this page right now

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready f...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Con...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, 01 Dec 2025 12:52:20...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Chromestatus Fri, 20 F...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19 Oct 2026 13:57:35 -...
- [Chrome features](https://niek.github.io/chrome-features) *(niek.github.io · 2026-10-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Actual exposure is gated by MulticastController&#x27;s Exposed() clause. &lt;strong&gt;https://chromestatus.com/feature/6208452397498368&lt;/strong&gt; Whether spatial navigation should use cursor inheritance…
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 Oct 2026 08:24:46 -0...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Thu, 15 Oct 2026 07...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/6208452397498368" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/direct-sockets" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" API` — *Core feature API query* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"source-specific" OR "any-source" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"Direct Sockets" ("Isolated Web App" OR "Isolated Web Apps") multicast guide OR tutorial` — *Finds developer tutorials, write-ups, and guides for implementing multicast networking in Isolated Web Apps using Direct Sockets.* (8 returned)
  - `"joinGroup" "sourceAddress" ("UDPSocket" OR "Direct Sockets") javascript` — *Discovers practical JavaScript code examples and API usage demonstrating Source-Specific Multicast joinGroup calls with source addresses.* (8 returned)
  - `"Direct Sockets" ("Source Specific Multicast" OR "SSM") "Intent to" site:groups.google.com/a/chromium.org OR site:chromestatus.com` — *Tracks browser vendor implementation status, Intent to Ship/Prototype threads, and feature adoption milestones in Chromium.* (8 returned)
  - `site:github.com/WICG/direct-sockets ("SSM" OR "sourceAddress" OR "multicast")` — *Surfaces specification issues, developer feedback, and technical discussions around SSM support in the WICG Direct Sockets repository.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6208452397498368)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6208452397498368)
- [Specification](https://wicg.github.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/461262401)
