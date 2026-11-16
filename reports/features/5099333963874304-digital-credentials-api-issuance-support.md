# Digital Credentials API (issuance support)

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

This Web Platform feature enables issuing websites (e.g., a university, government agency, or bank) to securely initiate the provisioning (issuance) process of digital credentials directly into a user's mobile wallet application. On Android, this capability leverages the Android IdentityCredential CredMan system (Credential Manager). On Desktop, it leverages cross-device approaches using the CTAP protocol similar to Digital Credentials presentation.

### Motivation

Without this, websites and wallets can only communicate in ways that are more opaque to the browser and OS.

## Ecosystem Status

- **Momentum:** Emerging (+60 points since 2026-10-19; footprint 440 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Digital Credentials API issuance support officially ships by default in Chrome 155, extending \`navigator.credentials.create()\` to let issuing entities provision verifiable credentials directly into mobile wallets. Developed within the W3C Federated Identity Working Group (FedID WG), the API bridges web applications and OS-mediated credential stores via standards like OpenID4VCI and ISO 18013-5. While Chromium aggressively leads implementation, cross-engine consensus remains fragmented with Safari focusing on presentation profiles and Firefox maintaining formal reservations despite active testing.

### Recommendations
- Actionable Advice: Issuers and web engineering teams should implement progressive enhancement by feature-detecting \`navigator.credentials.create()\` with a digital credential payload while keeping traditional deep links or QR code fallbacks active. Development teams should test OpenID4VCI and mdoc provisioning flows in Chromium browsers while tracking W3C FedID spec refinements.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Update on Venue: https://github.com/w3c/strategy/issues/450  We also made strides on the OpenID / request format...."
- Standards Activity (Mozilla): Latest discussion from @RByers: "Hey Mozilla folks, is there anything you can share here about your position on the use of custom schemes like openid4vp://? Today Firefox allows infor..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers в X: „Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh“ / X" (0 points, 0 comments).

## Standards Positions

- **WebKit:** [Digital Credentials API](https://github.com/WebKit/standards-positions/issues/332) [closed]
- **Mozilla:** [Digital Credentials](https://github.com/mozilla/standards-positions/issues/1003) [closed]

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers в X: „Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh“ / X](https://x.com/ChromiumDev/status/2105325011116646507?lang=bg) — *by @ChromiumDev, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [Digital Credentials API issuance ships in Chrome 155  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-issuance) *(developer.chrome.com)*
  > The \*\*Digital Credentials API (Issuance Support)\*\* enables websites—such as government portals, banks, and educational institutions—to directly issue and provision verifiable digital credentials (like digital driver’s licenses, student IDs, or member...
- [What is the Digital Credentials API? The Developer's Guide (2026)](https://docs.walt.id/concepts/data-exchange-protocols/dc-api) *(docs.walt.id)*
  > The \*\*Digital Credentials API (Issuance Support)\*\* enables websites—such as government portals, banks, and educational institutions—to directly issue and provision verifiable digital credentials (like digital driver’s licenses, student IDs, or member...
- [credenco.com](https://www.credenco.com/glossary/digital-credentials-api) *(credenco.com)*
  > Instead of relying on fragmented deep links, custom URL schemes, or manual QR code scans, this feature introduces standardized web primitives (extending the Web API via \`navigator.credentials.create()\`) to handle identity provisioning \*\*Standardized ...
- [Digital Credentials API: Secure and private identity on the web  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-shipped) *(developer.chrome.com)*
  > \*\*Standardized Web Primitive:\*\* Leverages the W3C Web Identity & Credentials specification (\`w3c-fedid\`), extending the browser's Credential Management API (\`navigator.credentials.create()\` for issuance and \`.get()\` for presentation) \*\*Desktop & Cros...
- [Digital Credentials API (2026): Chrome, Safari & Firefox](https://www.corbado.com/blog/digital-credentials-api) *(corbado.com)*
  > \*\*Desktop & Cross-Device Handoff:\*\* For desktop browsers (e.g., Chrome on Windows/macOS), the browser initiates a secure, cross-device provisioning flow \*\*Protocol & Format Agnostic:\*\* Designed to work alongside industry identity protocols (OpenID4VC...
- [Digital Credentials API for credential issuance  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-143-issuance-ot) *(developer.chrome.com)*
  > \*\*Summary:\*\* Official Chrome announcements trace the API’s path from early origin trials (starting around Chrome 143) to full shipping default support (Chrome 155)
- [digital-credentials.io](https://www.digital-credentials.io/compatible-devices) *(digital-credentials.io)*
  > \*\*Key Takeaways:\*\* Explains how Android handles identity attestation, proofing, hardware-backed secure storage (e.g., TEE/SE), and OpenID4VCI protocol execution \*\*Key Takeaways:\*\* Features interactive demos and multi-platform compatibility matrices a...
- [digitalcredentials.dev](https://digitalcredentials.dev) *(digitalcredentials.dev)*
  > \*\*Summary:\*\* A developer hub detailing standard code patterns for \`navigator.credentials.create()\`
- [digitalcredentials.dev](https://digitalcredentials.dev/docs/intro) *(digitalcredentials.dev)*
  > \*\*Summary:\*\* A developer hub detailing standard code patterns for \`navigator.credentials.create()\`
- [Online Identity Verification with the Digital Credentials API \| WebKit](https://webkit.org/blog/17431/online-identity-verification-with-the-digital-credentials-api) *(webkit.org)*
  > \*\*Key Takeaways:\*\* Features interactive demos and multi-platform compatibility matrices across Android Credential Manager, iOS Apple Wallet/WebKit, and desktop browsers
- [digital-credentials.dev](https://digital-credentials.dev) *(digital-credentials.dev)*
  > \*\*Key Takeaways:\*\* Features interactive demos and multi-platform compatibility matrices across Android Credential Manager, iOS Apple Wallet/WebKit, and desktop browsers
- [Intent to Experiment: Digital Credentials API (issuance support)](https://groups.google.com/a/chromium.org/g/blink-dev/c/Gy-NvwoSODo/m/UYrJvdQ1BwAJ) *(groups.google.com)*
  > Intent to Experiment: Digital Credentials API (issuance support) Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Digital Credent...
- [\[blink-dev\] Intent to Ship: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg17347.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Digital Credentials API (issuance support) Chromestatus Wed, 02 Sep 2026 09:44:50 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg17272.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Chromestatus Mon, 24 Aug 2026 11:48:51 -0700...
- [\[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg16897.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Chromestatus Mon, 29 Jun 2026 03:18:14 -0700...
- [\[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support)](https://www.mail-archive.com/blink-dev@chromium.org/msg14755.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Chromestatus Mon, 13 Oct 2025 10:08:35 -0700 Contact email...
- [Intent to Extend Experiment: Digital Credentials API (issuance support)](https://groups.google.com/a/chromium.org/g/blink-dev/c/bskHkIrjjms) *(groups.google.com)*
  > Intent to Extend Experiment: Digital Credentials API (issuance support) Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: D...
- [\[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg16178.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Chromestatus Wed, 25 Mar 2026 06:56:33 -0700...
- [Re: \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support)](https://www.mail-archive.com/blink-dev@chromium.org/msg14883.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Mike Taylor Sat, 18 Oct 2025 09:56:56 -0700 Could ...
- [Digital Credentials API (issuance support) - Chrome Platform Status](https://chromestatus.com/feature/5099333963874304?gate=6251005352214528) *(chromestatus.com · 2026-09-01T00:00:00)*
  > We cannot provide a description for this page right now
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/155) *(chromestatus.com · 2026-10-06T00:00:00)*
  > This Web Platform feature enables issuing websites (e.g., a university, government agency, or bank) to securely initiate the provisioning (issuance) process of digital credentials directly into a user&#x27;s mobile wallet application. On Android, thi...
- [Digital Credentials API (issuance support) - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/feature/5099333963874304) *(img536-dot-cr-status.appspot.com)*
  > Sign in with GoogleSign in with Google. Opens in new tab
- [Digital Credentials API (issuance support)](https://cr-status.appspot.com/feature/5099333963874304?gate=5199087129460736) *(cr-status.appspot.com)*
  > Sign in with GoogleSign in with Google. Opens in new tab
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > Add support for multiple post-quantum ... ... This &lt;strong&gt;lets issuing websites (for example, a university, government agency, or bank) to securely initiate the provisioning (issuance) process of digital credentials&lt;/strong&gt; ......
- [Initiate provisioning  \|  Digital Credentials Provisioning API  \|  Google for Developers](https://developers.google.com/wallet/identity/provisioning/overview/initiate-provisioning-issuer-initiated) *(developers.google.com)*
  > issueButton.addEventListener(&#x27;click&#x27;, async () =&gt; { const protocol = &#x27;openid4vci1.0&#x27;; const issuerId = &#x27;https://credential-issuer.example.com&#x27;; const preAuthCode = &#x27;...&#x27;; // Your pre-authorized code // Const...
- [Get started  \|  Digital Credentials Provisioning API  \|  Google for Developers](https://developers.google.com/wallet/identity/provisioning/overview/get-started) *(developers.google.com)*
  > Issuer-initiated: &lt;strong&gt;The provisioning flow starts directly from issuer&#x27;s own app or website&lt;/strong&gt;. To get started, email your use case to us. Include answers to the following questions in your request: Type of credential: What is the cre...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta) *(developer.chrome.com · 2026-09-16T00:00:00)*
  > This lets issuing websites (for example, a university, government agency, or bank) to securely initiate the provisioning (issuance) process of digital credentials directly into a user&#x27;s mobile wallet application. On Android, this capability uses...
- [Chrome 143  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/143?hl=en) *(developer.chrome.com · 2025-12-02T23:05:05)*
  > This feature lets issuing websites (for example, a university, government agency, or bank) to securely initiate the provisioning (issuance) process of digital credentials directly into a user&#x27;s mobile wallet application. On Android, this capabil...
- [Chrome 143 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-143-beta?hl=en) *(developer.chrome.com)*
  > This feature lets issuing websites (for example, a university, government agency, or bank) securely initiate the provisioning (issuance) process of digital credentials directly into a user&#x27;s mobile wallet application. On Android, this capability...
- [Reshaping user authentication and identity verification  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/io25-web-identity?hl=en) *(developer.chrome.com)*
  > Issuance. &lt;strong&gt;We are working on extending the Digital Credentials API to allow users to provision these credentials to their wallet app&lt;/strong&gt;.
- [Topic F - Digital Credentials API - European Digital Identity](https://eudi.dev/3.0.0/discussion-topics/f-digital-credential-api) *(eudi.dev)*
  > Topic F - Digital Credentials API - European Digital Identity Skip to content Initializing search eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework Annexes Rulebooks Design Guides Discussion Topics 1.3 Key words 1.4 Document st...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Experiment: Digital Credentials API (issuance support)](https://groups.google.com/a/chromium.org/g/blink-dev/c/Gy-NvwoSODo/m/UYrJvdQ1BwAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > Intent to Experiment: Digital Credentials API (issuance support) Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Digit...
- [\[blink-dev\] Intent to Ship: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg17347.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > \[blink-dev\] Intent to Ship: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Digital Credentials API (issuance support) Chromestatus Wed, 02 Sep 2026 09:44:50 -0700 Contact emails ...
- [\[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg17272.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Chromestatus Mon, 24 Aug 2026 11:4...
- [\[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg16897.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Chromestatus Mon, 29 Jun 2026 03:1...
- [\[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support)](https://www.mail-archive.com/blink-dev@chromium.org/msg14755.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Chromestatus Mon, 13 Oct 2025 10:08:35 -0700 Con...
- [Intent to Extend Experiment: Digital Credentials API (issuance support)](https://groups.google.com/a/chromium.org/g/blink-dev/c/bskHkIrjjms) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > Intent to Extend Experiment: Digital Credentials API (issuance support) Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Exp...
- [\[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support)](http://www.mail-archive.com/blink-dev@chromium.org/msg16178.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Digital Credentials API (issuance support) Chromestatus Wed, 25 Mar 2026 06:5...
- [Re: \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support)](https://www.mail-archive.com/blink-dev@chromium.org/msg14883.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5099333963874304`)*
  > Re: \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Digital Credentials API (issuance support) Mike Taylor Sat, 18 Oct 2025 09:56:56 -0...

## 📚 Platform Documentation & Specifications

- [Digital Credentials](https://www.w3.org/TR/digital-credentials) *(w3.org)*
- [Digital Credentials](https://www.w3.org/TR/2025/WD-digital-credentials-20251009) *(w3.org)*
- [Digital Credentials](https://www.w3.org/TR/2025/WD-digital-credentials-20250701) *(w3.org)*
- [GitHub - w3c-fedid/digital-credentials: Digital Credentials API · GitHub](https://github.com/w3c-fedid/digital-credentials) *(github.com)*
- [eudi-doc-architecture-and-reference-framework/docs/discussion-topics/f-digital-credential-api.md at main · eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework · GitHub](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/blob/main/docs/discussion-topics/f-digital-credential-api.md) *(github.com)*
- [digital-credentials/explainer.md at main · w3c-fedid/digital-credentials · GitHub](https://github.com/WICG/digital-credentials/blob/main/explainer.md) *(github.com)*
- [GitHub - tjwhalen/digital-credentials: Digital Credentials API · GitHub](https://github.com/tjwhalen/digital-credentials) *(github.com)*
- [Improve Digital Credentials issuance API, servers, and test app. by davidz25 · Pull Request #2163 · openwallet-foundation/multipaz · GitHub](https://github.com/openwallet-foundation/multipaz/pull/2163) *(github.com)*
- [Support credential offers from the Digital Credentials API on Android. by kthrtty · Pull Request #2144 · openwallet-foundation/multipaz · GitHub](https://github.com/openwallet-foundation/multipaz/pull/2144) *(github.com)*
- [GitHub - csarven/digital-credentials: Digital Credentials API · GitHub](https://github.com/csarven/digital-credentials) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 61 result(s) found across 12 planned queries — **35 verified relevant**
  - `"chromestatus.com/feature/5099333963874304" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c-fedid/digital-credentials/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c-fedid.github.io/digital-credentials" -site:w3c-fedid.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Digital Credentials API (issuance support)" API` — *Core feature API query* (7 returned)
  - `"Digital Credentials API (issuance support)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"cross-device" OR "(issuance" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Digital Credentials API (issuance support)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Digital Credentials API (issuance support)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (2 returned)
  - `"Digital Credentials API" "issuance" OR "provisioning" tutorial guide` — *Practical guides and developer tutorials covering digital credential issuance on the web.* (8 returned)
  - `"navigator.credentials.create" "digital-credential" OR "IdentityCredential" issuance OR store` — *JavaScript code snippets and WebIDL API usage for creating and storing digital credentials.* (8 returned)
  - `"Digital Credentials API" issuance "Credential Manager" OR "CTAP" site:developer.chrome.com OR site:webkit.org` — *Browser vendor implementation announcements and platform documentation for credential provisioning.* (8 returned)
  - `"Digital Credentials API" issuance OR provisioning site:github.com OR site:news.ycombinator.com` — *Developer feedback, standards discussions, and ecosystem sentiment regarding Web digital credential issuance.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 7 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 10 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5099333963874304)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5099333963874304)
- [Specification](https://w3c-fedid.github.io/digital-credentials)
- [Chromium Tracking Bug](https://crbug.com/378330032)
