# CSS text-decoration-inset

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

CSS text-decoration-inset controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges. It supports auto, length, and percentage values, including one-value and two-value syntax for setting the start and end offsets. This lets developers adjust decoration spacing and create reveal effects with native text decorations instead of background gradients or additional elements.   sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

### Motivation

This change implements CSS text-decoration-inset (CSS Text Decoration Level 4), including percentage values. It gives authors direct control over decoration inset and reduces the need for wrapper/pseudo-element workarounds used to fine-tune underline/overline/line-through rendering.    sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

## Ecosystem Status

- **Momentum:** High (+150 points since 2026-11-02; footprint 410 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** CSS text-decoration-inset (part of CSS Text Decoration Level 4) gives authors native control over trimming or extending underlines, overlines, and line-throughs relative to inline text boundaries. With Chrome 157 enabling percentage and length support by default alongside earlier implementation in Firefox 146 and recent WebKit Safari Technology Preview builds, the feature has achieved broad multi-engine consensus. It eliminates legacy workarounds that relied on pseudo-elements or background gradients, offering robust support for multiline text wrapping.

### Recommendations
- Actionable Advice: Development teams should leverage text-decoration-inset today using progressive enhancement via \`@supports (text-decoration-inset: 1px)\`. Wrapping custom inset rules or hover transitions in feature queries ensures modern browsers render refined decorative lines while older browsers gracefully display traditional text decorations.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`text-decoration`](https://webstatus.dev/features/text-decoration), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 81.4% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 82.4% · Safari 83.9%

## 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/blog/new-in-chrome-154?hl=en) *(developer.chrome.com)*
  > The \`text-decoration-inset\` CSS property controls how far text decorations (underlines, overlines, and line-throughs) are inset (trimmed) or outset (extended) relative to the start and end edges of a text run \*\*Syntax:\*\* Accepts \`auto\`, \`&lt;length&gt;\`, o...
- [youtube.com](https://m.youtube.com/shorts/slGH6f2XY7E) *(m.youtube.com)*
  > \*\*Behavior:\*\* Positive values shorten/inset the decoration; negative values extend/outset it past the text boundaries These legacy approaches broke whenever text wrapped across multiple lines. \`text-decoration-inset\` handles inline fragments natively...
- [artdirectiondaily.com](https://artdirectiondaily.com/issues/2026-11-08-chrome-underline-stops-short-word.html) *(artdirectiondaily.com)*
  > These legacy approaches broke whenever text wrapped across multiple lines These legacy approaches broke whenever text wrapped across multiple lines. \`text-decoration-inset\` handles inline fragments natively, preserving line wrapping and accessibility...
- [text-decoration-inset is Like Padding for Text Decorations \| CSS-Tricks](https://css-tricks.com/text-decoration-inset-is-like-padding-for-text-decorations) *(css-tricks.com)*
  > \*\*Focus:\*\* Conceptual overview and practical problem-solving \*\*Key Insights:\*\* CSS-Tricks frames \`text-decoration-inset\` as "padding for text decorations
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com)*
  > \*\*Focus:\*\* Browser engine integration, developer guides, and release notes
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-154-text-decoration-ux) *(alexanderburgos.netlify.app)*
  > \*\*Interoperability:\*\* Working alongside properties like \`text-underline-offset\`, \`text-decoration-skip-ink\`, and \`text-decoration-skip-spaces\` \*\*Focus:\*\* Design integration and typography precision
- [januschka.com](https://www.januschka.com/chromium-text-decoration-inset.html) *(januschka.com)*
  > \*\*Focus:\*\* Browser engine internals and rendering implementation \*\*Inline Fragmentation:\*\* In Blink, text is rendered in fragments
- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#160;protected\] \*Specification\*...
- [CSS Text Decoration Module Level 4](https://w3c.github.io/csswg-drafts/css-text-decor-4) *(w3c.github.io)*
  > CSS Text Decoration Module Level 4 CSS Text Decoration Module Level 4 Editor’s Draft , 17 August 2026 More details about this document This version: https://drafts.csswg.org/css-text-decor-4/ Latest published version: https://www.w3.org/TR/css-text-d...
- [Chrome 154  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/154) *(developer.chrome.com · 2026-09-22T00:00:00)*
  > The text-decoration-inset CSS property &lt;strong&gt;controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges&lt;/strong&gt;. It supports auto, length, and percentage values, including one-value and tw...
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com · 2026-09-02T00:00:00)*
  > The text-decoration-inset CSS property &lt;strong&gt;controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges&lt;/strong&gt;. It supports auto, length, and percentage values, including one-value and tw...
- [New in Chrome 154  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-154) *(developer.chrome.com · 2026-09-22T00:00:00)*
  > The text-decoration-inset CSS property &lt;strong&gt;lets you adjust the start and end points of an element&#x27;s text decoration so that it is inset from, extended beyond, or shifted relative to the text run edges&lt;/strong&gt;.
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > CSS text-decoration-inset &lt;strong&gt;controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges&lt;/strong&gt;. It supports auto, length, and percentage values, including one-value and two-value synta...
- [text-decoration-inset is Like Padding for Text Decorations](https://247webdevs.blogspot.com/2025/12/text-decoration-inset-is-like-padding.html) *(247webdevs.blogspot.com · 2025-12-22T15:22:48)*
  > We often animate underlines, or should I say faux ::after underlines, but with text-decoration-inset we can do it natively. In the example below I &lt;strong&gt;multiply the insets by ten on :hover&lt;/strong&gt;.
- [Chrome 157 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/157?hl=ja) *(chromestatus.com · 2026-11-04T08:08:26)*
  > サンプラー: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17259.html) *(mail-archive.com)*
  > Yes \*Flag name on about://flags\* /No information provided/ \*Finch feature name\* CSSTextDecorationInset \*Rollout plan\* Will ship enabled for all users \*Requires code in //chrome?\* False \*Tracking bug\* https://issues.chromium.org/issues/468928416 \*Esti...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17290.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; &gt;&gt; \*Initial public proposal\* &gt;&gt; \*No information provided\* &gt;&gt; &gt;&gt; \*TAG review\* &gt;&gt; \*No information provided\* &gt;&gt; &gt;&gt; \*TAG review status\* &gt;&gt; Not applicable &gt;&gt; &gt;&gt; \*Goals for exper...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17303.html) *(mail-archive.com)*
  > Can we please request signals? &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset in Firefox 146&lt;/strong&gt;, see https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146#css, though they are currently still working on su...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17304.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*TAG review\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*TAG review status\* &gt;&gt;&gt; Not appli...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17305.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*TAG review\* &gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*TAG r...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17445.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; Mozilla has already shipped support for text-decoration-inset in &gt;&gt;&gt;&gt;&gt; Firefox 146, see &gt;&gt;&gt;&gt;&gt; https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releas...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17282.html) *(mail-archive.com)*
  > Can we please request signals? &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset in Firefox 146&lt;/strong&gt;, see https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146#css, though they are currently still working on su...
- [New in Chrome 154 \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2102804599325528424) *(x.com · 2026-09-23T16:56:48)*
  > CSS text-decoration-inset &lt;strong&gt;lets you adjust the start and end points of text decorations&lt;/strong&gt;.
- [typography Archives - CSS-Tricks](https://css-tricks.com/tag/typography) *(css-tricks.com)*
  > The text-decoration-inset property solves a problem that we’ve had since the beginning of the web, which is that text decorations such as underlines extend beyond the first and last characters, resulting in vertical misalignment.
- [text-decoration-inset - Modern CSS Daily](https://modern-css.davecross.co.uk/2026/11/25/text-decoration-inset) *(modern-css.davecross.co.uk · 2026-11-25T00:00:00)*
  > &lt;strong&gt;a { text-decoration-line: underline; text-decoration-inset: 0.2em 0.4em; }&lt;/strong&gt; This is useful when a full-width decoration feels visually heavy. For example, underlines in navigation links, tabs, headings, or compact interface controls c...
- [text-decoration-inset: The CSS Trick for Perfect Text Alignment](https://www.medianic.co.uk/2026/01/29/text-decoration-inset-the-css-trick-for-perfect-text-alignment) *(medianic.co.uk · 2026-01-29T12:10:17)*
  > The syntax lets you specify different inset values: \`&lt;strong&gt;text-decoration-inset: left right;&lt;/strong&gt;\`. This means you could set a wider inset on one side than the other, enabling stylistic variations that add character to your text.
- [text-decoration-inset \| CSS CSS Properties](https://modern-css.com/reference/properties/text-decoration-inset) *(modern-css.com)*
  > span { text-decoration: underline; /\* Pushes the underline 2px further down from the text \*/ &lt;strong&gt;text-decoration-inset: 2px; }&lt;/strong&gt;
- ["text-decoration-inset" \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/?search=text-decoration-inset) *(caniuse.com)*
  > &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop and mobile web browsers.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#160;protected\] \*Spec...
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com · 2026-10-02T00:49:44)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh ...
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1649 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1649) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ Bug: 468928416, 498974811 Change-Id: I177fe03d66a65ee1af642abfa0b967c8ca...
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #2228 · txwdzxq/chromium · GitHub](https://github.com/txwdzxq/chromium/pull/2228) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5178263526834176&lt;/strong&gt; I2S: https://groups.google.com/a/chromium.org/g/blink-dev/c/XqfJTwXB6FI/m/Gb-ftYGoDgAJ Bug: 468928416, 498974811 Change-Id: I177fe03d66a65ee1af642abfa0b967c8ca...
- [Updates for Chrome Canary, 05 Oct 2026 by Elchi3 · Pull Request #30757 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30757) *(github.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > Updates for Chrome Canary, 05 Oct 2026 by Elchi3 · Pull Request #30757 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload ...
- [CSS Text Decoration Module Level 4](https://w3c.github.io/csswg-drafts/css-text-decor-4) *(w3c.github.io)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset`)*
  > CSS Text Decoration Module Level 4 CSS Text Decoration Module Level 4 Editor’s Draft , 17 August 2026 More details about this document This version: https://drafts.csswg.org/css-text-decor-4/ Latest published version: https://www.w3.org/TR/...
- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/css-text-decor-4) *(w3.org)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset`)*
  > The CSSWG resolved to be split skipping functionality into individual properties along the lines of text-decoration-skip-ink, to improve its cascading behavior. See discussion and resolution. This section is a rough draft and has not yet be...
- [csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-text-decor-4/Overview.bs) *(github.com)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset`)*
  > Shortname: css-text-decor · Level: 4 · Status: ED · Work Status: Exploring · Group: csswg · ED: https://&lt;strong&gt;drafts.csswg.org/css-text-decor-4&lt;/strong&gt;/ TR: https://www.w3.org/TR/css-text-decor-4/ Previous Version: https://www.w3.org/TR/...
- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/2018/WD-css-text-decor-4-20180313) *(w3.org · 2018-03-13T00:00:00)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset`)*
  > When enabled, decoration lines skip over where glyphs are drawn: interrupt the decoration line to let the shape of the text show through where the text decoration would otherwise cross over a glyph. The UA must also skip a small distance to...

## 📚 Platform Documentation & Specifications

- [text-decoration-inset CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) *(developer.mozilla.org)*
- [CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1349) *(github.com)*
- [CSS text decoration - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #1649 · bubbleswarm/chromium · GitHub](https://github.com/bubbleswarm/chromium/pull/1649) *(github.com)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #2228 · txwdzxq/chromium · GitHub](https://github.com/txwdzxq/chromium/pull/2228) *(github.com)*
- [Updates for Chrome Canary, 05 Oct 2026 by Elchi3 · Pull Request #30757 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30757) *(github.com)*
- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/css-text-decor-4) *(w3.org)*
- [csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-text-decor-4/Overview.bs) *(github.com)*
- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/2018/WD-css-text-decor-4-20180313) *(w3.org)*
- [modern-web-guidance/skills/modern-web-guidance/guides/visual-design/custom-text-decorations.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/visual-design/custom-text-decorations.md) *(github.com)*
- [1993043 - Enable layout.css.text-decoration-inset.enabled by default](https://bugzilla.mozilla.org/show_bug.cgi?id=1993043) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 72 result(s) found across 11 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/5178263526834176" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-text-decor-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-decoration-inset" API` — *Core feature API query* (8 returned)
  - `"CSS text-decoration-inset" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"static.januschka" OR "developer.mozilla" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-decoration-inset" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-decoration-inset" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-decoration-inset" CSS tutorial OR guide OR "css-tricks"` — *Search for developer tutorials, guides, and blog posts demonstrating how to use text-decoration-inset for text underline styling.* (8 returned)
  - `"text-decoration-inset" syntax OR example OR "text-decoration"` — *Find CSS code examples, valid values (lengths, percentages, start/end syntax), and practical style declarations.* (8 returned)
  - `"text-decoration-inset" site:chromestatus.com OR site:bugs.chromium.org OR site:webkit.org OR site:mozilla.org` — *Track browser implementation status, standards activity, and intent to ship/implement signals across browser engines.* (8 returned)
  - `"text-decoration-inset" OR "css-text-decor-4" site:news.ycombinator.com OR site:reddit.com/r/css OR site:caniuse.com` — *Discover developer reactions, web design discussions, and browser compatibility notes on replacing pseudo-element underline hacks.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **5 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "text-decoration", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "text-decoration": Chrome 89.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 5 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5178263526834176)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5178263526834176)
- [Specification](https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/468928416)
