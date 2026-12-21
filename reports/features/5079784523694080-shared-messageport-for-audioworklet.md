# Shared MessagePort for AudioWorklet

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread AudioWorklet and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor only for message passing.

### Motivation

The Web Audio specification defines a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor or AudioWorkletNode only for message passing.  Without this capability, developers have to keep workaround code that instantiates dummy processors solely to transfer initialization data or control messages into the worklet global scope. This adds code complexity and runtime overhead, and prevents cleanup of compatibility hacks in upstream projects.  This change aligns Chromium with the current Web Audio specification and existing interoperable behavior. It also restores compatibility for real-world code that expects audioContext.audioWorklet.port to exist, including Emscripten-generated applications and demos such as the MOD player discussed in the linked issue.  Relevant specification and ecosystem discussion: - https://github.com/WebAudio/web-audio-api/issues/2456 - https://github.com/WebAudio/web-audio-api/pull/2507 - https://github.com/emscripten-core/emscripten/pull/25354

## Ecosystem Status

- **Momentum:** Moderate (+60 points since 2026-11-30; footprint 295 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The Shared MessagePort for AudioWorklet standardizes direct communication between the main thread and AudioWorkletGlobalScope via dedicated port properties, eliminating the long-standing requirement to instantiate dummy 'bootstrap' processors solely for passing initialization data or WebAssembly modules. The feature has achieved cross-engine consensus: it previously shipped in Firefox 138, rolled out enabled by default in Chrome 160, and recently landed in Safari Technology Preview 257. Developer perception across web audio, web games, and tooling projects is overwhelmingly positive due to the significant cleanup of boilerplate and runtime overhead.

### Recommendations
- Actionable Advice: Developers should adopt progressive enhancement by feature-testing for the presence of audioContext.audioWorklet?.port before dispatching initialization payloads, while retaining fallback bootstrap processor routines for older Safari and Chromium versions. WebAssembly and audio framework maintainers should update their initialization pipelines now, as broad multi-engine baseline availability is imminent.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open]

## Web-features Group

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 71.4% · Safari 81%; experimental: Chrome 97.6% · Edge 97.6% · Firefox 71.4% · Safari 88.1%
- **Chrome usage:** 0.0018% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://20130808.cr-status.appspot.com/feature/5079784523694080?gate=5773264841474048) *(20130808.cr-status.appspot.com)*
  > \*\*Shared MessagePort for AudioWorklet\*\* standardizes direct communication between the main execution thread and the \`AudioWorkletGlobalScope\` via dedicated \`port\` properties (\`audioContext.audioWorklet.port\` on the main thread and \`port\` inside \`Audi...
- [Audio worklet design pattern  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/audio-worklet-design-pattern) *(developer.chrome.com)*
  > The introduction of shared \`MessagePort\` eliminates this workaround, significantly reducing boilerplate code, runtime initialization overhead, and memory complexity across Web Audio applications, WebAssembly audio toolchains, and web-based Digital Au...
- [chromium.org](https://issues.chromium.org/446920095) *(issues.chromium.org)*
  > \*\*Source:\*\* Chrome Platform Status / Chromium Issue Tracker \*\*Overview:\*\* The Chromium project detailed the motivation and technical rollout under the \`AudioWorkletSharedPort\` runtime flag
- [Intent to Prototype: Shared AudioWorklet port](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)*
  > Intent to Prototype: Shared AudioWorklet port Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Shared AudioWorklet port 84 ...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;protected\] ,...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Explainer htt...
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
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could you please f...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On Monday, N...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)*
  > …&gt; &gt; Design docs &gt; &gt; https://developer.mozilla.org/docs/Web/API/AudioWorkletGlobalScope/port &gt; &gt; Summary &gt; &lt;strong&gt;Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)*
  > &lt;strong&gt;Exposes a shared MessagePort on AudioWorklet&lt;/strong&gt; and AudioWorkletGlobalScope. This lets web applications communicate directly
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > The port property &lt;strong&gt;returns a MessagePort that&#x27;s shared between the main thread and the audio worklet scope&lt;/strong&gt;.
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope&lt;/strong&gt;. This lets web applications communicate directly between the main thread…
- [Dedicated workers, SharedWorkers, AudioWorklet and Service Workers \| The guide \| Port Authority](https://port-authority.dev/guide/workers) *(port-authority.dev · 2026-12-08T06:13:27)*
  > …on the browser&#x27;s audio thread. Each node has a port for talking to the page, and &lt;strong&gt;newer browsers are adding a shared audioWorklet.port on the scope itself&lt;/strong&gt;. MDN Web Audio API
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5079784523694080) *(cr-status.appspot.com)*
  > Chrome Platform Status

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Prototype: Shared AudioWorklet port](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Intent to Prototype: Shared AudioWorklet port Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Shared AudioWorkle...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Exp...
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
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could yo...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On...

## 📚 Platform Documentation & Specifications

- [AudioWorklet - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet) *(developer.mozilla.org)*
- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*
- [Shared MessagePort for AudioWorklet · Issue #739 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [content/files/en-us/web/api/audioworklet/port/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/audioworklet/port/index.md?plain=1) *(github.com)*
- [Add AudioWorklet.port by chicoxyzzy · Pull Request #77679 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/77679) *(github.com)*
- [1951240 - Implement AudioWorklet.port](https://bugzilla.mozilla.org/show_bug.cgi?id=1951240) *(bugzilla.mozilla.org)*
- [Add test for native AudioWorklet.port and @requires\_chrome\_version by sbc100 · Pull Request #27679 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27679) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 14 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5079784523694080" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WebAudio/web-audio-api/issues/2456" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/WebAudio/web-audio-api/pull/2507" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webaudio.github.io/web-audio-api" -site:webaudio.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Shared MessagePort for AudioWorklet" API` — *Core feature API query* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"audiocontext.audioworklet" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"audioWorklet.port" postMessage "AudioWorkletGlobalScope"` — *Finds real-world code snippets demonstrating direct message passing between the main thread and AudioWorkletGlobalScope via the shared port.* (8 returned)
  - `"audioWorklet.port" ("AudioWorkletGlobalScope" OR "Web Audio API") (tutorial OR guide)` — *Discovers practical guides and developer blogs explaining how to communicate with AudioWorklet without dummy bootstrap processors.* (8 returned)
  - `"audioWorklet.port" (Emscripten OR WebAssembly OR Wasm)` — *Tracks adoption and removal of initialization workarounds in compiled WebAssembly audio engines and Emscripten runtime libraries.* (8 returned)
  - `"audioWorklet.port" OR "AudioWorklet.port" (site:github.com/WebAudio OR site:issues.chromium.org)` — *Surfaces specification discussions, browser implementation status, and standards feedback across GitHub and Chromium issue trackers.* (8 returned)
  - `"audioWorklet.port" ("Intent to Ship" OR "Chrome" OR "interop") "AudioWorklet"` — *Identifies platform announcements, browser release notes, and cross-browser interoperability tracking for the feature.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "audio-worklet", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "audio-worklet": Chrome 90.5% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5079784523694080)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5079784523694080)
- [Specification](https://webaudio.github.io/web-audio-api/#dom-audioworklet-port)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/446920095)
