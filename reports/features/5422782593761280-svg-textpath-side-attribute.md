# SVG textPath side attribute

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Allows authors to choose which side of a path SVG text follows using the side attribute on the textPath element. Setting side="right" effectively reverses the path direction for text layout, making it easy to place text inside or outside a circular path without duplicating or manually reversing the path data.

### Motivation

Authors placing text along a path have no way to flip which side of the path the text appears on. The side attribute lets authors write side="right" to place text on the opposite side of the path, without duplicating or reversing the path data. This helps label both the inside and outside of a shape, such as a circular path, with different text on each side.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-10-26; footprint 315 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The SVG \`textPath\` \`side\` attribute simplifies text layout by allowing authors to position text on either side of a path (e.g., inside or outside a circle) via \`side="right"\` without duplicating or manually reversing path data. Having recently shipped by default in Chromium/Edge 158, the feature resolves long-standing SVG 1.1 pain points \[web-features/GitHub\] and aligns with active implementation progress across other browser engines.

### Recommendations
- Actionable Advice: Teams can utilize the attribute immediately for modern targets via progressive enhancement, ensuring fallback patterns or alternative layouts are considered for older engines lacking SVG 2 side support.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed]

## 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/v158/svg-textpath-side-attribute) *(gendn.dev)*
  > The \`side\` attribute on the SVG \`&lt;textPath&gt;\` element (introduced in the SVG 2 specification) allows web developers to control which side of a path text follows relative to the path's direction \*\*Values:\*\* \`side="left"\` (default) or \`side="right"\`
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/svg-textpath-side-attribute) *(chrome-platform-showcase.com)*
  > This effectively flips the direction of text layout, enabling authors to label both the inside and outside of closed paths (like circles, badges, or rings) or opposing sides of open paths (like coastlines or rivers) without duplicating or manually re...
- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specification htt...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17508.html) *(mail-archive.com)*
  > &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, ...extPathElementSideAttribute &gt;&gt; &gt;&gt; \*Summary\* &gt;&gt; The side attribute on the SVG &lt;textPath&gt; element &lt;strong&gt;places text on the &gt;&gt; opposite side of the path&lt;/strong&gt;, equiv...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17520.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Blink component Blink&gt;SVG ... the path the text appears on. The side attribute &gt;&gt;&gt; &lt;strong&gt;lets authors write side=&quot;right&quot; to place text on the opposite side &gt;&gt;&gt; of the path, without duplicatin...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)*
  > Specification https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute Summary The side attribute on the SVG &lt;textPath&gt; element &lt;strong&gt;places text on the opposite side of the path, equivalent to reversing the path directio...
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17590.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt;&gt; &gt;&gt; &gt;&gt;&gt; Blink component Blink&gt;SVG ... side of the path the text appears on. &lt;strong&gt;The side attribute &gt;&gt; &gt;&gt;&gt; lets authors write side=&quot;right&quot; to place text on the opposite side &gt;&gt; ...
- [SVG TextPath: How to Bend Text Along the Shape of a Path](https://hyring.com/learn/svg/textpath) *(hyring.com · 2026-06-22T18:30:00)*
  > &lt;strong&gt;side is &#x27;left&#x27; (default) or &#x27;right&#x27; of the path direction&lt;/strong&gt; ... &lt;!DOCTYPE html&gt; &lt;html&gt; &lt;body&gt; &lt;svg viewBox=&#x27;0 0 260 140&#x27;&gt; &lt;path id=&#x27;wave&#x27; d=&#x27;M 10 100 C 70 20, 190 ...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17507.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Will this feature be supported on all six Blink platforms (Windows, Mac, &gt;&gt; Linux, ChromeOS, Android, and Android WebView)?\* &gt;&gt; Yes &gt;&gt; &gt;&gt; \*Is this feature fully tested by web-platform-tests &gt;&gt; &lt;http...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17506.html) *(mail-archive.com)*
  > &gt; &gt; \*Will this feature be supported on all six Blink platforms (Windows, Mac, &gt; Linux, ChromeOS, Android, and Android WebView)?\* &gt; Yes &gt; &gt; \*Is this feature fully tested by web-platform-tests &gt; &lt;https://chromium.googlesource.co...
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17524.html) *(mail-archive.com)*
  > &gt; &gt;&gt;&gt; &gt; &gt;&gt;&gt; Will this feature be supported on all six Blink platforms &gt; &gt;&gt;&gt; (Windows, Mac, Linux, ChromeOS, Android, and Android WebView)?Yes &gt; &gt;&gt;&gt; &gt; &gt;&gt;&gt; Is this feature fully tested by web-...
- [SVG Text On Path—Part 2 - Vanseo Design](https://vanseodesign.com/web-design/svg-text-on-pathpart-2) *(vanseodesign.com · 2015-12-22T13:30:04)*
  > &lt;strong&gt;The text on the left uses the value left (the default) and the text on the right uses the value right&lt;/strong&gt;. You can do the same thing now by altering the paths, but side will be easier to use.
- [d3.js - How to set \`side: right\` of \`textPath\` in Chrome? - Stack Overflow](https://stackoverflow.com/questions/57949804/how-to-set-side-right-of-textpath-in-chrome) *(stackoverflow.com · 2019-09-16T00:00:00)*
  > &lt;svg viewBox=&quot;0 0 400 400&quot; &gt; &lt;!--MDN--&gt; &lt;text&gt; &lt;strong&gt;&lt;textPath href=&quot;#circle1&quot; side=&quot;left&quot;&gt;Side left&lt;/textPath&gt;&lt;/strong&gt; &lt;/text&gt; &lt;text&gt; &lt;textPath href=&quot;#circle2&quot; s...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specifi...
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com · 2026-09-22T08:54:28)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. Y...
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > \`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refr...
- [\[svgwg\] Issue: \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) marked as Agenda+ from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0019.html) *(lists.w3.org)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > @viralipurbey added some better testcase coverage on WPT. https://&lt;strong&gt;w3c.github.io/svgwg/svg2-draft/text.html&lt;/strong&gt;#InterfaceSVGTextPathElement The IDL has \`\`\` \[SameObject\] readonly attribute SVGAnimatedLength startOffset; \[SameObje...
- [\[svgwg\] \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0017.html) *(lists.w3.org)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > @viralipurbey added some better testcase coverage on WPT. https://&lt;strong&gt;w3c.github.io/svgwg/svg2-draft/text.html&lt;/strong&gt;#InterfaceSVGTextPathElement The IDL has \`\`\` \[SameObject\] readonly attribute SVGAnimatedLength startOffset; \[SameObje...

## 📚 Platform Documentation & Specifications

- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [SVGTextPathElement - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement) *(developer.mozilla.org)*
- [\`&lt;textPath side="…"&gt;\` SVG attribute · Issue #4478 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com)*
- [\[svgwg\] Issue: \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) marked as Agenda+ from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0019.html) *(lists.w3.org)*
- [\[svgwg\] \`side\` and \`path\` attributes on textPath are missing on the IDL (#1086) from Karl Dubost via GitHub on 2026-04-07 (public-svg-issues@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-svg-issues/2026Apr/0017.html) *(lists.w3.org)*
- [\[SVG2\] Implement the side attribute for SVG &lt;textPath&gt; element by Ahmad-S792 · Pull Request #66616 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/66616) *(github.com)*
- [side - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/side) *(developer.mozilla.org)*
- [&lt;textPath&gt; - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/textPath) *(developer.mozilla.org)*
- [side - SVG \| MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/side) *(developer.mozilla.org)*
- [1446650 - Support SVG 2 side attribute for textPath](https://bugzilla.mozilla.org/show_bug.cgi?id=1446650) *(bugzilla.mozilla.org)*
- [Add 'side' attribute to SVGTextPathElement IDL by hyowon-igalia · Pull Request #1185 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/pull/1185) *(github.com)*
- [Support textPath geometry via CSS · Issue #59 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/59) *(github.com)*
- [2034371 - Add textPath side attribute to SVG DOM](https://bugzilla.mozilla.org/show_bug.cgi?id=2034371) *(bugzilla.mozilla.org)*
- [textPath: d and path together, when path goes away, and d in the IDL · Issue #1231 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1231) *(github.com)*
- [Right to left text on path and trailing text. · Issue #898 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/898) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 10 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/5422782593761280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"w3c.github.io/svgwg/svg2-draft/text.html" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SVG textPath side attribute" API` — *Core feature API query* (8 returned)
  - `"SVG textPath side attribute" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SVG textPath side attribute" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SVG textPath side attribute" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"textPath" "side" attribute SVG tutorial OR guide` — *Find developer tutorials and practical guides explaining how to use the SVG textPath side attribute.* (8 returned)
  - `"<textPath" "side=" ("right" OR "left") SVG example` — *Discover code snippets and SVG XML markup examples demonstrating the textPath side attribute syntax.* (8 returned)
  - `"textPath" "side" attribute ("Intent to Ship" OR Chrome OR Firefox OR Safari OR WebKit)` — *Track browser vendor implementation status, intent-to-ship announcements, and engine adoption for the SVG textPath side attribute.* (8 returned)
  - `"textPath" "side" attribute site:github.com/w3c OR site:bugs.chromium.org OR site:bugzilla.mozilla.org` — *Locate standardisation discussions, issue tracker threads, and browser engine bug reports regarding SVG textPath side functionality.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 2 result(s) found — **1 verified relevant**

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
