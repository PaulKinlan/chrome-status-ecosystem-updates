# CSS pseudo-class for navigation source element

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Selects the element that initiated the navigation, whether it's a link/button/form. The element stays selected throughout the navigation.

### Motivation

The main motivation for this comes from view transitions. This gives author a way to visually indicate a relationship between the navigation source (form/button) and the process of the navigation, e.g. expanding a thumbnail using an animation.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-11-02; footprint 250 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`:navigation-source\` CSS pseudo-class allows developers to select and style the specific DOM element—such as a link, button, or form submit—that initiated a page navigation while that navigation is active. Driven primarily by cross-document View Transitions, it simplifies contextual styling and view transition snapshot matching without requiring manual JavaScript state tracking. Chrome enabled the feature by default in Chrome 156, though ecosystem implementation remains in its early stages while other browser engines review the specification.

### Recommendations
- Actionable Advice: Web development teams should treat \`:navigation-source\` as a progressive enhancement, using standard fallback styles for non-supporting browsers while styling active navigation triggers in Chromium. Teams can safely adopt it today to enhance View Transitions, provided critical navigation functionality does not depend on the pseudo-class.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS :navigation-source pseudo-class](https://github.com/WebKit/standards-positions/issues/715) [open]
- **Mozilla:** [CSS \`:navigation-source\` pseudo-class](https://github.com/mozilla/standards-positions/issues/1447) [open]

## 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-navigation-source-pseudo-class) *(alexanderburgos.netlify.app)*
  > It matches the specific HTML element (such as an \`&lt;a&gt;\`, \`&lt;area&gt;\`, \`&lt;form&gt;\`, \`&lt;button&gt;\`, or \`&lt;input type="submit"&gt;\`) that initiated the current page navigation \*\*Behavior\*\*: The element remains matched and styled for the entire duration of the navigat...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*"New to the Web Platform" (Chrome 156 Update)\*\*: web.dev highlighted the official implementation of \`:navigation-source\` in Chromium browsers The announcement emphasized its core value proposition: selecting and maintaining styles on the link, butt...
- [CSS Navigation Matching, Early Days \| CSS-Tricks](https://css-tricks.com/css-navigation-matching-early-days) *(css-tricks.com)*
  > \*\*CSS-Tricks ("CSS Navigation Matching, Early Days")\*\*: Explored the spec draft, tracking the evolution of the pseudo-class name (originally drafted as \`:nav-source\` before standardizing as \`:navigation-source\`) The article highlights how \`:navigatio...
- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02:53:34 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2026 14:35:35 -0700 Oh very coo...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 09 Sep 2026 00:05:38 -0700 LGTM...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17397.html) *(mail-archive.com)*
  > …Specification &lt;strong&gt;https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class&lt;/strong&gt; Summary Selects the element that initiated the navigation, whether…
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;Selects the element that initiated the navigation, whether it&#x27;s a link/button/form&lt;/strong&gt;. The element stays selected throughout the navigation.
- [【CSS】リンクやボタンをクリックしてから遷移が終わるまでのスタイルつけられる！！ :navigation-source #HTML - Qiita](https://qiita.com/degudegu2510/items/60891e6436d8f5a9f618) *(qiita.com · 2026-12-04T22:03:42)*
  > しかし、CSS Navigation Module Level 1 で :&lt;strong&gt;navigation-source 擬似クラスが追加され&lt;/strong&gt;、ナビゲーションを始めたリンクやボタンに、遷移が終わるまでスタイルをつけられるようになりました。
- [CSS Navigation Matching, Early Days – blog.aimactgrow.com](https://blog.aimactgrow.com/css-navigation-matching-early-days) *(blog.aimactgrow.com · 2026-08-19T15:52:13)*
  > However if I’m understanding proper, that’s to &lt;strong&gt;match the particular factor that triggers the transition&lt;/strong&gt;.
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > When using the View Transitions API, &lt;strong&gt;use the :navigation-source pseudo-class to style the element that initiated the navigation&lt;/strong&gt;, such as…
- [CSS :navigation-sourceで遷移元のリンクやフォームを選ぶ](https://techinnovateit.com/css-navigation-source-pseudo-class) *(techinnovateit.com · 2026-10-20T20:23:28)*
  > · &lt;strong&gt;form:navigation-source, button:navigation-source&lt;/strong&gt; { outline: 2px solid…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02:53:34 -0700 Contact...
- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com · 2026-09-03T09:32:09)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed o...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2026 14:35:35 -0700 O...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 09 Sep 2026 00:05:38 ...
- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com · 2025-02-28T12:59:38)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > \[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You si...
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com · 2026-08-04T13:36:50)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > Specification &lt;strong&gt;https://drafts.csswg.org/css-navigation-1&lt;/strong&gt; Explainer…
- [CSS Navigation Matching · Issue #1440 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1440) *(github.com · 2026-08-04T13:42:00)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > Specification title CSS Navigation Matching Specification or proposal URL (if available) &lt;strong&gt;https://drafts.csswg.org/css-navigation-1&lt;/strong&gt;/…
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com · 2026-08-25T08:30:57)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...

## 📚 Platform Documentation & Specifications

- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com)*
- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com)*
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com)*
- [CSS Navigation Matching · Issue #1440 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1440) *(github.com)*
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com)*
- [Weekly hardening: v156 coverage + MDN-shape upgrades by PaulKinlan · Pull Request #17 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/17) *(github.com)*
- [Weekly hardening: v156+ coverage pages (MDN-shape) and upgrades by PaulKinlan · Pull Request #16 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/16) *(github.com)*
- [Weekly hardening: build 11 missing feature demos, fill current-channel critiques, goal-setting fixes by PaulKinlan · Pull Request #21 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/21) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [:navigation-source · Issue #973 · web-platform-dx/developer-signals · GitHub](https://github.com/web-platform-dx/developer-signals/issues/973) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/6327898878377984" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-navigation-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS pseudo-class for navigation source element" API` — *Core feature API query* (8 returned)
  - `"CSS pseudo-class for navigation source element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"pseudo-class" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS pseudo-class for navigation source element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS pseudo-class for navigation source element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `":navigation-source" OR "navigation source pseudo-class" "view transitions"` — *Find developer tutorials and guides explaining how to use the navigation source pseudo-class alongside View Transitions.* (8 returned)
  - `":navigation-source" CSS pseudo-class syntax example` — *Locate explicit CSS code snippets and syntax usage for matching the navigation initiating element.* (6 returned)
  - `"navigation source pseudo-class" OR "css-navigation-1" site:chromestatus.com OR "Intent to"` — *Track browser vendor implementation intents and standardization status for the navigation source pseudo-class.* (1 returned)
  - `site:github.com/w3c/csswg-drafts OR site:github.com/WICG "navigation-source" OR "css-navigation-1"` — *Discover CSSWG and WICG specification discussions, issues, and explainer feedback regarding the navigation source feature.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 4 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6327898878377984)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6327898878377984)
- [Specification](https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/530210946)
