# SVG textPath side attribute

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Allows authors to choose which side of a path SVG text follows using the side attribute on the textPath element. Setting side="right" effectively reverses the path direction for text layout, making it easy to place text inside or outside a circular path without duplicating or manually reversing the path data.

### Motivation

Authors placing text along a path have no way to flip which side of the path the text appears on. The side attribute lets authors write side="right" to place text on the opposite side of the path, without duplicating or reversing the path data. This helps label both the inside and outside of a shape, such as a circular path, with different text on each side.

## Ecosystem Status

- **Momentum:** Emerging (+50 points since 2026-10-26; footprint 345 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The SVG &lt;textPath&gt; side attribute is a standardized SVG 2 feature that allows web authors to lay out text on either side of an SVG path using side="left" or side="right", effectively reversing text direction without requiring duplicated path data. With Chrome 158 shipping support alongside Firefox and WebKit, the feature has achieved strong cross-browser consensus. The W3C TAG has closed review with a satisfied resolution, solidifying its place in the modern web platform.

### Recommendations
- Actionable Advice: Developers can immediately adopt side="right" to simplify dynamic SVG text layouts, badge designs, and vector graphic templates without maintaining legacy duplicate paths. For environments targeting legacy browsers without support, teams can maintain fallback path definitions or rely on build-time SVG transformations.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed]

## 📰 Ecosystem Blogs & Articles

- [princexml.com](https://www.princexml.com/forum/topic/5171/svg-textpath-on-inner-circle) *(princexml.com)*
  > \*\*Why it matters:\*\* Prior to this feature, placing text inside or underneath a curved shape (like a circular badge or badge label) required developers to manually calculate, duplicate, or draw reversed SVG \`&lt;path&gt;\` data (\`d="..."\`) \*\*Developer Forums...
- [barrd.dev](https://barrd.dev/project/circular-svg-text-two-paths-no-backwards-text) *(barrd.dev)*
  > \*\*Why it matters:\*\* Prior to this feature, placing text inside or underneath a curved shape (like a circular badge or badge label) required developers to manually calculate, duplicate, or draw reversed SVG \`&lt;path&gt;\` data (\`d="..."\`) Community discussi...
- [svglab.app](https://svglab.app/blog/how-to-put-text-on-a-curved-path-in-svg) *(svglab.app)*
  > The \`side\` attribute eliminates redundant path definitions and complex SVG path data manipulation while keeping text fully accessible and live \*\*SVG Tooling & Web Tutorials (e.g., SVG Lab & Web Design Guides):\*\* Web tools and tutorial authors highlig...
- [chrome.com](https://developer.chrome.com/release-notes/147?hl=en) *(developer.chrome.com)*
  > \*\*Chrome Developer Updates:\*\* Chrome’s web developer documentation notes broader SVG 2 \`&lt;textPath&gt;\` improvements—such as supporting inline \`path\` attributes alongside \`side\`—to streamline inline graphics creation directly within HTML
- [SVG Text On Path—Part 2 - Vanseo Design](https://vanseodesign.com/web-design/svg-text-on-pathpart-2) *(vanseodesign.com)*
  > \*\*Vanseo Design (\*SVG Text On Path\*):\*\* Technical blog posts discussing SVG 2 text path capabilities highlight how \`side\` solves historical pain points Authors note that while altering paths was the legacy solution, \`side="right"\` is significantly cl...
- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specification htt...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SVG textPath side attribute Chromestatus Tue, 18 Aug 2026 18:50:58 -0700 Contact emails \[email&#160;protected\] Specifi...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17507.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:42:47 -0700 LGTM2 On Monday, September 21, 202...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17520.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Hyowon Kim Tue, 22 Sep 2026 09:02:50 -0700 Thanks Alex and Jeffrey. I've filed an FYI with t...
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17524.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Rick Byers Wed, 23 Sep 2026 07:55:50 -0700 LGTM3 Any idea why this test &lt; https://wp...
- [SVG TextPath: How to Bend Text Along the Shape of a Path](https://hyring.com/learn/svg/textpath) *(hyring.com · 2026-06-22T18:30:00)*
  > &lt;strong&gt;side is &#x27;left&#x27; (default) or &#x27;right&#x27; of the path direction&lt;/strong&gt; ... &lt;!DOCTYPE html&gt; &lt;html&gt; &lt;body&gt; &lt;svg viewBox=&#x27;0 0 260 140&#x27;&gt; &lt;path id=&#x27;wave&#x27; d=&#x27;M 10 100 C 70 20, 190 ...
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17590.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt;&gt; &gt;&gt; &gt;&gt;&gt; Will this feature be supported on all six Blink platforms &gt;&gt; &gt;&gt;&gt; (Windows, Mac, Linux, ChromeOS, Android, and Android WebView)?Yes &gt;&gt; &gt;&gt;&gt; &gt;&gt; &gt;&gt;&gt; Is this feature ...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17508.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Will this feature be supported on all six Blink platforms (Windows, Mac, &gt;&gt; Linux, ChromeOS, Android, and Android WebView)?\* &gt;&gt; Yes &gt;&gt; &gt;&gt; \*Is this feature fully tested by web-platform-tests &gt;&gt; &lt;http...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17506.html) *(mail-archive.com)*
  > &gt; &gt; \*Will this feature be supported on all six Blink platforms (Windows, Mac, &gt; Linux, ChromeOS, Android, and Android WebView)?\* &gt; Yes &gt; &gt; \*Is this feature fully tested by web-platform-tests &gt; &lt;https://chromium.googlesource.co...
- [d3.js - How to set \`side: right\` of \`textPath\` in Chrome? - Stack Overflow](https://stackoverflow.com/questions/57949804/how-to-set-side-right-of-textpath-in-chrome) *(stackoverflow.com · 2019-09-16T00:00:00)*
  > &lt;svg viewBox=&quot;0 0 400 400&quot; &gt; &lt;!--MDN--&gt; &lt;text&gt; &lt;textPath href=&quot;#circle1&quot; side=&quot;left&quot;&gt;Side left&lt;/textPath&gt; &lt;/text&gt; &lt;text&gt; &lt;textPath href=&quot;#circle2&quot; side=&quot;right&q...
- [How to add text inside an SVG path - Stack Overflow](https://stackoverflow.com/questions/72751275/how-to-add-text-inside-an-svg-path) *(stackoverflow.com)*
  > &lt;strong&gt;The side=&quot;left\|right&quot; attribute can be used for placing the text on a specific side&lt;/strong&gt;. This can be used in combination with dominant-baseline=&quot;auto\|hanging&quot; to make the text stick to the bottom or top of the text.
- [javascript - Write text on shape path - Stack Overflow](https://stackoverflow.com/questions/53052158/write-text-on-shape-path) *(stackoverflow.com)*
  > &lt;strong&gt;If it ran counter-clockwise, the text would be on the inside, theroretically unless you set side=&quot;right&quot;&lt;/strong&gt; - but that is part of the SVG2 spec, and is not yet implemented in all browsers.
- [side · Attributes · SVG · osbo.com](https://osbo.com/svg/attributes/side) *(osbo.com)*
  > &lt;strong&gt;The side attribute for SVG specifies the side of the path the text is placed on&lt;/strong&gt;.
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > &lt;strong&gt;Allows authors to choose which side of a path SVG text follows using the side attribute on the textPath element&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specifi...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Prototype: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SVG textPath side attribute Chromestatus Tue, 18 Aug 2026 18:50:58 -0700 Contact emails \[email&#160;protecte...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17507.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:42:47 -0700 LGTM2 On Monday, Septemb...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17520.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Hyowon Kim Tue, 22 Sep 2026 09:02:50 -0700 Thanks Alex and Jeffrey. I've filed an ...
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17524.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute Rick Byers Wed, 23 Sep 2026 07:55:50 -0700 LGTM3 Any idea why this test &lt; ...
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com · 2026-09-22T08:54:28)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. Y...
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > So in #1068, we decided to keep the side attribute on textPath. @viralipurbey added some better testcase coverage on WPT. https://&lt;strong&gt;w3c.github.io/svgwg/svg2-draft/text.html&lt;/strong&gt;#InterfaceSVGTextPathElement The IDL has \[SameObject\]...
- [\[svgwg\] \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0017.html) *(lists.w3.org)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > @viralipurbey added some better testcase coverage on WPT. https://&lt;strong&gt;w3c.github.io/svgwg/svg2-draft/text.html&lt;/strong&gt;#InterfaceSVGTextPathElement The IDL has \`\`\` \[SameObject\] readonly attribute SVGAnimatedLength startOffset; \[SameObje...

## 📚 Platform Documentation & Specifications

- [Text — SVG 2](https://www.w3.org/TR/SVG2/text.html) *(w3.org)*
- [side - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/side) *(developer.mozilla.org)*
- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/issues/44162) *(github.com)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com)*
- [\[svgwg\] \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0017.html) *(lists.w3.org)*
- [\[SVG2\] Implement the side attribute for SVG &lt;textPath&gt; element by Ahmad-S792 · Pull Request #66616 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/66616) *(github.com)*
- [1446650 - Support SVG 2 side attribute for textPath](https://bugzilla.mozilla.org/show_bug.cgi?id=1446650) *(bugzilla.mozilla.org)*
- [side - SVG \| MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/side) *(developer.mozilla.org)*
- [SVGTextPathElement - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement) *(developer.mozilla.org)*
- [content/files/en-us/web/svg/attribute/side/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/svg/attribute/side/index.md?plain=1) *(github.com)*
- [&lt;textPath&gt; - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/textPath) *(developer.mozilla.org)*
- [\`&lt;textPath side="…"&gt;\` SVG attribute · Issue #4478 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 10 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/5422782593761280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"w3c.github.io/svgwg/svg2-draft/text.html" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SVG textPath side attribute" API` — *Core feature API query* (8 returned)
  - `"SVG textPath side attribute" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SVG textPath side attribute" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SVG textPath side attribute" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `SVG textPath "side" attribute tutorial "side=right"` — *Find developer guides and tutorials explaining how to use the side attribute on SVG textPath elements.* (8 returned)
  - `"<textPath" "side=" SVG path "side=right"` — *Locate code examples and markup snippets demonstrating the SVG textPath side attribute syntax.* (8 returned)
  - `"textPath" side attribute SVG "caniuse" OR "chromestatus" OR "webkit"` — *Track browser support, implementation status, and web compatibility for SVG textPath side.* (8 returned)
  - `"textPath" "side" SVG reverse path text inside outside discussion OR issue` — *Discover developer discussions, feature requests, and feedback regarding placing text along paths using the side attribute.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5422782593761280)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5422782593761280)
- [Specification](https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40362379)
