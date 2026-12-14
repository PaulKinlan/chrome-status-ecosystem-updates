# Tree-scope animation timeline names 

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

The blink implementation of name matches was based on the flat tree. The CSS working group resolved to make it loosely matched (tree-scope based).    https://github.com/w3c/csswg-drafts/issues/13974  The rationale is to be consistent with name scoping rules for other features like view transitions, and to reduce opportunities for leaking shadow DOM internals.  This was fixed as part of Interop 2026 for scroll-driven animations, but remains behind the experimental flag CSSTreeScopedScrollTimeline.  Scroll-driven animations now ship on Firefox and Safari with tree-scoped timelines.  There is a low risk of a name that previously matched for a timeline, no longer matching.  A usecounter was added (CSSTimelineTreeScopeMismatch) to catch the number of mismatches. This number has remained virtually zero with a brief spike affecting 1.8e-8% of page loads.  The mismatch is due a timeline declared inside shadowDOM being used by an animation outside the shadowDOM, which is no longer permitted per spec.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 230 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Tree-scoped animation timeline name matching brings Chromium into full alignment with the CSS Working Group specification by resolving scroll and view timeline identifiers based on shadow tree scope rather than flat tree structure. Enabled by default in Chrome 161 as part of Interop 2026, this change ensures robust Shadow DOM encapsulation and matches behavior already shipped in Firefox and Safari. Chromium telemetry confirmed virtually zero impact on existing web content, completing full cross-engine consensus for scroll-driven animation scoping.

### Recommendations
- Actionable Advice: Web development teams can confidently construct scroll-driven animations inside Shadow DOM roots knowing that scope boundaries are consistently enforced across all major browser engines. If an outer element legitimately needs to reference a timeline declared inside a shadow root, authors should expose it explicitly using standard scoping mechanisms like \`timeline-scope\` on ancestor host elements.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."
- Standards Activity (Mozilla): Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Scroll-driven animations](https://github.com/WebKit/standards-positions/issues/152) [closed]
- **Mozilla:** [Scroll-driven Animations](https://github.com/mozilla/standards-positions/issues/347) [closed]

## Web-features Group

*group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-driven-animations` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-driven-animations) (via webstatus.dev) — stable: Chrome 87.6% · Edge 88.5% · Firefox 93.3% · Safari 81.2%; experimental: Chrome 96.2% · Edge 97.6% · Firefox 93.8% · Safari 92.8%
- **Chrome usage:** 0.087% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/230))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/347))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/152))

## 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://chromestatus.com/feature/5097864555528192?gate=6087032970543104) *(chromestatus.com)*
  > Chrome Platform Status
- [appspot.com](https://cr-status.appspot.com/feature/6301748095483904) *(cr-status.appspot.com)*
  > This caused architectural discrepancies where animations in an outer document could inadvertently access timeline identifiers declared inside an encapsulated Shadow DOM tree An element inside a shadow tree can reference timelines defined in an outer/...
- [chrome.com](https://developer.chrome.com/docs/css-ui/css-names) *(developer.chrome.com)*
  > An element inside a shadow tree can reference timelines defined in an outer/ancestor scope, but an outer element cannot reach into a shadow root to consume a shadow-internal timeline \*\*Security & Encapsulation Rationale:\*\* This change prevents Shadow...
- [chrome.com](https://developer.chrome.com/discover) *(developer.chrome.com)*
  > \*\*Focus:\*\* Deep dive into how author-defined identifiers (\`@keyframes\`, \`container-name\`, \`anchor-name\`, \`scroll-timeline-name\`, \`view-timeline-name\`) behave across Shadow DOM boundaries
- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192/activity) *(cr-status.appspot.com)*
  > \*\*Key Takeaway:\*\* Chromium engineers (Kevin Ellis et al.) detailed the transition away from flat-tree matching to loose tree-scope matching
- [googlesource.com](https://chromium.googlesource.com/chromium/src.git/+/HEAD/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > The deprecation/cleanup of the \`CSSTreeScopedScrollTimeline\` runtime flag
- [polypane.app](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > \*\*Focus:\*\* Resolving scope resolution conflicts in \`scroll-animations-1\` This was coordinated alongside discussions on making timeline names more accessible by default without breaking encapsulation
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > The CSSWG affirmed that timeline names must act as standard tree-scoped references
- [appspot.com](https://cr-status.appspot.com/feature/6259062047113216?gate=6544071547027456) *(cr-status.appspot.com)*
  > This was coordinated alongside discussions on making timeline names more accessible by default without breaking encapsulation \*\*Key Takeaway:\*\* Features like Polypane tracked \`CSSTreeScopedScrollTimeline\` and \`CSSTimelineScopeGlobal\` as prerequisites...
- [webkit.org](https://planet.webkit.org) *(planet.webkit.org)*
  > \*\*Focus:\*\* Interoperability and timeline resolution in WebKit \*\*Key Takeaway:\*\* Recent WebKit release notes (e.g., Safari Technology Preview releases 255–258) highlight fixes ensuring tree-scoped resolution matches standard specifications, including ...
- [Anonymous vs Named Scroll Timelines \| CSS Scroll-Driven](https://www.css-scroll-driven.com/scroll-driven-view-transition-implementation-patterns/named-timelines-timeline-scope/anonymous-vs-named-scroll-timelines) *(css-scroll-driven.com · 2026-07-06T00:00:00)*
  > …grow linear both; animation-timeline: --page-scroll; } &lt;strong&gt;Add timeline-scope only if a consumer is not a descendant of the scroller&lt;/strong&gt;.
- [CSS Scroll-Driven Animations: A Comprehensive Guide to scroll() and view() · Learn Programming Easily](https://articles.htunaungkyaw.online/articles/css-scroll-driven-animations-a-comprehensive-guide-to-scroll-and-view) *(articles.htunaungkyaw.online · 2026-07-04T00:00:00)*
  > Named timelines face a &lt;strong&gt;limitation: they&#x27;re only visible to descendant elements in the DOM tree&lt;/strong&gt;.
- [How animation-timeline: scroll() Replaces Scroll JavaScript - Agustin Barrientos](https://agustinbarrientos.com/writing/senior-eye/animation-timeline-scroll) *(agustinbarrientos.com · 2026-07-20T15:00:00)*
  > The demo’s code panel spells the three moving parts out, &lt;strong&gt;scroll-timeline: --name on each scroller, timeline-scope on a common ancestor&lt;/strong&gt;…
- [CSS timeline-scope – josh](https://joshcoast.com/notes/css-timeline-scope) *(joshcoast.com)*
  > A couple of useful details: &lt;strong&gt;timeline-scope can accept an individual timeline name, multiple comma-separated names, or all&lt;/strong&gt;. Its default value is none.
- [Scroll-driven Animations - CSS Working Group Editor Drafts](https://drafts.csswg.org/scroll-animations) *(drafts.csswg.org)*
  > Specifies that all timeline names defined by this element or its flat &lt;strong&gt;tree&lt;/strong&gt; descendants—​whose scope is not already limited by a descendant using &lt;strong&gt;timeline-scope&lt;/strong&gt;—​to be in scope only for…

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/w3c/csswg-drafts/issues/8915) *(github.com)*
- [Scroll-linked Animations](https://www.w3.org/TR/2022/WD-scroll-animations-1-20221208) *(w3.org)*
- [\[scroll-animations-1\] Global timeline scope · Issue #1373 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1373) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #632 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/632) *(github.com)*
- [\[css-view-transitions-1\] Should view transition names be tree scoped? · Issue #10145 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10145) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 12 planned queries — **9 verified relevant**
  - `"chromestatus.com/feature/5097864555528192" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"www.w3.org/TR/scroll-animations-1" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Tree-scope animation timeline names " API` — *Core feature API query* (0 returned)
  - `"Tree-scope animation timeline names " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "1.8e" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Tree-scope animation timeline names " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Tree-scope animation timeline names " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"scroll-timeline-name" ("shadow DOM" OR "shadow root") "timeline-scope"` — *Finds CSS code snippets and implementation patterns demonstrating timeline scoping and shadow DOM encapsulation.* (8 returned)
  - `"scroll-driven animations" "shadow DOM" (tree-scoped OR "timeline scoping")` — *Searches for developer guides and articles explaining how scroll animation timelines interact across shadow DOM boundaries.* (6 returned)
  - `("CSSTreeScopedScrollTimeline" OR "tree-scoped timelines") ("Interop" OR "Chrome" OR "WebKit")` — *Surfaces browser release notes, Interop milestones, and vendor implementation status for tree-scoped animation names.* (0 returned)
  - `site:github.com/w3c/csswg-drafts "scroll-timeline" ("tree-scoped" OR "loose matching" OR "flat tree")` — *Retrieves CSS Working Group discussions, resolutions, and issue threads debating timeline name resolution rules.* (7 returned)
  - `"timeline-scope" ("scroll-timeline" OR "view-timeline") ("example" OR "guide")` — *Locates practical examples and guides detailing the timeline-scope CSS property to resolve animations across DOM scopes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-driven-animations": Chrome 87.6% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 7 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5097864555528192)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5097864555528192)
- [Specification](https://www.w3.org/TR/scroll-animations-1/#timeline-scoping)
- [Chromium Tracking Bug](http://crbug.com/593089827)
