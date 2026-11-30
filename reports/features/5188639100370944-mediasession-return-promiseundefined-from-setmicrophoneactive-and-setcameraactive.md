# MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification. In a fully active document, the returned promise resolves with undefined; if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException.

### Motivation

When MediaSession.setMicrophoneActive() and MediaSession.setCameraActive() were originally specified and shipped in Chrome 93, their WebIDL return type was void (undefined). The W3C Media Session specification was subsequently updated (https://github.com/w3c/mediasession/pull/312) so that both methods return Promise&lt;undefined&gt; to support user agents that apply a capture pause policy or prompt the user asynchronously.  Updating Chromium's implementation to return Promise&lt;undefined&gt; aligns Chrome with the W3C Media Session specification and fixes 4 failing subtests in WPT's mediasession/idlharness.window.html.

## Ecosystem Status

- **Momentum:** High (+145 points since 2026-10-26; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Updating \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` to return \`Promise&lt;undefined&gt;\` aligns Chromium with the updated W3C Media Session specification. This change enables user agents to handle asynchronous capture pause policies and prompt user permissions while standardizing DOMException handling for inactive documents. Although video conferencing media actions remain in Limited Availability across engines, this promise-based refinement significantly improves reliability for web-based calling applications.

### Recommendations
- Actionable Advice: Web developers using Media Session video conferencing controls should wrap calls to \`setMicrophoneActive()\` and \`setCameraActive()\` in \`await\` expressions or \`.catch()\` handlers to gracefully handle potential rejections such as \`InvalidStateError\`. Because JavaScript \`await\` seamlessly handles both promises and synchronous values, adopting this pattern provides backward compatibility while taking immediate advantage of modern browser implementations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed]

## Web-features Group

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%
- **Chrome usage:** 0.029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5188639100370944/activity) *(chromestatus.com)*
  > The update to \*\*\`MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()\`\*\* changes the return type of \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` from \`void\` (\`undefi...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/mediasession-return-promise-undefined-from-setmicrophoneactive-and-setcameraacti/conformance) *(chrome-platform-showcase.com)*
  > \*\*Missing Arguments / WebIDL Alignment:\*\* Missing required arguments now result in a rejected promise containing a \`TypeError\` rather than throwing a synchronous exception
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() ...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > The navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() methods now &lt;strong&gt;return a Promise that resolves with undefined, instead of directly returning undefined&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification.
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > Updates navigator.mediaSession... document, the returned promise resolves with undefined; &lt;strong&gt;if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException&lt;/strong&gt;....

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

- [Media Session](https://www.w3.org/TR/mediasession) *(w3.org)*
- [github.com](https://github.com/w3c/mediasession/issues/317) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setCameraActive) *(developer.mozilla.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240926) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240414) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2025/WD-mediasession-20250821) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240410) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240509) *(w3.org)*
- [Weekly hardening: close the coverage gap — build all 7 uncovered features (v157 GPC, 5× v159, v141 ::interest-button) by PaulKinlan · Pull Request #27 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/27) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 30 result(s) found across 12 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/5188639100370944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/mediasession/pull/312" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"w3c.github.io/mediasession" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" API` — *Core feature API query* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.mediasession" OR "mediasession.setmicrophoneactive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (0 returned)
  - `"navigator.mediaSession.setMicrophoneActive" OR "navigator.mediaSession.setCameraActive" promise` — *Find JavaScript code snippets and WebIDL definitions using the Promise-returning setMicrophoneActive and setCameraActive methods.* (8 returned)
  - `"MediaSession" "setMicrophoneActive" OR "setCameraActive" tutorial OR guide` — *Search for Web Media Session API developer guides and tutorials covering microphone and camera status toggles.* (8 returned)
  - `"setMicrophoneActive" OR "setCameraActive" "InvalidStateError" OR "Promise"` — *Discover web developer discussions, spec PR commentary, and browser issue tracker notes about error handling and async return values.* (8 returned)
  - `"mediasession/idlharness.window.html" OR "setMicrophoneActive" Chrome feature` — *Find web platform test updates, Chrome platform status entries, and browser implementation tracking for the Media Session spec update.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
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
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5188639100370944)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5188639100370944)
- [Specification](https://w3c.github.io/mediasession/#dom-mediasession-setmicrophoneactive)
- [Chromium Tracking Bug](https://crbug.com/576328036)
