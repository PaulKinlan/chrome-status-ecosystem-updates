# RTP Header Extension Encryption

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Allows using SRTP encryption to cover RTP header extensions and contributing source (CSRC) identifiers.

### Motivation

This provides an implementation of RFC 9335 which extends the encryption used by WebRTC to some fields that were so far transmitted in plain over the network.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 320 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** RTP Header Extension Encryption (Cryptex / RFC 9335) extends SRTP encryption to protect sensitive WebRTC packet metadata—such as audio levels and CSRC identifiers—via the \`RTCConfiguration.rtpHeaderEncryptionPolicy\` API surface. Chromium has enabled the feature by default starting in Chrome 160, while Mozilla and WebKit Working Group representatives have participated in refining the spec despite their formal browser positions remaining open. The real-time communications ecosystem views this as an essential security milestone to eliminate traffic analysis and metadata leaks over public networks.

### Recommendations
- Actionable Advice: Developers should feature-detect \`rtpHeaderEncryptionPolicy\` in \`RTCConfiguration\` and set it to \`"negotiate"\` (or rely on the default) to enable encrypted RTP headers whenever supported without breaking uncapable endpoints. Media server engineers should update signaling logic and media parsers to support RFC 9335 \`a=cryptex\` SDP attributes.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fippo: "now with changes from https://github.com/w3c/webrtc-extensions/pull/256..."
- Standards Activity (Mozilla): Latest discussion from @fippo: "bump. We had changes merged in https://github.com/w3c/webrtc-extensions/pull/256  I would recommend you wait though and \*maybe\* you can ship without \`..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebRTC: RTP Header Extension Encryption](https://github.com/WebKit/standards-positions/issues/671) [open]
- **Mozilla:** [WebRTC: RTP Header Extension Encryption](https://github.com/mozilla/standards-positions/issues/1413) [open]

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 66 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.2% · Firefox 84.6% · Safari 71.5%; experimental: Chrome 73.5% · Edge 73.5% · Firefox 88.8% · Safari 74.2%

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5177732519559168?gate=6146552587485184) *(chromestatus.com)*
  > \*\*RTP Header Extension Encryption\*\* (often referred to in the WebRTC ecosystem as \*\*Cryptex\*\*, standardizing \[RFC 9335\](https://www.rfc-editor.org/info/rfc9335)) is an enhancement to WebRTC security This feature extends SRTP encryption to cover these...
- [cryptex: encrypting RTP header extensions, RFC 9335](https://bloggeek.me/webrtcglossary/cryptex) *(bloggeek.me)*
  > \*\*RTP Header Extension Encryption\*\* (often referred to in the WebRTC ecosystem as \*\*Cryptex\*\*, standardizing \[RFC 9335\](https://www.rfc-editor.org/info/rfc9335)) is an enhancement to WebRTC security While traditional Secure Real-time Transport Protoc...
- [rfc-editor.org](https://www.rfc-editor.org/info/rfc9335) *(rfc-editor.org)*
  > While traditional Secure Real-time Transport Protocol (SRTP) encrypts media payloads, key metadata—such as RTP header extensions (e.g., audio levels, playout delay, video orientation) and Contributing Source (CSRC) identifiers—was historically transm...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/CADxkKiJELCpbqjibB2ovBfrZ6nfgXrBRXm9F2JRcJ3qF3sd88w%40mail.gmail.com) *(groups.google.com)*
  > \*\*Overview\*\*: The Chromium team posted an official Intent to Ship for RTP Header Extension Encryption across desktop, Android, and Webview platforms Exposes an API control surface via \`RTCConfiguration.rtpHeaderEncryptionPolicy\`, accepting policies s...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/rtp-header-extension-encryption) *(chrome-platform-showcase.com)*
  > Exposes an API control surface via \`RTCConfiguration.rtpHeaderEncryptionPolicy\`, accepting policies such as \`"negotiate"\`, \`"require"\`, or \`"disable"\` Signals support over SDP using the \`a=cryptex\` attribute
- [korea.ac.kr](https://pure.korea.ac.kr/en/publications/fingerprinting-rtc-applications-via-rtp-header-extensions) *(pure.korea.ac.kr)*
  > Without Cryptex, network eavesdroppers or middleboxes can monitor plaintext header extensions to perform traffic analysis—such as identifying when a user is speaking (via \`ssrc-audio-level\`) or fingerprinting the client device type
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18044.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Daniel Bratell Wed, 18 Nov 2026 08:43:56 -0800 Possibly a stupid question: Why do we...
- [\[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18013.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Thu, 12 Nov 2026 09:28:40 -0800 \*Contact emails\* \[email&#160;...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18048.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Wed, 18 Nov 2026 10:03:39 -0800 Hi Daniel, Am Mi., 18...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon, Nov 23, 2026 at 8:01 AM 'Phil...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18063.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Sun, 22 Nov 2026 23:01:31 -0800 Hi Philip, Am Mi., 18...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18052.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Wed, 18 Nov 2026 13:30:08 -0800 Hi Philipp, It sounds like you kno...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18033.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Tue, 17 Nov 2026 00:21:35 -0800 Hi Philipp, The default in https:/...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18036.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Tue, 17 Nov 2026 11:33:19 -0800 hey Philip, Am Di., 1...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18078.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; cheers &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Philipp .../#rtp-header-extension-encryption &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Allows using SRTP encryption to cover...
- [RFC 9335 - Completely Encrypting RTP Header Extensions and Contributing Sources](https://datatracker.ietf.org/doc/html/rfc9335) *(datatracker.ietf.org)*
  > While the Secure Real-time Transport Protocol (SRTP) provides confidentiality for the contents of a media packet, a significant amount of metadata is left unprotected, including RTP header extensions and contributing sources (CSRCs). However, this da...
- [hjp: doc: RFC 9335: Completely Encrypting RTP Header Extensions and Contributing Sources](https://www.hjp.at/doc/rfc/rfc9335.html) *(hjp.at)*
  > While the Secure Real-time Transport Protocol (SRTP) provides confidentiality for the contents of a media packet, a significant amount of metadata is left unprotected, including RTP header extensions and contributing sources (CSRCs). However, this da...
- [RFC 9335 Completely Encrypting RTP Header Extensions and Contributing Sources](https://www.rfc-editor.org/rfc/rfc9335.pdf) *(rfc-editor.org)*
  > A.1.4. RTP Packet with Two-Byte Header Extension and CSRC Fields
- [WebRTC DTLS and SRTP: Handshake, Fingerprint, E2EE](https://www.forasoft.com/learn/video-streaming/articles-streaming/webrtc-security-dtls-srtp) *(forasoft.com · 2026-10-22T00:00:00)*
  > What is hidden is the content of ... extension tells an observer who is speaking and when. RFC 9335 (cryptex, January 2023) &lt;strong&gt;encrypts header extensions and CSRC lists along with the payload&lt;/strong&gt;....
- [RFC 9335: Completely Encrypting RTP Header Extensions and Contributing Sources \| Guide books](https://dl.acm.org/doi/book/10.17487/RFC9335) *(dl.acm.org · 2023-01-01T00:00:00)*
  > While the Secure Real-time Transport Protocol (SRTP) provides confidentiality for the contents of a media packet, a significant amount of metadata is left unprotected, including RTP header extensions and contributing sources (CSRCs). However, this da...
- [draft-ietf-avtcore-cryptex-08 - Completely Encrypting RTP Header Extensions and Contributing Sources](https://datatracker.ietf.org/doc/draft-ietf-avtcore-cryptex/08) *(datatracker.ietf.org)*
  > While the Secure Real-time Transport Protocol (SRTP) provides confidentiality for the contents of a media packet, a significant amount of metadata is left unprotected, including RTP header extensions and contributing sources (CSRCs). However, this da...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18044.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Daniel Bratell Wed, 18 Nov 2026 08:43:56 -0800 Possibly a stupid question:...
- [\[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18013.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Thu, 12 Nov 2026 09:28:40 -0800 \*Contact emails\* \[e...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18048.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Wed, 18 Nov 2026 10:03:39 -0800 Hi Daniel, ...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon, Nov 23, 2026 at 8:0...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18063.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Sun, 22 Nov 2026 23:01:31 -0800 Hi Philip, ...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18052.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Wed, 18 Nov 2026 13:30:08 -0800 Hi Philipp, It sounds li...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18033.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Tue, 17 Nov 2026 00:21:35 -0800 Hi Philipp, The default ...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18036.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Tue, 17 Nov 2026 11:33:19 -0800 hey Philip,...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18078.html) *(mail-archive.com)* *(Cites: `https://github.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md`)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; cheers &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Philipp .../#rtp-header-extension-encryption &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Allows using SRTP encryptio...

## 📚 Platform Documentation & Specifications

- [RTP Header Extension Encryption · Issue #47 · w3c/webrtc-extensions · GitHub](https://github.com/w3c/webrtc-extensions/issues/47) *(github.com)*
- [\[webrtc-extensions\] RTP Header Extension Encryption (#47) from Bernard Aboba via GitHub on 2020-07-30 (public-webrtc@w3.org from July 2020)](https://lists.w3.org/Archives/Public/public-webrtc/2020Jul/0052.html) *(lists.w3.org)*
- [WebRTC: RTP Header Extension Encryption · Issue #1413 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1413) *(github.com)*
- [Added support for Cryptex (RFC 9335) by sirzooro · Pull Request #3357 · pion/webrtc · GitHub](https://github.com/pion/webrtc/pull/3357) *(github.com)*
- [Arbitrary RTP Header Extensions · Issue #12 · w3c/webrtc-rtptransport · GitHub](https://github.com/w3c/webrtc-rtptransport/issues/12) *(github.com)*
- [WebRTC: RTP Header Extension Encryption · Issue #671 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/671) *(github.com)*
- [WebRTC Virtual interim – 15 September 2020](https://www.w3.org/2020/09/15-webrtc-minutes.html) *(w3.org)*
- [IRC log of webrtc on 2020-09-15](https://www.w3.org/2020/09/15-webrtc-irc) *(w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 11 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5177732519559168" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webrtc-extensions" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"RTP Header Extension Encryption" API` — *Core feature API query* (8 returned)
  - `"RTP Header Extension Encryption" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"RTP Header Extension Encryption" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"RTP Header Extension Encryption" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"RTP Header Extension Encryption" OR "RFC 9335" WebRTC tutorial guide` — *Discovers developer tutorials, practical guides, and blog posts explaining RFC 9335 and WebRTC RTP header extension encryption.* (8 returned)
  - `"RTP Header Extension Encryption" OR "RFC 9335" RTCRtpSender OR RTCRtpReceiver WebIDL code` — *Finds code samples, WebIDL definitions, and API syntax usage for RTP header extension encryption in WebRTC.* (8 returned)
  - `"RTP Header Extension Encryption" chromestatus OR "intent to ship" OR "intent to prototype"` — *Tracks browser vendor implementation status, Intent to Ship posts, and web platform adoption.* (8 returned)
  - `"RTP Header Extension Encryption" OR "RFC 9335" site:github.com OR site:w3.org discussion OR issue` — *Searches for standards committee discussions, spec issues, and developer feedback on GitHub and W3C forums.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 66 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 71.2% passing (stable)*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5177732519559168)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5177732519559168)
- [Specification](https://w3c.github.io/webrtc-extensions/#rtp-header-extension-encryption)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/455813732)
