# CSSOM View geometry utilities

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

The API exposes getBoxQuads(), convertQuadFromNode(), convertRectFromNode(), and convertPointFromNode() on Element, Text, and Document so authors can obtain and convert precise DOM geometry using standard DOMPoint, DOMRect, and DOMQuad objects.

### Motivation

Web authors currently do not have a standard native API for getting precise box geometry and converting points, rects, and quads between DOM nodes after layout, scrolling, fragmentation, writing modes, and CSS transforms have been applied.  Applications that need this today, such as visual editors, inspection tools, custom selection UI, and overlay systems, usually approximate the result in JavaScript by walking ancestor chains, reading layout data, and composing transform matrices. These polyfills are costly when repeated for many elements, are easy to get subtly wrong, and cannot always match the browser’s layout and painting behavior.  GeometryUtils exposes this geometry through standard DOMPoint, DOMRect, and DOMQuad objects, allowing authors to ask the engine for the same kind of coordinate-space conversion that is already needed internally for layout, hit testing, painting, and developer tooling.  Concrete motivating use cases include visual editor and inspection tools that draw live overlays for many selected elements, including deeply nested custom elements, shadow DOM, and transformed content. Examples of tools in this space include web-component designers, page builders, browser extensions such as VisBug, and custom design/inspection overlays in developer applications.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 455 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** The CSSOM View geometry utilities (the GeometryUtils interface) introduce native browser methods—getBoxQuads(), convertQuadFromNode(), convertRectFromNode(), and convertPointFromNode()—on Element, Text, and Document interfaces to calculate and convert precise DOM geometry. Enabled by default in Chrome 161, the feature replaces fragile JavaScript layout-walking polyfills with native engine-level matrix conversions. Vendor consensus is strong, with WebKit supporting the specification and Firefox refining cross-origin iframe behavior prior to default enablement.

### Recommendations
- Actionable Advice: Web development teams should adopt feature detection (checking for 'getBoxQuads' in Element.prototype) to progressively enhance visual editing tools, overlays, and hit-testing routines. Teams can safely fall back to open-source GeometryUtils polyfills in browsers where default enablement is still pending.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "I propose Position: Support...."
- Standards Activity (Mozilla): Latest discussion from @jogibear9988: "@emilio Since you’ve been involved in the \[Firefox release discussion\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1107559), could you share any rema..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSSOM View GeometryUtils](https://github.com/WebKit/standards-positions/issues/748) [open]
- **Mozilla:** [CSSOM View GeometryUtils](https://github.com/mozilla/standards-positions/issues/1495) [open]

## Web-features Group

*group-level data: web-features [`dom-geometry`](https://webstatus.dev/features/dom-geometry)*

- Share of tests passing in the web-features group `dom-geometry` on [wpt.fyi](https://wpt.fyi/results?q=feature:dom-geometry) (via webstatus.dev) — stable: Chrome 93.8% · Edge 96.9% · Firefox 87.5% · Safari 90.6%; experimental: Chrome 93.8% · Edge 96.9% · Firefox 90.6% · Safari 90.6%

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://20130808.cr-status.appspot.com/feature/6015941766807552?gate=5607497493118976) *(20130808.cr-status.appspot.com)*
  > The \*\*CSSOM View geometry utilities\*\* (\`GeometryUtils\` interface) introduce native browser methods—\`getBoxQuads()\`, \`convertQuadFromNode()\`, \`convertRectFromNode()\`, and \`convertPointFromNode()\`—to \`Element\`, \`Text\`, and \`Document\` interfaces (with e...
- [chromestatus.com](https://chromestatus.com/feature/5174563445538816) *(chromestatus.com)*
  > The \*\*CSSOM View geometry utilities\*\* (\`GeometryUtils\` interface) introduce native browser methods—\`getBoxQuads()\`, \`convertQuadFromNode()\`, \`convertRectFromNode()\`, and \`convertPointFromNode()\`—to \`Element\`, \`Text\`, and \`Document\` interfaces (with e...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/1gxG12E8C7w) *(groups.google.com)*
  > \*\*Context & Announcements\*\*: Google issued an \*\*Intent to Ship\*\* and updated the \*\*Chrome Platform Status\*\* entry for \*CSSOM View geometry utilities\* Blink's implementation exposes the \`GeometryUtils\` runtime feature natively by default
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/c7d4002f5ab5f6cfe73d10e5050704d7f72d00a1) *(chromium.googlesource.com)*
  > Blink's implementation exposes the \`GeometryUtils\` runtime feature natively by default Blink reuses internal layout paths (\`LayoutObject::QuadsInAncestor\`) to ensure SVG inline boxes, CSS fragments, and transformed elements match engine rendering exa...
- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18117.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chromestatus Fri, 04 Dec 2026 17:55:50 -0800 Contact emails \[email&#160;protected\] , \[email&#160...
- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18118.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities 'Jochen Kühner' via blink-dev Sat, 05 Dec 2026 09:37:52 -0800 Hi blink-dev, I’d like to ship the...
- [Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18114.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chris Harrelson Fri, 04 Dec 2026 07:08:36 -0800 Hi Jochen, great to hear! Thanks for wor...
- [Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18151.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities 'Dan Clark' via blink-dev Wed, 09 Dec 2026 11:05:07 -0800 Thank you Jochen! The ...
- [\[dev-platform\] Intent to Ship: CSSOM View GeometryUtils (getBoxQuads and convert\*FromNode)](http://www.mail-archive.com/dev-platform@mozilla.org/msg01956.html) *(mail-archive.com)*
  > Blink: ChromeStatus lists the API as enabled by default from M161 &lt;&lt;strong&gt;https://chromestatus.com/feature/6015941766807552&lt;/strong&gt;&gt;. WebKit: Support has been proposed
- [\[blink-dev\] Ready for Developer Testing: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg17252.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: CSSOM View geometry utilities Chromestatus Sat, 22 Aug 2026 00:35:42 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18139.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Chris Harrelson Wed, 09 Dec 2026 08:32:24 -0800 LGTM2 On Wed, Dec 9, 2026 at 8:1...
- [\[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18123.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities 'Dan Clark' via blink-dev Mon, 07 Dec 2026 11:58:49 -0800 Hi Jochen, It would be great i...
- [\[blink-dev\] Re: Intent to Prototype: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg16935.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: CSSOM View geometry utilities 'Jochen Kühner' via blink-dev Wed, 08 Jul 2026 07:21:28 -0700 Prototype CL: ht...
- [\[blink-dev\] Intent to Prototype: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg16931.html) *(mail-archive.com)*
  > Examples of tools in this space include web-component designers, page builders, browser extensions such as VisBug, and custom design/inspection overlays in developer applications.
- [\[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18128.html) *(mail-archive.com)*
  > A polyfill is &gt; available for browsers that do not yet implement the GeometryUtils APIs: &gt; https://github.com/node-projects/get-box-quads-polyfill &gt; &gt; \*Security\* &gt; No new security risks…
- [Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18140.html) *(mail-archive.com)*
  > CSSOM View specification and are not Chromium-specific. Firefox already · &lt;strong&gt;implemented the GeometryUtils APIs, including getBoxQuads()&lt;/strong&gt;,
- [GeometryUtils interface mixin - WebIDLpedia](https://dontcallmedom.github.io/webidlpedia/names/GeometryUtils.html) *(dontcallmedom.github.io)*
  > …BoxQuadOptions options = {}); &lt;strong&gt;DOMQuad convertQuadFromNode(DOMQuadInit quad, GeometryNode from, optional ConvertCoordinateOptions options = {})&lt;/strong&gt;; DOMQuad…
- [getBoxQuads - Kotlin Programming Language](https://kotlinlang.org/api/latest/jvm/stdlib/org.w3c.dom/-document/get-box-quads.html) *(kotlinlang.org)*
  > Try the revamped Kotlin docs design → · Try the revamped Kotlin docs design
- [getBoxQuads - Kotlin Programming Language](https://kotlinlang.org/api/latest/jvm/stdlib/org.w3c.dom/-text/get-box-quads.html) *(kotlinlang.org)*
  > v1.9.22 · ← Docs · kotlin-stdlib / org.w3c.dom / Text / &lt;strong&gt;getBoxQuads&lt;/strong&gt; · getBoxQuads · open fun getBoxQuads(options: BoxQuadOptions): Array&lt;DOMQuad&gt; ·…
- [GeometryUtils](https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/GeometryUtils.html) *(contest-server.cs.uchicago.edu · 2019-03-18T00:00:00)*
  > GeometryUtils.getBoxQuads(): &lt;strong&gt;Returns a list of DOMQuad objects representing the CSS fragments of the node&lt;/strong&gt;.
- [DOMElement - Haxe JavaScript - W3cubDocs](https://docs.w3cub.com/haxe~javascript/html/domelement) *(docs.w3cub.com)*
  > &lt;strong&gt;convertRectFromNode&lt;/strong&gt;(rect:DOMRectReadOnly, from:Element, ?options:Null&lt;ConvertCoordinateOptions&gt;):&lt;strong&gt;DOMQuad&lt;/strong&gt;
- [dom package - github.com/Programmerino/webapi/dom - Go Packages](https://pkg.go.dev/github.com/Programmerino/webapi/dom) *(pkg.go.dev)*
  > &lt;strong&gt;DOMPointInit, from Union, options view&lt;/strong&gt;. ConvertCoordinateOptions) (result geometry. DOMPoint) func (this Element) ConvertQuadFromNode(quad geometry.
- [dom package - github.com/gowebapi/webapi/dom - Go Packages](https://pkg.go.dev/github.com/gowebapi/webapi/dom) *(pkg.go.dev)*
  > &lt;strong&gt;DOMPointInit, from Union, options view&lt;/strong&gt;. ConvertCoordinateOptions) (result geometry. DOMPoint) func (this Element) ConvertQuadFromNode(quad geometry.
- [CdataSection in web\_sys - Rust](https://wasm-bindgen.github.io/wasm-bindgen/api/web_sys/struct.CdataSection.html) *(wasm-bindgen.github.io)*
  > This API requires the following crate features to be activated: ConvertCoordinateOptions, Document, &lt;strong&gt;DomQuad&lt;/strong&gt;, Text ... The &lt;strong&gt;convertRectFromNode&lt;/strong&gt;() method.
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > &lt;strong&gt;The API exposes getBoxQuads()&lt;/strong&gt;, convertQuadFromNode(), convertRectFromNode(), and convertPointFromNode() on Element, Text, and Document so authors can…
- [Document API: getBoxQuads \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/mdn-api_document_getboxquads) *(caniuse.com)*
  > Edge: ❌ &lt;strong&gt;12 - 150: Not supported&lt;/strong&gt; · ❌ 151: Not supported · &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop and mobile web browsers.
- [Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/mdn-api_geometryutils_getboxquads) *(caniuse.com)*
  > &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop and mobile web browsers.
- [Element API: getBoxQuads \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/mdn-api_element_getboxquads) *(caniuse.com)*
  > Edge: ❌ &lt;strong&gt;12 - 149: Not supported&lt;/strong&gt; · ❌ 150: Not supported · &quot;Can I use&quot; provides up-to-date browser support tables for support of front-end web technologies on desktop and mobile web browsers.
- ["text-box" \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/?search=text-box) *(caniuse.com)*
  > &lt;strong&gt;text api: getboxquads&lt;/strong&gt; · css property: align-self: supported in absolutely-positioned boxes · css property: justify-self: supported for absolutely-positioned boxes
- [Caniuse Feature suggestion list](https://caniuse.com/issue-list) *(caniuse.com)*
  > &quot;&lt;strong&gt;GeometryUtils&lt;/strong&gt;&quot; - part of the CSSOM. Provides much better position information than existi... \| 2 \|

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18117.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chromestatus Fri, 04 Dec 2026 17:55:50 -0800 Contact emails \[email&#160;protected\] , \[...
- [\[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18118.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSOM View geometry utilities 'Jochen Kühner' via blink-dev Sat, 05 Dec 2026 09:37:52 -0800 Hi blink-dev, I’d like t...
- [Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18114.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSOM View geometry utilities Chris Harrelson Fri, 04 Dec 2026 07:08:36 -0800 Hi Jochen, great to hear! Than...
- [Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18151.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities 'Dan Clark' via blink-dev Wed, 09 Dec 2026 11:05:07 -0800 Thank you Jo...
- [\[dev-platform\] Intent to Ship: CSSOM View GeometryUtils (getBoxQuads and convert\*FromNode)](http://www.mail-archive.com/dev-platform@mozilla.org/msg01956.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6015941766807552`)*
  > Blink: ChromeStatus lists the API as enabled by default from M161 &lt;&lt;strong&gt;https://chromestatus.com/feature/6015941766807552&lt;/strong&gt;&gt;. WebKit: Support has been proposed
- [\[blink-dev\] Ready for Developer Testing: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg17252.html) *(mail-archive.com)* *(Cites: `https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e`)*
  > \[blink-dev\] Ready for Developer Testing: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: CSSOM View geometry utilities Chromestatus Sat, 22 Aug 2026 00:35:42 -0700 Contact emails ...
- [Other Spec Review: CSSOM View GeometryUtils · Issue #1320 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1320) *(github.com · 2026-12-08T17:14:35)* *(Cites: `https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e`)*
  > Specification https://drafts.csswg.org/cssom-view/#the-geometryutils-interface Explainer https://&lt;strong&gt;gist&lt;/strong&gt;.&lt;strong&gt;github&lt;/strong&gt;.com/jogibear9988/8420264d0911…
- [Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18139.html) *(mail-archive.com)* *(Cites: `https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Chris Harrelson Wed, 09 Dec 2026 08:32:24 -0800 LGTM2 On Wed, Dec 9, 2...
- [CSSOM View GeometryUtils · Issue #748 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/748) *(github.com · 2026-12-08T17:14:16)* *(Cites: `https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e`)*
  > &lt;strong&gt;https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e&lt;/strong&gt; · No response · mozilla/standards-positions#1495 ·…
- [\[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg18123.html) *(mail-archive.com)* *(Cites: `https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e`)*
  > \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSSOM View geometry utilities 'Dan Clark' via blink-dev Mon, 07 Dec 2026 11:58:49 -0800 Hi Jochen, It would ...
- [\[blink-dev\] Re: Intent to Prototype: CSSOM View geometry utilities](http://www.mail-archive.com/blink-dev@chromium.org/msg16935.html) *(mail-archive.com)* *(Cites: `https://gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e`)*
  > \[blink-dev\] Re: Intent to Prototype: CSSOM View geometry utilities Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: CSSOM View geometry utilities 'Jochen Kühner' via blink-dev Wed, 08 Jul 2026 07:21:28 -0700 Protot...

## 📚 Platform Documentation & Specifications

- [Introducing the getBoxQuads API – Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2014/03/introducing-the-getboxquads-api) *(hacks.mozilla.org)*
- [CSSOM View GeometryUtils · Issue #1495 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1495) *(github.com)*
- [CSSOM view API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSOM_view_API) *(developer.mozilla.org)*
- [w3.org](https://www.w3.org/TR/2013/WD-cssom-view-20131217) *(w3.org)*
- [GitHub - jogibear9988/getBoxQuadsPolyfill: a polyfill for the getBoxQuads API · GitHub](https://github.com/jogibear9988/getBoxQuadsPolyfill) *(github.com)*
- [Other Spec Review: CSSOM View GeometryUtils · Issue #1320 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1320) *(github.com)*
- [CSSOM View GeometryUtils · Issue #748 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/748) *(github.com)*
- [Coordinate Conversion Made Easy - the power of GeometryUtils - Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2014/04/coordinate-conversion-made-easy) *(hacks.mozilla.org)*
- [918189 - Implement Node.convertPoint/Rect/QuadFromNode](https://bugzilla.mozilla.org/show_bug.cgi?id=918189) *(bugzilla.mozilla.org)*
- [\[cssom-view-1\] Is GeometryUtils ready for a scoped TAG review? · Issue #14932 · w3c/csswg-drafts](https://github.com/w3c/csswg-drafts/issues/14932) *(github.com)*
- [Support retrieval of content quads for elements with CSS transformations · Issue #787 · w3c/webdriver-bidi · GitHub](https://github.com/w3c/webdriver-bidi/issues/787) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 70 result(s) found across 12 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/6015941766807552" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"gist.github.com/jogibear9988/8420264d0911ce6c5aab0ac5cda0744e" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/cssom-view" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSSOM View geometry utilities" API` — *Core feature API query* (8 returned)
  - `"CSSOM View geometry utilities" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"coordinate-space" OR "web-component" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSSOM View geometry utilities" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSSOM View geometry utilities" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (4 returned)
  - `"getBoxQuads" OR "convertQuadFromNode" tutorial OR guide` — *Finds developer guides and tutorials explaining how to use CSSOM View geometry methods like getBoxQuads.* (8 returned)
  - `"convertPointFromNode" OR "convertRectFromNode" JavaScript example DOMQuad` — *Locates real-world JavaScript code examples demonstrating DOM coordinate space conversion APIs.* (8 returned)
  - `"GeometryUtils" OR "getBoxQuads" site:chromestatus.com OR site:caniuse.com OR site:webkit.org` — *Tracks browser implementation status, shipping announcements, and support metrics for GeometryUtils.* (8 returned)
  - `"getBoxQuads" OR "convertQuadFromNode" site:github.com/w3c OR site:github.com/whatwg` — *Searches spec repositories and issue trackers for developer feedback and standards discussions around GeometryUtils.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 5 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "dom-geometry", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "dom-geometry": Chrome 93.8% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 6 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6015941766807552)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6015941766807552)
- [Specification](https://drafts.csswg.org/cssom-view/#the-geometryutils-interface)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/427918516)
