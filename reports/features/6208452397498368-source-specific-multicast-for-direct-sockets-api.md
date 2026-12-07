# Source Specific Multicast for Direct Sockets API

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Adds Source-Specific Multicast (SSM) support to the Direct Sockets API, allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source. Without a source address, joinGroup() uses Any-Source Multicast (ASM), which receives packets from any source sending to the group. SSM is essential to using multicast outside of private networks, simplifying packet routing, and filtering traffic at the network level by source address, which mitigates spoofing and denial-of-service attacks.

### Motivation

RFC 8815 deprecates ASM for inter-domain use due to security vulnerabilities and operational complexity.  Without SSM support, developers building multicast applications in Isolated Web Apps face several problems:  Limited deployment scenarios: Applications are restricted to controlled private networks where all sources are trusted, preventing use cases like internet-wide content distribution or cross-organization IoT systems.  Application-layer filtering overhead: Applications must receive and process all packets sent to a multicast group before validating the source, wasting CPU cycles and bandwidth on potentially malicious traffic.  SSM is the IETF-recommended model for multicast across domains (RFC 4607, RFC 8815) and is supported by many enterprise and ISP networks. Adding SSM support enables more secure multicast communication beyond private network boundaries.

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-09; footprint 175 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Source-Specific Multicast (SSM) for the Direct Sockets API enhances UDP networking by enabling applications to filter multicast traffic directly at the OS network layer by sender IP. Driven by Chromium to align with modern IETF recommendations (RFC 8815), it mitigates denial-of-service and spoofing vectors in low-level web applications. However, because it is restricted to Chrome's Isolated Web App (IWA) architecture, engine consensus outside Chromium is nonexistent.

### Recommendations
- Actionable Advice: Use SSM for Direct Sockets strictly when targeting enterprise or desktop environments using Chrome Isolated Web Apps. Standard web applications should continue utilizing WebRTC or WebTransport for cross-browser real-time networking, feature-detecting \`multicastController\` support before attempting source-filtered multicast joins.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/461262401) *(issuetracker.google.com)*
  > \*\*Source-Specific Multicast (SSM) for the Direct Sockets API\*\* extends the networking capabilities of \*\*Isolated Web Apps (IWAs)\*\* by enabling web applications to filter incoming UDP multicast traffic by sender IP address directly at the network laye...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/9_85J-eehT8) *(groups.google.com)*
  > This aligns the Web Platform with modern IETF standards (RFC 4607, RFC 8815) \*\*Resource:\*\* \*"Source Specific Multicast for Direct Sockets API"\* (Chrome Platform Status Entry & Google Groups Intent)
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Contact email...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Develop...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Mon, 19 Oct 2026 15:48:23 -0700 What'...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 Oct 2026 08:24:46 -0700 LGTM3 ...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17799.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Tue, 20 Oct 2026 06:2...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17744.html) *(mail-archive.com)*
  > Contact emails \[email protected\] ...s-sourceaddress (added in https://github.com/WICG/direct-sockets/pull/81) Summary &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets API&lt;/strong&gt;…
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)*
  > &lt;strong&gt;The Direct Sockets API currently supports Any-Source Multicast (ASM)&lt;/strong&gt;, which receives packets from any source sending to the multicast group.
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)*
  > Reilly Grant \| Software Engineer ...github.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress &gt; &gt; Summary &gt; &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets API&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17832.html) *(mail-archive.com)*
  > &lt;strong&gt;Adds Source-Specific Multicast (SSM) support to the Direct Sockets&lt;/strong&gt; API, allowing Isolated Web Apps to optionally specify a source address
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)*
  > The &lt;strong&gt;Direct Sockets API&lt;/strong&gt; currently supports Any-&lt;strong&gt;Source Multicast&lt;/strong&gt; (ASM), which receives packets from any source sending to the multicast group.
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17824.html) *(mail-archive.com)*
  > https://github.com/WICG/&lt;strong&gt;direct-sockets&lt;/strong&gt;/blob/main/docs/multicast-explainer.md#receiving-datagrams-example-&lt;strong&gt;source-specific-multicast&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 2026 19:43:32 -0700 Con...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready f...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Mon, 19 Oct 2026 15:48:23 -...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 Oct 2026 08:24:46 -0...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17799.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API 'Omar Ramadan' via blink-dev Tue, 20 Oct...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*
- [Multicast: disallow ASM/SSM mixing per group, validate leaveGroup(), handle close by kkroo · Pull Request #86 · WICG/direct-sockets · GitHub](https://github.com/WICG/direct-sockets/pull/86) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/6208452397498368" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/direct-sockets" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" API` — *Core feature API query* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"source-specific" OR "any-source" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Source Specific Multicast for Direct Sockets API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"Direct Sockets API" "Source Specific Multicast" OR "SSM" guide OR tutorial` — *Find developer guides and tutorials explaining how to use Source Specific Multicast in Direct Sockets for Isolated Web Apps.* (8 returned)
  - `"joinGroup" "sourceAddress" "Direct Sockets" OR "MulticastGroupOptions"` — *Discover code examples and API syntax for joining Source Specific Multicast groups in Direct Sockets.* (6 returned)
  - `"Direct Sockets" "Source Specific Multicast" site:chromestatus.com OR site:github.com/WICG` — *Track standardization status, spec updates, and browser implementation progress for SSM in Direct Sockets API.* (8 returned)
  - `"Direct Sockets" "multicast" "Isolated Web Apps" security OR RFC8815` — *Search for developer feedback, security debates, and architectural discussions around SSM in Direct Sockets.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 4 result(s) found — **2 verified relevant**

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
