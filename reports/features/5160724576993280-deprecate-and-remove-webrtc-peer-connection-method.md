# Deprecate and remove WebRTC peer connection method

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Deprecated

## Overview

Chrome 160 no longer supports the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

### Motivation

This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

## Ecosystem Status

- **Momentum:** Quiet (-90 points since 2026-11-30; footprint 270 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium is deprecating and removing the legacy, non-standard RTCPeerConnection.createDTMFSender() method in Chrome and Edge 160 as part of the Interop 2026 modernization efforts. The method was excised from the W3C WebRTC specification nearly a decade ago in favor of the standardized RTCRtpSender.dtmf attribute. Because Blink was the sole surviving engine providing this legacy surface, the removal eliminates lingering cross-browser interoperability discrepancies.

### Recommendations
- Actionable Advice: WebRTC teams and VoIP developers must audit their codebases and immediately replace any invocations of peerConnection.createDTMFSender(track) with trackSender.dtmf retrieved via RTCPeerConnection.addTrack() or RTCPeerConnection.getSenders(). If legacy third-party client libraries are still in use, developers should apply a client-side polyfill to map createDTMFSender onto RTCRtpSender before Chrome 160 lands in stable.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 71 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 69.7% · Edge 70.1% · Firefox 88.5% · Safari 73.2%; experimental: Chrome 73.6% · Edge 73.6% · Firefox 0% · Safari 74.7%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/pvf4QshNwiQ/m/ckqxvY3rBAAJ) *(groups.google.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome completely removes support for the legacy \`RTCPeerConnection.createDTMFSender()\` method across Windows, macOS, Linux, ChromeOS, and Android It was never finalized in the official W3C \*Real-time Communication ...
- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/5160724576993280) *(img624-dot-cr-status.appspot.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome completely removes support for the legacy \`RTCPeerConnection.createDTMFSender()\` method across Windows, macOS, Linux, ChromeOS, and Android \`createDTMFSender()\` was an early, vendor-specific method used to se...
- [google.com](https://issuetracker.google.com/issues/597659562) *(issuetracker.google.com)*
  > \*\*Source:\*\* \*Chromium Tracker & Developer Community Updates\* The removal of \`createDTMFSender()\` is part of a larger ongoing modernization of WebRTC in Chromium
- [chromestatus.com](https://chromestatus.com/feature/6096876330942464?gate=6566235524431872) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chromium Tracker & Developer Community Updates\* The removal of \`createDTMFSender()\` is part of a larger ongoing modernization of WebRTC in Chromium
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus Fri, 04 Sep...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav Weiss (@Sho...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav Weiss (@Sho...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF 'Philipp...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Alex Rus...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17576.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Philip J...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > This is a legacy, non-standard &lt;strong&gt;method&lt;/strong&gt; that is obsolete and no longer conforms to the official Real-time communication for the web (&lt;strong&gt;WebRTC&lt;/strong&gt;) standard.
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes) *(chromeenterprise.google · 2026-12-09T00:00:00)*
  > This is a legacy, non-standard &lt;strong&gt;method&lt;/strong&gt; that is obsolete and no longer conforms to the official Real-time communication for the web (…
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > Deprecate and remove WebRTC peer connection method &lt;strong&gt;Starting in Chrome 160, Chrome will remove support for the RTCPeerConnection.createDTMFSender() method on Windows, macOS, Linux, ChromeOS&lt;/strong&gt;…
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17501.html) *(mail-archive.com)*
  > &lt;strong&gt;This is a legacy and obsolete method&lt;/strong&gt; that does not exist in the WebRTC spec and the only major engine implementing it is Blink.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17599.html) *(mail-archive.com)*
  > &lt;strong&gt;This is a legacy and obsolete method that does not exist&lt;/strong&gt; in the WebRTC spec and the only major engine implementing it is Blink.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)*
  > This is a legacy and obsolete method that does not exist in the · WebRTC spec and the only major engine implementing it is Blink. &lt;strong&gt;Removing&lt;/strong&gt;
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17415.html) *(mail-archive.com)*
  > &lt;strong&gt;Removing&lt;/strong&gt; it is &gt;&gt;&gt;&gt; part of &lt;strong&gt;Interop 2026&lt;/strong&gt;. &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Goals for experimentatio...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17476.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Removing&lt;/strong&gt; it &gt;&gt;&gt;&gt;&gt;&gt;&gt; is part of &lt;strong&gt;Interop 2026&lt;/strong&gt;. &gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt;&gt;&gt;&gt;&gt; \*No info...
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > v160/&lt;strong&gt;deprecate-and-remove&lt;/strong&gt;-webrtc-peer-connection-method/migration-shim · Simulates Chrome 160&#x27;s &lt;strong&gt;createDTMFSender removal&lt;/strong&gt; in-tab, installs the blink-dev polyfill shim over…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus F...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav W...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav W...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17576.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...

## 📚 Platform Documentation & Specifications

- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md) *(github.com)*
- [Using DTMF with WebRTC - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF) *(developer.mozilla.org)*
- [MDN still mentions the deprecated DTMF API · Issue #45739 · mdn/content · GitHub](https://github.com/mdn/content/issues/45739) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 70 result(s) found across 11 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5160724576993280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"w3c.github.io/webrtc-pc" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" API` — *Core feature API query* (6 returned)
  - `"Deprecate and remove WebRTC peer connection method" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"rtcpeerconnection.createdtmfsender()" OR "createdtmfsender()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"RTCPeerConnection.createDTMFSender" migration OR alternative "RTCRtpSender.dtmf"` — *Guides and tutorials detailing how to replace the legacy createDTMFSender method with the standard RTCRtpSender DTMF API.* (8 returned)
  - `"createDTMFSender" "RTCRtpSender" "insertDTMF" WebRTC javascript example` — *Practical code snippets and syntax comparisons between the obsolete peer connection method and modern DTMF sender implementations.* (8 returned)
  - `"createDTMFSender" (deprecate OR removal) ("Chromium" OR "Chrome") "Interop 2026"` — *Chromium intent-to-deprecate threads, release tracker updates, and Interop 2026 compatibility goals regarding the removal.* (8 returned)
  - `"createDTMFSender" (site:github.com/issues OR site:stackoverflow.com) (deprecated OR "is not a function")` — *Real-world bug reports, issue discussions, and developer feedback addressing the removal or obsolescence of RTCPeerConnection.createDTMFSender.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 71 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 69.7% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5160724576993280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5160724576993280)
- [Specification](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- [Chromium Tracking Bug](http://crbug.com/553274713)
