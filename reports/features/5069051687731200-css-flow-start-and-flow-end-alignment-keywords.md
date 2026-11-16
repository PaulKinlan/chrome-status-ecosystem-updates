# CSS flow-start and flow-end alignment keywords

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 (first listed in Chrome 157) | **Category:** Enabled by default

## Overview

Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG. These are needed for alignment in the case of placement reversals.  flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fill-reverse\`, \`track-reverse\`, discussed in this CSSWG issue: \[css-grid-3\]\[masonry\] item-flow row vs. column in masonry layouts · Issue #12803 · w3c/csswg-drafts).  Because these are acting as value aliases, we expect flex-start/end to follow the logical directions in Grid Lanes, as well, which will expand the definition of these keywords from only applying special behavior in flexbox to applying to any layout mode whose logical start/end is different from its physical start/end.  For serialization, if either flex-start/end  or flow-start/end  is used, the returned serialized value should be flow-start/end.

### Motivation

In grid-lanes, there is currently no alignment keyword to allow us to align based on the start of content placement when reversal is present; instead, we can only currently use the logical container start/end.  We wanted a keyword that behaves the way flex-start/end does in flexbox containers.  Introducing flow-start/end allows us to align based on content placement start/end, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and grid-lanes layout with the same expected behavior.

## Ecosystem Status

- **Momentum:** High (+230 points since 2026-10-19; footprint 360 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The introduction of \`flow-start\` and \`flow-end\` alignment keywords provides a layout-agnostic mechanism to handle content placement and reversals, serving as modern aliases for legacy flexbox-specific terms. Enabled by default in Chromium, the feature addresses complex needs in emerging layout systems like CSS Grid-Lanes and masonry. Engine consensus is generally favorable, with Mozilla registering a positive standards position.

### Recommendations
- Actionable Advice: Development teams can begin experimenting with these keywords for upcoming masonry or grid-lane layouts, but should rely on traditional fallbacks or standard logical properties (\`start\`/\`end\`) if broad cross-browser support is required immediately.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [open]
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed]

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://polymer10-dot-cr-status.appspot.com/feature/5069051687731200) *(polymer10-dot-cr-status.appspot.com)*
  > They serve as generic, layout-agnostic aliases for the legacy \`flex-start\` and \`flex-end\` keywords With modern layout features—such as \*\*CSS Grid-Lanes / Masonry\*\*
- [stackoverflow.com](https://stackoverflow.com/questions/50919447/flexbox-flex-start-flex-end-self-start-self-end-and-start-end-whats-the-dif) *(stackoverflow.com)*
  > Historically, \`flex-start\` and \`flex-end\` were tied specifically to Flexbox layout dynamics MDN tutorials highlight how these flow-relative keywords respect content flow directions during complex layout reversals, expanding beyond standard \`start\`/\`e...
- [csslayout.news](https://csslayout.news/a/3mttbkzx3k423-whats-the-difference-between-the-alignment-values-of-start-flex-start-and-self-start) *(csslayout.news)*
  > Historically, \`flex-start\` and \`flex-end\` were tied specifically to Flexbox layout dynamics She explains that original Flexbox keywords like \`flex-start\` and \`flex-end\` caused conceptual confusion when applied to non-flex contexts
- [frontendfoc.us](https://frontendfoc.us/issues/765) *(frontendfoc.us)*
  > With modern layout features—such as \*\*CSS Grid-Lanes / Masonry\*\* \*\*Source:\*\* Developer Blogs / Web Platform Updates (Frontend Focus
- [googleusercontent.com](https://doc-3ieg-2fpg-issuetracker.googleusercontent.com/issues/542982723) *(doc-3ieg-2fpg-issuetracker.googleusercontent.com)*
  > As aliases, \`flex-start\` and \`flex-end\` now mirror these generic logical placement rules across layout modes
- [wpt.fyi](https://wpt.fyi/results/css/css-align/flow-start-and-end-serialization.html?run_id=5096399854370816&run_id=5129748195049472&diff=) *(wpt.fyi)*
  > To standardize CSS object model output, the CSS Working Group (CSSWG) resolved that whenever either \`flex-start\`/\`flex-end\` or \`flow-start\`/\`flow-end\` is specified, browsers should canonicalize and serialize the value to \*\*\`flow-start\`\*\* or \*\*\`flow-e...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Source:\*\* Developer Chrome / Microsoft Edge Release Notes \*\*Key Takeaways:\*\* Chromium-based browsers (Chrome and Edge) added support for \`flow-start\` and \`flow-end\` in align/justify properties (\`justify-content\`, \`justify-items\`, \`justify-self\`, \`a...
- [github.io](https://mozilla.github.io/standards-positions) *(mozilla.github.io)*
  > Mozilla marked its position as \*\*Positive\*\*
- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 2026 15:41:5...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:06 -0700 Co...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0700 I'd li...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17837.html) *(mail-archive.com)*
  > Introducing &lt;strong&gt;flow-start/end allows us to align based on content placement start/end&lt;/strong&gt;, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and grid-lanes layout with the same expected beh...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > &lt;strong&gt;Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > &lt;strong&gt;Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > It was resolved in the CSSWG that we should introduce the flow-start/end keywords as &lt;strong&gt;value aliases for the existing flex-start/end keywords&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > These are &lt;strong&gt;needed for alignment in the case of placement reversals&lt;/strong&gt;. flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fi...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17835.html) *(mail-archive.com)*
  > Because of this, we plan to use a second flag to introduce a separate gate for the new serialization behavior of flex-start/end so that if we receive reports of site breakages as a result, we can disable the serialization behavior separately from the...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17836.html) *(mail-archive.com)*
  > Because of this, we plan to use a second &gt; flag to introduce a separate gate for the new serialization behavior of &gt; flex-start/end so that if we receive reports of site breakages as a result, &gt; we can disable the serialization behavior sepa...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17781.html) *(mail-archive.com)*
  > Because of this, we plan to use a second &gt;&gt; flag to introduce a separate gate for the new serialization behavior of &gt;&gt; flex-start/end so that if we receive reports of site breakages as a result, &gt;&gt; we can disable the serialization b...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)*
  > Because of this, we plan to use a second &gt; flag to introduce a separate gate for the new serialization behavior of &gt; flex-start/end so that if we receive reports of site breakages as a result, &gt; we can disable the serialization behavior sepa...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17749.html) *(mail-archive.com)*
  > Because of this, we plan to use a second flag to introduce a separate gate for the new serialization behavior of flex-start/end so that if we receive reports of site breakages as a result, we can disable the serialization behavior separately from the...
- [Making features generic in CSS \| Rachel Andrew](https://rachelandrew.co.uk/archives/2026/11/02/making-features-generic-in-css) *(rachelandrew.co.uk · 2026-11-02T00:00:00)*
  > CSS has two new positional alignment keywords as part of CSS Box Alignment Level 3: flow-start and flow-end. These are defined as &lt;strong&gt;aliases for the existing flex-start and flex-end keywords&lt;/strong&gt;.
- [Making features generic in CSS - programming.dev](https://programming.dev/post/58978483) *(programming.dev)*
  > &gt; CSS has two new positional alignment keywords as part of CSS Box Alignment Level 3: flow-start and flow-end. These are defined as &lt;strong&gt;aliases for the existing flex-start and flex-end keywords&lt;/strong&gt;.
- [CSS Box Alignment Module Level 3](https://drafts.csswg.org/css-align) *(drafts.csswg.org)*
  > &lt;strong&gt;This set is used by justify-self and align-self to align the box within its alignment container, and also by justify-items and align-items (to specify default values for justify-self and align-self).&lt;/strong&gt; &lt;self-position&gt; = center \| ...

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

- [w3.org](https://www.w3.org/TR/css-align-3) *(w3.org)*
- [align-items CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items) *(developer.mozilla.org)*
- [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement · Issue #723 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1455) *(github.com)*
- [justify-content CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/justify-content) *(developer.mozilla.org)*
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)*
- [Weekly hardening 2026-10-04: build 11 pending demos, v149 critique batch, margin-trim goal-setting fix by PaulKinlan · Pull Request #23 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/23) *(github.com)*
- [align-content CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-content) *(developer.mozilla.org)*
- [\[css-grid-3\]\[masonry\] For \`align-items\`/\`justify-items\`, should \`fill-reverse\` affect the definition of \`start\` and \`end\`? · Issue #14052 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14052) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 11 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5069051687731200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/csswg-drafts/pull/14539" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"CSS flow-start and flow-end alignment keywords" API` — *Core feature API query* (7 returned)
  - `"CSS flow-start and flow-end alignment keywords" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"fill-reverse" OR "track-reverse" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `CSS "flow-start" OR "flow-end" alignment keywords tutorial guide` — *Searches for developer blog posts, articles, and guides explaining how flow-start and flow-end CSS alignment keywords work.* (8 returned)
  - `CSS "flow-start" OR "flow-end" "align-items" OR "justify-content" OR "align-content"` — *Finds practical CSS code examples and syntax usage for flow-start and flow-end across box alignment properties.* (8 returned)
  - `"flow-start" OR "flow-end" alignment site:chromestatus.com OR site:webkit.org OR site:bugs.chromium.org` — *Tracks browser engine implementation status, intent-to-ship threads, and platform support for flow-start/flow-end keywords.* (4 returned)
  - `"flow-start" "flow-end" site:github.com/w3c/csswg-drafts issue OR pull` — *Discovers CSSWG working group discussions, spec issues, and resolutions around flow-start/flow-end and flex-start/flex-end aliasing in Grid Lanes and Masonry.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **13 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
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
