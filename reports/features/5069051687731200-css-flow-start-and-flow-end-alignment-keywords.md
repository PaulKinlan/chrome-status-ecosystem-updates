# CSS flow-start and flow-end alignment keywords

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 (first listed in Chrome 157) | **Category:** Enabled by default

## Overview

Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG. These are needed for alignment in the case of placement reversals.  flow-start in CSS Grid-Lanes would indicate the starting edge of the container at which placement begins, which is useful in the case where placement is reversed (\`fill-reverse\`, \`track-reverse\`, discussed in this CSSWG issue: \[css-grid-3\]\[masonry\] item-flow row vs. column in masonry layouts · Issue #12803 · w3c/csswg-drafts).  Because these are acting as value aliases, we expect flex-start/end to follow the logical directions in Grid Lanes, as well, which will expand the definition of these keywords from only applying special behavior in flexbox to applying to any layout mode whose logical start/end is different from its physical start/end.  For serialization, if either flex-start/end  or flow-start/end  is used, the returned serialized value should be flow-start/end.

### Motivation

In grid-lanes, there is currently no alignment keyword to allow us to align based on the start of content placement when reversal is present; instead, we can only currently use the logical container start/end.  We wanted a keyword that behaves the way flex-start/end does in flexbox containers.  Introducing flow-start/end allows us to align based on content placement start/end, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and grid-lanes layout with the same expected behavior.

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-02; footprint 300 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The CSSWG has resolved to introduce \`flow-start\` and \`flow-end\` as layout-neutral value aliases for \`flex-start\` and \`flex-end\`, establishing a unified alignment model across Flexbox, Grid, and Grid Lanes (Masonry) layouts. Shipping enabled by default in Chromium 158, the feature solves alignment issues when content placement is reversed independently of the container's logical writing direction. The ecosystem broadly supports this cleanup as a long-overdue standardization of placement-based alignment keywords.

### Recommendations
- Actionable Advice: Web developers can start testing and progressively adopting \`flow-start\` and \`flow-end\` alongside \`@supports\` feature queries. Teams should also review client-side scripts to ensure JavaScript string equality checks on serialized CSS alignment properties account for \`flex-start\` auto-converting to \`flow-start\`.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @celestepan: "@dholbert thank you for the response!..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/WebKit/standards-positions/issues/723) [open]
- **Mozilla:** [CSS Align: \`flow-start\` and \`flow-end\` as alignment keywords to indicate the start and end of content placement](https://github.com/mozilla/standards-positions/issues/1455) [closed]

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/css-flow-start-and-flow-end-alignment-keywords) *(chrome-platform-showcase.com)*
  > The CSS Working Group (CSSWG) resolved to introduce \*\*\`flow-start\`\*\* and \*\*\`flow-end\`\*\* as layout-neutral alignment keywords in the CSS Box Alignment Module These keywords act as value aliases for \`flex-start\` and \`flex-end\` across alignment properti...
- [appspot.com](https://cr-status.appspot.com/feature/5069051687731200) *(cr-status.appspot.com)*
  > \*\*Layout Neutrality for Grid Lanes (Masonry):\*\* With the introduction of placement reversals in \*\*CSS Grid Lanes / Masonry\*\* (\`fill-reverse\`, \`track-reverse\`), developers lacked a layout-neutral keyword to align items to the edge where placement begi...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Article Title:\*\* \*New to the Web Platform (October 2026)\* Features \`flow-start\` and \`flow-end\` landing in Chrome 158 Beta as notable CSS alignment additions
- [caniuse.com](https://caniuse.com/wf-flow-start-flow-end) *(caniuse.com)*
  > \*\*Resource:\*\* \*Web Features & CanIUse (\`flow-start\` and \`flow-end\`)\* Tracks global browser baseline support
- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 2026 15:41:5...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Philip Jägenstedt Thu, 15 Oct 2026 02:10:42 -0700 http...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:06 -0700 Co...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0700 I'd li...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17837.html) *(mail-archive.com)*
  > Introducing &lt;strong&gt;flow-start/end allows us to align based on content placement start/end&lt;/strong&gt;, and aliasing it to flex-start/end means that we can have the same keyword used across flexbox, grid, and grid-lanes layout with the same expected beh...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > &lt;strong&gt;Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > It was resolved in the CSSWG that we should introduce the flow-start/end keywords as &lt;strong&gt;value aliases for the existing flex-start/end keywords&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [CSS flow-start and flow-end alignment keywords - Chrome Platform Status](https://polymer10-dot-cr-status.appspot.com/feature/5069051687731200) *(polymer10-dot-cr-status.appspot.com · 2026-08-27T00:00:00)*
  > Sign in with GoogleSign in with Google. Opens in new tab
- [Chrome Release 158](https://chromestatuslite.com/?version=158) *(chromestatuslite.com)*
  > &lt;strong&gt;Introduce the flow-start/end keywords as value aliases for the existing flex-start/end keywords as resolved in the CSSWG&lt;/strong&gt;. These are needed for alignment in the case of placement reversals.
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17835.html) *(mail-archive.com)*
  > Because of this, we plan to use a second flag to introduce a separate gate for the new serialization behavior of flex-start/end so that if we receive reports of site breakages as a result, we can disable the serialization behavior separately from the...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17836.html) *(mail-archive.com)*
  > Because of this, we plan to use a second &gt; flag to introduce a separate gate for the new serialization behavior of &gt; flex-start/end so that if we receive reports of site breakages as a result, &gt; we can disable the serialization behavior sepa...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17781.html) *(mail-archive.com)*
  > Because of this, we plan to use a second &gt;&gt; flag to introduce a separate gate for the new serialization behavior of &gt;&gt; flex-start/end so that if we receive reports of site breakages as a result, &gt;&gt; we can disable the serialization b...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17749.html) *(mail-archive.com)*
  > Because of this, we plan to use a second flag to introduce a separate gate for the new serialization behavior of flex-start/end so that if we receive reports of site breakages as a result, we can disable the serialization behavior separately from the...
- [Making features generic in CSS \| Rachel Andrew](https://archive.ph/fEbP1) *(archive.ph · 2026-11-03T06:49:15)*
  > CSS has two new positional alignment keywords as part of CSS Box Alignment Level 3: flow-start and flow-end. These are defined as &lt;strong&gt;aliases for the existing flex-start and flex-end keywords&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17380.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Fri, 04 Sep 20...
- [web-features consumers report for 2026-09-01 · Issue #4287 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4287) *(github.com · 2026-09-01T08:55:15)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > https://github.com/web-platform-dx/web-features/issues/4282 used by https://&lt;strong&gt;chromestatus.com/feature/5069051687731200&lt;/strong&gt;
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another ta...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17743.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069051687731200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Philip Jägenstedt Thu, 15 Oct 2026 02:10:42 ...
- [\[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17728.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords 'Celeste Pan' via blink-dev Wed, 14 Oct 2026 11:04:0...
- [Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords](http://www.mail-archive.com/blink-dev@chromium.org/msg17830.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/csswg-drafts/pull/14539`)*
  > Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS flow-start and flow-end alignment keywords Chris Harrelson Wed, 21 Oct 2026 09:34:06 -0...

## 📚 Platform Documentation & Specifications

- [CSS Align: \`flow-start\` and \`flow-end\` as aliases for \`flex-start\` and \`flex-end\` · Issue #1455 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1455) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/723) *(github.com)*
- [web-features consumers report for 2026-09-01 · Issue #4287 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4287) *(github.com)*
- [Add flow-start/flow-end values to CSS alignment properties by Elchi3 · Pull Request #31019 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31019) *(github.com)*
- [Weekly hardening 2026-10-04: build 11 pending demos, v149 critique batch, margin-trim goal-setting fix by PaulKinlan · Pull Request #23 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/23) *(github.com)*
- [align-content CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-content) *(developer.mozilla.org)*
- [align-items CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items) *(developer.mozilla.org)*
- [align-content CSS property - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/align-content) *(developer.mozilla.org)*
- [\[css-grid-3\]\[masonry\] For \`align-items\`/\`justify-items\`, should \`fill-reverse\` affect the definition of \`start\` and \`end\`? · Issue #14052 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14052) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 11 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5069051687731200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/csswg-drafts/pull/14539" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"CSS flow-start and flow-end alignment keywords" API` — *Core feature API query* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"fill-reverse" OR "track-reverse" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS flow-start and flow-end alignment keywords" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"flow-start" OR "flow-end" "flex-start" CSS alignment` — *Find developer blog posts and tutorials explaining the new flow-start and flow-end alignment value aliases.* (8 returned)
  - `"justify-content" OR "align-items" "flow-start" OR "flow-end" CSS` — *Discover code examples and CSS property declarations using flow-start and flow-end keywords.* (8 returned)
  - `"flow-start" OR "flow-end" "grid-lanes" OR "masonry" site:github.com/w3c/csswg-drafts` — *Locate W3C CSSWG issues and pull requests discussing flow-start/flow-end in relation to Masonry and Grid Lanes placement reversal.* (8 returned)
  - `"flow-start" "flow-end" site:chromestatus.com OR "Intent to Ship" OR "Intent to Prototype"` — *Track browser vendor implementation intents and web platform feature tracking for flow-start and flow-end keywords.* (2 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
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
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5069051687731200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5069051687731200)
- [Specification](https://github.com/w3c/csswg-drafts/pull/14539)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/555299635)
