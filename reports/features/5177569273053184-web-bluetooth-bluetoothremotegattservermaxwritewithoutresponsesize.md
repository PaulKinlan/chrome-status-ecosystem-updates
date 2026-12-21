# Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Adds BluetoothRemoteGATTServer.maxWriteWithoutResponseSize, which reports the largest payload that writeValueWithoutResponse() can send in one ATT packet. A maxwritewithoutresponsesizechanged event notifies applications when Chrome observes the value change, allowing applications to size chunks without assuming a 20-byte limit.   it depends on: https://chromestatus.com/feature/5138797158334464 and will be shipped together.  implementation: https://chromium-review.googlesource.com/c/chromium/src/+/7879985  Bug: 40265040, 40686244, 40163619

### Motivation

Web Bluetooth applications currently cannot determine the largest payload accepted by writeValueWithoutResponse() for an active GATT connection. They must hard-code the 20-byte default, use platform-specific heuristics, or probe with writes and handle platform-dependent failures or truncation. Exposing the usable payload size allows applications to chunk transfers correctly and use larger ATT MTUs for substantially better throughput.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-30; footprint 360 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Shipping enabled by default in Chromium browsers including Chrome 160 and Microsoft Edge 160, BluetoothRemoteGATTServer.maxWriteWithoutResponseSize resolves the historic BLE '20-byte wall' by directly exposing the negotiated ATT payload capacity for unacknowledged writes. IoT and web-hardware developers strongly favor the feature for unlocking high-throughput data transfer without fragile platform heuristics. However, overall web engine consensus remains deeply fractured because Safari and Firefox maintain standing objections to the broader Web Bluetooth specification.

### Recommendations
- Actionable Advice: Teams targeting Web Bluetooth in production should implement progressive enhancement, querying maxWriteWithoutResponseSize when present and listening to maxwritewithoutresponsesizechanged while keeping a safe 20-byte chunking fallback for older environments. Because Web Bluetooth remains unavailable in Firefox and Safari, this optimization should be paired with user messaging or alternative native bridges for non-Chromium users.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](https://github.com/mozilla/standards-positions/issues/1473) [open]

## Web-features Group

*group-level data: web-features [`web-bluetooth`](https://webstatus.dev/features/web-bluetooth), shared with 12 other ChromeStatus features*

- Share of tests passing in the web-features group `web-bluetooth` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-bluetooth) (via webstatus.dev) — stable: Chrome 0.6% · Edge 3.2% · Firefox 0.6% · Safari 0.6%; experimental: Chrome 100% · Edge 4.5% · Firefox 0.6% · Safari 0.6%
- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/105))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/95))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img464-dot-cr-status.appspot.com) *(img464-dot-cr-status.appspot.com)*
  > Recent developer publications, platform release notes, and author blogs highlight the release and implementation of \*\*\`BluetoothRemoteGATTServer.maxWriteWithoutResponseSize\`\*\* (shipping enabled by default in \*\*Chrome 160\*\* and \*\*Microsoft Edge 160\*\*)
- [microsoft.com](https://learn.microsoft.com/pt-br/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Recent developer publications, platform release notes, and author blogs highlight the release and implementation of \*\*\`BluetoothRemoteGATTServer.maxWriteWithoutResponseSize\`\*\* (shipping enabled by default in \*\*Chrome 160\*\* and \*\*Microsoft Edge 160\*\*)...
- [Web Bluetooth: How Large Can a Write Be? - Helmut Januschka](https://www.januschka.com/chromium-webbluetooth-mtu.html) *(januschka.com)*
  > \*\*The Problem ("The 20-Byte Wall"):\*\* In Bluetooth Low Energy (BLE), the default ATT Maximum Transmission Unit (MTU) is 23 bytes, leaving only 20 bytes for payload after subtracting the 3-byte ATT header Although modern devices negotiate significantl...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/ssx-gmg5l3c/m/IxPDhdrIDwAJ) *(groups.google.com)*
  > Developers were forced to defensively hardcode 20-byte chunks, use unreliable platform heuristics, or risk silent truncation and unhandled GATT errors (notably on Windows) \*\*Cross-Platform Challenges:\*\* Unpacks how different operating systems (CoreBl...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QM8hDCKgjN0/m/aWFV3Ud2CQAJ) *(groups.google.com)*
  > \*\*\`maxwritewithoutresponsesizechanged\` event\*\*: Dispatched on \`BluetoothRemoteGATTServer\` (which was updated to inherit from \`EventTarget\`) whenever the underlying OS signals an MTU renegotiation or update \*\*Source:\*\* W3C / Web Bluetooth Community Gr...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*Source:\*\* \*web.dev — "New to the web platform"\* and \*Chrome 160 Release Notes / Chrome Platform Status\* Listed as a key addition to the Web Bluetooth suite in Chrome 160
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Source:\*\* \*web.dev — "New to the web platform"\* and \*Chrome 160 Release Notes / Chrome Platform Status\* Listed as a key addition to the Web Bluetooth suite in Chrome 160
- [microsoft.com](https://learn.microsoft.com/es-es/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Documents the addition of \`maxWriteWithoutResponseSize\` on the \`BluetoothRemoteGATTServer\` interface alongside its companion event \`maxwritewithoutresponsesizechanged\` Instructs developers targeting Edge to replace hardcoded 20-byte slicing loops wit...
- [chromestatus.com](https://chromestatus.com/feature/5138797158334464) *(chromestatus.com)*
  > \*\*Two-Part Delivery:\*\* Explains that shipping required an architectural prerequisite: making \`BluetoothRemoteGATTServer\` an instance of \`EventTarget\` so it could natively listen for \`maxwritewithoutresponsesizechanged\`
- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Helmut J...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17805.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Helmut Januschka T...
- [\[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17579.html) *(mail-archive.com)*
  > Other signals: The WebBluetoothCG specification change is approved in &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; but has not yet
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17959.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Philip Jäg...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17914.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Helmut Jan...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17820.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Chris Harr...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg18017.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Helmut Jan...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17823.html) *(mail-archive.com)*
  > Developers can use the Console, ... for &gt;&gt; maxwritewithoutresponsesizechanged. No dedicated DevTools panel or protocol &gt;&gt; support is required.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > A maxwritewithoutresponsesizechanged event notifies applications when Chrome observes the value change, allowing applications to size chunks without assuming a 20-byte limit.
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17841.html) *(mail-archive.com)*
  > &lt;strong&gt;Adds BluetoothRemoteGATTServer.maxWriteWithoutResponseSize&lt;/strong&gt;, which · Filed: https://github.com/mozilla/standards-positions/issues/1473 will update feature entry as soon theres a response.
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17935.html) *(mail-archive.com)*
  > https://pr-&lt;strong&gt;preview&lt;/strong&gt;.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-&lt;strong&gt;bluetoothremotegattserver-maxwritewithoutresponsesize&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17314.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSiz...
- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or win...
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com · 2026-10-09T21:14:08)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17603.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177569273053184`)*
  > this is a &quot;formal&quot; feature, its a formal necessity for proceeding with · &lt;strong&gt;https://chromestatus.com/feature/5177569273053184&lt;/strong&gt;
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > …spec conventions wrong anywhere. Thanks! See &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; -- Sent via github-notify-ml as configured in…
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Helmut Januschka via GitHub on 2026-06-19 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0014.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > LMKWYT -- GitHub Notification of comment by hjanuschka Please view or discuss this issue at &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672#issuecomment-4752178135&lt;/strong&gt; using your…
- [\[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17805.html) *(mail-archive.com)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Helmut J...
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from David Lechner via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0016.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > …by dlech Please view or discuss this issue at &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672#issuecomment-4774375101&lt;/strong&gt; using your GitHub account -- Sent via github-notify-ml as…
- [\[blink-dev\] Intent to Ship: Web Bluetooth: Make BluetoothRemoteGATTServer an EventTarget](http://www.mail-archive.com/blink-dev@chromium.org/msg17579.html) *(mail-archive.com)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > Other signals: The WebBluetoothCG specification change is approved in &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672&lt;/strong&gt; but has not yet
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.maxWriteWithoutResponseSize (#672) from Helmut Januschka via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0017.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > …Please view or discuss this issue at &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672#issuecomment-4774448561&lt;/strong&gt; using your GitHub account -- Sent via github-notify-ml as…
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Reilly Grant via GitHub on 2026-06-22 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0015.html) *(lists.w3.org)* *(Cites: `https://github.com/WebBluetoothCG/web-bluetooth/pull/672`)*
  > -- GitHub Notification of comment by reillyeon Please view or discuss this issue at &lt;strong&gt;https://github.com/WebBluetoothCG/web-bluetooth/pull/672#issuecomment-4774154268&lt;/strong&gt; using your GitHub…
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17959.html) *(mail-archive.com)* *(Cites: `https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize ...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17914.html) *(mail-archive.com)* *(Cites: `https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize ...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg17820.html) *(mail-archive.com)* *(Cites: `https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize ...
- [Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize](http://www.mail-archive.com/blink-dev@chromium.org/msg18017.html) *(mail-archive.com)* *(Cites: `https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize`)*
  > Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize ...

## 📚 Platform Documentation & Specifications

- [Document Web Bluetooth maximum write-without-response size by hjanuschka · Pull Request #46081 · mdn/content · GitHub](https://github.com/mdn/content/pull/46081) *(github.com)*
- [Web Bluetooth: maxWriteWithoutResponseSize · Issue #1810 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1810) *(github.com)*
- [\[web-bluetooth\] Pull Request: Add BluetoothRemoteGATTCharacteristic.getMTU() from Helmut Januschka via GitHub on 2026-06-18 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0012.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Helmut Januschka via GitHub on 2026-06-19 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0014.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from David Lechner via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0016.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.maxWriteWithoutResponseSize (#672) from Helmut Januschka via GitHub on 2026-06-23 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0017.html) *(lists.w3.org)*
- [Re: \[web-bluetooth\] Add BluetoothRemoteGATTCharacteristic.getMTU() (#672) from Reilly Grant via GitHub on 2026-06-22 (public-web-bluetooth-log@w3.org from June 2026)](https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Jun/0015.html) *(lists.w3.org)*
- [Add BluetoothRemoteGATTServer.maxWriteWithoutResponseSize by hjanuschka · Pull Request #672 · whatwg/bluetooth · GitHub](https://github.com/whatwg/bluetooth/pull/672) *(github.com)*
- [Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize · Issue #1473 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1473) *(github.com)*
- [Fix Chromium issue 40686244: expose the negotiated MTU to Web Bluetooth via maxWriteWithoutResponseSize · Issue #165 · Supporters-Of-Chromium-Based-Browsers/Bug-Bounty-Program](https://github.com/Supporters-Of-Chromium-Based-Browsers/Bug-Bounty-Program/issues/165) *(github.com)*
- [feat(bindings): link a browser to a phone or a board over Web Bluetooth by bahdotsh · Pull Request #637 · Offline-Protocol/offline-protocol-sdk · GitHub](https://github.com/Offline-Protocol/offline-protocol-sdk/pull/637) *(github.com)*
- [\[testdriver\] Add test\_driver.bidi.bluetooth.simulate\_gatt\_mtu\_change by hjanuschka · Pull Request #64568 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64568) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 37 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/5177569273053184" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/WebBluetoothCG/web-bluetooth/pull/672" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html" -site:pr-preview.s3.amazonaws.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize" API` — *Core feature API query* (8 returned)
  - `"Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"bluetoothremotegattserver.maxwritewithoutresponsesize" OR "chromestatus.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Web Bluetooth: BluetoothRemoteGATTServer.maxWriteWithoutResponseSize" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"maxWriteWithoutResponseSize" "writeValueWithoutResponse" (javascript OR github)` — *Finds code samples and repositories utilizing maxWriteWithoutResponseSize alongside writeValueWithoutResponse for chunked data transfers.* (8 returned)
  - `"Web Bluetooth" ("maxWriteWithoutResponseSize" OR "maxwritewithoutresponsesizechanged") (MTU OR throughput)` — *Discovers articles and developer guides detailing how to optimize Web Bluetooth throughput beyond the default 20-byte limit.* (8 returned)
  - `"BluetoothRemoteGATTServer" "maxWriteWithoutResponseSize" ("intent to ship" OR chromestatus OR "Chrome")` — *Identifies Chromium announcements, intent-to-ship signals, and platform release notes tracking browser implementation.* (8 returned)
  - `site:github.com ("WebBluetoothCG/web-bluetooth" OR "web-bluetooth") "maxWriteWithoutResponseSize"` — *Surfaces standards discussions, spec feedback, and issues within the W3C Web Bluetooth Community Group repository.* (7 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "web-bluetooth", shared with 12 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "web-bluetooth": Chrome 0.6% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5177569273053184)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5177569273053184)
- [Specification](https://pr-preview.s3.amazonaws.com/hjanuschka/web-bluetooth/pull/672.html#dom-bluetoothremotegattserver-maxwritewithoutresponsesize)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40265040)
