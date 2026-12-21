# Make timeline names global by default

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

The currently shipped blink Implementation does not fully follow the spec.  The CSS working group resolved to make names global by default along with steps for resolving conflicts.  https://github.com/w3c/csswg-drafts/issues/12581  RESOLVED: change timeline scoping to be global by default (like anchor names), and have triggers do the same RESOLVED: change timeline clash resolution to use last in tree order RESOLVED: When multiple elements declare clashing trigger names, the last in tree order wins (matching anchorpos and now timelines) RESOLVED: if a name is multiple in one property, last wins; if a name is defined by both event and timeline, event wins (because it's alphabetically earlier)  These issues have been resolved as part of Interop 2026 for scroll-animations, where the implementation is behind a flag (CSSTimelineScopeGlobal) that is currently marked experimental. This feature has a dependency on tree-scoping timeline names (https://chromestatus.com/feature/5097864555528192), which is also behind an experimental flag (CSSTreeScopedScrollTimeline).

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 150 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The effort to make CSS timeline names global by default updates scroll-driven animation scoping to align with CSS Anchor Positioning, eliminating the need for boilerplate ancestor scoping declarations. Standardized through a W3C CSS Working Group resolution and included under Interop 2026, the refinement establishes uniform last-in-tree-order clash resolution across browser engines. With Chrome enabling the behavior by default in Chrome 161 and telemetry demonstrating near-zero breaking impact, the feature enjoys strong ecosystem consensus.

### Recommendations
- Actionable Advice: Web development teams working with scroll-driven animations should test their current timeline setups against experimental browser flags to verify conflict resolution behavior. For production environments needing backward compatibility with older browser versions, teams should maintain explicit timeline scoping rules as a progressive enhancement strategy.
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

- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/bf6b81800ecd71ebd33361f8aebc2c0ef3aac641%5E%21) *(chromium.googlesource.com)*
  > \*\*Conflict Resolution (Tree Order)\*\*: When multiple elements declare identical timeline or trigger names, the \*\*last element in flat tree order wins\*\*
- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192?gate=4961133063700480) *(cr-status.appspot.com)*
  > \`CSSTreeScopedScrollTimeline\` (Tree-scopes scroll/view timeline names to respect Shadow DOM boundaries properly) \*\*Resource\*\*: Chrome Platform Status entries (\[\*Make timeline names global by default\*\](https://chromestatus.com/feature/595135556) & \[\*T...
- [chromestatus.com](https://chromestatus.com/feature/6259062047113216?gate=6121859081961472) *(chromestatus.com)*
  > \*\*Highlights\*\*: Chromium engineers (Blink Animation team) flagged this as a spec-compliance alignment for Chrome (targeting Chrome 161)
- [appspot.com](https://cr-status.appspot.com/feature/5097864555528192/activity) *(cr-status.appspot.com)*
  > Telemetry counters (\`CSSTimelineTreeScopeMismatch\`) indicated near-zero real-world impact, meaning web applications incur virtually no breaking changes while gaining a more predictable mental model
- [css-tricks.com](https://css-tricks.com/almanac/properties/s/scroll-timeline-name) *(css-tricks.com)*
  > Making timeline names global by default allows developers to write intuitive, declarative CSS declarations like \`animation-timeline: --my-scroller\` without extra boilerplate
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > RESOLVED: &lt;strong&gt;change timeline scoping to be global by default (like anchor names)&lt;/strong&gt;, and have triggers do the same RESOLVED: change timeline clash…

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/content/issues/46197) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/13364) *(github.com)*
- [\[scroll-animations-1\] Global timeline scope · Issue #1373 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1373) *(github.com)*
- [\[css-animations-2\] animation-trigger Name Clash Resolution · Issue #12581 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/12581) *(github.com)*
- [Element references in CSS: \`ref-name\` and \`ref-scope\` · Issue #14840 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14840) *(github.com)*
- [\[animation-triggers-1\] Name lookup, attachments and state lifetime with shared state for same-named triggers · Issue #15038 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/15038) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 11 planned queries — **5 verified relevant**
  - `"chromestatus.com/feature/6259062047113216" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"www.w3.org/TR/scroll-animations-1" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Make timeline names global by default" API` — *Core feature API query* (1 returned)
  - `"Make timeline names global by default" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "chromestatus.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Make timeline names global by default" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Make timeline names global by default" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"scroll-timeline-name" OR "timeline-scope" "global" tutorial OR guide` — *Find practical guides and developer tutorials explaining how CSS scroll timeline scoping works with global timeline names.* (8 returned)
  - `"CSSTimelineScopeGlobal" OR "CSSTreeScopedScrollTimeline" OR "timeline-scope"` — *Locate technical syntax details and experimental Chromium flags for tree-scoped and global scroll timelines.* (8 returned)
  - `"Interop 2026" "scroll-animations" "timeline" global` — *Identify browser engine implementation announcements and Interop 2026 tracking for global timeline scoping.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "12581" OR "timeline scoping to be global"` — *Search W3C CSS Working Group issue discussions and resolutions regarding timeline name scoping and tree-order conflict resolution.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "scroll-driven-animations", shared with 5 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "scroll-driven-animations": Chrome 86.8% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 7 engineer comment(s) read
- **Web Page Excerpts Ingested:** 5 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6259062047113216)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6259062047113216)
- [Specification](https://www.w3.org/TR/scroll-animations-1/#timeline-scoping)
- [Chromium Tracking Bug](https://crbug.com/595135556)
