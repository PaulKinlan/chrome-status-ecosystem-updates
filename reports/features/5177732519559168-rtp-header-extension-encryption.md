# RTP Header Extension Encryption

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Allows using SRTP encryption to cover RTP header extensions and contributing source (CSRC) identifiers.

### Motivation

This provides an implementation of RFC 9335 which extends the encryption used by WebRTC to some fields that were so far transmitted in plain over the network.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 370 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** RTP Header Extension Encryption (Cryptex) implements RFC 9335 to extend SRTP coverage over sensitive packet metadata, such as audio energy levels and contributing source (CSRC) identifiers. Chromium leads browser adoption by enabling the feature by default in Chrome 160 via the \`RTCRtpHeaderEncryptionPolicy\` API, while WebKit and Gecko hold open tracking positions without native implementations yet. Real-time communication developers strongly welcome the feature for closing a long-standing WebRTC metadata privacy gap.

### Recommendations
- Actionable Advice: Teams building WebRTC applications can rely on the default negotiated fallback (\`negotiate\`) without breaking legacy clients, but should verify that Selective Forwarding Units (SFUs) and media servers correctly support RFC 9335 SDP attributes. Developers needing strict privacy compliance should test \`RTCRtpHeaderEncryptionPolicy\` behind runtime flags before setting policy requirements in production.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fippo: "now with changes from https://github.com/w3c/webrtc-extensions/pull/256..."
- Standards Activity (Mozilla): Latest discussion from @fippo: "bump. We had changes merged in https://github.com/w3c/webrtc-extensions/pull/256  I would recommend you wait though and \*maybe\* you can ship without \`..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebRTC: RTP Header Extension Encryption](https://github.com/WebKit/standards-positions/issues/671) [open]
- **Mozilla:** [WebRTC: RTP Header Extension Encryption](https://github.com/mozilla/standards-positions/issues/1413) [open]

## Web-features Group

*group-level data: web-features [`webrtc`](https://webstatus.dev/features/webrtc), shared with 67 other ChromeStatus features*

- Share of tests passing in the web-features group `webrtc` on [wpt.fyi](https://wpt.fyi/results?q=feature:webrtc) (via webstatus.dev) — stable: Chrome 71.2% · Edge 71.5% · Firefox 84.6% · Safari 71.9%; experimental: Chrome 73.5% · Edge 73.1% · Firefox 88.8% · Safari 74.2%

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5177732519559168?gate=6146552587485184) *(chromestatus.com)*
  > \*\*RTP Header Extension Encryption (Cryptex)\*\* allows WebRTC connections to use SRTP encryption to protect RTP header extensions and contributing source (CSRC) identifiers \*\*Source:\*\* \*Chrome Platform Status / Blink Dev Group\*
- [rfc-editor.org](https://www.rfc-editor.org/info/rfc9335) *(rfc-editor.org)*
  > \*\*RTP Header Extension Encryption (Cryptex)\*\* allows WebRTC connections to use SRTP encryption to protect RTP header extensions and contributing source (CSRC) identifiers While standard WebRTC encrypts media payloads using SRTP, metadata in the packe...
- [cryptex: encrypting RTP header extensions, RFC 9335](https://bloggeek.me/webrtcglossary/cryptex) *(bloggeek.me)*
  > While standard WebRTC encrypts media payloads using SRTP, metadata in the packet header—such as audio energy levels, client orientation, frame markings, and CSRC lists—was historically transmitted in plain text Cryptex addresses this privacy gap by e...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/rtp-header-extension-encryption/sdp-cryptex-inspector) *(chrome-platform-showcase.com)*
  > Cryptex addresses this privacy gap by extending SRTP encryption over header extensions and CSRC identifiers using a single SDP attribute (\`a=cryptex\`) \*\*Details:\*\* Chromium implemented the feature under the \`RtcRtpHeaderEncryptionPolicy\` Blink runtim...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/M_iA9IWYWS8) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status / Blink Dev Group\* \*\*Key Takeaway:\*\* Chrome announced its \*\*Intent to Ship\*\* for RTP Header Extension Encryption (targeted for Chrome 160 across Desktop, Android, iOS, and WebView)
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon, Nov 23, 2026 at 8:01 AM 'Phil...
- [\[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18013.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Thu, 12 Nov 2026 09:28:40 -0800 \*Contact emails\* \[email&#160;...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18033.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Tue, 17 Nov 2026 00:21:35 -0800 Hi Philipp, The default in https:/...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18063.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Sun, 22 Nov 2026 23:01:31 -0800 Hi Philip, Am Mi., 18...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18048.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Wed, 18 Nov 2026 10:03:39 -0800 Hi Daniel, Am Mi., 18...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18052.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Wed, 18 Nov 2026 13:30:08 -0800 Hi Philipp, It sounds like you kno...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18036.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Tue, 17 Nov 2026 11:33:19 -0800 hey Philip, Am Di., 1...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18044.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Daniel Bratell Wed, 18 Nov 2026 08:43:56 -0800 Possibly a stupid question: Why do we...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18078.html) *(mail-archive.com)*
  > https://&lt;strong&gt;github&lt;/strong&gt;.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18089.html) *(mail-archive.com)*
  > &lt;strong&gt;Allows using SRTP encryption to cover RTP header extensions&lt;/strong&gt; and · contributing source (CSRC) identifiers.
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18098.html) *(mail-archive.com)*
  > &lt;strong&gt;Allows using SRTP encryption to cover RTP header extensions&lt;/strong&gt; and · contributing source (CSRC) identifiers.
- [WebRTC Extensions - GitHub Pages](https://guidou.github.io/webrtc-extensions) *(guidou.github.io · 2024-05-21T00:00:00)*
  > {{RTCRtpTransceiver/rtpHeaderEncryptionNegotiated}} defines whether the transceiver is sending enrypted &lt;strong&gt;RTP header extensions&lt;/strong&gt; as defined in \[\[RFC9335\]\].
- [WebRTC DTLS and SRTP: Handshake, Fingerprint, E2EE](https://www.forasoft.com/learn/video-streaming/articles-streaming/webrtc-security-dtls-srtp) *(forasoft.com · 2026-10-22T00:00:00)*
  > &lt;strong&gt;RFC 9335 (cryptex, January 2023) encrypts header extensions&lt;/strong&gt; and CSRC lists along with the payload.
- [RFC 9335: Completely Encrypting RTP Header Extensions and Contributing Sources \| Guide books](https://dl.acm.org/doi/book/10.17487/RFC9335) *(dl.acm.org · 2023-01-01T00:00:00)*
  > This document updates RFC 3711, the SRTP specification, and &lt;strong&gt;defines Cryptex as a new mechanism that completely encrypts header extensions and CSRCs&lt;/strong&gt; and uses simpler Session…
- [Vibe-coding WebRTC - webrtcHacks](https://webrtchacks.com/webrtc-vibes) *(webrtchacks.com · 2026-06-02T21:46:30)*
  > &lt;strong&gt;It closes a small but important gap in WebRTC’s cryptography by extending encryption to RTP header extensions&lt;/strong&gt;, and the more crypto the…
- [docs/native-code/rtp-hdrext/corruption-detection - src - Git at Google](https://webrtc.googlesource.com/src/+/refs/heads/main/docs/native-code/rtp-hdrext/corruption-detection) *(webrtc.googlesource.com)*
  > That could be for example in the form of &lt;strong&gt;explicit header extension encryption provided by RFC 6904/RFC 9335&lt;/strong&gt;, or by encapsulating the entire RTP stream in an additional layer such as IPSec.
- [rtci\_srtp - Rust](https://docs.rs/rtci-srtp/latest/rtci_srtp) *(docs.rs)*
  > cryptex: &lt;strong&gt;Cryptex (RFC 9335): encryption of the CSRCs and RTP header extensions&lt;/strong&gt;. cryptex (RFC 9335) and header\_extension (RFC 6904) — the two ways to encrypt RTP header extensions.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18088.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Guido Urdaneta Fri, 27 Nov 2026 03:07:08 -0800 On Mon, Nov 23, 2026 at 8:0...
- [\[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18013.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Thu, 12 Nov 2026 09:28:40 -0800 \*Contact emails\* \[e...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18033.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Tue, 17 Nov 2026 00:21:35 -0800 Hi Philipp, The default ...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18063.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Sun, 22 Nov 2026 23:01:31 -0800 Hi Philip, ...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18048.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Wed, 18 Nov 2026 10:03:39 -0800 Hi Daniel, ...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18052.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Philip Jägenstedt Wed, 18 Nov 2026 13:30:08 -0800 Hi Philipp, It sounds li...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18036.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption 'Philipp Hancke' via blink-dev Tue, 17 Nov 2026 11:33:19 -0800 hey Philip,...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18044.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5177732519559168`)*
  > Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption Daniel Bratell Wed, 18 Nov 2026 08:43:56 -0800 Possibly a stupid question:...
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18078.html) *(mail-archive.com)* *(Cites: `https://github.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md`)*
  > https://&lt;strong&gt;github&lt;/strong&gt;.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18089.html) *(mail-archive.com)* *(Cites: `https://github.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md`)*
  > &lt;strong&gt;Allows using SRTP encryption to cover RTP header extensions&lt;/strong&gt; and · contributing source (CSRC) identifiers.
- [Re: \[blink-dev\] Intent to Ship: RTP Header Extension Encryption](http://www.mail-archive.com/blink-dev@chromium.org/msg18098.html) *(mail-archive.com)* *(Cites: `https://github.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md`)*
  > &lt;strong&gt;Allows using SRTP encryption to cover RTP header extensions&lt;/strong&gt; and · contributing source (CSRC) identifiers.

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WebKit/standards-positions/issues/671) *(github.com)*
- [github.com](https://github.com/pion/webrtc/blob/main/rtpheaderencryptionpolicy.go) *(github.com)*
- [RTP Header Extension Encryption · Issue #47 · w3c/webrtc-extensions · GitHub](https://github.com/w3c/webrtc-extensions/issues/47) *(github.com)*
- [\[webrtc-extensions\] RTP Header Extension Encryption (#47) from Bernard Aboba via GitHub on 2020-07-30 (public-webrtc@w3.org from July 2020)](https://lists.w3.org/Archives/Public/public-webrtc/2020Jul/0052.html) *(lists.w3.org)*
- [WebRTC: RTP Header Extension Encryption · Issue #1413 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1413) *(github.com)*
- [Added support for Cryptex (RFC 9335) by sirzooro · Pull Request #3357 · pion/webrtc · GitHub](https://github.com/pion/webrtc/pull/3357) *(github.com)*
- [webrtc-extensions/index.html at main · w3c/webrtc-extensions · GitHub](https://github.com/w3c/webrtc-extensions/blob/main/index.html) *(github.com)*
- [rtp/packet.go at master · pion/rtp · GitHub](https://github.com/pion/rtp/blob/master/packet.go) *(github.com)*
- [libsrtp/include/srtp\_priv.h at main · cisco/libsrtp · GitHub](https://github.com/cisco/libsrtp/blob/main/include/srtp_priv.h) *(github.com)*
- [srtp/README.md at master · Auties00/srtp · GitHub](https://github.com/Auties00/srtp/blob/master/README.md) *(github.com)*
- [srtp/srtp.go at master · pion/srtp · GitHub](https://github.com/pion/srtp/blob/master/srtp.go) *(github.com)*
- [Arbitrary RTP Header Extensions · Issue #12 · w3c/webrtc-rtptransport · GitHub](https://github.com/w3c/webrtc-rtptransport/issues/12) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/5177732519559168" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/fippo/webrtc-explainers/blob/gh-pages/rtp-header-extension-encryption/index.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"w3c.github.io/webrtc-extensions" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"RTP Header Extension Encryption" API` — *Core feature API query* (8 returned)
  - `"RTP Header Extension Encryption" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"RTP Header Extension Encryption" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"RTP Header Extension Encryption" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"RTP Header Extension Encryption" OR "RFC 9335" WebRTC tutorial OR guide` — *Developer guides and blog posts introducing RFC 9335 and WebRTC RTP header extension encryption.* (5 returned)
  - `"RTP Header Extension Encryption" OR "RFC 9335" WebRTC code example OR JS OR WebIDL` — *JavaScript code samples and API usage for encrypting RTP header extensions in WebRTC.* (8 returned)
  - `"RTP Header Extension Encryption" "intent to ship" OR "Chromium" OR "Firefox"` — *Browser implementation updates and intent to ship announcements for encrypted RTP header extensions.* (8 returned)
  - `"RTP Header Extension Encryption" OR "RFC 9335" site:github.com OR site:webrtchacks.com` — *Technical discussions, GitHub issues, and WebRTC community analysis regarding header extension encryption.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webrtc", shared with 67 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webrtc": Chrome 71.2% passing (stable)*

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
