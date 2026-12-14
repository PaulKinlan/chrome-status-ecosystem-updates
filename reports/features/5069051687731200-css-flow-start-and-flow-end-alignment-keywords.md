# CSS flow-start and flow-end alignment keywords

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 (first listed in Chrome 157) | **Category:** Enabled by default

## Overview

Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG. These are needed for alignment in the case of placement reversals.  flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fill-reverse\`, \`track-reverse\`, discussed in this CSSWG issue: \[css-grid-3\]\[masonry\] item-flow row vs. column in masonry layouts · Issue #12803 · w3c/csswg-drafts).  Because these are acting as value aliases, we expect flex-start/end to follow the logical directions in Grid Lanes, as well, which will expand the definition of these keywords from only applying special behavior in flexbox to applying to any layout mode whose logical start/end is different from its physical start/end.  For serialization, if either flex-start/end  or flow-start/end  is used, the returned serialized value should be flow-start/end.

### Motivation

In grid-lanes, there is currently no alignment keyword to allow us to align based on the start of content placement when reversal is present; instead, we can only currently use the logical container start/end.  We wanted a keyword that behaves the way flex-start/end does in flexbox containers.  Introducing flow-start/end allows us to align based on content placement start/end, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and grid-lanes layout with the same expected behavior.

## Ecosystem Status

- **Momentum:** Quiet (-30 points since 2026-11-16; footprint 330 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS flow-start and flow-end alignment keywords generalize placement-aware alignment across Flexbox and CSS Grid-Lanes (Masonry), providing direct value aliasing for flex-start and flex-end while aligning along content placement edges even during reversals. Having shipped by default in Chromium, the feature currently has Limited Availability across browsers while specification updates stabilize in CSS Box Alignment Level 3. Consensus across major browser vendors is unified, with all engines agreeing on the genericization and canonical serialization behavior.

### Recommendations
- Actionable Advice: Teams should not rely solely on flow-start and flow-end in production today; instead, continue using flex-start/flex-end for flexbox layouts, or gate flow-start behind CSS @supports (align-items: flow-start) rules when experimenting with CSS Grid-Lanes reverse placements.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @fantasai: "Seems a little minor for having a standards position issue, but we're supportive...."
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [closed]
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed]

## 📰 Ecosystem Blogs & Articles

- [Making features generic in CSS \| Rachel Andrew](https://rachelandrew.co.uk/archives/2026/11/02/making-features-generic-in-css) *(rachelandrew.co.uk)*
  > The CSS Working Group (CSSWG) introduced \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* into \*\*CSS Box Alignment Module Level 3\*\* (and CSS Flexbox Level 2) as positional alignment keywords \*\*Key Insights:\*\* Rachel Andrew breaks down the history of how the CSSWG...
- [csswg.org](https://drafts.csswg.org/css-flexbox-2) *(drafts.csswg.org)*
  > The CSS Working Group (CSSWG) introduced \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* into \*\*CSS Box Alignment Module Level 3\*\* (and CSS Flexbox Level 2) as positional alignment keywords In CSS OM serialization, both \`flex-start\`/\`flex-end\` and \`flow-start\`/\`...
- [appspot.com](https://cr-status.appspot.com/feature/5069051687731200) *(cr-status.appspot.com)*
  > \*\*Purpose & Motivation:\*\* In layouts featuring placement reversals—particularly in \*\*CSS Grid-Lanes / Masonry\*\* using \`fill-reverse\` or \`track-reverse\` (as well as Flexbox \`row-reverse\`/\`column-reverse\`)—standard logical keywords (\`start\` and \`end\`) ...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Purpose & Motivation:\*\* In layouts featuring placement reversals—particularly in \*\*CSS Grid-Lanes / Masonry\*\* using \`fill-reverse\` or \`track-reverse\` (as well as Flexbox \`row-reverse\`/\`column-reverse\`)—standard logical keywords (\`start\` and \`end\`) ...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Release Notes & ChromeStatus:\*\* Chromium shipped \`flow-start\` and \`flow-end\` for \`align-content\`, \`align-items\`, \`align-self\`, \`justify-content\`, \`justify-items\`, and \`justify-self\` in \*\*Chrome 158\*\* and \*\*Edge 158\*\*
- [netlify.app](https://alexanderburgos.netlify.app/blog/css-flow-start-flow-end-alignment) *(alexanderburgos.netlify.app)*
  > \*\*Developer Application:\*\* Burgos highlights the practical design system advantages of flow alignment When creating direction-switchable components (such as a \`.toolbar\` component flipping between horizontal and vertical layouts or adjusting to inver...
- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 2026 15:41:5...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17835.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 21 Oct 2026 10:15:28 ...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17836.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 10:16:34 -0700 Excell...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17749.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Thu, 15 Oct 2026 11:21:48 ...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:06 -0700 Co...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0700 I'd li...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Philip Jägenstedt Thu, 15 Oct 2026 02:10:42 -0700 http...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17837.html) *(mail-archive.com)*
  > &lt;strong&gt;Introducing flow-start/end allows us to align based on content placement start/end&lt;/strong&gt;, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and…
- [Chrome 158: fingerprint & automation changes · Clearcote](https://www.clearcotelabs.com/chrome-releases/158) *(clearcotelabs.com · 2026-11-19T00:00:00)*
  > CSS flow-start and flow-end alignment keywords &lt;strong&gt;CSS.supports(&#x27;align-self&#x27;, &#x27;flow-start&#x27;)&lt;/strong&gt; · false · true · –
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > &lt;strong&gt;Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17781.html) *(mail-archive.com)*
  > It was resolved in the CSSWG that we should introduce the flow-start/end · &lt;strong&gt;keywords as value aliases for the existing flex-start/end keywords&lt;/strong&gt;. These
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17780.html) *(mail-archive.com)*
  > containers. &lt;strong&gt;Introducing flow-start/end allows us to align based on content&lt;/strong&gt; · Linux, ChromeOS, Android, and Android WebView)?
- [CSS Box Alignment Module Level 3](https://drafts.csswg.org/css-align) *(drafts.csswg.org)*
  > For example, if a scrollable flex container is set to &lt;strong&gt;justify-content&lt;/strong&gt;: flow-end (or justify-content: &lt;strong&gt;flow-start&lt;/strong&gt; with flex-flow: row-reverse), its in-flow content will be initially…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 20...
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Collector v10.21.1 &lt;strong&gt;https://chromestatus.com/feature/5069051687731200&lt;/strong&gt; says 158, though.
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17835.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 21 Oct 2026...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17836.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 10:16:34 -0...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17749.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Thu, 15 Oct 2026...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:0...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Philip Jägenstedt Thu, 15 Oct 2026 02:10:42 ...

## 📚 Platform Documentation & Specifications

- [align-items CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items) *(developer.mozilla.org)*
- [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement · Issue #723 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [align-content CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-content) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/justify-content) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-self) *(developer.mozilla.org)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1455) *(github.com)*
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)*
- [Weekly hardening 2026-10-04: build 11 pending demos, v149 critique batch, margin-trim goal-setting fix by PaulKinlan · Pull Request #23 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/23) *(github.com)*
- [Daily build 2026-11-30: re-verify five features on Chrome 158/159, fix four demo bugs, add two rigs by PaulKinlan · Pull Request #48 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/48) *(github.com)*
- [\[css-grid-3\]\[masonry\] For \`align-items\`/\`justify-items\`, should \`fill-reverse\` affect the definition of \`start\` and \`end\`? · Issue #14052 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14052) *(github.com)*
- [CSS flow-start and flow-end feature impact · Issue #2135 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/2135) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 11 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5069051687731200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/csswg-drafts/pull/14539" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"CSS flow-start and flow-end alignment keywords" API` — *Core feature API query* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"fill-reverse" OR "track-reverse" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `CSS "flow-start" OR "flow-end" alignment (masonry OR "grid-lanes" OR flexbox)` — *Finds developer guides and articles explaining the introduction of flow-start and flow-end keywords across CSS layout modes.* (8 returned)
  - `("justify-content" OR "align-items" OR "align-content") ("flow-start" OR "flow-end") CSS` — *Discovers CSS syntax examples and declarations demonstrating how flow-start and flow-end are used in place of flex-start and flex-end.* (8 returned)
  - `site:github.com/w3c/csswg-drafts ("flow-start" OR "flow-end") ("flex-start" OR "grid-lanes")` — *Retrieves CSS Working Group discussions, resolutions, and specification debates concerning aliasing flex-start/end with flow-start/end.* (2 returned)
  - `("flow-start" OR "flow-end") ("Intent to Prototype" OR "Intent to Ship" OR site:chromestatus.com OR site:bugs.webkit.org)` — *Tracks browser vendor implementation status, browser bug trackers, and Intent to Ship announcements for the keywords.* (1 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "flow-start-flow-end", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "flow-start-flow-end" has no test results*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 3 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5069051687731200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5069051687731200)
- [Specification](https://github.com/w3c/csswg-drafts/pull/14539)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/555299635)
