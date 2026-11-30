# object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned inside the element's content box according to the CSS object-fit and object-position properties, the same way &lt;img&gt; content is.  Previously Chrome ignored both properties for embedded SVG documents and always stretched the document viewport to the whole content box.

### Motivation

Authors use object-fit and object-position to control how replaced content is scaled and placed inside its box.  https://drafts.csswg.org/css-images-3/#the-object-fit https://drafts.csswg.org/css-images-3/#the-object-position  Currently, Chrome applies them to images and videos but ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;, which are always stretched to fill the element.  The fix has been implemented behind the SVGEmbeddedAsReplacedElement flag since M141. This entry ships it by default.

## Ecosystem Status

- **Momentum:** Moderate (+130 points since 2026-11-02; footprint 270 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Applying object-fit and object-position to SVG documents loaded via object and embed elements closes a long-standing rendering inconsistency in Chromium, bringing it in line with the HTML rendering and CSS Images specifications. Shipped by default in Chrome 158 following engineering contributions from Igalia and the Blink SVG team, this change ensures embedded SVG documents are consistently treated as replaced elements alongside standard img content.

### Recommendations
- Actionable Advice: Teams can confidently apply object-fit and object-position to embedded SVGs when targeting modern Chromium and Firefox releases, though visual testing on Safari remains recommended until WebKit completes its implementation.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`object-fit`](https://webstatus.dev/features/object-fit)*

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 46.4% · Edge 46.4% · Firefox 97.1% · Safari 43.5%; experimental: Chrome 97.8% · Edge 97.8% · Firefox 97.1% · Safari 97.1%

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*Release Date:\*\* November 2026 \*\*Overview:\*\* Google Chrome and Microsoft Edge officially shipped \`object-fit\` and \`object-position\` support for embedded SVG documents by default in version 158
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Overview:\*\* Google Chrome and Microsoft Edge officially shipped \`object-fit\` and \`object-position\` support for embedded SVG documents by default in version 158
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/1a35091a29fe758b8d36fa1b7953cc78f5d26fb5) *(chromium.googlesource.com)*
  > \*\*Authors/Contributors:\*\* Felipe Erias (Igalia) & Blink SVG team \*\*Technical Insights:\*\* Developer discussions in the Chromium bug tracker (\`crbug/41302806\`) and commit logs detail the underlying work required to treat embedded SVG frames as replaced...
- [google.com](https://issuetracker.google.com/issues/41302806) *(issuetracker.google.com)*
  > \*\*Authors/Contributors:\*\* Felipe Erias (Igalia) & Blink SVG team \*\*Technical Insights:\*\* Developer discussions in the Chromium bug tracker (\`crbug/41302806\`) and commit logs detail the underlying work required to treat embedded SVG frames as replaced...
- [chromestatus.com](https://chromestatus.com/feature/4886345347629056/activity) *(chromestatus.com)*
  > \*\*Flag:\*\* \`SVGEmbeddedAsReplacedElement\`
- [google.com](https://issuetracker.google.com/issues/564190097) *(issuetracker.google.com)*
  > \*\*MDN Updates:\*\* Documentation for CSS \`object-fit\` and \`object-position\` has been updated to explicitly state that \`&lt;object&gt;\` and \`&lt;embed&gt;\` elements embedding SVG documents are now valid targets for these properties \*\*Cross-Browser Consistency:\*\* By...
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=317804) *(bugs.webkit.org)*
  > \*\*Interop & WebKit Bugzilla (#317804):\*\* Web Platform Tests (\`/css/css-images/object-fit-scale-down-svg-\*\`) track test pass rates across browser engines Firefox Nightly and Chromium (Chrome 158+) pass these tests, while Safari (WebKit) tracks the fea...
- [stackoverflow.com](https://stackoverflow.com/questions/78594084/unable-to-use-object-fit-contain-with-svg-image) *(stackoverflow.com)*
  > \*\*Cleaner Layout Workarounds:\*\* Historically, developers embedding interactive or dynamic SVGs via \`&lt;object&gt;\` (to allow internal scripting or external CSS loading) had to rely on complex flexbox wrappers, SVG inline \`preserveAspectRatio\` attributes, ...
- [Cropping & Scaling Images Using SVG Documents](https://www.sarasoueidan.com/blog/svg-object-fit) *(sarasoueidan.com)*
  > \*\*Cleaner Layout Workarounds:\*\* Historically, developers embedding interactive or dynamic SVGs via \`&lt;object&gt;\` (to allow internal scripting or external CSS loading) had to rely on complex flexbox wrappers, SVG inline \`preserveAspectRatio\` attributes, ...
- [\[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17499.html) *(mail-archive.com)*
  > Initial public proposal No information ... that do not set these properties render as before. &lt;strong&gt;Rendering changes where authors intentionally set object-fit / object-position on an &lt;object&gt;/&lt;embed&gt; hosting an SVG document&lt;/strong&gt;.....
- [\[blink-dev\] Re: Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17511.html) *(mail-archive.com)*
  > &gt; https://drafts.csswg.org/css-images-3/#the-object-fit &gt; https://drafts.csswg.org/css-images-3/#the-object-position Currently, &gt; &lt;strong&gt;Chrome applies them to images and videos but ignores them for SVG documents &gt; loaded through &lt;obj...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17517.html) *(mail-archive.com)*
  > &gt; https://drafts.csswg.org/css-images-3/#the-object-fit &gt; https://drafts.csswg.org/css-images-3/#the-object-position Currently, &gt; &lt;strong&gt;Chrome applies them to images and videos but ignores them for SVG documents &gt; loaded through &lt;obj...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17515.html) *(mail-archive.com)*
  > \*Web Feature ID\* object-fit ...-images-3/#the-object-position Currently, Chrome applies them to images and videos but &lt;strong&gt;ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;&lt;/strong&gt;, which are always stretched to fill t...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17644.html) *(mail-archive.com)*
  > This Intent was initially about ... frames. I am implementing the fix and will upload the CLs shortly. &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&gt;&lt;/strong&gt;. It will not apply to responsively-sized iframes, at le...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17646.html) *(mail-archive.com)*
  > On Fri, Oct 2, 2026 at 9:34 AM ... out-of-process frames. I am implementing the fix and &gt; will upload the CLs shortly. &gt; &gt; &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&gt;&lt;/strong&gt;. It will &gt; not apply to...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17663.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; The remaining gap is out-of-process frames. I am implementing the fix and &gt;&gt; will upload the CLs shortly. &gt;&gt; &gt;&gt; &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&gt;&lt;/strong&gt;. It will &...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > &lt;strong&gt;SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned inside the element&#x27;s content box according to the CSS object-fit and object-position properties&lt;/strong&gt;, the same way &lt;img&gt; content is.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17601.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in · Chris Harrelson Wed, 30 Sep 2026 08:20:08 -0700 · I think this needs to work for cross-origin objects before shipping, ...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17575.html) *(mail-archive.com)*
  > Known limitation: SVG documents &gt; hosted in an out-of-process frame are not covered and keep the old &gt; behaviour. &gt; &gt; \*Gecko\*: Shipped/Shipping (https://wpt.fyi/results/css/css-images) See &gt; the related WPT tests in the css-images fold...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17577.html) *(mail-archive.com)*
  > Best, Felipe On Tuesday, 22 September ... object-fit and &gt;&gt; object-position properties, the same way &lt;img&gt; content is. Previously &gt;&gt; Chrome ignored both properties for embedded SVG documents and always &gt;&gt; stretched the documen...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WebKit/standards-positions/issues/726) *(github.com)*
- [Exploring object-fit – Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2015/02/exploring-object-fit) *(hacks.mozilla.org)*
- [wpt/css/css-images/object-fit-contain-svg-001e.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/css-images/object-fit-contain-svg-001e.html) *(github.com)*
- [wpt/css/css-images/object-position-svg-002e.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/css-images/object-position-svg-002e.html) *(github.com)*
- [\[svg\] Use the replaced content rect for embedded SVG documents by chromium-wpt-export-bot · Pull Request #64519 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64519) *(github.com)*
- [object-fit and object-position are ignored for SVG embedded via &lt;object&gt; and &lt;embed&gt; by Ahmad-S792 · Pull Request #75745 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/75745) *(github.com)*
- [1565384 - object-fit for &lt;embed&gt; and &lt;object&gt; is unreliable when running over http](https://bugzilla.mozilla.org/show_bug.cgi?id=1565384) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 11 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/4886345347629056" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/rendering.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" API` — *Core feature API query* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "object-fit" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"object-fit" "object-position" SVG <object> OR <embed> tutorial guide` — *Find tutorials and guides explaining how to use object-fit and object-position with embedded SVG elements.* (8 returned)
  - `CSS "object-fit" "object-position" SVG embedded content rendering rules` — *Search for spec references and code snippets applying CSS object properties to embedded SVG documents.* (8 returned)
  - `"SVGEmbeddedAsReplacedElement" OR ("object-fit" SVG ("<object>" OR "<embed>") chrome)` — *Track browser adoption, Chrome feature updates, and flag implementations for SVG object-fit rendering.* (8 returned)
  - `"object-fit" SVG object embed bug OR issue OR chrome` — *Discover community discussions, bug reports, and developer feedback on SVG object-fit behavior in embed and object tags.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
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
