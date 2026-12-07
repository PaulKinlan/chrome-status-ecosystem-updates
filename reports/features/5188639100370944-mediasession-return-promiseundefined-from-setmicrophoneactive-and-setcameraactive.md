# MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification. In a fully active document, the returned promise resolves with undefined; if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException.

### Motivation

When MediaSession.setMicrophoneActive() and MediaSession.setCameraActive() were originally specified and shipped in Chrome 93, their WebIDL return type was void (undefined). The W3C Media Session specification was subsequently updated (https://github.com/w3c/mediasession/pull/312) so that both methods return Promise&lt;undefined&gt; to support user agents that apply a capture pause policy or prompt the user asynchronously.  Updating Chromium's implementation to return Promise&lt;undefined&gt; aligns Chrome with the W3C Media Session specification and fixes 4 failing subtests in WPT's mediasession/idlharness.window.html.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-11-09; footprint 230 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The transition of \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` from returning \`void\` to returning \`Promise&lt;undefined&gt;\` aligns Chromium with the W3C Media Session specification and Web Platform Tests. This change allows browsers to asynchronously handle capture-pause policies or hardware toggles, resolving with \`undefined\` in active documents or rejecting with an \`InvalidStateError\` DOMException if the document is not fully active. The ecosystem views this as a low-risk spec-alignment fix that improves error semantics for video conferencing applications.

### Recommendations
- Actionable Advice: Development teams building video conferencing tools should update TypeScript definitions to reflect \`Promise&lt;void&gt;\` and can safely chain \`.catch()\` or \`await\` on Media Session state changes. Teams relying on WebIDL argument validation should update exception handling to expect promise rejections (such as \`TypeError\` or \`InvalidStateError\`) rather than synchronous try-catch blocks.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed]

## Web-features Group

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%
- **Chrome usage:** 0.027% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v159/mediasession-return-promise-undefined-from-setmicrophoneactive-and-setcameraacti/idl-contract-inspector) *(chrome-platform-showcase.com)*
  > \*\*WebIDL Error Semantics:\*\* Because operations returning promises do not throw synchronous WebIDL exceptions, calling these methods with missing arguments or an invalid receiver now yields a rejected \`TypeError\` promise rather than throwing synchrono...
- [pexip.com](https://developer.pexip.com/docs/infinity/web/npm-packages/media/interfaces/MediaSessionController/index.html) *(developer.pexip.com)*
  > \*\*Source:\*\* \*web.dev & Ecosystem SDK Portals (e.g., Pexip Developer Portal)\* WebRTC and video-conferencing SDK maintainers (such as Pexip's \`MediaSessionController\`) updated their TypeScript definitions and platform wrappers to \`setMicrophoneActive(a...
- [Customize media notifications and playback controls with the Media Session API  \|  Articles  \|  web.dev](https://web.dev/articles/media-session) *(web.dev)*
  > \*\*Source:\*\* \*web.dev & Ecosystem SDK Portals (e.g., Pexip Developer Portal)\* \*\*Summary:\*\* Articles on \*web.dev\* covering custom media notifications updated code examples to account for async handling
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() ...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > …methods now &lt;strong&gt;return a Promise that resolves with undefined&lt;/strong&gt;, instead of directly returning undefined.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > In a fully active document, the &lt;strong&gt;returned promise&lt;/strong&gt; resolves with &lt;strong&gt;undefined&lt;/strong&gt;; if the associated document is not fully active, it returns a promise…
- [Video Conferencing / Media Session Sample](https://googlechrome.github.io/samples/media-session/video-conferencing.html) *(googlechrome.github.io)*
  > &lt;strong&gt;isMicrophoneActive = !isMicrophoneActive; navigator.mediaSession.setMicrophoneActive(isMicrophoneActive)&lt;/strong&gt;; }); } catch(error) { log(&#x27;Warning!
- [MediaSession in web\_sys - Rust](https://docs.rs/web-sys/latest/web_sys/struct.MediaSession.html) *(docs.rs)*
  > pub fn &lt;strong&gt;set\_microphone\_active(&amp;self, active: bool)&lt;/strong&gt; · This API requires the following ... MediaSessionActionDetails · This API is unstable and requires --cfg=web\_sys\_unstable\_apis to be…
- [Media Session API: Video conferencing actions](https://chromestatus.com/feature/5744304695803904) *(chromestatus.com · 2021-02-12T00:00:00)*
  > We cannot provide a description for this page right now

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setM...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophon...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setM...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setM...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/w3c/mediasession/issues/307) *(github.com)*
- [MediaSession - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession) *(developer.mozilla.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240414) *(w3.org)*
- [content/files/en-us/web/api/mediasession/setmicrophoneactive/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/mediasession/setmicrophoneactive/index.md?plain=1) *(github.com)*
- [translated-content-de/files/de/web/api/mediasession/setmicrophoneactive/index.md at main · mdn/translated-content-de · GitHub](https://github.com/mdn/translated-content-de/blob/main/files/de/web/api/mediasession/setmicrophoneactive/index.md?plain=1) *(github.com)*
- [Add new actions to support video conferencing websites · Issue #264 · w3c/mediasession · GitHub](https://github.com/w3c/mediasession/issues/264) *(github.com)*
- [Add new callActionHandler method · Issue #271 · w3c/mediasession · GitHub](https://github.com/w3c/mediasession/issues/271) *(github.com)*
- [Commits · w3c/mediasession · GitHub](https://github.com/w3c/mediasession/commits) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 41 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5188639100370944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/mediasession/pull/312" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"w3c.github.io/mediasession" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" API` — *Core feature API query* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.mediasession" OR "mediasession.setmicrophoneactive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (0 returned)
  - `"navigator.mediaSession.setMicrophoneActive" OR "navigator.mediaSession.setCameraActive" await OR promise` — *Finds code examples demonstrating async/await usage with the updated MediaSession camera and microphone activation methods.* (8 returned)
  - `"MediaSession" "setMicrophoneActive" tutorial OR guide "camera"` — *Discovers developer guides and tutorials explaining how to integrate camera and microphone controls with the Media Session API.* (8 returned)
  - `"setMicrophoneActive" "Promise" site:chromestatus.com OR site:wpt.fyi OR "Media Session"` — *Tracks browser implementation updates, Web Platform Tests (WPT) results, and web standard alignment for the return type change.* (7 returned)
  - `"setMicrophoneActive" OR "setCameraActive" site:github.com/w3c/mediasession OR "InvalidStateError"` — *Finds spec discussions, pull requests, and web developer feedback regarding asynchronous handling and error conditions for mic/camera controls.* (5 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "media-session", shared with 11 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "media-session": Chrome 66.7% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5188639100370944)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5188639100370944)
- [Specification](https://w3c.github.io/mediasession/#dom-mediasession-setmicrophoneactive)
- [Chromium Tracking Bug](https://crbug.com/576328036)
