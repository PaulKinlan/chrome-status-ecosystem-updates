# Algorithm Updates in WebCrypto

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

Add post-quantum cryptography and a common symmetric AEAD to the set of cryptographic algorithms available in the Web Cryptography API. This will enable developers to have access browser-provided implementations of common quantum-resistant cryptographic algorithms standardized by NIST.  \* ML-KEM - 768, 1024 \* ML-DSA - 44, 65, 87 \* ChaCha20-Poly1305 \* X-Wing

### Motivation

Web Crypto exposes various low-level primitives, however none of the public/private key cryptography is currently quantum-resistant   Adding quantum-resistant cryptography as a primitive to the existing WebCrypto APIs allows Javascript cryptography libraries to automatically use browser-provided cryptography (which may be more securely implemented and/or backed by a FIPS-validated underlying library), rather than compiling OpenSSL to WebAssembly or reimplementing algorithms in pure Javascript (or simply not being PQC).  Many Javascript cryptography libraries fall back to WebCrypto when it is available—these libraries will now be able to use BoringSSL-provided implementations instead of pure Javascript implementations.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-10-19; footprint 370 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Algorithm Updates in WebCrypto feature introduces NIST-standardized post-quantum cryptography primitives (such as ML-KEM and ML-DSA) and ChaCha20-Poly1305 into Chrome's native crypto.subtle interface. Browser vendors like Mozilla and Apple maintain a neutral standards position through the W3C/WICG while raising some architectural and venue considerations. Developers stand to gain major performance and security benefits by shifting heavy cryptographic operations away from pure JavaScript or WebAssembly implementations to browser-provided native layers.

### Recommendations
- Actionable Advice: Development teams should monitor the rollout across channels and begin testing their cryptographic code paths using feature detection. Because cross-browser support is still catching up, libraries utilizing WebCrypto for PQC should maintain fallback mechanisms for environments lacking native implementation.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @twiss: "Hi :wave: Apologies for the late response, I was OOO until now.  And, thanks for the standards position!  Regarding Argon2: I think it would be reason..."
- Standards Activity (Mozilla): Latest discussion from @martinthomson: "We generally view this neutrally.  The cryptographic primitives in this set are broadly good, though we have little cause to implement some of those i..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X" (0 points, 0 comments).

## Standards Positions

- **WebKit:** [Modern Algorithms in WebCrypto](https://github.com/WebKit/standards-positions/issues/641) [closed]
- **Mozilla:** [Request for Mozilla Position on Modern Algorithms in WebCrypto](https://github.com/mozilla/standards-positions/issues/1282) [closed]

## Web-features Group

*group-level data: web-features [`web-cryptography`](https://webstatus.dev/features/web-cryptography), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `web-cryptography` on [wpt.fyi](https://wpt.fyi/results?q=feature:web-cryptography) (via webstatus.dev) — stable: Chrome 55.7% · Edge 55.7% · Firefox 61% · Safari 52.1%; experimental: Chrome 56.3% · Edge 56.3% · Firefox 64% · Safari 52.1%
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/67)) · concerns: `venue`

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X](https://x.com/ChromiumDev/status/2105325011116646507) — *by @ChromiumDev, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [Post-Quantum Cryptography Reaches the Browser: ML-KEM and ML-DSA in Chrome 151's Web Crypto API \| Trade Assistance LLC](https://trade-assistance.com/blog/post-quantum-web-crypto-api-chrome-151) *(trade-assistance.com)*
  > The \*\*"Algorithm Updates in WebCrypto"\*\* feature introduces next-generation cryptographic primitives—specifically NIST-standardized \*\*Post-Quantum Cryptography (PQC)\*\* algorithms and the \*\*ChaCha20-Poly1305\*\* symmetric AEAD cipher—directly into the b...
- [Intent to Prototype: Algorithm Updates in WebCrypto](https://groups.google.com/a/chromium.org/g/blink-dev/c/KluNhawvzgM/m/moAiFVVRBgAJ) *(groups.google.com · 2025-10-10T00:00:00)*
  > Intent to Prototype: Algorithm Updates in WebCrypto Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Algorithm Updates in WebCrypt...
- [\[blink-dev\] Intent to Prototype: Algorithm Updates in WebCrypto](https://www.mail-archive.com/blink-dev@chromium.org/msg14813.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Algorithm Updates in WebCrypto Chromestatus Fri, 17 Oct 2025 21:11:04 -0700 Contact emails \[email&#160;protected\] E...
- [\[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg16785.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Chromestatus Wed, 17 Jun 2026 06:38:17 -0700 Contact emails \[email&#160;protected\]...
- [\[blink-dev\] Ready for Developer Testing: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg16678.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Algorithm Updates in WebCrypto Chromestatus Wed, 03 Jun 2026 10:10:48 -0700 Contact emails \[email&#...
- [Re: \[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg17360.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto Javier Fernandez Thu, 03 Sep 2026 03:12:27 -0700 Hi, Just some question about the stat...
- [\[blink-dev\] Re: Intent to Ship: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg17351.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Algorithm Updates in WebCrypto Hubert Chao Wed, 02 Sep 2026 10:51:52 -0700 Some additional information: X-Wing (MLKEM...
- [Re: \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg16786.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Mike Taylor Wed, 17 Jun 2026 06:48:25 -0700 On 6/17/26 9:38 a.m., Chromest...
- [\[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg17349.html) *(mail-archive.com)*
  > Explainer No information provided Specification https://wicg.github.io/webcrypto-modern-algos Summary &lt;strong&gt;Add post-quantum cryptography and a common symmetric AEAD to the set of cryptographic algorithms available in the Web Cryptography API&lt;/stro...
- [Chrome clears Intent to Ship post-quantum WebCrypto algorithms · freenode](https://freenode.net/article/chrome-clears-intent-to-ship-post-quantum-webcrypto-algorithms) *(freenode.net · 2026-09-09T15:38:21)*
  > Libraries that already prefer WebCrypto when present could then call into BoringSSL-backed implementations instead of shipping pure JavaScript or compiling OpenSSL to WebAssembly, or skipping post-quantum support entirely. The algorithms are defined ...
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > Add support for multiple post-quantum cryptographic algorithms standardized by NIST to the Web Cryptography API: ... Additional information can be found in the draft spec: https://wicg.github.io/webcrypto-modern-algos/
- [Web Crypto API \| Node.js v26.13.1 Documentation](https://nodejs.org/api/webcrypto.html) *(nodejs.org)*
  > subtle.sign() and subtle.verify() support &#x27;ECDSA&#x27;, &#x27;Ed25519&#x27;, &#x27;Ed448&#x27;5, &#x27;HMAC&#x27;, &#x27;KMAC128&#x27;4, &#x27;KMAC256&#x27;4, &#x27;ML-DSA-44&#x27;4, &#x27;ML-DSA-65&#x27;4, &#x27;ML-DSA-87&#x27;4, &#x27;RSA-PSS&...
- [Modern Algorithms in the Web Cryptography API](https://datatracker.ietf.org/meeting/122/materials/slides-122-jose-modern-algorithms-in-the-web-cryptography-api-00) *(datatracker.ietf.org · 2025-03-20T00:00:00)*
  > Cryptography API, namely MLKEM, MLDSA, SLHDSA, AESOCB, ChaCha20Poly1305, SHA3, cSHAKE, KMAC, and Argon2. Modern Algorithms in the Web Cryptography API · 3 · why? “This is about representation and packagingˮ - Mike Jones @ COSE circa 20 hours ag...
- [Encrypt data client-side with WebCrypto  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/client-side-encryption) *(developer.chrome.com · 2026-10-09T00:00:00)*
  > Both &#x27;raw&#x27; and &#x27;raw-private&#x27; throw NotSupportedError on KEM private keys. Note that &#x27;MLKEM768-X25519&#x27; only supports &#x27;raw-public&#x27;, &#x27;raw-seed&#x27;, and &#x27;jwk&#x27;—it does not support &#x27;spki&#x27; o...
- [Node.js v24.7.0 Released – Post-Quantum Cryptography, Modern WebCrypto, and More - DEV Community](https://dev.to/zaheetdev/nodejs-v2470-released-post-quantum-cryptography-modern-webcrypto-and-more-1df9) *(dev.to · 2025-08-29T16:26:17)*
  > ChaCha20-Poly1305 (modern, fast AEAD cipher) SHA-3 &amp; SHAKE digests · ML-KEM &amp; ML-DSA (post-quantum cryptography for WebCrypto) subtle.getPublicKey() – Extract a public key from a CryptoKey · SubtleCrypto.supports() – Feature detection for alg...
- [Web Crypto API - Node.js](https://www.mintlify.com/nodejs/node/api/webcrypto) *(mintlify.com · 2026-03-04T11:11:01)*
  > ChaCha20-Poly1305 - Modern authenticated encryption · SHA3-256, SHA3-384, SHA3-512 - SHA-3 family · cSHAKE128, cSHAKE256 - Customizable SHAKE · Argon2d, Argon2i, Argon2id - Memory-hard password hashing · ML-DSA-44, ML-DSA-65, ML-DSA-87 - Post-quantum...
- [Web Crypto API \| Node.js v24.21.0 Documentation](https://nodejs.org/docs/latest-v24.x/api/webcrypto.html) *(nodejs.org)*
  > subtle.generateKey(), subtle.exportKey(), and subtle.importKey() support &#x27;AES-CBC&#x27;, &#x27;AES-CTR&#x27;, &#x27;AES-GCM&#x27;, &#x27;AES-KW&#x27;, &#x27;AES-OCB&#x27;, &#x27;ChaCha20-Poly1305&#x27;4, &#x27;HMAC&#x27;, &#x27;KMAC128&#x27;4, a...
- [Web Crypto API \| Node.js v26.10.0 Documentation](https://nodejs.org/dist/latest/docs/api/webcrypto.html) *(nodejs.org)*
  > subtle.generateKey(), subtle.exportKey(), and subtle.importKey() support &#x27;AES-CBC&#x27;, &#x27;AES-CTR&#x27;, &#x27;AES-GCM&#x27;, &#x27;AES-KW&#x27;, &#x27;AES-OCB&#x27;, &#x27;ChaCha20-Poly1305&#x27;4, &#x27;HMAC&#x27;, &#x27;KMAC128&#x27;4, a...
- [Support for modern cryptographic algorithms in Workers \| Cloudflare Blog](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support) *(blog.cloudflare.com · 2026-10-01T13:01:30)*
  > For developers preparing for the post-quantum transition, &lt;strong&gt;these opt-in Web Crypto APIs make it easier to experiment with ML-KEM and ML-DSA without bundling a separate cryptographic implementation&lt;/strong&gt;.
- [Support for modern cryptographic algorithms in Workers \| Noise](https://noise.getoto.net/2026/10/01/support-for-modern-cryptographic-algorithms-in-workers) *(noise.getoto.net)*
  > All require the webcrypto\_modern\_algorithms flag to be set. For completeness, we also support ML-KEM-1024, ML-DSA-65, and ML-DSA-87. ML-KEM-512 is not supported because the BoringSSL version used by Workers does not expose it.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Prototype: Algorithm Updates in WebCrypto](https://groups.google.com/a/chromium.org/g/blink-dev/c/KluNhawvzgM/m/moAiFVVRBgAJ) *(groups.google.com · 2025-10-10T00:00:00)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > Intent to Prototype: Algorithm Updates in WebCrypto Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Algorithm Updates i...
- [\[blink-dev\] Intent to Prototype: Algorithm Updates in WebCrypto](https://www.mail-archive.com/blink-dev@chromium.org/msg14813.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > \[blink-dev\] Intent to Prototype: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Algorithm Updates in WebCrypto Chromestatus Fri, 17 Oct 2025 21:11:04 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg16785.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Chromestatus Wed, 17 Jun 2026 06:38:17 -0700 Contact emails \[email&#160;...
- [\[blink-dev\] Ready for Developer Testing: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg16678.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > \[blink-dev\] Ready for Developer Testing: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Algorithm Updates in WebCrypto Chromestatus Wed, 03 Jun 2026 10:10:48 -0700 Contact email...
- [Re: \[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg17360.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > Re: \[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Algorithm Updates in WebCrypto Javier Fernandez Thu, 03 Sep 2026 03:12:27 -0700 Hi, Just some question abou...
- [Algorithm Updates in WebCrypto · Issue #1170 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1170) *(github.com · 2026-07-29T21:58:10)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > Algorithm Updates in WebCrypto · Issue #1170 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh yo...
- [\[blink-dev\] Re: Intent to Ship: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg17351.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > \[blink-dev\] Re: Intent to Ship: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Algorithm Updates in WebCrypto Hubert Chao Wed, 02 Sep 2026 10:51:52 -0700 Some additional information: X-W...
- [Re: \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto](http://www.mail-archive.com/blink-dev@chromium.org/msg16786.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5198951632470016`)*
  > Re: \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Algorithm Updates in WebCrypto Mike Taylor Wed, 17 Jun 2026 06:48:25 -0700 On 6/17/26 9:38 a.m....
- [GitHub - WICG/webcrypto-modern-algos: Proposal for the addition of various modern algorithms to the Web Cryptography API, as well as feature detection for algorithm support · GitHub](https://github.com/WICG/webcrypto-modern-algos) *(github.com)* *(Cites: `https://wicg.github.io/webcrypto-modern-algos`)*
  > Proposal for the addition of various modern algorithms to the Web Cryptography API, as well as feature detection for algorithm support - WICG/webcrypto-modern-algos
- [Proposal: Implement "Modern Algorithms in the Web Cryptography API" (WICG specification) · Issue #1738 · awslabs/llrt · GitHub](https://github.com/awslabs/llrt/issues/1738) *(github.com · 2026-08-24T07:05:33)* *(Cites: `https://wicg.github.io/webcrypto-modern-algos`)*
  > &lt;strong&gt;The WICG is incubating a specification that adds post-quantum secure and modern cryptographic algorithms to the Web Cryptography API&lt;/strong&gt;, much like X25519 was incubated before being merged into Web Cryptography: https://wicg.gi...
- [Request for Mozilla Position on Modern Algorithms in WebCrypto · Issue #1282 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1282) *(github.com · 2025-08-06T12:55:07)* *(Cites: `https://wicg.github.io/webcrypto-modern-algos`)*
  > Specification title Modern Algorithms in WebCrypto Specification or proposal URL (if available) https://&lt;strong&gt;wicg.github.io/webcrypto-modern-algos&lt;/strong&gt;/ Explainer URL (if available) No response Proposal auth...
- [implement a subset of "Modern Algorithms in the Web Cryptography API" by panva · Pull Request #6403 · cloudflare/workerd · GitHub](https://github.com/cloudflare/workerd/pull/6403) *(github.com)* *(Cites: `https://wicg.github.io/webcrypto-modern-algos`)*
  > Refs: #3642 From https://&lt;strong&gt;wicg.github.io/webcrypto-modern-algos&lt;/strong&gt;/ this implements: crypto.subtle.getPublicKey() SubtleCrypto.supports() ML-KEM (768, 1024) ML-DSA (44, 65, 87) SHA3 (256, 384, 512) Ch...
- [script: Update spec text of WebCrypto API by kkoyung · Pull Request #41180 · servo/servo · GitHub](https://github.com/servo/servo/pull/41180) *(github.com)* *(Cites: `https://wicg.github.io/webcrypto-modern-algos`)*
  > Update a few spec texts of WebCrypto API with respect to recent changes in the Web Cryptography and Modern Algorithms in WICG that refines some expressions. No behavioral changes. ... Testing: No behavioral changes. Existing tests suffice. ...
- [LibWeb: A whole bunch of WebCrypto fixes by shannonbooth · Pull Request #12788 · LadybirdBrowser/ladybird · GitHub](https://github.com/LadybirdBrowser/ladybird/pull/12788) *(github.com)* *(Cites: `https://wicg.github.io/webcrypto-modern-algos`)*
  > The usage intersection and normalized value of a usages list contain each recognized usage at most once, but we only sorted them, so duplicate usages passed to generateKey(), importKey() and friends showed up repeatedly in CryptoKey.usages....

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1370) *(github.com)*
- [Algorithm Updates in WebCrypto · Issue #1170 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1170) *(github.com)*
- [GitHub - WICG/webcrypto-modern-algos: Proposal for the addition of various modern algorithms to the Web Cryptography API, as well as feature detection for algorithm support · GitHub](https://github.com/WICG/webcrypto-modern-algos) *(github.com)*
- [Proposal: Implement "Modern Algorithms in the Web Cryptography API" (WICG specification) · Issue #1738 · awslabs/llrt · GitHub](https://github.com/awslabs/llrt/issues/1738) *(github.com)*
- [Request for Mozilla Position on Modern Algorithms in WebCrypto · Issue #1282 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1282) *(github.com)*
- [implement a subset of "Modern Algorithms in the Web Cryptography API" by panva · Pull Request #6403 · cloudflare/workerd · GitHub](https://github.com/cloudflare/workerd/pull/6403) *(github.com)*
- [script: Update spec text of WebCrypto API by kkoyung · Pull Request #41180 · servo/servo · GitHub](https://github.com/servo/servo/pull/41180) *(github.com)*
- [LibWeb: A whole bunch of WebCrypto fixes by shannonbooth · Pull Request #12788 · LadybirdBrowser/ladybird · GitHub](https://github.com/LadybirdBrowser/ladybird/pull/12788) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/security/client-side-encryption.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/security/client-side-encryption.md) *(github.com)*
- [node/doc/api/webcrypto.md at main · nodejs/node · GitHub](https://github.com/nodejs/node/blob/main/doc/api/webcrypto.md) *(github.com)*
- [GitHub - Dustin4444/webcrypto-modern-algos: Proposal for the addition of various modern algorithms to the Web Cryptography API, as well as feature detection for algorithm support · GitHub](https://github.com/Dustin4444/webcrypto-modern-algos) *(github.com)*
- [various simple fixes and nits by panva · Pull Request #80 · WICG/webcrypto-modern-algos · GitHub](https://github.com/WICG/webcrypto-modern-algos/pull/80) *(github.com)*
- [Implement ML-KEM (FIPS 203) post-quantum KEM · Issue #34429 · denoland/deno · GitHub](https://github.com/denoland/deno/issues/34429) *(github.com)*
- [Define JWK for ML-KEM by panva · Pull Request #64 · WICG/webcrypto-modern-algos · GitHub](https://github.com/WICG/webcrypto-modern-algos/pull/64) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 11 planned queries — **33 verified relevant**
  - `"chromestatus.com/feature/5198951632470016" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"wicg.github.io/webcrypto-modern-algos" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Algorithm Updates in WebCrypto" API` — *Core feature API query* (8 returned)
  - `"Algorithm Updates in WebCrypto" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"post-quantum" OR "browser-provided" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Algorithm Updates in WebCrypto" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Algorithm Updates in WebCrypto" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Web Crypto API" "ML-KEM" OR "ML-DSA" OR "ChaCha20-Poly1305" tutorial OR guide` — *Find developer guides, articles, and tutorials explaining how to use new post-quantum and modern symmetric algorithms in WebCrypto.* (8 returned)
  - `crypto.subtle ("ML-KEM" OR "ML-DSA" OR "ChaCha20-Poly1305" OR "X-Wing") generateKey OR importKey` — *Search for concrete JavaScript code examples and syntax for key generation and algorithm parameters in modern WebCrypto.* (8 returned)
  - `"webcrypto-modern-algos" OR "WebCrypto" ("ML-KEM" OR "post-quantum") "BoringSSL" OR "Chrome" OR "Firefox"` — *Track browser vendor implementation progress, engine integration, and standards adoption for WebCrypto algorithm updates.* (8 returned)
  - `"Algorithm Updates in WebCrypto" OR "wicg.github.io/webcrypto-modern-algos" OR ("WebCrypto" "ML-KEM") site:news.ycombinator.com OR site:github.com OR site:reddit.com` — *Discover web security community feedback, hacker news discussions, and GitHub spec proposal issues.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "web-cryptography", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "web-cryptography": Chrome 55.7% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 6 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5198951632470016)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5198951632470016)
- [Specification](https://wicg.github.io/webcrypto-modern-algos)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/450627017)
