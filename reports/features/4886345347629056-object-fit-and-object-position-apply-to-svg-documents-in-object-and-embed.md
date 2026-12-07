# object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned inside the element's content box according to the CSS object-fit and object-position properties, the same way &lt;img&gt; content is.  Previously Chrome ignored both properties for embedded SVG documents and always stretched the document viewport to the whole content box.

### Motivation

Authors use object-fit and object-position to control how replaced content is scaled and placed inside its box.  https://drafts.csswg.org/css-images-3/#the-object-fit https://drafts.csswg.org/css-images-3/#the-object-position  Currently, Chrome applies them to images and videos but ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;, which are always stretched to fill the element.  The fix has been implemented behind the SVGEmbeddedAsReplacedElement flag since M141. This entry ships it by default.

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-09; footprint 210 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Chromium 158 enables default support for CSS \`object-fit\` and \`object-position\` on SVG documents loaded inside \`&lt;object&gt;\` and \`&lt;embed&gt;\` tags, resolving a long-standing rendering inconsistency. Previously, Chromium and Safari stretched embedded SVGs to the entire element content box regardless of CSS rules. This update aligns Chromium with Firefox and the HTML/CSS Images standards, treating embedded SVG documents identically to \`&lt;img&gt;\` and \`&lt;video&gt;\` replaced elements.

### Recommendations
- Actionable Advice: Development teams can start utilizing \`object-fit\` and \`object-position\` on \`&lt;object&gt;\` and \`&lt;embed&gt;\` elements for Chromium and Firefox environments. Because Safari still stretches embedded SVGs, teams targeting full cross-browser visual parity should test in Safari and keep SVG \`preserveAspectRatio\` attributes or container fallback techniques in place until WebKit implements the behavior.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`object-fit`](https://webstatus.dev/features/object-fit)*

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 45.7% · Edge 45.7% · Firefox 96.4% · Safari 42.9%; experimental: Chrome 97.9% · Edge 96.4% · Firefox 96.4% · Safari 96.4%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LTBpnJ0nhoc/m/GtckHcRCCgAJ) *(groups.google.com)*
  > The Web Platform feature \*\*"object-fit and object-position apply to SVG documents in \`&lt;object&gt;\` and \`&lt;embed&gt;\`"\*\* updates how browser rendering engines treat SVG documents embedded via \`&lt;object&gt;\` or \`&lt;embed&gt;\` tags Sizing and positioning inside the ele...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*How it works:\*\* When SVG documents are loaded via \`&lt;object&gt;\` or \`&lt;embed&gt;\` tags, the browser treats them as replaced elements
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=317804) *(bugs.webkit.org)*
  > Sizing and positioning inside the element's content box follow CSS \`object-fit\` (e.g., \`contain\`, \`cover\`, \`scale-down\`) and \`object-position\` rules, behaving identically to \`&lt;img&gt;\` or \`&lt;video&gt;\` content \*\*Historical Context:\*\* Previously, Chromium/Bl...
- [google.com](https://issuetracker.google.com/issues/41302806) *(issuetracker.google.com)*
  > \*\*Summary:\*\* Authored by Felipe Erias (Igalia) on behalf of the Blink SVG team, the official Intent to Ship formally announced default support for \`object-fit\` and \`object-position\` on embedded SVGs Beyond simple visual scaling, the patch addressed c...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/93ad2edf-af73-4e2e-a3e9-81700e2aeb0e%40chromium.org) *(groups.google.com)*
  > \*\*Summary:\*\* Authored by Felipe Erias (Igalia) on behalf of the Blink SVG team, the official Intent to Ship formally announced default support for \`object-fit\` and \`object-position\` on embedded SVGs
- [semanticdiff.com](https://app.semanticdiff.com/gh/web-platform-tests/wpt/commit/21f0e6f95c5d72d6ecac6f8d2bbb99b6be96b2d4) *(app.semanticdiff.com)*
  > Beyond simple visual scaling, the patch addressed complex rendering side-effects, ensuring \`IntersectionObserver\`, hit-testing for pointer events, and \`scrollIntoView()\` map correctly to the offset replaced content rect rather than assuming the SVG f...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Summary:\*\* Microsoft highlighted this capability in its Web Platform release notes alongside Edge 158 \| \*\*Microsoft Edge Dev Docs\*\* \| \*Microsoft Edge 158 web platform release notes\*
- [\[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17499.html) *(mail-archive.com)*
  > Rendering changes where authors intentionally set &lt;strong&gt;object-fit / object-position&lt;/strong&gt; on an &lt;object&gt;/&lt;embed&gt; hosting an &lt;strong&gt;SVG document&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17511.html) *(mail-archive.com)*
  > …&gt; &gt; &gt; Summary &gt; &lt;strong&gt;SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned &gt; inside the element&#x27;s content box according to the CSS object-fit&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17515.html) *(mail-archive.com)*
  > Summary SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and &lt;strong&gt;positioned inside the element&#x27;s content box according to the CSS&lt;/strong&gt; &lt;strong&gt;object-fit and object-position properties&lt;/strong&gt;, the…
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17577.html) *(mail-archive.com)*
  > …&gt;&gt; &gt;&gt; &gt;&gt; Summary &gt;&gt; &lt;strong&gt;SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned &gt;&gt; inside the element&#x27;s content box according to the CSS&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17644.html) *(mail-archive.com)*
  > &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&lt;/strong&gt;&gt;. It will not apply to responsively-sized iframes, at least not in this Intent.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17663.html) *(mail-archive.com)*
  > The remaining gap is out-of-process frames. I am implementing the fix and &gt;&gt; will upload the CLs shortly. &gt;&gt; &gt;&gt; &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&lt;/strong&gt;&gt;.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17646.html) *(mail-archive.com)*
  > &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&lt;/strong&gt;&gt;. It will &gt; not apply to responsively-sized iframes, at least not in this Intent.
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > &lt;strong&gt;SVG documents&lt;/strong&gt; loaded through &lt;&lt;strong&gt;object&lt;/strong&gt;&gt; or &lt;embed&gt; are sized and positioned inside the element&#x27;s content box according to the CSS…
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17575.html) *(mail-archive.com)*
  > &lt;strong&gt;Chrome applies them to images and videos but ignores them for SVG documents&lt;/strong&gt; · loaded through &lt;object&gt; or &lt;embed&gt;, which are always stretched to fill the
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17601.html) *(mail-archive.com)*
  > Chrome applies them to images and videos but ignores them for SVG documents · &lt;strong&gt;loaded through &lt;object&gt; or &lt;embed&lt;/strong&gt;&gt;, which are always stretched to fill the
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17517.html) *(mail-archive.com)*
  > …documents &gt; loaded through &lt;object&gt; or &lt;embed&gt;, which are always stretched to fill the &gt; element. &lt;strong&gt;The fix has been implemented behind the &gt; SVGEmbeddedAsReplacedElement flag since M141&lt;/strong&gt;.

## 📚 Platform Documentation & Specifications

- [Apply object-fit and object-position to SVG in object/embed tags · Issue #726 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/726) *(github.com)*
- [object-fit and object-position are ignored for SVG embedded via &lt;object&gt; and &lt;embed&gt; by Ahmad-S792 · Pull Request #75745 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/75745) *(github.com)*
- [\[svg\] Use the replaced content rect for embedded SVG documents by chromium-wpt-export-bot · Pull Request #64519 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64519) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 11 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/4886345347629056" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/rendering.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" API` — *Core feature API query* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "object-fit" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"object-fit" "SVG" object OR embed tutorial guide` — *Guides and tutorials demonstrating how CSS object-fit and object-position work on embedded SVG files via object and embed tags.* (8 returned)
  - `"object-fit" AND ("<object>" OR "<embed>") "svg"` — *Real-world code examples and snippets showing object-fit styling applied to HTML object and embed tags rendering SVG documents.* (8 returned)
  - `"SVGEmbeddedAsReplacedElement" OR "object-fit" "embed" "svg" chrome` — *Chromium tracking bugs, intent to ship discussions, and browser feature implementation status for object-fit support in SVG embed elements.* (8 returned)
  - `"object-fit" SVG object embed "stretched" OR "aspect ratio" issue` — *Developer discussions, StackOverflow threads, and bug reports about scaling embedded SVG documents with CSS object-fit.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "object-fit", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "object-fit": Chrome 45.7% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4886345347629056)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4886345347629056)
- [Specification](https://html.spec.whatwg.org/multipage/rendering.html#embedded-content-rendering-rules)
- [Chromium Tracking Bug](https://issues.chromium.org/41302806)
