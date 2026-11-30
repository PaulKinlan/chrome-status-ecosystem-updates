# CSS pseudo-class for navigation source element

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Selects the element that initiated the navigation, whether it's a link/button/form. The element stays selected throughout the navigation.

### Motivation

The main motivation for this comes from view transitions. This gives author a way to visually indicate a relationship between the navigation source (form/button) and the process of the navigation, e.g. expanding a thumbnail using an animation.

## Ecosystem Status

- **Momentum:** Moderate (+130 points since 2026-11-02; footprint 280 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`:navigation-source\` CSS pseudo-class, defined in the W3C CSS Navigation Matching specification, allows authors to target and style the HTML element (such as a link, button, or form) that initiated an outgoing navigation throughout its active duration. Shipped by default in Chromium 156, the feature addresses key pain points around cross-document View Transitions and zero-JavaScript pending loading indicators. However, overall ecosystem interoperability remains limited as WebKit and Gecko have not yet implemented the standard.

### Recommendations
- Actionable Advice: Development teams should adopt \`:navigation-source\` strictly as a progressive enhancement for declarative View Transition styling and pending UI states. Ensure core navigation experience and loading indicators remain fully functional in non-Chromium browsers using traditional fallbacks.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS :navigation-source pseudo-class](https://github.com/WebKit/standards-positions/issues/715) [open]
- **Mozilla:** [CSS \`:navigation-source\` pseudo-class](https://github.com/mozilla/standards-positions/issues/1447) [open]

## 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-navigation-source-pseudo-class) *(alexanderburgos.netlify.app)*
  > The \*\*\`:navigation-source\`\*\* CSS pseudo-class (defined in the W3C \*CSS Navigation Matching\* specification) allows developers to select and style the HTML element (such as an \`&lt;a&gt;\`, \`&lt;button&gt;\`, \`&lt;form&gt;\`, \`&lt;input type="submit"&gt;\`, or \`&lt;area&gt;\`) that init...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Chrome 156 Release & Platform Status (October 2026):\*\* Chrome and Edge 156 officially introduced support for \`:navigation-source\` \*\*Chromium (Chrome/Edge 156):\*\* Full support enabled
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com)*
  > \*\*Chrome 156 Release & Platform Status (October 2026):\*\* Chrome and Edge 156 officially introduced support for \`:navigation-source\` \*\*Chromium (Chrome/Edge 156):\*\* Full support enabled
- [chromestatus.com](https://chromestatus.com/feature/6327898878377984?gate=6247925882683392) *(chromestatus.com)*
  > Chrome Platform Status highlights its primary motivation: allowing authors to visually connect navigation sources (forms, buttons, links) to the navigation process and view transition effects natively
- [CSS Navigation Matching, Early Days \| CSS-Tricks](https://css-tricks.com/css-navigation-matching-early-days) *(css-tricks.com)*
  > important #20":\*\* CSS-Tricks covered the feature's evolution from initial draft names (such as \`:nav-source\`) to \`:navigation-source\` alongside \`@navigation\` at-rules They discussed how it solves the long-standing issue of identifying \*which\* link or...
- [css-tricks.com](https://css-tricks.com/whats-important-20) *(css-tricks.com)*
  > important #20":\*\* CSS-Tricks covered the feature's evolution from initial draft names (such as \`:nav-source\`) to \`:navigation-source\` alongside \`@navigation\` at-rules
- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02:53:34 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2026 14:35:35 -0700 Oh very coo...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17397.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Yoav Weiss (@Shopify) Wed, 09 Sep 2026 03:47:22 -0700 ...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 09 Sep 2026 00:05:38 -0700 LGTM...
- [Google Chrome 156.0 (158.0 Bêta, 159.0 Dev & Canary) — n’1fo\[r-matik\]](https://www.n1fo.fr/telechargements/navigateurs-internet/google-chrome) *(n1fo.fr)*
  > Remove FencedFrame element and window.fence APIs · Avoid caching module failures · Compression dictionary transport Updates · CSS pseudo-class for navigation source element · CSS random() function · IndexedDB: SQLite backend · Single-axis scroll cont...
- [CSS Navigation Matching, Early Days](https://cpanelplus.net/css-navigation-matching-early-days) *(cpanelplus.net · 2026-08-19T14:44:41)*
  > But if I am understanding right, that’s to match the specific element that triggers the transition. It’s the source of the navigation, be it a link, image, div, or whatever element. I didn’t see anything in the spec draft about a corresponding pseudo...
- [CSS Navigation Matching, Early Days - React JS Software](https://reactjsnotes.online/css-navigation-matching-early-days) *(reactjsnotes.online · 2026-08-21T07:19:21)*
  > But if I am understanding right, that’s to match the specific element that triggers the transition. It’s the source of the navigation, be it a link, image, div, or whatever element. I didn’t see anything in the spec draft about a corresponding pseudo...
- [CSS Navigation Matching, Early Days – blog.aimactgrow.com](https://blog.aimactgrow.com/css-navigation-matching-early-days) *(blog.aimactgrow.com · 2026-08-19T15:52:13)*
  > The way in which I learn it, it says, “once you’re navigating between --home and --detail and also you’re beginning ‘at’ --home, choose this factor and provides it this view transition identify.” In different phrases, it occurs on the very, very star...
- [CSS Navigation Matching, Early Days – Ohh Rex Dino Design](https://o-rex.com/css-navigation-matching-early-days) *(o-rex.com · 2026-08-19T14:44:41)*
  > But if I am understanding right, that’s to match the specific element that triggers the transition. It’s the source of the navigation, be it a link, image, div, or whatever element. I didn’t see anything in the spec draft about a corresponding pseudo...
- [Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/ciu/index) *(caniuse.com)*
  > :is() CSS pseudo-class · :lang() :modal · :navigation-source · :nth-child() :nth-of-type() pseudo-classes · :open · :optional CSS pseudo-class · :placeholder-shown CSS pseudo-class · :root · :scope (pseudo-class) :state() :target · :user-valid and :u...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02:53:34 -0700 Contact...
- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com · 2026-09-03T09:32:09)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed o...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2026 14:35:35 -0700 O...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17397.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Yoav Weiss (@Shopify) Wed, 09 Sep 2026 03:47...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 09 Sep 2026 00:05:38 ...
- [\[css-navigation-1\] Secure way to expose current document URL to CSS · Issue #14266 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14266) *(github.com · 2026-08-04T13:54:09)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > Note that allowing matches based on navigation URL is not the same as exposing it, as the author has to &quot;guess&quot; URL patterns and match them during navigations (which CSS cannot initiate). See https://&lt;strong&gt;drafts.csswg.org/css-n...
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com · 2026-08-04T13:36:50)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > https://&lt;strong&gt;drafts.csswg.org/css-navigation-1&lt;/strong&gt; · https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md ·
- [CSS Navigation Matching · Issue #1440 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1440) *(github.com · 2026-08-04T13:42:00)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > Specification title CSS Navigation Matching Specification or proposal URL (if available) &lt;strong&gt;https://drafts.csswg.org/css-navigation-1/&lt;/strong&gt; Explainer URL (if available) https://github.com/WICG/declarative-partial-updates/blob/main/...
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com · 2026-08-25T08:30:57)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...

## 📚 Platform Documentation & Specifications

- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/715) *(github.com)*
- [CSS Navigation · Issue #4301 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4301) *(github.com)*
- [\[css-navigation-1\] Secure way to expose current document URL to CSS · Issue #14266 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14266) *(github.com)*
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com)*
- [CSS Navigation Matching · Issue #1440 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1440) *(github.com)*
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com)*
- [Weekly hardening: v156 coverage + MDN-shape upgrades by PaulKinlan · Pull Request #17 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/17) *(github.com)*
- [Weekly hardening: v156+ coverage pages (MDN-shape) and upgrades by PaulKinlan · Pull Request #16 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/16) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 61 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/6327898878377984" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-navigation-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS pseudo-class for navigation source element" API` — *Core feature API query* (7 returned)
  - `"CSS pseudo-class for navigation source element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"pseudo-class" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS pseudo-class for navigation source element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS pseudo-class for navigation source element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"navigation source" "view transitions" CSS pseudo class tutorial OR guide` — *Find blog posts and guides illustrating how to use the navigation source pseudo-class with view transitions.* (4 returned)
  - `":navigation-source" OR "navigation source" CSS pseudo-class spec example` — *Search for CSS code examples and specification details demonstrating the syntax of the navigation source pseudo-class.* (8 returned)
  - `"navigation source" pseudo-class site:chromestatus.com OR "Intent to" OR site:caniuse.com` — *Track browser implementation status, standards signals, and browser support for the navigation source feature.* (2 returned)
  - `"navigation source" OR "link-matching" site:github.com/WICG OR site:github.com/w3c/csswg-drafts` — *Discover WICG explainers, CSSWG issue discussions, and developer sentiment around navigation source element matching.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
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
