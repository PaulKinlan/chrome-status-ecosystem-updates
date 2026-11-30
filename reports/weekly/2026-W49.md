# 🌐 Chrome Web Platform Ecosystem Report — 2026-W49

> **Generated on:** 2026-11-30 | **Target Milestones:** Chrome 156, 157, 158, 159, 160
> **Search Engine:** Gemini (Google Grounded) + BRAVE | **Analysis Model:** Google Gemini (gemini-3.8-flash) | **AI synthesis:** 81 of 81 features
> **Momentum:** Momentum is the change in footprint since about four weeks ago, in tiers relative to the other features (66 of 81 features have an earlier number to compare with).

## 📊 Executive Snapshot

| Metric | Count | Description |
| :--- | :--- | :--- |
| **Features Tracked** | `81` | APIs & platform features analyzed across milestones |
| **High Ecosystem Momentum** | `7` | Features in the highest momentum tier (see Methodology) |
| **Multi-Engine Consensus** | `29` | Broad alignment across Chromium, Gecko, and WebKit |
| **Contested / Concerns** | `6` | Features with open vendor or security/privacy objections |
| **New Mentions This Week** | `689` | Net new articles, discussions, or standards updates |

## ⚡ Week-over-Week Ecosystem Deltas

### 🔄 Status Transitions

- [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [CSS corner shorthand properties ](#5152215540039680-css-corner-shorthand-properties-): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [Enhanced Canvas TextMetrics](#5075532483657728-enhanced-canvas-textmetrics): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [WebTransport connection statistics](#5120203192139776-webtransport-connection-statistics): Moved from *Enabled by default* to **Enabled by default** in Chrome 160
- [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab): Moved from *In developer trial (Behind a flag)* to **Origin trial** in Chrome 160

### 🚀 Momentum Shifts

- [Support for WebHID](#5172464636133376-support-for-webhid): Shifted from *Emerging* to **High** momentum
- [HTML install element](#5152834368700416-html-install-element): Shifted from *Moderate* to **High** momentum
- [Avoid caching module failures](#5214647044145152-avoid-caching-module-failures): Shifted from *Quiet* to **High** momentum
- [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type): Shifted from *Moderate* to **High** momentum
- [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode): Shifted from *Moderate* to **High** momentum
- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive): Shifted from *Moderate* to **High** momentum
- [Web Install API](#5183481574850560-web-install-api): Shifted from *High* to **Moderate** momentum
- [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export): Shifted from *Emerging* to **Moderate** momentum
- [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement): Shifted from *Emerging* to **Moderate** momentum
- [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer): Shifted from *Emerging* to **Moderate** momentum
- [CSS pseudo-class for navigation source element](#6327898878377984-css-pseudo-class-for-navigation-source-element): Shifted from *High* to **Moderate** momentum
- [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt): Shifted from *Emerging* to **Moderate** momentum
- [Language Detector API on Android](#5087964794322944-language-detector-api-on-android): Shifted from *Emerging* to **Moderate** momentum
- [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api): Shifted from *High* to **Moderate** momentum
- [CSS random() function](#5324559251275776-css-random-function): Shifted from *High* to **Moderate** momentum
- [HTML-in-canvas](#5172548013916160-html-in-canvas): Shifted from *High* to **Moderate** momentum
- [Compression dictionary transport Updates](#4895435813683200-compression-dictionary-transport-updates): Shifted from *High* to **Moderate** momentum
- [OfflineAudioContext incremental rendering](#5109900936085504-offlineaudiocontext-incremental-rendering): Shifted from *Emerging* to **Moderate** momentum
- [WebTransport headers and responseHeaders](#5194104408506368-webtransport-headers-and-responseheaders): Shifted from *Emerging* to **Moderate** momentum
- [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers): Shifted from *Emerging* to **Moderate** momentum
- [CSS position-visibility:anchor{s}-valid](#5136856479039488-css-position-visibilityanchors-valid): Shifted from *Quiet* to **Moderate** momentum
- [Single-axis scroll containers](#5067363861004288-single-axis-scroll-containers): Shifted from *Quiet* to **Emerging** momentum
- [CSS flow-start and flow-end alignment keywords](#5069051687731200-css-flow-start-and-flow-end-alignment-keywords): Shifted from *High* to **Emerging** momentum
- [Long Animation Frames style and layout duration](#5171478175809536-long-animation-frames-style-and-layout-duration): Shifted from *Quiet* to **Emerging** momentum
- [Overscroll Areas](#5261280285949952-overscroll-areas): Shifted from *Moderate* to **Emerging** momentum
- [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods): Shifted from *Moderate* to **Quiet** momentum
- [Popup Capability Delegation](#5091965583622144-popup-capability-delegation): Shifted from *Moderate* to **Quiet** momentum
- [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max): Shifted from *Emerging* to **Quiet** momentum
- [WebTransport receive stream](#5109912169480192-webtransport-receive-stream): Shifted from *Moderate* to **Quiet** momentum
- [Ship anchor-visible and anchor-valid, and deprecate the plural versions](#5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions): Shifted from *Emerging* to **Quiet** momentum
- [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget): Shifted from *Emerging* to **Quiet** momentum
- [Web haptics JavaScript API](#5167864517623808-web-haptics-javascript-api): Shifted from *Emerging* to **Quiet** momentum
- [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams): Shifted from *Emerging* to **Quiet** momentum
- [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value): Shifted from *Moderate* to **Quiet** momentum
- [WebGPU: WGSL Fragment Depth](#5663304168112128-webgpu-wgsl-fragment-depth): Shifted from *Emerging* to **Quiet** momentum
- [CSS Custom Highlight Universal Selector ::highlight(\*)](#5174965228929024-css-custom-highlight-universal-selector-highlight): Shifted from *Moderate* to **Quiet** momentum
- [WebTransport reliability attributes](#5094058497277952-webtransport-reliability-attributes): Shifted from *Emerging* to **Quiet** momentum
- [Decisions API](#5155080092385280-decisions-api): Shifted from *Moderate* to **Quiet** momentum

### 📰 Net New Publications & Discussions

- [Support for WebHID](#5172464636133376-support-for-webhid): +12 article(s)
- [HTML install element](#5152834368700416-html-install-element): +10 article(s)
- [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset): +9 article(s)
- [Avoid caching module failures](#5214647044145152-avoid-caching-module-failures): +10 article(s)
- [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type): +11 article(s)
- [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode): +21 article(s)
- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive): +6 article(s)
- [Web Install API](#5183481574850560-web-install-api): +10 article(s), 2 discussion(s)
- [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export): +10 article(s)
- [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement): +5 article(s)

### ✨ Newly Tracked Features

- [Deprecate and remove WebRTC peer connection method](#5160724576993280-deprecate-and-remove-webrtc-peer-connection-method) (Chrome 160, Deprecated)
- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](#5177569273053184-web-bluetooth-bluetoothremotegattservermaxwritewithoutresponsesize) (Chrome 160, Enabled by default)
- [Prompt API Sampling Mode](#6325545693478912-prompt-api-sampling-mode) (Chrome 160, Enabled by default)
- [RTP Header Extension Encryption](#5177732519559168-rtp-header-extension-encryption) (Chrome 160, Enabled by default)
- [SVG Path Data API](#4787972240179200-svg-path-data-api) (Chrome 160, Enabled by default)
- [Spec-compliant XML MIME type detection](#5092584283308032-spec-compliant-xml-mime-type-detection) (Chrome 160, Enabled by default)
- [Canvas2D tone mapping](#5077164932333568-canvas2d-tone-mapping) (Chrome 160, Enabled by default)
- [CSSPseudoElement.selectorText](#5071155760332800-csspseudoelementselectortext) (Chrome 160, Enabled by default)
- [WebAppLaunch: user activation on focus-existing launch delivery](#5191118118584320-webapplaunch-user-activation-on-focus-existing-launch-delivery) (Chrome 160, Enabled by default)
- [SharedWorkerConnectEventEmptyStringData](#5142074717503488-sharedworkerconnecteventemptystringdata) (Chrome 160, Enabled by default)

---

## 📋 Features Index

| Feature | Milestone | Category | Momentum | Consensus | Week Delta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Support for WebHID](#5172464636133376-support-for-webhid) | Chrome 158 | `Enabled by default` | **High** | Contested / Concerns Raised | ⚡ +12 art / +0 msgs |
| [HTML install element](#5152834368700416-html-install-element) | Chrome 158 | `Enabled by default` | **High** | Contested / Concerns Raised | ⚡ +10 art / +0 msgs |
| [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset) | Chrome 157 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +9 art / +0 msgs |
| [Avoid caching module failures](#5214647044145152-avoid-caching-module-failures) | Chrome 156 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +10 art / +0 msgs |
| [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type) | Chrome 159 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +11 art / +0 msgs |
| [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode) | Chrome 160 | `Enabled by default` | **High** | Chromium-Led | 🔄 Enabled by default |
| [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive) | Chrome 159 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [Web Install API](#5183481574850560-web-install-api) | Chrome 158 | `Enabled by default` | **Moderate** | Contested / Concerns Raised | ⚡ +10 art / +2 msgs |
| [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +10 art / +0 msgs |
| [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement) | Chrome 157 | `Origin trial` | **Moderate** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer) | Chrome 159 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +10 art / +0 msgs |
| [WebRTC Diagnostic Logging API](#5091582546149376-webrtc-diagnostic-logging-api) | Chrome 156 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [CSS pseudo-class for navigation source element](#6327898878377984-css-pseudo-class-for-navigation-source-element) | Chrome 156 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](#4886345347629056-object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed) | Chrome 158 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt) | Chrome 158 | `Stepped rollout` | **Moderate** | Multi-Engine Consensus | ⚡ +14 art / +0 msgs |
| [Remove FencedFrame element and window.fence APIs](#6366274495053824-remove-fencedframe-element-and-windowfence-apis) | Chrome 156 | `Deprecated` | **Moderate** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [WebTransport congestion control](#5180947573112832-webtransport-congestion-control) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +7 art / +0 msgs |
| [CSS text-overflow: &lt;string&gt; value](#6294595288825856-css-text-overflow-string-value) | Chrome 157 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization) | Chrome 160 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | 🔄 Enabled by default |
| [Language Detector API on Android](#5087964794322944-language-detector-api-on-android) | Chrome 157 | `Enabled by default` | **Moderate** | Contested / Concerns Raised | ⚡ +7 art / +0 msgs |
| [Disconnect WebSockets on BFCache entry](#5068439115923456-disconnect-websockets-on-bfcache-entry) | Chrome 157 | `Stepped rollout` | **Moderate** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +1 art / +0 msgs |
| [CSS random() function](#5324559251275776-css-random-function) | Chrome 156 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +8 art / +0 msgs |
| [HTML-in-canvas](#5172548013916160-html-in-canvas) | Chrome 157 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +9 art / +10 msgs |
| [Compression dictionary transport Updates](#4895435813683200-compression-dictionary-transport-updates) | Chrome 156 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +4 art / +6 msgs |
| [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [OfflineAudioContext incremental rendering](#5109900936085504-offlineaudiocontext-incremental-rendering) | Chrome 158 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +4 art / +0 msgs |
| [WebTransport headers and responseHeaders](#5194104408506368-webtransport-headers-and-responseheaders) | Chrome 156 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Deprecate and stop firing events during subframe removal](#5754395122860032-deprecate-and-stop-firing-events-during-subframe-removal) | Chrome 156 | `In developer trial (Behind a flag)` | **Moderate** | Chromium-Led | ⚡ +7 art / +0 msgs |
| [CSS position-visibility:anchor{s}-valid](#5136856479039488-css-position-visibilityanchors-valid) | Chrome 157 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries) | Chrome 160 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | 🔄 Enabled by default |
| [Permissions Policy: focus-without-user-activation](#5179186249465856-permissions-policy-focus-without-user-activation) | Chrome 158 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +9 art / +0 msgs |
| [Single-axis scroll containers](#5067363861004288-single-axis-scroll-containers) | Chrome 156 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [WebTransport Datagram writable streams and prioritization](#5183354944225280-webtransport-datagram-writable-streams-and-prioritization) | Chrome 159 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [CSS corner shorthand properties ](#5152215540039680-css-corner-shorthand-properties-) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | 🔄 Enabled by default |
| [IndexedDB: SQLite backend](#5161589557821440-indexeddb-sqlite-backend) | Chrome 156 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Expose ProgressEvent in service workers](#5069584943153152-expose-progressevent-in-service-workers) | Chrome 157 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Enhanced Canvas TextMetrics](#5075532483657728-enhanced-canvas-textmetrics) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | 🔄 Enabled by default |
| [CSS flow-start and flow-end alignment keywords](#5069051687731200-css-flow-start-and-flow-end-alignment-keywords) | Chrome 158 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | 🔄 Enabled by default |
| [WebTransport draining](#6427766428925952-webtransport-draining) | Chrome 158 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [CORS enforcement for Background Fetch](#6210300985606144-cors-enforcement-for-background-fetch) | Chrome 157 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +10 art / +0 msgs |
| [CSSImportRule.styleSheet ](#5123480866783232-cssimportrulestylesheet-) | Chrome 159 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [SVG textPath side attribute](#5422782593761280-svg-textpath-side-attribute) | Chrome 158 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [WebTransport connection statistics](#5120203192139776-webtransport-connection-statistics) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | 🔄 Enabled by default |
| [Long Animation Frames style and layout duration](#5171478175809536-long-animation-frames-style-and-layout-duration) | Chrome 157 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [Source Specific Multicast for Direct Sockets API](#6208452397498368-source-specific-multicast-for-direct-sockets-api) | Chrome 158 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [Overscroll Areas](#5261280285949952-overscroll-areas) | Chrome 157 | `Origin trial` | **Emerging** | Chromium-Led | ⚡ +3 art / +1 msgs |
| [Deprecate and remove WebRTC peer connection method](#5160724576993280-deprecate-and-remove-webrtc-peer-connection-method) | Chrome 160 | `Deprecated` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](#5177569273053184-web-bluetooth-bluetoothremotegattservermaxwritewithoutresponsesize) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab) | Chrome 160 | `Origin trial` | **Emerging** | Chromium-Led | 🔄 Origin trial |
| [Prompt API Sampling Mode](#6325545693478912-prompt-api-sampling-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Contested / Concerns Raised | ✨ New |
| [Web Authentication Conditional UI Passive Mode](#5068149209825280-web-authentication-conditional-ui-passive-mode) | Chrome 159 | `Origin trial` | **Emerging** | Chromium-Led | ⚡ +15 art / +0 msgs |
| [RTP Header Extension Encryption](#5177732519559168-rtp-header-extension-encryption) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [SVG Path Data API](#4787972240179200-svg-path-data-api) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ✨ New |
| [Spec-compliant XML MIME type detection](#5092584283308032-spec-compliant-xml-mime-type-detection) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ✨ New |
| [Canvas2D tone mapping](#5077164932333568-canvas2d-tone-mapping) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ✨ New |
| [CSSPseudoElement.selectorText](#5071155760332800-csspseudoelementselectortext) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [WebAppLaunch: user activation on focus-existing launch delivery](#5191118118584320-webapplaunch-user-activation-on-focus-existing-launch-delivery) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](#5124748525830144-serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-network-and-fetch-handler-fetch-requests) | Chrome 159 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +7 art / +0 msgs |
| [SharedWorkerConnectEventEmptyStringData](#5142074717503488-sharedworkerconnecteventemptystringdata) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [Case-sensitive anchor name matching in quirks mode](#5085237991309312-case-sensitive-anchor-name-matching-in-quirks-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy](#4885155494887424-webauthenticationremotedesktopallowedorigins-only-requires-affiliation-for-cloud-user-policy) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods) | Chrome 157 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +6 art / +0 msgs |
| [Popup Capability Delegation](#5091965583622144-popup-capability-delegation) | Chrome 157 | `In developer trial (Behind a flag)` | **Quiet** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max) | Chrome 157 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [WebTransport receive stream](#5109912169480192-webtransport-receive-stream) | Chrome 159 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [Ship anchor-visible and anchor-valid, and deprecate the plural versions](#5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions) | Chrome 157 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget) | Chrome 157 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | ⚡ +3 art / +0 msgs |
| [Web haptics JavaScript API](#5167864517623808-web-haptics-javascript-api) | Chrome 156 | `In developer trial (Behind a flag)` | **Quiet** | Chromium-Led | — |
| [Local network access restrictions](#5152728072060928-local-network-access-restrictions) | Chrome 156 | `Stepped rollout` | **Quiet** | Partial Multi-Engine Interest | ⚡ +6 art / +0 msgs |
| [Background layer count independence ](#5144333908049920-background-layer-count-independence-) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +7 art / +0 msgs |
| [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [WebGPU: WGSL Fragment Depth](#5663304168112128-webgpu-wgsl-fragment-depth) | Chrome 156 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +2 art / +0 msgs |
| [Use scroll-snap-type: pair to snap to a single element](#5124378896498688-use-scroll-snap-type-pair-to-snap-to-a-single-element) | Chrome 156 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Media element pseudo-classes](#5068277495758848-media-element-pseudo-classes) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [CSS Custom Highlight Universal Selector ::highlight(\*)](#5174965228929024-css-custom-highlight-universal-selector-highlight) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [WebTransport reliability attributes](#5094058497277952-webtransport-reliability-attributes) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Decisions API](#5155080092385280-decisions-api) | Chrome 157 | `In developer trial (Behind a flag)` | **Quiet** | Chromium-Led | ⚡ +2 art / +0 msgs |

---

## 🔍 Feature Ecosystem Deep Dives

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

- **Momentum:** **High** (+175 points since 2026-11-02; footprint 700 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** WebHID has established itself as a vital foundation for browser-based hardware utilities such as mechanical keyboard configurators, macro pads, and peripheral control software, expanded to mobile endpoints in Chrome 158 on Android 17 without API surface changes. However, the ecosystem remains divided because Chromium engines are alone in driving adoption, while Safari and Firefox resist implementation due to hardware attack surface and privacy risks. Consequently, WebHID functions as a Chromium-exclusive capability that requires explicit fallback handling for other engines and embedded web views.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt WebHID as a progressive enhancement by checking for \`navigator.hid\` before invocation and providing fallback instructions or desktop utility downloads for unsupported browsers. For mobile deployments, ensure your web application accounts for older Android releases prior to API level 37 as well as Android WebView environments where device choice prompts are disabled.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Dropping venue concern, as it's moved to the WHATWG. We can figure out the details there going forward...."
- Standards Activity (Mozilla): Latest discussion from @scheib: "I'd like to address dmitriid@'s and beaufortfrancois@ comments with a personal opinion.  I work on Chrome adding these capabilities.  We do strive to ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Show HN: Browser based tool for programming ch57x macro-pads" (3 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **12 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Show HN: Browser based tool for programming ch57x macro-pads](https://news.ycombinator.com/item?id=48662242) — *Hacker News (3 pts, 0 comments)*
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
- [@elgato-stream-deck/webhid](https://www.npmjs.com/package/@elgato-stream-deck/webhid) `v7.9.0` — An npm module for interfacing with the Elgato Stream Deck in the browser
- [shuttle-webhid](https://www.npmjs.com/package/shuttle-webhid) `v1.0.0` — An npm module for interfacing with the Contour Shuttle devices in Node.js
- [@point-of-sale/webhid-barcode-scanner](https://www.npmjs.com/package/@point-of-sale/webhid-barcode-scanner) `v1.2.2` — This is an library that allows you to use a Honeywell, Zebra or DataLogic (and perhaps other manufacturers) barcode scanners in HID POS mode using WebHID.

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5172464636133376?gate=6232343911202816) *(cr-status.appspot.com)*
  > The \*\*WebHID (Human Interface Device) API\*\* enables web applications to directly interact with hardware human interface devices over USB or Bluetooth beyond standard system input mappings (such as default mouse, keyboard...
- [gendn.dev](http://gendn.dev/v158/support-for-webhid) *(gendn.dev)*
  > Web applications can prompt users for permission to select a device, inspect report descriptors, and send/receive input, output, and feature reports \*\*Browser Compatibility Matrix\*\*: MDN highlights that WebHID is primari...
- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-158-webhid-android) *(azeemhassni.com)*
  > \*\*Android Expansion\*\*: \*\*Chrome 158\*\* extended the API to Android endpoints running \*\*Android 17 (API Level 37)\*\* or later without changing the web-exposed JavaScript surface (\`navigator.hid\`) \*\*Key Use Cases\*\*: Customiz...
- [chrome.com](https://developer.chrome.com/docs/capabilities/web-apis/hid-examples) *(developer.chrome.com)*
  > \*\*Key Use Cases\*\*: Customizing mechanical keyboards (e.g., VIA/Vial configurators), tuning gaming peripherals and controllers (DualShock, Joy-Cons), controlling LED arrays, and handling hardware mute/call buttons on call...
- [thechromebooks.com](https://thechromebooks.com/posts/chrome-158-arrives-webhid-lands-on-android-17-xslt-dies-for-good-and-why-chromeos-skipped-157) *(thechromebooks.com)*
  > \*\*Key Use Cases\*\*: Customizing mechanical keyboards (e.g., VIA/Vial configurators), tuning gaming peripherals and controllers (DualShock, Joy-Cons), controlling LED arrays, and handling hardware mute/call buttons on call...
- [chrome.com](https://developer.chrome.com/docs/extensions/how-to/web-platform/webhid) *(developer.chrome.com)*
  > \*\*Chrome Extensions Support\*\*: Documentation details how Manifest V3 extension service workers can utilize WebHID to build hardware control directly into extension background scripts

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebHID on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17170.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > \[blink-dev\] Intent to Prototype: WebHID on Android Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebHID on Android Matt Reynolds Thu, 13 Aug 2026 13:59:55 -0700 Contact emails \[email&#160;protect...
- [Intent to Ship: WebHID (Human Interface Device)](https://groups.google.com/a/chromium.org/g/blink-dev/c/rL1csFYD1Ms/m/3qgPuZACCQAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Intent to Ship: WebHID (Human Interface Device) Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: W...
- [Intent to Prototype: WebHID on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/aEsVkIFFYPE) *(groups.google.com · 2026-08-13T00:00:00)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Intent to Prototype: WebHID on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: WebHI...
- [WebHID: Browser Support, API, Limitations](https://www.testmuai.com/learning-hub/webhid-browser-support) *(testmuai.com · 2026-04-30T12:00:00)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Chrome Platform Status - WebHID feature: &lt;strong&gt;chromestatus.com/feature/5172464636133376&lt;/strong&gt;
- [Intent to Implement: WebHID (Human Interface Device)](https://groups.google.com/a/chromium.org/g/blink-dev/c/OaDCpCaEe_4/m/eRqOcJ_eCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > https://www.&lt;strong&gt;chromestatus.com/feature/5172464636133376&lt;/strong&gt; · Requesting approval to ship? No. unread, Sep 28, 2018, 9:48:52 AM9/28/18 ·  ·  ·  · Reply to author · Sign in to reply to author · Forward · Sig...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HID) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HIDDevice) *(developer.mozilla.org)*
- [github.com](https://github.com/mozilla/standards-positions/issues/459) *(github.com)*
- [GitHub - whatwg/hid: Web API for accessing Human Interface Devices (HID) · GitHub](https://github.com/whatwg/hid) *(github.com)*
- [GitHub - gregstoll/hid: Web API for accessing Human Interface Devices (HID) · GitHub](https://github.com/gregstoll/hid) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webhid` on [wpt.fyi](https://wpt.fyi/results?q=feature:webhid) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 16.7% · Safari 16.7%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 16.7% · Safari 16.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webhid`](https://webstatus.dev/features/webhid), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.000015% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/77))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/459))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (73 found across 12 planned queries, 50 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 12 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (2 found, 1 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (6 found, 1 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 4 verified) · `web-features mapping` *(group "webhid", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webhid": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 12

---

<a id="5152834368700416-html-install-element"></a>
### [HTML install element](https://chromestatus.com/feature/5152834368700416)

- **Milestone:** Chrome 158 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5152834368700416](https://chromestatus.com/feature/5152834368700416) · [chromestatuslite.com/feature/5152834368700416](https://chromestatuslite.com/feature/5152834368700416)
- **Specification:** [https://wicg.github.io/install-element](https://wicg.github.io/install-element)
- **Chromium Bug:** [https://issues.chromium.org/issues/454827186](https://issues.chromium.org/issues/454827186)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/install) (Chrome: `—`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`install`](https://webstatus.dev/features/install)*

#### 📝 Overview

Chrome can now trigger a request for the browser to install a web app, given a manifest URL and optional manifest ID. The \`&lt;install&gt;\` element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling \`beforeinstallprompt\` events. The element is launching in parallel with \[Web Install API\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5183481574850560), specifically the \`navigator.install()\` method, the imperative entry point to the same installation capability.   Admins can control this feature in either of two ways: 1. With enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), admins can disable user web app installs in general, including installs initiated via \`navigator.install()\` and &lt;install&gt;.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), admins can allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

> **Motivation:** The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+150 points since 2026-11-02; footprint 616 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"HTML install element browser position WebKit Gecko"`, `"HTML install element Chrome web install API WICG"`
- **Analysis:** The \`&lt;install&gt;\` element, shipping alongside the \`navigator.install()\` Web Install API in Chrome 158, introduces a declarative, browser-controlled UI element for installing same-origin and cross-origin web applications without JavaScript. Co-developed by Google and Microsoft within Chromium, it relies on restricted permission-element styling to prevent spoofing. However, because the feature is unsupported outside Chromium, its broader web platform presence remains severely single-vendor.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt the \`&lt;install&gt;\` element strictly as a progressive enhancement for Chromium-based browsers, while maintaining traditional PWA installation flows and same-origin entry points for Safari and Firefox users. Avoid relying on cross-origin installation as a primary user flow until multi-vendor consensus is established.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Install web apps with the new HTML install element" (32 points, 14 comments).

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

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
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > With the launch of desktop Chrome 158 (November 2026), developers can trigger web application installations using either a declarative HTML element (\`&lt;install&gt;\`) or an imperative JavaScript API (\`navigator.install()\`) \*\*...
- [chromestatus.com](https://chromestatus.com/feature/5183481574850560) *(chromestatus.com)*
  > With the launch of desktop Chrome 158 (November 2026), developers can trigger web application installations using either a declarative HTML element (\`&lt;install&gt;\`) or an imperative JavaScript API (\`navigator.install()\`) \*\*...
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > With the launch of desktop Chrome 158 (November 2026), developers can trigger web application installations using either a declarative HTML element (\`&lt;install&gt;\`) or an imperative JavaScript API (\`navigator.install()\`) \*\*...
- [loaiamr.com](https://www.loaiamr.com/blog/chrome-158-install-element-navigator-install) *(loaiamr.com)*
  > \*\*Cross-Origin App Acquisition:\*\* A website can offer to install an application hosted on a different domain given a target manifest URL and optional manifest ID This unlocks web-based app stores, directory listings, and...
- [reddit.com](https://www.reddit.com/r/PWA/comments/1oub6ml/web_install_api_a_glimmer_of_hope) *(reddit.com)*
  > This unlocks web-based app stores, directory listings, and suite launchers Highlights how the feature democratizes PWA distribution by allowing single-click installations without proprietary platform app stores

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt;...
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0...
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement Chromestatus - https://chromestatus.com/feature/5152834368700416 &lt;strong&gt;Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef&lt;/strong&gt; Reviewed-on: h...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#1...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/install-element/blob/main/README.md) *(github.com)*
- [github.com](https://github.com/WICG/install-element/blob/main/explainer-manifest-url.md) *(github.com)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [Updates for Chrome 158 release by Elchi3 · Pull Request #31245 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31245) *(github.com)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [HTML install element Demo](https://microsoftedge.github.io/Demos/pwa-install-element)
- [HTML install element Demo](https://kbhlee2121.github.io/pwa/web-install-manifest-url/only-elements.html)

#### 🌐 Web-features Group Context

*group-level data: web-features [`install`](https://webstatus.dev/features/install)*

- **Chrome usage:** 0.00046% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 12 planned queries, 38 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 12 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (4 found, 1 verified) · `Hacker News Algolia` (8 found, 2 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "install", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "install" has no test results)* · `Sources cited by the AI synthesis` (3 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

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

- **Momentum:** **High** (+150 points since 2026-11-02; footprint 410 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** CSS text-decoration-inset (part of CSS Text Decoration Level 4) gives authors native control over trimming or extending underlines, overlines, and line-throughs relative to inline text boundaries. With Chrome 157 enabling percentage and length support by default alongside earlier implementation in Firefox 146 and recent WebKit Safari Technology Preview builds, the feature has achieved broad multi-engine consensus. It eliminates legacy workarounds that relied on pseudo-elements or background gradients, offering robust support for multiline text wrapping.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should leverage text-decoration-inset today using progressive enhancement via \`@supports (text-decoration-inset: 1px)\`. Wrapping custom inset rules or hover transitions in feature queries ensures modern browsers render refined decorative lines while older browsers gracefully display traditional text decorations.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1780887: \[meta\] \[css-text-decor\] implement text-decoration-inset to modify the length of underline etc](https://bugzilla.mozilla.org/show_bug.cgi?id=1780887) `[NEW]`
- **Mozilla (Gecko):** [Bug #1981310: \[Inactive CSS\] Add text-decoration-inset in inactive CSS](https://bugzilla.mozilla.org/show_bug.cgi?id=1981310) `[NEW]`
- **Mozilla (Gecko):** [Bug #2072125: New wpt failures in /css/ \[css-transitions/properties-value-003.html, css-transitions/properties-value-inherit-003.html, css-animations/text-decoration-inset-auto.html\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2072125) `[NEW]`
- **Mozilla (Gecko):** [Bug #2092882: New wpt failures in /css/css-text-decor/text-decoration-inset-percentage-slice.html](https://bugzilla.mozilla.org/show_bug.cgi?id=2092882) `[NEW]`
- **Mozilla (Gecko):** [Bug #2092990: New wpt failures in /css/css-text-decor/ \[text-decoration-inset-percentage-clone.html, text-decoration-inset-percentage-negative-multiline.html, text-decoration-inset-percentage-padding.html\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2092990) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/blog/new-in-chrome-154?hl=en) *(developer.chrome.com)*
  > The \`text-decoration-inset\` CSS property controls how far text decorations (underlines, overlines, and line-throughs) are inset (trimmed) or outset (extended) relative to the start and end edges of a text run \*\*Syntax:\*\*...
- [youtube.com](https://m.youtube.com/shorts/slGH6f2XY7E) *(m.youtube.com)*
  > \*\*Behavior:\*\* Positive values shorten/inset the decoration; negative values extend/outset it past the text boundaries These legacy approaches broke whenever text wrapped across multiple lines. \`text-decoration-inset\` han...
- [artdirectiondaily.com](https://artdirectiondaily.com/issues/2026-11-08-chrome-underline-stops-short-word.html) *(artdirectiondaily.com)*
  > These legacy approaches broke whenever text wrapped across multiple lines These legacy approaches broke whenever text wrapped across multiple lines. \`text-decoration-inset\` handles inline fragments natively, preserving l...
- [text-decoration-inset is Like Padding for Text Decorations \| CSS-Tricks](https://css-tricks.com/text-decoration-inset-is-like-padding-for-text-decorations) *(css-tricks.com)*
  > \*\*Focus:\*\* Conceptual overview and practical problem-solving \*\*Key Insights:\*\* CSS-Tricks frames \`text-decoration-inset\` as "padding for text decorations
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com)*
  > \*\*Focus:\*\* Browser engine integration, developer guides, and release notes
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-154-text-decoration-ux) *(alexanderburgos.netlify.app)*
  > \*\*Interoperability:\*\* Working alongside properties like \`text-underline-offset\`, \`text-decoration-skip-ink\`, and \`text-decoration-skip-spaces\` \*\*Focus:\*\* Design integration and typography precision

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#...
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com · 2026-10-02T00:49:44)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window...
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1649 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1649) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ Bug: 468928416, 498974811 Change-Id: I177fe03d66a65e...
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #2228 · txwdzxq/chromium · GitHub](https://github.com/txwdzxq/chromium/pull/2228) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ Bug: 468928416, 498974811 Change-Id: I177fe03d66a65e...

#### 📚 Platform Documentation & References

- [text-decoration-inset CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) *(developer.mozilla.org)*
- [CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1349) *(github.com)*
- [CSS text decoration - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 81.4% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 82.4% · Safari 83.9%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (72 found across 11 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 10 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (5 found, 5 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "text-decoration", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "text-decoration": Chrome 89.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5214647044145152-avoid-caching-module-failures"></a>
### [Avoid caching module failures](https://chromestatus.com/feature/5214647044145152)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5214647044145152](https://chromestatus.com/feature/5214647044145152) · [chromestatuslite.com/feature/5214647044145152](https://chromestatuslite.com/feature/5214647044145152)
- **Specification:** [https://github.com/whatwg/html/pull/10327](https://github.com/whatwg/html/pull/10327)
- **Chromium Bug:** [https://issues.chromium.org/issues/534781954](https://issues.chromium.org/issues/534781954)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`

#### 📝 Overview

Currently web developers cannot retry failed module loads, as these failures are being cached (and retries just result in immediate failures). This change to the module loading behavior enables failed module loads to be manually retried (e.g. by calling \`import()\` again), solving real developer (and user) pain when it comes to using modules over unstable networks.

> **Motivation:** This change enables developers to retry failed module loads (e.g. due to network failures).

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+150 points since 2026-11-02; footprint 340 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WHATWG HTML pull 10327 avoid caching module failures"`, `"javascript dynamic import retry failed module load chrome"`, `"Avoid caching module failures firefox webkit safari gecko"`
- **Analysis:** This web platform change updates the WHATWG HTML standard so that failed module fetches are evicted from the browser's internal module map rather than permanently cached. Driven by strong developer demand, it allows failed dynamic imports to be retried over unstable networks without requiring full page reloads or cache-busting query parameter hacks. The feature achieves broad engine alignment, having shipped in Firefox 155, Chrome/Edge 156, and WebKit Safari Technology Preview.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should adopt simple retry wrappers around dynamic \`import()\` calls (or framework helpers like \`React.lazy()\`) to gracefully recover from transient network drops. Teams should complement this with CDN asset retention policies so old build chunks remain available during active user sessions after a production deploy.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Chrome Stops Caching Failed Module Imports: How to Build Real Retry Logic for Lazy-Loaded Code \| Trade Assistance LLC](https://trade-assistance.com/blog/chrome-stops-caching-failed-module-imports-retry-dynamic-import) *(trade-assistance.com)*
  > The \*\*"Avoid Caching Module Failures"\*\* feature addresses a long-standing issue in JavaScript module loading Historically, the HTML Standard specified that the browser's internal \*\*module map\*\* must cache every module lo...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/avoid-caching-module-failures) *(chrome-platform-showcase.com)*
  > Historically, the HTML Standard specified that the browser's internal \*\*module map\*\* must cache every module load result While this prevented duplicate network requests for successful imports, it also meant that \*\*failed...
- [pixoptimo.com](https://pixoptimo.com/javascript-module-retry-chrome-156) *(pixoptimo.com)*
  > \*\*Impact:\*\* Web developers can now build natural retry mechanisms (such as calling \`import()\` again inside a user-facing retry button or an exponential backoff loop) without relying on fragile hacks \*"JavaScript Module R...
- [netlify.app](https://alexanderburgos.netlify.app/blog/retryable-dynamic-imports-chrome-156) *(alexanderburgos.netlify.app)*
  > \*"Retryable Dynamic Imports: Resilient Lazy-Loading"\* (Alexander Burgos)
- [dev.to](https://dev.to/sachith1/handling-reactlazy-chunk-load-errors-after-deployment-185a) *(dev.to)*
  > \*\*The Historical Pain:\*\* Modern Single-Page Applications (SPAs) rely heavily on code-splitting via \`import()\` or \`React.lazy()\` On mobile networks, transient connection drops caused "sticky" errors (e.g., \`TypeError: Fai...
- [reddit.com](https://www.reddit.com/r/CodingHelp/comments/142b1vo/browser_caching_issue_when_codesplitting_failed) *(reddit.com)*
  > On mobile networks, transient connection drops caused "sticky" errors (e.g., \`TypeError: Failed to fetch dynamically imported module\`), leaving UI routes permanently blank until the user performed a hard page refresh

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks!...
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com · 2026-09-14T08:09:53)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Daniel has Add retriable module loading keys #30604 for https://&lt;strong&gt;chromestatus.com/feature/5214647044145152&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact ema...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 ...

#### 📚 Platform Documentation & References

- [Avoid caching module failures · Issue #4335 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4335) *(github.com)*
- [GitHub - fatso83/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/fatso83/retry-dynamic-import) *(github.com)*
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 12 planned queries, 27 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (6 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **High** (+150 points since 2026-10-26; footprint 290 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The \`datagramsReadableType\` constructor option refines WebTransport by defaulting incoming datagram streams to non-byte \`ReadableStream\`s, thereby preserving discrete message boundaries and zero-length payloads by default. Applications requiring custom memory buffer management can explicitly opt into BYOB readers using \`datagramsReadableType: "bytes"\`. Browser engines have aligned around this specification change, with Chromium enabling it by default in release 159 alongside implementations progressing in WebKit and Gecko.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams utilizing WebTransport with BYOB readers (\`getReader({ mode: "byob" })\`) must immediately add \`datagramsReadableType: "bytes"\` to their \`WebTransport\` constructor calls to avoid runtime errors. Teams using standard readers should audit their message-parsing logic to take advantage of preserved datagram boundaries without requiring extra code changes.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **11 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > The \*\*WebTransport Datagram readable stream type\*\* update introduces the \`datagramsReadableType\` option to the \`WebTransportOptions\` dictionary Because datagrams are discrete messages rather than continuous byte streams,...
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848/activity) *(chromestatus.com)*
  > \*\*Developer Breaking Change Alert:\*\* Codebases that previously attempted to open a BYOB reader (\`getReader({ mode: "byob" })\`) without explicitly configuring the transport constructor will now throw a \`TypeError\` Develop...
- [appspot.com](https://cr-status.appspot.com/feature/5148774971342848) *(cr-status.appspot.com)*
  > \*\*Firefox:\*\* Positive stance; resolving reader updates via Bug 2007755 \*\*WebKit (Safari):\*\* Implemented in the main branch codebase
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aa86417.edf999b6.71d4e.0a07.GAE%40google.com) *(groups.google.com)*
  > \*\*WebKit (Safari):\*\* Implemented in the main branch codebase
- [\[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17839.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Chromestatus Wed, 21 Oct 2026 13:52:50 -...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17839.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Chromestatus Wed, 21 Oct 2026 13:52:50 -...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17963.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Sun, 08 Nov...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17926.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5148774971342848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Chris Harrelson Wed, 04 ...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/readable) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2024/WD-webtransport-20240531) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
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

- **Momentum:** **High** (+150 points since 2026-11-02; footprint 220 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Capability Elements Icon-only mode introduces the declarative \`displayhint="icon-only"\` attribute for single-capability HTML elements (\`&lt;camera&gt;\`, \`&lt;microphone&gt;\`, and \`&lt;geolocation&gt;\`), allowing web applications to render compact, textless icon buttons for space-constrained layouts like video call floating trays and map controls. Chromium leads ecosystem adoption with desktop and mobile shipping targeted for Chrome 160, while the specification is being developed under a W3C Media Capture Extensions pull request and TAG review. Other major engine vendors have not yet declared formal standard positions on this display modification.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building dense UI components should implement \`displayhint="icon-only"\` using progressive enhancement on single-capability controls, while ensuring layouts gracefully accommodate default localized text pill fallbacks in non-supporting browsers.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **21 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-157-capability-elements-permission-ux) *(alexanderburgos.netlify.app)*
  > The \*\*Capability Elements Icon-only mode\*\* feature introduces a declarative attribute—\`displayhint="icon-only"\` (also referenced in early blog/spec iterations as \`displaymode="icon-only"\`)—for native HTML Capability Elem...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/capability-elements-icon-only-mode) *(chrome-platform-showcase.com)*
  > \*\*The Problem:\*\* Previously, native capability elements defaulted to horizontal pill buttons containing mandatory localized text (e.g., "Use camera" or "Share location") While this prevented clickjacking, wide text pills...
- [chromium.org](https://issues.chromium.org/583741580) *(issues.chromium.org)*
  > \*\*The Solution:\*\* The \`displayhint\` attribute allows authors to render these capability tags as compact, textless square or circular icon buttons \*\*Security & Accessibility Invariants:\*\* Unlike custom JavaScript buttons ...
- [gendn.dev](http://gendn.dev/v160/capability-elements-icon-only-mode/critique) *(gendn.dev)*
  > Multi-capability elements like \`&lt;usermedia&gt;\` are intentionally excluded from icon-only collapsing to prevent user confusion over complex, multi-device access requests
- [\[blink-dev\] Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18011.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Chromestatus Thu, 12 Nov 2026 07:52:26 -0800 Contact ema...
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18067.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Chris Harrelson Mon, 23 Nov 2026 13:34:3...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18011.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Chromestatus Thu, 12 Nov 2026 07:52:26 -0800 Contact ema...
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18067.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Chris Harrelson Mon, 23 Nov 2026 13:34:3...
- [\[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18045.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Vladimir Levin Wed, 18 Nov 2026 09:59:36 -0800 H...
- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Launch: launch/4475538 Chromestatus: &lt;strong&gt;chromestatus.com/feature/5107682460696576&lt;/strong&gt; Bug: 514564817 Change-Id: I1ab1f1d473e2be948891a11337786911da68296f Reviewed-on: https://chromium-review.googlesource.com/c/...
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Launch: launch/4475538 Chromestatus: &lt;strong&gt;chromestatus.com/feature/5107682460696576&lt;/strong&gt; Bug: 514564817 Change-Id: I1ab1f1d473e2be948891a11337786911da68296f Reviewed-on: https://chromium-review.googlesource.com/c/...

#### 📚 Platform Documentation & References

- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2096457) *(bugzilla.mozilla.org)*
- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)*
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)*
- [Capability Element - &lt;usermedia&gt; (former PEPC) · Issue #651 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/651) *(github.com)*
- [Uniformly cite \`prompt the user to choose\` from Permissions spec. by otherdaniel · Pull Request #187 · w3c/mediacapture-extensions · GitHub](https://github.com/w3c/mediacapture-extensions/pull/187) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `permissions` on [wpt.fyi](https://wpt.fyi/results?q=feature:permissions) (via webstatus.dev) — stable: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 36.8%; experimental: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 36.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`permissions`](https://webstatus.dev/features/permissions), shared with 5 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/19))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (49 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 5 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "permissions", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "permissions": Chrome 68.4% passing (stable))*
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

- **Momentum:** **High** (+145 points since 2026-10-26; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Updating \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` to return \`Promise&lt;undefined&gt;\` aligns Chromium with the updated W3C Media Session specification. This change enables user agents to handle asynchronous capture pause policies and prompt user permissions while standardizing DOMException handling for inactive documents. Although video conferencing media actions remain in Limited Availability across engines, this promise-based refinement significantly improves reliability for web-based calling applications.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers using Media Session video conferencing controls should wrap calls to \`setMicrophoneActive()\` and \`setCameraActive()\` in \`await\` expressions or \`.catch()\` handlers to gracefully handle potential rejections such as \`InvalidStateError\`. Because JavaScript \`await\` seamlessly handles both promises and synchronous values, adopting this pattern provides backward compatibility while taking immediate advantage of modern browser implementations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed] `venue: W3C`, `position: positive`, `topic: API`, `team: Media`
  > *Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5188639100370944/activity) *(chromestatus.com)*
  > The update to \*\*\`MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()\`\*\* changes the return type of \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCamera...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/mediasession-return-promise-undefined-from-setmicrophoneactive-and-setcameraacti/conformance) *(chrome-platform-showcase.com)*
  > \*\*Missing Arguments / WebIDL Alignment:\*\* Missing required arguments now result in a rejected promise containing a \`TypeError\` rather than throwing a synchronous exception
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefine...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefine...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17917.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5188639100370944`)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...

#### 📚 Platform Documentation & References

- [Media Session](https://www.w3.org/TR/mediasession) *(w3.org)*
- [github.com](https://github.com/w3c/mediasession/issues/317) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setCameraActive) *(developer.mozilla.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240926) *(w3.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240414) *(w3.org)*

#### 🧪 Interactive Demos & Samples

- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Demo](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setMicrophoneActive)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- **Chrome usage:** 0.029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (30 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "media-session", shared with 11 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-session": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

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

- **Momentum:** **Moderate** (+140 points since 2026-11-02; footprint 665 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Web Install API navigator install WebKit standards position"`, `"Web Install API navigator install developer feedback PWA"`
- **Analysis:** The Web Install API (\`navigator.install()\`), launching in Chrome 158 alongside the declarative HTML \`&lt;install&gt;\` element, introduces a standardized programmatic mechanism to initiate PWA installation flows and web app catalog distribution. While PWA developers strongly favor this model over the legacy, fragile \`beforeinstallprompt\` event, cross-engine consensus remains heavily divided. Chromium and Edge lead implementation, whereas other major engine vendors and standards bodies harbor reservations regarding programmatic cross-origin app acquisition.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt \`navigator.install()\` strictly as a progressive enhancement by checking \`'install' in navigator\` before invocation. Sites must maintain traditional manifest links and reliable fallback navigation targets to ensure seamless experiences for users on Safari, Firefox, and unflagged browser environments.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "The Web Install API is ready for testing" (3 points, 0 comments).

#### ⚡ What Happened This Week

- 💬 **2 new community discussions** found
- 📰 **10 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [The Web Install API is ready for testing](https://news.ycombinator.com/item?id=46040517) — *Hacker News (3 pts, 0 comments)*
- 🐦 [Chrome 158が公開、XSLTサポートが終了 - Web Install API対応、Android版ではWebHIDにも (窓の杜) https://t.co/cUnLI1fq34](https://twitter.com/dotHTML5/status/2125537599364145298) — *Twitter / X by @dotHTML5 (0 likes/RTs, 0 replies)*
- 🐦 [窓の杜 on X: "「Google Chrome 158」が公開 ～204件の脆弱性を修正、「XSLT」サポートが終了／「Web Install API」対応、Android版では「WebHID」にも https://t.co/7ZYDTn3omz" / X](https://x.com/madonomori/status/2122903906049257557) — *Twitter / X by @madonomori (0 likes/RTs, 0 replies)*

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
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > Recent developer articles, tutorials, official announcements, and community reactions highlight the \*\*Web Install API\*\* (\`navigator.install()\`) and the parallel \*\*HTML \`&lt;install&gt;\` element\*\* launching in \*\*Chrome 158\*\* Th...
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > Recent developer articles, tutorials, official announcements, and community reactions highlight the \*\*Web Install API\*\* (\`navigator.install()\`) and the parallel \*\*HTML \`&lt;install&gt;\` element\*\* launching in \*\*Chrome 158\*\* \*\*...
- [swrice.com](https://swrice.com/web-install-api) *(swrice.com)*
  > The Web Install API introduces a standardized, predictable way for websites to trigger Progressive Web App (PWA) installation flows It addresses long-standing developer pain points with the legacy, Chromium-only \`beforei...
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > \*\*Declarative (\`&lt;install&gt;\` element)\*\*: A zero-JavaScript, browser-rendered button affordance The browser controls the text, language, and anti-spam limits to ensure user trust
- [Install web apps with the new HTML install element  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com)*
  > \*\*Declarative (\`&lt;install&gt;\` element)\*\*: A zero-JavaScript, browser-rendered button affordance The browser controls the text, language, and anti-spam limits to ensure user trust

#### 🔗 Inbound Citations & Reverse Links

- [Intent to Prototype: Web Install API](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyIcrJX33ik) *(groups.google.com · 2024-04-12T00:00:00)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > Intent to Prototype: Web Install API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Web Ins...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > The &lt;install&gt; element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling beforeinstallprompt events. The element is proposed to ship together with ...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Ship: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Install API 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:37:56 -0700 Contact emails \[email&#160;protect...
- [\[blink-dev\] Intent to Prototype: Web Install API](https://www.mail-archive.com/blink-dev@chromium.org/msg09966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Prototype: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Install API 'Diego Gonzalez' via blink-dev Fri, 12 Apr 2024 08:27:16 -0700 Contact emails \[email...
- [\[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16259.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Extend Experiment: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Web Install API 'Lia Hiscock' via blink-dev Fri, 03 Apr 2026 11:25:40 -0700 Contact ...

#### 📚 Platform Documentation & References

- [WEB INSTALL API Diego González, Amanda Baker with guests](https://www.w3.org/2024/Talks/TPAC/breakouts/web-install-api.pdf) *(w3.org)*
- [MSEdgeExplainers/WebInstall/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/WebInstall/explainer.md) *(github.com)*
- [Installing web apps as a new platform feature – 12 March 2024](https://www.w3.org/2024/03/12-installing-web-apps-breakout-2024-minutes.html) *(w3.org)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/pwa/install-web-app.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/pwa/install-web-app.md) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Web Install API Demo](https://microsoftedge.github.io/Demos/pwa-install-api)
- [Web Install API Demo](https://kbhlee2121.github.io/pwa/web-install-manifest-url/index.html)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `navigator-install` on [wpt.fyi](https://wpt.fyi/results?q=feature:navigator-install) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`navigator-install`](https://webstatus.dev/features/navigator-install)*

- **Chrome usage:** 0% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/375))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 50 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 11 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (1 found, 1 verified) · `Dev.to Community Blogs` (4 found, 1 verified) · `Hacker News Algolia` (8 found, 1 verified) · `Standards Positions` (5 found, 5 verified) · `Engine Bug Trackers` (10 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 1 verified) · `web-features mapping` *(group "navigator-install", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "navigator-install": no stable pass rate for Chrome yet)* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 20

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

- **Momentum:** **Moderate** (+140 points since 2026-11-02; footprint 340 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** WebTransport.exportKeyingMaterial() exposes TLS keying material exporter functionality to web applications, allowing developers to derive cryptographically secure, session-bound secrets for channel binding and custom protocol security without extra network roundtrips. Enabled by default in Chrome 159, Chromium's implementation automatically incorporates the HTTP/3 CONNECT stream ID into the TLS exporter context to ensure session isolation even when sharing underlying connections. While specified in the W3C WebTransport Candidate Recommendation, engine alignment is ongoing as Firefox and WebKit update their implementations to match the standardized three-argument signature.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building high-security or real-time WebTransport applications should feature-detect \`WebTransport.prototype.exportKeyingMaterial\` as a progressive enhancement. For broad cross-engine support, applications should maintain application-layer key exchange fallbacks while browser vendors complete alignment on the three-argument API signature.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2057363: \[wpt-sync\] Sync PR 61507 - \[WebTransport\] Add tests for WebTransport.exportKeyingMaterial](https://bugzilla.mozilla.org/show_bug.cgi?id=2057363) `[NEW]`
- **Mozilla (Gecko):** [Bug #2080606: New wpt failures in /webtransport/ \[export-keying-material.https.any.html, export-keying-material.https.any.serviceworker.html, export-keying-material.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2080606) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/webtransport-keying-material-export) *(chrome-platform-showcase.com)*
  > \`WebTransport.exportKeyingMaterial()\` exposes the underlying TLS Keying Material Exporter (RFC 8446 §7.5 / RFC 9001) to web applications It allows developers to derive cryptographically secure, session-bound secrets from...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > Chromium injects the WebTransport \*\*CONNECT stream ID\*\* into the TLS exporter context \*\*Underlying Network Implementation:\*\* Chromium commit documentation details how the API validates inputs at both the Blink IDL bounda...
- [gendn.dev](https://gendn.dev/v159/webtransport-keying-material-export) *(gendn.dev)*
  > \*\*Overview & Usage:\*\* MDN provides technical API documentation covering the 3-argument signature (\`label\`, \`context\`, \`outputLength\`) \*\*Integration with WebCrypto:\*\* Practical guides on MDN demonstrate taking the returne...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aa97628.f13237a8.13ec.001a.GAE%40google.com) *(groups.google.com)*
  > \*\*Origins (Issue #411):\*\* Initially proposed on the W3C WebTransport GitHub repository to address developer needs for a session-unique byte generator derived directly from TLS exporters
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Yes https://wpt.fyi/results/webtransport/export-keying-material.https.any.html?label=experimental&amp;label=master&amp;aligned, https://wpt.fyi/results/webtransport/idlharness.https.sub.any.html?label=experimental&amp;la...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...

#### 📚 Platform Documentation & References

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [github.com](https://github.com/w3c/webtransport/issues/682) *(github.com)*
- [github.com](https://github.com/w3c/webtransport/issues/794) *(github.com)*
- [GitHub - dacely-cloud/rwebtransport: A fully-compatible WebTransport client for Node.js, powered by Cloudflare quiche + BoringSSL via neon. · GitHub](https://github.com/dacely-cloud/rwebtransport) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (3 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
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

- **Momentum:** **Moderate** (+140 points since 2026-11-02; footprint 330 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Connection Allowlists provide an in-browser network sandbox via HTTP response headers to control outgoing connection destinations, serving as a streamlined alternative to CSP's connect-src. The core feature shipped in Chromium 152, while the newer 'Embedded Enforcement' extension (targeting iframes and nested contexts) is progressing through early origin trials in Chrome 157.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams can begin exploring and testing embedded enforcement controls within Chrome 157's origin trial framework. For production environments, use it as a progressive security enhancement while keeping fallback policies like CSP in place for unaligned browsers.
- In active Origin Trial in Chrome 157. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (WebKit): Latest discussion from @mikewest: "A brief update on timing: we're now planning an initial Origin Trial starting in Chrome 147 (https://groups.google.com/a/chromium.org/g/blink-dev/c/lR..."
- Standards Activity (Mozilla): Latest discussion from @evilpie: "Suggested position: positive  #1431..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Connection Allowlists](https://github.com/WebKit/standards-positions/issues/583) [open] 
  > *Latest discussion from @mikewest: "A brief update on timing: we're now planning an initial Origin Trial starting in Chrome 147 (https://groups.google.com/a/chromium.org/g/blink-dev/c/lR..."*
- **Mozilla:** [Connection Allowlists](https://github.com/mozilla/standards-positions/issues/1322) [closed] `position: positive`, `topic: HTTP`, `team: Networking`, `team: Security`
  > *Latest discussion from @evilpie: "Suggested position: positive  #1431..."*

#### 📰 Ecosystem Blogs & Articles

- [report-uri.com](https://blog.report-uri.com/connection-allowlist-an-egress-firewall-for-the-browser) *(blog.report-uri.com)*
  > \*\*Connection Allowlists\*\* is a web platform security feature designed to act as an in-browser "egress firewall \*Perspectives:\* Technical reaction has been largely positive regarding its superiority over CSP's \`connect-sr...
- [centralcsp.com](https://centralcsp.com/en/docs/web-security/reporting-api/reports/connection-allowlist) *(centralcsp.com)*
  > It allows web applications to exert explicit control over external endpoints by restricting network connections initiated via the Fetch API, WebSockets, WebTransport, WebRTC, DNS prefetching, and page navigations from a ...
- [gendn.dev](https://gendn.dev/v152/connection-allowlists) *(gendn.dev)*
  > While the baseline \*\*Connection Allowlists\*\* mechanism shipped in Chrome/Edge 152 via HTTP response headers (\`Connection-Allowlist\`)
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/connection-allowlists-embedded-enforcement) *(chrome-platform-showcase.com)*
  > Modelled after Content Security Policy (CSP) Embedded Enforcement Modelled after Content Security Policy (CSP) Embedded Enforcement, this extension allows parent documents to enforce tight network constraints on nested c...
- [gendn.dev](https://gendn.dev/v157/connection-allowlists-embedded-enforcement) *(gendn.dev)*
  > Modelled after Content Security Policy (CSP) Embedded Enforcement Moving past the core document and worker limitations shipped in M152, the \*\*Embedded Enforcement\*\* phase introduces the \`connectionallowlist\` attribute on...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QHhBWQ0oUrA) *(groups.google.com)*
  > Modelled after Content Security Policy (CSP) Embedded Enforcement, this extension allows parent documents to enforce tight network constraints on nested contexts and \`&lt;iframe&gt;\` elements

#### 🔗 Inbound Citations & Reverse Links

- [Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/44) *(github.com · 2026-10-12T08:23:19)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or w...
- [\[blink-dev\] Intent to Prototype: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg16801.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Intent to Prototype: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Connection Allowlists Embedded Enforcement 'Brandon Maslen' via blink-dev...
- [\[blink-dev\] Intent to Experiment: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg17485.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Intent to Experiment: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Connection Allowlists Embedded Enforcement 'Giovanni Del Valle' via bli...
- [\[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg17697.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement 'Dan Clark' via blin...
- [\[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement](http://www.mail-archive.com/blink-dev@chromium.org/msg17559.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5657801797009408`)*
  > \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Connection Allowlists Embedded Enforcement 'Giovanni Del Valle'...

#### 📚 Platform Documentation & References

- [GitHub - WICG/connection-allowlists · GitHub](https://github.com/WICG/connection-allowlists) *(github.com)*
- [Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/44) *(github.com)*
- [GitHub - GoogleChrome/modern-web-guidance: Keep your coding agent up to date with the latest web best practices · GitHub](https://github.com/googlechrome/modern-web-guidance) *(github.com)*
- [Connection Allowlist behavior on server-side redirects · Issue #7 · w3c/connection-allowlists · GitHub](https://github.com/w3c/connection-allowlists/issues/7) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (43 found across 12 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 12 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer"></a>
### [Add javascriptURLs option to SanitizerConfig and Sanitizer](https://chromestatus.com/feature/5169798320357376)

- **Milestone:** Chrome 159 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5169798320357376](https://chromestatus.com/feature/5169798320357376) · [chromestatuslite.com/feature/5169798320357376](https://chromestatuslite.com/feature/5169798320357376)
- **Specification:** [https://github.com/whatwg/html/pull/12898](https://github.com/whatwg/html/pull/12898)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Closed Without a Position`

#### 📝 Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

> **Motivation:** Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+140 points since 2026-11-02; footprint 325 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"javascriptURLs SanitizerConfig Sanitizer HTML standard github"`
- **Analysis:** The addition of the explicit \`javascriptURLs\` configuration option to \`SanitizerConfig\` regularizes \`javascript:\` navigation URL handling across both safe and unsafe Sanitizer API methods. Moving from implicit method-level side-effects to a developer-selectable property gives applications fine-grained control without breaking backward compatibility. The updated specification enjoys strong cross-engine consensus and is rolling out across major browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams using custom \`Sanitizer\` configurations should explicitly set \`javascriptURLs: false\` when using unsafe methods if script navigation removal is required. For standard HTML insertion, relying on native safe methods like \`Element.setHTML()\` remains the simplest and safest default.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed] `duplicate`
  > *Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."*

#### 📰 Ecosystem Blogs & Articles

- [microsoft.com](https://learn.microsoft.com/th-th/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com)*
  > \*\*The Problem:\*\* Previously, sanitizing \`javascript:\` navigation URLs (such as \`&lt;a href="javascript:alert(1)"&gt;\`) occurred as an implicit side-effect dependent on whether a developer called a "safe" method (e.g., \`Element...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/sanitize-untrusted-html) *(developer.chrome.com)*
  > \*\*Coverage:\*\* Updated developer documentation on \`developer.chrome.com\` \*\*Key Insights:\*\* The guide contrasts safe methods (\`setHTML()\`) and unsafe methods (\`setHTMLUnsafe()\`)
- [alfy.blog](https://alfy.blog/2026/05/07/html-sanitizer-api.html) *(alfy.blog)*
  > It details how \`SanitizerConfig\` options allow fine-grained control for complex web applications (e.g., WYSIWYG editors or markdown preview engines) that need to parse custom markup structures while maintaining strict pr...
- [wiztechnoz.com](https://wiztechnoz.com/category/web-development-tutorials) *(wiztechnoz.com)*
  > \*\*WizTechnoz Tutorials (\*"HTML Sanitizer javascriptURLs Tutorial"\*):\*\* Explores step-by-step implementations showing how to configure \`SanitizerConfig\` with \`{ javascriptURLs: false }\` to block unsafe links when using hi...
- [frederikbraun.de](https://frederikbraun.de/composable-sanitizers.html) *(frederikbraun.de)*
  > \*\*Frederik Braun (\*"Composing Sanitizer configurations"\*):\*\* Analyzes the internal mechanics of the Sanitizer API and \`removeUnsafe()\` The post explains how adding \`javascriptURLs\` to \`SanitizerConfig\` allows sanitizer c...
- [zenn.dev](https://zenn.dev/cybozu_frontend/articles/web_standards_trends_202609) *(zenn.dev)*
  > \*\*Zenn / Web Standards Trends:\*\* Web platform roundups noted that standardizing \`Sanitizer.setJavascriptURLs()\` resolved key spec inconsistencies that previously blocked seamless integration between the Sanitizer API, sc...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromest...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > (1 by mozfreddyb) https://gith... - 12904 (by zcorpan) https://github.com/whatwg/html/pull/12904 - 12899 (by Ms2ger) https://github.com/whatwg/html/pull/12899 - 12898 (by noamr) https://&lt;strong&gt;github.com/whatwg/html/pul...
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > 2068934 - Sanitizer API: javascript URL handling should be part of the config Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advance...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [github.com](https://github.com/mdn/content/issues/46132) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158) *(developer.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (56 found across 11 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 1 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5091582546149376-webrtc-diagnostic-logging-api"></a>
### [WebRTC Diagnostic Logging API](https://chromestatus.com/feature/5091582546149376)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5091582546149376](https://chromestatus.com/feature/5091582546149376) · [chromestatuslite.com/feature/5091582546149376](https://chromestatuslite.com/feature/5091582546149376)
- **Specification:** [https://w3c.github.io/webrtc-extensions/#diagnostic-logging](https://w3c.github.io/webrtc-extensions/#diagnostic-logging)
- **Chromium Bug:** [https://crbug.com/481412281](https://crbug.com/481412281)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 66 other ChromeStatus features*

#### 📝 Overview

The Real-time Communication for the Web (\[WebRTC\](https://webrtc.org/)) Diagnostic Logging API allows authorized web applications to trigger the collection of WebRTC diagnostic data so that it can be used for local debugging. It also allows an application to share the WebRTC diagnostic data with the user agent vendor, subject to user authorization, with the purpose of providing information that can help fix bugs in or improve the user agent.  Admins can enable diagnostic logs with the enterprise policy \[WebRtcDiagnosticLogCollectionAllowedForOrigins\](https://chromeenterprise.google/policies/#WebRtcDiagnosticLogCollectionAllowedForOrigins).

> **Motivation:** WebRTC applications often encounter complex connectivity or media quality issues that are difficult to reproduce in local environments. To debug these issues in production, sometimes it is helpful for developers to have access to internal state and performance metrics. This also applies to issues in the user agent.  The WebRTC Web Diagnostic Loggin...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+130 points since 2026-10-26; footprint 350 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""WebRTC Diagnostic Logging" API chrome intent to ship OR experiment"`, `""WebRTC Diagnostic Logging" webkit mozilla standard positions"`
- **Analysis:** The WebRTC Diagnostic Logging API enables web applications to trigger low-level user agent WebRTC diagnostic collection for local and vendor-level debugging. Enabled by default on desktop in Chrome 156, the feature strictly isolates raw diagnostic data from the JavaScript runtime to prevent fingerprinting, providing only a random session UUID to the origin. Despite incubation in the W3C WebRTC Working Group and TAG design review approval, cross-browser consensus remains low, with non-Chromium vendors questioning its web API surface.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat the WebRTC Diagnostic Logging API as a non-essential, progressive enhancement for managed enterprise Chromium environments. Feature-detect static methods on \`RTCPeerConnection\` before calling, and continue relying on standard WebRTC \`getStats()\` APIs for cross-browser diagnostics.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "I think those are pretty weak use cases for adding a web API.  &gt; \* An organization has a custom WebRTC deployment and they want to analyze logs at sca..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebRTC Diagnostic Logging](https://github.com/WebKit/standards-positions/issues/699) [open] 
- **Mozilla:** [WebRTC Diagnostic Logging](https://github.com/mozilla/standards-positions/issues/1436) [open] `venue: W3C CG`, `concerns: privacy`, `concerns: API design`, `topic: API`
  > *Latest discussion from @zcorpan: "I think those are pretty weak use cases for adding a web API.  &gt; \* An organization has a custom WebRTC deployment and they want to analyze logs at sca..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/webrtc-diagnostic-logging-api) *(chrome-platform-showcase.com)*
  > The \*\*WebRTC Diagnostic Logging API\*\* is a Web Platform feature designed to help developers and enterprise administrators debug complex real-time communication issues (such as NAT traversal failures, codec negotiation er...
- [gendn.dev](http://gendn.dev/v156/webrtc-diagnostic-logging-api) *(gendn.dev)*
  > Unlike traditional browser logging tools or local JavaScript state inspection, this API introduces static methods on \`RTCPeerConnection\` (\`startDiagnosticLogging()\`, \`stopDiagnosticLogging()\`, and \`cancelDiagnosticLoggin...
- [WebRTC Diagnostic Logging API](https://wicg.github.io/webrtc-diagnostic-logging) *(wicg.github.io)*
  > \*\*Privacy-First Isolation:\*\* The raw diagnostic logs are \*\*never exposed\*\* to the web application or JavaScript runtime Developers can attach this UUID to their own crash/bug reports
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ad0118b.bcaae8da.1bd4b2.0015.GAE%40google.com) *(groups.google.com)*
  > Specification & Design (W3C WebRTC Extensions & WICG Explainer) \*\*Origin Trial Insights:\*\* Chrome launched Intent-to-Experiment threads for the \`RTCDiagnosticLogging\` runtime feature
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/L2kX7raIUCE) *(groups.google.com)*
  > \*\*Origin Trial Insights:\*\* Chrome launched Intent-to-Experiment threads for the \`RTCDiagnosticLogging\` runtime feature \*\*Desktop Focus:\*\* The initial rollout focuses on desktop browser platforms (Windows, macOS, Linux, C...
- [chromeenterprise.google](https://chromeenterprise.google/policies/web-rtc-diagnostic-log-collection-allowed-for-origins) *(chromeenterprise.google)*
  > Enterprise Policy & Security Documentation (Chrome Enterprise & Samsung Developer Blogs) Admin guides detail \`WebRtcDiagnosticLogCollectionAllowedForOrigins\`, which specifies an allowlist of origins permitted to initiate...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17731.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chromestatus Wed, 14 Oct 2026 16:35:06 -...
- [\[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17555.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Chromestatus Fri, 25 Sep 2026 08:29:54 -0700 Contact emails \[email...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16867.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Thu, 25 Jun 202...
- [\[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16832.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Chromestatus Tue, 23 Jun 2026 08:58:45 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Wed, 24 Jun 202...

#### 📚 Platform Documentation & References

- [WebRTC diagnostic logging · Issue #4531 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4531) *(github.com)*
- [WebRTC Diagnostic Logging API · Issue #1343 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1343) *(github.com)*
- [WebRTC Diagnostic Logging API · Issue #272 · WICG/proposals · GitHub](https://github.com/WICG/proposals/issues/272) *(github.com)*
- [GitHub - WICG/webrtc-diagnostic-logging · GitHub](https://github.com/WICG/webrtc-diagnostic-logging) *(github.com)*
- [Incubation: WebRTC Diagnostic Logging · Issue #1250 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1250) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.2% · Firefox 84.6% · Safari 71.5%; experimental: Chrome 73.5% · Edge 73.5% · Firefox 88.8% · Safari 74.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (5 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 66 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 71.2% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

---

<a id="6327898878377984-css-pseudo-class-for-navigation-source-element"></a>
### [CSS pseudo-class for navigation source element](https://chromestatus.com/feature/6327898878377984)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6327898878377984](https://chromestatus.com/feature/6327898878377984) · [chromestatuslite.com/feature/6327898878377984](https://chromestatuslite.com/feature/6327898878377984)
- **Specification:** [https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class](https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class)
- **Chromium Bug:** [https://issues.chromium.org/issues/530210946](https://issues.chromium.org/issues/530210946)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/navigation-source) (Chrome: `156`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`navigation-source`](https://webstatus.dev/features/navigation-source)*

#### 📝 Overview

Selects the element that initiated the navigation, whether it's a link/button/form. The element stays selected throughout the navigation.

> **Motivation:** The main motivation for this comes from view transitions. This gives author a way to visually indicate a relationship between the navigation source (form/button) and the process of the navigation, e.g. expanding a thumbnail using an animation.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+130 points since 2026-11-02; footprint 280 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The \`:navigation-source\` CSS pseudo-class, defined in the W3C CSS Navigation Matching specification, allows authors to target and style the HTML element (such as a link, button, or form) that initiated an outgoing navigation throughout its active duration. Shipped by default in Chromium 156, the feature addresses key pain points around cross-document View Transitions and zero-JavaScript pending loading indicators. However, overall ecosystem interoperability remains limited as WebKit and Gecko have not yet implemented the standard.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should adopt \`:navigation-source\` strictly as a progressive enhancement for declarative View Transition styling and pending UI states. Ensure core navigation experience and loading indicators remain fully functional in non-Chromium browsers using traditional fallbacks.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS :navigation-source pseudo-class](https://github.com/WebKit/standards-positions/issues/715) [open] `topic: css`, `venue: W3C CSS WG`, `from: Google`
- **Mozilla:** [CSS \`:navigation-source\` pseudo-class](https://github.com/mozilla/standards-positions/issues/1447) [open] `topic: CSS`
  > *Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."*

#### 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-navigation-source-pseudo-class) *(alexanderburgos.netlify.app)*
  > The \*\*\`:navigation-source\`\*\* CSS pseudo-class (defined in the W3C \*CSS Navigation Matching\* specification) allows developers to select and style the HTML element (such as an \`&lt;a&gt;\`, \`&lt;button&gt;\`, \`&lt;form&gt;\`, \`&lt;input type="sub...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Chrome 156 Release & Platform Status (October 2026):\*\* Chrome and Edge 156 officially introduced support for \`:navigation-source\` \*\*Chromium (Chrome/Edge 156):\*\* Full support enabled
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com)*
  > \*\*Chrome 156 Release & Platform Status (October 2026):\*\* Chrome and Edge 156 officially introduced support for \`:navigation-source\` \*\*Chromium (Chrome/Edge 156):\*\* Full support enabled
- [chromestatus.com](https://chromestatus.com/feature/6327898878377984?gate=6247925882683392) *(chromestatus.com)*
  > Chrome Platform Status highlights its primary motivation: allowing authors to visually connect navigation sources (forms, buttons, links) to the navigation process and view transition effects natively
- [CSS Navigation Matching, Early Days \| CSS-Tricks](https://css-tricks.com/css-navigation-matching-early-days) *(css-tricks.com)*
  > important #20":\*\* CSS-Tricks covered the feature's evolution from initial draft names (such as \`:nav-source\`) to \`:navigation-source\` alongside \`@navigation\` at-rules They discussed how it solves the long-standing issue ...
- [css-tricks.com](https://css-tricks.com/whats-important-20) *(css-tricks.com)*
  > important #20":\*\* CSS-Tricks covered the feature's evolution from initial draft names (such as \`:nav-source\`) to \`:navigation-source\` alongside \`@navigation\` at-rules

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02...
- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com · 2026-09-03T09:32:09)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your s...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17397.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Yoav Weiss (@Shopify) We...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 0...

#### 📚 Platform Documentation & References

- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/715) *(github.com)*
- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com)*
- [\[css-navigation-1\] Secure way to expose current document URL to CSS · Issue #14266 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14266) *(github.com)*
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (61 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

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

- **Momentum:** **Moderate** (+130 points since 2026-11-02; footprint 270 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** Applying object-fit and object-position to SVG documents loaded via object and embed elements closes a long-standing rendering inconsistency in Chromium, bringing it in line with the HTML rendering and CSS Images specifications. Shipped by default in Chrome 158 following engineering contributions from Igalia and the Blink SVG team, this change ensures embedded SVG documents are consistently treated as replaced elements alongside standard img content.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can confidently apply object-fit and object-position to embedded SVGs when targeting modern Chromium and Firefox releases, though visual testing on Safari remains recommended until WebKit completes its implementation.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*Release Date:\*\* November 2026 \*\*Overview:\*\* Google Chrome and Microsoft Edge officially shipped \`object-fit\` and \`object-position\` support for embedded SVG documents by default in version 158
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Overview:\*\* Google Chrome and Microsoft Edge officially shipped \`object-fit\` and \`object-position\` support for embedded SVG documents by default in version 158
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/1a35091a29fe758b8d36fa1b7953cc78f5d26fb5) *(chromium.googlesource.com)*
  > \*\*Authors/Contributors:\*\* Felipe Erias (Igalia) & Blink SVG team \*\*Technical Insights:\*\* Developer discussions in the Chromium bug tracker (\`crbug/41302806\`) and commit logs detail the underlying work required to treat e...
- [google.com](https://issuetracker.google.com/issues/41302806) *(issuetracker.google.com)*
  > \*\*Authors/Contributors:\*\* Felipe Erias (Igalia) & Blink SVG team \*\*Technical Insights:\*\* Developer discussions in the Chromium bug tracker (\`crbug/41302806\`) and commit logs detail the underlying work required to treat e...
- [chromestatus.com](https://chromestatus.com/feature/4886345347629056/activity) *(chromestatus.com)*
  > \*\*Flag:\*\* \`SVGEmbeddedAsReplacedElement\`
- [google.com](https://issuetracker.google.com/issues/564190097) *(issuetracker.google.com)*
  > \*\*MDN Updates:\*\* Documentation for CSS \`object-fit\` and \`object-position\` has been updated to explicitly state that \`&lt;object&gt;\` and \`&lt;embed&gt;\` elements embedding SVG documents are now valid targets for these properties \*\*C...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/726) *(github.com)*
- [Exploring object-fit – Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2015/02/exploring-object-fit) *(hacks.mozilla.org)*
- [wpt/css/css-images/object-fit-contain-svg-001e.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/css-images/object-fit-contain-svg-001e.html) *(github.com)*
- [wpt/css/css-images/object-position-svg-002e.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/css-images/object-position-svg-002e.html) *(github.com)*
- [\[svg\] Use the replaced content rect for embedded SVG documents by chromium-wpt-export-bot · Pull Request #64519 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64519) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 46.4% · Edge 46.4% · Firefox 97.1% · Safari 43.5%; experimental: Chrome 97.8% · Edge 97.8% · Firefox 97.1% · Safari 97.1%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 11 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 11 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "object-fit", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "object-fit": Chrome 46.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+120 points since 2026-11-02; footprint 973 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** Client-side XSLT 1.0 (encompassing both the XSLTProcessor JavaScript API and XML stylesheet processing instructions) is being deprecated and removed across all major browser engines, starting with Chromium in Chrome 158. The removal is motivated by serious security vulnerabilities inherent to aging C/C++ libraries (such as libxslt) balanced against very low web usage (hovering around 0.02% to 0.05% of page loads). Browser vendors unanimously agree that mitigating high-severity memory safety risks outweighs the maintenance costs of legacy XML transformations.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should audit their sites for XSLTProcessor invocations and XML stylesheet processing instructions via DevTools deprecation warnings. Teams should immediately migrate to server-side transformation, build-time compilation, or client-side JavaScript polyfills, while leveraging browser enterprise policies for temporary extended testing.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

#### ⚡ What Happened This Week

- 📰 **14 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Intent to Deprecate and Remove XSLT](https://news.ycombinator.com/item?id=45779261) — *Hacker News (87 pts, 149 comments)*
- 💬 [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=45734849) — *Hacker News (3 pts, 1 comments)*
- 💬 [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=6102357) — *Hacker News (2 pts, 0 comments)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Should we remove XSLT from the web platform?](https://github.com/whatwg/html/issues/11523) [open] `removal/deprecation`, `stage: 3`, `topic: xml`
  > *Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1990759: Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Intent to Deprecate and Remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ) *(groups.google.com · 2025-11-01T04:31:52Z)*
  > Good riddance. The web needs to shed all the old baggages like this to move forward. Looking forward to MCP becoming part of the browser.
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/forum) *(groups.google.com · 2013-07-25T13:40:31Z)*
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-158-ends-xslt) *(stacklumen.com)*
  > Extensible Stylesheet Language Transformations (\*\*XSLT 1.0\*\*), standardized by the W3C in 1999, allowed browsers to transform XML documents into styled HTML directly on the client side \*\*Low Usage:\*\* Client-side XSLT acc...
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > The deprecation and removal of XSLT across \*\*Chromium (Blink)\*\*, \*\*Firefox (Gecko)\*\*, and \*\*Safari (WebKit)\*\* is driven primarily by \*\*security risks\*\* and \*\*lack of maintenance\*\* \*\*Security & Attack Surface:\*\* Chromium ...
- [Chrome is removing XSLT on November 17, 2026: what breaks and what to do \| XSLT Playground](https://xsltplayground.com/blog/posts/chrome-removing-xslt-what-to-do) *(xsltplayground.com)*
  > Aging C libraries processing untrusted XML on the web are prone to memory-safety vulnerabilities (e.g., use-after-free, buffer overflows) \*\*Low Usage:\*\* Client-side XSLT accounts for roughly \*\*0.02% of page loads\*\* for J...
- [tradik.com](https://xslt-processor.tradik.com/blog/chrome-is-turning-off-xslt) *(xslt-processor.tradik.com)*
  > \*\*What is \*not\* affected:\*\* Plain XML parsing (\`DOMParser\`, \`XMLSerializer\`), XPath (\`document.evaluate\`), XML styled with CSS (\`type="text/css"\`), or server-side XSLT (e.g., \`xsltproc\`, Saxon, PHP \`ext-xsl\`) \*\*August 17...

#### 🔗 Inbound Citations & Reverse Links

- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -070...
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your ses...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12...
- [Chromium base browsers removing support for XSLT view \| InterSystems DC](https://community.intersystems.com/post/chromium-base-browsers-removing-support-xslt-view) *(community.intersystems.com · 2026-09-28T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium base browsers removing support for XSLT view \| InterSystems DC Skip to main content Learning Documentation Community Open Exchange Ideas Portal Global Masters Certification Partner Directory Startup Hub Ask DC A...

#### 📚 Platform Documentation & References

- [XSLTProcessor: XSLTProcessor() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor/XSLTProcessor) *(developer.mozilla.org)*
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com)*
- [1990759 - Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) *(bugzilla.mozilla.org)*
- [XSLTProcessor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor) *(developer.mozilla.org)*
- [Continuation of XSLT support in Firefox - Mozilla Connect](https://connect.mozilla.org/t5/ideas/continuation-of-xslt-support-in-firefox/idi-p/120838) *(connect.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 60% · Edge 80% · Firefox 90% · Safari 95%; experimental: Chrome 65% · Edge 60% · Firefox 90% · Safari 100%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 10 planned queries, 39 verified) · `Google Search Grounding (gemini-3.8-flash)` (18 found, 16 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 1 verified) · `Hacker News Algolia` (3 found, 3 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (6 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "xslt", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "xslt": Chrome 60% passing (stable))*
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 5

---

<a id="6366274495053824-remove-fencedframe-element-and-windowfence-apis"></a>
### [Remove FencedFrame element and window.fence APIs](https://chromestatus.com/feature/6366274495053824)

- **Milestone:** Chrome 156 (Deprecated)
- **ChromeStatus:** [chromestatus.com/feature/6366274495053824](https://chromestatus.com/feature/6366274495053824) · [chromestatuslite.com/feature/6366274495053824](https://chromestatuslite.com/feature/6366274495053824)
- **Specification:** [https://wicg.github.io/fenced-frame](https://wicg.github.io/fenced-frame)
- **Chromium Bug:** [https://issues.chromium.org/538634423](https://issues.chromium.org/538634423)
- **Browser Signals:** Chrome: `Deprecated` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Fenced frames are nested frames that embed content onto a page without the ability to share data between the fenced frame and its embedder.   window.fence APIs include Fenced frames Ads reporting (FFAR) JS APIs that were created for privacy-safe ads reporting from FFs created using Protected Audience and SelectURL and getNestedConfigs() to support PA component ads.   This intent is for removing both of these. Fenced frames element removal will be two step as detailed below.  With the removal (or stub API replacement) of PA and selectURL, FFs can no longer be navigated and thus it is safe to remove them. Fenced frames are only able to be navigated using the urn:uuid in a FencedFrameConfig\[1\], which can only be created using the return values from runAdAuction and selectURL. These APIs are being deprecated and removed in M152 as per the following Intent threads: Protected Audience\[2\], Shared Storage\[3\].   Plan: Given that the fenced frames element can no longer be navigated, we propose removing the element from the code in the following phases:  1. M156: Keep the fenced frame element and its associated IDL dependencies as stubs. This is to ensure no JS call throws, e.g.calling fenced-frame-element.config.setSharedStorageContext().   2. M156: In the same milestone we will also stub the window.fence APIs completely. Since there is no FF document navigation, these APIs cannot be invoked anymore, so it will be a no-op.  3. M157 Canary/Beta: Begin a controlled rollout of the stub FF HTML element removal via a field trial. Note that removing the element will resolve it to HTMLUnknownElement.   At this point we are requesting approvals for all of the above steps.  4. M157 Stable: Assuming there are no regressions or breakage after reaching 1% stable, we will request additional approval for full removal of the FF element.   \[1\]https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl \[2\]https://groups.google.com/a/chromium.org/g/blink-dev/c/k\_nubsMb97g/m/awPD4IGLBAAJ \[3\]https://groups.google.com/a/chromium.org/g/blink-dev/c/uh5Ke6qyegc/m/WFTFnhyJBAAJ

> **Motivation:** As described in the summary section, since fenced frames are no longer able to be navigated to a document, once PA and selectURL are removed, we should also remove FFs API for code health and to remove unused APIs from the web platform.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+110 points since 2026-11-02; footprint 340 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** Originally introduced as an isolated embedding environment for Privacy Sandbox ad auctions and shared storage, \`&lt;fencedframe&gt;\` became functionally non-navigable following the deprecation of its underlying configuration generation APIs. Chromium is executing a phased removal starting in Chrome 156 by stubbing the element and \`window.fence\` interfaces to prevent runtime crashes, preceding total element removal in Chrome 157. Because competing browser engines never adopted the specification, deprecating fenced frames eliminates Chrome-specific code complexity and returns ad-embedding primitives to standard cross-browser patterns.

**Key Recommendations & Takeaways:**
- Actionable Advice: Ad-tech vendors and web developers should audit codebases to replace \`&lt;fencedframe&gt;\` elements and \`window.fence\` API calls with standard \`&lt;iframe&gt;\` implementations. Teams should test applications against Chrome 156 and Chrome 157 builds to ensure legacy feature checks cleanly fall back without relying on \`HTMLUnknownElement\` behaviors.
- Marked for deprecation in Chrome 156. Audit codebases and migrate to modern standard alternatives.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Fenced frames overview  \|  Privacy Sandbox](https://privacysandbox.google.com/private-advertising/fenced-frame) *(privacysandbox.google.com)*
  > \*\*Fenced Frames\*\* (\`&lt;fencedframe&gt;\`) and their associated JavaScript interfaces (\`window.fence\`, \`FencedFrameConfig\`, etc.) were introduced as part of the Privacy Sandbox Designed as isolated frame environments, they prev...
- [appspot.com](https://cr-status.appspot.com/feature/6366274495053824?gate=5364408546099200) *(cr-status.appspot.com)*
  > Because Fenced Frames could only be navigated using an opaque \`urn:uuid\` embedded within a \`FencedFrameConfig\` generated by Privacy Sandbox APIs—specifically \*\*Protected Audience\*\* (\`runAdAuction\`) and \*\*Shared Storage\*\*...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v155/remove-fencedframe-element-and-window-fence-apis) *(chrome-platform-showcase.com)*
  > Because Fenced Frames could only be navigated using an opaque \`urn:uuid\` embedded within a \`FencedFrameConfig\` generated by Privacy Sandbox APIs—specifically \*\*Protected Audience\*\* (\`runAdAuction\`) and \*\*Shared Storage\*\*...
- [arxiv.org](https://arxiv.org/pdf/2606.26390) *(arxiv.org)*
  > \*\*Chrome M156 (Stubs):\*\* The \`&lt;fencedframe&gt;\` HTML element, its IDL dependencies, and \`window.fence\` APIs are converted into non-throwing stubs (no-ops) to ensure legacy scripts (e.g., \`config.setSharedStorageContext()\`) ...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo/m/r4vk1LdZAAAJ) *(groups.google.com)*
  > \*\*Resource:\*\* \[Chrome Platform Status — Feature: Remove FencedFrame element and window.fence APIs\](https://chromestatus.com/feature/5129994503716864) & \[Intent to Ship Thread\](https://groups.google.com/a/chromium.org/g/b...
- [google.com](https://privacysandbox.google.com/overview/status) *(privacysandbox.google.com)*
  > \*\*Resource:\*\* \[developer.chrome.com & privacysandbox.google.com — Privacy Sandbox Feature Status\](https://developer.chrome.com/docs/privacy-sandbox/status/) \*\*Key Details:\*\* Official Chrome developer guides have been upd...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17144.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Chromestatus Tue, 11 Aug 202...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17323.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Shar...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17565.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Shar...
- [Fenced frames element removal dev tools issue \[539672121\] - Chromium](https://issues.chromium.org/issues/539672121) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Fenced frames: Add DevTools issue ...k/renderer/core/frame/deprecation/README.md &lt;strong&gt;Fenced Frame API removal&lt;/strong&gt; feature status entry: https://chromestatus.com/feature/6366274495053824 Bug: 539672121 Change-Id:...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18027.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Mike Taylor ...

#### 📚 Platform Documentation & References

- [Fenced Frame API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fenced_frame_API) *(developer.mozilla.org)*
- [Window: fence property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/fence) *(developer.mozilla.org)*
- [Fence - Web APIs - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Fence) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/FencedFrameConfig) *(developer.mozilla.org)*
- [Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/30) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (48 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 12 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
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

- **Momentum:** **Moderate** (+100 points since 2026-11-02; footprint 320 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"webtransport congestion control chrome release developer discussion"`, `"webkit standards positions webtransport congestion control"`, `"mozilla standards positions webtransport congestion control"`
- **Analysis:** WebTransport congestion control standardizes a high-level \`congestionControl\` hint (\`'default'\`, \`'throughput'\`, or \`'low-latency'\`) on the \`WebTransport\` constructor and instance, shipping by default in Chrome 159. While Chromium maps non-default hints to BBRv2 under the hood, the W3C specification treats these options as non-binding hints that safely fall back to \`'default'\` on platforms without custom algorithms. Ecosystem perception is strong among real-time media, streaming, and telemetry developers, even though full underlying network algorithm selection currently varies across browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building latency-sensitive or bulk data applications can safely set \`congestionControl: 'low-latency'\` or \`'throughput'\` in production today as a progressive hint. Because standard-compliant engines automatically fall back to \`'default'\` when custom congestion tunings are unavailable, adopting the option introduces no runtime risk or cross-browser errors.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebTransport congestion control option and attribute](https://github.com/WebKit/standards-positions/issues/734) [open] 
- **Mozilla:** [WebTransport congestion control option and attribute](https://github.com/mozilla/standards-positions/issues/1472) [open] `venue: W3C`, `topic: API`, `team: Networking`
  > *Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5180947573112832/activity) *(chromestatus.com)*
  > This feature allows applications to specify a high-level preference hint to the user agent's network stack regarding how data transmission should be optimized over QUIC/HTTP/3 \*\*Interoperability Signal:\*\* Firefox impleme...
- [webadb.online](https://webadb.online/blog/2026/11/22/2026-11-22-chrome-159-ships-the-webtransport-stack-that-adb-over-network-needs) *(webadb.online)*
  > \*\*\`"throughput"\`\*\*: Tunes congestion control to maximize overall data volume/bandwidth over time (ideal for large file transfers or bulk asset downloads) \*\*\`"low-latency"\`\*\*: Tunes congestion control to minimize latency ...
- [videosdk.live](https://www.videosdk.live/developer-hub/webtransport/what-is-webtransport) *(videosdk.live)*
  > \*\*Real-Time & Streaming Communities (VideoSDK, W3C Issue Discussions):\*\* Video and real-time networking developers welcomed the standardized API Developers note that being able to express \`"low-latency"\` intent natively ...
- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/2...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17785.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 13:01...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/2...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17785.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 13:01...
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com · 2026-10-21T17:43:58)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab ...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17784.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Dan Clark' via blink-dev Mon, 19 Oct 2026 11:44:45 -0...

#### 📚 Platform Documentation & References

- [WebTransport congestion control option and attribute · Issue #1472 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1472) *(github.com)*
- [WebTransport: congestionControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/congestionControl) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/webtransport/issues/365) *(github.com)*
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 2 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Moderate** (+100 points since 2026-11-02; footprint 255 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS text-overflow &lt;string&gt; value feature allows developers to specify custom strings like "(more)" or "→" directly as truncation indicators instead of being limited to clip or ellipsis. Backed by the CSS Overflow Module Level 4 specification, it eliminates the performance overhead of manual JavaScript slicing or hacky pseudo-element overlays. With Chromium implementations landing and WebKit progress underway alongside historical Firefox support, it is significantly improving cross-browser typography standards.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can safely adopt this feature using progressive enhancement—allowing modern browsers to leverage native CSS string truncation while falling back gracefully on older engines via traditional methods.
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
  > The Web Platform feature \*\*\`text-overflow: &lt;string&gt;\`\*\* enhances the classic CSS \`text-overflow\` property by enabling web authors to pass custom strings—such as \`"(more)"\`, \`"→"\`, or \`"\[...\]"\`—instead of being restricted ...
- [CSS text-overflow Now Takes Custom Text in Chrome 157. Here's What Works (and What Doesn't) - DEV Community](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > The Web Platform feature \*\*\`text-overflow: &lt;string&gt;\`\*\* enhances the classic CSS \`text-overflow\` property by enabling web authors to pass custom strings—such as \`"(more)"\`, \`"→"\`, or \`"\[...\]"\`—instead of being restricted ...
- [netlify.app](https://alexanderburgos.netlify.app/blog/custom-text-overflow-strings-chrome-157) *(alexanderburgos.netlify.app)*
  > Part of the CSS Overflow Module Level 4 specification, this feature eliminates the performance-heavy requirement to manually measure and slice DOM elements in JavaScript or rely on absolute-positioned pseudo-elements to ...
- [google.com](https://support.google.com/chrome/thread/371654985/request-for-adding-support-for-the-string-value-in-css-text-overflow-property-for-chromium-chrome?hl=en) *(support.google.com)*
  > \*\*Key Takeaway:\*\* Moving past historic limitations where only Firefox supported custom string truncation out of the box, Chrome's native implementation brings cross-browser consistency closer to reality for modern web la...
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Con...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact email...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Con...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact email...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:4...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2...

#### 📚 Platform Documentation & References

- [Evaluate using CSS \`text-overflow: &lt;string&gt;\` value · Issue #8680 · db-ux-design-system/core-web · GitHub](https://github.com/db-ux-design-system/core-web/issues/8680) *(github.com)*
- [\[css-overflow-4\] Clarification of text-overflow: &lt;string&gt; value; Rendering pipeline · Issue #11683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11683) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `custom-ellipses` on [wpt.fyi](https://wpt.fyi/results?q=feature:custom-ellipses) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 34.8% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 34.8% · Safari 0%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 21 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 4 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (5 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "custom-ellipses", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "custom-ellipses": Chrome 0% passing (stable))*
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

- **Momentum:** **Moderate** (+100 points since 2026-11-09; footprint 245 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chromium's update to the WebTransportError API aligns its implementation with the W3C WebTransport specification by expanding streamErrorCode to a 32-bit unsigned long, supporting the standard (message, options) constructor, and enabling structured serialization. This patch eliminates historical friction where passing error instances across web workers via postMessage() triggered a DataCloneError or truncated error codes to an 8-bit octet. Supported by Mozilla and WebKit as part of broader Interop 2026 targets, the feature achieves strong cross-engine consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams using WebTransport should adopt the standard \`new WebTransportError(message, options)\` constructor and rely on direct \`postMessage()\` transfer of error instances across worker boundaries. While Chromium retains backward compatibility for the legacy dictionary overload, adopting the standardized signature ensures clean cross-browser interoperability across Firefox, Safari, and Chromium.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **10 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/webtransporterror-api-alignment-and-serialization/worker-error-relay) *(chrome-platform-showcase.com)*
  > Previously, Chromium used a legacy dictionary-based constructor, clamped stream error codes to 8 bits (0–255), and threw a \`DataCloneError\` when trying to pass error instances via structured clone algorithms (such as \`po...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/webtransporterror-api-alignment-and-serialization/persisted-error-log) *(chrome-platform-showcase.com)*
  > Previously, Chromium used a legacy dictionary-based constructor, clamped stream error codes to 8 bits (0–255), and threw a \`DataCloneError\` when trying to pass error instances via structured clone algorithms (such as \`po...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/webtransporterror-api-alignment-and-serialization/stream-error-code-range) *(chrome-platform-showcase.com)*
  > Previously, Chromium clamped \`streamErrorCode\` values to an 8-bit octet (0–255) \*\*Stream Error Code Range Inspector:\*\* An interactive tool contrasting the legacy 8-bit clamped numbers against full 32-bit \`unsigned long\` ...
- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > This update is positioned as a critical compatibility and interoperability patch targeted for Chrome 159 as part of the broader \*\*Interop 2026 WebTransport\*\* effort across Chromium, WebKit, and Gecko
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, &gt; the legacy constructor remains supported, and ordinary...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/webtransporterror/index.md?plain=1) *(github.com)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/index.md?plain=1) *(github.com)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (71 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+90 points since 2026-11-02; footprint 470 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Language Detector API has expanded to Chrome for Android, letting web applications execute fast, offline text identification natively via on-device models. While developers appreciate eliminating heavy third-party JavaScript libraries or cloud calls, cross-engine alignment remains fractured due to Mozilla's negative standards position and slow progress from WebKit.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat the Language Detector API as a progressive enhancement. Always verify availability via feature-detection (\`'LanguageDetector' in self\`) and fall back to traditional lightweight JS libraries or server-side analysis for non-Chromium browsers.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open] `venue: WICG`, `from: Google`
  > *Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."*
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed] `position: negative`
  > *Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."*

#### 📰 Ecosystem Blogs & Articles

- [youtube.com](https://www.youtube.com/watch?v=8ybAFjH7bpM) *(youtube.com)*
  > The \*\*Language Detector API\*\* is part of Chrome's broader initiative to bring \*\*Built-in AI Web APIs\*\* directly to the browser
- [dev.to](https://dev.to/phalgunv/chrome-built-in-ai-apis-a-hands-on-guide-to-language-detection-translation-summarization-and-114k) *(dev.to)*
  > The \*\*Language Detector API\*\* is part of Chrome's broader initiative to bring \*\*Built-in AI Web APIs\*\* directly to the browser \*\*freeCodeCamp & DEV Community (\*Exploring Chrome's Built-In AI APIs\*):\*\* Tutorials demonstra...
- [appspot.com](https://cr-status.appspot.com/feature/5087964794322944) *(cr-status.appspot.com)*
  > Previously shipped on desktop Chrome, the API expands to mobile web apps via \*\*Chrome for Android (Clank)\*\* Instead of relying on heavy third-party JavaScript libraries (like \`franc\` or \`languagedetect\`) or sending sensi...
- [chromegeek.com](https://www.chromegeek.com/chrome-157-beta-language-detector-android) *(chromegeek.com)*
  > Previously shipped on desktop Chrome, the API expands to mobile web apps via \*\*Chrome for Android (Clank)\*\* \*\*API Lifecycle & Probing:\*\* Developers check browser capability via \`await LanguageDetector.availability()\` bef...
- [Language Detection  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > Instead of relying on heavy third-party JavaScript libraries (like \`franc\` or \`languagedetect\`) or sending sensitive user text to cloud endpoints, web applications on Android can now perform fast, privacy-preserving, off...
- [Language detection with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > \*\*Key Content:\*\* Chrome’s official guides ("\*Language detection with built-in AI\*" and "\*Modern Web Guidance: Language Detection\*") cover the core mechanics and API lifecycles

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
  > https://&lt;strong&gt;chromestatus.com/feature/5087964794322944&lt;/strong&gt; will need a run on Android.

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector) *(developer.mozilla.org)*
- [github.com](https://github.com/elevenlabs/captions.events/blob/main/CHROME_LANGUAGE_DETECTOR.md) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/detect) *(developer.mozilla.org)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `languagedetector` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagedetector) (via webstatus.dev) — stable: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%; experimental: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%

#### 🌐 Web-features Group Context

*group-level data: web-features [`languagedetector`](https://webstatus.dev/features/languagedetector), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.0024% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/425))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 32 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 14 verified) · `Twitter / X API v2` *(found 3 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (16 found, 2 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "languagedetector", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagedetector": Chrome 25% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 10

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

- **Momentum:** **Moderate** (+90 points since 2026-11-02; footprint 290 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Disconnect WebSockets on BFCache entry"`, `"WebSocket BFCache integration Disconnect on entry"`
- **Analysis:** Disconnecting active WebSockets upon Back/Forward Cache (BFCache) entry represents a major optimization shift that permits real-time web applications to participate in instant back and forward navigation. Chromium's rollout aligns its implementation with WebKit's existing behavior and ongoing standardization efforts within a WHATWG HTML specification pull request. Engine consensus across browser vendors is strong, as this design mirrors established BFCache teardown patterns previously defined for WebTransport.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should verify that their WebSocket abstraction layers listen for standard \`onclose\` and \`onerror\` events or inspect \`event.persisted\` during \`pageshow\` to seamlessly trigger reconnection routines. Enterprise developers using legacy internal tools should update frontends to handle disconnections before enterprise opt-out policies are fully deprecated.
- Standards Activity (Mozilla): Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/WebKit/standards-positions/issues/648) [open] 
- **Mozilla:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/mozilla/standards-positions/issues/1390) [closed] `venue: WHATWG`, `position: positive`, `topic: API`, `team: Networking`
  > *Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5068439115923456) *(cr-status.appspot.com)*
  > The web platform feature \*\*"Disconnect WebSockets on BFCache entry"\*\* changes how browsers handle pages utilizing active WebSocket connections during back/forward navigations When the user navigates back to the page and ...
- [New in Chrome 149  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-149) *(developer.chrome.com)*
  > When users navigated away, the page was discarded instead of cached in memory, meaning hitting "Back" or "Forward" forced a full page reload \*\*The New Behavior:\*\* Browsers now allow pages with active WebSockets to enter ...
- [reddit.com](https://www.reddit.com/r/PACSAdmin/comments/1xmqm0n/philips_vuepacs_client_crashes_often_since) *(reddit.com)*
  > To accomplish this safely while freezing the page, the browser \*\*proactively disconnects active WebSockets\*\* the moment the page enters the cache Ecosystem chatter—particularly among enterprise administrators managing sp...
- [chromium.org](https://issues.chromium.org/issues/531545512) *(issues.chromium.org)*
  > When the user navigates back to the page and it is restored from BFCache, the application is expected to handle re-establishing the connection (reconnection logic) \*\*Enterprise Opt-Out / Grace Period:\*\* To mitigate poten...
- [chrome.com](https://developer.chrome.com/blog/chrome-149-beta?hl=en) *(developer.chrome.com)*
  > Documented initially around Chrome 149, browser release updates emphasize that this modification significantly improves instant page-navigation performance across web apps that rely heavily on real-time data or notificat...
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web...

#### 🔗 Inbound Citations & Reverse Links

- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window....
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blin...
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com · 2026-08-12T17:37:25)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or ...

#### 📚 Platform Documentation & References

- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com)*
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com)*
- [Document Chrome bfcache support for websockets and unload by tunetheweb · Pull Request #30473 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30473) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (4 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 4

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

- **Momentum:** **Moderate** (+90 points since 2026-11-09; footprint 235 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** The SpeechRecognitionResult Timestamps proposal for the Web Speech API addresses a long-standing developer pain point by adding acoustic boundary attributes to match media timelines. The feature is moving forward with positive multi-engine reception, notably landing in Chrome 159 and gaining supportive standards positioning from Mozilla.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams building media transcription or subtitle-syncing tools should test the feature using current Chrome releases, employing feature-detection for \`speechStartTime\` and \`speechEndTime\` with fallback handling for older engines.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/WebKit/standards-positions/issues/742) [open] 
- **Mozilla:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/mozilla/standards-positions/issues/1483) [closed] 
  > *Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."*

#### 📰 Ecosystem Blogs & Articles

- [github.io](https://webaudio.github.io/web-speech-api) *(webaudio.github.io)*
  > \*\*Technical Highlights:\*\* \`speechStartTime\` and \`speechEndTime\` act as relative offsets on the session audio timeline rather than system clock readings, preserving accuracy regardless of audio playout latency or clock dr...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus W...
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 20...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17976.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) 'Dan Clark' via ...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus W...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Chromium comments: Positive / In active development (https://&lt;strong&gt;chromestatus.com/feature/5811907077472256&lt;/strong&gt;)
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com · 2026-11-10T00:33:56)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5811907077472256&lt;/strong&gt;
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com · 2026-08-22T03:37:06)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Chromium comments: Positive / In active development (https://&lt;strong&gt;chromestatus.com/feature/5811907077472256&lt;/strong&gt;)

#### 📚 Platform Documentation & References

- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognitionResult) *(developer.mozilla.org)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com)*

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

- **Searches Run:** `Brave Search` (40 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 4 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "speech-recognition", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speech-recognition": Chrome 57.1% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="5324559251275776-css-random-function"></a>
### [CSS random() function](https://chromestatus.com/feature/5324559251275776)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5324559251275776](https://chromestatus.com/feature/5324559251275776) · [chromestatuslite.com/feature/5324559251275776](https://chromestatuslite.com/feature/5324559251275776)
- **Specification:** [https://www.w3.org/TR/css-values-5/#random](https://www.w3.org/TR/css-values-5/#random)
- **Chromium Bug:** [https://issues.chromium.org/issues/413385732](https://issues.chromium.org/issues/413385732)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/random-function) (Chrome: `156`, Firefox: `161`, Safari: `—`) · *group-level data: web-features [`random-function`](https://webstatus.dev/features/random-function)*

#### 📝 Overview

The random() function brings generative randomness to CSS, allowing web authors to generate a random numeric value within a specified range.  For example, web authors can use random() to scatter elements randomly within their container: .dot {   /\* Position each dot randomly \*/   position: absolute;   top: random(0%, 100%);   left: random(0%, 100%); }  This feature also includes caching controls. By default, each random() function resolves to a new, distinct value. Web authors can override this default by passing a &lt;random-key&gt; value as the function's first argument to control how random values are shared across properties and elements.

> **Motivation:** The CSS random() function provides a native way to generate random values directly in CSS without relying on JavaScript, reducing code complexity while making it easier for developers to create varied and dynamic designs.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+88 points since 2026-11-02; footprint 495 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS \`random()\` function (CSS Values and Units Module Level 5) is achieving rapid multi-engine adoption, having shipped in Safari and Chrome 156, with Firefox 161 completing near-universal engine availability. Front-end developers widely celebrate native generative randomness as an elegant replacement for heavy JavaScript scripts and static, compile-time preprocessor loops. Backed by solid CSS Working Group consensus and built-in caching control options, the feature establishes declarative presentational randomness directly in the browser styling layer.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should start adopting \`random()\` today for non-critical, decorative variations by wrapping rules in \`@supports\` feature queries. Ensure deterministic fallback values for unsupported browsers and pair visually randomized elements with accessible markup.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Yeah the thing the WG settled on was a lot saner than the initial proposal :)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X](https://x.com/webkit/status/1958608369134280951) — *Twitter / X by @webkit (0 likes/RTs, 0 replies)*

#### 🏛️ Browser Standards Positions

- **Mozilla:** [CSS Values 5: random()](https://github.com/mozilla/standards-positions/issues/809) [closed] `position: positive`, `topic: CSS`, `team: Layout`
  > *Latest discussion from @emilio: "Yeah the thing the WG settled on was a lot saner than the initial proposal :)..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **WebKit (Safari):** [Bug #300580: CSS random() not functioning as expected](https://bugs.webkit.org/show_bug.cgi?id=300580) `[NEW]`

#### 📦 Polyfills & NPM Ecosystem

- [@csstools/postcss-random-function](https://www.npmjs.com/package/@csstools/postcss-random-function) `v4.0.6` — Use the random function in CSS
- [@kingoftac/postcss-plugin-random](https://www.npmjs.com/package/@kingoftac/postcss-plugin-random) `v0.1.3` — A PostCSS plugin for the upcoming CSS random() function.

#### 📰 Ecosystem Blogs & Articles

- [imasters.com](https://imasters.com/design-ux/css-random-function-makes-javascript-and-sass-unnecessary-for-random-effects) *(imasters.com)*
  > The CSS \`random()\` function (part of the \*\*CSS Values and Units Module Level 5\*\* specification) introduces native generative randomness directly into stylesheets \*\*No JavaScript or Preprocessors Required:\*\* Eliminates th...
- [Understanding CSS random() - Piccalilli](https://piccalil.li/blog/understanding-css-random) *(piccalil.li)*
  > It allows web authors to define a range (minimum and maximum values) alongside an optional step, letting the browser compute random numbers, dimensions, percentages, or turns natively \*\*Flexible Syntax:\*\* \`random(min, ma...
- [medium.com](https://medium.com/@arnoldgunter/why-i-love-to-use-the-new-css-random-function-2a7a0cb56500) *(medium.com)*
  > It allows web authors to define a range (minimum and maximum values) alongside an optional step, letting the browser compute random numbers, dimensions, percentages, or turns natively \*\*Flexible Syntax:\*\* \`random(min, ma...
- [Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine](https://www.smashingmagazine.com/2026/10/embracing-playful-imperfection-css-random-function) *(smashingmagazine.com)*
  > \*\*No JavaScript or Preprocessors Required:\*\* Eliminates the need for bulky JavaScript randomizers or repetitive Sass/Less loops that output massive static stylesheets The article uses playful demos—organic typography, wo...
- [web-standards.dev](https://web-standards.dev/news/2026/10/playful-imperfection-css-random) *(web-standards.dev)*
  > \*\*Caching & Scoping Controls:\*\* By default, every instance resolves to a unique value, but authors can pass a \`&lt;random-key&gt;\` as a first argument (e.g., element-scoped or custom keys) to share or lock random values across...
- [youtube.com](https://www.youtube.com/shorts/g_AimCV807I) *(youtube.com)*
  > Recent updates document that \`random()\` has transitioned into major engine releases (such as Safari and Chrome/Edge 156), marking a massive milestone for native CSS capabilities

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17310.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS random() function 'Munira Tursunova' via blink-dev Wed, 26 Aug 2026 12:48:09 -0700 \*Contact emails\* ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17344.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Yoav Weiss (@Shopify) Wed, 02 Sep 2026 08:13:20 -0700 LGTM2 On Wed, Sep 2,...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > css.types.random (https://&lt;strong&gt;chromestatus.com/feature/5324559251275776&lt;/strong&gt;)
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17343.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Rick Byers Wed, 02 Sep 2026 08:12:47 -0700 LGTM1 On Wed, Aug 26, 2026 at 3...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17350.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Daniel Bratell Wed, 02 Sep 2026 10:43:42 -0700 LGTM3 /Daniel On 2026-09-02...

#### 📚 Platform Documentation & References

- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [2071165 - \[css-random\] Implement CSS random() behind pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2071165) *(bugzilla.mozilla.org)*
- [CSS value random() · Issue #7349 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/issues/7349) *(github.com)*
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `random-function` on [wpt.fyi](https://wpt.fyi/results?q=feature:random-function) (via webstatus.dev) — stable: Chrome 16.7% · Edge 16.7% · Firefox 16.7% · Safari 25%; experimental: Chrome 25% · Edge 16.7% · Firefox 91.7% · Safari 66.7%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 13 planned queries, 42 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 1 verified) · `Dev.to Community Blogs` (4 found, 1 verified) · `Hacker News Algolia` (7 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (3 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 2 verified) · `web-features mapping` *(group "random-function", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "random-function": Chrome 16.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 5

---

<a id="5172548013916160-html-in-canvas"></a>
### [HTML-in-canvas](https://chromestatus.com/feature/5172548013916160)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5172548013916160](https://chromestatus.com/feature/5172548013916160) · [chromestatuslite.com/feature/5172548013916160](https://chromestatuslite.com/feature/5172548013916160)
- **Specification:** [https://github.com/whatwg/html/pull/11588](https://github.com/whatwg/html/pull/11588)
- **Chromium Bug:** [https://crbug.com/500967896](https://crbug.com/500967896)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Positive`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/canvas-html) (Chrome: `157`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`canvas-html`](https://webstatus.dev/features/canvas-html)*

#### 📝 Overview

HTML-in-canvas enables customizing the rendering of html using canvas with new primitives to manage canvas layout, drawing capabilities, rendering events for DOM-to-canvas synchronization, and geometry update capabilities for canvas-to-DOM synchronization.

> **Motivation:** High-performance web applications rely on &lt;canvas&gt; for control over rendering that goes beyond standard HTML/CSS. However, by using &lt;canvas&gt;, they lose all the rich, built-in features of the web platform, including: \* Advanced formatting, such as styled multi-line text. \* Interactivity, such as copy&paste, forms, and text selection. \* Accessibility...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+86 points since 2026-11-02; footprint 1855 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The HTML-in-Canvas feature has reached Chrome 157 with default enablement, aiming to bridge the gap between high-performance WebGL/WebGPU rendering and native DOM features like accessibility and text selection. While it has sparked creative community demos such as 3D bar chart races and furniture configurators, it currently exhibits limited cross-browser availability with a baseline status of limited availability.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should treat this feature as an experimental tool, utilizing polyfills or feature-detection for progressive enhancement while monitoring multi-vendor progress before relying on it for core production workflows.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "We will mark this proposal as support in a week pending objections. There are some ongoing discussions around parts of the API shape that we'd like to..."
- Standards Activity (Mozilla): Latest discussion from @nical: "Another concern was brought up recently in a discussion with web-standards folks at mozilla:  HTML-in-canvas is violating the principle that JS should..."
- Community package available: \[@underglass/html-in-canvas-polyfill\](https://www.npmjs.com/package/@underglass/html-in-canvas-polyfill) (v0.5.0) for progressive enhancement.
- Verified community discussion on Hacker News: "HTML-in-Canvas" (222 points, 116 comments).

#### ⚡ What Happened This Week

- 💬 **10 new community discussions** found
- 📰 **9 new articles/tutorials** published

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

- **WebKit:** [\[HTML\] html-in-canvas](https://github.com/WebKit/standards-positions/issues/630) [open] `topic: accessibility`, `topic: html`, `venue: WHATWG HTML Workstream`, `venue: WICG`, `from: Google`
  > *Latest discussion from @smfr: "We will mark this proposal as support in a week pending objections. There are some ongoing discussions around parts of the API shape that we'd like to..."*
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
- [@underglass/html-in-canvas-polyfill](https://www.npmjs.com/package/@underglass/html-in-canvas-polyfill) `v0.5.0` *(Verified Polyfill)* — Polyfill for the WICG HTML-in-Canvas proposal (drawElementImage, paint events, ElementImage).
- [@types/dom-html-in-canvas](https://www.npmjs.com/package/@types/dom-html-in-canvas) `v0.0.0` — TypeScript definitions for dom-html-in-canvas
- [@giuseppe-scotto-lavina/html-in-canvas-polyfill](https://www.npmjs.com/package/@giuseppe-scotto-lavina/html-in-canvas-polyfill) `v1.0.4` *(Verified Polyfill)* — Polyfill for the proposed HTML-in-Canvas API (content="drawable", drawElementImage, the paint event) over a live DOM, for desktop Chrome, Firefox 155+ and Safari 27+, Chrome for Android 130+ and Safari on iPadOS 26+ (iOS 26+ admitted, not yet qualified on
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
- [\[blink-dev\] Intent to Extend Experiment: HTML-in-canvas](http://www.mail-archive.com/blink-dev@chromium.org/msg17385.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas Chromestatus Mon, 07 Sep 2026 14:34:07 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas](http://www.mail-archive.com/blink-dev@chromium.org/msg16743.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas Mike Taylor Thu, 11 Jun 2026 08:49:10 -0700 LGTM On 6/10/26 12...
- [Re: \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas](http://www.mail-archive.com/blink-dev@chromium.org/msg17388.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: HTML-in-canvas Mike Taylor Tue, 08 Sep 2026 11:55:49 -0700 LGTM. On 9/7/26 5:...
- [HTML-in-canvas \[500967896\] - Chromium](https://issues.chromium.org/issues/500967896) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Chromium Sign in

#### 📚 Platform Documentation & References

- [design-reviews#1204: Incubation: \[HTML\] html-in-canvas](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1204) *(tag-github-bot.w3.org)*
- [Design system: research spike on HTML-in-Canvas for the fleet · Issue #1721 · ferraroroberto/fleet-config · GitHub](https://github.com/ferraroroberto/fleet-config/issues/1721) *(github.com)*
- [HTML-in-Canvas · Issue #1076 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1076) *(github.com)*
- [Web Incubator CG · GitHub](https://github.com/wicg) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-html` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-html) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`canvas-html`](https://webstatus.dev/features/canvas-html)*

- **Chrome usage:** 0.000001% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/445))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 12 planned queries, 44 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 14 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (8 found, 8 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (8 found, 8 verified) · `Standards Positions` (5 found, 4 verified) · `Engine Bug Trackers` (6 found, 4 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 5 verified) · `web-features mapping` *(group "canvas-html", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-html": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 16

---

<a id="4895435813683200-compression-dictionary-transport-updates"></a>
### [Compression dictionary transport Updates](https://chromestatus.com/feature/4895435813683200)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4895435813683200](https://chromestatus.com/feature/4895435813683200) · [chromestatuslite.com/feature/4895435813683200](https://chromestatuslite.com/feature/4895435813683200)
- **Specification:** [https://github.com/whatwg/html/pull/11620](https://github.com/whatwg/html/pull/11620)
- **Chromium Bug:** [https://issues.chromium.org/issues/40255884](https://issues.chromium.org/issues/40255884)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/compression-dictionary-transport) (Chrome: `130`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

#### 📝 Overview

When fetching rel=compression-dictionary links:  - Use "compression-dictionary" as request destination. - Properly set request's mode, credentials, referrer and referrerpolicy. - Take into account crossorigin and referrer attributes form &lt;link rel="compression-dictionary"&gt;.

> **Motivation:** Compression Dictionary Transport was shipped in Chromium 130. Recently Mozilla and Igalia worked on some implementation in Firefox and WebKit, quite a bunch of tests have been added and the spec has been updated. This intent to ship is to catch up with the latest changes.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+84 points since 2026-11-02; footprint 204 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** Compression Dictionary Transport updates in Chrome 156 refine the fetching behavior of declarative dictionary links, following multi-stakeholder standard improvements led alongside Mozilla and Igalia. With Firefox recently implementing support and multi-browser consensus solidifying, the feature has transitioned from its initial Chrome 130 rollout into a broadly aligned web optimization tool.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams can safely leverage compression dictionary transport as a progressive enhancement to shrink payload sizes on repeat visits, while testing network behaviors carefully across updated modern browsers.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Firefox 161 shipped Compression Dictionary Transport on November 24: a response marked "Use-As-Dictionary" becomes the b" (0 points, 1 comments).

#### ⚡ What Happened This Week

- 💬 **6 new community discussions** found
- 📰 **4 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [Firefox 161 shipped Compression Dictionary Transport on November 24: a response marked "Use-As-Dictionary" becomes the b](https://twitter.com/phenixx/status/2127336334763098303) — *Twitter / X by @phenixx (0 likes/RTs, 1 replies)*
- 🐦 [@FirefoxWebDevs CSS random() will be fun for subtle UI variation without JS. Compression Dictionary Transport is the sle](https://twitter.com/itsmeandresito/status/2125533319454765160) — *Twitter / X by @itsmeandresito (2 likes/RTs, 0 replies)*
- 🐦 [Firefox 161 is also a feature release. Mozilla's notes for developers list CSS random(), nested functions inside var(), ](https://twitter.com/Session_Replay/status/2125522986199392723) — *Twitter / X by @Session\_Replay (0 likes/RTs, 1 replies)*
- 🐦 [Firefox 161 has landed, and it includes some great web platform features:  🎉 CSS random() 🎉 CSS Typed OM 🎉 Compressio](https://twitter.com/FirefoxWebDevs/status/2125231749659586788) — *Twitter / X by @FirefoxWebDevs (114 likes/RTs, 2 replies)*
- 🐦 [Новинки Firefox 161 для разработчиков. CSS-функция random(), вложенные функции в var(), attr() и env(), Compression Dict](https://twitter.com/webstandards_ru/status/2125182752525795355) — *Twitter / X by @webstandards\_ru (1 likes/RTs, 0 replies)*
- 🐦 [Firefox 161 release notes for developers. CSS random(), nested functions in var(), attr(), and env(), Compression Dictio](https://twitter.com/webstandardsdev/status/2125182643931115765) — *Twitter / X by @webstandardsdev (9 likes/RTs, 0 replies)*

#### 📰 Ecosystem Blogs & Articles

- [Compression Dictionary Transport in Chrome 156: Ship Only the Diff of Your JavaScript \| Trade Assistance LLC](https://trade-assistance.com/blog/compression-dictionary-transport-delta-updates-chrome-156) *(trade-assistance.com)*
  > Instead of re-downloading entire assets on every deployment or page view, servers can send only the compressed "diff While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinement...
- [chromestatus.com](https://chromestatus.com/feature/4895435813683200?gate=6512785272995840) *(chromestatus.com)*
  > While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\* While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla
- [httpwg.org](https://httpwg.org/http-extensions/draft-ietf-httpbis-compression-dictionary.html) *(httpwg.org)*
  > While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla (shipped in Chrome 156 and aligned across Firefox and WebKit) brought standardized behavi...
- [chrome.com](https://developer.chrome.com/blog/search-compression-dictionaries?hl=en) *(developer.chrome.com)*
  > While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla (shipped in Chrome 156 and aligned across Firefox and WebKit) brought standardized behavi...
- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:1...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Se...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:1...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Se...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 20...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17666.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11620`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev We...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/mdn/issues/875) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [Add support for compression dictionary transport by pmeenan · Pull Request #1854 · whatwg/fetch · GitHub](https://github.com/whatwg/fetch/pull/1854) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `compression-dictionary-transport` on [wpt.fyi](https://wpt.fyi/results?q=feature:compression-dictionary-transport) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.13% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/315))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (47 found across 11 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (16 found, 5 verified) · `Twitter / X API v2` *(found 7 tweet(s))* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "compression-dictionary-transport", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "compression-dictionary-transport": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+70 points since 2026-11-02; footprint 335 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Prerendering cross-origin iframes extends the Speculation Rules API by allowing top-level prerendered pages to explicitly opt in—via the HTTP 'Supports-Loading-Mode: prerender-cross-origin-frames' header—to load critical embedded frames prior to user activation. Enabled by default in Chrome 159, this mechanism solves performance bottlenecks for iframe-heavy application architectures like payment checkouts and embedded widgets without sacrificing default privacy protections against unrequested third-party tracking. However, broader cross-browser adoption remains limited, with non-Chromium engines taking a cautious approach to the larger speculation rules ecosystem.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams operating embed-heavy applications should implement the HTTP 'Supports-Loading-Mode: prerender-cross-origin-frames' header on key prerender targets as a progressive enhancement. Because speculative prerendering is inherently non-breaking, non-supporting browsers will safely fallback to deferring cross-origin iframes until page activation.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Prerendering cross-origin iframes](https://github.com/WebKit/standards-positions/issues/636) [open] 
- **Mozilla:** [Prerendering cross-origin iframes](https://github.com/mozilla/standards-positions/issues/1376) [open] 
- **W3C TAG:** [Incubation: Prerendering cross-origin iframes](https://github.com/w3ctag/design-reviews/issues/1207) [closed] `Resolution: satisfied`, `Review type: CG early review`, `Venue: WICG`, `Topic: privacy`, `Missing: Multi-stakeholder support`
  > *Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."*

#### 📰 Ecosystem Blogs & Articles

- [Supports-Loading-Mode - Expert Guide to HTTP headers](https://http.dev/supports-loading-mode) *(http.dev)*
  > By default, navigational prerendering defers loading cross-origin \`&lt;iframe&gt;\` elements until the user actually activates (navigates to) the prerendered page Alongside tokens like \`fenced-frame\` and \`credentialed-prerender...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v147/prerendering-cross-origin-iframes) *(chrome-platform-showcase.com)*
  > While this default behavior saves network bandwidth and protects user privacy against unrequested third-party tracking, it poses a performance issue for pages relying heavily on critical third-party embeds (e.g., YouTube...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a45fcf5.198129d7.1d0cd0.0014.GAE%40google.com) *(groups.google.com)*
  > \*\*Key Discussion:\*\* Technical guides illustrate how to test and debug cross-origin iframe prerendering using Chrome DevTools (under the \*\*Application &gt; Speculation Rules\*\* panel) \*\*Firefox & Safari:\*\* Currently marked as...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Con...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Con...
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to ...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17240.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Yoichi Osato Wed, 19 Aug...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Supports-Loading-Mode) *(developer.mozilla.org)*
- [Prerendering cross-origin iframes · Issue #636 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/636) *(github.com)*
- [Prerendering cross-origin iframes · Issue #1376 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1376) *(github.com)*
- [Incubation: Prerendering cross-origin iframes · Issue #1207 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1207) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/148.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/148.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speculation-rules` on [wpt.fyi](https://wpt.fyi/results?q=feature:speculation-rules) (via webstatus.dev) — stable: Chrome 75.3% · Edge 92.9% · Firefox 0% · Safari 13.5%; experimental: Chrome 76.1% · Edge 94.8% · Firefox 34.9% · Safari 27.2%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

- **Chrome usage:** 0.13% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/317))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/620)) · concerns: `complexity`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "speculation-rules", shared with 15 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speculation-rules": Chrome 75.3% passing (stable))*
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

- **Momentum:** **Moderate** (+70 points since 2026-11-02; footprint 270 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** OfflineAudioContext incremental rendering addresses a long-standing Web Audio API memory constraint by allowing audio graphs to be rendered frame-by-frame in configurable chunk sizes rather than pre-allocating large output buffers upfront. Driven by collaboration between Microsoft and Google engineers, the feature shipped in Chromium 158, enabling web-based video and audio workstations to process multi-hour audio projects without triggering out-of-memory tab crashes. While non-Chromium engines have signaled strong official support for the specification update, full cross-browser interoperability is still pending.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web application teams building audio export pipelines should adopt incremental rendering using progressive enhancement by detecting optional chunk parameter support in startRendering(). Applications can immediately deliver reduced memory footprints in Chromium browsers while retaining the legacy one-shot buffer allocation pattern as a fallback for Safari and Firefox.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "Mozilla position: \*\*positive\*\*. We plan to implement this. Bug: https://bugzilla.mozilla.org/show\_bug.cgi?id=2089657..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [OfflineAudioContext Incremental Rendering](https://github.com/WebKit/standards-positions/issues/724) [open] 
- **Mozilla:** [OfflineAudioContext Incremental Rendering](https://github.com/mozilla/standards-positions/issues/1456) [closed] `venue: W3C`, `position: positive`, `topic: API`
  > *Latest discussion from @padenot: "Mozilla position: \*\*positive\*\*. We plan to implement this. Bug: https://bugzilla.mozilla.org/show\_bug.cgi?id=2089657..."*
- **W3C TAG:** [Other Spec Review: OfflineAudioContext Incremental Rendering](https://github.com/w3ctag/design-reviews/issues/1282) [open] `Progress: untriaged`, `Review type: later review`

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2089657: Support incremental rendering in OfflineAudioContext](https://bugzilla.mozilla.org/show_bug.cgi?id=2089657) `[NEW]`
- **WebKit (Safari):** [Bug #332496: OfflineAudioContext should support close() and chunked startRendering](https://bugs.webkit.org/show_bug.cgi?id=332496) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a908411.8ed5e303.29aee.0236.GAE%40google.com) *(groups.google.com)*
  > Traditionally, the Web Audio API’s \`OfflineAudioContext\` required pre-allocating an \`AudioBuffer\` large enough to hold the \*entire\* rendered audio graph upfront On low-memory or mobile devices, this frequently resulted i...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/offlineaudiocontext-incremental-rendering) *(chrome-platform-showcase.com)*
  > Traditionally, the Web Audio API’s \`OfflineAudioContext\` required pre-allocating an \`AudioBuffer\` large enough to hold the \*entire\* rendered audio graph upfront For long audio tracks or complex projects (such as a 2-hour...
- [basewatch.dev](https://basewatch.dev/feature/wf-offline-audio-context-incremental-rendering) *(basewatch.dev)*
  > \*\*OfflineAudioContext Incremental Rendering\*\* solves this problem by updating \`startRendering()\` to accept an optional \`chunkSize\` parameter \*\*Browser Support & Feature Detection\*\*: Web compatibility tracking tools (like...
- [google.com](https://issuetracker.google.com/issues/571867211) *(issuetracker.google.com)*
  > \*\*Overview\*\*: Contributed by developers at Microsoft (such as Gabriel Brito, working alongside Google engineers on the Chromium Web Audio team)
- [caniuse.com](https://caniuse.com/wf-offline-audio-context-incremental-rendering) *(caniuse.com)*
  > \*\*Source\*\*: Mozilla Standards Positions (#1456), WebKit Standards Positions (#724), Can I Use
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
  > Status/issue trackers for implementations: https://&lt;strong&gt;chromestatus.com/feature/5109900936085504&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [OfflineAudioContext Incremental Rendering · Issue #4473 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4473) *(github.com)*
- [github.com](https://github.com/WebAudio/web-audio-api/issues/21) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/724) *(github.com)*
- [Other Spec Review: · Issue #1282 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1282) *(github.com)*
- [OfflineAudioContext Incremental Rendering by gabrielsanbrito · Pull Request #2675 · WebAudio/web-audio-api · GitHub](https://github.com/WebAudio/web-audio-api/pull/2675) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [OfflineAudioContext incremental rendering Demo](https://gabrielsanbrito.github.io/demo_pages/oac-incremental-rendering)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (2 found, 2 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="5194104408506368-webtransport-headers-and-responseheaders"></a>
### [WebTransport headers and responseHeaders](https://chromestatus.com/feature/5194104408506368)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5194104408506368](https://chromestatus.com/feature/5194104408506368) · [chromestatuslite.com/feature/5194104408506368](https://chromestatuslite.com/feature/5194104408506368)
- **Specification:** [https://www.w3.org/TR/webtransport/#dom-webtransportoptions-headers](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-headers)
- **Chromium Bug:** [https://issues.chromium.org/issues/551850821](https://issues.chromium.org/issues/551850821)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `In development`
- **Baseline Interoperability:** [Baseline Newly Available](https://webstatus.dev/features/webtransport) (Chrome: `97`, Firefox: `114`, Safari: `26.4`) · *group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

#### 📝 Overview

Adds support for passing custom HTTP request headers via WebTransportOptions and inspecting server response headers through the WebTransport instance. This allows web applications to supply metadata, authentication tokens, and custom parameters during the initial CONNECT handshake and access server-provided headers once the connection is established.

> **Motivation:** The WebTransport constructor requires support for custom HTTP request headers to address several technical limitations in authentication, routing, and capability negotiation.  Without custom headers, developers must pass authentication tokens in URL query strings, which exposes credentials in server logs and telemetry, or authenticate over an initi...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+60 points since 2026-10-26; footprint 190 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransport headers and responseHeaders feature addresses a major operational bottleneck by enabling clean authentication metadata and capability negotiation during the initial CONNECT handshake. Developers have widely welcomed it as a secure replacement for passing credentials via URL query parameters, aligning WebTransport's setup mechanism closer to standard \`fetch\` workflows.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can begin adopting the API with feature detection for \`responseHeaders\` and the \`headers\` option, applying progressive fallback patterns for older browser versions that still require query-string tokens.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X](https://x.com/ChromiumDev/status/2105325011116646507) — *Twitter / X by @ChromiumDev (0 likes/RTs, 0 replies)*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/webtransport-headers-and-responseheaders/handshake-anatomy) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Showcase ("What the handshake carries"):\*\* Highlights how the browser guards these request headers Forbidden header names are stripped by internal request guards (similar to \`fetch\` request guards) rath...
- [\[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17342.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Chromestatus Wed, 02 Sep 2026 07:28:08 -0700...
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > When calling the WebTransport() ... &lt;strong&gt;The responseHeaders property on the WebTransport object instance allows you to inspect the HTTP response headers that are sent by the server after the initial CONNECT handshake...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > &lt;strong&gt;Adds support for passing custom HTTP request headers using WebTransportOptions and inspecting server response headers through the WebTransport instance&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17475.html) *(mail-archive.com)*
  > LGTM3 https://wpt.fyi/results/webtransport/headers.https.any.html?label=experimental&amp;label=master&amp;aligned is green \\o/
- [Chrome 156 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/156?hl=ja) *(chromestatus.com)*
  > WebTransportOptions を介してカスタム HTTP リクエスト ヘッダーを渡す機能と、WebTransport インスタンスを介してサーバー応答ヘッダーを検査する機能を追加しました。これにより、Web アプリケーションは最初の CONNECT ハンドシェイク中にメタデータ、認証トークン、カスタム パラメータを提供し、接続が確立された後にサーバーから提供されるヘッダーにアクセスできるようになります。

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17342.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5194104408506368`)*
  > \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Chromestatus Wed, 02 Sep 2026 07:28:08 -0700...
- [FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31031) *(github.com)* *(Cites: `https://chromestatus.com/feature/5194104408506368`)*
  > FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/responseheaders/index.md?plain=1) *(github.com)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport: responseHeaders property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/responseHeaders) *(developer.mozilla.org)*
- [FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31031) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (71 found across 11 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 4 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 1 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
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

- **Momentum:** **Moderate** (+60 points since 2026-11-02; footprint 160 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Scroll snap for single-axis scroll containers refines CSS scroll snap so single-axis scrollers (e.g., overflow: auto clip) handle alignment only along their active scrolling dimension, allowing the clipped axis to propagate to ancestor containers. Shipping enabled by default in Chrome 159, this update aligns scroll snapping with per-axis sticky positioning behavior. While core CSS scroll snap is widely available across browsers, this single-axis snap propagation enhancement is currently led by Chromium while standards positions remain under open discussion in Gecko and WebKit.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt single-axis scroll containers and per-axis snapping as a progressive enhancement for modern layouts, while verifying that nested fallback behaviors remain functional on legacy engines that still capture snap targets on both axes.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open] `topic: css`, `venue: W3C CSS WG`
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open] `topic: CSS`
  > *Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."*

#### 📰 Ecosystem Blogs & Articles

- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \*\*The Solution:\*\* A single-axis scroll container now handles snap alignment \*\*only for the axis it actually scrolls\*\* The snap requirements for the clipped/non-scrollable axis are automatically passed up to the nearest a...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/scroll-snap-for-single-axis-scroll-containers/writing-mode-handoff) *(chrome-platform-showcase.com)*
  > Discusses edge cases such as \*\*writing-mode hand-offs\*\* (e.g., nesting horizontal text containers inside vertical writing modes), clarifying how logical alignments (\`start\`, \`end\`, \`inline\`, \`block\`) resolve to physical ...
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > With this feature, &lt;strong&gt;if a snap area sets alignment on both axes, the single-axis container handles only the axis it scrolls&lt;/strong&gt;. The other axis goes up to the nearest ancestor scroll container that scrolls in ...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17374.html) *(mail-archive.com)*
  > As a strawman proposal for rollout, how about: - Two or three releases enabled by default in Dev and Beta channels - Active DevRel outreach in this period soliciting feedback - ...and if all of that comes back &quot;clea...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17220.html) *(mail-archive.com)*
  > ( &gt;&gt;&gt; https://docs.google.com/document/d/1\_4zPKOQ8S-Ttn-4BTFaIR7YWkkQYNiF\_QlTsOK-k7uE/edit?usp=sharing) &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Gecko\*: No signal ( &gt;&gt;&gt; https://github.com/mo...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Status/issue trackers for implementations: https://&lt;strong&gt;chromestatus.com/feature/5086608215900160&lt;/strong&gt; ·

#### 📚 Platform Documentation & References

- [github.com](https://github.com/w3ctag/design-reviews/issues/1222) *(github.com)*
- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.6% · Edge 89% · Firefox 83.4% · Safari 69.6%; experimental: Chrome 97.2% · Edge 95.6% · Firefox 75% · Safari 25%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- **Chrome usage:** 0.23% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 9 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-snap", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-snap": Chrome 90.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

---

<a id="5754395122860032-deprecate-and-stop-firing-events-during-subframe-removal"></a>
### [Deprecate and stop firing events during subframe removal](https://chromestatus.com/feature/5754395122860032)

- **Milestone:** Chrome 156 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5754395122860032](https://chromestatus.com/feature/5754395122860032) · [chromestatuslite.com/feature/5754395122860032](https://chromestatuslite.com/feature/5754395122860032)
- **Specification:** [https://html.spec.whatwg.org/multipage/document-sequences.html#destroy-a-child-navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#destroy-a-child-navigable)
- **Chromium Bug:** [https://issues.chromium.org/issues/552675453](https://issues.chromium.org/issues/552675453)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Stop synchronously firing pagehide, visibilitychange, and unload events when a subframe that has script access to an ancestor frame's DOM is removed from the DOM. Per the HTML Standard, destroying a child navigable on DOM removal does not fire these events, and firing them synchronously enables ancestor DOM re-entrancy during node removal.

> **Motivation:** We constantly have to face a stream of implementation/spec bugs related to events being fired on removal. Synchronous events on removal were already removed in the HTML standard for this reason. The motivation is to align with that and reduce that brittle part of the platform.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+60 points since 2026-11-09; footprint 100 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium is running a deprecation trial in Chrome 156 to stop synchronously firing pagehide, visibilitychange, and unload events when script-accessible subframes are removed from the DOM. This aligns engine behavior with the WHATWG HTML standard and resolves long-standing re-entrancy and architecture bugs caused by synchronous modification during node removal.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should audit applications for cleanup logic tied to pagehide, unload, or visibilitychange inside subframes, shifting toward explicit asynchronous teardown handshakes or modern primitives like fetchLater() for telemetry.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/llms.txt) *(gendn.dev)*
  > The Web Platform feature \*\*"Deprecate and stop firing events during subframe removal"\*\* (Chromium runtime flag: \`OmitSubframeDetachmentEventsOnRemoval\`) changes how browsers handle lifecycle events when subframes (\`&lt;ifra...
- [Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](https://groups.google.com/a/chromium.org/g/blink-dev/c/Q-EjLk_ldZ8) *(groups.google.com)*
  > Historically, browsers synchronously fired \`pagehide\`, \`visibilitychange\` (and \`webkitvisibilitychange\`), and \`unload\` events inside a subframe when it was detached via methods like \`iframe.remove()\`, \`parentNode.removeC...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/deprecate-and-stop-firing-events-during-subframe-removal/reentrancy-hazard) *(chrome-platform-showcase.com)*
  > Historically, browsers synchronously fired \`pagehide\`, \`visibilitychange\` (and \`webkitvisibilitychange\`), and \`unload\` events inside a subframe when it was detached via methods like \`iframe.remove()\`, \`parentNode.removeC...
- [chromestatus.com](https://chromestatus.com/feature/5754395122860032/activity) *(chromestatus.com)*
  > Chromium launched Finch experiments (in Beta and 1% Stable) to confirm that suppressing these synchronous events causes no web-compatibility regressions in the wild before rolling it out broadly \*\*Replacing Implicit Tear...
- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing event...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing event...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during...

#### 📚 Platform Documentation & References

- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (56 found across 13 planned queries, 7 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 4 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

---

<a id="5136856479039488-css-position-visibilityanchors-valid"></a>
### [CSS position-visibility:anchor{s}-valid](https://chromestatus.com/feature/5136856479039488)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5136856479039488](https://chromestatus.com/feature/5136856479039488) · [chromestatuslite.com/feature/5136856479039488](https://chromestatuslite.com/feature/5136856479039488)
- **Specification:** [https://drafts.csswg.org/css-anchor-position-1/#position-visibility](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- **Chromium Bug:** [https://crbug.com/333421963](https://crbug.com/333421963)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/anchor-positioning) (Chrome: `157`, Firefox: `—`, Safari: `27`) · *group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

#### 📝 Overview

The \`anchors-valid\` value was implemented as part of https://crbug.com/329703412 but subsequently reverted, due to spec questions about the exact definition of the value. Since that time, the value has been renamed to \`anchor-valid\` (see https://chromestatus.com/feature/5136123851571200) and also better defined to be clear that only the default anchor matters, resolving a lot of ambiguity, and making this value shippable.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+50 points since 2026-11-02; footprint 275 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`position-visibility: anchor-valid\` feature (formerly \`anchors-valid\`) has reached a shippable standard after the CSS Working Group resolved specification ambiguities by focusing target validation on the default anchor. With Chromium enabling the updated singular syntax by default in Chrome 157 and maintaining aliases for legacy keywords, browser vendor consensus across Gecko and WebKit is firmly established. This gives web developers a reliable, declarative method to hide anchor-positioned elements when their corresponding anchor reference is invalid or missing.

**Key Recommendations & Takeaways:**
- Actionable Advice: Engineering teams adopting CSS Anchor Positioning should implement \`position-visibility: anchor-valid\` as a progressive enhancement to gracefully hide orphan tooltips or popovers when anchor nodes fail to resolve. Teams should ensure their stylesheets use the updated singular keyword while leveraging progressive CSS parsing so unsupported browsers fall back gracefully.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Suggest positive...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\`position-visibility: anchor-valid\`](https://github.com/mozilla/standards-positions/issues/1457) [closed] `venue: W3C`, `position: positive`, `topic: CSS`, `team: Layout`
  > *Latest discussion from @emilio: "Suggest positive...."*

#### 📰 Ecosystem Blogs & Articles

- [anchors-valid and anchors-visible - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/anchor-positioning-position-visibility-plurals) *(web-platform-dx.github.io)*
  > Initially, the specification defined plural keyword names such as \`anchors-valid\` and \`anchors-visible\` To resolve these ambiguities and make the feature shippable, the CSS Working Group (CSSWG) updated the specification
- [chromestatus.com](https://chromestatus.com/feature/5136123851571200) *(chromestatus.com)*
  > Initially, the specification defined plural keyword names such as \`anchors-valid\` and \`anchors-visible\` To resolve these ambiguities and make the feature shippable, the CSS Working Group (CSSWG) updated the specification
- [web.dev](https://web.dev/learn/css/anchor-positioning) *(web.dev)*
  > \*\*Resources:\*\* \[Chrome for Developers — Anchor Positioning API\](https://developer.chrome.com/blog/anchor-positioning-api) & \[web.dev — CSS Anchor Positioning Guide\](https://web.dev/articles/anchor-positioning) \*\*Key Insi...
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17566.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Mon, 28 Sep ...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)*
  > Chromium Sign in

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17566.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Mon, 28 Sep ...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17558.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Fri, 25 Sep 2026 13:24:19 ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17560.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Fri, 25 Sep 2026 14:53...

#### 📚 Platform Documentation & References

- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning/Using) *(developer.mozilla.org)*
- [github.com](https://github.com/web-platform-dx/web-features/issues/3558) *(github.com)*
- [Вносит правки в 'Гайд по Anchor Positioning' и доки про \`position-anchor\`, \`position-visibility\`, \`position-try-fallbacks\` by solarrust · Pull Request #6183 · doka-guide/content · GitHub](https://github.com/doka-guide/content/pull/6183) *(github.com)*
- [Implement position-visibility: anchor-valid by chromium-wpt-export-bot · Pull Request #63048 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63048) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 95.3% · Edge 95.1% · Firefox 83% · Safari 92.4%; experimental: Chrome 97.4% · Edge 96.6% · Firefox 100% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 11 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "anchor-positioning", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "anchor-positioning": Chrome 95.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5187917373898752-regular-expression-buffer-boundaries"></a>
### [Regular Expression Buffer Boundaries](https://chromestatus.com/feature/5187917373898752)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5187917373898752](https://chromestatus.com/feature/5187917373898752) · [chromestatuslite.com/feature/5187917373898752](https://chromestatuslite.com/feature/5187917373898752)
- **Specification:** [https://tc39.es/proposal-regexp-buffer-boundaries](https://tc39.es/proposal-regexp-buffer-boundaries)
- **Chromium Bug:** [https://g-issues.chromium.org/issues/517575874](https://g-issues.chromium.org/issues/517575874)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `No signal`

#### 📝 Overview

A TC39 proposal introducing \`\\A\`, \`\\z\` and \`\\Z\` character escapes to Unicode-mode regular expressions as synonyms for \`(?-m:^)\`, \`(?-m:$)\` and \`(?=(?:\\r\\n\|\\n\|\\r\|\\u2028\|\\u2029)?(?-m:$))\`, respectively.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Moderate** (+50 points since 2026-11-09; footprint 260 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The Regular Expression Buffer Boundaries TC39 proposal introduces \`\\A\`, \`\\z\`, and \`\\Z\` assertions to Unicode-mode regular expressions, filling a long-standing JavaScript regex limitation when matching absolute string boundaries alongside multiline (\`m\`) flag rules. The feature enjoys strong cross-engine momentum, having enabled by default in Chrome while actively progressing through Mozilla Gecko and Safari Technology Preview builds. Developers welcome the addition for bringing ECMAScript regular expressions into parity with backend languages like Python, Ruby, and C#.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can begin using \`\\A\`, \`\\z\`, and \`\\Z\` in modern Node.js and Chromium targets, making sure regular expressions explicitly use the \`u\` or \`v\` Unicode flag. For broad cross-browser production code, teams should maintain fallback logic or regex polyfilling until stable Firefox and Safari updates complete rollout.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **13 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2047702: \[meta\] Regular Expression Buffer Boundaries](https://bugzilla.mozilla.org/show_bug.cgi?id=2047702) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [itnext.io](https://itnext.io/engine-inside-engine-how-javascript-really-executes-regular-expressions-23fcd6f6aa6b) *(itnext.io)*
  > Previously in JavaScript, when multiline mode (\`m\`) was enabled, \`^\` and \`$\` switched from matching string boundaries to matching line boundaries If a developer needed to match both line boundaries and the absolute start...
- [Feature: Buffer Boundaries \| regexp-features](https://rbuckton.github.io/regexp-features/features/buffer-boundaries.html) *(rbuckton.github.io)*
  > NET, and Python Developers frequently port regular expressions from back-end languages (such as Python, Ruby, or C#), where \`\\A\` and \`\\z\` are standard
- [webkit.org](https://webkit.org/blog/18194/release-notes-for-safari-technology-preview-251) *(webkit.org)*
  > \*\*Resource:\*\* \*WebKit — Release Notes for Safari Technology Preview 251\* \*\*Discussion:\*\* WebKit announced experimental support for the TC39 RegExp Buffer Boundaries proposal in Safari Technology Preview
- [nodejs.org](https://nodejs.org/en/blog/release/v27.0.0-alpha.0.0.0) *(nodejs.org)*
  > \*\*Resource:\*\* \*Node.js Release Announcements / Tech Reports\* \*\*Discussion:\*\* Coverage of Node.js 27 Alpha / V8 15.6 updates notes that the feature is available under the V8 runtime flag \`--js-regexp-buffer-boundaries\`
- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 0...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 0...
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 1...
- [Tracking bug: Regular Expression Buffer Boundaries for ECMAScript \[517575874\] - Chromium](https://issues.chromium.org/issues/517575874) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:3...

#### 📚 Platform Documentation & References

- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [github.com](https://github.com/tc39/proposals) *(github.com)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 8 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+40 points since 2026-11-02; footprint 405 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"focus without user activation permissions policy chrome webkit mozilla"`, `"focus without user activation permissions policy"`
- **Analysis:** The \`focus-without-user-activation\` Permissions Policy gives site operators declarative control to prevent embedded content like third-party ads and widgets from programmatically stealing input focus without explicit user interaction. Shipped by default in Chromium 158, the feature has achieved WHATWG specification consensus and a satisfied W3C TAG review, with WebKit actively tracking implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams should deploy \`Permissions-Policy: focus-without-user-activation=()\` HTTP headers or iframe \`allow\` attributes today as a progressive enhancement. Unsupported browsers will safely ignore the directive while modern Chromium browsers immediately neutralize unauthorized focus redirection.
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

- [Permissions-Policy header: syntax and examples \| CentralCSP](https://centralcsp.com/en/blog/permissions-policy-explained) *(centralcsp.com)*
  > \*\*Configuration:\*\* Can be controlled using the HTTP response header (\`Permissions-Policy: focus-without-user-activation=()\`) or directly on iframe elements (\`&lt;iframe allow="focus-without-user-activation 'none'"&gt;\`) Explai...
- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus W...
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Ferna...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17808.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' v...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17811.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Wed, 2...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus W...
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com · 2026-11-18T08:26:58)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Feature proposal: fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy (effort: small) Upstream change Source: chrome 158.0.8127.36 (https://&lt;strong&gt;chromestatus.com/feature/51791...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Ferna...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17808.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' v...

#### 📚 Platform Documentation & References

- [webappsec-permissions-policy/policies/focus-without-user-activation.md at main · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/blob/main/policies/focus-without-user-activation.md) *(github.com)*
- [Permissions-Policy header - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy) *(developer.mozilla.org)*
- [Permissions Policy - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy) *(developer.mozilla.org)*
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/406) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 35 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (4 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 7

---

<a id="5067363861004288-single-axis-scroll-containers"></a>
### [Single-axis scroll containers](https://chromestatus.com/feature/5067363861004288)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5067363861004288](https://chromestatus.com/feature/5067363861004288) · [chromestatuslite.com/feature/5067363861004288](https://chromestatuslite.com/feature/5067363861004288)
- **Specification:** [https://github.com/w3c/csswg-drafts/pull/13903](https://github.com/w3c/csswg-drafts/pull/13903)
- **Chromium Bug:** [https://issues.chromium.org/440038212](https://issues.chromium.org/440038212)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/overflow) (Chrome: `113`, Firefox: `66`, Safari: `17`) · *group-level data: web-features [`overflow`](https://webstatus.dev/features/overflow), shared with 1 other ChromeStatus feature*

#### 📝 Overview

Extends the \`overflow\` property to support scrollable values together with \`clip\` (for example, \`overflow: scroll clip\`). This allows \`position: sticky\` to be constrained by different ancestor scroll containers per axis, and gives authors a way to ensure an axis using \`overflow: clip\` stays in place.

> **Motivation:** The CSS \`overflow\` property currently allows behavior to be specified per axis, but it does not provide a way to make a scroll container responsible for only a single axis. The affects features that depend on scroll containers, namely \`position: sticky\` and DOM scroll APIs.  For example, authors may want to use \`position: sticky\` to create a table ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+40 points since 2026-10-26; footprint 325 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Single-axis scroll containers extend CSS \`overflow\` by allowing scrollable keywords to pair with \`clip\` (e.g., \`overflow: auto clip\`), permitting \`position: sticky\` and DOM scroll APIs to operate independently per axis. The feature is enabled by default in Chrome 156 following W3C TAG review approval, addressing a long-standing web platform limitation. While developer sentiment is strong due to the clean resolution of sticky table headers and off-axis scroll drift, widespread adoption depends on engine rollout beyond Chromium.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should adopt \`overflow: auto clip\` as a progressive enhancement today, testing layout behavior in Chrome 156+ while maintaining resilient structural fallbacks for un-updated browsers. Production teams should track Firefox and Safari implementation bugs before relying on single-axis scroll containers as a single-source layout dependency.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "The biggest concern I have found is https://github.com/w3c/csswg-drafts/issues/14876 . It broke the overscroll-behavior.   Since the change impacts on..."
- Standards Activity (W3C TAG): Latest discussion from @lukewarlow: "Hi @freedebreuil the TAG has discussed this and we're satisfied with this change.  Thanks for flying TAG..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "New in Chrome 153" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [Chrome for Developers on X: "New in Chrome 153" / X](https://x.com/ChromiumDev/status/2098134897923658034) — *Twitter / X by @ChromiumDev (0 likes/RTs, 0 replies)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/680) [open] `topic: css`, `from: Google`, `topic: scrolling`
- **Mozilla:** [Single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1418) [open] `venue: W3C`, `topic: CSS`
  > *Latest discussion from @hiikezoe: "The biggest concern I have found is https://github.com/w3c/csswg-drafts/issues/14876 . It broke the overscroll-behavior.   Since the change impacts on..."*
- **W3C TAG:** [Other Spec Review: Single-Axis Scroll Containers](https://github.com/w3ctag/design-reviews/issues/1222) [closed] `Resolution: satisfied`, `Review type: later review`, `Missing: Multi-stakeholder support`
  > *Latest discussion from @lukewarlow: "Hi @freedebreuil the TAG has discussed this and we're satisfied with this change.  Thanks for flying TAG..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **WebKit (Safari):** [Bug #331123: overflow: clip in one axis computes to hidden when the other axis is scrollable (css-overflow-3 single-axis scroll containers)](https://bugs.webkit.org/show_bug.cgi?id=331123) `[NEW]`
- **WebKit (Safari):** [Bug #331348: Support Single-Axis Scroll Containers](https://bugs.webkit.org/show_bug.cgi?id=331348) `[NEW]`
- **WebKit (Safari):** [Bug #332871: \[css-overflow\] Single-axis scroll containers can be scrolled in their overflow: clip axis](https://bugs.webkit.org/show_bug.cgi?id=332871) `[NEW]`
- **WebKit (Safari):** [Bug #332979: \[css-position\] position: sticky should use the nearest scroll container in each axis](https://bugs.webkit.org/show_bug.cgi?id=332979) `[NEW]`
- **WebKit (Safari):** [Bug #333089: \[css-position\] Async scrolling should update each axis of a sticky box from its own scroll container](https://bugs.webkit.org/show_bug.cgi?id=333089) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Ready for developer testing: Single-axis scroll containers  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/single-axis-scroll-containers-ready-for-testing) *(developer.chrome.com)*
  > The \*\*Single-Axis Scroll Container\*\* feature extends the CSS \`overflow\` property so that scrollable keywords (\`auto\`, \`scroll\`, \`hidden\`) can be combined with \`clip\` across axes (for example, \`overflow: scroll clip\` or \`...
- [youtube.com](https://www.youtube.com/watch?v=Ae3IQn7LfaQ) *(youtube.com)*
  > This side effect caused major layout headaches, particularly for \`position: sticky\`
- [Single-axis scroll containers – River Writes - A MediaWiki Blog](https://blog.river.me/single-axis-scroll) *(blog.river.me)*
  > \*\*Data Tables:\*\* You couldn't easily create a table wrapper that scrolled horizontally while allowing the top table header row to stay sticky to the main page scroller \*\*Article:\*\* \*"Single-axis scroll containers"\* (Octo...
- [artdirectiondaily.com](https://artdirectiondaily.com/issues/2026-09-13-one-keyword-ends-sticky-header-bug.html) *(artdirectiondaily.com)*
  > The horizontal wrapper would capture vertical sticky positioning, breaking sticky headers \*\*Per-Axis Sticky Constraints:\*\* \`position: sticky\` elements now only stick to ancestor containers that are scrollable \*on that sp...
- [tildes.net](https://tildes.net/~comp/1waf/single_axis_scroll_has_been_adopted_into_the_css_spec_and_will_be_supported_in_chromium_soon) *(tildes.net)*
  > \*\*Carousels & Off-Axis Scrolling:\*\* Programmatic APIs (like \`scrollIntoView()\`) or accidental swiping gestures could cause the clipped/hidden axis to drift or scroll unexpectedly \*\*True Axis Isolation:\*\* Setting an axis ...
- [chromestatus.com](https://chromestatus.com/feature/5086608215900160) *(chromestatus.com)*
  > \*\*Update:\*\* \*"Scroll snap for single-axis scroll containers"\* & MDN \`overflow\` specifications With single-axis scroll snap support, a single-axis container (e.g., \`overflow: auto clip\`) only handles scroll snapping for t...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg16097.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Chro...
- [\[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17194.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Alex Russell Mon, 17 Aug 2026 11:59:23 -0700 Hey Free, Dan...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers 'Free Debreuil' via blink-dev Mon, 17 Aug 2026 13:...
- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5067363861004288&lt;/strong&gt; · Blink-dev Intent to Prototype: https://groups.google.com/a/chromium.org/g/blink-dev/c/mnATiT8Eu8A · Mozilla comments: https://github.com/...
- [Single Axis Scroll Containers · Issue #4645 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4645) *(github.com · 2026-11-13T10:02:19)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Chrome 156 — https://&lt;strong&gt;chromestatus.com/feature/5067363861004288&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [Other Spec Review: Single-Axis Scroll Containers · Issue #1222 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1222) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow) *(developer.mozilla.org)*
- [GitHub - explainers-by-googlers/single-axis-scroll-snap: Scroll snap for single axis scroll containers · GitHub](https://github.com/explainers-by-googlers/single-axis-scroll-snap) *(github.com)*
- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*
- [Single Axis Scroll Containers · Issue #4645 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4645) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `overflow` on [wpt.fyi](https://wpt.fyi/results?q=feature:overflow) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🌐 Web-features Group Context

*group-level data: web-features [`overflow`](https://webstatus.dev/features/overflow), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.093% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/190))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 13 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 1 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (5 found, 5 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "overflow", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "overflow": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 8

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

- **Momentum:** **Emerging** (+40 points since 2026-11-02; footprint 280 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** WebTransport Datagram writable streams and prioritization modernize unreliable HTTP/3 communication by replacing the single legacy datagram stream with \`WebTransportDatagramDuplexStream.createWritable()\`. This capability enables web applications to instantiate multiple independent datagram streams with dynamic \`sendGroup\` and \`sendOrder\` priority scheduling while enforcing standard payload size limits. Driven by Interop 2026 targets, the feature has achieved complete cross-engine consensus, shipping enabled by default in Chrome 159 alongside completed implementations in Firefox and WebKit.

**Key Recommendations & Takeaways:**
- Actionable Advice: Engineering teams building latency-sensitive applications should adopt the new API using progressive enhancement by checking for \`typeof transport.datagrams.createWritable === 'function'\`. Applications can leverage \`sendGroup\` and \`sendOrder\` for granular priority scheduling in modern browsers while maintaining a simple fallback to \`transport.datagrams.writable\` for older environments.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/zHAVWwYOEFI/m/i_TGDIZOEAAJ) *(groups.google.com)*
  > The \*\*"WebTransport Datagram Writable Streams and Prioritization"\*\* feature modernizes the WebTransport Datagram API by replacing the single, legacy \`datagrams.writable\` stream with support for multiple independent writa...
- [ably.com](https://ably.com/blog/can-webtransport-replace-websockets) *(ably.com)*
  > \*\*Datagram Size Compliance\*\*: The implementation reports the negotiated maximum outgoing datagram size (\`maxDatagramSize\`) and automatically discards oversized writes, adhering strictly to the W3C WebTransport specificat...
- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280) *(cr-status.appspot.com)*
  > \*\*Source\*\*: \*developer.chrome.com / Chrome Platform Status\*
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritiz...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Al...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17875.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritiz...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17863.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Al...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17849.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram writable streams and prioritization 'M...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17848.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#5-sending-and-receiving-datagrams`)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram writable streams and prioritization Chromestat...

#### 📚 Platform Documentation & References

- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransportDatagramDuplexStream: createWritable() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/createWritable) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendGroup) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5152215540039680-css-corner-shorthand-properties-"></a>
### [CSS corner shorthand properties ](https://chromestatus.com/feature/5152215540039680)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5152215540039680](https://chromestatus.com/feature/5152215540039680) · [chromestatuslite.com/feature/5152215540039680](https://chromestatuslite.com/feature/5152215540039680)
- **Specification:** [https://drafts.csswg.org/css-borders-4/#corner-shaping](https://drafts.csswg.org/css-borders-4/#corner-shaping)
- **Chromium Bug:** [https://issues.chromium.org/issues/425897047](https://issues.chromium.org/issues/425897047)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `In development`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/corner-shape) (Chrome: `139`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`corner-shape`](https://webstatus.dev/features/corner-shape)*

#### 📝 Overview

Implements the CSS corner shorthand and per-corner sub-shorthands (corner-top-left, corner-top-right, corner-bottom-left, corner-bottom-right) as well as physical (corner-top, corner-bottom) and logical (corner-block-start, corner-block-end, etc.) edge  shorthands. These allow setting both border-radius and corner-shape for individual corners in a single declaration. Additionally, corners is retained as a compat alias for the corner shorthand.   sampler: https://static.januschka.com/i-425897047/  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994

> **Motivation:** Currently, setting both the radius and shape of a corner requires two separate declarations (border-radius and corner-shape). The CSSWG resolved ( https://github.com/w3c/csswg-drafts/issues/11623#issuecomment-2982179370  ) to add a corner shorthand that combines both properties, making it more ergonomic for authors to   style individual corners. Fo...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+40 points since 2026-11-02; footprint 270 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The CSS corner shorthand properties (including \`corner\` and per-corner variants like \`corner-top-left\`) streamline UI styling by unifying \`border-radius\` and \`corner-shape\` into single declarations. Following W3C CSS Working Group resolutions, Chromium enabled these shorthands by default in Chrome 160, building on its initial \`corner-shape\` release. The feature promises to eliminate legacy \`clip-path\` and SVG masking hacks for complex geometries like squircles, scoops, and bevels across modern design systems.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can safely adopt CSS corner shorthands today by practicing progressive enhancement—providing a standard \`border-radius\` fallback and wrapping \`corner\` declarations inside \`@supports\` feature queries. For mission-critical design systems requiring exact visual parity across all browsers immediately, teams should pair native CSS declarations with lightweight SVG or clip-path polyfills.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "We think that \`corner-shape\` will be useful to allow for bevel, and superellipse (aka squircle), but we believe that more complex corner shapes are be..."
- Standards Activity (Mozilla): Latest discussion from @dholbert: "&gt; @dholbert fwiw, I'm not so sure about it. \`corner-shape: angle\` messing with \`border-radius\` feels wrong somehow (even if it's the simplest way to s..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Corner-shape](https://github.com/WebKit/standards-positions/issues/229) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @smfr: "We think that \`corner-shape\` will be useful to allow for bevel, and superellipse (aka squircle), but we believe that more complex corner shapes are be..."*
- **Mozilla:** [CSS corner-shape](https://github.com/mozilla/standards-positions/issues/823) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @dholbert: "&gt; @dholbert fwiw, I'm not so sure about it. \`corner-shape: angle\` messing with \`border-radius\` feels wrong somehow (even if it's the simplest way to s..."*

#### 📰 Ecosystem Blogs & Articles

- [webdevsimplified.com](https://blog.webdevsimplified.com/2026-05/corner-shape) *(blog.webdevsimplified.com)*
  > Historically, customizing both the curvature size and geometric shape of an element's corner required declaring separate properties: \`border-radius\` (or \`border-top-left-radius\`) alongside \`corner-shape\` (or \`corner-top-...
- [google.com](https://issuetracker.google.com/issues/550924692) *(issuetracker.google.com)*
  > The \*\*CSS Corner Shorthand Properties\*\* feature—part of the \*\*CSS Borders and Box Decorations Module Level 4\*\* spec—simplifies this by combining radius and shape values into single declarations \*\*Main Shorthand:\*\* \`corne...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > Chrome officially announced the implementation of the CSS corner shorthand properties, showing how \`corner-top-left: 20px squircle\` replaces two separate declarations
- [What Can We Actually Do With corner-shape? \| CSS-Tricks](https://css-tricks.com/what-can-we-actually-do-with-corner-shape) *(css-tricks.com)*
  > CSS-Tricks featured several guides explaining why corner shapes and shorthands are major upgrades over legacy techniques
- [css-tricks.com](https://css-tricks.com/using-css-corner-shape-for-folded-corners) *(css-tricks.com)*
  > CSS-Tricks featured several guides explaining why corner shapes and shorthands are major upgrades over legacy techniques
- [thoughtbot.com](https://thoughtbot.com/blog/when-to-use-and-not-use-css-shorthand-properties) *(thoughtbot.com)*
  > Focuses on code readability and ergonomics While shorthand properties like \`corner-top-left\` streamline CSS files, Thoughtbot evaluates the trade-off between explicit longhands vs. intuitive directional shorthands in mod...

#### 🔗 Inbound Citations & Reverse Links

- [CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1367) *(github.com · 2026-08-23T14:10:52)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window....
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17569.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 28 Sep 2026 16:48:56 -0700 T...
- [\[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17509.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 21 Sep 2026 11:46:37 -0700 This look...
- [\[blink-dev\] Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17493.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > \[blink-dev\] Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS corner shorthand properties Helmut Januschka Fri, 18 Sep 2026 06:34:29 -0700 \*Contact emai...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17570.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties 'Dan Clark' via blink-dev Mon, 28 Sep 2026 16:...

#### 📚 Platform Documentation & References

- [CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1367) *(github.com)*
- [\[css-borders-4\] Fix corner-shape \|\| border-radius order to match resolution in #11623 by kbabbitt · Pull Request #14607 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14607) *(github.com)*
- [\[css-borders-4\] corner-shape initial value ("round") is strange in some cases (e.g. bevel) · Issue #11623 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11623) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `corner-shape` on [wpt.fyi](https://wpt.fyi/results?q=feature:corner-shape) (via webstatus.dev) — stable: Chrome 76.4% · Edge 77.3% · Firefox 9.9% · Safari 8.9%; experimental: Chrome 87.7% · Edge 89.2% · Firefox 55.2% · Safari 74.9%

#### 🌐 Web-features Group Context

*group-level data: web-features [`corner-shape`](https://webstatus.dev/features/corner-shape)*

- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/229))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/823))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "corner-shape", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "corner-shape": Chrome 76.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="5161589557821440-indexeddb-sqlite-backend"></a>
### [IndexedDB: SQLite backend](https://chromestatus.com/feature/5161589557821440)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5161589557821440](https://chromestatus.com/feature/5161589557821440) · [chromestatuslite.com/feature/5161589557821440](https://chromestatuslite.com/feature/5161589557821440)
- **Specification:** [https://www.w3.org/TR/IndexedDB](https://www.w3.org/TR/IndexedDB)
- **Chromium Bug:** [https://issues.chromium.org/issues/498644996](https://issues.chromium.org/issues/498644996)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/indexeddb) (Chrome: `58`, Firefox: `51`, Safari: `15`) · *group-level data: web-features [`indexeddb`](https://webstatus.dev/features/indexeddb), shared with 16 other ChromeStatus features*

#### 📝 Overview

Chromium's IndexedDB implementation is rewritten on top of SQLite, to replace the previous implementation that uses a hybrid of LevelDB and flat files. There is no change to the Web API.  This is expected to improve reliability and, to a lesser extent, performance.  For now this is applied to \*new data stores\*. This is step 2 of a multi-phase rollout. See https://chromestatus.com/feature/5126896685809664 which tracks step 1, the rollout for in-memory i.e. incognito contexts. Step 3 will consist of migrating existing data from LevelDB stores to SQLite stores.  In this step, the first time a user visits a site, or after clearing site data, new IDB data will be stored in a backend that makes use of SQLite, but existing data stored in LevelDB is unimpacted.  See Documentation link below for a list of differences to be aware of.

> **Motivation:** Chromium's IndexedDB implementation suffers from poor reliability and maintainability because it is highly dependent on a database engine (LevelDB) that is not maintained or supported, or as featureful as a full RDBMS. Many sophisticated web apps report high rates of missing or corrupt data, and bugs in the aging backend are hard to find and fix. S...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+40 points since 2026-10-26; footprint 241 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium is overhauling its internal IndexedDB storage backend by replacing its legacy LevelDB implementation with SQLite, starting in Chrome 156 by default for newly created data stores. Because both Mozilla Gecko (Firefox) and Apple WebKit (Safari) have long used SQLite as their native IndexedDB backend, Chromium's rewrite aligns all major engine architectures without modifying the web-exposed W3C IndexedDB standard. The multi-step transition targets data corruption fixes and maintainability improvements rather than new API capabilities.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers do not need to rewrite standard IndexedDB JavaScript calls, but teams building offline-first PWAs, Electron, or WebView2 applications should test their storage routines against the \`IdbSqliteOnDiskRollout\` flag. Applications that access browser profile folders directly for disk usage reporting, backup, or cleanup must update their scripts to accommodate SQLite files and \`.wal\` sidecars alongside legacy LevelDB directories.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Chrome IndexedDB: SQLite back end" (4 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Chrome IndexedDB: SQLite back end](https://news.ycombinator.com/item?id=48118595) — *Hacker News (4 pts, 0 comments)*

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](http://gendn.dev/v149/indexeddb-sqlite-backend) *(gendn.dev)*
  > Chromium has undertaken a major internal rewrite of its \*\*IndexedDB\*\* engine, replacing the legacy backend—a hybrid of LevelDB and flat files—with \*\*SQLite\*\* LevelDB is unmaintained and suffered from corruption bugs, tom...
- [Chrome 156 IndexedDB SQLite Migration: What You Need to Know \| Alexander Burgos](https://alexanderburgos.netlify.app/blog/chrome-156-indexeddb-sqlite-migration) *(alexanderburgos.netlify.app)*
  > \*\*No Web API Changes:\*\* Web developers do not need to change their code The W3C IndexedDB API, asynchronous transactions, object stores, and cursors remain identical
- [chromium.org](https://issues.chromium.org/issues/40253999) *(issues.chromium.org)*
  > LevelDB is unmaintained and suffered from corruption bugs, tombstone performance degradation, and complex failure states with large stored objects/blobs
- [chromestatus.com](https://chromestatus.com/feature/5126896685809664) *(chromestatus.com)*
  > \*\*Step 1 (In-Memory / Incognito):\*\* Shipped for in-memory and incognito contexts
- [Chrome 156 Moves IndexedDB to SQLite: What Changes for Your Offline-First App \| Trade Assistance LLC](https://trade-assistance.com/blog/indexeddb-sqlite-backend-chrome-156) *(trade-assistance.com)*
  > \*\*Step 2 (Chrome 156):\*\* Applied to \*\*new data stores\*\* created by users (or when site data is cleared) Existing LevelDB stores remain untouched on disk during this phase
- [reddit.com](https://www.reddit.com/r/Database/comments/1px6hhu/chrome_devtools_extension_to_browse_and_debug) *(reddit.com)*
  > \*\*SQLite-in-WASM vs Native SQLite:\*\* Local-first syncing frameworks (e.g., PowerSync, ElectricSQL, and WASM-SQLite builders) noted the interesting stack architecture where SQLite compiled to WASM often writes to IndexedD...

#### 🔗 Inbound Citations & Reverse Links

- [Web-Facing Change PSA: IndexedDB: SQLite backend](https://groups.google.com/a/chromium.org/g/blink-dev/c/jS0khnC5IWA) *(groups.google.com · 2026-04-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > Web-Facing Change PSA: IndexedDB: SQLite backend Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Chang...
- [IndexedDB: SQLite backend · Issue #38 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/38) *(github.com · 2026-09-28T08:15:45)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > IndexedDB: SQLite backend · Issue #38 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to re...
- [Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Daniel Herr Sat, 25 Apr 2026 00:10:41 -0700 So we ki...
- [\[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Fri, 24 Apr 2026 12:03:06 -0700 C...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16371.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/MicrosoftEdge/WebView2Feedback/discussions/5754) *(github.com)*
- [IndexedDB: SQLite backend · Issue #38 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/38) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [IndexedDB: SQLite backend Demo](https://evanstade.github.io/web-storage-demos/idb-txn-scopes)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `indexeddb` on [wpt.fyi](https://wpt.fyi/results?q=feature:indexeddb) (via webstatus.dev) — stable: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 95.8%; experimental: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 99.5%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 11 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (6 found, 1 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "indexeddb", shared with 16 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "indexeddb": Chrome 99.5% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+40 points since 2026-11-02; footprint 150 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"site github com whatwg xhr ProgressEvent ServiceWorkerGlobalScope"`, `"Expose ProgressEvent in service workers"`, `""Expose ProgressEvent in service workers" webkit gecko"`, `"Intent to Ship Expose ProgressEvent in service workers"`
- **Analysis:** Chromium 157 enables \`ProgressEvent\` within \`ServiceWorkerGlobalScope\`, bringing Blink into alignment with the WHATWG XMLHttpRequest specification. Both Gecko (Firefox) and WebKit (Safari) had already implemented this exposure, making Chrome's release a catch-up change that achieves full cross-browser interoperability. Developers can now construct native progress events inside service workers using standard attributes like \`lengthComputable\`, \`loaded\`, and \`total\`.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams can immediately start instantiating \`ProgressEvent\` within service worker scripts across modern browser versions. Teams should audit existing service worker codebases to remove redundant polyfills or custom global assignments that could conflict with the native browser global.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](http://gendn.dev/v157/expose-progressevent-in-service-workers/critique) *(gendn.dev)*
  > The web platform feature \*\*"Expose ProgressEvent in service workers"\*\* brings the standard \[\`ProgressEvent\`\](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) constructor and interface into the \`ServiceWork...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/expose-progressevent-in-service-workers/scope-probe) *(chrome-platform-showcase.com)*
  > \*\*What it does:\*\* Developers can now directly instantiate and use \`ProgressEvent\` instances inside a Service Worker script It strictly makes the constructor and prototype available in the global scope so developers can m...
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 C...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... the API in a non-backward-compatible way). &gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt; exposes ProgressEvent to Window and Worker&lt;/stron...
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17670.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... API in a non-backward-compatible way). &gt;&gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt;&gt; exposes ProgressEvent to Window and Worker&lt;/s...
- [\[blink-dev\] Intent to Prototype: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17546.html) *(mail-archive.com)*
  > Specification https://xhr.spec.whatwg.org/#interface-progressevent Summary ProgressEvent is available in service workers, &lt;strong&gt;allowing developers to construct progress events with lengthComputable, loaded, and total ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 C...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent/ProgressEvent) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) *(developer.mozilla.org)*
- [github.com](https://github.com/GoogleChrome/workbox/issues/2498) *(github.com)*
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*
- [Release merge\_pr\_63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63586) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.7% · Firefox 97% · Safari 95.9%; experimental: Chrome 95.7% · Edge 95% · Firefox 97% · Safari 98%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 11 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "xhr", shared with 6 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "xhr": Chrome 95.7% passing (stable))* · `Sources cited by the AI synthesis` (1 found, 1 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5075532483657728-enhanced-canvas-textmetrics"></a>
### [Enhanced Canvas TextMetrics](https://chromestatus.com/feature/5075532483657728)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5075532483657728](https://chromestatus.com/feature/5075532483657728) · [chromestatuslite.com/feature/5075532483657728](https://chromestatuslite.com/feature/5075532483657728)
- **Specification:** [https://github.com/whatwg/html/pull/11000](https://github.com/whatwg/html/pull/11000)
- **Chromium Bug:** [https://issues.chromium.org/issues/341213359](https://issues.chromium.org/issues/341213359)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Neutral`

#### 📝 Overview

Expand the Canvas 2D text API to support text shaping inspection, selection rectangles, bounding box queries, and glyph run/cluster rendering.  This new functionality should enable complex text editing applications with accurate selection, caret positioning, and hit testing.  Additionally, cluster-based rendering facilitates sophisticated text effects such as independent character animations and styling.

> **Motivation:** The existing TextMetrics API provides measurements for atomic text, but offers no facilities to break down that information to a more granular level.  Sophisticated text applications (editors in particular) require such granular information in order to support accurate selection, caret positioning and hit testing at a cluster level. Currently they ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+30 points since 2026-11-09; footprint 310 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Enhanced Canvas TextMetrics expands Canvas 2D to provide text shaping inspection, grapheme cluster metrics, selection rectangles, and granular glyph run rendering primitives. Spearheaded by Google and Igalia to support complex web editors, games, and animation frameworks, the API provides native replacements for costly off-screen DOM layout hacks. Enabled by default in Chrome 160, it represents a major upgrade for canvas graphics, though cross-browser baseline status is still evolving.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building canvas-heavy applications, graphics software, or animation libraries should begin leveraging methods like \`shapeText()\` and \`getTextClusters()\` using progressive enhancement and feature detection. For core UI text requiring find-in-page or screen reader accessibility, developers should pair canvas rendering with DOM-overlay or HTML-in-Canvas techniques.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @shallawa: "&gt; This API should only be used for use cases where HTML-in-Canvas would not be appropriate--and it would be good to clarify here what those use cases ..."
- Standards Activity (Mozilla): Latest discussion from @schenney-chromium: "Yes. The need for per-grapheme rendering control is still there, along with ways to facilitate editing. While HTML-in-Canvas covers the use cases for ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[HTML Canvas\] TextMetrics Additions for Editing and Graphic Design](https://github.com/WebKit/standards-positions/issues/436) [open] `topic: web apis`, `from: Google`, `from: Igalia`
  > *Latest discussion from @shallawa: "&gt; This API should only be used for use cases where HTML-in-Canvas would not be appropriate--and it would be good to clarify here what those use cases ..."*
- **Mozilla:** [\[HTML Canvas\] TextMetrics Additions](https://github.com/mozilla/standards-positions/issues/1144) [open] `venue: WHATWG`, `topic: API`
  > *Latest discussion from @schenney-chromium: "Yes. The need for per-grapheme rendering control is still there, along with ways to facilitate editing. While HTML-in-Canvas covers the use cases for ..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5075532483657728?gate=5187337646243840) *(chromestatus.com)*
  > Canvas-heavy applications—such as web-based graphics editors, rich document layout tools, game engines, and framework renderers like Flutter Web—were forced to resort to inaccurate approximations or slow DOM-synchronizat...
- [gendn.dev](http://gendn.dev/v160/enhanced-canvas-textmetrics/critique) *(gendn.dev)*
  > \*\*Text Shaping & Cluster Inspection:\*\* Exposes methods like \`getTextClusters()\` and objects such as \`ShapedText\` / \`GlyphRun\` to break formatted text into discrete grapheme clusters and glyph runs \*\*Glyph Run / Cluster R...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/expose-canvas-content-to-browser-features) *(developer.chrome.com)*
  > Specifically, WebKit contributors noted a distinction between pure canvas text shaping (for graphics/games) and UI text, encouraging developers to evaluate complimentary specs like \*\*HTML-in-Canvas\*\* for cases where acce...
- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact email...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17401.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Yoav Weiss (@Shopify) Wed, 09 Sep 2026 04:41:01 -0700 Can you ...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:2...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact email...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17401.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Yoav Weiss (@Shopify) Wed, 09 Sep 2026 04:41:01 -0700 Can you ...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:2...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17454.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Alex Russell Mon, 14 Sep 2026 14:17:56 -0700 LGTM1. Le...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15087.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Chris Harrelson Wed, 05 Nov 2025 05:59:31 -0800 LG...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics) *(developer.mozilla.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/436) *(github.com)*
- [Canvas Text Metrics for Editing, Art and Design · Issue #1095 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1095) *(github.com)*
- [design-reviews#1095: Canvas Text Metrics for Editing, Art and Design](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1095) *(tag-github-bot.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-14 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0002.html) *(lists.w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 14 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 3 · Standards Comments Read: 7

---

<a id="5069051687731200-css-flow-start-and-flow-end-alignment-keywords"></a>
### [CSS flow-start and flow-end alignment keywords](https://chromestatus.com/feature/5069051687731200)

- **Milestone:** Chrome 158 (Enabled by default) · first listed in Chrome 157
- **ChromeStatus:** [chromestatus.com/feature/5069051687731200](https://chromestatus.com/feature/5069051687731200) · [chromestatuslite.com/feature/5069051687731200](https://chromestatuslite.com/feature/5069051687731200)
- **Specification:** [https://github.com/w3c/csswg-drafts/pull/14539](https://github.com/w3c/csswg-drafts/pull/14539)
- **Chromium Bug:** [https://issues.chromium.org/issues/555299635](https://issues.chromium.org/issues/555299635)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `N/A`

#### 📝 Overview

Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG. These are needed for alignment in the case of placement reversals.  flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fill-reverse\`, \`track-reverse\`, discussed in this CSSWG issue: \[css-grid-3\]\[masonry\] item-flow row vs. column in masonry layouts · Issue #12803 · w3c/csswg-drafts).  Because these are acting as value aliases, we expect flex-start/end to follow the logical directions in Grid Lanes, as well, which will expand the definition of these keywords from only applying special behavior in flexbox to applying to any layout mode whose logical start/end is different from its physical start/end.  For serialization, if either flex-start/end  or flow-start/end  is used, the returned serialized value should be flow-start/end.

> **Motivation:** In grid-lanes, there is currently no alignment keyword to allow us to align based on the start of content placement when reversal is present; instead, we can only currently use the logical container start/end.  We wanted a keyword that behaves the way flex-start/end does in flexbox containers.  Introducing flow-start/end allows us to align based on...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (+30 points since 2026-11-02; footprint 300 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"mozilla standards positions flow-start flow-end"`, `"CSS flow-start flow-end alignment keywords"`
- **Analysis:** The CSSWG has resolved to introduce \`flow-start\` and \`flow-end\` as layout-neutral value aliases for \`flex-start\` and \`flex-end\`, establishing a unified alignment model across Flexbox, Grid, and Grid Lanes (Masonry) layouts. Shipping enabled by default in Chromium 158, the feature solves alignment issues when content placement is reversed independently of the container's logical writing direction. The ecosystem broadly supports this cleanup as a long-overdue standardization of placement-based alignment keywords.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers can start testing and progressively adopting \`flow-start\` and \`flow-end\` alongside \`@supports\` feature queries. Teams should also review client-side scripts to ensure JavaScript string equality checks on serialized CSS alignment properties account for \`flex-start\` auto-converting to \`flow-start\`.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [open] `topic: css`, `venue: W3C CSS WG`
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed] `position: positive`
  > *Latest discussion from @celestepan: "@dholbert thank you for the response!..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/css-flow-start-and-flow-end-alignment-keywords) *(chrome-platform-showcase.com)*
  > The CSS Working Group (CSSWG) resolved to introduce \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* as layout-neutral alignment keywords in the CSS Box Alignment Module These keywords act as value aliases for \`flex-start\` and \`flex-...
- [appspot.com](https://cr-status.appspot.com/feature/5069051687731200) *(cr-status.appspot.com)*
  > \*\*Layout Neutrality for Grid Lanes (Masonry):\*\* With the introduction of placement reversals in \*\*CSS Grid Lanes / Masonry\*\* (\`fill-reverse\`, \`track-reverse\`), developers lacked a layout-neutral keyword to align items to...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Article Title:\*\* \*New to the Web Platform (October 2026)\* Features \`flow-start\` and \`flow-end\` landing in Chrome 158 Beta as notable CSS alignment additions
- [caniuse.com](https://caniuse.com/wf-flow-start-flow-end) *(caniuse.com)*
  > \*\*Resource:\*\* \*Web Features & CanIUse (\`flow-start\` and \`flow-end\`)\* Tracks global browser baseline support
- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blin...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Philip Jägenstedt Thu, 1...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blin...
- [web-features consumers report for 2026-09-01 · Issue #4287 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4287) *(github.com · 2026-09-01T08:55:15)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > https://github.com/web-platform-dx/web-features/issues/4282 used by https://&lt;strong&gt;chromestatus.com/feature/5069051687731200&lt;/strong&gt;
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signe...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Philip Jägenstedt Thu, 1...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed,...

#### 📚 Platform Documentation & References

- [CSS Align: \`flow-start\` and \`flow-end\` as aliases for \`flex-start\` and \`flex-end\` · Issue #1455 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1455) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [web-features consumers report for 2026-09-01 · Issue #4287 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4287) *(github.com)*
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)*
- [Weekly hardening 2026-10-04: build 11 pending demos, v149 critique batch, margin-trim goal-setting fix by PaulKinlan · Pull Request #23 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/23) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 11 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 2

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

- **Momentum:** **Emerging** (+30 points since 2026-11-09; footprint 235 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The Shared MessagePort for AudioWorklet exposes standard \`MessagePort\` instances directly on \`AudioContext.audioWorklet.port\` and \`AudioWorkletGlobalScope.port\`, eliminating the requirement to instantiate dummy 'bootstrap' audio nodes purely for messaging. Enabled by default in Chrome 160 following Firefox's release in Firefox 138, the feature aligns browser behavior with the W3C Web Audio API specification. Ecosystem reception is very favorable, particularly among WebAssembly toolchains such as Emscripten and web audio developers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web audio teams can adopt progressive enhancement today by feature-detecting \`audioContext.audioWorklet.port\` before module loading to bypass bootstrap processor creation. Projects targeting older engines or Safari releases without implementation should maintain a fallback messaging pattern using temporary AudioWorkletNode instances.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **10 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open] 
  > *Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/shared-messageport-for-audioworklet/worker-direct-line) *(chrome-platform-showcase.com)*
  > Prior to this feature being enabled in browser engines, developers were forced to instantiate a dummy "bootstrap" \`AudioWorkletProcessor\` and \`AudioWorkletNode\` solely to obtain a messaging port between threads With this...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/2aAm_se1VXI) *(groups.google.com)*
  > Prior to this feature being enabled in browser engines, developers were forced to instantiate a dummy "bootstrap" \`AudioWorkletProcessor\` and \`AudioWorkletNode\` solely to obtain a messaging port between threads \*\*Emscrip...
- [Audio Worklet is now available by default  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/audio-worklet) *(developer.chrome.com)*
  > With this addition, web applications can perform initial setup, pass global context options, transfer WebAssembly (WASM) modules, or exchange \`MessageChannel\` ports immediately upon loading modules via \`audioWorklet.addM...
- [chromestatus.com](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Source:\*\* Chrome Platform Status & Chrome Developer Showcase Chromium aligned with the spec in Chrome 160
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > Chrome 160 introduces \`Shared MessagePort for AudioWorklet\` enabled by default
- [chromium.org](https://issues.chromium.org/446920095) *(issues.chromium.org)*
  > \*\*Source:\*\* Chromium Issue Tracker (#446920095) & WebKit Standards Positions (#739) \*\*Emscripten Integration:\*\* The Emscripten C/C++ to WebAssembly compiler project attempted to remove legacy hacks (PR #25354) that relie...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact e...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17925.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Philip Jägenstedt Wed, 04 Nov 2026 08:22:59 -0...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17975.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-audio-api/issues/2456`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [AudioWorkletGlobalScope: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*
- [Add AudioWorklet.port by chicoxyzzy · Pull Request #77679 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/77679) *(github.com)*
- [Add test for native AudioWorklet.port and @requires\_chrome\_version by sbc100 · Pull Request #27679 · emscripten-core/emscripten · GitHub](https://github.com/emscripten-core/emscripten/pull/27679) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 71.4% · Safari 76.2%; experimental: Chrome 97.6% · Edge 97.6% · Firefox 71.4% · Safari 88.1%

#### 🌐 Web-features Group Context

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.0013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 13 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "audio-worklet", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "audio-worklet": Chrome 90.5% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (+30 points since 2026-11-02; footprint 220 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransport draining HTTP3 GOAWAY session graceful shutdown"`, `"WebTransport draining"`, `"WebTransport draining promise chrome firefox safari"`
- **Analysis:** WebTransport draining introduces a stable promise attribute (\`WebTransport.draining\`) that fulfills when a server signals session retirement via \`WT\_DRAIN\_SESSION\` capsules or HTTP/3 \`GOAWAY\` frames. Enabled by default in Chrome 158 and supported across Firefox and Safari, the feature fills a major lifecycle gap by allowing clients to establish replacement connections without interrupting active streams. Vendor consensus is unified, establishing full cross-browser support for graceful session retirement in low-latency web applications.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams using WebTransport should incorporate \`await transport.draining\` into their client lifecycle handlers to trigger background session rollover before session closure. Because older client builds may lack the property, teams should use feature detection (\`'draining' in WebTransport.prototype\`) and configure backend servers to emit draining signals during graceful shutdown sequences.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2007162: neqo support for Draining for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2007162) `[NEW]`
- **Mozilla (Gecko):** [Bug #2060688: New wpt failures in /webtransport/ \[draining.https.any.sharedworker.html, draining.https.any.worker.html, draining.https.any.serviceworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2060688) `[NEW]`
- **Mozilla (Gecko):** [Bug #2093521: Update WebTransport draining WPT expectations now that neqo handles WT\_DRAIN\_SESSION](https://bugzilla.mozilla.org/show_bug.cgi?id=2093521) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/v158/webtransport-draining) *(gendn.dev)*
  > \`WebTransport.draining\` is a read-only promise attribute (\`Promise&lt;undefined&gt;\`) exposed on \`WebTransport\` instance objects It resolves when the server signals that the current WebTransport session is going to be graceful...
- [gendn.dev](http://gendn.dev/v158/webtransport-draining/critique) *(gendn.dev)*
  > \`WebTransport.draining\` is a read-only promise attribute (\`Promise&lt;undefined&gt;\`) exposed on \`WebTransport\` instance objects
- [appspot.com](https://cr-status.appspot.com/feature/6427766428925952) *(cr-status.appspot.com)*
  > It resolves when the server signals that the current WebTransport session is going to be gracefully retired—such as during server maintenance, rolling updates, or load balancing \*\*Advance Notice for Reconnection:\*\* Rathe...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/033691e2ca005b97e379e9b43c425be1bf7fda8c) *(chromium.googlesource.com)*
  > \*\*Protocol Signals:\*\* Under the hood, the promise resolves in response to server-originated HTTP/3 signals, such as the \`DRAIN\_WEBTRANSPORT\_SESSION\` capsule or HTTP/3 \`GOAWAY\` frame
- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., C...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., C...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15...

#### 📚 Platform Documentation & References

- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/webtransport) *(w3.org)*
- [WebTransport: draining property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/draining) *(developer.mozilla.org)*
- [WebTransport.draining docs by hamishwillee · Pull Request #45306 · mdn/content · GitHub](https://github.com/mdn/content/pull/45306) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (4 found, 3 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+30 points since 2026-11-02; footprint 200 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Analysis:** The Background Fetch API in Chromium-based browsers now enforces CORS and Local Network Access checks as of Chrome 157, closing a long-standing security gap that allowed cross-origin policy bypasses. While Chromium has aligned its implementation with the spec, overall ecosystem interoperability remains limited due to a lack of multi-browser adoption. Other engines have not yet committed to implementing the broader Background Fetch feature set.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams relying on background transfers for cross-origin resources must verify that target servers return proper CORS headers to prevent requests from being blocked under the updated enforcement rules.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com)*
  > Starting in \*\*Chrome 157\*\* (and matching Chromium releases such as Microsoft Edge 157) Starting in \*\*Chrome 157\*\* (and matching Chromium releases such as Microsoft Edge 157), the \*\*Background Fetch API\*\* strictly enforce...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com)*
  > Starting in \*\*Chrome 157\*\* (and matching Chromium releases such as Microsoft Edge 157) \*\*Source:\*\* \*Microsoft Learn / Edge Developer Documentation\*
- [chromestatus.com](https://chromestatus.com/feature/6210300985606144/activity) *(chromestatus.com)*
  > Previously, Chromium’s implementation of the Background Fetch API suffered from partial security policy enforcement Malicious or cross-origin sites could leverage \`backgroundFetch.fetch()\` inside service workers to bypas...
- [google.com](https://issuetracker.google.com/485855931) *(issuetracker.google.com)*
  > Malicious or cross-origin sites could leverage \`backgroundFetch.fetch()\` inside service workers to bypass traditional CORS rules and read responses from third-party origins or private local networks that standard \`fetch(...
- [biggo.com](https://finance.biggo.com/news/c21af77f-b6d9-46f8-9c5b-ab8496f0a1cd) *(finance.biggo.com)*
  > Background Fetch requests are subject to the same origin rules as standard web fetch requests
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/cors-enforcement-for-background-fetch/cross-origin) *(chrome-platform-showcase.com)*
  > Cross-origin downloads require appropriate server response headers (e.g., \`Access-Control-Allow-Origin\`) The documentation notes that any background fetches targeting cross-origin resources without valid CORS headers wil...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Conta...
- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Intent to Ship: CORS enforcement for Background Fetch Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to S...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 ...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -070...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -07...

#### 📚 Platform Documentation & References

- [Enforce CORS in Background Fetch by chromium-wpt-export-bot · Pull Request #63357 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63357) *(github.com)*
- [Address various Background Fetch CORS issues by chromium-wpt-export-bot · Pull Request #63356 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63356) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "background-fetch", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background-fetch": Chrome 37.5% passing (stable))*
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

- **Momentum:** **Emerging** (+20 points since 2026-11-09; footprint 325 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium 159 aligns \`CSSImportRule.styleSheet\` with CSS Cascade Level 5 and CSSOM specification updates by returning \`null\` when an \`@import\` rule has no associated stylesheet, including when its \`supports()\` condition evaluates to false. This resolves a long-standing mismatch where browsers previously returned phantom or empty stylesheet objects for unfulfilled imports. While the change standardizes API behavior across browsers, standards discussions highlight ongoing technical nuances regarding object lifetime definitions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should audit JavaScript codebases that recursively traverse \`document.styleSheets\` and add explicit \`rule.styleSheet !== null\` checks prior to reading properties such as \`cssRules\`. Teams utilizing conditional \`@import\` rules with \`supports()\` should test their stylesheet inspection pipelines to ensure compatibility across updated browsers.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Allow CSSImportRule.styleSheet to be null](https://github.com/WebKit/standards-positions/issues/325) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5123480866783232?gate=5165701670371328) *(cr-status.appspot.com)*
  > According to the \*\*CSS Cascade Level 5\*\* and \*\*CSSOM\*\* specifications Aligning with specification updates, browsers return \*\*\`null\`\*\* from \`CSSImportRule.styleSheet\` whenever there is no associated stylesheet
- [webkit.org](https://results.webkit.org/commit?repository_id=webkit&branch=main&ref=326678%40main) *(results.webkit.org)*
  > According to the \*\*CSS Cascade Level 5\*\* and \*\*CSSOM\*\* specifications, an \`@import\` rule with an unfulfilled condition—such as a non-matching \`supports()\` statement (e.g., \`@import url("fallback.css") supports(display: g...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/cssimportrule-stylesheet/null-safe-traversal) *(chrome-platform-showcase.com)*
  > Previously, browser implementations had inconsistencies where \`CSSImportRule.styleSheet\` returned phantom or empty \`CSSStyleSheet\` objects even when no stylesheet was associated or loaded \*\*Migration Warning:\*\* Codebases...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Aligning with specification updates, browsers return \*\*\`null\`\*\* from \`CSSImportRule.styleSheet\` whenever there is no associated stylesheet Highlights that \`null\` will be returned if the rule has no associated stylesheet,...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Source:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/CSSImportRule.styleSheet) & Chrome Release Notes Summarizes the Chromium engine update: returning \`null\` from \`CSSImportRule.styleSheet\` when an...
- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09403.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Mike Taylor Sat, 24 Feb 2024 14:14:58 -0800 On 2/23/24 8:31 AM, Amos...
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com · 2026-10-29T23:03:41)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [\[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet 'Dan Clark' via blink-dev Fri, 23 Feb 2024 17:41:36 -0800 An interes...
- [Release merge\_pr\_43441 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_43441) *(github.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/ku3YsLTllY4 ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5123480866783232&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [Allow CSSImportRule.styleSheet to be null · Issue #325 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/325) *(github.com)*
- [\[cssom-1\] \[css-cascade\] CSSImportRule.sheet not being null conflicts with @import supports() · Issue #8608 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8608) *(github.com)*
- [CSSImportRule: styleSheet property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSImportRule/styleSheet) *(developer.mozilla.org)*
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com)*
- [Release merge\_pr\_43441 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_43441) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `import` on [wpt.fyi](https://wpt.fyi/results?q=feature:import) (via webstatus.dev) — stable: Chrome 97% · Edge 97% · Firefox 100% · Safari 97%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 97%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (56 found across 11 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "import", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "import": Chrome 97% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 3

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

- **Momentum:** **Emerging** (+20 points since 2026-10-26; footprint 315 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""SVG textPath side attribute""`, `""textPath" "side" svg 2 chrome status"`
- **Analysis:** The SVG \`textPath\` \`side\` attribute simplifies text layout by allowing authors to position text on either side of a path (e.g., inside or outside a circle) via \`side="right"\` without duplicating or manually reversing path data. Having recently shipped by default in Chromium/Edge 158, the feature resolves long-standing SVG 1.1 pain points \[web-features/GitHub\] and aligns with active implementation progress across other browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams can utilize the attribute immediately for modern targets via progressive enhancement, ensuring fallback patterns or alternative layouts are considered for older engines lacking SVG 2 side support.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed] `Resolution: satisfied`
  > *Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."*

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/v158/svg-textpath-side-attribute) *(gendn.dev)*
  > The \`side\` attribute on the SVG \`&lt;textPath&gt;\` element (introduced in the SVG 2 specification) allows web developers to control which side of a path text follows relative to the path's direction \*\*Values:\*\* \`side="left"\` (...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/svg-textpath-side-attribute) *(chrome-platform-showcase.com)*
  > This effectively flips the direction of text layout, enabling authors to label both the inside and outside of closed paths (like circles, badges, or rings) or opposing sides of open paths (like coastlines or rivers) with...
- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17508.html) *(mail-archive.com)*
  > &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, ...extPathElementSideAttribute &gt;&gt; &gt;&gt; \*Summary\* &gt;&gt; The side attribute on the SVG &lt;textPath&gt; element &lt;strong&gt;places text on the &gt;&gt; opposite si...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17520.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Blink component Blink&gt;SVG ... the path the text appears on. The side attribute &gt;&gt;&gt; &lt;strong&gt;lets authors write side=&quot;right&quot; to place text on the opposite side &gt;&gt;&gt; o...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)*
  > Specification https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute Summary The side attribute on the SVG &lt;textPath&gt; element &lt;strong&gt;places text on the opposite side of the path, equivalent ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#16...
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com · 2026-09-22T08:54:28)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to ref...
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > \`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or wi...
- [\[svgwg\] Issue: \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) marked as Agenda+ from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0019.html) *(lists.w3.org)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > @viralipurbey added some better testcase coverage on WPT. https://&lt;strong&gt;w3c.github.io/svgwg/svg2-draft/text.html&lt;/strong&gt;#InterfaceSVGTextPathElement The IDL has \`\`\` \[SameObject\] readonly attribute SVGAnimatedLength st...
- [\[svgwg\] \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0017.html) *(lists.w3.org)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > @viralipurbey added some better testcase coverage on WPT. https://&lt;strong&gt;w3c.github.io/svgwg/svg2-draft/text.html&lt;/strong&gt;#InterfaceSVGTextPathElement The IDL has \`\`\` \[SameObject\] readonly attribute SVGAnimatedLength st...

#### 📚 Platform Documentation & References

- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [SVGTextPathElement - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement) *(developer.mozilla.org)*
- [\`&lt;textPath side="…"&gt;\` SVG attribute · Issue #4478 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (56 found across 10 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (2 found, 1 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (+20 points since 2026-11-09; footprint 175 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransport getStats browser support implementation"`, `"WebTransport getStats intent to ship blink dev"`, `"WebTransport getStats Mozilla WebKit standards position"`
- **Analysis:** WebTransport connection statistics via \`WebTransport.getStats()\` brings essential real-time transport telemetry—such as round-trip time measurements, estimated send rates, and datagram loss metrics—to modern low-latency web applications. With Safari 26.4, Firefox 158, and Chrome 160 shipping support, the API has reached broad multi-engine consensus across all major browser vendors. Minor differences in implementation maturity remain, as Chromium does not yet expose full connection byte and packet totals defined in the W3C specification.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building with WebTransport can begin leveraging \`WebTransport.getStats()\` immediately using standard feature detection. Applications should inspect individual dictionary properties before reading them, rather than assuming all metric fields (such as byte counters) are returned uniformly across every browser engine.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *Enabled by default* to *Enabled by default*
- 📰 **10 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromium.org](https://issues.chromium.org/573538454) *(issues.chromium.org)*
  > Microsoft Edge engineers (e.g., Viktoriya Bryhider) contributed heavily to pushing \`WebTransport.getStats()\` into Chromium's stable release
- [rtcstats.com](https://rtcstats.com/kb/webrtc-stats-reference-page) *(rtcstats.com)*
  > \*\*Long-Awaited Feature:\*\* Developers moving from WebRTC to WebTransport had noted the absence of \`getStats()\`, as WebRTC's robust \`getStats()\` suite was critical for peer-to-peer telemetry
- [stackoverflow.com](https://stackoverflow.com/questions/66540199/webtransport-support-for-getstats-api) *(stackoverflow.com)*
  > \*\*Long-Awaited Feature:\*\* Developers moving from WebRTC to WebTransport had noted the absence of \`getStats()\`, as WebRTC's robust \`getStats()\` suite was critical for peer-to-peer telemetry Early Stack Overflow posts high...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM...

#### 🔗 Inbound Citations & Reverse Links

- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGT...

#### 📚 Platform Documentation & References

- [content/files/en-us/web/api/webtransport/getstats/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [WebTransport](https://www.w3.org/TR/webtransport) *(w3.org)*
- [translated-content-de/files/de/web/api/webtransport/getstats/index.md at main · mdn/translated-content-de · GitHub](https://github.com/mdn/translated-content-de/blob/main/files/de/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [getStats members might disappear between calls · Issue #808 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/808) *(github.com)*
- [Return the rejected promise from getStats() for failed transports by JinDX · Pull Request #824 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/824) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [WebTransport connection statistics Demo](https://github.com/MicrosoftEdge/Demos/tree/main/webtransport-getstats)
- [WebTransport connection statistics Demo](https://microsoftedge.github.io/Demos/webtransport-getstats)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (61 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+10 points since 2026-11-02; footprint 285 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** The Long Animation Frames (LoAF) API update introducing granular style and layout durations (such as styleDuration, forcedStyleDuration, layoutDuration, and forcedLayoutDuration) has landed in Chrome 157. It addresses a major blind spot by allowing developers to isolate expensive CSS recalculations from layout thrashing in the field. Cross-browser alignment is currently nascent, with Safari/WebKit discussing baseline LoAF integration while Gecko positions remain unformalized.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams monitoring real-user performance should update their RUM analytics tooling to leverage these new fine-grained duration fields where available in Chromium, while utilizing feature-detection as a progressive enhancement since other engines catch up.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Performance timeline - Long Animation Frames](https://github.com/WebKit/standards-positions/issues/283) [open] 
  > *Latest discussion from @tunetheweb: "Answering for @noamr who’s on annual leave at the moment.  This started off as part of the long tasks spec—hence the links in the original request in ..."*

#### 📰 Ecosystem Blogs & Articles

- [Long Animation Frames Splits Style From Layout in Chrome 157: Finding Layout Thrashing in the Field \| Trade Assistance LLC](https://trade-assistance.com/blog/long-animation-frames-style-layout-duration-chrome-157) *(trade-assistance.com)*
  > The \*\*Long Animation Frames (LoAF) API\*\* provides insights into main-thread rendering delays that cause UI jank and hurt \*\*Interaction to Next Paint (INP)\*\* Previously, LoAF exposed combined rendering metrics (such as \`s...
- [SpeedCurve \| The Definitive Guide to Long Animation Frames (LoAF)](https://www.speedcurve.com/blog/guide-long-animation-frames-loaf) *(speedcurve.com)*
  > Previously, LoAF exposed combined rendering metrics (such as \`styleAndLayoutStart\`), grouping style recalculations and layout calculations together The documentation explains how isolating style/layout durations helps de...
- [Long Animation Frames API](https://w3c.github.io/long-animation-frames) *(w3c.github.io)*
  > The update introduces granular timing metrics—specifically \*\*\`styleDuration\`\*\*, \*\*\`forcedStyleDuration\`\*\*, \*\*\`layoutDuration\`\*\*, and \*\*\`forcedLayoutDuration\`\*\*—to the \`PerformanceLongAnimationFrameTiming\` interface \*\*W3C...
- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5171478175809536?gate=6516503656660992) *(img896-dot-cr-status.appspot.com)*
  > \*\*Why it matters:\*\* Web developers previously had a hard time determining whether rendering delays were caused by expensive CSS recalculations (style complexity) or DOM layout restructuring (layout thrashing) \*\*Chrome Pl...
- [\[blink-dev\] Intent to Prototype: Long Animation Frames style duration](https://www.mail-archive.com/blink-dev@chromium.org/msg15596.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Long Animation Frames style duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Long Animation Frames style duration Yoav Weiss (@Shopify) Mon, 19 Jan 2026 02:...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; I...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Long Animation Frames style duration](https://www.mail-archive.com/blink-dev@chromium.org/msg15596.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Prototype: Long Animation Frames style duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Long Animation Frames style duration Yoav Weiss (@Shopify) Mon, 19 Jan 2026 02:...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; I...
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab o...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16020.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopi...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16023.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopi...

#### 📚 Platform Documentation & References

- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)*
- [Long Animation Frames style and Layout duration · Issue #4453 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4453) *(github.com)*
- [Long Animation Frames style and layout duration · Issue #1615 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1615) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 11 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 4 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (4 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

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

- **Momentum:** **Emerging** (+10 points since 2026-11-02; footprint 205 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Isolated Web Apps Direct Sockets SSM"`, `"Source Specific Multicast Direct Sockets API"`, `"Direct Sockets API Mozilla standards position"`, `"Direct Sockets API WebKit standards position"`
- **Analysis:** Source-Specific Multicast (SSM) extends Chromium's Direct Sockets API for Isolated Web Apps (IWAs), bringing browser-level UDP multicast into alignment with IETF RFC 8815 security recommendations by filtering incoming traffic at the network layer. While Google actively advances the feature to replace legacy Chrome Apps networking interfaces, Mozilla and WebKit maintain strong security reservations regarding raw socket access. Consequently, SSM operates as an enterprise-grade desktop capability rather than a universal cross-browser web standard.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building standard web applications should continue leveraging WebRTC, WebSockets, or WebTransport for real-time networking. For enterprise desktop tools targeting Chrome OS or managed desktop IWAs, developers can adopt SSM by feature-testing the \`sourceAddress\` option on the socket's multicast controller.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/docs/iwa/direct-sockets) *(developer.chrome.com)*
  > The \*\*Source Specific Multicast (SSM) for Direct Sockets API\*\* extends the Direct Sockets API in Isolated Web Apps (IWAs) \*\*Google (Chromium)\*\*: Strong push to support native-like networking inside Isolated Web Apps (IWA...
- [gendn.dev](https://gendn.dev/v158/source-specific-multicast-for-direct-sockets-api) *(gendn.dev)*
  > With SSM support, developers can supply an optional \`sourceAddress\` parameter in \`joinGroup()\` and \`leaveGroup()\`, subscribing strictly to multicast streams originating from an explicitly specified unicast source address...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/9_85J-eehT8) *(groups.google.com)*
  > \*\*Source / Document\*\*: \*Chrome Platform Status & Intent to Prototype\* \*\*RFC Compliance\*\*: IETF's \*\*RFC 8815\*\* deprecated ASM for inter-domain network use due to security risks and operational complexity
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v152/source-specific-multicast-for-direct-sockets-api) *(chrome-platform-showcase.com)*
  > \*\*Summary\*\*: Google introduced this feature to modernize browser-level networking for desktop Isolated Web Apps (Chromium 152+ Dev Trial, shipping around Chrome 158/160)
- [reddit.com](https://www.reddit.com/r/javascript/comments/1e7vmw9/direct_sockets_api_for_the_web_platform) *(reddit.com)*
  > \*\*Sources\*\*: \*Hacker News, Reddit (\`r/javascript\`), Mozilla Standards Positions\* \*\*Developer Sentiment\*\*: Developers building enterprise web tools, P2P protocols, and media platforms welcome UDP/SSM support as a replacem...
- [chromestatus.com](https://chromestatus.com/feature/5168654087094272) *(chromestatus.com)*
  > \*\*Developer Sentiment\*\*: Developers building enterprise web tools, P2P protocols, and media platforms welcome UDP/SSM support as a replacement for deprecated Chrome Apps APIs (\`chrome.sockets\`)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 202...
- [\[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15334.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Source Specific Multicast for Direct Sockets API Chromestatus Mon, ...
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17787.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Reilly Grant Mon, 19...
- [\[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg15911.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Ch...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Source Specific Multicast for Direct Sockets API Demo](https://blockcast.network/live)
- [Source Specific Multicast for Direct Sockets API Demo](https://chromewebstore.google.com/detail/multicast-gateway-beacon/djikmiecejmojgcglkfmihhkfgekjlaj)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (50 found across 12 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 7 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (6 found, 4 verified)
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

- **Momentum:** **Emerging** (+2 points since 2026-11-02; footprint 177 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""overscroll areas" open ui github"`, `""Overscroll Areas" css blink dev"`
- **Analysis:** The Overscroll Areas feature introduces HTML and CSS primitives to declaratively anchor elements to scroll boundaries and reveal them via swipe gestures like pull-to-refresh and swipeable side menus. Spearheaded by Chromium engineers in collaboration with the Open UI Community Group and the W3C CSS Working Group, the feature is entering an Origin Trial in Chrome 157 following a developer trial in Chrome 149. It promises to eliminate fragile JavaScript touch-event math by offloading gesture physics to the compositor thread.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should experiment with the API behind Chrome flags or within the Chrome 157 Origin Trial to test swipe ergonomics and provide feedback to Open UI and W3C working groups. Do not ship this feature to production without progressive enhancement wrappers and explicit button-based interactive fallbacks for non-touch environments.
- In active Origin Trial in Chrome 157. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "A first look at native swipe menus with overscroll area in HTML" (1 points, 0 comments).

#### ⚡ What Happened This Week

- 💬 **1 new community discussions** found
- 📰 **3 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [A first look at native swipe menus with overscroll area in HTML](https://news.ycombinator.com/item?id=50698957) — *Hacker News (1 pts, 0 comments)*

#### 📰 Ecosystem Blogs & Articles

- [A first look at native swipe menus with overscroll area in HTML](https://utilitybend.com/blog/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html) *(utilitybend.com · 2026-11-30T12:32:06Z)*
- [\[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17620.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Overscroll Areas Chromestatus Wed, 30 Sep 2026 12:21:40 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Intent to Prototype: Overscroll Gestures](https://www.mail-archive.com/blink-dev@chromium.org/msg14574.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Overscroll Gestures Chromestatus Mon, 08 Sep 2025 07:53:42 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Ready for Developer Testing: Overscroll Gestures](http://www.mail-archive.com/blink-dev@chromium.org/msg16333.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Chromestatus Fri, 17 Apr 2026 11:44:16 -0700 Contact emails ...
- [Re: \[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17624.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Chris Harrelson Wed, 30 Sep 2026 13:09:38 -0700 LGTM On Wed, Sep 30, 202...
- [523. Тайна пропавшего поста, Bun, Node.js, разбитое сердце, masonry, доступность и Claude Design – Веб-стандарты – Lyssna här – Podtail](https://podtail.se/podcast/%D0%B2%D0%B5%D0%B1-%D1%81%D1%82%D0%B0%D0%BD%D0%B4%D0%B0%D1%80%D1%82%D1%8B/523-bun-node-js-masonry-claude-design) *(podtail.se · 2026-04-20T13:43:43)*
  > Простой способ ...rafts/blob/main/css-view-transitions-2/two-phase-transition-explainer.md • Declarative Overscroll Actions (Explainer) https://&lt;strong&gt;open-ui.org/components/overscroll-actions.explainer&lt;/strong&gt;/ • CSS ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17620.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Overscroll Areas Chromestatus Wed, 30 Sep 2026 12:21:40 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Intent to Prototype: Overscroll Gestures](https://www.mail-archive.com/blink-dev@chromium.org/msg14574.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Intent to Prototype: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Overscroll Gestures Chromestatus Mon, 08 Sep 2025 07:53:42 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Ready for Developer Testing: Overscroll Gestures](http://www.mail-archive.com/blink-dev@chromium.org/msg16333.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Chromestatus Fri, 17 Apr 2026 11:44:16 -0700 Contact emails ...
- [Re: \[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17624.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Chris Harrelson Wed, 30 Sep 2026 13:09:38 -0700 LGTM On Wed, Sep 30, 202...
- [Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1053) *(github.com · 2026-07-29T18:36:22)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to r...

#### 📚 Platform Documentation & References

- [Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1053) *(github.com)*
- [\[css-overscroll-2\] \`overscroll-container-type\` does not allow mixing \`push\` and \`overlay\` types for distinct overscroll areas in one single overscroll container · Issue #14715 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14715) *(github.com)*
- [\[scroll-animations?\] Proposal: Add overscroll gestures with ability to reveal elements · Issue #12750 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/12750) *(github.com)*
- [\[css-overscroll-2\] Do we need an \`underlay\` behavior keyword? · Issue #14716 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14716) *(github.com)*
- [Introduce "Declarative Overscroll Actions" · Issue #1372 · openui/open-ui · GitHub](https://github.com/openui/open-ui/issues/1372) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Overscroll Areas Demo](https://flackr.github.io/web-demos/html/overscrollcontainer)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 12 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (3 found, 0 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 1 verified) · `Standards Positions` (1 found, 0 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5160724576993280-deprecate-and-remove-webrtc-peer-connection-method"></a>
### [Deprecate and remove WebRTC peer connection method](https://chromestatus.com/feature/5160724576993280)

- **Milestone:** Chrome 160 (Deprecated)
- **ChromeStatus:** [chromestatus.com/feature/5160724576993280](https://chromestatus.com/feature/5160724576993280) · [chromestatuslite.com/feature/5160724576993280](https://chromestatuslite.com/feature/5160724576993280)
- **Specification:** [https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- **Chromium Bug:** [http://crbug.com/553274713](http://crbug.com/553274713)
- **Browser Signals:** Chrome: `Deprecated` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 66 other ChromeStatus features*

#### 📝 Overview

Starting in Chrome 160, Chrome will remove support for the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

> **Motivation:** This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 360 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** RTCPeerConnection.createDTMFSender() is a legacy, non-standard WebRTC method that was removed from the W3C specification back in 2015 and is now scheduled for complete removal in Chrome 160 as part of Interop 2026. Because Gecko and WebKit never implemented this non-standard method, Blink was the sole remaining engine supporting it. The ecosystem consensus strongly supports its elimination in favor of the standard RTCRtpSender.dtmf API.

**Key Recommendations & Takeaways:**
- Actionable Advice: WebRTC development teams should immediately audit their codebases to replace any calls to pc.createDTMFSender(track) with the standard sender.dtmf property obtained via pc.addTrack() or pc.getSenders(). Applications can be validated prior to the Chrome 160 rollout by testing against Chromium builds with runtime flags disabled or using standard shims.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **35 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5160724576993280?gate=4542563087417344) *(cr-status.appspot.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome is completely removing support for the non-standard WebRTC method \`RTCPeerConnection.createDTMFSender()\` across Windows, macOS, Linux, ChromeOS, and Android \*\*Interop Alignment:\*...
- [stackoverflow.com](https://stackoverflow.com/questions/59954104/webrtc-android-dtmf-support) *(stackoverflow.com)*
  > \*\*Legacy & Non-Standard:\*\* \`createDTMFSender()\` was originally introduced during the early iterations of the WebRTC specification to create \`RTCDTMFSender\` instances for sending Dual-Tone Multi-Frequency (DTMF) touch-ton...
- [appspot.com](https://chromiumdash.appspot.com/commit/5baaf3c1afef8de63b6c8cc1b3fbfa804e1f37d4) *(chromiumdash.appspot.com)*
  > \*\*Sources:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/5160724576993280) & Chromium Dash Release Tracker \*\*Kill-Switch Flag:\*\* Chromium source logs show the removal is gated behind a runtime feature...
- [stackoverflow.com](https://stackoverflow.com/questions/66096280/proper-teardown-of-a-webrtc-rtcpeerconnection) *(stackoverflow.com)*
  > The documentation guides developers through refactoring DTMF code by accessing the \`dtmf\` property directly off \`RTCRtpSender\` objects returned from \`addTrack()\` or queried via \`pc.getSenders()\`
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...

#### 🔗 Inbound Citations & Reverse Links

- [No "Draft Intent" button for a feature removal in the "Prepare to Ship" phase · Issue #7201 · GoogleChrome/chromium-dashboard · GitHub](https://github.com/GoogleChrome/chromium-dashboard/issues/7201) *(github.com · 2026-11-25T16:44:31)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > In https://chromestatus.com/feature/5160724576993280 after all the &quot;Prepare to Ship&quot; approvals were in place (except API Owners), &lt;strong&gt;there was no way to get a &quot;Draft Intent&quot; button&lt;/strong&gt;. API ...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17399.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17398.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnecti...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*
- [Missing Link for \`RTCPeerConnection.createDTMFSender()\` in "Obsolete Methods" Section · Issue #33954 · mdn/content · GitHub](https://github.com/mdn/content/issues/33954) *(github.com)*
- [No "Draft Intent" button for a feature removal in the "Prepare to Ship" phase · Issue #7201 · GoogleChrome/chromium-dashboard · GitHub](https://github.com/GoogleChrome/chromium-dashboard/issues/7201) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.2% · Firefox 84.6% · Safari 71.5%; experimental: Chrome 73.5% · Edge 73.5% · Firefox 88.8% · Safari 74.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 11 planned queries, 31 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 66 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 71.2% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 360 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** BluetoothRemoteGATTServer.maxWriteWithoutResponseSize and its corresponding change event eliminate the long-standing 20-byte payload bottleneck in Web Bluetooth by exposing the true negotiated ATT packet size. Shipping in Chrome 160 alongside refactoring GATT servers into EventTargets, this addition drastically improves throughput for Web Bluetooth applications like web-based firmware updates and IoT tooling. However, because Web Bluetooth as a whole is not supported in non-Chromium browsers, the feature's reach remains limited to the Chromium ecosystem.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt progressive enhancement by feature-detecting the property on \`BluetoothRemoteGATTServer.prototype\` and falling back to a safe 20-byte payload limit (\`server.maxWriteWithoutResponseSize ?? 20\`). Listen for the \`maxwritewithoutresponsesizechanged\` event to dynamically adjust chunk sizes if MTU renegotiation occurs mid-session.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **31 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](https://github.com/mozilla/standards-positions/issues/1473) [open] `venue: W3C CG`, `topic: API`

#### 📰 Ecosystem Blogs & Articles

- [tomodahinata.com](https://tomodahinata.com/blog/web-bluetooth-api-javascript-typescript-ble-guide) *(tomodahinata.com)*
  > \*\*The Problem:\*\* Previously, Web Bluetooth developers could not safely determine the actual negotiated ATT MTU size for an active GATT connection \*\*Web Bluetooth API Technical Guides:\*\* Deep-dives in technical blogs (suc...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/web-bluetooth-bluetoothremotegattserver-maxwritewithoutresponsesize/chunk-planner) *(chrome-platform-showcase.com)*
  > Most web applications were forced to hardcode the conservative 20-byte default payload limit (derived from the base 23-byte default ATT\_MTU minus 3 bytes of ATT header overhead) to avoid silent data truncation or platfor...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v157/web-bluetooth-bluetoothremotegattserver-maxwritewithoutresponsesize/size-change-event) *(chrome-platform-showcase.com)*
  > Most web applications were forced to hardcode the conservative 20-byte default payload limit (derived from the base 23-byte default ATT\_MTU minus 3 bytes of ATT header overhead) to avoid silent data truncation or platfor...
- [tomodahinata.com](https://tomodahinata.com/blog/web-bluetooth-esp32-ble-chat-app-implementation) *(tomodahinata.com)*
  > Most web applications were forced to hardcode the conservative 20-byte default payload limit (derived from the base 23-byte default ATT\_MTU minus 3 bytes of ATT header overhead) to avoid silent data truncation or platfor...
- [appspot.com](https://cr-status.appspot.com/feature/5138797158334464) *(cr-status.appspot.com)*
  > \*\*EventTarget Requirement:\*\* To support connection-level events, \`BluetoothRemoteGATTServer\` now inherits from \`EventTarget\` (shipped via dependent feature ID \`5138797158334464\`)
- [gendn.dev](https://gendn.dev/v157/web-bluetooth-make-bluetoothremotegattserver-an-eventtarget) *(gendn.dev)*
  > \*\*EventTarget Requirement:\*\* To support connection-level events, \`BluetoothRemoteGATTServer\` now inherits from \`EventTarget\` (shipped via dependent feature ID \`5138797158334464\`) Ships together with the prerequisite IDL ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWri...
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com · 2026-10-09T21:14:08)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > &lt;strong&gt;Not yet scheduled; Intent to Ship gates are in progress&lt;/strong&gt;. See https://chromestatus.com/feature/5177569273053184.
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > &gt; &gt; \*Link to entry on the Chrome ...atus.com/&gt;. &gt; &gt; &gt; this is a &quot;formal&quot; feature, its a formal necessity for proceeding with &gt; https://&lt;strong&gt;chromestatus.com/feature/5177569273053184&lt;/str...
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > Feedback very welcome -- this is my first PR here, so tell me if I got the spec conventions wrong anywhere. Thanks! See https://&lt;strong&gt;github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; -- Sent via github-notify-...

#### 📚 Platform Documentation & References

- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2089849) *(bugzilla.mozilla.org)*
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)*
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com)*
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Helmut Januschka via GitHub on 2026-06-19 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0014.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Demo](https://static.januschka.com/i-40265040)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (35 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5136319775899648-opening-links-in-a-split-tab"></a>
### [Opening links in a split tab](https://chromestatus.com/feature/5136319775899648)

- **Milestone:** Chrome 160 (Origin trial) · first listed in Chrome 158
- **ChromeStatus:** [chromestatus.com/feature/5136319775899648](https://chromestatus.com/feature/5136319775899648) · [chromestatuslite.com/feature/5136319775899648](https://chromestatuslite.com/feature/5136319775899648)
- **Chromium Bug:** [https://crbug.com/570412924](https://crbug.com/570412924)
- **Browser Signals:** Chrome: `Origin trial` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

> **Motivation:** This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 346 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"windowfeatures split tabs chrome intent to experiment"`, `""Opening links in a split tab" chrome"`
- **Analysis:** The 'Opening links in a split tab' feature introduces imperative (\`window.open()\`) and declarative extensions allowing web pages to request side-by-side tab tiling within the browser window. Spearheaded by Chromium and Microsoft Edge contributors, the feature fills a long-standing web platform gap as desktop browsers increasingly offer native split-tab UI. Currently entering an Origin Trial in Chrome 160, the API provides standard navigation control while protecting user privacy by ensuring opened panes cannot observe split dimensions to prevent fingerprinting.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building web applications with document previews, side-by-side comparison, or IDE layouts should test the API via the Chrome 160 Origin Trial or feature flags. Since unsupported browsers gracefully fall back to opening standard full tabs or popups, split-tab requests should be implemented purely as a progressive enhancement.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "window/.open() や windowfeatures="split" （未定！）で、リンクを Split Tab で開けるようにする提案、地味に嬉しいやつだ〜。世は Split Tab。 Intent to Experiment:" (40 points, 1 comments).

#### ⚡ What Happened This Week

- 🔄 **Status Change:** Moved from *In developer trial (Behind a flag)* to *Origin trial*
- 💬 **1 new community discussions** found
- 📰 **13 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [window/.open() や windowfeatures="split" （未定！）で、リンクを Split Tab で開けるようにする提案、地味に嬉しいやつだ〜。世は Split Tab。 Intent to Experiment:](https://twitter.com/sakupi01/status/2125908984137961787) — *Twitter / X by @sakupi01 (40 likes/RTs, 1 replies)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open] 
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open] `venue: Proposal`, `topic: HTML`, `team: DOM`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > As native split-screen and tiled side-by-side tab features (virtual split screen) have become common in modern web browsers (Chrome, Edge, Arc, Vivaldi, Zen), web developers lacked a standardized way to programmatically ...
- [chrome.com](https://developer.chrome.com/blog/split-view-api-extensions) *(developer.chrome.com)*
  > Developers looking to display side-by-side content were forced to use fragile workarounds like custom \`&lt;iframe&gt;\` embeddings, CSS split panes, or browser extension side panels \*\*"Enhance multitasking extensions with the n...
- [stackoverflow.com](https://stackoverflow.com/questions/79925876/is-there-a-javascript-api-to-trigger-the-browser-native-split-screen-feature) *(stackoverflow.com)*
  > Developers looking to display side-by-side content were forced to use fragile workarounds like custom \`&lt;iframe&gt;\` embeddings, CSS split panes, or browser extension side panels \*\*Key Takeaway:\*\* Spearheaded by Chromium eng...
- [januschka.com](https://www.januschka.com/chromium-split-view-links.html) *(januschka.com)*
  > \*\*"Ctrl+Alt+Click: Opening Links in Split View" by Helmut Januschka\*\* \*\*Key Takeaway:\*\* An engineering deep dive into how Chromium implemented native split navigation under the hood
- [substack.com](https://mikecaulfield.substack.com/p/using-open-link-in-right-view-in) *(mikecaulfield.substack.com)*
  > \*\*"Using 'Open Link in Right View' in Chrome" by Mike Caulfield\*\* \*\*Key Takeaway:\*\* An ecosystem reaction exploring the user experience philosophy of split-tab browsing
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 ...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact ema...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact email...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/741) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [github.com](https://github.com/w3ctag/design-reviews/issues/1309) *(github.com)*
- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Opening links in a split tab Demo](https://mfreed7.github.io/split-tabs/test/demo.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 2 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

---

<a id="6325545693478912-prompt-api-sampling-mode"></a>
### [Prompt API Sampling Mode](https://chromestatus.com/feature/6325545693478912)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6325545693478912](https://chromestatus.com/feature/6325545693478912) · [chromestatuslite.com/feature/6325545693478912](https://chromestatuslite.com/feature/6325545693478912)
- **Specification:** [https://webmachinelearning.github.io/prompt-api](https://webmachinelearning.github.io/prompt-api)
- **Chromium Bug:** [https://issues.chromium.org/573612811](https://issues.chromium.org/573612811)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Negative` · Safari: `Oppose`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/languagemodel) (Chrome: `148`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 2 other ChromeStatus features*

#### 📝 Overview

Allows developers to configure language model output variety and creativity in the Prompt API using high-level samplingMode presets. Instead of exposing raw numerical parameters like topK and temperature that vary unpredictably across models, developers can choose semantic presets ranging from "most-predictable" for deterministic extraction to "most-creative" for open-ended brainstorming. The browser maps these presets to optimal sampling hyperparameters for the underlying model, providing developers with reliable response tuning while preserving cross-browser interoperability.  enum LanguageModelSamplingMode {   "most-predictable",      // For strict consistency/factual extraction   "predictable",           // For highly focused outputs   "slightly-predictable",  // For moderately focused, consistent outputs   "balanced",              // The default state for standard prompting   "slightly-creative",     // For moderately varied, expressive outputs   "creative",              // For tasks favoring variety over strict facts   "most-creative"          // For maximum token diversity and brainstorming };  This feature is an enhancement of the Prompt API (https://chromestatus.com/feature/5134603979063296).

> **Motivation:** Web developers using the Prompt API often need to steer response variance to match their task, such as deterministic decoding for structured data extraction, classification, and tool calling, or higher output diversity for open-ended drafting and brainstorming. Raw numerical hyperparameters (\`temperature\` and \`topK\`) were excluded from the initial ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 330 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Prompt API Sampling Mode ships enabled by default in Chrome 160, replacing model-specific scalar parameters (\`temperature\` and \`topK\`) with seven semantic presets ranging from \`"most-predictable"\` to \`"most-creative"\` in accordance with W3C TAG guidance. While Chromium continues to advance on-device Web AI capabilities, Mozilla and WebKit maintain negative and opposing positions on the parent Prompt API over cross-engine interoperability, portability, and privacy concerns.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building on-device AI features should use \`samplingMode\` as a progressive enhancement, verifying \`LanguageModel\` support before session creation and maintaining server-side LLM fallbacks for unsupported engines. Use \`"most-predictable"\` or \`"predictable"\` for structured JSON output or entity classification, while avoiding legacy model-specific \`temperature\` or \`topK\` properties.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."
- Standards Activity (Mozilla): Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **25 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [ML Prompt API](https://github.com/WebKit/standards-positions/issues/495) [closed] `position: oppose`, `topic: artificial intelligence (AI)`, `concerns: interoperability`, `concerns: privacy`, `topic: web apis`, `venue: WICG`, `concerns: portability`, `from: Google`
  > *Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."*
- **Mozilla:** [Prompt API](https://github.com/mozilla/standards-positions/issues/1213) [closed] `venue: W3C CG`, `position: negative`, `concerns: interoperability`, `topic: API`
  > *Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."*
- **W3C TAG:** [Other Spec Review: Prompt API Sampling Mode](https://github.com/w3ctag/design-reviews/issues/1308) [open] `Progress: untriaged`, `Review type: later review`, `Meeting: Atlantic`
  > *Latest discussion from @isaacahouma: "Hi @toreini and @jyasskin, thanks for picking up this review!  Quick timeline note: we are targeting Chrome M160, which branches on Monday, November 3..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5134603979063296) *(chromestatus.com)*
  > The \*\*Prompt API Sampling Mode\*\* is an enhancement to the Web Platform’s built-in AI Prompt API
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/VPTW2uuRKx4) *(groups.google.com)*
  > The \*\*Prompt API Sampling Mode\*\* is an enhancement to the Web Platform’s built-in AI Prompt API Instead of requiring web developers to manually calibrate raw, model-specific numerical parameters such as \`temperature\`, \`t...
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > Instead of requiring web developers to manually calibrate raw, model-specific numerical parameters such as \`temperature\`, \`topK\`, or \`topP\` (which behave unpredictably when moving across different AI model architectures ...
- [web-ai-sdk.dev](https://web-ai-sdk.dev/docs/guides/prompt) *(web-ai-sdk.dev)*
  > Developers pass a \`samplingMode\` parameter to \`LanguageModel.create()\` or \`LanguageModel.availability()\` using seven standard enum values \*\*\`web-ai-sdk\` (Open Source SDK Wrapper)\*\*
- [thinktecture.com](https://labs.thinktecture.com/local-small-language-models-in-the-browser-a-first-glance-at-chromes-built-in-ai-and-prompt-api-with-gemini-nano) *(labs.thinktecture.com)*
  > \| \*\*Data Extraction & Form Filling\*\* \| \`"most-predictable"\` \| Guarantees deterministic greedy decoding with minimal variance, crucial when extracting entities or generating JSON schemas
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...

#### 🔗 Inbound Citations & Reverse Links

- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 ...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Cont...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via b...

#### 📚 Platform Documentation & References

- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*
- [Update spec algorithms to include samplingMode by isaacahouma · Pull Request #218 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/218) *(github.com)*
- [Other Spec Review: Prompt API Sampling Mode · Issue #1308 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1308) *(github.com)*
- [GitHub - webmachinelearning/prompt-api: 💬 A proposal for a web API for prompting browser-provided language models · GitHub](https://github.com/webmachinelearning/prompt-api?tab=readme-ov-file) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Prompt API Sampling Mode Demo](https://isaacahouma.github.io/prompt-api-sampling-presets)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `languagemodel` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagemodel) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 2 other ChromeStatus features*

- **Chrome usage:** 0.000002% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/420))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/1213)) · concerns: `interoperability`
- **WebKit:** oppose ([standards position](https://github.com/WebKit/standards-positions/issues/495)) · concerns: `interoperability`, `privacy`, `portability`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (6 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "languagemodel", shared with 2 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagemodel": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 11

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 325 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebAuthn uiMode passive ambient"`, `"Web Authentication Conditional UI Passive Mode"`, `"mozilla standards positions Web Authentication Conditional UI without Autofill"`
- **Analysis:** Web Authentication Conditional UI Passive Mode (also known as Ambient Mode or Conditional UI without Autofill) enables web pages lacking sign-in forms to surface unobtrusive passkey suggestions when matching credentials exist. Spearheaded by Chromium with an Origin Trial starting in Chrome 159, the feature extends WebAuthn to streamline opportunistic user authentication across general content pages. Other browser vendors are evaluating the underlying W3C specification proposal (PR #2485) as standards consensus develops.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should experiment with Passive Mode (\`uiMode: 'passive'\`) within the Chrome Origin Trial or behind runtime flags, using feature detection via \`PublicKeyCredential.getClientCapabilities()\`. Production applications must retain form-based passkey autofill (\`mediation: 'conditional'\`) and explicit sign-in buttons as baseline fallbacks while multi-engine support evolves.
- In active Origin Trial in Chrome 159. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **15 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebAuthn Conditional UI without autofill](https://github.com/WebKit/standards-positions/issues/729) [open] 
- **Mozilla:** [Web Authentication: Conditional UI without Autofill](https://github.com/mozilla/standards-positions/issues/1475) [open] `venue: W3C`, `topic: API`
  > *Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."*

#### 📰 Ecosystem Blogs & Articles

- [Web Authentication Conditional UI Passive Mode — Chrome 159 — gendn](https://gendn.dev/v159/web-authentication-conditional-ui-passive-mode) *(gendn.dev)*
  > Web Authentication Conditional UI Passive Mode — Chrome 159 — gendn &larr; Chrome 159 reference &middot; All APIs v159 &middot; webauthn &middot; origin trial Web Authentication Conditional UI Passive Mode Conditional UI...
- [Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase](https://chrome-platform-showcase.com/v157/web-authentication-conditional-ui-passive-mode) *(chrome-platform-showcase.com)*
  > Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase 'passive' is accepted even with the flag off). - runtime\_enabled\_features.json5: WebAuthenticationAmbient, status "experimental", ori...
- [Passive sign-in prompt — Web Authentication Conditional UI Passive Mode — Chrome 157](https://chrome-platform-showcase.com/v157/web-authentication-conditional-ui-passive-mode/passive-sign-in-prompt) *(chrome-platform-showcase.com)*
  > Passive sign-in prompt — Web Authentication Conditional UI Passive Mode — Chrome 157 v157 · webauthn · canonical Passive sign-in prompt The canonical call: mediation: 'conditional' plus the new uiMode: 'passive' , fired ...
- [safeguard.sh](https://safeguard.sh/resources/blog/passkey-autofill-conditional-ui-how-it-works-for-developers) *(safeguard.sh)*
  > \*\*Difference from Standard Conditional UI (Autofill):\*\* Traditional WebAuthn Conditional UI relies on form autofill, requiring a login \`&lt;input&gt;\` tag with \`autocomplete="username webauthn"\` Guidance highlights best practi...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*Key Context:\*\* Documented under PR \`#2485\` and Issue \`#2144\` (\*"Allow Conditional Mediation without autofill" / "Explainer: WebAuthn Ambient Signin UI"\*)
- [web.dev](https://web.dev/articles/webauthn-client-capabilities) *(web.dev)*
  > \*\*Key Context:\*\* Articles such as \*"Simpler WebAuthn feature detection"\* and \*"Passkeys Orientation"\* \*\*Summary:\*\* Web developer documentation highlights the shift from modal passkey prompts to conditional/ambient flows

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor ...
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com · 2026-10-27T21:29:04)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/webauthn/pull/2485`)*
  > I&#x27;ve put up https://&lt;strong&gt;github.com/w3c/webauthn/pull/2485&lt;/strong&gt; with this proposal.

#### 📚 Platform Documentation & References

- [Explainer: WebAuthn Ambient Signin UI · w3c/webauthn Wiki · GitHub](https://github.com/w3c/webauthn/wiki/Explainer:-WebAuthn-Ambient-Signin-UI) *(github.com)*
- [w3.org](https://lists.w3.org/Archives/Public/public-webauthn/2026Nov/0056.html) *(lists.w3.org)*
- [webauthn/explainers/conditional-ui.md at main · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/blob/main/explainers/conditional-ui.md) *(github.com)*
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com)*
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [Web Authentication Conditional UI Passive Mode Demo](https://kenrb.github.io/test/ambient/index.html)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webauthn` on [wpt.fyi](https://wpt.fyi/results?q=feature:webauthn) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 68% · Safari 26%; experimental: Chrome 100% · Edge 100% · Firefox 62% · Safari 30%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webauthn`](https://webstatus.dev/features/webauthn), shared with 19 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/163))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (17 found, 11 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webauthn", shared with 19 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webauthn": Chrome 100% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 7 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="5177732519559168-rtp-header-extension-encryption"></a>
### [RTP Header Extension Encryption](https://chromestatus.com/feature/5177732519559168)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5177732519559168](https://chromestatus.com/feature/5177732519559168) · [chromestatuslite.com/feature/5177732519559168](https://chromestatuslite.com/feature/5177732519559168)
- **Specification:** [https://w3c.github.io/webrtc-extensions/#rtp-header-extension-encryption](https://w3c.github.io/webrtc-extensions/#rtp-header-extension-encryption)
- **Chromium Bug:** [https://issues.chromium.org/issues/455813732](https://issues.chromium.org/issues/455813732)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 66 other ChromeStatus features*

#### 📝 Overview

Allows using SRTP encryption to cover RTP header extensions and contributing source (CSRC) identifiers.

> **Motivation:** This provides an implementation of RFC 9335 which extends the encryption used by WebRTC to some fields that were so far transmitted in plain over the network.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 320 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebKit standards position RTP Header Extension Encryption Cryptex"`, `"RTP Header Extension Encryption WebRTC RFC 9335 Cryptex Chrome Firefox Safari"`
- **Analysis:** RTP Header Extension Encryption (Cryptex / RFC 9335) extends SRTP encryption to protect sensitive WebRTC packet metadata—such as audio levels and CSRC identifiers—via the \`RTCConfiguration.rtpHeaderEncryptionPolicy\` API surface. Chromium has enabled the feature by default starting in Chrome 160, while Mozilla and WebKit Working Group representatives have participated in refining the spec despite their formal browser positions remaining open. The real-time communications ecosystem views this as an essential security milestone to eliminate traffic analysis and metadata leaks over public networks.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should feature-detect \`rtpHeaderEncryptionPolicy\` in \`RTCConfiguration\` and set it to \`"negotiate"\` (or rely on the default) to enable encrypted RTP headers whenever supported without breaking uncapable endpoints. Media server engineers should update signaling logic and media parsers to support RFC 9335 \`a=cryptex\` SDP attributes.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fippo: "now with changes from https://github.com/w3c/webrtc-extensions/pull/256..."
- Standards Activity (Mozilla): Latest discussion from @fippo: "bump. We had changes merged in https://github.com/w3c/webrtc-extensions/pull/256  I would recommend you wait though and \*maybe\* you can ship without \`..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **21 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebRTC: RTP Header Extension Encryption](https://github.com/WebKit/standards-positions/issues/671) [open] 
  > *Latest discussion from @fippo: "now with changes from https://github.com/w3c/webrtc-extensions/pull/256..."*
- **Mozilla:** [WebRTC: RTP Header Extension Encryption](https://github.com/mozilla/standards-positions/issues/1413) [open] `topic: API`, `team: Media`
  > *Latest discussion from @fippo: "bump. We had changes merged in https://github.com/w3c/webrtc-extensions/pull/256  I would recommend you wait though and \*maybe\* you can ship without \`..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1648467: Support RTP header extension encryption](https://bugzilla.mozilla.org/show_bug.cgi?id=1648467) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5177732519559168?gate=6146552587485184) *(chromestatus.com)*
  > \*\*RTP Header Extension Encryption\*\* (often referred to in the WebRTC ecosystem as \*\*Cryptex\*\*, standardizing \[RFC 9335\](https://www.rfc-editor.org/info/rfc9335)) is an enhancement to WebRTC security This feature extends ...
- [cryptex: encrypting RTP header extensions, RFC 9335](https://bloggeek.me/webrtcglossary/cryptex) *(bloggeek.me)*
  > \*\*RTP Header Extension Encryption\*\* (often referred to in the WebRTC ecosystem as \*\*Cryptex\*\*, standardizing \[RFC 9335\](https://www.rfc-editor.org/info/rfc9335)) is an enhancement to WebRTC security While traditional Sec...
- [rfc-editor.org](https://www.rfc-editor.org/info/rfc9335) *(rfc-editor.org)*
  > While traditional Secure Real-time Transport Protocol (SRTP) encrypts media payloads, key metadata—such as RTP header extensions (e.g., audio levels, playout delay, video orientation) and Contributing Source (CSRC) ident...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/CADxkKiJELCpbqjibB2ovBfrZ6nfgXrBRXm9F2JRcJ3qF3sd88w%40mail.gmail.com) *(groups.google.com)*
  > \*\*Overview\*\*: The Chromium team posted an official Intent to Ship for RTP Header Extension Encryption across desktop, Android, and Webview platforms Exposes an API control surface via \`RTCConfiguration.rtpHeaderEncryptio...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/rtp-header-extension-encryption) *(chrome-platform-showcase.com)*
  > Exposes an API control surface via \`RTCConfiguration.rtpHeaderEncryptionPolicy\`, accepting policies such as \`"negotiate"\`, \`"require"\`, or \`"disable"\` Signals support over SDP using the \`a=cryptex\` attribute
- [korea.ac.kr](https://pure.korea.ac.kr/en/publications/fingerprinting-rtc-applications-via-rtp-header-extensions) *(pure.korea.ac.kr)*
  > Without Cryptex, network eavesdroppers or middleboxes can monitor plaintext header extensions to perform traffic analysis—such as identifying when a user is speaking (via \`ssrc-audio-level\`) or fingerprinting the client ...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18044.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Daniel Bratell Wed, 18 Nov 2026 08:43:56 -0800 Possibl...
- [\[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18013.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Thu, 12 Nov 2026 09:28:40 -0800...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18048.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Wed, 18 Nov 2026 10:03:...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon,...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18063.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Sun, 22 Nov 2026 23:01:...

#### 📚 Platform Documentation & References

- [RTP Header Extension Encryption · Issue #47 · w3c/webrtc-extensions · GitHub](https://github.com/w3c/webrtc-extensions/issues/47) *(github.com)*
- [\[webrtc-extensions\] RTP Header Extension Encryption (#47) from Bernard Aboba via GitHub on 2020-07-30 (public-webrtc@w3.org from July 2020)](https://lists.w3.org/Archives/Public/public-webrtc/2020Jul/0052.html) *(lists.w3.org)*
- [WebRTC: RTP Header Extension Encryption · Issue #1413 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1413) *(github.com)*
- [Added support for Cryptex (RFC 9335) by sirzooro · Pull Request #3357 · pion/webrtc · GitHub](https://github.com/pion/webrtc/pull/3357) *(github.com)*
- [Arbitrary RTP Header Extensions · Issue #12 · w3c/webrtc-rtptransport · GitHub](https://github.com/w3c/webrtc-rtptransport/issues/12) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.2% · Firefox 84.6% · Safari 71.5%; experimental: Chrome 73.5% · Edge 73.5% · Firefox 88.8% · Safari 74.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 11 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 66 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 71.2% passing (stable))* · `Sources cited by the AI synthesis` (3 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

---

<a id="4787972240179200-svg-path-data-api"></a>
### [SVG Path Data API](https://chromestatus.com/feature/4787972240179200)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4787972240179200](https://chromestatus.com/feature/4787972240179200) · [chromestatuslite.com/feature/4787972240179200](https://chromestatuslite.com/feature/4787972240179200)
- **Specification:** [https://w3c.github.io/svgwg/specs/paths/#InterfaceSVGPathData](https://w3c.github.io/svgwg/specs/paths/#InterfaceSVGPathData)
- **Chromium Bug:** [https://issues.chromium.org/issues/40441025](https://issues.chromium.org/issues/40441025)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Shipped/Shipping` · Safari: `No signal`

#### 📝 Overview

Adds structured JavaScript access to SVG path data through three methods on SVGPathElement: getPathData() reads the path as an array of {type, values} objects containing each segment's command and numeric parameters. setPathData() updates the path from such an array, getPathSegmentAtLength() returns the segment at a specified distance along the path. These methods let developers inspect, edit, and construct paths without manually parsing or serializing the d attribute.  The optional getPathData({normalize: true}) setting simplifies path data to absolute move, line, cubic Bézier, and close commands (M, L, C, and Z). All three APIs operate on the base value of the d attribute, not CSS-computed or animated values.

> **Motivation:** In Chromium, inspecting or modifying individual SVG path segments requires parsing and serializing the d attribute string, often using third-party libraries. This makes tasks such as path animation, hit-testing, and programmatic path construction unnecessarily complex and error-prone.  The previous SVGPathSegList API was removed in Chromium 48 beca...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 310 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The SVG Path Data API restores structured JavaScript access to SVG path data via getPathData(), setPathData(), and getPathSegmentAtLength(), resolving a decade-long pain point caused by manual string parsing of the d attribute. Following Firefox's shipping in version 137, Chromium has enabled the API by default in Chrome 160 using a modern, POJO-friendly dictionary approach rather than live mutation wrappers. While WebKit discussions remain open, engine momentum is moving swiftly toward universal baseline support for programmatic SVG geometry.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building interactive SVG tools or complex graphics should feature-detect 'getPathData' in SVGPathElement.prototype and progressively enhance their application. For unsupported engines like Safari, teams can safely use established open-source path data polyfills until WebKit completes implementation.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @shallawa: "Did not we remove \`SVGPathSegList\` from \`SVGPathElement\` in https://commits.webkit.org/318760@main? Are we putting it back but with a different name a..."
- Standards Activity (W3C TAG): Latest discussion from @SteveBeckerMSFT: "Thanks for the review.  I created \[an issue\](https://github.com/w3c/svgwg/issues/1218) to discuss with the SVG working group.    The new function, get..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **21 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength()](https://github.com/WebKit/standards-positions/issues/731) [open] 
  > *Latest discussion from @shallawa: "Did not we remove \`SVGPathSegList\` from \`SVGPathElement\` in https://commits.webkit.org/318760@main? Are we putting it back but with a different name a..."*
- **W3C TAG:** [Other Spec Review: SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength()](https://github.com/w3ctag/design-reviews/issues/1292) [open] `Progress: untriaged`, `Review type: later review`
  > *Latest discussion from @SteveBeckerMSFT: "Thanks for the review.  I created \[an issue\](https://github.com/w3c/svgwg/issues/1218) to discuss with the SVG working group.    The new function, get..."*

#### 📰 Ecosystem Blogs & Articles

- [SVG Path Data API](https://chromestatus.com/feature/4787972240179200?gate=6208960626556928) *(chromestatus.com)*
  > The \*\*SVG Path Data API\*\* provides native, structured JavaScript methods to inspect, manipulate, and construct SVG paths without needing string parsing or regular expressions to read or edit the \`d\` attribute \*\*\`getPathD...
- [chromium.org](https://issues.chromium.org/40441025) *(issues.chromium.org)*
  > \*\*Key Decision (POJO Compatibility)\*\*: A major focus in the technical explainers was ensuring \`setPathData()\` accepts Plain Old JavaScript Objects (POJOs) matching \`{ type, values }\`, rather than requiring strict instanc...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17854.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API Stephen Chenney Mon, 26 Oct 2026 15:54:48 -0700 On Wed, Oct 21, 2026 at 12:43 PM C...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17900.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API 'Steve Becker' via blink-dev Thu, 29 Oct 2026 05:28:41 -0700 &gt; Out of curiosity, h...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17945.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API Chris Harrelson Thu, 05 Nov 2026 11:26:11 -0800 Ok. Please update this thread once...
- [\[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17834.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG Path Data API Chromestatus Wed, 21 Oct 2026 09:43:31 -0700 Contact emails \[email&#160;protected\] , \[emai...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17854.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4787972240179200`)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API Stephen Chenney Mon, 26 Oct 2026 15:54:48 -0700 On Wed, Oct 21, 2026 at 12:43 PM C...
- [SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength() · Issue #4556 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4556) *(github.com · 2026-10-19T21:30:57)* *(Cites: `https://chromestatus.com/feature/4787972240179200`)*
  > SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength() · Issue #4556 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You sig...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17900.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4787972240179200`)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API 'Steve Becker' via blink-dev Thu, 29 Oct 2026 05:28:41 -0700 &gt; Out of curiosity, h...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17945.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4787972240179200`)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API Chris Harrelson Thu, 05 Nov 2026 11:26:11 -0800 Ok. Please update this thread once...
- [\[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17834.html) *(mail-archive.com)* *(Cites: `https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SVG/SVGPathDataAPI/explainer.md`)*
  > \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG Path Data API Chromestatus Wed, 21 Oct 2026 09:43:31 -0700 Contact emails \[email&#160;protected\] , \[emai...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SVGPathElement/setPathData) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SVGPathElement/getPathData) *(developer.mozilla.org)*
- [SVG Path Data API · Issue #2124 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/2124) *(github.com)*
- [SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength() · Issue #4556 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4556) *(github.com)*
- [Other Spec Review: SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength() · Issue #1292 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1292) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 25 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (2 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 3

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 290 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chrome 160 refactors Chromium's underlying XML MIME classification helper to align fully with the WHATWG MIME Sniffing Standard. By recognizing any valid MIME type ending in \`+xml\` regardless of its top-level category (e.g., \`text/example+xml\`), Chrome now minimizes these non-SVG XML responses to \`application/xml\` in \`PerformanceResourceTiming.contentType\`. This update resolves subtle cross-browser interoperability gaps across Resource Timing and Fetch specification handovers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should review client-side monitoring and telemetry code inspecting \`PerformanceResourceTiming.contentType\` to ensure logic accounts for \`application/xml\` on generic \`+xml\` resources. Enterprise administrators should also test custom \`+xml\` mime-type endpoints behind flag configurations like \`--enable-features=SpecCompliantXmlMimeTypes\` to confirm navigation safety checks perform as intended.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **24 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed] `position: support`, `topic: performance`, `concerns: privacy`, `venue: WHATWG Fetch Workstream`, `from: Google`
  > *Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."*
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed] `position: positive`
  > *Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > Chrome updated its XML MIME type detection to achieve full specification compliance with the \[WHATWG MIME Sniffing Standard\](https://mimesniff.spec.whatwg.org/#xml-mime-type) Under the updated behavior, Chromium recogniz...
- [gendn.dev](https://gendn.dev/v160/spec-compliant-xml-mime-type-detection) *(gendn.dev)*
  > Initial intents and implementations began around Chrome 158 and shipped by default in \*\*Chrome / Edge 160\*\* \*\*Summary:\*\* The official entry and \*Intent to Prototype / Ship\* published by Google Chromium engineers details ...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a922400.e8a51b51.6abb3.033c.GAE%40google.com) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Google Groups (\`blink-dev\`)\* The change resolves subtle cross-browser interoperability discrepancies when reading resource timings via \`PerformanceResourceTiming\`
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection/custom-subtype) *(chrome-platform-showcase.com)*
  > \*\*Test Local Builds:\*\* Testing can be performed behind the runtime flag \`--enable-features=SpecCompliantXmlMimeTypes\` or via \`chrome://flags\` on pre-160 builds
- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57...
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57...
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: https://&lt;strong&gt;chromestatus.com/feature/5092584283308032&lt;/strong&gt;
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com · 2026-09-26T04:31:52)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or ...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mozilla/standards-positions/issues/705) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/88) *(github.com)*
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)*
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (61 found across 11 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 8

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 285 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Canvas2D tone mapping HTML PR 11734"`, `"HDR canvas tone mapping WebGL WebGPU CanvasRenderingContext2DSettings"`
- **Analysis:** Canvas2D tone mapping unifies HDR display controls across 2D canvas, WebGL, and WebGPU by adding the \`toneMapping\` setting (\`'standard'\` vs \`'extended'\`) to \`CanvasRenderingContext2DSettings\`. Formally merged into the WHATWG HTML Living Standard via PR #11734, the API is enabled by default in Chrome 160. Engine consensus is solid, with WebKit supporting the unified architecture and Gecko actively tracking implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams handling wide-gamut or floating-point canvas content should adopt progressive enhancement by passing \`{ toneMapping: { mode: 'extended' } }\` on context creation. Feature-detect support via \`getContextAttributes().toneMapping\` while relying on standard SDR fallback in legacy browsers.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **27 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open] 

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2091636: Add tone mapping to canvas](https://bugzilla.mozilla.org/show_bug.cgi?id=2091636) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [critique — v160/canvas2d-tone-mapping](http://gendn.dev/v160/canvas2d-tone-mapping/critique) *(gendn.dev)*
  > critique — v160/canvas2d-tone-mapping Skip to main content gd gendn &larr; v160/canvas2d-tone-mapping &middot; conformance critique · rev 1 v160/canvas2d-tone-mapping Implementation-sufficient Chrome 160 reference for Ca...
- [It's always been you, Canvas2D  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/canvas2d) *(developer.chrome.com)*
  > \*\*Key Insights:\*\* The article highlights that while WebGPU previously received tone mapping controls, Canvas2D (which powers ~98% of all web canvases) lacked native parameters for handling floating-point and wide-gamut p...
- [google.com](https://issuetracker.google.com/issues/590212663) *(issuetracker.google.com)*
  > \*\*Headroom Semantics:\*\* Details how \`mode: 'standard'\` enforces an HDR headroom of 0 (clamped to sRGB/Display-P3 SDR boundaries), whereas \`mode: 'extended'\` grants access to Apple EDR or OS-level HDR headroom \*\*Browser V...
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=272702) *(bugs.webkit.org)*
  > \*\*TestUFO & Motion Benchmarking (Mark Rejhon):\*\* Developers behind tools like \*TestUFO 2.0\* highlighted the necessity of unified Canvas2D/WebGPU tone mapping for cross-browser testing of Wide Color Gamut (WCG) and HDR di...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content&lt;/strong&gt;, unif...
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > This feature adds a minor improvement, ... pseudo element from CSS. ... &lt;strong&gt;Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extende...

#### 🔗 Inbound Citations & Reverse Links

- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2025-10-06 (public-html@w3.org from October 2025)](https://lists.w3.org/Archives/Public/public-html//2025Oct/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > topic: aborting\] - #1365 ... - \[Not for review yet\] Add CanvasToneMapping to CanvasSettings (by ccameron-chromium) https://&lt;strong&gt;github.com/whatwg/html/pull/11734&lt;/strong&gt; - \[focusgroup\] Early Draft to add the focusgro...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-16 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > amr) https://github.com/whatwg...tml/pull/12960 - #12922 Validate integrity metadata in module map (1 by hiroshige-g) https://github.com/whatwg/html/pull/12922 - #11734 &lt;strong&gt;Add tone mapping to canvas&lt;/strong&gt; (1 by c...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-12 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > - #12585 Introduce HTML &lt;Poster&gt; ... - #12000 Introduce scopedcustomelementregistry global attribute (2 by ja-y-son) https://github.com/whatwg/html/pull/12000 - #11734 &lt;strong&gt;Add CanvasToneMapping to CanvasSetting...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > oss-origin NavigateEvent sourceElement ... #12000 Introduce scopedcustomelementregistry global attribute (2 by jakearchibald) https://github.com/whatwg/html/pull/12000 - #11734 &lt;strong&gt;Add CanvasToneMapping to CanvasSett...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-19 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > ata in module map (1 by camillelamy) ... \`targetSnapshotParams\` to evaluate a \`javascript:\` URL (1 by AtkinsSJ) https://github.com/whatwg/html/pull/12303 \[topic: javascript: URLs\] - #11734 Add CanvasToneMapping to Canvas...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/GPUCanvasContext/configure) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/11424) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) *(developer.mozilla.org)*
- [github.com](https://github.com/gpuweb/gpuweb/issues/4828) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2025-10-06 (public-html@w3.org from October 2025)](https://lists.w3.org/Archives/Public/public-html//2025Oct/0000.html) *(lists.w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 75.9%; experimental: Chrome 62.1% · Edge 69% · Firefox 13.8% · Safari 75.9%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (47 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-2d-color-management": Chrome 58.6% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 220 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebKit standards positions CSSPseudoElement selectorText"`, `"CSSPseudoElement selectorText"`, `"mozilla standards positions CSSPseudoElement selectorText"`
- **Analysis:** The \`CSSPseudoElement.selectorText\` property enhances the JavaScript \`CSSPseudoElement\` API by returning full CSS selector strings, including parameters for elements like \`::view-transition-group(name)\`. Google Blink is championing the feature and enabling it by default in Chrome 160 to solve pseudo-element disambiguation during animations and transitions. However, cross-browser consensus is still evolving as standard position discussions in WebKit and Mozilla remain open.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should adopt \`CSSPseudoElement.selectorText\` using progressive enhancement and feature detection. When target environments include non-Chromium engines, codebases should gracefully fall back to checking \`CSSPseudoElement.type\` or custom parsing routines until cross-engine support expands.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **17 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open] 
  > *Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."*
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open] 

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5071155760332800?gate=4992563462406144) *(chromestatus.com)*
  > The \`CSSPseudoElement.selectorText\` property is a minor enhancement to the \`CSSPseudoElement\` JavaScript API While the \`CSSPseudoElement\` interface allows JavaScript to inspect and interact with pseudo-elements, the exis...
- [appspot.com](https://img32-dot-cr-status.appspot.com/feature/5071155760332800) *(img32-dot-cr-status.appspot.com)*
  > \*\*Feature Champion:\*\* Championed by Google Blink developer \`vmpstr@google.com\`
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact ema...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fa...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact ema...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fa...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question...

#### 📚 Platform Documentation & References

- [CSSPseudoElement - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement) *(developer.mozilla.org)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #744 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/744) *(github.com)*
- [github.com](https://github.com/mdn/mdn/issues) *(github.com)*
- [Document CSSPseudoElement.selectorText · Issue #895 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/895) *(github.com)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 160 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** This feature grants transient user activation to an installed PWA's existing window when a launch is delivered via the \`focus-existing\` client mode of the Web App Launch Handler API. Introduced in Chrome 160, it resolves a major developer limitation where \`launchQueue\` consumers were unable to invoke activation-gated APIs like \`window.open()\` or \`requestFullscreen()\`. While Chromium continues to enhance its desktop PWA capabilities, the feature remains exclusive to Chromium as non-Chromium engines have not adopted the underlying Launch Handler spec.

**Key Recommendations & Takeaways:**
- Actionable Advice: PWA development teams utilizing \`launch\_handler: { "client\_mode": "focus-existing" }\` should leverage this capability progressively to call activation-gated APIs when handling incoming launch parameters. For non-Chromium environments lacking Launch Handler support, teams must maintain fallback single-window navigation patterns or UI prompts.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **15 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery) *(chrome-platform-showcase.com)*
  > \*\*WebAppLaunch: user activation on focus-existing launch delivery\*\* addresses a key limitation in Progressive Web App (PWA) launch handling Because the consumer script ran without user activation, developers could not in...
- [Launch Handler API  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/launch-handler) *(developer.chrome.com)*
  > When a PWA configures its Web App Manifest with \`"launch\_handler": { "client\_mode": "focus-existing" }\`, any incoming launch (triggered by a file open, protocol link, OS shortcut, or share action) routes to the PWA’s alr...
- [netlify.app](https://mdn2.netlify.app/en-us/docs/glossary/transient_activation) *(mdn2.netlify.app)*
  > \*\*Source:\*\* \*MDN Web Docs (Transient Activation & Launch Handler API)\* \*\*Key Takeaway:\*\* MDN documentation frames transient activation as a critical security window mechanism designed to prevent malicious background popu...
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the launch\_handler &quot;focus-existing&quot; client mode&lt;/strong&gt;. Today the launchQueue...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Glossary/Transient_activation) *(developer.mozilla.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*

#### 🌐 Web-features Group Context

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 12 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "app-launch-handler", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "app-launch-handler" has no test results)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 150 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium 159 refines the Service Worker Static Routing API by rejecting deduplicated fetch(event.request) promises with an explicit TypeError message when raced network requests are cancelled prior to settlement. This operational update brings parity with Service Worker Navigation Preload (event.preloadResponse), enabling PWA developers to cleanly distinguish expected race cancellations—such as offline fallback timer resolutions—from genuine network outages. Because error message text is implementation-defined rather than normatively specified, this feature acts as an ecosystem quality-of-life refinement for Chromium-based browsers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Application teams using 'race-network-and-fetch-handler' static routes should update telemetry and error-boundary logic to filter out the new cancellation TypeError message in client monitoring. Web developers should treat message string detection strictly as an enhancement for error reporting rather than using string matching for core application control flow.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img32-dot-cr-status.appspot.com/feature/5124748525830144) *(img32-dot-cr-status.appspot.com)*
  > The Web Platform feature \*\*"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests"\*\* is a targeted web compatibility refinement to the Service Worker Stati...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v159/serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-netwo) *(chrome-platform-showcase.com)*
  > \*\*Overview:\*\* Technical showcases and developer guides (such as Chrome Platform Showcase interactive concept demos) break down how this error message behaves under different request shapes \*\*Fallback-Timer Race Scenario:...
- [gendn.dev](https://gendn.dev/v159/serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-netwo/critique) *(gendn.dev)*
  > \*\*Developer Impact:\*\* Documentation on MDN and PWA developer portals emphasizes that while \`TypeError.message\` content can be browser engine-specific, adopting explicit error strings across Chromium-based browsers gives ...
- [openpwa.net](https://openpwa.net/reference/service-worker/static-routing) *(openpwa.net)*
  > \*\*Developer Impact:\*\* Documentation on MDN and PWA developer portals emphasizes that while \`TypeError.message\` content can be browser engine-specific, adopting explicit error strings across Chromium-based browsers gives ...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 📚 Platform Documentation & References

- [w3.org](https://lists.w3.org/Archives/Public/public-webapps-github/2026Nov/0311.html) *(lists.w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (47 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "service-workers-static-routes" has no test results)*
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
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`SharedWorkerConnectEventEmptyStringData\` feature aligns Chromium with the WHATWG HTML Standard by initializing the \`SharedWorker\` \`connect\` event's \`data\` property to an empty string (\`""\`) rather than \`null\`. Enabled by default in Chrome 160, this change resolves a long-standing cross-browser discrepancy, bringing Chrome into full parity with Firefox and Safari. Because standard \`SharedWorker\` implementations rely on \`event.ports\` rather than reading payload data from the \`connect\` event, the overall ecosystem risk is minimal.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should review unit tests that inspect or fake \`SharedWorker\` \`connect\` events to update legacy assertions from \`null\` to \`""\`. Teams can also test legacy behavior toggles in Chrome using runtime flags (\`--disable-blink-features=SharedWorkerConnectEventEmptyStringData\`) if unexpected test regressions occur.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **13 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/connection-hub) *(chrome-platform-showcase.com)*
  > This change aligns Chrome's implementation with the WHATWG HTML Standard, matching existing behavior in Firefox and WebKit (Safari) \*\*Kill-switch/Testing Flag:\*\* Developers can temporarily revert to legacy behavior durin...
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > This change aligns Chrome's implementation with the WHATWG HTML Standard, matching existing behavior in Firefox and WebKit (Safari) \*\*Source:\*\* \*Chrome Platform Status / Chrome 160 Release Notes\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/synthetic-connect-fidelity) *(chrome-platform-showcase.com)*
  > \*\*Source:\*\* \*Chrome Developer Showcase Article on Testing & Worker Tooling\* Explores how unit tests fake \`SharedWorker\` handshakes using \`new MessageEvent("connect", init)\`
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...
- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > Initialize SharedWorker connect event data attribute to the empty string Dispatch the SharedWorker connect event with the data attribute set to the empty string, matching the spec \[1\]. The change is guarded by the Shared...
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData · Contact emails bl...@igalia.com Specification https://html.spec.whatwg.org/multipage/workers.html#run- Nov 9 ·  · Kevin Babbitt · Nov 6 · Intent to Protot...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...

#### 📚 Platform Documentation & References

- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*
- [translated-content/files/fr/web/api/sharedworkerglobalscope/connect\_event/index.md at main · mdn/translated-content · GitHub](https://github.com/mdn/translated-content/blob/main/files/fr/web/api/sharedworkerglobalscope/connect_event/index.md?plain=1) *(github.com)*
- [Shared web workers · Issue #4536 · wasm-bindgen/wasm-bindgen · GitHub](https://github.com/wasm-bindgen/wasm-bindgen/issues/4536) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (58 found across 10 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 3 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 120 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chromium's implementation of case-sensitive anchor name matching in quirks mode resolves a long-standing interoperability gap in fragment navigation. By bringing Chromium into strict alignment with the HTML Living Standard algorithm for finding indicated elements, fragment navigations in quirks mode (\`BackCompat\`) no longer perform case-insensitive fallbacks like matching \`#Foo\` to \`&lt;a name="foo"&gt;\`. Chrome UseCounter telemetry confirmed that case-insensitive matching triggered on less than 0.00015% of page loads, indicating negligible web compatibility risk.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams maintaining legacy web applications operating in quirks mode (without a modern \`&lt;!DOCTYPE&gt;\`) should verify that fragment URLs (\`href="#..."\`) match the exact letter case of target \`id\` or \`&lt;a name&gt;\` attributes. For enterprise sites experiencing unexpected deep-linking failures, engineers can audit anchor cases or temporarily rely on Chromium's \`CaseSensitiveAnchorMatching\` runtime flag during site remediation.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **11 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/case-sensitive-anchor-name-matching-in-quirks-mode/migration-auditor) *(chrome-platform-showcase.com)*
  > \*\*Previous Behavior:\*\* In quirks mode (\`BackCompat\`), navigating to a URL fragment such as \`#Foo\` in Chromium browsers would fall back to a case-insensitive match (e.g., matching \`&lt;a name="foo"&gt;\` or \`&lt;a id="foo"&gt;\`) if an...
- [gendn.dev](http://gendn.dev/v160/case-sensitive-anchor-name-matching-in-quirks-mode/critique) *(gendn.dev)*
  > \*\*Browser Alignment:\*\* Shipped in \*\*Chrome 160\*\* (and Microsoft Edge 160) Points to the normative HTML Living Standard algorithm
- [appspot.com](https://img544-dot-cr-status.appspot.com/feature/5085237991309312/activity) *(img544-dot-cr-status.appspot.com)*
  > Both Safari and Firefox already performed case-sensitive anchor name matching regardless of document mode Telemetry (Chrome UseCounters) indicated case-insensitive fallback triggers occurred on ~0.0001% of page loads
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Chrome 160 Release Notes\* (Lead Engineers: Stephanie Zhang, Leo Lee / Microsoft)
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > Confirms the inclusion of a runtime kill-switch flag (\`CaseSensitiveAnchorMatching\`) in Blink for enterprise or legacy web app rollbacks if needed
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/case-sensitive-anchor-name-matching-in-quirks-mode/conformance) *(chrome-platform-showcase.com)*
  > \*\*Source:\*\* \*Chrome Platform Showcase / Developer Audits\* Highlights how parallel DOM APIs—such as \`document.getElementsByName()\` and CSS ID selectors (\`querySelector('#id')\`)—were already strictly case-sensitive in quir...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestat...
- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com · 2026-11-09T08:06:34)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with a...

#### 📚 Platform Documentation & References

- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com)*
- [80784 - WRMB: #top named anchor doesn't work of no &lt;a name="top"&gt; present](https://bugzilla.mozilla.org/show_bug.cgi?id=80784) *(bugzilla.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 7 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="4885155494887424-webauthenticationremotedesktopallowedorigins-only-requires-affiliation-for-cloud-user-policy"></a>
### [WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy](https://chromestatus.com/feature/4885155494887424)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4885155494887424](https://chromestatus.com/feature/4885155494887424) · [chromestatuslite.com/feature/4885155494887424](https://chromestatuslite.com/feature/4885155494887424)
- **Specification:** [https://docs.google.com/document/d/15IA5jmqytE3xzg6CMrB0dIN1F-xN4-Yvuo9PmPeCRHQ/edit?usp=sharing](https://docs.google.com/document/d/15IA5jmqytE3xzg6CMrB0dIN1F-xN4-Yvuo9PmPeCRHQ/edit?usp=sharing)
- **Chromium Bug:** [https://issues.chromium.org/issues/582471561](https://issues.chromium.org/issues/582471561)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

The WebAuthenticationRemoteDesktopAllowedOrigins policy lets administrators allow remote desktop web clients, such as Azure Virtual Desktop and Windows 365, to make WebAuthn requests on behalf of a remote session.  On Windows, macOS, Linux and Android, the policy applies when it's set as platform policy, at machine or user level, or as machine-level cloud policy from Chrome Enterprise Core. This lets organizations that manage devices with Group Policy, Microsoft Intune, Jamf or another MDM use the policy without user affiliation. When it's set as cloud user policy, it only applies to affiliated users. The policy is sensitive, so on Windows and macOS, platform policy is ignored unless the device is domain-joined, Entra-joined or enrolled in an MDM. On Android, platform policy means managed configurations set by an EMM, including for a work profile. On ChromeOS, the policy only applies to affiliated users and in kiosk sessions.

> **Motivation:** Many organizations manage devices with Group Policy, Microsoft Intune, Jamf or another MDM, or with Chrome Enterprise Core alone, and their users aren't affiliated with the browser's management. Requiring affiliation for every policy source blocks these organizations from allowing remote desktop web clients, such as Azure Virtual Desktop and Window...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 100 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""WebAuthenticationRemoteDesktopAllowedOrigins" standard WebAuthn enterprise policy"`, `"WebAuthenticationRemoteDesktopAllowedOrigins affiliation Chrome enterprise"`, `"WebAuthenticationRemoteDesktopAllowedOrigins policy remote desktop webauthn"`
- **Analysis:** The WebAuthenticationRemoteDesktopAllowedOrigins policy allows enterprise administrators to authorize remote desktop web clients, such as Azure Virtual Desktop, Windows 365, and Amazon WorkSpaces Secure Browser, to execute WebAuthn passkey and security key requests for remote sessions. Chromium relaxed its restriction so that local platform policies (Group Policy, Microsoft Intune, Jamf) and machine-level Chrome Enterprise Core policies no longer require user browser affiliation. User affiliation remains strictly required for cloud user policies to prevent unauthorized policy override from unmanaged user profiles.

**Key Recommendations & Takeaways:**
- Actionable Advice: Enterprise IT teams should configure WebAuthenticationRemoteDesktopAllowedOrigins via device-level MDM (Intune, Jamf, or Group Policy) or machine-level cloud policy without waiting for user profile affiliation. Web application teams building remote desktop clients should ensure target origins are HTTPS and test remote WebAuthn flows across managed Windows, macOS, Linux, and Android environments.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/webauthenticationremotedesktopallowedorigins) *(learn.microsoft.com)*
  > Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft ...
- [chromium.org](https://issues.chromium.org/588039044) *(issues.chromium.org)*
  > Google consolidated its internal remote desktop WebAuthn policies (retiring legacy policies like \`WebAuthenticationRemoteProxiedRequestsAllowed\`) into \`WebAuthenticationRemoteDesktopAllowedOrigins\`
- [Documentation relative aux stratégies du navigateur Microsoft Edge : WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn](https://learn.microsoft.com/fr-fr/deployedge/microsoft-edge-policies/webauthenticationremotedesktopallowedorigins) *(learn.microsoft.com)*
  > Cette politique s’applique uniquement aux utilisateurs affiliés.
- [Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/webauthenticationremotedesktopallowedorigins) *(learn.microsoft.com · 2025-09-02T00:00:00)*
  > Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft ...
- [WebAuthenticationRemoteDesktopAllowedOrigins: Allowed Origins for Proxied WebAuthn Requests from Remote Desktop Applications. \| Chrome Enterprise](https://chromeenterprise.google/policies/web-authentication-remote-desktop-allowed-origins) *(chromeenterprise.google)*
  > WebAuthenticationRemoteDesktopAllowedOrigins: Allowed Origins for Proxied WebAuthn Requests from Remote Desktop Applications. \| Chrome Enterprise chrome enterprise Jump to Content chrome enterprise Get in touch Download ...
- [WebAuthenticationRemoteDesktopAllowedOrigins - Instinctive library of Chrome settings](https://instinctive.app/chromesettings/webauthenticationremotedesktopallowedorigins) *(instinctive.app)*
  > WebAuthenticationRemoteDesktopAllowedOrigins - Instinctive library of Chrome settings Instinctive Features & Pricing Item 1 Item 2 --&gt; Chromebook Checkout NEW: LOGIN SECURITY Inventory Chromebooks automatically, keep stu...

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 9 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 2 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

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

- **Momentum:** **Quiet** (0 points since 2026-11-02; footprint 430 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The Renewed HTML Insertion & Streaming API modernizes dynamic DOM updates by replacing fragmented, legacy methods like \`insertAdjacentHTML\` and \`createContextualFragment\` with clean positional helpers (\`appendHTML\`, \`prependHTML\`, \`beforeHTML\`, \`afterHTML\`) and native \`WritableStream\`-backed streaming setters (\`streamHTML\`, \`streamAppendHTML\`). Led by Chromium's rollout, the feature unifies sanitization, script execution controls, and Trusted Types integration into a coherent developer experience.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams can start experimenting with these APIs for progressive enhancement—such as piping streamed network responses directly into DOM elements—while utilizing feature detection (\`'appendHTML' in Element.prototype\`) and available polyfills to gracefully fall back to \`insertAdjacentHTML\` or manual stream handling in browsers where implementation is still underway.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [HTML streaming & revamped DOM parsing](https://github.com/WebKit/standards-positions/issues/629) [open] `topic: html`, `venue: WHATWG HTML Workstream`, `from: Google`
  > *Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."*
- **Mozilla:** [HTML streaming & revamped DOM parsing](https://github.com/mozilla/standards-positions/issues/1370) [closed] `venue: WHATWG`, `position: positive`, `topic: API`
  > *Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."*

#### 📰 Ecosystem Blogs & Articles

- [loaiamr.com](https://www.loaiamr.com/blog/appendhtml-streamappendhtml) *(loaiamr.com)*
  > The \*\*"Renewed HTML insertion & streaming methods"\*\* initiative (part of the broader \*Declarative Partial Updates\* web platform push) solves a long-standing developer pain point: updating existing documents dynamically w...
- [Renewed HTML insertion&streaming methods — Chrome 152 — chrome platform showcase](https://chrome-platform-showcase.com/v152/renewed-html-insertion-streaming-methods) *(chrome-platform-showcase.com)*
  > Renewed HTML insertion&streaming methods — Chrome 152 — chrome platform showcase Shipped in Chrome 154 · listed in Chrome 148, 151 and 152 ChromeStatus records a desktop ship in Chrome 154, which has no page for this fea...
- [Streaming HTML - Ollie Williams](https://olliewilliams.xyz/blog/streaming-html) *(olliewilliams.xyz)*
  > This allows developers to pipe network responses (such as a \`fetch()\` call processed via \`TextDecoderStream\`) straight into a DOM node so content parses and paints progressively as chunks arrive
- [daily.dev](https://daily.dev/posts/declarative-partial-updates-5buxplifg) *(daily.dev)*
  > They emphasize how the combination of declarative out-of-order placeholders (\`&lt;template for&gt;\`) and imperative streaming setters reduces the need to rely on heavy JavaScript client-side frameworks for basic partial page u...
- [livecast.co.jp](https://www.livecast.co.jp/magazine/html-insertion-api-streaming-trusted-types) *(livecast.co.jp)*
  > Because dynamic markup insertion is a classic vector for DOM-based XSS, analysts examine how \`createParserOptions\` allows Trusted Types policies to vet options directly rather than forcing developers to manually string-s...
- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700...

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
  > Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed...

#### 📚 Platform Documentation & References

- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com)*
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)*
- [Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30463) *(github.com)*
- [8.4 Dynamic markup insertion](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [declarative-partial-updates/patching-explainer.md at main · WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates/blob/main/patching-explainer.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `domparser` on [wpt.fyi](https://wpt.fyi/results?q=feature:domparser) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 95.2% · Safari 81%; experimental: Chrome 90.5% · Edge 90.5% · Firefox 95.2% · Safari 90.5%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 11 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "domparser", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "domparser": Chrome 90.5% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="5091965583622144-popup-capability-delegation"></a>
### [Popup Capability Delegation](https://chromestatus.com/feature/5091965583622144)

- **Milestone:** Chrome 157 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5091965583622144](https://chromestatus.com/feature/5091965583622144) · [chromestatuslite.com/feature/5091965583622144](https://chromestatuslite.com/feature/5091965583622144)
- **Chromium Bug:** [https://issues.chromium.org/issues/542314185](https://issues.chromium.org/issues/542314185)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Allows Service Workers to delegate their transient popup capability (acquired from a user interaction like a notification click) to same-origin client windows. This enables client windows to open child (pop-up) windows, such as email previews or chat windows, without being blocked by the popup blocker. This allows developers to take advantage of frame state-sharing performance (e.g. sharing in-memory state via \`window.opener\`), instead of requiring a new top-level browsing context (which is what \`Clients.openWindow\` does).

> **Motivation:** Modern web applications rely on Service Worker Notifications to handle background messaging and push notifications. However, this has introduced a capabilities gap compared to the legacy, document-bound Notifications API. In the legacy API, clicking a notification dispatched an \`onclick\` event directly in the \`Window\` context, which automatically g...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (0 points since 2026-11-02; footprint 250 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Popup Capability Delegation bridges a critical architectural gap by allowing Service Workers to delegate transient user activation from notification clicks to open same-origin client windows via \`Client.postMessage()\`. Currently available for developer testing behind a flag in Chrome 157, it enables webmail and chat applications to spawn auxiliary popups with live state-sharing via \`window.opener\` without triggering popup blockers or requiring full page reloads. Chromium is actively leading incubation in the WICG, while formal cross-browser consensus remains in early review stages across Safari and Firefox.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web application teams should test the feature in Chromium using experimental flags while building progressive enhancement strategies. Production code should feature-probe for postMessage delegation options and gracefully fall back to standard \`Clients.openWindow()\` flows for browsers where delegation is not yet supported.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Service Worker Capability Delegation for Pop-ups](https://github.com/WebKit/standards-positions/issues/735) [open] 
- **Mozilla:** [Service Worker Capability Delegation for Pop-ups](https://github.com/mozilla/standards-positions/issues/1474) [open] `venue: W3C CG`, `topic: API`, `team: DOM`
- **W3C TAG:** [Other Spec Review: Service Worker Capability Delegation for Pop-ups](https://github.com/w3ctag/design-reviews/issues/1295) [open] `Progress: in progress`, `Review type: later review`, `Meeting: Eurasia`

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v157/popup-capability-delegation) *(chrome-platform-showcase.com)*
  > \*\*Service Worker Notifications (\`registration.showNotification()\`):\*\* In push notifications handled by a Service Worker, the \`notificationclick\` event runs in a DOM-less background thread Previously, the only way to open...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v157/popup-capability-delegation/conformance) *(chrome-platform-showcase.com)*
  > Only valid when called within a trusted \`notificationclick\` handler Calling \`client.postMessage(msg, { delegate: 'popup' })\` outside a notification click throws a \`NotAllowedError\`
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/popup-capability-delegation/delegation-probe) *(chrome-platform-showcase.com)*
  > Calling \`client.postMessage(msg, { delegate: 'popup' })\` outside a notification click throws a \`NotAllowedError\` Demonstrates a behavioral probe to test feature support: because \`ClientPostMessageOptions.delegate\` does n...
- [polypane.app](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > \*\*Sources:\*\* \[Chrome Status Entry #5091965583622144\](https://chromestatus.com/feature/5091965583622144) / \[Chrome Platform Showcase: Delegation Probe\](https://polypane.app/docs/experimental-features/) Chrome introduced a...
- [Capability Delegation \| capability-delegation](https://wicg.github.io/capability-delegation) *(wicg.github.io)*
  > Prior positions on general Window-to-Window Capability Delegation (e.g., for \`payment\` and \`display-capture\`) laid the groundwork for expanding delegation capabilities to worker contexts
- [\[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17131.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups 'Dan Murphy' via blink-dev Thu, 06 Aug 2...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17131.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups 'Dan Murphy' via blink-dev Thu, 06 Aug 2...
- [\[blink-dev\] Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Chromestatus Mon, 03 Aug 2026 15:47:20 -0700 Con...
- [\[blink-dev\] Ready for Developer Testing: Popup Capability Delegation](http://www.mail-archive.com/blink-dev@chromium.org/msg17714.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Ready for Developer Testing: Popup Capability Delegation Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Popup Capability Delegation Chromestatus Mon, 12 Oct 2026 20:30:04 -0700...
- [Service Worker Capability Delegation for Pop-ups · Issue #735 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/735) *(github.com · 2026-10-27T19:37:53)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > Service Worker Capability Delegation for Pop-ups · Issue #735 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or w...
- [\[Notifications\] SW popup capability delegation by chromium-wpt-export-bot · Pull Request #63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63442) *(github.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[Notifications\] SW popup capability delegation by chromium-wpt-export-bot · Pull Request #63442 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You s...

#### 📚 Platform Documentation & References

- [Other Spec Review: Service Worker Capability Delegation for Pop-ups · Issue #1295 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1295) *(github.com)*
- [Service Worker Capability Delegation for Pop-ups · Issue #1474 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1474) *(github.com)*
- [github.com](https://github.com/WICG/capability-delegation/blob/main/explainers/popup-delegation-security-privacy-questionnaire.md) *(github.com)*
- [github.com](https://github.com/web-platform-dx/web-features/issues/4221) *(github.com)*
- [Service Worker Capability Delegation for Pop-ups · Issue #735 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/735) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Popup Capability Delegation Demo](https://googlechrome.github.io/samples/service-worker/capability-delegation-popup/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 11 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 2 tweet(s))* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (5 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (0 points since 2026-11-02; footprint 240 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""atomic-vec2u-min-max" WebGPU WGSL"`, `""atomic_vec2u_min_max" WGSL extension"`
- **Analysis:** The atomic-vec2u-min-max feature enables 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; vectors in WGSL, giving WebGPU developers a pragmatic solution for 64-bit key-value atomic updates without requiring full scalar 64-bit integer support. Standardized by the W3C GPUWeb Working Group and enabled by default in Chromium 157, it bridges driver and hardware constraints across desktop and mobile platforms. Engine consensus within the working group is solid, though availability remains limited to Chromium while Firefox and WebKit expand overall WebGPU coverage.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat atomic-vec2u-min-max as an optional adapter capability by inspecting navigator.gpu.requestAdapter().features for 'atomic-vec2u-min-max' before requesting it on the GPUDevice. Maintain fallback multi-pass compute shaders or 32-bit packing strategies for hardware and browser engines where the extension is unsupported.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v156/webgpu-atomic-vec2u-min-max) *(chrome-platform-showcase.com)*
  > The \*\*\`atomic-vec2u-min-max\`\*\* WebGPU feature (and corresponding WGSL extension \`enable atomic\_vec2u\_min\_max;\`) adds 64-bit atomic minimum and maximum operations to WGSL using \`atomic&lt;vec2u&gt;\` (a 2-component 32-bit unsign...
- [gendn.dev](http://gendn.dev/v157/webgpu-atomic-vec2u-min-max) *(gendn.dev)*
  > Details the required WGSL syntax: adding \`enable atomic\_vec2u\_min\_max;\` and utilizing built-in functions like \`atomicStoreMin()\` and \`atomicStoreMax()\`
- [khronos.org](https://www.khronos.org/developers/linkto/wgsl) *(khronos.org)*
  > \*\*Overview:\*\* Presented at industry graphics forums, this roadmap review positions \`atomic-vec2u-min-max\` alongside other advanced WGSL features like subgroup matrices and buffer views Categorizes the feature as a high-i...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Mond...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Mond...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > Chromium Sign in
- [WGSL: Past, Present and Future](https://www.khronos.org/assets/uploads/developers/presentations/Dan-Sinclair-Google.pdf) *(khronos.org)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > https://&lt;strong&gt;github.com/gpuweb/gpuweb/issues/5071&lt;/strong&gt; · Proprietary + Confidential · Q&amp;A · Proprietary + Confidential ·

#### 📚 Platform Documentation & References

- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [gpuweb/proposals/atomic-64-min-max.md at main · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/blob/main/proposals/atomic-64-min-max.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [2074500 - (webgpu-atomic-vec2u-min-max) WebGPU: support \`atomic-vec2u-min-max\` feature](https://bugzilla.mozilla.org/show_bug.cgi?id=2074500) *(bugzilla.mozilla.org)*
- [Implement \`atomic-vec2u-min-max\` feature · Issue #10435 · gfx-rs/wgpu · GitHub](https://github.com/gfx-rs/wgpu/issues/10435) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (61 found across 13 planned queries, 21 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webgpu", shared with 44 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webgpu": no stable pass rate for Chrome yet)* · `Sources cited by the AI synthesis` (6 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (0 points since 2026-11-02; footprint 220 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The introduction of the standardized WebTransportReceiveStream interface in Chrome 159 brings dedicated stream subclassing and granular statistics (\`getStats()\`) to incoming WebTransport streams. This addresses critical backpressure and debugging requirements for low-latency streaming applications, supported by positive long-term browser positions across Gecko and WebKit.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building latency-sensitive or high-throughput WebTransport applications should start testing \`WebTransportReceiveStream\` and its \`getStats()\` telemetry, using feature detection to gracefully handle legacy environments.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2058634: \[wpt-sync\] Sync PR 61577 - Test https://w3c.github.io/webtransport/#webtransportreceivestream-pull-bytes](https://bugzilla.mozilla.org/show_bug.cgi?id=2058634) `[NEW]`
- **Mozilla (Gecko):** [Bug #2078342: A pending read() on a WebTransportReceiveStream rejects with a TypeError instead of a WebTransportError after the peer sends RESET\_STREAM](https://bugzilla.mozilla.org/show_bug.cgi?id=2078342) `[NEW]`
- **Mozilla (Gecko):** [Bug #2082932: New wpt failures in /webtransport/ \[receive-stream-stats.https.any.worker.html, receive-stream-stats.https.any.serviceworker.html, receive-stream-stats.https.any.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2082932) `[NEW]`
- **Mozilla (Gecko):** [Bug #2083993: WebTransport keeps every closed send and receive stream object alive in the content process until the session ends](https://bugzilla.mozilla.org/show_bug.cgi?id=2083993) `[NEW]`
- **Mozilla (Gecko):** [Bug #2093442: WebTransportReceiveStream.getStats() drops bytesReceived after the transport is closed](https://bugzilla.mozilla.org/show_bug.cgi?id=2093442) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > The \*\*\`WebTransportReceiveStream\`\*\* interface is a standardized \`ReadableStream\` subclass designed specifically for WebTransport incoming unidirectional streams and the readable side of bidirectional streams \*\*Capabiliti...
- [openpwa.net](https://openpwa.net/reference/capabilities/webtransport) *(openpwa.net)*
  > The \*\*\`WebTransportReceiveStream\`\*\* interface is a standardized \`ReadableStream\` subclass designed specifically for WebTransport incoming unidirectional streams and the readable side of bidirectional streams \*\*Real-time ...
- [chromium.org](https://issues.chromium.org/568317222) *(issues.chromium.org)*
  > \*\*Chromium Feature Tracking\*\*: Implementation bugs and runtime flag announcements (such as Chromium Issue \`#568317222\`) track the integration of \`WebTransportReceiveStream\` and its \`getStats()\` method into modern Chromiu...
- [WebTransport Explained: vs WebRTC, WHIP and MoQ in 2026](https://www.forasoft.com/learn/video-streaming/articles-streaming/webtransport-whip) *(forasoft.com)*
  > \*\*Real-time Streaming & Media over QUIC (MoQ)\*\*: Developer articles in community outlets (such as OpenPWA and real-time streaming blogs) emphasize why stream-level diagnostics are critical With WebTransport multiplexing ...
- [chromestatus.com](https://chromestatus.com/feature/5120203192139776) *(chromestatus.com)*
  > With WebTransport multiplexing dozens of independent streams over a single QUIC connection, connection-level statistics are often insufficient \*\*Backpressure Control\*\*: Developers building high-throughput applications (l...
- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#16...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17874.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Chris Harrelson Tue, 27 Oct 2026 22:20:40 -0700 LGTM2 ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17862.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Alex Russell Tue, 27 Oct 2026 12:04:03 -0700 LGTM1; love to se...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109912169480192`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 1...

#### 📚 Platform Documentation & References

- [WebTransportReceiveStream - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream) *(developer.mozilla.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportreceivestream/getstats/index.md?plain=1) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/incomingUnidirectionalStreams) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 13 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (10 found, 5 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

---

<a id="5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions"></a>
### [Ship anchor-visible and anchor-valid, and deprecate the plural versions](https://chromestatus.com/feature/5136123851571200)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5136123851571200](https://chromestatus.com/feature/5136123851571200) · [chromestatuslite.com/feature/5136123851571200](https://chromestatuslite.com/feature/5136123851571200)
- **Specification:** [https://drafts.csswg.org/css-anchor-position-1/#position-visibility](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- **Chromium Bug:** [https://issues.chromium.org/issues/526682332](https://issues.chromium.org/issues/526682332)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/anchor-positioning) (Chrome: `157`, Firefox: `—`, Safari: `27`) · *group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

#### 📝 Overview

The CSSWG resolved to rename \`anchors-valid\` --&gt; \`anchor-valid\` \[1\] and \`anchors-visible\` --&gt; \`anchor-visible\` \[2\]. To accomplish this, we'll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions. At a later date, we will remove the plural variants. This chromestatus is only about shipping the new versions, and deprecating the old ones (but not removing them).  \[1\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4180411971 \[2\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4390233490

> **Motivation:** CSSWG resolved to rename, and to maintain baseline status for anchor positioning, Chrome needs to ship the new names.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-10 points since 2026-11-02; footprint 170 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chrome 157 has shipped the updated singular CSS position-visibility values 'anchor-valid' and 'anchor-visible', formally deprecating their plural counterparts ('anchors-valid' and 'anchors-visible') per a CSSWG resolution. Backwards-compatible aliases ensure a smooth transition period while the broader CSS Anchor Positioning feature family progresses toward baseline interoperability. Browser vendors generally share positive posture toward anchor positioning overall, though the broader ecosystem is still navigating baseline maturity.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should update their CSS stylesheets to use the new singular 'anchor-valid' and 'anchor-visible' values for the 'position-visibility' property. Relying on the temporary plural aliases is safe for now, but codebases should be migrated proactively before the legacy syntax is ultimately removed.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- ["anchor" \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/?search=anchor) *(caniuse.com)*
  > The CSS Working Group (CSSWG) resolved to update the naming convention for specific values of the CSS \`position-visibility\` property associated with CSS Anchor Positioning Specifically, \*\*\`anchors-valid\`\*\* and \*\*\`anchors...
- [anchors-valid and anchors-visible - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/anchor-positioning-position-visibility-plurals) *(web-platform-dx.github.io)*
  > During the transition window, declarations using \`position-visibility: anchors-valid\` or \`position-visibility: anchors-visible\` automatically map to their updated singular aliases
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Se...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and depr...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Se...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and depr...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate th...

#### 📚 Platform Documentation & References

- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [\[css-anchor-position-1\] Link to the exported invisible box definition by JinDX · Pull Request #14810 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14810) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 95.3% · Edge 95.1% · Firefox 83% · Safari 92.4%; experimental: Chrome 97.4% · Edge 96.6% · Firefox 100% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 11 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (3 found, 2 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "anchor-positioning", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "anchor-positioning": Chrome 95.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-10 points since 2026-11-02; footprint 170 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** The Web Bluetooth feature making BluetoothRemoteGATTServer an EventTarget has advanced in Chromium, enabling connection-level events directly on the GATT server. However, the broader Web Bluetooth API remains heavily constrained by a lack of cross-browser support, facing negative standards positions from Mozilla and WebKit due to persistent security and privacy concerns.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers should treat this feature as Chromium-only and implement robust feature-detection or fallback paths. Avoid relying on Web Bluetooth for core user experiences unless targeting controlled, Chromium-exclusive enterprise or progressive web application environments.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "It is there now. The JSON is updated every 48 hours. You can tell from the commit log on this repository...."
- Standards Activity (Mozilla): Latest discussion from @qdot: "I do not believe those that would be responsible for management and implementation of WebBluetooth are ready to discuss the viability and company posi..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Bluetooth](https://github.com/WebKit/standards-positions/issues/570) [closed] `position: oppose`, `concerns: privacy`, `concerns: security`, `topic: device apis`, `topic: app-like capabilities`, `from: Google`, `concerns: device independence`
  > *Latest discussion from @annevk: "It is there now. The JSON is updated every 48 hours. You can tell from the commit log on this repository...."*
- **Mozilla:** [Web Bluetooth](https://github.com/mozilla/standards-positions/issues/95) [closed] `venue: W3C CG`, `position: negative`
  > *Latest discussion from @qdot: "I do not believe those that would be responsible for management and implementation of WebBluetooth are ready to discuss the viability and company posi..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5138797158334464/activity) *(cr-status.appspot.com)*
  > \*\*Architectural Motivation:\*\* Engine maintainers clarified that making \`BluetoothRemoteGATTServer\` an \`EventTarget\` is a necessary Web IDL inheritance refactor \*\*Tooling Support:\*\* Standard browser inspection tooling—suc...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/web-bluetooth-make-bluetoothremotegattserver-an-eventtarget/reconnect-lifecycle) *(chrome-platform-showcase.com)*
  > Because \`server\` is a \`\[SameObject\]\` persistent reference tied to the device's lifecycle, developers can attach listeners directly to the server object once Even if the device disconnects and reconnects, the event handle...
- [\[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17579.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Helm...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17633.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17833.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17579.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Helm...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17633.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)* *(Cites: `https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#bluetoothremotegattserver`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17833.html) *(mail-archive.com)* *(Cites: `https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#bluetoothremotegattserver`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...

#### 📚 Platform Documentation & References

- [Weekly hardening: build 11 missing feature demos, fill current-channel critiques, goal-setting fixes by PaulKinlan · Pull Request #21 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/21) *(github.com)*
- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize · Issue #1473 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1473) *(github.com)*
- [Add BluetoothRemoteGATTServer.maxWriteWithoutResponseSize by hjanuschka · Pull Request #672 · whatwg/bluetooth · GitHub](https://github.com/whatwg/bluetooth/pull/672) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (4 found, 2 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 8

---

<a id="5167864517623808-web-haptics-javascript-api"></a>
### [Web haptics JavaScript API](https://chromestatus.com/feature/5167864517623808)

- **Milestone:** Chrome 156 (In developer trial (Behind a flag))
- **ChromeStatus:** [chromestatus.com/feature/5167864517623808](https://chromestatus.com/feature/5167864517623808) · [chromestatuslite.com/feature/5167864517623808](https://chromestatuslite.com/feature/5167864517623808)
- **Chromium Bug:** [https://issues.chromium.org/issues/531787872](https://issues.chromium.org/issues/531787872)
- **Browser Signals:** Chrome: `In developer trial (Behind a flag)` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Provides a JavaScript API for triggering semantic haptic feedback, such as hints, ticks, alignment confirmations, and boundary signals. User agents translate these semantic effects into platform-appropriate haptic feedback based on the available hardware and operating system.

> **Motivation:** Web developers currently have limited options for providing tactile feedback. The existing \`navigator.vibrate()\` API is primarily designed around mobile devices and requires developers to specify low-level vibration patterns. This does not map well to platforms that expose higher-level semantic haptic effects or different types of haptic hardware. ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-10 points since 2026-10-26; footprint 120 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Web Haptics API is incubating within the WICG and entering developer trial in Chrome 156 behind an experimental feature flag. Spearheaded by Microsoft Edge and Google engineers, it aims to supersede the legacy \`navigator.vibrate()\` API with high-level semantic feedback (such as ticks, hints, and alignment signals) tailored to desktop and mobile haptic hardware. While enterprise and PWA developers welcome the abstraction, cross-browser standardization and proposed declarative CSS integration remain early in discussion.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should treat haptic feedback strictly as a progressive enhancement, testing \`navigator.playHaptics()\` behind experimental flags in Chrome 156. Production sites should ensure UI interactions remain fully functional and informative without tactile cues, keeping fallback behaviors clean on unsupported platforms.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### 📰 Ecosystem Blogs & Articles

- [Web Haptic Feedback: Why It Refuses to Be More Tactile](https://swmansion.com/blog/haptic-feedback-on-the-web-why-the-web-deliberately-refuses-to-be-as-tactile-as-native-apps) *(swmansion.com)*
  > \*\*Security & Privacy Gating\*\*: Requires explicit user activation (transient user interaction/gesture), active document focus, and strict \`Permissions-Policy\` controls (\`allow="haptics"\` for cross-origin iframes) to preve...
- [\[blink-dev\] Intent to Prototype: Web Haptics API](http://www.mail-archive.com/blink-dev@chromium.org/msg16948.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Haptics API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Haptics API 'Alexander Kyereboah' via blink-dev Wed, 08 Jul 2026 11:41:59 -0700 \*Contact emails\*...
- [Web Haptics API \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/Haptics/explainer.html) *(microsoftedge.github.io)*
  > Web Haptics API \| MSEdgeExplainers MSEdgeExplainers Web Haptics API Authors: Nesh Gandhe , Kevin Babbitt , Limin Zhu Status of this Document This document is a starting point for engaging the community and standards bodi...
- [A HapticsDevice API for the Web](https://raw.githubusercontent.com/MicrosoftEdge/MSEdgeExplainers/main/HapticsDevice/explainer.md) *(raw.githubusercontent.com)*
  > # A HapticsDevice API for the Web Consider all sections required unless otherwise noted. Authors: \[Scott Low\](https://github.com/scottlow), \[Steve Becker\](https://github.com/SteveBeckerMSFT), \[Mario Bianucci\](https://git...
- [Feel the Web — Haptics API](https://liminzhu.github.io/BlinkOn21HapticsTalk) *(liminzhu.github.io)*
  > divider.addEventListener(&#x27;pointermove&#x27;, (e) =&gt; { const width = e.clientX; if (!snapped &amp;&amp; Math.abs(width - SNAP\_POINT) &lt; 4) { snapped = true; navigator.playHaptics?.(&#x27;align&#x27;, 0.8); } els...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Haptics API](http://www.mail-archive.com/blink-dev@chromium.org/msg16948.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5167864517623808`)*
  > \[blink-dev\] Intent to Prototype: Web Haptics API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Haptics API 'Alexander Kyereboah' via blink-dev Wed, 08 Jul 2026 11:41:59 -0700 \*Contact emails\*...
- [Web Haptics API \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/Haptics/explainer.html) *(microsoftedge.github.io)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Web Haptics API \| MSEdgeExplainers MSEdgeExplainers Web Haptics API Authors: Nesh Gandhe , Kevin Babbitt , Limin Zhu Status of this Document This document is a starting point for engaging the community and standards bodi...
- [New incubation: Web Haptics API from Limin Zhu (Edge) on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0009.html) *(lists.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Hi everyone, Per disucssion in Web Haptics API � Issue #262 � WICG/proposals&lt;https://github.com/WICG/proposals/issues/262&gt;, we adopted WICG/web-haptics: Web Haptics API&lt;https://&lt;strong&gt;github.com/WICG/web-haptic...
- [Re: New incubation: Web Haptics API from Marcos Caceres on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0010.html) *(lists.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Issue #262 · WICG/proposals &lt;https://github.com/WICG/proposals/issues/262&gt;, we adopted WICG/web-haptics: Web Haptics API &lt;https://&lt;strong&gt;github.com/WICG/web-haptics&lt;/strong&gt;&gt; incubation into WICG.
- [A HapticsDevice API for the Web](https://raw.githubusercontent.com/MicrosoftEdge/MSEdgeExplainers/main/HapticsDevice/explainer.md) *(raw.githubusercontent.com)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > # A HapticsDevice API for the Web Consider all sections required unless otherwise noted. Authors: \[Scott Low\](https://github.com/scottlow), \[Steve Becker\](https://github.com/SteveBeckerMSFT), \[Mario Bianucci\](https://git...

#### 📚 Platform Documentation & References

- [New incubation: Web Haptics API from Limin Zhu (Edge) on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0009.html) *(lists.w3.org)*
- [Re: New incubation: Web Haptics API from Marcos Caceres on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0010.html) *(lists.w3.org)*
- [Cascading Style Sheets (CSS) Working Group Teleconference – 29 October 2026](https://www.w3.org/2026/10/29-css-minutes.html) *(w3.org)*
- [Add W3C security and privacy questionnaire by kyerebo · Pull Request #4 · WICG/web-haptics · GitHub](https://github.com/WICG/web-haptics/pull/4) *(github.com)*
- [GitHub - kyerebo/web-haptics: Web Haptics API · GitHub](https://github.com/kyerebo/web-haptics) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 11 planned queries, 12 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 1 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5152728072060928-local-network-access-restrictions"></a>
### [Local network access restrictions](https://chromestatus.com/feature/5152728072060928)

- **Milestone:** Chrome 156 (Stepped rollout)
- **ChromeStatus:** [chromestatus.com/feature/5152728072060928](https://chromestatus.com/feature/5152728072060928) · [chromestatuslite.com/feature/5152728072060928](https://chromestatuslite.com/feature/5152728072060928)
- **Specification:** [https://wicg.github.io/local-network-access](https://wicg.github.io/local-network-access)
- **Chromium Bug:** [https://crbug.com/394009026](https://crbug.com/394009026)
- **Browser Signals:** Chrome: `Stepped rollout` · Firefox: `Shipped/Shipping` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/local-network-access) (Chrome: `145`, Firefox: `—`, Safari: `—`) · *group-level data: web-features [`local-network-access`](https://webstatus.dev/features/local-network-access), shared with 7 other ChromeStatus features*

#### 📝 Overview

Chrome 142 restricted the ability to make requests to the user's local network, gated behind a permission prompt. A local network request is any request from a public website to a local IP address or loopback, or from a local website (for example, intranet) to loopback.   Gating the ability for websites to perform these requests behind a permission mitigates the risk of cross-site request forgery attacks against local network devices such as routers, and reduces the ability of sites to use these requests to fingerprint the user's local network.  This permission is restricted to secure contexts. If granted, the permissions additionally relax mixed content blocking for local network requests (since many local devices are not able to obtain publicly trusted TLS certificates for various reasons).  This work supersedes a prior effort called \[Private Network Access\](https://chromestatus.com/feature/5737414355058688), which used preflight requests to have local devices opt in. For more information on this feature, see \[Adapting your website for new Local Network Access restrictions in Chrome\](https://docs.google.com/document/d/1QQkqehw8umtAgz5z0um7THx-aoU251p705FbIQjDuGs/edit?usp=sharing).  Chrome 145 introduced more granular permissions for websites requesting access to a user's local network. The previous single \`local-network-access permission\` is being split into two distinct permissions:  \* \`local-network\`: Grants access to IP addresses in the local network space (for example, intranets, internal devices). \* \`loopback-network\`: Grants access to loopback IP addresses (for example, \`localhost\`, \`127.0.0.1\`).  The old \`local-network\` permission will remain as an alias, ensuring existing configurations and permissions policies continue to function as expected.   This change provides both users and Admins with more precise control over how websites interact with internal network resources. Current enterprise policies managing local network access will not be affected by this change.  Chrome 146 introduces two new enterprise policies for managing local network access restrictions:  \[LocalNetworkAccessIpAddressSpaceOverrides\](https://chromeenterprise.google/policies/#LocalNetworkAccessIpAddressSpaceOverrides) and  \[LocalNetworkAccessPermissionsPolicyDefaultEnabled\](https://chromeenterprise.google/policies/#LocalNetworkAccessPermissionsPolicyDefaultEnabled). These policies can be set using \[custom configurations\](https://support.google.com/chrome/a/answer/14749672).  Chrome 147 expands Local Network Access restrictions to include WebSocket and WebTransport connections.  In Chrome 156, the \[LocalNetworkAccessRestrictionsTemporaryOptOut\](https://chromeenterprise.google/policies/#LocalNetworkAccessRestrictionsTemporaryOptOut) policy will be removed.

> **Motivation:** Currently public websites can probe a user's local network, perform CSRF attacks against vulnerable local devices, and generally abuse the user's browser as a "confused deputy" that has access inside the user's local network or software on their local machine. Gating the ability for sites to make local network requests behind a permission prompt he...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-20 points since 2026-10-26; footprint 645 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Local Network Access (LNA) replaces the earlier Private Network Access (PNA) CORS-preflight model by shifting cross-network request enforcement to explicit browser permission prompts in secure contexts. Chromium initiated rollout in Chrome 142 and refined permissions in Chrome 145 by introducing granular \`local-network\` and \`loopback-network\` controls, targeting full stepped enforcement by Chrome 156. Firefox has actively implemented LNA checks and enterprise administrative policies, while Safari/WebKit maintains a positive standards posture, creating strong multi-engine alignment around protecting local networks from web-driven attacks.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams relying on local companion tools, loopback endpoints, or intranet hardware must ensure initiating web applications run strictly in Secure Contexts (HTTPS) and incorporate feature queries for \`local-network\` and \`loopback-network\`. Organizations managing internal web portals should utilize enterprise policies like \`LocalNetworkAccessAllowedForUrls\` to allowlist critical internal tools during the rollout transition.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1969916: Local network access restrictions for webrtc](https://bugzilla.mozilla.org/show_bug.cgi?id=1969916) `[NEW]`

#### 📦 Polyfills & NPM Ecosystem

- [qz-lna](https://www.npmjs.com/package/qz-lna) `v0.1.3` — Helpers for Local Network Access restrictions

#### 📰 Ecosystem Blogs & Articles

- [New permission prompt for Local Network Access  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/local-network-access) *(developer.chrome.com)*
  > The \*\*Local Network Access (LNA)\*\* specification replaces Chrome's earlier \*\*Private Network Access (PNA)\*\* effort While PNA relied on CORS preflight requests—which proved difficult for legacy local devices and hardware ...
- [openreplay.com](https://blog.openreplay.com/chrome-local-network-access-lna-permission) *(blog.openreplay.com)*
  > While PNA relied on CORS preflight requests—which proved difficult for legacy local devices and hardware to implement—LNA shifts security enforcement to explicit browser permission prompts Google outlines why LNA was int...
- [Local Network Access  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access) *(developer.chrome.com)*
  > \*\*Chrome 145\*\*: Split access into two granular permissions: \`local-network\` (intranets, local LAN IPs) and \`loopback-network\` (localhost, \`127.0.0.1\`) They emphasize that LNA requires pages to be served in a \*\*Secure Con...
- [authon.dev](https://blog.authon.dev/why-every-website-wants-to-access-your-local-network-and-what-to-do-about-it) *(blog.authon.dev)*
  > \*\*Public\*\*: Globally routable IPs \*\*Local\*\*: Private network ranges (RFC 1918 ranges such as \`10.0.0.0/8\`, \`192.168.0.0/16\`, \`.local\` domains)
- [dev.to](https://dev.to/johnettagaweraks/local-network-access-permissions-do-not-replace-server-authorization-3fob) *(dev.to)*
  > \*\*DEV Community\*\* (\*"Local Network Access Permissions Do Not Replace Server Authorization"\*) Focuses on the security boundaries of LNA
- [uillinois.edu](https://help.uillinois.edu/TDClient/37/uic/KB/Article/2993/How-do-I-edit-Google-Chrome-Local-Network-Access-Permissions) *(help.uillinois.edu)*
  > \*\*Enterprise Authentication & Desktop Companions\*\* (\*Box Tools, Okta FastPass, Cisco Duo Desktop\*) Security tools and web apps that rely on local loopback agents (e.g., identity providers verifying desktop health via \`12...

#### 🔗 Inbound Citations & Reverse Links

- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409;...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14572.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Mike Taylo...

#### 📚 Platform Documentation & References

- [Local network access - Security - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Local_network_access) *(developer.mozilla.org)*
- [Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/29) *(github.com)*
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)*
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)*
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)*

#### 🧪 Interactive Demos & Samples

- [Local network access restrictions Demo](https://local-network-access-testing.glitch.me)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `local-network-access` on [wpt.fyi](https://wpt.fyi/results?q=feature:local-network-access) (webstatus.dev has no pass rates for it)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (66 found across 12 planned queries, 51 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 12 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (4 found, 1 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (5 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 1 verified) · `web-features mapping` *(group "local-network-access", shared with 7 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "local-network-access": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-20 points since 2026-11-09; footprint 200 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** With Chromium shipping background layer count independence in Chrome 159, all major browser engines are now aligned with CSS Values and Units Module Level 4 specification. Computed values of background longhands—such as background-position and background-size—now preserve the author's specified list length rather than prematurely truncating or repeating values to match the background-image count. This eliminates Chromium's historical divergence, establishing unified CSS Object Model (CSSOM) behavior across Chrome, Firefox, and Safari.

**Key Recommendations & Takeaways:**
- Actionable Advice: No changes are required for existing CSS stylesheets because used-value calculations during background rendering are completely unchanged. Development teams maintaining CSS-in-JS libraries, style linters, or UI testing suites should review any getComputedStyle assertions to ensure they no longer assume background longhands collapse to the image layer count.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [medium.com](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > Truncation and list repetition are strictly deferred to the \*\*used-value\*\* phase (when the browser actually paints the background on screen) \*\*"Stop Assuming Background Longhands Collapse to the Image Layer Count — Chrom...
- [appspot.com](https://img32-dot-cr-status.appspot.com/feature/5144333908049920) *(img32-dot-cr-status.appspot.com)*
  > \*\*Chrome Platform Status Entry:\*\* Features the entry titled \*"Background layer count independence"\* categorized as a \*Chromium catches up\* effort \*\*Details:\*\* Spearheaded by \*\*Igalia\*\* (\`jfernandez@igalia.com\`), Chromium...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > It shipped enabled by default in Chrome 159
- [gendn.dev](http://gendn.dev/v159/background-layer-count-independence) *(gendn.dev)*
  > It shipped enabled by default in Chrome 159 \*\*Resolution History:\*\* The CSSWG resolved (issues \`#7164\` and \`#12791\`) that computed values of list properties should not drop authored values, ensuring predictable CSS objec...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/background-layer-count-independence/computed-list-probe) *(chrome-platform-showcase.com)*
  > Interactive probes illustrate the practical difference \*\*Before:\*\* \`getComputedStyle(el).backgroundPosition\` returned \`"0px 0px"\` (1 entry, truncated to image count)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/eny3Exk0b8w/m/HiXscXadAgAJ) *(groups.google.com)*
  > \*\*Specification Basis:\*\* Defined under \[CSS Values and Units Module Level 4 — Appendix A: Coordinating List-Valued Properties\](https://drafts.csswg.org/css-values-4/#linked-properties)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 L...
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact e...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:...

#### 📚 Platform Documentation & References

- [Weekly hardening: close the 10-feature coverage gap, fix 3 broken demos, critique batch by PaulKinlan · Pull Request #25 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/25) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 98.8% · Edge 98.1% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 6 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "background", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background": Chrome 98.8% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-20 points since 2026-11-02; footprint 190 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransport anticipated concurrent incoming streams feature introduces constructor options and writable properties (\`anticipatedConcurrentIncomingUnidirectionalStreams\` and \`anticipatedConcurrentIncomingBidirectionalStreams\`) to let web applications signal expected stream counts to the browser. By sizing initial QUIC flow-control stream allowances beforehand, it prevents server-side blocking and round-trip delays during high-concurrency session setups. Standardized in the W3C WebTransport specification, the feature is enabled by default in Chromium and Edge 158 with strong cross-engine consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building real-time WebTransport applications should supply these concurrency hints during \`WebTransport\` initialization whenever high initial stream counts are anticipated. Since omitted options fall back cleanly to standard browser defaults, the hints can be adopted immediately as a safe progressive enhancement.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2076568: New wpt failures in /webtransport/ \[anticipated-concurrent-incoming-streams.https.any.worker.html, anticipated-concurrent-incoming-streams.https.any.serviceworker.html, anticipated-concurrent-incoming-streams.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2076568) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](http://gendn.dev/v158/webtransport-anticipated-concurrent-incoming-streams/critique) *(gendn.dev)*
  > Applications can provide non-binding hints during WebTransport initialization (or update them on the instance prototype) indicating how many concurrent streams they expect from the server Details browser consensus: WebKi...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/webtransport-anticipated-concurrent-incoming-streams/conformance) *(chrome-platform-showcase.com)*
  > Values exceeding \`65535\` or invalid types throw a \`TypeError\`
- [ietf.org](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/15) *(datatracker.ietf.org)*
  > \*\*Resource:\*\* \*W3C WebTransport Editor's Draft / IETF WebTransport over HTTP/3\* Details how the client communicates these stream hints to the transport layer before session connection finishes, ensuring initial QUIC flow...
- [codercops.com](https://blog.codercops.com/blog/webtransport-explained-websocket-alternative-2026) *(blog.codercops.com)*
  > \*\*Resource:\*\* \*Ecosystem Reviews & Web Platform Discussions\* (CoderCops, OpenPWA, GitHub Developer Signals) \*\*Use-Case Alignment:\*\* Developers building real-time collaboration tools, cloud gaming architectures, and low-l...
- [appspot.com](https://cr-status.appspot.com/feature/6427766428925952) *(cr-status.appspot.com)*
  > \*\*Cross-Browser Baseline:\*\* As WebTransport transitioned to full Baseline support across Chromium, Gecko, and WebKit engines, features refining stream negotiation (such as concurrency hints and session draining) are fill...
- [\[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17806.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Chromestatus Tue, 20...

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
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [webtransport/index.bs at main · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/blob/main/index.bs) *(github.com)*
- [WebTransport: anticipatedConcurrentIncoming\*Streams properties and options by hamishwillee · Pull Request #46334 · mdn/content · GitHub](https://github.com/mdn/content/pull/46334) *(github.com)*
- [WebTransport: anticipatedConcurrentIncomingBidirectionalStreams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/anticipatedConcurrentIncomingBidirectionalStreams) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (41 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 8 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 1 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-30 points since 2026-11-09; footprint 180 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The update aligning the \`AccentColor\` and \`AccentColorText\` system keywords with an element's effective \`accent-color\` property in CSS Color Module Level 4 bridges a critical gap in web component styling. Web developers can now seamlessly reference dynamic accent colors across custom UI widgets, ensuring visual parity with native form controls without workaround variables. The feature has reached strong multi-engine alignment, shipping enabled by default in Chromium 159 with positive consensus from Gecko and recent patch implementations in WebKit.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt \`AccentColor\` and \`AccentColorText\` via progressive enhancement to style active tab indicators and custom inputs alongside \`accent-color\`. For cross-browser reliability during full rollout, maintain fallback CSS custom properties or standard color declarations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\[CSS Color Module Level 4\] AccentColor takes its value from accent-color](https://github.com/mozilla/standards-positions/issues/1438) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."*

#### 📰 Ecosystem Blogs & Articles

- [CSS accent-color  \|  Articles  \|  web.dev](https://web.dev/articles/accent-color) *(web.dev)*
  > \*\*Why it matters:\*\* Previously, developers could use \`accent-color\` to tint built-in form controls (like \`&lt;input type="checkbox"&gt;\`, \`&lt;input type="radio"&gt;\`, \`&lt;progress&gt;\`), but custom UI elements (like custom toggle switch...
- [Accent Color \| blog.damato.design](https://blog.damato.design/posts/accent-color) *(blog.damato.design)*
  > \*\*Developer Ecosystem Analysis (e.g., \*blog.damato.design\*):\*\* Community discussions around \`AccentColor\` emphasize the transition from privacy-restricted OS color readouts (which previously suffered from fingerprinting ...
- [Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17876.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Chris ...
- [\[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17864.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Alex Russell T...
- [\[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17852.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color 'Alexander Kyereboah' ...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > &lt;strong&gt;AccentColor and AccentColorText reflect the element&#x27;s effective accent-color value instead of only platform-provided system accent colors&lt;/strong&gt;.

#### 🔗 Inbound Citations & Reverse Links

- [web-features consumers report for 2026-11-01 · Issue #4601 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4601) *(github.com · 2026-11-01T10:49:29)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > accentcolor used by https://&lt;strong&gt;chromestatus.com/feature/6207138742534144&lt;/strong&gt;
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appear...
- [\`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1361) *(github.com · 2026-09-04T11:29:22)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or windo...
- [Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17876.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Chris ...
- [\[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17864.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Alex Russell T...

#### 📚 Platform Documentation & References

- [\`AccentColor\` & \`AccentColorText\` follows \`accent-color\` value · Issue #1763 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1763) *(github.com)*
- [github.com](https://github.com/web-platform-dx/web-features/issues/4285) *(github.com)*
- [web-features consumers report for 2026-11-01 · Issue #4601 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4601) *(github.com)*
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)*
- [\`AccentColor\` should reflect \`accent-color\` · Issue #1361 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1361) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [AccentColor & AccentColorText follows accent-color value Demo](https://kyerebo.github.io/demos/system-accent-color/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 11 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 4 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5663304168112128-webgpu-wgsl-fragment-depth"></a>
### [WebGPU: WGSL Fragment Depth](https://chromestatus.com/feature/5663304168112128)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5663304168112128](https://chromestatus.com/feature/5663304168112128) · [chromestatuslite.com/feature/5663304168112128](https://chromestatuslite.com/feature/5663304168112128)
- **Specification:** [https://github.com/gpuweb/gpuweb/pull/6299](https://github.com/gpuweb/gpuweb/pull/6299)
- **Chromium Bug:** [https://crbug.com/457993779](https://crbug.com/457993779)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `Positive`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/webgpu) (Chrome: `144`, Firefox: `—`, Safari: `26`) · *group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

#### 📝 Overview

Adds the ability to provide a \`less\` or \`greater\` modifier to the \`@builtin(frag\_depth)\` in WGSL.  The current \`@builtin(frag\_depth)\` can potentially introduce a performance penalty due to disabling the early-Z optimizations on a draw call. The new modifiers allow the explicit setting of the buffer mode and allow the early-Z optimizations to be applied.

> **Motivation:** In the current WGSL specification, the mere act of writing to @builtin(frag\_depth) often incurs a significant performance penalty because driver heuristics cannot guarantee that the fragment shader output will adhere to the depth written by the rasterizer's interpolated depth. Consequently, writing to frag\_depth typically forces the GPU to disable ...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-30 points since 2026-10-26; footprint 180 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** WGSL Fragment Depth modifiers (\`less\` and \`greater\`) allow WebGPU fragment shaders to specify conservative depth hints, preserving critical early-Z hardware culling optimizations when writing custom depth. Enabled by default in Chrome 156, the feature resolves a major performance bottleneck where modifying fragment depth previously forced drivers to disable early depth testing across entire draw calls. Cross-vendor consensus within the W3C GPUWeb working group is solid, establishing this as a key graphics performance enhancement.

**Key Recommendations & Takeaways:**
- Actionable Advice: Graphics teams should adopt WGSL fragment depth as a progressive enhancement by feature-detecting \`navigator.gpu.wgslLanguageFeatures.has('fragment\_depth')\`. Shaders can include \`requires fragment\_depth;\` and apply \`@builtin(frag\_depth, less)\` or \`@builtin(frag\_depth, greater)\` on supporting engines while falling back gracefully to standard depth writes on unsupported browsers.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [fragment\_depth - WGSL language feature availability (1%) - webgpu.report](https://webgpu.report/features/wgsl:fragment_depth) *(webgpu.report)*
  > The new modifiers (\`@builtin(frag\_depth, less)\` and \`@builtin(frag\_depth, greater)\`) allow developers to explicitly promise how the fragment shader modifies depth relative to the rasterized depth \*\*\`less\`\*\*: Promises tha...
- [Why early-Z matters — WGSL fragment depth — Chrome 154 — chrome platform showcase](https://chrome-platform-showcase.com/v154/webgpu-wgsl-fragment-depth/early-z) *(chrome-platform-showcase.com)*
  > Why early-Z matters — WGSL fragment depth — Chrome 154 — chrome platform showcase v154 · frag\_depth modifiers Why early-Z matters Early depth testing is worth a lot and costs nothing — until a shader writes depth, at whi...
- [gendn.dev](https://gendn.dev/v156/webgpu-wgsl-fragment-depth) *(gendn.dev)*
  > The inclusion of \`less\` and \`greater\` modifiers bridges a long-standing performance gap, aligning WGSL capabilities with native graphics APIs like Vulkan (SPIR-V conservative depth), DirectX (HLSL conservative depth expo...
- [\[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17263.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth Chromestatus Mon, 24 Aug 2026 09:03:27 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17296.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth 'Ashley Gullen' via blink-dev Wed, 26 Aug 2026 01:02:4...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17300.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Daniel Bratell Wed, 26 Aug 2026 07:53:18 -0700 LGTM2 /...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17263.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5663304168112128`)*
  > \[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth Chromestatus Mon, 24 Aug 2026 09:03:27 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17296.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5663304168112128`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth 'Ashley Gullen' via blink-dev Wed, 26 Aug 2026 01:02:4...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17300.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5663304168112128`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Daniel Bratell Wed, 26 Aug 2026 07:53:18 -0700 LGTM2 /...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17276.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5663304168112128`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Alex Russell Mon, 24 Aug 2026 11:54:22 -0700 Are there really ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17301.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5663304168112128`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: WGSL Fragment Depth Vladimir Levin Wed, 26 Aug 2026 07:55:09 -0700 LGTM3 O...

#### 📚 Platform Documentation & References

- [WGSL Proposal for fragment depth (less, greater, any) · Issue #5342 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/issues/5342) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [\[Time sensitive\] Rename WGSL feature "fragment\_depth" · Issue #11050 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/issues/11050) *(github.com)*
- [\[WGSL fragment depth\] (less, greater, any) syntax change · Issue #5350 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/issues/5350) *(github.com)*
- [feat(graphics): adopt WGSL fragment\_depth once every WebGPU browser ships it · Issue #9703 · playcanvas/engine · GitHub](https://github.com/playcanvas/engine/issues/9703) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (49 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 4 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (5 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webgpu", shared with 44 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webgpu": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

---

<a id="5124378896498688-use-scroll-snap-type-pair-to-snap-to-a-single-element"></a>
### [Use scroll-snap-type: pair to snap to a single element](https://chromestatus.com/feature/5124378896498688)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5124378896498688](https://chromestatus.com/feature/5124378896498688) · [chromestatuslite.com/feature/5124378896498688](https://chromestatuslite.com/feature/5124378896498688)
- **Specification:** [https://drafts.csswg.org/css-scroll-snap-1](https://drafts.csswg.org/css-scroll-snap-1)
- **Chromium Bug:** [https://crbug.com/542706103](https://crbug.com/542706103)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Support`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/scroll-snap) (Chrome: `69`, Firefox: `68`, Safari: `11`) · *group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

#### 📝 Overview

https://github.com/w3c/csswg-drafts/issues/9519  Add a "pair" keyword to scroll-snap-type. If used, when the container scroll snaps to an element on one axis, it should snap to the same element on the other axis. In the existing spec, the "both" keyword allows the scroll container to select snap targets in X and Y axes independently and snap to different targets.

> **Motivation:** See explainer

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-33 points since 2026-10-26; footprint 180 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`scroll-snap-type: pair\` keyword refines CSS Scroll Snap by requiring 2D scroll containers to snap to a single, cohesive target element across both X and Y axes simultaneously, addressing a key limitation where \`both\` snapped to independent targets on each axis. Standardized via the W3C CSS Working Group (Issue #9519) and enabled by default in Chrome 156, the feature receives broad multi-engine support. Engine vendors agree that paired 2D snapping removes complex JavaScript scroll hacks for spatial canvas and 2D grid layouts.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers building 2D scrolling interfaces can begin using \`scroll-snap-type: pair mandatory\` as a progressive enhancement today, leveraging \`@supports (scroll-snap-type: pair)\` or falling back to \`both\` for non-supporting browsers. Teams should test 2D grid interactions in Chrome 156+ and preview engine channels while waiting for full cross-browser stable rollout.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fantasai: "Proposing to mark this as "Support" in 1 week unless there are objections...."
- Standards Activity (Mozilla): Latest discussion from @theres-waldo: "&gt; I think this seems reasonable but I'd like \[@hiikezoe\](https://github.com/hiikezoe) / \[@theres-waldo\](https://github.com/theres-waldo) to take a loo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element](https://github.com/WebKit/standards-positions/issues/716) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`, `from: Google`
  > *Latest discussion from @fantasai: "Proposing to mark this as "Support" in 1 week unless there are objections...."*
- **Mozilla:** [\[css-scroll-snap-1\] Use scroll-snap-type: pair to snap to a single element](https://github.com/mozilla/standards-positions/issues/1448) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @theres-waldo: "&gt; I think this seems reasonable but I'd like \[@hiikezoe\](https://github.com/hiikezoe) / \[@theres-waldo\](https://github.com/theres-waldo) to take a loo..."*

#### 📰 Ecosystem Blogs & Articles

- [caniuse.com](https://caniuse.com/wf-scroll-snap-type-pair) *(caniuse.com)*
  > The new \*\*\`pair\`\*\* keyword solves this by forcing the container to look for and snap to a \*\*single, cohesive element\*\* across both axes simultaneously If a container uses \`scroll-snap-type: pair mandatory\`, it treats the...
- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue...
- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chrome...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17535.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Rick Bye...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17536.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element 'Dan Cla...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17539.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chris Ha...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue...
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Status/issue trackers for implementations: Chromium comments: https://&lt;strong&gt;chromestatus.com/feature/5124378896498688&lt;/strong&gt;
- [Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1271) *(github.com · 2026-08-25T15:03:43)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up A...
- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/scroll-snap-type-pair`)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chrome...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17535.html) *(mail-archive.com)* *(Cites: `https://github.com/explainers-by-googlers/scroll-snap-type-pair`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Rick Bye...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/716) *(github.com)*
- [scroll-snap-type CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-snap-type) *(developer.mozilla.org)*
- [scroll-snap-pair · Issue #4461 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4461) *(github.com)*
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)*
- [Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1271) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.6% · Edge 89% · Firefox 83.4% · Safari 69.6%; experimental: Chrome 97.2% · Edge 95.6% · Firefox 75% · Safari 25%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- **Chrome usage:** 0.23% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 4 verified) · `Twitter / X API v2` *(found 1 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-snap", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-snap": Chrome 90.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 3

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

- **Momentum:** **Quiet** (-50 points since 2026-11-02; footprint 335 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"media element pseudo classes playing paused buffering developer discussions"`, `"CSS media element pseudo classes playing paused muted Interop 2026"`
- **Analysis:** The media element pseudo-classes (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) enable declarative CSS styling for \`&lt;audio&gt;\` and \`&lt;video&gt;\` playback states without requiring manual JavaScript event listeners. With Chromium shipping support in Chrome 158 as part of the Interop 2026 focus area, the feature has achieved complete cross-engine consensus and Baseline Newly Available status. Web Platform Test pass rates reach 100% across experimental releases of all major browser engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams should immediately adopt media pseudo-classes to simplify custom audio and video components, using \`:has()\` to style surrounding UI elements based on player state. For applications supporting legacy mobile browsers or older browser versions, a lightweight JavaScript class-toggling fallback can be retained as progressive enhancement.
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

- [loaiamr.com](https://www.loaiamr.com/blog/css-media-pseudo-classes-playing-paused) *(loaiamr.com)*
  > The \*\*Media element pseudo-classes\*\*—\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`—allow developers to directly style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their wrapper UI c...
- [Announcing Interop 2026 \| WebKit](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org)*
  > The \*\*Media element pseudo-classes\*\*—\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`—allow developers to directly style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their wrapper UI c...
- [CSS :playing, :paused, :muted Pseudo-Classes for Media](https://modern-css.com/video-player-states-without-javascript-events) *(modern-css.com)*
  > Historically, reflecting playback state in a media player required managing complex JavaScript event listeners (\`play\`, \`pause\`, \`waiting\`, \`seeking\`, \`volumechange\`) and toggling CSS classes manually With these pseudo-c...
- [caniuse.com](https://caniuse.com/wf-media-pseudos) *(caniuse.com)*
  > Following this effort, support expanded across engines—landing in Firefox (Firefox 150) and Chromium (Chrome/Edge 158)—bringing the feature into \*\*Baseline Newly Available\*\* status across all major browsers \*\*Cross-Brows...
- [web.dev](https://web.dev/blog/baseline-digest-aug-2026) *(web.dev)*
  > Following this effort, support expanded across engines—landing in Firefox (Firefox 150) and Chromium (Chrome/Edge 158)—bringing the feature into \*\*Baseline Newly Available\*\* status across all major browsers \`:paused\`: Me...
- [windows.com](https://blogs.windows.com/msedgedev/2026/02/12/microsoft-edge-and-interop-2026) *(blogs.windows.com)*
  > \*\*WebKit & Microsoft Edge Interop 2026 Posts\*\* (\*"Announcing Interop 2026" / "Microsoft Edge and Interop 2026"\*) \*\*Highlights:\*\* Browser vendors formally announced that Media pseudo-classes were accepted as a core focus ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#...
- [\[blink-dev\] Intent to Prototype: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg15214.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Prototype: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Media element pseudo-classes Chromestatus Mon, 17 Nov 2025 01:58:48 -0800 Contact email...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16506.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Chris Harrelson Mon, 11 May 2026 12:52:19 -0700 LGTM...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search /...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/web-platform-tests/interop/issues/1003) *(github.com)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*
- [Updates for Chrome 158 beta by Elchi3 · Pull Request #31021 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31021) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/150.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/150.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-pseudos` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-pseudos) (via webstatus.dev) — stable: Chrome 87.5% · Edge 87.5% · Firefox 87.5% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

- **Chrome usage:** 0.00043% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/436))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 11 planned queries, 25 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (1 found, 1 verified) · `Hacker News Algolia` (2 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (4 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "media-pseudos", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-pseudos": Chrome 87.5% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 2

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

- **Momentum:** **Quiet** (-50 points since 2026-11-02; footprint 180 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"CSS Custom Highlight Universal Selector highlight star"`
- **Analysis:** The \`::highlight(\*)\` universal selector streamlines custom text highlighting by offering a zero-specificity baseline style rule across all registered custom highlights. Browser engine consensus is fully aligned, with Chromium shipping the selector in Chrome 158, WebKit landing implementation support, and Gecko engineers supporting the specification. Web developers view it as a practical convenience for web applications including rich text editors, syntax highlighters, and search tools.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams using the CSS Custom Highlight API should adopt \`::highlight(\*)\` for foundational highlight styling, while retaining specific named pseudo-element rules for targeted overrides and fallback compatibility during ongoing browser updates.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."
- Standards Activity (Mozilla): Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/WebKit/standards-positions/issues/728) [closed] `position: support`
  > *Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."*
- **Mozilla:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/mozilla/standards-positions/issues/1460) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."*

#### 📰 Ecosystem Blogs & Articles

- [Custom Highlight Universal Selector ::highlight(\*) \| daily.dev](https://daily.dev/posts/custom-highlight-universal-selector-highlight--f416uv98z) *(daily.dev)*
  > The \*\*\`::highlight(\*)\`\*\* universal selector is an addition to the CSS Pseudo-Elements Module Level 4 and the CSS Custom Highlight API
- [Highlight Text Ranges  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/highlight-text-ranges) *(developer.chrome.com)*
  > Ecosystem reaction highlights the utility of \`::highlight(\*)\` for modern web applications relying heavily on the CSS Custom Highlight API (such as rich text editors, in-page search find-in-page replacements, code syntax ...
- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chrome...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17779.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Alex Rus...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chrome...
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with anoth...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17779.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Alex Rus...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) ...

#### 📚 Platform Documentation & References

- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com)*
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1312 · MarcelRaschke/wpt · GitHub](https://github.com/MarcelRaschke/wpt/pull/1312) *(github.com)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #1460 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1460) *(github.com)*
- [\[Custom Highlight\] Support \`::highlight(\*)\` by nt1m · Pull Request #73281 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/73281) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (61 found across 11 planned queries, 15 verified) · `Google Search Grounding (gemini-3.8-flash)` (3 found, 3 verified) · `Twitter / X API v2` *(found 9 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 4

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

- **Momentum:** **Quiet** (-50 points since 2026-11-02; footprint 120 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransport reliability attributes (\`WebTransport.reliability\` and \`WebTransport.supportsReliableOnly\`) provide developers with direct programmatic visibility into whether a user agent or an established session supports unreliable datagrams versus exclusively reliable streams. Shipped by default in Chrome and Edge 158, this feature standardizes capability sniffing for real-time applications like games and media streaming without guesswork. Because Chromium currently operates exclusively over HTTP/3, \`supportsReliableOnly\` evaluates to false and active sessions cleanly transition from 'pending' to 'supports-unreliable'.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building low-latency communication layers can adopt these attributes immediately for progressive enhancement and telemetry. Use \`WebTransport.supportsReliableOnly\` for quick pre-flight capability checks and sample \`transport.reliability\` post-connection to dynamically optimize your streaming or fallback logic.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/v158/webtransport-reliability-attributes) *(gendn.dev)*
  > \*\*\`WebTransport.reliability\`\*\* (an instance attribute): Returns \`"pending"\` while the connection is opening, and shifts to either \`"supports-unreliable"\` (if features like HTTP/3 datagrams are supported) or \`"reliable-on...
- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport reliability attributes Chromestatus Wed, 07 Oct 2026 10:23:32 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Alex Russell Mon, 12 Oct 2026 11:57:46 -0700 L...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Mike Taylor Mon, 12 Oct 2026 16:45:55 ...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > These APIs &lt;strong&gt;indicate whether the user agent supports WebTransport over exclusively reliable connections and whether an established session supports unreliable transport such as datagrams&lt;/strong&gt;.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport reliability attributes Chromestatus Wed, 07 Oct 2026 10:23:32 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Alex Russell Mon, 12 Oct 2026 11:57:46 -0700 L...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Mike Taylor Mon, 12 Oct 2026 16:45:55 ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/reliability/index.md?plain=1) *(github.com)*
- [WebTransport: reliability property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/reliability) *(developer.mozilla.org)*
- [WebTransport: supportsReliableOnly static property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/supportsReliableOnly_static) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 2 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 56.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-120 points since 2026-11-02; footprint 165 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Decisions API (\`window.DecisionModel\`) is an experimental Chrome Built-in AI proposal that introduces a non-autoregressive 'Semantic If' primitive for single-pass local classification and logit scoring on user devices. Developers welcome the paradigm shift toward deterministic, low-latency UI micro-decisions and routing without full LLM generation overhead, though early desktop implementations face CPU execution constraints and lack mobile support. The feature remains an unstandardized Chromium experiment without multi-vendor web engine consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should treat \`window.DecisionModel\` strictly as an experimental prototype and implement robust feature detection alongside non-AI fallbacks. For immediate production workloads requiring local semantic choices, developers should utilize client-side WASM/WebGPU ML libraries like MediaPipe or cloud decision APIs while testing Chrome's developer flags.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Chrome’s Decisions API: A Semantic If for the Browser](https://sirwan.info/blog/en/chrome-decisions-api-semantic-if) *(sirwan.info)*
  > Chrome’s Decisions API: A Semantic If for the Browser Sirwan Afifi \_ ✻ ❯ ✦ Chrome’s Decisions API: A Semantic If for the Browser Published October 5, 2026 AI Browsers JavaScript Back in 2024, I wrote about Local AI Model...
- [Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel](https://dejan.ai/blog/chrome-decisions-api-decisionmodel) *(dejan.ai)*
  > Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel Skip to content Sign in mail search menu &larr; back New here? Sign in to annotate the text and leave comments. &times; Chrome Deci...
- [Listen: Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel](https://dejan.ai/blog/chrome-decisions-api-decisionmodel/listen) *(dejan.ai)*
  > Listen: Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel Skip to content Sign in mail search menu Listen: Chrome Decisions API: the prompts, limits, engines and code reviews behind...
- [natzir.com](https://natzir.com/en/seo/chrome-ai-gemini-nano-webmcp-decisions-api) *(natzir.com)*
  > \*\*Under-the-hood schema compilation:\*\* Details how text passages and question criteria are formatted internally before feeding into engines like \*EmbeddingGemma\*, \*Laya\*, or local bi-encoder models \*\*Benchmark observatio...
- [mintec.co](https://mintec.co/blog/chrome-157-decisions-api-semantic-if) *(mintec.co)*
  > \*\*Source:\*\* Mintec Blog \*\*Summary:\*\* A architectural review comparing classic client-side rule engines (JavaScript \`if/else\`, regex) against on-device decision models
- [surfmind.ai](https://surfmind.ai/blog/ai-decision-models-browser-automation) *(surfmind.ai)*
  > \*\*Trade-off Analysis:\*\* While decision models introduce slight probabilistic variance, their low latency compared to full LLM generation makes them a sweet spot for interactive UI micro-decisions Developers and web archi...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17641.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > Re: \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Decisions API Rick Byers Thu, 01 Oct 2026 22:22:34 -0700 This is very exciting, thanks for sha...
- [\[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17639.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Decisions API Mike Wasserman Thu, 01 Oct 2026 13:04:07 -0700 Contact emails \[email&#160;protected\] , \[...
- [Re: \[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17648.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > Re: \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Decisions API 'Etienne Noël' via blink-dev Fri, 02 Oct 2026 13:13:45 -0700 Hi Rick, Our focus ...
- [Re: \[blink-dev\] Intent to Prototype: Decisions API](http://www.mail-archive.com/blink-dev@chromium.org/msg17649.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5155080092385280`)*
  > Re: \[blink-dev\] Intent to Prototype: Decisions API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Decisions API Rick Byers Fri, 02 Oct 2026 15:32:24 -0700 Makes sense, thanks Etienne! Rick On ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/GoogleChromeLabs/web-ai-demos) *(github.com)*
- [\[Add Resource\] Building Interfaces That Understand What We Want to Do (Decisions API Article & 3 Interactive Demos) · Issue #12 · webmachinelearning/awesome-built-in-ai · GitHub](https://github.com/webmachinelearning/awesome-built-in-ai/issues/12) *(github.com)*
- [Order of returned probabilities array · Issue #6 · explainers-by-googlers/decisions-api · GitHub](https://github.com/explainers-by-googlers/decisions-api/issues/6) *(github.com)*
- [Update README to reflect API name change, update polyfill links by tomayac · Pull Request #4 · explainers-by-googlers/decisions-api · GitHub](https://github.com/explainers-by-googlers/decisions-api/pull/4) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Decisions API Demo](https://web-ai.studio/playgrounds/decisions)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 8 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (6 found, 0 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

---

