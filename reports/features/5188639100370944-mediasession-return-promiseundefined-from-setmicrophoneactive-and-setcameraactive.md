# MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()

> **Report Week:** 2026-W51 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification. In a fully active document, the returned promise resolves with undefined; if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException.

### Motivation

When MediaSession.setMicrophoneActive() and MediaSession.setCameraActive() were originally specified and shipped in Chrome 93, their WebIDL return type was void (undefined). The W3C Media Session specification was subsequently updated (https://github.com/w3c/mediasession/pull/312) so that both methods return Promise&lt;undefined&gt; to support user agents that apply a capture pause policy or prompt the user asynchronously.  Updating Chromium's implementation to return Promise&lt;undefined&gt; aligns Chrome with the W3C Media Session specification and fixes 4 failing subtests in WPT's mediasession/idlharness.window.html.

## Ecosystem Status

- **Momentum:** Moderate (+10 points since 2026-11-16; footprint 190 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** This update aligns Chromium (shipped in Chrome and Microsoft Edge 159) with the W3C Media Session specification by changing the return type of navigator.mediaSession.setMicrophoneActive() and setCameraActive() from void to Promise&lt;undefined&gt;. The transition standardizes asynchronous capture-state handling, allows user agents to enforce capture pause policies asynchronously, and brings Chromium into parity with WebKit while fixing W3C Web Platform Test IDL harness test suites. Engine consensus is completely harmonious across all major vendors, reinforcing the maturity of WebRTC video conferencing controls on the web.

### Recommendations
- Actionable Advice: Teams building video conferencing or audio-streaming applications should adopt async/await or attach rejection handlers when invoking setMicrophoneActive() and setCameraActive() to catch InvalidStateError exceptions from inactive documents \[bb82195796cae46e\]. To maintain backwards compatibility with legacy browsers that return undefined, wrap calls using Promise.resolve(navigator.mediaSession.setMicrophoneActive(...)).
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
  > \*\*Change:\*\* \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` have updated their WebIDL return type from \`undefined\` (\`void\`) to \`Promise&lt;undefined&gt;\` In a fully active document, the returned promise resolve...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Source:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/576328036) / Chrome 159 Release Notes \*\*Key Takeaway:\*\* Chrome formally shipped the WebIDL alignment in Chrome 159
- [appspot.com](https://cr-status.appspot.com) *(cr-status.appspot.com)*
  > \*\*Key Takeaway:\*\* Chrome formally shipped the WebIDL alignment in Chrome 159
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() ...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneA...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > …methods now &lt;strong&gt;return a Promise that resolves with undefined&lt;/strong&gt;, instead of directly returning undefined.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setM...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophon...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setM...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setM...
- [Re: \[mediacapture-main\] Avoid circular definition of muted. (#982) from guidou via GitHub on 2024-01-30 (public-webrtc-logs@w3.org from January 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Jan/0269.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/mediasession/pull/312`)*
  > &gt; &gt; See \[w3c/mediasession#312\](https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/mediasession/pull/312&lt;/strong&gt;), \[w3c/mediasession#307\](https://github.com/w3c/mediasession/issues/307)…
- [Re: \[mediacapture-main\] Avoid circular definition of muted. (#982) from youennf via GitHub on 2024-01-30 (public-webrtc-logs@w3.org from January 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Jan/0265.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/mediasession/pull/312`)*
  > What is the right place to discuss the Media Session proposal? See &lt;strong&gt;https://github.com/w3c/mediasession/pull/312&lt;/strong&gt;, https://github.com/w3c/mediasession/issues/307…

## 📚 Platform Documentation & Specifications

- [Media Session](https://www.w3.org/TR/mediasession) *(w3.org)*
- [github.com](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/Modules/mediasession/MediaSession.idl) *(github.com)*
- [github.com](https://github.com/w3c/mediasession/issues/307) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setCameraActive) *(developer.mozilla.org)*
- [Re: \[mediacapture-main\] Avoid circular definition of muted. (#982) from guidou via GitHub on 2024-01-30 (public-webrtc-logs@w3.org from January 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Jan/0269.html) *(lists.w3.org)*
- [Re: \[mediacapture-main\] Avoid circular definition of muted. (#982) from youennf via GitHub on 2024-01-30 (public-webrtc-logs@w3.org from January 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Jan/0265.html) *(lists.w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240215) *(w3.org)*
- [Commits · w3c/mediasession · GitHub](https://github.com/w3c/mediasession/commits) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 36 result(s) found across 12 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5188639100370944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/mediasession/pull/312" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"w3c.github.io/mediasession" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" API` — *Core feature API query* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.mediasession" OR "mediasession.setmicrophoneactive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"MediaSession: Return Promise<undefined> from setMicrophoneActive() and setCameraActive()" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (0 returned)
  - `"navigator.mediaSession" "setMicrophoneActive" OR "setCameraActive" example` — *Finds developer guides and blog posts showing how to integrate MediaSession microphone and camera controls in web applications.* (8 returned)
  - `"navigator.mediaSession.setMicrophoneActive" OR "navigator.mediaSession.setCameraActive" Promise` — *Searches for code snippets demonstrating the updated Promise-returning signature for setMicrophoneActive and setCameraActive.* (8 returned)
  - `"setMicrophoneActive" "setCameraActive" "Media Session" W3C OR Chrome` — *Tracks browser engine implementation status, spec updates, and standard alignment across browser vendors.* (8 returned)
  - `"setMicrophoneActive" OR "setCameraActive" site:github.com/w3c/mediasession OR site:issues.chromium.org` — *Discovers standard specification discussions, issue tracker entries, and web-platform-tests updates related to MediaSession methods.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "media-session", shared with 11 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "media-session": Chrome 66.7% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5188639100370944)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5188639100370944)
- [Specification](https://w3c.github.io/mediasession/#dom-mediasession-setmicrophoneactive)
- [Chromium Tracking Bug](https://crbug.com/576328036)
