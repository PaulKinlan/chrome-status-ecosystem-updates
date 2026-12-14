# Shared MessagePort for AudioWorklet

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread AudioWorklet and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor only for message passing.

### Motivation

The Web Audio specification defines a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor or AudioWorkletNode only for message passing.  Without this capability, developers have to keep workaround code that instantiates dummy processors solely to transfer initialization data or control messages into the worklet global scope. This adds code complexity and runtime overhead, and prevents cleanup of compatibility hacks in upstream projects.  This change aligns Chromium with the current Web Audio specification and existing interoperable behavior. It also restores compatibility for real-world code that expects audioContext.audioWorklet.port to exist, including Emscripten-generated applications and demos such as the MOD player discussed in the linked issue.  Relevant specification and ecosystem discussion: - https://github.com/WebAudio/web-audio-api/issues/2456 - https://github.com/WebAudio/web-audio-api/pull/2507 - https://github.com/emscripten-core/emscripten/pull/25354

## Ecosystem Status

- **Momentum:** High (+80 points since 2026-11-09; footprint 285 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Shared MessagePort for AudioWorklet establishes a direct communication channel between the main thread and AudioWorkletGlobalScope, eliminating the need to instantiate throwaway bootstrap processors solely for message passing. The API delivers key alignment with the W3C Web Audio API 1.1 specification, with Firefox having shipped support in Firefox 138 and Chromium enabling it by default in Chrome 160. WebKit is actively evaluating the specification through an open standards-position request and a dedicated WebKit Bugzilla ticket, indicating strong cross-engine momentum.

### Recommendations
- Actionable Advice: Developers can begin using \`audioContext.audioWorklet.port\` for worklet-level messaging and initialization data transfers, but should use progressive feature detection (\`'port' in audioContext.audioWorklet\`) and retain fallback bootstrap processors until WebKit finishes shipping the feature.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open]

## Web-features Group

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 71.4% · Safari 76.2%; experimental: Chrome 97.6% · Edge 97.6% · Firefox 71.4% · Safari 88.1%
- **Chrome usage:** 0.0014% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

## 📰 Ecosystem Blogs & Articles

- [Intent to Prototype: Shared AudioWorklet port](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)*
  > \*\*"Shared MessagePort for AudioWorklet"\*\* exposes an entangled, spec-defined \`MessagePort\` pair on \`AudioWorklet\` (\`audioContext.audioWorklet.port\` on the main thread) and \`AudioWorkletGlobalScope\` (\`port\` or \`self.port\` in the worklet scope) \*\*The P...
- [appspot.com](https://img536-dot-cr-status.appspot.com/feature/5079784523694080) *(img536-dot-cr-status.appspot.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status (Feature #5079784523694080)\*
- [chromestatus.com](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status (Feature #5079784523694080)\*, \*Chromium Intent to Prototype & Intent to Ship\*, and \*Chrome 160 Release Notes\* \*\*Details:\*\* Chromium introduced the \*\*Intent to Prototype\*\* and subsequently the \*\*Intent to Ship\*\*, r...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/1EkiHyQaOMA/m/SR9GJL6qCgAJ) *(groups.google.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status (Feature #5079784523694080)\*, \*Chromium Intent to Prototype & Intent to Ship\*, and \*Chrome 160 Release Notes\* \*\*Details:\*\* Chromium introduced the \*\*Intent to Prototype\*\* and subsequently the \*\*Intent to Ship\*\*, r...
- [port-authority.dev](https://port-authority.dev/guide) *(port-authority.dev)*
  > \*\*Sources:\*\* Developer articles and messaging guides (such as \*Port Authority's Guide to Message Ports\* and Web Audio design pattern updates) \*\*Details:\*\* Articles exploring cross-context communication highlight that \`AudioWorklet\` now sits on equal ...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/shared-messageport-for-audioworklet/shared-tuning-bus) *(chrome-platform-showcase.com)*
  > Instead of treating message ports as strictly node-to-processor ties, developers can treat the worklet's global scope as an independent messaging target for setup routines, global bus tuning, and stream synchronization
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;protected\] ,...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google Sign in &#9681; Theme chromium / chromium / src / HEAD / . / third\_party / blink / renderer / platform / runtime\_enabled\_features.json5 blob: a2c59f72c2...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src.git - Git at Google](https://chromium.googlesource.com/chromium/src.git/+/refs/heads/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026 09:22:56 -0800 Updated the ch...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17974.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Alex Russell Mon, 09 Nov 2026 11:36:01 -0800 LGTM2; thanks for filing that p...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On Monday, N...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could you please f...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Wed, 04 Nov 2026 11:24:45 -0800 Filed a webkit...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)*
  > …&gt; &gt; Design docs &gt; &gt; https://developer.mozilla.org/docs/Web/API/AudioWorkletGlobalScope/port &gt; &gt; Summary &gt; &lt;strong&gt;Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope&lt;/strong&gt;.
- [Dedicated workers, SharedWorkers, AudioWorklet and Service Workers \| The guide \| Port Authority](https://port-authority.dev/guide/workers) *(port-authority.dev · 2026-12-08T06:13:27)*
  > …on the browser&#x27;s audio thread. Each node has a port for talking to the page, and &lt;strong&gt;newer browsers are adding a shared audioWorklet.port on the scope itself&lt;/strong&gt;. MDN Web Audio API
- [Shared MessagePort for AudioWorklet — Chrome 160 — chrome platform showcase](https://chrome-platform-showcase.com/v160/shared-messageport-for-audioworklet) *(chrome-platform-showcase.com)*
  > Shared MessagePort for AudioWorklet — Chrome 160 — chrome platform showcase one shared channel PER context (AudioContext and OfflineAudioContext alike). Chromium IDL (gitiles main, 2026-11-22): modules/webaudio/audio\_worklet.idl: \[RuntimeEnabled=Audi...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Exp...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google Sign in &#9681; Theme chromium / chromium / src / HEAD / . / third\_party / blink / renderer / platform / runtime\_enabled\_features.json5 blob: ...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src.git - Git at Google](https://chromium.googlesource.com/chromium/src.git/+/refs/heads/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026 09:22:56 -0800 Upda...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17974.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Alex Russell Mon, 09 Nov 2026 11:36:01 -0800 LGTM2; thanks for fil...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could yo...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/pull/2507`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Wed, 04 Nov 2026 11:24:45 -0800 File...

## 📚 Platform Documentation & Specifications

- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [Shared MessagePort for AudioWorklet · Issue #739 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [content/files/en-us/web/api/audioworklet/port/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/audioworklet/port/index.md?plain=1) *(github.com)*
- [Add test for native AudioWorklet.port and @requires\_chrome\_version by sbc100 · Pull Request #27679 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27679) *(github.com)*
- [Add AudioWorklet.port by chicoxyzzy · Pull Request #77679 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/77679) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [AudioWorkletGlobalScope: port](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 13 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5079784523694080" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WebAudio/web-audio-api/issues/2456" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/WebAudio/web-audio-api/pull/2507" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webaudio.github.io/web-audio-api" -site:webaudio.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Shared MessagePort for AudioWorklet" API` — *Core feature API query* (6 returned)
  - `"Shared MessagePort for AudioWorklet" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"audiocontext.audioworklet" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"audioWorklet.port" OR "audioContext.audioWorklet.port" (tutorial OR guide OR "how to")` — *Finds developer tutorials, blog writeups, and migration guides explaining how to pass messages directly to the AudioWorklet using the shared port.* (8 returned)
  - `"audioWorklet.port.postMessage" OR ("AudioWorkletGlobalScope" AND "port.onmessage")` — *Locates practical JavaScript code examples and repository implementations utilizing the shared MessagePort on AudioWorklet and AudioWorkletGlobalScope.* (8 returned)
  - `site:github.com ("emscripten" OR "webaudio") "audioWorklet.port" OR "AudioWorkletGlobalScope.port"` — *Discovers real-world adoption, pull requests, and implementation status across toolchains like Emscripten and web audio engines.* (8 returned)
  - `"AudioWorklet" ("shared MessagePort" OR "audioWorklet.port") ("dummy processor" OR "bootstrap" OR workaround)` — *Surfaces community and standard discussions regarding the removal of dummy bootstrap processors in favor of the standardized shared MessagePort.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "audio-worklet", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "audio-worklet": Chrome 90.5% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5079784523694080)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5079784523694080)
- [Specification](https://webaudio.github.io/web-audio-api/#dom-audioworklet-port)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/446920095)
