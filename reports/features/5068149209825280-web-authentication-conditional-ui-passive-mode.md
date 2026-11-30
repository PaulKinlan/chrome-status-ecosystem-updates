# Web Authentication Conditional UI Passive Mode

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 (first listed in Chrome 157) | **Category:** Origin trial

## Overview

This is a new mode for navigator.credentials.get() when used to sign a user into a website with a passkey or a password. Some documentation refers to this new mode as 'Ambient'.  The new mode is similar to Conditional Mediation (also called Conditional UI). It can be called by a page and UI will only be shown if the user has credentials. If the user has no sign-in credentials available, the promise will never resolve.  The difference between Passive Mode and Conditional Mediation is that Passive Mode does not use autofill UI, and therefore does not require a login form be present on the page. Instead it provides the user a sign-in option as a non-modal suggestion. The intention is that the option should be clear enough that the user can recognize an opportunity for a low-friction sign-in, while unobtrusive enough that they can ignore it if they choose to.  Passive Mode and existing Conditional Mediation are compatible. Credentials can be simultaneously made available in Passive Mode UI and autofill UI with a single JavaScript call, if used on a page with a sign-in form.

### Motivation

This is an enhancement to the WebAuthn API that is useful in the following situation: \* A user is visiting a website for which they have a passkey available in a credential manager, but is not currently signed in to the site. \* The user is viewing a page on the site that displays some type of content, and in particular is not a sign-in page. \* The content being displayed by the site could be improved if the user was signed in to their account.  Typically a website will have a link to the sign-in page displayed in, for example, a header menu. The user can click on that and proceed to complete a sign-in flow. At that point they can get the signed-in experience on the site. Some causes of friction in this experience include requiring the user to realize that they are not signed in and finding the UI to initiate it.  This feature adds a mechanism for the site to prompt a sign-in without the user taking any specific action. An unobtrusive non-modal UI allows the user to ignore it if they don't want to sign in, and there is no UI show at all if the user has no credentials available.  This is very similar to what WebAuthn already provides with Conditional UI, but it does not require a sign-in form to be present on the page. That difference allows low-friction sign-in options to be added to pages where sign-in forms would not be appropriate, or would be awkward to add.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 325 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Web Authentication Conditional UI Passive Mode (also known as Ambient Mode or Conditional UI without Autofill) enables web pages lacking sign-in forms to surface unobtrusive passkey suggestions when matching credentials exist. Spearheaded by Chromium with an Origin Trial starting in Chrome 159, the feature extends WebAuthn to streamline opportunistic user authentication across general content pages. Other browser vendors are evaluating the underlying W3C specification proposal (PR #2485) as standards consensus develops.

### Recommendations
- Actionable Advice: Teams should experiment with Passive Mode (\`uiMode: 'passive'\`) within the Chrome Origin Trial or behind runtime flags, using feature detection via \`PublicKeyCredential.getClientCapabilities()\`. Production applications must retain form-based passkey autofill (\`mediation: 'conditional'\`) and explicit sign-in buttons as baseline fallbacks while multi-engine support evolves.
- In active Origin Trial in Chrome 159. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "@jschanck can you propose a position? Chromium has an origin trial planned for M159 to M170...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebAuthn Conditional UI without autofill](https://github.com/WebKit/standards-positions/issues/729) [open]
- **Mozilla:** [Web Authentication: Conditional UI without Autofill](https://github.com/mozilla/standards-positions/issues/1475) [open]

## Web-features Group

*group-level data: web-features [`webauthn`](https://webstatus.dev/features/webauthn), shared with 19 other ChromeStatus features*

- Share of tests passing in the web-features group `webauthn` on [wpt.fyi](https://wpt.fyi/results?q=feature:webauthn) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 68% · Safari 26%; experimental: Chrome 100% · Edge 100% · Firefox 62% · Safari 30%
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/163))

## 📰 Ecosystem Blogs & Articles

- [Web Authentication Conditional UI Passive Mode — Chrome 159 — gendn](https://gendn.dev/v159/web-authentication-conditional-ui-passive-mode) *(gendn.dev)*
  > Web Authentication Conditional UI Passive Mode — Chrome 159 — gendn &larr; Chrome 159 reference &middot; All APIs v159 &middot; webauthn &middot; origin trial Web Authentication Conditional UI Passive Mode Conditional UI Passive Mode (also referred t...
- [Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase](https://chrome-platform-showcase.com/v157/web-authentication-conditional-ui-passive-mode) *(chrome-platform-showcase.com)*
  > Web Authentication Conditional UI Passive Mode — Chrome 157 — chrome platform showcase 'passive' is accepted even with the flag off). - runtime\_enabled\_features.json5: WebAuthenticationAmbient, status "experimental", origin\_trial\_feature\_name "WebAut...
- [Passive sign-in prompt — Web Authentication Conditional UI Passive Mode — Chrome 157](https://chrome-platform-showcase.com/v157/web-authentication-conditional-ui-passive-mode/passive-sign-in-prompt) *(chrome-platform-showcase.com)*
  > Passive sign-in prompt — Web Authentication Conditional UI Passive Mode — Chrome 157 v157 · webauthn · canonical Passive sign-in prompt The canonical call: mediation: 'conditional' plus the new uiMode: 'passive' , fired on a page with no sign-in form...
- [safeguard.sh](https://safeguard.sh/resources/blog/passkey-autofill-conditional-ui-how-it-works-for-developers) *(safeguard.sh)*
  > \*\*Difference from Standard Conditional UI (Autofill):\*\* Traditional WebAuthn Conditional UI relies on form autofill, requiring a login \`&lt;input&gt;\` tag with \`autocomplete="username webauthn"\` Guidance highlights best practices for lifecycle management, ...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*Key Context:\*\* Documented under PR \`#2485\` and Issue \`#2144\` (\*"Allow Conditional Mediation without autofill" / "Explainer: WebAuthn Ambient Signin UI"\*)
- [web.dev](https://web.dev/articles/webauthn-client-capabilities) *(web.dev)*
  > \*\*Key Context:\*\* Articles such as \*"Simpler WebAuthn feature detection"\* and \*"Passkeys Orientation"\* \*\*Summary:\*\* Web developer documentation highlights the shift from modal passkey prompts to conditional/ambient flows
- [chrome.com](https://developer.chrome.com/docs/identity/webauthn-conditional-ui) *(developer.chrome.com)*
  > \*\*Summary:\*\* Web developer documentation highlights the shift from modal passkey prompts to conditional/ambient flows
- [Bootstrapping - passkeys.dev](https://passkeys.dev/docs/use-cases/bootstrapping) *(passkeys.dev)*
  > \*\*Key Context:\*\* Tutorials and reactions regarding modern WebAuthn adoption \*\*Summary:\*\* Industry security blogs detail how Passive/Ambient mode solves the "bootstrapping" problem in passkey adoption
- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11 Nov 2026 08:51:53 -0800 Conta...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor Wed, 11 Nov 2026 12:45:04 -080...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Passive Mode and existing Conditional Mediation are compatible. Credentials can be simultaneously made available in Passive Mode UI and autofill UI with a single JavaScript call, if used on a page with a sign-in form.
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Intent to Experiment: Web Authentication Conditional UI Passive Mode
- [WebAuthn Level 4: Features, Status & Browser Outlook](https://www.corbado.com/blog/webauthn-level-4) *(corbado.com · 2026-09-30T06:01:04)*
  > Ambient UI: &lt;strong&gt;show a lightweight sign-in prompt without requiring a login form&lt;/strong&gt;.
- [WebAuthn Immediate Mediation explained](https://www.corbado.com/blog/webauthn-immediate-mediation) *(corbado.com)*
  > WebAuthn Immediate Mediation explained Free New: the 58-page Authentication Analytics Whitepaper on the 10 login KPIs that matter Download Back to Overview Copy Page Copy Page Copied 🇬🇧 En English WebAuthn Immediate Mediation explained A deep dive ...
- [Quick sign-ins with immediate UI mode \| Modern Web Guidance \| Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/quick-sign-ins) *(developer.chrome.com)*
  > Quick sign-ins with immediate UI mode \| Modern Web Guidance \| Chrome for Developers Skip to main content / English Deutsch Español – América Latina Français Indonesia Italiano Nederlands Polski Português – Brasil Tiếng Việt Türkçe Русский עברית الع...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18003.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Chromestatus Wed, 11 Nov 2026 08:51:53 -...
- [\[blink-dev\] Intent to Prototype: Web Authentication Ambient UI](http://www.mail-archive.com/blink-dev@chromium.org/msg16932.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Authentication Ambient UI Chromestatus Tue, 07 Jul 2026 14:11:22 -0700 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18007.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Web Authentication Conditional UI Passive Mode Mike Taylor Wed, 11 Nov 2026 12:...
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com · 2026-10-27T21:29:04)* *(Cites: `https://chromestatus.com/feature/5068149209825280`)*
  > Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)* *(Cites: `https://github.com/w3c/webauthn/pull/2485`)*
  > I&#x27;ve put up https://&lt;strong&gt;github.com/w3c/webauthn/pull/2485&lt;/strong&gt; with this proposal.

## 📚 Platform Documentation & Specifications

- [Explainer: WebAuthn Ambient Signin UI · w3c/webauthn Wiki · GitHub](https://github.com/w3c/webauthn/wiki/Explainer:-WebAuthn-Ambient-Signin-UI) *(github.com)*
- [w3.org](https://lists.w3.org/Archives/Public/public-webauthn/2026Nov/0056.html) *(lists.w3.org)*
- [webauthn/explainers/conditional-ui.md at main · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/blob/main/explainers/conditional-ui.md) *(github.com)*
- [Web Authentication: Conditional UI without Autofill · Issue #1475 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1475) *(github.com)*
- [Re: \[webauthn\] Allow Conditional Mediation without autofill (#2144) from Ken Buchanan via GitHub on 2026-10-05 (public-webauthn@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-webauthn/2026Oct/0011.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Update Conditional UI without autofill explainer by kenrb · Pull Request #2486 · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/pull/2486) *(github.com)*
- [Update conditional UI without autofill explainer by kenrb · Pull Request #2483 · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/pull/2483) *(github.com)*
- [Add active uiMode to Conditional UI without Autofill explainer by kenrb · Pull Request #2492 · w3c/webauthn · GitHub](https://github.com/w3c/webauthn/pull/2492) *(github.com)*
- [Allow Conditional Mediation without autofill · Issue #2144](https://github.com/w3c/webauthn/issues/2144) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 12 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/5068149209825280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webauthn/blob/main/explainers/conditional-ui-without-autofill.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (2 returned)
  - `"github.com/w3c/webauthn/pull/2485" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Web Authentication Conditional UI Passive Mode" API` — *Core feature API query* (7 returned)
  - `"Web Authentication Conditional UI Passive Mode" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.credentials" OR "sign-in" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Web Authentication Conditional UI Passive Mode" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Web Authentication Conditional UI Passive Mode" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (3 returned)
  - `Web Authentication Conditional UI Passive Mode ambient tutorial guide` — *Searches for community blog posts, tutorials, and practical developer guides explaining how to use Passive Mode or Ambient WebAuthn.* (8 returned)
  - `navigator.credentials.get passkey passive mode conditional mediation code example` — *Finds real-world JavaScript code examples and WebIDL API usage for navigator.credentials.get with passive mode.* (8 returned)
  - `site:github.com/w3c/webauthn conditional-ui-without-autofill.md` — *Locates the official explainer and specification details directly from the W3C WebAuthn GitHub repository.* (8 returned)
  - `"WebAuthn" "Passive Mode" OR "Ambient" sign-in friction ecosystem adoption` — *Measures ecosystem sentiment, developer feedback, and announcements regarding the new WebAuthn passive sign-in enhancement.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 17 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webauthn", shared with 19 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webauthn": Chrome 100% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **7 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068149209825280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068149209825280)
- [Specification](https://github.com/w3c/webauthn/pull/2485)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/532206357)
