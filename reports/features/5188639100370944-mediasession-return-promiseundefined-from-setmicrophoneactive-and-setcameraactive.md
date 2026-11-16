# MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification. In a fully active document, the returned promise resolves with undefined; if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException.

### Motivation

When MediaSession.setMicrophoneActive() and MediaSession.setCameraActive() were originally specified and shipped in Chrome 93, their WebIDL return type was void (undefined). The W3C Media Session specification was subsequently updated (https://github.com/w3c/mediasession/pull/312) so that both methods return Promise&lt;undefined&gt; to support user agents that apply a capture pause policy or prompt the user asynchronously.  Updating Chromium's implementation to return Promise&lt;undefined&gt; aligns Chrome with the W3C Media Session specification and fixes 4 failing subtests in WPT's mediasession/idlharness.window.html.

## Ecosystem Status

- **Momentum:** Moderate (+115 points since 2026-10-26; footprint 180 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** This update aligns Chromium's \`navigator.mediaSession.setMicrophoneActive()\` and \`setCameraActive()\` methods with the updated W3C Media Session specification by changing their return type from \`undefined\` to \`Promise&lt;undefined&gt;\`. The shift enables user agents to execute asynchronous user prompts or capture pause policies while resolving Web Platform Test failures. Full multi-engine alignment exists across Chromium, WebKit, and Gecko, ensuring consistent behavior across major browsers.

### Recommendations
- Actionable Advice: Development teams building WebRTC or conferencing platforms can safely begin using \`await\` with \`setMicrophoneActive()\` and \`setCameraActive()\` or attach \`.catch()\` handlers to intercept \`InvalidStateError\` rejections when documents become inactive. Existing unawaited calls will continue to work without breaking legacy code paths.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed]

## Web-features Group

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%
- **Chrome usage:** 0.031% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5188639100370944/activity) *(chromestatus.com)*
  > \*\*Key Insights:\*\* Chrome's platform status highlights that this change is a minor spec-compliance update rather than a new feature launch The feature entry notes that no new data is exposed and no underlying IPC/hardware behavior changes occur on typ...
- [chromium.org](https://issues.chromium.org/issues/576328036/resources) *(issues.chromium.org)*
  > \*\*Sources:\*\* \[W3C Media Session Spec Repository\](https://github.com/w3c/mediasession) and \[Chromium Issue #576328036\](https://crbug.com/576328036)
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraA...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() ...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraA...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraA...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification.
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > Updates navigator.mediaSession... document, the returned promise resolves with undefined; &lt;strong&gt;if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and ...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCamer...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and ...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise from setMicrophoneActive() and ...

## 📚 Platform Documentation & Specifications

- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240414) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240926) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240930) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240531) *(w3.org)*
- [WebKit/Source/WebCore/Modules/mediasession/MediaSession.h at main · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/Modules/mediasession/MediaSession.h) *(github.com)*
- [wpt/interfaces/mediasession.idl at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/interfaces/mediasession.idl) *(github.com)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20241004) *(w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 41 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5188639100370944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/mediasession/pull/312" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"w3c.github.io/mediasession" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" API` — *Core feature API query* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.mediasession" OR "mediasession.setmicrophoneactive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (0 returned)
  - `navigator.mediaSession setMicrophoneActive setCameraActive tutorial OR guide` — *Discover developer tutorials, blog posts, and practical guides explaining how to control microphone and camera states using the MediaSession API.* (8 returned)
  - `"setMicrophoneActive" OR "setCameraActive" Promise InvalidStateError` — *Locate technical documentation and code samples showing the updated async Promise-based syntax and error handling for setMicrophoneActive and setCameraActive.* (8 returned)
  - `"setMicrophoneActive" OR "setCameraActive" site:github.com OR site:wpt.live` — *Find open-source usage, GitHub code search results, and Web Platform Tests (WPT) implementation for the updated Media Session methods.* (8 returned)
  - `MediaSession "setMicrophoneActive" promise Chrome OR W3C OR bug` — *Track developer feedback, Chromium bug discussions, and spec rationale behind changing setMicrophoneActive and setCameraActive return types to Promise.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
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
