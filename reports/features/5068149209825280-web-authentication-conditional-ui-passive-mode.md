# Web Authentication Conditional UI Passive Mode

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 (first listed in Chrome 157) | **Category:** Origin trial

## Overview

This is a new mode for navigator.credentials.get() when used to sign a user into a website with a passkey or a password. Some documentation refers to this new mode as 'Ambient'.  The new mode is similar to Conditional Mediation (also called Conditional UI). It can be called by a page and UI will only be shown if the user has credentials. If the user has no sign-in credentials available, the promise will never resolve.  The difference between Passive Mode and Conditional Mediation is that Passive Mode does not use autofill UI, and therefore does not require a login form be present on the page. Instead it provides the user a sign-in option as a non-modal suggestion. The intention is that the option should be clear enough that the user can recognize an opportunity for a low-friction sign-in, while unobtrusive enough that they can ignore it if they choose to.  Passive Mode and existing Conditional Mediation are compatible. Credentials can be simultaneously made available in Passive Mode UI and autofill UI with a single JavaScript call, if used on a page with a sign-in form.

### Motivation

This is an enhancement to the WebAuthn API that is useful in the following situation: \* A user is visiting a website for which they have a passkey available in a credential manager, but is not currently signed in to the site. \* The user is viewing a page on the site that displays some type of content, and in particular is not a sign-in page. \* The content being displayed by the site could be improved if the user was signed in to their account.  Typically a website will have a link to the sign-in page displayed in, for example, a header menu. The user can click on that and proceed to complete a sign-in flow. At that point they can get the signed-in experience on the site. Some causes of friction in this experience include requiring the user to realize that they are not signed in and finding the UI to initiate it.  This feature adds a mechanism for the site to prompt a sign-in without the user taking any specific action. An unobtrusive non-modal UI allows the user to ignore it if they don't want to sign in, and there is no UI show at all if the user has no credentials available.  This is very similar to what WebAuthn already provides with Conditional UI, but it does not require a sign-in form to be present on the page. That difference allows low-friction sign-in options to be added to pages where sign-in forms would not be appropriate, or would be awkward to add.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-16; footprint 295 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Web Authentication Conditional UI Passive Mode (also known as Ambient mode) extends passkey conditional mediation to arbitrary web pages without requiring an HTML sign-in form or autofill input field. Currently progressing through a Chromium origin trial (Chrome 159 to 170) alongside active W3C WebAuthn specification proposals, the API aims to solve the passkey discovery problem by showing non-modal ambient sign-in suggestions. While Chromium actively leads the effort, cross-browser consensus remains pending formal evaluations from Safari and Firefox engineers.

### Recommendations
- Actionable Advice: Web development and identity teams should experiment with Passive Mode during the Chrome origin trial to prototype ambient re-authentication flows, while continuing to rely on form-based Conditional UI and explicit modal WebAuthn requests as baseline fallbacks for broad cross-browser support.
- In active Origin Trial in Chrome 159. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebAuthn Conditional UI without autofill](https://github.com/WebKit/standards-positions/issues/729) [open]
- **Mozilla:** [Web Authentication: Conditional UI without Autofill](https://github.com/mozilla/standards-positions/issues/1475) [open]

## Web-features Group

*group-level data: web-features [`webauthn`](https://webstatus.dev/features/webauthn), shared with 19 other ChromeStatus features*

- Share of tests passing in the web-features group `webauthn` on [wpt.fyi](https://wpt.fyi/results?q=feature:webauthn) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 62% · Safari 26%; experimental: Chrome 100% · Edge 100% · Firefox 68% · Safari 30%
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/163))

## 📰 Ecosystem Blogs & Articles

- [Intent to Experiment: Web Authentication Conditional UI Passive Mode](https://groups.google.com/a/chromium.org/g/blink-dev/c/r966iWtg1UM/m/PryvAu7jAQAJ) *(groups.google.com)*
  > Intent to Experiment: Web Authentication Conditional UI Passive Mode Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Web ...
- [Passkey Autofill and Conditional UI Implementation Guide](https://nhimg.org/passkey-conditional-ui-autofill-guide) *(nhimg.org)*
  > \*\*No Form Required:\*\* Traditional Conditional Mediation requires an HTML \`&lt;input autocomplete="username webauthn"&gt;\` field inside a sign-in form \*\*Solving the "Discovery Problem":\*\* The developer community has widely acknowledged that passkey adoption...
- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/5068149209825280) *(img480-dot-cr-status.appspot.com)*
  > \*\*Non-Modal UI:\*\* When a user visits a site where they possess valid credentials (passkeys or saved passwords), the browser renders an unobtrusive, non-modal ambient UI (such as an omnibox chip or floating prompt) \*\*Overview:\*\* Chromium engineers for...
- [Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase](https://chrome-platform-showcase.com/v157/web-authentication-conditional-ui-passive-mode) *(chrome-platform-showcase.com)*
  > Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase 'passive' is accepted even with the flag off). - runtime\_enabled\_features.json5: WebAuthenticationAmbient, status "experimental", origin\_trial\_feature\_name "WebAut...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-authentication) *(developer.chrome.com)*
  > \*\*Source:\*\* \*Chrome for Developers\* & GitHub Pages Demos \*\*Overview:\*\* Practical integration examples show developers how to feature-detect \`uiMode\` capability alongside modern WebAuthn capabilities like the Signal API
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-management) *(developer.chrome.com)*
  > \*\*Overview:\*\* Practical integration examples show developers how to feature-detect \`uiMode\` capability alongside modern WebAuthn capabilities like the Signal API
- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11 Nov 2026 08:51:53 -0800 Conta...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor Wed, 11 Nov 2026 12:45:04 -080...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > &lt;strong&gt;Credentials can be simultaneously made available in Passive Mode UI and autofill UI with a single JavaScript call&lt;/strong&gt;, if used on a page with a sign-in form.
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Intent to Experiment: &lt;strong&gt;Web Authentication Conditional&lt;/strong&gt; UI Passive Mode LGTM to experiment from 159 to 170 inclusive.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11 Nov 2026 08:51:53 -...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor Wed, 11 Nov 2026 12:...
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/webauthn/pull/2485`)*
  > I&#x27;ve put up &lt;strong&gt;https://github.com/w3c/webauthn/pull/2485&lt;/strong&gt; with this proposal. -- GitHub Notification of comment by kenrb Please view or discuss this issue at…

## 📚 Platform Documentation & Specifications

- [Allow Conditional Mediation without autofill · Issue #2144](https://github.com/w3c/webauthn/issues/2144) *(github.com)*
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com)*
- [github.com](https://github.com/w3ctag/design-reviews/issues/1291) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/729) *(github.com)*
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Add CredentialUiMode/passive in support of Conditional UI without Autofill by kenrb · Pull Request #307 · w3c/webappsec-credential-management · GitHub](https://github.com/w3c/webappsec-credential-management/pull/307) *(github.com)*
- [Track passive passkey prompt standard and browser/Better Auth readiness · Issue #46 · lukasz-karolewski/resume-coach · GitHub](https://github.com/lukasz-karolewski/resume-coach/issues/46) *(github.com)*
- [Update conditional UI without autofill explainer by kenrb · Pull Request #2483 · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/pull/2483) *(github.com)*
- [Update Conditional UI without autofill explainer by kenrb · Pull Request #2486 · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/pull/2486) *(github.com)*
- [Enable nonintrusive passkey sign-in via WebAuthn autofill · Issue #45 · lukasz-karolewski/resume-coach · GitHub](https://github.com/lukasz-karolewski/resume-coach/issues/45) *(github.com)*
- [Explainer: WebAuthn Ambient Signin UI · w3c/webauthn Wiki · GitHub](https://github.com/w3c/webauthn/wiki/Explainer:-WebAuthn-Ambient-Signin-UI) *(github.com)*
- [Home · w3c/webauthn Wiki · GitHub](https://github.com/w3c/webauthn/wiki) *(github.com)*
- [Add Immediate uiMode by kenrb · Pull Request #2291 · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/pull/2291) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/5068149209825280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/w3c/webauthn/blob/main/explainers/conditional-ui-without-autofill.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"github.com/w3c/webauthn/pull/2485" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (4 returned)
  - `"Web Authentication Conditional UI Passive Mode" API` — *Core feature API query* (8 returned)
  - `"Web Authentication Conditional UI Passive Mode" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.credentials" OR "sign-in" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Web Authentication Conditional UI Passive Mode" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Web Authentication Conditional UI Passive Mode" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (2 returned)
  - `"WebAuthn" "passive mode" OR "ambient mode" passkey tutorial OR guide` — *Find developer tutorials and guides explaining how to implement WebAuthn passive or ambient mode for passkeys.* (0 returned)
  - `"navigator.credentials.get" "passive" OR "ambient" OR "conditional" code example` — *Locate code snippets and API syntax examples demonstrating navigator.credentials.get with passive mediation.* (8 returned)
  - `"conditional-ui-without-autofill" OR "WebAuthn" "passive mode" browser support OR implementation` — *Track browser vendor adoption, shipping status, and ecosystem updates for passive mode passkey sign-in.* (8 returned)
  - `site:github.com/w3c/webauthn "passive" OR "ambient" OR "2485"` — *Search W3C WebAuthn GitHub repository for specification discussions and issues related to passive conditional UI.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webauthn", shared with 19 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webauthn": Chrome 100% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068149209825280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068149209825280)
- [Specification](https://github.com/w3c/webauthn/pull/2485)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/532206357)
