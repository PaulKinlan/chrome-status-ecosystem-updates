# Background layer count independence 

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Makes the computed value of the background-\* longhands keep the number of comma-separated values the author specified, instead of repeating or truncating it to the background-image layer count. Repeating and truncating are used-value behavior: "The computed values of the coordinating list properties are not affected by such truncation or repetition." This feature implements the behavior defined in the https://drafts.csswg.org/css-values-4/ Appendix A.

### Motivation

The behavior defined in the "Appendix A: Coordinating List-Valued Properties" of the CSS Values And Units L4 specification has been discussed recently and agreed that it should stand. This makes Chrome the only browser diverging in the specified behavior.

## Ecosystem Status

- **Momentum:** Quiet (-10 points since 2026-11-09; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** With Chrome 159 enabling background layer count independence by default, Chromium aligns with Appendix A of the CSS Values and Units Module Level 4 specification. Firefox and WebKit (Safari) already implemented this spec-compliant behavior where background longhand computed values preserve author-specified list lengths rather than truncating or repeating them to match background-image layers. This update resolves a long-standing cross-browser interoperability gap without altering visual rendering, as layer truncation and repetition remain used-value behaviors.

### Recommendations
- Actionable Advice: Development teams can safely author multi-layer CSS backgrounds and query computed styles across all modern engines without needing browser-specific workarounds. Teams building design systems, CSS editors, or style inspection tools should verify that their internal state parsers no longer expect Chromium to alter computed value list lengths.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background`](https://webstatus.dev/features/background)*

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 98.8% · Edge 98.1% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/8m9e2jKtuhg/m/Y8IvUUYSCQAJ) *(groups.google.com)*
  > \*\*Background Layer Count Independence\*\* aligns browser behavior with \[Appendix A of the CSS Values and Units Module Level 4 specification\](https://drafts.csswg.org/css-values-4/#coordinating-list-properties) Previously, Chromium engines altered the \*...
- [medium.com](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > When working with multiple background layers, developers often declare comma-separated lists for longhand properties like \`background-position\`, \`background-size\`, or \`background-repeat\` Previously, Chromium engines altered the \*\*computed values\*\* of...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Key Detail:\*\* Google formally announced the shipping of \*\*Background layer count independence\*\* in the Chrome 159 release
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/background-layer-count-independence/layer-editor-roundtrip) *(chrome-platform-showcase.com)*
  > \*\*Key Discussion:\*\* An interactive showcase demonstration illustrating how pre-159 behavior broke style editors, page builders, and CSS-in-JS libraries Styling tools save state by reading \`getComputedStyle()\`
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact emails \[email&#160;protected\] S...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 LGTM1; thanks for the note abou...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23:44 -0700 LGTM2 On Tue, Oct 27...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:36:49 -0700 Some of the linked...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17878.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:24:48 -0700 Actually I take that...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17884.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 08:15:52 -0700 LGTM3 assuming the...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17893.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 13:59:17 -0700 If none of the fai...
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com · 2026-11-18T14:54:22)*
  > Background layer count independence: the &lt;strong&gt;computed value of background- longhands now keeps the number of comma-separated values you wrote&lt;/strong&gt;.
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features/?search=css&new=true) *(polypane.app)*
  > &lt;strong&gt;CSS Background Layer Count Independence CSSBackgroundLayerCountIndependence&lt;/strong&gt; CSS Timeline Scope Global CSSTimelineScopeGlobal CSS Tree Scoped Scroll…
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17883.html) *(mail-archive.com)*
  > …LGTM2 (Adoption now added) /Daniel On 2026-10-28 06:24, Chris Harrelson wrote: Actually I take that back - &lt;strong&gt;I&#x27;ll add my LGTM once the Adoption gate&lt;/strong&gt; is filled out in the Chromestatus entry.
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17887.html) *(mail-archive.com)*
  > On Wed, Oct 28, 2026 at 3:56 PM Daniel Bratell &lt;\[email protected\]&gt; wrote: LGTM2 &lt;strong&gt;(Adoption now added)&lt;/strong&gt; /Daniel On 2026-10-28 06:24, Chris Harrelson wrote:
- [Inheritance & used value — Background layer count independence — Chrome 158](https://chrome-platform-showcase.com/v158/background-layer-count-independence/inheritance-and-used-value) *(chrome-platform-showcase.com)*
  > Inheritance & used value — Background layer count independence — Chrome 158 v158 · css · values & units Inheritance & used value Three edges of Appendix A in one page. First, what does not change: used values still truncate and repeat, so paint is id...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 LGTM1; thanks for the...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23:44 -0700 LGTM2 On T...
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
- [CSS Values and Units Module Level 4](https://www.w3.org/TR/2023/WD-css-values-4-20231027) *(w3.org)*
- [wpt/css/compositing/parsing/background-blend-mode-computed-multiple.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/compositing/parsing/background-blend-mode-computed-multiple.html) *(github.com)*
- [\[css-values\]\[css-backgrounds\]\[css-animations\]\[css-transitions\]\[fill-stroke\] How to handle linked list-valued properties? · Issue #7164 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/7164) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5144333908049920" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-values-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Background layer count independence " API` — *Core feature API query* (7 returned)
  - `"Background layer count independence " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "comma-separated" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Background layer count independence " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Background layer count independence " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"Background layer count independence" OR "coordinating list-valued properties"` — *Find announcements, release notes, and browser compatibility updates regarding background layer count independence.* (8 returned)
  - `CSS "coordinating list" "background-image" computed value` — *Look for syntax details and CSS spec behavior for coordinating background longhand list values.* (8 returned)
  - `"coordinating list-valued properties" OR "css-values-4" site:github.com/w3c/csswg-drafts` — *Discover CSS Working Group discussions and issues on Appendix A coordinating list-valued properties.* (8 returned)
  - `CSS multiple background layers computed value vs used value tutorial` — *Search for developer guides explaining computed versus used value behavior for background property lists.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 4 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "background", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "background": Chrome 98.8% passing (stable)*
- **Sources cited by the AI synthesis:** 2 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5144333908049920)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5144333908049920)
- [Specification](https://drafts.csswg.org/css-values-4/#linked-properties)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40855581)
