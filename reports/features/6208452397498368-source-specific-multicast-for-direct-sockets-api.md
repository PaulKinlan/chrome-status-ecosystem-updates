# Source Specific Multicast for Direct Sockets API

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Adds Source-Specific Multicast (SSM) support to the Direct Sockets API, allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source. Without a source address, joinGroup() uses Any-Source Multicast (ASM), which receives packets from any source sending to the group. SSM is essential to using multicast outside of private networks, simplifying packet routing, and filtering traffic at the network level by source address, which mitigates spoofing and denial-of-service attacks.

### Motivation

RFC 8815 deprecates ASM for inter-domain use due to security vulnerabilities and operational complexity.  Without SSM support, developers building multicast applications in Isolated Web Apps face several problems:  Limited deployment scenarios: Applications are restricted to controlled private networks where all sources are trusted, preventing use cases like internet-wide content distribution or cross-organization IoT systems.  Application-layer filtering overhead: Applications must receive and process all packets sent to a multicast group before validating the source, wasting CPU cycles and bandwidth on potentially malicious traffic.  SSM is the IETF-recommended model for multicast across domains (RFC 4607, RFC 8815) and is supported by many enterprise and ISP networks. Adding SSM support enables more secure multicast communication beyond private network boundaries.

## Ecosystem Status

- **Momentum:** Emerging (+10 points since 2026-11-02; footprint 205 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Source-Specific Multicast (SSM) extends Chromium's Direct Sockets API for Isolated Web Apps (IWAs), bringing browser-level UDP multicast into alignment with IETF RFC 8815 security recommendations by filtering incoming traffic at the network layer. While Google actively advances the feature to replace legacy Chrome Apps networking interfaces, Mozilla and WebKit maintain strong security reservations regarding raw socket access. Consequently, SSM operates as an enterprise-grade desktop capability rather than a universal cross-browser web standard.

### Recommendations
- Actionable Advice: Teams building standard web applications should continue leveraging WebRTC, WebSockets, or WebTransport for real-time networking. For enterprise desktop tools targeting Chrome OS or managed desktop IWAs, developers can adopt SSM by feature-testing the \`sourceAddress\` option on the socket's multicast controller.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/docs/iwa/direct-sockets) *(developer.chrome.com)*
  > The \*\*Source Specific Multicast (SSM) for Direct Sockets API\*\* extends the Direct Sockets API in Isolated Web Apps (IWAs) \*\*Google (Chromium)\*\*: Strong push to support native-like networking inside Isolated Web Apps (IWAs)
- [gendn.dev](https://gendn.dev/v158/source-specific-multicast-for-direct-sockets-api) *(gendn.dev)*
  > With SSM support, developers can supply an optional \`sourceAddress\` parameter in \`joinGroup()\` and \`leaveGroup()\`, subscribing strictly to multicast streams originating from an explicitly specified unicast source address \*\*Summary\*\*: Google introduce...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/9_85J-eehT8) *(groups.google.com)*
  > \*\*Source / Document\*\*: \*Chrome Platform Status & Intent to Prototype\* \*\*RFC Compliance\*\*: IETF's \*\*RFC 8815\*\* deprecated ASM for inter-domain network use due to security risks and operational complexity
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v152/source-specific-multicast-for-direct-sockets-api) *(chrome-platform-showcase.com)*
  > \*\*Summary\*\*: Google introduced this feature to modernize browser-level networking for desktop Isolated Web Apps (Chromium 152+ Dev Trial, shipping around Chrome 158/160)
- [reddit.com](https://www.reddit.com/r/javascript/comments/1e7vmw9/direct_sockets_api_for_the_web_platform) *(reddit.com)*
  > \*\*Sources\*\*: \*Hacker News, Reddit (\`r/javascript\`), Mozilla Standards Positions\* \*\*Developer Sentiment\*\*: Developers building enterprise web tools, P2P protocols, and media platforms welcome UDP/SSM support as a replacement for deprecated Chrome Apps...
- [chromestatus.com](https://chromestatus.com/feature/5168654087094272) *(chromestatus.com)*
  > \*\*Developer Sentiment\*\*: Developers building enterprise web tools, P2P protocols, and media platforms welcome UDP/SSM support as a replacement for deprecated Chrome Apps APIs (\`chrome.sockets\`)
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Contact email...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, 01 Dec 2025 12:52:20 -0800 Con...
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Develop...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19 Oct 2026 13:57:35 -0700 IWA O...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Chromestatus Fri, 20 Feb 2026 18...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Mon, 19 Oct 2026 15:48:23 -0700 What'...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 Oct 2026 08:24:46 -0700 LGTM3 ...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Thu, 15 Oct 2026 07:02:12 -07...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17799.html) *(mail-archive.com)*
  > &gt;&gt; Reilly Grant \| Software Engineer ... (SSM) support to the Direct Sockets API, &gt;&gt;&gt; &lt;strong&gt;allowing Isolated Web Apps to optionally specify a source address when &gt;&gt;&gt; joining multicast groups to receive UDP packets only from ...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17832.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; Reilly Grant \| Software Engineer ... support to the Direct Sockets &gt;&gt;&gt;&gt;&gt; API, &lt;strong&gt;allowing Isolated Web Apps to optionally specify a source address &gt;&gt;&gt;&gt;&gt; when &gt;&gt;&gt;&gt;&gt; joining multicast g...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17824.html) *(mail-archive.com)*
  > &gt;&gt;&gt; Reilly Grant \| Software Engineer ... (SSM) support to the Direct Sockets API, &gt;&gt;&gt;&gt; &lt;strong&gt;allowing Isolated Web Apps to optionally specify a source address when &gt;&gt;&gt;&gt; joining multicast groups to receive UDP packet...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > Adds Source-Specific Multicast (SSM) support to the Direct Sockets API, &lt;strong&gt;allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Con...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, 01 Dec 2025 12:52:20...
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready f...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19 Oct 2026 13:57:35 -...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Chromestatus Fri, 20 F...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Mon, 19 Oct 2026 15:48:23 -...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 Oct 2026 08:24:46 -0...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Thu, 15 Oct 2026 07...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 50 result(s) found across 12 planned queries — **12 verified relevant**
  - `"chromestatus.com/feature/6208452397498368" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/direct-sockets" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" API` — *Core feature API query* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"source-specific" OR "any-source" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"Direct Sockets API" ("multicast" OR "SSM") "Isolated Web Apps"` — *Finds developer articles and guides on using multicast with the Direct Sockets API in Isolated Web Apps.* (8 returned)
  - `"UDPSocket" "joinGroup" "sourceAddress"` — *Discovers JavaScript code examples and API syntax for joining Source-Specific Multicast groups.* (8 returned)
  - `"Source Specific Multicast" "Direct Sockets" site:chromestatus.com OR "Intent to"` — *Tracks Chrome intent to prototype/ship announcements and web platform feature status for SSM.* (2 returned)
  - `site:github.com/WICG/direct-sockets ("multicast" OR "sourceAddress" OR "SSM")` — *Searches WICG GitHub issues and spec discussions regarding SSM implementation, security, and RFC alignment.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 6 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6208452397498368)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6208452397498368)
- [Specification](https://wicg.github.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/461262401)
