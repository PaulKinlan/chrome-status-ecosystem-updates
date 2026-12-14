# Make timeline names global by default

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

The currently shipped blink Implementation does not fully follow the spec.  The CSS working group resolved to make names global by default along with steps for resolving conflicts.  https://github.com/w3c/csswg-drafts/issues/12581  RESOLVED: change timeline scoping to be global by default (like anchor names), and have triggers do the same RESOLVED: change timeline clash resolution to use last in tree order RESOLVED: When multiple elements declare clashing trigger names, the last in tree order wins (matching anchorpos and now timelines) RESOLVED: if a name is multiple in one property, last wins; if a name is defined by both event and timeline, event wins (because it's alphabetically earlier)  These issues have been resolved as part of Interop 2026 for scroll-animations, where the implementation is behind a flag (CSSTimelineScopeGlobal) that is currently marked experimental. This feature has a dependency on tree-scoping timeline names (https://chromestatus.com/feature/5097864555528192), which is also behind an experimental flag (CSSTreeScopedScrollTimeline).

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 120 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS Working Group resolved to make scroll and view timeline names global by default within their tree scope, resolving naming collisions using last-in-tree-order semantics to match CSS Anchor Positioning and Animation Triggers. This specification update eliminates the previous ancestor 'hoisting' ceremony and inverts the role of the timeline-scope property so that it now functions as a boundary to restrict visibility to a subtree. With inclusion under Interop 2026 and active rollouts in Blink, Gecko, and WebKit, the feature establishes cross-engine consistency for dashed-ident name resolution across modern CSS APIs.

### Recommendations
- Actionable Advice: Teams authoring scroll-driven animations can test global timeline lookup behind experimental browser flags, but should maintain unique dashed-ident naming schemes to prevent inadvertent collisions resolved by document tree order. Until global scoping reaches broad Baseline availability across all stable browser channels, continue testing progressive enhancement and review existing timeline-scope rules to ensure they do not unintentionally constrict elements under the inverted model.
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

- [appspot.com](https://img336-dot-cr-status.appspot.com/feature/6259062047113216) *(img336-dot-cr-status.appspot.com)*
  > The CSS Working Group (CSSWG) addressed this inconsistency in \*\*Issue #12581\*\* To align with the mental model of \*\*CSS Anchor Positioning\*\* (\`anchor-name\`) and the forthcoming \*\*Animation Triggers\*\* specification, the WG resolved
- [chromestatus.com](https://chromestatus.com/feature/5097864555528192?gate=6087032970543104) *(chromestatus.com)*
  > \*\*Global by Default:\*\* Timeline names are visible globally within their tree scope (document or shadow root) \*\*Encapsulation Dependency:\*\* Timeline names respect Shadow DOM boundaries via tree-scoping (\`CSSTreeScopedScrollTimeline\`), preventing shado...
- [appspot.com](https://img624-dot-cr-status.appspot.com/feature/6259062047113216) *(img624-dot-cr-status.appspot.com)*
  > \*\*Encapsulation Dependency:\*\* Timeline names respect Shadow DOM boundaries via tree-scoping (\`CSSTreeScopedScrollTimeline\`), preventing shadow DOM internals from leaking
- [Scroll-driven Animations - CSS Working Group Editor Drafts](https://drafts.csswg.org/scroll-animations) *(drafts.csswg.org)*
  > &lt;strong&gt;Timeline names are global by default&lt;/strong&gt;: An element referring to a named scroll progress timeline or view progress timeline can find a target timeline defined on itself, defined on an element…

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/w3c/csswg-drafts/issues/12581) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #1373 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1373) *(github.com)*
- [github.com](https://github.com/mdn/content/issues/46197) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/13364) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #632 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/632) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **3 verified relevant**
  - `"chromestatus.com/feature/6259062047113216" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"www.w3.org/TR/scroll-animations-1" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Make timeline names global by default" API` — *Core feature API query* (0 returned)
  - `"Make timeline names global by default" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "chromestatus.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Make timeline names global by default" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Make timeline names global by default" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"scroll-timeline-name" OR "view-timeline-name" "global by default" OR "timeline-scope"` — *Finds developer blogs and tutorials explaining CSS scroll timeline name scoping and global timeline names.* (8 returned)
  - `"CSSTimelineScopeGlobal" OR "CSSTreeScopedScrollTimeline" OR "timeline-scope"` — *Searches for code snippets, Chromium feature flags, and syntax examples dealing with global timeline scoping in CSS.* (8 returned)
  - `"scroll-animations" "global by default" OR "Interop 2026" site:chromestatus.com OR site:web.dev` — *Tracks browser implementation status, Interop 2026 goals, and web platform feature updates for global timeline names.* (8 returned)
  - `"w3c/csswg-drafts" "12581" OR ("timeline scoping" "global by default")` — *Identifies W3C CSSWG spec discussions, GitHub issue tracking, and community debate on global timeline scope resolution.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 16 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-driven-animations": Chrome 87.6% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 7 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6259062047113216)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6259062047113216)
- [Specification](https://www.w3.org/TR/scroll-animations-1/#timeline-scoping)
- [Chromium Tracking Bug](https://crbug.com/595135556)
