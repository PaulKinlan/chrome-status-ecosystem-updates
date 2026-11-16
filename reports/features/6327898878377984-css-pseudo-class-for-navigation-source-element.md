# CSS pseudo-class for navigation source element

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Selects the element that initiated the navigation, whether it's a link/button/form. The element stays selected throughout the navigation.

### Motivation

The main motivation for this comes from view transitions. This gives author a way to visually indicate a relationship between the navigation source (form/button) and the process of the navigation, e.g. expanding a thumbnail using an animation.

## Ecosystem Status

- **Momentum:** High (+160 points since 2026-10-19; footprint 250 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`:navigation-source\` CSS pseudo-class, enabled in Chromium 156 as part of the W3C CSS Navigation Matching specification, exposes the Navigation API's \`sourceElement\` property directly in stylesheets. It allows authors to style elements initiating navigations—such as links, forms, and submit buttons—throughout the duration of an active navigation. While Chromium leads implementation, Safari and Firefox are currently reviewing the underlying specification in standards position discussions.

### Recommendations
- Actionable Advice: Web development teams should adopt \`:navigation-source\` today as a progressive enhancement for enhancing view transitions and visual loading feedback in Chromium browsers. Ensure styles fall back gracefully in unsupported engines so core site navigation remains fully functional.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @noamr: "&gt; \[@noamr\](https://github.com/noamr) I guess the main use case is view-transitions, right? Doesn't seem particularly complicated I suppose  Right, but..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS :navigation-source pseudo-class](https://github.com/WebKit/standards-positions/issues/715) [open]
- **Mozilla:** [CSS \`:navigation-source\` pseudo-class](https://github.com/mozilla/standards-positions/issues/1447) [open]

## 📰 Ecosystem Blogs & Articles

- [CSS Navigation Matching, Early Days \| CSS-Tricks](https://css-tricks.com/css-navigation-matching-early-days) *(css-tricks.com)*
  > The Web Platform feature in question is the \*\*\`:navigation-source\`\*\* CSS pseudo-class (part of the \[CSS Navigation Matching Module Level 1\](https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class) specification) \*\*Context:\*\* CSS-Tri...
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-navigation-source-pseudo-class) *(alexanderburgos.netlify.app)*
  > \*\*What it does:\*\* \`:navigation-source\` selects any triggering element—such as links (\`&lt;a&gt;\`, \`&lt;area&gt;\`), buttons (\`&lt;button&gt;\`), forms (\`&lt;form&gt;\`), or submit inputs (\`&lt;input type="submit"&gt;\`)—that initiates an outgoing page navigation \*\*Behavior:\*\* The sel...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Behavior:\*\* The selected element retains its matched \`:navigation-source\` state throughout the entire lifetime/duration of the navigation \*\*Context:\*\* In the official release notes for \*\*Chrome 156 / Microsoft Edge 156\*\*, \`:navigation-source\` was h...
- [microsoft.com](https://learn.microsoft.com/th-th/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com)*
  > \*\*Context:\*\* In the official release notes for \*\*Chrome 156 / Microsoft Edge 156\*\*, \`:navigation-source\` was highlighted as a major CSS addition \*\*Key Insights:\*\* The release announcements focus on browser support and core behavior
- [daily.dev](https://daily.dev/posts/css-navigation-matching-early-days-wqzz57pet) *(daily.dev)*
  > \*\*Context:\*\* CSS-Tricks explored \`:navigation-source\` within the larger context of the \*CSS Navigation Matching\* specification (\`css-navigation-1\`) The article explains how \`:navigation-source\` fits alongside \`@location\` and \`@navigation\` at-rules to...
- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02:53:34 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2026 14:35:35 -0700 Oh very coo...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 09 Sep 2026 00:05:38 -0700 LGTM...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17397.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Yoav Weiss (@Shopify) Wed, 09 Sep 2026 03:47:22 -0700 ...
- [Google Chrome 156.0 (158.0 Bêta, 159.0 Dev & Canary) — n’1fo\[r-matik\]](https://www.n1fo.fr/telechargements/navigateurs-internet/google-chrome) *(n1fo.fr)*
  > Remove FencedFrame element and window.fence APIs · Avoid caching module failures · Compression dictionary transport Updates · CSS pseudo-class for navigation source element · CSS random() function · IndexedDB: SQLite backend · Single-axis scroll cont...
- [The Evolution of Declarative Web Architecture: A Comprehensive Analysis of the CSS Navigation Module Level 1 and Cross-Document View Transitions – Site SEO Score](https://siteseoscore.com/the-evolution-of-declarative-web-architecture-a-comprehensive-analysis-of-the-css-navigation-module-level-1-and-cross-document-view-transitions) *(siteseoscore.com)*
  > @navigation (between: --home and ... (slated for potential renaming to :navigation-source in ongoing W3C GitHub discussions) &lt;strong&gt;matches the exact DOM element that initiated the navigation&lt;/strong&gt;—be it a hyperlink, an image, a button, or a cont...
- [The Evolution of Declarative Web Architecture: A Deep Dive into the CSS Navigation Module Level 1 and Cross-Document View Transitions – ZizzMedia](https://zizzmedia.com/the-evolution-of-declarative-web-architecture-a-deep-dive-into-the-css-navigation-module-level-1-and-cross-document-view-transitions) *(zizzmedia.com)*
  > This nested structure translates to a powerful instruction: &quot;When navigating between the home page and the detail page, precisely at the moment of departure from the home page, select the specific source element and assign it a view-transition-n...
- [CSS Navigation Matching, Early Days – Ohh Rex Dino Design](https://o-rex.com/css-navigation-matching-early-days) *(o-rex.com · 2026-08-19T14:44:41)*
  > The way I read it, it says, “when you’re navigating between --home and --detail and you’re starting ‘at’ --home, select this element and give it this view transition name.” In other words, it happens at the very, very beginning (or end, I suppose) of...
- [CSS Navigation Matching, Early Days - React JS Software](https://reactjsnotes.online/css-navigation-matching-early-days) *(reactjsnotes.online · 2026-08-21T07:19:21)*
  > The way I read it, it says, “when you’re navigating between --home and --detail and you’re starting ‘at’ --home, select this element and give it this view transition name.” In other words, it happens at the very, very beginning (or end, I suppose) of...
- [CSS Navigation Matching, Early Days](https://cpanelplus.net/css-navigation-matching-early-days) *(cpanelplus.net · 2026-08-19T14:44:41)*
  > And what about that :nav-source pseudo (which may be renamed to :navigation-source)? Again, gotta wrap my head around it all. But if I am understanding right, that’s to match the specific element that triggers the transition. It’s the source of the n...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Chromestatus Thu, 03 Sep 2026 02:53:34 -0700 Contact...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17393.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6327898878377984`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Rick Byers Tue, 08 Sep 2026 14:35:35 -0700 O...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17395.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Philip Jägenstedt Wed, 09 Sep 2026 00:05:38 ...
- [Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element](http://www.mail-archive.com/blink-dev@chromium.org/msg17397.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md#link-matching`)*
  > Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS pseudo-class for navigation source element Yoav Weiss (@Shopify) Wed, 09 Sep 2026 03:47...
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com · 2026-08-04T13:36:50)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > https://&lt;strong&gt;drafts.csswg.org/css-navigation-1&lt;/strong&gt; · https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md ·
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com · 2026-08-25T08:30:57)* *(Cites: `https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class`)*
  > CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WebKit/standards-positions/issues/715) *(github.com)*
- [\[css-navigation-1\] Add pseudo-class selector to target the element that initiated the outgoing navigation · Issue #11801 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11801) *(github.com)*
- [Other Spec Review: CSS navigation-based styling · Issue #1253 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1253) *(github.com)*
- [CSS \`:navigation-source\` pseudo-class · Issue #1447 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1447) *(github.com)*
- [Weekly hardening: build 11 missing feature demos, fill current-channel critiques, goal-setting fixes by PaulKinlan · Pull Request #21 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/21) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [CSS Navigation Matching · Issue #1440 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1440) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/6327898878377984" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-navigation-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS pseudo-class for navigation source element" API` — *Core feature API query* (6 returned)
  - `"CSS pseudo-class for navigation source element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"pseudo-class" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS pseudo-class for navigation source element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS pseudo-class for navigation source element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"navigation source" pseudo-class CSS "view transitions"` — *Find developer guides and tutorials explaining how to use the navigation source pseudo-class with view transitions.* (8 returned)
  - `"navigation source" OR "navigation-source" pseudo-class CSS spec syntax` — *Locate code examples and CSS syntax specifications for targeting navigation source elements.* (8 returned)
  - `"navigation source" pseudo-class site:chromestatus.com OR site:caniuse.com OR "Intent to"` — *Track browser implementation status and intent to ship announcements across browser engines.* (1 returned)
  - `site:github.com/w3c/csswg-drafts OR site:github.com/WICG "navigation source"` — *Search standards discussions and GitHub issues regarding the navigation source pseudo-class specification.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6327898878377984)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6327898878377984)
- [Specification](https://drafts.csswg.org/css-navigation-1/#navigation-source-pseudo-class)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/530210946)
