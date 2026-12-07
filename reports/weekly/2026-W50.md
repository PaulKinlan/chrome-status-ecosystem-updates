# 🌐 Chrome Web Platform Ecosystem Report — 2026-W50

> **Generated on:** 2026-12-07 | **Target Milestones:** Chrome 156, 157, 158, 159, 160
> **Search Engine:** Gemini (Google Grounded) + BRAVE | **Analysis Model:** Google Gemini (gemini-3.8-flash) | **AI synthesis:** 82 of 82 features
> **Momentum:** Momentum is the change in footprint since about four weeks ago, in tiers relative to the other features (69 of 82 features have an earlier number to compare with).

## 📊 Executive Snapshot

| Metric | Count | Description |
| :--- | :--- | :--- |
| **Features Tracked** | `82` | APIs & platform features analyzed across milestones |
| **High Ecosystem Momentum** | `10` | Features in the highest momentum tier (see Methodology) |
| **Multi-Engine Consensus** | `30` | Broad alignment across Chromium, Gecko, and WebKit |
| **Contested / Concerns** | `6` | Features with open vendor or security/privacy objections |
| **New Mentions This Week** | `433` | Net new articles, discussions, or standards updates |

## ⚡ Week-over-Week Ecosystem Deltas

### 🚀 Momentum Shifts

- [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement): Shifted from *Moderate* to **High** momentum
- [Compression dictionary transport Updates](#4895435813683200-compression-dictionary-transport-updates): Shifted from *Moderate* to **High** momentum
- [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt): Shifted from *Moderate* to **High** momentum
- [Remove FencedFrame element and window.fence APIs](#6366274495053824-remove-fencedframe-element-and-windowfence-apis): Shifted from *Moderate* to **High** momentum
- [SVG textPath side attribute](#5422782593761280-svg-textpath-side-attribute): Shifted from *Emerging* to **High** momentum
- [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget): Shifted from *Quiet* to **High** momentum
- [CSS text-overflow: &lt;string&gt; value](#6294595288825856-css-text-overflow-string-value): Shifted from *Moderate* to **High** momentum
- [Disconnect WebSockets on BFCache entry](#5068439115923456-disconnect-websockets-on-bfcache-entry): Shifted from *Moderate* to **High** momentum
- [WebTransport Datagram writable streams and prioritization](#5183354944225280-webtransport-datagram-writable-streams-and-prioritization): Shifted from *Emerging* to **Moderate** momentum
- [Avoid caching module failures](#5214647044145152-avoid-caching-module-failures): Shifted from *High* to **Moderate** momentum
- [WebTransport connection statistics](#5120203192139776-webtransport-connection-statistics): Shifted from *Emerging* to **Moderate** momentum
- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive): Shifted from *High* to **Moderate** momentum
- [HTML install element](#5152834368700416-html-install-element): Shifted from *High* to **Moderate** momentum
- [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset): Shifted from *High* to **Moderate** momentum
- [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value): Shifted from *Quiet* to **Moderate** momentum
- [Web haptics JavaScript API](#5167864517623808-web-haptics-javascript-api): Shifted from *Quiet* to **Moderate** momentum
- [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods): Shifted from *Quiet* to **Moderate** momentum
- [Overscroll Areas](#5261280285949952-overscroll-areas): Shifted from *Emerging* to **Moderate** momentum
- [Local network access restrictions](#5152728072060928-local-network-access-restrictions): Shifted from *Quiet* to **Moderate** momentum
- [IndexedDB: SQLite backend](#5161589557821440-indexeddb-sqlite-backend): Shifted from *Emerging* to **Moderate** momentum
- [CORS enforcement for Background Fetch](#6210300985606144-cors-enforcement-for-background-fetch): Shifted from *Emerging* to **Moderate** momentum
- [Expose ProgressEvent in service workers](#5069584943153152-expose-progressevent-in-service-workers): Shifted from *Emerging* to **Moderate** momentum
- [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type): Shifted from *High* to **Emerging** momentum
- [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers): Shifted from *Moderate* to **Emerging** momentum
- [WebTransport receive stream](#5109912169480192-webtransport-receive-stream): Shifted from *Quiet* to **Emerging** momentum
- [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization): Shifted from *Moderate* to **Emerging** momentum
- [object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](#4886345347629056-object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed): Shifted from *Moderate* to **Emerging** momentum
- [OfflineAudioContext incremental rendering](#5109900936085504-offlineaudiocontext-incremental-rendering): Shifted from *Moderate* to **Emerging** momentum
- [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max): Shifted from *Quiet* to **Emerging** momentum
- [Ship anchor-visible and anchor-valid, and deprecate the plural versions](#5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions): Shifted from *Quiet* to **Emerging** momentum
- [Web Install API](#5183481574850560-web-install-api): Shifted from *Moderate* to **Emerging** momentum
- [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes): Shifted from *Moderate* to **Emerging** momentum
- [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer): Shifted from *Moderate* to **Emerging** momentum
- [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams): Shifted from *Quiet* to **Emerging** momentum
- [WebTransport congestion control](#5180947573112832-webtransport-congestion-control): Shifted from *Moderate* to **Quiet** momentum
- [CSS corner shorthand properties ](#5152215540039680-css-corner-shorthand-properties-): Shifted from *Emerging* to **Quiet** momentum
- [CSS flow-start and flow-end alignment keywords](#5069051687731200-css-flow-start-and-flow-end-alignment-keywords): Shifted from *Emerging* to **Quiet** momentum
- [WebTransport headers and responseHeaders](#5194104408506368-webtransport-headers-and-responseheaders): Shifted from *Moderate* to **Quiet** momentum
- [WebTransport draining](#6427766428925952-webtransport-draining): Shifted from *Emerging* to **Quiet** momentum
- [Language Detector API on Android](#5087964794322944-language-detector-api-on-android): Shifted from *Moderate* to **Quiet** momentum
- [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export): Shifted from *Moderate* to **Quiet** momentum
- [Support for WebHID](#5172464636133376-support-for-webhid): Shifted from *High* to **Quiet** momentum
- [CSS position-visibility:anchor{s}-valid](#5136856479039488-css-position-visibilityanchors-valid): Shifted from *Moderate* to **Quiet** momentum
- [WebRTC Diagnostic Logging API](#5091582546149376-webrtc-diagnostic-logging-api): Shifted from *Moderate* to **Quiet** momentum
- [HTML-in-canvas](#5172548013916160-html-in-canvas): Shifted from *Moderate* to **Quiet** momentum

### 📰 Net New Publications & Discussions

- [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement): +5 article(s)
- [Compression dictionary transport Updates](#4895435813683200-compression-dictionary-transport-updates): +3 article(s)
- [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt): +8 article(s)
- [Remove FencedFrame element and window.fence APIs](#6366274495053824-remove-fencedframe-element-and-windowfence-apis): +8 article(s)
- [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode): +4 article(s)
- [SVG textPath side attribute](#5422782593761280-svg-textpath-side-attribute): +9 article(s)
- [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget): +13 article(s)
- [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab): +5 article(s)
- [CSS text-overflow: &lt;string&gt; value](#6294595288825856-css-text-overflow-string-value): +8 article(s)
- [Disconnect WebSockets on BFCache entry](#5068439115923456-disconnect-websockets-on-bfcache-entry): +3 article(s)

### ✨ Newly Tracked Features

- [Global Privacy Control in Chrome](#6471593202155520-global-privacy-control-in-chrome) (Chrome 157, Enabled by default)
- [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](#5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) (Chrome 160, Enabled by default)

---

## 📋 Features Index

| Feature | Milestone | Category | Momentum | Consensus | Week Delta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Connection Allowlists - Embedded Enforcement](#5657801797009408-connection-allowlists-embedded-enforcement) | Chrome 157 | `Origin trial` | **High** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [Compression dictionary transport Updates](#4895435813683200-compression-dictionary-transport-updates) | Chrome 156 | `Enabled by default` | **High** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [Deprecate and remove XSLT](#4709671889534976-deprecate-and-remove-xslt) | Chrome 158 | `Stepped rollout` | **High** | Multi-Engine Consensus | ⚡ +8 art / +0 msgs |
| [Remove FencedFrame element and window.fence APIs](#6366274495053824-remove-fencedframe-element-and-windowfence-apis) | Chrome 156 | `Deprecated` | **High** | Chromium-Led | ⚡ +8 art / +0 msgs |
| [Capability Elements Icon-only mode](#5107682460696576-capability-elements-icon-only-mode) | Chrome 160 | `Enabled by default` | **High** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [SVG textPath side attribute](#5422782593761280-svg-textpath-side-attribute) | Chrome 158 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +9 art / +0 msgs |
| [Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](#5138797158334464-web-bluetooth-make-bluetoothremotegattserver-an-eventtarget) | Chrome 157 | `Enabled by default` | **High** | Contested / Concerns Raised | ⚡ +13 art / +0 msgs |
| [Opening links in a split tab](#5136319775899648-opening-links-in-a-split-tab) | Chrome 160 | `Origin trial` | **High** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [CSS text-overflow: &lt;string&gt; value](#6294595288825856-css-text-overflow-string-value) | Chrome 157 | `Enabled by default` | **High** | Multi-Engine Consensus | ⚡ +8 art / +0 msgs |
| [Disconnect WebSockets on BFCache entry](#5068439115923456-disconnect-websockets-on-bfcache-entry) | Chrome 157 | `Stepped rollout` | **High** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [WebTransport Datagram writable streams and prioritization](#5183354944225280-webtransport-datagram-writable-streams-and-prioritization) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Avoid caching module failures](#5214647044145152-avoid-caching-module-failures) | Chrome 156 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [WebTransport connection statistics](#5120203192139776-webtransport-connection-statistics) | Chrome 160 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +12 art / +0 msgs |
| [CSS pseudo-class for navigation source element](#6327898878377984-css-pseudo-class-for-navigation-source-element) | Chrome 156 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](#5188639100370944-mediasession-return-promiseundefined-from-setmicrophoneactive-and-setcameraactive) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +10 art / +0 msgs |
| [CSS random() function](#5324559251275776-css-random-function) | Chrome 156 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [HTML install element](#5152834368700416-html-install-element) | Chrome 158 | `Enabled by default` | **Moderate** | Contested / Concerns Raised | ⚡ +7 art / +0 msgs |
| [CSS text-decoration-inset](#5178263526834176-css-text-decoration-inset) | Chrome 157 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [SpeechRecognitionResult Timestamps (WebSpeech API)](#5811907077472256-speechrecognitionresult-timestamps-webspeech-api) | Chrome 159 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +1 art / +0 msgs |
| [Deprecate and stop firing events during subframe removal](#5754395122860032-deprecate-and-stop-firing-events-during-subframe-removal) | Chrome 156 | `In developer trial (Behind a flag)` | **Moderate** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [AccentColor & AccentColorText follows accent-color value](#6207138742534144-accentcolor-accentcolortext-follows-accent-color-value) | Chrome 159 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [Regular Expression Buffer Boundaries](#5187917373898752-regular-expression-buffer-boundaries) | Chrome 160 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [Web haptics JavaScript API](#5167864517623808-web-haptics-javascript-api) | Chrome 156 | `In developer trial (Behind a flag)` | **Moderate** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Renewed HTML insertion&streaming methods](#5054329641893888-renewed-html-insertionstreaming-methods) | Chrome 157 | `Enabled by default` | **Moderate** | Partial Multi-Engine Interest | ⚡ +9 art / +0 msgs |
| [Overscroll Areas](#5261280285949952-overscroll-areas) | Chrome 157 | `Origin trial` | **Moderate** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [Local network access restrictions](#5152728072060928-local-network-access-restrictions) | Chrome 156 | `Stepped rollout` | **Moderate** | Partial Multi-Engine Interest | ⚡ +7 art / +0 msgs |
| [IndexedDB: SQLite backend](#5161589557821440-indexeddb-sqlite-backend) | Chrome 156 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [CORS enforcement for Background Fetch](#6210300985606144-cors-enforcement-for-background-fetch) | Chrome 157 | `Enabled by default` | **Moderate** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [Expose ProgressEvent in service workers](#5069584943153152-expose-progressevent-in-service-workers) | Chrome 157 | `Enabled by default` | **Moderate** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [Enhanced Canvas TextMetrics](#5075532483657728-enhanced-canvas-textmetrics) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [Web Authentication Conditional UI Passive Mode](#5068149209825280-web-authentication-conditional-ui-passive-mode) | Chrome 159 | `Origin trial` | **Emerging** | Chromium-Led | ⚡ +7 art / +0 msgs |
| [Shared MessagePort for AudioWorklet](#5079784523694080-shared-messageport-for-audioworklet) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +9 art / +0 msgs |
| [WebTransport Datagram readable stream type](#5148774971342848-webtransport-datagram-readable-stream-type) | Chrome 159 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [Scroll snap for single-axis scroll containers](#5086608215900160-scroll-snap-for-single-axis-scroll-containers) | Chrome 159 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +7 art / +0 msgs |
| [WebTransport receive stream](#5109912169480192-webtransport-receive-stream) | Chrome 159 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [WebTransportError API alignment and serialization](#5158277221580800-webtransporterror-api-alignment-and-serialization) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | — |
| [object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](#4886345347629056-object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed) | Chrome 158 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +4 art / +0 msgs |
| [Source Specific Multicast for Direct Sockets API](#6208452397498368-source-specific-multicast-for-direct-sockets-api) | Chrome 158 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](#5124748525830144-serviceworker-static-routing-distinct-typeerror-message-for-cancelled-race-network-and-fetch-handler-fetch-requests) | Chrome 159 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [Permissions Policy: focus-without-user-activation](#5179186249465856-permissions-policy-focus-without-user-activation) | Chrome 158 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [CSSImportRule.styleSheet ](#5123480866783232-cssimportrulestylesheet-) | Chrome 159 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [Long Animation Frames style and layout duration](#5171478175809536-long-animation-frames-style-and-layout-duration) | Chrome 157 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [OfflineAudioContext incremental rendering](#5109900936085504-offlineaudiocontext-incremental-rendering) | Chrome 158 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +7 art / +0 msgs |
| [Single-axis scroll containers](#5067363861004288-single-axis-scroll-containers) | Chrome 156 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +4 art / +0 msgs |
| [WebGPU: atomic-vec2u-min-max](#4882016087703552-webgpu-atomic-vec2u-min-max) | Chrome 157 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [Ship anchor-visible and anchor-valid, and deprecate the plural versions](#5136123851571200-ship-anchor-visible-and-anchor-valid-and-deprecate-the-plural-versions) | Chrome 157 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +6 art / +0 msgs |
| [Web Install API](#5183481574850560-web-install-api) | Chrome 158 | `Enabled by default` | **Emerging** | Contested / Concerns Raised | ⚡ +4 art / +1 msgs |
| [Prerendering cross-origin iframes](#5112398709129216-prerendering-cross-origin-iframes) | Chrome 159 | `Enabled by default` | **Emerging** | Chromium-Led | — |
| [Add javascriptURLs option to SanitizerConfig and Sanitizer](#5169798320357376-add-javascripturls-option-to-sanitizerconfig-and-sanitizer) | Chrome 159 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +4 art / +0 msgs |
| [WebTransport anticipated concurrent incoming streams](#5089961022980096-webtransport-anticipated-concurrent-incoming-streams) | Chrome 158 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Global Privacy Control in Chrome](#6471593202155520-global-privacy-control-in-chrome) | Chrome 157 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ✨ New |
| [RTP Header Extension Encryption](#5177732519559168-rtp-header-extension-encryption) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +12 art / +0 msgs |
| [Prompt API Sampling Mode](#6325545693478912-prompt-api-sampling-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Contested / Concerns Raised | ⚡ +6 art / +0 msgs |
| [SVG Path Data API](#4787972240179200-svg-path-data-api) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +9 art / +0 msgs |
| [Deprecate and remove WebRTC peer connection method](#5160724576993280-deprecate-and-remove-webrtc-peer-connection-method) | Chrome 160 | `Deprecated` | **Emerging** | Multi-Engine Consensus | ⚡ +6 art / +0 msgs |
| [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](#5177569273053184-web-bluetooth-bluetoothremotegattservermaxwritewithoutresponsesize) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +2 art / +0 msgs |
| [Spec-compliant XML MIME type detection](#5092584283308032-spec-compliant-xml-mime-type-detection) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +5 art / +0 msgs |
| [CSSPseudoElement.selectorText](#5071155760332800-csspseudoelementselectortext) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +8 art / +0 msgs |
| [Canvas2D tone mapping](#5077164932333568-canvas2d-tone-mapping) | Chrome 160 | `Enabled by default` | **Emerging** | Partial Multi-Engine Interest | ⚡ +12 art / +0 msgs |
| [SharedWorkerConnectEventEmptyStringData](#5142074717503488-sharedworkerconnecteventemptystringdata) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +8 art / +0 msgs |
| [WebAppLaunch: user activation on focus-existing launch delivery](#5191118118584320-webapplaunch-user-activation-on-focus-existing-launch-delivery) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ⚡ +5 art / +0 msgs |
| [Case-sensitive anchor name matching in quirks mode](#5085237991309312-case-sensitive-anchor-name-matching-in-quirks-mode) | Chrome 160 | `Enabled by default` | **Emerging** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](#5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) | Chrome 160 | `Enabled by default` | **Emerging** | Chromium-Led | ✨ New |
| [WebTransport congestion control](#5180947573112832-webtransport-congestion-control) | Chrome 159 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [WebGPU: WGSL Fragment Depth](#5663304168112128-webgpu-wgsl-fragment-depth) | Chrome 156 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [WebTransport reliability attributes](#5094058497277952-webtransport-reliability-attributes) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [CSS corner shorthand properties ](#5152215540039680-css-corner-shorthand-properties-) | Chrome 160 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [Background layer count independence ](#5144333908049920-background-layer-count-independence-) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [CSS flow-start and flow-end alignment keywords](#5069051687731200-css-flow-start-and-flow-end-alignment-keywords) | Chrome 158 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [Popup Capability Delegation](#5091965583622144-popup-capability-delegation) | Chrome 157 | `In developer trial (Behind a flag)` | **Quiet** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [WebTransport headers and responseHeaders](#5194104408506368-webtransport-headers-and-responseheaders) | Chrome 156 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +3 art / +0 msgs |
| [CSS Custom Highlight Universal Selector ::highlight(\*)](#5174965228929024-css-custom-highlight-universal-selector-highlight) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [Decisions API](#5155080092385280-decisions-api) | Chrome 157 | `In developer trial (Behind a flag)` | **Quiet** | Chromium-Led | ⚡ +6 art / +0 msgs |
| [Media element pseudo-classes](#5068277495758848-media-element-pseudo-classes) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +5 art / +0 msgs |
| [WebTransport draining](#6427766428925952-webtransport-draining) | Chrome 158 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +1 art / +0 msgs |
| [Language Detector API on Android](#5087964794322944-language-detector-api-on-android) | Chrome 157 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | — |
| [WebTransport keying material export](#4860330806214656-webtransport-keying-material-export) | Chrome 159 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +3 art / +0 msgs |
| [Use scroll-snap-type: pair to snap to a single element](#5124378896498688-use-scroll-snap-type-pair-to-snap-to-a-single-element) | Chrome 156 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +2 art / +0 msgs |
| [Support for WebHID](#5172464636133376-support-for-webhid) | Chrome 158 | `Enabled by default` | **Quiet** | Contested / Concerns Raised | ⚡ +16 art / +0 msgs |
| [CSS position-visibility:anchor{s}-valid](#5136856479039488-css-position-visibilityanchors-valid) | Chrome 157 | `Enabled by default` | **Quiet** | Multi-Engine Consensus | ⚡ +4 art / +0 msgs |
| [WebRTC Diagnostic Logging API](#5091582546149376-webrtc-diagnostic-logging-api) | Chrome 156 | `Enabled by default` | **Quiet** | Chromium-Led | ⚡ +3 art / +0 msgs |
| [HTML-in-canvas](#5172548013916160-html-in-canvas) | Chrome 157 | `Enabled by default` | **Quiet** | Partial Multi-Engine Interest | ⚡ +4 art / +1 msgs |

---

## 🔍 Feature Ecosystem Deep Dives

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

- **Momentum:** **High** (+250 points since 2026-11-02; footprint 440 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Connection Allowlists Embedded Enforcement WICG Chrome"`, `"Connection Allowlists Mozilla WebKit standards position"`
- **Analysis:** Connection Allowlists — Embedded Enforcement extends Chromium's network egress firewall to nested contexts like iframes and workers, allowing parent contexts to enforce strict outbound request limits on embedded content. While base Connection Allowlists shipped in Chromium 152, Embedded Enforcement is currently in Chrome 157 Origin Trials. Broader engine consensus is promising, with Mozilla holding a positive standards position, though non-Chromium browsers have not yet shipped an implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams securing untrusted embedded content should test Embedded Enforcement in Chrome 157 Origin Trials using the report-only header mode. However, teams must maintain traditional Content Security Policy \`connect-src\` directives as a baseline fallback for browsers without Connection Allowlist support.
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
  > \*\*Connection Allowlists\*\* is a security standard designed to act as an in-browser egress firewall Unlike traditional Content Security Policy (CSP), it covers channels like WebRTC, DNS prefetch, WebTransport, navigations,...
- [Connection-Allowlist header, syntax and browser support \| CentralCSP](https://centralcsp.com/en/docs/web-security/policies/connection-allowlist) *(centralcsp.com)*
  > \*\*Connection Allowlists\*\* is a security standard designed to act as an in-browser egress firewall Outlines immediate vendor support for violation reporting via the browser's \`Reporting-Endpoints\` infrastructure
- [daily.dev](https://daily.dev/posts/connection-allowlists-secure-your-web-application-s-network-access-3kjg4t73n) *(daily.dev)*
  > Delivered via HTTP response headers (\`Connection-Allowlist\`), it allows servers to define explicit URL patterns (using standardized \`URLPattern\` syntax) Unlike traditional Content Security Policy (CSP), it covers channel...
- [conquense.dev](https://www.conquense.dev/en/news/chrome-connection-allowlists-network-boundaries-for-web-apps) *(conquense.dev)*
  > Delivered via HTTP response headers (\`Connection-Allowlist\`), it allows servers to define explicit URL patterns (using standardized \`URLPattern\` syntax) \*\*Network-Layer Defense-in-Depth:\*\* Connection Allowlists complemen...
- [chromestatus.com](https://chromestatus.com/feature/5175745573945344) *(chromestatus.com)*
  > Delivered via HTTP response headers (\`Connection-Allowlist\`), it allows servers to define explicit URL patterns (using standardized \`URLPattern\` syntax) restricting where a document or worker can send outbound network re...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QHhBWQ0oUrA) *(groups.google.com)*
  > \*\*Embedded Enforcement\*\* extends this concept to nested contexts (like \`&lt;iframe&gt;\` elements and nested workers)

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

- [github.com](https://github.com/mozilla/standards-positions/issues/1322) *(github.com)*
- [Connection Allowlists · Issue #1424 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1424) *(github.com)*
- [Connection Allowlists – Embedded Enforcement · Issue #44 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/44) *(github.com)*
- [GitHub - WICG/connection-allowlists · GitHub](https://github.com/WICG/connection-allowlists) *(github.com)*
- [Add redirect for connection-allowlists by tidoust · Pull Request #31 · WICG/wicg.github.io · GitHub](https://github.com/WICG/wicg.github.io/pull/31) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (48 found across 12 planned queries, 30 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 14 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (6 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

---

<a id="4895435813683200-compression-dictionary-transport-updates"></a>
### [Compression dictionary transport Updates](https://chromestatus.com/feature/4895435813683200)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/4895435813683200](https://chromestatus.com/feature/4895435813683200) · [chromestatuslite.com/feature/4895435813683200](https://chromestatuslite.com/feature/4895435813683200)
- **Specification:** [https://github.com/whatwg/html/pull/11620](https://github.com/whatwg/html/pull/11620)
- **Chromium Bug:** [https://issues.chromium.org/issues/40255884](https://issues.chromium.org/issues/40255884)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/compression-dictionary-transport) (Chrome: `130`, Firefox: `161`, Safari: `—`) · *group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

#### 📝 Overview

When fetching rel=compression-dictionary links:  - Use "compression-dictionary" as request destination. - Properly set request's mode, credentials, referrer and referrerpolicy. - Take into account crossorigin and referrer attributes form &lt;link rel="compression-dictionary"&gt;.

> **Motivation:** Compression Dictionary Transport was shipped in Chromium 130. Recently Mozilla and Igalia worked on some implementation in Firefox and WebKit, quite a bunch of tests have been added and the spec has been updated. This intent to ship is to catch up with the latest changes.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **High** (+230 points since 2026-11-02; footprint 350 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Positive**
- **Analysis:** Compression Dictionary Transport (standardized under RFC 9842) has rapidly evolved into a major cross-browser web performance standard, with Chrome shipping initial support in version 130 and Firefox enabling it by default in version 161. The Chrome 156 update aligns implementation details for \`&lt;link rel="compression-dictionary"&gt;\` with recent WHATWG HTML and Fetch specification updates, establishing the dedicated \`compression-dictionary\` request destination and honoring element-level CORS, referrer, and credential attributes. Real-world deployments by major web properties demonstrate dramatic payload reductions—often between 23% and 70% on repeat visits—solidifying strong engine and ecosystem consensus.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should implement Compression Dictionary Transport as a progressive enhancement today by serving \`Use-As-Dictionary\` headers on frequently updated, cacheable static bundles. When explicitly pre-fetching dictionaries using \`&lt;link rel="compression-dictionary"&gt;\`, ensure appropriate \`crossorigin\` and \`referrerpolicy\` attributes are set, while relying on automatic content-encoding negotiation to fall back safely to standard Brotli or Zstandard for unsupported browsers.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Compression Dictionary Transport in Chrome 156: Ship Only the Diff of Your JavaScript \| Trade Assistance LLC](https://trade-assistance.com/blog/compression-dictionary-transport-delta-updates-chrome-156) *(trade-assistance.com)*
  > \*\*Compression Dictionary Transport\*\* (specified in \*\*RFC 9842\*\*) enables HTTP responses to be compressed against designated external dictionaries (such as a previous version of a JavaScript bundle or a shared HTML templa...
- [rfc-editor.org](https://www.rfc-editor.org/info/rfc9842) *(rfc-editor.org)*
  > \*\*Compression Dictionary Transport\*\* (specified in \*\*RFC 9842\*\*) enables HTTP responses to be compressed against designated external dictionaries (such as a previous version of a JavaScript bundle or a shared HTML templa...
- [Improving Google Search with Compression Dictionaries  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/search-compression-dictionaries) *(developer.chrome.com)*
  > \*Overview:\* Details how Google Search and YouTube were early adopters of Compression Dictionary Transport With major performance wins demonstrated by Google Search and YouTube, and with RFC 9842 finalized, developer tool...
- [chrome.com](https://developer.chrome.com/blog/search-compression-dictionaries?hl=en) *(developer.chrome.com)*
  > \*Overview:\* Details how Google Search and YouTube were early adopters of Compression Dictionary Transport \*Key Insights:\* For Google Search results, an automated pipeline generates a shared Brotli dictionary representing...
- [Dictionary Compression is finally here, and it's ridiculously good](https://httptoolkit.com/blog/dictionary-compression-performance-zstd-brotli) *(httptoolkit.com)*
  > \*Overview:\* Details how Google Search and YouTube were early adopters of Compression Dictionary Transport This dropped Google Search HTML payload sizes by nearly \*\*50%\*\*
- [Supercharge compression efficiency with shared dictionaries  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/shared-dictionary-compression) *(developer.chrome.com)*
  > \*Overview:\* A comprehensive tutorial on implementing \`Use-As-Dictionary\`, \`Available-Dictionary\`, and \`Dictionary-ID\` HTTP headers

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:1...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Se...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 20...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17661.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11620`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Alex Russell Wed, 07 Oct 202...

#### 📚 Platform Documentation & References

- [Update documentation for compression dictionary transport · Issue #875 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/875) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary) *(developer.mozilla.org)*
- [Compression Dictionary Transport - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Compression_dictionary_transport) *(developer.mozilla.org)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [content/files/en-us/web/http/guides/compression\_dictionary\_transport/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/guides/compression_dictionary_transport/index.md?plain=1) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `compression-dictionary-transport` on [wpt.fyi](https://wpt.fyi/results?q=feature:compression-dictionary-transport) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.12% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/315))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 31 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "compression-dictionary-transport", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "compression-dictionary-transport": no stable pass rate for Chrome yet)*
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

- **Momentum:** **High** (+210 points since 2026-11-09; footprint 1013 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** Client-side XSLT v1.0, frozen in browsers since 1999, is being systematically removed across all major browser engines to eliminate high-risk memory safety attack surfaces in underlying libraries like libxslt. Chromium disabled native XSLT in Chrome 158, with Mozilla Firefox and Apple WebKit aligned on deprecation and planned removal. Although usage hovers between 0.01% and 0.05% of page loads, browser vendors reached consensus that eliminating the persistent security vulnerability outweighs the maintenance burden and niche web breakage.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should migrate client-side XSLT stylesheets immediately to server-side pre-rendering (transforming XML to HTML before delivery) or adopt WebAssembly-based XSLT polyfills. Organization administrators can temporarily leverage enterprise control policies or browser extension polyfills to maintain legacy intranet tools while completing site migrations.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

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
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > Client-side XSLT v1.0 was standardized in 1999 While the spec evolved to v2.0 and v3.0 outside the browser, browser-native support remained frozen at v1.0
- [Chrome is removing XSLT on November 17, 2026: what breaks and what to do \| XSLT Playground](https://xsltplayground.com/blog/posts/chrome-removing-xslt-what-to-do) *(xsltplayground.com)*
  > The primary driver for removal is \*\*security\*\* Browser engines rely on complex C codebases—primarily \`libxslt\`—to parse transformations. \`libxslt\` went unmaintained for a period in 2025 and has a history of memory-safety...
- [minervawebdevelopment.com](https://minervawebdevelopment.com/blog/chrome-xslt-removal-sitemap) *(minervawebdevelopment.com)*
  > The primary driver for removal is \*\*security\*\* Given that client-side XSLT accounts for only ~0.02% of page loads, maintaining this large attack surface in browser engines is no longer justified
- [browsers.to](https://browsers.to/news/chrome-xslt-removal-feeds) *(browsers.to)*
  > Chromium, Mozilla (Gecko), and Apple (WebKit) aligned on removing client-side XSLT \*\*Server-Side Transformation (Recommended):\*\* Transform XML into standard HTML using server-side runtimes (Node.js, Python, PHP, or Java)...

#### 🔗 Inbound Citations & Reverse Links

- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your ses...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -070...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor/XSLTProcessor) *(developer.mozilla.org)*
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com)*
- [Re: Issue #11523 Removal of XSLT from the web platform · Issue #12103 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12103) *(github.com)*
- [1990759 - Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) *(bugzilla.mozilla.org)*
- [2025067 - (CVE-2026-6771) CSP strict-dynamic bypass: XSLT loads exempt from strict-dynamic enforcement, allowing same-origin stylesheet loading when host sources should be ignored](https://bugzilla.mozilla.org/show_bug.cgi?id=2025067) *(bugzilla.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 57.1% · Edge 76.2% · Firefox 85.7% · Safari 90.5%; experimental: Chrome 61.9% · Edge 57.1% · Firefox 85.7% · Safari 95.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 10 planned queries, 41 verified) · `Google Search Grounding (gemini-3.8-flash)` (16 found, 15 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 2 verified) · `Hacker News Algolia` (3 found, 3 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (6 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "xslt", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "xslt": Chrome 57.1% passing (stable))*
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

- **Momentum:** **High** (+210 points since 2026-11-02; footprint 440 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Analysis:** Following Chrome's decision to maintain third-party cookies and retire Privacy Sandbox ad APIs like Protected Audience, Chromium is systematically deprecating and removing the \`&lt;fencedframe&gt;\` element and \`window.fence\` APIs. The deprecation plan executes via an initial API stubbing phase in Chrome 156 to avoid runtime JavaScript exceptions, followed by a full removal in Chrome 157 where \`&lt;fencedframe&gt;\` elements resolve to \`HTMLUnknownElement\`. Since Gecko and WebKit never shipped fenced frames, this removal restores full cross-browser convergence around standard partitioned \`&lt;iframe&gt;\` elements.

**Key Recommendations & Takeaways:**
- Actionable Advice: Engineering teams should immediately audit their frontend code to remove references to \`&lt;fencedframe&gt;\`, \`window.fence\`, and \`FencedFrameConfig\` calls. Embedded cross-site content should be updated to standard \`&lt;iframe&gt;\` tags using standard security boundaries like CSP frame-ancestors and storage partitioning mechanisms like CHIPS.
- Marked for deprecation in Chrome 156. Audit codebases and migrate to modern standard alternatives.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Fenced frames overview  \|  Privacy Sandbox](https://privacysandbox.google.com/private-advertising/fenced-frame) *(privacysandbox.google.com)*
  > The proposed removal of the \`&lt;fencedframe&gt;\` element and \`window.fence\` APIs stems from changes in Google's Privacy Sandbox roadmap \*\*Source:\*\* \*privacysandbox.google.com / developer.chrome.com\*
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo) *(groups.google.com)*
  > Consequently, Chromium proposed a multi-stage deprecation and removal plan \*\*Phase 2 (M157): Removal\*\* — Complete removal via a controlled rollout
- [chromium.org](https://issues.chromium.org/issues/538634423) *(issues.chromium.org)*
  > \*\*Phase 1 (M156): Stubbing\*\* — The \`&lt;fencedframe&gt;\` element, IDL bindings, and \`window.fence\` APIs were replaced with non-functional stubs to prevent JavaScript code from throwing immediate execution errors \*\*Source:\*\* \*W...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v155/remove-fencedframe-element-and-window-fence-apis/conformance) *(chrome-platform-showcase.com)*
  > Unrecognized \`&lt;fencedframe&gt;\` tags in HTML fallback to \`HTMLUnknownElement\` in DOM trees \*\*Feature Detection Nuances:\*\* \`document.createElement('fencedframe')\` no longer returns an instance of \`HTMLFencedFrameElement\`; in...
- [chrome.com](https://developer.chrome.com/docs/privacy-sandbox/status) *(developer.chrome.com)*
  > \*\*Source:\*\* \*privacysandbox.google.com / developer.chrome.com\* \*\*Overview:\*\* Official Privacy Sandbox status tables were updated to reflect that \*\*Fenced Frames\*\*, \*\*Protected Audience\*\*, and \*\*Attribution Reporting\*\* AP...
- [lucamoretti.io](https://lucamoretti.io/journal/fencedframe-element-removal-audit) *(lucamoretti.io)*
  > \*\*Source:\*\* \*Web Developer Blogs & Chromium Bug/Commit Trackers\* \*\*Overview:\*\* Technical blogs breaking down Chrome release updates (M156–M157) highlighted the transition from stubs to complete removal

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17144.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Chromestatus Tue, 11 Aug 202...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17323.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Shar...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17565.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Shar...
- [Fenced frames element removal dev tools issue \[539672121\] - Chromium](https://issues.chromium.org/issues/539672121) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > …Frame API removal feature status entry: &lt;strong&gt;https://chromestatus.com/feature/6366274495053824&lt;/strong&gt; Bug: 539672121 Change-Id: I1862d846d24f3b1bbeeb02ac1d40b98392ede649 Reviewed-on…
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18027.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Mike Taylor ...

#### 📚 Platform Documentation & References

- [Window: fence property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/fence) *(developer.mozilla.org)*
- [&lt;fencedframe&gt; HTML fenced frame element - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fencedframe) *(developer.mozilla.org)*
- [Fenced Frame API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fenced_frame_API) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFencedFrameElement) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/FencedFrameConfig/setSharedStorageContext) *(developer.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (47 found across 12 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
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
- **Analysis:** The Capability Elements Icon-only mode feature introduces the declarative \`displayhint="icon-only"\` attribute for native capability elements like \`&lt;camera&gt;\`, \`&lt;microphone&gt;\`, and \`&lt;geolocation&gt;\`, allowing them to render as compact icon buttons without text. Pushed by Chrome with default enablement in Chrome 160, it solves space constraints in interactive map toolbars and floating video conferencing trays while maintaining browser-mediated anti-spoofing and screen-reader accessibility guarantees. However, cross-browser consensus remains low, with implementation isolated to Chromium while other engine vendors evaluate the broader Page-Embedded Permission Control (PEPC) model.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should implement this feature using progressive enhancement, checking for element and attribute support in JavaScript before rendering declarative capability elements. Teams must maintain traditional fallback flows—such as script-driven permission prompts using \`navigator.mediaDevices.getUserMedia\`—for Safari, Firefox, and non-supporting browsers.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/capability-elements-icon-only-mode/accessibility-and-security-guarantees) *(chrome-platform-showcase.com)*
  > The \*\*Capability Elements Icon-only mode\*\* feature introduces a declarative attribute (\`displayhint="icon-only"\`, previously drafted as \`displaymode="icon-only"\`) for Web Platform Capability Elements, including \`&lt;camera&gt;...
- [substack.com](https://modernwebweekly.substack.com/p/on-device-speech-recognition-in-pwas) *(modernwebweekly.substack.com)*
  > The \*\*Capability Elements Icon-only mode\*\* feature introduces a declarative attribute (\`displayhint="icon-only"\`, previously drafted as \`displaymode="icon-only"\`) for Web Platform Capability Elements, including \`&lt;camera&gt;...
- [google.com](https://issuetracker.google.com/issues/583741580) *(issuetracker.google.com)*
  > This attribute enables browsers to render native capability controls as compact, square icon buttons without visually displayed text Official Web & Chrome Announcements (\*Chrome Platform Status & Chromium Tracker\*)
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-157-capability-elements-permission-ux) *(alexanderburgos.netlify.app)*
  > It provides developers with flexible UI density for space-constrained layouts—such as floating video-conferencing toolbars or interactive map controls Initially tested under \`displaymode="icon-only"\`
- [appspot.com](https://chromiumdash.appspot.com/commit/d1a3494a5a48f4e20e1c1e1b5dd4fd130bdb830f) *(chromiumdash.appspot.com)*
  > Initially tested under \`displaymode="icon-only"\` Initially tested under \`displaymode="icon-only"\`, it was formally standardized as \`displayhint="icon-only"\`
- [\[blink-dev\] Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18011.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Chromestatus Thu, 12 Nov 2026 07:52:26 -0800 Contact ema...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18011.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Capability Elements Icon-only mode Chromestatus Thu, 12 Nov 2026 07:52:26 -0800 Contact ema...
- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Launch: launch/4475538 Chromestatus: &lt;strong&gt;chromestatus.com/feature/5107682460696576&lt;/strong&gt; Bug: 514564817 Change-Id: I1ab1f1d473e2be948891a11337786911da68296f…
- [Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18067.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Chris Harrelson Mon, 23 Nov 2026 13:34:3...
- [\[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18045.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Capability Elements Icon-only mode Vladimir Levin Wed, 18 Nov 2026 09:59:36 -0800 H...
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)* *(Cites: `https://chromestatus.com/feature/5107682460696576`)*
  > Launch: launch/4475538 Chromestatus: &lt;strong&gt;chromestatus.com/feature/5107682460696576&lt;/strong&gt; Bug: 514564817 Change-Id: I1ab1f1d473e2be948891a11337786911da68296f…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mozilla/standards-positions/issues/1392) *(github.com)*
- [Release merge\_pr\_65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_65792) *(github.com)*
- [\[CE\] Set CapabilityElementIconOnlyMode to stable by chromium-wpt-export-bot · Pull Request #65792 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65792) *(github.com)*
- [Capability Element - &lt;usermedia&gt; (former PEPC) · Issue #651 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/651) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `permissions` on [wpt.fyi](https://wpt.fyi/results?q=feature:permissions) (via webstatus.dev) — stable: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 36.8%; experimental: Chrome 68.4% · Edge 68.4% · Firefox 73.7% · Safari 36.8%

#### 🌐 Web-features Group Context

*group-level data: web-features [`permissions`](https://webstatus.dev/features/permissions), shared with 5 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/19))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (49 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "permissions", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "permissions": Chrome 68.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **High** (+140 points since 2026-11-09; footprint 365 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"SVG textPath side attribute webkit gecko firefox safari"`, `"SVG textPath side attribute chrome status"`, `"SVG textPath side Firefox bugzilla WebKit bug"`, `"SVG textPath side attribute caniuse baseline"`
- **Analysis:** The SVG \`&lt;textPath&gt;\` \`side\` attribute is an SVG 2 specification feature that allows developers to toggle text placement along path geometry via \`side="right"\`, resolving a long-standing pain point for rendering text along curved shapes without duplicating or manually inverting path data. Firefox has supported path rendering for \`side\` since version 61 alongside recent DOM additions, Chromium is shipping support in Chrome 158, and WebKit is actively pursuing implementation. This momentum signals that full baseline cross-browser interoperability for modern SVG text positioning is near.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams can begin incorporating \`side="right"\` progressively for circular badges and curved labels, using SVG feature detection or legacy path fallbacks where strict backward compatibility is required. Existing SVG design pipelines should be audited to replace redundant reversed path declarations as cross-browser baseline support solidifies.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed] `Resolution: satisfied`
  > *Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5422782593761280?gate=5533956580704256) *(chromestatus.com)*
  > Setting \`side="right"\` effectively flips the layout direction of the text along the path geometry
- [perfectvector.com](https://perfectvector.com/blog/svg-text-on-path) *(perfectvector.com)*
  > This eliminates a long-standing web design pain point: previously, placing text inside vs. outside a curve (or creating circular badges with text along both top and bottom edges) required duplicating path data in reverse...
- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/5422782593761280?gate=5533956580704256) *(img480-dot-cr-status.appspot.com)*
  > Chrome notes the core motivation: allowing web authors to label both the inside and outside of a shape (like a circular seal) without duplicating path data
- [svglab.app](https://svglab.app/blog/how-to-put-text-on-a-curved-path-in-svg) *(svglab.app)*
  > \*\*Practical Design & Web Badges (PerfectVector / SVG Lab)\*\*: Developer tutorials exploring circular text layout (such as badges, round logos, and dynamic menu curves) discuss \`side="right"\` as a major quality-of-life upd...
- [youtube.com](https://www.youtube.com/watch?v=91A4-iYK1zY) *(youtube.com)*
  > Recent guides highlight how pairing \`side="right"\` with \`startOffset\` allows semantic, screen-reader-accessible SVG text paths that remain responsive and fully editable
- [SVG Text On Path—Part 2 - Vanseo Design](https://vanseodesign.com/web-design/svg-text-on-pathpart-2) *(vanseodesign.com)*
  > \*\*SVG 2 Evolution Analyses (Vanseo Design & Web Blogs)\*\*: Retrospectives on SVG text capabilities emphasize that \`side\` (alongside direct \`d\` attributes on \`&lt;textPath&gt;\`) completes modern SVG text alignment capabilities, ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#16...
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > Chromium shipping plans: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5422782593761280&lt;/strong&gt; · This is an FYI about Chromium&#x27;s planned implementation of the existing SVG2 side attribute on…
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com · 2026-09-22T08:54:28)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to ref...
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > \`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or wi...

#### 📚 Platform Documentation & References

- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [side - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/side) *(developer.mozilla.org)*
- [\`&lt;textPath side="…"&gt;\` SVG attribute · Issue #4478 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 10 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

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

- **Momentum:** **High** (+140 points since 2026-11-02; footprint 320 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** Making BluetoothRemoteGATTServer an EventTarget is an IDL refinement enabled in Chrome 157 that allows web applications to attach standard event listeners directly to GATT server connections. While this enhances event handling for connection-level state changes like maximum write size adjustments, Web Bluetooth overall remains an exclusively Chromium-driven capability. Both WebKit and Mozilla maintain firm opposition to the underlying API due to persistent security, privacy, and hardware independence concerns.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should use standard feature detection and treat Web Bluetooth strictly as a progressive enhancement targeted at Chromium browsers. For cross-browser reliability, applications should maintain native mobile/desktop fallbacks or standalone companion apps.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "It is there now. The JSON is updated every 48 hours. You can tell from the commit log on this repository...."
- Standards Activity (Mozilla): Latest discussion from @qdot: "I do not believe those that would be responsible for management and implementation of WebBluetooth are ready to discuss the viability and company posi..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **13 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Bluetooth](https://github.com/WebKit/standards-positions/issues/570) [closed] `position: oppose`, `concerns: privacy`, `concerns: security`, `topic: device apis`, `topic: app-like capabilities`, `from: Google`, `concerns: device independence`
  > *Latest discussion from @annevk: "It is there now. The JSON is updated every 48 hours. You can tell from the commit log on this repository...."*
- **Mozilla:** [Web Bluetooth](https://github.com/mozilla/standards-positions/issues/95) [closed] `venue: W3C CG`, `position: negative`
  > *Latest discussion from @qdot: "I do not believe those that would be responsible for management and implementation of WebBluetooth are ready to discuss the viability and company posi..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v157/web-bluetooth-make-bluetoothremotegattserver-an-eventtarget/conformance) *(chrome-platform-showcase.com)*
  > The \*\*"Web Bluetooth: Make \`BluetoothRemoteGATTServer\` an \`EventTarget\`"\*\* web platform update modifies the Web Bluetooth API IDL interface so that \`BluetoothRemoteGATTServer\` directly inherits from \`EventTarget\` \*\*IDL C...
- [chromestatus.com](https://chromestatus.com/feature/5138797158334464?gate=6155787868176384) *(chromestatus.com)*
  > The \*\*"Web Bluetooth: Make \`BluetoothRemoteGATTServer\` an \`EventTarget\`"\*\* web platform update modifies the Web Bluetooth API IDL interface so that \`BluetoothRemoteGATTServer\` directly inherits from \`EventTarget\` \*\*What ...
- [appspot.com](https://img136-dot-cr-status.appspot.com) *(img136-dot-cr-status.appspot.com)*
  > \*\*Chrome Platform Status & Chromium Release (Chrome 157)\*\* \*\*Announcement:\*\* Chrome Platform Status officially tracked and shipped \*“Web Bluetooth: Make \`BluetoothRemoteGATTServer\` an \`EventTarget\`”\* in Chrome 157
- [github.io](https://webbluetoothcg.github.io/web-bluetooth) *(webbluetoothcg.github.io)*
  > \*\*Web Bluetooth Community Group Specification (GitHub)\*\* \*\*IDL Change:\*\* The W3C / Web Bluetooth CG specification updated the Web IDL from \`interface BluetoothRemoteGATTServer\` to \`interface BluetoothRemoteGATTServer : E...
- [googleusercontent.com](https://doc-26bg-1o5g-issuetracker.googleusercontent.com/issues/572027347) *(doc-26bg-1o5g-issuetracker.googleusercontent.com)*
  > \*\*MDN Web Docs & Issue Tracker (Documentation Sync)\*\* Google Issue Tracker and MDN documentation initiatives (e.g., Issue #572027347) tracked the documentation updates required across MDN
- [chromestatus.com](https://chromestatus.com/feature/5177569273053184) *(chromestatus.com)*
  > \*\*Companion Feature Highlight: \`maxwritewithoutresponsesizechanged\`\*\* \*\*Chromium Intent to Ship / Dev Blogs:\*\* A primary driver for making \`BluetoothRemoteGATTServer\` an \`EventTarget\` was the addition of the \`maxWriteWit...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17579.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Helm...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > A maxwritewithoutresponsesizechanged event notifies applications when Chrome observes the value change, allowing applications to size chunks without assuming a 20-byte limit.
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17823.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWrite...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17633.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTar...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17935.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5138797158334464`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWrite...

#### 📚 Platform Documentation & References

- [DefinitelyTyped/types/web-bluetooth/index.d.ts at master · DefinitelyTyped/DefinitelyTyped · GitHub](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/web-bluetooth/index.d.ts) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTServer) *(developer.mozilla.org)*
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from David Lechner via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0016.html) *(lists.w3.org)*
- [Weekly hardening: build 11 missing feature demos, fill current-channel critiques, goal-setting fixes by PaulKinlan · Pull Request #21 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/21) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000005% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 8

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

- **Momentum:** **High** (+139 points since 2026-11-16; footprint 345 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The 'Opening links in a split tab' feature is currently undergoing an Origin Trial in Chrome 160, led by Google and Microsoft Edge engineers to give web authors native declarative and imperative controls for side-by-side tab navigation. Developer interest is high as split-tab productivity workflows have become standard across modern desktop browsers. However, official cross-engine standardization remains in early stages within WHATWG discussions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should test side-by-side link capabilities in Chrome 160 origin trials or developer flags to explore split-view user experiences for research and dashboard workflows. All implementations should strictly employ progressive enhancement so that navigation falls back seamlessly to standard full-size tab target behaviors in un-supported browsers.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open] 
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open] `venue: Proposal`, `topic: HTML`, `team: DOM`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > As virtual split-screen (split-tab) functionality has become standard across major desktop browsers (including Chrome, Microsoft Edge, Firefox, Arc, and Vivaldi), users frequently view two pages side-by-side However, the...
- [reddit.com](https://www.reddit.com/r/webdev/comments/1pq832l/split_view_is_so_good_for_webdev) *(reddit.com)*
  > As virtual split-screen (split-tab) functionality has become standard across major desktop browsers (including Chrome, Microsoft Edge, Firefox, Arc, and Vivaldi), users frequently view two pages side-by-side \*\*Productivi...
- [Enhance multitasking extensions with the new Tabs Split View API  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/split-view-api-extensions) *(developer.chrome.com)*
  > \*\*Article\*\*: \*Enhance multitasking extensions with the new Tabs Split View API\* (Chrome for Developers / developer.chrome.com) Details Chrome’s rollout of native browser Split View (introduced starting in Chrome 145) and...
- [januschka.com](https://www.januschka.com/chromium-split-view-links.html) *(januschka.com)*
  > \*\*Article\*\*: \*Ctrl+Alt+Click: Opening Links in Split View\* (by Helmut Januschka) Explores Chromium/Blink internals behind split view navigations
- [google.com](https://chromewebstore.google.com/detail/split-view-open-links-in/homfdecehccfkjlbjihjnpfbcjedmipo) *(chromewebstore.google.com)*
  > \*\*Productivity Gains\*\*: Developers and users strongly welcome native side-by-side link opening for research tools, reference documentation, search results browsing, and side-by-side dashboards
- [youtube.com](https://www.youtube.com/watch?v=SrKnHSj1bLs&vl=en) *(youtube.com)*
  > \*\*Productivity Gains\*\*: Developers and users strongly welcome native side-by-side link opening for research tools, reference documentation, search results browsing, and side-by-side dashboards

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On T...
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs

#### 📚 Platform Documentation & References

- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*
- [Add split view support to \`window.open()\` and a \`windowfeatures\` attribute by mfreed7 · Pull Request #13245 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/13245) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Opening links in a split tab Demo](https://mfreed7.github.io/split-tabs/test/demo.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 11 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **High** (+130 points since 2026-11-09; footprint 415 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS \`text-overflow: &lt;string&gt;\` feature allows developers to replace standard ellipses or hard clips with custom text indicators (such as "(more)" or " →") for single-line inline text truncation. Firefox has supported custom strings since version 9 (2011), Chrome enabled support by default in version 157, and WebKit has merged implementation in recent Safari previews. This broad vendor adoption replaces complex JavaScript DOM-measuring hacks and pseudo-element overlays with clean, native CSS.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers can safely implement custom text-overflow strings today using single-line CSS cascade progressive enhancement—declaring \`text-overflow: ellipsis;\` right before \`text-overflow: " →";\` so non-supporting engines degrade seamlessly. Be mindful to keep custom strings concise to prevent awkward mid-word breaks and avoid using text that implies interactivity.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @jja08111: "https://github.com/WebKit/WebKit/pull/72631 has been merged, so close this issue...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS text-overflow: &lt;string&gt; value](https://github.com/WebKit/standards-positions/issues/710) [closed] `position: support`
  > *Latest discussion from @jja08111: "https://github.com/WebKit/WebKit/pull/72631 has been merged, so close this issue...."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6294595288825856?gate=6302318545993728) *(chromestatus.com)*
  > The \`text-overflow: &lt;string&gt;\` property value allows developers to specify a custom string indicator (e.g., \`" (more)"\`, \`" —"\`, or \`""\`) when single-line inline text is clipped due to container overflow \*\*Official Announ...
- [CSS text-overflow Now Takes Custom Text in Chrome 157. Here's What Works (and What Doesn't) - DEV Community](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > \*\*How it works:\*\* Like \`text-overflow: ellipsis\`, it requires a block/inline-block container with \`white-space: nowrap\` and a non-visible \`overflow\` setting (such as \`hidden\`) \*\*Fallback Strategy:\*\* Demonstrates graceful...
- [Strings in text-overflow: A Win for Truncated Text! \| CSS-Tricks](https://css-tricks.com/css-text-overflow-strings) *(css-tricks.com)*
  > \*\*Browser Support Status:\*\* While Firefox added support for this in Firefox 9 (2011), Chrome introduced native support in \*\*Chrome 157\*\*, with Safari following in Safari 27.3 Beta This broad engine adoption officially br...
- [html.to](https://news.html.to/text-overflow-string-chrome-157) *(news.html.to)*
  > \*\*Browser Support Status:\*\* While Firefox added support for this in Firefox 9 (2011), Chrome introduced native support in \*\*Chrome 157\*\*, with Safari following in Safari 27.3 Beta This broad engine adoption officially br...
- [daily.dev](https://daily.dev/posts/strings-in-text-overflow-a-win-for-truncated-text-5nnb9tlae) *(daily.dev)*
  > \*\*UX Guidance:\*\* Cautions against using string indicators that look like interactive controls (e.g., \`" Click here"\` or \`" Read more"\`), as \`text-overflow\` strings are purely visual and \*\*not clickable\*\*
- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-157-text-overflow-custom-string) *(azeemhassni.com)*
  > \*\*Official Announcements:\*\* Chrome Platform Status outlined the initial \*Intent to Ship\* for Chrome 157, acknowledging that developers previously had to rely on complex JavaScript DOM-measuring logic or absolute-position...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact email...
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Con...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:4...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2...

#### 📚 Platform Documentation & References

- [Evaluate using CSS \`text-overflow: &lt;string&gt;\` value · Issue #8680 · db-ux-design-system/core-web · GitHub](https://github.com/db-ux-design-system/core-web/issues/8680) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [content/files/en-us/web/css/reference/properties/text-overflow/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/css/reference/properties/text-overflow/index.md?plain=1) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `custom-ellipses` on [wpt.fyi](https://wpt.fyi/results?q=feature:custom-ellipses) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 34.8% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 34.8% · Safari 0%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 12 planned queries, 34 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (7 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "custom-ellipses", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "custom-ellipses": Chrome 0% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **High** (+130 points since 2026-11-02; footprint 330 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WHATWG html pull 12349 websocket bfcache"`, `"BackForwardCacheForWebSocketsAllowed"`, `"Disconnect WebSockets on BFCache entry"`, `"bfcache websocket disconnect firefox safari chrome"`
- **Analysis:** The web ecosystem is unifying around unblocking Back/Forward Cache (BFCache) eligibility for pages with active WebSockets by automatically closing open socket connections upon cache entry. Historically, active WebSockets forced browsers to discard cached pages, but standardizing automatic disconnection aligns WebSockets with WebTransport and enables instant back-and-forward navigation. With Chrome and Edge executing a phased rollout and deprecating legacy enterprise override policies by version 157, cross-browser consensus has reached full alignment.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should verify that client application architectures handle standard \`error\` and \`close\` events or check \`pageshow\` (\`event.persisted\`) to trigger automatic WebSocket reconnection upon page restore. Teams maintaining legacy internal applications without reconnection logic should update their WebSocket transport layers before administrative policy overrides are fully retired in Chrome 157.
- Standards Activity (Mozilla): Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/WebKit/standards-positions/issues/648) [open] 
- **Mozilla:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/mozilla/standards-positions/issues/1390) [closed] `venue: WHATWG`, `position: positive`, `topic: API`, `team: Networking`
  > *Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."*

#### 📰 Ecosystem Blogs & Articles

- [Microsoft Edge Browser Policy Documentation BackForwardCacheForWebSocketsAllowed \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/backforwardcacheforwebsocketsallowed) *(learn.microsoft.com)*
  > For legacy enterprise environments, Chrome and Edge introduced the \`BackForwardCacheForWebSocketsAllowed\` policy to preserve the old blocking behavior temporarily, with deprecation scheduled for version 157 \*\*Microsoft E...
- [microsoft.com](https://learn.microsoft.com/ga-ie/deployedge/microsoft-edge-policies/backforwardcacheforwebsocketsallowed) *(learn.microsoft.com)*
  > \*\*Microsoft Edge & Chrome Enterprise Policy:\*\* \`BackForwardCacheForWebSocketsAllowed\`
- [WebSockets and bfcache: Chrome 150 Still Said 'websocket' — jangwook.net Archive](https://jangwook.net/en/blog/en/websocket-bfcache-eligibility-remeasure) *(jangwook.net)*
  > \*\*Developer Blog Post:\*\* \*"WebSockets and bfcache: Chrome 150 Still Said 'websocket'"\* (jangwook.net) \*\*Summary:\*\* An investigation into browser release rollouts and DevTools telemetry APIs (\`notRestoredReasons\`)
- [google.com](https://issuetracker.google.com/issues/472063700/resources) *(issuetracker.google.com)*
  > Previously, this inadvertently blocked millions of site pages from taking advantage of instant back/forward navigation unless developers wrote complex \`pagehide\` connection teardowns
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blin...

#### 🔗 Inbound Citations & Reverse Links

- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window....
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web...
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com · 2026-08-12T17:37:25)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or ...
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blin...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/whatwg/html/issues/12085) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Monitoring_bfcache_blocking_reasons) *(developer.mozilla.org)*
- [Notifications: WebSocket connection blocks pages from back/forward cache (bfcache) eligibility · Issue #45149 · Automattic/jetpack](https://github.com/Automattic/jetpack/issues/45149) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 11 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 4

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

- **Momentum:** **Moderate** (+120 points since 2026-11-09; footprint 370 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransport Datagram writable streams and prioritization feature modernizes unreliable data sending by replacing the legacy single shared writable stream with independent WebTransportDatagramsWritable instances. This allows applications to assign mutable sendGroup and sendOrder priority levels across queued datagrams while enforcing negotiated maximum payload sizes. Enabled by default in Chrome 159 and shipped in Firefox 160, this specification update directly addresses key Interop 2026 criteria for real-time web platform capabilities.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web application teams should adopt progressive enhancement today by feature-detecting typeof transport.datagrams.createWritable === 'function'. When supported, pass sendGroup and sendOrder options to schedule prioritized messages, falling back gracefully to transport.datagrams.writable on legacy browser versions.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/zHAVWwYOEFI/m/i_TGDIZOEAAJ) *(groups.google.com)*
  > The \*\*"WebTransport Datagram writable streams and prioritization"\*\* feature introduces the modernized WebTransport datagram-sending API Previously, the WebTransport Datagram API offered only a single, shared \`writable\` s...
- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280) *(cr-status.appspot.com)*
  > \*\*Source:\*\* \*developer.chrome.com / Chrome Platform Status\* It documents Chromium’s rollout starting in Chrome Dev Trial and shipping around Chrome 159
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > It documents Chromium’s rollout starting in Chrome Dev Trial and shipping around Chrome 159 Reviews how prioritized datagram writables fit alongside other spec updates (such as BYOB byte-stream datagram readers and conge...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \*\*Source:\*\* \*Trade Assistance ("WebTransport Grows Up: Byte-Stream Datagrams, Send Priorities and Congestion Hints")\* Analyzes the dual milestone of Chrome 159 and Firefox 160 updating their WebTransport implementations ...
- [\[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17904.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization 'Vikto...
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17904.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization 'Vikto...
- [\[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17327.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport Datagram writable streams and prioritization ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17940.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritizatio...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17913.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritizatio...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport send groups and send-stream prioritization](http://www.mail-archive.com/blink-dev@chromium.org/msg17961.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183354944225280`)*
  > LGTM1 &gt; &gt; On Fri, Oct 30, 2026 ... WebTransport Datagram writable streams &gt;&gt; and prioritization - Chrome Platform Status &gt;&gt; &lt;&lt;strong&gt;https://chromestatus.com/feature/5183354944225280&lt;/strong&gt;&gt; &gt...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransportdatagramduplexstream/createwritable/index.md?plain=1) *(github.com)*
- [WebTransportDatagramDuplexStream: createWritable() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramDuplexStream/createWritable) *(developer.mozilla.org)*
- [WebTransportSendGroup - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendGroup) *(developer.mozilla.org)*
- [WebTransportDatagramsWritable: sendOrder property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable/sendOrder) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportDatagramsWritable) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 29 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+110 points since 2026-11-02; footprint 300 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The 'Avoid caching module failures' specification update—adopted in WHATWG HTML pull request #10327—revises the module map loading model so that network and HTTP fetch failures are no longer permanently cached. Enabled by default starting in Chrome 156 and backed by implementation commitments in WebKit and Gecko, the change eliminates a long-standing web platform flaw where dropped connections permanently broke module loading. Developers can now programmatically retry dynamic module requests without resorting to manual URL cache-busting hacks.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should build retry logic (such as exponential backoff wrappers) around dynamic \`import()\` calls to handle transient network errors gracefully. While modern browsers handle native re-fetching out of the box, teams supporting legacy browser versions should keep lightweight fallback cache-busting parameters in place until baseline adoption catches up.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Chrome Stops Caching Failed Module Imports: How to Build Real Retry Logic for Lazy-Loaded Code \| Trade Assistance LLC](https://trade-assistance.com/blog/chrome-stops-caching-failed-module-imports-retry-dynamic-import) *(trade-assistance.com)*
  > The \*\*"Avoid caching module failures"\*\* feature represents a fundamental change to how web browsers handle JavaScript ES module fetching in the per-page \*\*module map\*\* Historically, the HTML specification dictated that a...
- [loaiamr.com](https://www.loaiamr.com/blog/retry-failed-dynamic-imports) *(loaiamr.com)*
  > Calling \`import('./chunk.js')\` again will issue a fresh network request \*\*Chrome / Chromium\*\*: Announced in Chrome 155 Beta and shipped stable in \*\*Chrome 156\*\*
- [Dynamic import(): the browser already caches our modules \| Joan León](https://joanleon.dev/en/dynamic-import-module-map) *(joanleon.dev)*
  > \*\*What stays cached\*\*: \*\*Module evaluation errors\*\* (runtime JavaScript syntax or execution exceptions thrown inside the module code when evaluated) remain cached to preserve execution determinism \*\*Source\*\*: \*Joan León ...
- [chrome.com](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > \*\*Chrome / Chromium\*\*: Announced in Chrome 155 Beta and shipped stable in \*\*Chrome 156\*\* \*\*Source\*\*: \*Chrome for Developers\* (\`developer.chrome.com\`)
- [nbellocam.dev](https://nbellocam.dev/blog/module-map-reintentos-text-modules) *(nbellocam.dev)*
  > Notes that real-world e-commerce usage—specifically data submitted by Shopify engineering—helped drive this spec proposal through WHATWG
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks!...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks!...
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com · 2026-09-14T08:09:53)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Daniel has Add retriable module loading keys #30604 for &lt;strong&gt;https://chromestatus.com/feature/5214647044145152&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact ema...
- [fix(lazy): lazy-load resilience — editor retries, pack retry, capped debris wait, no title worker by brycejmurrin · Pull Request #1372 · brycejmurrin/f1-game · GitHub](https://github.com/brycejmurrin/f1-game/pull/1372) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > …race entry or DEBRIS OFF-&gt;ON, on a fresh URL (pre-Chrome-156 engines cache a failed module fetch: &lt;strong&gt;https://chromestatus.com/feature/5214647044145152&lt;/strong&gt;).

#### 📚 Platform Documentation & References

- [Avoid caching module failures · Issue #4335 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4335) *(github.com)*
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [fix(lazy): lazy-load resilience — editor retries, pack retry, capped debris wait, no title worker by brycejmurrin · Pull Request #1372 · brycejmurrin/f1-game · GitHub](https://github.com/brycejmurrin/f1-game/pull/1372) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 27 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+110 points since 2026-11-09; footprint 265 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** WebTransport connection statistics (\`WebTransport.getStats()\`) provides developers with asynchronous diagnostics—such as round-trip time, estimated sending rate, and datagram loss or expiration counts—to monitor transport layer health. Enabled by default in Chrome 160 and backed by positive standards positions from Mozilla and WebKit, the API resolves a longstanding observability gap for low-latency web applications. Ecosystem alignment is strong, with W3C specification work addressing connection privacy and browser engines moving toward interoperable support.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt \`WebTransport.getStats()\` via progressive enhancement by feature-detecting the method before querying connection metrics. Teams should leverage these stats for dynamic client-side bitrate adaptation and telemetry, while maintaining fallback network logging for browsers where full statistic properties are not yet exposed.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **12 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [How to use WebTransport  \|  Capabilities  \|  Chrome for Developers](https://developer.chrome.com/docs/capabilities/web-apis/webtransport) *(developer.chrome.com)*
  > \*\*Key Takeaway:\*\* Real-time WebTransport applications (such as multiplayer games, live media streaming, and high-frequency telemetry) need to differentiate network-level issues (congestion, RTT spikes, datagram loss) fro...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \*\*Context:\*\* Ecosystem articles analyze \`WebTransport.getStats()\` as part of a larger suite of WebTransport updates across Chromium and Gecko \*\*Key Takeaway:\*\* The articles highlight how \`getStats()\` pairs with related n...
- [appspot.com](https://cr-status.appspot.com/feature/5183354944225280/activity) *(cr-status.appspot.com)*
  > \*\*Key Takeaway:\*\* The articles highlight how \`getStats()\` pairs with related new features—such as BYOB (Bring Your Own Buffer) datagram reads, \`sendOrder\`/\`sendGroup\` priority scheduling, and \`congestionControl\` hints—to...
- [webrtchacks.com](https://webrtchacks.com/power-up-getstats-for-client-monitoring) *(webrtchacks.com)*
  > \*\*Context:\*\* Prior to standard browser support, developers frequently queried Stack Overflow about missing \`getStats()\` support in \`WebTransport\` compared to WebRTC's \`RTCPeerConnection.getStats()\`
- [stackoverflow.com](https://stackoverflow.com/questions/66540199/webtransport-support-for-getstats-api) *(stackoverflow.com)*
  > \*\*Context:\*\* Prior to standard browser support, developers frequently queried Stack Overflow about missing \`getStats()\` support in \`WebTransport\` compared to WebRTC's \`RTCPeerConnection.getStats()\` \*\*Key Takeaway:\*\* Comm...
- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...

#### 🔗 Inbound Citations & Reverse Links

- [RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17946.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) RE: \[blink-dev\] Intent to Ship: WebTransport connection statistics 'Daniel Clark' via blink-dev Thu, 05 Nov 2026 11...
- [\[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport connection statistics Chromestatus Sun, 08 Nov 2026 14:51:55 -0800 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17992.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Mike Taylor Tue, 10 Nov 2026 10:53:37 -0800 LGTM...
- [Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics](http://www.mail-archive.com/blink-dev@chromium.org/msg17971.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5120203192139776`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport connection statistics Alex Russell Mon, 09 Nov 2026 11:33:52 -0800 LGT...
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md#stats`)*
  > &lt;strong&gt;https://github.com/w3c/webtransport/blob/main/explainer.md&lt;/strong&gt; · The discussions on side-channel ... based on WebTransportConnectionStats are a reasonable starting point.

#### 📚 Platform Documentation & References

- [content/files/en-us/web/api/webtransport/getstats/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*
- [WebTransportSendStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportSendStream/getStats) *(developer.mozilla.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) *(tag-github-bot.w3.org)*
- [translated-content-de/files/de/web/api/webtransport/getstats/index.md at main · mdn/translated-content-de · GitHub](https://github.com/mdn/translated-content-de/blob/main/files/de/web/api/webtransport/getstats/index.md?plain=1) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [WebTransport connection statistics Demo](https://github.com/MicrosoftEdge/Demos/tree/main/webtransport-getstats)
- [WebTransport connection statistics Demo](https://microsoftedge.github.io/Demos/webtransport-getstats)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 12 planned queries, 21 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+100 points since 2026-11-02; footprint 250 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The \`:navigation-source\` CSS pseudo-class allows developers to select and style the specific DOM element—such as a link, button, or form submit—that initiated a page navigation while that navigation is active. Driven primarily by cross-document View Transitions, it simplifies contextual styling and view transition snapshot matching without requiring manual JavaScript state tracking. Chrome enabled the feature by default in Chrome 156, though ecosystem implementation remains in its early stages while other browser engines review the specification.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should treat \`:navigation-source\` as a progressive enhancement, using standard fallback styles for non-supporting browsers while styling active navigation triggers in Chromium. Teams can safely adopt it today to enhance View Transitions, provided critical navigation functionality does not depend on the pseudo-class.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS :navigation-source pseudo-class](https://github.com/WebKit/standards-positions/issues/715) [open] `topic: css`, `venue: W3C CSS WG`, `from: Google`
- **Mozilla:** [CSS \`:navigation-source\` pseudo-class](https://github.com/mozilla/standards-positions/issues/1447) [open] `topic: CSS`
  > *Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."*

#### 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-navigation-source-pseudo-class) *(alexanderburgos.netlify.app)*
  > It matches the specific HTML element (such as an \`&lt;a&gt;\`, \`&lt;area&gt;\`, \`&lt;form&gt;\`, \`&lt;button&gt;\`, or \`&lt;input type="submit"&gt;\`) that initiated the current page navigation \*\*Behavior\*\*: The element remains matched and styled for the ...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*"New to the Web Platform" (Chrome 156 Update)\*\*: web.dev highlighted the official implementation of \`:navigation-source\` in Chromium browsers The announcement emphasized its core value proposition: selecting and mainta...
- [CSS Navigation Matching, Early Days \| CSS-Tricks](https://css-tricks.com/css-navigation-matching-early-days) *(css-tricks.com)*
  > \*\*CSS-Tricks ("CSS Navigation Matching, Early Days")\*\*: Explored the spec draft, tracking the evolution of the pseudo-class name (originally drafted as \`:nav-source\` before standardizing as \`:navigation-source\`) The arti...
- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 0...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02...
- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com · 2026-09-03T09:32:09)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your s...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 0...
- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com · 2025-02-28T12:59:38)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > \[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appear...

#### 📚 Platform Documentation & References

- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com)*
- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com)*
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com)*
- [CSS Navigation Matching · Issue #1440 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1440) *(github.com)*
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (4 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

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

- **Momentum:** **Moderate** (+100 points since 2026-11-09; footprint 230 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The transition of \`navigator.mediaSession.setMicrophoneActive()\` and \`navigator.mediaSession.setCameraActive()\` from returning \`void\` to returning \`Promise&lt;undefined&gt;\` aligns Chromium with the W3C Media Session specification and Web Platform Tests. This change allows browsers to asynchronously handle capture-pause policies or hardware toggles, resolving with \`undefined\` in active documents or rejecting with an \`InvalidStateError\` DOMException if the document is not fully active. The ecosystem views this as a low-risk spec-alignment fix that improves error semantics for video conferencing applications.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building video conferencing tools should update TypeScript definitions to reflect \`Promise&lt;void&gt;\` and can safely chain \`.catch()\` or \`await\` on Media Session state changes. Teams relying on WebIDL argument validation should update exception handling to expect promise rejections (such as \`TypeError\` or \`InvalidStateError\`) rather than synchronous try-catch blocks.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **10 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Add video conferencing actions to the Media Session API spec](https://github.com/mozilla/standards-positions/issues/504) [closed] `venue: W3C`, `position: positive`, `topic: API`, `team: Media`
  > *Latest discussion from @jan-ivar: "We're interested in implementing this in \[bug 1874041\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1874041). We've also proposed it for Interop 2027 ..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v159/mediasession-return-promise-undefined-from-setmicrophoneactive-and-setcameraacti/idl-contract-inspector) *(chrome-platform-showcase.com)*
  > \*\*WebIDL Error Semantics:\*\* Because operations returning promises do not throw synchronous WebIDL exceptions, calling these methods with missing arguments or an invalid receiver now yields a rejected \`TypeError\` promise ...
- [pexip.com](https://developer.pexip.com/docs/infinity/web/npm-packages/media/interfaces/MediaSessionController/index.html) *(developer.pexip.com)*
  > \*\*Source:\*\* \*web.dev & Ecosystem SDK Portals (e.g., Pexip Developer Portal)\* WebRTC and video-conferencing SDK maintainers (such as Pexip's \`MediaSessionController\`) updated their TypeScript definitions and platform wrap...
- [Customize media notifications and playback controls with the Media Session API  \|  Articles  \|  web.dev](https://web.dev/articles/media-session) *(web.dev)*
  > \*\*Source:\*\* \*web.dev & Ecosystem SDK Portals (e.g., Pexip Developer Portal)\* \*\*Summary:\*\* Articles on \*web.dev\* covering custom media notifications updated code examples to account for async handling
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17927.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;...
- [\[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17906.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefine...
- [Re: \[blink-dev\] Intent to Ship: MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive()](http://www.mail-archive.com/blink-dev@chromium.org/msg17958.html) *(mail-archive.com)*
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

- [github.com](https://github.com/w3c/mediasession/issues/307) *(github.com)*
- [MediaSession - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession) *(developer.mozilla.org)*
- [Media Session](https://www.w3.org/TR/2024/WD-mediasession-20240414) *(w3.org)*
- [content/files/en-us/web/api/mediasession/setmicrophoneactive/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/mediasession/setmicrophoneactive/index.md?plain=1) *(github.com)*
- [translated-content-de/files/de/web/api/mediasession/setmicrophoneactive/index.md at main · mdn/translated-content-de · GitHub](https://github.com/mdn/translated-content-de/blob/main/files/de/web/api/mediasession/setmicrophoneactive/index.md?plain=1) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [MediaSession: Return Promise&lt;undefined&gt; from setMicrophoneActive() and setCameraActive() Demo](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession/setMicrophoneActive)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-session` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-session) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 44.4% · Safari 44.4%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-session`](https://webstatus.dev/features/media-session), shared with 11 other ChromeStatus features*

- **Chrome usage:** 0.027% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/48))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/28))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (41 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "media-session", shared with 11 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-session": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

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

- **Momentum:** **Moderate** (+98 points since 2026-11-02; footprint 505 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS random() function from the CSS Values and Units Module Level 5 brings native numeric randomness directly into stylesheets, eliminating the need for JavaScript Math.random() inline style mutations or preprocessor build scripts. Following WebKit's early implementation, Chrome 156 enabled the feature by default, with Firefox 161 completing cross-browser availability across major engines. Browser vendors have reached full consensus on the syntax, per-element default scoping, and key-based caching controls.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams can immediately adopt CSS random() for non-critical UI flourishes, micro-animations, and organic layout variations using progressive enhancement wrapped in @supports (rotate: random(-5deg, 5deg)) queries. For critical layouts requiring backwards compatibility with legacy browser versions, build-time tools like PostCSS random function plugins or fallback script loops should be retained.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Yeah the thing the WG settled on was a lot saner than the initial proposal :)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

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

- [Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine](https://www.smashingmagazine.com/2026/10/embracing-playful-imperfection-css-random-function) *(smashingmagazine.com)*
  > It eliminates the need for JavaScript \`Math.random()\` loops, preprocessor generator scripts, or ugly inline-style mutations to create dynamic, organic, or varied layouts De Ruyte explores how design systems—traditionally...
- [CSS random() Function for Per-Element Random Values](https://modern-css.com/random-values-without-javascript) *(modern-css.com)*
  > It eliminates the need for JavaScript \`Math.random()\` loops, preprocessor generator scripts, or ugly inline-style mutations to create dynamic, organic, or varied layouts It highlights practical UI touches like scattering...
- [CSS random() \| Erik Runyon](https://erikrunyon.com/2025/10/css-random) *(erikrunyon.com)*
  > \*\*Basic Syntax:\*\* \`random(\[&lt;random-key&gt;\]?, min, max \[, step\]?)\` \*\*Current Community Critiques:\*\* Developers note that while numeric and dimension randomness is covered well, current limitations prevent \`random()\` from be...
- [medium.com](https://medium.com/@arnoldgunter/why-i-love-to-use-the-new-css-random-function-2a7a0cb56500) *(medium.com)*
  > \*\*Unit Support:\*\* Works across length, time, angle, and percentage dimensions (\`px\`, \`rem\`, \`%\`, \`deg\`, \`s\`, \`turn\`), as long as the minimum and maximum parameters share matching units \*\*Top Real-World Use Cases:\*\* Rando...
- [google.com](https://groups.google.com/a/mozilla.org/g/dev-platform/c/7vPYZGNHdvQ/m/Acsqc47bBQAJ) *(groups.google.com)*
  > Authors can override value generation using an optional \`&lt;random-key&gt;\` parameter (such as \`--my-seed\` or scope keywords like \`element-scoped\` or \`--global\`) to share random base values across properties or synchronize an...
- [CSS Values and Units Module Level 5](https://drafts.csswg.org/css-values-5) *(drafts.csswg.org)*
  > \*\*Companion Function (\`random-item()\`):\*\* Specified alongside \`random()\`, allowing authors to pick non-numeric values or tokens at random from a list (e.g., picking randomly between font stacks, colors, or CSS keywords)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17310.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS random() function 'Munira Tursunova' via blink-dev Wed, 26 Aug 2026 12:48:09 -0700 \*Contact emails\* ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17344.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Yoav Weiss (@Shopify) Wed, 02 Sep 2026 08:13:20 -0700 LGTM2 On Wed, Sep 2,...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17343.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Rick Byers Wed, 02 Sep 2026 08:12:47 -0700 LGTM1 On Wed, Aug 26, 2026 at 3...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17350.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Daniel Bratell Wed, 02 Sep 2026 10:43:42 -0700 LGTM3 /Daniel On 2026-09-02...
- [CSS Random() Snow](https://codepen.io/DenDionigi/pen/ogxJdqr) *(codepen.io)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > …snow.&lt;/p&gt; &lt;a &lt;strong&gt;href=&quot;//webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/&quot; class=&quot;btn&quot; target=&quot;blank&quot; aria-label=&quot;discover…

#### 📚 Platform Documentation & References

- [&lt;random-key&gt; CSS type - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-key) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-item) *(developer.mozilla.org)*
- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [CSS value random() · Issue #7349 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/issues/7349) *(github.com)*
- [2071165 - \[css-random\] Implement CSS random() behind pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2071165) *(bugzilla.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `random-function` on [wpt.fyi](https://wpt.fyi/results?q=feature:random-function) (via webstatus.dev) — stable: Chrome 16.7% · Edge 16.7% · Firefox 16.7% · Safari 25%; experimental: Chrome 25% · Edge 25% · Firefox 91.7% · Safari 66.7%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 13 planned queries, 44 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 1 verified) · `Dev.to Community Blogs` (6 found, 2 verified) · `Hacker News Algolia` (7 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (3 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 2 verified) · `web-features mapping` *(group "random-function", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "random-function": Chrome 16.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 5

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

- **Momentum:** **Moderate** (+90 points since 2026-11-09; footprint 626 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Web Install API navigator install WebKit Mozilla standards positions"`, `"HTML install element spec WICG"`, `"site github com WebKit standards positions web install"`
- **Analysis:** The HTML \`&lt;install&gt;\` element and accompanying Web Install API (\`navigator.install()\`), co-developed by Google Chrome and Microsoft Edge, launched enabled by default in Chrome 158 to offer a browser-managed, declarative trigger for web app installation across same-origin and cross-origin manifests. While Chromium engines position it to streamline web app distribution and simplify enterprise app hubs without relying on \`beforeinstallprompt\` JavaScript ceremonies, cross-browser interoperability remains non-existent \[7d19f1547058eb94\]. WebKit formally opposes the specification, while Gecko has not signaled support, keeping the feature confined to Chromium platforms.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should implement the \`&lt;install&gt;\` element strictly as a progressive enhancement for Chromium desktop browsers or managed enterprise environments. For public web applications, teams must continue providing traditional ambient installation fallbacks to ensure compatibility across Firefox and Safari.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Install web apps with the new HTML install element" (32 points, 14 comments).

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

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
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > The \*\*HTML \`&lt;install&gt;\` element\*\* and the accompanying \*\*Web Install API (\`navigator.install()\`)\*\* mark a shift in how Progressive Web Apps (PWAs) are acquired on the web Historically, prompting users to install a PWA req...
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > \*\*Imperative JavaScript (\`navigator.install()\`):\*\* Provides programmatic control for developers who require fully customized UI elements or dynamic triggers \*\*\`&lt;install&gt;\`:\*\* Trustworthy UI, no JS required, but limited CS...
- [windows.com](https://blogs.windows.com/msedgedev/2025/11/24/the-web-install-api-is-ready-for-testing) *(blogs.windows.com)*
  > \*\*Article:\*\* \*"The Web Install API is ready for testing"\* (by Diego Gonzalez) Emphasizes the enterprise and ecosystem value: enabling multi-app platforms, suite launchers, and web-based app hubs without routing through n...
- [appspot.com](https://cr-status.appspot.com/feature/5152834368700416) *(cr-status.appspot.com)*
  > Emphasizes the enterprise and ecosystem value: enabling multi-app platforms, suite launchers, and web-based app hubs without routing through native platform app stores Heavily championed by Google and Microsoft
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > \*\*Article:\*\* \*"Chrome 158 Ships the Web Install API: A Native Install Button in Plain HTML"\* (Swrice / OpenPWA) \*\*Opposed:\*\* WebKit developers have publicly opposed the Web Install API and \`&lt;install&gt;\` element

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0...
- [\[WebInstall\] Surface Inspector Issue in Devtools for same origin manfiests \[553428200\] - Chromium](https://issues.chromium.org/issues/553428200) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement &lt;strong&gt;Chromestatus&lt;/strong&gt; - https://chromestatus.com/&lt;strong&gt;feature/5152834368700416&lt;/strong&gt; Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/install-element/blob/main/README.md) *(github.com)*
- [w3.org](https://www.w3.org/2024/Talks/TPAC/breakouts/web-install-api.pdf) *(w3.org)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [\[pull\] main from ChromeDevTools:main by pull\[bot\] · Pull Request #1893 · A-Archives-and-Forks/devtools-frontend · GitHub](https://github.com/A-Archives-and-Forks/devtools-frontend/pull/1893) *(github.com)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [HTML install element Demo](https://microsoftedge.github.io/Demos/pwa-install-element)
- [HTML install element Demo](https://kbhlee2121.github.io/pwa/web-install-manifest-url/only-elements.html)

#### 🌐 Web-features Group Context

*group-level data: web-features [`install`](https://webstatus.dev/features/install)*

- **Chrome usage:** 0.00036% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 41 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (8 found, 2 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "install", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "install" has no test results)* · `Sources cited by the AI synthesis` (7 found, 4 verified)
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

- **Momentum:** **Moderate** (+80 points since 2026-11-09; footprint 430 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** CSS text-decoration-inset (from CSS Text Decoration Module Level 4) provides native, fine-grained control over trimming or extending the start and end bounds of underlines, overlines, and line-throughs. With Chromium enabling full support by default in Chrome 157 and active implementation efforts maturing in both Gecko and WebKit, the feature is swiftly establishing cross-engine consensus. It eliminates complex pseudo-element and background gradient workarounds while maintaining line-wrapping integrity, native typography metrics, and ink-skipping accessibility.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers should begin adopting text-decoration-inset immediately as a progressive enhancement for links and interactive text decorations. Because legacy browsers gracefully fall back to default full-width text decorations without breaking layouts, teams can use the property directly or wrap interactive hover animations within \`@supports (text-decoration-inset: 1em)\` feature queries.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1780887: \[meta\] \[css-text-decor\] implement text-decoration-inset to modify the length of underline etc](https://bugzilla.mozilla.org/show_bug.cgi?id=1780887) `[NEW]`
- **Mozilla (Gecko):** [Bug #1981310: \[Inactive CSS\] Add text-decoration-inset in inactive CSS](https://bugzilla.mozilla.org/show_bug.cgi?id=1981310) `[NEW]`
- **Mozilla (Gecko):** [Bug #2072125: New wpt failures in /css/ \[css-transitions/properties-value-003.html, css-transitions/properties-value-inherit-003.html, css-animations/text-decoration-inset-auto.html\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2072125) `[NEW]`
- **Mozilla (Gecko):** [Bug #2092882: New wpt failures in /css/css-text-decor/text-decoration-inset-percentage-slice.html](https://bugzilla.mozilla.org/show_bug.cgi?id=2092882) `[NEW]`
- **Mozilla (Gecko):** [Bug #2092990: New wpt failures in /css/css-text-decor/ \[text-decoration-inset-percentage-clone.html, text-decoration-inset-percentage-negative-multiline.html, text-decoration-inset-percentage-padding.html\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2092990) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [text-decoration-inset is Like Padding for Text Decorations \| CSS-Tricks](https://css-tricks.com/text-decoration-inset-is-like-padding-for-text-decorations) *(css-tricks.com)*
  > The \*\*\`text-decoration-inset\`\*\* CSS property gives web developers precise control over where text decorations (underlines, overlines, and line-throughs) start and end relative to a text run's edges \*\*2-value syntax\*\*: Se...
- [januschka.com](https://www.januschka.com/chromium-text-decoration-inset.html) *(januschka.com)*
  > The \*\*\`text-decoration-inset\`\*\* CSS property gives web developers precise control over where text decorations (underlines, overlines, and line-throughs) start and end relative to a text run's edges \*\*Positive vs. Negativ...
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com)*
  > With \`text-decoration-inset\`, developers can adjust these bounds using \`auto\`, length, or percentage values \*\*1-value syntax\*\*: Sets identical insets for both the start and end of the line (e.g., \`text-decoration-inset: ...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/267d67233e03f31b63c07b816b1205569e0ebd51) *(chromium.googlesource.com)*
  > \*\*Fragment boundaries\*\*: Ensuring insets apply correctly across line breaks, SVG text fragments, and \`box-decoration-break\` (\`slice\` vs. \`clone\`)
- [caniuse.com](https://caniuse.com/?feats=mdn-css_properties_text-decoration-inset%2Cmdn-css_properties_text-decoration-inset_auto) *(caniuse.com)*
  > Demonstrates asymmetric offsets (shifting decorative lines to the left or right) and confirms cross-engine support tracking across Gecko (Firefox), WebKit (Safari), and Blink (Chrome/Edge)
- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#...
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1846 · Haofei/chromium · GitHub](https://github.com/Haofei/chromium/pull/1846) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ…
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > The https://collector.openwebdocs.org/ project (v10.20.16) found new &lt;strong&gt;features&lt;/strong&gt; shipping in Chromium 157 beta which was released today.
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1649 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1649) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ…
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #2228 · txwdzxq/chromium · GitHub](https://github.com/txwdzxq/chromium/pull/2228) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ…

#### 📚 Platform Documentation & References

- [text-decoration-inset CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1846 · Haofei/chromium · GitHub](https://github.com/Haofei/chromium/pull/1846) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1649 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1649) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 81.4% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 81.9% · Safari 84.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (72 found across 11 planned queries, 39 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (4 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (5 found, 5 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "text-decoration", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "text-decoration": Chrome 89.4% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+80 points since 2026-11-09; footprint 225 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The SpeechRecognitionResult Timestamps feature extends the Web Speech API by introducing speechStartTime and speechEndTime attributes to accurately align transcribed text with source audio streams. Chrome has enabled this feature by default starting in version 159 following developer trials, while Mozilla has confirmed implementation plans for Gecko. This addition directly resolves long-standing limitations in building native interactive transcripts, frame-accurate VTTCue subtitles, and live WebRTC caption synchronization.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should adopt speechStartTime and speechEndTime using progressive enhancement via simple property detection on SpeechRecognitionResult objects. Applications requiring broad cross-browser support should maintain fallback timestamp estimation routines while testing native timing features in Chrome 159 and upcoming Firefox builds.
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

- [chromestatus.com](https://chromestatus.com/feature/5811907077472256/activity) *(chromestatus.com)*
  > Historically, the Web Speech API’s \`SpeechRecognitionEvent.timeStamp\` only indicated when a DOM event was dispatched—not when the speech was actually spoken within the underlying audio stream This made frame-accurate sub...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/b4945d5c5cf9880b5952fe9690801eb9cd170e33) *(chromium.googlesource.com)*
  > \*\*Chromium Milestones:\*\* Dev Trial introduced in \*\*Chrome 153\*\*, with desktop shipping targeted for \*\*Chrome 159\*\*
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus W...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)*
  > \*Tracking bug\* crbug.com/528037568 \*Estimated milestones\*Target DevTrial: M153 \*Link to entry on the Chrome Platform Status\* https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/5811907077472256&lt;/strong&gt; This intent...
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 20...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17976.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) 'Dan Clark' via ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus W...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \*Tracking bug\* crbug.com/528037568 \*Estimated milestones\*Target DevTrial: M153 \*Link to entry on the Chrome Platform Status\* https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/5811907077472256&lt;/strong&gt; This intent...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Feedback so far: Multi-stakeholder feedback: Chromium comments: Positive / In active development &lt;strong&gt;(https://chromestatus.com/feature/5811907077472256)&lt;/strong&gt;
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com · 2026-08-22T03:37:06)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Multi-stakeholder feedback: Chromium comments: Positive / In active development &lt;strong&gt;(https://chromestatus.com/feature/5811907077472256)&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 20...

#### 📚 Platform Documentation & References

- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [SpeechRecognitionResult Timestamps (WebSpeech API) Demo](https://alan33d.github.io/web-speech-demos/live_meeting_recording_demo.html)
- [SpeechRecognitionResult Timestamps (WebSpeech API) Demo](https://alan33d.github.io/web-speech-demos/webrtc_caption_sync_test.html)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speech-recognition` on [wpt.fyi](https://wpt.fyi/results?q=feature:speech-recognition) (via webstatus.dev) — stable: Chrome 57.1% · Edge 57.1% · Firefox 57.1% · Safari 14.3%; experimental: Chrome 57.1% · Edge 57.1% · Firefox 71.4% · Safari 28.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speech-recognition`](https://webstatus.dev/features/speech-recognition), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.0003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/63))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/170))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "speech-recognition", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speech-recognition": Chrome 57.1% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Moderate** (+80 points since 2026-11-09; footprint 120 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium is actively aligning with the WHATWG HTML Standard by deprecating synchronous \`pagehide\`, \`visibilitychange\`, and \`unload\` events when subframes are detached from the DOM, guarded behind the \`OmitSubframeDetachmentEventsOnRemoval\` feature flag. This shift addresses long-standing platform brittleness and DOM re-entrancy vulnerabilities during node removal, with Chrome compatibility studies showing negligible user-facing impact. Formal cross-browser consensus is currently pending while Chromium gathers empirical web-compat telemetry from developer trials.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should audit iframe teardown code and avoid depending on \`unload\` or \`pagehide\` listeners executing during \`iframe.remove()\` DOM operations. Teams should test application behavior with Chrome's \`OmitSubframeDetachmentEventsOnRemoval\` flag enabled and shift subframe cleanup logic to explicit JavaScript method invocations prior to DOM removal.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5754395122860032) *(cr-status.appspot.com)*
  > The Web Platform feature \*\*"Deprecate and stop firing events during subframe removal"\*\* (tracked in Chromium under the flag \`OmitSubframeDetachmentEventsOnRemoval\`) stops the browser from synchronously firing \`pagehide\`,...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/c779921d6c0c1bd7a447f6f770cf15e013c8cc42%5E%21) *(chromium.googlesource.com)*
  > The Web Platform feature \*\*"Deprecate and stop firing events during subframe removal"\*\* (tracked in Chromium under the flag \`OmitSubframeDetachmentEventsOnRemoval\`) stops the browser from synchronously firing \`pagehide\`,...
- [Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](https://groups.google.com/a/chromium.org/g/blink-dev/c/Q-EjLk_ldZ8) *(groups.google.com)*
  > \*\*HTML Spec Alignment:\*\* Per the HTML Living Standard (\[#destroy-a-child-navigable\](https://html.spec.whatwg.org/#destroy-a-child-navigable)), destroying a child navigable when a DOM node is removed should silently drop ...
- [Chrome 162 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/162) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome Platform Status\* & Chrome 162 Release Notes / Developer Docs \*\*Key Insights:\*\* Chromium engineers (led by Noam Rosenthal) officially registered the feature entry and submitted a Request for Deprecatio...
- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing event...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing event...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-02 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/issues/10194`)*
  > &lt;strong&gt;https://github.com/whatwg/html/issues/10194 \[removal/deprecation\]&lt;/strong&gt; #9644 Proposal: Allow sites to target navigations at split tabs (1 by mfreed7)

#### 📚 Platform Documentation & References

- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-02 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0000.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Spec for iframe removal from the document doesn't match browser behavior · Issue #4611 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/4611) *(github.com)*
- [Destroying a child navigable should detach its subtree synchronously · Issue #12966 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12966) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 13 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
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

- **Momentum:** **Moderate** (+70 points since 2026-11-09; footprint 280 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"AccentColor reflects accent-color web platform feature"`, `"AccentColor AccentColorText accent color csswg"`, `"AccentColor AccentColorText accent color gecko bugzilla webkit bug"`
- **Analysis:** The alignment of \`AccentColor\` and \`AccentColorText\` keywords with the computed \`accent-color\` property resolves a longstanding usability limitation in the CSS Color Module Level 4 specification. Previously restricted by fingerprinting protections to static browser or OS fallbacks, these system keywords can now dynamically reflect author-defined accent colors. Strong CSS Working Group consensus and active engine implementations make this a significant win for cross-component web theming.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt \`AccentColor\` and \`AccentColorText\` as a progressive enhancement strategy for custom buttons, badges, or focus rings that need to match \`accent-color\`-styled form controls. While full browser support rolls out, teams can provide fallbacks via CSS custom properties or standard color declarations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\[CSS Color Module Level 4\] AccentColor takes its value from accent-color](https://github.com/mozilla/standards-positions/issues/1438) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @emilio: "I think this is fine, propose positive. Specially with the recent resolutions from last week I don't see many concerns here...."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5068127364186112) *(chromestatus.com)*
  > The Web Platform feature \*\*"\`AccentColor\` & \`AccentColorText\` follows \`accent-color\` value"\*\* updates the behavior of the standard CSS system color keywords \`AccentColor\` and \`AccentColorText\` as defined in the \*\*CSS Col...
- [caniuse.com](https://caniuse.com/wf-system-color-accentcolor) *(caniuse.com)*
  > \*\*Previous Behavior:\*\* \`AccentColor\` and \`AccentColorText\` resolved primarily to OS-level system colors or static browser defaults, making them disconnected from author-defined CSS styles unless forced-colors mode or spe...
- [CSS accent-color  \|  Articles  \|  web.dev](https://web.dev/articles/accent-color) *(web.dev)*
  > \*\*Developer Benefit:\*\* Developers can use \`AccentColor\` and \`AccentColorText\` as semantic color keywords across custom components (like custom buttons, badges, or selection highlights) to ensure they automatically match ...
- [css-tricks.com](https://css-tricks.com/almanac/properties/a/accent-color) *(css-tricks.com)*
  > \*\*Developer Benefit:\*\* Developers can use \`AccentColor\` and \`AccentColorText\` as semantic color keywords across custom components (like custom buttons, badges, or selection highlights) to ensure they automatically match ...
- [dev.to](https://dev.to/alvaromontoro/system-colors-in-css-18j) *(dev.to)*
  > \*\*Key Details:\*\* The documentation outlines the pairing of system keywords—specifically pairing \`AccentColor\` (background of accented UI controls) with \`AccentColorText\` (foreground text color) \*\*Featured Article:\*\* \*"Sy...
- [Accent Color \| blog.damato.design](https://blog.damato.design/posts/accent-color) *(blog.damato.design)*
  > \*\*Bridging Native and Custom UI:\*\* Developers highlight how this feature solves a longstanding pain point where native controls styled via \`accent-color\` could not easily share their computed values with adjacent custom ...

#### 🔗 Inbound Citations & Reverse Links

- [web-features consumers report for 2026-11-01 · Issue #4601 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4601) *(github.com · 2026-11-01T10:49:29)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Chromestatus entries: &lt;strong&gt;accentcolor used by https://chromestatus.com/feature/6207138742534144&lt;/strong&gt;
- [Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17876.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Chris ...
- [Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/pull/4503) *(github.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > Break out \`AccentColor\` and \`AccentColorText\` from \`system-color\` CSS feature by ddbeck · Pull Request #4503 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appear...
- [\[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17864.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Implement and Ship: AccentColor/Text follows accent-color Alex Russell T...
- [\[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color](http://www.mail-archive.com/blink-dev@chromium.org/msg17852.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6207138742534144`)*
  > \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color Skip to site navigation (Press enter) \[blink-dev\] Intent to Implement and Ship: AccentColor/Text follows accent-color 'Alexander Kyereboah' ...

#### 📚 Platform Documentation & References

- [&lt;system-color&gt; CSS type - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/system-color) *(developer.mozilla.org)*
- [\`AccentColor\` & \`AccentColorText\` follows \`accent-color\` value · Issue #1763 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1763) *(github.com)*
- [New feature: \`AccentColor\` reflects the computed value of \`accent-color\` · Issue #4285 · web-platform-dx/web-features](https://github.com/web-platform-dx/web-features/issues/4285) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1438) *(github.com)*
- [web-features consumers report for 2026-11-01 · Issue #4601 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4601) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [AccentColor & AccentColorText follows accent-color value Demo](https://kyerebo.github.io/demos/system-accent-color/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (7 found, 5 verified)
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

- **Momentum:** **Moderate** (+70 points since 2026-11-09; footprint 280 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The TC39 Stage 3 Regular Expression Buffer Boundaries proposal introduces \`\\A\`, \`\\z\`, and \`\\Z\` character escapes into Unicode-mode regular expressions, providing clean syntax to match absolute buffer boundaries regardless of the multiline (\`m\`) flag. Chromium and Firefox (Gecko/SpiderMonkey) are actively shipping or trailing experimental support in modern releases, while WebKit/Safari has not yet published an official position. The feature brings JavaScript regex functionality into parity with long-standing defaults in Python, Ruby, and .NET.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can begin testing \`\\A\`, \`\\z\`, and \`\\Z\` in modern Chromium releases and Firefox Nightly flags, but should avoid shipping un-transpiled patterns in production until Safari/WebKit signals implementation timelines. For immediate production code requiring multiline string boundary matching, continue using standard anchor assertions or build-step regular expression transformations.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2047702: \[meta\] Regular Expression Buffer Boundaries](https://bugzilla.mozilla.org/show_bug.cgi?id=2047702) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [TC39 - Specifying JavaScript.](https://tc39.es) *(tc39.es)*
  > The \*\*Regular Expression Buffer Boundaries\*\* proposal (Stage 3 in TC39, authored/championed by Ron Buckton) introduces three new assertion escapes to JavaScript’s Unicode-mode (\`/u\` and \`/v\`) regular expressions: \`\\A\`, \`...
- [Feature: Buffer Boundaries \| regexp-features](https://rbuckton.github.io/regexp-features/features/buffer-boundaries.html) *(rbuckton.github.io)*
  > NET \*\*Link\*\*: \[Buffer Boundaries — RegExp Features Comparison\](https://rbuckton.github.io/regexp-features/features/buffer-boundaries.html)
- [chromestatus.com](https://chromestatus.com/feature/5187917373898752?gate=6115713719861248) *(chromestatus.com)*
  > \*\*Chromium\*\*: Implemented in Blink/V8 (shipping tracked in modern releases)
- [caniuse.com](https://caniuse.com/mdn-javascript_regular_expressions_buffer_boundary_assertion) *(caniuse.com)*
  > \*\*Firefox / SpiderMonkey\*\*: Implemented behind experimental flag \`javascript.options.experimental.regexp\_buffer\_boundaries\` in Firefox Nightly / Gecko
- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:3...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:3...
- [Tracking bug: Regular Expression Buffer Boundaries for ECMAScript \[517575874\] - Chromium](https://issues.chromium.org/issues/517575874) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 1...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 0...

#### 📚 Platform Documentation & References

- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*
- [proposal-regexp-buffer-boundaries/README.md at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/README.md) *(github.com)*
- [Regular expression syntax cheat sheet - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet) *(developer.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 25 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+70 points since 2026-11-09; footprint 200 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Web Haptics API WICG github issue"`, `"Web Haptics API Firefox WebKit position"`, `"Web Haptics API WICG browser position webkit gecko"`, `"Intent to Prototype Web Haptics API blink-dev"`
- **Analysis:** The Web Haptics JavaScript API (featuring methods like navigator.playHaptics()) is currently available for developer trial behind experimental flags starting in Chrome and Edge 156, championed by Microsoft and Google within the WICG. The API replaces raw, pattern-based vibration calls with high-level semantic intents—such as ticks, boundary signals, and alignment snaps—that map directly to native operating system haptic hardware. Engine consensus is currently limited to Chromium, as neither WebKit nor Gecko has committed to implementation signals.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers should treat Web Haptics strictly as an optional progressive enhancement for enhancing interaction delight rather than for essential UI state. Teams can experiment with navigator.playHaptics() in Chrome or Edge Canary behind runtime flags, while ensuring fallbacks exist for browsers and devices that lack modern haptic hardware.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [techvogue.blog](https://techvogue.blog/blog/how-wicg-web-haptics-api-brings) *(techvogue.blog)*
  > \*\*Chromium Issue #531787872 & Design Docs:\*\* Chromium implementation entries show early experimental code landing in Blink/Edge Discusses the real-world developer interest behind the spec, highlighting backing from deskt...
- [\[blink-dev\] Intent to Prototype: Web Haptics API](http://www.mail-archive.com/blink-dev@chromium.org/msg16948.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Haptics API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Haptics API 'Alexander Kyereboah' via blink-dev Wed, 08 Jul 2026 11:41:59 -0700 \*Contact emails\*...
- [Web Haptics API \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/Haptics/explainer.html) *(microsoftedge.github.io)*
  > Web Haptics API \| MSEdgeExplainers MSEdgeExplainers Web Haptics API Authors: Nesh Gandhe , Kevin Babbitt , Limin Zhu Status of this Document This document is a starting point for engaging the community and standards bodi...
- [A HapticsDevice API for the Web](https://raw.githubusercontent.com/MicrosoftEdge/MSEdgeExplainers/main/HapticsDevice/explainer.md) *(raw.githubusercontent.com)*
  > # A HapticsDevice API for the Web Consider all sections required unless otherwise noted. Authors: \[Scott Low\](https://github.com/scottlow), \[Steve Becker\](https://github.com/SteveBeckerMSFT), \[Mario Bianucci\](https://git...
- [Web Haptics APIを語りたい - Speaker Deck](https://speakerdeck.com/ryokatsuse/web-haptics-api-o-kataritai) *(speakerdeck.com · 2026-09-16T00:00:00)*
  > Web Haptics APIを語りたい by ryokatsuse - Speaker Deck Speaker Deck Sign up for free Menu Search Web Haptics APIを語りたい Search ryokatsuse September 16, 2026 340 0 Share Embed '&gt;Copy iframe code Copy JS code Copy link Start on c...
- [The Missing Sense: Why Your Design System Can't Feel Anything](https://kevincoyle.co.uk/blog/haptics-design-systems) *(kevincoyle.co.uk · 2026-03-03T00:00:00)*
  > Semantic Token: haptic-success; Web (Vibration API): &lt;strong&gt;\[50, 50, 50\]&lt;/strong&gt;; iOS (UIKit): .success; Android: CONFIRM

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Haptics API](http://www.mail-archive.com/blink-dev@chromium.org/msg16948.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5167864517623808`)*
  > \[blink-dev\] Intent to Prototype: Web Haptics API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Haptics API 'Alexander Kyereboah' via blink-dev Wed, 08 Jul 2026 11:41:59 -0700 \*Contact emails\*...
- [Web Haptics API \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/Haptics/explainer.html) *(microsoftedge.github.io)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Web Haptics API \| MSEdgeExplainers MSEdgeExplainers Web Haptics API Authors: Nesh Gandhe , Kevin Babbitt , Limin Zhu Status of this Document This document is a starting point for engaging the community and standards bodi...
- [New incubation: Web Haptics API from Limin Zhu (Edge) on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0009.html) *(lists.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Hi everyone, Per disucssion in Web Haptics API � Issue #262 � WICG/proposals&lt;https://&lt;strong&gt;github&lt;/strong&gt;.com/WICG/proposals/issues/262&gt;, we adopted &lt;strong&gt;WICG/web-haptics&lt;/strong&gt;: Web Haptics…
- [design-reviews#1284: Incubation: Web Haptics API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1284) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Where and by whom is the work is being done? &lt;strong&gt;GitHub repo: https://github.com/WICG/web-haptics&lt;/strong&gt;/ · Standards group(s) that you expect ... ready: WICG for the imperative API, CSSWG for the…
- [Re: New incubation: Web Haptics API from Marcos Caceres on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0010.html) *(lists.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > The CSS WG resolved to accept &lt;strong&gt;haptics&lt;/strong&gt; as a work item at their spring F2F \[1\], noting the proposal needs reworking based on their discussion.

#### 📚 Platform Documentation & References

- [New incubation: Web Haptics API from Limin Zhu (Edge) on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0009.html) *(lists.w3.org)*
- [design-reviews#1284: Incubation: Web Haptics API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1284) *(tag-github-bot.w3.org)*
- [Re: New incubation: Web Haptics API from Marcos Caceres on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0010.html) *(lists.w3.org)*
- [Cascading Style Sheets (CSS) Working Group Teleconference – 29 October 2026](https://www.w3.org/2026/10/29-css-minutes.html) *(w3.org)*
- [Add W3C security and privacy questionnaire by kyerebo · Pull Request #4 · WICG/web-haptics · GitHub](https://github.com/WICG/web-haptics/pull/4) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 11 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 1 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (6 found, 5 verified)
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+60 points since 2026-11-09; footprint 440 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Renewed HTML Insertion & Streaming Methods feature—part of the broader Declarative Partial Updates initiative—consolidates dynamic markup manipulation into a single, orthogonal suite of static and streaming DOM APIs (including \`appendHTML\`, \`beforeHTML\`, \`streamAppendHTML\`, and unsafe/sanitized variants). By replacing legacy, disjointed mechanisms like \`insertAdjacentHTML\` and \`innerHTML\` with native WritableStreams, explicit script execution options, and Trusted Types support, it streamlines client-side DOM updating. While shipped and enabled by default in Chrome 157, the feature is progressing through the WHATWG HTML specification process with strong cross-vendor backing.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building server-driven or stream-heavy web apps should begin adopting these APIs through progressive enhancement, using feature detection (\`'streamAppendHTML' in Element.prototype\`) alongside available polyfills. Teams should test positional methods in Chrome 157 while keeping production fallbacks active until stable Safari and Firefox releases ship native support.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [HTML streaming & revamped DOM parsing](https://github.com/WebKit/standards-positions/issues/629) [open] `topic: html`, `venue: WHATWG HTML Workstream`, `from: Google`
  > *Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."*
- **Mozilla:** [HTML streaming & revamped DOM parsing](https://github.com/mozilla/standards-positions/issues/1370) [closed] `venue: WHATWG`, `position: positive`, `topic: API`
  > *Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."*

#### 📰 Ecosystem Blogs & Articles

- [daily.dev](https://daily.dev/posts/declarative-partial-updates-5buxplifg) *(daily.dev)*
  > The \*\*Renewed HTML Insertion & Streaming Methods\*\* feature (part of the browser Web Platform \*\*Declarative Partial Updates\*\* initiative) addresses long-standing fragmentation in dynamic DOM manipulation Emphasizes the re...
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/declarative-partial-updates) *(developer.chrome.com)*
  > The \*\*Renewed HTML Insertion & Streaming Methods\*\* feature (part of the browser Web Platform \*\*Declarative Partial Updates\*\* initiative) addresses long-standing fragmentation in dynamic DOM manipulation Effectively moder...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/FAqz78iLGdc/m/2jaxSFYWAwAJ) *(groups.google.com)*
  > Previously, developers had to navigate disjointed APIs—such as \`innerHTML\`, \`outerHTML\`, \`insertAdjacentHTML\`, \`createContextualFragment\`, and \`setHTML\`/\`setHTMLUnsafe\`—each carrying inconsistent behaviors regarding sani...
- [Out-of-Order (OOO) HTML Streaming  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/performance/out-of-order-html-streaming) *(developer.chrome.com)*
  > This feature consolidates dynamic markup insertion into a unified, orthogonal suite of \*\*24 methods\*\* This feature consolidates dynamic markup insertion into a unified, orthogonal suite of \*\*24 methods\*\* covering static ...
- [sakupi01.com](https://studio.sakupi01.com/whatwg/declarative-partial-updates/renewed-html-insertion-and-streaming-methods) *(studio.sakupi01.com)*
  > This feature consolidates dynamic markup insertion into a unified, orthogonal suite of \*\*24 methods\*\* covering static strings and Web Streams, safe (sanitized) and unsafe operations, and specific DOM positions \*\*Position...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v152/renewed-html-insertion-streaming-methods/streaming-html) *(chrome-platform-showcase.com)*
  > Developers can pipe network text streams (e.g., via \`fetch()\` or \`Response.textStream()\`) directly into target DOM nodes without manually buffering string chunks Offers practical code samples demonstrating \`response.body...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, ...
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > …Chrome Status: &lt;strong&gt;https://chromestatus.com/feature/5054329641893888&lt;/strong&gt; Spec PR: whatwg/html#12753
- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com · 2026-06-17T18:03:04)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or wind...
- [04 · home](https://declarative-partial-updates.paulkinlan-ea.deno.net/04) *(declarative-partial-updates.paulkinlan-ea.deno.net)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md`)*
  > 04 · home &larr; back to index 04. Navigation API + DPU Links inside this demo are intercepted by navigation.addEventListener('navigate') , fetched as fragments, and streamed into #content via streamHTMLUnsafe() . URL an...

#### 📚 Platform Documentation & References

- [Coherent story for HTML-setting methods · Issue #11669 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11669) *(github.com)*
- [8.4 Dynamic markup insertion](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [Element: setHTMLUnsafe() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/setHTMLUnsafe) *(developer.mozilla.org)*
- [Element: appendHTMLUnsafe() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/appendHTMLUnsafe) *(developer.mozilla.org)*
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `domparser` on [wpt.fyi](https://wpt.fyi/results?q=feature:domparser) (via webstatus.dev) — stable: Chrome 90.9% · Edge 90.9% · Firefox 95.5% · Safari 77.3%; experimental: Chrome 90.9% · Edge 90.9% · Firefox 95.5% · Safari 86.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 11 planned queries, 36 verified) · `Google Search Grounding (gemini-3.8-flash)` (14 found, 13 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "domparser", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "domparser": Chrome 90.9% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 6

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

- **Momentum:** **Moderate** (+52 points since 2026-11-02; footprint 227 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Overscroll Areas is an emerging specification incubated within Open UI and the W3C CSS Working Group that introduces declarative primitives (\`overscrollcontainer\` and \`overscrollarea\`) for building swipe-revealed UI like side drawers and bottom sheets. Currently led by Chromium engineers with an Origin Trial slated for Chrome 157, the feature offloads gesture momentum and animations directly to the browser compositor thread. However, cross-browser standard alignment remains in its infancy as neither Gecko nor WebKit have established formal positions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams should test the feature behind experimental flags in Chromium builds to provide feedback on gesture physics and API design. For production environments, teams must continue using established JavaScript gesture handlers or Scroll-Driven Animations while progressive enhancement patterns for overscroll areas mature.
- In active Origin Trial in Chrome 157. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "A first look at native swipe menus with overscroll area in HTML" (1 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [A first look at native swipe menus with overscroll area in HTML](https://news.ycombinator.com/item?id=50698957) — *Hacker News (1 pts, 0 comments)*

#### 📰 Ecosystem Blogs & Articles

- [A first look at native swipe menus with overscroll area in HTML](https://utilitybend.com/blog/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html) *(utilitybend.com · 2026-11-30T12:32:06Z)*
- [daily.dev](https://daily.dev/posts/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html-bmgf28n3p) *(daily.dev)*
  > \*\*Overscroll Areas\*\* (developed under W3C CSSWG Level 2 and Open UI specifications) introduces web primitives that allow HTML elements to anchor to the overscroll boundaries of scroll containers \*\*The Solution:\*\* Overscr...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/swipe-to-reveal) *(developer.chrome.com)*
  > This allows elements to be dragged or revealed via swipe gestures natively inside the browser’s scroll compositor engine The explainer highlights performance gains: delegating swipe momentum and snap points to browser co...
- [master.dev](https://blog.master.dev/a-first-look-at-native-swipe-menus-with-overscroll-area-in-html) *(blog.master.dev)*
  > Demonstrates the declarative HTML syntax using \`&lt;body overscrollcontainer&gt;\` and \`&lt;aside overscrollarea&gt;\` Explains how \*\*Invoker Commands\*\* (\`command="toggle-overscroll"\` or \`command="show-overscroll"\` with \`commandfor="m...
- [\[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17620.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Overscroll Areas Chromestatus Wed, 30 Sep 2026 12:21:40 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Intent to Prototype: Overscroll Gestures](https://www.mail-archive.com/blink-dev@chromium.org/msg14574.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Overscroll Gestures Chromestatus Mon, 08 Sep 2025 07:53:42 -0700 Contact emails \[email&#160;prot...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17620.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Overscroll Areas Chromestatus Wed, 30 Sep 2026 12:21:40 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Intent to Prototype: Overscroll Gestures](https://www.mail-archive.com/blink-dev@chromium.org/msg14574.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Intent to Prototype: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Overscroll Gestures Chromestatus Mon, 08 Sep 2025 07:53:42 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Ready for Developer Testing: Overscroll Gestures](http://www.mail-archive.com/blink-dev@chromium.org/msg16333.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Overscroll Gestures Chromestatus Fri, 17 Apr 2026 11:44:16 -0700 Contact emails ...
- [Re: \[blink-dev\] Intent to Experiment: Overscroll Areas](http://www.mail-archive.com/blink-dev@chromium.org/msg17624.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Overscroll Areas Chris Harrelson Wed, 30 Sep 2026 13:09:38 -0700 LGTM On Wed, Sep 30, 202...
- [Overscroll areas · Issue #4707 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4707) *(github.com · 2026-12-03T13:38:10)* *(Cites: `https://chromestatus.com/feature/5261280285949952`)*
  > Overscroll areas · Issue #4707 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...

#### 📚 Platform Documentation & References

- [Overscroll areas · Issue #4707 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4707) *(github.com)*
- [Overscroll Gestures · Issue #1053 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1053) *(github.com)*
- [\[css-overscroll-2\] \`overscroll-container-type\` does not allow mixing \`push\` and \`overlay\` types for distinct overscroll areas in one single overscroll container · Issue #14715 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14715) *(github.com)*
- [\[scroll-animations?\] Proposal: Add overscroll gestures with ability to reveal elements · Issue #12750 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/12750) *(github.com)*
- [\[css-overscroll-2\] Should OverscrollEvent be more specific to avoid conflicting with WICG proposal · Issue #14614 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14614) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Overscroll Areas Demo](https://flackr.github.io/web-demos/html/overscrollcontainer)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 12 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (1 found, 1 verified) · `Standards Positions` (1 found, 0 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+50 points since 2026-11-09; footprint 695 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** Local Network Access (LNA) restrictions supersede the earlier Private Network Access preflight proposal by requiring HTTPS secure contexts and explicit user permission prompts before public websites can reach local or loopback address spaces. Chromium is actively deploying this security posture through granular permissions (\`local-network\` and \`loopback-network\`), while Mozilla Gecko and Apple WebKit express broad consensus on the core security objectives.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should ensure all web applications making local or loopback requests run exclusively in Secure Contexts (HTTPS) and audit subresource fetch operations targeting local IP ranges. Teams developing local companion apps or internal tools should test using browser flags and enterprise allowlists while implementing graceful fallbacks for denied permission prompts.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1969916: Local network access restrictions for webrtc](https://bugzilla.mozilla.org/show_bug.cgi?id=1969916) `[NEW]`

#### 📦 Polyfills & NPM Ecosystem

- [qz-lna](https://www.npmjs.com/package/qz-lna) `v0.1.3` — Helpers for Local Network Access restrictions

#### 📰 Ecosystem Blogs & Articles

- [New permission prompt for Local Network Access  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/local-network-access) *(developer.chrome.com)*
  > The \*\*Local Network Access (LNA)\*\* specification (formerly \*Private Network Access\* or \*PNA\*) introduces a security model in Chromium browsers designed to prevent public websites from silently probing or attacking local ...
- [appspot.com](https://cr-status.appspot.com/feature/5152728072060928?gate=5199213979500544) *(cr-status.appspot.com)*
  > The \*\*Local Network Access (LNA)\*\* specification (formerly \*Private Network Access\* or \*PNA\*) introduces a security model in Chromium browsers designed to prevent public websites from silently probing or attacking local ...
- [Local Network Access  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access) *(developer.chrome.com)*
  > \*\*The Solution:\*\* Rather than relying solely on server-side CORS preflight opt-ins (the previous PNA approach), Chrome gated local network and loopback requests behind explicit \*\*user permission prompts\*\* and \*\*Secure Co...
- [chromeenterprise.google](https://chromeenterprise.google/policies/local-network-access-restrictions-temporary-opt-out) *(chromeenterprise.google)*
  > \*\*Chrome 156 / M163:\*\* Sunset of temporary enterprise opt-out policies (\`LocalNetworkAccessRestrictionsTemporaryOptOut\`)
- [dev.to](https://dev.to/johnettagaweraks/local-network-access-permissions-do-not-replace-server-authorization-3fob) *(dev.to)*
  > \*\*"Local Network Access Permissions Do Not Replace Server Authorization" (DEV Community):\*\* Highlights a crucial security distinction: browser permission prompts only gate \*\*reachability\*\*; they do not grant \*\*authorizat...
- [daily.dev](https://daily.dev/posts/explainers-by-googlers-local-network-access-a-proposal-to-restrict-sites-from-accessing-a-users-lo-qspky3bf4) *(daily.dev)*
  > \*\*Hacker News & Community Discussions:\*\* Developers noted that while the permission prompt protects end-users, it changes web app behavior for internal tools, requiring explicit user consent before a web dashboard can in...

#### 🔗 Inbound Citations & Reverse Links

- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; In...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409;...

#### 📚 Platform Documentation & References

- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)*
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)*
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com)*
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)*
- [Request for Position: Local Network Access · Issue #520 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/520) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Local network access restrictions Demo](https://local-network-access-testing.glitch.me)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `local-network-access` on [wpt.fyi](https://wpt.fyi/results?q=feature:local-network-access) (webstatus.dev has no pass rates for it)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 53 verified) · `Google Search Grounding (gemini-3.8-flash)` (15 found, 14 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (2 found, 1 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (5 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 1 verified) · `web-features mapping` *(group "local-network-access", shared with 7 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "local-network-access": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+50 points since 2026-11-09; footprint 231 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"IndexedDB SQLite backend Firefox Safari browser consensus"`, `"Chrome 156 IndexedDB SQLite backend dev intent web platform"`
- **Analysis:** Chromium's internal rewrite of IndexedDB onto a SQLite backend replaces its legacy LevelDB and flat-file architecture to eliminate long-standing reliability and data corruption issues in offline-first web applications. The web-visible IndexedDB JavaScript API remains entirely unchanged while bringing internal behavior into alignment with Firefox and Safari. Chrome 156 enables SQLite by default for newly created data stores, leaving existing LevelDB stores untouched until a future migration phase.

**Key Recommendations & Takeaways:**
- Actionable Advice: Application teams do not need to alter their IndexedDB JavaScript code, but they should update automated integration tests to run against clean browser profiles and incognito windows to exercise the new SQLite code path. Testing storage routines in Firefox or Safari provides an ideal benchmark for how the app will behave in Chromium under the new backend.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Chrome IndexedDB: SQLite back end" (4 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Chrome IndexedDB: SQLite back end](https://news.ycombinator.com/item?id=48118595) — *Hacker News (4 pts, 0 comments)*

#### 📰 Ecosystem Blogs & Articles

- [IndexedDB: SQLite backend (in-memory contexts)](https://chromestatus.com/feature/5126896685809664) *(chromestatus.com)*
  > Chromium has rewritten its internal \*\*IndexedDB\*\* engine to use \*\*SQLite\*\* as its storage backend, replacing the legacy implementation built on a hybrid of LevelDB and flat files \*\*Motivation & Reliability:\*\* The primary...
- [Chrome 156 Moves IndexedDB to SQLite: What Changes for Your Offline-First App \| Trade Assistance LLC](https://trade-assistance.com/blog/indexeddb-sqlite-backend-chrome-156) *(trade-assistance.com)*
  > Chromium has rewritten its internal \*\*IndexedDB\*\* engine to use \*\*SQLite\*\* as its storage backend, replacing the legacy implementation built on a hybrid of LevelDB and flat files \*\*No Web API Changes:\*\* The web-facing In...
- [chromium.org](https://issues.chromium.org/issues/40253999) *(issues.chromium.org)*
  > LevelDB suffered from unmaintained code bases, issues like tombstone accumulation, data corruption, and missing data reports from complex offline-first Web Apps For years, web apps building complex SQLite-over-IndexedDB ...
- [Chrome 156 IndexedDB SQLite Migration: What You Need to Know \| Alexander Burgos](https://alexanderburgos.netlify.app/blog/chrome-156-indexeddb-sqlite-migration) *(alexanderburgos.netlify.app)*
  > Replacing it with SQLite brings ACID compliance, standardized Write-Ahead Logging (WAL), and a more predictable data recovery model \*\*No Web API Changes:\*\* The web-facing IndexedDB JavaScript API (\`indexedDB.open()\`, \`ID...
- [Web-Facing Change PSA: IndexedDB: SQLite backend](https://groups.google.com/a/chromium.org/g/blink-dev/c/jS0khnC5IWA) *(groups.google.com)*
  > \*\*Browser Convergence:\*\* With Chrome transitioning to SQLite, Chromium aligns with Firefox (Gecko) and Safari (WebKit), both of which already use SQLite as their underlying backend for IndexedDB However, the change resol...
- [windowsforum.com](https://windowsforum.com/news/chrome-156-uses-sqlite-for-new-indexeddb-stores-windows-update-and-testing-guide.449458) *(windowsforum.com)*
  > \*\*"Split-Brain" Rollout Risks:\*\* Technical articles emphasize that because Step 2 only affects \*new\* databases, developers will temporarily operate in a "split-brain" environment where some users are on LevelDB while new...

#### 🔗 Inbound Citations & Reverse Links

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

- Share of tests passing in the web-features group `indexeddb` on [wpt.fyi](https://wpt.fyi/results?q=feature:indexeddb) (via webstatus.dev) — stable: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 95.8%; experimental: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 99.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 11 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (8 found, 1 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "indexeddb", shared with 16 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "indexeddb": Chrome 99.5% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Moderate** (+50 points since 2026-11-09; footprint 170 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"backgroundFetch.fetch CORS local network access"`, `"CORS enforcement for Background Fetch Chrome 157"`
- **Analysis:** The Background Fetch API remains a Chromium-exclusive feature, with Chrome 157 enforcing strict Cross-Origin Resource Sharing (CORS) and Local Network Access (LNA) checks to eliminate security policy bypasses. This update aligns Chromium's implementation with the WICG specification, ensuring background downloads adhere to the same security boundaries as standard Fetch requests. While Safari/WebKit and Firefox/Gecko show no posture toward adopting Background Fetch, this update standardizes request security across Chromium engines.

**Key Recommendations & Takeaways:**
- Actionable Advice: Audit service worker \`registration.backgroundFetch.fetch()\` calls to ensure target file servers return proper \`Access-Control-Allow-Origin\` headers and satisfy Local Network Access policies. Maintain standard \`fetch()\` or traditional download fallbacks for users on non-Chromium browsers such as Safari and Firefox.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [vercel.app](https://informai.vercel.app/chrome-157-background-fetch-cors-enforced) *(informai.vercel.app)*
  > Starting in \*\*Chrome 157\*\*, Chromium enforces Cross-Origin Resource Sharing (CORS) rules and Local Network Access (LNA) checks for requests made using the \*\*Background Fetch API\*\* As a result, cross-origin downloads init...
- [chromestatus.com](https://chromestatus.com/feature/6210300985606144/activity) *(chromestatus.com)*
  > Previously, Chromium’s implementation lacked full CORS and preflight enforcement for background downloads, creating potential security vulnerabilities where malicious sites could attempt to bypass cross-origin restrictio...
- [google.com](https://issuetracker.google.com/496008447) *(issuetracker.google.com)*
  > Previously, Chromium’s implementation lacked full CORS and preflight enforcement for background downloads, creating potential security vulnerabilities where malicious sites could attempt to bypass cross-origin restrictio...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Status Entry\*\*: Formally announces "CORS enforcement for Background Fetch" as shipped in Chrome 157
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/cors-enforcement-for-background-fetch/same-origin) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Showcase\*\*: Explains where CORS errors manifest in code Specifically, in the Service Worker event pipeline, a CORS failure surfaces when attempting to access \`record.responseReady\`, causing the fetch op...
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-157-text-overflow-html-streaming) *(stacklumen.com)*
  > \*\*Stacklumen Chrome 157 Release Summary\*\*: Advises developers to audit all Service Worker \`registration.backgroundFetch.fetch()\` calls in production It also reminds developers that because Background Fetch remains a Chro...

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

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (50 found across 11 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "background-fetch", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background-fetch": Chrome 37.5% passing (stable))* · `Sources cited by the AI synthesis` (2 found, 2 verified)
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

- **Momentum:** **Moderate** (+50 points since 2026-11-09; footprint 170 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Exposing \`ProgressEvent\` in \`ServiceWorkerGlobalScope\` resolves a Web IDL discrepancy across worker contexts, aligning Chromium in Chrome 157 with the WHATWG XMLHttpRequest specification. The update allows developers to construct \`ProgressEvent\` objects with \`lengthComputable\`, \`loaded\`, and \`total\` properties inside service workers without introducing \`XMLHttpRequest\` or automatic fetch progress events. This change completes global scope consistency so utility code can be shared seamlessly across window and worker contexts.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should use feature detection (\`typeof ProgressEvent !== 'undefined'\`) inside service worker scripts before instantiating custom progress events. For maximum backwards compatibility with legacy service worker runtimes, fallback to standard object payloads when transmitting progress metadata via \`postMessage\`.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/expose-progressevent-in-service-workers/scope-matrix) *(chrome-platform-showcase.com)*
  > \*\*"Expose ProgressEvent in service workers"\*\* brings \`ProgressEvent\` support into the \`ServiceWorkerGlobalScope\` Historically, the Blink rendering engine exposed the \`ProgressEvent\` constructor in \`Window\`, \`DedicatedWor...
- [chromestatus.com](https://chromestatus.com/feature/5069584943153152/activity) *(chromestatus.com)*
  > Developers confirmed that manual verification in \`Content Shell\` and DevTools verified \`lengthComputable\`, \`loaded\`, \`total\`, and \`isTrusted\` attributes inside \`ServiceWorkerGlobalScope\`
- [Faking progress (service worker edition)](https://remysharp.com/2016/12/20/faking-progress-service-worker-edition) *(remysharp.com)*
  > \*\*Progress Reporting over \`postMessage\`\*\*: Service workers handling complex asset caching during installation can construct structured \`ProgressEvent\` objects and send them back to active client tabs via \`Client.postMess...
- [web.dev](https://web.dev/articles/two-way-communication-guide) *(web.dev)*
  > \*\*Progress Reporting over \`postMessage\`\*\*: Service workers handling complex asset caching during installation can construct structured \`ProgressEvent\` objects and send them back to active client tabs via \`Client.postMess...
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 C...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > The XMLHttpRequest Standard already &gt; &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the &gt; existing exposure requirement in service workers.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 C...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/OSSCA-chromium/contributions/issues/485) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) *(developer.mozilla.org)*
- [github.com](https://github.com/GoogleChrome/workbox/issues/2498) *(github.com)*
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.5% · Firefox 96.6% · Safari 94.6%; experimental: Chrome 95.7% · Edge 95.5% · Firefox 96.6% · Safari 96.6%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 11 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "xhr", shared with 6 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "xhr": Chrome 95.7% passing (stable))*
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

- **Momentum:** **Emerging** (+40 points since 2026-11-09; footprint 320 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Enhanced Canvas TextMetrics expands Canvas 2D text APIs with granular text shaping inspection, selection bounding boxes, and glyph cluster operations, targeting shipping in Chrome 160 following extensive origin trials. Spearheaded by Google and Igalia, the proposal eliminates reliance on heavy WebAssembly text-shaping libraries and offscreen DOM measurement workarounds. Platform enthusiasm is strong, though complete cross-browser consensus across WebKit and Gecko remains in active discussion.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams building canvas editors or animated typography should begin prototyping with feature detection (such as checking for \`getSelectionRects\` on \`TextMetrics.prototype\`). Production systems should treat the API as a progressive enhancement, maintaining current DOM-measurement or WASM-shaping fallbacks until Safari and Firefox deliver native support.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @shallawa: "&gt; This API should only be used for use cases where HTML-in-Canvas would not be appropriate--and it would be good to clarify here what those use cases ..."
- Standards Activity (Mozilla): Latest discussion from @schenney-chromium: "Yes. The need for per-grapheme rendering control is still there, along with ways to facilitate editing. While HTML-in-Canvas covers the use cases for ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[HTML Canvas\] TextMetrics Additions for Editing and Graphic Design](https://github.com/WebKit/standards-positions/issues/436) [open] `topic: web apis`, `from: Google`, `from: Igalia`
  > *Latest discussion from @shallawa: "&gt; This API should only be used for use cases where HTML-in-Canvas would not be appropriate--and it would be good to clarify here what those use cases ..."*
- **Mozilla:** [\[HTML Canvas\] TextMetrics Additions](https://github.com/mozilla/standards-positions/issues/1144) [open] `venue: WHATWG`, `topic: API`
  > *Latest discussion from @schenney-chromium: "Yes. The need for per-grapheme rendering control is still there, along with ways to facilitate editing. While HTML-in-Canvas covers the use cases for ..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v141/enhanced-canvas-textmetrics) *(chrome-platform-showcase.com)*
  > Historically, the \`TextMetrics\` interface provided basic atomic measurements (such as advance width and font baselines), forcing canvas-based application developers to create complex workarounds, approximate character wi...
- [Lesson 15 - Text rendering \| An infinite canvas tutorial](https://infinitecanvas.cc/guide/lesson-015) *(infinitecanvas.cc)*
  > Historically, the \`TextMetrics\` interface provided basic atomic measurements (such as advance width and font baselines), forcing canvas-based application developers to create complex workarounds, approximate character wi...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v144/enhanced-canvas-textmetrics) *(chrome-platform-showcase.com)*
  > \`selectionRects(start, end)\` returns exact highlighted bounding boxes across wrapped lines, bi-directional (BiDi) runs, and complex scripts Methods like \`advanceToPosition()\` and \`positionToAdvance()\` map pixel clicks di...
- [chrome.com](https://developer.chrome.com/release-notes/144?hl=it) *(developer.chrome.com)*
  > \*\*Article/Source\*\*: \*Chrome Platform Status & Chrome 144 / Chrome Release Announcements\* \*\*Summary\*\*: Chrome officially announced the Origin Trial for "Enhanced Canvas TextMetrics" (starting in Chrome 144)
- [wpt.fyi](https://wpt.fyi/results/html/canvas/element/text/2d.text.shape.glyph-clusters-position.tentative.html) *(wpt.fyi)*
  > \*\*Article/Source\*\*: \*MDN Documentation Requests & WPT (Web Platform Tests)\* \*\*Summary\*\*: Test suites added to \`web-platform-tests\` (WPT) validate compliance for \`ShapedText::glyphClusters()\` and \`ShapedText::glyphRuns()\`...
- [googleusercontent.com](https://doc-3io0-4ra0-issuetracker.googleusercontent.com/issues/559195585/resources) *(doc-3io0-4ra0-issuetracker.googleusercontent.com)*
  > \*\*Article/Source\*\*: \*MDN Documentation Requests & WPT (Web Platform Tests)\* Documentation tracking on MDN records the transition from basic \`TextMetrics\` (width/height bounds) to the new multi-run shaping primitives

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact email...
- [\[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15075.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Tue, 04 Nov 2025 12:11:02 -0800 \*Contact ema...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:2...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17454.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Alex Russell Mon, 14 Sep 2026 14:17:56 -0700 LGTM1. Le...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15087.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Chris Harrelson Wed, 05 Nov 2025 05:59:31 -0800 LG...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics) *(developer.mozilla.org)*
- [github.com](https://github.com/web-platform-tests/interop/issues/817) *(github.com)*
- [Canvas Text Metrics for Editing, Art and Design · Issue #1095 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1095) *(github.com)*
- [design-reviews#1095: Canvas Text Metrics for Editing, Art and Design](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1095) *(tag-github-bot.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-14 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0002.html) *(lists.w3.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 14 planned queries, 22 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 3 · Standards Comments Read: 7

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

- **Momentum:** **Emerging** (+40 points since 2026-11-16; footprint 295 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Web Authentication Conditional UI Passive Mode (also known as Ambient mode) extends passkey conditional mediation to arbitrary web pages without requiring an HTML sign-in form or autofill input field. Currently progressing through a Chromium origin trial (Chrome 159 to 170) alongside active W3C WebAuthn specification proposals, the API aims to solve the passkey discovery problem by showing non-modal ambient sign-in suggestions. While Chromium actively leads the effort, cross-browser consensus remains pending formal evaluations from Safari and Firefox engineers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development and identity teams should experiment with Passive Mode during the Chrome origin trial to prototype ambient re-authentication flows, while continuing to rely on form-based Conditional UI and explicit modal WebAuthn requests as baseline fallbacks for broad cross-browser support.
- In active Origin Trial in Chrome 159. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebAuthn Conditional UI without autofill](https://github.com/WebKit/standards-positions/issues/729) [open] 
- **Mozilla:** [Web Authentication: Conditional UI without Autofill](https://github.com/mozilla/standards-positions/issues/1475) [open] `venue: W3C`, `topic: API`
  > *Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."*

#### 📰 Ecosystem Blogs & Articles

- [Intent to Experiment: Web Authentication Conditional UI Passive Mode](https://groups.google.com/a/chromium.org/g/blink-dev/c/r966iWtg1UM/m/PryvAu7jAQAJ) *(groups.google.com)*
  > Intent to Experiment: Web Authentication Conditional UI Passive Mode Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE4...
- [Passkey Autofill and Conditional UI Implementation Guide](https://nhimg.org/passkey-conditional-ui-autofill-guide) *(nhimg.org)*
  > \*\*No Form Required:\*\* Traditional Conditional Mediation requires an HTML \`&lt;input autocomplete="username webauthn"&gt;\` field inside a sign-in form \*\*Solving the "Discovery Problem":\*\* The developer community has widely ackn...
- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/5068149209825280) *(img480-dot-cr-status.appspot.com)*
  > \*\*Non-Modal UI:\*\* When a user visits a site where they possess valid credentials (passkeys or saved passwords), the browser renders an unobtrusive, non-modal ambient UI (such as an omnibox chip or floating prompt) \*\*Over...
- [Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase](https://chrome-platform-showcase.com/v157/web-authentication-conditional-ui-passive-mode) *(chrome-platform-showcase.com)*
  > Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase 'passive' is accepted even with the flag off). - runtime\_enabled\_features.json5: WebAuthenticationAmbient, status "experimental", ori...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-authentication) *(developer.chrome.com)*
  > \*\*Source:\*\* \*Chrome for Developers\* & GitHub Pages Demos \*\*Overview:\*\* Practical integration examples show developers how to feature-detect \`uiMode\` capability alongside modern WebAuthn capabilities like the Signal API
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-management) *(developer.chrome.com)*
  > \*\*Overview:\*\* Practical integration examples show developers how to feature-detect \`uiMode\` capability alongside modern WebAuthn capabilities like the Signal API

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor ...
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/webauthn/pull/2485`)*
  > I&#x27;ve put up &lt;strong&gt;https://github.com/w3c/webauthn/pull/2485&lt;/strong&gt; with this proposal. -- GitHub Notification of comment by kenrb Please view or discuss this issue at…

#### 📚 Platform Documentation & References

- [Allow Conditional Mediation without autofill · Issue #2144](https://github.com/w3c/webauthn/issues/2144) *(github.com)*
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com)*
- [github.com](https://github.com/w3ctag/design-reviews/issues/1291) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/729) *(github.com)*
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [Web Authentication Conditional UI Passive Mode Demo](https://kenrb.github.io/test/ambient/index.html)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webauthn` on [wpt.fyi](https://wpt.fyi/results?q=feature:webauthn) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 62% · Safari 26%; experimental: Chrome 100% · Edge 100% · Firefox 68% · Safari 30%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webauthn`](https://webstatus.dev/features/webauthn), shared with 19 other ChromeStatus features*

- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/163))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (51 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webauthn", shared with 19 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webauthn": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (+40 points since 2026-11-09; footprint 245 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The Shared MessagePort for AudioWorklet standardizes direct communication between the main thread (\`AudioWorklet\`) and the execution context (\`AudioWorkletGlobalScope\`) via dedicated \`port\` properties. Aligned with the Web Audio API 1.1 specification and enabled by default in Chrome 160 (with existing implementation in Firefox), it removes the requirement to instantiate dummy \`AudioWorkletProcessor\` nodes solely for message passing or WebAssembly module transfers. Engine consensus is strong across standard groups, with active WebKit standards review currently underway.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web audio teams should adopt progressive enhancement by checking \`if ('port' in audioContext.audioWorklet)\` before sending setup payloads directly to the worklet. Maintain fallback bootstrap processor logic for legacy browsers and older WebKit builds until Safari ships support.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Shared MessagePort for AudioWorklet](https://github.com/WebKit/standards-positions/issues/739) [open] 
  > *Latest discussion from @MaheshBharadwaj: "CC: @hoch @jyavenard  @youennf..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/5079784523694080) *(img624-dot-cr-status.appspot.com)*
  > The \*\*Shared MessagePort for AudioWorklet\*\* feature introduces a direct, built-in communication channel between the main thread (\`AudioWorklet\`) and the audio execution thread (\`AudioWorkletGlobalScope\`) via a read-only ...
- [chromium.org](https://issues.chromium.org/446920095) *(issues.chromium.org)*
  > Historically, to transfer initial configuration data, environment settings, or WebAssembly (\`.wasm\`) binary modules into an \`AudioWorkletGlobalScope\`, developers were forced to create "bootstrap" or "dummy" \`AudioWorklet...
- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact e...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17989.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet 'Mahesh Kannan' via blink-dev Tue, 10 Nov 2026...
- [\[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet](http://www.mail-archive.com/blink-dev@chromium.org/msg17960.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Shared MessagePort for AudioWorklet Chromestatus Sun, 08 Nov 2026 14:14:07 -0800 Contact e...
- [\[blink-dev\] Intent to Prototype: Shared AudioWorklet port](http://www.mail-archive.com/blink-dev@chromium.org/msg16227.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Shared AudioWorklet port Chromestatus Tue, 31 Mar 2026 21:46:16 -0700 Contact emails \[email...
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,
- [third\_party/blink/renderer/platform/runtime\_enabled\_features.json5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)* *(Cites: `https://chromestatus.com/feature/5079784523694080`)*
  > // &lt;strong&gt;https://chromestatus.com/feature/5079784523694080&lt;/strong&gt; &lt;strong&gt;name: &quot;AudioWorkletSharedPort&lt;/strong&gt;&quot;, · status: &quot;experimental&quot;,

#### 📚 Platform Documentation & References

- [AudioWorklet: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet/port) *(developer.mozilla.org)*
- [AudioWorkletGlobalScope: port - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope/port) *(developer.mozilla.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/739) *(github.com)*
- [AudioWorkletGlobalScope - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletGlobalScope) *(developer.mozilla.org)*
- [content/files/en-us/web/api/audioworklet/port/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/audioworklet/port/index.md?plain=1) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `audio-worklet` on [wpt.fyi](https://wpt.fyi/results?q=feature:audio-worklet) (via webstatus.dev) — stable: Chrome 88.1% · Edge 88.1% · Firefox 71.4% · Safari 76.2%; experimental: Chrome 97.6% · Edge 95.2% · Firefox 71.4% · Safari 85.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`audio-worklet`](https://webstatus.dev/features/audio-worklet), shared with 3 other ChromeStatus features*

- **Chrome usage:** 0.002% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/152))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (68 found across 13 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "audio-worklet", shared with 3 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "audio-worklet": Chrome 88.1% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (+40 points since 2026-11-09; footprint 240 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`datagramsReadableType\` constructor option standardizes stream configuration for WebTransport datagrams, making a standard \`ReadableStream\` the default while requiring an explicit \`"bytes"\` setting for Bring Your Own Buffer (BYOB) byte streams. This default protects packet boundary integrity and empty datagrams for standard readers, while still giving high-performance applications allocation control. Browser consensus is firmly unified, with Chromium, Gecko, and WebKit standardizing the API syntax across modern releases.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams currently using BYOB readers with WebTransport datagrams must update their \`WebTransport\` constructor calls to explicitly specify \`datagramsReadableType: "bytes"\` to prevent runtime \`TypeError\` errors in updated engines. For default datagram readers, standard message-oriented reading remains fully backward-compatible.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5148774971342848?gate=6221308500246528) *(chromestatus.com)*
  > The \*\*\`WebTransportOptions.datagramsReadableType\`\*\* constructor option allows web developers to explicitly specify the type of \`ReadableStream\` used for incoming WebTransport datagrams \*\*Default Behavior (\`datagramsReada...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aa86417.edf999b6.71d4e.0a07.GAE%40google.com) *(groups.google.com)*
  > \*\*Resource\*\*: \*Chrome Platform Status\* & \*Blink Intent to Prototype/Ship\* \*\*Rationale\*\*: WebTransport datagrams are discrete messages rather than raw byte sequences
- [chromestatus.com](https://chromestatus.com/feature/5148774971342848/activity) *(chromestatus.com)*
  > \*\*Compatibility Notice\*\*: Existing Chromium applications that previously acquired BYOB readers without passing constructor options will receive a \`TypeError\` once the feature ships unless updated to pass \`datagramsReadab...
- [\[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17839.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport Datagram readable stream type Chromestatus Wed, 21 Oct 2026 13:52:50 -...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17891.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Alex Russell Wed, 28 Oct 2026 10...
- [\[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type](http://www.mail-archive.com/blink-dev@chromium.org/msg17898.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport Datagram readable stream type 'Monica Chintala' via blink-dev ...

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

- [WebTransport: datagrams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/datagrams) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [github.com](https://github.com/vmeansdev/webtransport-bun) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [github.com](https://github.com/zoharbabin/webrtc-inspector/issues/95) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+40 points since 2026-11-09; footprint 220 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"site github com mozilla standards positions scroll snap single axis scroll container"`, `"single axis scroll containers scroll snap css"`, `"single axis scroll containers overflow clip scroll snap"`
- **Analysis:** The 'Scroll snap for single-axis scroll containers' feature resolves a long-standing CSS limitation by allowing single-axis scrollers (such as those configured with 'overflow: auto clip') to process scroll snap alignment exclusively along their active scrolling axis. Enabled by default in Chrome 159, the feature allows snap area requirements on the non-scrolling, clipped axis to propagate upward to ancestor scroll containers rather than locking both dimensions. While Chromium is leading implementation as part of the broader CSSWG Scroll Snap Module Level 1 updates, standards positions in Gecko and WebKit remain open as vendors review edge cases like mixed writing modes.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should adopt per-axis scroll snap behavior using progressive enhancement techniques today. While Chrome 159+ provides native per-axis snap propagation, teams should thoroughly test nested scrollers in Firefox and Safari to ensure layouts degrade gracefully when non-Chromium engines treat the scroller as a 2D snap area.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/712) [open] `topic: css`, `venue: W3C CSS WG`
- **Mozilla:** [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1445) [open] `topic: CSS`
  > *Latest discussion from @hiikezoe: "Looks basically reasonable to me.    That's said, it seems that the spec change hasn't yet clarified mixed up writing mode cases. From a sentence of t..."*

#### 📰 Ecosystem Blogs & Articles

- [Ready for developer testing: Single-axis scroll containers  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/single-axis-scroll-containers-ready-for-testing) *(developer.chrome.com)*
  > \*\*Source:\*\* \`developer.chrome.com\` \*\*Summary:\*\* This article explores the root CSS quirk that previously forced \`overflow-x: scroll\` combined with \`overflow-y: visible\` to compute \`overflow-y\` to \`auto\` or \`scroll\`, unin...
- [chrome.com](https://developer.chrome.com/release-notes/153) *(developer.chrome.com)*
  > The post introduces explicit single-axis scroll syntax (\`overflow: auto clip\` / \`overflow: scroll clip\`) and details how scroll-dependent features—such as \`position: sticky\` and \*\*CSS Scroll Snap\*\*—behave per-axis withou...
- [chromium.org](https://issues.chromium.org/440038212) *(issues.chromium.org)*
  > It details the spec work led by Google engineers (David Liu, Robert Flack, Vladimir Levin, Free Debreuil) and notes the rollout milestones starting across Chrome 153–159 release channels
- [web.dev](https://web.dev/blog/web-platform-09-2026) *(web.dev)*
  > \*\*Source:\*\* \`web.dev\` & \`developer.chrome.com\` \*\*Summary:\*\* Highlighted in release digests (Chrome 153 and Chrome 156 updates), single-axis scroll containers are presented alongside related CSS features such as \`scroll-a...
- [web.dev](https://web.dev/blog/web-platform-08-2026) *(web.dev)*
  > \*\*Summary:\*\* Highlighted in release digests (Chrome 153 and Chrome 156 updates), single-axis scroll containers are presented alongside related CSS features such as \`scroll-axis-lock\` (preventing gesture railing) and \`scr...
- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17201.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Scroll snap for single-axis scroll containers Chromestatus Mon, 17 Aug...
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5086608215900160`)*
  > Feedback so far: Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5086608215900160&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #1445 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1445) *(github.com)*
- [Other Spec Review: Scroll snap for single-axis scroll container · Issue #1266 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1266) *(github.com)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers · Issue #712 · WebKit/standards-positions](https://github.com/WebKit/standards-positions/issues/712) *(github.com)*
- [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) *(tag-github-bot.w3.org)*
- [\[css-scroll-snap-1\] Support scroll snap for single-axis scroll containers #14018 by lcdavid94 · Pull Request #14354 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14354) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.9% · Edge 87.6% · Firefox 83.3% · Safari 69.9%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 83.3% · Safari 74.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- **Chrome usage:** 0.2% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-snap", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-snap": Chrome 90.9% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 2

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

- **Momentum:** **Emerging** (+40 points since 2026-11-09; footprint 220 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`WebTransportReceiveStream\` interface standardizes the incoming stream class for WebTransport unidirectional and bidirectional streams, bringing native \`getStats()\` telemetry (\`bytesReceived\` vs. \`bytesRead\`) to modern web runtimes. With Chrome 159 shipping the specialized subclass by default alongside existing WebKit support, Chromium catches up with the W3C WebTransport specification. Ecosystem consensus is solid, as browser vendors align on providing fine-grained network diagnostics for high-throughput and latency-sensitive web applications.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams using WebTransport should immediately adopt progressive enhancement by checking \`typeof stream.getStats === 'function'\` before querying per-stream telemetry. While major engines now support or are refining the interface, maintaining fallback monitoring for legacy generic \`ReadableStream\` instances ensures smooth runtime compatibility.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2058634: \[wpt-sync\] Sync PR 61577 - Test https://w3c.github.io/webtransport/#webtransportreceivestream-pull-bytes](https://bugzilla.mozilla.org/show_bug.cgi?id=2058634) `[NEW]`
- **Mozilla (Gecko):** [Bug #2078342: A pending read() on a WebTransportReceiveStream rejects with a TypeError instead of a WebTransportError after the peer sends RESET\_STREAM](https://bugzilla.mozilla.org/show_bug.cgi?id=2078342) `[NEW]`
- **Mozilla (Gecko):** [Bug #2082932: New wpt failures in /webtransport/ \[receive-stream-stats.https.any.worker.html, receive-stream-stats.https.any.serviceworker.html, receive-stream-stats.https.any.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2082932) `[NEW]`
- **Mozilla (Gecko):** [Bug #2083993: WebTransport keeps every closed send and receive stream object alive in the content process until the session ends](https://bugzilla.mozilla.org/show_bug.cgi?id=2083993) `[NEW]`
- **Mozilla (Gecko):** [Bug #2093442: WebTransportReceiveStream.getStats() drops bytesReceived after the transport is closed](https://bugzilla.mozilla.org/show_bug.cgi?id=2093442) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5109912169480192?gate=6345164527370240) *(cr-status.appspot.com)*
  > It handles incoming unidirectional streams (\`WebTransport.incomingUnidirectionalStreams\`) as well as the readable side of bidirectional streams Its core enhancement is the asynchronous \*\*\`getStats()\`\*\* method, which repo...
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > This is particularly useful when handling high-throughput WebTransport streams (such as video frames or high-frequency game state objects) where application processing might lag behind network delivery \*\*Key Content\*\*: D...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \*\*Key Content\*\*: Chrome Platform Status entries and Microsoft Edge 159 Web Platform Release Notes outline the transition from generic \`ReadableStream\` instances to the specialized \`WebTransportReceiveStream\` class
- [appspot.com](https://chromiumdash.appspot.com/commit/dcf3dc7323729d905934d3d939192c1bf0917ebd) *(chromiumdash.appspot.com)*
  > \*\*Key Content\*\*: Chromium commit notes detail the addition of cross-browser Web Platform Tests for \`WebTransportReceiveStream.getStats()\` \*\*Insights\*\*: Tests verify counter accuracy under various conditions, including fu...
- [\[blink-dev\] Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17842.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport receive stream Chromestatus Wed, 21 Oct 2026 18:31:31 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream](http://www.mail-archive.com/blink-dev@chromium.org/msg17896.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport receive stream Mike Taylor Wed, 28 Oct 2026 19:46:04 -0700 LGTM3 On 1...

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

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream) *(developer.mozilla.org)*
- [w3.org](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [WebTransportReceiveStream: getStats() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportReceiveStream/getStats) *(developer.mozilla.org)*
- [GitHub - dacely-cloud/rwebtransport: A fully-compatible WebTransport client for Node.js, powered by Cloudflare quiche + BoringSSL via neon. · GitHub](https://github.com/dacely-cloud/rwebtransport) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2024/WD-webtransport-20240531) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 13 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (10 found, 5 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+40 points since 2026-11-09; footprint 185 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransportError API alignment update brings Chromium into compliance with the W3C WebTransport specification by introducing the standard \`(message, options)\` constructor signature, expanding stream error codes to full 32-bit unsigned integers, and enabling structured cloning serialization. Ecosystem consensus across engine maintainers is solid, with Mozilla holding a positive standards position and WebKit landing updated constructor behaviors as part of Interop 2026 conformance efforts. This update eliminates longstanding spec mismatches and enables low-latency real-time applications to transmit rich error states seamlessly across worker boundaries.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt the modern \`new WebTransportError(message, options)\` constructor for newly authored code and take advantage of native structured cloning when communicating across Web Workers. Existing codebases using legacy dictionary constructors will continue to operate without mandatory migration.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > Chromium's implementation of \`WebTransportError\` predated the final W3C WebTransport specification The update aligns Chromium’s implementation with the standard through three primary changes
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > &lt;strong&gt;This aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Structured cloning changes from throwing &gt; DataCloneError to succeeding.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API&lt;/strong&gt; with the · &lt;strong&gt;This aligns the existing WebTransportError API with the current specification&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API with the current&lt;/strong&gt; · specification. Existing error values from 0–255 retain identical behavior,
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long&lt;/strong&gt;…

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...

#### 📚 Platform Documentation & References

- [The structured clone algorithm - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/webtransporterror/index.md?plain=1) *(github.com)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/index.md?plain=1) *(github.com)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 12 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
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

- **Momentum:** **Emerging** (+30 points since 2026-11-09; footprint 210 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Apply object fit and object position to SVG in object embed WebKit standards positions"`, `"object fit object position SVG object embed Chrome Intent to Ship"`, `"object fit object position SVG embedded replaced element Igalia"`
- **Analysis:** Chromium 158 enables default support for CSS \`object-fit\` and \`object-position\` on SVG documents loaded inside \`&lt;object&gt;\` and \`&lt;embed&gt;\` tags, resolving a long-standing rendering inconsistency. Previously, Chromium and Safari stretched embedded SVGs to the entire element content box regardless of CSS rules. This update aligns Chromium with Firefox and the HTML/CSS Images standards, treating embedded SVG documents identically to \`&lt;img&gt;\` and \`&lt;video&gt;\` replaced elements.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can start utilizing \`object-fit\` and \`object-position\` on \`&lt;object&gt;\` and \`&lt;embed&gt;\` elements for Chromium and Firefox environments. Because Safari still stretches embedded SVGs, teams targeting full cross-browser visual parity should test in Safari and keep SVG \`preserveAspectRatio\` attributes or container fallback techniques in place until WebKit implements the behavior.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LTBpnJ0nhoc/m/GtckHcRCCgAJ) *(groups.google.com)*
  > The Web Platform feature \*\*"object-fit and object-position apply to SVG documents in \`&lt;object&gt;\` and \`&lt;embed&gt;\`"\*\* updates how browser rendering engines treat SVG documents embedded via \`&lt;object&gt;\` or \`&lt;embed&gt;\` tags Sizing ...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*How it works:\*\* When SVG documents are loaded via \`&lt;object&gt;\` or \`&lt;embed&gt;\` tags, the browser treats them as replaced elements
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=317804) *(bugs.webkit.org)*
  > Sizing and positioning inside the element's content box follow CSS \`object-fit\` (e.g., \`contain\`, \`cover\`, \`scale-down\`) and \`object-position\` rules, behaving identically to \`&lt;img&gt;\` or \`&lt;video&gt;\` content \*\*Historical Cont...
- [google.com](https://issuetracker.google.com/issues/41302806) *(issuetracker.google.com)*
  > \*\*Summary:\*\* Authored by Felipe Erias (Igalia) on behalf of the Blink SVG team, the official Intent to Ship formally announced default support for \`object-fit\` and \`object-position\` on embedded SVGs Beyond simple visual ...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/93ad2edf-af73-4e2e-a3e9-81700e2aeb0e%40chromium.org) *(groups.google.com)*
  > \*\*Summary:\*\* Authored by Felipe Erias (Igalia) on behalf of the Blink SVG team, the official Intent to Ship formally announced default support for \`object-fit\` and \`object-position\` on embedded SVGs
- [semanticdiff.com](https://app.semanticdiff.com/gh/web-platform-tests/wpt/commit/21f0e6f95c5d72d6ecac6f8d2bbb99b6be96b2d4) *(app.semanticdiff.com)*
  > Beyond simple visual scaling, the patch addressed complex rendering side-effects, ensuring \`IntersectionObserver\`, hit-testing for pointer events, and \`scrollIntoView()\` map correctly to the offset replaced content rect ...

#### 📚 Platform Documentation & References

- [Apply object-fit and object-position to SVG in object/embed tags · Issue #726 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/726) *(github.com)*
- [object-fit and object-position are ignored for SVG embedded via &lt;object&gt; and &lt;embed&gt; by Ahmad-S792 · Pull Request #75745 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/75745) *(github.com)*
- [\[svg\] Use the replaced content rect for embedded SVG documents by chromium-wpt-export-bot · Pull Request #64519 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64519) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 45.7% · Edge 45.7% · Firefox 96.4% · Safari 42.9%; experimental: Chrome 97.9% · Edge 96.4% · Firefox 96.4% · Safari 96.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 11 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "object-fit", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "object-fit": Chrome 45.7% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+30 points since 2026-11-09; footprint 175 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Source Specific Multicast" Direct Sockets blink-dev Intent to Ship"`, `""Source Specific Multicast for Direct Sockets API""`, `""Direct Sockets API" "Source Specific Multicast" Mozilla WebKit standards position"`
- **Analysis:** Source-Specific Multicast (SSM) for the Direct Sockets API enhances UDP networking by enabling applications to filter multicast traffic directly at the OS network layer by sender IP. Driven by Chromium to align with modern IETF recommendations (RFC 8815), it mitigates denial-of-service and spoofing vectors in low-level web applications. However, because it is restricted to Chrome's Isolated Web App (IWA) architecture, engine consensus outside Chromium is nonexistent.

**Key Recommendations & Takeaways:**
- Actionable Advice: Use SSM for Direct Sockets strictly when targeting enterprise or desktop environments using Chrome Isolated Web Apps. Standard web applications should continue utilizing WebRTC or WebTransport for cross-browser real-time networking, feature-detecting \`multicastController\` support before attempting source-filtered multicast joins.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/461262401) *(issuetracker.google.com)*
  > \*\*Source-Specific Multicast (SSM) for the Direct Sockets API\*\* extends the networking capabilities of \*\*Isolated Web Apps (IWAs)\*\* by enabling web applications to filter incoming UDP multicast traffic by sender IP addres...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/9_85J-eehT8) *(groups.google.com)*
  > This aligns the Web Platform with modern IETF standards (RFC 4607, RFC 8815) \*\*Resource:\*\* \*"Source Specific Multicast for Direct Sockets API"\* (Chrome Platform Status Entry & Google Groups Intent)
- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 202...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Mon, 19...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17733.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Chromestatus Wed, 14 Oct 202...
- [webadb.online blog](https://webadb.online/blog) *(webadb.online)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > As of today, the &lt;strong&gt;feature page for SSM (6208452397498368) says nothing about the revert&lt;/strong&gt;; the Blink component page says Reverted in the recent-commits…
- [Ready for Developer Testing: Source Specific Multicast for Direct Sockets API](https://groups.google.com/a/chromium.org/g/blink-dev/c/vMmLZVd7rQI) *(groups.google.com · 2026-02-21T00:00:00)* *(Cites: `https://chromestatus.com/feature/6208452397498368`)*
  > Ready for Developer Testing: Source Specific Multicast for Direct Sockets API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE4...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17792.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Alex Russell Mon, 19...
- [Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API](http://www.mail-archive.com/blink-dev@chromium.org/msg17818.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/direct-sockets/blob/main/docs/multicast-explainer.md`)*
  > Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Source Specific Multicast for Direct Sockets API Mike Taylor Wed, 21 ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/direct-sockets/issues/80) *(github.com)*
- [Multicast: disallow ASM/SSM mixing per group, validate leaveGroup(), handle close by kkroo · Pull Request #86 · WICG/direct-sockets · GitHub](https://github.com/WICG/direct-sockets/pull/86) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Source Specific Multicast for Direct Sockets API Demo](https://blockcast.network/live)
- [Source Specific Multicast for Direct Sockets API Demo](https://chromewebstore.google.com/detail/multicast-gateway-beacon/djikmiecejmojgcglkfmihhkfgekjlaj)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (4 found, 2 verified)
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

- **Momentum:** **Emerging** (+30 points since 2026-11-16; footprint 120 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Chromium 159 introduces a distinct TypeError message string when deduplicated requests under Service Worker Static Routing's 'race-network-and-fetch-handler' mode are cancelled pre-settlement, establishing telemetry parity with Navigation Preload. While this behavioral refinement unblocks web developers migrating off Navigation Preload by eliminating false-positive network error spikes in client telemetry, Chromium engineers consider string matching a short-term workaround while pursuing a standardized Fetch cancellation API in WHATWG. Broader engine momentum for Service Worker Static Routing remains strong following Safari 27's implementation, though this specific exception message refinement is currently Chromium-specific.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams migrating to Static Routing can immediately use the detailed error message in telemetry filters to suppress false-positive alerts on Chromium browsers, but should avoid building application control logic around message string matching. For cross-browser resilience, ensure error handling logic handles both specific cancellation strings and generic fetch rejections gracefully.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/5124748525830144?gate=6639049170354176) *(img624-dot-cr-status.appspot.com)*
  > When a rule specifies \`race-network-and-fetch-handler\`, Chromium races a network fetch against the service worker's \`fetch\` handler If \`fetch(event.request)\` is called inside the handler, Chromium deduplicates the underl...
- [chromium.org](https://issues.chromium.org/584629540) *(issues.chromium.org)*
  > \*\*Resource:\*\* \*Chromium Issues 584504247 & 584629540 ("Replace custom race-network-and-fetch-handler aborted TypeError message with standardized Fetch error API")\* \*\*Short-term Workaround:\*\* The custom \`TypeError\` messag...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Service...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship:...

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 12 planned queries, 10 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 2 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "service-workers-static-routes" has no test results)*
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

- **Momentum:** **Emerging** (+20 points since 2026-11-09; footprint 415 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`focus-without-user-activation\` Permissions Policy provides embedders with declarative control to prevent embedded content from programmatically stealing input focus without explicit user interaction. Enabled by default in Chromium-based browsers starting with Chrome 158 and Edge 158, the feature mitigates serious security risks like keystroke hijacking while eliminating screen reader accessibility disruptions. Although Chromium is the only shipping engine today, WebKit has formally supported the spec and Mozilla is actively evaluating it without objections.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should implement \`Permissions-Policy: focus-without-user-activation=()\` HTTP response headers or iframe \`allow\` attributes immediately on pages hosting third-party widgets and advertising embeds. Because unrecognized Permissions Policy directives are safely ignored by non-supporting browsers like Firefox and Safari, this serves as an instant, zero-risk progressive security enhancement.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @aprotyas: "Given our supportive position, there's now a bug tracking the WebKit implementation for \`focus-without-user-activation\`: https://bugs.webkit.org/show\_..."
- Standards Activity (Mozilla): Latest discussion from @ffiori: "cc @smaug---- @zcorpan..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\`focus-without-user-activation\` feature policy](https://github.com/WebKit/standards-positions/issues/406) [closed] `position: support`, `topic: web apis`, `venue: WHATWG HTML Workstream`, `from: Microsoft`
  > *Latest discussion from @aprotyas: "Given our supportive position, there's now a bug tracking the WebKit implementation for \`focus-without-user-activation\`: https://bugs.webkit.org/show\_..."*
- **Mozilla:** [\`focus-without-user-activation\` feature policy](https://github.com/mozilla/standards-positions/issues/1080) [open] `venue: WHATWG`, `team: Security`
  > *Latest discussion from @ffiori: "cc @smaug---- @zcorpan..."*
- **W3C TAG:** ['focus-without-user-activation' permissions policy](https://github.com/w3ctag/design-reviews/issues/1066) [closed] `Venue: WHATWG`, `Resolution: satisfied`, `Venue: WebAppSec WG`, `Topic: Feature Policy`, `Focus: Accessibility (complete)`
  > *Latest discussion from @matatk: "Hi @ffiori. Thanks for your updates to the explainer; they're helpful, and we continue to be happy with the direction the work has taken, so will clos..."*

#### 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/focus-without-user-activation-permissions-policy-chrome-158) *(trade-assistance.com)*
  > Historically, third-party embeds could execute JavaScript calls like \`element.focus()\`, \`window.focus()\`, or use \`autofocus\` to steal keyboard focus away from the top-level host page without any user interaction Existing...
- [caniuse.com](https://caniuse.com/wf-focus-without-user-activation) *(caniuse.com)*
  > \*\*Status:\*\* Shipped in Chromium-based browsers starting with \*\*Chrome 158\*\* and \*\*Microsoft Edge 158\*\*
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig/m/WSWz-Iv5AgAJ) *(groups.google.com)*
  > \*\*WebKit / Safari:\*\* WebKit standard position issue expressed positive support for the policy \*\*Gecko / Firefox:\*\* Mozilla standards positioning remains under discussion with no blocker raised
- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus W...
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Ferna...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus W...
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Ferna...
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com · 2026-11-18T08:26:58)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Source: chrome 158.0.8127.36 &lt;strong&gt;(https://chromestatus.com/feature/5179186249465856)&lt;/strong&gt;
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com · 2026-08-14T17:31:47)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with anot...

#### 📚 Platform Documentation & References

- [webappsec-permissions-policy/policies/focus-without-user-activation.md at main · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/blob/main/policies/focus-without-user-activation.md) *(github.com)*
- [Permissions Policy - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy) *(developer.mozilla.org)*
- [\`focus-without-user-activation\` feature policy · Issue #406 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/406) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1080) *(github.com)*
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 33 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (1 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 7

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
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Intent to Ship CSSImportRule styleSheet"`, `"CSSImportRule styleSheet null supports"`, `"CSSImportRule styleSheet null chromestatus chromium"`
- **Analysis:** Chromium has aligned CSSImportRule.styleSheet with the CSSOM and CSS Cascade 5 specifications by returning null when an @import rule has no associated stylesheet, such as when its supports() condition evaluates to false, during pending fetches, or upon loading failures. Previously, Chromium exposed a phantom empty CSSStyleSheet object for unassociated imports, creating subtle interoperability discrepancies with Firefox and Safari. This update establishes consistent cross-engine behavior and enforces standard nullability semantics across the CSS Object Model.

**Key Recommendations & Takeaways:**
- Actionable Advice: Engineering teams should audit DOM stylesheet inspection utilities and add explicit null guards or optional chaining (e.g., rule.styleSheet?.cssRules) before accessing properties of CSSImportRule. Relying on styleSheet returning a dummy object for unmatched supports() conditions or broken imports will cause unhandled runtime crashes in modern browsers.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Allow CSSImportRule.styleSheet to be null](https://github.com/WebKit/standards-positions/issues/325) [open] `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @annevk: "I'm still concerned about this not being clearly defined, yes. For one, having CSS Cascade monkey patch how a CSSOM property should behave seems wrong..."*

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5123480866783232?gate=6592750389690368) *(cr-status.appspot.com)*
  > The \*\*\`CSSImportRule.styleSheet\`\*\* property returns \*\*\`null\`\*\* when an \`@import\` rule has no associated style sheet An \`@import ... supports(...)\` feature query condition evaluates to \*\*false\*\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/cssimportrule-stylesheet) *(chrome-platform-showcase.com)*
  > The \*\*\`CSSImportRule.styleSheet\`\*\* property returns \*\*\`null\`\*\* when an \`@import\` rule has no associated style sheet An \`@import ... supports(...)\` feature query condition evaluates to \*\*false\*\*
- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09403.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Mike Taylor Sat, 24 Feb 2024 14:14:58 -0800 On 2/23/24 8:31 AM, Amos...
- [\[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09402.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet 'Dan Clark' via blink-dev Fri, 23 Feb 2024 17:41:36 -0800 An interes...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](http://www.mail-archive.com/blink-dev@chromium.org/msg17953.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet \[email&#160;protected\] Fri, 06 Nov 2026 09:56:52 -0800 Thanks for th...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09382.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSImportRule.styleSheet Euisang Lim Thu, 22 Feb 2024 08:06:53 -0800 Contact emails \[email&...
- [Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09403.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSImportRule.styleSheet Mike Taylor Sat, 24 Feb 2024 14:14:58 -0800 On 2/23/24 8:31 AM, Amos...
- [\[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet](https://www.mail-archive.com/blink-dev@chromium.org/msg09402.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSSImportRule.styleSheet 'Dan Clark' via blink-dev Fri, 23 Feb 2024 17:41:36 -0800 An interes...
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com · 2026-10-29T23:03:41)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [Release merge\_pr\_43441 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_43441) *(github.com)* *(Cites: `https://chromestatus.com/feature/5123480866783232`)*
  > I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/ku3YsLTllY4 ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5123480866783232&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [CSSImportRule - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/CSSImportRule) *(developer.mozilla.org)*
- [CSSImportRule: styleSheet property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSImportRule/styleSheet) *(developer.mozilla.org)*
- [Allow CSSImportRule.styleSheet to be null · Issue #325 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/325) *(github.com)*
- [CSSImportRule.styleSheet: handle nullable return values · Issue #3171 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/3171) *(github.com)*
- [Release merge\_pr\_43441 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_43441) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `import` on [wpt.fyi](https://wpt.fyi/results?q=feature:import) (via webstatus.dev) — stable: Chrome 97% · Edge 97% · Firefox 100% · Safari 97%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 97%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 11 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "import", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "import": Chrome 97% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 3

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

- **Momentum:** **Emerging** (+20 points since 2026-11-09; footprint 325 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The addition of styleDuration and forcedStyleDuration to the Long Animation Frames (LoAF) API in Chrome 157 closes a critical diagnostic gap by separating style recalculations from layout rendering work. Performance engineers and Real User Monitoring (RUM) providers strongly welcome the fine-grained timing data for pinpointing Interaction to Next Paint (INP) bottlenecks and layout thrashing in production. However, overall cross-browser interoperability remains uneven because the underlying LoAF API is currently shipped only in Chromium browsers.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web performance teams should instrument these new duration properties via progressive enhancement inside existing PerformanceObserver handlers today. By checking for the presence of styleDuration and forcedStyleDuration, monitoring tools can immediately surface detailed rendering breakdowns in Chromium browsers without risking errors in non-supporting engines.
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
  > The \*\*Long Animation Frames (LoAF) API\*\* update adding \`styleDuration\` and \`forcedStyleDuration\` (alongside \`layoutDuration\` and \`forcedLayoutDuration\`) enhances front-end performance debugging by separating rendering ta...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/qvGqBcSOFTQ/m/mvEiCIGOCAAJ) *(groups.google.com)*
  > \*\*Improves Real User Monitoring (RUM):\*\* Enables developers to detect whether rendering delays—affecting metrics like Interaction to Next Paint (INP)—are driven by heavy CSS selectors, complex layout trees, or layout thr...
- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5171478175809536?gate=6516503656660992) *(img896-dot-cr-status.appspot.com)*
  > \*\*Feature Entry & Intent to Experiment:\*\* The \*Chrome Platform Status\* listing for \*"Long Animation Frames style and layout duration"\*
- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri,...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; I...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopi...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16017.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopify) Fri,...
- [Intent to Ship: Long Animation Frames style and layout duration](https://groups.google.com/a/chromium.org/g/blink-dev/c/jWDYVP9tbgU/m/ia0jxTpZCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Intent to Ship: Long Animation Frames style and layout duration Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; I...
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab o...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16034.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopi...
- [Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration](http://www.mail-archive.com/blink-dev@chromium.org/msg16020.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5171478175809536`)*
  > Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Long Animation Frames style/layout duration Yoav Weiss (@Shopi...

#### 📚 Platform Documentation & References

- [Long animation frame timing - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Long_animation_frame_timing) *(developer.mozilla.org)*
- [Long Animation Frames style and layout duration · Issue #39 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/39) *(github.com)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-01-20 (public-web-perf@w3.org from January 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Jan/0007.html) *(lists.w3.org)*
- [Weekly github digest (Web Performance WG specs) from W3C Webmaster via GitHub API on 2026-02-03 (public-web-perf@w3.org from February 2026)](https://lists.w3.org/Archives/Public/public-web-perf/2026Feb/0000.html) *(lists.w3.org)*
- [Long Animation Frames style and Layout duration · Issue #4453 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4453) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (65 found across 11 planned queries, 29 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (4 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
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

- **Momentum:** **Emerging** (+20 points since 2026-11-09; footprint 310 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"OfflineAudioContext incremental rendering Chrome 158"`, `"startRendering chunkSize OfflineAudioContext incremental rendering"`
- **Analysis:** OfflineAudioContext incremental rendering enables web applications to process audio graphs in bounded sample chunks using \`startRendering(chunkSize)\`, eliminating front-loaded memory allocations that previously caused tab crashes on long exports. Chrome and Edge 158 ship this feature by default, solving a key bottleneck for web-based media creation tools. Mozilla has taken an official positive stance with Gecko tracking bugs opened, while WebKit has an active bug under review.

**Key Recommendations & Takeaways:**
- Actionable Advice: Media engineering teams should adopt progressive enhancement today by attempting chunked \`startRendering()\` calls and streaming chunks into WebCodecs where supported. Teams must retain a fallback path that handles full-buffer allocation for Firefox and Safari until their implementations ship.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "Mozilla position: \*\*positive\*\*. We plan to implement this. Bug: https://bugzilla.mozilla.org/show\_bug.cgi?id=2089657..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **7 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [OfflineAudioContext Incremental Rendering](https://github.com/WebKit/standards-positions/issues/724) [open] 
- **Mozilla:** [OfflineAudioContext Incremental Rendering](https://github.com/mozilla/standards-positions/issues/1456) [closed] `venue: W3C`, `position: positive`, `topic: API`
  > *Latest discussion from @padenot: "Mozilla position: \*\*positive\*\*. We plan to implement this. Bug: https://bugzilla.mozilla.org/show\_bug.cgi?id=2089657..."*
- **W3C TAG:** [Other Spec Review: OfflineAudioContext Incremental Rendering](https://github.com/w3ctag/design-reviews/issues/1282) [open] `Progress: untriaged`, `Review type: later review`

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2089657: Support incremental rendering in OfflineAudioContext](https://bugzilla.mozilla.org/show_bug.cgi?id=2089657) `[NEW]`
- **WebKit (Safari):** [Bug #332496: OfflineAudioContext should support close() and chunked startRendering](https://bugs.webkit.org/show_bug.cgi?id=332496) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/6UFBOKVfnyg/m/Tvwx7uvyDwAJ) *(groups.google.com)*
  > Historically, rendering audio graphs offline required \`OfflineAudioContext\` to allocate an \`AudioBuffer\` for the entire audio duration upfront before rendering could begin For large scale or long-duration projects—such a...
- [caniuse.com](https://caniuse.com/wf-offline-audio-context-incremental-rendering) *(caniuse.com)*
  > The updated specification introduces an optional \`chunkSize\` parameter to \`OfflineAudioContext.startRendering()\` \*\*Compatibility Tracking:\*\* Tracked on \*\*CanIUse\*\* and \*\*Web Platform DX (\`web-features\`)\*\* as a key upgrad...
- [google.com](https://issuetracker.google.com/issues/571867211) *(issuetracker.google.com)*
  > \*\*Contributors:\*\* Gabriel Brito (Microsoft), Hongchan Choi (Google), and Michael Wilson (Chromium) \*\*Key Details:\*\* Chrome Platform Status tracks the feature's landing in Chromium (target milestone \*\*Chrome 158\*\*)
- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/5109900936085504?gate=6495103520735232) *(img480-dot-cr-status.appspot.com)*
  > \*\*Mozilla:\*\* Issued a \*\*positive\*\* standards position on the feature
- [\[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17760.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Chromestatus Thu, 15 Oct 2026 16:46:46 -07...
- [\[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17318.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering Chromestatus Thu, 27 Aug 2026 14...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17760.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: OfflineAudioContext incremental rendering Chromestatus Thu, 15 Oct 2026 16:46:46 -07...
- [\[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17318.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > \[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: OfflineAudioContext incremental rendering Chromestatus Thu, 27 Aug 2026 14...
- [\[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17791.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering 'Dan Clark' via blink-dev Mon, 19 ...
- [Re: \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering](http://www.mail-archive.com/blink-dev@chromium.org/msg17788.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > Re: \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: OfflineAudioContext incremental rendering Mike Taylor Mon, 19 Oct 20...
- [Other Spec Review: · Issue #1282 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1282) *(github.com · 2026-09-24T02:01:32)* *(Cites: `https://chromestatus.com/feature/5109900936085504`)*
  > Status/issue trackers for implementations: &lt;strong&gt;https://chromestatus.com/feature/5109900936085504&lt;/strong&gt;

#### 📚 Platform Documentation & References

- [OfflineAudioContext Incremental Rendering · Issue #4473 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4473) *(github.com)*
- [Web Audio API 1.1](https://www.w3.org/TR/webaudio-1.1) *(w3.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/OfflineAudioContext/OfflineAudioContext) *(developer.mozilla.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/724) *(github.com)*
- [Other Spec Review: · Issue #1282 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1282) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [OfflineAudioContext incremental rendering Demo](https://gabrielsanbrito.github.io/demo_pages/oac-incremental-rendering)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (2 found, 2 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (6 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (+20 points since 2026-11-09; footprint 295 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Single-axis scroll containers extend the CSS overflow property to allow combining scrollable values on one axis with clip on the other (such as overflow: scroll clip), preventing browsers from automatically computing the clipped axis into a 2D scroller. This resolves a long-standing layout issue by enabling position: sticky elements to track separate scroll ancestors per axis and preventing off-axis shifting during DOM scroll operations. Chromium leads deployment with default enablement in Chrome 156, following W3C TAG review satisfaction.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers should adopt single-axis scroll containers as a progressive enhancement, guarding per-axis sticky layouts with @supports named-feature(single-axis-scroll-container) while maintaining graceful fallbacks for Safari and Firefox until cross-browser interoperability is complete.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @theres-waldo: "&gt; The complexity here seems quite high and it seems it could be rather confusing for authors... Though maybe that's just temporary thing. But I get th..."
- Standards Activity (W3C TAG): Latest discussion from @lukewarlow: "Hi @freedebreuil the TAG has discussed this and we're satisfied with this change.  Thanks for flying TAG..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "New in Chrome 153" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [Chrome for Developers on X: "New in Chrome 153" / X](https://x.com/ChromiumDev/status/2098134897923658034) — *Twitter / X by @ChromiumDev (0 likes/RTs, 0 replies)*

#### 🏛️ Browser Standards Positions

- **WebKit:** [Single-axis scroll containers](https://github.com/WebKit/standards-positions/issues/680) [open] `topic: css`, `from: Google`, `topic: scrolling`
- **Mozilla:** [Single-axis scroll containers](https://github.com/mozilla/standards-positions/issues/1418) [open] `venue: W3C`, `topic: CSS`
  > *Latest discussion from @theres-waldo: "&gt; The complexity here seems quite high and it seems it could be rather confusing for authors... Though maybe that's just temporary thing. But I get th..."*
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
  > The \*\*Single-axis scroll containers\*\* feature extends the CSS \`overflow\` property, allowing developers to combine scrollable values (\`auto\`, \`scroll\`, \`hidden\`) on one axis with \`clip\` on the other (e.g., \`overflow: scro...
- [Single-axis scroll containers – River Writes - A MediaWiki Blog](https://blog.river.me/single-axis-scroll) *(blog.river.me)*
  > The \*\*Single-axis scroll containers\*\* feature extends the CSS \`overflow\` property, allowing developers to combine scrollable values (\`auto\`, \`scroll\`, \`hidden\`) on one axis with \`clip\` on the other (e.g., \`overflow: scro...
- [ics.media](https://ics.media/en/entry/261104) *(ics.media)*
  > Historically, CSS forced both axes to become scrollable whenever one axis was given a scrollable value \*\*Per-axis \`position: sticky\`:\*\* Descendant elements with \`position: sticky\` can now stick to different scroll contai...
- [localenhance.com](https://labs.localenhance.com/labs/two-axes) *(labs.localenhance.com)*
  > \*\*LocalEnhance Labs:\*\* \*"TWO AXES: the sticky element that could not pick a scroller"\* \*\*Highlights:\*\* Offers a performance comparison between the traditional JavaScript approach (which required main-thread scroll listen...
- [\[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg16097.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Chro...
- [\[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17194.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Alex Russell Mon, 17 Aug 2026 11:59:23 -0700 Hey Free, Dan...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg16097.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS sticky positioning in single-axis scroll containers Chro...
- [\[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17194.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Alex Russell Mon, 17 Aug 2026 11:59:23 -0700 Hey Free, Dan...
- [Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers](http://www.mail-archive.com/blink-dev@chromium.org/msg17200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Single-axis scroll containers 'Free Debreuil' via blink-dev Mon, 17 Aug 2026 13:...
- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > Feedback so far: Status/issue trackers for implementations: Chromium: &lt;strong&gt;https://chromestatus.com/feature/5067363861004288&lt;/strong&gt;
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1627 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1627) *(github.com)* *(Cites: `https://chromestatus.com/feature/5067363861004288`)*
  > …Chrome Status: &lt;strong&gt;https://chromestatus.com/feature/5067363861004288&lt;/strong&gt; Fixed: 440038212 Fixed: 552456654 Change-Id…

#### 📚 Platform Documentation & References

- [design-reviews#1222: Other Spec Review: Single-Axis Scroll Containers](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1222) *(tag-github-bot.w3.org)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1627 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1627) *(github.com)*
- [Other Spec Review: Single-Axis Scroll Containers · Issue #1222 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1222) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [GitHub - explainers-by-googlers/single-axis-scroll-snap: Scroll snap for single axis scroll containers · GitHub](https://github.com/explainers-by-googlers/single-axis-scroll-snap) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `overflow` on [wpt.fyi](https://wpt.fyi/results?q=feature:overflow) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🌐 Web-features Group Context

*group-level data: web-features [`overflow`](https://webstatus.dev/features/overflow), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/190))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 1 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (5 found, 5 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "overflow", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "overflow": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 9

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

- **Momentum:** **Emerging** (+20 points since 2026-11-02; footprint 260 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`atomic-vec2u-min-max\` WebGPU extension introduces 64-bit atomic minimum and maximum operations in WGSL by utilizing \`atomic&lt;vec2u&gt;\` as a composite surrogate type. Standardized by the W3C GPU for the Web Working Group and enabled by default in Chrome 157, it provides a pragmatic solution for high-performance GPU algorithms on modern graphics APIs without waiting for full 64-bit integer support. All major browser vendors share positive consensus on the specification.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web developers building compute-heavy graphics applications should query \`adapter.features.has('atomic-vec2u-min-max')\` and request the feature conditionally during \`requestDevice()\`. Maintain a fallback strategy, such as 32-bit key packing or multi-pass sorting, for devices or browser environments where 64-bit atomic min/max hardware capability is unavailable.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/r9D1Z_ZfkLE/m/rVvsln1LCgAJ) *(groups.google.com)*
  > To maintain high cross-platform compatibility across desktop and mobile without requiring complete 64-bit integer arithmetic support, the W3C GPU for the Web group scoped this initial feature specifically to 64-bit atomi...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/webgpu-atomic-vec2u-min-max/point-cloud-splatting-benchmark) *(chrome-platform-showcase.com)*
  > \*\*Use Cases Highlighted:\*\* Essential for compute-shader-driven software rendering (such as virtual geometry pipelines, order-independent transparency, and fast point-cloud sorting) where a 64-bit key containing depth and...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/categories/webgpu) *(chrome-platform-showcase.com)*
  > \*\*Resource:\*\* Chrome Platform Showcase & \*Intent to Ship: WebGPU: atomic-vec2u-min-max\* (Chrome for Developers / Google Groups)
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
  > Atomic vec2u min/max · &lt;strong&gt;https://github.com/gpuweb/gpuweb/issues/5071&lt;/strong&gt; · Proprietary + Confidential · None of these are decided, they may not happen. Needs committee discussion and consensus.

#### 📚 Platform Documentation & References

- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [gpuweb/proposals/atomic-64-min-max.md at main · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/blob/main/proposals/atomic-64-min-max.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [2074500 - (webgpu-atomic-vec2u-min-max) WebGPU: support \`atomic-vec2u-min-max\` feature](https://bugzilla.mozilla.org/show_bug.cgi?id=2074500) *(bugzilla.mozilla.org)*
- [Add atomic\_vec2u\_min\_max by MendyBerger · Pull Request #604 · webgpu-native/webgpu-headers · GitHub](https://github.com/webgpu-native/webgpu-headers/pull/604) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webgpu", shared with 44 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webgpu": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+20 points since 2026-11-02; footprint 200 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The CSS Working Group resolved to rename \`position-visibility\` keywords from plural forms (\`anchors-valid\`, \`anchors-visible\`) to singular keywords (\`anchor-valid\`, \`anchor-visible\`) to maintain consistency across the CSS Anchor Positioning specification. Browsers such as Chrome 157 and Safari 27 have adopted the singular syntax while retaining legacy plural aliases to avoid breaking existing web applications. Engine consensus is strong, reinforcing baseline interoperability as browsers transition to the updated spec standard.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should update any existing anchor positioning styles to use \`anchor-valid\` and \`anchor-visible\`. Although browsers maintain backward-compatible aliases for legacy plural keywords, transitioning to the singular syntax now ensures future-proof adherence to the spec.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GIJa0Rnq_XQ/m/UTos9WriCAAJ) *(groups.google.com)*
  > Browsers (starting with Chromium / Chrome) are shipping the singular variants (\`anchor-visible\`, \`anchor-valid\`) and mapping the existing plural versions as aliases Using aliases ensures zero immediate breaking changes f...
- [position-visibility \| CSS-Tricks](https://css-tricks.com/almanac/properties/p/position-visibility) *(css-tricks.com)*
  > \*\*\`anchor-visible\`:\*\* Hides the anchored element (e.g., a tooltip or popover) if the anchor element itself completely overflows its scroll container or is obscured \*\*\`anchor-valid\`:\*\* Strongly hides the target element if...
- [stylescss.com](https://www.stylescss.com/v2-properties/position-visibility-en.php) *(stylescss.com)*
  > \*\*\`anchor-visible\`:\*\* Hides the anchored element (e.g., a tooltip or popover) if the anchor element itself completely overflows its scroll container or is obscured \*\*\`anchor-valid\`:\*\* Strongly hides the target element if...
- [youtube.com](https://www.youtube.com/watch?v=b8duTFBvH0o) *(youtube.com)*
  > Modern tooltips and dropdowns combine \`position-area\`, \`position-try-fallbacks\`, and \`position-visibility: anchor-visible\` to gracefully hide anchored popups when an anchor element is scrolled off-screen
- [youtube.com](https://www.youtube.com/watch?v=lXS2P3xtAUY) *(youtube.com)*
  > Transitioning to singular terms (\`anchor-valid\` / \`anchor-visible\`) makes keyword naming consistent across other anchor properties like \`anchor()\`, \`anchor-size()\`, \`anchor-name\`, \`anchor-scope\`, and \`position-anchor\`
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…

#### 🔗 Inbound Citations & Reverse Links

- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Se...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and depr...

#### 📚 Platform Documentation & References

- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [\[css-anchor-position\] Details on "anchors-valid" · Issue #10201 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10201) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 95.1% · Edge 95.3% · Firefox 82.2% · Safari 92.3%; experimental: Chrome 97.4% · Edge 97.2% · Firefox 88.2% · Safari 92.9%

#### 🌐 Web-features Group Context

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 11 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(group "anchor-positioning", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "anchor-positioning": Chrome 95.1% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (+19 points since 2026-11-09; footprint 695 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** The Web Install API (\`navigator.install()\`) alongside the declarative HTML \`&lt;install&gt;\` element allows websites to prompt users to install Progressive Web Apps from same-origin or cross-origin manifest URLs. Co-developed by Microsoft Edge and Chrome engineers, the capability shipped in Chromium 158 desktop releases with dedicated Permissions Policy (\`web-app-installation\`) and enterprise policy controls. However, the feature remains a single-engine capability due to explicit architectural opposition from WebKit and formal rejection during W3C TAG design reviews.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building PWAs or internal web app directories should implement \`navigator.install()\` and \`&lt;install&gt;\` strictly as a progressive enhancement for Chromium browsers. Web applications must continue providing standard web app manifests and standard fallback UX for Safari and Firefox users.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "The Web Install API is ready for testing" (3 points, 0 comments).

#### ⚡ What Happened This Week

- 💬 **1 new community discussions** found
- 📰 **4 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [The Web Install API is ready for testing](https://news.ycombinator.com/item?id=46040517) — *Hacker News (3 pts, 0 comments)*
- 🐦 [窓の杜 on X: "「Google Chrome 158」が公開 ～204件の脆弱性を修正、「XSLT」サポートが終了／「Web Install API」対応、Android版では「WebHID」にも https://t.co/7ZYDTn3omz" / X](https://x.com/madonomori/status/2122903906049257557) — *Twitter / X by @madonomori (0 likes/RTs, 0 replies)*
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
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > Starting in \*\*Chrome 158\*\*, the \*\*Web Install API\*\* provides a modern, standardized mechanism for websites to prompt users to install Progressive Web Apps (PWAs) It moves the web platform away from the complex, same-orig...
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > The Web Install API introduces two complementary entry points \*\*HTML \`&lt;install&gt;\` Element\*\*: A declarative HTML element rendered as a trustworthy, browser-controlled button that triggers the native install dialog without ...
- [Web Install API: navigator.install and the HTML install Element](https://pwastore.io/web-install-api) *(pwastore.io)*
  > \*\*Permissions Policy (\`web-app-installation\`)\*\*: Enables sites and iframes to explicitly allow or restrict who can initiate web app installations on their origins (defaulting to \`self\`) Cross-origin installs enforce a tw...
- [swrice.com](https://swrice.com/web-install-api) *(swrice.com)*
  > It allows full visual customization and programmatic error handling (e.g., managing user rejections quieted as \`AbortError\`) Launched for desktop Chromium browsers (Windows, macOS, Linux, ChromeOS) in \*\*Chrome 158\*\*
- [crestdesign.in](https://crestdesign.in/blog/chrome-web-install-api-install-button) *(crestdesign.in)*
  > \*\*Focus\*\*: Practical code samples, fallback strategies, and React component integrations

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > The &lt;install&gt; element enables ... with navigator.install(), the imperative entry point to the same installation capability: https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/5183481574850560&lt;/strong&gt;…
- [Intent to Prototype: Web Install API](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyIcrJX33ik) *(groups.google.com · 2024-04-12T00:00:00)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > Intent to Prototype: Web Install API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Web Ins...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Ship: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Install API 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:37:56 -0700 Contact emails \[email&#160;protect...
- [\[blink-dev\] Intent to Prototype: Web Install API](https://www.mail-archive.com/blink-dev@chromium.org/msg09966.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Prototype: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Install API 'Diego Gonzalez' via blink-dev Fri, 12 Apr 2024 08:27:16 -0700 Contact emails \[email...
- [\[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16259.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5183481574850560`)*
  > \[blink-dev\] Intent to Extend Experiment: Web Install API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Web Install API 'Lia Hiscock' via blink-dev Fri, 03 Apr 2026 11:25:40 -0700 Contact ...

#### 📚 Platform Documentation & References

- [WEB INSTALL API Diego González, Amanda Baker with guests](https://www.w3.org/2024/Talks/TPAC/breakouts/web-install-api.pdf) *(w3.org)*
- [github.com](https://github.com/w3ctag/design-reviews/issues/888) *(github.com)*
- [github.com](https://github.com/khmyznikov/pwa-install) *(github.com)*
- [Installing web apps as a new platform feature – 12 March 2024](https://www.w3.org/2024/03/12-installing-web-apps-breakout-2024-minutes.html) *(w3.org)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Web Install API Demo](https://microsoftedge.github.io/Demos/pwa-install-api)
- [Web Install API Demo](https://kbhlee2121.github.io/pwa/web-install-manifest-url/index.html)

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `navigator-install` on [wpt.fyi](https://wpt.fyi/results?q=feature:navigator-install) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`navigator-install`](https://webstatus.dev/features/navigator-install)*

- **Chrome usage:** 0% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/375))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 52 verified) · `Google Search Grounding (gemini-3.8-flash)` (13 found, 11 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 2 verified) · `Dev.to Community Blogs` (3 found, 1 verified) · `Hacker News Algolia` (8 found, 1 verified) · `Standards Positions` (5 found, 5 verified) · `Engine Bug Trackers` (10 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 1 verified) · `web-features mapping` *(group "navigator-install", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "navigator-install": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 20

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

- **Momentum:** **Emerging** (+10 points since 2026-11-09; footprint 295 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Prerendering cross-origin iframes allows top-level pages to opt into preloading critical cross-origin embedded frames during speculative navigation using the 'Supports-Loading-Mode: prerender-cross-origin-frames' HTTP response header. Chromium platforms lead enablement in Chrome and Edge M159, while Mozilla and WebKit retain 'no signal' positions due to architectural complexity and third-party isolation considerations. Web developers building complex shell architectures and micro-frontends welcome the capability, though baseline cross-browser interoperability remains limited.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat the HTTP response header strictly as a progressive enhancement on top-level pages where cross-origin iframe initialization is critical to initial user experience. Audit embedded cross-origin scripts to ensure side effects and analytics are safe under speculative execution before deploying the header to production.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### 🏛️ Browser Standards Positions

- **WebKit:** [Prerendering cross-origin iframes](https://github.com/WebKit/standards-positions/issues/636) [open] 
- **Mozilla:** [Prerendering cross-origin iframes](https://github.com/mozilla/standards-positions/issues/1376) [open] 
- **W3C TAG:** [Incubation: Prerendering cross-origin iframes](https://github.com/w3ctag/design-reviews/issues/1207) [closed] `Resolution: satisfied`, `Review type: CG early review`, `Venue: WICG`, `Topic: privacy`, `Missing: Multi-stakeholder support`
  > *Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."*

#### 📰 Ecosystem Blogs & Articles

- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > By default, when a browser speculatively prerenders a page (via the Speculation Rules API), it delays the loading of all cross-origin \`&lt;iframe&gt;\` elements contained within that page until the user actually navigates to (a...
- [Prerender pages in Chrome for instant page navigations  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/prerender-pages) *(developer.chrome.com)*
  > \*\*Article / Release Update:\*\* \*"Prerender pages in Chrome for instant page navigations"\* & \*Chrome Release Notes\* Google’s Web Platform team detailed the evolution of speculative loading, introducing \`Supports-Loading-Mo...
- [Supports-Loading-Mode - Expert Guide to HTTP headers](https://http.dev/supports-loading-mode) *(http.dev)*
  > Documents the structured header syntax (\`Supports-Loading-Mode\`) and its supported directives (\`credentialed-prerender\`, \`fenced-frame\`, and \`prerender-cross-origin-frames\`) Highlights security context requirements (must...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a45fcf5.198129d7.1d0cd0.0014.GAE%40google.com) *(groups.google.com)*
  > \*\*Mozilla Firefox (Gecko) & Apple Safari (WebKit):\*\* Currently marked as \*\*"No signal"\*\* in standards position issues (Mozilla #1376 / WebKit #636) \*\*Web Developers:\*\* Highly positive feedback, particularly from develope...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Con...
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to ...
- [Intent to Experiment: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyGHPL8Z6IY) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Experiment: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Supports-Loading-Mode) *(developer.mozilla.org)*
- [Incubation: Prerendering cross-origin iframes · Issue #1207 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1207) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/148.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/148.md) *(github.com)*
- [GitHub - victorhuangwq/prerender-test · GitHub](https://github.com/victorhuangwq/prerender-test) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `speculation-rules` on [wpt.fyi](https://wpt.fyi/results?q=feature:speculation-rules) (via webstatus.dev) — stable: Chrome 75.9% · Edge 93.1% · Firefox 0% · Safari 13.5%; experimental: Chrome 75.9% · Edge 95% · Firefox 34.9% · Safari 27.2%

#### 🌐 Web-features Group Context

*group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

- **Chrome usage:** 0.11% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/317))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/620)) · concerns: `complexity`

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 23 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "speculation-rules", shared with 15 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "speculation-rules": Chrome 75.9% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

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

- **Momentum:** **Emerging** (+10 points since 2026-11-09; footprint 265 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** The addition of the \`javascriptURLs\` option to \`SanitizerConfig\` and \`Sanitizer\` regularizes how navigation \`javascript:\` URLs are sanitized by replacing implicit method side-effects with explicit configuration. Standardized in the WHATWG HTML standard, the option defaults to \`false\` to preserve XSS-safe security baseline defaults while giving developers explicit control over unsafe rendering flows. Browser vendors share strong consensus on this API refinement, consolidating the platform's native HTML sanitization capabilities.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should embrace native \`setHTML()\` methods while relying on the default secure configuration (\`javascriptURLs: false\`) for untrusted HTML insertion. When working with custom Sanitizer instances or \`setHTMLUnsafe()\`, teams should explicitly set \`javascriptURLs\` and maintain feature-detection or DOMPurify fallback policies for legacy browser engines.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed] `duplicate`
  > *Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."*

#### 📰 Ecosystem Blogs & Articles

- [alfy.blog](https://alfy.blog/2026/05/07/html-sanitizer-api.html) *(alfy.blog)*
  > Conversely, "unsafe" methods (like \`setHTMLUnsafe()\`) omitted this check entirely \*\*Articles:\*\* \*Two Bypasses for Chrome's Sanitizer API (Searchlight Cyber)\* & \*The HTML Sanitizer API (Ahmad Alfy)\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/add-javascripturls-option-to-sanitizerconfig-and-sanitizer/conformance) *(chrome-platform-showcase.com)*
  > Defaults to \`false\` (disallowing \`javascript:\` URLs by default to ensure XSS safety) Added mutation methods like \`Sanitizer.prototype.setJavascriptURLs()\` to the API instance
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/sanitize-untrusted-html) *(developer.chrome.com)*
  > \*\*Article / Entry:\*\* \*Add javascriptURLs option to SanitizerConfig and Sanitizer\* & \*Sanitizing Untrusted HTML (Modern Web Guidance)\* Chrome’s \*Modern Web Guidance\* articles emphasize how developers can construct custom ...
- [slcyber.io](https://www.slcyber.io/research/two-bypasses-for-chromes-sanitizer-api) *(slcyber.io)*
  > \*\*Articles:\*\* \*Two Bypasses for Chrome's Sanitizer API (Searchlight Cyber)\* & \*The HTML Sanitizer API (Ahmad Alfy)\* \*\*Discussion:\*\* Web security researchers and developer blogs highlight why explicit URL control in the S...
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromest...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer ...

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

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SanitizerConfig) *(developer.mozilla.org)*
- [Sanitizer: Document the \`javascriptURL\` option · Issue #862 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/862) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (49 found across 11 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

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

- **Momentum:** **Emerging** (+10 points since 2026-11-09; footprint 160 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The WebTransport anticipated concurrent incoming streams feature allows applications to supply constructor hints that pre-negotiate initial QUIC stream allowances during connection setup. By signaling stream concurrency upfront, the API prevents flow-control delays and eliminates extra round trips for high-concurrency servers. The feature is enabled by default in Chromium and Edge 158, enjoying strong momentum and standardization across browser vendors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams operating multi-stream WebTransport architecture should adopt \`anticipatedConcurrentIncomingUnidirectionalStreams\` and \`anticipatedConcurrentIncomingBidirectionalStreams\` options in their connection constructors immediately. Because browsers safely ignore unrecognised constructor options and enforce standard default stream minimums, the feature acts as an ideal zero-risk progressive enhancement.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2076568: New wpt failures in /webtransport/ \[anticipated-concurrent-incoming-streams.https.any.worker.html, anticipated-concurrent-incoming-streams.https.any.serviceworker.html, anticipated-concurrent-incoming-streams.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2076568) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > Using constructor hints, developers can instruct the browser to negotiate an elevated initial QUIC stream allowance up-front during connection setup \*\*Overview:\*\* Microsoft highlighted the feature in its Edge web platfor...
- [chromestatus.com](https://chromestatus.com/feature/5089961022980096/activity) *(chromestatus.com)*
  > \*\*Overview:\*\* The Chromium feature entry highlights the core motivation: avoiding unnecessary RTTs (round-trip times) when a high-concurrency server needs to create many streams right away
- [\[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17806.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport anticipated concurrent incoming streams Chromestatus Tue, 20...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17827.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Dani...
- [\[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17825.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Yoav Weiss (...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams](http://www.mail-archive.com/blink-dev@chromium.org/msg17828.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport anticipated concurrent incoming streams Alex...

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
- [WebTransport: anticipatedConcurrentIncomingBidirectionalStreams property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/anticipatedConcurrentIncomingBidirectionalStreams) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/webtransport) *(w3.org)*
- [WebTransport: anticipatedConcurrentIncoming\*Streams properties and options by hamishwillee · Pull Request #46334 · mdn/content · GitHub](https://github.com/mdn/content/pull/46334) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (45 found across 12 planned queries, 15 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (2 found, 1 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

---

<a id="6471593202155520-global-privacy-control-in-chrome"></a>
### [Global Privacy Control in Chrome](https://chromestatus.com/feature/6471593202155520)

- **Milestone:** Chrome 157 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/6471593202155520](https://chromestatus.com/feature/6471593202155520) · [chromestatuslite.com/feature/6471593202155520](https://chromestatuslite.com/feature/6471593202155520)
- **Specification:** [https://www.w3.org/TR/gpc](https://www.w3.org/TR/gpc)
- **Chromium Bug:** [https://crbug.com/40745270](https://crbug.com/40745270)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `Positive` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Limited Availability](https://webstatus.dev/features/gpc) (Chrome: `—`, Firefox: `120`, Safari: `—`) · *group-level data: web-features [`gpc`](https://webstatus.dev/features/gpc)*

#### 📝 Overview

Starting in Chrome 157, eligible users now have a new privacy setting in Chrome to send an opt-out request to websites regarding the use of their data. When the setting is enabled by a user, Chrome appends the  Sec-GPC: 1  HTTP header to outgoing network requests and sets the  navigator.globalPrivacyControl = true  to client-side scripts. This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

> **Motivation:** This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 663 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Global Privacy Control (GPC) has achieved broad web platform adoption as a standardized mechanism for users to convey data opt-out preferences via the Sec-GPC header and navigator.globalPrivacyControl DOM property. Standardized within the W3C Privacy Working Group and backed by state privacy regulations like California's CCPA/CPRA, GPC succeeds where Do Not Track failed by establishing clear legal enforceability. With Chrome joining Firefox and WebKit in offering native engine support, GPC has established strong consensus across all major browser vendors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development and data privacy teams should audit server-side request pipelines for the Sec-GPC header and inspect navigator.globalPrivacyControl on the client side. CMPs and advertising tags should be configured to automatically treat an active GPC signal as a binding opt-out request regarding data sales and cross-context targeted advertising.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "PR was #868..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Global Privacy Control Appears in Latest Chrome Canary Build" (2 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **34 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 💬 [Global Privacy Control Appears in Latest Chrome Canary Build](https://news.ycombinator.com/item?id=49272223) — *Hacker News (2 pts, 0 comments)*

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Global Privacy Control (GPC)](https://github.com/mozilla/standards-positions/issues/867) [closed] `venue: W3C`, `position: positive`
  > *Latest discussion from @zcorpan: "PR was #868..."*

#### 📰 Ecosystem Blogs & Articles

- [Global Privacy Control Appears in Latest Chrome Canary Build](https://webiterate.dev/global-privacy-control-chrome-56) *(webiterate.dev · 2026-08-12T13:37:09Z)*
- [Chrome 157 Global Privacy Control: What Website Owners Should Do](https://stevemengelkoch.com/blog/chrome-global-privacy-control-websites) *(stevemengelkoch.com)*
  > Starting in \*\*Chrome 157\*\*, Chrome introduces native support for the \*\*Global Privacy Control (GPC)\*\* setting Appends the \`Sec-GPC: 1\` HTTP header to outgoing network requests
- [dastra.eu](https://www.dastra.eu/en/blog/what-is-the-global-privacy-control-gpc-mechanism/59909) *(dastra.eu)*
  > Unlike its predecessor, \*Do Not Track (DNT)\*—which relied on voluntary compliance and failed to gain enforcement momentum—GPC carries explicit legal weight The documentation emphasizes that while DNT failed due to a lack...
- [uniconsent.com](https://www.uniconsent.com/global-privacy-control) *(uniconsent.com)*
  > In various US jurisdictions (such as California under CCPA/CPRA, Colorado, and Connecticut), honoring a GPC opt-out signal is legally binding for covered entities \*\*Discussion:\*\* MDN highlights GPC’s path through the \*\*W...
- [onetrust.com](https://www.onetrust.com/glossary/global-privacy-control-gpc) *(onetrust.com)*
  > MDN outlines the JavaScript DOM interface (\`navigator.globalPrivacyControl\`), explaining that client-side scripts can read this boolean property to adjust tracking behavior dynamically without requiring users to manually...
- [What Is Global Privacy Control (GPC)? \| Trackstars](https://gettrackstars.com/blog/what-is-global-privacy-control) *(gettrackstars.com)*
  > \*\*Server-Side:\*\* Inspect the incoming \`Sec-GPC\` header on initial HTTP requests to avoid initializing server-side ad logging or tracking pixels \*\*Key Focus:\*\* Architectural mechanics and CMP integration

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Global Privacy Control Chromestatus Thu, 03 Dec 2026 13:24:53 -0800 Contact emails \[email&#160;protecte...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18116.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control Torne (Richard Coles) Fri, 04 Dec 2026 17:47:50 -0800 On Thu, 3 Dec 2026...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18115.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control 'Ari Chivukula' via blink-dev Fri, 04 Dec 2026 07:54:17 -0800 Updated la...
- [Intent to Prototype: Global Privacy Control](https://groups.google.com/a/chromium.org/g/blink-dev/c/ztV1otnl_NQ/m/rvvLFkrdBQAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Intent to Prototype: Global Privacy Control Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: ...
- [Proposal of web facing feature about Sec-GPC implementation](https://groups.google.com/a/chromium.org/g/blink-dev/c/7jlJJRRZjfk/m/_xZf0klHAAAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/gpc/blob/main/explainer&lt;/strong&gt;.md · Hello, I would be happy to pick up the implementation of Sec-GPC. Can I continue in this thread or should I start a new one?

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/blog/global-privacy-control) *(developer.mozilla.org)*
- [Navigator: globalPrivacyControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/globalPrivacyControl) *(developer.mozilla.org)*
- [GitHub - w3c/gpc: Global Privacy Control Specification · GitHub](https://github.com/w3c/gpc) *(github.com)*
- [GitHub - telefonastan3-dotcom/gpc: Global Privacy Control Specification · GitHub](https://github.com/telefonastan3-dotcom/gpc) *(github.com)*
- [Global Privacy Control 2026-09-26 2026-12-26 · Issue #157 · w3c/security-request · GitHub](https://github.com/w3c/security-request/issues/157) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Global Privacy Control in Chrome Demo](https://globalprivacycontrol.org)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `gpc` on [wpt.fyi](https://wpt.fyi/results?q=feature:gpc) (via webstatus.dev) — stable: Chrome 100% · Edge 0% · Firefox 100% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 0%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 12 planned queries, 54 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 11 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (3 found, 1 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "gpc", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "gpc": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

---

<a id="5177732519559168-rtp-header-extension-encryption"></a>
### [RTP Header Extension Encryption](https://chromestatus.com/feature/5177732519559168)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5177732519559168](https://chromestatus.com/feature/5177732519559168) · [chromestatuslite.com/feature/5177732519559168](https://chromestatuslite.com/feature/5177732519559168)
- **Specification:** [https://w3c.github.io/webrtc-extensions/#rtp-header-extension-encryption](https://w3c.github.io/webrtc-extensions/#rtp-header-extension-encryption)
- **Chromium Bug:** [https://issues.chromium.org/issues/455813732](https://issues.chromium.org/issues/455813732)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 67 other ChromeStatus features*

#### 📝 Overview

Allows using SRTP encryption to cover RTP header extensions and contributing source (CSRC) identifiers.

> **Motivation:** This provides an implementation of RFC 9335 which extends the encryption used by WebRTC to some fields that were so far transmitted in plain over the network.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 370 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** RTP Header Extension Encryption (Cryptex) implements RFC 9335 to extend SRTP coverage over sensitive packet metadata, such as audio energy levels and contributing source (CSRC) identifiers. Chromium leads browser adoption by enabling the feature by default in Chrome 160 via the \`RTCRtpHeaderEncryptionPolicy\` API, while WebKit and Gecko hold open tracking positions without native implementations yet. Real-time communication developers strongly welcome the feature for closing a long-standing WebRTC metadata privacy gap.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams building WebRTC applications can rely on the default negotiated fallback (\`negotiate\`) without breaking legacy clients, but should verify that Selective Forwarding Units (SFUs) and media servers correctly support RFC 9335 SDP attributes. Developers needing strict privacy compliance should test \`RTCRtpHeaderEncryptionPolicy\` behind runtime flags before setting policy requirements in production.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fippo: "now with changes from https://github.com/w3c/webrtc-extensions/pull/256..."
- Standards Activity (Mozilla): Latest discussion from @fippo: "bump. We had changes merged in https://github.com/w3c/webrtc-extensions/pull/256  I would recommend you wait though and \*maybe\* you can ship without \`..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **12 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebRTC: RTP Header Extension Encryption](https://github.com/WebKit/standards-positions/issues/671) [open] 
  > *Latest discussion from @fippo: "now with changes from https://github.com/w3c/webrtc-extensions/pull/256..."*
- **Mozilla:** [WebRTC: RTP Header Extension Encryption](https://github.com/mozilla/standards-positions/issues/1413) [open] `topic: API`, `team: Media`
  > *Latest discussion from @fippo: "bump. We had changes merged in https://github.com/w3c/webrtc-extensions/pull/256  I would recommend you wait though and \*maybe\* you can ship without \`..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #1648467: Support RTP header extension encryption](https://bugzilla.mozilla.org/show_bug.cgi?id=1648467) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5177732519559168?gate=6146552587485184) *(chromestatus.com)*
  > \*\*RTP Header Extension Encryption (Cryptex)\*\* allows WebRTC connections to use SRTP encryption to protect RTP header extensions and contributing source (CSRC) identifiers \*\*Source:\*\* \*Chrome Platform Status / Blink Dev G...
- [rfc-editor.org](https://www.rfc-editor.org/info/rfc9335) *(rfc-editor.org)*
  > \*\*RTP Header Extension Encryption (Cryptex)\*\* allows WebRTC connections to use SRTP encryption to protect RTP header extensions and contributing source (CSRC) identifiers While standard WebRTC encrypts media payloads usi...
- [cryptex: encrypting RTP header extensions, RFC 9335](https://bloggeek.me/webrtcglossary/cryptex) *(bloggeek.me)*
  > While standard WebRTC encrypts media payloads using SRTP, metadata in the packet header—such as audio energy levels, client orientation, frame markings, and CSRC lists—was historically transmitted in plain text Cryptex a...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/rtp-header-extension-encryption/sdp-cryptex-inspector) *(chrome-platform-showcase.com)*
  > Cryptex addresses this privacy gap by extending SRTP encryption over header extensions and CSRC identifiers using a single SDP attribute (\`a=cryptex\`) \*\*Details:\*\* Chromium implemented the feature under the \`RtcRtpHeader...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/M_iA9IWYWS8) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status / Blink Dev Group\* \*\*Key Takeaway:\*\* Chrome announced its \*\*Intent to Ship\*\* for RTP Header Extension Encryption (targeted for Chrome 160 across Desktop, Android, iOS, and WebView)
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon,...

#### 🔗 Inbound Citations & Reverse Links

- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon,...
- [\[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18013.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Thu, 12 Nov 2026 09:28:40 -0800...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18033.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Tue, 17 Nov 2026 00:21:35 -0800 Hi P...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18063.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Sun, 22 Nov 2026 23:01:...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18048.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Wed, 18 Nov 2026 10:03:...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/671) *(github.com)*
- [github.com](https://github.com/pion/webrtc/blob/main/rtpheaderencryptionpolicy.go) *(github.com)*
- [RTP Header Extension Encryption · Issue #47 · w3c/webrtc-extensions · GitHub](https://github.com/w3c/webrtc-extensions/issues/47) *(github.com)*
- [\[webrtc-extensions\] RTP Header Extension Encryption (#47) from Bernard Aboba via GitHub on 2020-07-30 (public-webrtc@w3.org from July 2020)](https://lists.w3.org/Archives/Public/public-webrtc/2020Jul/0052.html) *(lists.w3.org)*
- [WebRTC: RTP Header Extension Encryption · Issue #1413 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1413) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.5% · Firefox 84.6% · Safari 71.9%; experimental: Chrome 73.5% · Edge 73.1% · Firefox 88.8% · Safari 74.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (52 found across 11 planned queries, 28 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 67 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 71.2% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 350 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Prompt API Sampling Mode replaces raw, model-dependent hyperparameter values like temperature and topK with seven semantic presets ranging from 'most-predictable' to 'most-creative'. Designed in direct response to W3C TAG feedback on cross-model interoperability, the feature enables browser engines to map intent to model-specific inference logic without tightly coupling web code to a single LLM scale. While Chrome and Edge continue advancing built-in AI features, overall engine consensus remains fragmented due to broader concerns over built-in model APIs.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams using Chrome's built-in AI should migrate away from legacy topK and temperature options to use the samplingMode enum parameter on session creation. Because built-in model APIs remain limited to Chromium browsers, implementations should be structured strictly as progressive enhancements backed by cloud LLM fallbacks.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."
- Standards Activity (Mozilla): Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [ML Prompt API](https://github.com/WebKit/standards-positions/issues/495) [closed] `position: oppose`, `topic: artificial intelligence (AI)`, `concerns: interoperability`, `concerns: privacy`, `topic: web apis`, `venue: WICG`, `concerns: portability`, `from: Google`
  > *Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."*
- **Mozilla:** [Prompt API](https://github.com/mozilla/standards-positions/issues/1213) [closed] `venue: W3C CG`, `position: negative`, `concerns: interoperability`, `topic: API`
  > *Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."*
- **W3C TAG:** [Other Spec Review: Prompt API Sampling Mode](https://github.com/w3ctag/design-reviews/issues/1308) [open] `Progress: untriaged`, `Review type: later review`, `Meeting: Atlantic`
  > *Latest discussion from @isaacahouma: "Hi @toreini and @jyasskin, thanks for picking up this review!  Quick timeline note: we are targeting Chrome M160, which branches on Monday, November 3..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6325545693478912?gate=5196120807571456) *(chromestatus.com)*
  > The \*\*Prompt API Sampling Mode\*\* feature introduces semantic presets (\`LanguageModelSamplingMode\`) to control the variance and creativity of AI outputs in the browser's built-in Prompt API Instead of exposing raw numeric...
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > \*\*Implementation Details:\*\* \*The Prompt API\* guide on Chrome for Developers highlights that web applications should use the \`samplingMode\` parameter on \`LanguageModel.create()\`, whereas legacy extensions and internal deb...
- [web-ai-sdk.dev](https://web-ai-sdk.dev/docs/guides/prompt) *(web-ai-sdk.dev)*
  > \*\*Modern Web AI SDKs (\`@web-ai-sdk/prompt\`):\*\* Third-party developer libraries and abstraction layers have integrated \`samplingMode\` directly into helper wrappers like \`ask()\` and \`createSession()\`, allowing web applicat...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Cont...

#### 🔗 Inbound Citations & Reverse Links

- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to ...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Cont...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 ...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via b...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageModel) *(developer.mozilla.org)*
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*
- [Update spec algorithms to include samplingMode by isaacahouma · Pull Request #218 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/218) *(github.com)*
- [GitHub - isaacahouma/IsaacAhouma.github.io: Github Pages template for academic personal websites, forked from mmistakes/minimal-mistakes · GitHub](https://github.com/isaacahouma/IsaacAhouma.github.io) *(github.com)*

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

- **Searches Run:** `Brave Search` (64 found across 12 planned queries, 26 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (5 found, 0 verified) · `Hacker News Algolia` (7 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "languagemodel", shared with 2 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagemodel": no stable pass rate for Chrome yet)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 11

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 330 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The SVG Path Data API restores native, structured access to SVG path segments without raw string parsing, filling a decade-long gap left when legacy path segment lists were removed in Chrome 48. With Firefox shipping the specification in version 137 and Chromium enabling it by default in Chrome 160, the API has achieved strong momentum across two major browser engines. Full cross-browser baseline interoperability, however, remains pending until WebKit completes its review and implementation.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams working on interactive charts, mapping tools, or canvas vector editors should adopt the API progressively by feature-detecting \`getPathData\` on \`SVGPathElement\`. Teams can safely leverage existing path-data polyfills for Safari users while enjoying native hardware-accelerated segment manipulation in Firefox and Chromium.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @shallawa: "Did not we remove \`SVGPathSegList\` from \`SVGPathElement\` in https://commits.webkit.org/318760@main? Are we putting it back but with a different name a..."
- Standards Activity (W3C TAG): Latest discussion from @SteveBeckerMSFT: "Thanks for the review.  I created \[an issue\](https://github.com/w3c/svgwg/issues/1218) to discuss with the SVG working group.    The new function, get..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **9 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength()](https://github.com/WebKit/standards-positions/issues/731) [open] 
  > *Latest discussion from @shallawa: "Did not we remove \`SVGPathSegList\` from \`SVGPathElement\` in https://commits.webkit.org/318760@main? Are we putting it back but with a different name a..."*
- **W3C TAG:** [Other Spec Review: SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength()](https://github.com/w3ctag/design-reviews/issues/1292) [open] `Progress: untriaged`, `Review type: later review`
  > *Latest discussion from @SteveBeckerMSFT: "Thanks for the review.  I created \[an issue\](https://github.com/w3c/svgwg/issues/1218) to discuss with the SVG working group.    The new function, get..."*

#### 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/svg-path-data-api-getpathdata-chrome-160) *(trade-assistance.com)*
  > The \*\*SVG Path Data API\*\* brings native, structured JavaScript access to SVG path segments directly via \`SVGPathElement\` Historically, Chromium removed the old \`SVGPathSegList\` interface back in 2016 (Chrome 48) due to i...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/svg-path-data-api/segment-at-length) *(chrome-platform-showcase.com)*
  > Shows how \`getPathSegmentAtLength()\` unlocks key developer use cases like hit-testing clicks along a path, building progress-along-a-route UIs, and animating custom line legs without manual cumulative-length calculations...
- [chromium.org](https://issues.chromium.org/40441025) *(issues.chromium.org)*
  > \*\*Key Takeaways:\*\* Community discussions and web platform surveys reflect relief and enthusiasm for native SVG data manipulation \*\*Polyfill Compatibility:\*\* W3C discussions note that \`setPathData()\` was designed to accep...
- [patrickbrosset.com](https://patrickbrosset.com/articles/2026-06-22-whats-missing-from-svg) *(patrickbrosset.com)*
  > \*\*Key Takeaways:\*\* Community discussions and web platform surveys reflect relief and enthusiasm for native SVG data manipulation \*\*Ecosystem Needs:\*\* Articles discussing overall SVG pain points highlight that structured ...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17854.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API Stephen Chenney Mon, 26 Oct 2026 15:54:48 -0700 On Wed, Oct 21, 2026 at 12:43 PM C...
- [Re: \[blink-dev\] Intent to Ship: SVG Path Data API](http://www.mail-archive.com/blink-dev@chromium.org/msg17900.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: SVG Path Data API Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: SVG Path Data API 'Steve Becker' via blink-dev Thu, 29 Oct 2026 05:28:41 -0700 &gt; Out of curiosity, h...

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

- [github.com](https://github.com/GoogleChrome/modern-web-guidance-src/issues/2124) *(github.com)*
- [SVGPathElement: getPathData() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGPathElement/getPathData) *(developer.mozilla.org)*
- [SVGPathElement: setPathData() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGPathElement/setPathData) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SVGPathElement/getPathSegmentAtLength) *(developer.mozilla.org)*
- [SVG Path Data API: getPathData(), setPathData(), getPathSegmentAtLength() · Issue #4556 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4556) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (16 found, 0 verified) · `Hacker News Algolia` (2 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 3

---

<a id="5160724576993280-deprecate-and-remove-webrtc-peer-connection-method"></a>
### [Deprecate and remove WebRTC peer connection method](https://chromestatus.com/feature/5160724576993280)

- **Milestone:** Chrome 160 (Deprecated)
- **ChromeStatus:** [chromestatus.com/feature/5160724576993280](https://chromestatus.com/feature/5160724576993280) · [chromestatuslite.com/feature/5160724576993280](https://chromestatuslite.com/feature/5160724576993280)
- **Specification:** [https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection](https://w3c.github.io/webrtc-pc/#dom-rtcpeerconnection)
- **Chromium Bug:** [http://crbug.com/553274713](http://crbug.com/553274713)
- **Browser Signals:** Chrome: `Deprecated` · Firefox: `Shipped/Shipping` · Safari: `Shipped/Shipping`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 67 other ChromeStatus features*

#### 📝 Overview

Starting in Chrome 160, Chrome will remove support for the \`RTCPeerConnection.createDTMFSender()\` method on Windows, macOS, Linux, ChromeOS, and Android.   This is a legacy, non-standard method that is obsolete and no longer conforms to the official \_Real-time communication for the web\_ (\[WebRTC\](https://webrtc.org/)) standard. Removing it ensures better compatibility and security across different web browsers.  \*\*Before Chrome 160\*\* is deployed, admins should test any internal or third-party web communication applications that rely on WebRTC. For more details on rollout dates, see the \[Chromium release schedule\](https://chromiumdash.appspot.com/schedule).

> **Motivation:** This is a legacy and obsolete method that does not exist in the WebRTC spec and the only major engine implementing it is Blink.  Removing it is part of Interop 2026.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 300 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"webrtc createDTMFSender Interop 2026"`, `"RTCPeerConnection createDTMFSender deprecate remove Chrome"`, `"RTCPeerConnection createDTMFSender RTCRtpSender dtmf migration"`
- **Analysis:** RTCPeerConnection.createDTMFSender() is an obsolete, non-standard legacy WebRTC method originally removed from the W3C WebRTC specification in 2015. Chromium was the final major browser engine retaining the method, and its removal in Chrome 160 directly aligns with cross-browser interoperability goals under Interop 2026. Browser vendors and standards groups share complete consensus on standardizing around the modern RTCRtpSender.dtmf property.

**Key Recommendations & Takeaways:**
- Actionable Advice: Engineering teams should audit WebRTC audio signaling code today to replace any pc.createDTMFSender(track) invocations with the standard sender.dtmf property or a compatibility shim. Applications can be proactive by testing against Chrome builds with the RTCPeerConnectionCreateDTMFSender runtime flag disabled ahead of the Chrome 160 release.
- Marked for deprecation in Chrome 160. Audit codebases and migrate to modern standard alternatives.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5160724576993280?gate=4542563087417344) *(cr-status.appspot.com)*
  > Starting in \*\*Chrome 160\*\*, Google Chrome is completely removing the legacy and non-standard \`RTCPeerConnection.createDTMFSender()\` method across all supported platforms (Windows, macOS, Linux, ChromeOS, Android, and Web...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/deprecate-and-remove-webrtc-peer-connection-method/migration-shim) *(chrome-platform-showcase.com)*
  > \*\*Impact:\*\* Applications that rely on \`createDTMFSender()\` (such as legacy WebRTC softphones, VoIP dialers, or call-center web clients) will throw a \`TypeError: pc.createDTMFSender is not a function\` once Chrome 160 depl...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17366.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.creat...
- [Interop 2026: Deprecate and remove obsolete members in RTCPeerConnection \[553274713\] - Chromium](https://issues.chromium.org/issues/553274713) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17474.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17453.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF](http://www.mail-archive.com/blink-dev@chromium.org/msg17476.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5160724576993280`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeerconnection.createDTMF Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and Remove RTCPeer...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/issues/33954) *(github.com)*
- [RTCPeerConnection: createDTMFSender() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDTMFSender) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/rtcpeerconnection/createdtmfsender/index.md?plain=1) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.5% · Firefox 84.6% · Safari 71.9%; experimental: Chrome 73.5% · Edge 73.1% · Firefox 88.8% · Safari 74.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (74 found across 11 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 67 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 71.2% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 4 verified)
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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 290 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** BluetoothRemoteGATTServer.maxWriteWithoutResponseSize provides a long-requested synchronous getter and event for active GATT connections, reporting the maximum payload size accepted by writeValueWithoutResponse(). Shipping enabled by default in Chromium 160, this feature eliminates the historic 20-byte chunking ceiling and allows web apps to leverage negotiated ATT MTUs for significantly improved transfer throughput. However, cross-browser availability remains strictly limited to Chromium-based browsers due to ongoing security and platform hesitations from other engine vendors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams building Bluetooth-enabled web applications should adopt progressive enhancement by querying maxWriteWithoutResponseSize on the active GATT server object and falling back to a defensive 20-byte payload limit on unsupported browsers. Additionally, developers should attach a maxwritewithoutresponsesizechanged event listener to dynamically adjust buffer chunking if the underlying BLE stack renegotiates MTU during an active connection session.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](https://github.com/mozilla/standards-positions/issues/1473) [open] `venue: W3C CG`, `topic: API`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5138797158334464) *(chromestatus.com)*
  > \*\*Title:\*\* \*Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget\* \*\*Details:\*\* Explains a structural prerequisite for \`maxWriteWithoutResponseSize\`
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/ssx-gmg5l3c/m/IxPDhdrIDwAJ) *(groups.google.com)*
  > \*\*Title:\*\* \*Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize\* \*\*Details:\*\* Published on the \`blink-dev\` mailing list
- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWri...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17805.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutR...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17820.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWrite...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWri...
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in wit...
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com · 2026-10-09T21:14:08)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Not yet scheduled; Intent to Ship gates are in progress. See &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > …spec conventions wrong anywhere. Thanks! See &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; -- Sent via github-notify-ml as configured in…

#### 📚 Platform Documentation & References

- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)*
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com)*
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from David Lechner via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0016.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Reilly Grant via GitHub on 2026-06-22 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0015.html) *(lists.w3.org)*

#### 🧪 Interactive Demos & Samples

- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Demo](https://static.januschka.com/i-40265040)

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%

#### 🌐 Web-features Group Context

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- **Chrome usage:** 0.000005% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (39 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (3 found, 2 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "web-bluetooth", shared with 12 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "web-bluetooth": Chrome 0.6% passing (stable))*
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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 270 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** Chromium is updating its XML MIME type classification to recognize all valid MIME types ending in \`+xml\` (such as \`text/example+xml\` and \`image/example+xml\`) across Chrome and Android WebView, bringing the platform into full alignment with the WHATWG MIME Sniffing and Fetch standards. This change ensures that \`PerformanceResourceTiming.contentType\` consistently reports \`application/xml\` for all XML variants except \`image/svg+xml\`. Engine developers across WebKit and Gecko strongly support this standard minimization behavior, reinforcing cross-browser performance monitoring consistency.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development and enterprise teams should test custom performance logging and navigation handlers against responses serving non-application \`+xml\` MIME types. Teams can enable the \`SpecCompliantXmlMimeTypes\` flag in Chromium builds to verify telemetry bucketing and ensure enterprise navigation policies behave as expected ahead of default rollout.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed] `position: support`, `topic: performance`, `concerns: privacy`, `venue: WHATWG Fetch Workstream`, `from: Google`
  > *Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."*
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed] `position: positive`
  > *Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection) *(chrome-platform-showcase.com)*
  > Chrome updated its XML MIME type detection mechanism across Chrome and Android WebView to achieve full compliance with the \*\*WHATWG MIME Sniffing Standard\*\* Historically, Chromium’s internal helper (\`blink::IsXMLMimeType...
- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > Under the updated behavior, Chrome recognizes \*\*any valid MIME type whose subtype ends in \`+xml\` as XML\*\*, regardless of its top-level type (such as \`text/example+xml\`, \`image/example+xml\`, or \`font/example+xml\`) \*\*\`Perf...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection/resource-audit) *(chrome-platform-showcase.com)*
  > \*\*Developer Context\*\*: The showcase highlights why this change was necessary for \*\*Real User Monitoring (RUM)\*\* and web analytics tools Minifying all \`+xml\` variants into a single \`application/xml\` category gives analyti...
- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17702.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Wonik Choi Fri, 09 Oct 2026 13:06:41 -07...
- [\[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17651.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Chromestatus Mon, 05 Oct 2026 20:24:57 -0700 Con...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17702.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Wonik Choi Fri, 09 Oct 2026 13:06:41 -07...
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You ...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance s...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1743 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1743) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: &lt;strong&gt;https://chromestatus.com/feature/5092584283308032&lt;/strong&gt; Intent-to-Prototype…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mozilla/standards-positions/issues/705) *(github.com)*
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1743 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1743) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 11 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 8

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
- **Analysis:** CSSPseudoElement.selectorText enhances the CSSPseudoElement JavaScript API by exposing full, normalized selector strings—such as ::view-transition-group(hero)—rather than bare base type names. Shipping in Chrome 160, the property addresses critical disambiguation and round-tripping needs when programmatically manipulating or animating parameterized pseudo-elements. Engine consensus remains in development as non-Chromium vendors continue evaluating spec serialization details.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt CSSPseudoElement.selectorText via progressive enhancement, employing feature detection before passing parameterized pseudo-element strings into animation or styling methods. Production apps should maintain fallback logic for non-Chromium browsers until Firefox and Safari implement the property.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open] 
  > *Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."*
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open] 

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/csspseudoelement-selectortext) *(chrome-platform-showcase.com)*
  > This worked fine for simple pseudo-elements like \`::before\` or \`::after\`, but returned only the bare, unparameterized base name for newer CSS features—such as returning \`"::view-transition-group"\` for \`::view-transition-...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fa...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Dani...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact ema...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fa...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Dani...

#### 📚 Platform Documentation & References

- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleRule/selectorText) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement/element) *(developer.mozilla.org)*
- [CSSPseudoElement: Implement selectorText by chromium-wpt-export-bot · Pull Request #63158 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63158) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #14528 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14528) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (46 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 4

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 205 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Canvas2D tone mapping" OR "CanvasToneMapping" web developer OR chrome OR safari"`, `""CanvasToneMapping" "WebKit" OR "Gecko" OR "Firefox" OR "Chromium""`
- **Analysis:** Canvas2D tone mapping introduces a \`toneMapping\` parameter (\`'standard'\` or \`'extended'\`) to \`CanvasRenderingContext2DSettings\`, standardizing HDR output controls across 2D Canvas, WebGL, and WebGPU. Enabled by default in Chrome 160, it enables float16 backing stores to display high dynamic range colors or explicitly constrain output to SDR. The feature establishes a unified HDR rendering pipeline across all major web rendering contexts.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams utilizing float16 canvas contexts or HDR content should adopt progressive enhancement by passing \`{ toneMapping: { mode: 'extended' } }\` during context creation. Developers should query \`canvas.getContextAttributes()?.toneMapping\` at runtime and gracefully fall back to standard SDR rendering when extended mode is unreflected.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **12 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open] 

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2091636: Add tone mapping to canvas](https://bugzilla.mozilla.org/show_bug.cgi?id=2091636) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6196313866895360) *(chromestatus.com)*
  > \*\*\`'standard'\`\*\*: Restricts rendered canvas content to the Standard Dynamic Range (SDR) color volume of the output display by clamping color values above 1.0 SDR white \*\*\`'extended'\`\*\*: Enables the context to display Hig...
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments/?compose=Popover+API) *(chrome-platform-showcase.com)*
  > v160/&lt;strong&gt;canvas2d-tone-mapping&lt;/strong&gt;/dynamic-range-limit-interplay · Result: In Chrome 153 headless with --enable-experimental-web-platform-features and --enable-unsafe-webgpu, WebGPU reports MATCH…
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > …allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content, &lt;strong&gt;unifying the tone mapping API across 2D canvas and WebGPU&lt;/strong&gt;. #
- [HDR Canvas Example](https://ccameron-chromium.github.io/webgl-examples/canvas-hdr.html) *(ccameron-chromium.github.io)*
  > &lt;strong&gt;This canvas has a float16 backing, and its color space is extended-sRGB&lt;/strong&gt;. This canvas is populated by ImageData with increasing linear light values.
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > Result: In &lt;strong&gt;Chrome&lt;/strong&gt; 153 headless, flag-off scores 4/6 on the WPT matrix (extended reflects &#x27;standard&#x27; and invalid modes do not throw); with --enable-experimental-web-platform-features…
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5077164932333568?gate=5203017473327104) *(cr-status.appspot.com)*
  > Chrome Platform Status

#### 📚 Platform Documentation & References

- [github.com](https://github.com/whatwg/html/issues/11424) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Add CanvasToneMapping to CanvasRenderingContext2DSettings by squelart · Pull Request #80270 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/80270) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/canvas.html) *(html.spec.whatwg.org)*
- [GitHub - bhouston/hdr-capabilities: Compare HDR display capabilities across Canvas 2D, WebGPU, and native image formats. · GitHub](https://github.com/bhouston/hdr-capabilities) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 79.3%; experimental: Chrome 62.1% · Edge 75.9% · Firefox 13.8% · Safari 75.9%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 2 verified) · `Twitter / X API v2` *(found 0 tweet(s))* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (15 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (1 found, 1 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-2d-color-management": Chrome 58.6% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 2 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 190 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"SharedWorker connect e data null empty string chromestatus"`
- **Analysis:** With Chrome 160, Chromium aligns with the WHATWG HTML Standard by initializing the data attribute of the SharedWorker connect event to an empty string ("") instead of null. This resolves a long-standing browser discrepancy, bringing Chromium into complete interop parity with existing behaviors in Firefox and Safari. The update eliminates unexpected runtime branching across engines when managing shared worker connections.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should audit SharedWorker onconnect event handlers and replace strict e.data === null assertions with generic falsy checks (!e.data) or explicit e.data === "" checks. Furthermore, update synthetic test fakes using new MessageEvent("connect") to explicitly specify { data: "" } to ensure test utility parity with native browser events.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **8 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata) *(chrome-platform-showcase.com)*
  > When a page connects to a \`SharedWorker\`, the browser dispatches a \`connect\` event (\`MessageEvent\`) inside the worker thread \*\*The Problem:\*\* According to the WHATWG HTML Standard, the \`data\` attribute of the \`connect\` e...
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > \*\*The Problem:\*\* According to the WHATWG HTML Standard, the \`data\` attribute of the \`connect\` event must be initialized to an empty string (\`""\`) \*\*The Change:\*\* Shipped in \*\*Chrome 160\*\*, Chromium aligned with the spec ...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*The Change:\*\* Shipped in \*\*Chrome 160\*\*, Chromium aligned with the spec by initializing \`e.data\` on the \`connect\` event to \`""\` \*\*Source:\*\* \*developer.chrome.com / chromestatus.com\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/conformance) *(chrome-platform-showcase.com)*
  > \*\*Source:\*\* \*Chrome Platform Showcase / Chrome Developer Tools & Probes\*
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...
- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > The change is guarded by the &lt;strong&gt;SharedWorkerConnectEventEmptyStringData runtime enabled&lt;/strong&gt; feature as a kill switch.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/web-platform-tests/wpt/issues/29928) *(github.com)*
- [SharedWorkerGlobalScope: connect event - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorkerGlobalScope/connect_event) *(developer.mozilla.org)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 10 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"launch_handler focus existing user activation chrome wicg"`, `"WebAppLaunch user activation focus existing launch handler"`, `"launch_handler focus existing user activation site github com mozilla"`
- **Analysis:** Enabled by default in Chrome 160 across desktop and Android platforms, this feature grants transient user activation to an existing PWA window when focused via the Launch Handler API's focus-existing mode. This allows installed single-window and multi-document web applications to execute activation-gated APIs—such as window.open() or element.requestFullscreen()—directly inside the launchQueue consumer callback. While the change resolves long-standing functionality gaps for desktop-class web applications, engine adoption remains exclusive to Chromium.

**Key Recommendations & Takeaways:**
- Actionable Advice: PWA developers should embrace this pattern progressively by querying navigator.userActivation.isActive within launchQueue.setConsumer() before calling activation-gated methods. Applications should continue offering explicit fallback user interaction buttons for non-installed contexts or browsers without Launch Handler support.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery/consumer-activation-probe) *(chrome-platform-showcase.com)*
  > \*\*Target Milestone:\*\* Enabled by default in Chrome 160 (across Windows, macOS, Linux, ChromeOS, and Android) \*\*Kill Switch:\*\* Can be toggled off via \`--disable-features=WebAppLaunchHandlerUserActivation\` for debugging or...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery/launch-to-present) *(chrome-platform-showcase.com)*
  > This meant web apps were unable to call activation-gated browser APIs—such as \`window.open()\` (blocked as a popup), \`element.requestFullscreen()\`, or clipboard access—in response to the launch event \*\*File Launchers:\*\* M...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery/conformance) *(chrome-platform-showcase.com)*
  > With this update, transient user activation is automatically granted directly inside the \`launchQueue.setConsumer()\` callback upon delivery \*\*Behavior Details:\*\* Transient activation (\`navigator.userActivation.isActive =...
- [chromestatus.com](https://chromestatus.com/feature/5191118118584320/activity) *(chromestatus.com)*
  > Developer guides emphasize checking \`navigator.userActivation.isActive\` inside \`launchQueue.setConsumer()\` to cleanly execute user-gated actions
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing ...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [github.com](https://github.com/WICG/web-app-launch/issues/104) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*

#### 🌐 Web-features Group Context

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 12 planned queries, 9 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "app-launch-handler", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "app-launch-handler" has no test results)* · `Sources cited by the AI synthesis` (4 found, 4 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 110 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** Case-sensitive anchor name matching in quirks mode standardizes fragment navigation across all document compatibility modes in Chromium, aligning Chrome with Safari, Firefox, and the WHATWG HTML specification. Chromium was previously the sole major browser engine performing case-insensitive matching for fragment links in quirks mode documents lacking a standard DOCTYPE. Chromium telemetry confirmed the legacy fallback active on only ~0.0001% of page loads, confirming full cross-browser interoperability with negligible web compatibility impact.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should verify that fragment URLs exactly match target element \`id\` or \`name\` casing across legacy HTML documents. Adding a standard \`&lt;!DOCTYPE html&gt;\` tag to trigger standards mode and running link auditing tools will ensure reliable navigation across all browser engines.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/case-sensitive-anchor-name-matching-in-quirks-mode/migration-auditor) *(chrome-platform-showcase.com)*
  > \*\*"Case-sensitive anchor name matching in quirks mode"\*\* standardizes fragment navigation across all document compatibility modes \*\*The Change:\*\* Fragment navigation matching (such as navigating to \`#Foo\` via URL hash or...
- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/5085237991309312) *(img480-dot-cr-status.appspot.com)*
  > For example, clicking a link targeting \`#Foo\` could match \`&lt;a name="foo"&gt;\` This change aligns Chromium directly with the HTML Specification and competitor browsers, eliminating a long-standing interop gap
- [chromium.org](https://issues.chromium.org/40829784) *(issues.chromium.org)*
  > \*\*Motivation & Interoperability:\*\* Safari (WebKit) and Firefox (Gecko) have always enforced strict case-sensitive anchor matching regardless of document mode The tracking entry notes that while quirks mode exists to supp...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Chrome Release Notes\* The status entry points directly to Chromium Tracking Bug \`#40829784\`
- [stackoverflow.com](https://stackoverflow.com/questions/54073197/case-sensitive-anchor-issue-on-chrome) *(stackoverflow.com)*
  > Web developers had previously reported edge cases where deep links or fragment navigations worked properly in Chrome/Edge, but failed to scroll on Safari or Firefox due to slight casing discrepancies in \`&lt;a name="..."&gt;\` ...
- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestat...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestat...
- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com · 2026-11-09T08:06:34)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with a...

#### 📚 Platform Documentation & References

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode) *(developer.mozilla.org)*
- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (47 found across 11 planned queries, 6 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(found 8 tweet(s))* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

---

<a id="5149597570826240-updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate"></a>
### [Updated Voice Search UI on Chrome for Android (Google App Voice Plate)](https://chromestatus.com/feature/5149597570826240)

- **Milestone:** Chrome 160 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5149597570826240](https://chromestatus.com/feature/5149597570826240) · [chromestatuslite.com/feature/5149597570826240](https://chromestatuslite.com/feature/5149597570826240)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`

#### 📝 Overview

Chrome on Android is updating its Omnibox and New Tab Page voice search experience to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available, replacing the legacy Android system speech recognizer dialog. Existing enterprise controls continue to apply: the AudioCaptureAllowed policy governs both the new and legacy voice search flows, so no new policy is required.

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Emerging** (no earlier number to compare with yet; footprint 80 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Neutral**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Chrome 160 Voice Search UI Google App Voice Plate"`, `"Chrome for Android Voice Search UI Google App Voice Plate"`
- **Analysis:** Chrome 160 for Android updates the omnibox and New Tab Page voice search experience to invoke the Google App's modern Voice Plate UI instead of the legacy Android system speech recognizer. This update represents a native browser UI integration rather than a exposed web API, leaving enterprise governance unchanged via the existing AudioCaptureAllowed policy. Ecosystem consensus treats the feature as a proprietary user experience refinement rather than an open web standards addition.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams do not need to take any action or modify application code for this update, as it does not affect standard Web Speech API (SpeechRecognition) behavior. Developers implementing voice functionality inside web pages should continue leveraging standard Web APIs with progressive enhancement.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **2 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [Updated Voice Search UI on Chrome for Android (Google App Voice Plate) — Chrome 160 — chrome platform showcase](https://chrome-platform-showcase.com/v160/updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) *(chrome-platform-showcase.com)*
  > Updated Voice Search UI on Chrome for Android (Google App Voice Plate) — Chrome 160 — chrome platform showcase v160 · miscellaneous · android · browser ui Updated Voice Search UI on Chrome for Android (Google App Voice P...
- [The Google app's revamped voice search interface is gradually rolling out](https://www.androidpolice.com/google-app-android-updated-voice-search-interface-rollout) *(androidpolice.com · 2025-11-08T12:54:58)*
  > It now looks like Google is finally ready to roll out the redesigned voice &lt;strong&gt;search interface, according to 9to5Google&#x27;s reporting&lt;/strong&gt;.
- [Google Voice Search just got a major upgrade](https://www.androidpolice.com/google-voice-search-gets-a-major-upgrade) *(androidpolice.com · 2026-01-19T20:00:19)*
  > &lt;strong&gt;The update was spotted by 9to5Google&lt;/strong&gt;, shedding light that it should be available to all users running the latest version of the Google…
- [Google app redesigning voice and song search on Android](https://9to5google.com/2025/11/07/google-voice-search-redesign) *(9to5google.com · 2025-11-07T23:14:41)*
  > Google is finally redesigning the interface you get after tapping the microphone at the top of the &lt;strong&gt;Google app, Search&lt;/strong&gt; results, or in the…
- [Google App's Voice Search Finally Receives a Major Redesign on Android](https://www.androidheadlines.com/2026/01/google-apps-voice-search-finally-receives-a-major-redesign-on-android.html) *(androidheadlines.com · 2026-01-20T12:37:53)*
  > &lt;strong&gt;As spotted by 9to5Google&lt;/strong&gt;, it is apparently available to users running the latest version of the Google app on Android.
- [Voice search in the Google app now looks a little more like Gemini - Android Authority](https://www.androidauthority.com/google-voice-search-refresh-3633701) *(androidauthority.com · 2026-01-19T19:44:36)*
  > …version 17.1 (beta) of the Google app. &lt;strong&gt;9to5 reports having accessed the new look on stable version 17.1 and beta version 17.2&lt;/strong&gt;, as well.

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (53 found across 10 planned queries, 6 verified) · `Google Search Grounding (gemini-3.8-flash)` (5 found, 1 verified) · `Twitter / X API v2` *(found 10 tweet(s))* · `Tweets found by web search` (3 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (0 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 2 verified)
- **Content Inspected:** Spec: ○ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (0 points since 2026-11-09; footprint 310 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** WebTransport congestion control introduces high-level performance hints ('default', 'throughput', 'low-latency') that allow web applications to express session-level transport preferences to the user agent. With Chrome 159 shipping full support by mapping low-latency preferences to algorithms like BBRv2, the feature builds upon WebTransport's Baseline availability across major browser engines. While Firefox and Safari accept the spec-compliant syntax, both currently fall back to standard congestion control behavior in practice.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can safely pass 'low-latency' or 'throughput' in their WebTransport constructor options today, as the spec guarantees non-breaking silent fallback to 'default' when unsupported. After session creation, applications should inspect the read-only 'transport.congestionControl' property to confirm whether the requested preference was granted by the user agent.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [WebTransport congestion control option and attribute](https://github.com/WebKit/standards-positions/issues/734) [open] 
- **Mozilla:** [WebTransport congestion control option and attribute](https://github.com/mozilla/standards-positions/issues/1472) [open] `venue: W3C`, `topic: API`, `team: Networking`
  > *Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."*

#### 📰 Ecosystem Blogs & Articles

- [openreplay.com](https://blog.openreplay.com/low-latency-browser-communication-webtransport) *(blog.openreplay.com)*
  > This feature allows web applications to express a high-level performance preference when establishing an HTTP/3 transport session
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \`"throughput"\`: Optimizes bandwidth utilization, making it ideal for bulk file uploads or background synchronization \`"low-latency"\`: Minimizes queueing delays and buffering, targeting interactive applications like cloud...
- [appspot.com](https://2016-01-12-dot-cr-status.appspot.com/feature/5180947573112832/activity) *(2016-01-12-dot-cr-status.appspot.com)*
  > Because \`congestionControl\` is implemented as a \*\*hint\*\* rather than a strict command, the browser attempts to select an appropriate congestion control algorithm (such as BBR or CUBIC) for the session \*\*Privacy & Securit...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/webtransport-congestion-control) *(chrome-platform-showcase.com)*
  > If the user agent cannot satisfy the requested preference, it silently falls back to \`"default"\` Developers can inspect \`transport.congestionControl\` to read back the active behavior granted by the browser
- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/2...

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

- [WebTransport: congestionControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/congestionControl) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com)*
- [WebTransport congestion control option and attribute · Issue #1472 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1472) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (75 found across 12 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (3 found, 2 verified) · `Engine Bug Trackers` (3 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 1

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

- **Momentum:** **Quiet** (0 points since 2026-11-09; footprint 210 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"frag_depth less greater firefox webkit webgpu"`, `"WGSL fragment depth less greater gpuweb"`, `"WebGPU WGSL frag_depth less greater"`
- **Analysis:** The WGSL \`fragment\_depth\` extension introduces \`less\` and \`greater\` depth mode modifiers to \`@builtin(frag\_depth)\`, enabling fragment shaders to declare depth direction promises so GPU drivers can preserve early-Z depth testing optimizations. Standardized by the W3C GPUWeb Working Group and shipping in Chrome 156, it resolves a major performance tax for 3D rendering techniques such as depth decals and parallax occlusion mapping. Cross-browser support is currently emerging, with Safari and Firefox aligned on the specification but working towards full stable enablement.

**Key Recommendations & Takeaways:**
- Actionable Advice: Adopt \`@builtin(frag\_depth, less)\` or \`@builtin(frag\_depth, greater)\` as a progressive enhancement by validating \`navigator.gpu.wgslLanguageFeatures.has('fragment\_depth')\` at runtime. Provide a fallback shader using unannotated \`@builtin(frag\_depth)\` to maintain compatibility with engines where the extension is not yet enabled.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [What's New in WebGPU (Chrome 155-156)  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-webgpu-155-156) *(developer.chrome.com)*
  > In 3D graphics rendering, \*\*Early-Z (Early Depth Testing)\*\* is an essential hardware optimization that allows the GPU to reject hidden or occluded pixels \*before\* running expensive fragment shaders Previously in WebGPU, ...
- [fragment\_depth - WGSL language feature availability (1%) - webgpu.report](https://webgpu.report/features/wgsl:fragment_depth) *(webgpu.report)*
  > \`@builtin(frag\_depth, less)\`: Guarantees the shader's depth output is $\\le$ the rasterized depth \`@builtin(frag\_depth, greater)\`: Guarantees the shader's depth output is $\\ge$ the rasterized depth
- [What's New in WebGPU (Chrome 155-156) \| daily.dev](https://daily.dev/posts/what-s-new-in-webgpu-chrome-155-156--bbih4rnaw) *(daily.dev)*
  > In the article \*\*"What's New in WebGPU"\*\*, the Chrome team detailed the feature roll-out and developer workflow
- [The three shader forms — WGSL fragment depth — Chrome 154 — chrome platform showcase](https://chrome-platform-showcase.com/v154/webgpu-wgsl-fragment-depth/shader-forms) *(chrome-platform-showcase.com)*
  > The three shader forms — WGSL fragment depth — Chrome 154 — chrome platform showcase v154 · frag\_depth modifiers The three shader forms The same shader written three ways. If this machine has a GPU the demo compiles each...
- [zko.world](https://zko.world/blog/chrome-155-156-webgpu-fragment-depth-linear-colour-quick-take) *(zko.world)*
  > \*\*Implementation Notes:\*\* Chrome noted temporary cross-platform stability rollouts on Windows while compiler heuristics were tuned \*\*WebGPU Report & Tech Blogs (\*ZKO Creative, daily.dev\*):\*\* Technical blogs emphasized th...
- [\[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth](http://www.mail-archive.com/blink-dev@chromium.org/msg17263.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: WGSL Fragment Depth Chromestatus Mon, 24 Aug 2026 09:03:27 -0700 Contact emails \[email&#16...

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
- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [github.com](https://github.com/gpuweb/gpuweb/issues/11050) *(github.com)*
- [feat(graphics): adopt WGSL fragment\_depth once every WebGPU browser ships it · Issue #9703 · playcanvas/engine · GitHub](https://github.com/playcanvas/engine/issues/9703) *(github.com)*
- [\[WGSL fragment depth\] (less, greater, any) syntax change · Issue #5350 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/issues/5350) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)

#### 🌐 Web-features Group Context

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (45 found across 12 planned queries, 18 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webgpu", shared with 44 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webgpu": no stable pass rate for Chrome yet)* · `Sources cited by the AI synthesis` (3 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (0 points since 2026-11-09; footprint 170 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Analysis:** The \`WebTransport.reliability\` instance property and \`WebTransport.supportsReliableOnly\` static attribute provide standardized capability detection for WebTransport connections, allowing applications to determine whether high-performance unreliable datagrams are available or if transports are limited to reliable streams. Shipped in Chrome 158 and formalized in the W3C WebTransport specification, the API addresses critical needs for games, live media, and real-time collaboration tools. Cross-engine alignment is strong, with WebKit and Gecko maintaining supportive postures while Chromium currently defaults \`supportsReliableOnly\` to \`false\` pending HTTP/2 fallback support.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building real-time applications should adopt \`WebTransport.supportsReliableOnly\` and runtime \`reliability\` state checks as a progressive enhancement strategy to branch between UDP datagrams and reliable streams. Teams must maintain robust WebSocket or WebRTC fallbacks for networks where QUIC traffic is blocked and reliable-only WebTransport fallbacks are not yet implemented.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/webtransport-reliability-attributes) *(chrome-platform-showcase.com)*
  > \*\*\`WebTransport.reliability\` (Instance Attribute):\*\* Indicates whether an established WebTransport session supports unreliable transports (like datagrams over UDP/HTTP/3) or only reliable transports (like HTTP/2 TCP fall...
- [chromium.org](https://issues.chromium.org/545636884) *(issues.chromium.org)*
  > Established Chromium sessions transition from \`"pending"\` to \`"supports-unreliable"\` \*\*Interop Alignment:\*\* Issue trackers and Blink commit logs reveal that this implementation stems from collaborative Interop standardiz...
- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport reliability attributes Chromestatus Wed, 07 Oct 2026 10:23:32 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Alex Russell Mon, 12 Oct 2026 11:57:46 -0700 L...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Mike Taylor Mon, 12 Oct 2026 16:45:55 ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17340.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport reliability attributes Chromestatus Tue, 01 Sep 2026 10:05:04 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17682.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport reliability attributes Chromestatus Wed, 07 Oct 2026 10:23:32 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17710.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Alex Russell Mon, 12 Oct 2026 11:57:46 -0700 L...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes](http://www.mail-archive.com/blink-dev@chromium.org/msg17713.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport reliability attributes Mike Taylor Mon, 12 Oct 2026 16:45:55 ...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1656 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1656) *(github.com)* *(Cites: `https://chromestatus.com/feature/5094058497277952`)*
  > …expectations. chrome status entry - &lt;strong&gt;https://chromestatus.com/feature/5094058497277952&lt;/strong&gt; Bug: 545636884 Change-Id…

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/reliability/index.md?plain=1) *(github.com)*
- [WebTransport: supportsReliableOnly static property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/supportsReliableOnly_static) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/supportsreliableonly_static/index.md?plain=1) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1656 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1656) *(github.com)*
- [WebTransport: reliability property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/reliability) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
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

- **Momentum:** **Quiet** (-10 points since 2026-11-09; footprint 290 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** CSS corner shorthand properties consolidate corner size (border-radius) and corner geometry (corner-shape) into single, ergonomic declarations following resolutions in the W3C CSS Working Group. Chromium leads implementation with default support enabled in Chrome 160, streamlining advanced UI effects like squircles, bevels, and scoops. While WebKit and Mozilla maintain positive official standards positions, full cross-browser interop remains limited as non-Chromium implementations progress.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can safely adopt CSS corner shorthands as a progressive enhancement today, as non-supporting browsers gracefully fall back to standard \`border-radius\` rounding without breaking box layout. Where precise non-circular geometry is mandatory across all target browsers, teams should maintain fallback strategies or polyfills until interop widens.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "We think that \`corner-shape\` will be useful to allow for bevel, and superellipse (aka squircle), but we believe that more complex corner shapes are be..."
- Standards Activity (Mozilla): Latest discussion from @dholbert: "&gt; @dholbert fwiw, I'm not so sure about it. \`corner-shape: angle\` messing with \`border-radius\` feels wrong somehow (even if it's the simplest way to s..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Corner-shape](https://github.com/WebKit/standards-positions/issues/229) [closed] `position: support`, `topic: css`, `venue: W3C CSS WG`
  > *Latest discussion from @smfr: "We think that \`corner-shape\` will be useful to allow for bevel, and superellipse (aka squircle), but we believe that more complex corner shapes are be..."*
- **Mozilla:** [CSS corner-shape](https://github.com/mozilla/standards-positions/issues/823) [closed] `venue: W3C`, `position: positive`, `topic: CSS`
  > *Latest discussion from @dholbert: "&gt; @dholbert fwiw, I'm not so sure about it. \`corner-shape: angle\` messing with \`border-radius\` feels wrong somehow (even if it's the simplest way to s..."*

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/550924692) *(issuetracker.google.com)*
  > The W3C CSS Working Group (CSS Borders and Box Decorations Module Level 4) introduced the \*\*CSS corner shorthand properties\*\* to resolve ergonomic friction in modern UI styling The corner shorthand suite consolidates rad...
- [youtube.com](https://www.youtube.com/watch?v=kmfBt1gBAXQ) *(youtube.com)*
  > The status entry highlights how these shorthands make styling complex UI elements (like notched banners or squircle cards) much cleaner in CSS without needing verbose multi-line rules \*\*Replacing Hacks\*\*: Community artic...
- [I Love the New CSS corner-shape Property](https://blog.webdevsimplified.com/2026-05/corner-shape) *(blog.webdevsimplified.com)*
  > The status entry highlights how these shorthands make styling complex UI elements (like notched banners or squircle cards) much cleaner in CSS without needing verbose multi-line rules \*\*Replacing Hacks\*\*: Community artic...
- [medium.com](https://pixicstudio.medium.com/css-corner-shape-the-ui-property-most-developers-havent-tried-yet-606b3ee4e3fc) *(pixicstudio.medium.com)*
  > \*\*Summary\*\*: MDN reference pages detail how the shorthand parses combinations of lengths/percentages and shape keywords (\`round\`, \`squircle\`, \`bevel\`, \`scoop\`, \`notch\`, \`square\`, or \`superellipse(...)\`) MDN highlights th...
- [corner-shape \| CSS-Tricks](https://css-tricks.com/almanac/properties/c/corner-shape) *(css-tricks.com)*
  > \*\*Summary\*\*: MDN reference pages detail how the shorthand parses combinations of lengths/percentages and shape keywords (\`round\`, \`squircle\`, \`bevel\`, \`scoop\`, \`notch\`, \`square\`, or \`superellipse(...)\`) \*\*Source\*\*: \*CSS-...
- [dev.to](https://dev.to/devsmitra/css-corner-shape-next-level-corners-for-your-ui-26db) *(dev.to)*
  > \*\*Summary\*\*: MDN reference pages detail how the shorthand parses combinations of lengths/percentages and shape keywords (\`round\`, \`squircle\`, \`bevel\`, \`scoop\`, \`notch\`, \`square\`, or \`superellipse(...)\`) \*\*Source\*\*: \*CSS-...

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

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `corner-shape` on [wpt.fyi](https://wpt.fyi/results?q=feature:corner-shape) (via webstatus.dev) — stable: Chrome 76.5% · Edge 77.5% · Firefox 10.3% · Safari 9.3%; experimental: Chrome 87.7% · Edge 89.2% · Firefox 55.4% · Safari 74.5%

#### 🌐 Web-features Group Context

*group-level data: web-features [`corner-shape`](https://webstatus.dev/features/corner-shape)*

- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/229))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/823))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (57 found across 12 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (12 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (4 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (2 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "corner-shape", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "corner-shape": Chrome 76.5% passing (stable))*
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

- **Momentum:** **Quiet** (-10 points since 2026-11-09; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"Background layer count independence Intent to Ship Blink dev"`, `"Background layer count independence CSS Chrome"`
- **Analysis:** With Chrome 159 enabling background layer count independence by default, Chromium aligns with Appendix A of the CSS Values and Units Module Level 4 specification. Firefox and WebKit (Safari) already implemented this spec-compliant behavior where background longhand computed values preserve author-specified list lengths rather than truncating or repeating them to match background-image layers. This update resolves a long-standing cross-browser interoperability gap without altering visual rendering, as layer truncation and repetition remain used-value behaviors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams can safely author multi-layer CSS backgrounds and query computed styles across all modern engines without needing browser-specific workarounds. Teams building design systems, CSS editors, or style inspection tools should verify that their internal state parsers no longer expect Chromium to alter computed value list lengths.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/8m9e2jKtuhg/m/Y8IvUUYSCQAJ) *(groups.google.com)*
  > \*\*Background Layer Count Independence\*\* aligns browser behavior with \[Appendix A of the CSS Values and Units Module Level 4 specification\](https://drafts.csswg.org/css-values-4/#coordinating-list-properties) Previously, ...
- [medium.com](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > When working with multiple background layers, developers often declare comma-separated lists for longhand properties like \`background-position\`, \`background-size\`, or \`background-repeat\` Previously, Chromium engines alte...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Key Detail:\*\* Google formally announced the shipping of \*\*Background layer count independence\*\* in the Chrome 159 release
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/background-layer-count-independence/layer-editor-roundtrip) *(chrome-platform-showcase.com)*
  > \*\*Key Discussion:\*\* An interactive showcase demonstration illustrating how pre-159 behavior broke style editors, page builders, and CSS-in-JS libraries Styling tools save state by reading \`getComputedStyle()\`
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 L...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 L...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:...

#### 📚 Platform Documentation & References

- [Weekly hardening: close the 10-feature coverage gap, fix 3 broken demos, critique batch by PaulKinlan · Pull Request #25 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/25) *(github.com)*
- [CSS Values and Units Module Level 4](https://www.w3.org/TR/2023/WD-css-values-4-20231027) *(w3.org)*
- [wpt/css/compositing/parsing/background-blend-mode-computed-multiple.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/compositing/parsing/background-blend-mode-computed-multiple.html) *(github.com)*
- [\[css-values\]\[css-backgrounds\]\[css-animations\]\[css-transitions\]\[fill-stroke\] How to handle linked list-valued properties? · Issue #7164 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/7164) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 98.8% · Edge 98.1% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (63 found across 11 planned queries, 17 verified) · `Google Search Grounding (gemini-3.8-flash)` (4 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "background", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "background": Chrome 98.8% passing (stable))* · `Sources cited by the AI synthesis` (2 found, 2 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-20 points since 2026-11-09; footprint 310 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The \`flow-start\` and \`flow-end\` CSS keywords arrive as value aliases for \`flex-start\` and \`flex-end\` in CSS Box Alignment Level 3, generalizing placement-flow alignment across Flexbox, Grid, and CSS Grid Lanes (Masonry). This addition solves layout alignment limitations during placement reversals (such as \`fill-reverse\` or \`track-reverse\`) where logical container edges differ from content placement direction. With Chrome enabling the feature by default in version 158, cross-engine consensus is strong across major browser vendors.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers can begin adopting \`flow-start\` and \`flow-end\` using progressive enhancement paired with \`@supports (justify-content: flow-start)\` or feature detection. For baseline cross-browser compatibility, web teams should continue supplying \`flex-start\`/\`flex-end\` or standard \`start\`/\`end\` fallbacks until full engine interoperability is reached.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [open] `topic: css`, `venue: W3C CSS WG`
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed] `position: positive`
  > *Latest discussion from @celestepan: "@dholbert thank you for the response!..."*

#### 📰 Ecosystem Blogs & Articles

- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > The \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* CSS alignment keywords were introduced as value aliases for the existing \`flex-start\` and \`flex-end\` values used across CSS Box Alignment properties (such as \`justify-content\`, \`ju...
- [appspot.com](https://cr-status.appspot.com/feature/5069051687731200) *(cr-status.appspot.com)*
  > However, using \`flex-\*\` naming outside of Flexbox feels counterintuitive, and standard logical container keywords (\`start\` / \`end\`) align relative to the container's logical edges rather than item placement flow \*\*Chrome...
- [Item Flow – Part 2: next steps for Masonry \| WebKit](https://webkit.org/blog/17219/item-flow-part-2-next-steps-for-masonry) *(webkit.org)*
  > They are especially critical for layout models with placement reversals—most notably \*\*CSS Grid Lanes\*\* (the CSSWG's consensus model for Masonry layouts) when using properties like \`fill-reverse\` or \`track-reverse\` \*\*Web...
- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blin...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed,...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blin...
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signe...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed,...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 ...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1455) *(github.com)*
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)*
- [Weekly hardening 2026-10-04: build 11 pending demos, v149 critique batch, margin-trim goal-setting fix by PaulKinlan · Pull Request #23 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/23) *(github.com)*
- [align-items CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items) *(developer.mozilla.org)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 11 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 5 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (7 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 2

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

- **Momentum:** **Quiet** (-20 points since 2026-11-02; footprint 230 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** Popup Capability Delegation extends the Web Platform's capability delegation framework to Service Workers, allowing background notificationclick events to transfer transient popup activation to same-origin client windows via client.postMessage(msg, { delegate: 'popup' }). This bridges a persistent capabilities gap between legacy document notifications and Service Worker notifications, enabling existing client tabs to launch auxiliary popups (such as chat windows or email draft tear-offs) with full window.opener state sharing without being blocked by popup blockers. Currently in developer trial behind experimental flags in Chromium 157, the specification proposal is actively moving through WICG and multi-engine standards discussions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Engineering teams should experiment with the API in Chrome 157 using the --enable-experimental-web-platform-features flag to design high-performance popup workflows from push notifications. Since security sandbox constraints prevent polyfilling capability delegation, teams must build with progressive enhancement—testing behavioral capability delegation support and falling back to standard Clients.openWindow() navigation in unsupported browsers.
- Standards Activity (WebKit): Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."
- Standards Activity (Mozilla): Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **WebKit:** [Service Worker Capability Delegation for Pop-ups](https://github.com/WebKit/standards-positions/issues/735) [open] 
  > *Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."*
- **Mozilla:** [Service Worker Capability Delegation for Pop-ups](https://github.com/mozilla/standards-positions/issues/1474) [open] `venue: W3C CG`, `topic: API`, `team: DOM`
  > *Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."*
- **W3C TAG:** [Other Spec Review: Service Worker Capability Delegation for Pop-ups](https://github.com/w3ctag/design-reviews/issues/1295) [open] `Progress: in progress`, `Review type: later review`, `Meeting: Eurasia`
  > *Latest discussion from @dmurph: "One small addendum — a potential \*\*4th option\*\* (or complement to #2/#3) we're also wondering about:  4. \*\*A non-consuming runtime readiness check\*\* —..."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5708770829139968) *(chromestatus.com)*
  > \*\*Popup Capability Delegation\*\* is a Web Platform feature that extends the Capability Delegation framework to Service Workers \*\*Summary\*\*: The WICG specification defines extending the base capability delegation framework...
- [html-in-canvas.page](https://html-in-canvas.page/chrome-apis) *(html-in-canvas.page)*
  > The target client window receives the message and inherits the transient capability to execute \`window.open()\`, opening auxiliary child pop-ups (e.g., chat popups, email drafts, video tear-offs) without being blocked by ...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/popup-capability-delegation/delegation-probe) *(chrome-platform-showcase.com)*
  > \*\*Error Handling\*\*: Calling \`client.postMessage(msg, { delegate: 'popup' })\` \*outside\* of a trusted \`notificationclick\` handler throws a \`NotAllowedError\` in supporting browsers Entered experimental/developer trial avail...
- [googleusercontent.com](https://doc-0440-0sbg-issuetracker.googleusercontent.com/issues/542314185/resources) *(doc-0440-0sbg-issuetracker.googleusercontent.com)*
  > \*\*Status\*\*: Chrome Status entry \*"Allow service worker notifications to result in popup windows from client windows"\*
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/5091965583622144/activity) *(img968-dot-cr-status.appspot.com)*
  > \*\*Clean Fallback Path\*\*: Developers appreciate that feature detection is straightforward; if \`delegate: 'popup'\` is ignored by older browsers, the fallback remains using \`Clients.openWindow()\` or focusing the main tab wi...
- [\[blink-dev\] Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17106.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Chromestatus Mon, 03 Aug 2026 15:47:20 -0700 Con...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Capability delegation for pop-ups Chromestatus Mon, 03 Aug 2026 15:47:20 -0700 Con...
- [\[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups](http://www.mail-archive.com/blink-dev@chromium.org/msg17131.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Capability delegation for pop-ups 'Dan Murphy' via blink-dev Thu, 06 Aug 2...
- [\[blink-dev\] Ready for Developer Testing: Popup Capability Delegation](http://www.mail-archive.com/blink-dev@chromium.org/msg17714.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Ready for Developer Testing: Popup Capability Delegation Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Popup Capability Delegation Chromestatus Mon, 12 Oct 2026 20:30:04 -0700...
- [Release merge\_pr\_63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63442) *(github.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > Release merge\_pr\_63442 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You ...
- [\[blink-dev\] Re: Ready for Developer Testing: Popup Capability Delegation](http://www.mail-archive.com/blink-dev@chromium.org/msg18105.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091965583622144`)*
  > \[blink-dev\] Re: Ready for Developer Testing: Popup Capability Delegation Skip to site navigation (Press enter) \[blink-dev\] Re: Ready for Developer Testing: Popup Capability Delegation 'Curtis Caravone' via blink-dev Thu,...

#### 📚 Platform Documentation & References

- [Service Worker Capability Delegation for Pop-ups · Issue #1474 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1474) *(github.com)*
- [Service Worker Capability Delegation for Pop-ups · Issue #735 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/735) *(github.com)*
- [github.com](https://github.com/WICG/capability-delegation/blob/main/explainers/popup-delegation-security-privacy-questionnaire.md) *(github.com)*
- [Release merge\_pr\_63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63442) *(github.com)*
- [\[Notifications\] SW popup capability delegation by chromium-wpt-export-bot · Pull Request #63442 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63442) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Popup Capability Delegation Demo](https://googlechrome.github.io/samples/service-worker/capability-delegation-popup/index.html)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (45 found across 12 planned queries, 11 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (5 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 8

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

- **Momentum:** **Quiet** (-20 points since 2026-11-09; footprint 220 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Positive**
- **Analysis:** WebTransport custom request headers and responseHeaders complete a critical architectural missing piece in the WebTransport specification by allowing custom HTTP headers during the initial CONNECT handshake and exposing immutable server response headers. Shipping by default in Chrome 156 with fast-following implementations across Firefox and WebKit, the feature resolves major security and infrastructure challenges around handshake authentication and proxy routing. Ecosystem perception is strongly enthusiastic as it brings WebTransport authorization practices in line with established HTTP standards.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should migrate WebTransport authentication logic from URL parameters or stream-level handshakes to standard request headers in the WebTransport options bag. Teams should feature-detect responseHeaders on the transport instance and ensure backend servers validate CONNECT headers before accepting sessions.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 💬 Community Discussions & Developer Reactions

- 🐦 [Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X](https://x.com/ChromiumDev/status/2105325011116646507) — *Twitter / X by @ChromiumDev (0 likes/RTs, 0 replies)*
- 🐦 [Chrome for Developers в X: „Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh“ / X](https://x.com/ChromiumDev/status/2105325011116646507?lang=bg) — *Twitter / X by @ChromiumDev (0 likes/RTs, 0 replies)*

#### 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/webtransport-headers-and-responseheaders) *(chrome-platform-showcase.com)*
  > Before this feature shipped, WebTransport connections initiated via an HTTP/3 extended \`CONNECT\` handshake had no API mechanism to attach custom headers \*\*Latency & Half-Trusted Connections:\*\* Alternatively, apps connect...
- [\[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17342.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Chromestatus Wed, 02 Sep 2026 07:28:08 -0700...
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > The &lt;strong&gt;responseHeaders&lt;/strong&gt; property on the &lt;strong&gt;WebTransport&lt;/strong&gt; object instance allows you to inspect the HTTP response headers that are sent by the…
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta) *(developer.chrome.com · 2026-09-16T00:00:00)*
  > Adds support for passing custom HTTP request &lt;strong&gt;headers&lt;/strong&gt; using WebTransportOptions and inspecting server response headers through the…
- [Re: \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17475.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;WebTransport heade&lt;/strong&gt;… There&#x27;s an existing issue for WebTransport as a whole here: &gt;&gt;&gt; https://github.com/mozilla/standards-positions/issues/167 &gt;&gt;&gt; &g...
- [Chrome 156 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/156?hl=ja) *(chromestatus.com)*
  > WebTransportOptions を介して&lt;strong&gt;カスタム HTTP リクエスト ヘッダーを渡す機能と、WebTransport インスタンスを介してサーバー応答ヘッダーを検査する機能を追加&lt;/strong&gt;しました。

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders](http://www.mail-archive.com/blink-dev@chromium.org/msg17342.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5194104408506368`)*
  > \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport headers and responseHeaders Chromestatus Wed, 02 Sep 2026 07:28:08 -0700...
- [FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31031) *(github.com)* *(Cites: `https://chromestatus.com/feature/5194104408506368`)*
  > FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in ...

#### 📚 Platform Documentation & References

- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport: responseHeaders property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/responseHeaders) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransport/responseheaders/index.md?plain=1) *(github.com)*
- [FF160 WebTransport() constructor headers option by hamishwillee · Pull Request #31031 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31031) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (69 found across 11 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 4 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (7 found, 2 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-20 points since 2026-11-09; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"CSS Custom Highlight Universal Selector highlight star"`
- **Analysis:** The ::highlight(\*) universal selector extends the CSS Custom Highlight API by allowing developers to set global base styles across all registered highlights with zero specificity. Standardized in W3C CSS Pseudo-Elements Level 4 and shipping in Chrome 158, the feature enjoys strong multi-engine alignment across Chromium, WebKit, and Gecko. Developers view it as a major quality-of-life enhancement for building consistent design system defaults for search, spellcheck, and syntax highlights.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams leveraging the CSS Custom Highlight API should adopt ::highlight(\*) using progressive enhancement for global design system baselines. Because unsupporting or older browsers simply drop unrecognized pseudo-element rules, named highlight rules will continue to function as reliable fallbacks.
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

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/css-custom-highlight-universal-selector-highlight/start) *(chrome-platform-showcase.com)*
  > With \`::highlight(\*)\`, developers can define \*\*one base style\*\* that applies to \*\*all\*\* registered custom highlights \*\*Zero Specificity:\*\* The \`\*\` argument contributes \*\*zero specificity\*\*
- [Custom Highlight Universal Selector ::highlight(\*) \| daily.dev](https://daily.dev/posts/custom-highlight-universal-selector-highlight--f416uv98z) *(daily.dev)*
  > With \`::highlight(\*)\`, developers can define \*\*one base style\*\* that applies to \*\*all\*\* registered custom highlights \*\*Zero Specificity:\*\* The \`\*\` argument contributes \*\*zero specificity\*\*
- [netlify.app](https://alexanderburgos.netlify.app/blog/css-highlight-universal-selector-chrome-158) *(alexanderburgos.netlify.app)*
  > \*\*Base Layer/Fallback:\*\* \`::highlight(\*)\` serves as a global design system base or fallback Any named highlight rule (like \`::highlight(error)\`) automatically overrides properties set in \`::highlight(\*)\` through standard...
- [bsky.app](https://bsky.app/profile/seokho.dev) *(bsky.app)*
  > \*\*Context:\*\* Authored by Seokho Song (funded by Bloomberg and implemented via Igalia), the feature was added to the \*\*W3C CSS Pseudo-Elements Level 4\*\* spec and shipped in \*\*Chrome 158\*\* \*\*Core Discussion:\*\* Song’s annou...
- [chrome.com](https://developer.chrome.com/blog/new-in-devtools-december-2026) *(developer.chrome.com)*
  > \*\*DevTools Integration:\*\* \*"New in DevTools - December 2026"\* Details how the Chrome DevTools \*\*Styles\*\* tab officially supports \`::highlight(\*)\`, displaying universal custom highlight rules alongside named highlight dec...
- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chrome...
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com · 2026-09-30T07:20:33)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another ta...
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with anoth...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17786.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) 'Dan Cla...

#### 📚 Platform Documentation & References

- [CSS custom highlight API - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Custom_highlight_API) *(developer.mozilla.org)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com)*
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #1460 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1460) *(github.com)*
- [CSS Custom Highlight Universal Selector \`::highlight(\*)\` · Issue #4242 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4242) *(github.com)*

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 11 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (6 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (6 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (1 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (3 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 4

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

- **Momentum:** **Quiet** (-30 points since 2026-11-02; footprint 255 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `""Decisions API" WICG standards position Mozilla WebKit"`, `""Decisions API" "DecisionModel" Chrome"`, `""window.DecisionModel" AI browser API"`
- **Analysis:** The Decisions API (window.DecisionModel) is currently in developer trial behind a flag in desktop Chromium builds, introducing a native, non-autoregressive "System 1" decision model to the web platform for micro-latency text classification and scoring. Web developers welcome the conceptual shift toward a zero-marginal-cost "Semantic If" primitive for client-side routing and input guardrails, though early implementation analyses show desktop CPU performance bottlenecks and prompt calibration challenges. Engine consensus is strictly limited to Chromium, with neither WebKit nor Gecko having established formal standards positions.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should experiment with window.DecisionModel behind flags or via local WebAI Studio polyfills to evaluate fast, on-device intent routing and pre-submission guardrails. Production deployments must strictly treat the API as a progressive enhancement behind feature availability checks with traditional heuristic or cloud fallbacks.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **6 new articles/tutorials** published

#### 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/X_S9ryF9VYA) *(groups.google.com)*
  > Intent to Prototype: Decisions API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Decisions...
- [Chrome’s Decisions API: A Semantic If for the Browser](https://sirwan.info/blog/en/chrome-decisions-api-semantic-if) *(sirwan.info)*
  > Chrome’s Decisions API: A Semantic If for the Browser Sirwan Afifi \_ ✻ ❯ ✦ Chrome’s Decisions API: A Semantic If for the Browser Published October 5, 2026 AI Browsers JavaScript Back in 2024, I wrote about Local AI Model...
- [natzir.com](https://natzir.com/en/seo/chrome-ai-gemini-nano-webmcp-decisions-api) *(natzir.com)*
  > This yields micro-latency evaluations (tens to low hundreds of milliseconds) with calibrated confidence scores—zero server cost and zero network latency \*\*Takeaway:\*\* Highlights that \`DecisionModel\` makes small semantic ...
- [Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel](https://dejan.ai/blog/chrome-decisions-api-decisionmodel) *(dejan.ai)*
  > Chrome Decisions API: the prompts, limits, engines and code reviews behind DecisionModel Skip to content Sign in mail search menu &larr; back New here? Sign in to annotate the text and leave comments. &times; Chrome Deci...
- [resoneo.com](https://think.resoneo.com/chrome-decisions-api) *(think.resoneo.com)*
  > \*\*Source:\*\* \*Dejan SEO & Think RESONEO\* (Oct 2026) Evaluated 414 query benchmarks across model backends: accuracy ranged from ~37.9% on lightweight embedding models up to \*\*85.2% accuracy on Gemma 4\*\*
- [youtube.com](https://www.youtube.com/watch?v=TykXOEF1Q8o) *(youtube.com)*
  > \*\*Cloud System 1 Counterparts:\*\* Google launched the cloud-side \*Gemini Decisions API\* (\`gemini-decision-1\`), while OpenAI released a cloud \*Decisions API\* Developers note a clear architectural convergence across web sta...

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

- [feat(decisions): track Decisions API readiness · Issue #285 · obetomuniz/web-ai-sdk · GitHub](https://github.com/obetomuniz/web-ai-sdk/issues/285) *(github.com)*
- [\[Add Resource\] Building Interfaces That Understand What We Want to Do (Decisions API Article & 3 Interactive Demos) · Issue #12 · webmachinelearning/awesome-built-in-ai · GitHub](https://github.com/webmachinelearning/awesome-built-in-ai/issues/12) *(github.com)*
- [GitHub - tomayac/decisions-api: An explainer exploring fast, type-safe, on-device ML decisions, classification, scoring, and ranking · GitHub](https://github.com/tomayac/decisions-api) *(github.com)*
- [GitHub - michaelwasserman/decision-api: An explainer exploring fast, type-safe, on-device ML decisions, classification, scoring, and ranking · GitHub](https://github.com/michaelwasserman/decision-api) *(github.com)*
- [Align question types and result semantics with implementation by michaelwasserman · Pull Request #3 · explainers-by-googlers/decisions-api · GitHub](https://github.com/explainers-by-googlers/decisions-api/pull/3) *(github.com)*

#### 🧪 Interactive Demos & Samples

- [Decisions API Demo](https://web-ai.studio/playgrounds/decisions)

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 11 planned queries, 14 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (8 found, 0 verified) · `Standards Positions` (6 found, 0 verified) · `Engine Bug Trackers` (5 found, 0 verified) · `Baseline (baseline.dev)` *(untracked)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(not in a web-features group)* · `Web Platform Tests (wpt.fyi)` *(not in a web-features group)* · `Sources cited by the AI synthesis` (8 found, 8 verified)
- **Content Inspected:** Spec: ○ · Explainers: 1 · Standards Comments Read: 0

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

- **Momentum:** **Quiet** (-40 points since 2026-11-09; footprint 295 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"media element pseudo classes chrome 158 firefox safari"`, `"CSS media element pseudo classes playing paused muted interop 2026"`
- **Analysis:** Media element pseudo-classes (:playing, :paused, :seeking, :buffering, :stalled, :muted, :volume-locked) allow developers to style media elements directly based on playback and audio state without requiring JavaScript event listeners. Selected as a core focus area for Interop 2026, the feature reached Baseline Newly Available status following Chromium's shipping in version 158 alongside Firefox and Safari. This represents a significant milestone in standardizing declarative CSS state management for media controls.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams should adopt media pseudo-classes today as a progressive enhancement strategy for custom audio and video components. When targeting older browser versions that lack full Baseline coverage, developers should maintain class-toggling JavaScript event listeners as a fallback path while leveraging pure CSS for modern browsers.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **5 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [Media element pseudo-classes](https://github.com/mozilla/standards-positions/issues/1319) [open] `topic: CSS`, `team: Media`
  > *Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."*

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2013367: \[meta\] Pseudo-classes for media element states](https://bugzilla.mozilla.org/show_bug.cgi?id=2013367) `[NEW]`
- **WebKit (Safari):** [Bug #311276: REGRESSION(310172@main): \[GStreamer\] imported/w3c/web-platform-tests/css/selectors/media/media-playback-state.html is flaky](https://bugs.webkit.org/show_bug.cgi?id=311276) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [web.dev](https://web.dev/blog/interop-2026) *(web.dev)*
  > The Web Platform feature \*\*Media element pseudo-classes\*\* has gained significant attention across browser announcements, tutorials, and developer blogs as part of \*\*Interop 2026\*\* \*\*Interop 2026 Focus Area\*\*: Web platfor...
- [CSS :playing, :paused, :muted Pseudo-Classes for Media](https://modern-css.com/video-player-states-without-javascript-events) *(modern-css.com)*
  > Media element pseudo-classes allow developers to directly target \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements in CSS based on their playback, buffering, and audio states without requiring JavaScript event listeners \`:playing\` and \`:...
- [Styling video Elements by State with \`:playing\` and \`:muted\`](https://azukiazusa.dev/en/blog/style-video-with-media-state-pseudo-classes) *(azukiazusa.dev)*
  > \`:seeking\`: Matches while the user or script is scrubbing/seeking through the media \`:muted\`: Matches when media is explicitly muted
- [cssportal.com](https://www.cssportal.com/css-pseudo-class/volume-locked.php) *(cssportal.com)*
  > \`:volume-locked\`: Matches when the device hardware/OS locks volume control from web page scripts (notably iOS/iPadOS) \*\*MDN Specifications\*\*: Updated MDN documentation details the distinction between \`:muted\` (forcibly s...
- [css-tricks.com](https://css-tricks.com/interop-2026) *(css-tricks.com)*
  > \*\*CSS-Tricks Highlight\*\*: Writers noted how intuitive styling becomes, citing examples like displaying loading spinners dynamically
- [caniuse.com](https://caniuse.com/wf-media-pseudos) *(caniuse.com)*
  > \*\*Safari (WebKit)\*\* supported these early starting in Safari 15.4 \*\*Firefox\*\* shipped support in version 150

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search /...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/web-platform-dx/developer-signals/issues/927) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) *(developer.mozilla.org)*
- [interop/2026/README.md at main · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/blob/main/2026/README.md) *(github.com)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `media-pseudos` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-pseudos) (via webstatus.dev) — stable: Chrome 87.5% · Edge 87.5% · Firefox 87.5% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%

#### 🌐 Web-features Group Context

*group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

- **Chrome usage:** 0.00043% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/436))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (64 found across 11 planned queries, 20 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 9 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 1 verified) · `Hacker News Algolia` (2 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (4 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "media-pseudos", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "media-pseudos": Chrome 87.5% passing (stable))* · `Sources cited by the AI synthesis` (7 found, 6 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 2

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

- **Momentum:** **Quiet** (-40 points since 2026-11-09; footprint 190 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** WebTransport draining provides an explicit signal via \`WebTransport.draining\` that resolves when a server requests session retirement via HTTP/3 DRAIN capsules or GOAWAY frames. Shipping enabled by default in Chromium and Edge 158, the API fills a critical operational gap by enabling zero-downtime connection handoffs for real-time web applications. Engine consensus is fully aligned, though cross-browser WPT pass rates are still settling as Gecko and WebKit finalize their underlying network layer integrations.

**Key Recommendations & Takeaways:**
- Actionable Advice: Teams maintaining low-latency client-server architectures should feature-detect \`WebTransport.draining\` to implement progressive enhancement today. When the draining promise resolves, applications should immediately establish a replacement connection in the background while allowing active streams on the current session to complete gracefully.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **1 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2007162: neqo support for Draining for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2007162) `[NEW]`
- **Mozilla (Gecko):** [Bug #2060688: New wpt failures in /webtransport/ \[draining.https.any.sharedworker.html, draining.https.any.worker.html, draining.https.any.serviceworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2060688) `[NEW]`
- **Mozilla (Gecko):** [Bug #2093521: Update WebTransport draining WPT expectations now that neqo handles WT\_DRAIN\_SESSION](https://bugzilla.mozilla.org/show_bug.cgi?id=2093521) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/6427766428925952) *(cr-status.appspot.com)*
  > This promise resolves when the HTTP/3 server sends a signal indicating that the current WebTransport session will be gracefully retired \*\*Zero-Downtime Connection Handoffs:\*\* Applications get an early signal to open a \*n...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v157/webtransport-draining/conformance) *(chrome-platform-showcase.com)*
  > \*\*Key Takeaway:\*\* Under the hood, the server initiates draining by sending an HTTP/3 \`DRAIN\_WEBTRANSPORT\_SESSION\` capsule (\`0x78ae\`) or propagating an HTTP/3 \`GOAWAY\` frame
- [github.io](https://ietf-wg-webtrans.github.io/draft-ietf-webtrans-http3/draft-ietf-webtrans-http3.html) *(ietf-wg-webtrans.github.io)*
  > \*\*Key Takeaway:\*\* Under the hood, the server initiates draining by sending an HTTP/3 \`DRAIN\_WEBTRANSPORT\_SESSION\` capsule (\`0x78ae\`) or propagating an HTTP/3 \`GOAWAY\` frame
- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., C...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20...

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

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/155) *(developer.mozilla.org)*
- [github.com](https://github.com/ietf-wg-webtrans/draft-ietf-webtrans-http3/issues/167) *(github.com)*
- [WebTransport: draining property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/draining) *(developer.mozilla.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 13 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 7 verified) · `Twitter / X API v2` *(HTTP 402)* · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (4 found, 3 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))*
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

- **Momentum:** **Quiet** (-50 points since 2026-11-09; footprint 360 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** The Language Detector API on Android expands Chrome's Built-in AI platform to mobile devices, offering fast, privacy-preserving, and offline-capable text language identification without relying on cloud endpoints. While Chromium-based browsers actively push this capability, cross-browser interoperability remains limited as non-Chromium engines have not implemented the specification. Consequently, the API serves as an effective local optimization within Chromium rather than a universally available web standard.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should adopt the Language Detector API strictly as a progressive enhancement, verifying support using feature detection (\`window.LanguageDetector\`) before instantiation. Apps requiring guaranteed cross-browser support must maintain a fallback to WebAssembly-based local models or server-side detection services for non-Chromium browsers.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### 🏛️ Browser Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open] `venue: WICG`, `from: Google`
  > *Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."*
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed] `position: negative`
  > *Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."*

#### 📰 Ecosystem Blogs & Articles

- [Language Detection  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > The \*\*Language Detector API\*\* on Chrome for Android (Clank) exposes an on-device machine learning model via JavaScript to identify the language of a text string directly on mobile devices \*\*Privacy & Security:\*\* All text...
- [appspot.com](https://cr-status.appspot.com/feature/5087964794322944) *(cr-status.appspot.com)*
  > The \*\*Language Detector API\*\* on Chrome for Android (Clank) exposes an on-device machine learning model via JavaScript to identify the language of a text string directly on mobile devices Part of Chrome's broader "Built-...
- [Language detection with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > Part of Chrome's broader "Built-in AI" web platform initiative, this API enables web applications to run fast, offline-capable, and privacy-preserving language detection without uploading text to external cloud endpoints...
- [iodigital.com](https://techhub.iodigital.com/articles/building-a-translation-demo-with-chromes-built-in-ai-apis) *(techhub.iodigital.com)*
  > \*\*Privacy & Security:\*\* All text stays on the local device; no data is sent to server endpoints \*\*iO Tech Hub (\*Dave Bitter\*):\*\* In \*"Building a Translation Demo with Chrome Built-in AI APIs"\*, the author demonstrates a ...
- [freecodecamp.org](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > \*\*Performance & Cost:\*\* Eliminates network round-trips, reduces API costs for cloud translation services, and enables full offline operation \*\*Browser Engine Adoption:\*\* MDN highlights browser engine status—while Chromiu...
- [raymondcamden.com](https://www.raymondcamden.com/2025/08/13/adding-programming-language-detection-with-built-in-chrome-ai) *(raymondcamden.com)*
  > \*\*DEV Community & Developer Ecosystem:\*\* Articles across DEV Community and individual developer blogs (e.g., \*Raymond Camden\*) reflect strong enthusiasm for client-side AI primitives

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Le...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Da...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'J...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Uh oh! &lt;strong&gt;https://chromestatus.com/feature/5087964794322944 will need a run on Android&lt;/strong&gt;. Sorry, something went wrong.

#### 📚 Platform Documentation & References

- [Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/language-detection.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/language-detection.md) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `languagedetector` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagedetector) (via webstatus.dev) — stable: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%; experimental: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%

#### 🌐 Web-features Group Context

*group-level data: web-features [`languagedetector`](https://webstatus.dev/features/languagedetector), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.0019% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/425))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (67 found across 12 planned queries, 27 verified) · `Google Search Grounding (gemini-3.8-flash)` (11 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (16 found, 1 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "languagedetector", shared with 1 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "languagedetector": Chrome 25% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 10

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

- **Momentum:** **Quiet** (-50 points since 2026-11-09; footprint 240 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebTransport keying material export browser support chromestatus"`, `"WebTransport exportKeyingMaterial"`, `"w3c webtransport exportKeyingMaterial github issues"`
- **Analysis:** WebTransport.exportKeyingMaterial() is a security enhancement enabled by default in Chrome 159 that exposes session-bound TLS keying material exporters based on RFC 5705. By incorporating the HTTP/3 CONNECT stream ID into context derivation, the API ensures cryptographic session isolation even across multiplexed HTTP/3 connections. Ecosystem consensus across major browser vendors is solid as the feature matures through Interop 2026 tracking and W3C Candidate Recommendation updates.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web teams should adopt feature detection via \`'exportKeyingMaterial' in WebTransport.prototype\` and implement progressive enhancement with explicit fallback key exchanges for legacy clients. Server-side HTTP/3 terminating infrastructure must also be configured to incorporate the WebTransport CONNECT stream ID into exporter contexts to guarantee matching secret derivation.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **3 new articles/tutorials** published

#### 🐛 Engine Bug Trackers (Bugzilla)

- **Mozilla (Gecko):** [Bug #2057363: \[wpt-sync\] Sync PR 61507 - \[WebTransport\] Add tests for WebTransport.exportKeyingMaterial](https://bugzilla.mozilla.org/show_bug.cgi?id=2057363) `[NEW]`
- **Mozilla (Gecko):** [Bug #2080606: New wpt failures in /webtransport/ \[export-keying-material.https.any.html, export-keying-material.https.any.serviceworker.html, export-keying-material.https.any.sharedworker.html, and 1 others\]](https://bugzilla.mozilla.org/show_bug.cgi?id=2080606) `[NEW]`

#### 📰 Ecosystem Blogs & Articles

- [ietf.org](https://www.ietf.org/proceedings/93/rfc/rfc5705.txt) *(ietf.org)*
  > \`WebTransport.exportKeyingMaterial(label, context, outputLength)\` exposes a TLS Keying Material Exporter (based on RFC 5705) for the TLS session underlying a WebTransport connection
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/4860330806214656) *(img968-dot-cr-status.appspot.com)*
  > \*\*What it does:\*\* It allows applications to derive cryptographically secure, session-bound secrets (\`Uint8Array\`) This eliminates the need to perform a separate key exchange when binding application-level encryption cont...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > \*\*Signature & Constraints:\*\* Requires three arguments: a binary \`label\`, a binary \`context\`, and an explicit \`outputLength\` Missing or out-of-range parameters trigger \`TypeError\` or \`RangeError\`
- [chromestatus.com](https://chromestatus.com/feature/4860330806214656/activity) *(chromestatus.com)*
  > Missing or out-of-range parameters trigger \`TypeError\` or \`RangeError\` \*\*Key Details:\*\* The page specifies the asynchronous \`Promise&lt;Uint8Array&gt;\` return type and error-handling conditions (e.g., \`InvalidStateError\` when ...
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Security This &lt;strong&gt;API exposes&lt;/strong&gt; secret-derived &lt;strong&gt;material&lt;/strong&gt; to script and therefore requires careful domain separation and lifecycle handling.

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700...

#### 📚 Platform Documentation & References

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2007200) *(bugzilla.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (54 found across 12 planned queries, 19 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (4 found, 0 verified) · `Dev.to Community Blogs` (0 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (0 found, 0 verified) · `Engine Bug Trackers` (3 found, 2 verified) · `Baseline (baseline.dev)` *(newly)* · `NPM Registry` (6 found, 0 verified) · `web-features mapping` *(group "webtransport", shared with 18 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webtransport": Chrome 52.3% passing (stable))* · `Sources cited by the AI synthesis` (4 found, 3 verified)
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

- **Momentum:** **Quiet** (-50 points since 2026-11-09; footprint 210 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"site github com mozilla standards positions scroll snap type pair"`, `"scroll snap type pair css snap to single element"`, `"site github com WebKit standards positions scroll snap type pair"`
- **Analysis:** The \`scroll-snap-type: pair\` keyword resolves a long-standing limitation in 2D CSS scroll snapping by ensuring containers snap to the same element across both axes, eliminating the independent X/Y target selection of the \`both\` keyword. Incubated by Google within the W3C CSS Working Group and enabled by default in Chrome 156, the feature has achieved complete multi-engine alignment. This addition provides native CSS capabilities for spatial maps, 2D photo grids, and scattered layout nodes without needing JavaScript intervention.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams building 2D scroll containers should adopt \`scroll-snap-type: pair\` using progressive enhancement via CSS cascading or \`@supports (scroll-snap-type: pair mandatory)\` rules. Providing \`scroll-snap-type: both\` as a fallback ensures legacy engines still deliver functional snapping while supporting browsers receive the unified single-element behavior.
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
  > In 2D scrolling containers (such as spatial map nodes, photo grids, or scattered points of interest), scrolling diagonally often resulted in the container snapping to \*\*Element A\*\* on the X-axis and \*\*Element B\*\* on the ...
- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chrome...
- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17536.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element 'Dan Cla...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17535.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Rick Bye...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17539.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chris Ha...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17244.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Use scroll-snap-type: pair to snap to a single element Chrome...
- [\[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17521.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Chromestatus Tue...
- [Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element](http://www.mail-archive.com/blink-dev@chromium.org/msg17536.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Use scroll-snap-type: pair to snap to a single element 'Dan Cla...
- [design-reviews#1271: Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1271) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Status/issue trackers for implementations: Chromium comments: &lt;strong&gt;https://chromestatus.com/feature/5124378896498688&lt;/strong&gt;
- [Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1271) *(github.com · 2026-08-25T15:03:43)* *(Cites: `https://chromestatus.com/feature/5124378896498688`)*
  > Other Spec Review: Add keyword "pair" to scroll-snap-type for snapping to the same element in X and Y axes · Issue #1271 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up A...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/mozilla/standards-positions/issues/1448) *(github.com)*
- [scroll-snap-type CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-snap-type) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/9519) *(github.com)*
- [scroll-snap-pair · Issue #4461 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4461) *(github.com)*
- [Scroll snap to a single element with scroll-snap-type: pair · Issue #1438 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1438) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `scroll-snap` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-snap) (via webstatus.dev) — stable: Chrome 90.9% · Edge 87.6% · Firefox 83.3% · Safari 69.9%; experimental: Chrome 97.3% · Edge 94.1% · Firefox 83.3% · Safari 74.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`scroll-snap`](https://webstatus.dev/features/scroll-snap), shared with 4 other ChromeStatus features*

- **Chrome usage:** 0.2% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/59))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (62 found across 12 planned queries, 15 verified) · `Google Search Grounding (gemini-3.8-flash)` (7 found, 6 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "scroll-snap", shared with 4 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "scroll-snap": Chrome 90.9% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 3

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

- **Momentum:** **Quiet** (-60 points since 2026-11-09; footprint 655 points)
- **Consensus:** **Contested / Concerns Raised**
- **Developer Sentiment:** **Mixed / Skeptical**
- **Analysis:** WebHID enables web applications to interact directly with custom Human Interface Devices beyond standard OS input mappings, initially shipping on desktop Chromium browsers in Chrome 89 and extending to Android in Chrome 158. However, the API remains entirely confined to Chromium platforms, lacking broad cross-engine support and maintaining limited Baseline availability.

**Key Recommendations & Takeaways:**
- Actionable Advice: Treat WebHID strictly as a progressive enhancement by validating \`'hid' in navigator\` before executing device workflows. Development teams must provide companion native apps or fall back to high-level web platform APIs for users on Safari, Firefox, or unsupported environments like WebView.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Dropping venue concern, as it's moved to the WHATWG. We can figure out the details there going forward...."
- Standards Activity (Mozilla): Latest discussion from @scheib: "I'd like to address dmitriid@'s and beaufortfrancois@ comments with a personal opinion.  I work on Chrome adding these capabilities.  We do strive to ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "mr.niko.la on X: "Can we get #webhid out already ? @mozilla @chrome #webusb #gamepad #gamepadapi #python #javascript #wasm #webassembly #browser #webbluetooth #edgeapplication #edgecomputing" / X" (0 points, 0 comments).

#### ⚡ What Happened This Week

- 📰 **16 new articles/tutorials** published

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
- [@elgato-stream-deck/webhid](https://www.npmjs.com/package/@elgato-stream-deck/webhid) `v7.9.0` — An npm module for interfacing with the Elgato Stream Deck in the browser
- [shuttle-webhid](https://www.npmjs.com/package/shuttle-webhid) `v1.0.0` — An npm module for interfacing with the Contour Shuttle devices in Node.js
- [@point-of-sale/webhid-barcode-scanner](https://www.npmjs.com/package/@point-of-sale/webhid-barcode-scanner) `v1.2.2` — This is an library that allows you to use a Honeywell, Zebra or DataLogic (and perhaps other manufacturers) barcode scanners in HID POS mode using WebHID.

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5172464636133376?gate=5836123360722944) *(chromestatus.com)*
  > The \*\*WebHID API\*\* allows web applications to communicate directly with Human Interface Devices (HIDs)—such as custom mechanical keyboards, keypads, gaming mice, gamepads, and headset controls—over USB and Bluetooth beyo...
- [thechromebooks.com](https://thechromebooks.com/posts/chrome-158-arrives-webhid-lands-on-android-17-xslt-dies-for-good-and-why-chromeos-skipped-157) *(thechromebooks.com)*
  > Originally launched for desktop platforms in Chrome 89, \*\*Chrome 158 brings WebHID to Android\*\* (requiring Android 17 / API level 37+) Web tools that previously required a desktop OS—such as web-based mechanical keyboard...
- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-158-webhid-android) *(azeemhassni.com)*
  > Because the web-exposed API surface remains completely identical, existing web apps built for desktop browsers work on supported Android devices without code changes However, \*\*Android WebView is explicitly unsupported\*\*...
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-158-webhid-android) *(alexanderburgos.netlify.app)*
  > However, \*\*Android WebView is explicitly unsupported\*\* because it lacks a native device chooser UI and permission management controls \*\*Alexander Burgos – \*"Chrome 158: Bringing WebHID to Android Browsers"\*\*\*
- [chromeenterprise.google](https://chromeenterprise.google/intl/en_uk/policies/web-hid-allow-devices-with-hid-usages-for-urls) *(chromeenterprise.google)*
  > \*\*Chromium Dash & Chrome Enterprise Policy Updates\*\*
- [appspot.com](https://chromiumdash.appspot.com/commit/55081fee641974e9ea7496419a1738a7ac4bb468) *(chromiumdash.appspot.com)*
  > \*\*Chromium Dash & Chrome Enterprise Policy Updates\*\* \*\*Site Settings Integration:\*\* Chromium introduced native Site Settings support on Android (\`HID\_GUARD\` and \`HID\_CHOOSER\_DATA\`), allowing mobile users to view, manage,...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Prototype: WebHID on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17170.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5172464636133376?gate=5836123360722944&lt;/strong&gt; · Links to previous Intent discussions
- [Intent to Ship: WebHID (Human Interface Device)](https://groups.google.com/a/chromium.org/g/blink-dev/c/rL1csFYD1Ms/m/3qgPuZACCQAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Intent to Ship: WebHID (Human Interface Device) Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: W...
- [Intent to Prototype: WebHID on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/aEsVkIFFYPE/m/WXXEIgCZAwAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Intent to Prototype: WebHID on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: WebHI...
- [WebHID: Browser Support, API, Limitations](https://www.testmuai.com/learning-hub/webhid-browser-support) *(testmuai.com · 2026-04-30T12:00:00)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Chrome Platform Status - WebHID feature: &lt;strong&gt;chromestatus.com/feature/5172464636133376&lt;/strong&gt;
- [Intent to Implement: WebHID (Human Interface Device)](https://groups.google.com/a/chromium.org/g/blink-dev/c/OaDCpCaEe_4/m/eRqOcJ_eCgAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5172464636133376`)*
  > Intent to Implement: WebHID (Human Interface Device) Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Im...

#### 📚 Platform Documentation & References

- [WebHID API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API) *(developer.mozilla.org)*
- [GitHub - whatwg/hid: Web API for accessing Human Interface Devices (HID) · GitHub](https://github.com/whatwg/hid) *(github.com)*
- [GitHub - gregstoll/hid: Web API for accessing Human Interface Devices (HID) · GitHub](https://github.com/gregstoll/hid) *(github.com)*
- [GitHub - JinDX/hid: Web API for accessing Human Interface Devices (HID) · GitHub](https://github.com/JinDX/hid) *(github.com)*
- [GitHub - rob-pitkin/hid: Web API for accessing Human Interface Devices (HID) · GitHub](https://github.com/rob-pitkin/hid) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webhid` on [wpt.fyi](https://wpt.fyi/results?q=feature:webhid) (via webstatus.dev) — stable: Chrome 66.7% · Edge 66.7% · Firefox 16.7% · Safari 16.7%; experimental: Chrome 66.7% · Edge 66.7% · Firefox 16.7% · Safari 16.7%

#### 🌐 Web-features Group Context

*group-level data: web-features [`webhid`](https://webstatus.dev/features/webhid), shared with 5 other ChromeStatus features*

- **Chrome usage:** 0.000018% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/77))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/459))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (70 found across 12 planned queries, 49 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 10 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (2 found, 1 verified) · `Dev.to Community Blogs` (2 found, 0 verified) · `Hacker News Algolia` (6 found, 0 verified) · `Standards Positions` (3 found, 3 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (6 found, 4 verified) · `web-features mapping` *(group "webhid", shared with 5 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webhid": Chrome 66.7% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 12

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

- **Momentum:** **Quiet** (-60 points since 2026-11-09; footprint 285 points)
- **Consensus:** **Multi-Engine Consensus**
- **Developer Sentiment:** **Positive**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"position visibility anchor valid chrome 157"`, `"CSS position visibility anchor valid"`, `"css position visibility anchor valid webkit firefox"`
- **Analysis:** The \`position-visibility: anchor-valid\` property conditionally hides anchor-positioned elements (like tooltips or popovers) whenever their referenced default anchor element is missing or invalid in the DOM. Following spec clarifications by the W3C CSS Working Group that narrowed the check to the primary anchor and renamed the singular syntax from \`anchors-valid\` to \`anchor-valid\`, the feature reached stable ship status in Chrome 157. Cross-engine consensus is strong, providing the final foundational piece for robust declarative UI positioning.

**Key Recommendations & Takeaways:**
- Actionable Advice: Developers actively using CSS Anchor Positioning should update any legacy references from \`anchors-valid\` to \`anchor-valid\` and adopt it as standard progressive enhancement for tooltips and menus. Teams can safely layer \`position-visibility: anchor-valid\` using \`@supports (position-visibility: anchor-valid)\` feature queries for clean cross-browser fallback behavior.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Suggest positive...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

#### ⚡ What Happened This Week

- 📰 **4 new articles/tutorials** published

#### 🏛️ Browser Standards Positions

- **Mozilla:** [\`position-visibility: anchor-valid\`](https://github.com/mozilla/standards-positions/issues/1457) [closed] `venue: W3C`, `position: positive`, `topic: CSS`, `team: Layout`
  > *Latest discussion from @emilio: "Suggest positive...."*

#### 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136123851571200) *(chromestatus.com)*
  > The W3C CSS Working Group (CSSWG) subsequently resolved to refine the specification to clarify that \*\*only the primary/default anchor matters\*\* and renamed the value from \`anchors-valid\` to \*\*\`anchor-valid\`\*\* (alongside ...
- [nerdy.dev](https://nerdy.dev/anchored-auto-layout) *(nerdy.dev)*
  > \*\*Resource:\*\* Utility Libraries & Web Framework Blogs (e.g., \*Anchored Auto Layout\*) \*\*Key Details:\*\* Front-end tool authors and polyfill maintainers have begun integrating \`anchor-valid\` into attribute-driven UI abstrac...
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17558.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Fri, 25 Sep 2026 13:24:19 ...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)*
  > Chromium Sign in
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17566.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Mon, 28 Sep ...

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*C...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17558.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Fri, 25 Sep 2026 13:24:19 ...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17566.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Mon, 28 Sep ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17560.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Fri, 25 Sep 2026 14:53...

#### 📚 Platform Documentation & References

- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [\[css-anchor-position-1\] position-visibility: anchor-valid should only check the default anchor by tuankiet65 · Pull Request #81824 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/81824) *(github.com)*
- [Implement position-visibility: anchor-valid by chromium-wpt-export-bot · Pull Request #63048 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63048) *(github.com)*
- [Document position-visibility: anchors-valid · Issue #43120 · mdn/content · GitHub](https://github.com/mdn/content/issues/43120) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 95.1% · Edge 95.3% · Firefox 82.2% · Safari 92.3%; experimental: Chrome 97.4% · Edge 97.2% · Firefox 88.2% · Safari 92.9%

#### 🌐 Web-features Group Context

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (55 found across 11 planned queries, 24 verified) · `Google Search Grounding (gemini-3.8-flash)` (9 found, 3 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 0 verified) · `Dev.to Community Blogs` (1 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (1 found, 1 verified) · `Engine Bug Trackers` (0 found, 0 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (8 found, 0 verified) · `web-features mapping` *(group "anchor-positioning", shared with 8 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "anchor-positioning": Chrome 95.1% passing (stable))* · `Sources cited by the AI synthesis` (5 found, 3 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 0 · Standards Comments Read: 1

---

<a id="5091582546149376-webrtc-diagnostic-logging-api"></a>
### [WebRTC Diagnostic Logging API](https://chromestatus.com/feature/5091582546149376)

- **Milestone:** Chrome 156 (Enabled by default)
- **ChromeStatus:** [chromestatus.com/feature/5091582546149376](https://chromestatus.com/feature/5091582546149376) · [chromestatuslite.com/feature/5091582546149376](https://chromestatuslite.com/feature/5091582546149376)
- **Specification:** [https://w3c.github.io/webrtc-extensions/#diagnostic-logging](https://w3c.github.io/webrtc-extensions/#diagnostic-logging)
- **Chromium Bug:** [https://crbug.com/481412281](https://crbug.com/481412281)
- **Browser Signals:** Chrome: `Enabled by default` · Firefox: `No signal` · Safari: `No signal`
- **Baseline Interoperability:** [Baseline Widely Available](https://webstatus.dev/features/webrtc) (Chrome: `56`, Firefox: `22`, Safari: `11`) · *group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 67 other ChromeStatus features*

#### 📝 Overview

The Real-time Communication for the Web (\[WebRTC\](https://webrtc.org/)) Diagnostic Logging API allows authorized web applications to trigger the collection of WebRTC diagnostic data so that it can be used for local debugging. It also allows an application to share the WebRTC diagnostic data with the user agent vendor, subject to user authorization, with the purpose of providing information that can help fix bugs in or improve the user agent.  Admins can enable diagnostic logs with the enterprise policy \[WebRtcDiagnosticLogCollectionAllowedForOrigins\](https://chromeenterprise.google/policies/#WebRtcDiagnosticLogCollectionAllowedForOrigins).

> **Motivation:** WebRTC applications often encounter complex connectivity or media quality issues that are difficult to reproduce in local environments. To debug these issues in production, sometimes it is helpful for developers to have access to internal state and performance metrics. This also applies to issues in the user agent.  The WebRTC Web Diagnostic Loggin...

#### 💡 Ecosystem Intelligence & Analysis

- **Momentum:** **Quiet** (-60 points since 2026-11-09; footprint 270 points)
- **Consensus:** **Chromium-Led**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Google Search Grounding:** Enabled via Gemini
- **Search Queries:** `"WebKit WebRTC Diagnostic Logging API standards position"`, `"WebRTC Diagnostic Logging API"`, `"WebRTC Diagnostic Logging API Intent to Ship"`, `"Mozilla WebRTC Diagnostic Logging API standards position"`
- **Analysis:** The WebRTC Diagnostic Logging API allows authorized web applications to trigger internal user-agent diagnostic logging during live media sessions, helping enterprise administrators and browser vendors debug complex connection and media pipeline issues using opaque session UUIDs without exposing sensitive log contents to JavaScript runtime scripts. Shipped enabled by default in Chrome 156, the feature is heavily gated by enterprise policy management (\`WebRtcDiagnosticLogCollectionAllowedForOrigins\`). While W3C WebRTC Working Group representatives approved its inclusion in the WebRTC Extensions specification, cross-browser alignment remains asymmetrical as Firefox and Safari have not implemented the API.

**Key Recommendations & Takeaways:**
- Actionable Advice: Web development teams should treat the WebRTC Diagnostic Logging API strictly as a progressive enhancement for enterprise and internal organization deployments where browser policy management can be provisioned. Developers should guard calls behind feature detection on static \`RTCPeerConnection\` logging methods (\`startDiagnosticLogging\`, \`stopDiagnosticLogging\`, \`cancelDiagnosticLogging\`) and rely on \`RTCPeerConnection.getStats()\` for consumer-facing real-time telemetry.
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

- [WebRTC Diagnostic Logging API](https://wicg.github.io/webrtc-diagnostic-logging) *(wicg.github.io)*
  > The \*\*WebRTC Diagnostic Logging API\*\* provides a standardized programmatic interface for web applications to start, stop, and cancel the collection of browser-level diagnostic logs during WebRTC sessions The WebRTC Diagn...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/HeBQEx0dFaY/m/6jAcFPU1CAAJ) *(groups.google.com)*
  > WebRTC applications frequently encounter complex networking, hardware, or media quality issues in production environments that are difficult to reproduce locally The WebRTC Diagnostic Logging API allows authorized web ap...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/webrtc-diagnostic-logging-api/bug-report-companion) *(chrome-platform-showcase.com)*
  > Instead, starting a session returns a unique, opaque \*\*Session UUID\*\* \*\*Bug-Report Integration:\*\* Developers attach the generated session UUID to their application bug reports or telemetry
- [chromeenterprise.google](https://chromeenterprise.google/policies/web-rtc-event-log-collection-allowed) *(chromeenterprise.google)*
  > When shared with browser vendors or internal enterprise IT, the vendor/admin can correlate application reports with browser-level diagnostic traces
- [chromeenterprise.google](https://chromeenterprise.google/policies/web-rtc-diagnostic-log-collection-allowed-for-origins) *(chromeenterprise.google)*
  > \*\*Enterprise Control (\`WebRtcDiagnosticLogCollectionAllowedForOrigins\`):\*\* To prevent malicious or unauthorized logging, the API is gated behind enterprise policy management IT administrators explicitly list authorized o...
- [samsung.com](https://developer.samsung.com/browser/policy/web-rtc-diagnostic-log-collection-allowed-for-origins.html) *(developer.samsung.com)*
  > \*\*Key Takeaway:\*\* Administrators use \`WebRtcDiagnosticLogCollectionAllowedForOrigins\` to configure origin match patterns (e.g., \`https://\*.example.com\`)

#### 🔗 Inbound Citations & Reverse Links

- [\[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17731.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: WebRTC Diagnostic Logging API Chromestatus Wed, 14 Oct 2026 16:35:06 -...
- [\[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg17555.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebRTC Diagnostic Logging API Chromestatus Fri, 25 Sep 2026 08:29:54 -0700 Contact emails \[email...
- [\[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16832.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: WebRTC Diagnostic Logging API Chromestatus Tue, 23 Jun 2026 08:58:45 -0700 Contact e...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16867.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Thu, 25 Jun 202...
- [\[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API](http://www.mail-archive.com/blink-dev@chromium.org/msg16865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5091582546149376`)*
  > \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: WebRTC Diagnostic Logging API 'Guido Urdaneta' via blink-dev Wed, 24 Jun 202...

#### 📚 Platform Documentation & References

- [github.com](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1343) *(github.com)*
- [WebRTC Diagnostic Logging API · Issue #272 · WICG/proposals · GitHub](https://github.com/WICG/proposals/issues/272) *(github.com)*
- [Web Incubator CG · GitHub](https://github.com/wicg) *(github.com)*
- [WebRTC diagnostic logging · Issue #4531 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4531) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.5% · Firefox 84.6% · Safari 71.9%; experimental: Chrome 73.5% · Edge 73.1% · Firefox 88.8% · Safari 74.2%

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (59 found across 12 planned queries, 16 verified) · `Google Search Grounding (gemini-3.8-flash)` (8 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (5 found, 0 verified) · `Dev.to Community Blogs` (3 found, 0 verified) · `Hacker News Algolia` (0 found, 0 verified) · `Standards Positions` (2 found, 2 verified) · `Engine Bug Trackers` (1 found, 0 verified) · `Baseline (baseline.dev)` *(widely)* · `NPM Registry` (5 found, 0 verified) · `web-features mapping` *(group "webrtc", shared with 67 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "webrtc": Chrome 71.2% passing (stable))* · `Sources cited by the AI synthesis` (6 found, 5 verified)
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 5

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

- **Momentum:** **Quiet** (-87 points since 2026-11-09; footprint 1793 points)
- **Consensus:** **Partial Multi-Engine Interest**
- **Developer Sentiment:** **Cautiously Optimistic**
- **Analysis:** HTML-in-canvas has launched by default in Chrome 157, introducing native primitives to draw live, accessible DOM subtrees directly into 2D, WebGL, and WebGPU rendering contexts. While creative tools and 3D web developers welcome the ability to maintain spatial UI with full screen-reader and text-selection support, engine consensus remains divided. Chromium is currently the sole shipping engine, while Safari has signaled support and Firefox engineers harbor architectural concerns.

**Key Recommendations & Takeaways:**
- Actionable Advice: Development teams should use HTML-in-canvas exclusively as a progressive enhancement to enrich existing canvas-based interfaces via feature detection. Robust fallback rendering must be maintained for non-Chromium browsers until cross-browser interoperability improves.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @gsiener: "Adding a use case in support of marking this \`position: support\`.  We build a collaborative, infinite-canvas web app where users place interactive car..."
- Standards Activity (Mozilla): Latest discussion from @nical: "Another concern was brought up recently in a discussion with web-standards folks at mozilla:  HTML-in-canvas is violating the principle that JS should..."
- Community package available: \[@underglass/html-in-canvas-polyfill\](https://www.npmjs.com/package/@underglass/html-in-canvas-polyfill) (v0.5.0) for progressive enhancement.
- Verified community discussion on Hacker News: "HTML-in-Canvas" (222 points, 116 comments).

#### ⚡ What Happened This Week

- 💬 **1 new community discussions** found
- 📰 **4 new articles/tutorials** published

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
- [@underglass/html-in-canvas-polyfill](https://www.npmjs.com/package/@underglass/html-in-canvas-polyfill) `v0.5.0` *(Verified Polyfill)* — Polyfill for the WICG HTML-in-Canvas proposal (drawElementImage, paint events, ElementImage).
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
- [HTML-in-canvas \[500967896\] - Chromium](https://issues.chromium.org/issues/500967896) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: HTML-in-canvas](http://www.mail-archive.com/blink-dev@chromium.org/msg17605.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > \[blink-dev\] Re: Intent to Ship: HTML-in-canvas Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: HTML-in-canvas Alex Russell Wed, 30 Sep 2026 08:28:48 -0700 I regret that I have but one LGTM to give. ...
- [Re: \[blink-dev\] Re: Intent to Ship: HTML-in-canvas](http://www.mail-archive.com/blink-dev@chromium.org/msg17607.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > Re: \[blink-dev\] Re: Intent to Ship: HTML-in-canvas Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: HTML-in-canvas Rick Byers Wed, 30 Sep 2026 08:30:31 -0700 LGTM2 - excited to see this ship! On ...
- [\[blink-dev\] Re: Ready for Developer Testing: HTML in Canvas: drawElement](https://www.mail-archive.com/blink-dev@chromium.org/msg14618.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5172548013916160`)*
  > False Estimated milestones DevTrial on desktop 138 DevTrial on Android 138 Link to entry on the Chrome Platform Status &lt;strong&gt;https://chromestatus.com/feature/5172548013916160&lt;/strong&gt; Links to previous…

#### 📚 Platform Documentation & References

- [design-reviews#1204: Incubation: \[HTML\] html-in-canvas](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1204) *(tag-github-bot.w3.org)*
- [Design system: research spike on HTML-in-Canvas for the fleet · Issue #1721 · ferraroroberto/fleet-config · GitHub](https://github.com/ferraroroberto/fleet-config/issues/1721) *(github.com)*
- [html-in-canvas/README.md at main · WICG/html-in-canvas · GitHub](https://github.com/WICG/html-in-canvas/blob/main/README.md) *(github.com)*
- [HTML-in-Canvas · Issue #10650 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/10650) *(github.com)*
- [html-in-canvas/Examples/text-input.html at main · WICG/html-in-canvas · GitHub](https://github.com/WICG/html-in-canvas/blob/main/Examples/text-input.html) *(github.com)*

#### 🧪 Web Platform Tests (WPT)

- Share of tests passing in the web-features group `canvas-html` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-html) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%

#### 🌐 Web-features Group Context

*group-level data: web-features [`canvas-html`](https://webstatus.dev/features/canvas-html)*

- **Chrome usage:** 0.000001% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/445))

#### 🔍 Investigation Audit Trail

- **Searches Run:** `Brave Search` (60 found across 12 planned queries, 47 verified) · `Google Search Grounding (gemini-3.8-flash)` (10 found, 8 verified) · `Twitter / X API v2` *(HTTP 402)* · `Tweets found by web search` (8 found, 8 verified) · `Dev.to Community Blogs` (1 found, 1 verified) · `Hacker News Algolia` (8 found, 8 verified) · `Standards Positions` (5 found, 4 verified) · `Engine Bug Trackers` (6 found, 4 verified) · `Baseline (baseline.dev)` *(limited)* · `NPM Registry` (5 found, 5 verified) · `web-features mapping` *(group "canvas-html", shared with 0 other ChromeStatus feature(s))* · `Web Platform Tests (wpt.fyi)` *(group "canvas-html": Chrome 100% passing (stable))*
- **Content Inspected:** Spec: ✔ · Explainers: 1 · Standards Comments Read: 17

---

