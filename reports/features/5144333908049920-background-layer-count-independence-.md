# Background layer count independence 

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Makes the computed value of the background-\* longhands keep the number of comma-separated values the author specified, instead of repeating or truncating it to the background-image layer count. Repeating and truncating are used-value behavior: "The computed values of the coordinating list properties are not affected by such truncation or repetition." This feature implements the behavior defined in the https://drafts.csswg.org/css-values-4/ Appendix A.

### Motivation

The behavior defined in the "Appendix A: Coordinating List-Valued Properties" of the CSS Values And Units L4 specification has been discussed recently and agreed that it should stand. This makes Chrome the only browser diverging in the specified behavior.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-09; footprint 200 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** With Chromium shipping background layer count independence in Chrome 159, all major browser engines are now aligned with CSS Values and Units Module Level 4 specification. Computed values of background longhands—such as background-position and background-size—now preserve the author's specified list length rather than prematurely truncating or repeating values to match the background-image count. This eliminates Chromium's historical divergence, establishing unified CSS Object Model (CSSOM) behavior across Chrome, Firefox, and Safari.

### Recommendations
- Actionable Advice: No changes are required for existing CSS stylesheets because used-value calculations during background rendering are completely unchanged. Development teams maintaining CSS-in-JS libraries, style linters, or UI testing suites should review any getComputedStyle assertions to ensure they no longer assume background longhands collapse to the image layer count.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background`](https://webstatus.dev/features/background)*

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 98.8% · Edge 98.1% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

## 📰 Ecosystem Blogs & Articles

- [medium.com](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > Truncation and list repetition are strictly deferred to the \*\*used-value\*\* phase (when the browser actually paints the background on screen) \*\*"Stop Assuming Background Longhands Collapse to the Image Layer Count — Chrome 159 Keeps the Author List"\*\*...
- [appspot.com](https://img32-dot-cr-status.appspot.com/feature/5144333908049920) *(img32-dot-cr-status.appspot.com)*
  > \*\*Chrome Platform Status Entry:\*\* Features the entry titled \*"Background layer count independence"\* categorized as a \*Chromium catches up\* effort \*\*Details:\*\* Spearheaded by \*\*Igalia\*\* (\`jfernandez@igalia.com\`), Chromium brought its engine into align...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > It shipped enabled by default in Chrome 159
- [gendn.dev](http://gendn.dev/v159/background-layer-count-independence) *(gendn.dev)*
  > It shipped enabled by default in Chrome 159 \*\*Resolution History:\*\* The CSSWG resolved (issues \`#7164\` and \`#12791\`) that computed values of list properties should not drop authored values, ensuring predictable CSS object model (CSSOM) inspections an...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/background-layer-count-independence/computed-list-probe) *(chrome-platform-showcase.com)*
  > Interactive probes illustrate the practical difference \*\*Before:\*\* \`getComputedStyle(el).backgroundPosition\` returned \`"0px 0px"\` (1 entry, truncated to image count)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/eny3Exk0b8w/m/HiXscXadAgAJ) *(groups.google.com)*
  > \*\*Specification Basis:\*\* Defined under \[CSS Values and Units Module Level 4 — Appendix A: Coordinating List-Valued Properties\](https://drafts.csswg.org/css-values-4/#linked-properties)
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 LGTM1; thanks for the note abou...
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact emails \[email&#160;protected\] S...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23:44 -0700 LGTM2 On Tue, Oct 27...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:36:49 -0700 Some of the linked...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17878.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:24:48 -0700 Actually I take that...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17884.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 08:15:52 -0700 LGTM3 assuming the...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17893.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 13:59:17 -0700 If none of the fai...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > &lt;strong&gt;Makes the computed value of the background&lt;/strong&gt;-\* longhands keep the number of comma-separated values the author specified, instead of repeating or truncating it to the background-image layer count.
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com · 2026-11-18T14:54:22)*
  > Background layer count independence: &lt;strong&gt;the computed value of background-\* longhands now keeps the number of comma-separated values you wrote&lt;/strong&gt;.
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features/?search=css&new=true) *(polypane.app)*
  > CSS Background Layer Count Independence · CSSBackgroundLayerCountIndependence · CSS Timeline Scope Global · CSSTimelineScopeGlobal · CSS Tree Scoped Scroll Timeline · CSSTreeScopedScrollTimeline · ▹ CSS Flow Start And End · CSSFlowStartAndEndchromest...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17883.html) *(mail-archive.com)*
  > \[1\] https://github.com/w3c/csswg-drafts/issues/12791#issuecomment-4040285092 /Gecko/: Shipped/Shipping Firefox was the only one implementing the behavior defined in the spec. https://github.com/w3c/csswg-drafts/issues/12791#issuecomment-4040285092 /W...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17887.html) *(mail-archive.com)*
  > Some of the linked tests have failures in Chrome, should those failures be fixed or are some of the linked tests not for this feature? On Wed, Oct 28, 2026 at 3:56 PM Daniel Bratell &lt;\[email protected\]&gt; wrote: LGTM2 (Adoption now added) /Daniel ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 LGTM1; thanks for the...
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23:44 -0700 LGTM2 On T...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:36:49 -0700 Some of ...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17878.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:24:48 -0700 Actually I...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17884.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 08:15:52 -0700 LGTM3 as...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17893.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 13:59:17 -0700 If none ...

## 📚 Platform Documentation & Specifications

- [Weekly hardening: close the 10-feature coverage gap, fix 3 broken demos, critique batch by PaulKinlan · Pull Request #25 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/25) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/5144333908049920" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-values-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Background layer count independence " API` — *Core feature API query* (7 returned)
  - `"Background layer count independence " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "comma-separated" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Background layer count independence " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Background layer count independence " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (4 returned)
  - `"coordinating list-valued properties" background computed value CSS` — *Searches for specification details and syntax explanations regarding CSS coordinating list-valued properties and background computed values.* (8 returned)
  - `"background layer count independence" OR "coordinating list-valued properties" CSS` — *Finds developer discussions, standards issues, and CSS Working Group resolutions regarding background layer count independence.* (8 returned)
  - `site:developer.chrome.com OR site:wpt.fyi "background" "computed value" "coordinating list"` — *Checks browser engine implementation updates, Chrome release notes, and Web Platform Test results for background layer count handling.* (8 returned)
  - `CSS background-position background-size computed value layer count repeating truncation` — *Discovers technical blog posts and guides explaining how computed values of background longhand properties operate across background layers.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "background", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "background": Chrome 98.8% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5144333908049920)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5144333908049920)
- [Specification](https://drafts.csswg.org/css-values-4/#linked-properties)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40855581)
