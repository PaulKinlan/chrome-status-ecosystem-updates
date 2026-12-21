# Tree-scope animation timeline names 

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

The blink implementation of name matches was based on the flat tree. The CSS working group resolved to make it loosely matched (tree-scope based).    https://github.com/w3c/csswg-drafts/issues/13974  The rationale is to be consistent with name scoping rules for other features like view transitions, and to reduce opportunities for leaking shadow DOM internals.  This was fixed as part of Interop 2026 for scroll-driven animations, but remains behind the experimental flag CSSTreeScopedScrollTimeline.  Scroll-driven animations now ship on Firefox and Safari with tree-scoped timelines.  There is a low risk of a name that previously matched for a timeline, no longer matching.  A usecounter was added (CSSTimelineTreeScopeMismatch) to catch the number of mismatches. This number has remained virtually zero with a brief spike affecting 1.8e-8% of page loads.  The mismatch is due a timeline declared inside shadowDOM being used by an animation outside the shadowDOM, which is no longer permitted per spec.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 70 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Tree-scoped animation timeline name matching aligns Chromium with the CSS Working Group specification by replacing flat-tree lookup with tree-scoped encapsulation. This change prevents named scroll and view timelines declared inside Shadow DOM from leaking to outer scopes, resolving an Interop 2026 priority. With full cross-engine consensus and Chrome shipping it by default in version 161, scroll-driven animations reach complete architectural interoperability across major browsers.

### Recommendations
- Actionable Advice: Audit custom elements to verify that host or outer documents do not attempt to bind to timelines defined internally within shadow roots, which will now fail silently. Outer timelines can still be referenced by shadow descendants, allowing developers to design clean, encapsulated component animations using standard CSS timeline inheritance.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "@smfr it seems like this is not particularly controversial, but for next time please follow https://github.com/WebKit/standards-positions#resolving-an..."
- Standards Activity (Mozilla): Latest discussion from @BorisChiou: "Positive position from me, per Brian's comment, and we have been working on its CSS part already...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Scroll-driven animations](https://github.com/WebKit/standards-positions/issues/152) [closed]
- **Mozilla:** [Scroll-driven Animations](https://github.com/mozilla/standards-positions/issues/347) [closed]

## Web-features Group

*group-level data: web-features [`scroll-driven-animations`](https://webstatus.dev/features/scroll-driven-animations), shared with 5 other ChromeStatus features*

- Share of tests passing in the web-features group `scroll-driven-animations` on [wpt.fyi](https://wpt.fyi/results?q=feature:scroll-driven-animations) (via webstatus.dev) — stable: Chrome 86.8% · Edge 87.7% · Firefox 93.3% · Safari 90%; experimental: Chrome 97.2% · Edge 96.2% · Firefox 92.9% · Safari 93.3%
- **Chrome usage:** 0.088% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/230))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/347))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/152))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192?gate=4961133063700480) *(cr-status.appspot.com)*
  > The CSS Working Group (CSSWG) resolved (via \[Issue #13974\](https://github.com/w3c/csswg-drafts/issues/13974)) to change CSS animation timeline name matching from \*\*flat-tree matching\*\* to \*\*tree-scope matching\*\* (loosely matched) \*\*Encapsulation & Co...
- [appspot.com](https://cr-status.appspot.com/feature/6301748095483904) *(cr-status.appspot.com)*
  > A timeline declared in an \*\*outer tree (e.g., the document host)\*\* can be referenced by descendant Shadow DOM trees A timeline declared \*\*inside a Shadow DOM tree\*\* \*cannot\* be referenced from an outer or sibling tree scope
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > This feature has a dependency on &lt;strong&gt;tree-scoping timeline names&lt;/strong&gt; (https://chromestatus.com/feature/5097864555528192), which is also behind an experimental…
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features/?search=css&new=true) *(polypane.app)*
  > …CSSBackgroundLayerCountIndependence CSS Timeline Scope Global CSSTimelineScopeGlobal &lt;strong&gt;CSS Tree Scoped Scroll Timeline CSSTreeScopedScrollTimeline&lt;/strong&gt;

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 11 planned queries — **2 verified relevant**
  - `"chromestatus.com/feature/5097864555528192" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"www.w3.org/TR/scroll-animations-1" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Tree-scope animation timeline names " API` — *Core feature API query* (1 returned)
  - `"Tree-scope animation timeline names " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "1.8e" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Tree-scope animation timeline names " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Tree-scope animation timeline names " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `CSS "timeline-scope" OR "scroll-timeline-name" "shadow DOM" tutorial` — *Finds developer guides and blog posts explaining how animation timelines interact with Shadow DOM encapsulation and scope.* (8 returned)
  - `"timeline-scope" CSS "scroll-driven animations" shadow root example` — *Discovers real-world CSS code examples using timeline-scope to define scroll-driven animation timelines across shadow tree boundaries.* (8 returned)
  - `CSSTreeScopedScrollTimeline OR CSSTimelineTreeScopeMismatch` — *Searches for Chromium implementation details, bug tracking, and usage metrics for tree-scoped scroll timeline changes.* (2 returned)
  - `site:github.com/w3c/csswg-drafts "timeline-scope" OR "tree-scope" timeline` — *Tracks CSS Working Group discussions and resolutions regarding tree-scope animation timeline matching.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-driven-animations": Chrome 86.8% passing (stable)*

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
