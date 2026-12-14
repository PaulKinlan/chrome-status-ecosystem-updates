# 🌐 Chrome Web Platform Ecosystem Report — 2026-W51

> **Generated on:** 2026-12-14 | **Target Milestones:** Chrome 157, 158, 159, 160, 161
> **Search Engine:** Gemini (Google Grounded) + BRAVE | **Analysis Model:** Google Gemini (gemini-3.8-flash) | **AI synthesis:** 67 of 67 features
> **Momentum:** Momentum is the change in footprint since about four weeks ago, in tiers relative to the other features (44 of 67 features have an earlier number to compare with).
> ⏱️ **Partial run:** The crawl reached its 40-minute deadline (44.3 minutes in) and stopped starting features: 67 of 75 were investigated, and the other 8 are not in this report. They come first in the next crawl.

## 📊 Executive Snapshot

| Metric | Count | Description |
| :--- | :--- | :--- |
| **Features Tracked** | `67` | APIs & platform features analyzed across milestones |
| **High Ecosystem Momentum** | `5` | Features in the highest momentum tier (see Methodology) |
| **Multi-Engine Consensus** | `32` | Broad alignment across Chromium, Gecko, and WebKit |
| **Contested / Concerns** | `6` | Features with open vendor or security/privacy objections |
| **New Mentions This Week** | `453` | Net new articles, discussions, or standards updates |

## ⚡ Week-over-Week Ecosystem Deltas

### 🔄 Status Transitions

- [More specific protocol filtering in Digital Credential API](#6492906882990080-more-specific-protocol-filtering-in-digital-credential-api): Moved from *In developer trial (Behind a flag)* to **Deprecated** in Chrome 161
- [js-profiling in dedicated workers](#5159559872249856-js-profiling-in-dedicated-workers): Moved from *In developer trial (Behind a flag)* to **Origin trial** in Chrome 161

### 🚀 Momentum Shifts

- [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods): Shifted from *Moderate* to **High** momentum
- [Permissions Policy: focus-without-user-activation](#5179186249465856-permissions-policy-focus-without-user-activation): Shifted from *Emerging* to **High** momentum
- [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset): Shifted from *Moderate* to **High** momentum
- [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet): Shifted from *Emerging* to **High** momentum
- [Media element pseudo-classes](#5068277495758848-media-element-pseudo-classes): Shifted from *Quiet* to **Moderate** momentum
- [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams): Shifted from *Emerging* to **Moderate** momentum
- [Background layer count independence ](#5144333908049920-background-layer-count-independence-): Shifted from *Quiet* to **Moderate** momentum
- [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt): Shifted from *High* to **Moderate** momentum
- [Long Animation Frames style and layout duration](#5171478175809536-long-animation-frames-style-and-layout-duration): Shifted from *Emerging* to **Moderate** momentum
- [Web Install API](#5183481574850560-web-install-api): Shifted from *Emerging* to **Moderate** momentum
- [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer): Shifted from *Emerging* to **Moderate** momentum
- [ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](#5124748525830144-serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-network-and-fetch-handler-fetch-requests): Shifted from *Emerging* to **Moderate** momentum
- [WebTransport congestion control](#5180947573112832-webtransport-congestion-control): Shifted from *Quiet* to **Moderate** momentum
- [WebTransport draining](#6427766428925952-webtransport-draining): Shifted from *Quiet* to **Moderate** momentum
- [Source Specific Multicast for Direct Sockets API](#6208452397498368-source-specific-multicast-for-direct-sockets-api): Shifted from *Emerging* to **Moderate** momentum
- [HTML install element](#5152834368700416-html-install-element): Shifted from *Moderate* to **Quiet** momentum
- [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes): Shifted from *Emerging* to **Quiet** momentum
- [OfflineAudioContext incremental rendering](#5109900936085504-offlineaudiocontext-incremental-rendering): Shifted from *Emerging* to **Quiet** momentum
- [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value): Shifted from *Moderate* to **Quiet** momentum
- [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type): Shifted from *Emerging* to **Quiet** momentum
- [object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](#4886345347629056-object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed): Shifted from *Emerging* to **Quiet** momentum
- [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers): Shifted from *Emerging* to **Quiet** momentum
- [SVG textPath side attribute](#5422782593761280-svg-textpath-side-attribute): Shifted from *High* to **Quiet** momentum
- [WebTransport Datagram writable streams and prioritization](#5183354944225280-webtransport-datagram-writable-streams-and-prioritization): Shifted from *Moderate* to **Quiet** momentum
- [Web Authentication Conditional UI Passive Mode](#5068149209825280-web-authentication-conditional-ui-passive-mode): Shifted from *Emerging* to **Quiet** momentum
- [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization): Shifted from *Emerging* to **Quiet** momentum
- [Expose ProgressEvent in service workers](#5069584943153152-expose-progressevent-in-service-workers): Shifted from *Moderate* to **Quiet** momentum
- [CSS text-overflow: &lt;string&gt; value](#6294595288825856-css-text-overflow-string-value): Shifted from *High* to **Quiet** momentum
- [CORS enforcement for Background Fetch](#6210300985606144-cors-enforcement-for-background-fetch): Shifted from *Moderate* to **Quiet** momentum
- [CSSImportRule.styleSheet ](#5123480866783232-cssimportrulestylesheet-): Shifted from *Emerging* to **Quiet** momentum
- [WebTransport receive stream](#5109912169480192-webtransport-receive-stream): Shifted from *Emerging* to **Quiet** momentum

### 📰 Net New Publications & Discussions

- [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods): +13 article(s)
- [Permissions Policy: focus-without-user-activation](#5179186249465856-permissions-policy-focus-without-user-activation): +9 article(s)
- [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset): +6 article(s)
- [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab): +5 article(s)
- [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet): +8 article(s)
- [Media element pseudo-classes](#5068277495758848-media-element-pseudo-classes): +6 article(s)
- [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api): +9 article(s)
- [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries): +7 article(s)
- [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams): +9 article(s)
- [Background layer count independence ](#5144333908049920-background-layer-count-independence-): +5 article(s)

### ✨ Newly Tracked Features

- [Translator API on Android](#5106126157905920-translator-api-on-android) (Chrome 161, Enabled by default)
- [Implement CSS random-item() function](#5168050646155264-implement-css-random-item-function) (Chrome 161, Enabled by default)
- [WebRTC Encoded Transform: generateKeyFrame](#5191490363064320-webrtc-encoded-transform-generatekeyframe) (Chrome 160, In developer trial (Behind a flag))
- [Tree-scope animation timeline names ](#5097864555528192-tree-scope-animation-timeline-names-) (Chrome 161, Enabled by default)
- [CSS color-mix() with one or more colors](#5009529854099456-css-color-mix-with-one-or-more-colors) (Chrome 161, Enabled by default)
- [Make timeline names global by default](#6259062047113216-make-timeline-names-global-by-default) (Chrome 161, Enabled by default)
- [Required RTCSessionDescriptionInit.type](#5108483996385280-required-rtcsessiondescriptioninittype) (Chrome 160, In developer trial (Behind a flag))
- [AudioContext async state transitions](#5121097476472832-audiocontext-async-state-transitions) (Chrome 159, In developer trial (Behind a flag))
- [Voice search UI on Chrome for Android (Google App Voice Plate)](#5124733904486400-voice-search-ui-on-chrome-for-android-google-app-voice-plate) (Chrome 160, Enabled by default)

---

## 📋 Features Index

| Feature | Milestone | Category | Momentum | Consensus | Week Delta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods) | Chrome 157 | `Enabled by default` | **High** | Partial Multi-Engine Interest | ⚡ +13 art / +0 msgs |
| [Permissions Policy: focus-without-user-activation](#5179186249465856-permissions-policy-focus-without-user-activation) | Chrome 158 | `Enabled by default` | **High** | Partial Multi-Engine Interest | ⚡ +9 art / +0 msgs |
| [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset) | Chrome 157 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab) | Chrome 160 | `Origin trial` | **High** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet) | Chrome 160 | `Enabled by default` | **High** | Partial Multi-Engine Interest | ⚡ +8 art / +0 msgs |
| [Media element pseudo-classes](#5068277495758848-media-element-pseudo-classes) | Chrome 158 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +9 art / +0 msgs |
| [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries) | Chrome 160 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +7 art / +0 msgs |
| [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams) | Chrome 158 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +9 art / +0 msgs |
| [Background layer count independence ](#5144333908049920-background-layer-count-independence-) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [WebTransport connection statistics](#5120203192139776-webtransport-connection-statistics) | Chrome 160 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt) | Chrome 158 | `Stepped rollout` | **Moderate** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [Long Animation Frames style and layout duration](#5171478175809536-long-animation-frames-style-and-layout-duration) | Chrome 157 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Web Install API](#5183481574850560-web-install-api) | Chrome 158 | `Enabled by default` | **Moderate** | Contested / Concerns Raised | ⚡ +20 art / +0 msgs |
| [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer) | Chrome 159 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +1 art / +0 msgs |
| [ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](#5124748525830144-serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-network-and-fetch-handler-fetch-requests) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [WebTransport congestion control](#5180947573112832-webtransport-congestion-control) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [WebTransport draining](#6427766428925952-webtransport-draining) | Chrome 158 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Source Specific Multicast for Direct Sockets API](#6208452397498368-source-specific-multicast-for-direct-sockets-api) | Chrome 158 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [Global Privacy Control in Chrome](#6471593202155520-global-privacy-control-in-chrome) | Chrome 157 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +18 art / +0 msgs |
| [Prompt API Sampling Mode](#6325545693478912-prompt-api-sampling-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Contested / Concerns Raised | ⚡ +14 art / +0 msgs |
| [Translator API on Android](#5106126157905920-translator-api-on-android) | Chrome 161 | `Enabled by default` | **Emerging** | Contested / Concerns Raised | ✨ New |
| [Implement CSS random-item() function](#5168050646155264-implement-css-random-item-function) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Spec-compliant XML MIME type detection](#5092584283308032-spec-compliant-xml-mime-type-detection) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +8 art / +0 msgs |
| [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](#5177569273053184-web-bluetooth-bluetoothremotegattservermaxwritewithoutresponsesize) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [CSSPseudoElement.selectorText](#5071155760332800-csspseudoelementselectortext) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [More specific protocol filtering in Digital Credential API](#6492906882990080-more-specific-protocol-filtering-in-digital-credential-api) | Chrome 161 | `Deprecated` | **Emerging** | Partial Multi-Engine Interest | 🔄 Deprecated |
| [WebRTC Encoded Transform: generateKeyFrame](#5191490363064320-webrtc-encoded-transform-generatekeyframe) | Chrome 160 | `In developer trial (Behind a flag)` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +7 art / +0 msgs |
| [Deprecate and remove WebRTC peer connection method](#5160724576993280-deprecate-and-remove-webrtc-peer-connection-method) | Chrome 160 | `Deprecated` | **Emerging** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [Tree-scope animation timeline names ](#5097864555528192-tree-scope-animation-timeline-names-) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Canvas2D tone mapping](#5077164932333568-canvas2d-tone-mapping) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +7 art / +0 msgs |
| [CSS color-mix() with one or more colors](#5009529854099456-css-color-mix-with-one-or-more-colors) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [js-profiling in dedicated workers](#5159559872249856-js-profiling-in-dedicated-workers) | Chrome 161 | `Origin trial` | **Emerging** | Chromium-Led | 🔄 Origin trial |
| [WebAppLaunch: user activation on focus-existing launch delivery](#5191118118584320-webapplaunch-user-activation-on-focus-existing-launch-delivery) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [SharedWorkerConnectEventEmptyStringData](#5142074717503488-sharedworkerconnecteventemptystringdata) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Make timeline names global by default](#6259062047113216-make-timeline-names-global-by-default) | Chrome 161 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Case-sensitive anchor name matching in quirks mode](#5085237991309312-case-sensitive-anchor-name-matching-in-quirks-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [Required RTCSessionDescriptionInit.type](#5108483996385280-required-rtcsessiondescriptioninittype) | Chrome 160 | `In developer trial (Behind a flag)` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [AudioContext async state transitions](#5121097476472832-audiocontext-async-state-transitions) | Chrome 159 | `In developer trial (Behind a flag)` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Voice search UI on Chrome for Android (Google App Voice Plate)](#5124733904486400-voice-search-ui-on-chrome-for-android-google-app-voice-plate) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](#5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [HTML install element](#5152834368700416-html-install-element) | Chrome 158 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | ⚡ +19 art / +0 msgs |
| [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes) | Chrome 159 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [OfflineAudioContext incremental rendering](#5109900936085504-offlineaudiocontext-incremental-rendering) | Chrome 158 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [CSS Custom Highlight Universal Selector ::highlight(\*)](#5174965228929024-css-custom-highlight-universal-selector-highlight) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](#4886345347629056-object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed) | Chrome 158 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers) | Chrome 159 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +1 art / +0 msgs |
| [WebTransport reliability attributes](#5094058497277952-webtransport-reliability-attributes) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [HTML-in-canvas](#5172548013916160-html-in-canvas) | Chrome 157 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +6 art / +0 msgs |
| [SVG textPath side attribute](#5422782593761280-svg-textpath-side-attribute) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [CSS position-visibility:anchor{s}-valid](#5136856479039488-css-position-visibilityanchors-valid) | Chrome 157 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [WebTransport Datagram writable streams and prioritization](#5183354944225280-webtransport-datagram-writable-streams-and-prioritization) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [CSS flow-start and flow-end alignment keywords](#5069051687731200-css-flow-start-and-flow-end-alignment-keywords) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [Web Authentication Conditional UI Passive Mode](#5068149209825280-web-authentication-conditional-ui-passive-mode) | Chrome 159 | `Origin trial` | **Quiet** | Chromium-Led | ⚡ +1 art / +0 msgs |
| [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization) | Chrome 160 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Expose ProgressEvent in service workers](#5069584943153152-expose-progressevent-in-service-workers) | Chrome 157 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [CSS text-overflow: &lt;string&gt; value](#6294595288825856-css-text-overflow-string-value) | Chrome 157 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [CORS enforcement for Background Fetch](#6210300985606144-cors-enforcement-for-background-fetch) | Chrome 157 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Language Detector API on Android](#5087964794322944-language-detector-api-on-android) | Chrome 157 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | ⚡ +4 art / +0 msgs |
| [CSSImportRule.styleSheet ](#5123480866783232-cssimportrulestylesheet-) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [WebTransport receive stream](#5109912169480192-webtransport-receive-stream) | Chrome 159 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +1 art / +0 msgs |
| [Support for WebHID](#5172464636133376-support-for-webhid) | Chrome 158 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | ⚡ +5 art / +0 msgs |

---

## 🔍 Feature Ecosystem Deep Dives

<a id="5054329641893888-renewed-html-insertionstreaming-methods"></a>
### [Renewed HTML insertion&streaming methods](https://chromestatus.com/feature/5054329641893888)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5054329641893888](https://chromestatus.com/feature/5054329641893888) · [chromestatuslite.com/feature/5054329641893888](https://chromestatuslite.com/feature/5054329641893888)
- **Specification:** [https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md#resulting-api](https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md#resulting-api)
- **Chromium Bug:** [https://issues.chromium.org/issues/491743369](https://issues.chromium.org/issues/491743369)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/domparser) (Chrome: `31`, Firefox: `12`, Safari: `9.1`) · *group-level data: web-features [`domparser`](https://webstatus.dev/features/domparser)*

#### 📝 Overview

Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an existing document.  - Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument, effectively replacing insertAdjacentHTML. - Streaming methods (stream{Append}HTML{Unsafe}) which return a WritableStream, receiving text as input and parsing HMHL. - Passing {runScripts} as part of SetHTMLUnsafeOptions, mimicking createContextualFragment behavior. - Supporting createParserOptions in trusted types, allowing trusted types to override scripting mode and sanitizer.

> **Motivation:** Updating HTML dynamically from script has multiple disjointed API, each with its own subtle differences. Developers can partially update an element using insertAdjacentHTML, use sanitizer with setHTML, execute scripts with createContextualFragment, stream with detached documents.   This can be confusing and frustrating to web developers, as well as...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+180 points since 2026-11-16; footprint 610 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""HTML streaming & revamped DOM parsing""`, `""beforeHTML" "streamHTML" WHATWG"`, `""Renewed HTML insertion" OR "dynamic-markup-revamped""`, `""streamAppendHTML" OR "streamHTML" "WritableStream""`
- **Analysis:** The renewed HTML insertion and streaming suite unifies dynamic DOM updates into a cohesive set of positional (such as appendHTML and beforeHTML) and streaming methods (such as streamHTML and streamAppendHTML) backed by WritableStream, native sanitization, and Trusted Types. Recently standardized in the WHATWG HTML Living Standard and enabled by default in Chromium-based browsers (Chrome and Edge 157), the API modernizes fragmented legacy patterns like insertAdjacentHTML and createContextualFragment. While cross-browser engine consensus is broadly favorable, non-Chromium implementations remain pending.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt these APIs progressively by using feature detection on element methods like streamAppendHTML or setHTML, or by evaluating community polyfills from GoogleChromeLabs. In production environments targeting cross-browser parity, keep resilient fallbacks to insertAdjacentHTML, createContextualFragment, or client-side fragment builders.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **13 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [HTML streaming & revamped DOM parsing](https://github.com/WebKit/standards-positions/issues/629) [open] `topic: html`, `venue: WHATWG HTML Workstream`, `from: Google`
  > *Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."*
- **Mozilla:** [HTML streaming & revamped DOM parsing](https://github.com/mozilla/standards-positions/issues/1370) [closed] `venue: WHATWG`, `position: positive`, `topic: API`
  > *Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/FAqz78iLGdc/m/2jaxSFYWAwAJ) *(groups.google.com)*
  > The Web Platform feature \*\*"Renewed HTML insertion & streaming methods"\*\* (closely paired with the broader \*Declarative Partial Updates\* and \*HTML Streaming\* specifications) standardizes and modernizes how dynamic markup...
- [Declarative Partial Updates: Out-of-Order HTML Streaming Without a Framework - DEV Community](https://dev.to/grimicorn/declarative-partial-updates-out-of-order-html-streaming-without-a-framework-1086) *(dev.to)*
  > Before this initiative, inserting dynamic HTML in JavaScript was notoriously disjointed: \`innerHTML\` and \`insertAdjacentHTML\` bypassed sanitizers and did not execute scripts Before this initiative, inserting dynamic HTML...
- [appspot.com](https://cr-status.appspot.com/feature/5054329641893888) *(cr-status.appspot.com)*
  > The renewed suite replaces this patchwork with a coherent 6×4 matrix of methods (6 positional operations across static vs. streaming and safe vs. unsafe variations), standardizing \`{ runScripts }\` and Trusted Types integ...
- [Out-of-Order (OOO) HTML Streaming  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/performance/out-of-order-html-streaming) *(developer.chrome.com)*
  > The renewed suite replaces this patchwork with a coherent 6×4 matrix of methods (6 positional operations across static vs. streaming and safe vs. unsafe variations), standardizing \`{ runScripts }\` and Trusted Types integ...
- [sakupi01.com](https://studio.sakupi01.com/whatwg/declarative-partial-updates/renewed-html-insertion-and-streaming-methods) *(studio.sakupi01.com)*
  > \*\*Positional Methods (Replacing \`insertAdjacentHTML\`)\*\*: Direct equivalents for DOM mutation primitives: \`beforeHTML()\`, \`afterHTML()\`, \`appendHTML()\`, \`prependHTML()\`, and \`replaceWithHTML()\` (and their \`\*Unsafe\` counte...
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com)*
  > \*\*Positional Methods (Replacing \`insertAdjacentHTML\`)\*\*: Direct equivalents for DOM mutation primitives: \`beforeHTML()\`, \`afterHTML()\`, \`appendHTML()\`, \`prependHTML()\`, and \`replaceWithHTML()\` (and their \`\*Unsafe\` counte...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, ...
- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com · 2026-06-17T18:03:04)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or wind...
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...
- [Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30463) *(github.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5054329641893888&lt;/strong&gt; · A follow on to #30328 · Web Features (referencing these keys, including TrustedParserOptions) -…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/629) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Element/appendHTMLUnsafe) *(developer.mozilla.org)*
- [Element: setHTMLUnsafe() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/setHTMLUnsafe) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/2142?timeline_page=1) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `domparser` on [wpt.fyi](https://wpt.fyi/results?q=feature:domparser) (via webstatus.dev) — stable: Chrome 90.9% · Edge 86.4% · Firefox 95.5% · Safari 77.3%; experimental: Chrome 90.9% · Edge 90.9% · Firefox 95.5% · Safari 86.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (72 found across 12 planned queries, 45 verified) · `Google Search Grounding (gemini-3.8-flash)` (19 found, 19 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 3 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "domparser", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "domparser": Chrome 90.9% passing (stable))* · `Sources cited by the AI synthesis` (10 found, 8 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="5179186249465856-permissions-policy-focus-without-user-activation"></a>
### [Permissions Policy: focus-without-user-activation](https://chromestatus.com/feature/5179186249465856)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5179186249465856](https://chromestatus.com/feature/5179186249465856) · [chromestatuslite.com/feature/5179186249465856](https://chromestatuslite.com/feature/5179186249465856)
- **Specification:** [https://html.spec.whatwg.org/#focus-without-user-activation-feature](https://html.spec.whatwg.org/#focus-without-user-activation-feature)
- **Chromium Bug:** [https://crbug.com/40095111](https://crbug.com/40095111)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Support`

#### 📝 Overview

Gives embedders control over programmatic focus from embedded content via the \`focus-without-user-activation\` permissions policy. When the policy is denied for the initiating frame, programmatic focus changes (from \`element.focus()\`, \`autofocus\`, \`window.focus()\`, and the focusing steps for dialogs and popovers) are blocked unless that frame has transient user activation or focus is already within its subtree. This does not prevent dialogs or popovers from opening. User-initiated focus such as clicking or tabbing is never affected. Chromium's existing restriction on autofocus in cross-origin iframes is unchanged: the policy can further restrict autofocus, but allowing it does not enable autofocus in a cross-origin frame.  The policy can be set via a \`Permissions-Policy\` HTTP response header or the iframe \`allow\` attribute. Focus delegation is supported: a parent frame that has focus can programmatically pass focus to a child iframe, even if the child has the policy denied, and once a frame has focus it can move focus within its own subtree.

> **Motivation:** Embedded third-party content such as ads, widgets, and iframes can programmatically steal input focus from the top-level page without any user interaction, silently redirecting keystrokes and creating security and accessibility problems. This was originally reported by engineers working on advertising security for large publishers.  Today developer...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+100 points since 2026-11-16; footprint 475 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`focus-without-user-activation\` Permissions Policy addresses a long-standing vulnerability where embedded third-party frames silently hijack user focus and keystrokes without prior user interaction. Originating from collaboration between Microsoft and Google and shipping enabled by default in Chromium browsers, the specification integrates directly into the WHATWG HTML standard with solid architectural consensus. The feature resolves acute security and accessibility headaches for host applications and publishers while preserving legitimate internal focus delegation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Publishers and app host platforms should adopt \`focus-without-user-activation\` immediately as a progressive enhancement via HTTP \`Permissions-Policy\` headers or iframe \`allow\` attributes to secure embedded widgets and ads. Because older or non-supporting browsers safely ignore unrecognized policy tokens, enabling it now provides immediate defense-in-depth across Chromium-based browsers without risking backwards compatibility.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @aprotyas: "Given our supportive position, there's now a bug tracking the WebKit implementation for \`focus-without-user-activation\`: https://bugs.webkit.org/show\_..."
- Standards Activity (Mozilla): Latest discussion from @ffiori: "cc @smaug---- @zcorpan..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\`focus-without-user-activation\` feature policy](https://github.com/WebKit/standards-positions/issues/406) [closed] `position: support`, `topic: web apis`, `venue: WHATWG HTML Workstream`, `from: Microsoft`
  > *Latest discussion from @aprotyas: "Given our supportive position, there's now a bug tracking the WebKit implementation for \`focus-without-user-activation\`: https://bugs.webkit.org/show\_..."*
- **Mozilla:** [\`focus-without-user-activation\` feature policy](https://github.com/mozilla/standards-positions/issues/1080) [open] `venue: WHATWG`, `team: Security`
  > *Latest discussion from @ffiori: "cc @smaug---- @zcorpan..."*
- **W3C TAG:** ['focus-without-user-activation' permissions policy](https://github.com/w3ctag/design-reviews/issues/1066) [closed] `Venue: WHATWG`, `Resolution: satisfied`, `Venue: WebAppSec WG`, `Topic: Feature Policy`, `Focus: Accessibility (complete)`
  > *Latest discussion from @matatk: "Hi @ffiori. Thanks for your updates to the explainer; they're helpful, and we continue to be happy with the direction the work has taken, so will clos..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/f82b2575-2d9c-44db-9d2b-50c0b55d863c%40chromium.org) *(groups.google.com)*
  > Led by Microsoft engineers (Fernando Fiori, Daniel Clark) in collaboration with Google An Origin Trial ran from Chrome 149 through Chrome 152 before reaching general desktop and Android availability in Chrome 158
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/34f4ce76618b0b38da98f21bd9c33884f981a4ce) *(chromium.googlesource.com)*
  > Led by Microsoft engineers (Fernando Fiori, Daniel Clark) in collaboration with Google Specifies the algorithmic integration into the HTML focus steps
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/security?hl=zh-tw) *(developer.chrome.com)*
  > In official Chrome developer security guidelines, Google added \`focus-without-user-activation\` to the recommended suite of Permissions Policies for modern web defense
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/security?hl=de) *(developer.chrome.com)*
  > In official Chrome developer security guidelines, Google added \`focus-without-user-activation\` to the recommended suite of Permissions Policies for modern web defense
- [loaiamr.com](https://www.loaiamr.com/blog/focus-without-user-activation-iframes) *(loaiamr.com)*
  > Tutorials and developer blogs celebrated this feature as the long-overdue solution to "focus theft
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...

#### 🔗 Inbound Citations & Reverse Links

- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus W...
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com · 2026-08-14T17:31:47)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with anot...
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com · 2026-11-18T08:26:58)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Source: chrome 158.0.8127.36 &lt;strong&gt;(https://chromestatus.com/feature/5179186249465856)&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Ferna...

#### 📚 Platform Documentation & References

- [webappsec-permissions-policy/policies/focus-without-user-activation.md at main · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/blob/main/policies/focus-without-user-activation.md) *(github.com)*
- [Permissions Policy - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy) *(developer.mozilla.org)*
- [w3.org](https://www.w3.org/groups/wg/webappsec/activity) *(w3.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/406) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 35 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 7

---

<a id="5178263526834176-css-text-decoration-inset"></a>
### [CSS text-decoration-inset](https://chromestatus.com/feature/5178263526834176)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5178263526834176](https://chromestatus.com/feature/5178263526834176) · [chromestatuslite.com/feature/5178263526834176](https://chromestatuslite.com/feature/5178263526834176)
- **Specification:** [https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset](https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset)
- **Chromium Bug:** [https://issues.chromium.org/issues/468928416](https://issues.chromium.org/issues/468928416)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/text-decoration) (Chrome: `1`, Firefox: `1`, Safari: `1`) · *group-level data: web-features [`text-decoration`](https://webstatus.dev/features/text-decoration), shared with 3 other ChromeStatus features*

#### 📝 Overview

CSS text-decoration-inset controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges. It supports auto, length, and percentage values, including one-value and two-value syntax for setting the start and end offsets. This lets developers adjust decoration spacing and create reveal effects with native text decorations instead of background gradients or additional elements.   sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

> **Motivation:** This change implements CSS text-decoration-inset (CSS Text Decoration Level 4), including percentage values. It gives authors direct control over decoration inset and reduces the need for wrapper/pseudo-element workarounds used to fine-tune underline/overline/line-through rendering.    sampler: https://static.januschka.com/i-468928416/?asddsaasd MD...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+90 points since 2026-11-16; footprint 420 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""text-decoration-inset" webkit mozilla"`, `""text-decoration-inset" css"`
- **Analysis:** Specified in the CSS Text Decoration Module Level 4, text-decoration-inset enables authors to trim, extend, or shift text decorations using length and percentage values. Having launched in stable versions of Firefox and Chrome while progressing through Safari Technology Preview, the property eliminates decades of brittle styling workarounds. Cross-engine consensus is strong, with remaining effort focused on harmonizing percentage resolution and multiline fragment painting across all implementations.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt text-decoration-inset immediately as a progressive enhancement, because unsupported engines gracefully render standard underlines without visual breakage. For interactive underline animations and negative outset designs, scope the enhanced styles inside CSS @supports (text-decoration-inset: 1px) blocks.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1780887: \[meta\] \[css-text-decor\] implement text-decoration-inset to modify the length of underline etc](https://bugzilla.mozilla.org/show_bug.cgi?id=1780887) `[NEW]`
- **Mozilla (Gecko):** [Bug #1981310: \[Inactive CSS\] Add text-decoration-inset in inactive CSS](https://bugzilla.mozilla.org/show_bug.cgi?id=1981310) `[NEW]`
- **Mozilla (Gecko):** [Bug #2072125: New wpt failures in /css/ \[css-transitions/properties-value-003.html, css-transitions/properties-value-inherit-003.html, css-animations/text-decoration-inset-auto.html\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2072125) `[NEW]`
- **Mozilla (Gecko):** [Bug #2092882: New wpt failures in /css/css-text-decor/text-decoration-inset-percentage-slice.html](https://bugzilla.mozilla.org/show_bug.cgi?id=2092882) `[NEW]`
- **Mozilla (Gecko):** [Bug #2092990: New wpt failures in /css/css-text-decor/ \[text-decoration-inset-percentage-clone.html, text-decoration-inset-percentage-negative-multiline.html, text-decoration-inset-percentage-padding.html\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2092990) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [text-decoration-inset is Like Padding for Text Decorations \| CSS-Tricks](https://css-tricks.com/text-decoration-inset-is-like-padding-for-text-decorations) *(css-tricks.com)*
  > Part of the \*\*CSS Text Decoration Module Level 4\*\* (originally discussed in early drafts under names like \`text-decoration-trim\`), \`text-decoration-inset\` gives authors direct control over where text decoration lines (su...
- [chromium.org](https://issues.chromium.org/issues/498974811) *(issues.chromium.org)*
  > \*\*Syntax & Values:\*\* Accepts \`auto\`, \`&lt;length&gt;\`, or \`&lt;percentage&gt;\` values, following a standard 1- or 2-value syntax (\`text-decoration-inset: &lt;start&gt; &lt;end&gt;\`)
- [wpt.live](https://wpt.live/css/css-text-decor/text-decoration-inset-009.html) *(wpt.live)*
  > A single value applies symmetrically to both ends
- [uxlift.org](https://www.uxlift.org/articles/text-decoration-inset-is-like-padding-for-text-decorations-css-tricks) *(uxlift.org)*
  > \*\*Positive vs. Negative Insets:\*\* Positive lengths or percentages trim (inset) the decoration inward from the text run's start and end boundaries, preventing awkward visual overhang \*\*Focus:\*\* Conceptual tutorial and des...
- [januschka.com](https://www.januschka.com/chromium-text-decoration-inset.html) *(januschka.com)*
  > \*\*Positive vs. Negative Insets:\*\* Positive lengths or percentages trim (inset) the decoration inward from the text run's start and end boundaries, preventing awkward visual overhang Negative values push the line outward ...
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com)*
  > \*\*Design Benefits:\*\* Eliminates the need for pseudo-elements (\`::after\`), border hacks, or complex \`background-image\` / CSS gradient tricks previously used to create shortened underlines, hanging underline accents, or li...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#...
- [\[blink-dev\] Intent to Prototype: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg16309.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Helmut Januschka Fri, 10 Apr 2026 04:36:16 -0700 \*Contact emails...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17259.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Mike Taylor Mon, 24 Aug 2026 06:36:24 -0700 On 8/23/26 9:43 a.m., ...
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com · 2026-10-02T00:49:44)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...
- [CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1349) *(github.com · 2026-08-17T19:47:28)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reloa...

#### 📚 Platform Documentation & References

- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/css-text-decor-4) *(w3.org)*
- [text-decoration-inset CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration) *(developer.mozilla.org)*
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 82.4% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 82.4% · Safari 84.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 11 planned queries, 32 verified) · `Google Search Grounding (gemini-3.8-flash)` (16 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (5 found, 5 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "text-decoration", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "text-decoration": Chrome 89.4% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 4 verified)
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

- **Momentum:** **High** (+89 points since 2026-11-16; footprint 295 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""extend window.open" split tabs"`, `""split tab" "windowfeatures" whatwg"`
- **Analysis:** Proposed by Google, the split-tab navigation feature introduces imperative tokens for window.open() alongside a new declarative windowfeatures attribute for HTML anchors and forms, reaching Origin Trial in Chrome 160. While the proposal addresses a longstanding gap for side-by-side workflows like search result browsing and productivity dashboards, formal cross-engine consensus is still pending. Standards discussions are actively underway in WHATWG and the W3C TAG, with initial prototype testing limited to Chromium-based browsers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should treat this capability strictly as an experimental progressive enhancement and experiment via the Chrome Origin Trial or Canary flags rather than relying on it for core navigation flows. Ensure that anchors and imperative calls include graceful fallbacks to standard full tabs or existing popup windows until multi-engine consensus emerges.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open] 
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open] `venue: Proposal`, `topic: HTML`, `team: DOM`

#### 📰 Ecosystem Blogs & Articles

- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*Declarative (\`windowfeatures\` attribute)\*\*: Introduces a \`windowfeatures\` attribute for \`&lt;a&gt;\`, \`&lt;area&gt;\`, and \`&lt;form&gt;\` elements This approach cleanly supports sizing and position constraints (\`splitsize\`, \`splitposition...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact email...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact ema...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On T...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact email...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact ema...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On T...

#### 📚 Platform Documentation & References

- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Incubation: extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1309 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1309) *(github.com)*
- [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #741 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/741) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Opening links in a split tab Demo](https://mfreed7.github.io/split-tabs/test/demo.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (4 found, 3 verified)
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

- **Momentum:** **High** (+80 points since 2026-11-09; footprint 285 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Shared MessagePort" AudioWorklet chromium OR webkit OR gecko OR firefox"`, `""Shared MessagePort for AudioWorklet""`
- **Analysis:** Shared MessagePort for AudioWorklet establishes a direct communication channel between the main thread and AudioWorkletGlobalScope, eliminating the need to instantiate throwaway bootstrap processors solely for message passing. The API delivers key alignment with the W3C Web Audio API 1.1 specification, with Firefox having shipped support in Firefox 138 and Chromium enabling it by default in Chrome 160. WebKit is actively evaluating the specification through an open standards-position request and a dedicated WebKit Bugzilla ticket, indicating strong cross-engine momentum.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers can begin using \`audioContext.audioWorklet.port\` for worklet-level messaging and initialization data transfers, but should use progressive feature detection (\`'port' in audioContext.audioWorklet\`) and retain fallback bootstrap processors until WebKit finishes shipping the feature.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open] 
  > *Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."*

#### 📰 Ecosystem Blogs & Articles

- [Intent to Prototype: Shared AudioWorklet port](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)*
  > \*\*"Shared MessagePort for AudioWorklet"\*\* exposes an entangled, spec-defined \`MessagePort\` pair on \`AudioWorklet\` (\`audioContext.audioWorklet.port\` on the main thread) and \`AudioWorkletGlobalScope\` (\`port\` or \`self.port\`...
- [appspot.com](https://img536-dot-cr-status.appspot.com/feature/5079784523694080) *(img536-dot-cr-status.appspot.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status (Feature #5079784523694080)\*
- [chromestatus.com](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status (Feature #5079784523694080)\*, \*Chromium Intent to Prototype & Intent to Ship\*, and \*Chrome 160 Release Notes\* \*\*Details:\*\* Chromium introduced the \*\*Intent to Prototype\*\* and subseque...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/1EkiHyQaOMA/m/SR9GJL6qCgAJ) *(groups.google.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status (Feature #5079784523694080)\*, \*Chromium Intent to Prototype & Intent to Ship\*, and \*Chrome 160 Release Notes\* \*\*Details:\*\* Chromium introduced the \*\*Intent to Prototype\*\* and subseque...
- [port-authority.dev](https://port-authority.dev/guide) *(port-authority.dev)*
  > \*\*Sources:\*\* Developer articles and messaging guides (such as \*Port Authority's Guide to Message Ports\* and Web Audio design pattern updates) \*\*Details:\*\* Articles exploring cross-context communication highlight that \`Au...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/shared-messageport-for-audioworklet/shared-tuning-bus) *(chrome-platform-showcase.com)*
  > Instead of treating message ports as strictly node-to-processor ties, developers can treat the worklet's global scope as an independent messaging target for setup routines, global bus tuning, and stream synchronization

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact e...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google Sign in &#9681; Theme chromium / chromium / src / HEAD / . / third\_party / blink / renderer / platform / runtime\_enabled\_f...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,

#### 📚 Platform Documentation & References

- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [Shared MessagePort for AudioWorklet · Issue #739 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [content/files/en-us/web/api/audioworklet/port/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/audioworklet/port/index.md?plain=1) *(github.com)*
- [Add test for native AudioWorklet.port and @requires\_chrome\_version by sbc100 · Pull Request #27679 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27679) *(github.com)*
- [Add AudioWorklet.port by chicoxyzzy · Pull Request #77679 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/77679) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 71.4% · Safari 76.2%; experimental: Chrome 97.6% · Edge 97.6% · Firefox 71.4% · Safari 88.1%

#### 🌐 Web-features Group Context

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.0014% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 13 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "audio-worklet", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "audio-worklet": Chrome 90.5% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 1

---

<a id="5068277495758848-media-element-pseudo-classes"></a>
### [Media element pseudo-classes](https://chromestatus.com/feature/5068277495758848)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5068277495758848](https://chromestatus.com/feature/5068277495758848) · [chromestatuslite.com/feature/5068277495758848](https://chromestatuslite.com/feature/5068277495758848)
- **Specification:** [https://html.spec.whatwg.org/multipage/semantics-other.html#pseudo-classes](https://html.spec.whatwg.org/multipage/semantics-other.html#pseudo-classes)
- **Chromium Bug:** [https://crbug.com/40246121](https://crbug.com/40246121)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/media-pseudos) (Chrome: `158`, Firefox: `150`, Safari: `15.4`) · *group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

#### 📝 Overview

The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state.  This is one of the focus areas in https://wpt.fyi/interop-2026.

> **Motivation:** Allows styling of media elements or custom media controls based on the state of the media element. For example, a large play button overlaying a video could be hidden while playing.  There is no expectation that custom media controls can be implemented entirely with CSS, as there is still a lot of state not exposed to CSS.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+70 points since 2026-11-16; footprint 355 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"CSS media pseudo classes playing paused seeking buffering Interop 2026"`, `""Media element pseudo-classes" CSS playing paused"`, `"site:github.com/whatwg/html "pseudo-classes" playing paused"`
- **Analysis:** Media element pseudo-classes (:playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked) achieved Baseline Newly Available status following Chrome and Edge 158's release, joining Firefox 150 and long-standing Safari 15.4 support. Selected as a priority in the Interop 2026 initiative, the feature gives web developers native, declarative CSS hooks into media playback states without relying on JavaScript event listeners. All major engine vendors have reached consensus, making declarative media styling fully standardized across the web platform.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can safely adopt media pseudo-classes today via progressive enhancement, particularly when styling container chrome using selectors like :has(video:playing). If your user base includes non-evergreen browsers on slower release cycles, retain a fallback JavaScript class-toggle strategy until market share catches up with Baseline.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Media element pseudo-classes](https://github.com/mozilla/standards-positions/issues/1319) [open] `topic: CSS`, `team: Media`
  > *Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2013367: \[meta\] Pseudo-classes for media element states](https://bugzilla.mozilla.org/show_bug.cgi?id=2013367) `[NEW]`
- **WebKit (Safari):** [Bug #311276: REGRESSION(310172@main): \[GStreamer\] imported/w3c/web-platform-tests/css/selectors/media/media-playback-state.html is flaky](https://bugs.webkit.org/show_bug.cgi?id=311276) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [medium.com](https://medium.com/@tangweikun123/stop-toggling-play-classes-from-javascript-media-pseudo-classes-became-newly-available-on-19-f81f6015176e) *(medium.com)*
  > The \*\*Media element pseudo-classes\*\* (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) allow developers to style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their surrounding contain...
- [cssportal.com](https://www.cssportal.com/css-pseudo-class/volume-locked.php) *(cssportal.com)*
  > The \*\*Media element pseudo-classes\*\* (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) allow developers to style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their surrounding contain...
- [web.dev](https://web.dev/blog/interop-2026) *(web.dev)*
  > \*\*Interop 2026 Focus Area:\*\* Selected as a key Interop 2026 focus area by Apple, Google, Microsoft, and Mozilla to ensure cross-engine consistency \*\*WebKit Blog & Web.dev Announcements:\*\* In February 2026, browser vendor...
- [Announcing Interop 2026 \| WebKit](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org)*
  > \*\*Interop 2026 Focus Area:\*\* Selected as a key Interop 2026 focus area by Apple, Google, Microsoft, and Mozilla to ensure cross-engine consistency \*\*WebKit Blog & Web.dev Announcements:\*\* In February 2026, browser vendor...
- [css-tricks.com](https://css-tricks.com/interop-2026) *(css-tricks.com)*
  > \*\*Interop 2026 Coverage on CSS-Tricks & Syntax.fm:\*\* Developer outlets highlighted how long developers have wanted native CSS state queries for media
- [syntax.fm](https://syntax.fm/show/981/browsers-are-finally-catching-up-interop-2026) *(syntax.fm)*
  > \*\*Interop 2026 Coverage on CSS-Tricks & Syntax.fm:\*\* Developer outlets highlighted how long developers have wanted native CSS state queries for media

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search /...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:seeking) *(developer.mozilla.org)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-pseudos` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-pseudos) (via webstatus.dev) — stable: Chrome 88.9% · Edge 88.9% · Firefox 88.9% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

- **Chrome usage:** 0.00043% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/436))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (71 found across 11 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 13 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 2 verified) · `Hacker News Algolia` (2 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (4 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "media-pseudos", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-pseudos": Chrome 88.9% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 2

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

- **Momentum:** **Moderate** (+70 points since 2026-11-16; footprint 295 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Adding \`speechStartTime\` and \`speechEndTime\` to \`SpeechRecognitionResult\` addresses a decade-old limitation in the Web Speech API by providing acoustic timing bounds relative to the audio session stream rather than main-thread event dispatch timestamps. Chrome has scheduled desktop enablement for Chrome 159 following satisfied W3C TAG design reviews and merged specification changes. The extension unlocks mission-critical media capabilities including frame-accurate WebVTT cue generation, click-to-seek transcript navigation, and synchronized WebRTC live captions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams building subtitle generators or transcript navigators should adopt progressive enhancement by checking for \`'speechStartTime' in SpeechRecognitionResult.prototype\` and mapping results directly to \`VTTCue\` constructors. For unsupported browsers or platforms without acoustic boundaries, applications should continue gracefully falling back to speech event timing heuristics.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/WebKit/standards-positions/issues/742) [open] 
- **Mozilla:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/mozilla/standards-positions/issues/1483) [closed] 
  > *Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5811907077472256/activity) *(chromestatus.com)*
  > Because main-thread queuing and on-device machine learning inference introduce variable latency, developers could not reliably sync text with audio timelines This directly aligns with \`HTMLMediaElement.currentTime\`, \`Bas...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/922e7056487d58cd75326fb3d4bf44ba65de3dfb) *(chromium.googlesource.com)*
  > \*\*Units & Timeline:\*\* Measured in \*\*seconds\*\* (as standard \`double\` values) relative to the start of the audio stream (\`audiostart\`, where $t = 0.0\\,\\text{s}$) \*\*Privacy & Fallback:\*\* Timestamps are quantized to a 2ms st...
- [Web Speech API](https://webaudio.github.io/web-speech-api) *(webaudio.github.io)*
  > \*\*Timeline Stability:\*\* These are offsets along the session audio timeline rather than wall-clock readings (\`performance.now()\` or \`Date.now()\`), insulating them from system clock drift or processing delay
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-159-speech-timing-metadata) *(alexanderburgos.netlify.app)*
  > \*\*Timeline Stability:\*\* These are offsets along the session audio timeline rather than wall-clock readings (\`performance.now()\` or \`Date.now()\`), insulating them from system clock drift or processing delay \*\*Key Takeaway...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/31d016e498545117956dd4fc792c7a8fc989ecf9) *(chromium.googlesource.com)*
  > If a backend does not supply acoustic boundaries, it falls back to a sentinel value of \`0.0\`
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a5853be.712dbee4.e31b3.03ed.GAE%40google.com) *(groups.google.com)*
  > Originally prototyped as \`audioStartTime\` and \`audioEndTime\` in milliseconds (\`DOMHighResTimeStamp\`), the attributes were renamed to \`speechStartTime\` and \`speechEndTime\` (mirroring the API's existing \`speechstart\` and \`...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 20...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus W...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Feedback so far: Multi-stakeholder feedback: Chromium comments: Positive / In active development &lt;strong&gt;(https://chromestatus.com/feature/5811907077472256)&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*
- [w3.org](https://lists.w3.org/Archives/Public/public-webapps-github/2026Aug/0314.html) *(lists.w3.org)*
- [GitHub - alan33d/web-speech-demos: Web Speech API Demos · GitHub](https://github.com/alan33d/web-speech-demos) *(github.com)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [SpeechRecognitionResult Timestamps (WebSpeech API) Demo](https://alan33d.github.io/web-speech-demos/live_meeting_recording_demo.html)
- [SpeechRecognitionResult Timestamps (WebSpeech API) Demo](https://alan33d.github.io/web-speech-demos/webrtc_caption_sync_test.html)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speech-recognition` on [wpt.fyi](https://wpt.fyi/results?q=feature:speech-recognition) (via webstatus.dev) — stable: Chrome 57.1% · Edge 57.1% · Firefox 57.1% · Safari 14.3%; experimental: Chrome 57.1% · Edge 57.1% · Firefox 71.4% · Safari 28.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speech-recognition`](https://webstatus.dev/features/speech-recognition), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.00023% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/63))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/170))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "speech-recognition", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speech-recognition": Chrome 57.1% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Moderate** (+70 points since 2026-11-09; footprint 280 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""tc39" "buffer boundaries" \A \z \Z"`, `""proposal-regexp-buffer-boundaries" tc39"`, `""Regular Expression Buffer Boundaries" chrome v8 webkit mozilla"`, `""regular expression buffer boundaries" webkit safari"`
- **Analysis:** Regular Expression Buffer Boundaries is a Stage 3 TC39 proposal that introduces \`\\A\`, \`\\z\`, and \`\\Z\` assertions to Unicode-mode regular expressions, providing reliable whole-input boundaries that remain unaffected by the multiline (\`m\`) flag. The feature is shipping enabled by default in Chrome 160, has shipped in Firefox, and has merged into WebKit's JavaScriptCore. Ecosystem consensus across standards bodies and engine maintainers is unified, treating these assertions as ergonomic aliases for RegExp pattern modifier constructs.

**Key Recommendations & Takeaways:**
- Actionable Advice: Do not use \`\\A\`, \`\\z\`, or \`\\Z\` in raw regex literals in production yet, as unsupported browsers will fail script evaluation with an unrecoverable early SyntaxError. Instead, either rely on standard ES2025 inline modifiers like \`(?-m:^)\` and \`(?-m:$)\`, construct patterns dynamically inside a \`try/catch\` using the \`RegExp\` constructor, and always verify that the \`u\` or \`v\` flag is enabled.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2047702: \[meta\] Regular Expression Buffer Boundaries](https://bugzilla.mozilla.org/show_bug.cgi?id=2047702) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [tc39.es](https://tc39.es) *(tc39.es)*
  > The \*\*Regular Expression Buffer Boundaries\*\* proposal (championed by Ron Buckton at TC39) introduces explicit string boundary escapes—\`\\A\`, \`\\z\`, and \`\\Z\`—to JavaScript regular expressions
- [trade-assistance.com](https://trade-assistance.com/blog/regexp-buffer-boundaries-chrome-160) *(trade-assistance.com)*
  > \*\*\`\\A\` (Start of input):\*\* Matches the absolute beginning of the entire string (equivalent to \`(?-m:^)\`), ignoring the multiline \`m\` flag \*\*\`\\z\` (End of input):\*\* Matches the absolute end of the entire string (equivalent...
- [realjs.com](https://realjs.com/ref/javascript/regular-expressions/buffer-boundary-assertion) *(realjs.com)*
  > \*\*Requires Unicode Mode (\`u\` or \`v\` flag):\*\* In legacy, non-Unicode RegExp mode, ECMAScript Annex B rules parse \`\\A\`, \`\\z\`, and \`\\Z\` as identity escapes representing the literal characters \`"A"\`, \`"z"\`, and \`"Z"\` After i...
- [chromestatus.com](https://chromestatus.com/feature/5187917373898752?gate=6115713719861248) *(chromestatus.com)*
  > \*\*Core Focus:\*\* Engine adoption and milestone tracking Chrome Platform Status scheduled full desktop and Android support for Chrome 160
- [nodejs.org](https://nodejs.org/en/blog/announcements/notable-v8-changes-from-node-js-26-to-27-alpha) *(nodejs.org)*
  > V8 implemented the assertions under the \`--js-regexp-buffer-boundaries\` flag before graduating to enabled-by-default in Chrome
- [googlesource.com](https://chromium.googlesource.com/v8/v8/+/ac4f2189322055121b1aec2ecf5ca014467dcf15) *(chromium.googlesource.com)*
  > V8 implemented the assertions under the \`--js-regexp-buffer-boundaries\` flag before graduating to enabled-by-default in Chrome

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

- [github.com](https://github.com/tc39/notes/blob/master/meetings/2021-12/dec-15.md) *(github.com)*
- [github.com](https://redirect.github.com/tc39/proposal-regexp-buffer-boundaries) *(redirect.github.com)*
- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [2059792 - Ship regular expression buffer boundary](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)*
- [github.com](https://github.com/tc39/proposal-regexp-buffer-boundaries/issues/8) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (48 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5089961022980096-webtransport-anticipated-concurrent-incoming-streams"></a>
### [WebTransport anticipated concurrent incoming streams](https://chromestatus.com/feature/5089961022980096)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5089961022980096](https://chromestatus.com/feature/5089961022980096) · [chromestatuslite.com/feature/5089961022980096](https://chromestatuslite.com/feature/5089961022980096)
- **Specification:** [https://w3c.github.io/webtransport/#web-transport-configuration](https://w3c.github.io/webtransport/#web-transport-configuration)
- **Chromium Bug:** [https://issues.chromium.org/issues/565837025](https://issues.chromium.org/issues/565837025)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Allows WebTransport applications to indicate how many incoming streams they expect to have open at once. Constructor hints configure the initial QUIC stream allowance, reducing the risk that a server that needs high stream concurrency is blocked by the initial stream limit.

> **Motivation:** Some WebTransport applications expect a server to open many streams at once. If the initial QUIC stream allowance is too low, the server must wait for more stream credit before opening additional streams, adding avoidable latency or limiting the number of open streams. Constructor hints let the application state its expected stream count when creat...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+70 points since 2026-11-16; footprint 250 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""anticipated concurrent incoming streams" WebTransport"`, `"WebTransport "anticipatedConcurrentIncoming""`, `""anticipatedConcurrentIncomingBidirectionalStreams""`
- **Analysis:** The anticipated concurrent incoming stream options in WebTransport allow web clients to hint their expected incoming unidirectional and bidirectional stream counts during connection setup, directly sizing the initial QUIC stream allowance. Formally standardized by the W3C WebTransport Working Group and shipping enabled by default in Chromium and Microsoft Edge 158, the API eliminates round-trip flow-control stalls for server-initiated streaming workloads. Engine consensus is firmly positive across all major vendors, with cross-browser test suites and implementations moving swiftly toward parity.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams deploying server-push or media-heavy WebTransport applications should include these hints in connection configurations immediately, as they act as harmless progressive hints in older engines while instantly optimizing initial stream concurrency in supporting browsers.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2076568: New wpt failures in /webtransport/ \[anticipated-concurrent-incoming-streams.https.any.worker.html, anticipated-concurrent-incoming-streams.https.any.serviceworker.html, anticipated-concurrent-incoming-streams.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2076568) `[NEW]`
- **WebKit (Safari):** [Bug #334734: WebTransport: anticipatedConcurrentIncomingBidirectionalStreams and ...UnidirectionalStreams reach the QUIC transport parameters swapped](https://bugs.webkit.org/show_bug.cgi?id=334734) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [openpwa.net](https://openpwa.net/reference/capabilities/webtransport) *(openpwa.net)*
  > This feature adds two constructor options and matching instance properties \`anticipatedConcurrentIncomingBidirectionalStreams\`
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/net/quic/web_transport_client.h) *(chromium.googlesource.com)*
  > Setting these provides a hint to configure the underlying QUIC transport parameters (\`initial\_max\_streams\_uni\` and \`initial\_max\_streams\_bidi\`) during the initial handshake, eliminating credit-negotiation stalls
- [bugzil.la](https://bugzil.la/2007825) *(bugzil.la)*
  > \*\*Engine Consensus:\*\* The feature received broad support across vendors, with implementations across Chromium, WebKit (Safari), and Gecko (Firefox) to ensure cross-engine consistency for real-time web media
- [\[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17806.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Chromestatus Tue, 20...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17827.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Dani...
- [\[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17825.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Yoav Weiss (...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17806.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5089961022980096`)*
  > \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Chromestatus Tue, 20...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17827.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/issues/544`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Dani...
- [\[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17825.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/issues/544`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Yoav Weiss (...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17828.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/issues/544`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Alex...

#### 📚 Platform Documentation & References

- [WebTransport: anticipatedConcurrentIncomingUnidirectionalStreams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/anticipatedConcurrentIncomingUnidirectionalStreams) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/mozilla/firefox/releases/161/index.md?plain=1) *(github.com)*
- [WebTransport: anticipatedConcurrentIncomingBidirectionalStreams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/anticipatedConcurrentIncomingBidirectionalStreams) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [Firefox 161 release notes for developers (Stable) - Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/161) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (47 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (3 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+60 points since 2026-11-16; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""coordinating list-valued properties" background-image computed value"`, `""Background layer count independence""`, `""Background layer count independence" blink-dev"`
- **Analysis:** Background layer count independence brings Chromium 159 into strict alignment with CSS Values and Units Module Level 4, ensuring computed values for background longhands retain author-declared comma-separated counts rather than repeating or truncating to match the image layer count. Because visual rendering relies on used values and remains completely unchanged, the update is widely welcomed as an overdue interoperability fix across the web platform. Full cross-browser consensus is now achieved, ending Chromium's long-standing status as the sole diverging engine.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams do not need to adjust production CSS rules, as background rendering logic is unaffected. However, engineers should audit test suites, CSS-in-JS libraries, and scripts that query getComputedStyle() to ensure they do not assume background longhand values collapse to the background-image length.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/eny3Exk0b8w/m/HiXscXadAgAJ) *(groups.google.com)*
  > \*\*Background layer count independence\*\* is a CSS web-platform interoperability fix that aligns Chromium’s implementation of coordinating list properties with the \*\*CSS Values and Units Module Level 4 (Appendix A: Coordin...
- [Stop Assuming Background Longhands Collapse to the Image Layer Count — Chrome 159 Keeps the Author List \| by Neo Tang \| Nov, 2026 \| Medium](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > \*\*Background layer count independence\*\* is a CSS web-platform interoperability fix that aligns Chromium’s implementation of coordinating list properties with the \*\*CSS Values and Units Module Level 4 (Appendix A: Coordin...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*The Core Behavior\*\*: When an author declares multiple comma-separated values on \`background-\*\` longhands (such as \`background-position\`, \`background-size\`, or \`background-repeat\`), the \*\*computed value\*\* now retains th...
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com)*
  > \*\*Computed vs. Used Values\*\*: Previously, Chromium repeated or truncated the computed lists of \`background-\*\` longhands to match the number of layers in \`background-image\` Highlighted alongside related CSS updates (such ...
- [appspot.com](https://cr-status.appspot.com/feature/5144333908049920/activity) *(cr-status.appspot.com)*
  > Tooling authors pointed out that developer-facing docs on MDN do not require conceptual overhauls because the visible painting rules remain the same, but documentation covering computed values and JavaScript property ins...
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact e...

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

- [CSS Values and Units Module Level 4](https://www.w3.org/TR/2023/WD-css-values-4-20230406) *(w3.org)*
- [CSS Values and Units Module Level 4](https://www.w3.org/TR/2023/WD-css-values-4-20231218) *(w3.org)*
- [CSS WG Blog – CSS Values and Units Level 4 WD Updated](https://www.w3.org/blog/CSS/2022/10/19/css-values-4-lcwd) *(w3.org)*
- [\[css-values\]\[css-backgrounds\]\[css-animations\]\[css-transitions\]\[fill-stroke\] How to handle linked list-valued properties? · Issue #7164 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/7164) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 11 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "background", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background": Chrome 99.4% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+50 points since 2026-11-09; footprint 205 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransport getStats WebTransportConnectionStats"`, `"WebTransport getStats github w3c webtransport"`
- **Analysis:** WebTransport.getStats() introduces asynchronous connection telemetry—including round-trip time measurements, estimated sending rates, and granular datagram loss or expiration counters—addressing a critical client-side network observability gap for HTTP/3 and QUIC connections. Contributed through collaboration between Microsoft Edge and Chromium engineers and shipping in Chrome and Edge 160, the API fulfills an essential piece of the W3C Candidate Recommendation specification. While core WebTransport is broadly available across major engines, standardized connection statistics are currently advancing primarily within the Chromium ecosystem.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web engineering teams should adopt WebTransport.getStats() progressively through standard feature detection ('getStats' in WebTransport.prototype) to power client telemetry and adaptive bitrate algorithms. Applications must maintain server-side feedback metrics or sensible fallback defaults for clients running in Safari and Firefox until cross-engine parity is achieved.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [stackoverflow.com](https://stackoverflow.com/questions/66540199/webtransport-support-for-getstats-api) *(stackoverflow.com)*
  > The \*\*\`WebTransport.getStats()\`\*\* method addresses a longstanding gap in client-side network observability for HTTP/3 and QUIC connections \*\*Long-Awaited Parity with WebRTC:\*\* Since the early rollout of WebTransport, dev...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aecbed8.dafb4d6f.4865.0071.GAE%40google.com) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status / Blink Developer Groups\* \*\*Overview:\*\* Contributed in collaboration with the Microsoft Edge team, Chromium’s Intent to Ship schedules standard support around \*\*Chrome / Edge 160\*\*
- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > Developers transitioning high-frequency games or video ingest from WebSockets or WebRTC have welcomed \`getStats()\` as an essential primitive for production-grade reliability
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact ema...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM...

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
- [WebTransportSendStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendStream/getStats) *(developer.mozilla.org)*
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)*
- [WebTransport](https://www.w3.org/TR/2021/WD-webtransport-20210504) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*

#### 🧪 Interactive Demos & Samples

- [WebTransport connection statistics Demo](https://github.com/MicrosoftEdge/Demos/tree/main/webtransport-getstats)
- [WebTransport connection statistics Demo](https://microsoftedge.github.io/Demos/webtransport-getstats)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="4709671889534976-deprecate-and-remove-xslt"></a>
### [Deprecate and remove XSLT](https://chromestatus.com/feature/4709671889534976)

- **Milestone:** Chrome 158 (Stepped rollout)
- **ChromeStatus:** [chromestatus.com/feature/4709671889534976](https://chromestatus.com/feature/4709671889534976) · [chromestatuslite.com/feature/4709671889534976](https://chromestatuslite.com/feature/4709671889534976)
- **Chromium Bug:** [https://crbug.com/435623334](https://crbug.com/435623334)
- **Browser Signals:** Chrome: `Stepped rollout` · Firefox: `Positive` · Safari: `Positive`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/xslt) (Chrome: `1`, Firefox: `1`, Safari: `3.1`) · *group-level data: web-features [`xslt`](https://webstatus.dev/features/xslt), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Extensible Stylesheet Language Transformations \[XSLT v1.0\](https://www.w3.org/TR/xslt-10/), which all browsers adhere to, was standardized in 1999. In the meantime, XSLT has evolved to v2.0 and v3.0, adding features, and growing apart from the old version frozen into browsers. This lack of advancement, coupled with the rise of JavaScript libraries and frameworks that offer more flexible and powerful DOM manipulation, has led to a significant decline in the use of client-side XSLT. Its role within the web browser has been largely superseded by JavaScript-based technologies, such as JSON and React.  Chromium uses the \*\*libxslt\*\* library to process these transformations, and \[libxslt was unmaintained\](https://discourse.gnome.org/t/stepping-down-as-libxslt-maintainer/27615) for ~6 months of 2025. Libxslt is a complex, aging C codebase of the type notoriously susceptible to memory safety vulnerabilities like buffer overflows, which can lead to arbitrary code execution. Because client-side XSLT is now a niche, rarely-used feature, these libraries receive far less maintenance and security scrutiny than core JavaScript engines, yet they represent a direct, potent attack surface for processing untrusted web content. Indeed, XSLT is the source of several recent high-profile security exploits that continue to put browser users at risk.   For these reasons, Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform. The modern web is powered by three major browser engines: \[Blink\](https://www.chromium.org/blink/) (Chromium), \[Gecko\](https://firefox-source-docs.mozilla.org/overview/gecko.html) (Firefox), and \[WebKit\](https://webkit.org/) (Safari). They interpret code to render pages.   For more details, see this \[Chrome for Developers article\](https://developer.chrome.com/docs/web-platform/deprecating-xslt).  From Chrome 158, XSLT will stop functioning on Stable releases.

> **Motivation:** Security risks for all users outweigh the very small usage of this feature on the open web.  Usage of XSLTProcessor (https://chromestatus.com/metrics/feature/timeline/popularity/79) is fairly volatile, registering somewhere between 0.01% and 0.1% of page loads, averaging around 0.05% over time. These numbers are above the typical 0.001% deprecation...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+40 points since 2026-11-16; footprint 903 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Intent to Deprecate and Remove XSLT"`, `"deprecate and remove XSLT Chrome developer chrome"`
- **Analysis:** Client-side XSLT is being phased out across the web platform due to critical memory-safety risks in aging C libraries like libxslt alongside negligible modern open-web usage. Chromium commenced the full default removal of both the XSLTProcessor JavaScript API and XML stylesheet processing instructions in Chrome 158, offering temporary enterprise policies and origin trials as transitional bridges. Cross-browser consensus is firmly aligned toward deprecation, despite acknowledged disruption to styled XML sitemaps, RSS feeds, and legacy enterprise software.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams relying on client-side transformations should shift immediately to server-side or build-time compilation using CLI tools, or deploy WebAssembly-based solutions like xslt-polyfill as a drop-in fallback. Enterprise administrators running legacy portals should configure temporary management policies like XSLTEnabled strictly to buy time for permanent application upgrades.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Intent to Deprecate and Remove XSLT](https://news.ycombinator.com/item?id=45779261) — *Hacker News (87 pts, 149 comments)*
- 💬 [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=45734849) — *Hacker News (3 pts, 1 comments)*
- 💬 [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=6102357) — *Hacker News (2 pts, 0 comments)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Should we remove XSLT from the web platform?](https://github.com/whatwg/html/issues/11523) [open] `removal/deprecation`, `impacts documentation`, `stage: 3`, `topic: xml`, `implementer shipped`
  > *Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1990759: Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Intent to Deprecate and Remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ) *(groups.google.com · 2025-11-01T04:31:52Z)*
  > Good riddance. The web needs to shed all the old baggages like this to move forward. Looking forward to MCP becoming part of the browser.
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/forum) *(groups.google.com · 2013-07-25T13:40:31Z)*
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It - DEV Community](https://dev.to/alanwest/chrome-158-removes-xslt-on-nov-17-heres-what-breaks-and-how-to-fix-it-206c) *(dev.to)*
  > Chrome 158 Removes XSLT on Nov 17. Here&#39;s What Breaks and How to Fix It - DEV Community Skip to content Powered by Algolia Log in Create account DEV Community Add reaction Like Unicorn Exploding Head Raised Hands Fir...
- [Removing XSLT from browsers was long overdue and I'm saying that as ex-maintaine... \| Hacker News](https://news.ycombinator.com/item?id=45955183) *(news.ycombinator.com)*
  > The multi-browser initiative to \*\*deprecate and remove XSLT\*\* from the Web Platform has sparked significant coverage across developer channels, browser vendors, and tech blogs Features insights from former \`libxslt\` main...
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > \*\*What is being removed:\*\* Both the JavaScript API (\`new XSLTProcessor()\`) and the XML document stylesheet processing instruction (\`&lt;?xml-stylesheet type="text/xsl" ... ?&gt;\`) \*\*Chrome 142–143 (Late 2025):\*\* Console and De...
- [tradik.com](https://xslt-processor.tradik.com/blog/chrome-is-turning-off-xslt) *(xslt-processor.tradik.com)*
  > In early 2025, \`libxslt\` saw its primary maintainer step down, leaving it unmaintained for months Features insights from former \`libxslt\` maintainers discussing the realities of maintaining complex C libraries against co...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -070...
- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17584.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Chris Harrelson Tue, 29 Se...
- [Google Chrome Deprecating XLST · Issue #624 · mtconnect/cppagent · GitHub](https://github.com/mtconnect/cppagent/issues/624) *(github.com · 2026-10-26T19:25:15)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Google Chrome Deprecating XLST · Issue #624 · mtconnect/cppagent · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh y...

#### 📚 Platform Documentation & References

- [Google Chrome Deprecating XLST · Issue #624 · mtconnect/cppagent · GitHub](https://github.com/mtconnect/cppagent/issues/624) *(github.com)*
- [1990759 - Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) *(bugzilla.mozilla.org)*
- [Removal of XSLT from HTML living standard · Issue #1287 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1287) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 56.5% · Edge 56.5% · Firefox 87% · Safari 91.3%; experimental: Chrome 60.9% · Edge 60.9% · Firefox 87% · Safari 87%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 11 planned queries, 34 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (1 found, 2 verified) · `Hacker News Algolia` (3 found, 3 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (6 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "xslt", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "xslt": Chrome 56.5% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 5

---

<a id="5171478175809536-long-animation-frames-style-and-layout-duration"></a>
### [Long Animation Frames style and layout duration](https://chromestatus.com/feature/5171478175809536)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5171478175809536](https://chromestatus.com/feature/5171478175809536) · [chromestatuslite.com/feature/5171478175809536](https://chromestatuslite.com/feature/5171478175809536)
- **Specification:** [https://github.com/w3c/long-animation-frames/pull/30](https://github.com/w3c/long-animation-frames/pull/30)
- **Chromium Bug:** [https://issues.chromium.org/issues/476826067](https://issues.chromium.org/issues/476826067)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Add \`styleDuration\` and \`forcedStyleDuration\` information to the Long Animation Frame API, enabling developers to distinguish style and layout times.

> **Motivation:** Currently performance-conscious developers have no way to distinguish their style time from their layout time, making CSS performance issues less actionable than they can be.  This feature enables developers to make that distinction.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+40 points since 2026-11-16; footprint 325 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""w3c/long-animation-frames" pull 30"`, `""Long Animation Frames" "styleDuration" OR "forcedStyleDuration""`, `""Long Animation Frames" style layout duration chromestatus"`, `""github.com/w3c/long-animation-frames/pull/30""`
- **Analysis:** Shipping enabled by default in Chrome 157, the Long Animation Frames style and layout duration update decomposes aggregate rendering and script metrics into granular style and layout durations. The addition is widely praised by web performance specialists for unlocking actionable field diagnostics for Interaction to Next Paint (INP), though it remains Chromium-exclusive without Baseline support. Cross-browser consensus remains unresolved, as peer engine maintainers have raised concerns regarding how cleanly interleaved rendering steps can be decoupled.

**Key Recommendations & Takeaways:**
- Actionable Advice: Performance monitoring teams should adopt \`styleDuration\` and \`forcedStyleDuration\` as progressive enhancements, feature-detecting the properties and falling back to aggregate metrics like \`forcedStyleAndLayoutDuration\` for non-supporting browsers. Engineering teams investigating high INP scores can immediately use these metrics in Chromium telemetry to isolate selector recalculation delays from geometry reflows.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Performance timeline - Long Animation Frames](https://github.com/WebKit/standards-positions/issues/283) [open] 
  > *Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."*

#### 📰 Ecosystem Blogs & Articles

- [Long Animation Frames Splits Style From Layout in Chrome 157: Finding Layout Thrashing in the Field \| Trade Assistance LLC](https://trade-assistance.com/blog/long-animation-frames-style-layout-duration-chrome-157) *(trade-assistance.com)*
  > The \*\*Long Animation Frames (LoAF) API\*\* helps developers diagnose responsiveness issues and UI jank (critical for metrics like Interaction to Next Paint / INP) by surfacing slow frames exceeding 50ms and attributing del...
- [Long Animation Frames API](https://w3c.github.io/long-animation-frames) *(w3c.github.io)*
  > The new feature update—\*\*"Long Animation Frames style and layout duration"\*\*—introduces dedicated metrics, primarily \`styleDuration\` and \`forcedStyleDuration\` (alongside corresponding \`layoutDuration\` and \`forcedLayoutDu...
- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5171478175809536?gate=6516503656660992) *(img896-dot-cr-status.appspot.com)*
  > The new feature update—\*\*"Long Animation Frames style and layout duration"\*\*—introduces dedicated metrics, primarily \`styleDuration\` and \`forcedStyleDuration\` (alongside corresponding \`layoutDuration\` and \`forcedLayoutDu...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/qvGqBcSOFTQ/m/mvEiCIGOCAAJ) *(groups.google.com)*
  > \*\*Source:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/5171478175809536) & Chromium \`blink-dev\` Intent discussions
- [chrome.com](https://developer.chrome.com/docs/web-platform/long-animation-frames) *(developer.chrome.com)*
  > Performance tooling vendors emphasize that Chrome DevTools and Lighthouse are lab-only tools that often fail to capture sporadic, real-world user interaction delays Bringing granular style-versus-layout attribution to th...
- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri,...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri,...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; I...
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab o...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > The spec for &lt;strong&gt;https://chromestatus.com/feature/5171478175809536&lt;/strong&gt; was only merged yesterday, I will have to re-run Collection next week when I have the IDL.
- [\[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg17594.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Long Animation Frames style and layout duration Yoav Weiss (@Shopify) Wed, 30 ...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceScriptTiming/forcedStyleAndLayoutDuration) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongAnimationFrameTiming) *(developer.mozilla.org)*
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 25 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (5 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (4 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (9 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

---

<a id="5183481574850560-web-install-api"></a>
### [Web Install API](https://chromestatus.com/feature/5183481574850560)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5183481574850560](https://chromestatus.com/feature/5183481574850560) · [chromestatuslite.com/feature/5183481574850560](https://chromestatuslite.com/feature/5183481574850560)
- **Specification:** [https://wicg.github.io/install-element](https://wicg.github.io/install-element)
- **Chromium Bug:** [https://issues.chromium.org/issues/333795265](https://issues.chromium.org/issues/333795265)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/navigator-install) (Chrome: `—`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`navigator-install`](https://webstatus.dev/features/navigator-install)*

#### 📝 Overview

Starting in Chrome 158, the new Web Install API allows websites to prompt users to install a web app, given a manifest URL and optional manifest ID. The \`navigator.install()\` method enables cross-origin web app installation and provides a better developer experience than handling \`beforeinstallprompt\` events. This API is launching in parallel with the \[HTML &lt;install&gt; element\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5152834368700416), a declarative entry point to the same installation capability.   Admins can control this in either of two ways: 1. With the enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), to disable user web app installs in general, including installs initiated via \`navigator.install()\` and \`&lt;install&gt;\`.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), to allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

> **Motivation:** The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+30 points since 2026-11-16; footprint 695 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Web Install API" site:github.com/WebKit/standards-positions"`, `""Web Install API" OR "navigator.install" WICG WebKit Mozilla"`, `""navigator.install" WICG install-element"`
- **Analysis:** Shipping enabled by default in Chromium 158 alongside the declarative \`&lt;install&gt;\` element, the Web Install API (\`navigator.install()\`) delivers programmatic same-origin and cross-origin progressive web app installation to replace the long-standing, brittle \`beforeinstallprompt\` event flow. While spearheaded by Microsoft and Google to streamline web app distribution without proprietary store silos, the feature lacks multi-engine consensus. It currently stands as a Chromium-exclusive capability with substantial resistance from external browser engines and standards authorities.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt \`navigator.install()\` strictly as a progressive enhancement using runtime feature detection on supported Chromium browsers, while retaining ambient installation affordances, clear manual instructions, and legacy fallbacks for Firefox and Safari users.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "The Web Install API is ready for testing" (3 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **20 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [The Web Install API is ready for testing](https://news.ycombinator.com/item?id=46040517) — *Hacker News (3 pts, 0 comments)*
- 🐦 [Chrome for Developers on X: "Meet the Authors & Technical Leads Behind Modern Web Guidance 1.0" / X](https://x.com/ChromiumDev/status/2120586569983946923) — *Twitter / X by @ChromiumDev (0 likes/RTs, 0 replies)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Install API](https://github.com/WebKit/standards-positions/issues/463) [closed] `position: oppose`, `topic: app-like capabilities`, `from: Microsoft`
  > *Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."*
- **Mozilla:** [Web Install capability](https://github.com/mozilla/standards-positions/issues/1179) [open] `venue: Proposal`, `topic: API`, `team: DOM`
  > *Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."*
- **W3C TAG:** [Question: Review manifest-first Web Install API](https://github.com/w3ctag/design-reviews/issues/1245) [closed] `Resolution: decline`, `Review type: question`
  > *Latest discussion from @adactio: "@marcoscaceres wrote: &gt; Right, but this is fundamentally about architecture: does this capability belong in web pages at all is the core question.  Do..."*
- **W3C TAG:** [(brand new ✨) Web Install API](https://github.com/w3ctag/design-reviews/issues/1051) [closed] `Progress: in progress`, `Resolution: opposed`, `Venue: Web Apps WG`, `Focus: API design (pending)`, `Focus: Web architecture (pending)`, `Focus: Security (pending)`, `Focus: Privacy (pending)`, `Agenda+`
  > *Latest discussion from @marcoscaceres: "Hi Diego,   Following our discussion \[in the TAG breakout on 24 April \](https://github.com/w3ctag/meetings/blob/gh-pages/2025/telcons/04-21-minutes.md..."*
- **W3C TAG:** [Web Install API - Cross-Origin](https://github.com/w3ctag/design-reviews/issues/946) [closed] `Resolution: opposed`, `Review type: CG early review`, `Missing: venue`, `Mode: breakout`, `Focus: API design (pending)`, `Focus: Web architecture (pending)`, `Focus: Security (pending)`
  > *Latest discussion from @hober: "&gt; @diekus wrote: &gt;  &gt; &gt; For cross-origin installs, the installing origin needs to have the to-be-installed origin's manifest id beforehand. &gt;  &gt; Why? ..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2008448: Implement Web Install API](https://bugzilla.mozilla.org/show_bug.cgi?id=2008448) `[NEW]`

#### 📦 Polyfills & NPM Ecosystem

- [@types/web-install-api](https://www.npmjs.com/package/@types/web-install-api) `v2025.1.0` — TypeScript definitions for web-install-api

#### 📰 Ecosystem Blogs & Articles

- [The Web Install API is ready for testing](https://blogs.windows.com/msedgedev/2025/11/24/the-web-install-api-is-ready-for-testing) *(blogs.windows.com · 2025-11-24T23:11:26Z)*
- [Edge and Chrome 158 Add Web Install API for In-Page and Cross-Site PWA Installs](https://windowsforum.com/news/edge-and-chrome-158-add-web-install-api-for-in-page-and-cross-site-pwa-installs.456310) *(windowsforum.com)*
  > Starting with \*\*Chromium 158\*\* (Google Chrome and Microsoft Edge on Windows, macOS, Linux, and ChromeOS), the web platform gained two complementary mechanisms for Progressive Web App (PWA) distribution This release addre...
- [Making the web a better place to discover and install apps - Microsoft Edge Blog](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps) *(blogs.windows.com)*
  > Starting with \*\*Chromium 158\*\* (Google Chrome and Microsoft Edge on Windows, macOS, Linux, and ChromeOS), the web platform gained two complementary mechanisms for Progressive Web App (PWA) distribution \*\*Enterprise Polic...
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > \*\*Imperative API (\`navigator.install()\`)\*\*: Allows web applications to programmatically trigger app installation via JavaScript by providing a manifest URL and optional manifest ID \*\*WICG Explainer (\*MSEdgeExplainers / W...
- [chrome.com](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com)*
  > \*\*Declarative Element (\`&lt;install&gt;\`)\*\*: A browser-controlled permission element that renders a trusted, native-styled install button directly in the page without requiring JavaScript This release addresses the long-standi...
- [daily.dev](https://daily.dev/posts/installing-pwa-just-became-way-easier-oqzab6pv8) *(daily.dev)*
  > Crucially, it allows \*\*cross-origin installs\*\*, enabling decentralized web app directories, app stores, and enterprise intranets to install web apps without navigating away

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Install API](https://www.mail-archive.com/blink-dev@chromium.org/msg09966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Prototype: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Install API 'Diego Gonzalez' via blink-dev Fri, 12 Apr 2024 08:27:16 -0700 Contact emails \[email...
- [Intent to Prototype: Web Install API](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyIcrJX33ik) *(groups.google.com · 2024-04-12T00:00:00)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > Intent to Prototype: Web Install API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Web Ins...
- [Intent to Experiment: Web Install API](https://groups.google.com/a/chromium.org/g/blink-dev/c/KCpVX8F6yh8) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > Intent to Experiment: Web Install API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Web I...
- [\[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16259.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Extend Experiment: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Web Install API 'Lia Hiscock' via blink-dev Fri, 03 Apr 2026 11:25:40 -0700 Contact ...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Ship: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Install API 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:37:56 -0700 Contact emails \[email&#160;protect...

#### 📚 Platform Documentation & References

- [Navigator: install() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/install) *(developer.mozilla.org)*
- [MSEdgeExplainers/WebInstall/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/WebInstall/explainer.md) *(github.com)*
- [&lt;install&gt; HTML install element - HTML \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/install) *(developer.mozilla.org)*
- [WEB INSTALL API Diego González, Amanda Baker with guests](https://www.w3.org/2024/Talks/TPAC/breakouts/web-install-api.pdf) *(w3.org)*
- [Navigator - Web APIs - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Navigator) *(developer.mozilla.org)*

#### 🧪 Interactive Demos & Samples

- [Web Install API Demo](https://microsoftedge.github.io/Demos/pwa-install-api)
- [Web Install API Demo](https://kbhlee2121.github.io/pwa/web-install-manifest-url/index.html)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `navigator-install` on [wpt.fyi](https://wpt.fyi/results?q=feature:navigator-install) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`navigator-install`](https://webstatus.dev/features/navigator-install)*

- **Chrome usage:** 0% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/375))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 12 planned queries, 52 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 14 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 1 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (8 found, 1 verified) · `Standards Positions` (5 found, 5 verified) · `Engine Bug Trackers` (10 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 1 verified) · `web-features mapping` *(group "navigator-install", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "navigator-install": no stable pass rate for Chrome yet)* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 20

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

- **Momentum:** **Moderate** (+30 points since 2026-11-16; footprint 245 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The addition of the javascriptURLs option to SanitizerConfig and Sanitizer formalizes the stripping of navigation-based javascript: URLs into an explicit, developer-configurable boolean rather than an implicit side effect of safe insertion methods. The feature is enabled by default in Chrome 159, Edge 159, and Firefox 158, marking unified Blink and Gecko implementation for this specification update. While the feature represents clear standard consensus, the wider Sanitizer API group remains in Limited Availability pending full Safari adoption.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt the Sanitizer API progressively by checking for native support before calling setHTML() with explicit configuration, and retain a reliable fallback like DOMPurify for non-supporting browsers. When defining custom Sanitizer configurations or using unsafe methods, leverage javascriptURLs: false (the default) to guarantee navigation vectors like javascript: links are stripped.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed] `duplicate`
  > *Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."*

#### 📰 Ecosystem Blogs & Articles

- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Previously, stripping \`javascript:\` URLs was an implicit side effect tied to whether a developer invoked a "safe" method (like \`Element.setHTML()\`) or an "unsafe" method (like \`Element.setHTMLUnsafe()\`)
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Source:\*\* \[web.dev Blog\](https://web.dev/blog) \*\*Coverage:\*\* In the monthly platform roundup, Google's web.dev team highlighted the addition of \`javascriptURLs\` alongside ongoing refinements to the Sanitizer API (such ...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/G0z3rgQNCnY/m/avBt8aE6AAAJ) *(groups.google.com)*
  > \[Chrome Platform Status / Blink-dev Intent to Ship\](https://chromestatus.com/feature/5135041071906816) \*\*Coverage:\*\* Chromium issued an \*Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer\* targeti...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \[Microsoft Edge 159 Web Platform Release Notes\](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) \*\*Coverage:\*\* Chromium issued an \*Intent to Ship: Add javascriptURLs option to SanitizerCon...
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/5169798320357376) *(img968-dot-cr-status.appspot.com)*
  > \*\*Source:\*\* \[WHATWG HTML Repository\](https://github.com/whatwg/html/pull/12898)
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromest...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromest...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > &lt;strong&gt;When javascriptURLs is set to false, unsafe methods will remove javascript URLs from the input&lt;/strong&gt;. In Safe methods javascript URLs always be removed regardless of config.

#### 📚 Platform Documentation & References

- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158) *(developer.mozilla.org)*
- [wpt/sanitizer-api/sanitizer-javascript-url.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/sanitizer-api/sanitizer-javascript-url.html) *(github.com)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `sanitizer` on [wpt.fyi](https://wpt.fyi/results?q=feature:sanitizer) (via webstatus.dev) — stable: Chrome 84% · Edge 84% · Firefox 36% · Safari 4%; experimental: Chrome 84% · Edge 82% · Firefox 44% · Safari 4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 11 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "sanitizer", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "sanitizer": Chrome 84% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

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

- **Momentum:** **Moderate** (+30 points since 2026-11-16; footprint 120 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chrome 159 ships a targeted behavioral refinement to the Service Worker Static Routing API that rejects cancelled deduplicated network requests with a distinct TypeError string instead of generic 'Failed to fetch' errors under 'race-network-and-fetch-handler'. This change directly mirrors the legacy Service Worker Navigation Preload behavior to solve real-world telemetry noise when requests are cancelled before settling. While shipped directly via Chromium's web-compatibility process, cross-browser availability for the broader Static Routing feature set remains limited.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams adopting 'race-network-and-fetch-handler' should progressively enhance their telemetry filters by checking for this new cancellation substring alongside existing Navigation Preload cancellation strings. However, developers must avoid tying critical offline fallback control flow strictly to error message strings, keeping generic TypeError handling intact for cross-browser reliability.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5124748525830144?gate=6357574193643520) *(cr-status.appspot.com)*
  > When using the \*\*Service Worker Static Routing API\*\* with the \`race-network-and-fetch-handler\` source, Chromium initiates the network request simultaneously with invoking the Service Worker’s fetch handler If the fetch h...
- [appspot.com](https://img784-dot-cr-status.appspot.com/feature/5124748525830144/activity) *(img784-dot-cr-status.appspot.com)*
  > \*\*Scope:\*\* The error is only exposed internally within the Service Worker’s \`fetch(event.request)\` call and does not change IDL definitions or outer page APIs
- [Static routing race-network-and-fetch-handler breaks request handling after service worker boot \[351796122\] - Chromium](https://issues.chromium.org/issues/351796122) *(issues.chromium.org)*
  > \*\*Chromium Issue Tracker (Issue 351796122 & 340949948):\*\* \*Static routing race-network-and-fetch-handler breaks request handling after service worker boot\* Developers testing edge cases with \`race-network-and-fetch-handl...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "service-workers-static-routes" has no test results)*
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

- **Momentum:** **Moderate** (+20 points since 2026-11-16; footprint 320 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""WebTransport" "congestionControl" site:github.com/WebKit/standards-positions"`, `""WebTransport" "congestionControl" site:github.com/mozilla/standards-positions"`, `""WebTransport" "congestionControl""`, `""WebTransport" "congestion control" site:github.com/w3c/webtransport"`
- **Analysis:** The WebTransport congestion control feature introduces an algorithm-agnostic hint (\`"default"\`, \`"throughput"\`, or \`"low-latency"\`) allowing applications to optimize transport behavior without micromanaging low-level QUIC mechanics. Shipped by default in Chromium and Microsoft Edge 159, the feature completes a critical missing piece of the W3C WebTransport specification. Engine alignment is steadily firming up as both Mozilla and WebKit review the dedicated parameter alongside established baseline WebTransport capabilities.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt the \`congestionControl\` option immediately as progressive enhancement when instantiating \`WebTransport\`, as non-supporting browsers safely ignore the dictionary option and fall back to engine defaults. Developers should pair this hint with session metrics from \`WebTransport.getStats()\` to measure estimated send rates and latency profiles across heterogeneous real-world network conditions.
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

- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \*\*\`"throughput"\`\*\*: Favors maximizing data volume sent over time, tolerating larger sending buffers and higher queuing delay \*\*\`"default"\`\*\*: Defers to the browser engine’s standard congestion control heuristics
- [chromestatus.com](https://chromestatus.com/feature/5180947573112832/activity) *(chromestatus.com)*
  > \*\*Key Details\*\*: Chromium added this feature under the additive web platform initiative The release notes also outline DevTools/NetLog integration for inspecting the underlying effective QUIC congestion algorithm
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \*\*Reference\*\*: Tech blogs covering modern transport stacks (such as \*Trade Assistance: WebTransport Grows Up\* and \*Egnworks: WebTransport Explained\*) \*\*Maturation of HTTP/3 Web APIs\*\*: These articles place \`congestionCon...
- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we up...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm conce...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we up...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm conce...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17790.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 15:08...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17847.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 22 Oct 2026 13:45...

#### 📚 Platform Documentation & References

- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport: congestionControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/congestionControl) *(developer.mozilla.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/webtransport/issues/365) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/getStats) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 2 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (9 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="6427766428925952-webtransport-draining"></a>
### [WebTransport draining](https://chromestatus.com/feature/6427766428925952)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6427766428925952](https://chromestatus.com/feature/6427766428925952) · [chromestatuslite.com/feature/6427766428925952](https://chromestatuslite.com/feature/6427766428925952)
- **Specification:** [https://w3c.github.io/webtransport/#dom-webtransport-draining](https://w3c.github.io/webtransport/#dom-webtransport-draining)
- **Chromium Bug:** [https://issues.chromium.org/issues/564353368](https://issues.chromium.org/issues/564353368)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

WebTransport.draining is a promise that resolves when the server indicates that the WebTransport session will be gracefully retired. Applications can use this signal to establish a replacement session while existing streams and the current session remain usable.

> **Motivation:** A WebTransport server may need to retire a session for maintenance, load balancing, deployment, or connection-lifetime management. Without a draining signal, an application learns about this only when the session closes, which can cause an avoidable interruption while a replacement connection is established. The draining promise gives the applicati...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+20 points since 2026-11-16; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""WebTransport draining" chromestatus OR w3c"`, `""WebTransport" draining OR "webtransport.draining""`
- **Analysis:** WebTransport.draining resolves a long-standing operational hurdle for real-time web applications by providing a client promise that fulfills when a server signals graceful retirement via HTTP/3 DRAIN\_WEBTRANSPORT\_SESSION capsules or GOAWAY frames. Shipping enabled by default in Chromium and Microsoft Edge 158, the API enables seamless zero-downtime session handovers without prematurely severing active streams or datagram traffic. Multi-engine alignment is strong, with Mozilla actively landing neqo-backed implementation fixes in Gecko and WebKit maintaining an officially supportive posture toward the WebTransport standard.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining WebTransport services should feature-detect the property using \`'draining' in transport\` and attach a handler to preemptively initiate new session handshakes and stop creating new streams while existing ones finish. Applications should continue maintaining resilient fallback handling on \`transport.closed\` to support older clients and browsers where draining signals are not yet exposed.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2007162: neqo support for Draining for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2007162) `[NEW]`
- **Mozilla (Gecko):** [Bug #2060688: New wpt failures in /webtransport/ \[draining.https.any.sharedworker.html, draining.https.any.worker.html, draining.https.any.serviceworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2060688) `[NEW]`
- **Mozilla (Gecko):** [Bug #2093521: Update WebTransport draining WPT expectations now that neqo handles WT\_DRAIN\_SESSION](https://bugzilla.mozilla.org/show_bug.cgi?id=2093521) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/6427766428925952?gate=4865096399585280) *(img480-dot-cr-status.appspot.com)*
  > In HTTP/3 and WebTransport architectures, servers periodically need to shut down or rotate connections for rolling deployments, load balancing, or routine infrastructure maintenance Before this feature, a client only lea...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/033691e2ca005b97e379e9b43c425be1bf7fda8c) *(chromium.googlesource.com)*
  > \*\*Zero-Downtime Rollover:\*\* When the promise fulfills (triggered by an HTTP/3 \`DRAIN\_WEBTRANSPORT\_SESSION\` capsule or a \`GOAWAY\` frame), existing streams and in-flight datagrams remain functional \*\*Source:\*\* \[Chrome Plat...
- [googleusercontent.com](https://doc-21lg-2500-issuetracker.googleusercontent.com/issues/567785962) *(doc-21lg-2500-issuetracker.googleusercontent.com)*
  > \*\*DevTools & Observability:\*\* Discussions across the Chromium issue tracker and Chrome DevTools Protocol (CDP) have pushed to expose the draining state directly within the DevTools Network panel, allowing developers to v...
- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., C...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., C...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20...

#### 📚 Platform Documentation & References

- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport: draining property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/draining) *(developer.mozilla.org)*
- [WebTransport.draining docs by hamishwillee · Pull Request #45306 · mdn/content · GitHub](https://github.com/mdn/content/pull/45306) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (4 found, 3 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="6208452397498368-source-specific-multicast-for-direct-sockets-api"></a>
### [Source Specific Multicast for Direct Sockets API](https://chromestatus.com/feature/6208452397498368)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6208452397498368](https://chromestatus.com/feature/6208452397498368) · [chromestatuslite.com/feature/6208452397498368](https://chromestatuslite.com/feature/6208452397498368)
- **Specification:** [https://wicg.github.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress](https://wicg.github.io/direct-sockets/#dom-multicastgroupoptions-sourceaddress)
- **Chromium Bug:** [https://issues.chromium.org/issues/461262401](https://issues.chromium.org/issues/461262401)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Adds Source-Specific Multicast (SSM) support to the Direct Sockets API, allowing Isolated Web Apps to optionally specify a source address when joining multicast groups to receive UDP packets only from that source. Without a source address, joinGroup() uses Any-Source Multicast (ASM), which receives packets from any source sending to the group. SSM is essential to using multicast outside of private networks, simplifying packet routing, and filtering traffic at the network level by source address, which mitigates spoofing and denial-of-service attacks.

> **Motivation:** RFC 8815 deprecates ASM for inter-domain use due to security vulnerabilities and operational complexity.  Without SSM support, developers building multicast applications in Isolated Web Apps face several problems:  Limited deployment scenarios: Applications are restricted to controlled private networks where all sources are trusted, preventing use ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+20 points since 2026-11-16; footprint 195 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Shipped in Chrome 158, Source-Specific Multicast (SSM) extends the Direct Sockets UDP API by adding a sourceAddress parameter to multicast group joins in Isolated Web Apps (IWAs). This brings Chromium's socket implementation into compliance with RFC 8815 by replacing vulnerable Any-Source Multicast (ASM) with network-layer filtered multicast, unlocking secure inter-domain media distribution and IoT telemetry. However, it remains entirely confined to Chromium's privileged Isolated Web App architecture with zero adoption across rival browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building enterprise, kiosk, or specialized internal tools inside Isolated Web Apps should adopt the sourceAddress option to harden multicast intake against spoofing and reduce CPU processing overhead. For general-audience web deployments, developers must treat this as a non-portable proprietary extension and maintain unicast fallbacks using WebTransport, WebRTC, or standard HTTP streaming.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/461262401) *(issuetracker.google.com)*
  > While Chrome 144 initially introduced basic multicast support via \*\*Any-Source Multicast (ASM)\*\*, ASM receives traffic from any source sending to a multicast group This feature extends \`multicastController.joinGroup()\` t...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/9_85J-eehT8) *(groups.google.com)*
  > \*\*Feature Entry:\*\* \*Source Specific Multicast for Direct Sockets API\* (ChromeStatus Feature \`#6208452397498368\` and Chromium Issue \`#461262401\`)
- [blockcast.network](https://blockcast.network/multicast-to-the-edge.html) *(blockcast.network)*
  > \*\*Milestones:\*\* Dev Trial launched in \*\*Chrome 152\*\*, with official rollout targeted/shipped in \*\*Chrome 158\*\* \*"Multicast to the Browser Across the Open Internet"\* (Blockcast Engineering)
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 202...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, ...

#### 🔗 Inbound Citations & Reverse Links

- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 202...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, ...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Ch...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Source Specific Multicast for Direct Sockets API Demo](https://blockcast.network/live)
- [Source Specific Multicast for Direct Sockets API Demo](https://chromewebstore.google.com/detail/multicast-gateway-beacon/djikmiecejmojgcglkfmihhkfgekjlaj)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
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

- **Momentum:** **Moderate** (+10 points since 2026-11-16; footprint 190 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""setMicrophoneActive" site:github.com/WebKit/WebKit"`, `""setMicrophoneActive" "setCameraActive" Promise media session"`
- **Analysis:** This update aligns Chromium (shipped in Chrome and Microsoft Edge 159) with the W3C Media Session specification by changing the return type of navigator.mediaSession.setMicrophoneActive() and setCameraActive() from void to Promise&lt;undefined&gt;. The transition standardizes asynchronous capture-state handling, allows user agents to enforce capture pause policies asynchronously, and brings Chromium into parity with WebKit while fixing W3C Web Platform Test IDL harness test suites. Engine consensus is completely harmonious across all major vendors, reinforcing the maturity of WebRTC video conferencing controls on the web.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building video conferencing or audio-streaming applications should adopt async/await or attach rejection handlers when invoking setMicrophoneActive() and setCameraActive() to catch InvalidStateError exceptions from inactive documents \[bb82195796cae46e\]. To maintain backwards compatibility with legacy browsers that return undefined, wrap calls using Promise.resolve(navigator.mediaSession.setMicrophoneActive(...)).
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed] `venue: W3C`, `position: positive`, `topic: API`, `team: Media`
  > *Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5188639100370944/activity) *(chromestatus.com)*
  > \*\*Change:\*\* \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` have updated their WebIDL return type from \`undefined\` (\`void\`) to \`Promise&lt;undefined&gt;\` In a fully active document...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Source:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/576328036) / Chrome 159 Release Notes \*\*Key Takeaway:\*\* Chrome formally shipped the WebIDL alignment in Chrome 159
- [appspot.com](https://cr-status.appspot.com) *(cr-status.appspot.com)*
  > \*\*Key Takeaway:\*\* Chrome formally shipped the WebIDL alignment in Chrome 159
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefine...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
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
- [Re: \[mediacapture-main\] Avoid circular definition of muted. (#982) from guidou via GitHub on 2024-01-30 (public-webrtc-logs@w3.org from January 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Jan/0269.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/mediasession/pull/312`)*
  > &gt; &gt; See \[w3c/mediasession#312\](https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/mediasession/pull/312&lt;/strong&gt;), \[w3c/mediasession#307\](https://github.com/w3c/mediasession/issues/307)…

#### 📚 Platform Documentation & References

- [Media Session](https://www.w3.org/TR/mediasession) *(w3.org)*
- [github.com](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/Modules/mediasession/MediaSession.idl) *(github.com)*
- [github.com](https://github.com/w3c/mediasession/issues/307) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setCameraActive) *(developer.mozilla.org)*
- [Re: \[mediacapture-main\] Avoid circular definition of muted. (#982) from guidou via GitHub on 2024-01-30 (public-webrtc-logs@w3.org from January 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Jan/0269.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Demo](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setMicrophoneActive)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- **Chrome usage:** 0.031% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (36 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "media-session", shared with 11 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-session": Chrome 66.7% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

---

<a id="6471593202155520-global-privacy-control-in-chrome"></a>
### [Global Privacy Control in Chrome](https://chromestatus.com/feature/6471593202155520)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6471593202155520](https://chromestatus.com/feature/6471593202155520) · [chromestatuslite.com/feature/6471593202155520](https://chromestatuslite.com/feature/6471593202155520)
- **Specification:** [https://www.w3.org/TR/gpc](https://www.w3.org/TR/gpc)
- **Chromium Bug:** [https://crbug.com/40745270](https://crbug.com/40745270)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/gpc) (Chrome: `159`, Firefox: `120`, Safari: `—`) · *group-level data: web-features [`gpc`](https://webstatus.dev/features/gpc)*

#### 📝 Overview

Starting in Chrome 157, eligible users now have a new privacy setting in Chrome to send an opt-out request to websites regarding the use of their data. When the setting is enabled by a user, Chrome appends the  Sec-GPC: 1  HTTP header to outgoing network requests and sets the  navigator.globalPrivacyControl = true  to client-side scripts. This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

> **Motivation:** This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 703 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Safari Global Privacy Control support issue"`, `"Global Privacy Control Chrome navigator globalPrivacyControl"`, `"WebKit standards position Global Privacy Control"`
- **Analysis:** Global Privacy Control (GPC) has shifted from a niche feature in privacy-centric browsers into a major cross-engine standard, propelled by legal mandates such as California's Opt Me Out Act. With Chrome rolling out native opt-out preference settings alongside Firefox's long-standing support and Safari's integration in iOS and macOS 27.3, the platform has achieved practical baseline alignment across all major engines. The specification cleanly pairs the server-bound \`Sec-GPC: 1\` request header with the client-facing \`navigator.globalPrivacyControl\` DOM property.

**Key Recommendations & Takeaways:**
- Actionable Advice: Evaluate incoming \`Sec-GPC: 1\` headers at the edge or server to suppress advertising scripts before initial document delivery, and query \`navigator.globalPrivacyControl === true\` within tag managers and consent management platforms. Be careful to treat \`undefined\` as unexpressed rather than an affirmative opt-in to prevent misinterpreting default user states.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "PR was #868..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Global Privacy Control Appears in Latest Chrome Canary Build" (2 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **18 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Global Privacy Control Appears in Latest Chrome Canary Build](https://news.ycombinator.com/item?id=49272223) — *Hacker News (2 pts, 0 comments)*

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Global Privacy Control (GPC)](https://github.com/mozilla/standards-positions/issues/867) [closed] `venue: W3C`, `position: positive`
  > *Latest discussion from @zcorpan: "PR was #868..."*

#### 📰 Ecosystem Blogs & Articles

- [Global Privacy Control Appears in Latest Chrome Canary Build](https://webiterate.dev/global-privacy-control-chrome-56) *(webiterate.dev · 2026-08-12T13:37:09Z)*
- [cookie-compliance.co](https://cookie-compliance.co/guides/global-privacy-control) *(cookie-compliance.co)*
  > Global Privacy Control (GPC) enables users to communicate a persistent, universal opt-out preference regarding the sale, sharing, and use of their personal data for targeted advertising \*\*Read early at the edge/server:\*\*...
- [trustsuperset.com](https://www.trustsuperset.com/post/what-is-global-privacy-control-gpc) *(trustsuperset.com)*
  > Global Privacy Control (GPC) enables users to communicate a persistent, universal opt-out preference regarding the sale, sharing, and use of their personal data for targeted advertising \*\*Cross-Context / Account Syncing:...
- [google.com](https://support.google.com/chrome/answer/18797212?hl=En&co=GENIE.Platform%3DiOS) *(support.google.com)*
  > Native support in Google Chrome—surfaced as an \*\*"opt-out request"\*\* setting rolling out in eligible jurisdictions—means Chrome natively handles the two prongs of the W3C Global Privacy Control specification \*\*Article:\*\*...
- [Sec-GPC - Expert Guide to HTTP headers](https://http.dev/sec-gpc) *(http.dev)*
  > Native support in Google Chrome—surfaced as an \*\*"opt-out request"\*\* setting rolling out in eligible jurisdictions—means Chrome natively handles the two prongs of the W3C Global Privacy Control specification \*\*HTTP Reque...
- [github.io](https://w3c.github.io/gpc/explainer.html) *(w3c.github.io)*
  > \*\*HTTP Request Header:\*\* Automatically appends \`Sec-GPC: 1\` to outgoing network requests \*\*DOM API Property:\*\* Exposes \`navigator.globalPrivacyControl = true\` to client-side JavaScript

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Global Privacy Control Chromestatus Thu, 03 Dec 2026 13:24:53 -0800 Contact emails \[email&#160;protecte...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18116.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control Torne (Richard Coles) Fri, 04 Dec 2026 17:47:50 -0800 On Thu, 3 Dec 2026...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18115.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control 'Ari Chivukula' via blink-dev Fri, 04 Dec 2026 07:54:17 -0800 Updated la...
- [Proposal of web facing feature about Sec-GPC implementation](https://groups.google.com/a/chromium.org/g/blink-dev/c/7jlJJRRZjfk/m/_xZf0klHAAAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/gpc/blob/main/explainer&lt;/strong&gt;.md · Hello, I would be happy to pick up the implementation of Sec-GPC. Can I continue in this thread or should I start a new one?
- [Intent to Prototype: Global Privacy Control](https://groups.google.com/a/chromium.org/g/blink-dev/c/ztV1otnl_NQ/m/rvvLFkrdBQAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Intent to Prototype: Global Privacy Control Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: ...

#### 📚 Platform Documentation & References

- [Navigator: globalPrivacyControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/globalPrivacyControl) *(developer.mozilla.org)*
- [Sec-GPC header - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-GPC) *(developer.mozilla.org)*
- [Implications of Global Privacy Control - MDN Web Docs](https://developer.mozilla.org/en-US/blog/global-privacy-control) *(developer.mozilla.org)*
- [GitHub - w3c/gpc: Global Privacy Control Specification · GitHub](https://github.com/w3c/gpc) *(github.com)*
- [Global Privacy Control 2026-09-26 2026-12-26 · Issue #157 · w3c/security-request · GitHub](https://github.com/w3c/security-request/issues/157) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Global Privacy Control in Chrome Demo](https://globalprivacycontrol.org)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `gpc` on [wpt.fyi](https://wpt.fyi/results?q=feature:gpc) (via webstatus.dev) — stable: Chrome 100% · Edge 0% · Firefox 100% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 0%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (74 found across 12 planned queries, 53 verified) · `Google Search Grounding (gemini-3.8-flash)` (22 found, 16 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (3 found, 1 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "gpc", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "gpc": Chrome 100% passing (stable))* · `Sources cited by the AI synthesis` (10 found, 8 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 440 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** The Prompt API Sampling Mode replaces erratic raw numerical parameters like temperature and top-K with seven standardized semantic presets (ranging from 'most-predictable' to 'most-creative') to tune on-device language models. While Chromium advances the feature into default availability for Chrome 160 with backing from Microsoft Edge, it remains a single-engine experiment on the broader web. Overall consensus is deeply divided, as major non-Chromium browser vendors remain opposed to built-in prompt surfaces due to unresolved cross-engine interoperability and portability issues.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat the built-in Prompt API strictly as an optional progressive enhancement, guarding all invocations behind feature and availability checks while maintaining cloud-based API or WebGPU/WASM fallbacks. Web teams migrating existing Chrome trial code should drop deprecated raw hyperparameter knobs like temperature and adopt semantic presets like 'most-predictable' for deterministic workloads.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."
- Standards Activity (Mozilla): Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **14 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [ML Prompt API](https://github.com/WebKit/standards-positions/issues/495) [closed] `position: oppose`, `topic: artificial intelligence (AI)`, `concerns: interoperability`, `concerns: privacy`, `topic: web apis`, `venue: WICG`, `concerns: portability`, `from: Google`
  > *Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."*
- **Mozilla:** [Prompt API](https://github.com/mozilla/standards-positions/issues/1213) [closed] `venue: W3C CG`, `position: negative`, `concerns: interoperability`, `topic: API`
  > *Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."*
- **W3C TAG:** [Other Spec Review: Prompt API Sampling Mode](https://github.com/w3ctag/design-reviews/issues/1308) [open] `Review type: later review`, `Meeting: Atlantic`
  > *Latest discussion from @isaacahouma: "Hi @toreini and @jyasskin, thanks for picking up this review!  Quick timeline note: we are targeting Chrome M160, which branches on Monday, November 3..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/VPTW2uuRKx4) *(groups.google.com)*
  > The \*\*Prompt API Sampling Mode\*\* (\`LanguageModelSamplingMode\`) is a standard enhancement to the Web Platform’s Built-in Prompt API \*\*Source:\*\* Chromium Blink-dev (\*Intent to Ship: Prompt API Sampling Mode\*) & W3C TAG Rev...
- [etiennenoel.com](https://ai.etiennenoel.com/prompt-api) *(ai.etiennenoel.com)*
  > The \*\*Prompt API Sampling Mode\*\* (\`LanguageModelSamplingMode\`) is a standard enhancement to the Web Platform’s Built-in Prompt API Numerical options (\`topK\`, \`temperature\`) and \`LanguageModel.params()\` are formally restr...
- [exploractical.com](https://exploractical.com/blog/2026/token-kettle) *(exploractical.com)*
  > Rather than exposing model-specific numerical knobs like \`temperature\` and \`topK\`, which behave inconsistently across diverse client hardware and model architectures, the API introduces \*\*seven semantic presets\*\* \*\*The "...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/fd8bd3fe8b1a3b469bf72414702aabd056e2c691) *(chromium.googlesource.com)*
  > The underlying user agent maps these descriptive presets to optimal sampling parameters for whatever local model is running (e.g., Gemini Nano in Chromium)
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > \*\*Article:\*\* \*The Prompt API \| AI in Chrome\* Numerical options (\`topK\`, \`temperature\`) and \`LanguageModel.params()\` are formally restricted and deprecated outside of Chrome Extensions
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/CcmbK3X2bZQ/m/dVY-wkS4DAAJ) *(groups.google.com)*
  > \*\*Key Details:\*\* Google championed this change following W3C Technical Architecture Group (TAG) review guidance concerning "Interoperable model parameters

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Cont...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 ...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18075.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Daniel Bratell Wed, 25 Nov 2026 07:51:12 -...

#### 📚 Platform Documentation & References

- [Other Spec Review: Prompt API Sampling Mode · Issue #1308 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1308) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Prompt_API) *(developer.mozilla.org)*
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*
- [Update spec algorithms to include samplingMode by isaacahouma · Pull Request #218 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/218) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Prompt API Sampling Mode Demo](https://isaacahouma.github.io/prompt-api-sampling-presets)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `languagemodel` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagemodel) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.000002% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/420))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/1213)) · concerns: `interoperability`
- **WebKit:** oppose ([standards position](https://github.com/WebKit/standards-positions/issues/495)) · concerns: `interoperability`, `privacy`, `portability`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 29 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (6 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "languagemodel", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagemodel": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 11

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 405 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Translator API on Android brings client-side, on-device translation to mobile Chromium browsers starting in Chrome 161, building on desktop support and pairing with the mobile Language Detector API. While developers welcome zero-latency, privacy-preserving translation for ephemeral text like chat without cloud API costs, the standard remains effectively Chromium-only. Cross-engine consensus is split, as Mozilla has adopted a negative posture and WebKit has not committed to implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Implement the API strictly as a progressive enhancement by checking for \`'Translator' in self\` and monitoring readiness using \`Translator.availability()\`. Because mobile availability excludes Firefox, Safari, and Android WebView, teams must preserve robust cloud-based translation fallbacks and handle download states gracefully.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **33 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open] `venue: WICG`, `from: Google`
  > *Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."*
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed] `position: negative`
  > *Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0/m/9E0mExkDCgAJ) *(groups.google.com)*
  > It allows web applications to run client-side text translation using lightweight, on-device neural language models without relaying page content to external cloud endpoints Additionally, Android WebView and Android Autom...
- [TranslatorAPIAllowed: Allow Translator API \| Chrome Enterprise](https://chromeenterprise.google/policies/translator-api-allowed) *(chromeenterprise.google)*
  > To safeguard enterprise environments and managed devices, the \[\`TranslatorAPIAllowed\`\](https://chromeenterprise.google/policies/translator-api-allowed/) enterprise policy disables the API and prevents background language...
- [Translator  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/translator) *(developer.chrome.com)*
  > Explains the top-level API interface (\`self.Translator\`) and the migration away from the deprecated \`window.ai.translator\` namespace
- [Client-side translation with AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/translate-on-device) *(developer.chrome.com)*
  > Outlines primary user experiences, such as bidirectional live customer support chat, where text is translated locally before ever leaving the user’s device
- [freecodecamp.org](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > Tracks specification and browser compatibility tables, noting desktop Chrome/Edge support alongside \*\*Chrome for Android (Chrome 161+)\*\* \*\*Source:\*\* \*freeCodeCamp\*
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com)*
  > \*\*Privacy and Cost Benefits:\*\* The web community on forums like Hacker News and tech blogs has praised the shift toward on-device inference \*\*Storage and Memory Footprint Concerns:\*\* A recurring theme in community discus...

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

- [2026 \| Activity \| Web Machine Learning \| Community Groups \| Discover W3C groups \| W3C](https://www.w3.org/groups/cg/webmachinelearning/activity/2026) *(w3.org)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [Translator - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator) *(developer.mozilla.org)*
- [Using the Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs/Using) *(developer.mozilla.org)*

#### 🧪 Interactive Demos & Samples

- [Translator API on Android Demo](https://chrome.dev/web-ai-demos/translation-language-detection-api-playground)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `translator` on [wpt.fyi](https://wpt.fyi/results?q=feature:translator) (via webstatus.dev) — stable: Chrome 66.7% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 66.7% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`translator`](https://webstatus.dev/features/translator)*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/426))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (71 found across 12 planned queries, 31 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (16 found, 0 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "translator", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "translator": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 10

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 335 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"CSS random item function site developer mozilla org OR site chromestatus com"`, `"CSS random item function random item css values 5"`
- **Analysis:** The CSS \`random-item()\` function expands native browser generative capabilities by allowing selection from discrete, non-numeric lists of arguments—such as keywords, colors, or font families—reusing the caching and scoping infrastructure established by \`random()\`. Standardized in CSS Values and Units Module Level 5, the feature builds on top of recently shipped numeric randomness to fill a key design-system capability gap. Chromium has introduced experimental support behind the \`CSSRandomItemFunction\` flag, while Firefox Gecko and WebKit Safari have assigned implementation tracking bugs.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should experiment with \`random-item()\` behind feature flags in Chromium to prototype dynamic design features, but avoid shipping it as a required component in production today. Leverage progressive enhancement strategies \`@supports\` or build-time fallbacks until cross-browser implementation matures into stable releases.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **22 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2072591: Implement CSS random-item() function](https://bugzilla.mozilla.org/show_bug.cgi?id=2072591) `[ASSIGNED]`
- **Mozilla (Gecko):** [Bug #2101328: \[wpt-sync\] Sync PR 66118 - Implement CSS random-item() function](https://bugzilla.mozilla.org/show_bug.cgi?id=2101328) `[NEW]`
- **WebKit (Safari):** [Bug #317312: Implement support for random-item()](https://bugs.webkit.org/show_bug.cgi?id=317312) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5168050646155264) *(img896-dot-cr-status.appspot.com)*
  > The \*\*\`random-item()\`\*\* function is an arbitrary-substitution CSS function defined in the \*\*CSS Values and Units Module Level 5\*\* specification In Chromium, the feature is introduced behind the experimental runtime flag ...
- [erikrunyon.com](https://erikrunyon.com/2025/10/css-random) *(erikrunyon.com)*
  > While the numeric \`random()\` function generates values across a continuous or stepped range (e.g., \`random(10px, 100px, 10px)\`), \`random-item()\` allows developers to choose one value at random from a discrete list of arg...
- [chromestatus.com](https://chromestatus.com/feature/5324559251275776) *(chromestatus.com)*
  > It leverages the existing base-value infrastructure and caching options created for \`random()\`, such as \`&lt;random-key&gt;\` identifiers and \`element-scoped\` controls to govern value synchronization across elements and propert...
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| CSS-Tricks](https://css-tricks.com/css-random-function-polyfill) *(css-tricks.com)*
  > Discussed generative UI, controlled unpredictability, and the demand for picking items from arrays in pure CSS Authors previously had to mock \`random-item()\` by pairing \`random()\` numeric steps with custom CSS property i...
- [Experimenting with the new pure CSS random() function \| Polypane](https://polypane.app/blog/experimenting-with-the-new-pure-css-random-function) *(polypane.app)*
  > Explored generative CSS design, scoping random values per-element with \`element-scoped\`, and detailed why developers frequently run into walls with purely numeric \`random()\` Valkhof demonstrated simulated random choices ...
- [swrice.com](https://swrice.com/css-random-function) *(swrice.com)*
  > Both articles reviewed native CSS randomness, noting that while numeric \`random()\` landed in stable browser builds, \`random-item()\` was the missing piece developers were waiting for to avoid convoluted combinations of \`r...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5168050646155264`)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40...

#### 📚 Platform Documentation & References

- [CSS Values and Units Module Level 5](https://www.w3.org/TR/css-values-5) *(w3.org)*
- [random-item() CSS function - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-item) *(developer.mozilla.org)*
- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/14079) *(github.com)*
- [Weekly hardening 2026-11-29: random-item() reference + 5 MDN-shape upgrades by PaulKinlan · Pull Request #26 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/26) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Implement CSS random-item() function Demo](https://static.januschka.com/i-537461414)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (3 found, 3 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (7 found, 5 verified)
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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 310 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""362282752" "XML" mime type"`, `""PerformanceResourceTiming.contentType" "application/xml" "+xml""`, `""Spec-compliant XML MIME type detection" OR "IsXMLMimeType" chromestatus"`, `""IsXMLMimeType" chromium "mimesniff""`
- **Analysis:** Chromium is aligning its XML classification with the WHATWG MIME Sniffing Standard by treating all valid MIME types ending in '+xml' as XML across Blink and Android WebView, rather than restricting generic matching to 'application/\*' types. This change primarily impacts Resource Timing, where 'PerformanceResourceTiming.contentType' now minimizes non-application XML types like 'text/example+xml' to 'application/xml'. Cross-engine consensus supports the overarching specification, establishing this update as a low-friction standards-conformance cleanup rather than a novel API.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit Real User Monitoring dashboards, analytics parsers, and custom client logic that branch on raw MIME types to ensure they expect 'application/xml' for custom '+xml' payloads. Enterprise administrators testing intranet applications can evaluate behavior using the experimental 'SpecCompliantXmlMimeTypes' flag prior to full rollouts.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed] `position: support`, `topic: performance`, `concerns: privacy`, `venue: WHATWG Fetch Workstream`, `from: Google`
  > *Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."*
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed] `position: positive`
  > *Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > \*\*"Spec-compliant XML MIME type detection"\*\* aligns Chromium's XML MIME type classification with the \[WHATWG MIME Sniffing Standard\](https://mimesniff.spec.whatwg.org/#xml-mime-type) and \[RFC 7303\](https://www.rfc-editor...
- [appspot.com](https://cr-status.appspot.com/feature/5092584283308032?gate=6431044604657664) *(cr-status.appspot.com)*
  > \*\*"Spec-compliant XML MIME type detection"\*\* aligns Chromium's XML MIME type classification with the \[WHATWG MIME Sniffing Standard\](https://mimesniff.spec.whatwg.org/#xml-mime-type) and \[RFC 7303\](https://www.rfc-editor...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a922400.e8a51b51.6abb3.033c.GAE%40google.com) *(groups.google.com)*
  > Previously, Chromium’s internal helper (\`blink::IsXMLMimeType\`) only matched generic \`+xml\` suffixes on \`application/\*\` MIME types \*\*Overview:\*\* The Intent to Prototype and Intent to Ship threads outline the motivation b...
- [chromestatus.com](https://chromestatus.com/feature/5092584283308032/activity) *(chromestatus.com)*
  > \*\*Enterprise & RUM Monitoring\*\*: Real User Monitoring (RUM) dashboards and enterprise web apps that branch on specific \`contentType\` strings (like \`text/example+xml\`) will now see \`"application/xml"\` \*\*Analytics and RUM ...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > The enterprise-facing notices explicitly advise systems administrators and enterprise app developers to audit internal tools \*\*Key Takeaway:\*\* Enterprise applications that rely on custom or legacy non-application XML typ...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*Overview:\*\* The Intent to Prototype and Intent to Ship threads outline the motivation behind Chromium issue \*\*crbug.com/362282752\*\* (\*"XML and JSON mime type matching should be broader"\*)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57...
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com · 2026-09-26T04:31:52)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or ...
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You ...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: &lt;strong&gt;https://chromestatus.com/feature/5092584283308032&lt;/strong&gt; · See Commits and Changes for more details.

#### 📚 Platform Documentation & References

- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)*
- [Weekly hardening: v158 coverage (WebTransport stream hints, XML MIME detection) + auto-research passes by PaulKinlan · Pull Request #22 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/22) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 11 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 8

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 310 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"web bluetooth maxWriteWithoutResponseSize mozilla standards positions"`, `"Web Bluetooth BluetoothRemoteGATTServer maxWriteWithoutResponseSize"`
- **Analysis:** The BluetoothRemoteGATTServer.maxWriteWithoutResponseSize property and its companion event dynamically expose negotiated ATT MTU write limits, solving a long-standing Web Bluetooth bottleneck where apps were forced into 20-byte chunking. Chromium is shipping this feature alongside upgrading the GATT server to an EventTarget, but the capability remains confined exclusively to Chromium-based browsers. Engine consensus is nonexistent as Mozilla and Apple continue their broad opposition to Web Bluetooth on privacy and device security grounds.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should adopt this API via feature detection and progressive enhancement, listening for the change event and using the dynamic payload size when available while maintaining a 20-byte chunking fallback for older Chrome versions or alternate environments. Teams targeting multi-engine web experiences must continue to treat Web Bluetooth as an optional enhancement or rely on native wrappers outside Chromium.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](https://github.com/mozilla/standards-positions/issues/1473) [open] `venue: W3C CG`, `topic: API`

#### 📰 Ecosystem Blogs & Articles

- [januschka.com](https://www.januschka.com/chromium-webbluetooth-mtu.html) *(januschka.com)*
  > Subtracting the 3-byte ATT header leaves an effective maximum payload of \*\*20 bytes\*\* for unacknowledged writes (\`writeValueWithoutResponse()\`) While modern BLE stacks negotiate larger ATT MTUs behind the scenes (often u...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/ssx-gmg5l3c/m/IxPDhdrIDwAJ) *(groups.google.com)*
  > As a result, developers were forced to hard-code conservative 20-byte chunking or risk unpredictable write errors and silent truncation across OS platforms (notably Windows and Android) Discusses the complexity of normal...
- [chromestatus.com](https://chromestatus.com/feature/5138797158334464) *(chromestatus.com)*
  > \*\*Prerequisite Feature:\*\* To support the \`maxwritewithoutresponsesizechanged\` event, \`BluetoothRemoteGATTServer\` has been updated to inherit from \`EventTarget\` (tracked separately under Chrome Status feature 513879715833...
- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWri...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17805.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutR...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWri...
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com · 2026-10-09T21:14:08)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > …spec conventions wrong anywhere. Thanks! See &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; -- Sent via github-notify-ml as configured in…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/whatwg/bluetooth/issues/383) *(github.com)*
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com)*
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)*
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Helmut Januschka via GitHub on 2026-06-19 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0014.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Demo](https://static.januschka.com/i-40265040)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000004% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (34 found across 13 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 300 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** CSSPseudoElement.selectorText is an incremental extension to the CSS Pseudo-Elements Level 4 specification that returns the complete selector string for a pseudo-element, preserving arguments for functional pseudo-elements like View Transitions and scroll markers. Driven primarily by Chromium for its Chrome 160 release, the property resolves a key limitation of CSSPseudoElement.type, which only exposes base identifiers. However, cross-browser consensus is still forming, with formal multi-engine interoperability and standard serialization definitions still under active discussion.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should treat CSSPseudoElement.selectorText as a progressive enhancement, testing for property existence on CSSPseudoElement instances before reading it. Applications requiring cross-browser reliability should maintain fallback heuristics or avoid direct dependency on argument serialization until standards definitions are clarified across all engines.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."*
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open] 

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5071155760332800?gate=6118463369248768) *(cr-status.appspot.com)*
  > Previously, the interface only exposed properties such as \`.type\`, which returns only the base identifier (for instance, \`"::view-transition-group"\`) However, modern pseudo-elements—most notably View Transitions (\`::view...
- [chromium.org](https://issues.chromium.org/issues/579394085/dupes) *(issues.chromium.org)*
  > However, modern pseudo-elements—most notably View Transitions (\`::view-transition-group(header)\`, \`::view-transition-image-pair(main)\`) and scroll indicators/buttons (\`::scroll-button(...)\`)—rely heavily on functional ar...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/f40JmhUk6Eo) *(groups.google.com)*
  > \*\*Intent to Ship (blink-dev)\*\*: Authored by Google engineer Vladimir Levin (\`vmpstr\`), the "Intent to Ship: CSSPseudoElement.selectorText" was submitted following the earlier Intent to Prototype \*\*Primary Motivation\*\*: T...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6abd6c0e.b816ca50.7065.0542.GAE%40google.com) *(groups.google.com)*
  > \*\*Intent to Ship (blink-dev)\*\*: Authored by Google engineer Vladimir Levin (\`vmpstr\`), the "Intent to Ship: CSSPseudoElement.selectorText" was submitted following the earlier Intent to Prototype
- [caniuse.com](https://caniuse.com/mdn-api_csspseudoelement_selectortext) *(caniuse.com)*
  > Compatibility matrices reflect experimental status in Chromium behind flags prior to general availability
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact ema...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Dani...

#### 📚 Platform Documentation & References

- [w3.org](https://www.w3.org/groups/wg/css/activity) *(w3.org)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #744 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/744) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement) *(developer.mozilla.org)*
- [CSSPseudoElement: Implement selectorText by chromium-wpt-export-bot · Pull Request #63158 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63158) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (56 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 250 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""digital credentials api" protocol filtering OpenID4VP"`, `""Digital Credentials API" "protocol" w3c fedid"`, `""w3c-fedid/digital-credentials" issue 396"`
- **Analysis:** The Digital Credentials API is shifting away from its original role as an opaque transport for arbitrary data pipelines to normatively restricting requests to vetted exchange protocols such as OpenID4VP and ISO 18013-7 (org-iso-mdoc). Following a late 2025 resolution by the W3C Federated Identity Working Group, Chromium deprecated unspecified protocols in Chrome 151, with complete removal slated for Chrome 161. This tightening resolves long-standing privacy and security ambiguities by ensuring user agents can inspect request structure, validate origins, and render trustworthy consent dialogs.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit all \`navigator.credentials.get()\` and \`navigator.credentials.create()\` invocations to ensure they explicitly specify vetted protocol strings like \`openid4vp-v1-signed\`, \`openid4vp-v1-unsigned\`, or \`org-iso-mdoc\`. Check DevTools for deprecation warnings ahead of the Chrome 161 milestone and follow the latest OpenID4VP Draft specifications to prevent broken wallet interactions.
- Marked for deprecation in Chrome 161. Audit codebases and migrate to modern standard alternatives.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *In developer trial (Behind a flag)* to *Deprecated*
- 📰 **18 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [eudi.dev](https://eudi.dev/3.0.0/discussion-topics/f-digital-credential-api) *(eudi.dev)*
  > The \*\*Digital Credentials API (DC API)\*\* was originally implemented by Chromium as a relatively protocol-agnostic transport layer While WebKit/Safari took a strict, narrow path from day one (supporting only ISO 18013-7 A...
- [Digital Credentials API (2026): Chrome, Safari & Firefox](https://www.corbado.com/blog/digital-credentials-api) *(corbado.com)*
  > The \*\*Digital Credentials API (DC API)\*\* was originally implemented by Chromium as a relatively protocol-agnostic transport layer In late 2025, the \*\*W3C Federated Identity Working Group (FedID WG)\*\* resolved (\[Issue #39...
- [What is the Digital Credentials API? The Developer's Guide (2026)](https://docs.walt.id/concepts/data-exchange-protocols/dc-api) *(docs.walt.id)*
  > In late 2025, the \*\*W3C Federated Identity Working Group (FedID WG)\*\* resolved (\[Issue #396\](https://github.com/w3c-fedid/digital-credentials/issues/396)) to remove arbitrary protocol registries and normatively reference...
- [Digital Credentials API issuance ships in Chrome 155  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-issuance) *(developer.chrome.com)*
  > \*\*Chrome 151\*\* introduced deprecation warnings in DevTools whenever an unrecognized protocol identifier is used This developer guide covers the evolution from presentation to issuance (\`navigator.credentials.create()\`)
- [chromeenterprise.google](https://chromeenterprise.google/intl/en_uk/resources/release-notes) *(chromeenterprise.google)*
  > \*\*Chrome 161\*\* (originally planned for Chrome 160) is scheduled to completely block and remove support for unspecified presentation and issuance protocols The notes provide enterprise administrators and developers with t...
- [mattr.global](https://learn.mattr.global/docs/verification/remote-web-verifiers/dc-api/overview) *(learn.mattr.global)*
  > MATTR highlights that the DC API is purely a browser-mediated transport, not a replacement for exchange protocols They discuss the security necessity of protocol filtering, explaining that browsers must recognize the pro...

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

- [Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1311) *(github.com)*
- [Browser changes to review: 2026-11-09 · Issue #70 · cookie-status/cookie-status-dev · GitHub](https://github.com/cookie-status/cookie-status-dev/issues/70) *(github.com)*
- [Digital Credentials](https://www.w3.org/TR/2025/WD-digital-credentials-20251208) *(w3.org)*
- [Commits · w3c-fedid/digital-credentials · GitHub](https://github.com/w3c-fedid/digital-credentials/commits) *(github.com)*
- [digital-credentials/explainer.md at main · w3c-fedid/digital-credentials · GitHub](https://github.com/WICG/digital-credentials/blob/main/explainer.md) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (7 found, 2 verified)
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
- **Search Queries:** `""generateKeyFrame" site:github.com/w3c/webrtc-encoded-transform"`, `""RTCRtpScriptTransformer.generateKeyFrame" OR "RTCRtpScriptTransformer" generateKeyFrame webrtc encoded transform"`, `""RTCRtpScriptTransformer" "generateKeyFrame""`, `""generateKeyFrame" "RTCRtpScriptTransformer" safari firefox chrome"`
- **Analysis:** The RTCRtpScriptTransformer.prototype.generateKeyFrame() method completes a crucial piece of the WebRTC Encoded Transform specification by enabling transform workers to trigger encoder keyframes directly without cross-thread postMessage round-trips to the main thread. While Firefox and Safari already introduced worker-level keyframe generation, Chromium's implementation behind a developer trial flag in Chrome 160 resolves the remaining major engine divide. The overall consensus across browser vendors and the W3C WebRTC Working Group is strongly unified around this ergonomic improvement for low-latency media manipulation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining custom WebRTC encoding or E2EE pipelines should feature-detect transformer.generateKeyFrame inside their transform workers to trigger keyframes synchronously with cryptographic key updates. For legacy Chromium runtimes lacking the flag, maintain a fallback mechanism that signals the main thread to invoke RTCRtpSender keyframe generation via setParameters.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **21 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [github.io](https://fippo.github.io/webrtc-explainers/rtcrtpsender-setparameters) *(fippo.github.io)*
  > While alternative mechanisms exist (such as passing keyframe generation parameters via \`RTCRtpSender.setParameters()\` on the main thread) It allows video transformers—such as custom end-to-end encryption (E2EE) or SFrame...
- [chromium.org](https://issues.chromium.org/issues/399327934) *(issues.chromium.org)*
  > \*\*Source:\*\* \[W3C WebRTC Encoded Transform Specification\](https://w3c.github.io/webrtc-encoded-transform/#dom-rtcrtpscripttransformer-generatekeyframe) & Chromium Bug Tracker \*\*Cross-Browser Standard:\*\* The adoption of \`g...
- [webrtchacks.com](https://webrtchacks.com/true-end-to-end-encryption-with-webrtc-insertable-streams) *(webrtchacks.com)*
  > \*\*Crucial for WebRTC E2EE:\*\* Custom encryption layers built using WebRTC Insertable Streams / Encoded Transforms depend heavily on instant keyframe requests to recover lost sessions or apply new encryption keys seamlessl...
- [Re: \[blink-dev\] Intent to Ship: WebRTC Encoded Tansform (V2)](https://www.mail-archive.com/blink-dev@chromium.org/msg14450.html) *(mail-archive.com)*
  > The &lt;strong&gt;generateKeyFrame&lt;/strong&gt; issues are expected to be resolved after the WG discussion, and we plan to ship it shortly after.
- [Intent to Ship: WebRTC Encoded Tansform (V2)](https://groups.google.com/a/chromium.org/g/blink-dev/c/QeosFeu-d8A) *(groups.google.com)*
  > The generateKeyFrame issues are expected to be resolved after the WG discussion, and &lt;strong&gt;we plan to ship it shortly after&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebRTC Encoded Tansform (V2)](https://www.mail-archive.com/blink-dev@chromium.org/msg14461.html) *(mail-archive.com)*
  > The generateKeyFrame issues are expected to be resolved after the WG &gt; discussion, and &lt;strong&gt;we plan&lt;/strong&gt; to ship &lt;strong&gt;it shortly after&lt;/strong&gt;.

#### 📚 Platform Documentation & References

- [Using WebRTC Encoded Transforms - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_Encoded_Transforms) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/webrtc-encoded-transform/issues/143) *(github.com)*
- [WebRTC Encoded Transform generateKeyFrame · Issue #3795 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3795) *(github.com)*
- [Re: \[webrtc-encoded-transform\] generateKeyFrame takes a "rid" argument, but is invoked with "rids" (#143) from Max Solodovnikov via GitHub on 2022-09-29 (public-webrtc-logs@w3.org from September 2022)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2022Sep/0422.html) *(lists.w3.org)*
- [\[webrtc-encoded-transform\] generateKeyFrame threading model is unclear (#271) from youennf via GitHub on 2025-07-10 (public-webrtc@w3.org from July 2025)](https://lists.w3.org/Archives/Public/public-webrtc/2025Jul/0012.html) *(lists.w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc-encoded-transform` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc-encoded-transform) (via webstatus.dev) — stable: Chrome 44% · Edge 44% · Firefox 48% · Safari 44%; experimental: Chrome 52% · Edge 52% · Firefox 48% · Safari 44%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webrtc-encoded-transform`](https://webstatus.dev/features/webrtc-encoded-transform), shared with 6 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/330))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (50 found across 11 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc-encoded-transform", shared with 6 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc-encoded-transform": Chrome 44% passing (stable))* · `Sources cited by the AI synthesis` (8 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 240 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Capability Elements Icon-only mode introduces the declarative displayhint="icon-only" attribute to render browser-mediated controls like &lt;camera&gt;, &lt;microphone&gt;, and &lt;geolocation&gt; as compact buttons without mandatory localized text. Shipping enabled by default in Chrome 160, the feature directly addresses developer complaints about rigid horizontal button layouts in dense user interfaces. However, it remains a Chromium-driven effort without implementation commitments from other major browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat capability elements and the displayhint attribute strictly as progressive enhancements for Chromium-based browsers, avoiding any hard dependencies on the custom HTML tags. Production applications must retain traditional JavaScript permission workflows (such as navigator.mediaDevices.getUserMedia and navigator.geolocation) with custom UI fallbacks for Firefox and Safari users.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/583741580) *(issuetracker.google.com)*
  > \*\*Capability Elements Icon-only mode\*\* introduces the declarative \*\*\`displayhint="icon-only"\`\*\* attribute for browser-mediated HTML Capability Elements—specifically \`&lt;camera&gt;\`, \`&lt;microphone&gt;\`, and \`&lt;geolocation&gt;\` \*\*The S...
- [azukiazusa.dev](https://azukiazusa.dev/en/blog/capability-elements-icon-only) *(azukiazusa.dev)*
  > \*\*The Problem It Solves:\*\* Standard capability elements default to a horizontal button layout with an icon and browser-supplied, localized text labels (e.g., \*"Use camera"\* or \*"Use location"\*) that developers cannot mod...
- [chrome.com](https://developer.chrome.com/blog/usermedia-html-element) *(developer.chrome.com)*
  > The documentation explains that icon-only mode is an extension to the broader Capability Elements suite that began rolling out between Chrome 144 (\`&lt;geolocation&gt;\`) The documentation explains that icon-only mode is an ext...
- [web.dev](https://web.dev/blog/web-platform-09-2026) *(web.dev)*
  > The documentation explains that icon-only mode is an extension to the broader Capability Elements suite that began rolling out between Chrome 144 (\`&lt;geolocation&gt;\`), Chrome 151 (\`&lt;usermedia&gt;\`), and Chrome 153 (standalone ...
- [appspot.com](https://chromiumdash.appspot.com/commit/d1a3494a5a48f4e20e1c1e1b5dd4fd130bdb830f) *(chromiumdash.appspot.com)*
  > \*\*Transition from \`displaymode\` to \`displayhint\`:\*\* Chrome repository commits and tracking bugs document a terminology shift \*\*Transition from \`displaymode\` to \`displayhint\`:\*\* Chrome repository commits and tracking bugs...
- [google.com](https://issuetracker.google.com/issues/583684796) *(issuetracker.google.com)*
  > \*\*Transition from \`displaymode\` to \`displayhint\`:\*\* Chrome repository commits and tracking bugs document a terminology shift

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

- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2098627) *(bugzilla.mozilla.org)*
- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)*
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `permissions` on [wpt.fyi](https://wpt.fyi/results?q=feature:permissions) (via webstatus.dev) — stable: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 31.6%; experimental: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 36.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`permissions`](https://webstatus.dev/features/permissions), shared with 5 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/19))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (42 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "permissions", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "permissions": Chrome 68.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5160724576993280-deprecate-and-remove-webrtc-peer-connection-method"></a>
### [Deprecate and remove WebRTC peer connection method](https://chromestatus.com/feature/5160724576993280)

- **Milestone:** Chrome 160 (Deprecated)
- **ChromeStatus:** [chromestatus.com/feature/5160724576993280](https://chromestatus.com/feature/5160724576993280) · [chromestatuslite.com/feature/5160724576993280](https://chromestatuslite.com/feature/5160724576993280)
- **Specification:** [https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- **Chromium Bug:** [http://crbug.com/553274713](http://crbug.com/553274713)
- **Browser Signals:** Chrome: `Deprecated` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 68 other ChromeStatus features*

#### 📝 Overview

Chrome 160 no longer supports the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

> **Motivation:** This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 230 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"RTCPeerConnection createDTMFSender deprecation removal"`, `"blink dev Intent to Deprecate and Remove createDTMFSender"`, `"RTCRtpSender dtmf createDTMFSender WebRTC"`
- **Analysis:** Chrome is deprecating and removing the obsolete, non-standard RTCPeerConnection.createDTMFSender() method in Chrome 160 as part of the Interop 2026 effort. The method was excised from the W3C WebRTC specification years ago in favor of RTCRtpSender.dtmf, leaving Blink as the last major engine retaining the legacy interface. All browser vendors are fully aligned on the removal, closing an interoperability gap with virtually no disruption expected for modern WebRTC applications.

**Key Recommendations & Takeaways:**
- Actionable Advice: WebRTC engineering teams should immediately audit call-handling code and replace any remaining calls to pc.createDTMFSender(track) with the standard sender.dtmf property obtained via pc.addTrack() or pc.getSenders(). Administrators overseeing older enterprise web-phone clients should verify compatibility before Chrome 160 reaches stable rollout.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/pvf4QshNwiQ/m/A6Otp-G9BAAJ) *(groups.google.com)*
  > Google Chrome has scheduled the deprecation and complete removal of the non-standard WebRTC method \*\*\`RTCPeerConnection.createDTMFSender()\`\*\* across all platforms (Desktop, Android, and WebView) by \*\*Chrome 160\*\* \*\*Why i...
- [google.com](https://issuetracker.google.com/issues/553274713) *(issuetracker.google.com)*
  > The Chromium commit history indicates the removal is introduced behind a runtime kill-switch flag (\`--enable-features=RTCPeerConnectionCreateDTMFSender\`) as a fail-safe in case enterprise legacy telephony setups require ...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...

#### 🔗 Inbound Citations & Reverse Links

- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...

#### 📚 Platform Documentation & References

- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [content/files/en-us/web/api/webrtc\_api/using\_dtmf/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webrtc_api/using_dtmf/index.md) *(github.com)*
- [Using DTMF with WebRTC - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_DTMF) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 70.4% · Edge 71.5% · Firefox 85.8% · Safari 71.9%; experimental: Chrome 74.2% · Edge 74.6% · Firefox 89.2% · Safari 74.6%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (71 found across 11 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 68 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 70.4% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 2 verified)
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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 230 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Tree-scoped animation timeline name matching brings Chromium into full alignment with the CSS Working Group specification by resolving scroll and view timeline identifiers based on shadow tree scope rather than flat tree structure. Enabled by default in Chrome 161 as part of Interop 2026, this change ensures robust Shadow DOM encapsulation and matches behavior already shipped in Firefox and Safari. Chromium telemetry confirmed virtually zero impact on existing web content, completing full cross-engine consensus for scroll-driven animation scoping.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams can confidently construct scroll-driven animations inside Shadow DOM roots knowing that scope boundaries are consistently enforced across all major browser engines. If an outer element legitimately needs to reference a timeline declared inside a shadow root, authors should expose it explicitly using standard scoping mechanisms like \`timeline-scope\` on ancestor host elements.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."
- Standards Activity (Mozilla): Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **13 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Scroll-driven animations](https://github.com/WebKit/standards-positions/issues/152) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`, `topic: animation`, `topic: scrolling`
  > *Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."*
- **Mozilla:** [Scroll-driven Animations](https://github.com/mozilla/standards-positions/issues/347) [closed] `venue: W3C`, `ready to add`, `position: positive`
  > *Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."*

#### 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://chromestatus.com/feature/5097864555528192?gate=6087032970543104) *(chromestatus.com)*
  > Chrome Platform Status
- [appspot.com](https://cr-status.appspot.com/feature/6301748095483904) *(cr-status.appspot.com)*
  > This caused architectural discrepancies where animations in an outer document could inadvertently access timeline identifiers declared inside an encapsulated Shadow DOM tree An element inside a shadow tree can reference ...
- [chrome.com](https://developer.chrome.com/docs/css-ui/css-names) *(developer.chrome.com)*
  > An element inside a shadow tree can reference timelines defined in an outer/ancestor scope, but an outer element cannot reach into a shadow root to consume a shadow-internal timeline \*\*Security & Encapsulation Rationale:...
- [chrome.com](https://developer.chrome.com/discover) *(developer.chrome.com)*
  > \*\*Focus:\*\* Deep dive into how author-defined identifiers (\`@keyframes\`, \`container-name\`, \`anchor-name\`, \`scroll-timeline-name\`, \`view-timeline-name\`) behave across Shadow DOM boundaries
- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192/activity) *(cr-status.appspot.com)*
  > \*\*Key Takeaway:\*\* Chromium engineers (Kevin Ellis et al.) detailed the transition away from flat-tree matching to loose tree-scope matching
- [googlesource.com](https://chromium.googlesource.com/chromium/src.git/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > The deprecation/cleanup of the \`CSSTreeScopedScrollTimeline\` runtime flag

#### 📚 Platform Documentation & References

- [github.com](https://github.com/w3c/csswg-drafts/issues/8915) *(github.com)*
- [Scroll-linked Animations](https://www.w3.org/TR/2022/WD-scroll-animations-1-20221208) *(w3.org)*
- [\[scroll-animations-1\] Global timeline scope · Issue #1373 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1373) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #632 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/632) *(github.com)*
- [\[css-view-transitions-1\] Should view transition names be tree scoped? · Issue #10145 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10145) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-driven-animations` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-driven-animations) (via webstatus.dev) — stable: Chrome 87.6% · Edge 88.5% · Firefox 93.3% · Safari 81.2%; experimental: Chrome 96.2% · Edge 97.6% · Firefox 93.8% · Safari 92.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.087% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/230))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/347))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 9 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-driven-animations": Chrome 87.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 7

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 225 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""CanvasRenderingContext2DSettings" "toneMapping""`, `""Canvas2D" "tone mapping" whatwg pull 11734 OR "CanvasToneMapping""`, `""canvas" "toneMapping" "extended" "standard" whatwg"`, `"mozilla standards position "HDR interactions with 2D canvas, WebGL and WebGPU""`
- **Analysis:** The Canvas2D tone mapping API introduces explicit 'standard' and 'extended' dynamic range controls to 2D canvas context settings, harmonizing tone mapping behavior across Canvas2D, WebGL, and WebGPU. Formally merged into the WHATWG HTML specification and enabled by default in Chromium 160, the feature eliminates SDR clipping bottlenecks when working with high-dynamic-range content and float16 backing stores. Cross-browser consensus is actively solidifying, though multi-engine deployment remains underway.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building HDR media viewers or creative canvases can progressively enhance contexts immediately by supplying \`{ toneMapping: { mode: 'extended' } }\` during context initialization. Unsupported browsers gracefully ignore unrecognized dictionary keys and fall back to standard dynamic range rendering, which can be verified at runtime via \`getContextAttributes()\`.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open] 

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2091636: Add tone mapping to canvas](https://bugzilla.mozilla.org/show_bug.cgi?id=2091636) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://cr-status.appspot.com/feature/5077164932333568?gate=5962964008042496) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [Release Notes for Safari Technology Preview 258 \| WebKit](https://webkit.org/blog/18658/release-notes-for-safari-technology-preview-258) *(webkit.org)*
  > \*\*Source:\*\* \*WebKit Release Notes / Planet WebKit\* \*\*Details:\*\* WebKit added support for \`CanvasToneMapping\` in Safari Technology Preview 258
- [oemahsolution.com](https://oemahsolution.com/en/blog/safari-technology-preview-258-css-integrity-sri-preload) *(oemahsolution.com)*
  > \*\*Key Takeaway:\*\* Safari's quick adoption of \`getContext("2d", { colorType: "float16", toneMapping: { mode: "extended" } })\` indicates strong cross-vendor consensus, showing that HDR canvas support is swiftly becoming st...
- [sirocco18.jp](https://sirocco18.jp/journal/en/threejs-r187.html) *(sirocco18.jp)*
  > \*\*Three.js & WebGPU Renderers:\*\* Graphics frameworks like Three.js (around releases r186–r187) have expanded support for HDR display headroom and \`float16\` Canvas targets The unification of tone mapping parameters betwee...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > …allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content, &lt;strong&gt;unifying the tone mapping API across 2D canvas and WebGPU&lt;/strong&gt;. #
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > …reflects &#x27;standard&#x27; and invalid modes do not throw); with --enable-experimental-web-platform-features invalid modes throw TypeError, while &lt;strong&gt;extended still reflects &#x27;standard&#x27; (4/6)&lt;/strong&gt;.

#### 📚 Platform Documentation & References

- [github.com](https://github.com/gpuweb/gpuweb/issues/5236) *(github.com)*
- [github.com](https://github.com/gpuweb/gpuweb/issues/4828) *(github.com)*
- [github.com](https://github.com/ccameron-chromium/webgpu-hdr/blob/main/EXPLAINER.md) *(github.com)*
- [Make the color space and tone mapping of bitmaps explicit · Issue #13235 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13235) *(github.com)*
- [4.12.5 The canvas element](https://html.spec.whatwg.org/multipage/canvas.html) *(html.spec.whatwg.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 75.9%; experimental: Chrome 62.1% · Edge 75.9% · Firefox 13.8% · Safari 79.3%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-2d-color-management": Chrome 58.6% passing (stable))* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 220 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Extending the CSS color-mix() function to accept variadic (one or more) colors eliminates the painful nested calls and manual percentage math previously required to interpolate multi-step palettes. With Chromium enabling the feature by default to match existing implementations in Firefox and Safari, the feature closes an interop gap and achieves complete cross-engine parity. This delivers a native, elegant solution for procedural color scales and direct color-space conversions in modern stylesheets.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can begin adopting variadic color-mix() for design token workflows immediately, but should use progressive enhancement via @supports (color: color-mix(in srgb, red, green, blue)) or supply classic two-color fallbacks to accommodate older mobile and desktop runtimes. Build systems can safely phase out nested interpolation helpers as baseline adoption stabilizes across user bases.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @css-meeting-bot: "The CSS Working Group just discussed \`\`\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations\`\`, and agreed t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **16 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations](https://github.com/w3c/csswg-drafts/issues/11530) [open] `Closed Accepted by CSSWG Resolution`, `Needs Edits`, `css-values-5`
  > *Latest discussion from @css-meeting-bot: "The CSS Working Group just discussed \`\`\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations\`\`, and agreed t..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GGaDYRfHMCQ/m/qsq9KrIoBgAJ) *(groups.google.com)*
  > In the \*\*CSS Color Module Level 5\*\* specification, the CSS Working Group (CSSWG) extended \`color-mix()\` to become \*\*variadic\*\* (web feature ID: \`color-mix-variadic\`), enabling it to accept \*\*one or more colors\*\* This avo...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GGaDYRfHMCQ) *(groups.google.com)*
  > \*\*Three or more colors:\*\* Multiple colors can be passed as a comma-separated list with optional percentages (e.g., \`color-mix(in oklab, teal 20%, olive 30%, blue 50%)\` or equal distribution \`color-mix(in srgb, red, green...
- [appspot.com](https://cr-status.appspot.com/feature/5009529854099456) *(cr-status.appspot.com)*
  > \*\*Source:\*\* \*Chrome Platform Status / Blink-Dev Mailing List\*
- [mvnrepository.com](https://mvnrepository.com/artifact/org.mvnpm.at.csstools/postcss-color-mix-variadic-function-arguments/versions) *(mvnrepository.com)*
  > \*\*Source:\*\* \*CSSTools / PostCSS (\`@csstools/postcss-color-mix-variadic-function-arguments\`)\* \*\*Key Details:\*\* Because browsers adopted variadic mixing at varying speeds, the tooling community released specialized transfo...
- [\[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18148.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Chromestatus Wed, 09 Dec 2026 09:56:27 -0800 C...
- [\[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18006.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Chromestatus Wed, 11 Nov 2026 11:22:...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18148.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Chromestatus Wed, 09 Dec 2026 09:56:27 -0800 C...
- [\[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18006.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Chromestatus Wed, 11 Nov 2026 11:22:...
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18129.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Mike Taylor Tue, 08 Dec 2026 11:46:14 ...

#### 📚 Platform Documentation & References

- [CSS Color Module Level 5](https://www.w3.org/TR/css-color-5) *(w3.org)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/10034) *(github.com)*
- [\[css-color-6\] How to support color math involving more than one color? · Issue #11533 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11533) *(github.com)*
- [History for css-color-5 - w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/commits/main/css-color-5) *(github.com)*
- [\[css-color-5\] color-mix to allow more than two colors? · Issue #4711 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/4711) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [CSS color-mix() with one or more colors Demo](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/color-mix#examples)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `color-mix-variadic` on [wpt.fyi](https://wpt.fyi/results?q=feature:color-mix-variadic) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 85.7% · Safari 71.4%; experimental: Chrome 100% · Edge 100% · Firefox 85.7% · Safari 85.7%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 13 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "color-mix-variadic", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "color-mix-variadic": Chrome 0% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 5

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
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Document Policy in Workers js self profiling github"`, `"js profiling in dedicated workers blink dev"`
- **Analysis:** The 'js-profiling in dedicated workers' feature, championed by Microsoft Edge engineers, extends the JavaScript Self-Profiling API into dedicated worker scopes gated by Document Policy. Scheduled for an Origin Trial in Chromium 161, the enhancement aims to unlock low-overhead CPU attribution for background computation offloaded from the main thread. However, because the underlying Self-Profiling API has been confined to Chromium since version 94, this extension remains isolated from the rest of the web platform.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining intensive background worker pipelines should evaluate the feature during the Chrome Origin Trial strictly through defensive feature detection (\`'Profiler' in self\`). For production architectures requiring cross-browser observability, developers must continue relying on devtools traces and lightweight custom instrumentation rather than native self-profiling.
- In active Origin Trial in Chrome 161. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (WebKit): Latest discussion from @monica-ch: "Thanks @kmiller68   1. UA-enforced sample limits: The \[spec\](https://wicg.github.io/js-self-profiling/#states) makes sampling best-effort and explicit..."
- Standards Activity (Mozilla): Latest discussion from @sefeng211: "Side note: Apple was strongly against this API during TPAC 2020...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *In developer trial (Behind a flag)* to *Origin trial*
- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [JS Self-Profiling API (including the Markers extension)](https://github.com/WebKit/standards-positions/issues/717) [open] 
  > *Latest discussion from @monica-ch: "Thanks @kmiller68   1. UA-enforced sample limits: The \[spec\](https://wicg.github.io/js-self-profiling/#states) makes sampling best-effort and explicit..."*
- **Mozilla:** [JS Self-Profiling API](https://github.com/mozilla/standards-positions/issues/477) [open] `venue: W3C CG`, `concerns: security`, `topic: API`, `topic: JavaScript`
  > *Latest discussion from @sefeng211: "Side note: Apple was strongly against this API during TPAC 2020...."*
- **W3C TAG:** [Other Spec Review:  Document Policy and JS Self-Profiling in Dedicated Workers](https://github.com/w3ctag/design-reviews/issues/1318) [open] `Progress: untriaged`, `Review type: later review`

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/BcJhW_qGFG4/m/BfzrKWV8AgAJ) *(groups.google.com)*
  > The \*\*"js-profiling in dedicated workers"\*\* platform feature enables the JS Self-Profiling API inside dedicated worker scopes \*\*Policy gating:\*\* It relies on \`Document-Policy: js-profiling\`
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 C...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Con...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11...
- [\[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18167.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Alex Russell Fri, 11 Dec 2026 15:22:39...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 C...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Con...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11...
- [\[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18167.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Alex Russell Fri, 11 Dec 2026 15:22:39...

#### 📚 Platform Documentation & References

- [w3.org](https://www.w3.org/groups/other/tag/activity) *(w3.org)*
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com)*
- [Other Spec Review: Document Policy and JS Self-Profiling in Dedicated Workers · Issue #1318 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1318) *(github.com)*
- [v147: MDN-shape upgrade for js-profiling in dedicated workers (weekly hardening remainder) by PaulKinlan · Pull Request #11 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/11) *(github.com)*
- [How document and permissions policies should apply to Workers · Issue #98 · w3c/tpac2026-breakouts · GitHub](https://github.com/w3c/tpac2026-breakouts/issues/98) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [js-profiling in dedicated workers Demo](https://docs.google.com/document/d/1prxxuck3NDqOjuhMkT8vykV9Fl3IQyUzdESQdxz_7pg/edit?tab=t.0)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `profiler` on [wpt.fyi](https://wpt.fyi/results?q=feature:profiler) (via webstatus.dev) — stable: Chrome 64.3% · Edge 64.3% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`profiler`](https://webstatus.dev/features/profiler), shared with 2 other ChromeStatus features*

- **Chrome usage:** 0.00016% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/278))
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/477)) · concerns: `security`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 2 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "profiler", shared with 2 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "profiler": Chrome 64.3% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 9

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 150 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** This enhancement to the Web App Launch Handler API grants transient user activation to an existing Progressive Web App window when an incoming launch event is delivered under the 'focus-existing' client mode. It closes a major capability gap where applications could not call activation-gated APIs—such as window.open() or requestFullscreen()—to route launches across multiple documents or workspaces. However, because the underlying Launch Handler specification remains a Chromium-led incubation without cross-engine implementation, its reach is currently limited to Chromium-based browsers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building desktop PWAs targeting Chromium browsers (such as Chrome and Edge) can safely adopt activation-gated calls like window.open() within their launchQueue consumer to implement dynamic window routing. However, developers must maintain fallback behaviors and avoid relying on launch\_handler for critical paths on Safari and Firefox, where the API is unsupported.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Launch Handler API  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/launch-handler) *(developer.chrome.com)*
  > \*\*The Problem:\*\* When an installed web app declares \`"launch\_handler": { "client\_mode": "focus-existing" }\` in its manifest, incoming launches (triggered by file associations, OS app shortcuts, captured link clicks, or W...
- [chromestatus.com](https://chromestatus.com/feature/5191118118584320/activity) *(chromestatus.com)*
  > Because browsers consider this execution context unactivated, any attempt to invoke activation-gated APIs (such as \`window.open()\`, \`Element.requestFullscreen()\`, or certain clipboard/file-system prompts) failed or was s...
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Grants transient &lt;strong&gt;user activation&lt;/strong&gt; to an installed web app&#x27;s existing window when a &lt;strong&gt;launch is delivered&lt;/strong&gt; into it through the launch\_handler…
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > WebAppLaunch: user activation on focus-existing launch delivery &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the&lt;/strong&gt;…

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/web-app-launch/blob/main/launch_handler_patterns.md) *(github.com)*
- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [github.com](https://github.com/WICG/web-app-launch/blob/main/sw_launch_event.md) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*

#### 🌐 Web-features Group Context

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "app-launch-handler", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "app-launch-handler" has no test results)*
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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 140 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Neutral**
- **Analysis:** The SharedWorkerConnectEventEmptyStringData update brings Chromium into strict compliance with the WHATWG HTML specification by initializing the data attribute of the SharedWorker connect event to an empty string instead of null. Both Firefox and Safari have long implemented this behavior, making this change a welcome cross-browser interoperability fix that eliminates engine divergence. The consensus across engine vendors is unanimous, resolving a known discrepancy tracked in Chromium issue trackers without introducing architectural churn.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit existing SharedWorker connect event listeners to verify that logic does not perform strict null checks like event.data === null, using falsy checks or ignoring event.data during initial connection instead. Development teams can safely rely on standardized behavior across modern browsers without polyfills.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*\`SharedWorkerConnectEventEmptyStringData\`\*\* is a Chromium platform compliance update (tracked via Chromium Issue 583449815 \*\*Chrome Release Notes / Chromium Flags:\*\* The feature flag \`SharedWorkerConnectEventEmptyStrin...
- [googleusercontent.com](https://doc-1hn0-4da0-issuetracker.googleusercontent.com/issues/583449815/dependencies) *(doc-1hn0-4da0-issuetracker.googleusercontent.com)*
  > \*\*\`SharedWorkerConnectEventEmptyStringData\`\*\* is a Chromium platform compliance update (tracked via Chromium Issue 583449815
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > \*\*\`SharedWorkerConnectEventEmptyStringData\`\*\* is a Chromium platform compliance update (tracked via Chromium Issue 583449815 and ChromeStatus Under the \[WHATWG HTML Standard (\`#run-a-worker\`)\](https://html.spec.whatwg.or...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > Under the \[WHATWG HTML Standard (\`#run-a-worker\`)\](https://html.spec.whatwg.org/multipage/workers.html#run-a-worker), user agents are required to initialize the \`data\` attribute of this initial \`connect\` event to an \*\*em...
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...
- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > The change is guarded by the &lt;strong&gt;SharedWorkerConnectEventEmptyStringData runtime enabled&lt;/strong&gt; feature as a kill switch.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...

#### 📚 Platform Documentation & References

- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 10 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 120 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"mozilla standards positions global timeline scope"`, `"w3c csswg drafts 12581 timeline scoping global by default"`, `""12581" site:github.com/w3c/csswg-drafts"`, `""Global timeline scope" site:github.com/mozilla/standards-positions"`
- **Analysis:** The CSS Working Group resolved to make scroll and view timeline names global by default within their tree scope, resolving naming collisions using last-in-tree-order semantics to match CSS Anchor Positioning and Animation Triggers. This specification update eliminates the previous ancestor 'hoisting' ceremony and inverts the role of the timeline-scope property so that it now functions as a boundary to restrict visibility to a subtree. With inclusion under Interop 2026 and active rollouts in Blink, Gecko, and WebKit, the feature establishes cross-engine consistency for dashed-ident name resolution across modern CSS APIs.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams authoring scroll-driven animations can test global timeline lookup behind experimental browser flags, but should maintain unique dashed-ident naming schemes to prevent inadvertent collisions resolved by document tree order. Until global scoping reaches broad Baseline availability across all stable browser channels, continue testing progressive enhancement and review existing timeline-scope rules to ensure they do not unintentionally constrict elements under the inverted model.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."
- Standards Activity (Mozilla): Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Scroll-driven animations](https://github.com/WebKit/standards-positions/issues/152) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`, `topic: animation`, `topic: scrolling`
  > *Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."*
- **Mozilla:** [Scroll-driven Animations](https://github.com/mozilla/standards-positions/issues/347) [closed] `venue: W3C`, `ready to add`, `position: positive`
  > *Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img336-dot-cr-status.appspot.com/feature/6259062047113216) *(img336-dot-cr-status.appspot.com)*
  > The CSS Working Group (CSSWG) addressed this inconsistency in \*\*Issue #12581\*\* To align with the mental model of \*\*CSS Anchor Positioning\*\* (\`anchor-name\`) and the forthcoming \*\*Animation Triggers\*\* specification, the WG...
- [chromestatus.com](https://chromestatus.com/feature/5097864555528192?gate=6087032970543104) *(chromestatus.com)*
  > \*\*Global by Default:\*\* Timeline names are visible globally within their tree scope (document or shadow root) \*\*Encapsulation Dependency:\*\* Timeline names respect Shadow DOM boundaries via tree-scoping (\`CSSTreeScopedScro...
- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/6259062047113216) *(img624-dot-cr-status.appspot.com)*
  > \*\*Encapsulation Dependency:\*\* Timeline names respect Shadow DOM boundaries via tree-scoping (\`CSSTreeScopedScrollTimeline\`), preventing shadow DOM internals from leaking
- [Scroll-driven Animations - CSS Working Group Editor Drafts](https://drafts.csswg.org/scroll-animations) *(drafts.csswg.org)*
  > &lt;strong&gt;Timeline names are global by default&lt;/strong&gt;: An element referring to a named scroll progress timeline or view progress timeline can find a target timeline defined on itself, defined on an element…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/w3c/csswg-drafts/issues/12581) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #1373 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1373) *(github.com)*
- [github.com](https://github.com/mdn/content/issues/46197) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/13364) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #632 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/632) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-driven-animations` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-driven-animations) (via webstatus.dev) — stable: Chrome 87.6% · Edge 88.5% · Firefox 93.3% · Safari 81.2%; experimental: Chrome 96.2% · Edge 97.6% · Firefox 93.8% · Safari 92.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.087% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/230))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/347))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 3 verified) · `Google Search Grounding (gemini-3.8-flash)` (16 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-driven-animations": Chrome 87.6% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 7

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 100 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Case-sensitive anchor name matching in quirks mode eliminates a long-standing interoperability discrepancy by bringing Chromium into full parity with Gecko, WebKit, and the WHATWG HTML standard. Previously, Chromium maintained legacy case-insensitive anchor matching for URL fragments on pages lacking a modern doctype, unlike other major browsers that strictly enforce case sensitivity. With Chrome Platform Status confirming its rollout in Chrome 160 backed by telemetry indicating minimal web-compat exposure (~0.0001% of page loads), the update achieves universal engine alignment.

**Key Recommendations & Takeaways:**
- Actionable Advice: Ensure all HTML documents begin with a standard \`&lt;!DOCTYPE html&gt;\` preamble to prevent quirks mode entirely, and audit existing legacy fragments to guarantee that hash URLs match anchor names or element IDs case-sensitively. No polyfills are required or recommended.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/6ce8ca9d0c26fa7bd545f66604cd54d2e32994aa%5E%21) *(chromium.googlesource.com)*
  > In HTML fragment navigation (e.g., navigating to \`https://example.com/page#Foo\`), browsers search the DOM for a target element—historically either an element with a matching \`id="Foo"\` or an anchor tag with a matching \`n...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/html/html) *(developer.chrome.com)*
  > However, in \*\*quirks mode\*\* (triggered when a page lacks a modern \`&lt;!DOCTYPE html&gt;\` declaration), Chromium engines historically retained legacy case-insensitive matching for anchor names (e.g., \`#Foo\` would match \`&lt;a nam...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Chrome Platform Status Entry:\*\* Titled \*"Case-sensitive anchor name matching in quirks mode"\* (tracked under \*\*Chromium Bug #40829784\*\*) \*\*Chrome 160 Release Notes:\*\* The feature officially shipped enabled by default a...
- [googlesource.com](https://chromium.googlesource.com/chromium/src.git/+/cc3c4855c0448b7c9b6d3a745a271e25fdae1d63) *(chromium.googlesource.com)*
  > \*\*Web Platform Tests (WPT):\*\* Dedicated WPT suites were upstreamed to test and verify case-sensitive anchor name matching across all rendering modes
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > The change appears primarily in browser release roundups and developer digests (such as \*Chrome 160 Release Notes\* and ecosystem blogs summarizing browser engine updates) alongside more prominent Chrome 160 features (e.g...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > The change appears primarily in browser release roundups and developer digests (such as \*Chrome 160 Release Notes\* and ecosystem blogs summarizing browser engine updates) alongside more prominent Chrome 160 features (e.g...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestat...
- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com · 2026-11-09T08:06:34)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with a...

#### 📚 Platform Documentation & References

- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 11 planned queries, 5 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5108483996385280-required-rtcsessiondescriptioninittype"></a>
### [Required RTCSessionDescriptionInit.type](https://chromestatus.com/feature/5108483996385280)

- **Milestone:** Chrome 160 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5108483996385280](https://chromestatus.com/feature/5108483996385280) · [chromestatuslite.com/feature/5108483996385280](https://chromestatuslite.com/feature/5108483996385280)
- **Specification:** [https://w3c.github.io/webrtc-pc/#dom-rtcsessiondescriptioninit](https://w3c.github.io/webrtc-pc/#dom-rtcsessiondescriptioninit)
- **Chromium Bug:** [https://crrev.com/c/8816042](https://crrev.com/c/8816042)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 68 other ChromeStatus features*

#### 📝 Overview

The RTCSessionDescriptionInit.type must be required according to the WebRTC spec, but it is optional in Blink.  As part of Interop 2026, we want to make it required to align with the spec and all other major browser engines.  Since required-ness cannot be controlled via WebIDL we have implemented it in C++ and guard it with a Runtime Enabled Feature that should act as a kill switch once we ship the change.   Arguably, this can also be seen as a bug fix guarded by a kill switch.

> **Motivation:** This is a spec compliance fix in the context of Interop 2026. This change aligns Chrome with the spec and all other major engines.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 90 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""RTCSessionDescriptionInit" "required" type "Interop 2026""`, `""Required RTCSessionDescriptionInit.type""`
- **Analysis:** Chrome is addressing a longstanding divergence in its Blink engine by making the 'type' member in RTCSessionDescriptionInit required as part of the Interop 2026 initiative. While the W3C WebRTC 1.0 specification and all other major browser engines already enforce this requirement, Blink historically treated it as optional. Chrome has introduced the check behind a runtime-enabled kill switch starting in Chrome 160 developer trials, with general availability targeted for Chrome 162.

**Key Recommendations & Takeaways:**
- Actionable Advice: WebRTC teams should audit any manual session description dictionaries passed to setLocalDescription, setRemoteDescription, or the RTCSessionDescription constructor to guarantee the 'type' property is explicitly defined ('offer', 'answer', 'pranswer', or 'rollback'). Developers maintaining Chromium-targeted code can test their flows under Chrome 160+ flags before the behavior ships by default in Chrome 162.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5108483996385280) *(cr-status.appspot.com)*
  > According to the official WebRTC specification, the \`type\` property inside the \`RTCSessionDescriptionInit\` dictionary (used during SDP offer/answer negotiations like \`pc.setLocalDescription()\` and \`pc.setRemoteDescriptio...
- [appspot.com](https://cr-status.appspot.com/feature/5108483996385280?gate=6714195503611904) *(cr-status.appspot.com)*
  > As part of \*\*Interop 2026\*\*, Google is bringing Blink into full spec compliance with all other major browser engines (WebKit/Safari and Gecko/Firefox, which already require \`type\`) \*\*Entry:\*\* \*"Required RTCSessionDescrip...
- [RTCSessionDescription() - Web APIs \| MDN](https://mdn2.netlify.app/en-us/docs/web/api/rtcsessiondescription/rtcsessiondescription) *(mdn2.netlify.app)*
  > &lt;strong&gt;type&lt;/strong&gt;: &lt;strong&gt;Required&lt;/strong&gt;. A string which is used to set the type property of the new RTCSessionDescription object.

#### 📚 Platform Documentation & References

- [RTCSessionDescriptionInit.type must be required · Issue #3811 · GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3811) *(github.com)*
- [Re: \[webrtc-pc\] RTCSessionDescriptionInit vs "local" RTCLocalSessionDescriptionInit (#2940) from Jan-Ivar Bruaroey via GitHub on 2024-02-26 (public-webrtc-logs@w3.org from February 2024)](https://lists.w3.org/Archives/Public/public-webrtc-logs/2024Feb/0256.html) *(lists.w3.org)*
- [Revision 646239 \| RTCSessionDescription \| MDN](https://developer.mozilla.org.cach3.com/en-US/docs/Web/API/RTCSessionDescription$revision/646239) *(developer.mozilla.org.cach3.com)*
- [WebRTC 1.0: Real-time Communication Between Browsers](https://www.w3.org/TR/2017/WD-webrtc-20170313) *(w3.org)*
- [WebRTC 1.0: Real-time Communication Between Browsers](https://www.w3.org/TR/2016/WD-webrtc-20160531) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 70.4% · Edge 71.5% · Firefox 85.8% · Safari 71.9%; experimental: Chrome 74.2% · Edge 74.6% · Firefox 89.2% · Safari 74.6%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 11 planned queries, 7 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 68 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 70.4% passing (stable))* · `Sources cited by the AI synthesis` (1 found, 1 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5121097476472832-audiocontext-async-state-transitions"></a>
### [AudioContext async state transitions](https://chromestatus.com/feature/5121097476472832)

- **Milestone:** Chrome 159 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5121097476472832](https://chromestatus.com/feature/5121097476472832) · [chromestatuslite.com/feature/5121097476472832](https://chromestatuslite.com/feature/5121097476472832)
- **Specification:** [https://webaudio.github.io/web-audio-api/#AudioContext](https://webaudio.github.io/web-audio-api/#AudioContext)
- **Chromium Bug:** [https://crbug.com/40140417](https://crbug.com/40140417)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/web-audio) (Chrome: `35`, Firefox: `25`, Safari: `14.1`) · *group-level data: web-features [`web-audio`](https://webstatus.dev/features/web-audio), shared with 54 other ChromeStatus features*

#### 📝 Overview

The Web Audio API spec defines the AudioContext state changes during construction, suspend(), and resume() as asynchronous. As a result, AudioContext.state should read 'suspended' right after an AudioContext is constructed, and 'running' right after suspend() is called on a running context. Firefox and Safari follow the spec, but Chrome changes the state synchronously in the constructor and in suspend(). This feature makes the AudioContext state change asynchronously after construction and after suspend(), matching the spec and the other browsers.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 75 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** AudioContext asynchronous state transitions align Chromium with the formal W3C Web Audio API specification and the long-standing behavior of Gecko and WebKit. Historically, Chrome updated AudioContext.state synchronously upon construction and method invocation, introducing subtle timing divergences across browsers. Entering developer trial behind a flag in Chrome 159, this change brings Chromium into complete parity with Firefox and Safari for audio lifecycle tracking.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit existing codebases to eliminate immediate, synchronous reads of AudioContext.state right after construction or calling suspend(), and instead await the returned promises or attach listeners to the statechange event. Testing web audio apps under the experimental flag in Chrome 159 will verify that initialization and pause flows remain resilient across all browsers.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5121097476472832) *(cr-status.appspot.com)*
  > Under the W3C Web Audio API specification, state changes for an \`AudioContext\`—specifically during construction, \`suspend()\`, and \`resume()\`—are \*\*asynchronous\*\* Immediately after constructing an \`AudioContext\` (\`const c...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/b609f5a4f35595388b804da154aa0f3fcb48c333) *(chromium.googlesource.com)*
  > Immediately after constructing an \`AudioContext\` (\`const ctx = new AudioContext()\`), \`ctx.state\` initially reads \`'suspended'\` before transitioning asynchronously to \`'running'\` (or remaining suspended if unallowed) Imme...
- [appspot.com](https://cr-status.appspot.com/feature/5121097476472832/activity) *(cr-status.appspot.com)*
  > Telemetry UseCounters were added to Chromium to monitor how many site loads inspect \`ctx.state\` during the brief pending async window Resolving Chromium bug \`#40140417\` ensures Chrome passes the official WPT test suites ...
- [chromium.org](https://issues.chromium.org/40140417) *(issues.chromium.org)*
  > \*\*Sources:\*\* \[W3C WebAudio GitHub Issue #2218\](https://github.com/WebAudio/web-audio-api/issues/2218) & \[Chromium Bug #40140417\](https://issues.chromium.org/issues/40140417) \*\*Summary & Insights:\*\* Standard discussions s...
- [Changeset 268893 – WebKit](https://trac.webkit.org/changeset/268893/webkit) *(trac.webkit.org)*
  > The issue is that the &lt;strong&gt;AudioContext&#x27;s state gets updated asynchronously when the page suspends or resume rendering&lt;/strong&gt;, as per specification.

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebAudio/web-audio-api/issues/2218) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [AudioContext async state transitions Demo](https://blogs.igalia.com/blee/codecamp/audio_context_state_transition_test)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-audio` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-audio) (via webstatus.dev) — stable: Chrome 92.6% · Edge 92.6% · Firefox 70.7% · Safari 84.4%; experimental: Chrome 94.1% · Edge 93.4% · Firefox 71.1% · Safari 90.2%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-audio`](https://webstatus.dev/features/web-audio), shared with 54 other ChromeStatus features*

- **Chrome usage:** 0.063% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/150))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 11 planned queries, 1 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "web-audio", shared with 54 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-audio": Chrome 92.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5124733904486400-voice-search-ui-on-chrome-for-android-google-app-voice-plate"></a>
### [Voice search UI on Chrome for Android (Google App Voice Plate)](https://chromestatus.com/feature/5124733904486400)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5124733904486400](https://chromestatus.com/feature/5124733904486400) · [chromestatuslite.com/feature/5124733904486400](https://chromestatuslite.com/feature/5124733904486400)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Updates the Omnibox and New Tab Page voice search experience on Chrome for Android to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available. Replaces the legacy Android system speech recognizer dialog for that flow while keeping existing enterprise controls intact. The AudioCaptureAllowed policy continues to govern voice search without requiring a new policy.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 40 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Voice search UI on Chrome for Android" "Google App Voice Plate""`
- **Analysis:** Shipping in Chrome 160 for Android, this update modernizes the Omnibox and New Tab Page voice search experience by delegating speech transcription to the Google App's Voice Plate UI when Google is set as the default search engine. Replacing the legacy Android system speech recognizer dialog, the feature maintains existing IT governance under the AudioCaptureAllowed enterprise policy without introducing new administrative overhead. Because this is an internal browser shell integration rather than a web-exposed platform API, browser consensus and web specification efforts are not applicable.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers do not need to take action or update website code, as this feature strictly modifies native browser UI behavior rather than JavaScript runtime APIs. Web teams building custom voice experiences on web pages should continue relying on standard Web Speech APIs with proper feature detection.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Updated Voice Search UI on Chrome for Android (Google App Voice Plate) — Chrome 160 — chrome platform showcase](https://chrome-platform-showcase.com/v160/updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) *(chrome-platform-showcase.com)*
  > Updated Voice Search UI on Chrome for Android (Google App Voice Plate) — Chrome 160 — chrome platform showcase v160 · miscellaneous · android · browser ui Updated Voice Search UI on Chrome for Android (Google App Voice P...
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5149597570826240?gate=6168985979715584) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [conformance — v160 · updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate](https://chrome-platform-showcase.com/v160/updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate/conformance) *(chrome-platform-showcase.com)*
  > conformance — v160 · updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate Skip to main content CP Chrome Platform Showcase &larr; back to v160 · updated-voice-search-ui-on-chrome-for-android-google-app-vo...
- [phonearena.com](https://www.phonearena.com/news/new-voice-search-ui-android-version-google-search_id177471) *(phonearena.com)*
  > Tech outlets like \*PhoneArena\* and \*Chrome Unboxed\* discuss this move as part of Google’s ongoing modernization of Android’s voice search interfaces Tying Chrome’s Omnibox voice transcription directly to the Google App's...

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (41 found across 10 planned queries, 0 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 1 verified)
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate"></a>
### [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](https://chromestatus.com/feature/5149597570826240)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5149597570826240](https://chromestatus.com/feature/5149597570826240) · [chromestatuslite.com/feature/5149597570826240](https://chromestatuslite.com/feature/5149597570826240)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Chrome on Android is updating its Omnibox and New Tab Page voice search experience to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available, replacing the legacy Android system speech recognizer dialog. Existing enterprise controls continue to apply: the AudioCaptureAllowed policy governs both the new and legacy voice search flows, so no new policy is required.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 30 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Chrome "Voice Plate" "AudioCaptureAllowed""`, `""Updated Voice Search UI on Chrome for Android" OR "Voice Plate" Chrome Android"`
- **Analysis:** This entry represents an internal browser UI integration rather than a web-exposed platform API, shipping in Chrome 160 on Android to route Omnibox and New Tab Page voice search to the Google App Voice Plate UI via Android activity intents. Because it is categorized as miscellaneous browser chrome integration rather than a web standard, it requires no specification work and continues to respect existing enterprise policies such as AudioCaptureAllowed. Browser consensus is non-applicable, as the change strictly impacts proprietary browser UI behavior when Google is set as the default search engine on Android.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web engineering teams do not need to make any code adjustments or run testing cycles, as this feature does not alter in-page behavior or the Web Speech API. Teams implementing voice input within web pages should continue relying on standard web media capture APIs paired with progressive enhancement.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5149597570826240?gate=6168985979715584) *(cr-status.appspot.com)*
  > Detailed as an internal Chromium/Blink change categorized as \*Miscellaneous/Browser UI Integration\* (rather than a web standard)
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/friction) *(chrome-platform-showcase.com)*
  > Technical developer notes emphasize testing constraints: because the feature relies on Android system intent resolution and the presence of the Google App, it cannot be verified in headless browser environments (such as ...
- [Chrome Platform Status](https://chromestatus.com/feature/5124733904486400) *(chromestatus.com)*
  > Chrome Platform Status

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (44 found across 10 planned queries, 0 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 2 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5152834368700416-html-install-element"></a>
### [HTML install element](https://chromestatus.com/feature/5152834368700416)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5152834368700416](https://chromestatus.com/feature/5152834368700416) · [chromestatuslite.com/feature/5152834368700416](https://chromestatuslite.com/feature/5152834368700416)
- **Specification:** [https://wicg.github.io/install-element](https://wicg.github.io/install-element)
- **Chromium Bug:** [https://issues.chromium.org/issues/454827186](https://issues.chromium.org/issues/454827186)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/install) (Chrome: `158`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`install`](https://webstatus.dev/features/install)*

#### 📝 Overview

Chrome can now trigger a request for the browser to install a web app, given a manifest URL and optional manifest ID. The \`&lt;install&gt;\` element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling \`beforeinstallprompt\` events. The element is launching in parallel with \[Web Install API\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5183481574850560), specifically the \`navigator.install()\` method, the imperative entry point to the same installation capability.   Admins can control this feature in either of two ways: 1. With enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), admins can disable user web app installs in general, including installs initiated via \`navigator.install()\` and &lt;install&gt;.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), admins can allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

> **Motivation:** The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-16; footprint 576 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Web Install API" OR "navigator.install" WebKit standards-positions"`, `""HTML install element" OR "install-element" WICG"`, `""install-element" mozilla standards-positions"`
- **Analysis:** The declarative HTML &lt;install&gt; element, co-developed by Google and Microsoft within the WICG and shipped enabled by default in Chrome and Edge 158, provides a standardized, browser-managed UI element for triggering both same-origin and cross-origin Progressive Web App installations. Built on the browser's Permission Element security architecture, it aims to eliminate clunky beforeinstallprompt handling and enable web-based app directories without direct JavaScript installation prompts. However, the feature faces stark cross-engine division, remaining exclusive to the Chromium ecosystem while lacking broader multi-vendor backing.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should treat the &lt;install&gt; element strictly as an optional progressive enhancement for Chromium users rather than a primary distribution path. Production apps must continue providing standard in-page guidance, fallback installation affordances, or conventional beforeinstallprompt handling to accommodate Safari and Firefox users.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Install web apps with the new HTML install element" (32 points, 14 comments).

#### ⚡ What Happened This Week

- 📰 **19 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48360474) — *Hacker News (32 pts, 14 comments)*
- 💬 [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48125969) — *Hacker News (3 pts, 0 comments)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Install API](https://github.com/WebKit/standards-positions/issues/463) [closed] `position: oppose`, `topic: app-like capabilities`, `from: Microsoft`
  > *Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."*
- **Mozilla:** [Web Install capability](https://github.com/mozilla/standards-positions/issues/1179) [open] `venue: Proposal`, `topic: API`, `team: DOM`
  > *Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."*

#### 📰 Ecosystem Blogs & Articles

- [Install web apps with the new HTML install element](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com · 2026-06-01T18:06:28Z)*
  > Not answered in TFA: What does it mean to &quot;install&quot; a web app in Chrome?
- [Making the web a better place to discover and install apps - Microsoft Edge Blog](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps) *(blogs.windows.com)*
  > Chromium-based browsers (led by collaboration between Google Chrome and Microsoft Edge) introduced the declarative \`&lt;install&gt;\` element alongside the imperative \`navigator.install()\` method Admins can disable user install...
- [Edge and Chrome 158 Add Web Install API for In-Page and Cross-Site PWA Installs](https://windowsforum.com/news/edge-and-chrome-158-add-web-install-api-for-in-page-and-cross-site-pwa-installs.456310) *(windowsforum.com)*
  > Chromium-based browsers (led by collaboration between Google Chrome and Microsoft Edge) introduced the declarative \`&lt;install&gt;\` element alongside the imperative \`navigator.install()\` method \*\*The Pitch:\*\* Microsoft highli...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Permission Element Architecture:\*\* \`&lt;install&gt;\` is part of the browser's "Permission Elements" family (alongside \`&lt;camera&gt;\`, \`&lt;microphone&gt;\`, and \`&lt;geolocation&gt;\`)
- [chromestatus.com](https://chromestatus.com/feature/5183481574850560) *(chromestatus.com)*
  > Admins can disable user installations entirely using the \`WebAppInstallByUserEnabled\` enterprise policy Sites and administrators can restrict usage across origins and embedded \`&lt;iframe&gt;\` environments using the \`web-app-i...
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > Sites and administrators can restrict usage across origins and embedded \`&lt;iframe&gt;\` environments using the \`web-app-installation\` Permissions Policy \*\*Administrative Impact:\*\* Coverage in enterprise blogs focuses on how I...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement &lt;strong&gt;Chromestatus&lt;/strong&gt; - https://chromestatus.com/&lt;strong&gt;feature/5152834368700416&lt;/strong&gt; Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6...
- [\[WebInstall\] Surface Inspector Issue in Devtools for same origin manfiests \[553428200\] - Chromium](https://issues.chromium.org/issues/553428200) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...

#### 📚 Platform Documentation & References

- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element) *(github.com)*
- [install-element/explainer-manifest-url.md at main · WICG/install-element · GitHub](https://github.com/WICG/install-element/blob/main/explainer-manifest-url.md) *(github.com)*
- [&lt;install&gt; HTML install element - HTML \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/install) *(developer.mozilla.org)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/pwa/install-web-app.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/pwa/install-web-app.md) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [HTML install element Demo](https://microsoftedge.github.io/Demos/pwa-install-element)
- [HTML install element Demo](https://kbhlee2121.github.io/pwa/web-install-manifest-url/only-elements.html)

#### 🌐 Web-features Group Context

*group-level data: web-features [`install`](https://webstatus.dev/features/install)*

- **Chrome usage:** 0.0004% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 12 planned queries, 35 verified) · `Google Search Grounding (gemini-3.8-flash)` (16 found, 15 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (8 found, 2 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "install", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "install" has no test results)* · `Sources cited by the AI synthesis` (8 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

---

<a id="5112398709129216-prerendering-cross-origin-iframes"></a>
### [Prerendering cross-origin iframes](https://chromestatus.com/feature/5112398709129216)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5112398709129216](https://chromestatus.com/feature/5112398709129216) · [chromestatuslite.com/feature/5112398709129216](https://chromestatuslite.com/feature/5112398709129216)
- **Specification:** [https://wicg.github.io/nav-speculation/prerendering.html](https://wicg.github.io/nav-speculation/prerendering.html)
- **Chromium Bug:** [https://issues.chromium.org/issues/440387014](https://issues.chromium.org/issues/440387014)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/speculation-rules) (Chrome: `109`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

#### 📝 Overview

Prerenders cross-origin iframes with an opt-in response header.    Browsers will now prerender all cross-origin frames if the top-level frame's HTTP response includes the Supports-Loading-Mode: prerender-cross-origin-frames.

> **Motivation:** By default, navigational prerendering delays the loading of all cross-origin iframes until the referring page activates the prerendered page.  However, there are some cases where cross-origin iframes are particularly important to an application, such that delaying them negates many of the benefits of prerendering.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-16; footprint 355 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Prerendering cross-origin iframes introduces an explicit server opt-in via the 'Supports-Loading-Mode: prerender-cross-origin-frames' HTTP response header to eliminate prerender delays for critical embedded content. Shipping enabled by default in Chromium browsers as of Chrome and Microsoft Edge 159, the capability resolves a major bottleneck for multi-domain architectures like embedded checkout flows and app shells. However, cross-browser consensus remains asymmetrical, with non-Chromium engines yet to formally implement or signal intent for the feature.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web engineering teams with mission-critical cross-origin embeds (such as payment gateways or embedded apps) can safely add the 'Supports-Loading-Mode: prerender-cross-origin-frames' header as a pure progressive enhancement. Because unsupported engines and legacy clients simply ignore the header and preserve default loading behavior, there is no regression risk when deploying it in production today.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Prerendering cross-origin iframes](https://github.com/WebKit/standards-positions/issues/636) [open] 
- **Mozilla:** [Prerendering cross-origin iframes](https://github.com/mozilla/standards-positions/issues/1376) [open] 
- **W3C TAG:** [Incubation: Prerendering cross-origin iframes](https://github.com/w3ctag/design-reviews/issues/1207) [closed] `Resolution: satisfied`, `Review type: CG early review`, `Venue: WICG`, `Topic: privacy`, `Missing: Multi-stakeholder support`
  > *Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."*

#### 📰 Ecosystem Blogs & Articles

- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-159-cross-origin-iframe-prerendering) *(azeemhassni.com)*
  > However, for applications relying on multi-domain architecture (e.g., app shells on subdomains, embedded checkout payment gateways, maps, or interactive code runners), deferring iframes eroded the speed benefit of preren...
- [Prerender pages in Chrome for instant page navigations  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/prerender-pages) *(developer.chrome.com)*
  > \*\*Article / Guide:\*\* \*Prerender pages in Chrome for instant page navigations\* Chrome’s documentation on the Speculation Rules API was updated to cover iframe behavior
- [Supports-Loading-Mode - Expert Guide to HTTP headers](https://http.dev/supports-loading-mode) *(http.dev)*
  > MDN documents \`prerender-cross-origin-frames\` as part of the experimental \`Supports-Loading-Mode\` header specification \`credentialed-prerender\`: Opts in same-site cross-origin prerendering with credentials
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Con...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...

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

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Supports-Loading-Mode) *(developer.mozilla.org)*
- [w3.org](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1207) *(tag-github-bot.w3.org)*
- [Prerendering cross-origin iframes · Issue #34 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/34) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/148.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/148.md) *(github.com)*
- [Prerendering cross-origin iframes · Issue #636 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/636) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speculation-rules` on [wpt.fyi](https://wpt.fyi/results?q=feature:speculation-rules) (via webstatus.dev) — stable: Chrome 75.7% · Edge 94% · Firefox 0% · Safari 13.5%; experimental: Chrome 76.1% · Edge 94.4% · Firefox 34.9% · Safari 27.2%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

- **Chrome usage:** 0.13% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/317))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/620)) · concerns: `complexity`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 12 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "speculation-rules", shared with 15 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speculation-rules": Chrome 75.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

---

<a id="5109900936085504-offlineaudiocontext-incremental-rendering"></a>
### [OfflineAudioContext incremental rendering](https://chromestatus.com/feature/5109900936085504)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5109900936085504](https://chromestatus.com/feature/5109900936085504) · [chromestatuslite.com/feature/5109900936085504](https://chromestatuslite.com/feature/5109900936085504)
- **Specification:** [https://webaudio.github.io/web-audio-api/#dom-offlineaudiocontext-startrendering](https://webaudio.github.io/web-audio-api/#dom-offlineaudiocontext-startrendering)
- **Chromium Bug:** [https://issues.chromium.org/issues/530596178](https://issues.chromium.org/issues/530596178)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/offline-audio-context-incremental-rendering) (Chrome: `158`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`offline-audio-context-incremental-rendering`](https://webstatus.dev/features/offline-audio-context-incremental-rendering)*

#### 📝 Overview

This feature adds an incremental rendering mechanism to OfflineAudioContext so that the audio graph data can be incrementally processed rather than allocating the whole audio buffer up front. By incrementally delivering the data using data chunks, there is no need to have high memory requirements for the user's machine when processing high amounts of data.

> **Motivation:** The OfflineAudioContext API works well for rendering small audio graphs, but it does not scale for larger projects because it allocates the full graph's AudioBuffer up front. For example, rendering a 2-hour video composition project in clipchamp.com in an OfflineAudioContext would require an extremely large AudioBuffer allocation.   The implication...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-16; footprint 270 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** OfflineAudioContext incremental rendering introduces chunk-based audio graph processing via an optional chunkSize argument in startRendering(), resolving critical memory allocation bottlenecks during long audio exports. Initiated by Microsoft engineers to solve out-of-memory crashes in web production tools like Clipchamp, the feature is enabled by default in Chromium 158. Multi-engine alignment is exceptionally strong, with Mozilla formally backing the specification and WebKit actively tracking implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt incremental rendering through feature detection to stream or persist audio chunks in memory-constrained workflows, while retaining the standard one-shot startRendering() call as a progressive fallback for Firefox and Safari.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "Mozilla position: \*\*positive\*\*. We plan to implement this. Bug: https://bugzilla.mozilla.org/show\_bug.cgi?id=2089657..."
- Standards Activity (W3C TAG): Latest discussion from @christianliebel: "@gabrielsanbrito @SteveBeckerMSFT Thanks for sending in your proposal. One question up front: Have you considered accepting \`chunkSize\` through an opt..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [OfflineAudioContext Incremental Rendering](https://github.com/WebKit/standards-positions/issues/724) [open] 
- **Mozilla:** [OfflineAudioContext Incremental Rendering](https://github.com/mozilla/standards-positions/issues/1456) [closed] `venue: W3C`, `position: positive`, `topic: API`
  > *Latest discussion from @padenot: "Mozilla position: \*\*positive\*\*. We plan to implement this. Bug: https://bugzilla.mozilla.org/show\_bug.cgi?id=2089657..."*
- **W3C TAG:** [Other Spec Review: OfflineAudioContext Incremental Rendering](https://github.com/w3ctag/design-reviews/issues/1282) [open] `Progress: in progress`, `Topic: media`, `Review type: later review`, `Venue: Web Audio WG`, `Focus: API design (pending)`, `Focus: Web architecture (pending)`
  > *Latest discussion from @christianliebel: "@gabrielsanbrito @SteveBeckerMSFT Thanks for sending in your proposal. One question up front: Have you considered accepting \`chunkSize\` through an opt..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2089657: Support incremental rendering in OfflineAudioContext](https://bugzilla.mozilla.org/show_bug.cgi?id=2089657) `[NEW]`
- **WebKit (Safari):** [Bug #332496: OfflineAudioContext should support close() and chunked startRendering](https://bugs.webkit.org/show_bug.cgi?id=332496) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/6UFBOKVfnyg/m/Tvwx7uvyDwAJ) *(groups.google.com)*
  > Historically, \`OfflineAudioContext\` required one-shot rendering where an \`AudioBuffer\` for the \*entire\* duration of the audio graph had to be allocated in memory up front For intensive web applications—such as in-browser...
- [caniwebview.com](https://caniwebview.com/features/web-feature-offline-audio-context-incremental-rendering) *(caniwebview.com)*
  > By providing a \`chunkSize\`, developers can process audio graph rendering incrementally in manageable chunks
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/8pFh6CVkSTo/m/CXX_RHVeAAAJ) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Blink Developer Discussions\* \*\*Summary:\*\* The Chromium team published the \*Intent to Prototype\* and subsequent \*Intent to Ship\* under the \`Blink&gt;WebAudio\` component (tracked under Ch...
- [caniuse.com](https://caniuse.com/wf-offline-audio-context-incremental-rendering) *(caniuse.com)*
  > The rollout landed across Chrome, Edge, and Android WebView (Chrome 158)
- [chromestatus.com](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > Release notes highlight incremental rendering as a key multimedia addition alongside media element CSS pseudo-classes
- [\[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17760.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Chromestatus Thu, 15 Oct 2026 16:46:46 -07...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17760.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Chromestatus Thu, 15 Oct 2026 16:46:46 -07...
- [\[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17318.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > \[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering Chromestatus Thu, 27 Aug 2026 14...
- [\[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17775.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Alex Russell Mon, 19 Oct 2026 11:1...
- [Re: \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17788.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > Re: \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Mike Taylor Mon, 19 Oct 20...
- [Other Spec Review: · Issue #1282 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1282) *(github.com · 2026-09-24T02:01:32)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5109900936085504&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [OfflineAudioContext Incremental Rendering · Issue #4473 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4473) *(github.com)*
- [Web Audio API 1.1](https://www.w3.org/TR/webaudio-1.1) *(w3.org)*
- [github.com](https://github.com/mdn/browser-compat-data/blob/main/api/OfflineAudioContext.json) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/724) *(github.com)*
- [OfflineAudioContext incremental rendering · Issue #966 · web-platform-dx/developer-signals · GitHub](https://github.com/web-platform-dx/developer-signals/issues/966) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [OfflineAudioContext incremental rendering Demo](https://gabrielsanbrito.github.io/demo_pages/oac-incremental-rendering)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (2 found, 2 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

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

- **Momentum:** **Quiet** (0 points since 2026-11-16; footprint 240 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"AccentColor AccentColorText follows accent color value"`, `"mozilla standards-positions AccentColor accent-color"`
- **Analysis:** Following resolutions in the CSS Working Group and updates to CSS Color Module Level 4, the system color keywords \`AccentColor\` and \`AccentColorText\` are being updated across engines to dynamically resolve to the element's effective computed \`accent-color\` property. Chromium has slated this alignment to ship enabled by default in Chrome 159, resolving historical friction where keywords fell back to static platform blue to prevent OS fingerprinting. Cross-engine consensus is strong, enabling developers to easily coordinate custom UI components with native form controls while receiving built-in accessible contrast pairings.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should begin testing this pairing in preview channels and use it under progressive enhancement, supplying CSS variable fallbacks for legacy browsers that still resolve \`AccentColor\` to generic hardcoded values. Full reliance on these keywords across production design systems should wait until cross-engine Baseline interoperability is formalized.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\[CSS Color Module Level 4\] AccentColor takes its value from accent-color](https://github.com/mozilla/standards-positions/issues/1438) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."*

#### 📰 Ecosystem Blogs & Articles

- [Accent Color \| blog.damato.design](https://blog.damato.design/posts/accent-color) *(blog.damato.design)*
  > In CSS, the \`accent-color\` property has long allowed developers to tint native form controls (checkboxes, radio buttons, sliders, progress bars) Historically, browsers returned a static, hardcoded fallback (often a defau...
- [loaiamr.com](https://www.loaiamr.com/blog/accentcolor-follows-accent-color-chrome-159) *(loaiamr.com)*
  > In CSS, the \`accent-color\` property has long allowed developers to tint native form controls (checkboxes, radio buttons, sliders, progress bars) Meanwhile, \`AccentColor\` and \`AccentColorText\` are standardized \`&lt;system-co...
- [accent-color and AccentColor](https://olliewilliams.xyz/blog/accentcolor-and-accent-color) *(olliewilliams.xyz)*
  > Historically, browsers returned a static, hardcoded fallback (often a default blue like \`rgb(0, 117, 255)\`) for \`AccentColor\` to prevent browser fingerprinting, completely ignoring any custom \`accent-color\` declarations ...
- [youtube.com](https://m.youtube.com/shorts/SYwHgTu-xXw) *(m.youtube.com)*
  > \*\*\`AccentColorText\`\*\* automatically resolves to an accessible, contrasting foreground text color relative to \`AccentColor\` \*\*WebKit (Safari):\*\* Underlying patches and resolutions have landed in WebKit trunk, with broad c...
- [chromestatus.com](https://chromestatus.com/feature/5068127364186112) *(chromestatus.com)*
  > The Chrome team noted that previously, \`AccentColor\` was decoupled from author styles due to fingerprinting mitigations on OS-level accents \*\*Firefox:\*\* Gecko supported the keyword early on, and standardization discussio...
- [\[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17852.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color 'Alexander Kyereboah' ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17852.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color 'Alexander Kyereboah' ...
- [Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17876.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Chris ...
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appear...
- [\`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1361) *(github.com · 2026-09-04T11:29:22)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or windo...
- [\[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17864.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Alex Russell T...

#### 📚 Platform Documentation & References

- [New feature: \`AccentColor\` reflects the computed value of \`accent-color\` · Issue #4285 · web-platform-dx/web-features](https://github.com/web-platform-dx/web-features/issues/4285) *(github.com)*
- [\`AccentColor\` & \`AccentColorText\` follows \`accent-color\` value · Issue #1763 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1763) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1438) *(github.com)*
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)*
- [\`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1361) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [AccentColor & AccentColorText follows accent-color value Demo](https://kyerebo.github.io/demos/system-accent-color/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 11 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5174965228929024-css-custom-highlight-universal-selector-highlight"></a>
### [CSS Custom Highlight Universal Selector ::highlight(\*)](https://chromestatus.com/feature/5174965228929024)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5174965228929024](https://chromestatus.com/feature/5174965228929024) · [chromestatuslite.com/feature/5174965228929024](https://chromestatuslite.com/feature/5174965228929024)
- **Specification:** [https://drafts.csswg.org/css-pseudo-4/#selectordef-highlight-highlight-name-selector](https://drafts.csswg.org/css-pseudo-4/#selectordef-highlight-highlight-name-selector)
- **Chromium Bug:** [https://issues.chromium.org/issues/408003366](https://issues.chromium.org/issues/408003366)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Support`

#### 📝 Overview

Introduces a universal selector for custom highlights, ::highlight(\*), which matches the highlight pseudo-elements of all custom highlights regardless of their name.   The \* argument contributes zero specificity, so its declarations act as a base style that rules naming a specific highlight override through the cascade.

> **Motivation:** Styling shared properties across custom highlights requires repeating the same declarations for every registered name. The CSSWG resolved to allow ::highlight(\*).

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-16; footprint 230 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS Custom Highlight Universal Selector ::highlight(\*) standardizes a wildcard pseudo-element that applies base styles across all registered custom highlights with zero specificity. Formally resolved in the W3C CSS Working Group and shipped by default in Chrome 158, the feature is backed by unanimous multi-engine consensus and provides an ergonomic foundation for styling rich text ranges. Developer reception is strongly favorable, particularly among authors building text editors, syntax highlighters, and collaborative search tools.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams utilizing the CSS Custom Highlight API should adopt ::highlight(\*) as a progressive enhancement to define shared baseline styles like text decoration or base background colors. Because older browser engines will drop unsupported selector rules, ensure ::highlight(\*) declarations are isolated from legacy named highlight rules or guarded with @supports selector(::highlight(\*)).
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."
- Standards Activity (Mozilla): Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/WebKit/standards-positions/issues/728) [closed] `position: support`
  > *Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."*
- **Mozilla:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/mozilla/standards-positions/issues/1460) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."*

#### 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/css-highlight-universal-selector-chrome-158) *(alexanderburgos.netlify.app)*
  > \*\*How it works:\*\* Instead of requiring developers to write an explicit pseudo-element rule for every registered highlight name (such as \`::highlight(search-result)\` or \`::highlight(syntax-keyword)\`), \`::highlight(\*)\` act...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Specificity & Cascading:\*\* The \`\*\` wildcard contributes \*\*zero specificity\*\* As a result, its declarations serve as a default base theme (e.g., standard text color, background, or text decoration) that can be overridde...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LnHHs0PI4l0/m/wumZTYqjAgAJ) *(groups.google.com)*
  > \*\*Announcement / Intent to Ship:\*\* Chrome introduced \`::highlight(\*)\` in Chrome 158
- [bsky.app](https://bsky.app/profile/lukewarlow.dev) *(bsky.app)*
  > The feature entry was shepherded by contributors (including Luke Warlow) to streamline highlight styling Originating in W3C CSSWG Issue #9091 (\*"Add a pseudo-element to style all highlight pseudo-elements"\*), developers ...
- [github.io](https://mozilla.github.io/standards-positions/?ref=zacharyschneider.ca) *(mozilla.github.io)*
  > \*\*Mozilla:\*\* Formally marked their position as \*\*"positive"\*\* regarding the addition of \`::highlight(\*)\` to CSS Pseudo-Elements Level 4, citing ergonomic consistency with existing universal selectors and simplifying scri...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/css-custom-highlight-universal-selector-highlight) *(chrome-platform-showcase.com)*
  > Tutorials highlight that \`::highlight(\*)\` bridges the gap between JavaScript dynamic registration and CSS design systems without polluting DOM nodes with \`&lt;mark&gt;\` or \`&lt;span&gt;\` elements

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chrome...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17730.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Alex Rus...
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with anoth...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) ...

#### 📚 Platform Documentation & References

- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/9091) *(github.com)*
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #1460 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1460) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 11 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 4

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

- **Momentum:** **Quiet** (-10 points since 2026-11-16; footprint 240 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""datagramsReadableType" site:groups.google.com/a/chromium.org"`, `""datagramsReadableType" webtransport"`, `""datagramsReadableType" w3c webtransport"`
- **Analysis:** The WebTransportOptions.datagramsReadableType constructor option standardizes how incoming datagram streams are exposed, establishing an ordinary ReadableStream as the default to safeguard packet boundaries and zero-length datagrams. Real-time applications requiring zero-copy reads and minimal garbage collection overhead can explicitly opt into a readable byte stream by setting datagramsReadableType to 'bytes' for Bring Your Own Buffer (BYOB) reading. Cross-browser consensus is solid, with Chromium and Edge shipping the option in milestone 159, Firefox adopting the specification in version 160, and WebKit landing the behavior in its main branch.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit existing WebTransport implementations immediately: if your client invokes getReader({ mode: 'byob' }) on incoming datagrams, explicitly pass datagramsReadableType: 'bytes' in the WebTransport constructor to avoid runtime reader errors. Applications reading ordinary discrete packet chunks require no changes and will benefit from guaranteed datagram boundary preservation.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [docs.rs](https://docs.rs/xwt-web/latest/xwt_web/enum.DatagramsReader.html) *(docs.rs)*
  > Historically, browser implementations varied in whether incoming datagram streams were treated as standard chunk streams or readable byte streams, sometimes allowing BYOB ("Bring Your Own Buffer") reading without explici...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/p5sFncucclA/m/jdwasua9BAAJ) *(groups.google.com)*
  > The \*\*\`datagramsReadableType\`\*\* option standardizes and clarifies this behavior \*\*References:\*\* \*Intent to Prototype / Intent to Ship: WebTransport Datagram readable stream type\*
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > This allows developers to allocate reusable memory buffers (typically 64 KiB, matching the recommended maximum QUIC datagram frame size) and eliminate high-frequency garbage collection overhead \*\*References:\*\* Trade Assi...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/YhDFkhtM8Hk/m/Dcwpt5UTCQAJ) *(groups.google.com)*
  > \*\*References:\*\* \*Intent to Prototype / Intent to Ship: WebTransport Datagram readable stream type\*
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \*\*References:\*\* \*Microsoft Edge 159 Release Notes (Web Platform)\* The notes guide developers migrating low-latency applications to explicitly pass the option to retain BYOB functionality
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848/activity) *(chromestatus.com)*
  > \*\*WebTransport & Interop Efforts:\*\* Standardizing this option was a key community request in cross-engine compatibility discussions and Interop initiatives, as differing datagram stream behaviors had been a notable sourc...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17452.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram readable stream type Chromestatus Mon, 14 Sep 2026 ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 ...

#### 📚 Platform Documentation & References

- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream: readable property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/readable) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [github.com](https://github.com/colocohen/quico) *(github.com)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="4886345347629056-object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed"></a>
### [object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](https://chromestatus.com/feature/4886345347629056)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4886345347629056](https://chromestatus.com/feature/4886345347629056) · [chromestatuslite.com/feature/4886345347629056](https://chromestatuslite.com/feature/4886345347629056)
- **Specification:** [https://html.spec.whatwg.org/multipage/rendering.html#embedded-content-rendering-rules](https://html.spec.whatwg.org/multipage/rendering.html#embedded-content-rendering-rules)
- **Chromium Bug:** [https://issues.chromium.org/41302806](https://issues.chromium.org/41302806)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/object-fit) (Chrome: `32`, Firefox: `36`, Safari: `10`) · *group-level data: web-features [`object-fit`](https://webstatus.dev/features/object-fit)*

#### 📝 Overview

SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned inside the element's content box according to the CSS object-fit and object-position properties, the same way &lt;img&gt; content is.  Previously Chrome ignored both properties for embedded SVG documents and always stretched the document viewport to the whole content box.

> **Motivation:** Authors use object-fit and object-position to control how replaced content is scaled and placed inside its box.  https://drafts.csswg.org/css-images-3/#the-object-fit https://drafts.csswg.org/css-images-3/#the-object-position  Currently, Chrome applies them to images and videos but ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;, ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-10 points since 2026-11-16; footprint 190 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** Applying CSS object-fit and object-position to SVG documents inside &lt;object&gt; and &lt;embed&gt; tags resolves a long-standing layout discrepancy where embedded vector documents were historically forced to stretch rather than behave as standard replaced elements. Spearheaded by Igalia and enabled by default in Chromium 158, the change aligns the behavior of interactive SVG embeds directly with standard &lt;img&gt; tags. With Firefox already supporting this behavior and WebKit landing implementation in trunk, cross-engine interoperability for embedded SVG scaling is now firmly established.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can begin using object-fit and object-position directly on &lt;object&gt; and &lt;embed&gt; tags, relying on progressive enhancement since the default initial values preserve existing behavior. For user bases retaining legacy Safari releases, retain defensive container sizing or internal SVG preserveAspectRatio attributes as fallbacks while the latest WebKit builds roll out to stable channels.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LTBpnJ0nhoc/m/BNpe8mFICgAJ) *(groups.google.com)*
  > The web platform feature \*\*"object-fit and object-position apply to SVG documents in \`&lt;object&gt;\` and \`&lt;embed&gt;\`"\*\* addresses a long-standing layout inconsistency in browser rendering engines Historically, when SVG document...
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/4886345347629056/activity) *(img968-dot-cr-status.appspot.com)*
  > Championed and implemented by Igalia (Felipe Erias) under the runtime flag \`SVGEmbeddedAsReplacedElement\`
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome for Developers / Microsoft Edge Documentation\* Enabled by default across Desktop, Android, and WebView starting in Chromium 158
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Source:\*\* \*Chrome for Developers / Microsoft Edge Documentation\* Enabled by default across Desktop, Android, and WebView starting in Chromium 158
- [gigazine.net](https://gigazine.net/gsc_news/en/20261118-google-chrome-158) *(gigazine.net)*
  > Included in the CSS & SVG updates alongside related alignment features (e.g., SVG \`textPath\`'s \`side\` attribute and CSS custom highlight selector \`::highlight(\*)\`)
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed/focal-point-cropper) *(chrome-platform-showcase.com)*
  > The release notes highlight that developers can now seamlessly toggle between \`object-fit: cover\` and focal-point alignment for dynamic or responsive SVG components loaded with interactive object tags

#### 📚 Platform Documentation & References

- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2091628) *(bugzilla.mozilla.org)*
- [object-fit CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 45.7% · Edge 45.7% · Firefox 96.4% · Safari 42.9%; experimental: Chrome 97.9% · Edge 97.1% · Firefox 96.4% · Safari 96.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 11 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "object-fit", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "object-fit": Chrome 45.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-10 points since 2026-11-16; footprint 160 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Scroll snap for single-axis scroll containers enables elements configured to scroll along only one axis (such as using 'overflow: auto clip') to process snap alignments strictly on that scrollable axis while propagating perpendicular snap alignments up to the nearest ancestor scroll container. Shipped by default in Chromium 159 (covering Chrome and Microsoft Edge), this resolves a long-standing limitation where a nested single-axis scroller swallowed two-dimensional snap coordinates and broke ancestor snapping. While the feature completes a crucial puzzle piece alongside single-axis scrolling and scroll-driven animations, cross-engine interoperability is still nascent as Mozilla and WebKit evaluate the specification updates.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat this feature as a progressive enhancement: author your multi-axis snap targets cleanly with standard 'scroll-snap-align' declarations, but test fallback behavior in Firefox and Safari where the clipped axis may still fail to propagate to parent scrollers until broad multi-engine support lands.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open] `topic: css`, `venue: W3C CSS WG`
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open] `topic: CSS`
  > *Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **WebKit (Safari):** [Bug #335632: \[css-scroll-snap\] Snap areas inside a single-axis scroll container should snap the nearest scroll container in each axis](https://bugs.webkit.org/show_bug.cgi?id=335632) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Ready for developer testing: Single-axis scroll containers  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/single-axis-scroll-containers-ready-for-testing) *(developer.chrome.com)*
  > Historically, CSS scroll containers were effectively two-dimensional Even when developers configured a single axis to scroll (e.g., \`overflow-x: auto; overflow-y: clip\`), the scroll snapping mechanism captured \`scroll-sn...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Because the container could not scroll on the clipped axis, alignment on that axis would break or get swallowed \*\*Microsoft Edge 159 Web Platform Notes\*\*
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Snap alignment declarations for the perpendicular, non-scrolling axis \*\*propagate upward\*\* to the nearest ancestor scroll container that scrolls in that direction (such as an outer vertical wrapper or the document viewpo...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/scroll-snap-for-single-axis-scroll-containers/writing-mode-handoff) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Showcase & Explainer Demos\*\* Google's explainer repository (\`explainers-by-googlers/single-axis-scroll-snap\`) provides live test probes demonstrating scroll hand-offs and edge cases like writing-mode in...
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > This feature lets a &lt;strong&gt;single-axis scroll container&lt;/strong&gt; (for example, one with overflow: auto clip) handle &lt;strong&gt;scroll snap&lt;/strong&gt; area propagation and alignment separately for each axis.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Feedback so far: Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5086608215900160&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [GitHub - explainers-by-googlers/single-axis-scroll-containers: Single-Axis Scroll Containers explainer · GitHub](https://github.com/explainers-by-googlers/single-axis-scroll-containers) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/blob/master/css-scroll-snap-1/Overview.bs) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #712 · WebKit/standards-positions](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 91.4% · Edge 88.2% · Firefox 83.3% · Safari 69.9%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 83.3% · Safari 74.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- **Chrome usage:** 0.22% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-snap", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-snap": Chrome 91.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

---

<a id="5094058497277952-webtransport-reliability-attributes"></a>
### [WebTransport reliability attributes](https://chromestatus.com/feature/5094058497277952)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5094058497277952](https://chromestatus.com/feature/5094058497277952) · [chromestatuslite.com/feature/5094058497277952](https://chromestatuslite.com/feature/5094058497277952)
- **Specification:** [https://www.w3.org/TR/webtransport/#dom-webtransport-reliability](https://www.w3.org/TR/webtransport/#dom-webtransport-reliability)
- **Chromium Bug:** [https://issues.chromium.org/issues/545636884](https://issues.chromium.org/issues/545636884)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds the WebTransport.reliability instance attribute and static WebTransport.supportsReliableOnly attribute. These APIs indicate whether the user agent supports WebTransport over exclusively reliable connections and whether an established session supports unreliable transport such as datagrams.  In Chromium, reliability initially returns "pending" and changes to "supports-unreliable" after an HTTP/3 WebTransport connection is established.  Since Chromium does not currently support HTTP/2 fallback,  WebTransport.supportsReliableOnly returns false; any successfully established session uses HTTP/3 and supports unreliable datagrams.

> **Motivation:** WebTransport may operate over connections with different reliability capabilities. Applications such as games, interactive media, and real-time collaboration tools need to know whether unreliable datagrams are available before selecting their transport strategy.  WebTransport.supportsReliableOnly  reports whether the user agent supports WebTranspor...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-10 points since 2026-11-16; footprint 150 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""WebTransport.reliability" mozilla webkit"`, `""WebTransport" "supportsReliableOnly" OR "reliability""`, `""supportsReliableOnly" webtransport w3c"`
- **Analysis:** Standardized in the W3C WebTransport specification and enabled by default in Chromium 158, the WebTransport.reliability instance attribute and static WebTransport.supportsReliableOnly property provide explicit capability introspection for unreliable datagrams versus reliable-only transports. Because Chromium implements WebTransport exclusively over HTTP/3 without an HTTP/2 fallback, supportsReliableOnly returns false, and connected sessions resolve from pending to supports-unreliable. This additive surface eliminates transport ambiguity and strengthens baseline feature detection across the web platform.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt transport.reliability after awaiting transport.ready to conditionally branch between datagram streams and reliable streams, while querying WebTransport.supportsReliableOnly before connection attempts to anticipate fallback requirements. Maintain a WebSocket or WebRTC fallback strategy for environments where HTTP/3 UDP traffic remains filtered.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromium.org](https://issues.chromium.org/545636884) *(issues.chromium.org)*
  > The property transitions from \`"pending"\` before the \`transport.ready\` promise settles In Chromium-based browsers (Chrome, Edge), \`supportsReliableOnly\` currently returns \`false\` because Chromium only implements WebTrans...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LICroph4k24/m/1nkIrQ1eAQAJ) *(groups.google.com)*
  > The property transitions from \`"pending"\` before the \`transport.ready\` promise settles \*\*Low Activation Risk:\*\* Considered a clean, additive API that doesn't break backward compatibility or require server-side protocol a...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Sources:\*\* \*Chrome 158 Release Notes\* & \*Microsoft Edge 158 Web Platform Release Notes\* The release notes clarify that while the static \`supportsReliableOnly\` is exposed on the global object, Chromium-based engines ret...
- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)*
  > The attributes &lt;strong&gt;report whether an implementation or session supports exclusively reliable&lt;/strong&gt; or &lt;strong&gt;unreliable WebTransport&lt;/strong&gt;, which is already observable through the available WebTransport APIs.
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17711.html) *(mail-archive.com)*
  > It does not introduce a new &gt;&gt; &lt;strong&gt;API&lt;/strong&gt; design or Chromium-specific extension &gt;&gt; &gt;&gt; \*TAG review status\* &gt;&gt; Not applicable &gt;&gt; &gt;&gt; \*Goals for experimentation\* &gt;&gt; None &g...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700...

#### 📚 Platform Documentation & References

- [WebTransport: supportsReliableOnly static property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/supportsReliableOnly_static) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/supportsreliableonly_static/index.md?plain=1) *(github.com)*
- [WebTransport: reliability property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/reliability) *(developer.mozilla.org)*
- [Weekly hardening: v158 coverage (::highlight(\*), WebTransport reliability) + MDN-shape upgrades by PaulKinlan · Pull Request #18 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/18) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5172548013916160-html-in-canvas"></a>
### [HTML-in-canvas](https://chromestatus.com/feature/5172548013916160)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5172548013916160](https://chromestatus.com/feature/5172548013916160) · [chromestatuslite.com/feature/5172548013916160](https://chromestatuslite.com/feature/5172548013916160)
- **Specification:** [https://github.com/whatwg/html/pull/11588](https://github.com/whatwg/html/pull/11588)
- **Chromium Bug:** [https://crbug.com/500967896](https://crbug.com/500967896)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Support`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/canvas-html) (Chrome: `157`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`canvas-html`](https://webstatus.dev/features/canvas-html)*

#### 📝 Overview

HTML-in-canvas enables customizing the rendering of html using canvas with new primitives to manage canvas layout, drawing capabilities, rendering events for DOM-to-canvas synchronization, and geometry update capabilities for canvas-to-DOM synchronization.

> **Motivation:** High-performance web applications rely on &lt;canvas&gt; for control over rendering that goes beyond standard HTML/CSS. However, by using &lt;canvas&gt;, they lose all the rich, built-in features of the web platform, including: \* Advanced formatting, such as styled multi-line text. \* Interactivity, such as copy&paste, forms, and text selection. \* Accessibility...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-13 points since 2026-11-16; footprint 1813 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"HTML-in-canvas WICG site github.com"`, `"HTML in canvas whatwg pull 11588"`, `"HTML in canvas webkit standards position mozilla"`
- **Analysis:** HTML-in-canvas has officially shipped enabled by default in Chromium 157, bridging a long-standing gap between canvas/WebGL/WebGPU performance and native DOM features like accessibility, text selection, and forms. While developer interest is surging for creative tools and rich 3D interfaces, cross-browser interoperability remains limited because the specification in the WHATWG HTML repository is still maturing. Safari and Firefox have not yet shipped implementations, keeping the API in limited baseline availability despite broad recognition of the problem it solves.

**Key Recommendations & Takeaways:**
- Actionable Advice: Production web teams should not rely on HTML-in-canvas as a core rendering dependency until Safari and Firefox deliver stable support. Instead, treat it as a progressive enhancement or experiment within Chromium 157+, while leveraging DOM-snapshotting libraries or polyfills where fallback support across non-Chromium browsers is mandatory.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @gsiener: "Adding a use case in support of marking this \`position: support\`.  We build a collaborative, infinite-canvas web app where users place interactive car..."
- Standards Activity (Mozilla): Latest discussion from @nical: "Another concern was brought up recently in a discussion with web-standards folks at mozilla:  HTML-in-canvas is violating the principle that JS should..."
- Community package available: \[@underglass/html-in-canvas-polyfill\](https://www.npmjs.com/package/@underglass/html-in-canvas-polyfill) (v1.0.0) for progressive enhancement.
- Verified community discussion on Hacker News: "HTML-in-Canvas" (222 points, 116 comments).

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [HTML-in-Canvas](https://news.ycombinator.com/item?id=44772177) — *Hacker News (222 pts, 116 comments)*
- 💬 [The HTML-in-Canvas API origin trial](https://news.ycombinator.com/item?id=50200164) — *Hacker News (123 pts, 63 comments)*
- 💬 [HTML-in-Canvas Demos](https://news.ycombinator.com/item?id=48201222) — *Hacker News (67 pts, 28 comments)*
- 💬 [Show HN: HN topics bar chart race, I use HTML-in-Canvas 3D(need Chrome 157+)](https://news.ycombinator.com/item?id=50648189) — *Hacker News (5 pts, 1 comments)*
- 💬 [The HTML-in-Canvas API \[video\]](https://news.ycombinator.com/item?id=48251645) — *Hacker News (5 pts, 0 comments)*
- 💬 [Google Introduces HTML-in-Canvas API: Accessible UI Meets WebGL / WebGPU](https://news.ycombinator.com/item?id=48247368) — *Hacker News (4 pts, 1 comments)*
- 💬 [vgpu and HTML-in-Canvas](https://news.ycombinator.com/item?id=49477838) — *Hacker News (4 pts, 0 comments)*
- 💬 [HTML-in-Canvas: Draw live DOM subtrees directly into 2D, WebGL, or WebGPU canvas](https://news.ycombinator.com/item?id=50541484) — *Hacker News (3 pts, 0 comments)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[HTML\] html-in-canvas](https://github.com/WebKit/standards-positions/issues/630) [closed] `position: support`, `topic: accessibility`, `topic: html`, `venue: WHATWG HTML Workstream`, `venue: WICG`, `from: Google`
  > *Latest discussion from @gsiener: "Adding a use case in support of marking this \`position: support\`.  We build a collaborative, infinite-canvas web app where users place interactive car..."*
- **Mozilla:** [HTML-in-Canvas](https://github.com/mozilla/standards-positions/issues/1076) [open] `topic: API`, `team: Graphics`
  > *Latest discussion from @nical: "Another concern was brought up recently in a discussion with web-standards folks at mozilla:  HTML-in-canvas is violating the principle that JS should..."*
- **W3C TAG:** [Incubation: \[HTML\] html-in-canvas](https://github.com/w3ctag/design-reviews/issues/1204) [open] `Progress: in progress`, `Venue: WHATWG`, `Review type: CG early review`, `Venue: WICG`, `Missing: Multi-stakeholder support`, `Meeting: Eurasia`
  > *Latest discussion from @progers: "&gt; We are very supportive of the goals of this proposal, which is well written. It's good to see privacy considerations addressed. But the proposal req..."*
- **W3C TAG:** [\[HTML\] Canvas place element](https://github.com/w3ctag/design-reviews/issues/997) [closed] `Venue: WHATWG`, `Venue: WICG`, `Resolution: overtaken`, `Focus: API design (pending)`, `Focus: Web architecture (pending)`, `Focus: Security (pending)`, `Focus: Privacy (pending)`, `Focus: Accessibility (pending)`, `Focus: Internationalization (pending)`
  > *Latest discussion from @progers: "We've made significant updates since this was originally filed, so I've created a new TAG issue at https://github.com/w3ctag/design-reviews/issues/120..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2093430: \[meta\] Implement HTML-in-canvas](https://bugzilla.mozilla.org/show_bug.cgi?id=2093430) `[NEW]`
- **WebKit (Safari):** [Bug #316240: \[HTML-in-Canvas\] Implement HTML-in-Canvas](https://bugs.webkit.org/show_bug.cgi?id=316240) `[NEW]`
- **WebKit (Safari):** [Bug #316244: \[HTML-in-Canvas\] Blockify style "display" and force style "position" for canvas descendants](https://bugs.webkit.org/show_bug.cgi?id=316244) `[NEW]`
- **WebKit (Safari):** [Bug #316246: \[HTML-in-Canvas\] Implement ElementImage and HTMLCanvasElement.captureElementImage()](https://bugs.webkit.org/show_bug.cgi?id=316246) `[NEW]`

#### 📦 Polyfills & NPM Ecosystem

- [@remotion/canvas-capture](https://www.npmjs.com/package/@remotion/canvas-capture) `v4.0.502` — Capture HTML-in-canvas content as a video
- [@types/dom-html-in-canvas](https://www.npmjs.com/package/@types/dom-html-in-canvas) `v0.0.0` — TypeScript definitions for dom-html-in-canvas
- [@underglass/html-in-canvas-polyfill](https://www.npmjs.com/package/@underglass/html-in-canvas-polyfill) `v1.0.0` *(Verified Polyfill)* — Polyfill for the WICG HTML-in-Canvas proposal (drawElementImage, paint events, ElementImage).
- [@giuseppe-scotto-lavina/html-in-canvas-polyfill](https://www.npmjs.com/package/@giuseppe-scotto-lavina/html-in-canvas-polyfill) `v1.0.5` *(Verified Polyfill)* — Polyfill for the proposed HTML-in-Canvas API (content="drawable", drawElementImage, the paint event) over a live DOM, for desktop Chrome, Firefox 155+ and Safari 27+, Chrome for Android 130+ and Safari on iPadOS 26+ (iOS 26+ admitted, not yet qualified on
- [liquid-in-canvas](https://www.npmjs.com/package/liquid-in-canvas) `v0.7.1` — Liquid glass for live HTML, rendered with HTML-in-Canvas and WebGPU.

#### 📰 Ecosystem Blogs & Articles

- [The HTML-in-Canvas API origin trial](https://developer.chrome.com/blog/html-in-canvas-origin-trial) *(developer.chrome.com · 2026-10-22T19:54:04Z)*
  > Back in the WebVR days the sentiment was we can never do this because security.In my experience with standards bodies&#x2F;Chrome, anything outside of the owning company&#x27;s product goals is &quot;no, because security...
- [HTML-in-Canvas Demos](https://github.com/GoogleChromeLabs/css-web-ui-demos/blob/main/html-in-canvas/awesome-html-in-canvas.md) *(github.com · 2026-05-19T23:49:03Z)*
  > HTML-in-Canvas-in-HTML. Yo dawg.
- [Show HN: HN topics bar chart race, I use HTML-in-Canvas 3D(need Chrome 157+)](https://iantpe.github.io/hn-topic-race/?cat=langHist) *(iantpe.github.io · 2026-11-25T22:01:05Z)*
  > I inspired by &quot;Hacker Trends,&quot; I wanted to show the capabilities of &quot;HTML-in-Canvas 3D.&quot; So, I created the &quot;HN Topics Bar Chart Race.&quot; You can drag the timeline, and click on terms to see th...
- [The HTML-in-Canvas API \[video\]](https://www.youtube.com/watch?v=TUtKGTeFWjQ) *(youtube.com · 2026-05-23T21:19:41Z)*
- [Google Introduces HTML-in-Canvas API: Accessible UI Meets WebGL / WebGPU](https://www.webgpu.com/news/google-html-in-canvas-webgl-webgpu) *(webgpu.com · 2026-05-23T13:11:37Z)*
  > &gt; Google&gt; Accessible UIContradiction in terms.  How many years Google needs to put an &quot;ok&quot; or &quot;cancel&quot; button on a modal dialog box instead of wasting every time 5 seconds of my life ?
- [vgpu and HTML-in-Canvas](https://html-in-canvas.dev/demos/vgpu-shader) *(html-in-canvas.dev · 2026-08-28T12:56:50Z)*

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: HTML-in-canvas](http://www.mail-archive.com/blink-dev@chromium.org/msg17593.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > \[blink-dev\] Intent to Ship: HTML-in-canvas Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML-in-canvas Chromestatus Wed, 30 Sep 2026 06:10:27 -0700 Contact emails \[email&#160;protected\] , \[email&#160...
- [Intent to Extend Experiment: HTML-in-canvas](https://groups.google.com/a/chromium.org/g/blink-dev/c/cxkQWH6zjW0/m/WDT4Qe65AwAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Intent to Extend Experiment: HTML-in-canvas Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Expe...
- [Chrome Ships HTML-in-Canvas: Closing The Loop!](https://www.i-programmer.info/news/191-htmlcss/19292-chrome-ships-html-in-canvas-closing-the-loop.html) *(i-programmer.info)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Chrome Ships HTML-in-Canvas: Closing The Loop! Chrome Ships HTML-in-Canvas: Closing The Loop! Written by Ian Elliot Wednesday, 18 November 2026 If you want proof that the world of software is insane, you need look no fur...
- [Intent to Prototype: canvas placeElement()](https://groups.google.com/a/chromium.org/g/blink-dev/c/ingR7ZCigUA) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5172548013916160?gate=6290777780256768&lt;/strong&gt; This intent message was generated by Chrome Platform Status.
- [HTML-in-canvas \[500967896\] - Chromium](https://issues.chromium.org/issues/500967896) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Chromium Sign in

#### 📚 Platform Documentation & References

- [design-reviews#1204: Incubation: \[HTML\] html-in-canvas](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1204) *(tag-github-bot.w3.org)*
- [Design system: research spike on HTML-in-Canvas for the fleet · Issue #1721 · ferraroroberto/fleet-config · GitHub](https://github.com/ferraroroberto/fleet-config/issues/1721) *(github.com)*
- [HTML-in-Canvas · Issue #1076 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1076) *(github.com)*
- [html-in-canvas/README.md at main · WICG/html-in-canvas · GitHub](https://github.com/WICG/html-in-canvas/blob/main/README.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-html` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-html) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`canvas-html`](https://webstatus.dev/features/canvas-html)*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/445))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 44 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 8 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (8 found, 8 verified) · `Standards Positions` (5 found, 4 verified) · `Engine Bug Trackers` (6 found, 4 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 5 verified) · `web-features mapping` *(group "canvas-html", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-html": Chrome 100% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 17

---

<a id="5422782593761280-svg-textpath-side-attribute"></a>
### [SVG textPath side attribute](https://chromestatus.com/feature/5422782593761280)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5422782593761280](https://chromestatus.com/feature/5422782593761280) · [chromestatuslite.com/feature/5422782593761280](https://chromestatuslite.com/feature/5422782593761280)
- **Specification:** [https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute](https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute)
- **Chromium Bug:** [https://issues.chromium.org/issues/40362379](https://issues.chromium.org/issues/40362379)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `In development`

#### 📝 Overview

Allows authors to choose which side of a path SVG text follows using the side attribute on the textPath element. Setting side="right" effectively reverses the path direction for text layout, making it easy to place text inside or outside a circular path without duplicating or manually reversing the path data.

> **Motivation:** Authors placing text along a path have no way to flip which side of the path the text appears on. The side attribute lets authors write side="right" to place text on the opposite side of the path, without duplicating or reversing the path data. This helps label both the inside and outside of a shape, such as a circular path, with different text on ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-20 points since 2026-11-16; footprint 325 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The SVG textPath 'side' attribute is an SVG 2 ergonomics enhancement that lets developers flip text to the opposite side of a vector (e.g., upright along the inside or bottom of a circle) without duplicating or manually reversing path geometry. Following early rendering support in Firefox and an IDL update in Firefox 152, the feature shipped enabled by default in Chrome 158 and landed in WebKit for Safari Technology Preview 255, completing multi-engine consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can begin adopting \`side="right"\` today using progressive enhancement, but production applications targeting universal compatibility should feature-detect \`SVGTextPathElement.prototype.side\` and retain fallback reversed paths until WebKit's implementation graduates from Safari Technology Preview into general-release Safari.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed] `Resolution: satisfied`
  > *Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."*

#### 📰 Ecosystem Blogs & Articles

- [youtube.com](https://www.youtube.com/shorts/OXuGjwkzkb8) *(youtube.com)*
  > When placing text along a circle or curved arc (such as circular badges, coins, stamps, or medallions), text placed along the bottom or interior of the arc naturally renders upside down if using the same path Historicall...
- [html.to](https://news.html.to/stp-255-select-button-line-clamp-fixes) *(news.html.to)*
  > \*\*Safari Tech Preview Release Notes\*\*: WebKit landed support for the SVG 2 \`side\` attribute on \`&lt;textPath&gt;\` (alongside modernizing SVG text under the inline layout engine) \*\*Safari Tracking\*\*: Covered by independent layo...
- [apple.com](https://developer.apple.com/documentation/safari-technology-preview-release-notes/stp-release-255) *(developer.apple.com)*
  > \*\*Safari Tech Preview Release Notes\*\*: WebKit landed support for the SVG 2 \`side\` attribute on \`&lt;textPath&gt;\` (alongside modernizing SVG text under the inline layout engine)
- [apple.com](https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes) *(developer.apple.com)*
  > \*\*Fallback Handling\*\*: Because Safari stable support was trailing behind Chrome and Firefox (requiring Technology Preview 255 or Safari 27.x+ betas), developers targeting older iOS devices still utilize a dual-path fallb...
- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SVG textPath side attribute Chromestatus Tue, 18 Aug 2026 18:50:58 -0700 Contact emails ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Prototype: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SVG textPath side attribute Chromestatus Tue, 18 Aug 2026 18:50:58 -0700 Contact emails ...
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > Chromium shipping plans: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5422782593761280&lt;/strong&gt; · This is an FYI about Chromium&#x27;s planned implementation of the existing SVG2 side attribute on…
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > \`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or wi...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*
- [&lt;textPath&gt; - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/textPath) *(developer.mozilla.org)*
- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*
- [side - SVG \| MDN - Mozilla](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/side) *(developer.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 10 planned queries, 25 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5136856479039488-css-position-visibilityanchors-valid"></a>
### [CSS position-visibility:anchor{s}-valid](https://chromestatus.com/feature/5136856479039488)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5136856479039488](https://chromestatus.com/feature/5136856479039488) · [chromestatuslite.com/feature/5136856479039488](https://chromestatuslite.com/feature/5136856479039488)
- **Specification:** [https://drafts.csswg.org/css-anchor-position-1/#position-visibility](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- **Chromium Bug:** [https://crbug.com/333421963](https://crbug.com/333421963)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/anchor-positioning) (Chrome: `157`, Firefox: `162`, Safari: `27`) · *group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

#### 📝 Overview

The \`anchors-valid\` value was implemented as part of https://crbug.com/329703412 but subsequently reverted, due to spec questions about the exact definition of the value. Since that time, the value has been renamed to \`anchor-valid\` (see https://chromestatus.com/feature/5136123851571200) and also better defined to be clear that only the default anchor matters, resolving a lot of ambiguity, and making this value shippable.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-20 points since 2026-11-16; footprint 295 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"csswg drafts issue 10201 anchors-valid"`, `"css position visibility anchor valid"`, `"chromestatus feature 5136123851571200 position visibility anchor valid"`
- **Analysis:** The \`position-visibility: anchor-valid\` property (formerly the plural \`anchors-valid\`) resolves a critical edge case in CSS Anchor Positioning by strongly hiding anchored targets when their default anchor cannot be found or resolved in the DOM. Following W3C CSS Working Group resolutions that clarified the rule evaluates only the default anchor, the feature has achieved broad consensus and is shipping enabled by default in Chromium alongside existing WebKit support. With updated MDN documentation and positive engine positions, the feature stabilizes anchor positioning as an essential primitive for native floating UI.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt \`position-visibility: anchor-valid\` for popovers, tooltips, and floating menus using progressive enhancement and \`@supports (position-visibility: anchor-valid)\`. Authors should standardize immediately on the singular syntax rather than deprecated plural variants (\`anchors-valid\`) to future-proof stylesheets across modern browser releases.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Suggest positive...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\`position-visibility: anchor-valid\`](https://github.com/mozilla/standards-positions/issues/1457) [closed] `venue: W3C`, `position: positive`, `topic: CSS`, `team: Layout`
  > *Latest discussion from @emilio: "Suggest positive...."*

#### 📰 Ecosystem Blogs & Articles

- [position-visibility \| CSS-Tricks](https://css-tricks.com/almanac/properties/p/position-visibility) *(css-tricks.com)*
  > \*\*Initial Ambiguity & Reversion:\*\* The feature originally debuted in drafts as the plural \`anchors-valid\` (alongside \`anchors-visible\`) However, an element can theoretically reference multiple anchors across different in...
- [chromestatus.com](https://chromestatus.com/feature/5136123851571200) *(chromestatus.com)*
  > \*\*Initial Ambiguity & Reversion:\*\* The feature originally debuted in drafts as the plural \`anchors-valid\` (alongside \`anchors-visible\`) \*\*Clarification and Singular Renaming:\*\* The W3C CSS Working Group (CSSWG) resolved ...
- [Scoping and Visibility \| Anchor Positioning in Space](https://anchor-positioning-in-space.schalkneethling.com/parts/scoping-visibility) *(anchor-positioning-in-space.schalkneethling.com)*
  > \*\*Clarification and Singular Renaming:\*\* The W3C CSS Working Group (CSSWG) resolved the ambiguity by specifying that \*\*only the default anchor\*\* (defined via \`position-anchor\` or implicit anchoring like popovers) matters...
- [caniuse.com](https://caniuse.com/wf-anchor-positioning-position-visibility-plurals) *(caniuse.com)*
  > Consequently, both \`anchors-valid\` and \`anchors-visible\` were renamed to singular keywords: \*\*\`anchor-valid\`\*\* and \*\*\`anchor-visible\`\*\* (with the plural variants retained as temporary aliases for backward compatibility)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/2NYLp-Jcff0/m/Gv91XwvoCAAJ) *(groups.google.com)*
  > WebKit already supported this behavior, and Mozilla/Gecko recorded positive standardization consensus (Issue #1457)
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17586.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mike Taylor Tue, 29 Sep 2026 15:13:57 ...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17581.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Thu, 24 Sep 2026 17:07...

#### 📚 Platform Documentation & References

- [CSS Anchor Positioning Module Level 1](https://www.w3.org/TR/css-anchor-position-1) *(w3.org)*
- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning/Using) *(developer.mozilla.org)*
- [\[css-anchor-position\] Details on "anchors-valid" · Issue #10201 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10201) *(github.com)*
- [\[css-anchor-position-1\] position-visibility: anchor-valid should only check the default anchor by tuankiet65 · Pull Request #81824 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/81824) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 96.5% · Edge 96.5% · Firefox 82.7% · Safari 92.2%; experimental: Chrome 97.2% · Edge 97.4% · Firefox 100% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.11% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 11 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "anchor-positioning", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "anchor-positioning": Chrome 96.5% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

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

- **Momentum:** **Quiet** (-20 points since 2026-11-16; footprint 260 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransport Datagram writable streams and prioritization API replaces the legacy singleton writable stream with multiple independent writables supporting configurable prioritization via sendGroup and sendOrder. Shipping by default in Chromium 159 and aligned with Interop 2026 objectives, the API brings modern, spec-compliant datagram scheduling across browser engines. Developer response is overwhelmingly favorable, particularly across real-time media, cloud gaming, and interactive systems that previously suffered from datagram head-of-line blocking.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams utilizing WebTransport datagrams should transition away from the deprecated transport.datagrams.writable property toward transport.datagrams.createWritable() using progressive enhancement with feature detection. Ensure fallback code remains intact for older browser runtimes while adopting sendOrder to prioritize critical, low-latency payloads.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280) *(cr-status.appspot.com)*
  > Recent announcements, official documentation, and browser releases cover the standardization and rollout of \*\*WebTransport Datagram writable streams and prioritization\*\* This design caused bottlenecks in applications tha...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Recent announcements, official documentation, and browser releases cover the standardization and rollout of \*\*WebTransport Datagram writable streams and prioritization\*\* Readable byte streams via \`datagramsReadableType: ...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/zHAVWwYOEFI/m/i_TGDIZOEAAJ) *(groups.google.com)*
  > In earlier iterations of the WebTransport specification, outgoing unreliable datagrams were handled via a single global writable stream (\`transport.datagrams.writable\`) This design caused bottlenecks in applications that...
- [ietf.org](https://datatracker.ietf.org/meeting/122/materials/slides-122-webtrans-webtransport-slides-01) *(datatracker.ietf.org)*
  > In earlier iterations of the WebTransport specification, outgoing unreliable datagrams were handled via a single global writable stream (\`transport.datagrams.writable\`) \*\*Granular Prioritization (\`sendGroup\` & \`sendOrder...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/ff66885fb0d785437f82f9ab7aaedd3d3dcc8812) *(chromium.googlesource.com)*
  > \*\*Strict MTU Handling:\*\* The implementation detects the negotiated path MTU via \`transport.datagrams.maxDatagramSize\` and silently discards oversized writes conforming to the W3C specification Outgoing buffer-limit backp...
- [swrice.com](https://swrice.com/chrome-159-beta) *(swrice.com)*
  > \*\*Developer Portals & Blogs (e.g., Swrice Developer Platform Notes):\*\* Community blogs reviewing Chromium 159 updates have highlighted WebTransport as one of the largest functional additions to the web platform in late 2...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17848.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Chromestat...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'M...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17881.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritiz...

#### 📚 Platform Documentation & References

- [WebTransportDatagramDuplexStream: writable property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/writable) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream: createWritable() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/createWritable) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable: sendOrder property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportdatagramswritable/sendgroup/index.md?plain=1) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (17 found, 14 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))*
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

- **Momentum:** **Quiet** (-20 points since 2026-11-16; footprint 240 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransport keying material export w3c"`, `"WebTransport exportKeyingMaterial"`, `"WebTransport exportKeyingMaterial Chrome"`
- **Analysis:** The WebTransport.exportKeyingMaterial() API enables web applications to derive session-bound cryptographic keys directly from established TLS sessions without executing redundant in-band key exchanges. Shipped enabled by default in Chrome 159 following Firefox 155, the feature achieves robust specification alignment between the W3C WebTransport specification and IETF transport drafts. Cross-browser baseline status remains partial, however, as Safari and WebKit have yet to implement this specific exporter method.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building real-time WebTransport applications should guard invocations behind feature detection ('exportKeyingMaterial' in WebTransport.prototype) and maintain legacy authentication or key-exchange fallbacks for WebKit and older browsers. Backend server implementers must ensure their HTTP/3 QUIC stacks accurately bind the session's CONNECT stream ID into the exporter context to mirror client-side derivation correctly.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2057363: \[wpt-sync\] Sync PR 61507 - \[WebTransport\] Add tests for WebTransport.exportKeyingMaterial](https://bugzilla.mozilla.org/show_bug.cgi?id=2057363) `[NEW]`
- **Mozilla (Gecko):** [Bug #2080606: New wpt failures in /webtransport/ \[export-keying-material.https.any.html, export-keying-material.https.any.serviceworker.html, export-keying-material.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2080606) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/Hz7E0xrOoBM/m/SbS4q7T9BAAJ) *(groups.google.com)*
  > The \`WebTransport.exportKeyingMaterial(label, context, outputLength)\` method allows web applications to derive session-bound cryptographic keying material directly from an established WebTransport connection without expo...
- [ietf.org](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http2) *(datatracker.ietf.org)*
  > \*\*HTTP Multiplexing Separation:\*\* Because multiple WebTransport sessions can be multiplexed over a single HTTP/3 (or HTTP/2) connection, browser engines include the WebTransport session's \`CONNECT\` stream ID inside the T...
- [chromestatus.com](https://chromestatus.com/feature/4860330806214656/activity) *(chromestatus.com)*
  > Details exception handling: throws a \`RangeError\` if \`label\` or \`context\` exceed 255 bytes or if \`outputLength\` is out of bounds; rejects with \`InvalidStateError\` if the session closes or fails Notes that DevTools intent...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > \*\*Chromium (Chrome / Edge):\*\* Implementation work (led via Chromium Bug 556304550) integrated the functionality across Blink and QUICHE/network-service boundaries, tied into Interop tracking
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 ...

#### 📚 Platform Documentation & References

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [Link "TLS Keying Material Exporter" · Issue #794 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/794) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [WebTransport/Meetings - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (3 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5069051687731200-css-flow-start-and-flow-end-alignment-keywords"></a>
### [CSS flow-start and flow-end alignment keywords](https://chromestatus.com/feature/5069051687731200)

- **Milestone:** Chrome 158 (Enabled by default) · first listed in Chrome 157
- **ChromeStatus:** [chromestatus.com/feature/5069051687731200](https://chromestatus.com/feature/5069051687731200) · [chromestatuslite.com/feature/5069051687731200](https://chromestatuslite.com/feature/5069051687731200)
- **Specification:** [https://github.com/w3c/csswg-drafts/pull/14539](https://github.com/w3c/csswg-drafts/pull/14539)
- **Chromium Bug:** [https://issues.chromium.org/issues/555299635](https://issues.chromium.org/issues/555299635)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Support`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/flow-start-flow-end) (Chrome: `158`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`flow-start-flow-end`](https://webstatus.dev/features/flow-start-flow-end)*

#### 📝 Overview

Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG. These are needed for alignment in the case of placement reversals.  flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fill-reverse\`, \`track-reverse\`, discussed in this CSSWG issue: \[css-grid-3\]\[masonry\] item-flow row vs. column in masonry layouts · Issue #12803 · w3c/csswg-drafts).  Because these are acting as value aliases, we expect flex-start/end to follow the logical directions in Grid Lanes, as well, which will expand the definition of these keywords from only applying special behavior in flexbox to applying to any layout mode whose logical start/end is different from its physical start/end.  For serialization, if either flex-start/end  or flow-start/end  is used, the returned serialized value should be flow-start/end.

> **Motivation:** In grid-lanes, there is currently no alignment keyword to allow us to align based on the start of content placement when reversal is present; instead, we can only currently use the logical container start/end.  We wanted a keyword that behaves the way flex-start/end does in flexbox containers.  Introducing flow-start/end allows us to align based on...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-30 points since 2026-11-16; footprint 330 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS flow-start and flow-end alignment keywords generalize placement-aware alignment across Flexbox and CSS Grid-Lanes (Masonry), providing direct value aliasing for flex-start and flex-end while aligning along content placement edges even during reversals. Having shipped by default in Chromium, the feature currently has Limited Availability across browsers while specification updates stabilize in CSS Box Alignment Level 3. Consensus across major browser vendors is unified, with all engines agreeing on the genericization and canonical serialization behavior.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should not rely solely on flow-start and flow-end in production today; instead, continue using flex-start/flex-end for flexbox layouts, or gate flow-start behind CSS @supports (align-items: flow-start) rules when experimenting with CSS Grid-Lanes reverse placements.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fantasai: "Seems a little minor for having a standards position issue, but we're supportive...."
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @fantasai: "Seems a little minor for having a standards position issue, but we're supportive...."*
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed] `position: positive`
  > *Latest discussion from @celestepan: "@dholbert thank you for the response!..."*

#### 📰 Ecosystem Blogs & Articles

- [Making features generic in CSS \| Rachel Andrew](https://rachelandrew.co.uk/archives/2026/11/02/making-features-generic-in-css) *(rachelandrew.co.uk)*
  > The CSS Working Group (CSSWG) introduced \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* into \*\*CSS Box Alignment Module Level 3\*\* (and CSS Flexbox Level 2) as positional alignment keywords \*\*Key Insights:\*\* Rachel Andrew breaks dow...
- [csswg.org](https://drafts.csswg.org/css-flexbox-2) *(drafts.csswg.org)*
  > The CSS Working Group (CSSWG) introduced \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* into \*\*CSS Box Alignment Module Level 3\*\* (and CSS Flexbox Level 2) as positional alignment keywords In CSS OM serialization, both \`flex-start\`...
- [appspot.com](https://cr-status.appspot.com/feature/5069051687731200) *(cr-status.appspot.com)*
  > \*\*Purpose & Motivation:\*\* In layouts featuring placement reversals—particularly in \*\*CSS Grid-Lanes / Masonry\*\* using \`fill-reverse\` or \`track-reverse\` (as well as Flexbox \`row-reverse\`/\`column-reverse\`)—standard logical...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Purpose & Motivation:\*\* In layouts featuring placement reversals—particularly in \*\*CSS Grid-Lanes / Masonry\*\* using \`fill-reverse\` or \`track-reverse\` (as well as Flexbox \`row-reverse\`/\`column-reverse\`)—standard logical...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Release Notes & ChromeStatus:\*\* Chromium shipped \`flow-start\` and \`flow-end\` for \`align-content\`, \`align-items\`, \`align-self\`, \`justify-content\`, \`justify-items\`, and \`justify-self\` in \*\*Chrome 158\*\* and \*\*Edge 158\*\*
- [netlify.app](https://alexanderburgos.netlify.app/blog/css-flow-start-flow-end-alignment) *(alexanderburgos.netlify.app)*
  > \*\*Developer Application:\*\* Burgos highlights the practical design system advantages of flow alignment When creating direction-switchable components (such as a \`.toolbar\` component flipping between horizontal and vertical...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blin...
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Collector v10.21.1 &lt;strong&gt;https://chromestatus.com/feature/5069051687731200&lt;/strong&gt; says 158, though.
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17835.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17836.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 ...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17749.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-...

#### 📚 Platform Documentation & References

- [align-items CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items) *(developer.mozilla.org)*
- [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement · Issue #723 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [align-content CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-content) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/justify-content) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-self) *(developer.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 11 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "flow-start-flow-end", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "flow-start-flow-end" has no test results)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 3

---

<a id="5068149209825280-web-authentication-conditional-ui-passive-mode"></a>
### [Web Authentication Conditional UI Passive Mode](https://chromestatus.com/feature/5068149209825280)

- **Milestone:** Chrome 159 (Origin trial) · first listed in Chrome 157
- **ChromeStatus:** [chromestatus.com/feature/5068149209825280](https://chromestatus.com/feature/5068149209825280) · [chromestatuslite.com/feature/5068149209825280](https://chromestatuslite.com/feature/5068149209825280)
- **Specification:** [https://github.com/w3c/webauthn/pull/2485](https://github.com/w3c/webauthn/pull/2485)
- **Chromium Bug:** [https://issues.chromium.org/issues/532206357](https://issues.chromium.org/issues/532206357)
- **Browser Signals:** Chrome: `Origin trial` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webauthn) (Chrome: `67`, Firefox: `60`, Safari: `13`) · *group-level data: web-features [`webauthn`](https://webstatus.dev/features/webauthn), shared with 19 other ChromeStatus features*

#### 📝 Overview

This is a new mode for navigator.credentials.get() when used to sign a user into a website with a passkey or a password. Some documentation refers to this new mode as 'Ambient'.  The new mode is similar to Conditional Mediation (also called Conditional UI). It can be called by a page and UI will only be shown if the user has credentials. If the user has no sign-in credentials available, the promise will never resolve.  The difference between Passive Mode and Conditional Mediation is that Passive Mode does not use autofill UI, and therefore does not require a login form be present on the page. Instead it provides the user a sign-in option as a non-modal suggestion. The intention is that the option should be clear enough that the user can recognize an opportunity for a low-friction sign-in, while unobtrusive enough that they can ignore it if they choose to.  Passive Mode and existing Conditional Mediation are compatible. Credentials can be simultaneously made available in Passive Mode UI and autofill UI with a single JavaScript call, if used on a page with a sign-in form.

> **Motivation:** This is an enhancement to the WebAuthn API that is useful in the following situation: \* A user is visiting a website for which they have a passkey available in a credential manager, but is not currently signed in to the site. \* The user is viewing a page on the site that displays some type of content, and in particular is not a sign-in page. \* The ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-30 points since 2026-11-16; footprint 225 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Web Authentication Ambient UI blink dev"`, `"w3c webauthn pull 2485"`, `"Web Authentication Conditional UI Passive Mode"`, `"WebAuthn Conditional UI without autofill"`
- **Analysis:** Web Authentication Conditional UI Passive Mode (previously referred to as Ambient UI) extends WebAuthn conditional mediation to surface non-modal passkey sign-in prompts on arbitrary content pages without requiring an explicit HTML login form. The feature is currently part of the WebAuthn Level 4 development track in the W3C and is running as a Chromium origin trial approved from Chrome 159 through 170. Broader browser consensus remains pending, with Gecko and WebKit tracking open standards-position requests without concrete implementation commitments.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should test passive mediation via Chromium's origin trial or feature flags to explore frictionless re-authentication on non-login pages, but design it strictly as a progressive enhancement. Production architectures must continue relying on standard login forms and conditional autofill as the baseline experience until multi-engine support materializes.
- In active Origin Trial in Chrome 159. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebAuthn Conditional UI without autofill](https://github.com/WebKit/standards-positions/issues/729) [open] `venue: W3C Web Authentication WG`
- **Mozilla:** [Web Authentication: Conditional UI without Autofill](https://github.com/mozilla/standards-positions/issues/1475) [open] `venue: W3C`, `topic: API`
  > *Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."*

#### 📰 Ecosystem Blogs & Articles

- [WebAuthn Passive Mode: Passkey Sign-in without Forms](https://www.corbado.com/blog/webauthn-passive-mode) *(corbado.com)*
  > WebAuthn Passive Mode: Passkey Sign-in without Forms Free New: the 58-page Authentication Analytics Whitepaper on the 10 login KPIs that matter Download Back to Overview Copy Page Copy Page Copied WebAuthn Passive Mode: ...
- [Intent to Experiment: Web Authentication Conditional UI Passive Mode](https://groups.google.com/a/chromium.org/g/blink-dev/c/r966iWtg1UM/m/PryvAu7jAQAJ) *(groups.google.com)*
  > Intent to Experiment: Web Authentication Conditional UI Passive Mode Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE4...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact ema...
- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor ...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com · 2026-12-08T14:17:39)*
  > &lt;strong&gt;Credentials can be simultaneously made available in Passive Mode UI and autofill UI with a single JavaScript call&lt;/strong&gt;, if used on a page with…

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact ema...
- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor ...
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com · 2026-10-27T21:29:04)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/webauthn/pull/2485`)*
  > I&#x27;ve put up &lt;strong&gt;https://github.com/w3c/webauthn/pull/2485&lt;/strong&gt; with this proposal. -- GitHub Notification of comment by kenrb Please view or discuss this issue at…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/w3c/webauthn/issues/2144) *(github.com)*
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com)*
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Web Authentication Conditional UI Passive Mode Demo](https://kenrb.github.io/test/ambient/index.html)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webauthn` on [wpt.fyi](https://wpt.fyi/results?q=feature:webauthn) (via webstatus.dev) — stable: Chrome 98% · Edge 96% · Firefox 68% · Safari 26%; experimental: Chrome 100% · Edge 98% · Firefox 68% · Safari 32%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webauthn`](https://webstatus.dev/features/webauthn), shared with 19 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/163))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (4 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webauthn", shared with 19 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webauthn": Chrome 98% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Quiet** (-40 points since 2026-11-16; footprint 165 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chromium's alignment of WebTransportError resolves lingering technical debt by implementing the standard two-argument constructor, enabling full 32-bit stream error codes, and adding structured clone support. This update brings Chromium in line with the W3C WebTransport specification while preserving backward compatibility for existing applications through legacy constructor fallback. Cross-engine consensus is strong, driven by collective alignment through the Interop initiative.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt the standard new WebTransportError(message, options) constructor syntax and leverage direct postMessage transfers across workers without manual error serialization wrappers. If supporting legacy browser baselines that still throw DataCloneError, wrap cross-thread error dispatch in a light try/catch fallback that extracts message and streamErrorCode into a plain object.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > The \*\*"WebTransportError API alignment and serialization"\*\* update aligns Chromium’s implementation of \`WebTransportError\` with the modern W3C WebTransport specification \*\*Full-Width (32-bit) Stream Error Codes:\*\* Previo...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Specifically highlights that \`WebTransportError\` now matches the modern WebTransport spec, emphasizing that developers can safely move errors between execution contexts using \`postMessage()\` without losing typed stream e...
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > &lt;strong&gt;This aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Structured cloning changes from throwing &gt; DataCloneError to succeeding.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > ordinary creation, throwing, and catching are unchanged. This &lt;strong&gt;aligns&lt;/strong&gt; the existing &lt;strong&gt;WebTransportError API&lt;/strong&gt; with the current specification.
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API with the current&lt;/strong&gt; · specification. Existing error values from 0–255 retain identical behavior,

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...

#### 📚 Platform Documentation & References

- [The structured clone algorithm - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/web_workers_api/structured_clone_algorithm/index.md?plain=1) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/streamErrorCode) *(developer.mozilla.org)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [Weekly hardening: close the coverage gap — build all 7 uncovered features (v157 GPC, 5× v159, v141 ::interest-button) by PaulKinlan · Pull Request #27 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/27) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5069584943153152-expose-progressevent-in-service-workers"></a>
### [Expose ProgressEvent in service workers](https://chromestatus.com/feature/5069584943153152)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5069584943153152](https://chromestatus.com/feature/5069584943153152) · [chromestatuslite.com/feature/5069584943153152](https://chromestatuslite.com/feature/5069584943153152)
- **Specification:** [https://xhr.spec.whatwg.org/#interface-progressevent](https://xhr.spec.whatwg.org/#interface-progressevent)
- **Chromium Bug:** [https://issues.chromium.org/issues/332663431](https://issues.chromium.org/issues/332663431)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/xhr) (Chrome: `1`, Firefox: `1`, Safari: `3`) · *group-level data: web-features [`xhr`](https://webstatus.dev/features/xhr), shared with 6 other ChromeStatus features*

#### 📝 Overview

ProgressEvent is available in service workers, allowing developers to construct progress events with lengthComputable, loaded, and total attributes. This aligns service workers with other worker contexts and the XMLHttpRequest Standard.

> **Motivation:** Blink exposes ProgressEvent in Window, DedicatedWorker, and SharedWorker contexts, but not in service workers. Exposing it in service workers closes this gap with the XMLHttpRequest Standard and allows code that constructs progress events to be reused across worker contexts. The change reuses the existing implementation without exposing XMLHttpRequ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-50 points since 2026-11-16; footprint 100 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Shipping enabled by default in Chrome 157, exposing ProgressEvent within ServiceWorkerGlobalScope resolves a long-standing omission in Blink to match the WHATWG XMLHttpRequest Standard. The update does not bring XMLHttpRequest or automated fetch progress events to service workers; rather, it allows manual instantiation of standardized progress events with loaded, total, and lengthComputable attributes. Cross-engine consensus is strong, closing an interoperability discrepancy where other modern engines already exposed the interface to all worker types.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining isomorphic libraries or worker-based streaming pipelines can safely leverage ProgressEvent in service workers, but should gate constructor calls behind a simple typeof ProgressEvent === 'function' feature check to accommodate older Chromium baselines. Remember that fetch progress tracking still requires manual stream chunk accounting, as this exposure does not introduce automatic network progress hooks.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5069584943153152/activity) *(chromestatus.com)*
  > The Web Platform feature \*\*"Expose ProgressEvent in service workers"\*\* brings the standard \`ProgressEvent\` interface to \`ServiceWorkerGlobalScope\` Addresses a missing interface binding in Blink's \`ServiceWorkerGlobalScop...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QBlgC3Iy-Z4/m/BxeYraAVCQAJ) *(groups.google.com)*
  > Exposing it closes an interoperability gap with the \*\*XMLHttpRequest Living Standard\*\* Instead, it enables isomorphic libraries and custom event pipelines to construct and dispatch standardized progress events uniformly ...
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 C...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > The XMLHttpRequest Standard already &gt; &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the &gt; existing exposure requirement in service workers.
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17670.html) *(mail-archive.com)*
  > None anticipated for this change. The XMLHttpRequest Standard already · &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the
- [\[blink-dev\] Intent to Prototype: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17546.html) *(mail-archive.com)*
  > Specification https://xhr.spec... Summary &lt;strong&gt;ProgressEvent&lt;/strong&gt; is available in &lt;strong&gt;service workers&lt;/strong&gt;, allowing developers to construct progress events with lengthComputable, loaded, and total…

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 C...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or...

#### 📚 Platform Documentation & References

- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*
- [\[Blink\] Expose ProgressEvent in service workers by chromium-wpt-export-bot · Pull Request #63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63586) *(github.com)*
- [Release merge\_pr\_63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63586) *(github.com)*
- [\[Chromium\] Chromium Feature · Issue #50 · Yelihi/daily-ops · GitHub](https://github.com/Yelihi/daily-ops/issues/50) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.7% · Firefox 96.6% · Safari 94.6%; experimental: Chrome 95.7% · Edge 95.5% · Firefox 96.6% · Safari 96.6%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 11 planned queries, 8 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 2 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "xhr", shared with 6 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "xhr": Chrome 95.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="6294595288825856-css-text-overflow-string-value"></a>
### [CSS text-overflow: &lt;string&gt; value](https://chromestatus.com/feature/6294595288825856)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6294595288825856](https://chromestatus.com/feature/6294595288825856) · [chromestatuslite.com/feature/6294595288825856](https://chromestatuslite.com/feature/6294595288825856)
- **Specification:** [https://drafts.csswg.org/css-overflow-4/#text-overflow](https://drafts.csswg.org/css-overflow-4/#text-overflow)
- **Chromium Bug:** [https://issues.chromium.org/issues/41492459](https://issues.chromium.org/issues/41492459)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/custom-ellipses) (Chrome: `—`, Firefox: `9`, Safari: `—`) · *group-level data: web-features [`custom-ellipses`](https://webstatus.dev/features/custom-ellipses), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Adds a &lt;string&gt; value to the text-overflow property.  This allows web authors to specify a custom string (e.g., "(more)") to indicate that text has been clipped. This provides more design flexibility and can be used to create more user-friendly and context-aware overflow indicators.

> **Motivation:** Chromium's text-overflow implementation only supports the clip and ellipsis keywords, so authors who want a different truncation indicator must truncate the text themselves in JavaScript or overlay a positioned pseudo-element on the end of the line. Supporting the specified &lt;string&gt; value lets the browser truncate the text and render the author's c...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-60 points since 2026-11-16; footprint 255 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebKit "text-overflow" string pull request"`, `""text-overflow" string blink-dev"`
- **Analysis:** The CSS \`text-overflow: &lt;string&gt;\` property value specified in CSS Overflow Module Level 4 enables web authors to specify custom truncation indicators (such as \`'(more)'\` or \`' \[...\]'\`) natively rather than relying only on standard ellipses or clips. Following years where Firefox was the sole engine supporting this syntax, cross-engine interoperability has finally arrived with Chromium enabling it by default and WebKit merging its implementation patch. Developer perception is strongly favorable as it eliminates fragile JavaScript-based DOM and canvas measurement routines previously required to customize truncation affordances.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt the feature immediately using standard CSS progressive enhancement, declaring \`text-overflow: ellipsis;\` directly before \`text-overflow: '(more)';\` so unsupported or legacy clients degrade gracefully to standard ellipses.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @jja08111: "https://github.com/WebKit/WebKit/pull/72631 has been merged, so close this issue...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS text-overflow: &lt;string&gt; value](https://github.com/WebKit/standards-positions/issues/710) [closed] `position: support`
  > *Latest discussion from @jja08111: "https://github.com/WebKit/WebKit/pull/72631 has been merged, so close this issue...."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6294595288825856?gate=6302318545993728) *(chromestatus.com)*
  > The CSS property \*\*\`text-overflow: &lt;string&gt;\`\*\* (part of the \[CSS Overflow Module Level 4\](https://drafts.csswg.org/css-overflow-4/#text-overflow) specification) expands \`text-overflow\` beyond the traditional \`clip\` and \`...
- [netlify.app](https://alexanderburgos.netlify.app/blog/custom-text-overflow-strings-chrome-157) *(alexanderburgos.netlify.app)*
  > The CSS property \*\*\`text-overflow: &lt;string&gt;\`\*\* (part of the \[CSS Overflow Module Level 4\](https://drafts.csswg.org/css-overflow-4/#text-overflow) specification) expands \`text-overflow\` beyond the traditional \`clip\` and \`...
- [dev.to](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > It enables authors to define a custom string—such as \`" (more)"\`, \`" \[...\]"\`, \`" →"\`, or even an empty string \`""\`—to indicate that single-line text has been clipped \*\*Requirements:\*\* Just like \`text-overflow: ellipsis\`,...
- [Strings in text-overflow: A Win for Truncated Text! \| CSS-Tricks](https://css-tricks.com/css-text-overflow-strings) *(css-tricks.com)*
  > \*\*Requirements:\*\* Just like \`text-overflow: ellipsis\`, it applies to block containers along the inline direction and requires \`white-space: nowrap\` (or \`text-wrap: nowrap\`) and an \`overflow\` setting other than \`visible\` ...
- [google.com](https://support.google.com/chrome/thread/371654985/request-for-adding-support-for-the-string-value-in-css-text-overflow-property-for-chromium-chrome?hl=en) *(support.google.com)*
  > \*\*Elimination of "JS Measuring" Hacks:\*\* Developers have welcomed the native implementation, as substituting \`...\` with affordances like \`"+2"\` or \`" (more)"\` previously required calculating bounding boxes via canvas or ...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact email...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact email...
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Con...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:4...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)* *(Cites: `https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow#string`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2...

#### 📚 Platform Documentation & References

- [CSS text-overflow: &lt;string&gt; value · Issue #710 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/710) *(github.com)*
- [text-overflow - CSS \| MDN - Cach3](https://developer.mozilla.org.cach3.com/en-US/docs/Web/CSS/text-overflow) *(developer.mozilla.org.cach3.com)*
- [\[css-overflow-4\] Clarification of text-overflow: &lt;string&gt; value; Rendering pipeline · Issue #11683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11683) *(github.com)*
- [\[css-overflow-4\] Clarify mandatory behavior for text-overflow with scrolling · Issue #11291 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11291) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `custom-ellipses` on [wpt.fyi](https://wpt.fyi/results?q=feature:custom-ellipses) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 34.8% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 34.8% · Safari 0%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (6 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "custom-ellipses", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "custom-ellipses": Chrome 0% passing (stable))* · `Sources cited by the AI synthesis` (2 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="6210300985606144-cors-enforcement-for-background-fetch"></a>
### [CORS enforcement for Background Fetch](https://chromestatus.com/feature/6210300985606144)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6210300985606144](https://chromestatus.com/feature/6210300985606144) · [chromestatuslite.com/feature/6210300985606144](https://chromestatuslite.com/feature/6210300985606144)
- **Specification:** [https://wicg.github.io/background-fetch](https://wicg.github.io/background-fetch)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/background-fetch) (Chrome: `74`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Starting in Chrome 157, the Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).  This update aligns Chromium's implementation with the intent of the \[Background Fetch spec\](https://wicg.github.io/background-fetch/). This ensures that Background Fetch requests are subject to the same security policies as regular Fetch requests, such as Local Network Access checks.   This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).

> **Motivation:** This fixes a security issue where Background Fetch unintentionally bypasses security policies such as CORS (and CORP/COEP/DIP).  (crbug.com/515243254 is our meta bug tracking all of the different web platform security issues with Background Fetch.)

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-80 points since 2026-11-16; footprint 140 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebKit standards-positions background fetch"`, `""backgroundFetch" CORS Chromium Blink-dev"`, `""Background Fetch" CORS enforcement Chrome"`, `""crbug.com" "Background Fetch" CORS"`
- **Analysis:** Background Fetch has historically existed almost exclusively as a Chromium-only capability where background downloads bypassed standard CORS preflights, CORP, and Local Network Access checks due to legacy internal navigation pipelines. Chrome 157 strictly enforces CORS to patch critical data-leak and CSRF security bypasses and align with the WICG specification. However, the broader API remains niche and non-interoperable across major competing browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit existing Background Fetch operations immediately to ensure third-party hosts and CDNs supply proper \`Access-Control-Allow-Origin\` headers and accommodate preflight checks before Chrome 157. Treat Background Fetch purely as an optional progressive enhancement with graceful degradation to standard Fetch or Cache Storage workflows, given its lack of cross-engine support.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w/m/BJp0B4C2AAAJ) *(groups.google.com)*
  > Starting with modern Chromium releases (beginning with the rollout tracked from Chrome 154 to 157), the \*\*Background Fetch API\*\* strictly enforces Cross-Origin Resource Sharing (CORS) Historically, Chromium implemented b...
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com)*
  > Starting with modern Chromium releases (beginning with the rollout tracked from Chrome 154 to 157), the \*\*Background Fetch API\*\* strictly enforces Cross-Origin Resource Sharing (CORS) This enforcement aligns Chromium wit...
- [google.com](https://issuetracker.google.com/496008447) *(issuetracker.google.com)*
  > Historically, Chromium implemented background downloads using internal navigation/download pipelines that allowed Background Fetch requests to bypass certain web platform security policies—notably CORS preflights, Cross-...
- [Introducing Background Fetch  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/background-fetch) *(developer.chrome.com)*
  > \*\*Core Message:\*\* The update ensures that cross-origin requests scheduled via \`navigator.serviceWorker.ready -&gt; swReg.backgroundFetch.fetch(...)\` are blocked unless the receiving origin explicitly permits them via standa...
- [reddit.com](https://www.reddit.com/r/cybersecurity/comments/1quhzyb/background_fetch_api_in_chrome_allowed_a_remote) *(reddit.com)*
  > Because these requests carried credentials (\`kInclude\`) in certain contexts, they posed cross-site request forgery (CSRF) and data-leak risks
- [progressivewebapps.com](https://progressivewebapps.com/background/background-fetch) *(progressivewebapps.com)*
  > \*\*Deprecation vs. Fix:\*\* The Blink-dev discussion reveals that Chromium engineers considered deprecating and completely removing the Background Fetch API altogether due to very low web adoption and high security maintena...

#### 🔗 Inbound Citations & Reverse Links

- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Intent to Ship: CORS enforcement for Background Fetch Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to S...
- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Conta...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 ...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -070...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -07...

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 11 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "background-fetch", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background-fetch": Chrome 37.5% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5087964794322944-language-detector-api-on-android"></a>
### [Language Detector API on Android](https://chromestatus.com/feature/5087964794322944)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5087964794322944](https://chromestatus.com/feature/5087964794322944) · [chromestatuslite.com/feature/5087964794322944](https://chromestatuslite.com/feature/5087964794322944)
- **Specification:** [https://webmachinelearning.github.io/translation-api](https://webmachinelearning.github.io/translation-api)
- **Chromium Bug:** [https://crbug.com/549896512](https://crbug.com/549896512)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Negative` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/languagedetector) (Chrome: `138`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`languagedetector`](https://webstatus.dev/features/languagedetector), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank). This allows web applications to detect text languages locally on mobile devices using fast, privacy-preserving, and offline-capable on-device machine learning models and not rely on cloud endpoints.

> **Motivation:** Exposing the Language Detector API on Chrome for Android allows web applications to perform fast, privacy-preserving, and offline-capable language identification directly within mobile browsers.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-90 points since 2026-11-16; footprint 370 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""LanguageDetector" webml translation api mozilla position webkit position"`, `""Language Detector API" chrome android OR clank"`, `""Language Detector API" site:chromestatus.com"`, `""LanguageDetector" "translation-api" wicg"`
- **Analysis:** The Language Detector API enables fast, privacy-preserving, on-device language identification without cloud round-trips, expanding from desktop Chrome to Chrome for Android in milestone 157. While supported in Chromium-based browsers including Chrome and Microsoft Edge, it currently lacks baseline availability due to resistance from other engine maintainers. Developer enthusiasm for zero-cost, local inference is strong, but adoption remains cautious given single-engine reliance and absence from Android WebView.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt the Language Detector API strictly as a progressive enhancement guarded by feature detection (\`'LanguageDetector' in self\`), triggering instantiation from explicit user interactions like button clicks. Production architectures must retain a lightweight client-side fallback library or server-side API to support Safari, Firefox, and Android WebView environments.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open] `venue: WICG`, `from: Google`
  > *Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."*
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed] `position: negative`
  > *Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."*

#### 📰 Ecosystem Blogs & Articles

- [Language detection with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > The \*\*Language Detector API on Android\*\* brings Chromium’s built-in, on-device language detection capabilities directly to mobile web apps running on Chrome for Android (\*Clank\*) and Chrome Custom Tabs This eliminates ne...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0/m/9E0mExkDCgAJ) *(groups.google.com)*
  > The \*\*Language Detector API on Android\*\* brings Chromium’s built-in, on-device language detection capabilities directly to mobile web apps running on Chrome for Android (\*Clank\*) and Chrome Custom Tabs Part of the broade...
- [appspot.com](https://cr-status.appspot.com/feature/5087964794322944) *(cr-status.appspot.com)*
  > Confirms the rollout on Chrome for Android (M157+), following its earlier arrival on Desktop (Chrome 138+) \*\*Target scope\*\*: Fully supported in Chrome for Android and Chrome Custom Tabs, but \*\*disabled in Android WebView...
- [Language Detection  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > Emphasizes that triggering model downloads via \`LanguageDetector.create()\` requires a \*\*user gesture\*\* (such as a button tap) to avoid throwing a \`NotAllowedError\` if the model needs on-demand downloading Outlines core u...
- [youtube.com](https://www.youtube.com/shorts/6_UvymnKhQw) *(youtube.com)*
  > \*\*Availability check\*\*: Querying \`LanguageDetector.availability()\` (which returns states such as \`'available'\`, \`'downloadable'\`, or \`'unavailable'\`) Focuses on testing the API on physical Android devices using an \`adb r...
- [dev.to](https://dev.to/phalgunv/chrome-built-in-ai-apis-a-hands-on-guide-to-language-detection-translation-summarization-and-114k) *(dev.to)*
  > \*\*Detection\*\*: Calling \`detector.detect(text)\` returning an array of candidate languages tagged with confidence scores Real-world implementations show the Language Detector API chained directly to the on-device \`Translat...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Le...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Da...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'J...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Uh oh! &lt;strong&gt;https://chromestatus.com/feature/5087964794322944 will need a run on Android&lt;/strong&gt;. Sorry, something went wrong.

#### 📚 Platform Documentation & References

- [Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [LanguageDetector - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector) *(developer.mozilla.org)*
- [github.com](https://gist.github.com/senoritadeveloper01/173e6757285804d5a2dc9c7144500dae) *(gist.github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/expectedInputLanguages) *(developer.mozilla.org)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `languagedetector` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagedetector) (via webstatus.dev) — stable: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%; experimental: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%

#### 🌐 Web-features Group Context

*group-level data: web-features [`languagedetector`](https://webstatus.dev/features/languagedetector), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.0019% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/425))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 12 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (15 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "languagedetector", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagedetector": Chrome 25% passing (stable))* · `Sources cited by the AI synthesis` (8 found, 7 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 10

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

- **Momentum:** **Quiet** (-100 points since 2026-11-16; footprint 295 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"CSSImportRule styleSheet null supports condition chromium firefox webkit"`, `""CSSImportRule.styleSheet" null supports issue 8608 w3c csswg drafts"`
- **Analysis:** Chromium's update to return null from CSSImportRule.styleSheet when an @import rule is inactive (such as when a supports() condition evaluates to false) resolves an architectural discrepancy between the CSS Cascading and Inheritance Level 5 and CSSOM specifications. The change eliminates potential runtime crashes and aligns Chrome with long-standing spec definitions. Developer reception is broadly positive as it simplifies programmatic stylesheet inspection, though engines have debated the formal specification of stylesheet object lifecycles.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit CSSOM inspection routines and adopt optional chaining or explicit null checks (e.g., rule.styleSheet?.cssRules) when traversing document rules. Teams building CSS analyzers or polyfills should not assume CSSImportRule.styleSheet is unconditionally present on conditional @import declarations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Allow CSSImportRule.styleSheet to be null](https://github.com/WebKit/standards-positions/issues/325) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."*

#### 📰 Ecosystem Blogs & Articles

- [webkit.org](https://results.webkit.org/commit?repository_id=webkit&branch=main&ref=326678%40main) *(results.webkit.org)*
  > Under updated specifications (\*\*CSS Cascading and Inheritance Level 5\*\* and \*\*CSSOM Level 1\*\*), if an \`@import\` rule's \`supports()\` feature query evaluates to \`false\` (or if application of the sheet is blocked and not fe...
- [appspot.com](https://cr-status.appspot.com/feature/5123480866783232?gate=6592750389690368) *(cr-status.appspot.com)*
  > This update resolves a long-standing mismatch between specifications and browser implementations, allowing developers to inspect whether a stylesheet is actually active before attempting to read its properties or rules (...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > This update resolves a long-standing mismatch between specifications and browser implementations, allowing developers to inspect whether a stylesheet is actually active before attempting to read its properties or rules (...
- [chromestatus.com](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Summary & Motivation\*\*: Chrome published tracking entry \*\*#40266154\*\* \*\*Summary & Motivation\*\*: Chrome published tracking entry \*\*#40266154\*\* and an Intent to Ship for \*\*\`CSSImportRule.styleSheet\`\*\*, rolling out to des...
- [appspot.com](https://cr-status.appspot.com/feature/5123480866783232?gate=5165701670371328) *(cr-status.appspot.com)*
  > \*\*Summary & Motivation\*\*: Chrome published tracking entry \*\*#40266154\*\* and an Intent to Ship for \*\*\`CSSImportRule.styleSheet\`\*\*, rolling out to desktop and mobile With Firefox, Chrome, Edge, and Safari aligning their im...
- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](http://www.mail-archive.com/blink-dev@chromium.org/msg17643.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet \[email&#160;protected\] Fri, 02 Oct 2026 09:13:44 -0700 Hi all, Sorry...
- [\[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09390.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Amos Lim Fri, 23 Feb 2024 05:32:34 -0800 Contact \[email&#160;protected\] Expl...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](http://www.mail-archive.com/blink-dev@chromium.org/msg17957.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Mike Taylor Fri, 06 Nov 2026 16:03:51 -0800 Done - thanks. On 11/4/2...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09403.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Mike Taylor Sat, 24 Feb 2024 14:14:58 -0800 On 2/23/24 8:31 AM, Amos...

#### 📚 Platform Documentation & References

- [CSSImportRule: styleSheet property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSImportRule/styleSheet) *(developer.mozilla.org)*
- [content/files/en-us/web/api/cssimportrule/stylesheet/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/cssimportrule/stylesheet/index.md?plain=1) *(github.com)*
- [\[cssom-1\] \[css-cascade\] CSSImportRule.sheet not being null conflicts with @import supports() · Issue #8608 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8608) *(github.com)*
- [Allow CSSImportRule.styleSheet to be null · Issue #325 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/325) *(github.com)*
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `import` on [wpt.fyi](https://wpt.fyi/results?q=feature:import) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 100% · Safari 97%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 11 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (16 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "import", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "import": Chrome 100% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 3

---

<a id="5109912169480192-webtransport-receive-stream"></a>
### [WebTransport receive stream](https://chromestatus.com/feature/5109912169480192)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5109912169480192](https://chromestatus.com/feature/5109912169480192) · [chromestatuslite.com/feature/5109912169480192](https://chromestatuslite.com/feature/5109912169480192)
- **Specification:** [https://w3c.github.io/webtransport/#webtransportreceivestream](https://w3c.github.io/webtransport/#webtransportreceivestream)
- **Chromium Bug:** [https://issues.chromium.org/issues/568317222](https://issues.chromium.org/issues/568317222)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Under consideration` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds the standardized WebTransportReceiveStream interface, a ReadableStream subclass used for incoming unidirectional streams and the readable side of bidirectional streams. Its getStats() method returns per-stream byte counters: bytesReceived reports bytes received from the network, while bytesRead reports bytes delivered to the application.

> **Motivation:** Incoming WebTransport streams have historically been exposed as generic ReadableStream objects in Chromium. The WebTransport specification defines a dedicated WebTransportReceiveStream subclass with stream-specific statistics.  Applications that receive large or latency-sensitive streams need to distinguish bytes received by the browser from bytes ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-120 points since 2026-11-16; footprint 140 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""WebTransportReceiveStream" "getStats""`, `""WebTransportReceiveStream""`, `""WebTransport" "WebTransportReceiveStream" chrome safari firefox"`
- **Analysis:** Shipping by default in Chrome and Microsoft Edge 159, the WebTransportReceiveStream interface upgrades incoming streams from generic ReadableStream instances to a specialized subclass defined in the W3C WebTransport specification. It introduces stream-level telemetry through the getStats() method, allowing developers to distinguish network-received bytes from JavaScript-consumed bytes. This update achieves critical runtime alignment across engines, catching Chromium up with WebKit and active Mozilla Gecko implementations.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can begin consuming incoming WebTransport streams as standard readable streams immediately, but should feature-detect stream.getStats before querying transport metrics to avoid breaking older runtimes. Use the difference between bytesReceived and bytesRead in telemetry loops to diagnose slow consumers and dynamically trigger backpressure mitigations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2058634: \[wpt-sync\] Sync PR 61577 - Test https://w3c.github.io/webtransport/#webtransportreceivestream-pull-bytes](https://bugzilla.mozilla.org/show_bug.cgi?id=2058634) `[NEW]`
- **Mozilla (Gecko):** [Bug #2078342: A pending read() on a WebTransportReceiveStream rejects with a TypeError instead of a WebTransportError after the peer sends RESET\_STREAM](https://bugzilla.mozilla.org/show_bug.cgi?id=2078342) `[NEW]`
- **Mozilla (Gecko):** [Bug #2082932: New wpt failures in /webtransport/ \[receive-stream-stats.https.any.worker.html, receive-stream-stats.https.any.serviceworker.html, receive-stream-stats.https.any.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2082932) `[NEW]`
- **Mozilla (Gecko):** [Bug #2093442: WebTransportReceiveStream.getStats() drops bytesReceived after the transport is closed](https://bugzilla.mozilla.org/show_bug.cgi?id=2093442) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5109912169480192?gate=6345164527370240) *(cr-status.appspot.com)*
  > The \*\*WebTransport Receive Stream\*\* feature introduces the standardized \`WebTransportReceiveStream\` interface to the Web Platform It is a specialized subclass of \`ReadableStream\` used for server-initiated unidirectional ...
- [openpwa.net](https://openpwa.net/reference/capabilities/webtransport) *(openpwa.net)*
  > It is a specialized subclass of \`ReadableStream\` used for server-initiated unidirectional streams (\`incomingUnidirectionalStreams\`) and the readable side of bidirectional streams (\`incomingBidirectionalStreams\` / \`create...
- [univ-eiffel.fr](https://monge.univ-eiffel.fr/~forax/MDN/en-US/docs/Web/API/WebTransportReceiveStream.html) *(monge.univ-eiffel.fr)*
  > Inherits all standard \`ReadableStream\` capabilities, supporting both the default reader (\`ReadableStreamDefaultReader\`) and Bring-Your-Own-Buffer (\`ReadableStreamBYOBReader\`) for zero-copy memory reads With the dedicated...
- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 1...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to se...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 1...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to se...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17874.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Chris Harrelson Tue, 27 Oct 2026 22:20:40 -0700 LGTM2 ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportreceivestream/getstats/index.md?plain=1) *(github.com)*
- [WebTransportReceiveStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream) *(developer.mozilla.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [WebTransportReceiveStreamStats: define where bytes are "received" so bytesRead &lt;= bytesReceived can be guaranteed · Issue #804 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/804) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (61 found across 13 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (10 found, 4 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 78.4% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

---

<a id="5172464636133376-support-for-webhid"></a>
### [Support for WebHID](https://chromestatus.com/feature/5172464636133376)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5172464636133376](https://chromestatus.com/feature/5172464636133376) · [chromestatuslite.com/feature/5172464636133376](https://chromestatuslite.com/feature/5172464636133376)
- **Specification:** [https://hid.spec.whatwg.org](https://hid.spec.whatwg.org)
- **Chromium Bug:** [http://crbug.com/40628009](http://crbug.com/40628009)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Negative` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/webhid) (Chrome: `89`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`webhid`](https://webstatus.dev/features/webhid), shared with 5 other ChromeStatus features*

#### 📝 Overview

The \[WebHID API\](https://developer.chrome.com/docs/extensions/how-to/web-platform/webhid) enables web applications to interact with Human Interface Devices (HIDs) over USB and Bluetooth beyond standard system input mappings (such as mice, keyboards, touchscreens, and standard gamepads). Web applications can request user permission to connect to HID devices, send and receive input, output, and feature reports, and inspect report descriptors. WebHID shipped on \[desktop platforms\](https://developer.chrome.com/docs/capabilities/web-apis/hid-examples) (Windows, macOS, Linux, and ChromeOS) in Chrome 89.   Chrome 158 brings the existing WebHID API to Chrome on Android (relying on new OS support in Android 17 / API level 37 and later) with no changes to the web-exposed API surface.  Popular uses today include customizing mechanical keyboards, keypads, and gaming mice, calibrating gamepads, and integrating hardware headset call controls in call centers.   WebView is not supported, as it does not have a device chooser UI or permissions UX controls.  This feature can be controlled using the following enterprise policies:  \* \[DefaultWebHidGuardSetting\](https://chromeenterprise.google/policies/#DefaultWebHidGuardSetting) \* \[WebHidAllowAllDevicesForUrls\](https://chromeenterprise.google/policies/#WebHidAllowAllDevicesForUrls) \* \[WebHidAllowDevicesForUrls\](https://chromeenterprise.google/policies/#WebHidAllowDevicesForUrls) \* \[WebHidAllowDevicesWithHidUsagesForUrls\](https://chromeenterprise.google/policies/#WebHidAllowDevicesWithHidUsagesForUrls) \* \[WebHidAskForUrls\](https://chromeenterprise.google/policies/#WebHidAskForUrls) \* \[WebHidBlockedForUrls\](https://chromeenterprise.google/policies/#WebHidBlockedForUrls)  For more details, see \[Set ChromeOS devices policies\](https://support.google.com/chrome/a/answer/1375678) in the Chrome Enterprise and Education Help Center.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-165 points since 2026-11-16; footprint 485 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** WebHID has expanded from a desktop Chromium capability to mobile browsers starting with Chrome 158 on Android 17+, allowing web apps to exchange raw reports with custom USB and Bluetooth human interface devices without native software. While hardware configurators and peripheral vendors strongly favor the API for zero-install utility apps, it remains far from cross-browser Baseline interoperability. Consensus across browser engines is sharply fractured, as Google continues driving standalone implementation while rival vendors firmly reject the API.

**Key Recommendations & Takeaways:**
- Actionable Advice: Deploy WebHID strictly as a progressive enhancement or reserve it for internal, Chromium-mandated peripheral configuration portals. Always feature-detect \`navigator.hid\` and provide actionable fallback messaging or companion desktop/native utilities for users browsing via Safari, Firefox, or embedded Android WebViews.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Dropping venue concern, as it's moved to the WHATWG. We can figure out the details there going forward...."
- Standards Activity (Mozilla): Latest discussion from @scheib: "I'd like to address dmitriid@'s and beaufortfrancois@ comments with a personal opinion.  I work on Chrome adding these capabilities.  We do strive to ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "mr.niko.la on X: "Can we get #webhid out already ? @mozilla @chrome #webusb #gamepad #gamepadapi #python #javascript #wasm #webassembly #browser #webbluetooth #edgeapplication #edgecomputing" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [mr.niko.la on X: "Can we get #webhid out already ? @mozilla @chrome #webusb #gamepad #gamepadapi #python #javascript #wasm #webassembly #browser #webbluetooth #edgeapplication #edgecomputing" / X](https://twitter.com/diynikola/status/1148644168148955136) — *Twitter / X by @diynikola (0 likes/RTs, 0 replies)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebHID](https://github.com/WebKit/standards-positions/issues/510) [closed] `position: oppose`, `concerns: security`, `topic: device apis`, `topic: app-like capabilities`, `concerns: use cases`, `from: Google`
  > *Latest discussion from @marcoscaceres: "Dropping venue concern, as it's moved to the WHATWG. We can figure out the details there going forward...."*
- **Mozilla:** [WebHID (Human Interface Device) API](https://github.com/mozilla/standards-positions/issues/459) [closed] `venue: W3C CG`, `position: negative`
  > *Latest discussion from @scheib: "I'd like to address dmitriid@'s and beaufortfrancois@ comments with a personal opinion.  I work on Chrome adding these capabilities.  We do strive to ..."*
- **W3C TAG:** [WebHID API (Human Interface Device)](https://github.com/w3ctag/design-reviews/issues/370) [closed] `Progress: review complete`, `Topic: accessibility`, `Topic: privacy`, `Provenance: Fugu`, `Topic: Input`
  > *Latest discussion from @cynthia: "We've looked at this during the Tokyo F2F.  Blunt question: will the device selector dialog come up every time the user tries to access the same devic..."*

#### 📦 Polyfills & NPM Ecosystem

- [@types/w3c-web-hid](https://www.npmjs.com/package/@types/w3c-web-hid) `v1.0.7` — TypeScript definitions for w3c-web-hid

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5172464636133376?gate=5836123360722944) *(chromestatus.com)*
  > The \*\*WebHID API\*\* provides web applications with direct, low-level access to Human Interface Devices (HIDs) over USB and Bluetooth It bridges the gap for devices that lack standard operating system drivers or offer spec...
- [chrome.com](https://developer.chrome.com/docs/capabilities/web-apis/hid-examples) *(developer.chrome.com)*
  > It bridges the gap for devices that lack standard operating system drivers or offer specialized functionality beyond standard pointer/keyboard inputs—such as mechanical keyboard configurators (e.g., VIA/Vial), game contr...
- [eyeson.com](https://docs.eyeson.com/blog/call-control-devices) *(docs.eyeson.com)*
  > It bridges the gap for devices that lack standard operating system drivers or offer specialized functionality beyond standard pointer/keyboard inputs—such as mechanical keyboard configurators (e.g., VIA/Vial), game contr...
- [css-tricks.com](https://css-tricks.com/platform-news-defaulting-to-logical-css-fugu-apis-custom-media-queries-and-wordpress-vs-italics) *(css-tricks.com)*
  > \*\*Desktop Launch:\*\* WebHID initially launched in \*\*Chrome 89\*\* for macOS, Windows, Linux, and ChromeOS as part of Project Fugu As covered by \*\*CSS-Tricks\*\* (\*"Apple declined to implement 16 Web APIs in Safari due to priv...
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-158-webhid-android) *(alexanderburgos.netlify.app)*
  > \*\*Mobile Support:\*\* \*\*Chrome 158\*\* brought the existing WebHID API surface to \*\*Chrome for Android\*\*, relying on platform-level plumbing introduced in \*\*Android 17 (API level 37)\*\* \*\*Key Limitations:\*\* Android WebView is...
- [alexharto.com](https://apis.alexharto.com/en/webhid) *(apis.alexharto.com)*
  > Standard keyboards and mice are blocked at the browser level to prevent keylogging and malicious input injection Sending commands back to the device via \`sendReport()\` and \`sendFeatureReport()\`

#### 🔗 Inbound Citations & Reverse Links

- [Intent to Prototype: WebHID on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/aEsVkIFFYPE/m/WXXEIgCZAwAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Intent to Prototype: WebHID on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: WebHI...
- [\[blink-dev\] Intent to Prototype: WebHID on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17170.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5172464636133376?gate=5836123360722944&lt;/strong&gt; · Links to previous Intent discussions
- [WebHID: Browser Support, API, Limitations](https://www.testmuai.com/learning-hub/webhid-browser-support) *(testmuai.com · 2026-04-30T12:00:00)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Chrome Platform Status - WebHID feature: &lt;strong&gt;chromestatus.com/feature/5172464636133376&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Support for WebHID](http://www.mail-archive.com/blink-dev@chromium.org/msg17902.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > \[blink-dev\] Intent to Ship: Support for WebHID Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Support for WebHID Chromestatus Thu, 29 Oct 2026 20:06:06 -0700 Contact emails \[email&#160;protected\] , \[em...
- [Re: \[blink-dev\] Intent to Ship: Support for WebHID](http://www.mail-archive.com/blink-dev@chromium.org/msg17903.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Re: \[blink-dev\] Intent to Ship: Support for WebHID Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Support for WebHID Mike Taylor Fri, 30 Oct 2026 06:37:16 -0700 If you're just extending WebHID to A...

#### 📚 Platform Documentation & References

- [WebHID API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API) *(developer.mozilla.org)*
- [navigator.hid not available · Issue #1 · whatwg/hid · GitHub](https://github.com/whatwg/hid/issues/1) *(github.com)*
- [webhid/EXPLAINER.md at main · WICG/webhid · GitHub](https://github.com/WICG/webhid/blob/main/EXPLAINER.md) *(github.com)*
- [HID: requestDevice() method - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/HID/requestDevice) *(developer.mozilla.org)*
- [developer.chrome.com/site/en/articles/hid/index.md at main · GoogleChrome/developer.chrome.com · GitHub](https://github.com/GoogleChrome/developer.chrome.com/blob/main/site/en/articles/hid/index.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webhid` on [wpt.fyi](https://wpt.fyi/results?q=feature:webhid) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 16.7% · Safari 16.7%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 16.7% · Safari 16.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webhid`](https://webstatus.dev/features/webhid), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.000016% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/77))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/459))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (76 found across 12 planned queries, 29 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 15 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 1 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (6 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 1 verified) · `web-features mapping` *(group "webhid", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webhid": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 12

---

