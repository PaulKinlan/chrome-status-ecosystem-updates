# 🌐 Chrome Web Platform Ecosystem Report — 2026-W52

> **Generated on:** 2026-12-21 | **Target Milestones:** Chrome 157, 158, 159, 160, 161
> **Search Engine:** Gemini (Google Grounded) + BRAVE | **Analysis Model:** Google Gemini (gemini-3.8-flash) | **AI synthesis:** 49 of 49 features
> **Momentum:** Momentum is the change in footprint since about four weeks ago, in tiers relative to the other features (36 of 49 features have an earlier number to compare with).
> ⏱️ **Partial run:** The crawl reached its 40-minute deadline (42.4 minutes in) and stopped starting features: 49 of 77 were investigated, and the other 28 are not in this report. They come first in the next crawl.

## 📊 Executive Snapshot

| Metric | Count | Description |
| :--- | :--- | :--- |
| **Features Tracked** | `49` | APIs & platform features analyzed across milestones |
| **High Ecosystem Momentum** | `4` | Features in the highest momentum tier (see Methodology) |
| **Multi-Engine Consensus** | `19` | Broad alignment across Chromium, Gecko, and WebKit |
| **Contested / Concerns** | `3` | Features with open vendor or security/privacy objections |
| **New Mentions This Week** | `274` | Net new articles, discussions, or standards updates |

## ⚡ Week-over-Week Ecosystem Deltas

### 🚀 Momentum Shifts

- [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer): Shifted from *Moderate* to **High** momentum
- [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api): Shifted from *Moderate* to **High** momentum
- [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max): Shifted from *Emerging* to **High** momentum
- [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement): Shifted from *High* to **Moderate** momentum
- [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab): Shifted from *High* to **Moderate** momentum
- [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet): Shifted from *High* to **Moderate** momentum
- [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget): Shifted from *High* to **Moderate** momentum
- [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value): Shifted from *Quiet* to **Moderate** momentum
- [Popup Capability Delegation](#5091965583622144-popup-capability-delegation): Shifted from *Quiet* to **Moderate** momentum
- [Disconnect WebSockets on BFCache entry](#5068439115923456-disconnect-websockets-on-bfcache-entry): Shifted from *High* to **Moderate** momentum
- [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes): Shifted from *Quiet* to **Moderate** momentum
- [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers): Shifted from *Quiet* to **Moderate** momentum
- [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries): Shifted from *Moderate* to **Emerging** momentum
- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive): Shifted from *Moderate* to **Emerging** momentum
- [WebTransport congestion control](#5180947573112832-webtransport-congestion-control): Shifted from *Moderate* to **Quiet** momentum
- [Ship anchor-visible and anchor-valid, and deprecate the plural versions](#5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions): Shifted from *Emerging* to **Quiet** momentum

### 📰 Net New Publications & Discussions

- [CSSPseudoElement.selectorText](#5071155760332800-csspseudoelementselectortext): +15 article(s)
- [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer): +4 article(s)
- [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api): +6 article(s)
- [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max): +8 article(s)
- [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement): +4 article(s)
- [Background layer count independence ](#5144333908049920-background-layer-count-independence-): +2 article(s)
- [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab): +2 article(s)
- [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet): +6 article(s)
- [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget): +5 article(s)
- [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value): +7 article(s)

### ✨ Newly Tracked Features

- [CSSOM View geometry utilities](#6015941766807552-cssom-view-geometry-utilities) (Chrome 161, Enabled by default)
- [Creating always-on-top windows](#5200904761507840-creating-always-on-top-windows) (Chrome 157, In developer trial (Behind a flag))

---

## 📋 Features Index

| Feature | Milestone | Category | Momentum | Consensus | Week Delta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [CSSPseudoElement.selectorText](#5071155760332800-csspseudoelementselectortext) | Chrome 160 | `Enabled by default` | **High** | Chromium-Led | ⚡ +15 art / +0 msgs |
| [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer) | Chrome 159 | `Enabled by default` | **High** | Partial Multi-Engine Interest | ⚡ +4 art / +0 msgs |
| [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api) | Chrome 159 | `Enabled by default` | **High** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max) | Chrome 157 | `Enabled by default` | **High** | Partial Multi-Engine Interest | ⚡ +8 art / +0 msgs |
| [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement) | Chrome 157 | `Origin trial` | **Moderate** | Partial Multi-Engine Interest | ⚡ +4 art / +0 msgs |
| [Background layer count independence ](#5144333908049920-background-layer-count-independence-) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab) | Chrome 160 | `Origin trial` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet) | Chrome 160 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +6 art / +0 msgs |
| [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget) | Chrome 157 | `Enabled by default` | **Moderate** | Contested / Concerns Raised | ⚡ +5 art / +0 msgs |
| [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +7 art / +0 msgs |
| [Popup Capability Delegation](#5091965583622144-popup-capability-delegation) | Chrome 157 | `In developer trial (Behind a flag)` | **Moderate** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [Disconnect WebSockets on BFCache entry](#5068439115923456-disconnect-websockets-on-bfcache-entry) | Chrome 157 | `Stepped rollout` | **Moderate** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [WebTransport connection statistics](#5120203192139776-webtransport-connection-statistics) | Chrome 160 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [SharedWorkerConnectEventEmptyStringData](#5142074717503488-sharedworkerconnecteventemptystringdata) | Chrome 160 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](#5124748525830144-serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-network-and-fetch-handler-fetch-requests) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Overscroll Areas](#5261280285949952-overscroll-areas) | Chrome 157 | `Origin trial` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Spec-compliant XML MIME type detection](#5092584283308032-spec-compliant-xml-mime-type-detection) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +6 art / +0 msgs |
| [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +8 art / +0 msgs |
| [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive) | Chrome 159 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [CSSOM View geometry utilities](#6015941766807552-cssom-view-geometry-utilities) | Chrome 161 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [Translator API on Android](#5106126157905920-translator-api-on-android) | Chrome 161 | `Enabled by default` | **Emerging** | Contested / Concerns Raised | ⚡ +12 art / +0 msgs |
| [More specific protocol filtering in Digital Credential API](#6492906882990080-more-specific-protocol-filtering-in-digital-credential-api) | Chrome 161 | `Deprecated` | **Emerging** | Partial Multi-Engine Interest | ⚡ +9 art / +0 msgs |
| [CSS color-mix() with one or more colors](#5009529854099456-css-color-mix-with-one-or-more-colors) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +11 art / +0 msgs |
| [Implement CSS random-item() function](#5168050646155264-implement-css-random-item-function) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +7 art / +0 msgs |
| [WebRTC Encoded Transform: generateKeyFrame](#5191490363064320-webrtc-encoded-transform-generatekeyframe) | Chrome 160 | `In developer trial (Behind a flag)` | **Emerging** | Multi-Engine Consensus | ⚡ +10 art / +0 msgs |
| [js-profiling in dedicated workers](#5159559872249856-js-profiling-in-dedicated-workers) | Chrome 161 | `Origin trial` | **Emerging** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [Creating always-on-top windows](#5200904761507840-creating-always-on-top-windows) | Chrome 157 | `In developer trial (Behind a flag)` | **Emerging** | Chromium-Led | ✨ New |
| [Make timeline names global by default](#6259062047113216-make-timeline-names-global-by-default) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +7 art / +0 msgs |
| [Required RTCSessionDescriptionInit.type](#5108483996385280-required-rtcsessiondescriptioninittype) | Chrome 160 | `In developer trial (Behind a flag)` | **Emerging** | Multi-Engine Consensus | ⚡ +13 art / +0 msgs |
| [Tree-scope animation timeline names ](#5097864555528192-tree-scope-animation-timeline-names-) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](#5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | — |
| [Voice search UI on Chrome for Android (Google App Voice Plate)](#5124733904486400-voice-search-ui-on-chrome-for-android-google-app-voice-plate) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +1 art / +0 msgs |
| [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](#5177569273053184-web-bluetooth-bluetoothremotegattservermaxwritewithoutresponsesize) | Chrome 160 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [WebAppLaunch: user activation on focus-existing launch delivery](#5191118118584320-webapplaunch-user-activation-on-focus-existing-launch-delivery) | Chrome 160 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [WebTransport congestion control](#5180947573112832-webtransport-congestion-control) | Chrome 159 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode) | Chrome 160 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [Prompt API Sampling Mode](#6325545693478912-prompt-api-sampling-mode) | Chrome 160 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | ⚡ +5 art / +0 msgs |
| [Ship anchor-visible and anchor-valid, and deprecate the plural versions](#5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions) | Chrome 157 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Case-sensitive anchor name matching in quirks mode](#5085237991309312-case-sensitive-anchor-name-matching-in-quirks-mode) | Chrome 160 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [CSSImportRule.styleSheet ](#5123480866783232-cssimportrulestylesheet-) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization) | Chrome 160 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [Canvas2D tone mapping](#5077164932333568-canvas2d-tone-mapping) | Chrome 160 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +8 art / +0 msgs |
| [WebTransport Datagram writable streams and prioritization](#5183354944225280-webtransport-datagram-writable-streams-and-prioritization) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | — |
| [Deprecate and remove WebRTC peer connection method](#5160724576993280-deprecate-and-remove-webrtc-peer-connection-method) | Chrome 160 | `Deprecated` | **Quiet** | Multi-Engine Consensus | ⚡ +7 art / +0 msgs |
| [Decisions API](#5155080092385280-decisions-api) | Chrome 157 | `In developer trial (Behind a flag)` | **Quiet** | Chromium-Led | ⚡ +3 art / +0 msgs |

---

## 🔍 Feature Ecosystem Deep Dives

<a id="5071155760332800-csspseudoelementselectortext"></a>
### [CSSPseudoElement.selectorText](https://chromestatus.com/feature/5071155760332800)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5071155760332800](https://chromestatus.com/feature/5071155760332800) · [chromestatuslite.com/feature/5071155760332800](https://chromestatuslite.com/feature/5071155760332800)
- **Specification:** [https://drafts.csswg.org/css-pseudo-4/#dom-csspseudoelement-selectortext](https://drafts.csswg.org/css-pseudo-4/#dom-csspseudoelement-selectortext)
- **Chromium Bug:** [https://issues.chromium.org/567978984](https://issues.chromium.org/567978984)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

CSSPseudoElement is a javascript api that allows some limited interactions with pseudo elements from script. This feature adds a minor improvement, namely selectorText property, that returns the string that could be used to select this pseudo element from CSS.

> **Motivation:** In order to disambiguate pseudo elements (in cases like view transition) it's important that we include more than the base type of the pseudo element, but include the arguments which would be a part of the selector text (e.g. type is ::view-transition-group, but selectorText is ::view-transition-group(foo))

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+170 points since 2026-11-30; footprint 390 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"CSSPseudoElement selectorText chrome intent to ship"`, `"CSSPseudoElement.selectorText"`, `"CSSPseudoElement selectorText webkit mozilla standards position"`
- **Analysis:** CSSPseudoElement.selectorText is a CSSOM enhancement designed to return full, normalized selector strings—including arguments—for parameterized pseudo-elements such as view transition groups or carousel scroll buttons. Chromium leads implementation by enabling it by default in Chrome 160, resolving a long-standing limitation where \`CSSPseudoElement.type\` only returned base keywords. However, full cross-browser interoperability is not yet achieved as WebKit and Mozilla have open standards reviews and have not yet implemented the API.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should treat \`CSSPseudoElement.selectorText\` as a progressive enhancement using runtime property checks (\`'selectorText' in CSSPseudoElement.prototype\`). For cross-browser applications, maintain fallback string parsing or rely on \`CSSPseudoElement.type\` until Firefox and Safari signal implementation schedules.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **15 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."*
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open] 

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5071155760332800) *(cr-status.appspot.com)*
  > \*\*The Problem:\*\* The existing \`CSSPseudoElement.type\` property only exposes the base pseudo-element keyword (such as \`"::view-transition-group"\` or \`"::scroll-button"\`) With the arrival of modern parameterized pseudo-ele...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > With the arrival of modern parameterized pseudo-elements (like View Transitions Level 2 and CSS Carousel scroll markers), scripts could not easily determine the arguments or disambiguate between multiple pseudo-elements ...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/f40JmhUk6Eo) *(groups.google.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status\* and \*Blink-dev Intent to Ship\* Proposed and implemented by Blink engineers (notably Vladimir Levin and Daniil Sakhapov)
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > Officially shipped enabled-by-default in \*\*Chrome 160\*\*
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*Sources:\*\* \*web.dev Blog ("New to the web platform")\* and \*Microsoft Edge 160 Platform Release Notes\* Highlighted in the web platform release notes for \*\*Chrome 160\*\* and \*\*Edge 160\*\* alongside companion CSS additions ...
- [microsoft.com](https://learn.microsoft.com/es-es/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > \*\*Sources:\*\* \*web.dev Blog ("New to the web platform")\* and \*Microsoft Edge 160 Platform Release Notes\* Highlighted in the web platform release notes for \*\*Chrome 160\*\* and \*\*Edge 160\*\* alongside companion CSS additions ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact ema...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Dani...

#### 📚 Platform Documentation & References

- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [w3.org](https://www.w3.org/TR/css-pseudo-4) *(w3.org)*
- [csswg-drafts/css-pseudo-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-pseudo-4/Overview.bs) *(github.com)*
- [github.com](https://github.com/danielsakhapov/CSSPseudoElementDoc) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement) *(developer.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (18 found, 18 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

---

<a id="5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer"></a>
### [Add javascriptURLs option to SanitizerConfig and Sanitizer](https://chromestatus.com/feature/5169798320357376)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5169798320357376](https://chromestatus.com/feature/5169798320357376) · [chromestatuslite.com/feature/5169798320357376](https://chromestatuslite.com/feature/5169798320357376)
- **Specification:** [https://github.com/whatwg/html/pull/12898](https://github.com/whatwg/html/pull/12898)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Closed Without a Position`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/sanitizer) (Chrome: `159`, Firefox: `158`, Safari: `—`) · *group-level data: web-features [`sanitizer`](https://webstatus.dev/features/sanitizer), shared with 3 other ChromeStatus features*

#### 📝 Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

> **Motivation:** Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+110 points since 2026-11-16; footprint 325 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""javascriptURLs" sanitizer api whatwg html 12898"`, `""SanitizerConfig.javascriptURLs""`, `""javascriptURLs" "SanitizerConfig" OR "Sanitizer""`, `""SanitizerConfig" "javascriptURLs" whatwg"`
- **Analysis:** The addition of the javascriptURLs option to SanitizerConfig and Sanitizer regularizes javascript:-URL removal as an explicit, developer-configurable boolean rather than an implicit side-effect of 'safe' Sanitizer methods. Standardized in WHATWG HTML PR #12898, the option defaults to false to disallow execution-bearing URLs, aligning its ergonomics with existing configuration flags like comments and dataAttributes. Implementations have arrived in Firefox 158 and Chrome 159, marking strong two-engine alignment while broader Sanitizer API rollout across all major browsers continues.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams utilizing or prototyping the HTML Sanitizer API should adopt the declarative javascriptURLs configuration property where custom navigation policies are needed. However, because overall Sanitizer API support remains in Limited Availability across the baseline ecosystem—with Safari still finalizing implementation—production web applications should gate usage behind feature detection and maintain established sanitization libraries like DOMPurify as fallbacks.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed] `duplicate`
  > *Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/G0z3rgQNCnY/m/avBt8aE6AAAJ) *(groups.google.com)*
  > Recent updates across web standards, browser releases, and developer documentation highlight the addition of the \*\*\`javascriptURLs\`\*\* option to the HTML Sanitizer API via \*\*WHATWG HTML PR #12898\*\* \*\*Intent to Ship & Rele...
- [bahashwan.dev](https://bahashwan.dev/en/blog/sanitizer-api-javascript-urls) *(bahashwan.dev)*
  > Previously in the Sanitizer API specification, sanitizing \`javascript:\` navigation URLs (such as \`&lt;a href="javascript:..."&gt;\`) was an implicit side effect tied strictly to the method used \*\*"Safe" methods\*\* (e.g., \`Elemen...
- [searchfox.org](https://searchfox.org/firefox-main/source/dom/webidl/Sanitizer.webidl) *(searchfox.org)*
  > \*\*\`SanitizerConfig.javascriptURLs\`\*\* (dictionary option) Moving it to a first-class configuration property aligned it with the existing \`comments\` and \`dataAttributes\` configuration toggles
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*October & November Updates:\*\* web.dev covered the arrival of the \`javascriptURLs\` option as it advanced across engine releases The digests highlighted Firefox 158 introducing \`SanitizerConfig.javascriptURLs\` alongside ...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*October & November Updates:\*\* web.dev covered the arrival of the \`javascriptURLs\` option as it advanced across engine releases The digests highlighted Firefox 158 introducing \`SanitizerConfig.javascriptURLs\` alongside ...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Intent to Ship & Release:\*\* Chrome Platform Status published the Intent to Ship for \`Add javascriptURLs option to SanitizerConfig and Sanitizer\`, noting the feature landed enabled by default in \*\*Chrome 159\*\*

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromest...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > (1 by mozfreddyb) https://gith... - 12904 (by zcorpan) https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/12904 - 12899 (by Ms2ger) https://github.com/whatwg/html/pull/12899 - 12898 (by noamr)…
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > &lt;strong&gt;When javascriptURLs is set to false, unsafe methods will remove javascript URLs from the input&lt;/strong&gt;. In Safe methods javascript URLs always be removed regardless of config.

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `sanitizer` on [wpt.fyi](https://wpt.fyi/results?q=feature:sanitizer) (via webstatus.dev) — stable: Chrome 84.3% · Edge 84.3% · Firefox 36% · Safari 3.9%; experimental: Chrome 84.3% · Edge 84.3% · Firefox 100% · Safari 3.9%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "sanitizer", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "sanitizer": Chrome 84.3% passing (stable))* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5811907077472256-speechrecognitionresult-timestamps-webspeech-api"></a>
### [SpeechRecognitionResult Timestamps (WebSpeech API)](https://chromestatus.com/feature/5811907077472256)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5811907077472256](https://chromestatus.com/feature/5811907077472256) · [chromestatuslite.com/feature/5811907077472256](https://chromestatuslite.com/feature/5811907077472256)
- **Specification:** [https://github.com/WebAudio/web-speech-api/pull/192](https://github.com/WebAudio/web-speech-api/pull/192)
- **Chromium Bug:** [https://crbug.com/528037568](https://crbug.com/528037568)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Closed Without a Position` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/speech-recognition) (Chrome: `139`, Firefox: `160`, Safari: `—`) · *group-level data: web-features [`speech-recognition`](https://webstatus.dev/features/speech-recognition), shared with 8 other ChromeStatus features*

#### 📝 Overview

The Web Speech API currently does not expose the acoustic timing bounds of recognized speech segments, making it difficult to associate transcribed text with media timelines or generate synchronized subtitle cues. We propose adding speechStartTime and speechEndTime (double, in seconds relative to stream start) attributes on the SpeechRecognitionResult interface.

> **Motivation:** The Web Speech API currently does not expose the acoustic start and end timestamps of recognized speech utterances on SpeechRecognitionResult. While SpeechRecognitionEvent.timeStamp conveys when the DOM event occurred, it provides no information about the acoustic boundaries or duration of the speech segment within the source audio stream.  Exposin...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+90 points since 2026-11-16; footprint 315 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** SpeechRecognitionResult Timestamps introduces speechStartTime and speechEndTime attributes to the Web Speech API, enabling precise alignment between transcribed audio and media timelines. Shipping enabled by default in Chrome 159, the addition addresses critical media synchronization use cases such as frame-accurate WebVTT cue generation, click-to-seek transcript navigation, and live WebRTC captioning. Overall engine consensus is high, with Mozilla officially favoring the change and tracking Gecko implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building media players or transcription tools should implement feature detection using \`'speechStartTime' in SpeechRecognitionResult.prototype\` to progressively enable precise timeline seeking and automated VTTCue creation in supported browsers. Applications should maintain DOM event-timestamp fallbacks for browsers where acoustic timestamps are not yet available.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/WebKit/standards-positions/issues/742) [open] 
- **Mozilla:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/mozilla/standards-positions/issues/1483) [closed] 
  > *Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."*

#### 📰 Ecosystem Blogs & Articles

- [Web Speech API](https://webaudio.github.io/web-speech-api) *(webaudio.github.io)*
  > \*\*Timeline Anchor:\*\* Measured in seconds (offsets relative to the session's \`audiostart\` timeline rather than system clock readings), making them immune to system clock drift or processing delay The specification explici...
- [chromestatus.com](https://chromestatus.com/feature/5811907077472256/activity) *(chromestatus.com)*
  > \*\*Event Update:\*\* \`SpeechRecognitionEvent.timeStamp\` is also stamped with the recognition end time on the audio timeline rather than event construction time The Chrome team highlighted that this is an additive, low-risk ...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Chromium officially introduced \`speechStartTime\` and \`speechEndTime\` behind Chrome 159
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > Chromium officially introduced \`speechStartTime\` and \`speechEndTime\` behind Chrome 159 Featured in the Chrome 159 Beta release rundown, spotlighting speech recognition timestamps alongside HTML Sanitizer API updates, cro...
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-159-beta) *(stacklumen.com)*
  > Featured in the Chrome 159 Beta release rundown, spotlighting speech recognition timestamps alongside HTML Sanitizer API updates, cross-origin prerendering, and WebTransport enhancements
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Microsoft Edge integrated the updated Chromium implementation, advising developers to adopt the new properties to replace fragile heuristics when syncing transcribed text with video timelines

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 20...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Feedback so far: Multi-stakeholder feedback: Chromium comments: Positive / In active development &lt;strong&gt;(https://chromestatus.com/feature/5811907077472256)&lt;/strong&gt;
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com · 2026-11-10T00:33:56)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Description: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5811907077472256&lt;/strong&gt;
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17986.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Chris Ha...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Prototype: SpeechRecognitionResult &lt;strong&gt;Timestamps&lt;/strong&gt; · &#x27;Alan Ding&#x27; via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 · \*Contact emails\*…

#### 📚 Platform Documentation & References

- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com)*
- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [SpeechRecognitionResult Timestamps (WebSpeech API) Demo](https://alan33d.github.io/web-speech-demos/live_meeting_recording_demo.html)
- [SpeechRecognitionResult Timestamps (WebSpeech API) Demo](https://alan33d.github.io/web-speech-demos/webrtc_caption_sync_test.html)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speech-recognition` on [wpt.fyi](https://wpt.fyi/results?q=feature:speech-recognition) (via webstatus.dev) — stable: Chrome 42.9% · Edge 57.1% · Firefox 57.1% · Safari 14.3%; experimental: Chrome 57.1% · Edge 57.1% · Firefox 71.4% · Safari 28.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speech-recognition`](https://webstatus.dev/features/speech-recognition), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/63))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/170))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (45 found across 13 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "speech-recognition", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speech-recognition": Chrome 42.9% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="4882016087703552-webgpu-atomic-vec2u-min-max"></a>
### [WebGPU: atomic-vec2u-min-max](https://chromestatus.com/feature/4882016087703552)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4882016087703552](https://chromestatus.com/feature/4882016087703552) · [chromestatuslite.com/feature/4882016087703552](https://chromestatuslite.com/feature/4882016087703552)
- **Specification:** [https://www.w3.org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max](https://www.w3.org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max)
- **Chromium Bug:** [https://crbug.com/453689550](https://crbug.com/453689550)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Positive`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/webgpu) (Chrome: `144`, Firefox: `—`, Safari: `26`) · *group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

#### 📝 Overview

Allows the use of 64-bit atomic minimum and maximum operations on \`atomic&lt;vec2u&gt;\` in WGSL.  This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers.

> **Motivation:** This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers. Not every device that supports 64-bit atomics can support every atomic operation on these types, so this feature is scoped to the min and max operations to deliver broadest reach.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+90 points since 2026-11-16; footprint 270 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The \`WebGPU: atomic-vec2u-min-max\` feature has shipped enabled by default in Chromium (Chrome 157) and is standardized within the W3C WebGPU Shading Language (WGSL) specification. By enabling 64-bit atomic minimum and maximum operations on composite \`atomic&lt;vec2u&gt;\` types, it unlocks modern GPU-driven rendering algorithms—such as visibility buffers and software rasterization—without waiting for full hardware 64-bit integer atomics. Browser consensus is strong across working group members, though ecosystem availability remains tied to underlying GPU hardware support.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building advanced WebGPU compute shaders should treat this as an optional extension, using feature detection via \`adapter.features.has('atomic-vec2u-min-max')\` before requesting it. Renderers should maintain 32-bit fallback pipelines or multi-pass alternatives for devices and browser engines that lack hardware support.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [What's new in WebGPU (Chrome 157-160)  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-webgpu-157-160) *(developer.chrome.com)*
  > The \*\*\`WebGPU: atomic-vec2u-min-max\`\*\* feature introduces 64-bit unsigned integer atomic minimum (\`atomicStoreMin\`) and maximum (\`atomicStoreMax\`) operations in the WebGPU Shading Language (WGSL) \*\*Component 0 (\`.x\`)\*\*: ...
- [imasters.com](https://imasters.com/front-end/webgpu-gains-64-bit-atomics-for-more-complex-shaders-in-chrome-157-160) *(imasters.com)*
  > Because WGSL does not natively support 64-bit integer types (such as \`u64\`), shader authors previously had no direct way to execute 64-bit atomic operations Used in modern GPU-driven geometry pipelines (similar to Unreal...
- [webgpu.report](https://webgpu.report/features/atomic-vec2u-min-max) *(webgpu.report)*
  > This feature uses a two-component 32-bit unsigned vector (\`atomic&lt;vec2u&gt;\` / \`atomic&lt;vec2&lt;u32&gt;&gt;\`) as an 8-byte composite surrogate type \*\*Component 0 (\`.x\`)\*\*: Holds the least significant 32 bits
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/r9D1Z_ZfkLE/m/rVvsln1LCgAJ) *(groups.google.com)*
  > Scoping the WebGPU feature specifically to \*\*min and max\*\* allows WebGPU to deliver broad cross-platform coverage without waiting for universal 64-bit hardware integer support \*\*Summary\*\*: Confirms standardization consen...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Mond...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Mond...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17534.html) *(mail-archive.com)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Alex Russell Wed, 23 Sep 2026 08:27:12 -0700 LGTM2 On Wednes...

#### 📚 Platform Documentation & References

- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [gpuweb/proposals/atomic-64-min-max.md at main · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/blob/main/proposals/atomic-64-min-max.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [2074500 - (webgpu-atomic-vec2u-min-max) WebGPU: support \`atomic-vec2u-min-max\` feature](https://bugzilla.mozilla.org/show_bug.cgi?id=2074500) *(bugzilla.mozilla.org)*
- [No spelling for 64-bit atomic min and max: the WGSL extension \`atomic\_vec2u\_min\_max\` (\`atomic&lt;vec2u&gt;\`, \`atomicStoreMin\`, \`atomicStoreMax\`) and the device feature \`atomic-vec2u-min-max\`, which a compute rasterizer's visibility buffer needs · Issue #2329 · typeshade/typeshade · GitHub](https://github.com/typeshade/typeshade/issues/2329) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- **Chrome usage:** 0.094% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 13 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webgpu", shared with 44 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webgpu": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5657801797009408-connection-allowlists-embedded-enforcement"></a>
### [Connection Allowlists - Embedded Enforcement](https://chromestatus.com/feature/5657801797009408)

- **Milestone:** Chrome 157 (Origin trial)
- **ChromeStatus:** [chromestatus.com/feature/5657801797009408](https://chromestatus.com/feature/5657801797009408) · [chromestatuslite.com/feature/5657801797009408](https://chromestatuslite.com/feature/5657801797009408)
- **Specification:** [https://wicg.github.io/connection-allowlists/#issue-d96e905e](https://wicg.github.io/connection-allowlists/#issue-d96e905e)
- **Browser Signals:** Chrome: `Origin trial` · Firefox: `Positive` · Safari: `No signal`

#### 📝 Overview

Connection Allowlists (https://chromestatus.com/feature/5175745573945344) is a feature designed to provide explicit control over external endpoints by restricting connections initiated via the Fetch API or other web platform APIs from a document or worker. This aspect of the feature extends Connection Allowlists to support embedded enforcement on iFrames and nested documents/workers. This allows the parent document to enforce restrictions on embedded content where they can choose to opt in or not load.  More details on the proposal can be found here: https://github.com/WICG/connection-allowlists

> **Motivation:** This change allows a path for embedded content with local sources such as srcdoc or data: URLS to have Connection Allowlist support. It also allows a parent document to set/enforce restrictions on nested content such as iframes or workers to ensure that they are at least as strict as the policies they in place. This helps ensure that embedded conte...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+70 points since 2026-11-16; footprint 450 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Connection Allowlists - Embedded Enforcement extends browser-level egress network controls to \`&lt;iframe&gt;\` elements and nested contexts, preventing untrusted embedded content (including \`srcdoc\` and \`data:\` URLs) from bypassing data exfiltration policies. While core Connection Allowlists have shipped in Chromium, embedded enforcement is undergoing origin trials in Chrome 157 and Edge under WICG incubation. Cross-engine alignment is encouraging: Mozilla maintains a positive standards position on Connection Allowlists, and WebKit tracks embedded enforcement with an open bug ticket.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams managing high-security web applications should experiment with embedded enforcement in Chromium origin trials to isolate untrusted subframes. Production applications should continue relying on Content Security Policy (\`connect-src\`) as a fallback until embedded enforcement reaches cross-browser interop.
- In active Origin Trial in Chrome 157. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (WebKit): Latest discussion from @mikewest: "A brief update on timing: we're now planning an initial Origin Trial starting in Chrome 147 (https://groups.google.com/a/chromium.org/g/blink-dev/c/lR..."
- Standards Activity (Mozilla): Latest discussion from @evilpie: "Suggested position: positive  #1431..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Connection Allowlists](https://github.com/WebKit/standards-positions/issues/583) [open] 
  > *Latest discussion from @mikewest: "A brief update on timing: we're now planning an initial Origin Trial starting in Chrome 147 (https://groups.google.com/a/chromium.org/g/blink-dev/c/lR..."*
- **Mozilla:** [Connection Allowlists](https://github.com/mozilla/standards-positions/issues/1322) [closed] `position: positive`, `topic: HTTP`, `team: Networking`, `team: Security`
  > *Latest discussion from @evilpie: "Suggested position: positive  #1431..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **WebKit (Safari):** [Bug #336205: \[Connection-Allowlist\] Embedded enforcement (Sec-Required-Connection-Allowlist)](https://bugs.webkit.org/show_bug.cgi?id=336205) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [report-uri.com](https://blog.report-uri.com/connection-allowlist-an-egress-firewall-for-the-browser) *(blog.report-uri.com)*
  > \*\*Connection Allowlists\*\* is a security mechanism designed to provide network-level egress control directly within the browser \*\*Report URI Blog\*\* (\*"Connection Allowlist: an egress firewall for the browser"\*)
- [daily.dev](https://daily.dev/posts/connection-allowlists-secure-your-web-application-s-network-access-3kjg4t73n) *(daily.dev)*
  > \*\*Connection Allowlists\*\* is a security mechanism designed to provide network-level egress control directly within the browser Unlike Content Security Policy (CSP), which focuses broadly on resource loading and execution
- [chrome.com](https://developer.chrome.com/blog/connection-allowlists-origin-trial) *(developer.chrome.com)*
  > Unlike Content Security Policy (CSP), which focuses broadly on resource loading and execution Unlike Content Security Policy (CSP), which focuses broadly on resource loading and execution, Connection Allowlists focus on ...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/lNXWYT9vxyk/m/2X-Jh4PJCAAJ) *(groups.google.com)*
  > \*\*Embedded Enforcement\*\* extends this restriction to \`&lt;iframe&gt;\` elements and nested documents/workers \*\*The Solution:\*\* Embedded Enforcement introduces the \`connectionallowlist\` attribute on \`&lt;iframe&gt;\` elements
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QHhBWQ0oUrA) *(groups.google.com)*
  > \*\*The Problem:\*\* Previously, a parent context could restrict its own outgoing connections, but embedded third-party frames or dynamic \`srcdoc\`/\`data:\` frames could serve as exfiltration bypasses The parent document manda...
- [Connection-Allowlist header, syntax and browser support \| CentralCSP](https://centralcsp.com/en/docs/web-security/policies/connection-allowlist) *(centralcsp.com)*
  > The parent document mandates an allowlist requirement; the framed document must satisfy this requirement (by declaring a matching or stricter policy or responding with an \`Allow-Connection-Allowlist-From\` header naming t...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg16801.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Intent to Prototype: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Connection Allowlists Embedded Enforcement 'Brandon Maslen' via blink-dev...
- [\[blink-dev\] Intent to Experiment: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg17485.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Intent to Experiment: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Connection Allowlists Embedded Enforcement 'Giovanni Del Valle' via bli...
- [Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/44) *(github.com · 2026-10-12T08:23:19)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or w...
- [\[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg17559.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement 'Giovanni Del Valle'...
- [\[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg17697.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement 'Dan Clark' via blin...

#### 📚 Platform Documentation & References

- [Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/44) *(github.com)*
- [GitHub - WICG/connection-allowlists · GitHub](https://github.com/WICG/connection-allowlists) *(github.com)*
- [Add redirect for connection-allowlists by tidoust · Pull Request #31 · WICG/wicg.github.io · GitHub](https://github.com/WICG/wicg.github.io/pull/31) *(github.com)*
- [Connection Allowlists · Issue #1424 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1424) *(github.com)*
- [GitHub - VergeA/connection-allowlists · GitHub](https://github.com/VergeA/connection-allowlists) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 12 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="5144333908049920-background-layer-count-independence-"></a>
### [Background layer count independence ](https://chromestatus.com/feature/5144333908049920)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5144333908049920](https://chromestatus.com/feature/5144333908049920) · [chromestatuslite.com/feature/5144333908049920](https://chromestatuslite.com/feature/5144333908049920)
- **Specification:** [https://drafts.csswg.org/css-values-4/#linked-properties](https://drafts.csswg.org/css-values-4/#linked-properties)
- **Chromium Bug:** [https://issues.chromium.org/issues/40855581](https://issues.chromium.org/issues/40855581)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/background) (Chrome: `1`, Firefox: `3.6`, Safari: `1.3`) · *group-level data: web-features [`background`](https://webstatus.dev/features/background)*

#### 📝 Overview

Makes the computed value of the background-\* longhands keep the number of comma-separated values the author specified, instead of repeating or truncating it to the background-image layer count. Repeating and truncating are used-value behavior: "The computed values of the coordinating list properties are not affected by such truncation or repetition." This feature implements the behavior defined in the https://drafts.csswg.org/css-values-4/ Appendix A.

> **Motivation:** The behavior defined in the "Appendix A: Coordinating List-Valued Properties" of the CSS Values And Units L4 specification has been discussed recently and agreed that it should stand. This makes Chrome the only browser diverging in the specified behavior.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+70 points since 2026-11-16; footprint 220 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Background layer count independence""`, `""Coordinating List-Valued Properties" background computed value"`
- **Analysis:** Background layer count independence aligns Chromium with CSS Values and Units Module Level 4 by ensuring the computed value of background longhands retains the author-specified list length rather than repeating or truncating it to match background-image. Shipped enabled by default in Chrome and Edge 159, this change closes a long-standing engine discrepancy and establishes complete cross-browser consistency. Developer perception is positive, with community consensus welcoming the elimination of computed-style differences across rendering engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: No updates to stylesheet authoring are necessary because the used value that handles visual rendering and painting remains unchanged. However, teams should review snapshot tests, CSS-in-JS libraries, and scripts querying getComputedStyle to ensure they do not expect background-position or other longhands to mirror the layer count of background-image.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/eny3Exk0b8w/m/HiXscXadAgAJ) *(groups.google.com)*
  > \*\*Background layer count independence\*\* addresses a long-standing discrepancy between Chromium and the CSS specification (specifically \*\*CSS Values and Units Module Level 4, Appendix A: Coordinating List-Valued Propertie...
- [Stop Assuming Background Longhands Collapse to the Image Layer Count — Chrome 159 Keeps the Author List \| by Neo Tang \| Nov, 2026 \| Medium](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > \*\*Background layer count independence\*\* addresses a long-standing discrepancy between Chromium and the CSS specification (specifically \*\*CSS Values and Units Module Level 4, Appendix A: Coordinating List-Valued Propertie...
- [chromestatus.com](https://chromestatus.com/feature/5144333908049920?gate=4988223456673792) *(chromestatus.com)*
  > Introduced via Blink by Javier Fernandez (Igalia) under Chromium tracking bug \[#40855581\](https://issues.chromium.org/issues/40855581) Shipped enabled-by-default across Desktop, Android, iOS, and WebView
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Shipped enabled-by-default across Desktop, Android, iOS, and WebView It was categorized alongside other CSS standards fixes (such as \`AccentColor\`/\`AccentColorText\` and \`CSSImportRule.styleSheet\`)
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > Featured in the Chrome beta web platform monthly digest, highlighting the fix for web developers tracking platform interoperability
- [polypane.app](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > Development monitors and blogs (e.g., \*Polypane's Experimental Features tracker\* and \*Swrice\*) flagged \`CSSBackgroundLayerCountIndependence\` as an under-the-hood interoperability win that eliminates cross-browser testing...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact e...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 L...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23...

#### 📚 Platform Documentation & References

- [CSS WG Blog – CSS Values and Units Level 4 WD Updated](https://www.w3.org/blog/CSS/2022/10/19/css-values-4-lcwd) *(w3.org)*
- [Weekly hardening: close the 10-feature coverage gap, fix 3 broken demos, critique batch by PaulKinlan · Pull Request #25 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/25) *(github.com)*
- [\[css-values\]\[css-backgrounds\]\[css-animations\]\[css-transitions\]\[fill-stroke\] How to handle linked list-valued properties? · Issue #7164 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/7164) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 11 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "background", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background": Chrome 99.4% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5136319775899648-opening-links-in-a-split-tab"></a>
### [Opening links in a split tab](https://chromestatus.com/feature/5136319775899648)

- **Milestone:** Chrome 160 (Origin trial) · first listed in Chrome 158
- **ChromeStatus:** [chromestatus.com/feature/5136319775899648](https://chromestatus.com/feature/5136319775899648) · [chromestatuslite.com/feature/5136319775899648](https://chromestatuslite.com/feature/5136319775899648)
- **Specification:** [https://github.com/whatwg/html/pull/13245](https://github.com/whatwg/html/pull/13245)
- **Chromium Bug:** [https://crbug.com/570412924](https://crbug.com/570412924)
- **Browser Signals:** Chrome: `Origin trial` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

> **Motivation:** This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+69 points since 2026-11-16; footprint 275 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The proposal to extend window.open() and introduce a declarative windowfeatures attribute for split tabs is currently in an active Chromium Origin Trial spanning Chrome 160 to Chrome 170. It addresses a long-standing web platform gap where modern browsers offer side-by-side tab tiling to users, but web authors have no programmatic or declarative control to trigger it. While Chromium is aggressively pushing the WHATWG specification pull request and W3C TAG review, neither WebKit nor Gecko has committed to implementation yet.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat split-tab features purely as an optional progressive enhancement, as non-supporting engines will fall back to normal target='\_blank' or window navigation. Teams building complex multi-pane experiences should evaluate the API in Chrome's Origin Trial or Canary flags while avoiding critical UX dependence on side-by-side tiling.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open] 
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open] `venue: Proposal`, `topic: HTML`, `team: DOM`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > However, web developers historically had no way to request or trigger this layout programmatically Standard target keywords (\`\_blank\`, \`\_self\`, \`\_parent\`, \`\_top\`)
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact ema...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact email...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On T...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact ema...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact email...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On T...

#### 📚 Platform Documentation & References

- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Opening links in a split tab Demo](https://mfreed7.github.io/split-tabs/test/demo.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 13 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5079784523694080-shared-messageport-for-audioworklet"></a>
### [Shared MessagePort for AudioWorklet](https://chromestatus.com/feature/5079784523694080)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5079784523694080](https://chromestatus.com/feature/5079784523694080) · [chromestatuslite.com/feature/5079784523694080](https://chromestatuslite.com/feature/5079784523694080)
- **Specification:** [https://webaudio.github.io/web-audio-api/#dom-audioworklet-port](https://webaudio.github.io/web-audio-api/#dom-audioworklet-port)
- **Chromium Bug:** [https://issues.chromium.org/issues/446920095](https://issues.chromium.org/issues/446920095)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/audio-worklet) (Chrome: `66`, Firefox: `76`, Safari: `14.1`) · *group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

#### 📝 Overview

Exposes a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread AudioWorklet and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor only for message passing.

> **Motivation:** The Web Audio specification defines a shared MessagePort on AudioWorklet and AudioWorkletGlobalScope. This lets web applications communicate directly between the main thread and the AudioWorkletGlobalScope without creating a bootstrap AudioWorkletProcessor or AudioWorkletNode only for message passing.  Without this capability, developers have to ke...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+60 points since 2026-11-30; footprint 295 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""audioContext.audioWorklet.port" OR "AudioWorkletGlobalScope.port""`, `""Shared MessagePort for AudioWorklet""`
- **Analysis:** The Shared MessagePort for AudioWorklet standardizes direct communication between the main thread and AudioWorkletGlobalScope via dedicated port properties, eliminating the long-standing requirement to instantiate dummy 'bootstrap' processors solely for passing initialization data or WebAssembly modules. The feature has achieved cross-engine consensus: it previously shipped in Firefox 138, rolled out enabled by default in Chrome 160, and recently landed in Safari Technology Preview 257. Developer perception across web audio, web games, and tooling projects is overwhelmingly positive due to the significant cleanup of boilerplate and runtime overhead.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should adopt progressive enhancement by feature-testing for the presence of audioContext.audioWorklet?.port before dispatching initialization payloads, while retaining fallback bootstrap processor routines for older Safari and Chromium versions. WebAssembly and audio framework maintainers should update their initialization pipelines now, as broad multi-engine baseline availability is imminent.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open] 
  > *Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://20130808.cr-status.appspot.com/feature/5079784523694080?gate=5773264841474048) *(20130808.cr-status.appspot.com)*
  > \*\*Shared MessagePort for AudioWorklet\*\* standardizes direct communication between the main execution thread and the \`AudioWorkletGlobalScope\` via dedicated \`port\` properties (\`audioContext.audioWorklet.port\` on the main ...
- [Audio worklet design pattern  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/audio-worklet-design-pattern) *(developer.chrome.com)*
  > The introduction of shared \`MessagePort\` eliminates this workaround, significantly reducing boilerplate code, runtime initialization overhead, and memory complexity across Web Audio applications, WebAssembly audio toolch...
- [chromium.org](https://issues.chromium.org/446920095) *(issues.chromium.org)*
  > \*\*Source:\*\* Chrome Platform Status / Chromium Issue Tracker \*\*Overview:\*\* The Chromium project detailed the motivation and technical rollout under the \`AudioWorkletSharedPort\` runtime flag
- [Intent to Prototype: Shared AudioWorklet port](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)*
  > Intent to Prototype: Shared AudioWorklet port Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact e...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email...

#### 🔗 Inbound Citations & Reverse Links

- [Intent to Prototype: Shared AudioWorklet port](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Intent to Prototype: Shared AudioWorklet port Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact e...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,

#### 📚 Platform Documentation & References

- [AudioWorklet - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet) *(developer.mozilla.org)*
- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*
- [Shared MessagePort for AudioWorklet · Issue #739 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 71.4% · Safari 81%; experimental: Chrome 97.6% · Edge 97.6% · Firefox 71.4% · Safari 88.1%

#### 🌐 Web-features Group Context

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.0018% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 14 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "audio-worklet", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "audio-worklet": Chrome 90.5% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 1

---

<a id="5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget"></a>
### [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](https://chromestatus.com/feature/5138797158334464)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5138797158334464](https://chromestatus.com/feature/5138797158334464) · [chromestatuslite.com/feature/5138797158334464](https://chromestatuslite.com/feature/5138797158334464)
- **Specification:** [https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#bluetoothremotegattserver](https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#bluetoothremotegattserver)
- **Chromium Bug:** [https://issues.chromium.org/issues/40265040](https://issues.chromium.org/issues/40265040)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Negative` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/web-bluetooth) (Chrome: `70`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

#### 📝 Overview

BluetoothRemoteGATTServer inherits from EventTarget, exposing the standard addEventListener(), removeEventListener(), and dispatchEvent() methods. This enables connection-level events to be dispatched directly on the GATT server.

> **Motivation:** BluetoothRemoteGATTServer represents an active GATT connection and needs to host connection-level events. Making it an EventTarget gives web applications the standard event-listener API needed by events such as the separately proposed maxwritewithoutresponsesizechanged event.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+60 points since 2026-11-16; footprint 220 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Chrome 157 Web Bluetooth BluetoothRemoteGATTServer"`, `"Web Bluetooth Make BluetoothRemoteGATTServer an EventTarget"`, `"BluetoothRemoteGATTServer EventTarget maxwritewithoutresponsesizechanged"`
- **Analysis:** This Web IDL refactor updates \`BluetoothRemoteGATTServer\` to inherit directly from \`EventTarget\`, exposing standard \`addEventListener()\`, \`removeEventListener()\`, and \`dispatchEvent()\` methods on active GATT connections. Shipped in Chromium-based browsers starting with Chrome 157, it establishes a foundational event-listener architecture for handling connection-level events, such as dynamic ATT MTU payload size changes. However, because Web Bluetooth lacks cross-browser consensus, this ergonomic improvement remains restricted to Chromium environments.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web applications should use progressive enhancement and guard GATT server event listeners with standard feature detection on \`navigator.bluetooth\`. When managing BLE devices in Chromium browsers, teams can safely adopt \`server.addEventListener()\` while maintaining fallback logic for legacy browsers or environments without Web Bluetooth.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "It is there now. The JSON is updated every 48 hours. You can tell from the commit log on this repository...."
- Standards Activity (Mozilla): Latest discussion from @qdot: "I do not believe those that would be responsible for management and implementation of WebBluetooth are ready to discuss the viability and company posi..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Bluetooth](https://github.com/WebKit/standards-positions/issues/570) [closed] `position: oppose`, `concerns: privacy`, `concerns: security`, `topic: device apis`, `topic: app-like capabilities`, `from: Google`, `concerns: device independence`
  > *Latest discussion from @annevk: "It is there now. The JSON is updated every 48 hours. You can tell from the commit log on this repository...."*
- **Mozilla:** [Web Bluetooth](https://github.com/mozilla/standards-positions/issues/95) [closed] `venue: W3C CG`, `position: negative`
  > *Latest discussion from @qdot: "I do not believe those that would be responsible for management and implementation of WebBluetooth are ready to discuss the viability and company posi..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5138797158334464/activity) *(chromestatus.com)*
  > \*\*"Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget"\*\* is an architectural Web IDL refactor in the Web Bluetooth API \*\*DevTools & Developer Ergonomics:\*\* Chrome engineers highlighted that this is a purely add...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QM8hDCKgjN0/m/aWFV3Ud2CQAJ) *(groups.google.com)*
  > By making \`BluetoothRemoteGATTServer\` inherit from \`EventTarget\`, developers can now call standard event handling methods directly on GATT server instances This change enables connection-level events (such as MTU payload...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com)*
  > This change enables connection-level events (such as MTU payload size changes or connection updates) to be dispatched directly on the active GATT connection object (\`BluetoothRemoteGATTServer\`) \*\*Release Integration:\*\* S...
- [chromestatus.com](https://chromestatus.com/feature/5177569273053184) *(chromestatus.com)*
  > Making it an \`EventTarget\` establishes the necessary foundation for features like \`maxwritewithoutresponsesizechanged\` (dispatched when Chrome detects changes to the maximum ATT MTU write size) It allows web applications...
- [note.com](https://note.com/vast_flax7410/n/n29cff09ed2e2?hl=en) *(note.com)*
  > \*\*Feature Highlights:\*\* Web platform release notes emphasize that developers no longer need to work around the lack of event targets on GATT servers It allows web applications to dynamically handle GATT server events usi...
- [github.io](https://webbluetoothcg.github.io/web-bluetooth) *(webbluetoothcg.github.io)*
  > \*\*Spec Standardization:\*\* The Web Bluetooth Community Group (\`WebBluetoothCG/web-bluetooth\` PR #672) formally updated the specification so \`BluetoothRemoteGATTServer\` extends \`EventTarget\`

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17579.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Helm...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17633.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebBluetoothCG/web-bluetooth/issues/244) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTService) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTCharacteristic) *(developer.mozilla.org)*
- [Web Bluetooth](https://bluetooth.spec.whatwg.org) *(bluetooth.spec.whatwg.org)*
- [Add BluetoothRemoteGATTServer.maxWriteWithoutResponseSize by hjanuschka · Pull Request #672 · whatwg/bluetooth · GitHub](https://github.com/whatwg/bluetooth/pull/672) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 8

---

<a id="6207138742534144-accentcolor-accentcolortext-follows-accent-color-value"></a>
### [AccentColor & AccentColorText follows accent-color value](https://chromestatus.com/feature/6207138742534144)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6207138742534144](https://chromestatus.com/feature/6207138742534144) · [chromestatuslite.com/feature/6207138742534144](https://chromestatuslite.com/feature/6207138742534144)
- **Specification:** [https://www.w3.org/TR/css-color-4/#css-system-colors](https://www.w3.org/TR/css-color-4/#css-system-colors)
- **Chromium Bug:** [https://issues.chromium.org/issues/536420071](https://issues.chromium.org/issues/536420071)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`

#### 📝 Overview

\`AccentColor\` and \`AccentColorText\` reflect the element's effective \`accent-color\` value instead of only platform-provided system accent colors.  This allows CSS to reference the same colors used by \`accent-color\` styling, making it easier to keep custom styling consistent with form controls and other accented UI. It aligns Chromium's behavior with the CSS Color Module Level 4 specification.

> **Motivation:** Currently, \`AccentColor\` and \`AccentColorText\` keywords have been implemented in a limited capacity for Chromium. They reflect the OS' chosen system accent color when \`accent-color\` is set to \`auto\` and return a default value otherwise.   The CSSWG resolved that the keywords should reflect the value of \`accent-color\`, allowing developers to use the...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+50 points since 2026-11-16; footprint 290 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""AccentColor takes its value from accent-color""`, `""AccentColor" "AccentColorText" "accent-color" css"`, `"site:github.com/WebKit/standards-positions "AccentColor""`
- **Analysis:** Shipping enabled by default in Chrome 159, this update binds the \`AccentColor\` and \`AccentColorText\` system color keywords to the element's computed CSS \`accent-color\` property as defined in CSS Color Module Level 4. The update closes a long-standing ergonomics gap, enabling custom web components to seamlessly coordinate styling with native form controls without relying on redundant CSS variables. Ecosystem consensus is strong following CSS Working Group resolutions, backed by positive stances across browser vendors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can begin adopting \`AccentColor\` and \`AccentColorText\` to pair custom controls with native input accents, but should maintain CSS custom property fallbacks or verify rendering across engines until Gecko and WebKit complete stable parity.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\[CSS Color Module Level 4\] AccentColor takes its value from accent-color](https://github.com/mozilla/standards-positions/issues/1438) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5068127364186112) *(chromestatus.com)*
  > The CSS system color keywords \*\*\`AccentColor\`\*\* and \*\*\`AccentColorText\`\*\* were originally designed to access the user's operating system accent color
- [appspot.com](https://20130808.cr-status.appspot.com/feature/6207138742534144) *(20130808.cr-status.appspot.com)*
  > However, under the \*\*CSS Color Module Level 4\*\* specification, these keywords are defined to dynamically reflect the element's effective \*\*\`accent-color\`\*\* CSS property value (unless overridden in Forced Colors Mode) Wit...
- [loaiamr.com](https://www.loaiamr.com/blog/accentcolor-follows-accent-color-chrome-159) *(loaiamr.com)*
  > However, under the \*\*CSS Color Module Level 4\*\* specification, these keywords are defined to dynamically reflect the element's effective \*\*\`accent-color\`\*\* CSS property value (unless overridden in Forced Colors Mode) His...
- [note.com](https://note.com/vast_flax7410/n/nda9641eaff35?hl=en) *(note.com)*
  > Referencing \`AccentColor\` or \`AccentColorText\` on a custom element would still resolve to the platform/browser default color (e.g., standard OS blue) rather than the CSS-assigned accent Technical commentators have praise...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Announced the rollout of the feature in desktop and Android builds The entry details that the keywords now mirror the element’s computed \`accent-color\` rather than purely platform-provided system colors
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > Featured in the web platform beta and release roundups (alongside features like single-axis scroll snap propagation and background layer count handling) It highlights this change as a major win for form control styling a...

#### 🔗 Inbound Citations & Reverse Links

- [web-features consumers report for 2026-12-01 · Issue #4701 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4701) *(github.com · 2026-12-01T21:57:50)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Chromestatus entries: &lt;strong&gt;accentcolor used by https://chromestatus.com/feature/6207138742534144&lt;/strong&gt;
- [web-features consumers report for 2026-11-01 · Issue #4601 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4601) *(github.com · 2026-11-01T10:49:29)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Chromestatus entries: &lt;strong&gt;accentcolor used by https://chromestatus.com/feature/6207138742534144&lt;/strong&gt;
- [New feature: \`AccentColor\` reflects the computed value of \`accent-color\` · Issue #4285 · web-platform-dx/web-features](https://github.com/web-platform-dx/web-features/issues/4285) *(github.com · 2026-08-31T15:06:04)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > New feature: \`AccentColor\` reflects the computed value of \`accent-color\` · Issue #4285 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You sign...
- [\[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17852.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color 'Alexander Kyereboah' ...
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appear...

#### 📚 Platform Documentation & References

- [web-features consumers report for 2026-12-01 · Issue #4701 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4701) *(github.com)*
- [web-features consumers report for 2026-11-01 · Issue #4601 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4601) *(github.com)*
- [New feature: \`AccentColor\` reflects the computed value of \`accent-color\` · Issue #4285 · web-platform-dx/web-features](https://github.com/web-platform-dx/web-features/issues/4285) *(github.com)*
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)*
- [\`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1361) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [AccentColor & AccentColorText follows accent-color value Demo](https://kyerebo.github.io/demos/system-accent-color/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5091965583622144-popup-capability-delegation"></a>
### [Popup Capability Delegation](https://chromestatus.com/feature/5091965583622144)

- **Milestone:** Chrome 157 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5091965583622144](https://chromestatus.com/feature/5091965583622144) · [chromestatuslite.com/feature/5091965583622144](https://chromestatuslite.com/feature/5091965583622144)
- **Specification:** [https://github.com/WICG/capability-delegation/pull/44](https://github.com/WICG/capability-delegation/pull/44)
- **Chromium Bug:** [https://issues.chromium.org/issues/542314185](https://issues.chromium.org/issues/542314185)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Allows Service Workers to delegate their transient popup capability (acquired from a user interaction like a notification click) to same-origin client windows. This enables client windows to open child (pop-up) windows, such as email previews or chat windows, without being blocked by the popup blocker. This allows developers to take advantage of frame state-sharing performance (e.g. sharing in-memory state via \`window.opener\`), instead of requiring a new top-level browsing context (which is what \`Clients.openWindow\` does).

> **Motivation:** Modern web applications rely on Service Worker Notifications to handle background messaging and push notifications. However, this has introduced a capabilities gap compared to the legacy, document-bound Notifications API. In the legacy API, clicking a notification dispatched an \`onclick\` event directly in the \`Window\` context, which automatically g...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+50 points since 2026-11-16; footprint 260 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Service Worker Capability Delegation for Pop-ups is currently in active prototyping in Chromium (gated behind a feature flag in Chrome 157 developer trials) and is being standardized under the WICG Capability Delegation framework. It addresses a structural capabilities gap by allowing background Service Workers handling notification click events to delegate transient popup privileges to active same-origin client windows via \`postMessage\`. This enables rich web applications to open auxiliary windows with shared context (\`window.opener\`) without resorting to full cold-start bootstraps via \`Clients.openWindow()\`.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should test the feature behind experimental flags in Chromium builds to benchmark performance gains in state-sharing popup flows. For production deployments, teams should maintain a progressive enhancement pattern that gracefully falls back to \`Clients.openWindow()\` when delegation APIs are unsupported.
- Standards Activity (WebKit): Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."
- Standards Activity (Mozilla): Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Service Worker Capability Delegation for Pop-ups](https://github.com/WebKit/standards-positions/issues/735) [open] 
  > *Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."*
- **Mozilla:** [Service Worker Capability Delegation for Pop-ups](https://github.com/mozilla/standards-positions/issues/1474) [open] `venue: W3C CG`, `topic: API`, `team: DOM`
  > *Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."*
- **W3C TAG:** [Other Spec Review: Service Worker Capability Delegation for Pop-ups](https://github.com/w3ctag/design-reviews/issues/1295) [open] `Progress: in progress`, `Review type: later review`, `Venue: WICG`, `Topic: Service Workers`, `Focus: Security (pending)`, `Focus: UX`, `Meeting: Eurasia`
  > *Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5708770829139968) *(chromestatus.com)*
  > \*\*Popup Capability Delegation\*\* (officially standardizing as \*Service Worker Capability Delegation for Pop-ups\*) extends the Web Platform’s \*\*Capability Delegation API\*\*
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/aUrTDlZERkI/m/c0VVZWcSCAAJ) *(groups.google.com)*
  > The recipient window tab then gains the transient permission needed to call \`window.open()\` without triggering the browser's popup blocker \*\*Web Developer Feedback:\*\* Driven by requests from webmail platforms (like Gmail...
- [appspot.com](https://cr-status.appspot.com/feature/5091965583622144/activity) *(cr-status.appspot.com)*
  > \*\*Chromium Intent / Status Track:\*\* Logged under \*Popup Capability Delegation\* (\`CapabilityDelegationPopup\`) \*\*Mozilla / Firefox (\`mozilla/standards-positions#1474\`):\*\* Requested standards position evaluating interop ris...
- [appspot.com](https://www.chromiumdash.appspot.com/commit/ae487f43765b67e65379fa612b72825b5e68ad11) *(chromiumdash.appspot.com)*
  > Blink updates enforce mutual exclusion between \`clients.openWindow()\` and popup delegation so that a single \`notificationclick\` event cannot be abused to launch multiple tabs and popups simultaneously
- [chromestatus.com](https://chromestatus.com/reports/external_reviews/tag) *(chromestatus.com)*
  > \*\*W3C TAG Review (\`w3ctag/design-reviews#1295\`):\*\* Standardizing normative changes across the W3C WebApps Working Group (Service Workers API), WHATWG HTML, and WHATWG Notifications
- [chromestatus.com](https://chromestatus.com/reports/external_reviews/gecko) *(chromestatus.com)*
  > \*\*Mozilla / Firefox (\`mozilla/standards-positions#1474\`):\*\* Requested standards position evaluating interop risk (considered low compatibility risk since it is opt-in for same-origin client communication)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Ready for Developer Testing: Popup Capability Delegation](http://www.mail-archive.com/blink-dev@chromium.org/msg17714.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Ready for Developer Testing: Popup Capability Delegation Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Popup Capability Delegation Chromestatus Mon, 12 Oct 2026 20:30:04 -0700...
- [\[blink-dev\] Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Chromestatus Mon, 03 Aug 2026 15:47:20 -0700 Con...
- [\[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17131.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups 'Dan Murphy' via blink-dev Thu, 06 Aug 2...
- [\[blink-dev\] Re: Ready for Developer Testing: Popup Capability Delegation](http://www.mail-archive.com/blink-dev@chromium.org/msg18105.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Re: Ready for Developer Testing: Popup Capability Delegation Skip to site navigation (Press enter) \[blink-dev\] Re: Ready for Developer Testing: Popup Capability Delegation 'Curtis Caravone' via blink-dev Thu,...
- [Release merge\_pr\_63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63442) *(github.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > Release merge\_pr\_63442 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You ...

#### 📚 Platform Documentation & References

- [Service Worker Capability Delegation for Pop-ups · Issue #735 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/735) *(github.com)*
- [github.com](https://github.com/WICG/capability-delegation/blob/main/explainers/popup-delegation-security-privacy-questionnaire.md) *(github.com)*
- [Other Spec Review: Service Worker Capability Delegation for Pop-ups · Issue #1295 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1295) *(github.com)*
- [Release merge\_pr\_63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63442) *(github.com)*
- [\[Notifications\] SW popup capability delegation by chromium-wpt-export-bot · Pull Request #63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63442) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Popup Capability Delegation Demo](https://googlechrome.github.io/samples/service-worker/capability-delegation-popup/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (49 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (5 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 8

---

<a id="5068439115923456-disconnect-websockets-on-bfcache-entry"></a>
### [Disconnect WebSockets on BFCache entry](https://chromestatus.com/feature/5068439115923456)

- **Milestone:** Chrome 157 (Stepped rollout)
- **ChromeStatus:** [chromestatus.com/feature/5068439115923456](https://chromestatus.com/feature/5068439115923456) · [chromestatuslite.com/feature/5068439115923456](https://chromestatuslite.com/feature/5068439115923456)
- **Specification:** [https://github.com/whatwg/html/pull/12349](https://github.com/whatwg/html/pull/12349)
- **Chromium Bug:** [https://g-issues.chromium.org/issues/467838624](https://g-issues.chromium.org/issues/467838624)
- **Browser Signals:** Chrome: `Stepped rollout` · Firefox: `Positive` · Safari: `Shipped/Shipping`

#### 📝 Overview

Chrome is changing its behavior to allow pages with active WebSocket connections to enter the Back/Forward Cache. To achieve this, active WebSockets are now disconnected when a page is cached. Previously, active WebSocket connections prevented pages from entering BFCache.  To revert to the previous behavior (preventing pages with active WebSockets from entering BFCache), we previously provided a \[BackForwardCacheForWebSocketsAllowed\](https://chromeenterprise.google/policies/#BackForwardCacheForWebSocketsAllowed) policy. Admins can set this policy to \_Disabled\_ , which will prevent breakage in legacy apps that lack WebSocket reconnection logic. This policy will be deprecated in Chrome 157.   For more information on BFCache, see \[Test back/forward cache\](https://developer.chrome.com/docs/devtools/application/back-forward-cache).

> **Motivation:** Currently, any active WebSocket connection forces the browser to discard the page when the user navigates away, preventing it from being stored in the Back/Forward Cache (BFCache).  We are changing this behavior to allow these pages to be cached by closing any active WebSocket connections upon entry. This approach mirrors the behavior for WebTransp...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+40 points since 2026-11-16; footprint 320 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium has transitioned its Back/Forward Cache (BFCache) behavior to disconnect active WebSocket connections upon cache entry rather than disqualifying pages from being cached entirely, with its temporary enterprise policy escape hatch deprecated in Chrome 157. This aligns the WebSocket specification with existing WebTransport mechanics and brings Chromium into harmony with long-standing Safari behavior and an officially positive Mozilla consensus. Developer perception is favorable toward the resulting performance and navigation speedups, though the transition has surfaced breakage in legacy real-time applications and SDKs that lack automatic reconnection logic.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit WebSocket management to ensure clients listen to standard close and error events or hook into the \`pageshow\` lifecycle event (verifying \`event.persisted\`) to reconnect seamlessly. Avoid permanently destroying socket managers or tearing down state inside \`pagehide\` handlers without first checking if the document is being persisted into the cache.
- Standards Activity (Mozilla): Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/WebKit/standards-positions/issues/648) [open] 
- **Mozilla:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/mozilla/standards-positions/issues/1390) [closed] `venue: WHATWG`, `position: positive`, `topic: API`, `team: Networking`
  > *Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."*

#### 📰 Ecosystem Blogs & Articles

- [WebSockets and bfcache: Chrome 150 Still Said 'websocket' — jangwook.net Archive](https://jangwook.net/en/blog/en/websocket-bfcache-eligibility-remeasure) *(jangwook.net)*
  > Historically, an active WebSocket connection was an explicit blocker for Chrome’s \*\*Back/Forward Cache (BFCache)\*\* Because a backgrounded or cached tab cannot maintain a live network socket, Chrome previously discarded t...
- [New in Chrome 149  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-149) *(developer.chrome.com)*
  > Starting in \*\*Chrome 149\*\*, Chrome updated this behavior \*\*Automatic Disconnection\*\*: Instead of rendering a page ineligible for BFCache, the browser automatically closes active WebSocket connections when the page enters...
- [Handling Bfcache With Active WebSocket Connections In React: A Complete Tutorial \| Neuraldemy](https://neuraldemy.com/handling-bfcache-with-active-websocket-connections-in-react) *(neuraldemy.com)*
  > Robust real-time applications with built-in reconnection logic automatically re-establish their sockets upon page restoration (\`pageshow\` event where \`event.persisted === true\`) It provides best-practice code snippets sh...
- [chromestatus.com](https://chromestatus.com/feature/5068439115923456/activity) *(chromestatus.com)*
  > \*\*Enterprise Control & Deprecation\*\*: To accommodate legacy enterprise applications lacking WebSocket reconnect handlers, Google introduced the \`BackForwardCacheForWebSocketsAllowed\` policy to temporarily revert to the o...
- [microsoft.com](https://learn.microsoft.com/ga-ie/deployedge/microsoft-edge-policies/backforwardcacheforwebsocketsallowed) *(learn.microsoft.com)*
  > \*\*Enterprise Control & Deprecation\*\*: To accommodate legacy enterprise applications lacking WebSocket reconnect handlers, Google introduced the \`BackForwardCacheForWebSocketsAllowed\` policy to temporarily revert to the o...
- [whoooop.co.uk](https://whoooop.co.uk/blog/bfcache-not-working) *(whoooop.co.uk)*
  > Prior to this change, active WebSocket interaction with BFCache was undefined in the HTML standard, creating browser divergence: WebKit (Safari) had already been closing WebSockets on entry, while Chromium and Firefox ev...

#### 🔗 Inbound Citations & Reverse Links

- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web...
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window....
- [\[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16328.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Chromestatus Fri, 17 Apr 2026 03:1...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16330.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Adam Rice Fri, 17 Apr 2026...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Monitoring_bfcache_blocking_reasons) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/12085) *(github.com)*
- [github.com](https://github.com/Automattic/jetpack/issues/45149) *(github.com)*
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 11 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 4

---

<a id="5120203192139776-webtransport-connection-statistics"></a>
### [WebTransport connection statistics](https://chromestatus.com/feature/5120203192139776)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5120203192139776](https://chromestatus.com/feature/5120203192139776) · [chromestatuslite.com/feature/5120203192139776](https://chromestatuslite.com/feature/5120203192139776)
- **Specification:** [https://w3c.github.io/webtransport/#dictdef-webtransportconnectionstats](https://w3c.github.io/webtransport/#dictdef-webtransportconnectionstats)
- **Chromium Bug:** [https://issues.chromium.org/issues/573538454](https://issues.chromium.org/issues/573538454)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

WebTransport.getStats() provides asynchronous statistics for an existing connection: round-trip time measurements when available, an estimated sending rate when available, and counts of expired, lost, and dropped datagrams. Statistics remain accessible after the connection closes. Chromium does not currently expose connection byte or packet totals.

> **Motivation:** WebTransport applications need to distinguish connection latency, congestion, and datagram loss or expiration from application-side delays. A single asynchronous call exposes a snapshot of the existing connection's health to help developers adapt sending behavior and troubleshoot problems. It does not create a connection or change how application d...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+40 points since 2026-11-30; footprint 215 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The WebTransport.getStats() method brings standardized, transport-level diagnostics to the Web Platform, exposing critical telemetry such as round-trip times, estimated send rates, and datagram loss or expiration. Following Mozilla's rollout in Firefox 158 and WebKit's underlying implementation, Chrome's enablement by default in version 160 solidifies broad cross-engine consensus. However, implementation completeness currently varies across engines, as Chromium ships an initial subset omitting raw connection byte and packet totals.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt WebTransport.getStats() today as a progressive enhancement to drive adaptive bitrate, dynamic congestion control, and connection health monitoring. Codebases must defensively inspect individual returned dictionary members rather than assuming uniform availability, particularly when querying packet and byte totals that Chromium currently omits.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5120203192139776?gate=6566590270275584) *(chromestatus.com)*
  > \*\*\`WebTransport.getStats()\`\*\* is an asynchronous API designed for real-time web applications (such as low-latency streaming, multiplayer games, and live telemetry) It provides snapshot statistics about the underlying HTT...
- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > \*\*\`WebTransport.getStats()\`\*\* is an asynchronous API designed for real-time web applications (such as low-latency streaming, multiplayer games, and live telemetry)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/5l8SOjnVXXY) *(groups.google.com)*
  > However, implementation coverage varies: while the W3C spec includes full packet and byte counts, Chromium’s current implementation omits full connection byte/packet totals, requiring developers to inspect optional prope...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Focus\*\*: Ecosystem milestone announcements \*\*Summary\*\*: Highlights browser shipping milestones, noting Firefox 158's release of \`WebTransport.getStats()\`
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact ema...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact ema...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGT...
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#stats`)*
  > &lt;strong&gt;https://github.com/w3c/webtransport/blob/main/explainer.md&lt;/strong&gt; · The discussions on side-channel ... based on WebTransportConnectionStats are a reasonable starting point.

#### 📚 Platform Documentation & References

- [content/files/en-us/web/api/webtransport/getstats/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [Return the rejected promise from getStats() for failed transports by JinDX · Pull Request #824 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/824) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [WebTransport connection statistics Demo](https://github.com/MicrosoftEdge/Demos/tree/main/webtransport-getstats)
- [WebTransport connection statistics Demo](https://microsoftedge.github.io/Demos/webtransport-getstats)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5142074717503488-sharedworkerconnecteventemptystringdata"></a>
### [SharedWorkerConnectEventEmptyStringData](https://chromestatus.com/feature/5142074717503488)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5142074717503488](https://chromestatus.com/feature/5142074717503488) · [chromestatuslite.com/feature/5142074717503488](https://chromestatuslite.com/feature/5142074717503488)
- **Specification:** [https://html.spec.whatwg.org/multipage/workers.html#run-a-worker](https://html.spec.whatwg.org/multipage/workers.html#run-a-worker)
- **Chromium Bug:** [https://crbug.com/583449815](https://crbug.com/583449815)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`

#### 📝 Overview

The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec.

> **Motivation:** The HTML spec requires the data attribute of the SharedWorker connect event to be initialized to the empty string, but Chromium did not initialize it that way, so its behavior differed from the spec and from Firefox and Safari.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+30 points since 2026-11-30; footprint 170 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"SharedWorker connect event data empty string null"`, `""SharedWorkerConnectEventEmptyStringData""`
- **Analysis:** The SharedWorkerConnectEventEmptyStringData change resolves a long-standing spec non-conformance where Chromium initialized the SharedWorker \`connect\` event's \`data\` property to \`null\` instead of an empty string. Shipping enabled by default in Chrome 160, this brings Chromium into full alignment with the WHATWG HTML standard and harmonizes behavior across all major browser engines. Developer perception is largely passive, as this addresses an edge-case inconsistency with minimal web compatibility risk.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams utilizing SharedWorkers should audit connection event handlers to ensure code does not strictly assert \`event.data === null\`, opting instead to rely purely on \`event.ports\[0\]\` for port negotiation. No polyfills or branching logic are needed, as all modern engines now treat initial connection data consistently.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > \*\*SharedWorkerConnectEventEmptyStringData\*\* is a web-platform conformance fix in the Chromium engine that aligns the initialization of the \`connect\` event in Shared Workers with the WHATWG HTML standard When a script con...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*SharedWorkerConnectEventEmptyStringData\*\* is a web-platform conformance fix in the Chromium engine that aligns the initialization of the \`connect\` event in Shared Workers with the WHATWG HTML standard However, Chromium...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > The internal runtime-enabled feature flag and kill switch for this update was named \`SharedWorkerConnectEventEmptyStringData\`
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488/activity) *(cr-status.appspot.com)*
  > It notes no activation risk or deprecation concerns, as it resolves a long-standing cross-browser delta to match existing Safari and Firefox implementations Because checking \`e.data === null\` on initial connection was ra...
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null&lt;/strong&gt;, as per the HTML spec. # This feature was specified in this Spec.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...

#### 📚 Platform Documentation & References

- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*
- [Remove shared workers? · Issue #315 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/315) *(github.com)*
- [BUG-867 — событие \`connect\` у \`SharedWorkerGlobalScope\` не \`MessageEvent\` и не несёт \`data === ''\` · Issue #49 · LearnJava/lumen-browser](https://github.com/LearnJava/lumen-browser/issues/49) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 10 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5112398709129216-prerendering-cross-origin-iframes"></a>
### [Prerendering cross-origin iframes](https://chromestatus.com/feature/5112398709129216)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5112398709129216](https://chromestatus.com/feature/5112398709129216) · [chromestatuslite.com/feature/5112398709129216](https://chromestatuslite.com/feature/5112398709129216)
- **Specification:** [https://wicg.github.io/nav-speculation/prerendering.html](https://wicg.github.io/nav-speculation/prerendering.html)
- **Chromium Bug:** [https://issues.chromium.org/issues/440387014](https://issues.chromium.org/issues/440387014)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/speculation-rules) (Chrome: `109`, Firefox: `—`, Safari: `27.3`) · *group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

#### 📝 Overview

Prerenders cross-origin iframes with an opt-in response header.    Browsers will now prerender all cross-origin frames if the top-level frame's HTTP response includes the Supports-Loading-Mode: prerender-cross-origin-frames.

> **Motivation:** By default, navigational prerendering delays the loading of all cross-origin iframes until the referring page activates the prerendered page.  However, there are some cases where cross-origin iframes are particularly important to an application, such that delaying them negates many of the benefits of prerendering.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+20 points since 2026-11-16; footprint 375 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Prerendering cross-origin iframes""`, `""prerender-cross-origin-frames""`
- **Analysis:** Prerendering cross-origin iframes addresses a major limitation in speculative navigation by letting pages opt in—via the HTTP response header 'Supports-Loading-Mode: prerender-cross-origin-frames'—to loading vital cross-origin embeds during a prerender rather than delaying them until activation. The feature has shipped enabled by default in Chromium-based browsers like Chrome and Edge 159 following successful origin trials. However, cross-engine adoption remains unilateral, as neither WebKit nor Gecko has implemented or formally endorsed the mechanism.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams running shell architectures or critical cross-origin embedded widgets can safely deploy the 'Supports-Loading-Mode: prerender-cross-origin-frames' HTTP header today as a non-breaking progressive enhancement for Chromium users. Non-supporting engines and older clients will simply ignore the header and defer iframe loading until activation without runtime errors.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Prerendering cross-origin iframes](https://github.com/WebKit/standards-positions/issues/636) [open] 
- **Mozilla:** [Prerendering cross-origin iframes](https://github.com/mozilla/standards-positions/issues/1376) [open] 
- **W3C TAG:** [Incubation: Prerendering cross-origin iframes](https://github.com/w3ctag/design-reviews/issues/1207) [closed] `Resolution: satisfied`, `Review type: CG early review`, `Venue: WICG`, `Topic: privacy`, `Missing: Multi-stakeholder support`
  > *Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/0jYzrf5N_H4/m/Qdj3Fy0RAgAJ) *(groups.google.com)*
  > Explains how to inspect and debug speculative iframe prerendering in the \*\*Chrome DevTools Application panel\*\* under \*Preloading &gt; Speculations\* \*\*Focus:\*\* Browser rollout milestones and origin trial outcomes
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/t8qFaLM4okQ/m/FT3Xy8klAAAJ) *(groups.google.com)*
  > \*\*Focus:\*\* Browser rollout milestones and origin trial outcomes Tested across Chrome desktop and Android releases via Origin Trials (milestones 147–152+) to gather real-world developer telemetry
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Con...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 ...

#### 🔗 Inbound Citations & Reverse Links

- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Con...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 ...
- [Intent to Experiment: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyGHPL8Z6IY) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Experiment: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to...

#### 📚 Platform Documentation & References

- [w3.org](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1207) *(tag-github-bot.w3.org)*
- [Prerendering cross-origin iframes · Issue #34 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/34) *(github.com)*
- [GitHub - WICG/nav-speculation: Proposal to enable privacy-enhanced preloading · GitHub](https://github.com/WICG/nav-speculation) *(github.com)*
- [GitHub - victorhuangwq/prerender-test · GitHub](https://github.com/victorhuangwq/prerender-test) *(github.com)*
- [Prerendering cross-origin iframes · Issue #636 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/636) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speculation-rules` on [wpt.fyi](https://wpt.fyi/results?q=feature:speculation-rules) (via webstatus.dev) — stable: Chrome 75.6% · Edge 93.6% · Firefox 0.2% · Safari 27.3%; experimental: Chrome 76.9% · Edge 94.2% · Firefox 34.9% · Safari 27.3%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

- **Chrome usage:** 0.12% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/317))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/620)) · concerns: `complexity`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "speculation-rules", shared with 15 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speculation-rules": Chrome 75.6% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

---

<a id="5086608215900160-scroll-snap-for-single-axis-scroll-containers"></a>
### [Scroll snap for single-axis scroll containers](https://chromestatus.com/feature/5086608215900160)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5086608215900160](https://chromestatus.com/feature/5086608215900160) · [chromestatuslite.com/feature/5086608215900160](https://chromestatuslite.com/feature/5086608215900160)
- **Specification:** [https://drafts.csswg.org/css-scroll-snap-1](https://drafts.csswg.org/css-scroll-snap-1)
- **Chromium Bug:** [http://crbug.com/473576119](http://crbug.com/473576119)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/scroll-snap) (Chrome: `69`, Firefox: `68`, Safari: `11`) · *group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

#### 📝 Overview

This feature lets a single-axis scroll container (for example, one with overflow: auto clip) handle scroll snap area propagation and alignment separately for each axis.  Single-axis scroll containers are now supported (https://chromestatus.com/feature/5067363861004288). Without this feature, such a container captures a snap area on both axes, even the axis it can't scroll. The snap area then can't align on that axis.  With this feature, if a snap area sets alignment on both axes, the single-axis container handles only the axis it scrolls. The other axis goes up to the nearest ancestor scroll container that scrolls in that direction.

> **Motivation:** This is part of the single-axis scroll container feature (https://github.com/explainers-by-googlers/single-axis-scroll-containers) to align the scroll snap behavior with the sticky header in a single-axis scroll container.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+20 points since 2026-11-16; footprint 190 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The 'Scroll snap for single-axis scroll containers' feature enhances CSS Scroll Snap Level 1 by allowing single-axis scrollers (such as \`overflow: auto clip\`) to handle snap alignments independently per axis, propagating unused orthogonal snap requirements up to ancestor containers. Shipping enabled by default in Chrome 159, the feature addresses longstanding layout friction with nested carousels and complex sticky tables. However, while Chromium has pushed the specification forward, cross-engine interoperability remains in its early stages.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should adopt this feature using progressive enhancement techniques, ensuring layouts gracefully degrade to standard two-axis snapping or un-snapped scrolling in older or non-Chromium engines. Teams building complex components like sticky data tables or nested horizontal carousels should test single-axis snap behavior in Chrome 159+ while tracking Gecko and WebKit progress.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open] `topic: css`, `venue: W3C CSS WG`
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open] `topic: CSS`
  > *Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/release-notes/156) *(chromestatus.com)*
  > \*\*"Scroll snap for single-axis scroll containers"\*\* is an enhancement to the CSS Scroll Snap Module (specifically \`css-scroll-snap-1\`) designed to work seamlessly alongside \*\*single-axis scroll containers\*\* (e.g., contai...
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-159-beta) *(stacklumen.com)*
  > \*\*Release Coverage:\*\* The feature formally entered testing in the \*\*Chrome 159 Beta\*\* and is shipping enabled-by-default in \*\*Chrome 159\*\*
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Release Notes Detail:\*\* Chrome's release notes highlight this as a complementary release to single-axis scroll containers (which began rolling out in Chrome 156) The notes clarify that developers no longer have to worr...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*"New to the Web Platform" (web.dev):\*\* Featured in web.dev’s monthly platform roundup covering browser beta features The post categorizes "scroll snap propagation for single-axis scroll containers" alongside foundation...
- [web.dev](https://web.dev/blog/web-platform-08-2026) *(web.dev)*
  > The post categorizes "scroll snap propagation for single-axis scroll containers" alongside foundational layout refinements (such as \`overflow: auto clip\`, \`scroll-axis-lock\`, and background layer count independence), emp...
- [webkit.org](https://webkit.org/standards-positions) *(webkit.org)*
  > \*\*WebKit Standards Positions:\*\* Issue \*\*#712\*\* on \`WebKit/standards-positions\` \*\*Consensus:\*\* Both Apple (WebKit) and Mozilla generally welcomed the change

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Feedback so far: Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5086608215900160&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [w3.org](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #712 · WebKit/standards-positions](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.4% · Edge 87.2% · Firefox 82.4% · Safari 75%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 90% · Safari 77.1%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- **Chrome usage:** 0.21% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-snap", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-snap": Chrome 90.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

---

<a id="5124748525830144-serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-network-and-fetch-handler-fetch-requests"></a>
### [ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](https://chromestatus.com/feature/5124748525830144)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5124748525830144](https://chromestatus.com/feature/5124748525830144) · [chromestatuslite.com/feature/5124748525830144](https://chromestatuslite.com/feature/5124748525830144)
- **Specification:** [https://w3c.github.io/ServiceWorker/#dom-routersourceenum-race-network-and-fetch-handler](https://w3c.github.io/ServiceWorker/#dom-routersourceenum-race-network-and-fetch-handler)
- **Chromium Bug:** [https://crbug.com/584504247](https://crbug.com/584504247)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/service-workers-static-routes) (Chrome: `123`, Firefox: `—`, Safari: `27`) · *group-level data: web-features [`service-workers-static-routes`](https://webstatus.dev/features/service-workers-static-routes)*

#### 📝 Overview

When a Service Worker matches a Static Routing rule with 'race-network-and-fetch-handler' and calls fetch(event.request) inside its fetch handler, Chromium deduplicates the network request. If that raced request is cancelled before response headers arrive (net::ERR\_ABORTED)—for example, when an offline fallback timer resolves event.respondWith() first or the navigation is aborted—Chromium now rejects the fetch(event.request) promise with TypeError("The service worker race-network-and-fetch-handler request was cancelled before 'fetch()' settled.") instead of the generic TypeError("Failed to fetch"). This matches Service Worker Navigation Preload (event.preloadResponse) and allows web applications to distinguish expected pre-settlement race cancellations from genuine network errors.  Note: This is a small behavioral refinement to the already-shipped Service Worker Static Routing API with no IDL or specification changes. Because web applications may observe the updated TypeError message string, we are sending an Intent to Ship directly for web compatibility review.

> **Motivation:** In Service Worker Navigation Preload (event.preloadResponse), Chromium already distinguishes pre-settlement cancellation (net::ERR\_ABORTED) from genuine network failures by rejecting event.preloadResponse with "The service worker navigation preload request was cancelled before 'preloadResponse' settled.". Offline-capable web applications migrating ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+20 points since 2026-11-16; footprint 110 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""kServiceWorkerRaceNetworkRequestAbortedErrorMessage""`, `""The service worker race-network-and-fetch-handler request was cancelled before""`, `""ServiceWorker Static Routing" "race-network-and-fetch-handler" "TypeError""`, `""service worker static routing" site:github.com/mozilla/standards-positions"`, `""service worker static routing" site:github.com/WebKit/standards-positions"`
- **Analysis:** Shipped enabled by default in Chromium 159 across Google Chrome and Microsoft Edge, this refinement replaces the generic TypeError("Failed to fetch") with an explicit cancellation message when deduplicated race-network-and-fetch-handler requests abort before headers settle. The update mirrors existing Service Worker Navigation Preload behavior to prevent false-positive error reporting during offline fallback races. However, it remains a Chromium-specific behavioral adjustment, with overall cross-engine interoperability for the static routing specification still in limited availability.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams migrating from Navigation Preload to Static Routing can immediately leverage this message in telemetry filters to silence expected race-cancellation noise in Chromium browsers. Because Safari and Firefox do not emit this distinct message, always write defensive error handlers that treat string matching as a progressive diagnostic enhancement rather than hard branching logic.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > When \`fetch(event.request)\` is called within the handler, Chromium deduplicates the network request rather than making a duplicate call Previously, if that raced network request was aborted before response headers arrive...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > This behavior mirrors Service Worker Navigation Preload (\`event.preloadResponse\`) and enables service workers to differentiate expected, pre-settlement race cancellations from genuine network failures without introducing...
- [appspot.com](https://chromiumdash.appspot.com/commit/e825fb43d6f9d1e994a5dcf3c45df0f3437097d1) *(chromiumdash.appspot.com)*
  > The change was implemented in Blink’s \`FetchManager::Loader::DidFail()\` under the feature flag \`kServiceWorkerRaceNetworkRequestAbortedErrorMessage\`
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/common/features.cc) *(chromium.googlesource.com)*
  > The change was implemented in Blink’s \`FetchManager::Loader::DidFail()\` under the feature flag \`kServiceWorkerRaceNetworkRequestAbortedErrorMessage\` Chromium commits indicate this dedicated message serves to align static...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (49 found across 12 planned queries, 9 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "service-workers-static-routes" has no test results)* · `Sources cited by the AI synthesis` (5 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5261280285949952-overscroll-areas"></a>
### [Overscroll Areas](https://chromestatus.com/feature/5261280285949952)

- **Milestone:** Chrome 157 (Origin trial)
- **ChromeStatus:** [chromestatus.com/feature/5261280285949952](https://chromestatus.com/feature/5261280285949952) · [chromestatuslite.com/feature/5261280285949952](https://chromestatuslite.com/feature/5261280285949952)
- **Specification:** [https://github.com/w3c/csswg-drafts/pull/14532](https://github.com/w3c/csswg-drafts/pull/14532)
- **Chromium Bug:** [https://issues.chromium.org/443719046](https://issues.chromium.org/443719046)
- **Browser Signals:** Chrome: `Origin trial` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

This feature adds a set of primitives to allow elements to anchor to overscroll areas of other elements. It further allows these elements to be revealed with swipe gestures, similar to scrollers.

> **Motivation:** The web provides a rich set of animation properties and tie-ins to scrolling. What appears to be missing from the set is gesture interaction that allows content to be moved around in response to user swiping on the screen. For example, things like sidebar menu or pull to refresh are awkward to express today without script. Notably, it is possibly t...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+12 points since 2026-11-16; footprint 187 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Overscroll Areas feature—incubated within Open UI as Declarative Overscroll Actions and specified in CSS Overscroll Behavior Module Level 2—enables pure HTML/CSS swipe menus, pull-to-refresh zones, and bottom sheets without JavaScript gesture listeners. Chromium is actively advancing the primitive through an Origin Trial starting in Chrome 157, driven by strong developer demand for off-main-thread gesture physics. However, cross-browser standard consensus remains early, as Mozilla Gecko and WebKit Safari have not yet posted formal positions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams should test the feature in Chrome Canary or via Origin Trials to evaluate declarative gesture semantics and accessibility integration for PWAs and web apps. Production implementations should rely on progressive enhancement, retaining accessible button-based triggers or JavaScript fallbacks until engine baseline support matures.
- In active Origin Trial in Chrome 157. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "A first look at native swipe menus with overscroll area in HTML" (1 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [A first look at native swipe menus with overscroll area in HTML](https://news.ycombinator.com/item?id=50698957) — *Hacker News (1 pts, 0 comments)*

#### 📰 Ecosystem Blogs & Articles

- [A first look at native swipe menus with overscroll area in HTML](https://utilitybend.com/blog/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html) *(utilitybend.com · 2026-11-30T12:32:06Z)*
- [CSS Overscroll Behavior Module Level 2](https://drafts.csswg.org/css-overscroll-2) *(drafts.csswg.org)*
  > The \*\*Overscroll Areas\*\* feature (part of the \*CSS Overscroll Behavior Module Level 2\* and the \*Declarative Overscroll Actions\* proposal by Open UI) adds native HTML and CSS primitives to allow elements to anchor into th...
- [vnaumenko.ru](https://vnaumenko.ru/en/blog/native-swipe-menus-overscrollarea) *(vnaumenko.ru)*
  > It enables UI patterns like \*\*swipe-to-reveal side menus, pull-down notification shades, pull-to-refresh zones, and bottom sheets\*\* entirely in pure HTML and CSS—without requiring JavaScript touch gesture listeners or he...
- [daily.dev](https://daily.dev/posts/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html-bmgf28n3p) *(daily.dev)*
  > \*\*Overview:\*\* A detailed deep-dive into hands-on implementation using experimental flags in Chrome Canary Explores smooth scrolling behaviors using \`scroll-behavior: smooth\` so button triggers slide smoothly, and shows h...
- [master.dev](https://blog.master.dev/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html) *(blog.master.dev)*
  > Demonstrates building a top notification shade and side navigation menu with HTML markup \*\*Synergy with Modern Web Standards:\*\* The developer community highlights how cleanly this feature integrates with other recent web...
- [\[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17620.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Overscroll Areas Chromestatus Wed, 30 Sep 2026 12:21:40 -0700 Contact emails \[email&#160;protecte...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17620.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Overscroll Areas Chromestatus Wed, 30 Sep 2026 12:21:40 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Ready for Developer Testing: Overscroll Gestures](http://www.mail-archive.com/blink-dev@chromium.org/msg16333.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Chromestatus Fri, 17 Apr 2026 11:44:16 -0700 Contact emails ...
- [\[blink-dev\] Intent to Prototype: Overscroll Gestures](https://www.mail-archive.com/blink-dev@chromium.org/msg14574.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Intent to Prototype: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Overscroll Gestures Chromestatus Mon, 08 Sep 2025 07:53:42 -0700 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17624.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Chris Harrelson Wed, 30 Sep 2026 13:09:38 -0700 LGTM On Wed, Sep 30, 202...
- [Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1053) *(github.com · 2026-07-29T18:36:22)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to r...

#### 📚 Platform Documentation & References

- [Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1053) *(github.com)*
- [Overscroll areas · Issue #4707 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4707) *(github.com)*
- [design-reviews#1228: Other Spec Review: overscroll-behavior: chain](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1228) *(tag-github-bot.w3.org)*
- [\[scroll-animations?\] Proposal: Add overscroll gestures with ability to reveal elements · Issue #12750 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/12750) *(github.com)*
- [\[css-overscroll-2\] \`overscroll-container-type\` does not allow mixing \`push\` and \`overlay\` types for distinct overscroll areas in one single overscroll container · Issue #14715 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14715) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Overscroll Areas Demo](https://flackr.github.io/web-demos/html/overscrollcontainer)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 1 verified) · `Standards Positions` (1 found, 0 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5092584283308032-spec-compliant-xml-mime-type-detection"></a>
### [Spec-compliant XML MIME type detection](https://chromestatus.com/feature/5092584283308032)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5092584283308032](https://chromestatus.com/feature/5092584283308032) · [chromestatuslite.com/feature/5092584283308032](https://chromestatuslite.com/feature/5092584283308032)
- **Specification:** [https://mimesniff.spec.whatwg.org/#xml-mime-type](https://mimesniff.spec.whatwg.org/#xml-mime-type)
- **Chromium Bug:** [https://issues.chromium.org/issues/362282752](https://issues.chromium.org/issues/362282752)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Support`

#### 📝 Overview

To fully align with Web standards, Chrome is updating how it detects \[XML MIME\](https://www.rfc-editor.org/info/rfc7303/) types. Chrome will now recognize valid MIME types whose subtype ends in \`+xml\` as XML across Chrome and Android WebView, including non-application types such as \`text/example+xml\` and \`image/example+xml\`.  For these responses, \`PerformanceResourceTiming.contentType\` returns application/xml. The value for image/svg+xml remains unchanged.  Enterprise web applications that rely on previous \`contentType\` values may observe behavior changes. Chrome Actor also uses this shared XML classification for dangerous MIME type navigation checks, so it may block navigations to additional non-application +xml responses. Admins should check whether their applications depend on these MIME types or the previous \`contentType\` values.

> **Motivation:** Chromium’s blink::IsXMLMimeType helper previously applied generic +xml suffix matching only to application/\\\* MIME types. The WHATWG MIME Sniffing Standard defines XML MIME types to include valid MIME types whose subtype ends in +xml, regardless of their top-level type.  The standard’s MIME minimization algorithm preserves image/svg+xml and returns...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+10 points since 2026-11-30; footprint 300 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""blink::IsXMLMimeType" OR "IsXMLMIMEType" "PerformanceResourceTiming""`, `""Spec-compliant XML MIME type detection" OR "SpecCompliantXmlMimeTypes""`, `""PerformanceResourceTiming.contentType" "xml" mime sniffing"`
- **Analysis:** Chromium 160 updates the internal XML detection logic to recognize all valid MIME types ending in the '+xml' suffix—regardless of top-level type, such as text/\*+xml or image/\*+xml—fully aligning with the WHATWG MIME Sniffing Standard. For affected responses, 'PerformanceResourceTiming.contentType' now reports the minimized 'application/xml' value, and shared navigation safety guards apply XML checks more consistently. Cross-engine consensus remains strong, as both WebKit and Gecko previously backed the WHATWG MIME minimization behavior for Resource Timing.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining Real User Monitoring (RUM) libraries or enterprise intranet applications should audit client-side parsers consuming 'PerformanceResourceTiming.contentType' to handle 'application/xml' returned for non-application '+xml' payloads. Administrators should also verify navigation workflows involving custom XML subtypes to ensure tightened navigation guards do not interrupt expected download or viewing behaviors.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed] `position: support`, `topic: performance`, `concerns: privacy`, `venue: WHATWG Fetch Workstream`, `from: Google`
  > *Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."*
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed] `position: positive`
  > *Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > Under the \*\*WHATWG MIME Sniffing Standard\*\* and \*\*RFC 7303\*\*, any valid MIME type ending in \`+xml\`—including non-application types such as \`text/example+xml\`, \`image/example+xml\`, or \`font/example+xml\`—must be parsed and...
- [chromestatus.com](https://chromestatus.com/feature/5092584283308032/activity) *(chromestatus.com)*
  > \*\*Security & Navigation impact:\*\* Chrome Actor and Chromium's dangerous MIME type navigation guards share this XML classification logic, meaning navigations to unexpected \`+xml\` payloads could be blocked or treated stric...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/HoHP5xZmw1o/m/sf5GLMJTEAAJ) *(groups.google.com)*
  > Wonik Choi and Chromium engineers filed the Intent to bring Blink’s network handling into spec compliance behind the \`SpecCompliantXmlMimeTypes\` flag
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-160-beta) *(stacklumen.com)*
  > Tracks default enablement across Chromium desktop and Android WebView, targeted for \*\*Chrome 160\*\* Independent tech and frontend blogs covered the feature as part of broader Chromium release roundups
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Outlines the specific behavior shift for \`PerformanceResourceTiming.contentType\` and advises enterprise IT administrators to audit internal web apps and proxy configurations that rely on previous MIME values
- [microsoft.com](https://learn.microsoft.com/es-es/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Microsoft published release notes reflecting the Chromium upstream changes Edge release documentation particularly called out the need to verify client-side metrics and performance monitoring libraries that parse \`conten...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57...
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com · 2026-09-26T04:31:52)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or ...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: &lt;strong&gt;https://chromestatus.com/feature/5092584283308032&lt;/strong&gt; · See Commits and Changes for more details.
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary...

#### 📚 Platform Documentation & References

- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)*
- [Weekly hardening: v158 coverage (WebTransport stream hints, XML MIME detection) + auto-research passes by PaulKinlan · Pull Request #22 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/22) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (56 found across 11 planned queries, 21 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 8

---

<a id="5187917373898752-regular-expression-buffer-boundaries"></a>
### [Regular Expression Buffer Boundaries](https://chromestatus.com/feature/5187917373898752)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5187917373898752](https://chromestatus.com/feature/5187917373898752) · [chromestatuslite.com/feature/5187917373898752](https://chromestatuslite.com/feature/5187917373898752)
- **Specification:** [https://tc39.es/proposal-regexp-buffer-boundaries](https://tc39.es/proposal-regexp-buffer-boundaries)
- **Chromium Bug:** [https://issues.chromium.org/issues/517575874](https://issues.chromium.org/issues/517575874)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `No signal`

#### 📝 Overview

A TC39 proposal introducing \`\\A\`, \`\\z\` and \`\\Z\` character escapes to Unicode-mode regular expressions as synonyms for \`(?-m:^)\`, \`(?-m:$)\` and \`(?=(?:\\r\\n\|\\n\|\\r\|\\u2028\|\\u2029)?(?-m:$))\`, respectively.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+10 points since 2026-11-30; footprint 270 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Regular Expression Buffer Boundaries" javascript"`, `""proposal-regexp-buffer-boundaries" tc39"`, `""regexp buffer boundaries" webkit mozilla"`
- **Analysis:** Regular Expression Buffer Boundaries have advanced to Stage 3 at TC39 and have shipped enabled by default in Chrome 160, aligning JavaScript with PCRE, Python, and Ruby regex mechanics. The feature introduces whole-string anchors that operate independently of the multiline flag, fixing persistent security and input validation pitfalls. Browser engine consensus is solid, with Firefox implementing the proposal behind a Nightly preference and WebKit landing support in JavaScriptCore.

**Key Recommendations & Takeaways:**
- Actionable Advice: Do not use buffer boundary literals directly in production browser code yet, as engines lacking support will fail at script parse time with an early SyntaxError in Unicode mode. If whole-string boundary guarantees are required immediately across all engines, rely on pattern modifier groups or guard usage behind dynamic RegExp try-catch feature detection.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2047702: \[meta\] Regular Expression Buffer Boundaries](https://bugzilla.mozilla.org/show_bug.cgi?id=2047702) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/regexp-buffer-boundaries-chrome-160) *(trade-assistance.com)*
  > Unlike the traditional \`^\` and \`$\` anchors, \*\*buffer boundary assertions are unaffected by the \`m\` (multiline) flag\*\* They guarantee matching at the true beginning or end of the entire input rather than individual lines
- [chromestatus.com](https://chromestatus.com/feature/5187917373898752?gate=6115713719861248) *(chromestatus.com)*
  > \*\*Announcement:\*\* \*"Regular Expression Buffer Boundaries"\* (Chrome Platform Status / Chrome 160 Release) The platform notes detail that it ships behind Blink's JavaScript regexp engine (V8) and conforms to the Stage 3 TC...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*Announcement:\*\* \*"Regular Expression Buffer Boundaries"\* (Chrome Platform Status / Chrome 160 Release) \*\*Coverage:\*\* Chrome enabled this feature by default in Chrome 160
- [firefox.com](https://www.firefox.com/en-US/firefox/162.0a1/releasenotes) *(firefox.com)*
  > \*\*Firefox / Gecko:\*\* Mozilla implemented buffer boundaries in Firefox Nightly (tracked in Bugzilla bug 2047706 / 2059792)
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=315887) *(bugs.webkit.org)*
  > \*\*WebKit / Safari:\*\* JavaScriptCore resolved implementation for the proposal (WebKit Bugzilla #315887)
- [nodejs.org](https://nodejs.org/en/blog/announcements/notable-v8-changes-from-node-js-26-to-27-alpha) *(nodejs.org)*
  > \*\*Node.js / V8:\*\* Node.js 26/27 (Alpha) integrated the experimental V8 flag \`--js-regexp-buffer-boundaries\`, paving the way for backend JavaScript runtimes to adopt the feature natively

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:3...
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 1...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 0...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18042.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Vladimir Levin Wed, 18 Nov 2026 07:4...

#### 📚 Platform Documentation & References

- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*
- [2059792 - Ship regular expression buffer boundary](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*
- [GitHub - tc39/proposal-regexp-buffer-boundaries: Regular Expression ...](https://github.com/tc39/proposal-regexp-buffer-boundaries/branches) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (6 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive"></a>
### [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](https://chromestatus.com/feature/5188639100370944)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5188639100370944](https://chromestatus.com/feature/5188639100370944) · [chromestatuslite.com/feature/5188639100370944](https://chromestatuslite.com/feature/5188639100370944)
- **Specification:** [https://w3c.github.io/mediasession/#dom-mediasession-setmicrophoneactive](https://w3c.github.io/mediasession/#dom-mediasession-setmicrophoneactive)
- **Chromium Bug:** [https://crbug.com/576328036](https://crbug.com/576328036)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/media-session) (Chrome: `73`, Firefox: `82`, Safari: `15`) · *group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

#### 📝 Overview

Updates navigator.mediaSession.setMicrophoneActive() and navigator.mediaSession.setCameraActive() to return a Promise&lt;undefined&gt; instead of undefined, matching the W3C Media Session specification. In a fully active document, the returned promise resolves with undefined; if the associated document is not fully active, it returns a promise rejected with an InvalidStateError DOMException.

> **Motivation:** When MediaSession.setMicrophoneActive() and MediaSession.setCameraActive() were originally specified and shipped in Chrome 93, their WebIDL return type was void (undefined). The W3C Media Session specification was subsequently updated (https://github.com/w3c/mediasession/pull/312) so that both methods return Promise&lt;undefined&gt; to support user agent...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+10 points since 2026-11-16; footprint 190 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"MediaSession setMicrophoneActive setCameraActive promise w3c mediasession"`
- **Analysis:** Chromium's update in Chrome 159 changes navigator.mediaSession.setMicrophoneActive() and setCameraActive() from returning void to returning Promise&lt;undefined&gt;, bringing the browser into alignment with the W3C Media Session specification. This transition addresses race conditions and allows user agents to asynchronously coordinate hardware track muting, capture pause policies, and document activity checks. Cross-engine consensus is exceptionally strong, having been drafted collaboratively across browser vendors to fix UI desynchronization in conferencing scenarios.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers of conferencing and media applications should progressively adopt async/await patterns around both methods, attaching catch handlers for InvalidStateError when documents might not be fully active. Existing code that ignores the return value will continue functioning without breaking changes, but awaiting the promise allows more resilient UI state synchronization.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed] `venue: W3C`, `position: positive`, `topic: API`, `team: Media`
  > *Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."*

#### 📰 Ecosystem Blogs & Articles

- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Chrome Platform Status Entry & Chrome Release Notes\*\*: Chromium documented this feature update to align its Media Session implementation with the W3C specification
- [chromestatus.com](https://chromestatus.com/feature/5188639100370944/activity) *(chromestatus.com)*
  > \*\*Compatibility Risk\*\*: Classified as very low Because callers previously ignored the synchronous \`void\` return value, switching to a promise does not break existing code that ignores the return value, while newly writte...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefine...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefine...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/w3c/mediacapture-extensions/issues/39) *(github.com)*
- [Commits · w3c/mediasession · GitHub](https://github.com/w3c/mediasession/commits) *(github.com)*
- [github.com](https://github.com/w3c/mediasession/issues/307) *(github.com)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2094401) *(bugzilla.mozilla.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240215) *(w3.org)*

#### 🧪 Interactive Demos & Samples

- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Demo](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setMicrophoneActive)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 0% · Safari 44.4%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- **Chrome usage:** 0.027% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (40 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "media-session", shared with 11 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-session": Chrome 66.7% passing (stable))* · `Sources cited by the AI synthesis` (2 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

---

<a id="6015941766807552-cssom-view-geometry-utilities"></a>
### [CSSOM View geometry utilities](https://chromestatus.com/feature/6015941766807552)

- **Milestone:** Chrome 161 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6015941766807552](https://chromestatus.com/feature/6015941766807552) · [chromestatuslite.com/feature/6015941766807552](https://chromestatuslite.com/feature/6015941766807552)
- **Specification:** [https://drafts.csswg.org/cssom-view/#the-geometryutils-interface](https://drafts.csswg.org/cssom-view/#the-geometryutils-interface)
- **Chromium Bug:** [https://issues.chromium.org/issues/427918516](https://issues.chromium.org/issues/427918516)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/dom-geometry) (Chrome: `61`, Firefox: `33`, Safari: `11`) · *group-level data: web-features [`dom-geometry`](https://webstatus.dev/features/dom-geometry)*

#### 📝 Overview

The API exposes getBoxQuads(), convertQuadFromNode(), convertRectFromNode(), and convertPointFromNode() on Element, Text, and Document so authors can obtain and convert precise DOM geometry using standard DOMPoint, DOMRect, and DOMQuad objects.

> **Motivation:** Web authors currently do not have a standard native API for getting precise box geometry and converting points, rects, and quads between DOM nodes after layout, scrolling, fragmentation, writing modes, and CSS transforms have been applied.  Applications that need this today, such as visual editors, inspection tools, custom selection UI, and overlay...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 455 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSSOM View geometry utilities (the GeometryUtils interface) introduce native browser methods—getBoxQuads(), convertQuadFromNode(), convertRectFromNode(), and convertPointFromNode()—on Element, Text, and Document interfaces to calculate and convert precise DOM geometry. Enabled by default in Chrome 161, the feature replaces fragile JavaScript layout-walking polyfills with native engine-level matrix conversions. Vendor consensus is strong, with WebKit supporting the specification and Firefox refining cross-origin iframe behavior prior to default enablement.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt feature detection (checking for 'getBoxQuads' in Element.prototype) to progressively enhance visual editing tools, overlays, and hit-testing routines. Teams can safely fall back to open-source GeometryUtils polyfills in browsers where default enablement is still pending.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "I propose Position: Support...."
- Standards Activity (Mozilla): Latest discussion from @jogibear9988: "@emilio Since you’ve been involved in the \[Firefox release discussion\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1107559), could you share any rema..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **38 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSSOM View GeometryUtils](https://github.com/WebKit/standards-positions/issues/748) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @smfr: "I propose Position: Support...."*
- **Mozilla:** [CSSOM View GeometryUtils](https://github.com/mozilla/standards-positions/issues/1495) [open] 
  > *Latest discussion from @jogibear9988: "@emilio Since you’ve been involved in the \[Firefox release discussion\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1107559), could you share any rema..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://20130808.cr-status.appspot.com/feature/6015941766807552?gate=5607497493118976) *(20130808.cr-status.appspot.com)*
  > The \*\*CSSOM View geometry utilities\*\* (\`GeometryUtils\` interface) introduce native browser methods—\`getBoxQuads()\`, \`convertQuadFromNode()\`, \`convertRectFromNode()\`, and \`convertPointFromNode()\`—to \`Element\`, \`Text\`, and...
- [chromestatus.com](https://chromestatus.com/feature/5174563445538816) *(chromestatus.com)*
  > The \*\*CSSOM View geometry utilities\*\* (\`GeometryUtils\` interface) introduce native browser methods—\`getBoxQuads()\`, \`convertQuadFromNode()\`, \`convertRectFromNode()\`, and \`convertPointFromNode()\`—to \`Element\`, \`Text\`, and...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/1gxG12E8C7w) *(groups.google.com)*
  > \*\*Context & Announcements\*\*: Google issued an \*\*Intent to Ship\*\* and updated the \*\*Chrome Platform Status\*\* entry for \*CSSOM View geometry utilities\* Blink's implementation exposes the \`GeometryUtils\` runtime feature nat...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/c7d4002f5ab5f6cfe73d10e5050704d7f72d00a1) *(chromium.googlesource.com)*
  > Blink's implementation exposes the \`GeometryUtils\` runtime feature natively by default Blink reuses internal layout paths (\`LayoutObject::QuadsInAncestor\`) to ensure SVG inline boxes, CSS fragments, and transformed eleme...
- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18117.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chromestatus Fri, 04 Dec 2026 17:55:50 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18118.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities 'Jochen Kühner' via blink-dev Sat, 05 Dec 2026 09:37:52 -0800 Hi b...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18117.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chromestatus Fri, 04 Dec 2026 17:55:50 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18118.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities 'Jochen Kühner' via blink-dev Sat, 05 Dec 2026 09:37:52 -0800 Hi b...
- [Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18114.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chris Harrelson Fri, 04 Dec 2026 07:08:36 -0800 Hi Jochen,...
- [Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18151.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities 'Dan Clark' via blink-dev Wed, 09 Dec 2026 11:05:0...
- [\[dev-platform\] Intent to Ship: CSSOM View GeometryUtils (getBoxQuads and convert\*FromNode)](http://www.mail-archive.com/dev-platform@mozilla.org/msg01956.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > Blink: ChromeStatus lists the API as enabled by default from M161 &lt;&lt;strong&gt;https://chromestatus.com/feature/6015941766807552&lt;/strong&gt;&gt;. WebKit: Support has been proposed

#### 📚 Platform Documentation & References

- [Introducing the getBoxQuads API – Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2014/03/introducing-the-getboxquads-api) *(hacks.mozilla.org)*
- [CSSOM View GeometryUtils · Issue #1495 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1495) *(github.com)*
- [CSSOM view API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSOM_view_API) *(developer.mozilla.org)*
- [w3.org](https://www.w3.org/TR/2013/WD-cssom-view-20131217) *(w3.org)*
- [GitHub - jogibear9988/getBoxQuadsPolyfill: a polyfill for the getBoxQuads API · GitHub](https://github.com/jogibear9988/getBoxQuadsPolyfill) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [CSSOM View geometry utilities Demo](https://jogibear9988.github.io/getBoxQuadsPolyfill)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `dom-geometry` on [wpt.fyi](https://wpt.fyi/results?q=feature:dom-geometry) (via webstatus.dev) — stable: Chrome 93.8% · Edge 96.9% · Firefox 87.5% · Safari 90.6%; experimental: Chrome 93.8% · Edge 96.9% · Firefox 90.6% · Safari 90.6%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 12 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (5 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "dom-geometry", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "dom-geometry": Chrome 93.8% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="5106126157905920-translator-api-on-android"></a>
### [Translator API on Android](https://chromestatus.com/feature/5106126157905920)

- **Milestone:** Chrome 161 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5106126157905920](https://chromestatus.com/feature/5106126157905920) · [chromestatuslite.com/feature/5106126157905920](https://chromestatuslite.com/feature/5106126157905920)
- **Specification:** [https://webmachinelearning.github.io/translation-api/#translator-api](https://webmachinelearning.github.io/translation-api/#translator-api)
- **Chromium Bug:** [https://crbug.com/428227642](https://crbug.com/428227642)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Negative` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/translator) (Chrome: `138`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`translator`](https://webstatus.dev/features/translator)*

#### 📝 Overview

Exposes the Translator JavaScript Web API on Chrome for Android (including Chrome Custom Tabs). Web applications can translate text locally using on-device models without sending page text to cloud endpoints. The \[TranslatorAPIAllowed\](https://chromeenterprise.google/policies/translator-api-allowed/) enterprise policy is supported on Android to disable the API and prevent model downloads.

> **Motivation:** Lets mobile web apps translate text locally with low latency and offline support, pairing with the Language Detector API shipped on Chrome for Android in M157.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 445 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Translator API expands Chromium's built-in AI capabilities to mobile devices by enabling on-device, local translation by default in Chrome 161 for Android, building on previous availability in desktop Chrome and Edge. While it offers clear cost, latency, and privacy advantages by keeping ephemeral user content out of cloud endpoints, it remains confined exclusively to the Chromium ecosystem. Broad web standard adoption remains stalled due to differing engine philosophies regarding model delivery, device resource burdens, and plain-text versus DOM-aware architectures.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat the Translator API strictly as an optional progressive enhancement by feature-detecting the global Translator object and handling download states via availability checks and user gestures. Web engineering teams must maintain cloud-based or server-side translation fallbacks for Firefox, Safari, and resource-constrained Android devices.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **12 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open] `venue: WICG`, `from: Google`
  > *Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."*
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed] `position: negative`
  > *Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://20130808.cr-status.appspot.com/feature/5106126157905920) *(20130808.cr-status.appspot.com)*
  > The \*\*Translator API on Android\*\* brings on-device, client-side language translation to mobile web applications via Chrome for Android and Chrome Custom Tabs Starting in \*\*Chrome 161 on Android\*\*, developers can use the ...
- [How to Build a Translator with Chrome’s Built-In AI](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > By processing translations locally using browser-managed models, web applications can translate user-generated or ephemeral text with low latency, reduced cloud costs, and enhanced user privacy \*\*Use Cases:\*\* Ideal for d...
- [chromeenterprise.google](https://chromeenterprise.google/policies/translator-api-allowed) *(chromeenterprise.google)*
  > Explains administrative controls for managed Android environments Enabling or leaving the policy unset permits the API and model downloads, while disabling it blocks access to local AI translation models
- [medium.com](https://medium.com/tech-pulse-by-collatzinc/chromes-on-device-translator-api-the-dawn-of-truly-intelligent-browsers-5d9a3ad0cc95) *(medium.com)*
  > Ecosystem reaction highlights the paradigm shift toward "Privacy-First Web Apps Moving AI workloads off centralized cloud endpoints saves backend compute costs and keeps sensitive user text contained strictly within the ...
- [Translator  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/translator) *(developer.chrome.com)*
  > Moving AI workloads off centralized cloud endpoints saves backend compute costs and keeps sensitive user text contained strictly within the device sandbox
- [Web-Facing Change PSA: Translator API on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0) *(groups.google.com)*
  > Web-Facing Change PSA: Translator API on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Chang...

#### 🔗 Inbound Citations & Reverse Links

- [Web-Facing Change PSA: Translator API on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Web-Facing Change PSA: Translator API on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Chang...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via b...
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Le...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Da...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Translator API, and work is in progress to bring the Translator API to Android as well &lt;strong&gt;(https://chromestatus.com/feature/5106126157905920)&lt;/strong&gt;.

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Translator) *(developer.mozilla.org)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/translator.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/translator.md) *(github.com)*
- [2026 \| Activity \| Web Machine Learning \| Community Groups \| Discover W3C groups \| W3C](https://www.w3.org/groups/cg/webmachinelearning/activity/2026) *(w3.org)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Translator API on Android Demo](https://chrome.dev/web-ai-demos/translation-language-detection-api-playground)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `translator` on [wpt.fyi](https://wpt.fyi/results?q=feature:translator) (via webstatus.dev) — stable: Chrome 66.7% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 66.7% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`translator`](https://webstatus.dev/features/translator)*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/426))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 12 planned queries, 34 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (16 found, 1 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "translator", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "translator": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 10

---

<a id="6492906882990080-more-specific-protocol-filtering-in-digital-credential-api"></a>
### [More specific protocol filtering in Digital Credential API](https://chromestatus.com/feature/6492906882990080)

- **Milestone:** Chrome 161 (Deprecated)
- **ChromeStatus:** [chromestatus.com/feature/6492906882990080](https://chromestatus.com/feature/6492906882990080) · [chromestatuslite.com/feature/6492906882990080](https://chromestatuslite.com/feature/6492906882990080)
- **Specification:** [https://w3c-fedid.github.io/digital-credentials/#protocols](https://w3c-fedid.github.io/digital-credentials/#protocols)
- **Chromium Bug:** [https://crbug.com/465006289](https://crbug.com/465006289)
- **Browser Signals:** Chrome: `Deprecated` · Firefox: `No signal` · Safari: `Shipped/Shipping`

#### 📝 Overview

Chrome 151 began deprecating support for unspecified presentation and issuance protocols in the \*\*Digital Credentials API\*\*. Final removal of support is now scheduled for Chrome 161.  The Digital Credentials API was originally designed to be an opaque pipeline for arbitrary exchange protocols. In November 2025, the \[FedID WG resolved\](https://github.com/w3c-fedid/digital-credentials/issues/396) to change this so that the spec normatively referenced only a specific set of exchange protocols.  The removal of support for arbitrary, opaque pipelines ensures that only verified protocols are used, enabling a more robust privacy and security threat model for identity verification. This change aligns Chromium with the updated industry specification.

> **Motivation:** When arbitrary protocols were supported in the spec it made security and privacy analyses less precise since there was more ambiguity about how the API could be used in practice. In order to get more broad browser industry alignment on the privacy and security properties of the API, the specification was changed to normatively reference specific ex...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 380 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"mozilla standards positions digital credentials api"`, `"w3c fedid digital credentials issue 396 protocols"`, `"Digital Credentials API protocol filtering"`, `"webkit standards positions digital credentials api"`
- **Analysis:** The Digital Credentials API is transitioning away from acting as an opaque, arbitrary protocol transport pipeline in favor of strictly requiring normatively defined exchange protocols such as OpenID4VP, OpenID4VCI, and ISO 18013-7 Annex C. Following a W3C Federated Identity Working Group resolution, Chromium deprecated unspecified presentation and issuance protocols in Chrome 151 and scheduled final removal for Chrome 161. This shift eliminates potential privacy and security ambiguities, ensuring user agents can reliably inspect unencrypted request metadata while upholding browser consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should audit their Digital Credentials API implementations and update request payloads to use standardized protocol strings. Developers should also integrate the static method \`DigitalCredential.userAgentAllowsProtocol()\` for feature detection, falling back to traditional redirect-based OpenID4VP or QR-code flows for un-supported browsers or un-supported protocol strings.
- Marked for deprecation in Chrome 161. Audit codebases and migrate to modern standard alternatives.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/6492906882990080?gate=4804922636894208) *(cr-status.appspot.com)*
  > The \*\*Digital Credentials API\*\* was originally designed as an opaque transport pipeline capable of executing arbitrary exchange protocols between websites and digital wallets However, maintaining an arbitrary protocol pi...
- [What is the Digital Credentials API? The Developer's Guide (2026)](https://docs.walt.id/concepts/data-exchange-protocols/dc-api) *(docs.walt.id)*
  > The \*\*Digital Credentials API\*\* was originally designed as an opaque transport pipeline capable of executing arbitrary exchange protocols between websites and digital wallets \*\*Source:\*\* \[Corbado Developer Portal (2026 I...
- [Digital Credentials API (2026): Chrome, Safari & Firefox](https://www.corbado.com/blog/digital-credentials-api) *(corbado.com)*
  > Following a W3C Federated Identity Working Group (FedID WG) resolution in late 2025 (Issue #396), the specification shifted to normatively reference only specific, verified exchange protocols—such as \*\*OpenID4VP\*\*, \*\*Ope...
- [Digital Credentials API issuance ships in Chrome 155  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-issuance) *(developer.chrome.com)*
  > \*\*Sources:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/5141010078040064) \| \[Chrome for Developers Blog\](https://developer.chrome.com/) \*\*Developer Guidance:\*\* Developers must update request payloads...
- [\[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16738.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential...
- [Restrict DC API to specified protocols \[465006289\] - Chromium](https://issues.chromium.org/issues/465006289) *(issues.chromium.org)*
  > Approved I2DR: https://groups.google.com/a/chromium.org/g/blink-dev/c/fc7awi\_7hYo https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/6492906882990080&lt;/strong&gt; Written with Jetski/Gemini Bug: 465006289 Change-Id…

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16738.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential...
- [Restrict DC API to specified protocols \[465006289\] - Chromium](https://issues.chromium.org/issues/465006289) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > Approved I2DR: https://groups.google.com/a/chromium.org/g/blink-dev/c/fc7awi\_7hYo https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/6492906882990080&lt;/strong&gt; Written with Jetski/Gemini Bug: 465006289 Change-Id…
- [Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1311) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another t...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16763.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Cr...
- [Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16793.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Di...

#### 📚 Platform Documentation & References

- [Digital Credentials](https://www.w3.org/TR/digital-credentials) *(w3.org)*
- [w3.org](https://www.w3.org/TR/2025/WD-digital-credentials-20251006) *(w3.org)*
- [Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1311) *(github.com)*
- [Browser changes to review: 2026-11-09 · Issue #70 · cookie-status/cookie-status-dev · GitHub](https://github.com/cookie-status/cookie-status-dev/issues/70) *(github.com)*
- [Digital Credentials](https://www.w3.org/TR/2025/WD-digital-credentials-20251208) *(w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 12 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (9 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5009529854099456-css-color-mix-with-one-or-more-colors"></a>
### [CSS color-mix() with one or more colors](https://chromestatus.com/feature/5009529854099456)

- **Milestone:** Chrome 161 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5009529854099456](https://chromestatus.com/feature/5009529854099456) · [chromestatuslite.com/feature/5009529854099456](https://chromestatuslite.com/feature/5009529854099456)
- **Specification:** [https://drafts.csswg.org/css-color-5/#color-mix](https://drafts.csswg.org/css-color-5/#color-mix)
- **Chromium Bug:** [https://issues.chromium.org/issues/407806416](https://issues.chromium.org/issues/407806416)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/color-mix-variadic) (Chrome: `—`, Firefox: `150`, Safari: `27`) · *group-level data: web-features [`color-mix-variadic`](https://webstatus.dev/features/color-mix-variadic)*

#### 📝 Overview

Extends the CSS color-mix() function to accept one or more colors, instead of exactly two. Each color can have an optional percentage, and the colors are mixed in order, so several colors can be blended in a single function, for example color-mix(in oklch, red, green 20%, blue). Before, this needed nested color-mix() calls, whose percentages are hard to work out. A single color, as in color-mix(in hsl, teal), converts that color to the interpolation color space. As with two colors, percentages that add up to less than 100% make the result partially transparent.

> **Motivation:** Mixing more than two colors needs nested \`color-mix()\` calls today. Each inner mix becomes one color of the outer mix, so the percentage of every color has to be worked out by hand: an equal mix of three colors is \`color-mix(in srgb, color-mix(in srgb, red, green), blue 33.3333%)\` instead of \`color-mix(in srgb, red, green, blue)\`. The CSSWG resolve...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 280 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Extending CSS \`color-mix()\` to accept one or more colors eliminates the awkward math and percentage normalization previously required by nested calls. With Firefox and Safari having already shipped variadic multi-color blending and single-color space conversion, Chrome's launch in release 161 achieves complete cross-engine interoperability across all major browsers. Developer reception is overwhelmingly favorable as this CSS Color Module Level 5 update significantly simplifies complex theme and design token blending in modern stylesheets.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can confidently adopt multi-color \`color-mix()\` in modern CSS design systems, leveraging \`@supports (color: color-mix(in srgb, red, green, blue))\` or PostCSS plugins (\`@csstools/postcss-color-mix-variadic-function-arguments\`) for legacy browser fallbacks. For production web applications targeting broad client availability, progressive enhancement ensures older browser versions gracefully degrade to two-color mixes or static values.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @css-meeting-bot: "The CSS Working Group just discussed \`\`\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations\`\`, and agreed t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **11 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations](https://github.com/w3c/csswg-drafts/issues/11530) [open] `Closed Accepted by CSSWG Resolution`, `Needs Edits`, `css-values-5`
  > *Latest discussion from @css-meeting-bot: "The CSS Working Group just discussed \`\`\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations\`\`, and agreed t..."*

#### 📦 Polyfills & NPM Ecosystem

- [@csstools/postcss-color-mix-variadic-function-arguments](https://www.npmjs.com/package/@csstools/postcss-color-mix-variadic-function-arguments) `v2.0.17` — Mix any number of colors with the color-mix function in CSS

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5009529854099456) *(cr-status.appspot.com)*
  > The \*\*CSS \`color-mix()\` with one or more colors\*\* specification (defined in the \*CSS Color Module Level 5\* standard) expands the capabilities of the \`color-mix()\` function Previously, \`color-mix()\` was restricted to exac...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GGaDYRfHMCQ) *(groups.google.com)*
  > The \*\*CSS \`color-mix()\` with one or more colors\*\* specification (defined in the \*CSS Color Module Level 5\* standard) expands the capabilities of the \`color-mix()\` function \*\*Status Details:\*\* Tracked as \`color-mix-variad...
- [css-tricks.com](https://css-tricks.com/byte-218) *(css-tricks.com)*
  > Chrome 161 introduced trials extending \`color-mix()\` to accept 1+ colors \*\*Ecosystem Coverage:\*\* Featured in CSS-Tricks news roundups (Byte #218) and updated CSS function guides
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v161/css-color-mix-with-one-or-more-colors) *(chrome-platform-showcase.com)*
  > Chrome 161 introduced trials extending \`color-mix()\` to accept 1+ colors
- [color-mix() \| CSS-Tricks](https://css-tricks.com/almanac/functions/c/color-mix) *(css-tricks.com)*
  > \*\*Ecosystem Coverage:\*\* Featured in CSS-Tricks news roundups (Byte #218) and updated CSS function guides \*\*Key Takeaway:\*\* Front-end developers frequently struggled with percentage normalizations in legacy 2-color nestin...
- [youtube.com](https://www.youtube.com/watch?v=I9zHX-jSKpA) *(youtube.com)*
  > CSS-Tricks highlights how variadic mixing makes design system token management (such as multi-tint theme generation) far more readable and intuitive in vanilla CSS without needing preprocessors like Sass or PostCSS

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18148.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Chromestatus Wed, 09 Dec 2026 09:56:27 -0800 C...
- [\[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18006.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Chromestatus Wed, 11 Nov 2026 11:22:...
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18129.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Mike Taylor Tue, 08 Dec 2026 11:46:14 ...

#### 📚 Platform Documentation & References

- [CSS Color Module Level 5](https://www.w3.org/TR/css-color-5) *(w3.org)*
- [github.com](https://github.com/web-platform-dx/web-features/issues/4044) *(github.com)*
- [\[css-color-5\] color-mix to allow more than two colors? · Issue #4711 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/4711) *(github.com)*
- [\[css-color-5\] Hue interpolation and multiple colors · Issue #5277 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/5277) *(github.com)*
- [History for css-color-5 - w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/commits/main/css-color-5) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [CSS color-mix() with one or more colors Demo](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/color-mix#examples)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `color-mix-variadic` on [wpt.fyi](https://wpt.fyi/results?q=feature:color-mix-variadic) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 85.7% · Safari 71.4%; experimental: Chrome 100% · Edge 100% · Firefox 85.7% · Safari 100%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 13 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (1 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 1 verified) · `web-features mapping` *(group "color-mix-variadic", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "color-mix-variadic": Chrome 0% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 5

---

<a id="5168050646155264-implement-css-random-item-function"></a>
### [Implement CSS random-item() function](https://chromestatus.com/feature/5168050646155264)

- **Milestone:** Chrome 161 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5168050646155264](https://chromestatus.com/feature/5168050646155264) · [chromestatuslite.com/feature/5168050646155264](https://chromestatuslite.com/feature/5168050646155264)
- **Specification:** [https://drafts.csswg.org/css-values-5/#funcdef-random-item](https://drafts.csswg.org/css-values-5/#funcdef-random-item)
- **Chromium Bug:** [https://issues.chromium.org/issues/537461414](https://issues.chromium.org/issues/537461414)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `In development` · Safari: `Shipped/Shipping`

#### 📝 Overview

Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag, reusing random()'s base-value infrastructure and spec at https://drafts.csswg.org/css-values-5/#funcdef-random-item.  Demo: https://static.januschka.com/i-537461414/

> **Motivation:** Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag, reusing random()'s base-value infrastructure and spec at https://drafts.csswg.org/css-values-5/#funcdef-random-item.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 275 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The \`random-item()\` CSS function—part of the CSS Values and Units Module Level 5 specification—extends native CSS randomness beyond continuous numeric ranges to discrete tokens, keywords, and declaration values. Built on top of the shared random-key infrastructure established by \`random()\`, Chromium has implemented \`random-item()\` behind the experimental \`CSSRandomItemFunction\` runtime flag in Chrome 161. While cross-browser Baseline support is not yet achieved, Safari/WebKit and Firefox/Gecko are actively tracking and implementing the feature.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should test \`random-item()\` today in experimental Chrome builds to prototype generative UI, random color palettes, or playful typography. For production deployments, guard usage behind \`@supports\` feature queries or use build-time PostCSS polyfills while browser engines finalize cross-browser interoperability.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2072591: Implement CSS random-item() function](https://bugzilla.mozilla.org/show_bug.cgi?id=2072591) `[ASSIGNED]`
- **WebKit (Safari):** [Bug #317312: Implement support for random-item()](https://bugs.webkit.org/show_bug.cgi?id=317312) `[NEW]`

#### 📦 Polyfills & NPM Ecosystem

- [@csstools/postcss-random-function](https://www.npmjs.com/package/@csstools/postcss-random-function) `v4.0.6` — Use the random function in CSS

#### 📰 Ecosystem Blogs & Articles

- [januschka.com](https://static.januschka.com/i-537461414/sampler.html) *(static.januschka.com)*
  > \*\*Interactive Demo:\*\* The author’s \[showcase demo\](https://static.januschka.com/i-537461414/) illustrates real-world uses \*\*Independent Color Palette Chips:\*\* Assigning elements random colors from a 10-color list using \`...
- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40...
- [Chrome 161 Release Notes - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/release-notes/161) *(img536-dot-cr-status.appspot.com)*
  > &lt;strong&gt;Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag&lt;/strong&gt;, reusing random()&#x27;s…
- [\[dev-platform\] Intent to Prototype: CSS random-item() substitution function](http://www.mail-archive.com/dev-platform@mozilla.org/msg01935.html) *(mail-archive.com)*
  > …as one of the three colors, using the element as the source of randomness. &lt;strong&gt;We intend to prototype an implementation of this function behind the layout.css.random-item.enabled pref&lt;/strong&gt;.
- [CSSのrandom-item()で、背景色と文字色をペアでランダムに選ぶ #フロントエンド - Qiita](https://qiita.com/hiro_ghap1/items/0c25c3e0af8cdd2c494d) *(qiita.com · 2026-12-15T09:42:16)*
  > …random-item() function」は、&lt;strong&gt;状態が「In development」（開発中）で、出荷はChrome 161の予定として登録されています&lt;/strong&gt;。
- [CSS math-random() in Production: Native Randomness Without JavaScript](https://www.sitepoint.com/css-mathrandom-in-production-native-randomness-without-javascript) *(sitepoint.com · 2026-05-10T09:49:59)*
  > The &lt;strong&gt;random-item&lt;/strong&gt;() &lt;strong&gt;function&lt;/strong&gt;, also part of the same specification, selects from a discrete list of values.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5168050646155264`)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40...

#### 📚 Platform Documentation & References

- [CSS Values and Units Module Level 5](https://www.w3.org/TR/css-values-5) *(w3.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-item) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/mdn/issues/866) *(github.com)*
- [Weekly hardening 2026-11-29: random-item() reference + 5 MDN-shape upgrades by PaulKinlan · Pull Request #26 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/26) *(github.com)*
- [Daily build 2026-11-28: CSS random-item() (v161) + three v160 demos verified natively, stacked on #41 by PaulKinlan · Pull Request #42 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/42) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Implement CSS random-item() function Demo](https://static.januschka.com/i-537461414)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (73 found across 12 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 2 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 1 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5191490363064320-webrtc-encoded-transform-generatekeyframe"></a>
### [WebRTC Encoded Transform: generateKeyFrame](https://chromestatus.com/feature/5191490363064320)

- **Milestone:** Chrome 160 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5191490363064320](https://chromestatus.com/feature/5191490363064320) · [chromestatuslite.com/feature/5191490363064320](https://chromestatuslite.com/feature/5191490363064320)
- **Specification:** [https://w3c.github.io/webrtc-encoded-transform/#dom-rtcrtpscripttransformer-generatekeyframe](https://w3c.github.io/webrtc-encoded-transform/#dom-rtcrtpscripttransformer-generatekeyframe)
- **Chromium Bug:** [https://crbug.com/399327934](https://crbug.com/399327934)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webrtc-encoded-transform) (Chrome: `141`, Firefox: `117`, Safari: `15.4`) · *group-level data: web-features [`webrtc-encoded-transform`](https://webstatus.dev/features/webrtc-encoded-transform), shared with 6 other ChromeStatus features*

#### 📝 Overview

This feature allows a WebRTC application to generate a key frame as part of processing in WebRTC encoded transform. There is already another API to generate key frames, but this version is more ergonomic for applications using WebRTC encoded transform.

> **Motivation:** This method can be called by a transformer that is processing outgoing encoded video frames to force a new complete (key) frame to be sent. It might be needed by a WebRTC Encoded Transform that encrypts frames, to ensure that if a new encryption key is added, a key frame encrypted with that key is sent as soon as possible.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 245 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""RTCRtpScriptTransformer.generateKeyFrame" mozilla OR webkit"`, `""RTCRtpScriptTransformer" "generateKeyFrame""`, `"site:github.com/w3c/webrtc-encoded-transform "generateKeyFrame""`
- **Analysis:** The RTCRtpScriptTransformer.generateKeyFrame() method enables worker-side WebRTC Encoded Transform pipelines to request encoder keyframes directly without incurring thread-hop latency to the main thread. While WebKit (Safari) and Gecko (Firefox) have already shipped implementations of this worker-scoped method, Chromium has historically relied on main-thread sender workarounds and is now actively catching up via developer trials in Chrome 160 aiming for general availability in Chrome 162. Once Chrome ships, the API will achieve full cross-browser interoperability, streamlining end-to-end encryption (E2EE) and adaptive video streaming architectures.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining WebRTC Encoded Transforms should verify functionality under Chrome's experimental flag while continuing to use feature detection for progressive enhancement. Ensure your worker scripts check for the existence of transformer.generateKeyFrame before execution, falling back to main-thread RTCRtpSender parameter manipulation for unflagged Chromium clients until Chrome 162 lands.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromium.org](https://issues.chromium.org/issues/399327934) *(issues.chromium.org)*
  > \*\*In-Worker Execution:\*\* Previously, applications had to handle keyframe requests via main-thread messaging or APIs like \`RTCRtpSender.setParameters()\`
- [Intent to Ship: WebRTC Encoded Tansform (V2)](https://groups.google.com/a/chromium.org/g/blink-dev/c/QeosFeu-d8A) *(groups.google.com)*
  > The generateKeyFrame issues are expected to be resolved after the WG discussion, and &lt;strong&gt;we plan to ship it shortly after&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebRTC Encoded Tansform (V2)](https://www.mail-archive.com/blink-dev@chromium.org/msg14450.html) *(mail-archive.com)*
  > The &lt;strong&gt;generateKeyFrame&lt;/strong&gt; issues are expected to be resolved after the WG discussion, and we plan to ship it shortly after.
- [Re: \[blink-dev\] Intent to Ship: WebRTC Encoded Tansform (V2)](https://www.mail-archive.com/blink-dev@chromium.org/msg14461.html) *(mail-archive.com)*
  > The generateKeyFrame issues are expected to be resolved after the WG &gt; discussion, and &lt;strong&gt;we plan&lt;/strong&gt; to ship &lt;strong&gt;it shortly after&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebRTC Encoded Tansform (V2)](https://www.mail-archive.com/blink-dev@chromium.org/msg14482.html) *(mail-archive.com)*
  > &lt;strong&gt;The generateKeyFrame issues are expected to be resolved after&lt;/strong&gt; the &lt;strong&gt;WG discussion, and we plan to ship it shortly after&lt;/strong&gt;. The results of Chrome and Edge will improve with this launch,
- [API Reference · RTCRtpScriptTransformer](https://jetbrains.github.io/kotlin-wrappers/kotlin-browser/web.rtc/-r-t-c-rtp-script-transformer/index.html) *(jetbrains.github.io)*
  > The &lt;strong&gt;generateKeyFrame&lt;/strong&gt;() method of the &lt;strong&gt;RTCRtpScriptTransformer&lt;/strong&gt; interface causes a video encoder to generate a key frame.

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcrtpscripttransformer/generatekeyframe/index.md?plain=1) *(github.com)*
- [github.com](https://github.com/w3c/webrtc-encoded-transform/issues/143) *(github.com)*
- [WebRTC Encoded Transform generateKeyFrame · Issue #3795 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3795) *(github.com)*
- [Re: \[webrtc-encoded-transform\] generateKeyFrame takes a "rid" argument, but is invoked with "rids" (#143) from Max Solodovnikov via GitHub on 2022-09-29 (public-webrtc-logs@w3.org from September 2022)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2022Sep/0422.html) *(lists.w3.org)*
- [Re: \[webrtc-encoded-transform\] generateKeyFrame takes a "rid" argument, but is invoked with "rids" (#143) from Harald Alvestrand via GitHub on 2025-08-01 (public-webrtc-logs@w3.org from August 2025)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2025Aug/0001.html) *(lists.w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc-encoded-transform` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc-encoded-transform) (via webstatus.dev) — stable: Chrome 44% · Edge 44% · Firefox 48% · Safari 44%; experimental: Chrome 52% · Edge 52% · Firefox 0% · Safari 44%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webrtc-encoded-transform`](https://webstatus.dev/features/webrtc-encoded-transform), shared with 6 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/330))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 11 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc-encoded-transform", shared with 6 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc-encoded-transform": Chrome 44% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5159559872249856-js-profiling-in-dedicated-workers"></a>
### [js-profiling in dedicated workers](https://chromestatus.com/feature/5159559872249856)

- **Milestone:** Chrome 161 (Origin trial)
- **ChromeStatus:** [chromestatus.com/feature/5159559872249856](https://chromestatus.com/feature/5159559872249856) · [chromestatuslite.com/feature/5159559872249856](https://chromestatuslite.com/feature/5159559872249856)
- **Specification:** [https://wicg.github.io/js-self-profiling/#the-profiler-interface](https://wicg.github.io/js-self-profiling/#the-profiler-interface)
- **Chromium Bug:** [https://issues.chromium.org/issues/482085416](https://issues.chromium.org/issues/482085416)
- **Browser Signals:** Chrome: `Origin trial` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/profiler) (Chrome: `94`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`profiler`](https://webstatus.dev/features/profiler), shared with 2 other ChromeStatus features*

#### 📝 Overview

Allows js-profiling in dedicated workers  This feature enables the JavaScript Self‑Profiling (js-profiling) API in Dedicated Workers, while remaining gated by Document Policy. It allows developers to obtain low‑overhead CPU attribution for JavaScript execution in workers, with Document Policy support for workers tracked separately.

> **Motivation:** Modern web applications increasingly offload performance‑critical work to Dedicated Workers to keep the main thread responsive. While the JavaScript Self‑Profiling API provides low‑overhead CPU attribution for JavaScript execution, it is currently unavailable in workers due to its reliance on Document Policy, leaving developers without visibility i...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 200 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** The 'js-profiling in dedicated workers' feature extends the JavaScript Self-Profiling API to worker threads by enabling Document Policy propagation and enforcement in Dedicated Workers. Led by Microsoft Edge and Chromium engineers as an Origin Trial in Chrome 161, it aims to eliminate a major production telemetry blind spot for compute-intensive web applications. However, because the underlying JS Self-Profiling specification remains unimplemented outside Chromium, the feature inherits substantial cross-browser interoperability barriers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams running CPU-heavy logic in Web Workers should test the Origin Trial behind feature detection ('Profiler' in self) paired with the appropriate Document-Policy HTTP header, but must treat collected profiles purely as progressive real-user monitoring (RUM) telemetry rather than an architectural dependency.
- In active Origin Trial in Chrome 161. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (WebKit): Latest discussion from @monica-ch: "Thanks @kmiller68   1. UA-enforced sample limits: The \[spec\](https://wicg.github.io/js-self-profiling/#states) makes sampling best-effort and explicit..."
- Standards Activity (Mozilla): Latest discussion from @sefeng211: "Side note: Apple was strongly against this API during TPAC 2020...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [JS Self-Profiling API (including the Markers extension)](https://github.com/WebKit/standards-positions/issues/717) [open] 
  > *Latest discussion from @monica-ch: "Thanks @kmiller68   1. UA-enforced sample limits: The \[spec\](https://wicg.github.io/js-self-profiling/#states) makes sampling best-effort and explicit..."*
- **Mozilla:** [JS Self-Profiling API](https://github.com/mozilla/standards-positions/issues/477) [open] `venue: W3C CG`, `concerns: security`, `topic: API`, `topic: JavaScript`
  > *Latest discussion from @sefeng211: "Side note: Apple was strongly against this API during TPAC 2020...."*
- **W3C TAG:** [Other Spec Review:  Document Policy and JS Self-Profiling in Dedicated Workers](https://github.com/w3ctag/design-reviews/issues/1318) [open] `Progress: untriaged`, `Review type: later review`, `Progress: propose declining`

#### 📰 Ecosystem Blogs & Articles

- [956688 - chromium - An open-source project to help move the web forward. - Monorail](https://bugs.chromium.org/p/chromium/issues/detail?id=956688) *(bugs.chromium.org)*
  > This limitation existed because the API requires an explicit opt-in via \*\*Document Policy\*\* (\`Document-Policy: js-profiling\`), and Document Policy propagation to worker contexts was historically undefined
- [chromestatus.com](https://chromestatus.com/feature/6242687411945472) *(chromestatus.com)*
  > By extending \*\*Document Policy enforcement and inheritance to Dedicated Workers\*\*, browsers unlocked the \`js-profiling\` feature within worker threads Developers and observability tools can now obtain low-overhead, sample...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Con...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 C...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Con...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 C...
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Relo...

#### 📚 Platform Documentation & References

- [Other Spec Review: Document Policy and JS Self-Profiling in Dedicated Workers · Issue #1318 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1318) *(github.com)*
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com)*
- [v147: MDN-shape upgrade for js-profiling in dedicated workers (weekly hardening remainder) by PaulKinlan · Pull Request #11 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/11) *(github.com)*
- [js-self-profiling/README.md at main · WICG/js-self-profiling · GitHub](https://github.com/WICG/js-self-profiling/blob/main/README.md) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [js-profiling in dedicated workers Demo](https://docs.google.com/document/d/1prxxuck3NDqOjuhMkT8vykV9Fl3IQyUzdESQdxz_7pg/edit?tab=t.0)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `profiler` on [wpt.fyi](https://wpt.fyi/results?q=feature:profiler) (via webstatus.dev) — stable: Chrome 64.3% · Edge 64.3% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`profiler`](https://webstatus.dev/features/profiler), shared with 2 other ChromeStatus features*

- **Chrome usage:** 0.0003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/278))
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/477)) · concerns: `security`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "profiler", shared with 2 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "profiler": Chrome 64.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 9

---

<a id="5200904761507840-creating-always-on-top-windows"></a>
### [Creating always-on-top windows](https://chromestatus.com/feature/5200904761507840)

- **Milestone:** Chrome 157 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5200904761507840](https://chromestatus.com/feature/5200904761507840) · [chromestatuslite.com/feature/5200904761507840](https://chromestatuslite.com/feature/5200904761507840)
- **Specification:** [https://w3c.github.io/window-management/#concept-always-on-top-popup-window](https://w3c.github.io/window-management/#concept-always-on-top-popup-window)
- **Chromium Bug:** [https://issues.chromium.org/issues/546631275](https://issues.chromium.org/issues/546631275)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/window-management) (Chrome: `111`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`window-management`](https://webstatus.dev/features/window-management), shared with 6 other ChromeStatus features*

#### 📝 Overview

Allows a website to open a standalone popup window that stays above other non-always-on-top windows by passing \`alwaysOnTop=true\` in \`window.open()\`, and adds a read-only \`window.alwaysOnTopPopup\` boolean attribute on \`Window\` to reflect whether a top-level popup is pinned on top. Unlike Document Picture-in-Picture, the popup has an independent lifecycle and can outlive or navigate independently of its opener tab. Always-on-top elevation requires the \`window-management\` permission (and permissions policy) and silently falls back to a standard popup when ungranted or unsupported.

> **Motivation:** Currently, web applications cannot create standalone, independent windows that stay above other desktop applications. While the Document Picture-in-Picture API does allow for always-on-top windows, they are strictly tied to the lifecycle of the initiating tab and close automatically if that tab navigates or closes.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 175 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The 'Creating always-on-top windows' feature extends the W3C Window Management specification to allow web apps to spawn standalone, pinned popup windows via \`window.open(..., 'alwaysOnTop=true')\`. Unlike Document Picture-in-Picture, these popups operate independently of the opener tab's lifecycle. Currently in developer trial in Chromium behind a flag, the feature bridges a crucial native desktop parity gap for complex web applications.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat always-on-top window elevation strictly as a progressive enhancement. Because \`window.open()\` silently falls back to standard popups when the \`window-management\` permission is missing or unsupported, feature-detect \`window.alwaysOnTopPopup\` or fallback gracefully to standard popups or Document Picture-in-Picture.
- Standards Activity (WebKit): Latest discussion from @TingPing: "Not to block, but as a data point this feature isn't possible on the Linux ports (WebKitGTK, WPE), as there isn't a way for an application to request ..."
- Standards Activity (W3C TAG): Latest discussion from @christianliebel: "@steimelchrome Thanks for the detailed reply and for documenting the alternatives in the explainer. Two more questions:  1. Just for clarification, is..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **12 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Creating Always-On-Top Windows (Window Management)](https://github.com/WebKit/standards-positions/issues/737) [open] 
  > *Latest discussion from @TingPing: "Not to block, but as a data point this feature isn't possible on the Linux ports (WebKitGTK, WPE), as there isn't a way for an application to request ..."*
- **Mozilla:** [Creating Always-On-Top Windows (Window Management)](https://github.com/mozilla/standards-positions/issues/1478) [open] `venue: W3C`, `topic: API`, `team: DOM`
- **W3C TAG:** [WG Revision: Creating Always-On-Top Windows (Window Management)](https://github.com/w3ctag/design-reviews/issues/1302) [open] `Progress: pending external feedback`, `Review type: horizontal review`, `Missing: Multi-stakeholder support`, `Focus: API design (pending)`, `Focus: Security (pending)`, `Focus: Accessibility (pending)`, `Focus: UX`
  > *Latest discussion from @christianliebel: "@steimelchrome Thanks for the detailed reply and for documenting the alternatives in the explainer. Two more questions:  1. Just for clarification, is..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/release-notes/162) *(chromestatus.com)*
  > If the permission is ungranted, denied, or unsupported by the platform, \`window.open()\` silently falls back to opening a standard (non-pinned) popup \| \*\*Fallback\*\* \| Throws error / rejected promise \| Silently opens as st...
- [chrome.com](https://developer.chrome.com/docs/capabilities/web-apis/window-management) *(developer.chrome.com)*
  > It formally positions the API as a broader Window Management extension tailored for multi-window web apps, financial trading desks, and productivity software that require floating companion windows
- [wails.io](https://wails.io/features/windows/basics) *(wails.io)*
  > \*\*Developer Impact\*\*: Previously, web applications (such as Jitsi, Zoom Web, or web-based IDEs/dashboards) relied on Chrome Extensions or desktop shells (like Electron or Wails)
- [github.io](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-electron-sdk) *(jitsi.github.io)*
  > \*\*Developer Impact\*\*: Previously, web applications (such as Jitsi, Zoom Web, or web-based IDEs/dashboards) relied on Chrome Extensions or desktop shells (like Electron or Wails)
- [\[blink-dev\] Intent to Prototype: Creating always-on-top windows](http://www.mail-archive.com/blink-dev@chromium.org/msg17325.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Creating always-on-top windows Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Creating always-on-top windows Tommy Steimel Fri, 28 Aug 2026 15:17:36 -0700 \*Contact...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Creating always-on-top windows](http://www.mail-archive.com/blink-dev@chromium.org/msg17325.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5200904761507840`)*
  > \[blink-dev\] Intent to Prototype: Creating always-on-top windows Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Creating always-on-top windows Tommy Steimel Fri, 28 Aug 2026 15:17:36 -0700 \*Contact...
- [WG Revision: Creating Always-On-Top Windows (Window Management) · Issue #1302 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1302) *(github.com · 2026-11-02T18:26:34)* *(Cites: `https://chromestatus.com/feature/5200904761507840`)*
  > WG Revision: Creating Always-On-Top Windows (Window Management) · Issue #1302 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with anoth...
- [Window Management](https://www.w3.org/TR/window-management) *(w3.org · 2026-12-11T07:57:38)* *(Cites: `https://w3c.github.io/window-management/#concept-always-on-top-popup-window`)*
  > Gating legacy screen and &lt;strong&gt;window&lt;/strong&gt; information on the specified permission may be feasible.

#### 📚 Platform Documentation & References

- [Creating Always-On-Top Windows (Window Management) · Issue #1478 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1478) *(github.com)*
- [Support always-on-top popup windows in window.open() and top-level traversable · Issue #13423 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13423) *(github.com)*
- [w3.org](https://www.w3.org/2026/10/30-webscreens-minutes.html) *(w3.org)*
- [github.com](https://github.com/w3c/window-management) *(github.com)*
- [Creating Always-On-Top Windows (Window Management) · Issue #737 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/737) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `window-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:window-management) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`window-management`](https://webstatus.dev/features/window-management), shared with 6 other ChromeStatus features*

- **Chrome usage:** 0.00022% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/332))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 7 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "window-management", shared with 6 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "window-management": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

---

<a id="6259062047113216-make-timeline-names-global-by-default"></a>
### [Make timeline names global by default](https://chromestatus.com/feature/6259062047113216)

- **Milestone:** Chrome 161 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6259062047113216](https://chromestatus.com/feature/6259062047113216) · [chromestatuslite.com/feature/6259062047113216](https://chromestatuslite.com/feature/6259062047113216)
- **Specification:** [https://www.w3.org/TR/scroll-animations-1/#timeline-scoping](https://www.w3.org/TR/scroll-animations-1/#timeline-scoping)
- **Chromium Bug:** [https://crbug.com/595135556](https://crbug.com/595135556)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/scroll-driven-animations) (Chrome: `115`, Firefox: `159`, Safari: `26`) · *group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

#### 📝 Overview

The currently shipped blink Implementation does not fully follow the spec.  The CSS working group resolved to make names global by default along with steps for resolving conflicts.  https://github.com/w3c/csswg-drafts/issues/12581  RESOLVED: change timeline scoping to be global by default (like anchor names), and have triggers do the same RESOLVED: change timeline clash resolution to use last in tree order RESOLVED: When multiple elements declare clashing trigger names, the last in tree order wins (matching anchorpos and now timelines) RESOLVED: if a name is multiple in one property, last wins; if a name is defined by both event and timeline, event wins (because it's alphabetically earlier)  These issues have been resolved as part of Interop 2026 for scroll-animations, where the implementation is behind a flag (CSSTimelineScopeGlobal) that is currently marked experimental. This feature has a dependency on tree-scoping timeline names (https://chromestatus.com/feature/5097864555528192), which is also behind an experimental flag (CSSTreeScopedScrollTimeline).

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 150 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The effort to make CSS timeline names global by default updates scroll-driven animation scoping to align with CSS Anchor Positioning, eliminating the need for boilerplate ancestor scoping declarations. Standardized through a W3C CSS Working Group resolution and included under Interop 2026, the refinement establishes uniform last-in-tree-order clash resolution across browser engines. With Chrome enabling the behavior by default in Chrome 161 and telemetry demonstrating near-zero breaking impact, the feature enjoys strong ecosystem consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams working with scroll-driven animations should test their current timeline setups against experimental browser flags to verify conflict resolution behavior. For production environments needing backward compatibility with older browser versions, teams should maintain explicit timeline scoping rules as a progressive enhancement strategy.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."
- Standards Activity (Mozilla): Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Scroll-driven animations](https://github.com/WebKit/standards-positions/issues/152) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`, `topic: animation`, `topic: scrolling`
  > *Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."*
- **Mozilla:** [Scroll-driven Animations](https://github.com/mozilla/standards-positions/issues/347) [closed] `venue: W3C`, `ready to add`, `position: positive`
  > *Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."*

#### 📰 Ecosystem Blogs & Articles

- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/bf6b81800ecd71ebd33361f8aebc2c0ef3aac641%5E%21) *(chromium.googlesource.com)*
  > \*\*Conflict Resolution (Tree Order)\*\*: When multiple elements declare identical timeline or trigger names, the \*\*last element in flat tree order wins\*\*
- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192?gate=4961133063700480) *(cr-status.appspot.com)*
  > \`CSSTreeScopedScrollTimeline\` (Tree-scopes scroll/view timeline names to respect Shadow DOM boundaries properly) \*\*Resource\*\*: Chrome Platform Status entries (\[\*Make timeline names global by default\*\](https://chromestatu...
- [chromestatus.com](https://chromestatus.com/feature/6259062047113216?gate=6121859081961472) *(chromestatus.com)*
  > \*\*Highlights\*\*: Chromium engineers (Blink Animation team) flagged this as a spec-compliance alignment for Chrome (targeting Chrome 161)
- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192/activity) *(cr-status.appspot.com)*
  > Telemetry counters (\`CSSTimelineTreeScopeMismatch\`) indicated near-zero real-world impact, meaning web applications incur virtually no breaking changes while gaining a more predictable mental model
- [css-tricks.com](https://css-tricks.com/almanac/properties/s/scroll-timeline-name) *(css-tricks.com)*
  > Making timeline names global by default allows developers to write intuitive, declarative CSS declarations like \`animation-timeline: --my-scroller\` without extra boilerplate
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > RESOLVED: &lt;strong&gt;change timeline scoping to be global by default (like anchor names)&lt;/strong&gt;, and have triggers do the same RESOLVED: change timeline clash…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/issues/46197) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/13364) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #1373 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1373) *(github.com)*
- [\[css-animations-2\] animation-trigger Name Clash Resolution · Issue #12581 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/12581) *(github.com)*
- [Element references in CSS: \`ref-name\` and \`ref-scope\` · Issue #14840 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14840) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-driven-animations` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-driven-animations) (via webstatus.dev) — stable: Chrome 86.8% · Edge 87.7% · Firefox 93.3% · Safari 90%; experimental: Chrome 97.2% · Edge 96.2% · Firefox 92.9% · Safari 93.3%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.088% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/230))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/347))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 11 planned queries, 5 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-driven-animations": Chrome 86.8% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 7

---

<a id="5108483996385280-required-rtcsessiondescriptioninittype"></a>
### [Required RTCSessionDescriptionInit.type](https://chromestatus.com/feature/5108483996385280)

- **Milestone:** Chrome 160 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5108483996385280](https://chromestatus.com/feature/5108483996385280) · [chromestatuslite.com/feature/5108483996385280](https://chromestatuslite.com/feature/5108483996385280)
- **Specification:** [https://w3c.github.io/webrtc-pc/#dom-rtcsessiondescriptioninit](https://w3c.github.io/webrtc-pc/#dom-rtcsessiondescriptioninit)
- **Chromium Bug:** [https://crrev.com/c/8816042](https://crrev.com/c/8816042)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 71 other ChromeStatus features*

#### 📝 Overview

The RTCSessionDescriptionInit.type must be required according to the WebRTC spec, but it is optional in Blink.  As part of Interop 2026, we want to make it required to align with the spec and all other major browser engines.  Since required-ness cannot be controlled via WebIDL we have implemented it in C++ and guard it with a Runtime Enabled Feature that should act as a kill switch once we ship the change.   Arguably, this can also be seen as a bug fix guarded by a kill switch.

> **Motivation:** This is a spec compliance fix in the context of Interop 2026. This change aligns Chrome with the spec and all other major engines.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 140 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Making \`RTCSessionDescriptionInit.type\` a required dictionary member represents a key spec-alignment catch-up for Chromium under the Interop 2026 initiative. While both WebKit and Gecko have long adhered to the W3C WebRTC 1.0 specification by mandating \`type\`, Blink historically left it optional. Developer perception is overwhelmingly quiet and accepting, as virtually every real-world WebRTC implementation already transmits the session type explicitly during signaling.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit custom signaling layers and peer connection initialization code to ensure \`{ type, sdp }\` dictionaries always contain an explicit \`type\` ('offer', 'answer', 'pranswer', or 'rollback') before calling \`setLocalDescription()\` or \`setRemoteDescription()\`. Chromium developers can validate behavior ahead of the broader stable rollout by enabling the runtime flag in Chrome 160+ test builds.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **13 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [googlesource.com](https://chromium.googlesource.com/chromium/src/third_party/+/master/blink/renderer/modules/peerconnection/rtc_peer_connection.cc) *(chromium.googlesource.com)*
  > In the WebRTC specification, the dictionary \*\*\`RTCSessionDescriptionInit\`\*\* (passed to methods such as \`pc.setLocalDescription()\` and \`pc.setRemoteDescription()\`, or the legacy \`RTCSessionDescription\` constructor) specif...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > It is categorized under \*\*"Chromium catches up"\*\* with developer trial targeted in Chrome 160 and broad shipping scheduled around Chrome 162
- [appspot.com](https://20130808.cr-status.appspot.com/feature/5108483996385280?gate=5588295596769280) *(20130808.cr-status.appspot.com)*
  > \*\*Baseline Expectation\*\*: The entry highlights that upon shipping in Chromium, this behavior achieves Web Platform Baseline status across all major browsers
- [appspot.com](https://2016-01-12-dot-cr-status.appspot.com/feature/5108483996385280/activity) *(2016-01-12-dot-cr-status.appspot.com)*
  > \*\*Enterprise Risk Review\*\*: The Chromium review notes indicate negligible enterprise impact or compatibility risk, as virtually all real-world signaling protocols explicitly provide a session description type
- [RTCSessionDescription() - Web APIs](https://udn.realityripple.com/docs/Web/API/RTCSessionDescription/RTCSessionDescription) *(udn.realityripple.com)*
  > \*\*Code Guidance\*\*: MDN guides advise developers against relying on the deprecated \`new RTCSessionDescription()\` constructor, encouraging direct plain objects (\`{ type, sdp }\`) instead—with explicit notation that passing ...
- [chromium.org](https://issues.chromium.org/issues/577073049/dependencies) *(issues.chromium.org)*
  > \*\*Vendor Consensus\*\*: Mentioned in the broader context of Interop 2026 commitments (published across the WebKit Blog, Chromium Issue Tracker, and browser release notes) aimed at closing long-standing spec mismatches in n...

#### 📚 Platform Documentation & References

- [RTCSessionDescription: RTCSessionDescription() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCSessionDescription/RTCSessionDescription) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcsessiondescription/type/index.md?plain=1) *(github.com)*
- [RTCPeerConnection: setRemoteDescription() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setRemoteDescription) *(developer.mozilla.org)*
- [RTCSessionDescriptionInit.type must be required · Issue #3811 · GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3811) *(github.com)*
- [wpt/webrtc/RTCPeerConnection-setRemoteDescription.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/webrtc/RTCPeerConnection-setRemoteDescription.html) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 69.7% · Edge 70.1% · Firefox 88.5% · Safari 73.2%; experimental: Chrome 73.6% · Edge 73.6% · Firefox 0% · Safari 74.7%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 11 planned queries, 6 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 71 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 69.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5097864555528192-tree-scope-animation-timeline-names-"></a>
### [Tree-scope animation timeline names ](https://chromestatus.com/feature/5097864555528192)

- **Milestone:** Chrome 161 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5097864555528192](https://chromestatus.com/feature/5097864555528192) · [chromestatuslite.com/feature/5097864555528192](https://chromestatuslite.com/feature/5097864555528192)
- **Specification:** [https://www.w3.org/TR/scroll-animations-1/#timeline-scoping](https://www.w3.org/TR/scroll-animations-1/#timeline-scoping)
- **Chromium Bug:** [http://crbug.com/593089827](http://crbug.com/593089827)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/scroll-driven-animations) (Chrome: `115`, Firefox: `159`, Safari: `26`) · *group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

#### 📝 Overview

The blink implementation of name matches was based on the flat tree. The CSS working group resolved to make it loosely matched (tree-scope based).    https://github.com/w3c/csswg-drafts/issues/13974  The rationale is to be consistent with name scoping rules for other features like view transitions, and to reduce opportunities for leaking shadow DOM internals.  This was fixed as part of Interop 2026 for scroll-driven animations, but remains behind the experimental flag CSSTreeScopedScrollTimeline.  Scroll-driven animations now ship on Firefox and Safari with tree-scoped timelines.  There is a low risk of a name that previously matched for a timeline, no longer matching.  A usecounter was added (CSSTimelineTreeScopeMismatch) to catch the number of mismatches. This number has remained virtually zero with a brief spike affecting 1.8e-8% of page loads.  The mismatch is due a timeline declared inside shadowDOM being used by an animation outside the shadowDOM, which is no longer permitted per spec.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 70 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Tree-scoped animation timeline name matching aligns Chromium with the CSS Working Group specification by replacing flat-tree lookup with tree-scoped encapsulation. This change prevents named scroll and view timelines declared inside Shadow DOM from leaking to outer scopes, resolving an Interop 2026 priority. With full cross-engine consensus and Chrome shipping it by default in version 161, scroll-driven animations reach complete architectural interoperability across major browsers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit custom elements to verify that host or outer documents do not attempt to bind to timelines defined internally within shadow roots, which will now fail silently. Outer timelines can still be referenced by shadow descendants, allowing developers to design clean, encapsulated component animations using standard CSS timeline inheritance.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."
- Standards Activity (Mozilla): Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Scroll-driven animations](https://github.com/WebKit/standards-positions/issues/152) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`, `topic: animation`, `topic: scrolling`
  > *Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."*
- **Mozilla:** [Scroll-driven Animations](https://github.com/mozilla/standards-positions/issues/347) [closed] `venue: W3C`, `ready to add`, `position: positive`
  > *Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192?gate=4961133063700480) *(cr-status.appspot.com)*
  > The CSS Working Group (CSSWG) resolved (via \[Issue #13974\](https://github.com/w3c/csswg-drafts/issues/13974)) to change CSS animation timeline name matching from \*\*flat-tree matching\*\* to \*\*tree-scope matching\*\* (loosely...
- [appspot.com](https://cr-status.appspot.com/feature/6301748095483904) *(cr-status.appspot.com)*
  > A timeline declared in an \*\*outer tree (e.g., the document host)\*\* can be referenced by descendant Shadow DOM trees A timeline declared \*\*inside a Shadow DOM tree\*\* \*cannot\* be referenced from an outer or sibling tree sc...
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > This feature has a dependency on &lt;strong&gt;tree-scoping timeline names&lt;/strong&gt; (https://chromestatus.com/feature/5097864555528192), which is also behind an experimental…
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features/?search=css&new=true) *(polypane.app)*
  > …CSSBackgroundLayerCountIndependence CSS Timeline Scope Global CSSTimelineScopeGlobal &lt;strong&gt;CSS Tree Scoped Scroll Timeline CSSTreeScopedScrollTimeline&lt;/strong&gt;

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-driven-animations` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-driven-animations) (via webstatus.dev) — stable: Chrome 86.8% · Edge 87.7% · Firefox 93.3% · Safari 90%; experimental: Chrome 97.2% · Edge 96.2% · Firefox 92.9% · Safari 93.3%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.088% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/230))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/347))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 11 planned queries, 2 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 2 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-driven-animations": Chrome 86.8% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 7

---

<a id="5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate"></a>
### [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](https://chromestatus.com/feature/5149597570826240)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5149597570826240](https://chromestatus.com/feature/5149597570826240) · [chromestatuslite.com/feature/5149597570826240](https://chromestatuslite.com/feature/5149597570826240)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Chrome on Android is updating its Omnibox and New Tab Page voice search experience to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available, replacing the legacy Android system speech recognizer dialog. Existing enterprise controls continue to apply: the AudioCaptureAllowed policy governs both the new and legacy voice search flows, so no new policy is required.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 10 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Updated Voice Search UI on Chrome for Android" OR "Google App Voice Plate" chromestatus"`, `""Google App Voice Plate" chrome android voice search"`
- **Analysis:** The Updated Voice Search UI on Chrome for Android is an internal browser interface change shipping in Chrome 160 that delegates omnibox and New Tab Page voice recognition to the Google App Voice Plate rather than the legacy Android speech recognizer dialog. Because this is a browser shell and native app integration rather than a web-exposed platform API, it does not progress through standards bodies or require web engine consensus. Web platform APIs and developer-facing surfaces remain unaffected, while enterprise administrators retain coverage under the existing AudioCaptureAllowed policy.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers do not need to update codebases, implement polyfills, or adjust client-side speech recognition logic. Enterprise IT teams managing fleet devices should simply ensure existing AudioCaptureAllowed policies remain configured as intended if voice transcription must be restricted.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://chromestatus.com/feature/5124733904486400) *(chromestatus.com)*
  > Chrome Platform Status

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 10 planned queries, 0 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 1 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (2 found, 1 verified)
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5124733904486400-voice-search-ui-on-chrome-for-android-google-app-voice-plate"></a>
### [Voice search UI on Chrome for Android (Google App Voice Plate)](https://chromestatus.com/feature/5124733904486400)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5124733904486400](https://chromestatus.com/feature/5124733904486400) · [chromestatuslite.com/feature/5124733904486400](https://chromestatuslite.com/feature/5124733904486400)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Updates the Omnibox and New Tab Page voice search experience on Chrome for Android to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available. Replaces the legacy Android system speech recognizer dialog for that flow while keeping existing enterprise controls intact. The AudioCaptureAllowed policy continues to govern voice search without requiring a new policy.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 10 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Analysis:** This entry represents an internal browser shell enhancement rather than a web-facing platform API, updating Chrome for Android's Omnibox and New Tab Page to delegate voice searches to the Google App Voice Plate UI. Because it alters browser chrome behavior rather than DOM interfaces, it does not alter web content rendering or developer-facing capabilities. Standard browser engine consensus is inapplicable here, with both WebKit and Gecko registering no signals or involvement in this platform-specific integration.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers do not need to take any action or update application code, as this change does not affect the runtime environment or web-exposed speech APIs. Enterprise administrators should simply verify that their existing AudioCaptureAllowed policies remain active if voice capture needs to be managed or restricted across managed devices.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://chromestatus.com/feature/5149597570826240) *(chromestatus.com)*
  > Chrome Platform Status

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (43 found across 10 planned queries, 0 verified) · `Google Search Grounding (gemini-3.8-flash)` (4 found, 1 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5177569273053184-web-bluetooth-bluetoothremotegattservermaxwritewithoutresponsesize"></a>
### [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](https://chromestatus.com/feature/5177569273053184)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5177569273053184](https://chromestatus.com/feature/5177569273053184) · [chromestatuslite.com/feature/5177569273053184](https://chromestatuslite.com/feature/5177569273053184)
- **Specification:** [https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize](https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize)
- **Chromium Bug:** [https://issues.chromium.org/issues/40265040](https://issues.chromium.org/issues/40265040)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/web-bluetooth) (Chrome: `70`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

#### 📝 Overview

Adds BluetoothRemoteGATTServer.maxWriteWithoutResponseSize, which reports the largest payload that writeValueWithoutResponse() can send in one ATT packet. A maxwritewithoutresponsesizechanged event notifies applications when Chrome observes the value change, allowing applications to size chunks without assuming a 20-byte limit.   it depends on: https://chromestatus.com/feature/5138797158334464 and will be shipped together.  implementation: https://chromium-review.googlesource.com/c/chromium/src/+/7879985  Bug: 40265040, 40686244, 40163619

> **Motivation:** Web Bluetooth applications currently cannot determine the largest payload accepted by writeValueWithoutResponse() for an active GATT connection. They must hard-code the 20-byte default, use platform-specific heuristics, or probe with writes and handle platform-dependent failures or truncation. Exposing the usable payload size allows applications to...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-30; footprint 360 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""maxWriteWithoutResponseSize" web bluetooth"`, `""BluetoothRemoteGATTServer.maxWriteWithoutResponseSize""`, `""maxwritewithoutresponsesizechanged""`
- **Analysis:** Shipping enabled by default in Chromium browsers including Chrome 160 and Microsoft Edge 160, BluetoothRemoteGATTServer.maxWriteWithoutResponseSize resolves the historic BLE '20-byte wall' by directly exposing the negotiated ATT payload capacity for unacknowledged writes. IoT and web-hardware developers strongly favor the feature for unlocking high-throughput data transfer without fragile platform heuristics. However, overall web engine consensus remains deeply fractured because Safari and Firefox maintain standing objections to the broader Web Bluetooth specification.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams targeting Web Bluetooth in production should implement progressive enhancement, querying maxWriteWithoutResponseSize when present and listening to maxwritewithoutresponsesizechanged while keeping a safe 20-byte chunking fallback for older environments. Because Web Bluetooth remains unavailable in Firefox and Safari, this optimization should be paired with user messaging or alternative native bridges for non-Chromium users.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](https://github.com/mozilla/standards-positions/issues/1473) [open] `venue: W3C CG`, `topic: API`

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img464-dot-cr-status.appspot.com) *(img464-dot-cr-status.appspot.com)*
  > Recent developer publications, platform release notes, and author blogs highlight the release and implementation of \*\*\`BluetoothRemoteGATTServer.maxWriteWithoutResponseSize\`\*\* (shipping enabled by default in \*\*Chrome 160...
- [microsoft.com](https://learn.microsoft.com/pt-br/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Recent developer publications, platform release notes, and author blogs highlight the release and implementation of \*\*\`BluetoothRemoteGATTServer.maxWriteWithoutResponseSize\`\*\* (shipping enabled by default in \*\*Chrome 160...
- [Web Bluetooth: How Large Can a Write Be? - Helmut Januschka](https://www.januschka.com/chromium-webbluetooth-mtu.html) *(januschka.com)*
  > \*\*The Problem ("The 20-Byte Wall"):\*\* In Bluetooth Low Energy (BLE), the default ATT Maximum Transmission Unit (MTU) is 23 bytes, leaving only 20 bytes for payload after subtracting the 3-byte ATT header Although modern ...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/ssx-gmg5l3c/m/IxPDhdrIDwAJ) *(groups.google.com)*
  > Developers were forced to defensively hardcode 20-byte chunks, use unreliable platform heuristics, or risk silent truncation and unhandled GATT errors (notably on Windows) \*\*Cross-Platform Challenges:\*\* Unpacks how diffe...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QM8hDCKgjN0/m/aWFV3Ud2CQAJ) *(groups.google.com)*
  > \*\*\`maxwritewithoutresponsesizechanged\` event\*\*: Dispatched on \`BluetoothRemoteGATTServer\` (which was updated to inherit from \`EventTarget\`) whenever the underlying OS signals an MTU renegotiation or update \*\*Source:\*\* W3...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*Source:\*\* \*web.dev — "New to the web platform"\* and \*Chrome 160 Release Notes / Chrome Platform Status\* Listed as a key addition to the Web Bluetooth suite in Chrome 160

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWri...
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com · 2026-10-09T21:14:08)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > …spec conventions wrong anywhere. Thanks! See &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; -- Sent via github-notify-ml as configured in…

#### 📚 Platform Documentation & References

- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)*
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com)*
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Helmut Januschka via GitHub on 2026-06-19 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0014.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from David Lechner via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0016.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Demo](https://static.januschka.com/i-40265040)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (37 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5191118118584320-webapplaunch-user-activation-on-focus-existing-launch-delivery"></a>
### [WebAppLaunch: user activation on focus-existing launch delivery](https://chromestatus.com/feature/5191118118584320)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5191118118584320](https://chromestatus.com/feature/5191118118584320) · [chromestatuslite.com/feature/5191118118584320](https://chromestatuslite.com/feature/5191118118584320)
- **Specification:** [https://wicg.github.io/web-app-launch/#dfn-prepare-an-application-context](https://wicg.github.io/web-app-launch/#dfn-prepare-an-application-context)
- **Chromium Bug:** [https://crbug.com/583976233](https://crbug.com/583976233)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/app-launch-handler) (Chrome: `110`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Grants transient user activation to an installed web app's existing window when a launch is delivered into it through the launch\_handler "focus-existing" client mode. Today the launchQueue consumer runs without activation even though the user clicked a link, shortcut, file, or share that caused the launch, so the page cannot call activation-gated APIs such as window.open() or requestFullscreen() in response. With activation granted at delivery, apps that use focus-existing to avoid duplicate windows can still open a separate window when the launched URL belongs to a different document or workspace, in the same way a click on a Notification created by the page already activates that page.

> **Motivation:** launch\_handler "focus-existing" routes every launch into the most recently used app window and delivers LaunchParams with no user activation, so the launchQueue consumer cannot open a window for a launch that belongs to a different document or workspace, nor call other activation-gated APIs. Each launch is one user action outside the app. Precedent...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-30; footprint 160 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Enabled by default starting in Chrome 160, this enhancement resolves a long-standing limitation in the Web App Launch Handler specification by granting transient user activation to an installed PWA's existing window upon delivering a launch under the 'focus-existing' mode. This change allows launchQueue consumers to execute activation-gated APIs like window.open() or requestFullscreen() without triggering popup blockers, unlocking multi-window document and workspace routing for desktop PWAs. However, the underlying Launch Handler API remains confined to Chromium browsers, leaving overall cross-engine interoperability in limited availability.

**Key Recommendations & Takeaways:**
- Actionable Advice: PWAs utilizing 'focus-existing' can immediately take advantage of transient activation inside window.launchQueue.setConsumer callbacks to open secondary windows or request permissions in Chromium environments. Teams should continue strictly guarding these patterns behind launchQueue feature detection and provide standard multi-tab fallbacks for Safari and Firefox users.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [progressivewebapps.com](https://progressivewebapps.com/capabilities/file-handling) *(progressivewebapps.com)*
  > Consequently, the \`launchQueue\` callback could not execute activation-gated APIs—calls to \`window.open()\` were blocked by popup blockers, and requests like \`requestFullscreen()\` or certain file-permission prompts were re...
- [chromestatus.com](https://chromestatus.com/feature/5191118118584320/activity) *(chromestatus.com)*
  > \*\*Summary:\*\* The official entry outlines the ergonomics and rationale for the change Chrome tracks this activation under the internal notification type \`UserActivationNotificationType.kWebAppLaunch\`
- [progressivewebapps.com](https://progressivewebapps.com/capabilities/file-system) *(progressivewebapps.com)*
  > \*\*Additive and Zero-Friction:\*\* For existing PWAs using \`focus-existing\`, no manifest changes or API signature updates are required—activation-gated APIs inside existing \`setConsumer()\` handlers simply begin working with...
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Grants transient &lt;strong&gt;user activation&lt;/strong&gt; to an installed web app&#x27;s existing window when a &lt;strong&gt;launch is delivered&lt;/strong&gt; into it through the launch\_handler &quot;focus-existing&quot; client mode.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [github.com](https://github.com/WICG/manifest-incubations/issues) *(github.com)*
- [github.com](https://github.com/WICG/web-app-launch/blob/main/sw_launch_event.md) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*

#### 🌐 Web-features Group Context

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.014% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "app-launch-handler", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "app-launch-handler" has no test results)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5180947573112832-webtransport-congestion-control"></a>
### [WebTransport congestion control](https://chromestatus.com/feature/5180947573112832)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5180947573112832](https://chromestatus.com/feature/5180947573112832) · [chromestatuslite.com/feature/5180947573112832](https://chromestatuslite.com/feature/5180947573112832)
- **Specification:** [https://www.w3.org/TR/webtransport/#dom-webtransportoptions-congestioncontrol](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-congestioncontrol)
- **Chromium Bug:** [https://issues.chromium.org/issues/501268547](https://issues.chromium.org/issues/501268547)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Neutral` · Safari: `Neutral`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds the congestionControl constructor option and read-only attribute to WebTransport. Applications can request "default", "throughput", or "low-latency" behavior, allowing the user agent to select suitable congestion-control behavior for each session.

> **Motivation:** WebTransport applications have different performance requirements. Interactive applications prioritize low latency, while bulk transfers prioritize throughput. This hint lets applications express that preference without selecting or controlling a specific congestion-control algorithm.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-20 points since 2026-11-16; footprint 280 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The WebTransport congestion control option and read-only attribute provide web applications with a standardized, declarative way to request 'default', 'throughput', or 'low-latency' transport behavior over QUIC/HTTP/3 sessions. Shipped enabled by default in Chromium 159, the feature addresses critical performance tuning requirements for interactive media and bulk data transfers without requiring user agents to expose low-level congestion algorithm primitives. While core WebTransport has achieved baseline availability across modern browsers, this fine-grained session-tuning capability is currently making its way through cross-engine adoption.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams developing WebTransport services should safely supply 'low-latency' or 'throughput' in their session constructor options today, as engines lacking support simply ignore unrecognized dictionary keys. Developers should check the read-only transport.congestionControl property post-connection to confirm whether the browser applied the requested profile or fell back to default behavior.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebTransport congestion control option and attribute](https://github.com/WebKit/standards-positions/issues/734) [open] 
- **Mozilla:** [WebTransport congestion control option and attribute](https://github.com/mozilla/standards-positions/issues/1472) [open] `venue: W3C`, `topic: API`, `team: Networking`
  > *Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5180947573112832) *(cr-status.appspot.com)*
  > The \*\*WebTransport congestion control\*\* feature introduces the \`congestionControl\` option to the \`WebTransport\` constructor along with a read-only \`congestionControl\` instance property Web applications operating over HTT...
- [appspot.com](https://20130808.cr-status.appspot.com/feature/5180947573112832?gate=5529995941380096) *(20130808.cr-status.appspot.com)*
  > \*\*Standards Alignment\*\*: Led by contributors from Microsoft and Google, with W3C Candidate Recommendation integration \*\*Firefox / WebKit\*\*: Both Mozilla and Apple have expressed neutral-to-positive positions on the speci...
- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we up...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm conce...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17847.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 22 Oct 2026 13:45...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com · 2026-10-21T17:43:58)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab ...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we up...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm conce...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17847.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 22 Oct 2026 13:45...

#### 📚 Platform Documentation & References

- [WebTransport: congestionControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/congestionControl) *(developer.mozilla.org)*
- [Pluggable Congestion Control · Issue #365 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/365) *(github.com)*
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com)*
- [WebTransport congestion control option and attribute · Issue #1472 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1472) *(github.com)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 2 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="5107682460696576-capability-elements-icon-only-mode"></a>
### [Capability Elements Icon-only mode](https://chromestatus.com/feature/5107682460696576)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5107682460696576](https://chromestatus.com/feature/5107682460696576) · [chromestatuslite.com/feature/5107682460696576](https://chromestatuslite.com/feature/5107682460696576)
- **Specification:** [https://github.com/w3c/mediacapture-extensions/pull/184](https://github.com/w3c/mediacapture-extensions/pull/184)
- **Chromium Bug:** [https://g-issues.chromium.org/issues/583741580](https://g-issues.chromium.org/issues/583741580)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/permissions) (Chrome: `44`, Firefox: `46`, Safari: `16`) · *group-level data: web-features [`permissions`](https://webstatus.dev/features/permissions), shared with 5 other ChromeStatus features*

#### 📝 Overview

Introduces a new attribute to render Capability Elements(&lt;camera&gt;, &lt;microphone&gt; and &lt;geolocation&gt;) as compact icon buttons without text using a \`displayhint\` attribute. This gives developers flexible UI density for spatial layouts such as map controls and video floating trays while preserving native security guarantees and full screen reader accessibility.  This is an extension to the recently released Capability Elements https://chromestatus.com/feature/5153829504024576

> **Motivation:** Capability elements currently default to a horizontal button layout containing an icon and mandatory localized text that cannot be removed or customized. However, modern web layouts such as interactive maps and video conferencing floating trays rely heavily on compact, icon-only UI patterns. Providing a declarative display mode allows developers to...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-20 points since 2026-11-30; footprint 200 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Capability Elements Icon-only mode""`, `""Capability Elements" camera microphone geolocation blink dev"`
- **Analysis:** Capability Elements Icon-only mode introduces the declarative displayhint="icon-only" attribute for elements such as &lt;camera&gt;, &lt;microphone&gt;, and &lt;geolocation&gt;, allowing developers to render compact, text-free buttons for dense layouts while preserving browser-mediated security and accessibility guarantees. Enabled by default in Chrome 160, this extension resolves a primary developer critique regarding mandatory horizontal localized text in Page-Embedded Permission Controls. However, the capability remains a Chromium-led initiative with pending formal signals and implementation commitments from other major engine vendors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt Capability Elements and displayhint="icon-only" strictly as progressive enhancements, pairing them with robust feature detection to fall back gracefully to traditional permission flows on Safari and Firefox. Production layouts should not assume icon-only rendering is globally supported until the Media Capture Extensions specification PR is finalized and multi-engine tracking advances.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [azukiazusa.dev](https://azukiazusa.dev/en/blog/capability-elements-icon-only) *(azukiazusa.dev)*
  > \*\*Capability Elements Icon-only Mode\*\* introduces an optional attribute—primarily targeted as \`displayhint="icon-only"\` (also referenced as \`displaymode="icon-only"\` in early Canary implementations) Previously, Capabilit...
- [\[blink-dev\] Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18011.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Chromestatus Thu, 12 Nov 2026 07:52:26 -0800 Contact ema...
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18067.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Chris Harrelson Mon, 23 Nov 2026 13:34:3...
- [\[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18047.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode 'Dan Clark' via blink-dev Wed, 18 Nov 2026 10:03...
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18064.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Thomas Nguyen Mon, 23 Nov 2026 10:44:46 ...
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18071.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Mike Taylor Mon, 23 Nov 2026 13:57:48 -0...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18011.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Chromestatus Thu, 12 Nov 2026 07:52:26 -0800 Contact ema...
- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Launch: launch/4475538 Chromestatus: &lt;strong&gt;chromestatus.com/feature/5107682460696576&lt;/strong&gt; Bug: 514564817 Change-Id: I1ab1f1d473e2be948891a11337786911da68296f…
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Launch: launch/4475538 Chromestatus: &lt;strong&gt;chromestatus.com/feature/5107682460696576&lt;/strong&gt; Bug: 514564817 Change-Id: I1ab1f1d473e2be948891a11337786911da68296f…
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18067.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Chris Harrelson Mon, 23 Nov 2026 13:34:3...
- [\[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18047.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode 'Dan Clark' via blink-dev Wed, 18 Nov 2026 10:03...

#### 📚 Platform Documentation & References

- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)*
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `permissions` on [wpt.fyi](https://wpt.fyi/results?q=feature:permissions) (via webstatus.dev) — stable: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 36.8%; experimental: Chrome 68.4% · Edge 68.4% · Firefox 100% · Safari 36.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`permissions`](https://webstatus.dev/features/permissions), shared with 5 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/19))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (34 found across 13 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 1 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "permissions", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "permissions": Chrome 68.4% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="6325545693478912-prompt-api-sampling-mode"></a>
### [Prompt API Sampling Mode](https://chromestatus.com/feature/6325545693478912)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6325545693478912](https://chromestatus.com/feature/6325545693478912) · [chromestatuslite.com/feature/6325545693478912](https://chromestatuslite.com/feature/6325545693478912)
- **Specification:** [https://webmachinelearning.github.io/prompt-api](https://webmachinelearning.github.io/prompt-api)
- **Chromium Bug:** [https://issues.chromium.org/573612811](https://issues.chromium.org/573612811)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Negative` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/languagemodel) (Chrome: `148`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 3 other ChromeStatus features*

#### 📝 Overview

Allows developers to configure language model output variety and creativity in the Prompt API using high-level samplingMode presets. Instead of exposing raw numerical parameters like topK and temperature that vary unpredictably across models, developers can choose semantic presets ranging from "most-predictable" for deterministic extraction to "most-creative" for open-ended brainstorming. The browser maps these presets to optimal sampling hyperparameters for the underlying model, providing developers with reliable response tuning while preserving cross-browser interoperability.  enum LanguageModelSamplingMode {   "most-predictable",      // For strict consistency/factual extraction   "predictable",           // For highly focused outputs   "slightly-predictable",  // For moderately focused, consistent outputs   "balanced",              // The default state for standard prompting   "slightly-creative",     // For moderately varied, expressive outputs   "creative",              // For tasks favoring variety over strict facts   "most-creative"          // For maximum token diversity and brainstorming };  This feature is an enhancement of the Prompt API (https://chromestatus.com/feature/5134603979063296).

> **Motivation:** Web developers using the Prompt API often need to steer response variance to match their task, such as deterministic decoding for structured data extraction, classification, and tool calling, or higher output diversity for open-ended drafting and brainstorming. Raw numerical hyperparameters (\`temperature\` and \`topK\`) were excluded from the initial ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-30 points since 2026-11-30; footprint 300 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** The Prompt API Sampling Mode introduces seven semantic presets (from 'most-predictable' to 'most-creative') to replace model-specific hyperparameters like temperature and topK, directly responding to cross-model interoperability concerns raised during W3C TAG architectural reviews. While Chromium is driving the feature toward general availability as part of its Built-in AI roadmap, the underlying Prompt API lacks multi-engine consensus. The broader platform remains heavily split, as Gecko and WebKit have taken firm negative positions against exposing on-device language models via this JavaScript interface.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat the Prompt API and samplingMode presets strictly as an optional progressive enhancement guarded by runtime feature checks and LanguageModel availability probing. Production web applications requiring reliable cross-browser generation should continue using cloud-hosted LLM endpoints or WebAssembly-based client models as their primary fallback.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."
- Standards Activity (Mozilla): Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [ML Prompt API](https://github.com/WebKit/standards-positions/issues/495) [closed] `position: oppose`, `topic: artificial intelligence (AI)`, `concerns: interoperability`, `concerns: privacy`, `topic: web apis`, `venue: WICG`, `concerns: portability`, `from: Google`
  > *Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."*
- **Mozilla:** [Prompt API](https://github.com/mozilla/standards-positions/issues/1213) [closed] `venue: W3C CG`, `position: negative`, `concerns: interoperability`, `topic: API`
  > *Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."*
- **W3C TAG:** [Other Spec Review: Prompt API Sampling Mode](https://github.com/w3ctag/design-reviews/issues/1308) [open] `Review type: later review`, `Meeting: Atlantic`
  > *Latest discussion from @isaacahouma: "Hi @toreini and @jyasskin, thanks for picking up this review!  Quick timeline note: we are targeting Chrome M160, which branches on Monday, November 3..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img728-dot-cr-status.appspot.com/feature/6325545693478912) *(img728-dot-cr-status.appspot.com)*
  > The \*\*Prompt API Sampling Mode\*\* is an enhancement to the W3C Web Machine Learning Community Group's Prompt API (powering Chrome's Built-in AI) Previously, developers adjusted model outputs using low-level numerical hype...
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > To solve this, raw numerical parameters were deprecated for standard web pages (retained only in Chrome Extensions) \*\*Implementation:\*\* \`samplingMode\` can be passed to both \`LanguageModel.create()\` and \`LanguageModel.ava...
- [appspot.com](https://20130808.cr-status.appspot.com/feature/6325545693478912?gate=6484998367608832) *(20130808.cr-status.appspot.com)*
  > Browser engines map these semantic presets to optimal model-specific sampling hyper-parameters under the hood, ensuring cross-browser interoperability while unlocking engine-level performance optimizations (e.g., greedy ...
- [google.com](https://chromewebstore.google.com/detail/built-in-ai/aekdeffgkjegkdbdnkllpaeakcapfjdb) *(chromewebstore.google.com)*
  > \*\*Polyfill Support:\*\* Community tools (such as Chrome Web Store Built-in AI polyfills using Transformers.js / cloud APIs) have adopted the \`samplingMode\` enum mapping to translate presets to provider-specific temperature...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Cont...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Cont...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18075.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Daniel Bratell Wed, 25 Nov 2026 07:51:12 -...
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com · 2026-11-07T13:07:54)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign...

#### 📚 Platform Documentation & References

- [Proposal: Introduce Categorical Sampling Modes for the Prompt API · Issue #203 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/203) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageModel/prompt) *(developer.mozilla.org)*
- [prompt-api/README.md at main · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/blob/main/README.md) *(github.com)*
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Prompt API Sampling Mode Demo](https://isaacahouma.github.io/prompt-api-sampling-presets)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `languagemodel` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagemodel) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.000005% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/420))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/1213)) · concerns: `interoperability`
- **WebKit:** oppose ([standards position](https://github.com/WebKit/standards-positions/issues/495)) · concerns: `interoperability`, `privacy`, `portability`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (6 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "languagemodel", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagemodel": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 11

---

<a id="5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions"></a>
### [Ship anchor-visible and anchor-valid, and deprecate the plural versions](https://chromestatus.com/feature/5136123851571200)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5136123851571200](https://chromestatus.com/feature/5136123851571200) · [chromestatuslite.com/feature/5136123851571200](https://chromestatuslite.com/feature/5136123851571200)
- **Specification:** [https://drafts.csswg.org/css-anchor-position-1/#position-visibility](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- **Chromium Bug:** [https://issues.chromium.org/issues/526682332](https://issues.chromium.org/issues/526682332)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/anchor-positioning) (Chrome: `157`, Firefox: `162`, Safari: `27`) · *group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

#### 📝 Overview

The CSSWG resolved to rename \`anchors-valid\` --&gt; \`anchor-valid\` \[1\] and \`anchors-visible\` --&gt; \`anchor-visible\` \[2\]. To accomplish this, we'll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions. At a later date, we will remove the plural variants. This chromestatus is only about shipping the new versions, and deprecating the old ones (but not removing them).  \[1\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4180411971 \[2\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4390233490

> **Motivation:** CSSWG resolved to rename, and to maintain baseline status for anchor positioning, Chrome needs to ship the new names.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-30 points since 2026-11-16; footprint 250 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS Working Group resolved to simplify the \`position-visibility\` keywords from plural (\`anchors-valid\`, \`anchors-visible\`) to singular (\`anchor-valid\`, \`anchor-visible\`), matching the singular naming convention used across the CSS Anchor Positioning specification. Chromium 157 and Edge 157 shipped the singular variants while retaining the plural forms as deprecated aliases to avoid breaking existing web applications. Web standard documentation platforms, including MDN Web Docs and Can I Use, have updated reference material to reflect the updated standard while noting alias deprecation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should immediately adopt \`anchor-valid\` and \`anchor-visible\` for all new CSS Anchor Positioning rules and audit existing codebases to replace plural keywords. While the alias fallback ensures zero immediate web compatibility breakage, authoring singular syntax ensures long-term specification compliance across modern browsers.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136856479039488) *(chromestatus.com)*
  > To support this standard, browser engines—led by Chromium starting in Chrome 157—shipped the singular variants while maintaining alias support for the plural variants The spec clarification notes that because an element'...
- [caniuse.com](https://caniuse.com/wf-anchor-positioning-position-visibility-plurals) *(caniuse.com)*
  > The plural versions are officially deprecated and flagged for eventual removal once developers transition to the singular syntax This allows current web applications using plural values to function while browser document...
- [Introducing the CSS anchor positioning API  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/anchor-positioning-api) *(developer.chrome.com)*
  > However, nearly all other properties in the spec use singular descriptors (e.g., \`anchor-name\`, \`position-anchor\`, \`anchor-scope\`) Developers building modern popovers, tooltips, or dynamic menus using \`position-visibilit...
- [caniuse.com](https://caniuse.com/mdn-css_properties_position-visibility_anchor-valid) *(caniuse.com)*
  > Updates:\*\* \*\`position-visibility: anchor-valid\` / \`anchors-valid\` tables\*
- [Anchor positioning  \|  web.dev](https://web.dev/learn/css/anchor-positioning) *(web.dev)*
  > \*\*Impact on Web Developers:\*\* Developer resources and tutorials on web platforms (such as \`web.dev\` and \`CSS-Tricks\`) are updating code snippets to use \`anchor-visible\` and \`anchor-valid\`
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…

#### 🔗 Inbound Citations & Reverse Links

- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17543.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and depr...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate th...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Thu, 24 Sep 2026 17:07...

#### 📚 Platform Documentation & References

- [position-visibility CSS property - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1457) *(github.com)*
- [\[Bug\]: Sidebar logs a Chrome deprecation warning for \`position-visibility: anchors-visible\` · Issue #38358 · storybookjs/storybook · GitHub](https://github.com/storybookjs/storybook/issues/38358) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [fix(foundations): anchor positioning is not Baseline yet; use the renamed position-visibility value by jdevalk · Pull Request #329 · jdevalk/specification.website · GitHub](https://github.com/jdevalk/specification.website/pull/329) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 96.3% · Edge 96.3% · Firefox 82.5% · Safari 92.7%; experimental: Chrome 97.2% · Edge 97.2% · Firefox 88.3% · Safari 93.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.11% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (71 found across 11 planned queries, 21 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "anchor-positioning", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "anchor-positioning": Chrome 96.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5085237991309312-case-sensitive-anchor-name-matching-in-quirks-mode"></a>
### [Case-sensitive anchor name matching in quirks mode](https://chromestatus.com/feature/5085237991309312)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5085237991309312](https://chromestatus.com/feature/5085237991309312) · [chromestatuslite.com/feature/5085237991309312](https://chromestatuslite.com/feature/5085237991309312)
- **Specification:** [https://html.spec.whatwg.org/multipage/browsing-the-web.html#find-a-potential-indicated-element](https://html.spec.whatwg.org/multipage/browsing-the-web.html#find-a-potential-indicated-element)
- **Chromium Bug:** [https://issues.chromium.org/issues/40829784](https://issues.chromium.org/issues/40829784)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`

#### 📝 Overview

Anchor name matching for fragment navigation will become case-sensitive in quirks mode, matching the behavior in standards mode. Previously, navigating to #Foo could match &lt;a name="foo"&gt; in quirks mode. This aligns Chromium with Safari, Firefox, and the HTML specification, which do not perform case-insensitive matching.

> **Motivation:** In quirks mode, Chromium performs case-insensitive anchor name matching for fragment navigation, while Safari and Firefox always use case-sensitive matching. This inconsistency creates an interop gap. Use counter data shows the case-insensitive fallback fires on ~0.0001% of page loads, confirming minimal compatibility risk.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-30 points since 2026-11-30; footprint 90 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""anchor name matching" "quirks mode" blink-dev"`, `""Case-sensitive anchor name matching in quirks mode""`
- **Analysis:** Shipping in Chrome 160 and Microsoft Edge 160, Chromium has updated fragment navigation in quirks mode to perform case-sensitive anchor name matching, directly mirroring standards mode. This update resolves an interoperability gap by aligning Chromium with the WHATWG HTML specification and prevailing browser implementations. Telemetry indicated the legacy case-insensitive fallback was triggered on only ~0.0001% of page loads, successfully establishing cross-engine consistency with minimal web compatibility risk.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining older web properties should ensure all documents specify a valid \`&lt;!DOCTYPE html&gt;\` preamble to run in standards mode. If maintaining legacy pages in quirks mode, developers should audit fragment links to verify that hash targets match the exact casing of destination \`id\` and legacy anchor \`name\` attributes.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromium.org](https://issues.chromium.org/40829784) *(issues.chromium.org)*
  > \*\*Source:\*\* \*Chromium Issue Tracker\* Details test cases showing how Chromium previously matched \`#Foo\`, \`#FOO\`, and \`#foo\` to the same header anchor in quirks mode, while Gecko and WebKit only matched the exact case (\`#F...
- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestat...
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > &lt;strong&gt;In quirks mode, fragment navigation now matches anchor names case-sensitively&lt;/strong&gt;, like in standards mode.
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Anchor name matching for fragment navigation will become case-sensitive in quirks mode&lt;/strong&gt;, matching the behavior in standards mode.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;Anchor name matching for fragment navigation will become case-sensitive in quirks mode&lt;/strong&gt;, matching the behavior in standards mode.
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > Case-sensitive anchor name matching in quirks mode &lt;strong&gt;Anchor name matching for fragment navigation will become case-sensitive in quirks mode&lt;/strong&gt;, matching the behavior in standards mode.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestat...
- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com · 2026-11-09T08:06:34)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with a...

#### 📚 Platform Documentation & References

- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 11 planned queries, 6 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 1 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5123480866783232-cssimportrulestylesheet-"></a>
### [CSSImportRule.styleSheet ](https://chromestatus.com/feature/5123480866783232)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5123480866783232](https://chromestatus.com/feature/5123480866783232) · [chromestatuslite.com/feature/5123480866783232](https://chromestatuslite.com/feature/5123480866783232)
- **Specification:** [https://drafts.csswg.org/cssom/#the-cssimportrule-interface](https://drafts.csswg.org/cssom/#the-cssimportrule-interface)
- **Chromium Bug:** [https://issues.chromium.org/issues/40266154](https://issues.chromium.org/issues/40266154)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/import) (Chrome: `1`, Firefox: `1`, Safari: `1`) · *group-level data: web-features [`import`](https://webstatus.dev/features/import), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Returns null from CSSImportRule.styleSheet when an @import rule has no associated stylesheet, including when its supports() condition is false. This lets developers check whether a stylesheet is associated with the rule before accessing its properties.

> **Motivation:** CSS Cascade requires CSSImportRule.styleSheet to return null when an @import supports() condition does not match, and CSSOM declares the attribute nullable. This change aligns Chromium with those requirements.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-40 points since 2026-11-16; footprint 355 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"w3c csswg drafts 8608 CSSImportRule styleSheet"`, `"CSSImportRule styleSheet null supports condition"`, `"WebKit standards positions Allow CSSImportRule styleSheet to be null"`
- **Analysis:** Making CSSImportRule.styleSheet evaluate to null when an @import rule lacks an associated stylesheet—such as when a supports() condition fails—brings Chromium and Microsoft Edge 159 into strict alignment with CSSOM and CSS Cascading specifications. This change eliminates long-standing ambiguities surrounding uninstantiated or blocked stylesheets while preventing unnecessary network fetching. Browser consensus is solid following W3C CSS Working Group resolutions clarifying nullable CSSOM attributes.

**Key Recommendations & Takeaways:**
- Actionable Advice: Style-inspection utilities and script authors should adopt optional chaining or explicit null checks (e.g., \`rule.styleSheet?.cssRules\`) when introspecting imported stylesheets with conditional rules. Relying on this nullable pattern provides future-proof CSSOM traversal without needing polyfills.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Allow CSSImportRule.styleSheet to be null](https://github.com/WebKit/standards-positions/issues/325) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5123480866783232?gate=6592750389690368) *(cr-status.appspot.com)*
  > In the CSS Object Model (CSSOM) and CSS Cascading & Inheritance specifications, \*\*\`CSSImportRule.styleSheet\`\*\* is defined as nullable \*\*Details:\*\* Chrome Platform Status noted that CSS Cascade requires browsers not to fe...
- [webkit.org](https://results.webkit.org/commit?repository_id=webkit&branch=main&ref=326678%40main) *(results.webkit.org)*
  > When an \`@import\` rule has no associated stylesheet—specifically when its conditional \`supports()\` condition evaluates to \`false\`—the browser does not fetch the stylesheet and \`rule.styleSheet\` returns \*\*\`null\`\*\* \*\*WebKi...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > This update allows developers and tooling authors to reliably test \`if (rule.styleSheet)\` before attempting to inspect properties such as \`rule.styleSheet.cssRules\`, preventing runtime \`TypeError\` exceptions \*\*Coverage:\*...
- [chromestatus.com](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*What was announced:\*\* Chrome officially aligned Blink with the CSSOM and CSS Cascading specifications by ensuring \`CSSImportRule.styleSheet\` evaluates to \`null\` whenever an \`@import\` rule has no attached stylesheet
- [appspot.com](https://cr-status.appspot.com/feature/5123480866783232?gate=5165701670371328) *(cr-status.appspot.com)*
  > \*\*What was announced:\*\* Chrome officially aligned Blink with the CSSOM and CSS Cascading specifications by ensuring \`CSSImportRule.styleSheet\` evaluates to \`null\` whenever an \`@import\` rule has no attached stylesheet Thi...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*Summary:\*\* Highlighted in web.dev’s platform monthly wrap-up as part of a batch of standards-conformance fixes (alongside single-axis scroll snap improvements and \`accent-color\` keyword alignments)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com · 2026-10-29T23:03:41)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [Release merge\_pr\_43441 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_43441) *(github.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/ku3YsLTllY4 ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5123480866783232&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](http://www.mail-archive.com/blink-dev@chromium.org/msg17901.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet \[email&#160;protected\] Thu, 29 Oct 2026 16:20:25 -0700 Thank you for...
- [\[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet 'Dan Clark' via blink-dev Fri, 23 Feb 2024 17:41:36 -0800 An interes...

#### 📚 Platform Documentation & References

- [Allow CSSImportRule.styleSheet to be null · Issue #325 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/325) *(github.com)*
- [w3.org](https://www.w3.org/TR/2018/CR-css-cascade-4-20180828) *(w3.org)*
- [CSSImportRule - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSImportRule) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSImportRule/supportsText) *(developer.mozilla.org)*
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `import` on [wpt.fyi](https://wpt.fyi/results?q=feature:import) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 100% · Safari 97%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 11 planned queries, 27 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "import", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "import": Chrome 100% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 3

---

<a id="5148774971342848-webtransport-datagram-readable-stream-type"></a>
### [WebTransport Datagram readable stream type](https://chromestatus.com/feature/5148774971342848)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5148774971342848](https://chromestatus.com/feature/5148774971342848) · [chromestatuslite.com/feature/5148774971342848](https://chromestatuslite.com/feature/5148774971342848)
- **Specification:** [https://www.w3.org/TR/webtransport/#dom-webtransportoptions-datagramsreadabletype](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-datagramsreadabletype)
- **Chromium Bug:** [https://issues.chromium.org/issues/547572475](https://issues.chromium.org/issues/547572475)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `In development`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds the  WebTransportOptions.datagramsReadableType  constructor option. By default, incoming WebTransport Datagrams are exposed through a default  ReadableStream. Applications that require BYOB reading can request a readable byte stream by setting datagramsReadableType: "bytes" .

> **Motivation:** WebTransport Datagrams are discrete messages rather than an undifferentiated byte sequence. A readable byte stream can lose empty Datagrams and can lose message boundaries when BYOB reads use a minimum byte count spanning multiple Datagrams.  Making a default  ReadableStream  the default preserves Datagram boundaries and empty Datagrams. Applicatio...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-40 points since 2026-11-16; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The datagramsReadableType option in WebTransport brings browser implementations into full alignment with the W3C WebTransport specification by making a default ReadableStream the default for incoming datagrams while requiring an explicit 'bytes' opt-in for byte-stream BYOB reading. This change corrects legacy engine divergences—particularly in Chromium, which previously permitted BYOB readers implicitly—ensuring that discrete message boundaries and zero-length datagrams are not lost or corrupted during stream reads. Shipped enabled by default in Chrome 159 and Microsoft Edge 159, and supported across Firefox and WebKit trunks, this feature provides cross-engine consistency for real-time web transport.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit existing WebTransport applications immediately: if your client code relies on ReadableStreamBYOBReader for zero-copy allocations, explicitly pass datagramsReadableType: 'bytes' into the WebTransport constructor, and implement feature detection to gracefully fall back to a default reader on older browser versions.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > The \`WebTransportOptions.datagramsReadableType\` constructor option allows developers to specify the type of stream exposed by \`transport.datagrams.readable\` \*\*Default Behavior (\`ReadableStream\`):\*\* Incoming WebTransport ...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > This enables reading via a \`ReadableStreamBYOBReader\` (Bring-Your-Own-Buffer), facilitating zero-copy reads and reducing garbage collection pressure \*\*Browser Alignment:\*\* Shipped in Firefox 160 and Chrome 159 across des...
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Chromestatus Mon, 14 Sep 2026 ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Chromestatus Mon, 14 Sep 2026 ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 ...

#### 📚 Platform Documentation & References

- [WebTransportDatagramDuplexStream: readable property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/readable) *(developer.mozilla.org)*
- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="4860330806214656-webtransport-keying-material-export"></a>
### [WebTransport keying material export](https://chromestatus.com/feature/4860330806214656)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4860330806214656](https://chromestatus.com/feature/4860330806214656) · [chromestatuslite.com/feature/4860330806214656](https://chromestatuslite.com/feature/4860330806214656)
- **Specification:** [https://www.w3.org/TR/webtransport/#dom-webtransport-exportkeyingmaterial](https://www.w3.org/TR/webtransport/#dom-webtransport-exportkeyingmaterial)
- **Chromium Bug:** [https://issues.chromium.org/issues/556304550](https://issues.chromium.org/issues/556304550)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `In development`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds WebTransport.exportKeyingMaterial(), which allows an application to derive cryptographic keying material bound to an established WebTransport session.  The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;. Chromium supports label and context values up to 255 bytes and output lengths from 1 through 4096 bytes.  For WebTransport over HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlying HTTP/3 connection.

> **Motivation:** Applications sometimes need cryptographic keying material bound to an authenticated transport session, for example to bind an application protocol, authentication exchange, or application-level encryption context to a WebTransport session without performing an additional key exchange.  TLS exporters derive application-specific secret material witho...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-50 points since 2026-11-16; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""exportKeyingMaterial" site:bugs.webkit.org OR site:bugzilla.mozilla.org"`, `""WebTransport" "exportKeyingMaterial""`, `""exportKeyingMaterial" site:github.com/w3c/webtransport"`
- **Analysis:** WebTransport.exportKeyingMaterial() standardizes session-bound cryptographic key derivation from underlying TLS sessions, eliminating the overhead of redundant application-level key exchanges for authentication and encryption contexts. Shipping enabled by default in Chromium 159 and Microsoft Edge 159, with landing patches targeting Firefox 160, the feature has achieved rapid cross-engine consensus. Its HTTP/3 CONNECT stream ID binding specifically ensures cryptographic isolation even when multiple WebTransport sessions multiplex over a single connection.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building custom framing, token binding, or end-to-end payload encryption over WebTransport should feature-detect \`'exportKeyingMaterial' in WebTransport.prototype\` and adopt the standardized three-argument signature. Ensure server-side HTTP/3 terminating proxies correctly incorporate the WebTransport CONNECT stream ID into the exporter context to maintain parity with client derivations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2057363: \[wpt-sync\] Sync PR 61507 - \[WebTransport\] Add tests for WebTransport.exportKeyingMaterial](https://bugzilla.mozilla.org/show_bug.cgi?id=2057363) `[NEW]`
- **Mozilla (Gecko):** [Bug #2080606: New wpt failures in /webtransport/ \[export-keying-material.https.any.html, export-keying-material.https.any.serviceworker.html, export-keying-material.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2080606) `[NEW]`
- **WebKit (Safari):** [Bug #336632: \[WebTransport\] Allow exportKeyingMaterial to be called while connecting](https://bugs.webkit.org/show_bug.cgi?id=336632) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/4860330806214656/activity) *(chromestatus.com)*
  > \*\*Primary Focus\*\*: Platform status, implementation tracking, and enterprise/security review \*\*Enterprise Impact\*\*: Rated as zero enterprise risk because it is an opt-in, additive API operating on existing sessions withou...
- [wpt.fyi](https://wpt.fyi/results/webtransport/export-keying-material.https.any.html) *(wpt.fyi)*
  > Firefox and Chromium collaborated to align test suites upstream in Web Platform Tests (WPT), ensuring consistent cross-browser behavior for label, context, and stream-ID handling \*\*Cross-Browser Status\*\*: Web Platform Te...
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17467.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Jeffrey Yasskin Tue, 15 Sep 2026 15:...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 ...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Security This &lt;strong&gt;API exposes&lt;/strong&gt; secret-derived &lt;strong&gt;material&lt;/strong&gt; to script and therefore requires careful domain separation and lifecycle handling.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17467.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Jeffrey Yasskin Tue, 15 Sep 2026 15:...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 ...

#### 📚 Platform Documentation & References

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [WebTransport/Meetings - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (4 found, 3 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (8 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5158277221580800-webtransporterror-api-alignment-and-serialization"></a>
### [WebTransportError API alignment and serialization](https://chromestatus.com/feature/5158277221580800)

- **Milestone:** Chrome 160 (Enabled by default) · first listed in Chrome 159
- **ChromeStatus:** [chromestatus.com/feature/5158277221580800](https://chromestatus.com/feature/5158277221580800) · [chromestatuslite.com/feature/5158277221580800](https://chromestatuslite.com/feature/5158277221580800)
- **Specification:** [https://www.w3.org/TR/webtransport/#web-transport-error-interface](https://www.w3.org/TR/webtransport/#web-transport-error-interface)
- **Chromium Bug:** [https://issues.chromium.org/issues/577073049](https://issues.chromium.org/issues/577073049)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Updates Chromium WebTransportError to match the current WebTransport specification. Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long stream error code end to end; and makes WebTransportError structured-clonable while preserving its message, source, and nullable error code. Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently enabled for persisted values.

> **Motivation:** Chromium's shipped WebTransportError implementation predates the current WebTransport specification.  It accepts a legacy dictionary-only constructor, narrows outgoing application stream error codes to 8 bits despite the API exposing an unsigned long, and does not support the structured serialization required by the specification.  The change align...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-50 points since 2026-11-16; footprint 155 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransportError structured clone constructor blink dev"`, `"WebTransportError API alignment and serialization"`
- **Analysis:** Chromium's update to WebTransportError in Chrome 160 harmonizes its implementation with the W3C WebTransport specification by adding the standard constructor syntax, enabling structured cloning, and supporting full 32-bit stream error codes. The alignment resolves longstanding edge cases where Chromium truncated error codes to 8 bits and threw DataCloneError during cross-thread serialization. Engine consensus is remarkably uniform, with the changes directly advancing cross-browser compatibility tracked under the Interop 2026 program.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can safely adopt structured cloning via postMessage() or structuredClone() for WebTransportError instances without custom serialization boilerplate, and expand custom stream error codes up to the full 32-bit unsigned range. However, if supporting legacy browser releases, applications should maintain defensive error wrappers or fallback property checks where structured cloning might still throw DataCloneError.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > The \*\*WebTransportError API alignment and serialization\*\* feature updates Chromium's implementation of the \`WebTransportError\` interface to align with the W3C WebTransport specification Chromium's initial \`WebTransportEr...
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > &lt;strong&gt;This aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Structured cloning changes from throwing &gt; DataCloneError to succeeding.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > ordinary creation, throwing, and catching are unchanged. This &lt;strong&gt;aligns&lt;/strong&gt; the existing &lt;strong&gt;WebTransportError API&lt;/strong&gt; with the current specification.
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API with the current&lt;/strong&gt; · specification. Existing error values from 0–255 retain identical behavior,
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Serialization is enabled by default behind a writer-side runtime kill switch&lt;/strong&gt;, while decoding remains permanently enabled for persisted values.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...

#### 📚 Platform Documentation & References

- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [Weekly hardening: close the coverage gap — build all 7 uncovered features (v157 GPC, 5× v159, v141 ::interest-button) by PaulKinlan · Pull Request #27 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/27) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [Restore the WebTransport stream error code during deserialization by JinDX · Pull Request #820 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/820) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 12 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 1 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (1 found, 0 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5077164932333568-canvas2d-tone-mapping"></a>
### [Canvas2D tone mapping](https://chromestatus.com/feature/5077164932333568)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5077164932333568](https://chromestatus.com/feature/5077164932333568) · [chromestatuslite.com/feature/5077164932333568](https://chromestatuslite.com/feature/5077164932333568)
- **Specification:** [https://github.com/whatwg/html/pull/11734](https://github.com/whatwg/html/pull/11734)
- **Chromium Bug:** [https://issues.chromium.org/issues/448552449](https://issues.chromium.org/issues/448552449)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Positive`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/canvas-2d-color-management) (Chrome: `92`, Firefox: `—`, Safari: `15.2`) · *group-level data: web-features [`canvas-2d-color-management`](https://webstatus.dev/features/canvas-2d-color-management), shared with 4 other ChromeStatus features*

#### 📝 Overview

Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify 'standard' or 'extended' tone mapping behavior when displaying HDR content, unifying the tone mapping API across 2D canvas and WebGPU.

> **Motivation:** By default, HTML canvas elements limit their contents to the standard dynamic range (SDR) color volume of the target display. While WebGPU already supports configuring canvas tone mapping via GPUCanvasToneMapping, 2D canvas contexts lack a way to opt into displaying extended dynamic range (HDR) pixel values (such as those in float16 canvases) or ex...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-70 points since 2026-11-30; footprint 215 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"mozilla standards positions HDR interactions with 2D canvas WebGL and WebGPU"`, `"CanvasRenderingContext2DSettings toneMapping"`, `"canvas tone mapping extended standard whatwg"`
- **Analysis:** Canvas2D tone mapping standardizes context configuration settings in the WHATWG HTML Living Standard, enabling 2D contexts to specify standard or extended tone mapping when presenting HDR content. Chromium has shipped the feature enabled by default, bridging a long-standing gap for float16 and wide-gamut 2D surfaces by aligning them with WebGPU's tone-mapping architecture. Broader cross-engine consensus is strong through joint W3C Color on the Web Community Group efforts, though multi-engine shipping is still unfolding.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building HDR image viewers, creative tools, or float16 rendering pipelines should adopt the API using progressive enhancement, checking context support via getContextAttributes() and providing SDR-clamped fallbacks for browsers still implementing the standard.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open] 

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2091636: Add tone mapping to canvas](https://bugzilla.mozilla.org/show_bug.cgi?id=2091636) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://cr-status.appspot.com/feature/5077164932333568?gate=5962964008042496) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [meziantou.net](https://framework.meziantou.net/webplatform/rendering/canvas.html) *(framework.meziantou.net)*
  > \`"extended"\`: Opts the canvas output into using the extended dynamic range of HDR displays, allowing pixel values greater than \`1.0\` to render with true HDR highlight headroom The group addressed edge cases such as how d...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Highlight:\*\* Chrome’s release documentation highlights that unifying tone mapping behavior across Canvas2D and WebGPU provides developers with a single, predictable HDR rendering pipeline
- [github.io](https://gpuweb.github.io/gpuweb) *(gpuweb.github.io)*
  > \*\*Unification Across APIs:\*\* Graphics engineers have welcomed the consistency: whether using \`GPUCanvasConfiguration.toneMapping\` in WebGPU or \`CanvasRenderingContext2DSettings.toneMapping\` in Canvas2D, the configuration...
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments/?compose=Popover+API) *(chrome-platform-showcase.com)*
  > v160/&lt;strong&gt;canvas2d-tone-mapping&lt;/strong&gt;/dynamic-range-limit-interplay · Result: In Chrome 153 headless with --enable-experimental-web-platform-features and --enable-unsafe-webgpu, WebGPU reports MATCH…
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > …allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content, &lt;strong&gt;unifying the tone mapping API across 2D canvas and WebGPU&lt;/strong&gt;. #

#### 🔗 Inbound Citations & Reverse Links

- [Specification change for CanvasToneMapping ready for review from Christopher Cameron on 2026-09-02 (public-colorweb@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-colorweb/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > This allows extended-range 2D canvas, like present in WebGPU (a similar API will be added to WebGL). The patch is ready for review here: &lt;strong&gt;https://github.com/whatwg/html/pull/11734&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [github.com](https://github.com/w3c-cg/ColorWeb-CG/blob/main/canvas-tone-map.md) *(github.com)*
- [github.com](https://github.com/w3c-cg/ColorWeb-CG/issues/129) *(github.com)*
- [Specification change for CanvasToneMapping ready for review from Christopher Cameron on 2026-09-02 (public-colorweb@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-colorweb/2026Sep/0000.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/canvas.html) *(html.spec.whatwg.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 79.3%; experimental: Chrome 62.1% · Edge 75.9% · Firefox 13.8% · Safari 93.1%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (2 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-2d-color-management": Chrome 58.6% passing (stable))* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

---

<a id="5183354944225280-webtransport-datagram-writable-streams-and-prioritization"></a>
### [WebTransport Datagram writable streams and prioritization](https://chromestatus.com/feature/5183354944225280)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5183354944225280](https://chromestatus.com/feature/5183354944225280) · [chromestatuslite.com/feature/5183354944225280](https://chromestatuslite.com/feature/5183354944225280)
- **Specification:** [https://www.w3.org/TR/webtransport/#datagram-writable](https://www.w3.org/TR/webtransport/#datagram-writable)
- **Chromium Bug:** [https://issues.chromium.org/issues/547572475](https://issues.chromium.org/issues/547572475)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds the modern WebTransport Datagram sending API.  WebTransportDatagramDuplexStream.createWritable() creates independent WebTransportDatagramsWritable streams. Each writable has mutable sendGroup and sendOrder attributes for expressing relative priority among queued WebTransport data in the same send group. Chromium currently applies this ordering among Datagram writables.  The implementation also reports the negotiated maximum outgoing Datagram payload size and discards oversized writes as required by the WebTransport specification.

> **Motivation:** The original WebTransport Datagram API exposes only a single writable stream, preventing applications from independently scheduling different classes of latency-sensitive messages.  The newer API allows applications such as games, remote-interaction systems, and real-time media applications to create multiple Datagram writables and prioritize urgen...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-80 points since 2026-11-16; footprint 200 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransport Datagram writable streams prioritization WebKit Gecko"`, `"WebTransport Datagram createWritable sendGroup sendOrder"`
- **Analysis:** Shipping enabled by default in Chrome 159, WebTransport Datagram writable streams and prioritization modernizes the transport layer by replacing the legacy monolithic datagram writable stream with multiplexed, independent stream instances via createWritable(). This update resolves critical interoperability failures targeted by Interop 2026, allowing latency-critical web apps to schedule and prioritize independent datagram queues without head-of-line blocking. Cross-engine alignment is strong, matching recent revisions in the W3C WebTransport specification as Firefox and WebKit advance their implementations.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should adopt progressive enhancement by checking for createWritable on transport.datagrams, falling back to the legacy writable stream when the newer method is absent. For applications supporting the new API, group time-sensitive payloads using WebTransportSendGroup and assign higher sendOrder values to prioritize critical frames over non-critical data.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/zHAVWwYOEFI/m/i_TGDIZOEAAJ) *(groups.google.com)*
  > The \*\*WebTransport Datagram writable streams and prioritization\*\* feature updates the WebTransport API by replacing the legacy single \`datagrams.writable\` stream with independent, highly controllable writable stream inst...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \*\*Key Use Cases:\*\* Designed specifically for low-latency web applications—such as multiplayer online games, real-time audio/video streaming, collaborative tools, and remote interaction systems \*\*Baseline and Interop Push...
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'M...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritiz...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Al...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'M...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritiz...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Al...

#### 📚 Platform Documentation & References

- [WebTransportDatagramDuplexStream: createWritable() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/createWritable) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*
- [WebTransportSendGroup - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendGroup) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable: sendOrder property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5160724576993280-deprecate-and-remove-webrtc-peer-connection-method"></a>
### [Deprecate and remove WebRTC peer connection method](https://chromestatus.com/feature/5160724576993280)

- **Milestone:** Chrome 160 (Deprecated)
- **ChromeStatus:** [chromestatus.com/feature/5160724576993280](https://chromestatus.com/feature/5160724576993280) · [chromestatuslite.com/feature/5160724576993280](https://chromestatuslite.com/feature/5160724576993280)
- **Specification:** [https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- **Chromium Bug:** [http://crbug.com/553274713](http://crbug.com/553274713)
- **Browser Signals:** Chrome: `Deprecated` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 71 other ChromeStatus features*

#### 📝 Overview

Chrome 160 no longer supports the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

> **Motivation:** This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-90 points since 2026-11-30; footprint 270 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chromium is deprecating and removing the legacy, non-standard RTCPeerConnection.createDTMFSender() method in Chrome and Edge 160 as part of the Interop 2026 modernization efforts. The method was excised from the W3C WebRTC specification nearly a decade ago in favor of the standardized RTCRtpSender.dtmf attribute. Because Blink was the sole surviving engine providing this legacy surface, the removal eliminates lingering cross-browser interoperability discrepancies.

**Key Recommendations & Takeaways:**
- Actionable Advice: WebRTC teams and VoIP developers must audit their codebases and immediately replace any invocations of peerConnection.createDTMFSender(track) with trackSender.dtmf retrieved via RTCPeerConnection.addTrack() or RTCPeerConnection.getSenders(). If legacy third-party client libraries are still in use, developers should apply a client-side polyfill to map createDTMFSender onto RTCRtpSender before Chrome 160 lands in stable.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/pvf4QshNwiQ/m/ckqxvY3rBAAJ) *(groups.google.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome completely removes support for the legacy \`RTCPeerConnection.createDTMFSender()\` method across Windows, macOS, Linux, ChromeOS, and Android It was never finalized in the official...
- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/5160724576993280) *(img624-dot-cr-status.appspot.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome completely removes support for the legacy \`RTCPeerConnection.createDTMFSender()\` method across Windows, macOS, Linux, ChromeOS, and Android \`createDTMFSender()\` was an early, ven...
- [google.com](https://issuetracker.google.com/issues/597659562) *(issuetracker.google.com)*
  > \*\*Source:\*\* \*Chromium Tracker & Developer Community Updates\* The removal of \`createDTMFSender()\` is part of a larger ongoing modernization of WebRTC in Chromium
- [chromestatus.com](https://chromestatus.com/feature/6096876330942464?gate=6566235524431872) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chromium Tracker & Developer Community Updates\* The removal of \`createDTMFSender()\` is part of a larger ongoing modernization of WebRTC in Chromium
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...

#### 🔗 Inbound Citations & Reverse Links

- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...

#### 📚 Platform Documentation & References

- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 69.7% · Edge 70.1% · Firefox 88.5% · Safari 73.2%; experimental: Chrome 73.6% · Edge 73.6% · Firefox 0% · Safari 74.7%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 11 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 71 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 69.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5155080092385280-decisions-api"></a>
### [Decisions API](https://chromestatus.com/feature/5155080092385280)

- **Milestone:** Chrome 157 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5155080092385280](https://chromestatus.com/feature/5155080092385280) · [chromestatuslite.com/feature/5155080092385280](https://chromestatuslite.com/feature/5155080092385280)
- **Chromium Bug:** [https://issues.chromium.org/issues/568193538](https://issues.chromium.org/issues/568193538)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Provides high-speed, deterministic semantic decision-making directly on the user's device as a built-in AI capability.  Unlike open-ended generative language models (such as the Prompt API) that decode text token-by-token over hundreds or thousands of milliseconds, the Decisions API (window.DecisionModel) evaluates natural language input text against a structured set of questions and candidate options in a single forward pass using logit scoring. This delivers micro-latency evaluations (tens or low hundreds of milliseconds on typical consumer laptop CPUs and GPUs) while outputting calibrated confidence values.  This brings non-autoregressive "System 1" decision models (e.g. Jev, Laya, Kev, Open-Jev) natively into the web platform, providing developers with a pragmatic, zero-marginal-cost "Semantic If" primitive for real-time client-side routing, interactive input guardrails, and adaptive user interfaces.

> **Motivation:** Web applications and agentic workflows increasingly need to make fast, structured decisions over unstructured input and page state: Which search filters match this natural-language query? Which UI action or tool fulfills the user's goal? Would this draft trigger a moderation review or miss key details before submission? What does this page section ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-100 points since 2026-11-16; footprint 195 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Decisions API (window.DecisionModel) is an experimental built-in AI feature in Chrome Canary and Dev Trial behind developer flags. It offers non-autoregressive, single-pass logit evaluations to deliver a fast 'Semantic If' primitive for on-device text classification, form validation, and routing. While Chromium developers have published an Intent to Prototype and an explainer under the W3C Web Machine Learning Community Group, cross-browser consensus is absent and initial desktop prototypes show runtime and performance constraints.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should treat the API strictly as experimental and refrain from using it in production. Teams building on-device intelligence can test prototypes behind Chrome flags or explore WebAssembly/WebGPU fallback options using progressive enhancement.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Decisions Docs \| WebAI Studio](https://web-ai.studio/docs/decisions) *(web-ai.studio)*
  > Decisions Docs \| WebAI Studio Privacy • Terms WebAI Studio Decisions API Dev Trial Explainer File an issue Playground The Decisions API ( window.DecisionModel ) evaluates input text against a caller-defined schema of str...
- [sirwan.info](https://sirwan.info/blog/en/chrome-decisions-api-semantic-if) *(sirwan.info)*
  > This provides web developers with a native, zero-cost \*\*"Semantic If"\*\* primitive for real-time client-side routing, input moderation, form validation, and adaptive UIs \*\*Sirwan Afifi Blog\*\* (\*"Chrome's Decisions API: A ...
- [Intent to Prototype: Decisions API](https://groups.google.com/a/chromium.org/g/blink-dev/c/X_S9ryF9VYA) *(groups.google.com)*
  > Intent to Prototype: Decisions API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Decisions...
- [Classify text with the Decisions API - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/decisions-api) *(learn.microsoft.com)*
  > Classify text with the Decisions API - Microsoft Edge Developer documentation \| Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft Edge to tak...
- [Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel](https://dejan.ai/blog/chrome-decisions-api-decisionmodel) *(dejan.ai)*
  > \*\*Dejan SEO\*\* (\*"Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel"\*) \*\*Summary\*\*: A thorough technical breakdown examining Chromium code reviews (\`decision\_model.idl\`, \`ai\_manager....
- [natzir.com](https://natzir.com/en/seo/chrome-ai-gemini-nano-webmcp-decisions-api) *(natzir.com)*
  > \*\*Summary\*\*: A thorough technical breakdown examining Chromium code reviews (\`decision\_model.idl\`, \`ai\_manager.cc\`)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17639.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Decisions API Mike Wasserman Thu, 01 Oct 2026 13:04:07 -0700 Contact emails \[email&#160;protected\] , \[...
- [Re: \[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17641.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > Re: \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Decisions API Rick Byers Thu, 01 Oct 2026 22:22:34 -0700 This is very exciting, thanks for sha...
- [Re: \[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17648.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > Re: \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Decisions API 'Etienne Noël' via blink-dev Fri, 02 Oct 2026 13:13:45 -0700 Hi Rick, Our focus ...
- [Re: \[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17649.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > Re: \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Decisions API Rick Byers Fri, 02 Oct 2026 15:32:24 -0700 Makes sense, thanks Etienne! Rick On ...

#### 📚 Platform Documentation & References

- [feat(decisions): track Decisions API readiness · Issue #285 · obetomuniz/web-ai-sdk · GitHub](https://github.com/obetomuniz/web-ai-sdk/issues/285) *(github.com)*
- [GitHub - tomayac/decisions-api: An explainer exploring fast, type-safe, on-device ML decisions, classification, scoring, and ranking · GitHub](https://github.com/tomayac/decisions-api) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Decisions API Demo](https://web-ai.studio/playgrounds/decisions)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (6 found, 0 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

---

