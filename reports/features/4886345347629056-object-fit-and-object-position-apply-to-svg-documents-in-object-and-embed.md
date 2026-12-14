# object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and positioned inside the element's content box according to the CSS object-fit and object-position properties, the same way &lt;img&gt; content is.  Previously Chrome ignored both properties for embedded SVG documents and always stretched the document viewport to the whole content box.

### Motivation

Authors use object-fit and object-position to control how replaced content is scaled and placed inside its box.  https://drafts.csswg.org/css-images-3/#the-object-fit https://drafts.csswg.org/css-images-3/#the-object-position  Currently, Chrome applies them to images and videos but ignores them for SVG documents loaded through &lt;object&gt; or &lt;embed&gt;, which are always stretched to fill the element.  The fix has been implemented behind the SVGEmbeddedAsReplacedElement flag since M141. This entry ships it by default.

## Ecosystem Status

- **Momentum:** Quiet (-10 points since 2026-11-16; footprint 190 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Applying CSS object-fit and object-position to SVG documents inside &lt;object&gt; and &lt;embed&gt; tags resolves a long-standing layout discrepancy where embedded vector documents were historically forced to stretch rather than behave as standard replaced elements. Spearheaded by Igalia and enabled by default in Chromium 158, the change aligns the behavior of interactive SVG embeds directly with standard &lt;img&gt; tags. With Firefox already supporting this behavior and WebKit landing implementation in trunk, cross-engine interoperability for embedded SVG scaling is now firmly established.

### Recommendations
- Actionable Advice: Development teams can begin using object-fit and object-position directly on &lt;object&gt; and &lt;embed&gt; tags, relying on progressive enhancement since the default initial values preserve existing behavior. For user bases retaining legacy Safari releases, retain defensive container sizing or internal SVG preserveAspectRatio attributes as fallbacks while the latest WebKit builds roll out to stable channels.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`object-fit`](https://webstatus.dev/features/object-fit)*

- Share of tests passing in the web-features group `object-fit` on [wpt.fyi](https://wpt.fyi/results?q=feature:object-fit) (via webstatus.dev) — stable: Chrome 45.7% · Edge 45.7% · Firefox 96.4% · Safari 42.9%; experimental: Chrome 97.9% · Edge 97.1% · Firefox 96.4% · Safari 96.4%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LTBpnJ0nhoc/m/BNpe8mFICgAJ) *(groups.google.com)*
  > The web platform feature \*\*"object-fit and object-position apply to SVG documents in \`&lt;object&gt;\` and \`&lt;embed&gt;\`"\*\* addresses a long-standing layout inconsistency in browser rendering engines Historically, when SVG documents were embedded via an \`&lt;img&gt;\`...
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/4886345347629056/activity) *(img968-dot-cr-status.appspot.com)*
  > Championed and implemented by Igalia (Felipe Erias) under the runtime flag \`SVGEmbeddedAsReplacedElement\`
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome for Developers / Microsoft Edge Documentation\* Enabled by default across Desktop, Android, and WebView starting in Chromium 158
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com)*
  > \*\*Source:\*\* \*Chrome for Developers / Microsoft Edge Documentation\* Enabled by default across Desktop, Android, and WebView starting in Chromium 158
- [gigazine.net](https://gigazine.net/gsc_news/en/20261118-google-chrome-158) *(gigazine.net)*
  > Included in the CSS & SVG updates alongside related alignment features (e.g., SVG \`textPath\`'s \`side\` attribute and CSS custom highlight selector \`::highlight(\*)\`)
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/object-fit-and-object-position-apply-to-svg-documents-in-object-and-embed/focal-point-cropper) *(chrome-platform-showcase.com)*
  > The release notes highlight that developers can now seamlessly toggle between \`object-fit: cover\` and focal-point alignment for dynamic or responsive SVG components loaded with interactive object tags
- [appspot.com](https://cr-status.appspot.com/feature/4886345347629056/activity) *(cr-status.appspot.com)*
  > \*\*Source:\*\* \*Chromium Issue Tracker (\`issues.chromium.org/41302806\`)\*
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=317804) *(bugs.webkit.org)*
  > \*\*Firefox (Gecko):\*\* Firefox has supported applying \`object-fit\` and \`object-position\` to SVG documents inside \`&lt;object&gt;\` and \`&lt;embed&gt;\` for several versions \*\*Safari / WebKit (Bug #317804):\*\* WebKit tracks this behavior in Bug 317804 (\*"object-fit: s...
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17644.html) *(mail-archive.com)*
  > &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&lt;/strong&gt;&gt;. It will not apply to responsively-sized iframes, at least not in this Intent.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17577.html) *(mail-archive.com)*
  > …Currently, &gt;&gt; Chrome applies them to images and videos but &lt;strong&gt;ignores them for SVG documents &gt;&gt; loaded through &lt;object&gt; or &lt;embed&lt;/strong&gt;&gt;, which are always stretched to fill the &gt;&gt; element.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17663.html) *(mail-archive.com)*
  > The remaining gap is out-of-process frames. I am implementing the fix and &gt;&gt; will upload the CLs shortly. &gt;&gt; &gt;&gt; &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&lt;/strong&gt;&gt;.
- [\[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17499.html) *(mail-archive.com)*
  > Rendering changes where authors intentionally set &lt;strong&gt;object-fit / object-position&lt;/strong&gt; on an &lt;object&gt;/&lt;embed&gt; hosting an &lt;strong&gt;SVG document&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17515.html) *(mail-archive.com)*
  > Summary SVG documents loaded through &lt;object&gt; or &lt;embed&gt; are sized and &lt;strong&gt;positioned inside the element&#x27;s content box according to the CSS&lt;/strong&gt; &lt;strong&gt;object-fit and object-position properties&lt;/strong&gt;, the…
- [\[blink-dev\] Re: Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17511.html) *(mail-archive.com)*
  > …Currently, &gt; Chrome applies them to images and videos but &lt;strong&gt;ignores them for SVG documents &gt; loaded through &lt;object&gt; or &lt;embed&lt;/strong&gt;&gt;, which are always stretched to fill the &gt; element.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17646.html) *(mail-archive.com)*
  > &lt;strong&gt;This feature only covers SVG documents in &lt;object&gt; and &lt;embed&lt;/strong&gt;&gt;. It will &gt; not apply to responsively-sized iframes, at least not in this Intent.
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17601.html) *(mail-archive.com)*
  > Chrome applies them to images and videos but ignores them for SVG documents · &lt;strong&gt;loaded through &lt;object&gt; or &lt;embed&lt;/strong&gt;&gt;, which are always stretched to fill the
- [Re: \[blink-dev\] Intent to Ship: object-fit and object-position apply to SVG documents in &lt;object&gt; and &lt;embed&gt;](http://www.mail-archive.com/blink-dev@chromium.org/msg17517.html) *(mail-archive.com)*
  > …or &lt;embed&gt;, which are always stretched to fill the &gt; element. The fix has been implemented behind the &gt; &lt;strong&gt;SVGEmbeddedAsReplacedElement flag&lt;/strong&gt; since M141. This entry ships it by &gt; default.

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2091628) *(bugzilla.mozilla.org)*
- [object-fit CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 11 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/4886345347629056" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/rendering.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" API` — *Core feature API query* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "object-fit" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"object-fit and object-position apply to SVG documents in <object> and <embed>" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"object-fit" ("<object>" OR "<embed>") svg (guide OR tutorial OR CSS)` — *Finds developer tutorials and articles explaining how to scale and position SVG documents inside object or embed tags.* (8 returned)
  - `"object[type=\"image/svg+xml\"]" "object-fit" OR "object-position"` — *Finds practical CSS code snippets applying object-fit or object-position to embedded SVG object elements.* (2 returned)
  - `"SVGEmbeddedAsReplacedElement" OR ("intent to ship" "object-fit" svg ("object" OR "embed"))` — *Tracks browser implementation announcements, Chromium intent-to-ship threads, and feature flag releases.* (8 returned)
  - `"object-fit" svg ("<object>" OR "<embed>") (stretched OR ignored OR "not working") site:stackoverflow.com OR site:issues.chromium.org` — *Discovers community bug reports, troubleshooting, and discussions about browsers previously ignoring object-fit on embedded SVGs.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **10 verified relevant**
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
