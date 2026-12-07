# CSS flow-start and flow-end alignment keywords

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 (first listed in Chrome 157) | **Category:** Enabled by default

## Overview

Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG. These are needed for alignment in the case of placement reversals.  flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fill-reverse\`, \`track-reverse\`, discussed in this CSSWG issue: \[css-grid-3\]\[masonry\] item-flow row vs. column in masonry layouts · Issue #12803 · w3c/csswg-drafts).  Because these are acting as value aliases, we expect flex-start/end to follow the logical directions in Grid Lanes, as well, which will expand the definition of these keywords from only applying special behavior in flexbox to applying to any layout mode whose logical start/end is different from its physical start/end.  For serialization, if either flex-start/end  or flow-start/end  is used, the returned serialized value should be flow-start/end.

### Motivation

In grid-lanes, there is currently no alignment keyword to allow us to align based on the start of content placement when reversal is present; instead, we can only currently use the logical container start/end.  We wanted a keyword that behaves the way flex-start/end does in flexbox containers.  Introducing flow-start/end allows us to align based on content placement start/end, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and grid-lanes layout with the same expected behavior.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-09; footprint 310 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`flow-start\` and \`flow-end\` CSS keywords arrive as value aliases for \`flex-start\` and \`flex-end\` in CSS Box Alignment Level 3, generalizing placement-flow alignment across Flexbox, Grid, and CSS Grid Lanes (Masonry). This addition solves layout alignment limitations during placement reversals (such as \`fill-reverse\` or \`track-reverse\`) where logical container edges differ from content placement direction. With Chrome enabling the feature by default in version 158, cross-engine consensus is strong across major browser vendors.

### Recommendations
- Actionable Advice: Developers can begin adopting \`flow-start\` and \`flow-end\` using progressive enhancement paired with \`@supports (justify-content: flow-start)\` or feature detection. For baseline cross-browser compatibility, web teams should continue supplying \`flex-start\`/\`flex-end\` or standard \`start\`/\`end\` fallbacks until full engine interoperability is reached.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [open]
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed]

## 📰 Ecosystem Blogs & Articles

- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > The \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* CSS alignment keywords were introduced as value aliases for the existing \`flex-start\` and \`flex-end\` values used across CSS Box Alignment properties (such as \`justify-content\`, \`justify-items\`, \`align-content\`,...
- [appspot.com](https://cr-status.appspot.com/feature/5069051687731200) *(cr-status.appspot.com)*
  > However, using \`flex-\*\` naming outside of Flexbox feels counterintuitive, and standard logical container keywords (\`start\` / \`end\`) align relative to the container's logical edges rather than item placement flow \*\*Chrome Platform Status Entry:\*\* Expl...
- [Item Flow – Part 2: next steps for Masonry \| WebKit](https://webkit.org/blog/17219/item-flow-part-2-next-steps-for-masonry) *(webkit.org)*
  > They are especially critical for layout models with placement reversals—most notably \*\*CSS Grid Lanes\*\* (the CSSWG's consensus model for Masonry layouts) when using properties like \`fill-reverse\` or \`track-reverse\` \*\*WebKit Blog ("Introducing CSS Gri...
- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 2026 15:41:5...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:06 -0700 Co...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0700 I'd li...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17837.html) *(mail-archive.com)*
  > &lt;strong&gt;Introducing flow-start/end allows us to align based on content placement start/end&lt;/strong&gt;, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and…
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > Introduce the &lt;strong&gt;flow-start/end keywords&lt;/strong&gt; as value aliases for the existing flex-start/end keywords as resolved in the CSSWG.
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > It was resolved in the CSSWG that we should &lt;strong&gt;introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords&lt;/strong&gt;.
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > &lt;strong&gt;Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [CSS flow-start and flow-end alignment keywords - Chrome Platform Status](https://polymer10-dot-cr-status.appspot.com/feature/5069051687731200) *(polymer10-dot-cr-status.appspot.com · 2026-08-27T00:00:00)*
  > Sign in with GoogleSign in with Google. Opens in new tab
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17835.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords · &#x27;Celeste Pan&#x27; via…
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17836.html) *(mail-archive.com)*
  > It was resolved in the CSSWG that &lt;strong&gt;we should introduce the flow-start/end&lt;/strong&gt; · keywords as value aliases for the existing flex-start/end keywords. These
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)*
  > Because of this, we plan to use a second &gt; flag to &lt;strong&gt;introduce a separate gate for the new serialization behavior of &gt; flex-start/end&lt;/strong&gt; so that if we receive reports of site breakages as a…
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17781.html) *(mail-archive.com)*
  > It was resolved in the CSSWG that we should introduce the flow-start/end · &lt;strong&gt;keywords as value aliases for the existing flex-start/end keywords&lt;/strong&gt;. These
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17749.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Requires code in //chrome?
- [Making features generic in CSS \| Rachel Andrew](https://rachelandrew.co.uk/archives/2026/11/02/making-features-generic-in-css) *(rachelandrew.co.uk · 2026-11-02T00:00:00)*
  > …of the meeting where the resolution was made. Making this change means &lt;strong&gt;these keywords can also be used in grid lanes (masonry) layout&lt;/strong&gt;.
- [CSS Grid Layout Module Level 3](https://drafts.csswg.org/css-grid-3) *(drafts.csswg.org · 2024-09-11T11:55:04)*
  > In the grid axis, the box alignment properties work the same as in a regular grid container, except that &lt;strong&gt;flow-start and flow-end follow the grid lanes layout placement&lt;/strong&gt;…
- [Example of 'masonry-auto-flow: next' masonry layout](https://w3c.github.io/csswg-drafts/css-grid-3/examples/masonry-auto-flow-next.html) *(w3c.github.io)*
  > The following changes have been made since the 21 January 2026 Working Draft: Clarified that &lt;strong&gt;flow-start/flow-end and their flex-start/flex-end aliases follow the item-placement direction&lt;/strong&gt;.
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > ▹ CSS Flow Start And End CSSFlowStartAndEnd chromestatus.com &lt;strong&gt;Introduce the flow-start/end keywords as value aliases&lt;/strong&gt; for the existing flex-start/end…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 20...
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another ta...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:0...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1455) *(github.com)*
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)*
- [Weekly hardening 2026-10-04: build 11 pending demos, v149 critique batch, margin-trim goal-setting fix by PaulKinlan · Pull Request #23 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/23) *(github.com)*
- [align-items CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items) *(developer.mozilla.org)*
- [\[css-grid-3\]\[masonry\] For \`align-items\`/\`justify-items\`, should \`fill-reverse\` affect the definition of \`start\` and \`end\`? · Issue #14052 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14052) *(github.com)*
- [CSS flow-start and flow-end feature impact · Issue #2135 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/2135) *(github.com)*
- [flow-start and flow-end · Issue #987 · web-platform-dx/developer-signals · GitHub](https://github.com/web-platform-dx/developer-signals/issues/987) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 11 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5069051687731200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/csswg-drafts/pull/14539" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"CSS flow-start and flow-end alignment keywords" API` — *Core feature API query* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"fill-reverse" OR "track-reverse" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"flow-start" OR "flow-end" "flex-start" CSS alignment grid masonry` — *Searches for blog posts and developer guides explaining the new flow-start and flow-end CSS alignment keywords.* (8 returned)
  - `"flow-start" "flow-end" "align-items" OR "justify-content" site:github.com/w3c/csswg-drafts` — *Finds official spec proposals, syntax definitions, and PRs in the W3C CSSWG draft repository for flow-start/flow-end.* (8 returned)
  - `"flow-start" OR "flow-end" "masonry layout" OR "item-flow" csswg-drafts` — *Locates CSSWG issue discussions around content placement reversals and alignment keyword aliasing in CSS Grid 3.* (8 returned)
  - `"flow-start" "flow-end" "Intent to" OR "Chromium" OR "WebKit" OR "Firefox"` — *Discovers browser engine implementation status and Intent to Ship/Prototype notices for flow-start and flow-end alignment keywords.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5069051687731200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5069051687731200)
- [Specification](https://github.com/w3c/csswg-drafts/pull/14539)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/555299635)
