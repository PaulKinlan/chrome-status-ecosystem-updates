# SVG textPath side attribute

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Allows authors to choose which side of a path SVG text follows using the side attribute on the textPath element. Setting side="right" effectively reverses the path direction for text layout, making it easy to place text inside or outside a circular path without duplicating or manually reversing the path data.

### Motivation

Authors placing text along a path have no way to flip which side of the path the text appears on. The side attribute lets authors write side="right" to place text on the opposite side of the path, without duplicating or reversing the path data. This helps label both the inside and outside of a shape, such as a circular path, with different text on each side.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-16; footprint 325 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The SVG textPath 'side' attribute is an SVG 2 ergonomics enhancement that lets developers flip text to the opposite side of a vector (e.g., upright along the inside or bottom of a circle) without duplicating or manually reversing path geometry. Following early rendering support in Firefox and an IDL update in Firefox 152, the feature shipped enabled by default in Chrome 158 and landed in WebKit for Safari Technology Preview 255, completing multi-engine consensus.

### Recommendations
- Actionable Advice: Teams can begin adopting \`side="right"\` today using progressive enhancement, but production applications targeting universal compatibility should feature-detect \`SVGTextPathElement.prototype.side\` and retain fallback reversed paths until WebKit's implementation graduates from Safari Technology Preview into general-release Safari.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @jyasskin: "Thanks for sending this. I'm always twitchy on internationalization grounds when I see "right" or "left", but I think it's correct in this case. We ha..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **W3C TAG:** [FYI: SVG textPath side attribute](https://github.com/w3ctag/design-reviews/issues/1279) [closed]

## 📰 Ecosystem Blogs & Articles

- [youtube.com](https://www.youtube.com/shorts/OXuGjwkzkb8) *(youtube.com)*
  > When placing text along a circle or curved arc (such as circular badges, coins, stamps, or medallions), text placed along the bottom or interior of the arc naturally renders upside down if using the same path Historically, developers had to create a ...
- [html.to](https://news.html.to/stp-255-select-button-line-clamp-fixes) *(news.html.to)*
  > \*\*Safari Tech Preview Release Notes\*\*: WebKit landed support for the SVG 2 \`side\` attribute on \`&lt;textPath&gt;\` (alongside modernizing SVG text under the inline layout engine) \*\*Safari Tracking\*\*: Covered by independent layout columns (such as \*HTML & CS...
- [apple.com](https://developer.apple.com/documentation/safari-technology-preview-release-notes/stp-release-255) *(developer.apple.com)*
  > \*\*Safari Tech Preview Release Notes\*\*: WebKit landed support for the SVG 2 \`side\` attribute on \`&lt;textPath&gt;\` (alongside modernizing SVG text under the inline layout engine)
- [apple.com](https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes) *(developer.apple.com)*
  > \*\*Fallback Handling\*\*: Because Safari stable support was trailing behind Chrome and Firefox (requiring Technology Preview 255 or Safari 27.x+ betas), developers targeting older iOS devices still utilize a dual-path fallback where strict cross-version...
- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specification htt...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SVG textPath side attribute Chromestatus Tue, 18 Aug 2026 18:50:58 -0700 Contact emails \[email&#160;protected\] Specifi...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17507.html) *(mail-archive.com)*
  > …side of the &gt;&gt; path the text appears on. &lt;strong&gt;The side attribute lets authors write &gt;&gt; side=&quot;right&quot; to place text on the opposite side of the path&lt;/strong&gt;, without &gt;&gt; duplicating or reversing the…
- [Re: \[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17590.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: &lt;strong&gt;SVG textPath side attribute&lt;/strong&gt; · Hyowon Kim Tue, 29 Sep 2026 20:07:11 -0700 · &#x27;side&#x27; isn&#x27;t actually part of the…
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17520.html) *(mail-archive.com)*
  > …about://flags Experimental web platform features &gt;&gt;&gt; &gt;&gt;&gt; Finch feature name SVGTextPathSideAttribute &gt;&gt;&gt; &gt;&gt;&gt; Rollout plan Will &lt;strong&gt;ship enabled for all users&lt;/strong&gt; &gt;&gt;&gt; &gt;&gt;&gt; Requires code in...
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17506.html) *(mail-archive.com)*
  > No new security concerns. &lt;strong&gt;The attribute only changes where already-visible&lt;/strong&gt; · text is rendered along a path.
- [\[blink-dev\] Re: Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17508.html) *(mail-archive.com)*
  > Will this feature be supported on all six Blink platforms (Windows, Mac, · &lt;strong&gt;Linux, ChromeOS, Android, and Android WebView&lt;/strong&gt;)?
- [SVG Text On Path—Part 2 - Vanseo Design](https://vanseodesign.com/web-design/svg-text-on-pathpart-2) *(vanseodesign.com · 2015-12-22T13:30:04)*
  > &lt;strong&gt;It will take a value of either left or right and it effectively reverses the path&lt;/strong&gt;, which you can see in the following screenshot I…
- [SVG element: textPath: side \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/mdn-svg_elements_textpath_side) *(caniuse.com)*
  > Chrome: ❌ 4 - 156: Not supported · ❌ 157: Not supported · ❌ &lt;strong&gt;158 - 160: Not supported&lt;/strong&gt; · &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on…
- [javascript - svg textPath on circle, how to flip text? - Stack Overflow](https://stackoverflow.com/questions/73248595/svg-textpath-on-circle-how-to-flip-text) *(stackoverflow.com)*
  > &lt;strong&gt;Firefox supports side=&quot;right&lt;/strong&gt;&quot; but for other browsers you&#x27;d have to redraw the arc so it goes the other way.
- [css - How to rotate text, textPath svg, html - Stack Overflow](https://stackoverflow.com/questions/79758893/how-to-rotate-text-textpath-svg-html) *(stackoverflow.com)*
  > Theoretically, you could also &lt;strong&gt;apply the side with values right or left attribute to change alignment of text to the inside or outside&lt;/strong&gt; – this would be…
- [html - text around circle using svg textPath - Stack Overflow](https://stackoverflow.com/questions/75639660/text-around-circle-using-svg-textpath) *(stackoverflow.com · 2023-03-05T00:00:00)*
  > There is a &lt;strong&gt;side&lt;/strong&gt; attribute that seems to do almost exactly what you&#x27;re asking for, but it is only supported (as of now) in Firefox.
- [svg draw circle with curved text inside - Stack Overflow](https://stackoverflow.com/questions/31888039/svg-draw-circle-with-curved-text-inside) *(stackoverflow.com · 2017-05-15T00:00:00)*
  > Side note: With SVG 2 (implementation in progress) &lt;strong&gt;you can define whether the text is rendered inward or outward with the new side&lt;/strong&gt;…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17486.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Ship: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SVG textPath side attribute Chromestatus Wed, 16 Sep 2026 18:44:48 -0700 Contact emails \[email&#160;protected\] Specifi...
- [\[blink-dev\] Intent to Prototype: SVG textPath side attribute](http://www.mail-archive.com/blink-dev@chromium.org/msg17216.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > \[blink-dev\] Intent to Prototype: SVG textPath side attribute Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SVG textPath side attribute Chromestatus Tue, 18 Aug 2026 18:50:58 -0700 Contact emails \[email&#160;protecte...
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5422782593761280`)*
  > Chromium shipping plans: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5422782593761280&lt;/strong&gt; · This is an FYI about Chromium&#x27;s planned implementation of the existing SVG2 side attribute on…
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com · 2026-04-07T03:16:55)* *(Cites: `https://w3c.github.io/svgwg/svg2-draft/text.html#TextPathElementSideAttribute`)*
  > \`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refr...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/web-platform-dx/web-features/issues/4478) *(github.com)*
- [&lt;textPath&gt; - SVG - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/textPath) *(developer.mozilla.org)*
- [SVGTextPathElement: side property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement/side) *(developer.mozilla.org)*
- [FYI: SVG textPath side attribute · Issue #1279 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1279) *(github.com)*
- [side - SVG \| MDN - Mozilla](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/side) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/svgwg/issues/1068) *(github.com)*
- [design-reviews#1279: FYI: SVG textPath side attribute](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1279) *(tag-github-bot.w3.org)*
- [\`side\` and \`path\` attributes on textPath are missing on the IDL · Issue #1086 · w3c/svgwg · GitHub](https://github.com/w3c/svgwg/issues/1086) *(github.com)*
- [\[SVG2\] Implement the side attribute for SVG &lt;textPath&gt; element by Ahmad-S792 · Pull Request #66616 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/66616) *(github.com)*
- [1446650 - Support SVG 2 side attribute for textPath](https://bugzilla.mozilla.org/show_bug.cgi?id=1446650) *(bugzilla.mozilla.org)*
- [Text — SVG 2](https://www.w3.org/TR/SVG2/text.html) *(w3.org)*
- [side - SVG \| MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/side) *(developer.mozilla.org)*
- [SVGTextPathElement - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/SVGTextPathElement) *(developer.mozilla.org)*
- [&lt;textPath&gt; - SVG \| MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/textPath) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 10 planned queries — **25 verified relevant**
  - `"chromestatus.com/feature/5422782593761280" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"w3c.github.io/svgwg/svg2-draft/text.html" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SVG textPath side attribute" API` — *Core feature API query* (8 returned)
  - `"SVG textPath side attribute" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SVG textPath side attribute" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SVG textPath side attribute" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"textPath" "side=" ("right" OR "left") (tutorial OR "svg" OR guide)` — *Finds developer blog posts and practical guides demonstrating how to position text along paths using the textPath side attribute.* (8 returned)
  - `"<textPath" "side=" codepen OR jsfiddle OR github` — *Locates real-world SVG and HTML code samples, interactive demos, and markup implementations.* (8 returned)
  - `SVG textPath side attribute ("Intent to Ship" OR "Chrome Platform Status" OR "Can I use")` — *Tracks browser vendor shipping announcements, implementation milestones, and support tables across engines.* (8 returned)
  - `svg "textpath" flip text inside OR outside path "side" site:stackoverflow.com OR site:reddit.com/r/webdev` — *Discovers community discussions, questions, and workarounds regarding placing text inside vs. outside circular paths.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **10 verified relevant**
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
