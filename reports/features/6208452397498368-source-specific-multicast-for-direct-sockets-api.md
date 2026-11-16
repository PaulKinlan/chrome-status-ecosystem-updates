# Source Specific Multicast for Direct Sockets API

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Adds Source-Specific Multicast (SSM) support to the Direct Sockets API, allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source. Without a source address, joinGroup() uses Any-Source Multicast (ASM), which receives packets from any source sending to the group. SSM is essential to using multicast outside of private networks, simplifying packet routing, and filtering traffic at the network level by source address, which mitigates spoofing and denial-of-service attacks.

### Motivation

RFC 8815 deprecates ASM for inter-domain use due to security vulnerabilities and operational complexity.  Without SSM support, developers building multicast applications in Isolated Web Apps face several problems:  Limited deployment scenarios: Applications are restricted to controlled private networks where all sources are trusted, preventing use cases like internet-wide content distribution or cross-organization IoT systems.  Application-layer filtering overhead: Applications must receive and process all packets sent to a multicast group before validating the source, wasting CPU cycles and bandwidth on potentially malicious traffic.  SSM is the IETF-recommended model for multicast across domains (RFC 4607, RFC 8815) and is supported by many enterprise and ISP networks. Adding SSM support enables more secure multicast communication beyond private network boundaries.

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-10-26; footprint 175 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Source-Specific Multicast (SSM) brings IETF-aligned networking capabilities to the Direct Sockets API, permitting Isolated Web Apps to filter UDP multicast traffic by source address. By mitigating the denial-of-service and spoofing vulnerabilities inherent in Any-Source Multicast, this update enables secure inter-domain use cases like live media broadcasting, enterprise IoT telemetry, and financial data feeds. However, because the feature is strictly gated behind Isolated Web Apps, its footprint is constrained to high-trust enterprise and Chrome OS application environments.

### Recommendations
- Actionable Advice: Teams building general public web applications should continue using standard web protocols like WebTransport, WebRTC, or WebSockets. Developers targeting enterprise Chrome OS environments or managed Isolated Web Apps should migrate existing multicast implementations from Any-Source Multicast to SSM by passing a sourceAddress parameter to improve network efficiency and security.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/docs/iwa/direct-sockets) *(developer.chrome.com)*
  > \*\*Source-Specific Multicast (SSM)\*\* for the \*\*Direct Sockets API\*\* extends web networking capabilities within \*\*Isolated Web Apps (IWAs)\*\* \*\*Security Requirements:\*\* Access to Direct Sockets multicast is strictly restricted to \*\*Isolated Web Apps (IW...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Contact email...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, 01 Dec 2025 12:52:20 -0800 Con...
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Developer Test...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Chromestatus Fri, 20 Feb 2026 18...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19 Oct 2026 13:57:35 -0700 IWA O...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Thu, 15 Oct 2026 07:02:12 -07...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17832.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chris Harrelson Wed, 21 Oct 2026 09:38:01 -0700 LG...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17824.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Wed, 21 Oct 2026 08:37:12 -0700 Thank...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17799.html) *(mail-archive.com)*
  > &gt;&gt; Reilly Grant \| Software Engineer ...hub.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets API&lt;/strong&gt;, &gt;...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)*
  > Reilly Grant \| Software Engineer ... (SSM) support to the Direct Sockets API, &lt;strong&gt;allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source&lt;/strong&gt;....
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Availability expectation\* &gt;&gt; Available only to Isolated Web Apps, on platforms where IWAs are &gt;&gt; supported (currently ChromeOS): IWAs installed by an admin or in developer &gt;&gt; mode, and user-installed IWAs that Chr...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets API&lt;/strong&gt;, allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source.
- [Multicast support for Direct Sockets API](https://chromestatus.com/feature/5073740211814400) *(chromestatus.com)*
  > We cannot provide a description for this page right now

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Con...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, 01 Dec 2025 12:52:20...
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Deve...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Chromestatus Fri, 20 F...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19 Oct 2026 13:57:35 -...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Thu, 15 Oct 2026 07...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17832.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chris Harrelson Wed, 21 Oct 2026 09:38:0...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17824.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Wed, 21 Oct 2026 08:37:12 -...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17799.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > &gt;&gt; Reilly Grant \| Software Engineer ...hub.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets API&lt;/str...

## 📚 Platform Documentation & Specifications

- [Add Source-Specific Multicast (SSM) Support · Issue #80 · WICG/direct-sockets · GitHub](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*
- [Multicast: disallow ASM/SSM mixing per group, validate leaveGroup(), handle close by kkroo · Pull Request #86 · WICG/direct-sockets · GitHub](https://github.com/WICG/direct-sockets/pull/86) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 48 result(s) found across 12 planned queries — **15 verified relevant**
  - `"chromestatus.com/feature/6208452397498368" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/direct-sockets" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" API` — *Core feature API query* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"source-specific" OR "any-source" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (2 returned)
  - `"Direct Sockets" "Source Specific Multicast" OR "sourceAddress" explainer OR guide` — *Finds developer explainers, blogs, and guides for implementing Source Specific Multicast in Direct Sockets.* (8 returned)
  - `"Direct Sockets" "MulticastGroupOptions" OR "joinGroup" "sourceAddress"` — *Locates precise WebIDL syntax, API options, and code samples for joining multicast groups with a source address.* (6 returned)
  - `"Direct Sockets" "multicast" site:chromestatus.com OR "Intent to Ship" OR "Intent to Experiment"` — *Discovers web platform adoption metadata, browser vendor intents, and Chrome tracking for Direct Sockets SSM.* (4 returned)
  - `"Direct Sockets" multicast RFC 8815 OR "Source-Specific Multicast" feedback OR consensus` — *Searches for standards discussions, security evaluation, and developer feedback around SSM in Isolated Web Apps.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *found 2 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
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
