# Shared MessagePort for AudioWorklet

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread AudioWorklet and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor only for message passing.

### Motivation

The Web Audio specification defines a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor or AudioWorkletNode only for message passing.  Without this capability, developers have to keep workaround code that instantiates dummy processors solely to transfer initialization data or control messages into the worklet global scope. This adds code complexity and runtime overhead, and prevents cleanup of compatibility hacks in upstream projects.  This change aligns Chromium with the current Web Audio specification and existing interoperable behavior. It also restores compatibility for real-world code that expects audioContext.audioWorklet.port to exist, including Emscripten-generated applications and demos such as the MOD player discussed in the linked issue.  Relevant specification and ecosystem discussion: - https://github.com/WebAudio/web-audio-api/issues/2456 - https://github.com/WebAudio/web-audio-api/pull/2507 - https://github.com/emscripten-core/emscripten/pull/25354

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-09; footprint 245 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The Shared MessagePort for AudioWorklet standardizes direct communication between the main thread (\`AudioWorklet\`) and the execution context (\`AudioWorkletGlobalScope\`) via dedicated \`port\` properties. Aligned with the Web Audio API 1.1 specification and enabled by default in Chrome 160 (with existing implementation in Firefox), it removes the requirement to instantiate dummy \`AudioWorkletProcessor\` nodes solely for message passing or WebAssembly module transfers. Engine consensus is strong across standard groups, with active WebKit standards review currently underway.

### Recommendations
- Actionable Advice: Web audio teams should adopt progressive enhancement by checking \`if ('port' in audioContext.audioWorklet)\` before sending setup payloads directly to the worklet. Maintain fallback bootstrap processor logic for legacy browsers and older WebKit builds until Safari ships support.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open]

## Web-features Group

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 88.1% · Edge 88.1% · Firefox 71.4% · Safari 76.2%; experimental: Chrome 97.6% · Edge 95.2% · Firefox 71.4% · Safari 85.7%
- **Chrome usage:** 0.002% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/5079784523694080) *(img624-dot-cr-status.appspot.com)*
  > The \*\*Shared MessagePort for AudioWorklet\*\* feature introduces a direct, built-in communication channel between the main thread (\`AudioWorklet\`) and the audio execution thread (\`AudioWorkletGlobalScope\`) via a read-only \`port\` property (\`AudioWorklet...
- [chromium.org](https://issues.chromium.org/446920095) *(issues.chromium.org)*
  > Historically, to transfer initial configuration data, environment settings, or WebAssembly (\`.wasm\`) binary modules into an \`AudioWorkletGlobalScope\`, developers were forced to create "bootstrap" or "dummy" \`AudioWorkletProcessor\` / \`AudioWorkletNode...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026 09:22:56 -0800 Updated the ch...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;protected\] ,...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [Chrome features](https://niek.github.io/chrome-features) *(niek.github.io · 2026-10-21T00:00:00)*
  > Shared MessagePort between AudioWorklet and AudioWorkletGlobalScope. &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt;
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On Monday, N...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17974.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Alex Russell Mon, 09 Nov 2026 11:36:01 -0800 LGTM2; thanks for filing that p...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Philip Jägenstedt Wed, 04 Nov 2026 08:22:59 -0800 LGTM1, looks a very straig...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could you please f...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Wed, 04 Nov 2026 11:24:45 -0800 Filed a webkit...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026 09:22:56 -0800 Upda...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email&#160;protected\] Exp...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [Chrome features](https://niek.github.io/chrome-features) *(niek.github.io · 2026-10-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Shared MessagePort between AudioWorklet and AudioWorkletGlobalScope. &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt;
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:36:14 -0800 LGTM3 On...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17974.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Alex Russell Mon, 09 Nov 2026 11:36:01 -0800 LGTM2; thanks for fil...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Philip Jägenstedt Wed, 04 Nov 2026 08:22:59 -0800 LGTM1, looks a v...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17942.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chris Harrelson Wed, 04 Nov 2026 15:39:50 -0800 Actually, could yo...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17941.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/pull/2507`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Wed, 04 Nov 2026 11:24:45 -0800 File...

## 📚 Platform Documentation & Specifications

- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [AudioWorkletGlobalScope: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [AudioWorkletGlobalScope - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope) *(developer.mozilla.org)*
- [content/files/en-us/web/api/audioworklet/port/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/audioworklet/port/index.md?plain=1) *(github.com)*
- [Add test for native AudioWorklet.port and @requires\_chrome\_version by sbc100 · Pull Request #27679 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27679) *(github.com)*
- [\[CI\] Remove \`--enable-experimental-web-platform-features\` from chrome flags by sbc100 · Pull Request #27615 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27615) *(github.com)*
- [\[WasmFS\] Initial OPFS/AccessHandles backend by tlively · Pull Request #16813 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/16813) *(github.com)*
- [\[test\] Fix for get\_chrome\_version under windows. NFC by sbc100 · Pull Request #27735 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27735) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 13 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5079784523694080" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WebAudio/web-audio-api/issues/2456" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/WebAudio/web-audio-api/pull/2507" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webaudio.github.io/web-audio-api" -site:webaudio.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Shared MessagePort for AudioWorklet" API` — *Core feature API query* (6 returned)
  - `"Shared MessagePort for AudioWorklet" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"audiocontext.audioworklet" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Shared MessagePort for AudioWorklet" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"audioContext.audioWorklet.port" OR "AudioWorkletGlobalScope.port" MessagePort` — *Find exact API usage, WebIDL declarations, and code snippets demonstrating the shared MessagePort on AudioWorklet.* (8 returned)
  - `"AudioWorklet" "port" main thread communication guide OR tutorial` — *Discover developer tutorials explaining direct messaging between the main thread and AudioWorkletGlobalScope without bootstrap processors.* (8 returned)
  - `"audioWorklet.port" site:github.com/WebAudio/web-audio-api OR site:github.com/emscripten-core` — *Track specification issues, pull requests, and standard discussions regarding AudioWorklet shared port support.* (8 returned)
  - `"AudioWorklet" "port" emscripten OR webassembly audio` — *Search for real-world application adoption, WebAssembly/Emscripten integration, and MOD player porting stories.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "audio-worklet", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "audio-worklet": Chrome 88.1% passing (stable)*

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
