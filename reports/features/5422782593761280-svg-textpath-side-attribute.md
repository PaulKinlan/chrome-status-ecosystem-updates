# SVG textPath side attribute

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Allows authors to choose which side of a path SVG text follows using the side attribute on the textPath element. Setting side="right" effectively reverses the path direction for text layout, making it easy to place text inside or outside a circular path without duplicating or manually reversing the path data.

### Motivation

Authors placing text along a path have no way to flip which side of the path the text appears on. The side attribute lets authors write side="right" to place text on the opposite side of the path, without duplicating or reversing the path data. This helps label both the inside and outside of a shape, such as a circular path, with different text on each side.

## Ecosystem Status

- **Momentum:** High (+140 points since 2026-11-09; footprint 365 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The SVG \`&lt;textPath&gt;\` \`side\` attribute is an SVG 2 specification feature that allows developers to toggle text placement along path geometry via \`side="right"\`, resolving a long-standing pain point for rendering text along curved shapes without duplicating or manually inverting path data. Firefox has supported path rendering for \`side\` since version 61 alongside recent DOM additions, Chromium is shipping support in Chrome 158, and WebKit is actively pursuing implementation. This momentum signals that full baseline cross-browser interoperability for modern SVG text positioning is near.

### Recommendations
- Actionable Advice: Web development teams can begin incorporating \`side="right"\` progressively for circular badges and curved labels, using SVG feature detection or legacy path fallbacks where strict backward compatibility is required. Existing SVG design pipelines should be audited to replace redundant reversed path declarations as cross-browser baseline support solidifies.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed]

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5422782593761280?gate=5533956580704256) *(chromestatus.com)*
  > Setting \`side="right"\` effectively flips the layout direction of the text along the path geometry
- [perfectvector.com](https://perfectvector.com/blog/svg-text-on-path) *(perfectvector.com)*
  > This eliminates a long-standing web design pain point: previously, placing text inside vs. outside a curve (or creating circular badges with text along both top and bottom edges) required duplicating path data in reverse direction or generating separ...
- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/5422782593761280?gate=5533956580704256) *(img480-dot-cr-status.appspot.com)*
  > Chrome notes the core motivation: allowing web authors to label both the inside and outside of a shape (like a circular seal) without duplicating path data
- [svglab.app](https://svglab.app/blog/how-to-put-text-on-a-curved-path-in-svg) *(svglab.app)*
  > \*\*Practical Design & Web Badges (PerfectVector / SVG Lab)\*\*: Developer tutorials exploring circular text layout (such as badges, round logos, and dynamic menu curves) discuss \`side="right"\` as a major quality-of-life update Historically, web designer...
- [youtube.com](https://www.youtube.com/watch?v=91A4-iYK1zY) *(youtube.com)*
  > Recent guides highlight how pairing \`side="right"\` with \`startOffset\` allows semantic, screen-reader-accessible SVG text paths that remain responsive and fully editable
- [SVG Text On Path—Part 2 - Vanseo Design](https://vanseodesign.com/web-design/svg-text-on-pathpart-2) *(vanseodesign.com)*
  > \*\*SVG 2 Evolution Analyses (Vanseo Design & Web Blogs)\*\*: Retrospectives on SVG text capabilities emphasize that \`side\` (alongside direct \`d\` attributes on \`&lt;textPath&gt;\`) completes modern SVG text alignment capabilities, bringing browser-native text l...
- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specification htt...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17508.html) *(mail-archive.com)*
  > …&gt;&gt; &gt;&gt; Summary &gt;&gt; &lt;strong&gt;The side attribute on the SVG &lt;textPath&gt; element places text on the &gt;&gt; opposite side of the path, equivalent to reversing the path direction&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17520.html) *(mail-archive.com)*
  > lets authors write &lt;strong&gt;side&lt;/strong&gt;=&quot;right&quot; to place text on the opposite side · The side &gt;&gt;&gt; attribute is visible ... &lt;strong&gt;SVG attribute&lt;/strong&gt; in &gt;&gt;&gt; the Elements panel.
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17590.html) *(mail-archive.com)*
  > Hyowon Kim Tue, 29 Sep 2026 20:07:11 -0700 &#x27;&lt;strong&gt;side&#x27; isn&#x27;t actually part of the published SVG WebIDL yet — it&#x27;s a known&lt;/strong&gt; &lt;strong&gt;gap in the spec&lt;/strong&gt;, tracked at https://github.com/w3c/svgwg/issues/1086.
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)*
  > Specification https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute Summary &lt;strong&gt;The side attribute on the SVG &lt;textPath&gt; element places text on the opposite&lt;/strong&gt; &lt;strong&gt;side of&lt;/strong&gt;…
- [SVG &lt;textPath&gt; Element - GeeksforGeeks](https://www.geeksforgeeks.org/html/svg-textpath-element) *(geeksforgeeks.org · 2022-03-31T11:08:40)*
  > &lt;strong&gt;side: Which side of the path the text should be rendered&lt;/strong&gt;. · spacing: How the space between glyphs should be handled.
- [SVG TextPath: How to Bend Text Along the Shape of a Path](https://hyring.com/learn/svg/textpath) *(hyring.com · 2026-06-22T18:30:00)*
  > method is &#x27;align&#x27; (default) or &#x27;stretch&#x27; glyph placement · side is &#x27;left&#x27; (default) or &#x27;right&#x27; of the &lt;strong&gt;path direction&lt;/strong&gt;
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17507.html) *(mail-archive.com)*
  > Will this feature be supported on all six Blink platforms (Windows, Mac, · &lt;strong&gt;Linux, ChromeOS, Android, and Android WebView&lt;/strong&gt;)?
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17506.html) *(mail-archive.com)*
  > No new security concerns. &lt;strong&gt;The attribute only changes where already-visible&lt;/strong&gt; · text is rendered along a path.
- [d3.js - How to set \`side: right\` of \`textPath\` in Chrome? - Stack Overflow](https://stackoverflow.com/questions/57949804/how-to-set-side-right-of-textpath-in-chrome) *(stackoverflow.com · 2019-09-16T00:00:00)*
  > If you wish to keep the original ... for your &lt;strong&gt;textPath&lt;/strong&gt;. But my comment was really asking you to show us how you do define this path. ...
- [SVG element: textPath: side \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/mdn-svg_elements_textpath_side) *(caniuse.com)*
  > Safari: ❌ 3.1 - 27.1: &lt;strong&gt;Not supported&lt;/strong&gt; · ❌ 27.2: Not supported · &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop and mobile web…
- [SVG textPath on inner circle - Prince forum](https://www.princexml.com/forum/topic/5171/svg-textpath-on-inner-circle) *(princexml.com · 2025-08-25T00:00:00)*
  > The textPath &#x27;side&#x27; attribute was introduced in SVG 2, and is &lt;strong&gt;only supported by Firefox so far&lt;/strong&gt;. To get the same effect without side=&quot;right&quot; you&#x27;ll need to reverse the path.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specifi...
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > Chromium shipping plans: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5422782593761280&lt;/strong&gt; · This is an FYI about Chromium&#x27;s planned implementation of the existing SVG2 side attribute on…
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com · 2026-09-22T08:54:28)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. Y...
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > \`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refr...

## 📚 Platform Documentation & Specifications

- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [side - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/side) *(developer.mozilla.org)*
- [\`&lt;textPath side="…"&gt;\` SVG attribute · Issue #4478 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com)*
- [\[SVG2\] Implement the side attribute for SVG &lt;textPath&gt; element by Ahmad-S792 · Pull Request #66616 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/66616) *(github.com)*
- [Text — SVG 2](https://www.w3.org/TR/SVG2/text.html) *(w3.org)*
- [side - SVG \| MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/side) *(developer.mozilla.org)*
- [SVGTextPathElement - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement) *(developer.mozilla.org)*
- [&lt;textPath&gt; - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/textPath) *(developer.mozilla.org)*
- [Text — SVG 2](https://www.w3.org/TR/SVG/text.html) *(w3.org)*
- [content/files/en-us/web/svg/attribute/side/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/svg/attribute/side/index.md?plain=1) *(github.com)*
- [Support textPath path and shape geometry sources and resolve side, method and spacing by jwmcglynn · Pull Request #1257 · jwmcglynn/donner · GitHub](https://github.com/jwmcglynn/donner/pull/1257) *(github.com)*
- [Add 'side' attribute to SVGTextPathElement IDL by hyowon-igalia · Pull Request #1185 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/pull/1185) *(github.com)*
- [Remove "side" attribute from "textPath" · Issue #1068 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1068) *(github.com)*
- [2034371 - Add textPath side attribute to SVG DOM](https://bugzilla.mozilla.org/show_bug.cgi?id=2034371) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 10 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/5422782593761280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"w3c.github.io/svgwg/svg2-draft/text.html" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SVG textPath side attribute" API` — *Core feature API query* (8 returned)
  - `"SVG textPath side attribute" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SVG textPath side attribute" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SVG textPath side attribute" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"textPath" "side" svg text along path tutorial OR guide` — *Find tutorials and practical developer guides explaining how to position text along an SVG path using the side attribute.* (8 returned)
  - `"textPath" "side=right" OR "side=left" svg code example` — *Search for SVG code examples demonstrating usage of side="right" and side="left" on textPath elements.* (8 returned)
  - `"textPath" "side" attribute support chrome OR safari OR firefox` — *Track browser support, release announcements, and implementation status for the textPath side attribute across major engines.* (8 returned)
  - `"textPath" "side" (site:github.com OR site:bugs.chromium.org OR site:bugzilla.mozilla.org)` — *Locate web standards discussions, bug trackers, and spec feedback regarding the SVG textPath side attribute.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 5 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5422782593761280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5422782593761280)
- [Specification](https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40362379)
