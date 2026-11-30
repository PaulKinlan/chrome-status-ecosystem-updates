# CSS text-overflow: &lt;string&gt; value

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Adds a &lt;string&gt; value to the text-overflow property.  This allows web authors to specify a custom string (e.g., "(more)") to indicate that text has been clipped. This provides more design flexibility and can be used to create more user-friendly and context-aware overflow indicators.

### Motivation

Chromium's text-overflow implementation only supports the clip and ellipsis keywords, so authors who want a different truncation indicator must truncate the text themselves in JavaScript or overlay a positioned pseudo-element on the end of the line. Supporting the specified &lt;string&gt; value lets the browser truncate the text and render the author's chosen indicator together.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-11-02; footprint 255 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS text-overflow &lt;string&gt; value feature allows developers to specify custom strings like "(more)" or "→" directly as truncation indicators instead of being limited to clip or ellipsis. Backed by the CSS Overflow Module Level 4 specification, it eliminates the performance overhead of manual JavaScript slicing or hacky pseudo-element overlays. With Chromium implementations landing and WebKit progress underway alongside historical Firefox support, it is significantly improving cross-browser typography standards.

### Recommendations
- Actionable Advice: Teams can safely adopt this feature using progressive enhancement—allowing modern browsers to leverage native CSS string truncation while falling back gracefully on older engines via traditional methods.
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
  > The Web Platform feature \*\*\`text-overflow: &lt;string&gt;\`\*\* enhances the classic CSS \`text-overflow\` property by enabling web authors to pass custom strings—such as \`"(more)"\`, \`"→"\`, or \`"\[...\]"\`—instead of being restricted to the default \`clip\` or stand...
- [CSS text-overflow Now Takes Custom Text in Chrome 157. Here's What Works (and What Doesn't) - DEV Community](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > The Web Platform feature \*\*\`text-overflow: &lt;string&gt;\`\*\* enhances the classic CSS \`text-overflow\` property by enabling web authors to pass custom strings—such as \`"(more)"\`, \`"→"\`, or \`"\[...\]"\`—instead of being restricted to the default \`clip\` or stand...
- [netlify.app](https://alexanderburgos.netlify.app/blog/custom-text-overflow-strings-chrome-157) *(alexanderburgos.netlify.app)*
  > Part of the CSS Overflow Module Level 4 specification, this feature eliminates the performance-heavy requirement to manually measure and slice DOM elements in JavaScript or rely on absolute-positioned pseudo-elements to display context-aware truncati...
- [google.com](https://support.google.com/chrome/thread/371654985/request-for-adding-support-for-the-string-value-in-css-text-overflow-property-for-chromium-chrome?hl=en) *(support.google.com)*
  > \*\*Key Takeaway:\*\* Moving past historic limitations where only Firefox supported custom string truncation out of the box, Chrome's native implementation brings cross-browser consistency closer to reality for modern web layouts
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Contact emails \[email&#160;protec...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact emails \[email&#160;protected\] Expla...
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
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > sampler: https://static.janusc... window) \| ChromeStatus.com entry \| Spec ↗ (opens in new window) &lt;strong&gt;Adds a &lt;string&gt; value to the text-overflow property&lt;/strong&gt;....
- [CSS Text Overflow Guide: How to Handle Single & Multi-Line Ellipsis \| How To Learn](https://learnhowto.vercel.app/blog/css/a-deep-dive-into-css-text-overflow-from-ellipsis-to-multi-line-clamping) *(learnhowto.vercel.app · 2026-01-19T00:00:00)*
  > Rely on Non-Standard Values: Avoid using custom &lt;string&gt; values in production due to poor cross-browser support. Truncate Critical Information: Keep essential text fully visible at all times. Assume it Just Works: Always test your implementatio...
- [CSS text-overflow property](https://www.w3schools.com/cssref/css3_pr_text-overflow.php) *(w3schools.com)*
  > &lt;strong&gt;The text-overflow property specifies how overflowed content that is not displayed should be signaled to the user&lt;/strong&gt;. It can be clipped, display an ellipsis (...), or display a custom string.
- [CSS Text-Overflow Guide & Examples - Tillitsdone](https://tillitsdone.com/blogs/css-property-text-overflow) *(tillitsdone.com)*
  > The text-overflow property can accept one or two values. &lt;strong&gt;text-overflow: clip \| ellipsis \| &lt;string&gt; \| initial \| inherit;&lt;/strong&gt;
- [CSS - text-overflow Property](https://www.tutorialspoint.com/css/css_text-overflow.htm) *(tutorialspoint.com)*
  > &lt;strong&gt;The text-overflow property takes one value and sets overflow behaviour for the line&#x27;s end, while two values indicate behaviour for the left and right ends, allowing keywords (clip or ellipsis) or a &lt;string&gt; value&lt;/strong&gt;.
- [Mastering CSS \`text-overflow\`: A Beginner's Guide](https://webdevelopmentdebugged.com/mastering-css-text-overflow-a-beginners-guide) *(webdevelopmentdebugged.com · 2026-02-22T20:32:06)*
  > The most common reason is forgetting to set overflow: hidden;. Also, make sure white-space: nowrap; is applied to the element and that you are targeting the correct element. Yes, you can use a custom string or character using the &lt;string&gt; value...
- [CSS text-overflow Property - GeeksforGeeks](https://www.geeksforgeeks.org/css/css-text-overflow-property) *(geeksforgeeks.org · 2025-07-11T17:58:40)*
  > &lt;strong&gt;It works in tandem with the white-space property set to nowrap and the overflow property set to hidden&lt;/strong&gt;. The overflowing content can be clipped, display an ellipsis (‘…’), or display a custom string.
- [Mastering CSS \`text-overflow\`: A Beginner's Guide To Text Clipping](https://webdevelopmentdebugged.com/mastering-css-text-overflow-a-beginners-guide-to-text-clipping-2) *(webdevelopmentdebugged.com · 2026-02-23T02:39:48)*
  > It simply clips the text, meaning any text that overflows the container is cut off and hidden. ellipsis: This value adds an ellipsis (…) to the end of the text, indicating that the text has been truncated. : This allows you to specify a custom string...
- [Mastering CSS \`text-overflow\`: A Comprehensive Guide](https://webdevfundamentals.com/mastering-css-text-overflow-a-comprehensive-guide) *(webdevfundamentals.com · 2026-02-22T16:56:11)*
  > \`ellipsis\`: This value truncates ... a visual cue to the user that more text is available. &lt;strong&gt;\`\[string\]\`: This allows you to specify a custom string to represent the overflow&lt;/strong&gt;....
- [text-overflow - CSS \| MDN](https://devdoc.net/web/developer.mozilla.org/en-US/docs/Web/CSS/text-overflow.html) *(devdoc.net · 2017-07-05T00:00:00)*
  > This keyword value will truncate ... characters you can specify text-overflow as an empty string, if that is supported in your target browsers: &lt;strong&gt;text-overflow: &#x27;&#x27;;&lt;/strong&gt;....
- [text-overflow - CSS: Cascading Style Sheets](https://udn.realityripple.com/docs/Web/CSS/text-overflow) *(udn.realityripple.com)*
  > This keyword value will truncate ... characters you can specify text-overflow as an empty string, if that is supported in your target browsers: &lt;strong&gt;text-overflow: &#x27;&#x27;;&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Contact emails \[email&#...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact emails \[email&#160;protec...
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

## 📚 Platform Documentation & Specifications

- [Evaluate using CSS \`text-overflow: &lt;string&gt;\` value · Issue #8680 · db-ux-design-system/core-web · GitHub](https://github.com/db-ux-design-system/core-web/issues/8680) *(github.com)*
- [\[css-overflow-4\] Clarification of text-overflow: &lt;string&gt; value; Rendering pipeline · Issue #11683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11683) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/6294595288825856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow" -site:developer.mozilla.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"drafts.csswg.org/css-overflow-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-overflow: <string> value" API` — *Core feature API query* (8 returned)
  - `"CSS text-overflow: <string> value" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"text-overflow" OR "user-friendly" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-overflow: <string> value" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-overflow: <string> value" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-overflow" "string" custom indicator tutorial OR guide` — *Finds developer tutorials and guides explaining how to use custom string values in the CSS text-overflow property.* (8 returned)
  - `CSS "text-overflow:" string value syntax example` — *Searches for CSS code snippets, WebIDL, and spec syntax examples demonstrating custom text-overflow string values.* (8 returned)
  - `"text-overflow" custom string "Intent to Ship" OR "caniuse" OR "Chrome"` — *Tracks browser engine implementation status, platform adoption, and Intent to Ship announcements.* (8 returned)
  - `"text-overflow" string custom truncation site:github.com/w3c/csswg-drafts OR site:issues.chromium.org` — *Discovers CSSWG standardization discussions and browser bug tracker threads regarding string values for text-overflow.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 5 result(s) found — **1 verified relevant**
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
