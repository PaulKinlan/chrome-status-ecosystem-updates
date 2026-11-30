# Deprecate and remove WebRTC peer connection method

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Deprecated

## Overview

Starting in Chrome 160, Chrome will remove support for the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

### Motivation

This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 360 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** RTCPeerConnection.createDTMFSender() is a legacy, non-standard WebRTC method that was removed from the W3C specification back in 2015 and is now scheduled for complete removal in Chrome 160 as part of Interop 2026. Because Gecko and WebKit never implemented this non-standard method, Blink was the sole remaining engine supporting it. The ecosystem consensus strongly supports its elimination in favor of the standard RTCRtpSender.dtmf API.

### Recommendations
- Actionable Advice: WebRTC development teams should immediately audit their codebases to replace any calls to pc.createDTMFSender(track) with the standard sender.dtmf property obtained via pc.addTrack() or pc.getSenders(). Applications can be validated prior to the Chrome 160 rollout by testing against Chromium builds with runtime flags disabled or using standard shims.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 66 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.2% · Firefox 84.6% · Safari 71.5%; experimental: Chrome 73.5% · Edge 73.5% · Firefox 88.8% · Safari 74.2%

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5160724576993280?gate=4542563087417344) *(cr-status.appspot.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome is completely removing support for the non-standard WebRTC method \`RTCPeerConnection.createDTMFSender()\` across Windows, macOS, Linux, ChromeOS, and Android \*\*Interop Alignment:\*\* Chromium was the last remain...
- [stackoverflow.com](https://stackoverflow.com/questions/59954104/webrtc-android-dtmf-support) *(stackoverflow.com)*
  > \*\*Legacy & Non-Standard:\*\* \`createDTMFSender()\` was originally introduced during the early iterations of the WebRTC specification to create \`RTCDTMFSender\` instances for sending Dual-Tone Multi-Frequency (DTMF) touch-tones (e.g., navigating IVR phone...
- [appspot.com](https://chromiumdash.appspot.com/commit/5baaf3c1afef8de63b6c8cc1b3fbfa804e1f37d4) *(chromiumdash.appspot.com)*
  > \*\*Sources:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/5160724576993280) & Chromium Dash Release Tracker \*\*Kill-Switch Flag:\*\* Chromium source logs show the removal is gated behind a runtime feature flag (\`--enable-features=RTCP...
- [stackoverflow.com](https://stackoverflow.com/questions/66096280/proper-teardown-of-a-webrtc-rtcpeerconnection) *(stackoverflow.com)*
  > The documentation guides developers through refactoring DTMF code by accessing the \`dtmf\` property directly off \`RTCRtpSender\` objects returned from \`addTrack()\` or queried via \`pc.getSenders()\`
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus Fri, 04 Sep...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav Weiss (@Sho...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav Weiss (@Sho...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF 'Philipp...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17479.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF 'Philipp...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Rick Bye...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17576.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Blink component\* &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; Blink&gt;WebRTC&gt;PeerConnection &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &lt;https://issues.chromium.org/issues?q=customfie...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17501.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; The use counter is at &gt;&gt;&gt;&gt; https://chromestatus.com/metrics/feature/timeline/popularity/1642 and &gt;&gt;&gt;&gt; is around 0.001-0.003%. &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; The compat risk is that code tha...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17599.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; The use counter is at &gt;&gt;&gt;&gt;&gt;&gt; https://chromestatus.com/metrics/feature/timeline/popularity/1642 &gt;&gt;&gt;&gt;&gt;&gt; and is around 0.001-0.003%. &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17476.html) *(mail-archive.com)*
  > (Or another method of &gt;&gt;&gt;&gt;&gt;&gt; estimating ....github.io/webrtc-pc/#dom-rtcpeerconnection &gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;This is a legacy and obsolete method tha...
- [Using DTMF with WebRTC - Web APIs](https://udn.realityripple.com/docs/Web/API/WebRTC_API/Using_DTMF) *(udn.realityripple.com)*
  > We then obtain the RTCRtpSender&#x27;s dtmf property, which is an RTCDTMFSender object that can send DTMF on the connection, from the caller to the receiver. If getSenders() isn&#x27;t available, we instead call RTCPeerConnection.&lt;strong&gt;createDTMFSe...
- [Using DTMF with WebRTC - Web APIs \| MDN](http://www.devdoc.net/web/developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF.html) *(devdoc.net)*
  > We then obtain the RTCRtpSender&#x27;s dtmf property, which is an RTCDTMFSender object that can send DTMF on the connection, from the caller to the receiver. If getSenders() isn&#x27;t available, we instead call RTCPeerConnection.&lt;strong&gt;createDTMFSe...
- [WebRTC API: Using DTMF - Web APIs - W3cubDocs](https://docs.w3cub.com/dom/webrtc_api/using_dtmf) *(docs.w3cub.com)*
  > We then obtain the RTCRtpSender&#x27;s dtmf property, which is an RTCDTMFSender object that can send DTMF on the connection, from the caller to the receiver. If getSenders() isn&#x27;t available, we instead call RTCPeerConnection.&lt;strong&gt;createDTMFSe...
- [Using DTMF with WebRTC](https://frost.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF.html) *(frost.cs.uchicago.edu)*
  > We then obtain the RTCRtpSender&#x27;s dtmf property, which is an RTCDTMFSender object that can send DTMF on the connection, from the caller to the receiver. If getSenders() isn&#x27;t available, we instead call RTCPeerConnection.&lt;strong&gt;createDTMFSe...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)*
  > Removing it is &gt;&gt;&gt;&gt;&gt; part of Interop 2026. &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \*Goals for experimentation\* &gt;&gt...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Starting in Chrome 160, &lt;strong&gt;Chrome will remove support for the RTCPeerConnection&lt;/strong&gt;.createDTMFSender() method on Windows, macOS, Linux, ChromeOS, and Android.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Starting in Chrome 160, &lt;strong&gt;Chrome will remove support for the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android. This is a legacy, non-standard method that is obsolete and no longer conforms to the off...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [No "Draft Intent" button for a feature removal in the "Prepare to Ship" phase · Issue #7201 · GoogleChrome/chromium-dashboard · GitHub](https://github.com/GoogleChrome/chromium-dashboard/issues/7201) *(github.com · 2026-11-25T16:44:31)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > In https://chromestatus.com/feature/5160724576993280 after all the &quot;Prepare to Ship&quot; approvals were in place (except API Owners), &lt;strong&gt;there was no way to get a &quot;Draft Intent&quot; button&lt;/strong&gt;. API Owners had to approv...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Chromestatus F...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav W...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Yoav W...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17479.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTM...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*
- [Missing Link for \`RTCPeerConnection.createDTMFSender()\` in "Obsolete Methods" Section · Issue #33954 · mdn/content · GitHub](https://github.com/mdn/content/issues/33954) *(github.com)*
- [No "Draft Intent" button for a feature removal in the "Prepare to Ship" phase · Issue #7201 · GoogleChrome/chromium-dashboard · GitHub](https://github.com/GoogleChrome/chromium-dashboard/issues/7201) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [content/files/en-us/web/api/rtcpeerconnection/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/index.md) *(github.com)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md) *(github.com)*
- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [Using DTMF with WebRTC - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF) *(developer.mozilla.org)*
- [crosswalk-test-suite/RTCPeerConnection\_createDTMFSender\_basic.html at master · crosswalk-project/crosswalk-test-suite · GitHub](https://github.com/crosswalk-project/crosswalk-test-suite/blob/master/webapi/webapi-webrtc-w3c-tests/webrtc/RTCPeerConnection_createDTMFSender_basic.html) *(github.com)*
- [cordova-plugin-iosrtc/src/PluginRTCPeerConnection.swift at master · cordova-rtc/cordova-plugin-iosrtc · GitHub](https://github.com/cordova-rtc/cordova-plugin-iosrtc/blob/master/src/PluginRTCPeerConnection.swift) *(github.com)*
- [Remove RTCPeerConnection.createDTMFSender and add RTCRtpSender.dtmf. by pthatcherg · Pull Request #167 · w3c/webrtc-pc · GitHub](https://github.com/w3c/webrtc-pc/pull/167/files) *(github.com)*
- [translated-content/files/fr/web/api/rtcpeerconnection/index.md at main · mdn/translated-content · GitHub](https://github.com/mdn/translated-content/blob/main/files/fr/web/api/rtcpeerconnection/index.md?plain=1) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 70 result(s) found across 11 planned queries — **31 verified relevant**
  - `"chromestatus.com/feature/5160724576993280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"w3c.github.io/webrtc-pc" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" API` — *Core feature API query* (5 returned)
  - `"Deprecate and remove WebRTC peer connection method" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"rtcpeerconnection.createdtmfsender()" OR "createdtmfsender()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove WebRTC peer connection method" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"RTCPeerConnection.createDTMFSender" migration OR replacement OR deprecated` — *Find developer guides and blog posts detailing alternatives and migration steps for RTCPeerConnection.createDTMFSender.* (8 returned)
  - `"createDTMFSender" "RTCRtpSender"` — *Discover JavaScript code examples using standard RTCRtpSender DTMF methods instead of legacy RTCPeerConnection.createDTMFSender.* (8 returned)
  - `"createDTMFSender" "Interop 2026" OR "Chrome 160"` — *Track browser vendor announcements and web interop standards roadmap regarding removing createDTMFSender.* (8 returned)
  - `"RTCPeerConnection.createDTMFSender" site:bugs.chromium.org OR site:issues.chromium.org OR site:github.com` — *Locate bug reports, web standard discussions, and developer feedback on removing RTCPeerConnection.createDTMFSender.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 66 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 71.2% passing (stable)*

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
