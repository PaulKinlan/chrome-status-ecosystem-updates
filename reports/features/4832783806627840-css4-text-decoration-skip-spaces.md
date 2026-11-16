# CSS4 text-decoration-skip-spaces

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

The text-decoration-skip-spaces CSS property controls whether text decoration lines (underlines, overlines, line-throughs, etc.) skip over whitespace characters. This allows authors to prevent decorations from being drawn under spaces, which is often more visually appealing.

### Motivation

Currently there is no web standard way to control whether text decorations (underlines, overlines, line-throughs) appear over whitespace characters. Authors commonly want to suppress the underline under leading/trailing spaces in inline elements, but CSS provides no mechanism for this. The \`text-decoration-skip-spaces\` property fills this gap, allowing precise control over decoration rendering around whitespace. This is useful for navigation menus, links, and any text where the decoration should visually attach only to non-space characters.

## Ecosystem Status

- **Momentum:** High (+210 points since 2026-10-19; footprint 395 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`text-decoration-skip-spaces\` property, part of the CSS Text Decoration Module Level 4, addresses a long-standing typographic pain point by letting developers prevent underlines, overlines, and strikethroughs from rendering across whitespace. While moving forward in Chrome 155, it currently remains a volatile, single-engine feature requiring careful monitoring before cross-browser adoption.

### Recommendations
- Actionable Advice: Treat this feature as a progressive enhancement for Chromium-based browsers, ensuring that fallback layouts degrade gracefully in environments where whitespace decoration skipping is unsupported.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`text-decoration`](https://webstatus.dev/features/text-decoration), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 80.9% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 82.4% · Safari 84.4%

## 📰 Ecosystem Blogs & Articles

- [github.io](https://webplatform.github.io/docs/css/properties/text-decoration-skip) *(webplatform.github.io)*
  > The \*\*\`text-decoration-skip-spaces\`\*\* property (part of the \*\*CSS Text Decoration Module Level 4\*\* MDN emphasizes its impact on typography and legibility, explaining how skipping whitespace characters (such as standard spaces \`U+0020\`, non-breaking s...
- [github.io](https://web-platform-dx.github.io/web-features-explorer/features/text-decoration-skip-spaces) *(web-platform-dx.github.io)*
  > The \*\*\`text-decoration-skip-spaces\`\*\* property (part of the \*\*CSS Text Decoration Module Level 4\*\*) gives web developers granular control over whether text decoration lines—such as underlines, overlines, and line-throughs—are drawn across whitespace ...
- [letorey.co.uk](https://new.letorey.co.uk/blog/text-decoration-skip) *(new.letorey.co.uk)*
  > Historically, inline elements with applied text decorations (like \`&lt;a&gt;\` link tags or \`&lt;del&gt;\` strikethroughs) would extend decoration lines across spaces, non-breaking spaces, and adjacent letter/word-spacing Earlier iterations of the specification at...
- [css - Can i exclude spaces from text decoration? - Stack Overflow](https://stackoverflow.com/questions/72692992/can-i-exclude-spaces-from-text-decoration) *(stackoverflow.com)*
  > Historically, inline elements with applied text decorations (like \`&lt;a&gt;\` link tags or \`&lt;del&gt;\` strikethroughs) would extend decoration lines across spaces, non-breaking spaces, and adjacent letter/word-spacing Prior to this standardization, developers ...
- [css.properties](https://css.properties/text-decoration-skip-spaces) *(css.properties)*
  > \*\*Property Documentation & Syntax\*\*: MDN documents \`text-decoration-skip-spaces\` as a longhand sub-property in CSS4 Text Decoration
- [webstatus.dev](https://webstatus.dev/features/text-decoration-skip-spaces) *(webstatus.dev)*
  > \*\*Standardization Rationale\*\*: On Chrome Platform Status and the Web Platform DX developer signals tracker, the feature is highlighted as a long-requested solution
- [google.com](https://issuetracker.google.com/issues/40862777) *(issuetracker.google.com)*
  > \*\*Web Platform Tests\*\*: Issues tracked on W3C and Chromium issue boards focus on unifying baseline behavior across browser engines so that line-wrapped elements cleanly drop underlines on trailing spaces at line ends
- [bram.us](https://www.bram.us/2017/06/16/nicer-css-underlines-with-text-decoration-skip-ink) *(bram.us)*
  > \*\*Evolution from \`text-decoration-skip\` Shorthand\*\*: Tutorials on \*CSS-Tricks\* and articles by Google Chrome DevRel engineer Bramus Van Damme document the historical transition of CSS text decoration properties
- [text-decoration-skip \| CSS-Tricks](https://css-tricks.com/almanac/properties/t/text-decoration-skip) *(css-tricks.com)*
  > \*\*Evolution from \`text-decoration-skip\` Shorthand\*\*: Tutorials on \*CSS-Tricks\* and articles by Google Chrome DevRel engineer Bramus Van Damme document the historical transition of CSS text decoration properties The CSS Working Group subsequently spli...
- [\[blink-dev\] Intent to Prototype: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg16310.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS4 text-decoration-skip-spaces Chromestatus Fri, 10 Apr 2026 06:04:22 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Ready for Developer Testing: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg16534.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: CSS4 text-decoration-skip-spaces Chromestatus Fri, 15 May 2026 06:03:13 -0700 Contact emails \[ema...
- [\[blink-dev\] Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17140.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS4 text-decoration-skip-spaces Chromestatus Tue, 11 Aug 2026 06:02:57 -0700 Contact emails \[email&#160;protected\] Specifi...
- [\[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17185.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Perry Mon, 17 Aug 2026 08:45:32 -0700 Thanks Dan. My plan is to ship with 'none' a...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17232.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Chris Harrelson Wed, 19 Aug 2026 09:45:03 -0700 TL;DR please update to mat...
- [\[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17159.html) *(mail-archive.com)*
  > We talked about this during the API Owners call today and something that came up was this Issue 6 in the spec: https://drafts.csswg.org/css-text-decor-4/#issue-4229bfce Is your plan to ship with &#x27;none&#x27; as the default, or try &#x27;end&#x27;...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17377.html) *(mail-archive.com)*
  > I also think this situation is uncommon in existing sites; developers have to go out of their way to cause extra spaces to appear next to a run of text. (Also note: the default does \*not\* skip spaces in the middle of text.) I did notice that there do...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17370.html) *(mail-archive.com)*
  > I also think this situation is uncommon &gt;&gt; in existing sites; developers have to go out of their way to cause extra &gt;&gt; spaces to appear next to a run of text. (Also note: the default does \*not\* &gt;&gt; skip spaces in the middle of text.)...
- [\[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17227.html) *(mail-archive.com)*
  > &gt; Authors commonly want to suppress the underline under leading/trailing &gt; spaces in inline elements, but CSS provides no mechanism for this. &lt;strong&gt;The &gt; \`text-decoration-skip-spaces\` property fills this gap, allowing precise &gt; control ...
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/155) *(chromestatus.com · 2026-10-06T00:00:00)*
  > The text-decoration-skip-spaces CSS property &lt;strong&gt;controls whether text decoration lines (underlines, overlines, line-throughs, etc.) skip over whitespace characters&lt;/strong&gt;.
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com · 2026-11-08T00:00:00)*
  > &lt;strong&gt;Do not declare text-decoration-skip-spaces unless the decoration should visibly cover padding (none) or break between every word (all).&lt;/strong&gt;
- [text-decoration-skip-spaces - Modern CSS Daily](https://modern-css.davecross.co.uk/2026/11/14/text-decoration-skip-spaces) *(modern-css.davecross.co.uk · 2026-11-14T00:00:00)*
  > text-decoration-skip-spaces &lt;strong&gt;controls whether a text decoration—such as an underline, overline, or line-through—skips spaces at the start or end of a line&lt;/strong&gt;. It is useful when a decoration would otherwise extend through whitespace and c...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17311.html) *(mail-archive.com)*
  > Current tests are here &gt; &lt;https://wpt.fyi/results/css/css-text-decor?label=master&amp;label=experimental&amp;aligned&amp;q=text-decoration-skip-spaces-001.html or text-decoration-skip-spaces-002.html or text-decoration-skip-spaces-003.html or t...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17331.html) *(mail-archive.com)*
  > Current tests are here &gt;&gt; &lt;https://wpt.fyi/results/css/css-text-decor?label=master&amp;label=experimental&amp;aligned&amp;q=text-decoration-skip-spaces-001.html or text-decoration-skip-spaces-002.html or text-decoration-skip-spaces-003.html ...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17378.html) *(mail-archive.com)*
  > Current tests are here &lt;https://wpt.fyi/results/css/css-text-decor?label=master&amp;label=experimental&amp;aligned&amp;q=text-decoration-skip-spaces-001.html or text-decoration-skip-spaces-002.html or text-decoration-skip-spaces-003.html or text-d...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg16310.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > \[blink-dev\] Intent to Prototype: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS4 text-decoration-skip-spaces Chromestatus Fri, 10 Apr 2026 06:04:22 -0700 Contact emails \[email&#16...
- [\[blink-dev\] Ready for Developer Testing: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg16534.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > \[blink-dev\] Ready for Developer Testing: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: CSS4 text-decoration-skip-spaces Chromestatus Fri, 15 May 2026 06:03:13 -0700 Contact e...
- [\[blink-dev\] Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17140.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > \[blink-dev\] Intent to Ship: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS4 text-decoration-skip-spaces Chromestatus Tue, 11 Aug 2026 06:02:57 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17185.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Perry Mon, 17 Aug 2026 08:45:32 -0700 Thanks Dan. My plan is to ship wit...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces](http://www.mail-archive.com/blink-dev@chromium.org/msg17232.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS4 text-decoration-skip-spaces Chris Harrelson Wed, 19 Aug 2026 09:45:03 -0700 TL;DR please upd...
- [Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30575) *(github.com)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh ...
- [\`text-decoration-skip-spaces\` · Issue #4344 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4344) *(github.com · 2026-09-11T11:12:12)* *(Cites: `https://chromestatus.com/feature/4832783806627840`)*
  > \`text-decoration-skip-spaces\` · Issue #4344 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your sessio...
- [csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-text-decor-4/Overview.bs) *(github.com)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#text-decoration-skip-spaces-property`)*
  > Shortname: css-text-decor · Level: 4 · Status: ED · Work Status: Exploring · Group: csswg · ED: https://&lt;strong&gt;drafts.csswg.org/css-text-decor-4&lt;/strong&gt;/ TR: https://www.w3.org/TR/css-text-decor-4/ Previous Version: https://www.w3.org/TR/...
- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/css-text-decor-4) *(w3.org)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#text-decoration-skip-spaces-property`)*
  > The CSSWG resolved to be split skipping functionality into individual properties along the lines of text-decoration-skip-ink, to improve its cascading behavior. See discussion and resolution. This section is a rough draft and has not yet be...
- [\[css-text-decor-4\] Should text-decoration-skip-spaces skip lines containing only preserved spaces? · Issue #14683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14683) *(github.com · 2026-10-27T14:18:01)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#text-decoration-skip-spaces-property`)*
  > Following up on #4653 with a compatibility report from Chromium: should text-decoration-skip-spaces: start end have a special case for lines consisting entirely of preserved spaces? Spec: https://&lt;strong&gt;drafts.csswg.org/css-text-decor-4&lt;/s...

## 📚 Platform Documentation & Specifications

- [CSS text decoration - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [github.com](https://github.com/web-platform-dx/developer-signals/issues/956) *(github.com)*
- [Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30575) *(github.com)*
- [\`text-decoration-skip-spaces\` · Issue #4344 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4344) *(github.com)*
- [csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-text-decor-4/Overview.bs) *(github.com)*
- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/css-text-decor-4) *(w3.org)*
- [\[css-text-decor-4\] Should text-decoration-skip-spaces skip lines containing only preserved spaces? · Issue #14683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14683) *(github.com)*
- [CSS4 text-decoration-skip-spaces · Issue #1164 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1164) *(github.com)*
- [CSS text decoration - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_text_decoration) *(developer.mozilla.org)*
- [\[css-text-decor\] text-decoration-skip: spaces should not skip Mongolian NNBSP · Issue #3393 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/3393) *(github.com)*
- [\[css-text-decor\] Add auto value for text-decoration-skip: · Issue #727 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/727) *(github.com)*
- [\[css-text-decor\] selective toggling in the text-decoration-skip property. · Issue #843 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/843) *(github.com)*
- [\[css-text-decor-4\] Variants of text-decoration-skip-spaces:end behavior, and initial value · Issue #4653 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/4653) *(github.com)*
- [\[css-text-decor-4\] Don't skip visible word-separators when skipping only leading/trailing spaces · Issue #5249 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/5249) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 11 planned queries — **30 verified relevant**
  - `"chromestatus.com/feature/4832783806627840" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-text-decor-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS4 text-decoration-skip-spaces" API` — *Core feature API query* (8 returned)
  - `"CSS4 text-decoration-skip-spaces" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"text-decoration-skip-spaces" OR "line-throughs" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS4 text-decoration-skip-spaces" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS4 text-decoration-skip-spaces" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-decoration-skip-spaces" OR "text-decoration-skip: spaces" CSS underline guide` — *Finds developer blogs, tutorials, and practical articles explaining how to use text-decoration-skip-spaces to control underlines on whitespace.* (8 returned)
  - `"text-decoration-skip-spaces" site:csswg.org OR site:developer.mozilla.org OR "css-text-decor-4"` — *Locates official specification documents, MDN web docs, and syntax reference material for text-decoration-skip-spaces.* (8 returned)
  - `"text-decoration-skip-spaces" "Intent to" OR "Chrome status" OR "WebKit" OR site:caniuse.com` — *Discovers browser engine implementation status, intent-to-ship threads, and compatibility updates across major browsers.* (8 returned)
  - `"text-decoration-skip-spaces" site:github.com/w3c/csswg-drafts OR site:reddit.com/r/css` — *Tracks CSS Working Group issue discussions, community feedback, and developer debates around skipping spaces in text decorations.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "text-decoration", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "text-decoration": Chrome 89.4% passing (stable)*
- **Sources cited by the AI synthesis:** 2 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4832783806627840)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4832783806627840)
- [Specification](https://drafts.csswg.org/css-text-decor-4/#text-decoration-skip-spaces-property)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40862777)
