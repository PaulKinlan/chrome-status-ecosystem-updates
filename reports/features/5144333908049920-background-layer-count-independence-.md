# Background layer count independence 

> **Report Week:** 2026-W51 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Makes the computed value of the background-\* longhands keep the number of comma-separated values the author specified, instead of repeating or truncating it to the background-image layer count. Repeating and truncating are used-value behavior: "The computed values of the coordinating list properties are not affected by such truncation or repetition." This feature implements the behavior defined in the https://drafts.csswg.org/css-values-4/ Appendix A.

### Motivation

The behavior defined in the "Appendix A: Coordinating List-Valued Properties" of the CSS Values And Units L4 specification has been discussed recently and agreed that it should stand. This makes Chrome the only browser diverging in the specified behavior.

## Ecosystem Status

- **Momentum:** Moderate (+60 points since 2026-11-16; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Background layer count independence brings Chromium 159 into strict alignment with CSS Values and Units Module Level 4, ensuring computed values for background longhands retain author-declared comma-separated counts rather than repeating or truncating to match the image layer count. Because visual rendering relies on used values and remains completely unchanged, the update is widely welcomed as an overdue interoperability fix across the web platform. Full cross-browser consensus is now achieved, ending Chromium's long-standing status as the sole diverging engine.

### Recommendations
- Actionable Advice: Teams do not need to adjust production CSS rules, as background rendering logic is unaffected. However, engineers should audit test suites, CSS-in-JS libraries, and scripts that query getComputedStyle() to ensure they do not assume background longhand values collapse to the background-image length.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background`](https://webstatus.dev/features/background)*

- Share of tests passing in the web-features group `background` on [wpt.fyi](https://wpt.fyi/results?q=feature:background) (via webstatus.dev) — stable: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%; experimental: Chrome 99.4% · Edge 98.8% · Firefox 98.8% · Safari 91.4%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/eny3Exk0b8w/m/HiXscXadAgAJ) *(groups.google.com)*
  > \*\*Background layer count independence\*\* is a CSS web-platform interoperability fix that aligns Chromium’s implementation of coordinating list properties with the \*\*CSS Values and Units Module Level 4 (Appendix A: Coordinating List-Valued Properties)\*...
- [Stop Assuming Background Longhands Collapse to the Image Layer Count — Chrome 159 Keeps the Author List \| by Neo Tang \| Nov, 2026 \| Medium](https://medium.com/@tangweikun123/stop-assuming-background-longhands-collapse-to-the-image-layer-count-chrome-159-keeps-the-author-4aa55149f778) *(medium.com)*
  > \*\*Background layer count independence\*\* is a CSS web-platform interoperability fix that aligns Chromium’s implementation of coordinating list properties with the \*\*CSS Values and Units Module Level 4 (Appendix A: Coordinating List-Valued Properties)\*...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*The Core Behavior\*\*: When an author declares multiple comma-separated values on \`background-\*\` longhands (such as \`background-position\`, \`background-size\`, or \`background-repeat\`), the \*\*computed value\*\* now retains the exact number of comma-separa...
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com)*
  > \*\*Computed vs. Used Values\*\*: Previously, Chromium repeated or truncated the computed lists of \`background-\*\` longhands to match the number of layers in \`background-image\` Highlighted alongside related CSS updates (such as \`CSSImportRule.styleSheet\` ...
- [appspot.com](https://cr-status.appspot.com/feature/5144333908049920/activity) *(cr-status.appspot.com)*
  > Tooling authors pointed out that developer-facing docs on MDN do not require conceptual overhauls because the visible painting rules remain the same, but documentation covering computed values and JavaScript property inspection will now reflect unifo...
- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact emails \[email&#160;protected\] S...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:36:49 -0700 Some of the linked...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 LGTM1; thanks for the note abou...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23:44 -0700 LGTM2 On Tue, Oct 27...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17878.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:24:48 -0700 Actually I take that...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17883.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Daniel Bratell Wed, 28 Oct 2026 07:56:22 -0700 LGTM2 (Adoption now a...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17884.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 08:15:52 -0700 LGTM3 assuming the...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17893.html) *(mail-archive.com)*
  > &lt;strong&gt;Makes the computed value of the background- longhands keep&lt;/strong&gt; the · number of comma-separated values the author specified, instead of
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17887.html) *(mail-archive.com)*
  > …/&lt;strong&gt;WebKit/: Shipped/Shipping (https://developer.apple.com/documentation/safari-technology-preview-release-notes/stp-release-246)&lt;/strong&gt; See the bug…
- [CSS Values and Units Module Level 4](https://w3c.github.io/csswg-drafts/css-values-4) *(w3c.github.io)*
  > A typical example is the &lt;strong&gt;list-valued background- properties, which can specify multiple background image layers&lt;/strong&gt;.
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > …longhand properties, such as background-repeat and background-size, now &lt;strong&gt;keep the number of comma-separated values&lt;/strong&gt; that you specified.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17853.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Background layer count independence Chromestatus Mon, 26 Oct 2026 14:56:27 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Prototype: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17365.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Intent to Prototype: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Background layer count independence Chromestatus Fri, 04 Sep 2026 03:09:07 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17892.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 10:36:49 -0700 Some of ...
- [\[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17865.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Background layer count independence Alex Russell Tue, 27 Oct 2026 12:08:31 -0700 LGTM1; thanks for the...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17877.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:23:44 -0700 LGTM2 On T...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17878.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Chris Harrelson Tue, 27 Oct 2026 22:24:48 -0700 Actually I...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17883.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Daniel Bratell Wed, 28 Oct 2026 07:56:22 -0700 LGTM2 (Adop...
- [Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence](http://www.mail-archive.com/blink-dev@chromium.org/msg17884.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5144333908049920`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Background layer count independence Philip Jägenstedt Wed, 28 Oct 2026 08:15:52 -0700 LGTM3 as...

## 📚 Platform Documentation & Specifications

- [CSS Values and Units Module Level 4](https://www.w3.org/TR/2023/WD-css-values-4-20230406) *(w3.org)*
- [CSS Values and Units Module Level 4](https://www.w3.org/TR/2023/WD-css-values-4-20231218) *(w3.org)*
- [CSS WG Blog – CSS Values and Units Level 4 WD Updated](https://www.w3.org/blog/CSS/2022/10/19/css-values-4-lcwd) *(w3.org)*
- [\[css-values\]\[css-backgrounds\]\[css-animations\]\[css-transitions\]\[fill-stroke\] How to handle linked list-valued properties? · Issue #7164 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/7164) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 11 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/5144333908049920" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-values-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Background layer count independence " API` — *Core feature API query* (8 returned)
  - `"Background layer count independence " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "comma-separated" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Background layer count independence " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Background layer count independence " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"coordinating list-valued properties" css values background` — *Explores developer guides and articles explaining how CSS coordinating list properties calculate computed vs used values.* (8 returned)
  - `getComputedStyle background-size background-image "computed value" comma` — *Finds code snippets demonstrating JavaScript computed style inspection of mismatched background layer lists.* (8 returned)
  - `"Background layer count independence" Chrome OR Chromium status` — *Tracks Chromium intent to ship, release notes, and browser compatibility updates regarding background layer count independence.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "coordinating list-valued properties" OR "linked properties"` — *Discovers CSS Working Group specification debates, resolution notes, and vendor alignment issues around Appendix A.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "background", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "background": Chrome 99.4% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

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
