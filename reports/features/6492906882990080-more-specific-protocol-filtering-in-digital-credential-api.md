# More specific protocol filtering in Digital Credential API

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Deprecated

## Overview

Chrome 151 began deprecating support for unspecified presentation and issuance protocols in the \*\*Digital Credentials API\*\*. Final removal of support is now scheduled for Chrome 161.  The Digital Credentials API was originally designed to be an opaque pipeline for arbitrary exchange protocols. In November 2025, the \[FedID WG resolved\](https://github.com/w3c-fedid/digital-credentials/issues/396) to change this so that the spec normatively referenced only a specific set of exchange protocols.  The removal of support for arbitrary, opaque pipelines ensures that only verified protocols are used, enabling a more robust privacy and security threat model for identity verification. This change aligns Chromium with the updated industry specification.

### Motivation

When arbitrary protocols were supported in the spec it made security and privacy analyses less precise since there was more ambiguity about how the API could be used in practice. In order to get more broad browser industry alignment on the privacy and security properties of the API, the specification was changed to normatively reference specific exchange protocols (which themselves have privacy and security threat models associated with them).  Chromium is updating to reflect this specification change because of the reduction in potential for confusion and compatibility issues by matching other browser engines, and because (contrary to original expectations) this extra flexibility was not actually being used by anyone in production.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 380 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Digital Credentials API is transitioning away from acting as an opaque, arbitrary protocol transport pipeline in favor of strictly requiring normatively defined exchange protocols such as OpenID4VP, OpenID4VCI, and ISO 18013-7 Annex C. Following a W3C Federated Identity Working Group resolution, Chromium deprecated unspecified presentation and issuance protocols in Chrome 151 and scheduled final removal for Chrome 161. This shift eliminates potential privacy and security ambiguities, ensuring user agents can reliably inspect unencrypted request metadata while upholding browser consensus.

### Recommendations
- Actionable Advice: Web development teams should audit their Digital Credentials API implementations and update request payloads to use standardized protocol strings. Developers should also integrate the static method \`DigitalCredential.userAgentAllowsProtocol()\` for feature detection, falling back to traditional redirect-based OpenID4VP or QR-code flows for un-supported browsers or un-supported protocol strings.
- Marked for deprecation in Chrome 161. Audit codebases and migrate to modern standard alternatives.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/6492906882990080?gate=4804922636894208) *(cr-status.appspot.com)*
  > The \*\*Digital Credentials API\*\* was originally designed as an opaque transport pipeline capable of executing arbitrary exchange protocols between websites and digital wallets However, maintaining an arbitrary protocol pipeline caused ambiguity in pri...
- [What is the Digital Credentials API? The Developer's Guide (2026)](https://docs.walt.id/concepts/data-exchange-protocols/dc-api) *(docs.walt.id)*
  > The \*\*Digital Credentials API\*\* was originally designed as an opaque transport pipeline capable of executing arbitrary exchange protocols between websites and digital wallets \*\*Source:\*\* \[Corbado Developer Portal (2026 In-Depth Guide)\](https://www.co...
- [Digital Credentials API (2026): Chrome, Safari & Firefox](https://www.corbado.com/blog/digital-credentials-api) *(corbado.com)*
  > Following a W3C Federated Identity Working Group (FedID WG) resolution in late 2025 (Issue #396), the specification shifted to normatively reference only specific, verified exchange protocols—such as \*\*OpenID4VP\*\*, \*\*OpenID4VCI\*\*, and \*\*ISO 18013-7 A...
- [Digital Credentials API issuance ships in Chrome 155  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-issuance) *(developer.chrome.com)*
  > \*\*Sources:\*\* \[Chrome Platform Status Entry\](https://chromestatus.com/feature/5141010078040064) \| \[Chrome for Developers Blog\](https://developer.chrome.com/) \*\*Developer Guidance:\*\* Developers must update request payloads to use standard protocol iden...
- [\[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16738.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified e...
- [Restrict DC API to specified protocols \[465006289\] - Chromium](https://issues.chromium.org/issues/465006289) *(issues.chromium.org)*
  > Approved I2DR: https://groups.google.com/a/chromium.org/g/blink-dev/c/fc7awi\_7hYo https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/6492906882990080&lt;/strong&gt; Written with Jetski/Gemini Bug: 465006289 Change-Id…
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16763.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspe...
- [Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16793.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support f...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16767.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspe...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16790.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspe...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16765.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspe...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16789.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspe...
- [More specific protocol filtering in Digital Credential API - Chrome Platform Status](https://cr-status.appspot.com/feature/6492906882990080) *(cr-status.appspot.com)*
  > Sign in with GoogleSign in with Google. Opens in new tab
- [Chrome 161 Release Notes - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/release-notes/161) *(img536-dot-cr-status.appspot.com)*
  > In November 2025, the FedID WG resolved to change this so that the &lt;strong&gt;spec normatively referenced only a specific set of exchange protocols&lt;/strong&gt;.
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes/?ver=158&amp=&featId=5152834368700416) *(chromeenterprise.google)*
  > In November 2025, the FedID WG resolved to change this so that the &lt;strong&gt;spec normatively referenced only a specific set of exchange protocols&lt;/strong&gt;.
- [Previous release notes - Chrome Enterprise and Education Help](https://support.google.com/chrome/a/answer/10314655?hl=en-eu) *(support.google.com · 2026-10-11T00:00:00)*
  > Starting in Chrome 151, &lt;strong&gt;Chrome will begin deprecating support for unspecified presentation and issuance protocols in the Digital Credentials API&lt;/strong&gt;, with final removal scheduled…
- [Digital Credentials API (DC API) - Overview \| EUDI Wallet and European Business Wallet Developer Docs and APIs \| iGrant.io](https://docs.igrant.io/docs/openID4vc-dcapi-overview) *(docs.igrant.io · 2026-12-08T00:22:46)*
  > …registry was removed in favour of a &lt;strong&gt;fixed set of protocols named in the specification (OpenID4VP, OpenID4VCI, and ISO 18013-7 Annex C)&lt;/strong&gt;.
- [Intent to Ship: Digital Credentials API I (presentation support)](https://groups.google.com/a/chromium.org/g/blink-dev/c/cPLAQLj8nV0/m/my-groups) *(groups.google.com)*
  > …that Apple&#x27;s initial implementation is only partially interoperable with Chrome in that it &lt;strong&gt;supports only the ISO 18013-7 Annex C protocol&lt;/strong&gt; while Chromium is largely protocol agnostic.
- [Checking Age on the Web With the Digital Credentials API: An Over-18 Request, Not a Birth Date](https://mojoauth.com/blog/digital-credentials-api-date-of-birth-check-web) *(mojoauth.com · 2026-11-13T09:00:00)*
  > &lt;strong&gt;Chrome’s shipping example uses openid4vp-v1-unsigned; Safari’s uses org-iso-mdoc (ISO 18013-7 Annex C)&lt;/strong&gt; with an Apple Business Connect…
- [Technical Implementation Guide - One ID Technical Implementation Guide - Confluence](https://standards.atlassian.net/wiki/spaces/OneID/pages/2947416082/Technical+Implementation+Guide) *(standards.atlassian.net · 2026-09-30T00:00:00)*
  > &lt;strong&gt;When presenting mdoc digital credentials using openid4vp over DC API, both verifier&lt;/strong&gt; and wallet MUST comply with requirements laid out under \[OpenID4VC HAIP\] 1.0 as this…
- [EUDI Wallets Arrive 24 December 2026: What Relying Parties Must Do, and the OpenID4VP Flow to Build \| Security Boulevard](https://securityboulevard.com/2026/12/eudi-wallets-arrive-24-december-2026-what-relying-parties-must-do-and-the-openid4vp-flow-to-build) *(securityboulevard.com · 2026-12-14T09:00:00)*
  > The browser entry point is &lt;strong&gt;navigator.credentials.get() with a digital member&lt;/strong&gt;.
- [Step 3: Integrate as a Relying Party  \|  Verify with Google Wallet  \|  Google for Developers](https://developers.google.com/wallet/identity/verify/accepting-ids-from-wallet-online) *(developers.google.com · 2026-10-16T00:00:00)*
  > A Format &amp; sign requestServer: &lt;strong&gt;Build OpenID4VP JSON&lt;/strong&gt; &amp; sign JWS B Trigger the APIClient: Call Credential Manager or Web API C Decrypt &amp;…
- [How to build a Digital Credential Verifier (Developer’s Guide)](https://www.corbado.com/blog/how-to-build-verifiable-credential-verifier) *(corbado.com · 2026-08-25T06:01:06)*
  > This tutorial fills that gap, showing you how to &lt;strong&gt;build a verifier using the browser&#x27;s native Digital Credential API, OpenID4VP for the&lt;/strong&gt;…
- [Introducing the Digital Credentials API origin trial  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-origin-trial) *(developer.chrome.com · 2024-09-04T00:00:00)*
  > An origin trial for the &lt;strong&gt;Digital&lt;/strong&gt; Credentials API is starting from Chrome 128.
- [OpenID for Verifiable Presentations - draft 21](https://openid.net/specs/openid-4-verifiable-presentations-1_0-21.html) *(openid.net · 2024-08-09T00:00:00)*
  > This specification defines a &lt;strong&gt;protocol&lt;/strong&gt; for requesting and presenting Verifiable Credentials.
- [Digital Credentials API NCCoE Mobile Driver's License (mDL) Webinar June 2024](https://blog.timcappalli.me/p/preso-nistmdl24-dcapi/nistmdl24-dcapi.pdf) *(blog.timcappalli.me)*
  > &lt;strong&gt;Digital&lt;/strong&gt; Credentials API · NCCoE Mobile Driver&#x27;s License (mDL) Webinar · Prototype with Android and Chrome!
- [Better Browser APIs for Sharing SMART Health Cards, FHIR Bundles, and other Digital Credentials](https://joshuamandel.com/blog/posts/better-browser-apis-for-sharing-smart-health-cards-fhir-bundles-and-other-digital-credentials) *(joshuamandel.com · 2025-05-15T00:00:00)*
  > This is vital because various powerful standards are emerging: &lt;strong&gt;OpenID for Verifiable Presentations (OpenID4VP)&lt;/strong&gt;: This standard, evolving within the OpenID Foundation, aims to…
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > Chrome 151 began deprecating support for &lt;strong&gt;unspecified presentation and issuance protocols in the Digital Credentials API&lt;/strong&gt;.
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes) *(chromeenterprise.google · 2026-12-09T00:00:00)*
  > Chrome 151 began &lt;strong&gt;deprecating support for unspecified presentation and issuance protocols in the Digital Credentials API&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16738.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Deprecate and Remove Digital Credential API support for uns...
- [Restrict DC API to specified protocols \[465006289\] - Chromium](https://issues.chromium.org/issues/465006289) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > Approved I2DR: https://groups.google.com/a/chromium.org/g/blink-dev/c/fc7awi\_7hYo https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/6492906882990080&lt;/strong&gt; Written with Jetski/Gemini Bug: 465006289 Change-Id…
- [Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1311) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16763.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support...
- [Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16793.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16767.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16790.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6492906882990080`)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support...
- [\[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols](http://www.mail-archive.com/blink-dev@chromium.org/msg16789.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c-fedid/digital-credentials/issues/396`)*
  > \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support for unspecified exchange protocols Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Deprecate and Remove Digital Credential API support...

## 📚 Platform Documentation & Specifications

- [Digital Credentials](https://www.w3.org/TR/digital-credentials) *(w3.org)*
- [w3.org](https://www.w3.org/TR/2025/WD-digital-credentials-20251006) *(w3.org)*
- [Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1311) *(github.com)*
- [Browser changes to review: 2026-11-09 · Issue #70 · cookie-status/cookie-status-dev · GitHub](https://github.com/cookie-status/cookie-status-dev/issues/70) *(github.com)*
- [Digital Credentials](https://www.w3.org/TR/2025/WD-digital-credentials-20251208) *(w3.org)*
- [What would OpenID4VP look like over the Digital Credentials API? · Issue #80 · w3c-fedid/digital-credentials · GitHub](https://github.com/WICG/digital-identities/issues/80) *(github.com)*
- [Change from Registry to Protocols by timcappalli · Pull Request #401 · w3c-fedid/digital-credentials · GitHub](https://github.com/w3c-fedid/digital-credentials/pull/401) *(github.com)*
- [What protocols should a user agent implement? · Issue #439 · w3c-fedid/digital-credentials · GitHub](https://github.com/w3c-fedid/digital-credentials/issues/439) *(github.com)*
- [user agents should limit to protocols listed in the registry that meet the group's requirements · Issue #288 · w3c-fedid/digital-credentials · GitHub](https://github.com/w3c-fedid/digital-credentials/issues/288) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 12 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/6492906882990080" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c-fedid/digital-credentials/issues/396" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"w3c-fedid.github.io/digital-credentials" -site:w3c-fedid.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"More specific protocol filtering in Digital Credential API" API` — *Core feature API query* (6 returned)
  - `"More specific protocol filtering in Digital Credential API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "c-fedid" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"More specific protocol filtering in Digital Credential API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"More specific protocol filtering in Digital Credential API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"Digital Credentials API" protocol ("OpenID4VP" OR "ISO 18013-5") (guide OR tutorial)` — *Find developer guides and tutorials explaining how to configure specific protocols in the Digital Credentials API.* (8 returned)
  - `"navigator.identity.get" digital protocol "openid4vp" OR "mdl"` — *Locate practical JavaScript implementation snippets showing syntax for querying digital credentials with explicit protocols.* (8 returned)
  - `site:github.com/w3c-fedid/digital-credentials issues ("396" OR "exchange protocols" OR "arbitrary")` — *Discover the W3C FedID Working Group debates and rationale behind restricting arbitrary exchange protocols.* (8 returned)
  - `"Digital Credentials API" ("Intent to Deprecate" OR "Chrome 151" OR "Chrome 161") protocol` — *Track Chromium deprecation notices, timeline updates, and ecosystem impact reports regarding protocol filtering.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 9 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 13 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6492906882990080)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6492906882990080)
- [Specification](https://w3c-fedid.github.io/digital-credentials/#protocols)
- [Chromium Tracking Bug](https://crbug.com/465006289)
