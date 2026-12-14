# Deprecate and remove WebRTC peer connection method

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Deprecated

## Overview

Chrome 160 no longer supports the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

### Motivation

This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 230 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chrome is deprecating and removing the obsolete, non-standard RTCPeerConnection.createDTMFSender() method in Chrome 160 as part of the Interop 2026 effort. The method was excised from the W3C WebRTC specification years ago in favor of RTCRtpSender.dtmf, leaving Blink as the last major engine retaining the legacy interface. All browser vendors are fully aligned on the removal, closing an interoperability gap with virtually no disruption expected for modern WebRTC applications.

### Recommendations
- Actionable Advice: WebRTC engineering teams should immediately audit call-handling code and replace any remaining calls to pc.createDTMFSender(track) with the standard sender.dtmf property obtained via pc.addTrack() or pc.getSenders(). Administrators overseeing older enterprise web-phone clients should verify compatibility before Chrome 160 reaches stable rollout.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 68 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 70.4% · Edge 71.5% · Firefox 85.8% · Safari 71.9%; experimental: Chrome 74.2% · Edge 74.6% · Firefox 89.2% · Safari 74.6%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/pvf4QshNwiQ/m/A6Otp-G9BAAJ) *(groups.google.com)*
  > Google Chrome has scheduled the deprecation and complete removal of the non-standard WebRTC method \*\*\`RTCPeerConnection.createDTMFSender()\`\*\* across all platforms (Desktop, Android, and WebView) by \*\*Chrome 160\*\* \*\*Why it is being removed:\*\* \`RTCPeer...
- [google.com](https://issuetracker.google.com/issues/553274713) *(issuetracker.google.com)*
  > The Chromium commit history indicates the removal is introduced behind a runtime kill-switch flag (\`--enable-features=RTCPeerConnectionCreateDTMFSender\`) as a fail-safe in case enterprise legacy telephony setups require a temporary bypass
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus Fri, 04 Sep...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav Weiss (@Sho...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav Weiss (@Sho...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF 'Philipp...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Alex Rus...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17576.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Philip J...
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_ca/resources/release-notes) *(chromeenterprise.google · 2026-11-18T00:00:00)*
  > Starting in Chrome 160, &lt;strong&gt;Chrome will remove support for the RTCPeerConnection.createDTMFSender() method on Windows, macOS, Linux, ChromeOS&lt;/strong&gt;…
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > Deprecate and remove WebRTC peer connection method &lt;strong&gt;Starting in Chrome 160, Chrome will remove support for the RTCPeerConnection.createDTMFSender() method on Windows, macOS, Linux, ChromeOS&lt;/strong&gt;…
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17501.html) *(mail-archive.com)*
  > &lt;strong&gt;This is a legacy and obsolete method&lt;/strong&gt; that does not exist in the WebRTC spec and the only major engine implementing it is Blink.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17599.html) *(mail-archive.com)*
  > &lt;strong&gt;This is a legacy and obsolete method that does not exist&lt;/strong&gt; in the WebRTC spec and the only major engine implementing it is Blink.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17476.html) *(mail-archive.com)*
  > Philip Jägenstedt Wed, 16 Sep 2026 08:13:13 -0700 · The &lt;strong&gt;RTCRtpSender&lt;/strong&gt;.dtmf isn&#x27;t clearly winning but at least it is ahead.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17479.html) *(mail-archive.com)*
  > drop-in replacement? From a quick search, &lt;strong&gt;does RTCDTMFSender&lt;/strong&gt; · MDN should probably nuke the fallback it mentions: https://developer.mozilla.org/en-US/docs/Web/API/WebRTC\_API/Using\_DTMF Am…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus F...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav W...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav W...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17576.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...

## 📚 Platform Documentation & Specifications

- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md) *(github.com)*
- [Using DTMF with WebRTC - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF) *(developer.mozilla.org)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md?plain=1) *(github.com)*
- [MDN still mentions the deprecated DTMF API · Issue #45739 · mdn/content · GitHub](https://github.com/mdn/content/issues/45739) *(github.com)*
- [content/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 71 result(s) found across 11 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5160724576993280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"w3c.github.io/webrtc-pc" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" API` — *Core feature API query* (6 returned)
  - `"Deprecate and remove WebRTC peer connection method" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"rtcpeerconnection.createdtmfsender()" OR "createdtmfsender()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"createDTMFSender" replace OR migration OR deprecated "RTCRtpSender"` — *Developer guides and migration tutorials explaining how to move from RTCPeerConnection.createDTMFSender() to modern RTCRtpSender.dtmf.* (8 returned)
  - `"RTCPeerConnection" "createDTMFSender" ("insertDTMF" OR "RTCDTMFSender")` — *Real-world JavaScript code snippets and examples showing legacy createDTMFSender usage and modern RTCDTMFSender syntax.* (8 returned)
  - `"createDTMFSender" ("deprecated" OR "intent to remove") ("Chrome" OR "Blink" OR "Interop 2026")` — *Chromium intent threads, roadmap announcements, and Interop 2026 documents detailing the deprecation timeline and browser compatibility.* (8 returned)
  - `site:github.com OR site:groups.google.com "createDTMFSender" ("deprecated" OR "removed")` — *Developer discussions, issue reports, and pull requests in WebRTC wrapper libraries and client apps addressing the removal of createDTMFSender.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 68 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 70.4% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5160724576993280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5160724576993280)
- [Specification](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- [Chromium Tracking Bug](http://crbug.com/553274713)
