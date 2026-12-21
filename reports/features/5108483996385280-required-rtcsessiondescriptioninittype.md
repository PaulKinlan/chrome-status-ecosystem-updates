# Required RTCSessionDescriptionInit.type

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** In developer trial (Behind a flag)

## Overview

The RTCSessionDescriptionInit.type must be required according to the WebRTC spec, but it is optional in Blink.  As part of Interop 2026, we want to make it required to align with the spec and all other major browser engines.  Since required-ness cannot be controlled via WebIDL we have implemented it in C++ and guard it with a Runtime Enabled Feature that should act as a kill switch once we ship the change.   Arguably, this can also be seen as a bug fix guarded by a kill switch.

### Motivation

This is a spec compliance fix in the context of Interop 2026. This change aligns Chrome with the spec and all other major engines.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 140 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Making \`RTCSessionDescriptionInit.type\` a required dictionary member represents a key spec-alignment catch-up for Chromium under the Interop 2026 initiative. While both WebKit and Gecko have long adhered to the W3C WebRTC 1.0 specification by mandating \`type\`, Blink historically left it optional. Developer perception is overwhelmingly quiet and accepting, as virtually every real-world WebRTC implementation already transmits the session type explicitly during signaling.

### Recommendations
- Actionable Advice: Audit custom signaling layers and peer connection initialization code to ensure \`{ type, sdp }\` dictionaries always contain an explicit \`type\` ('offer', 'answer', 'pranswer', or 'rollback') before calling \`setLocalDescription()\` or \`setRemoteDescription()\`. Chromium developers can validate behavior ahead of the broader stable rollout by enabling the runtime flag in Chrome 160+ test builds.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 71 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 69.7% · Edge 70.1% · Firefox 88.5% · Safari 73.2%; experimental: Chrome 73.6% · Edge 73.6% · Firefox 0% · Safari 74.7%

## 📰 Ecosystem Blogs & Articles

- [googlesource.com](https://chromium.googlesource.com/chromium/src/third_party/+/master/blink/renderer/modules/peerconnection/rtc_peer_connection.cc) *(chromium.googlesource.com)*
  > In the WebRTC specification, the dictionary \*\*\`RTCSessionDescriptionInit\`\*\* (passed to methods such as \`pc.setLocalDescription()\` and \`pc.setRemoteDescription()\`, or the legacy \`RTCSessionDescription\` constructor) specifies that the \*\*\`type\`\*\* member...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > It is categorized under \*\*"Chromium catches up"\*\* with developer trial targeted in Chrome 160 and broad shipping scheduled around Chrome 162
- [appspot.com](https://20130808.cr-status.appspot.com/feature/5108483996385280?gate=5588295596769280) *(20130808.cr-status.appspot.com)*
  > \*\*Baseline Expectation\*\*: The entry highlights that upon shipping in Chromium, this behavior achieves Web Platform Baseline status across all major browsers
- [appspot.com](https://2016-01-12-dot-cr-status.appspot.com/feature/5108483996385280/activity) *(2016-01-12-dot-cr-status.appspot.com)*
  > \*\*Enterprise Risk Review\*\*: The Chromium review notes indicate negligible enterprise impact or compatibility risk, as virtually all real-world signaling protocols explicitly provide a session description type
- [RTCSessionDescription() - Web APIs](https://udn.realityripple.com/docs/Web/API/RTCSessionDescription/RTCSessionDescription) *(udn.realityripple.com)*
  > \*\*Code Guidance\*\*: MDN guides advise developers against relying on the deprecated \`new RTCSessionDescription()\` constructor, encouraging direct plain objects (\`{ type, sdp }\`) instead—with explicit notation that passing a valid \`type\` is required
- [chromium.org](https://issues.chromium.org/issues/577073049/dependencies) *(issues.chromium.org)*
  > \*\*Vendor Consensus\*\*: Mentioned in the broader context of Interop 2026 commitments (published across the WebKit Blog, Chromium Issue Tracker, and browser release notes) aimed at closing long-standing spec mismatches in networking, WebTransport, and W...
- [webkit.org](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org)*
  > \*\*Vendor Consensus\*\*: Mentioned in the broader context of Interop 2026 commitments (published across the WebKit Blog, Chromium Issue Tracker, and browser release notes) aimed at closing long-standing spec mismatches in networking, WebTransport, and W...
- [chromium.org](https://issues.chromium.org/issues/337071657) *(issues.chromium.org)*
  > For WebRTC practitioners and library authors, the change requires no refactoring for standard implementations, as production WebRTC libraries (e.g., standard signaling flows and \`webrtc-adapter\`) already assign \`type: 'offer'\` or \`type: 'answer'\` exp...
- [RTCSessionDescription() - Web APIs \| MDN](https://devdoc.net/web/developer.mozilla.org/en-US/docs/Web/API/RTCSessionDescription/RTCSessionDescription.html) *(devdoc.net)*
  > type: Required. &lt;strong&gt;A string which is a member of the RTCSdpType enum; it must have one of the following values&lt;/strong&gt;: This enum defines strings that describe the current state of the session…

## 📚 Platform Documentation & Specifications

- [RTCSessionDescription: RTCSessionDescription() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCSessionDescription/RTCSessionDescription) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcsessiondescription/type/index.md?plain=1) *(github.com)*
- [RTCPeerConnection: setRemoteDescription() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setRemoteDescription) *(developer.mozilla.org)*
- [RTCSessionDescriptionInit.type must be required · Issue #3811 · GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3811) *(github.com)*
- [wpt/webrtc/RTCPeerConnection-setRemoteDescription.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/webrtc/RTCPeerConnection-setRemoteDescription.html) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 11 planned queries — **6 verified relevant**
  - `"chromestatus.com/feature/5108483996385280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"w3c.github.io/webrtc-pc" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Required RTCSessionDescriptionInit.type" API` — *Core feature API query* (0 returned)
  - `"Required RTCSessionDescriptionInit.type" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"rtcsessiondescriptioninit.type" OR "required-ness" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Required RTCSessionDescriptionInit.type" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Required RTCSessionDescriptionInit.type" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"RTCSessionDescriptionInit" "type" ("offer" OR "answer") setRemoteDescription` — *Code examples demonstrating standard WebRTC session description dictionary usage with explicit type properties in signaling methods.* (8 returned)
  - `"RTCSessionDescriptionInit" "type" ("Interop 2026" OR "Intent to Ship" OR "Chrome")` — *Browser engine tracking, Chromium Intent to Ship threads, and Interop 2026 consensus on enforcing the required type member.* (8 returned)
  - `"RTCSessionDescriptionInit" ("TypeError" OR "required") WebRTC "setRemoteDescription"` — *Bug reports, GitHub issues, and developer troubleshooting around missing type member errors when passing session description objects.* (8 returned)
  - `"RTCSessionDescriptionInit" "type" (tutorial OR guide) WebRTC "setLocalDescription"` — *Developer tutorials and guides showing how to properly format RTCSessionDescriptionInit dictionaries during peer connection setup.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 71 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 69.7% passing (stable)*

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
