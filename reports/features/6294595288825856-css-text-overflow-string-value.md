# CSS text-overflow: &lt;string&gt; value

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Adds a &lt;string&gt; value to the text-overflow property.  This allows web authors to specify a custom string (e.g., "(more)") to indicate that text has been clipped. This provides more design flexibility and can be used to create more user-friendly and context-aware overflow indicators.

### Motivation

Chromium's text-overflow implementation only supports the clip and ellipsis keywords, so authors who want a different truncation indicator must truncate the text themselves in JavaScript or overlay a positioned pseudo-element on the end of the line. Supporting the specified &lt;string&gt; value lets the browser truncate the text and render the author's chosen indicator together.

## Ecosystem Status

- **Momentum:** High (+130 points since 2026-11-09; footprint 415 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS \`text-overflow: &lt;string&gt;\` feature allows developers to replace standard ellipses or hard clips with custom text indicators (such as "(more)" or " →") for single-line inline text truncation. Firefox has supported custom strings since version 9 (2011), Chrome enabled support by default in version 157, and WebKit has merged implementation in recent Safari previews. This broad vendor adoption replaces complex JavaScript DOM-measuring hacks and pseudo-element overlays with clean, native CSS.

### Recommendations
- Actionable Advice: Developers can safely implement custom text-overflow strings today using single-line CSS cascade progressive enhancement—declaring \`text-overflow: ellipsis;\` right before \`text-overflow: " →";\` so non-supporting engines degrade seamlessly. Be mindful to keep custom strings concise to prevent awkward mid-word breaks and avoid using text that implies interactivity.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @jja08111: "https://github.com/WebKit/WebKit/pull/72631 has been merged, so close this issue...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS text-overflow: &lt;string&gt; value](https://github.com/WebKit/standards-positions/issues/710) [closed]

## Web-features Group

*group-level data: web-features [`custom-ellipses`](https://webstatus.dev/features/custom-ellipses), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `custom-ellipses` on [wpt.fyi](https://wpt.fyi/results?q=feature:custom-ellipses) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 34.8% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 34.8% · Safari 0%

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6294595288825856?gate=6302318545993728) *(chromestatus.com)*
  > The \`text-overflow: &lt;string&gt;\` property value allows developers to specify a custom string indicator (e.g., \`" (more)"\`, \`" —"\`, or \`""\`) when single-line inline text is clipped due to container overflow \*\*Official Announcements:\*\* Chrome Platform Sta...
- [CSS text-overflow Now Takes Custom Text in Chrome 157. Here's What Works (and What Doesn't) - DEV Community](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > \*\*How it works:\*\* Like \`text-overflow: ellipsis\`, it requires a block/inline-block container with \`white-space: nowrap\` and a non-visible \`overflow\` setting (such as \`hidden\`) \*\*Fallback Strategy:\*\* Demonstrates graceful degradation for older engines...
- [Strings in text-overflow: A Win for Truncated Text! \| CSS-Tricks](https://css-tricks.com/css-text-overflow-strings) *(css-tricks.com)*
  > \*\*Browser Support Status:\*\* While Firefox added support for this in Firefox 9 (2011), Chrome introduced native support in \*\*Chrome 157\*\*, with Safari following in Safari 27.3 Beta This broad engine adoption officially brings custom string truncation ...
- [html.to](https://news.html.to/text-overflow-string-chrome-157) *(news.html.to)*
  > \*\*Browser Support Status:\*\* While Firefox added support for this in Firefox 9 (2011), Chrome introduced native support in \*\*Chrome 157\*\*, with Safari following in Safari 27.3 Beta This broad engine adoption officially brings custom string truncation ...
- [daily.dev](https://daily.dev/posts/strings-in-text-overflow-a-win-for-truncated-text-5nnb9tlae) *(daily.dev)*
  > \*\*UX Guidance:\*\* Cautions against using string indicators that look like interactive controls (e.g., \`" Click here"\` or \`" Read more"\`), as \`text-overflow\` strings are purely visual and \*\*not clickable\*\*
- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-157-text-overflow-custom-string) *(azeemhassni.com)*
  > \*\*Official Announcements:\*\* Chrome Platform Status outlined the initial \*Intent to Ship\* for Chrome 157, acknowledging that developers previously had to rely on complex JavaScript DOM-measuring logic or absolute-positioned \`::after\` pseudo-element ov...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/single-line-overflow) *(developer.chrome.com)*
  > \*\*Modern Web Guidance on Single-Line Overflow:\*\* Chrome developer documentation emphasizes accessibility: truncation via \`text-overflow\` is strictly visual Screen readers continue to announce the full text, and find-in-page/text selection functions o...
- [netlify.app](https://alexanderburgos.netlify.app/blog/custom-text-overflow-strings-chrome-157) *(alexanderburgos.netlify.app)*
  > \*\*Internationalization & Design Systems:\*\* Highlights how custom strings empower localization without JavaScript By combining \`text-overflow: &lt;string&gt;\` with CSS \`:lang()\` selectors, design systems can automatically apply culturally appropriate trunca...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact emails \[email&#160;protected\] Expla...
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Contact emails \[email&#160;protec...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:41 -0700 LGTM1 On Sunday, Septe...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -0700 What is the interaction w...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2 On Monday, September 21, 2026...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17547.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Rick Byers Thu, 24 Sep 2026 07:16:32 -0700 LGTM3 On Tue, Sep 22, 2026 at...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17519.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Minseong Kim Tue, 22 Sep 2026 07:55:45 -0700 The expected behavior is th...
- [CSS Overflow Module Level 4](https://w3c.github.io/csswg-drafts/css-overflow-4) *(w3c.github.io · 2026-01-06T00:00:00)*
  > Florian Rivoal; Rachel Andrew. CSS Multi-column Layout Module Level 2. URL: https://&lt;strong&gt;drafts&lt;/strong&gt;.&lt;strong&gt;csswg&lt;/strong&gt;.org/css-multicol-2/ ... Elika Etemad; Florian Rivoal.
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;Adds a &lt;string&gt; value to the text-overflow property&lt;/strong&gt;. Discover web platform features, deprecations, and developer updates shipped in…
- [CSS Text Overflow Guide: How to Handle Single & Multi-Line Ellipsis \| How To Learn](https://learnhowto.vercel.app/blog/css/a-deep-dive-into-css-text-overflow-from-ellipsis-to-multi-line-clamping) *(learnhowto.vercel.app · 2026-01-19T00:00:00)*
  > Rely on Non-Standard Values: &lt;strong&gt;Avoid using custom &lt;string&gt; values in production due to poor cross-browser support&lt;/strong&gt;.
- [CSS text-overflow property](https://www.w3schools.com/cssref/css3_pr_text-overflow.php) *(w3schools.com)*
  > Value: string; Description: &lt;strong&gt;Render the given string to represent the clipped text&lt;/strong&gt;
- [CSS Text-Overflow Guide & Examples - Tillitsdone](https://tillitsdone.com/blogs/css-property-text-overflow) *(tillitsdone.com)*
  > The text-overflow property can accept one or two values. &lt;strong&gt;text-overflow: clip \| ellipsis \| &lt;string&gt; \| initial \| inherit&lt;/strong&gt;;
- [Mastering Text Overflow in CSS — tutorialpedia.org](https://www.tutorialpedia.org/blog/css-using-text-overfow) *(tutorialpedia.org)*
  > The basic syntax of the text-overflow property is as follows: selector { &lt;strong&gt;text-overflow: clip \| ellipsis \| &lt;string&lt;/strong&gt;&gt;; } clip: Clips the text.
- [CSS - text-overflow Property](https://www.tutorialspoint.com/css/css_text-overflow.htm) *(tutorialspoint.com)*
  > …for the line&#x27;s end, while two values indicate behaviour for the left and right ends, &lt;strong&gt;allowing keywords (clip or ellipsis) or a &lt;string&gt; value&lt;/strong&gt;.
- [Mastering CSS \`text-overflow\`: A Beginner's Guide](https://webdevelopmentdebugged.com/mastering-css-text-overflow-a-beginners-guide) *(webdevelopmentdebugged.com · 2026-02-22T20:32:06)*
  > Yes, you can use a custom &lt;strong&gt;string&lt;/strong&gt; or character using the &lt;string&gt; &lt;strong&gt;value&lt;/strong&gt;.
- [Mastering CSS \`text-overflow\`: A Beginner's Guide To Text Clipping](https://webdevelopmentdebugged.com/mastering-css-text-overflow-a-beginners-guide-to-text-clipping) *(webdevelopmentdebugged.com · 2026-02-23T00:16:26)*
  > While less common, the &lt;strong&gt;text-overflow property also supports a custom string value&lt;/strong&gt;.
- [CSS Style textOverflow Property: CSS Text Overflow - CodeLucky](https://codelucky.com/css-text-overflow) *(codelucky.com · 2025-08-27T12:03:11)*
  > The text-overflow property is defined as follows: &lt;strong&gt;text-overflow: clip \| ellipsis \| &lt;string&gt; \| inherit \| initial \| revert \| unset&lt;/strong&gt;; The…
- [Mastering CSS \`text-overflow\`: A Comprehensive Guide](https://webdevfundamentals.com/mastering-css-text-overflow-a-comprehensive-guide) *(webdevfundamentals.com · 2026-02-22T16:56:11)*
  > \[string\]: &lt;strong&gt;This allows you to specify a custom string to represent the overflow&lt;/strong&gt;. This string will replace the truncated text.
- [Mastering CSS \`text-overflow\`: A Beginner's Guide To Text Clipping](https://webdevelopmentdebugged.com/mastering-css-text-overflow-a-beginners-guide-to-text-clipping-2) *(webdevelopmentdebugged.com · 2026-02-23T02:39:48)*
  > .text-container { width: 200px; overflow: hidden; white-space: nowrap; &lt;strong&gt;text-overflow: &quot;...Read More&quot;; / Custom string&lt;/strong&gt; / }
- [CSS text-overflow Property - GeeksforGeeks](https://www.geeksforgeeks.org/css/css-text-overflow-property) *(geeksforgeeks.org · 2025-07-11T17:58:40)*
  > …and the overflow property set to hidden. The overflowing content can be clipped, display an ellipsis (‘…’), or &lt;strong&gt;display a custom string&lt;/strong&gt;.
- [CSS text-overflow Property - Syntax, Values, Examples \| W3docs](https://www.w3docs.com/learn-css/text-overflow) *(w3docs.com)*
  > CSS text-overflow values &lt;strong&gt;text-overflow: clip \| ellipsis \| string \| initial \| inherit&lt;/strong&gt;;
- [text-overflow \| Codrops](https://tympanus.net/codrops/css_reference/text-overflow) *(tympanus.net · 2016-12-11T00:00:00)*
  > …and the second specifies the overflow on the right / text-overflow: clip; / default / text-overflow: &quot;(...)&quot;; / adds (...) string / &lt;strong&gt;text-overflow: &quot;&gt;&gt;&quot;; / adds &gt;&gt; string&lt;/strong&gt; /
- [Text-overflow - CSS - W3cubDocs](https://docs.w3cub.com/css/text-overflow) *(docs.w3cub.com)*
  > To clip at the transition between characters you can specify &lt;strong&gt;text-overflow&lt;/strong&gt; as an empty &lt;strong&gt;string&lt;/strong&gt;, if that is supported in your target browsers: text-overflow: &#x27;&#x27;;.
- [text-overflow - CSS \| MDN](https://devdoc.net/web/developer.mozilla.org/en-US/docs/Web/CSS/text-overflow.html) *(devdoc.net · 2017-07-05T00:00:00)*
  > To clip at the transition between characters you can specify &lt;strong&gt;text-overflow&lt;/strong&gt; as an empty &lt;strong&gt;string&lt;/strong&gt;, if that is supported in your target browsers: text-overflow: &#x27;&#x27;;.
- [Custom text-overflow CSS? - Stack Overflow](https://stackoverflow.com/questions/8401846/custom-text-overflow-css) *(stackoverflow.com)*
  > I do not know whether this refers to &quot;the &lt;strong&gt;text-overflow&lt;/strong&gt; property accepts &lt;strong&gt;string&lt;/strong&gt; values&quot;, or if it is a parameter on its own (just like clip and…
- [html - How to add custom text if text overflows like '...more' - Stack Overflow](https://stackoverflow.com/questions/63669969/how-to-add-custom-text-if-text-overflows-like-more) *(stackoverflow.com · 2020-08-31T00:00:00)*
  > It&#x27;s not possible to change &lt;strong&gt;text-overflow&lt;/strong&gt; in that manner. #limitedText{ padding:3px 0px 0px 29px; display: inline-block; text-align…
- [html - text-overflow change content of ellipsis - Stack Overflow](https://stackoverflow.com/questions/41549021/text-overflow-change-content-of-ellipsis) *(stackoverflow.com)*
  > &lt;strong&gt;You can set the value of text-overflow to a string&lt;/strong&gt;, like: .myclass ul li{ text-overflow: &#x27;...&#x27;; } However:
- [javascript - Problems with Replace overflowing string characters with three dots - Stack Overflow](https://stackoverflow.com/questions/66660769/problems-with-replace-overflowing-string-characters-with-three-dots) *(stackoverflow.com)*
  > The spec also allows &lt;strong&gt;specifying a custom overflow string (e.g. &#x27; ...&#x27;)&lt;/strong&gt;, however, this is only supported by Firefox.
- [html - Using a custom value for text-overflow - Stack Overflow](https://stackoverflow.com/questions/33024571/using-a-custom-value-for-text-overflow) *(stackoverflow.com)*
  > Currently, according to the doc, the &lt;strong&gt;only browser (mobile and desktop) that is compatible with string values is Firefox 9.0&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact emails \[email&#160;protec...
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Contact emails \[email&#...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:41 -0700 LGTM1 On Sun...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -0700 What is the int...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2 On Monday, Septembe...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17547.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Rick Byers Thu, 24 Sep 2026 07:16:32 -0700 LGTM3 On Tue, Sep 2...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17519.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Minseong Kim Tue, 22 Sep 2026 07:55:45 -0700 The expected beha...
- [CSS Overflow Module Level 4](https://w3c.github.io/csswg-drafts/css-overflow-4) *(w3c.github.io · 2026-01-06T00:00:00)* *(Cites: `https://drafts.csswg.org/css-overflow-4/#text-overflow`)*
  > Florian Rivoal; Rachel Andrew. CSS Multi-column Layout Module Level 2. URL: https://&lt;strong&gt;drafts&lt;/strong&gt;.&lt;strong&gt;csswg&lt;/strong&gt;.org/css-multicol-2/ ... Elika Etemad; Florian Rivoal.

## 📚 Platform Documentation & Specifications

- [Evaluate using CSS \`text-overflow: &lt;string&gt;\` value · Issue #8680 · db-ux-design-system/core-web · GitHub](https://github.com/db-ux-design-system/core-web/issues/8680) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [content/files/en-us/web/css/reference/properties/text-overflow/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/css/reference/properties/text-overflow/index.md?plain=1) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 12 planned queries — **34 verified relevant**
  - `"chromestatus.com/feature/6294595288825856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow" -site:developer.mozilla.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"drafts.csswg.org/css-overflow-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-overflow: <string> value" API` — *Core feature API query* (8 returned)
  - `"CSS text-overflow: <string> value" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"text-overflow" OR "user-friendly" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-overflow: <string> value" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-overflow: <string> value" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-overflow" custom string CSS tutorial OR guide` — *Find blog posts and tutorials explaining how to use custom strings with CSS text-overflow.* (8 returned)
  - `CSS "text-overflow" string syntax example` — *Search for CSS code snippets and syntax documentation demonstrating custom text-overflow string values.* (8 returned)
  - `"text-overflow" string "Intent to Ship" OR chromestatus` — *Discover browser implementation tracking and announcements regarding custom string support in text-overflow.* (8 returned)
  - `"text-overflow" custom string site:github.com OR site:stackoverflow.com` — *Look for developer discussions, feature requests, and workarounds related to custom text-overflow strings on GitHub and StackOverflow.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 7 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "custom-ellipses", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "custom-ellipses": Chrome 0% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6294595288825856)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6294595288825856)
- [Specification](https://drafts.csswg.org/css-overflow-4/#text-overflow)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/41492459)
