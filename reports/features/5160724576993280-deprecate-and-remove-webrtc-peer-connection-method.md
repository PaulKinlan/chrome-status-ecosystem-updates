# Deprecate and remove WebRTC peer connection method

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Deprecated

## Overview

Starting in Chrome 160, Chrome will remove support for the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

### Motivation

This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 300 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** RTCPeerConnection.createDTMFSender() is an obsolete, non-standard legacy WebRTC method originally removed from the W3C WebRTC specification in 2015. Chromium was the final major browser engine retaining the method, and its removal in Chrome 160 directly aligns with cross-browser interoperability goals under Interop 2026. Browser vendors and standards groups share complete consensus on standardizing around the modern RTCRtpSender.dtmf property.

### Recommendations
- Actionable Advice: Engineering teams should audit WebRTC audio signaling code today to replace any pc.createDTMFSender(track) invocations with the standard sender.dtmf property or a compatibility shim. Applications can be proactive by testing against Chrome builds with the RTCPeerConnectionCreateDTMFSender runtime flag disabled ahead of the Chrome 160 release.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 67 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.5% · Firefox 84.6% · Safari 71.9%; experimental: Chrome 73.5% · Edge 73.1% · Firefox 88.8% · Safari 74.2%

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5160724576993280?gate=4542563087417344) *(cr-status.appspot.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome is completely removing the legacy and non-standard \`RTCPeerConnection.createDTMFSender()\` method across all supported platforms (Windows, macOS, Linux, ChromeOS, Android, and Webview) Blink (Chromium) was the...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/deprecate-and-remove-webrtc-peer-connection-method/migration-shim) *(chrome-platform-showcase.com)*
  > \*\*Impact:\*\* Applications that rely on \`createDTMFSender()\` (such as legacy WebRTC softphones, VoIP dialers, or call-center web clients) will throw a \`TypeError: pc.createDTMFSender is not a function\` once Chrome 160 deploys \*\*Title:\*\* \*Migration Shim...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus Fri, 04 Sep...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Rick Bye...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Alex Rus...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17476.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Philip J...
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > Deprecate and remove WebRTC peer connection method &lt;strong&gt;Starting in Chrome 160, Chrome will remove support for the RTCPeerConnection.createDTMFSender() method&lt;/strong&gt; on Windows, macOS, Linux…
- [RTCPeerConnection - Web APIs \| MDN](https://devdoc.net/web/developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection.html) *(devdoc.net)*
  > Obsolete method The following method was obsoleted long ago and was never implemented in all major browsers.
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)*
  > …Summary &lt;strong&gt;This is a legacy and obsolete method that does not exist in the WebRTC&lt;/strong&gt; spec and the only major engine implementing it is Blink.
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)*
  > …Estimated milestones &lt;strong&gt;Shipping on desktop 160&lt;/strong&gt; Shipping on Android 160 Shipping on WebView 160 Link to entry on the Chrome Platform Status…
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17576.html) *(mail-archive.com)*
  > &lt;strong&gt;This is a legacy and obsolete method that does not exist&lt;/strong&gt; in the WebRTC spec and the only major engine implementing it is Blink.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17599.html) *(mail-archive.com)*
  > &lt;strong&gt;This is a legacy and obsolete method that does not exist&lt;/strong&gt; in the WebRTC spec and the only major engine implementing it is Blink.
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17501.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF · &#x27;Guido Urdaneta&#x27; via blink-dev Mon, 21 Sep…
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17479.html) *(mail-archive.com)*
  > Sept. 2026 um 17:13 Uhr schrieb Philip Jägenstedt &lt; \[email protected\]&gt;: &gt; First a point of clarification, the &lt;strong&gt;API is createDTMFSender&lt;/strong&gt;, &gt; not createDTMF, right?
- [Web/API/WebRTC API/Using DTMF - Get docs](https://getdocs.org/Web/API/WebRTC_API/Using_DTMF) *(getdocs.org)*
  > Although this method is obsolete, this &lt;strong&gt;example&lt;/strong&gt; supports it as a fallback to let older browsers (and those not yet updated to support the current WebRTC DTMF API) run the example.
- [Using DTMF with WebRTC - Web APIs](https://udn.realityripple.com/docs/Web/API/WebRTC_API/Using_DTMF) *(udn.realityripple.com)*
  > Although this method is obsolete, this &lt;strong&gt;example&lt;/strong&gt; supports it as a fallback to let older browsers (and those not yet updated to support the current WebRTC DTMF API) run the example.
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5160724576993280) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [Chromium Dash](https://chromiumdash.appspot.com/commit/5baaf3c1afef8de63b6c8cc1b3fbfa804e1f37d4) *(chromiumdash.appspot.com)*
  > Chromium Dash

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus F...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17476.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/content/issues/33954) *(github.com)*
- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [content/files/en-us/web/api/rtcpeerconnection/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/index.md) *(github.com)*
- [RTCPeerConnection - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection) *(developer.mozilla.org)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md) *(github.com)*
- [Using DTMF with WebRTC - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF) *(developer.mozilla.org)*
- [MDN still mentions the deprecated DTMF API · Issue #45739 · mdn/content · GitHub](https://github.com/mdn/content/issues/45739) *(github.com)*
- [Modernize MDN's DTMF docs for issue #45739 by jan-ivar · Pull Request #45746 · mdn/content · GitHub](https://github.com/mdn/content/pull/45746) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 74 result(s) found across 11 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5160724576993280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"w3c.github.io/webrtc-pc" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" API` — *Core feature API query* (5 returned)
  - `"Deprecate and remove WebRTC peer connection method" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"rtcpeerconnection.createdtmfsender()" OR "createdtmfsender()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"createDTMFSender" replacement OR migration WebRTC "RTCRtpSender"` — *Guides and tutorials on migrating from RTCPeerConnection.createDTMFSender to modern WebRTC DTMF APIs* (8 returned)
  - `"RTCPeerConnection.createDTMFSender" OR "createDTMFSender" code example` — *Real-world JavaScript code snippets using or replacing createDTMFSender* (8 returned)
  - `"createDTMFSender" "deprecated" OR "removed" site:chromestatus.com OR site:chromium.org` — *Chromium tracking bugs and release announcements for removing createDTMFSender* (8 returned)
  - `"createDTMFSender" "Interop 2026" OR "WebRTC" site:github.com OR site:groups.google.com` — *Developer discussions and standard committee feedback regarding removing legacy WebRTC DTMF methods* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 67 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 71.2% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 12 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5160724576993280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5160724576993280)
- [Specification](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- [Chromium Tracking Bug](http://crbug.com/553274713)
