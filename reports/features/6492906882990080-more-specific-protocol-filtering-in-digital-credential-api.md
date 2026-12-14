# More specific protocol filtering in Digital Credential API

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Deprecated

## Overview

Chrome 151 began deprecating support for unspecified presentation and issuance protocols in the \*\*Digital Credentials API\*\*. Final removal of support is now scheduled for Chrome 161.  The Digital Credentials API was originally designed to be an opaque pipeline for arbitrary exchange protocols. In November 2025, the \[FedID WG resolved\](https://github.com/w3c-fedid/digital-credentials/issues/396) to change this so that the spec normatively referenced only a specific set of exchange protocols.  The removal of support for arbitrary, opaque pipelines ensures that only verified protocols are used, enabling a more robust privacy and security threat model for identity verification. This change aligns Chromium with the updated industry specification.

### Motivation

When arbitrary protocols were supported in the spec it made security and privacy analyses less precise since there was more ambiguity about how the API could be used in practice. In order to get more broad browser industry alignment on the privacy and security properties of the API, the specification was changed to normatively reference specific exchange protocols (which themselves have privacy and security threat models associated with them).  Chromium is updating to reflect this specification change because of the reduction in potential for confusion and compatibility issues by matching other browser engines, and because (contrary to original expectations) this extra flexibility was not actually being used by anyone in production.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 250 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The Digital Credentials API is shifting away from its original role as an opaque transport for arbitrary data pipelines to normatively restricting requests to vetted exchange protocols such as OpenID4VP and ISO 18013-7 (org-iso-mdoc). Following a late 2025 resolution by the W3C Federated Identity Working Group, Chromium deprecated unspecified protocols in Chrome 151, with complete removal slated for Chrome 161. This tightening resolves long-standing privacy and security ambiguities by ensuring user agents can inspect request structure, validate origins, and render trustworthy consent dialogs.

### Recommendations
- Actionable Advice: Audit all \`navigator.credentials.get()\` and \`navigator.credentials.create()\` invocations to ensure they explicitly specify vetted protocol strings like \`openid4vp-v1-signed\`, \`openid4vp-v1-unsigned\`, or \`org-iso-mdoc\`. Check DevTools for deprecation warnings ahead of the Chrome 161 milestone and follow the latest OpenID4VP Draft specifications to prevent broken wallet interactions.
- Marked for deprecation in Chrome 161. Audit codebases and migrate to modern standard alternatives.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [eudi.dev](https://eudi.dev/3.0.0/discussion-topics/f-digital-credential-api) *(eudi.dev)*
  > The \*\*Digital Credentials API (DC API)\*\* was originally implemented by Chromium as a relatively protocol-agnostic transport layer While WebKit/Safari took a strict, narrow path from day one (supporting only ISO 18013-7 Annex C / \`org-iso-mdoc\`)
- [Digital Credentials API (2026): Chrome, Safari & Firefox](https://www.corbado.com/blog/digital-credentials-api) *(corbado.com)*
  > The \*\*Digital Credentials API (DC API)\*\* was originally implemented by Chromium as a relatively protocol-agnostic transport layer In late 2025, the \*\*W3C Federated Identity Working Group (FedID WG)\*\* resolved (\[Issue #396\](https://github.com/w3c-fedi...
- [What is the Digital Credentials API? The Developer's Guide (2026)](https://docs.walt.id/concepts/data-exchange-protocols/dc-api) *(docs.walt.id)*
  > In late 2025, the \*\*W3C Federated Identity Working Group (FedID WG)\*\* resolved (\[Issue #396\](https://github.com/w3c-fedid/digital-credentials/issues/396)) to remove arbitrary protocol registries and normatively reference only a vetted set of standard...
- [Digital Credentials API issuance ships in Chrome 155  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/digital-credentials-api-issuance) *(developer.chrome.com)*
  > \*\*Chrome 151\*\* introduced deprecation warnings in DevTools whenever an unrecognized protocol identifier is used This developer guide covers the evolution from presentation to issuance (\`navigator.credentials.create()\`)
- [chromeenterprise.google](https://chromeenterprise.google/intl/en_uk/resources/release-notes) *(chromeenterprise.google)*
  > \*\*Chrome 161\*\* (originally planned for Chrome 160) is scheduled to completely block and remove support for unspecified presentation and issuance protocols The notes provide enterprise administrators and developers with the roadmap from the Chrome 151...
- [mattr.global](https://learn.mattr.global/docs/verification/remote-web-verifiers/dc-api/overview) *(learn.mattr.global)*
  > MATTR highlights that the DC API is purely a browser-mediated transport, not a replacement for exchange protocols They discuss the security necessity of protocol filtering, explaining that browsers must recognize the protocol structure to enforce pro...
- [chrome.com](https://developer.chrome.com/blog/io26-web-identity) *(developer.chrome.com)*
  > They discuss the security necessity of protocol filtering, explaining that browsers must recognize the protocol structure to enforce proper user consent dialogs, origin validation, and selective attribute disclosure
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
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=156) *(chromeenterprise.google)*
  > In November 2025, the FedID WG resolved to change this so that the &lt;strong&gt;spec normatively referenced only a specific set of exchange protocols&lt;/strong&gt;.
- [Digital Credentials API (DC API) - Overview \| EUDI Wallet and European Business Wallet Developer Docs and APIs \| iGrant.io](https://docs.igrant.io/docs/openID4vc-dcapi-overview) *(docs.igrant.io · 2026-12-08T00:22:46)*
  > …registry was removed in favour of a &lt;strong&gt;fixed set of protocols named in the specification (OpenID4VP, OpenID4VCI, and ISO 18013-7 Annex C)&lt;/strong&gt;.
- [The Digital Credentials API's New W3C Draft, and the Trust ...](https://blog.zxce3.net/posts/digital-credentials-api-w3c-draft-trust-model) *(blog.zxce3.net · 2026-07-25T00:00:00)*
  > The two &lt;strong&gt;protocols&lt;/strong&gt; this spec formalizes, org-iso-mdoc (ISO 18013-7’s mobile driving license format) and OpenID4VP, both support selective…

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

- [Protocol filtering in Digital Credential API · Issue #1311 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1311) *(github.com)*
- [Browser changes to review: 2026-11-09 · Issue #70 · cookie-status/cookie-status-dev · GitHub](https://github.com/cookie-status/cookie-status-dev/issues/70) *(github.com)*
- [Digital Credentials](https://www.w3.org/TR/2025/WD-digital-credentials-20251208) *(w3.org)*
- [Commits · w3c-fedid/digital-credentials · GitHub](https://github.com/w3c-fedid/digital-credentials/commits) *(github.com)*
- [digital-credentials/explainer.md at main · w3c-fedid/digital-credentials · GitHub](https://github.com/WICG/digital-credentials/blob/main/explainer.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/6492906882990080" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c-fedid/digital-credentials/issues/396" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"w3c-fedid.github.io/digital-credentials" -site:w3c-fedid.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"More specific protocol filtering in Digital Credential API" API` — *Core feature API query* (6 returned)
  - `"More specific protocol filtering in Digital Credential API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "c-fedid" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"More specific protocol filtering in Digital Credential API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"More specific protocol filtering in Digital Credential API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (4 returned)
  - `"Digital Credentials API" "protocols" OR "protocol" "navigator.credentials.get"` — *Find code examples and technical usage of protocol parameters in the Digital Credentials API.* (8 returned)
  - `"Digital Credentials" "w3c-fedid" "396" OR "protocol filtering" OR "opaque pipeline"` — *Discover W3C FedID Working Group discussions and issues regarding mandatory explicit exchange protocols.* (7 returned)
  - `"Digital Credentials API" "protocol" tutorial OR guide OR deprecation` — *Search for developer tutorials, migration guides, and blog posts detailing protocol requirements in Digital Credentials API.* (8 returned)
  - `"Digital Credentials API" "unspecified presentation" OR "exchange protocols" Chrome OR Safari OR Firefox` — *Track browser engine alignment, deprecation timelines, and vendor adoption of specific exchange protocols.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 7 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 12 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6492906882990080)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6492906882990080)
- [Specification](https://w3c-fedid.github.io/digital-credentials/#protocols)
- [Chromium Tracking Bug](https://crbug.com/465006289)
