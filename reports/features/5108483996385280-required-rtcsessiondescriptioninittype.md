# Required RTCSessionDescriptionInit.type

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** In developer trial (Behind a flag)

## Overview

The RTCSessionDescriptionInit.type must be required according to the WebRTC spec, but it is optional in Blink.  As part of Interop 2026, we want to make it required to align with the spec and all other major browser engines.  Since required-ness cannot be controlled via WebIDL we have implemented it in C++ and guard it with a Runtime Enabled Feature that should act as a kill switch once we ship the change.   Arguably, this can also be seen as a bug fix guarded by a kill switch.

### Motivation

This is a spec compliance fix in the context of Interop 2026. This change aligns Chrome with the spec and all other major engines.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 90 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chrome is addressing a longstanding divergence in its Blink engine by making the 'type' member in RTCSessionDescriptionInit required as part of the Interop 2026 initiative. While the W3C WebRTC 1.0 specification and all other major browser engines already enforce this requirement, Blink historically treated it as optional. Chrome has introduced the check behind a runtime-enabled kill switch starting in Chrome 160 developer trials, with general availability targeted for Chrome 162.

### Recommendations
- Actionable Advice: WebRTC teams should audit any manual session description dictionaries passed to setLocalDescription, setRemoteDescription, or the RTCSessionDescription constructor to guarantee the 'type' property is explicitly defined ('offer', 'answer', 'pranswer', or 'rollback'). Developers maintaining Chromium-targeted code can test their flows under Chrome 160+ flags before the behavior ships by default in Chrome 162.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 68 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 70.4% · Edge 71.5% · Firefox 85.8% · Safari 71.9%; experimental: Chrome 74.2% · Edge 74.6% · Firefox 89.2% · Safari 74.6%

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5108483996385280) *(cr-status.appspot.com)*
  > According to the official WebRTC specification, the \`type\` property inside the \`RTCSessionDescriptionInit\` dictionary (used during SDP offer/answer negotiations like \`pc.setLocalDescription()\` and \`pc.setRemoteDescription()\`) must be \*\*required\*\* How...
- [appspot.com](https://cr-status.appspot.com/feature/5108483996385280?gate=6714195503611904) *(cr-status.appspot.com)*
  > As part of \*\*Interop 2026\*\*, Google is bringing Blink into full spec compliance with all other major browser engines (WebKit/Safari and Gecko/Firefox, which already require \`type\`) \*\*Entry:\*\* \*"Required RTCSessionDescriptionInit.type"\*
- [RTCSessionDescription() - Web APIs \| MDN](https://mdn2.netlify.app/en-us/docs/web/api/rtcsessiondescription/rtcsessiondescription) *(mdn2.netlify.app)*
  > &lt;strong&gt;type&lt;/strong&gt;: &lt;strong&gt;Required&lt;/strong&gt;. A string which is used to set the type property of the new RTCSessionDescription object.

## 📚 Platform Documentation & Specifications

- [RTCSessionDescriptionInit.type must be required · Issue #3811 · GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3811) *(github.com)*
- [Re: \[webrtc-pc\] RTCSessionDescriptionInit vs "local" RTCLocalSessionDescriptionInit (#2940) from Jan-Ivar Bruaroey via GitHub on 2024-02-26 (public-webrtc-logs@w3.org from February 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Feb/0256.html) *(lists.w3.org)*
- [Revision 646239 \| RTCSessionDescription \| MDN](https://developer.mozilla.org.cach3.com/en-US/docs/Web/API/RTCSessionDescription$revision/646239) *(developer.mozilla.org.cach3.com)*
- [WebRTC 1.0: Real-time Communication Between Browsers](https://www.w3.org/TR/2017/WD-webrtc-20170313) *(w3.org)*
- [WebRTC 1.0: Real-time Communication Between Browsers](https://www.w3.org/TR/2016/WD-webrtc-20160531) *(w3.org)*
- [WebRTC: Real-Time Communication in Browsers](https://www.w3.org/TR/2025/REC-webrtc-20250313) *(w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 53 result(s) found across 11 planned queries — **7 verified relevant**
  - `"chromestatus.com/feature/5108483996385280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"w3c.github.io/webrtc-pc" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Required RTCSessionDescriptionInit.type" API` — *Core feature API query* (0 returned)
  - `"Required RTCSessionDescriptionInit.type" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"rtcsessiondescriptioninit.type" OR "required-ness" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Required RTCSessionDescriptionInit.type" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Required RTCSessionDescriptionInit.type" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (4 returned)
  - `"RTCSessionDescriptionInit" "type" WebRTC specification` — *Search for WebIDL specifications and syntax usages of RTCSessionDescriptionInit and its required type property.* (8 returned)
  - `Chrome "RTCSessionDescriptionInit" type required OR "Interop 2026"` — *Track browser adoption, Interop 2026 status, and Chrome runtime feature flags for required RTCSessionDescriptionInit type.* (8 returned)
  - `"RTCSessionDescriptionInit" TypeError OR error missing type WebRTC` — *Find developer blog posts and tutorials explaining potential breaking changes and errors when RTCSessionDescriptionInit type is omitted.* (8 returned)
  - `site:github.com/web-platform-tests/wpt "RTCSessionDescriptionInit" type` — *Locate web platform test cases, issues, and discussions regarding RTCSessionDescriptionInit type requirement compliance.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 68 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 70.4% passing (stable)*
- **Sources cited by the AI synthesis:** 1 result(s) found — **1 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5108483996385280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5108483996385280)
- [Specification](https://w3c.github.io/webrtc-pc/#dom-rtcsessiondescriptioninit)
- [Chromium Tracking Bug](https://crrev.com/c/8816042)
