# Shared MessagePort for AudioWorklet

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread AudioWorklet and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor only for message passing.

### Motivation

The Web Audio specification defines a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor or AudioWorkletNode only for message passing.  Without this capability, developers have to keep workaround code that instantiates dummy processors solely to transfer initialization data or control messages into the worklet global scope. This adds code complexity and runtime overhead, and prevents cleanup of compatibility hacks in upstream projects.  This change aligns Chromium with the current Web Audio specification and existing interoperable behavior. It also restores compatibility for real-world code that expects audioContext.audioWorklet.port to exist, including Emscripten-generated applications and demos such as the MOD player discussed in the linked issue.  Relevant specification and ecosystem discussion: - https://github.com/WebAudio/web-audio-api/issues/2456 - https://github.com/WebAudio/web-audio-api/pull/2507 - https://github.com/emscripten-core/emscripten/pull/25354

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-09; footprint 235 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The Shared MessagePort for AudioWorklet exposes standard \`MessagePort\` instances directly on \`AudioContext.audioWorklet.port\` and \`AudioWorkletGlobalScope.port\`, eliminating the requirement to instantiate dummy 'bootstrap' audio nodes purely for messaging. Enabled by default in Chrome 160 following Firefox's release in Firefox 138, the feature aligns browser behavior with the W3C Web Audio API specification. Ecosystem reception is very favorable, particularly among WebAssembly toolchains such as Emscripten and web audio developers.

### Recommendations
- Actionable Advice: Web audio teams can adopt progressive enhancement today by feature-detecting \`audioContext.audioWorklet.port\` before module loading to bypass bootstrap processor creation. Projects targeting older engines or Safari releases without implementation should maintain a fallback messaging pattern using temporary AudioWorkletNode instances.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open]

## Web-features Group

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 71.4% · Safari 76.2%; experimental: Chrome 97.6% · Edge 97.6% · Firefox 71.4% · Safari 88.1%
- **Chrome usage:** 0.0013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/shared-messageport-for-audioworklet/worker-direct-line) *(chrome-platform-showcase.com)*
  > Prior to this feature being enabled in browser engines, developers were forced to instantiate a dummy "bootstrap" \`AudioWorkletProcessor\` and \`AudioWorkletNode\` solely to obtain a messaging port between threads With this addition, web applications ca...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)*
  > Prior to this feature being enabled in browser engines, developers were forced to instantiate a dummy "bootstrap" \`AudioWorkletProcessor\` and \`AudioWorkletNode\` solely to obtain a messaging port between threads \*\*Emscripten Integration:\*\* The Emscrip...
- [Audio Worklet is now available by default  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/audio-worklet) *(developer.chrome.com)*
  > With this addition, web applications can perform initial setup, pass global context options, transfer WebAssembly (WASM) modules, or exchange \`MessageChannel\` ports immediately upon loading modules via \`audioWorklet.addModule()\`—without creating unus...
- [chromestatus.com](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Source:\*\* Chrome Platform Status & Chrome Developer Showcase Chromium aligned with the spec in Chrome 160
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > Chrome 160 introduces \`Shared MessagePort for AudioWorklet\` enabled by default
- [chromium.org](https://issues.chromium.org/446920095) *(issues.chromium.org)*
  > \*\*Source:\*\* Chromium Issue Tracker (#446920095) & WebKit Standards Positions (#739) \*\*Emscripten Integration:\*\* The Emscripten C/C++ to WebAssembly compiler project attempted to remove legacy hacks (PR #25354) that relied on bootstrap processors to i...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026 09:22:56 -0800 Updated the ch...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;protected\] ,...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Philip Jägenstedt Wed, 04 Nov 2026 08:22:59 -0800 LGTM1, looks a very straig...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On Monday, N...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17974.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Alex Russell Mon, 09 Nov 2026 11:36:01 -0800 LGTM2; thanks for filing that p...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could you please f...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Wed, 04 Nov 2026 11:24:45 -0800 Filed a webkit...
- [Audioworklet: Low-Latency Web Audio Processing Guide \| Digital Thrive New Zealand](https://digitalthriveai.com/en-nz/resources/docs/web-development/audioworklet) *(digitalthriveai.com · 2026-03-17T00:00:00)*
  > The AudioWorklet interface provides a port property that returns a MessagePort for asynchronous communication between the main thread and the worklet&#x27;s global scope.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026 09:22:56 -0800 Upda...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Philip Jägenstedt Wed, 04 Nov 2026 08:22:59 -0800 LGTM1, looks a v...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17974.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Alex Russell Mon, 09 Nov 2026 11:36:01 -0800 LGTM2; thanks for fil...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could yo...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/pull/2507`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Wed, 04 Nov 2026 11:24:45 -0800 File...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [AudioWorkletGlobalScope: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*
- [Add AudioWorklet.port by chicoxyzzy · Pull Request #77679 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/77679) *(github.com)*
- [Add test for native AudioWorklet.port and @requires\_chrome\_version by sbc100 · Pull Request #27679 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27679) *(github.com)*
- [Daily build 2026-11-28: CSS random-item() (v161) + three v160 demos verified natively, stacked on #41 by PaulKinlan · Pull Request #42 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/42) *(github.com)*
- [content/files/en-us/web/api/audioworklet/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/audioworklet/index.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 13 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5079784523694080" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WebAudio/web-audio-api/issues/2456" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/WebAudio/web-audio-api/pull/2507" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webaudio.github.io/web-audio-api" -site:webaudio.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Shared MessagePort for AudioWorklet" API` — *Core feature API query* (6 returned)
  - `"Shared MessagePort for AudioWorklet" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"audiocontext.audioworklet" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"AudioWorklet" "MessagePort" tutorial OR guide message passing` — *Finds developer tutorials and blog posts explaining message passing with AudioWorklet and MessagePort.* (8 returned)
  - `"audioContext.audioWorklet.port" OR "AudioWorkletGlobalScope.port" postMessage` — *Searches for real-world JavaScript code snippets and API usage of the shared AudioWorklet MessagePort.* (8 returned)
  - `"audioWorklet.port" AND (Emscripten OR WebAssembly OR Wasm)` — *Identifies web toolchains and WebAssembly audio projects adopting the shared AudioWorklet port.* (8 returned)
  - `"Shared MessagePort" "AudioWorklet" OR "audioWorklet.port" site:github.com OR site:bugs.chromium.org` — *Tracks web standards issues, browser bug discussions, and spec updates related to AudioWorklet MessagePort.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "audio-worklet", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "audio-worklet": Chrome 90.5% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5079784523694080)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5079784523694080)
- [Specification](https://webaudio.github.io/web-audio-api/#dom-audioworklet-port)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/446920095)
