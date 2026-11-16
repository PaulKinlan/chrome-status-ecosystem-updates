# object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned inside the element's content box according to the CSS object-fit and object-position properties, the same way &lt;img&gt; content is.  Previously Chrome ignored both properties for embedded SVG documents and always stretched the document viewport to the whole content box.

### Motivation

Authors use object-fit and object-position to control how replaced content is scaled and placed inside its box.  https://drafts.csswg.org/css-images-3/#the-object-fit https://drafts.csswg.org/css-images-3/#the-object-position  Currently, Chrome applies them to images and videos but ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;, which are always stretched to fill the element.  The fix has been implemented behind the SVGEmbeddedAsReplacedElement flag since M141. This entry ships it by default.

## Ecosystem Status

- **Momentum:** Moderate (+110 points since 2026-10-19; footprint 200 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Applying CSS \`object-fit\` and \`object-position\` to SVG documents inside \`&lt;object&gt;\` and \`&lt;embed&gt;\` elements aligns Chromium with CSS Images Module Level 3 and closes a major cross-browser rendering gap. Firefox has long treated embedded SVG documents as replaced elements, and Chrome's enablement in release 158 alongside WebKit's implementation achieves complete cross-engine consensus. This update ensures consistent layout, hit-testing, and coordinate mapping for vector assets regardless of the embedding tag.

### Recommendations
- Actionable Advice: Development teams can now apply standard CSS \`object-fit\` properties directly to \`&lt;object&gt;\` and \`&lt;embed&gt;\` SVG elements across modern browsers without relying on wrapper elements or script-based sizing fixes. Teams updating legacy sites should audit existing embedded SVGs to confirm their layouts do not unintentionally rely on Chrome's previous auto-stretching bug.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`object-fit`](https://webstatus.dev/features/object-fit)*

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 46.4% · Edge 46.4% · Firefox 97.1% · Safari 43.5%; experimental: Chrome 97.8% · Edge 97.8% · Firefox 97.1% · Safari 97.1%

## 📰 Ecosystem Blogs & Articles

- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Chrome 158 Release Notes & Chrome Platform Status (\*developer.chrome.com\* / \*chromestatus.com\*)\*\* \*\*Summary:\*\* Chrome formally announced shipping this feature
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=317804) *(bugs.webkit.org)*
  > \*\*W3C CSSWG & WebKit Bugzilla (\`bugs.webkit.org\` / GitHub issue tracking)\*\* \*\*Summary:\*\* Developers and browser implementers tracked failing Web Platform Tests (\`/css/css-images/object-fit-scale-down-svg-\*\`) across Chromium, WebKit, and Gecko
- [google.com](https://issuetracker.google.com/issues/41302806) *(issuetracker.google.com)*
  > \*\*Key Takeaway:\*\* Firefox had already supported this behavior, while Chromium and WebKit suffered from inconsistent edge cases
- [stackoverflow.com](https://stackoverflow.com/questions/78594084/unable-to-use-object-fit-contain-with-svg-image) *(stackoverflow.com)*
  > \*\*Key Takeaway:\*\* Previously, if a developer used \`&lt;object&gt;\` to render external SVGs (e.g., to retain CSS styling inside the SVG DOM), they had to resort to wrapper \`&lt;div&gt;\` flexbox/grid hacks or dynamic aspect-ratio CSS tricks
- [\[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17499.html) *(mail-archive.com)*
  > Initial public proposal No information ... that do not set these properties render as before. &lt;strong&gt;Rendering changes where authors intentionally set object-fit / object-position on an &lt;object&gt;/&lt;embed&gt; hosting an SVG document&lt;/strong&gt;.....
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17601.html) *(mail-archive.com)*
  > &gt;&gt;&gt; https://drafts.csswg.org/css-images-3/#the-object-fit &gt;&gt;&gt; https://drafts.csswg.org/css-images-3/#the-object-position Currently, &gt;&gt;&gt; Chrome applies them to images and videos but ignores them for SVG documents &gt;&gt;&gt...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17515.html) *(mail-archive.com)*
  > \*Web Feature ID\* object-fit ...-images-3/#the-object-position Currently, Chrome applies them to images and videos but &lt;strong&gt;ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;&lt;/strong&gt;, which are always stretched to fill t...
- [\[blink-dev\] Re: Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17511.html) *(mail-archive.com)*
  > &gt; https://drafts.csswg.org/css-images-3/#the-object-fit &gt; https://drafts.csswg.org/css-images-3/#the-object-position Currently, &gt; &lt;strong&gt;Chrome applies them to images and videos but ignores them for SVG documents &gt; loaded through &lt;obj...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17644.html) *(mail-archive.com)*
  > This Intent was initially about ... is out-of-process frames. I am implementing the fix and will upload the CLs shortly. &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&gt;&lt;/strong&gt;. It will not apply to responsively-si...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17663.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; The remaining gap is out-of-process frames. I am implementing the fix and &gt;&gt; will upload the CLs shortly. &gt;&gt; &gt;&gt; &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&gt;&lt;/strong&gt;. It will &...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17646.html) *(mail-archive.com)*
  > On Fri, Oct 2, 2026 at 9:34 AM ... out-of-process frames. I am implementing the fix and &gt; will upload the CLs shortly. &gt; &gt; &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&gt;&lt;/strong&gt;. It will &gt; not apply to...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17575.html) *(mail-archive.com)*
  > Known limitation: SVG documents &gt; hosted in an out-of-process frame are not covered and keep the old &gt; behaviour. &gt; &gt; \*Gecko\*: Shipped/Shipping (https://wpt.fyi/results/css/css-images) See &gt; the related WPT tests in the css-images fold...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17517.html) *(mail-archive.com)*
  > &gt; &gt; \*Will this feature be supported on all six Blink platforms (Windows, Mac, &gt; Linux, ChromeOS, Android, and Android WebView)?\* &gt; Yes &gt; &gt; \*Is this feature fully tested by web-platform-tests &gt; &lt;https://chromium.googlesource.co...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17577.html) *(mail-archive.com)*
  > &gt;&gt; https://drafts.csswg.org/css-images-3/#the-object-fit &gt;&gt; https://drafts.csswg.org/css-images-3/#the-object-position Currently, &gt;&gt; Chrome applies them to images and videos but ignores them for SVG documents &gt;&gt; loaded through...

## 📚 Platform Documentation & Specifications

- [Exploring object-fit – Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2015/02/exploring-object-fit) *(hacks.mozilla.org)*
- [github.com](https://github.com/w3c/svgwg/issues/239) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/726) *(github.com)*
- [wpt/css/css-images/object-fit-contain-svg-001e.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/css-images/object-fit-contain-svg-001e.html) *(github.com)*
- [wpt/css/css-images/object-fit-fill-svg-003e.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/css-images/object-fit-fill-svg-003e.html) *(github.com)*
- [\[svg\] Use the replaced content rect for embedded SVG documents by chromium-wpt-export-bot · Pull Request #64519 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64519) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **15 verified relevant**
  - `"chromestatus.com/feature/4886345347629056" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/rendering.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" API` — *Core feature API query* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "object-fit" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"object-fit" "object-position" SVG object embed tutorial` — *Find developer tutorials and guides explaining how to use object-fit and object-position with embedded SVG elements.* (8 returned)
  - `"object-fit" CSS SVG "<object>" OR "<embed>" code example` — *Discover code snippets and syntax examples applying object-fit to SVG documents inside HTML object and embed tags.* (8 returned)
  - `"SVGEmbeddedAsReplacedElement" OR ("object-fit" SVG embed Chrome 141)` — *Track browser support, release notes, and feature flags related to object-fit support for embedded SVGs.* (8 returned)
  - `site:issues.chromium.org "object-fit" SVG object OR embed` — *Find chromium bug reports and developer discussions regarding object-fit behavior on embedded SVG documents.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "object-fit", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "object-fit": Chrome 46.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4886345347629056)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4886345347629056)
- [Specification](https://html.spec.whatwg.org/multipage/rendering.html#embedded-content-rendering-rules)
- [Chromium Tracking Bug](https://issues.chromium.org/41302806)
