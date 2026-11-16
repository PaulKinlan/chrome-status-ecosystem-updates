# CSS text-overflow: &lt;string&gt; value

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Adds a &lt;string&gt; value to the text-overflow property.  This allows web authors to specify a custom string (e.g., "(more)") to indicate that text has been clipped. This provides more design flexibility and can be used to create more user-friendly and context-aware overflow indicators.

### Motivation

Chromium's text-overflow implementation only supports the clip and ellipsis keywords, so authors who want a different truncation indicator must truncate the text themselves in JavaScript or overlay a positioned pseudo-element on the end of the line. Supporting the specified &lt;string&gt; value lets the browser truncate the text and render the author's chosen indicator together.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-10-19; footprint 315 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** With Chromium shipping native support for text-overflow string values in Chrome 157, web authors can now replace generic three-dot ellipses with custom truncation indicators directly in CSS. Firefox has supported custom string indicators since version 9, and WebKit has recently merged implementation code, establishing complete multi-engine consensus. This feature eliminates the historical reliance on brittle JavaScript DOM measurements or overlay pseudo-elements for localized single-line text indicators.

### Recommendations
- Actionable Advice: Teams should adopt progressive enhancement today by declaring a standard \`text-overflow: ellipsis;\` rule as a fallback before defining \`text-overflow: "&lt;string&gt;";\`. Always combine these declarations with \`overflow: hidden;\` and \`white-space: nowrap;\` on single-line block containers.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @jja08111: "https://github.com/WebKit/WebKit/pull/72631 has been merged, so close this issue...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS text-overflow: &lt;string&gt; value](https://github.com/WebKit/standards-positions/issues/710) [closed]

## Web-features Group

*group-level data: web-features [`custom-ellipses`](https://webstatus.dev/features/custom-ellipses), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `custom-ellipses` on [wpt.fyi](https://wpt.fyi/results?q=feature:custom-ellipses) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 34.8% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 34.8% · Safari 0%

## 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/custom-text-overflow-strings-chrome-157) *(alexanderburgos.netlify.app)*
  > The CSS \`text-overflow: &lt;string&gt;\` value (part of the \*\*CSS Overflow Module Level 4\*\* specification \*\*Chrome 157 Release (November 2026):\*\* Chromium natively shipped support for \`&lt;string&gt;\` values in \`text-overflow\`
- [CSS text-overflow Now Takes Custom Text in Chrome 157. Here's What Works (and What Doesn't) - DEV Community](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > The CSS \`text-overflow: &lt;string&gt;\` value (part of the \*\*CSS Overflow Module Level 4\*\* specification) allows web authors to replace standard truncation keywords (\`clip\` or \`ellipsis\`) with a custom string indicator Instead of forcing a generic three-do...
- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-157-text-overflow-custom-string) *(azeemhassni.com)*
  > Prior to this release, Firefox had supported custom strings for years (since Firefox 9)
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-157-text-overflow-html-streaming) *(stacklumen.com)*
  > \| \*\*Browser Compatibility\*\* \| \*\*Firefox:\*\* Supported (v9+) \\\| \*\*Chrome/Edge:\*\* Supported (v157+)
- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Contact emails \[email&#160;protected\] Explainer No ...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:41 -0700 LGTM1 On Sunday, September 20, 2026 at 1...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact emails \[email&#160;protected\] Explainer https://devel...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -0700 What is the interaction with -webkit-line-c...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2 On Monday, September 21, 2026 at 11:51:32 AM UT...
- [CSS Overflow Module Level 4](https://w3c.github.io/csswg-drafts/css-overflow-4) *(w3c.github.io · 2026-01-06T00:00:00)*
  > Elika Etemad; Tab Atkins Jr.; Rossen Atanassov. CSS Flexible Box Layout Module Level 1. URL: https://drafts.csswg.org/css-flexbox/ ... David Baron; Florian Rivoal; Elika Etemad. CSS Overflow Module Level 4.
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17547.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; Ian &gt;&gt; &gt;&gt; &gt;&gt; &gt;&gt; On Mon, Sep ... &gt;&gt;&gt;&gt;&gt; https://drafts.csswg.org/css-overflow-4/#text-overflow &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Adds a &lt;string&g...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17519.html) *(mail-archive.com)*
  > &gt; &gt; Ian &gt; &gt; &gt; &gt; On Mon, Sep 21, ... &gt;&gt;&gt;&gt; https://drafts.csswg.org/css-overflow-4/#text-overflow &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &lt;strong&gt;Adds a &lt;string&gt; value to the text-overflow proper...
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
- [Mastering CSS \`text-overflow\`: A Comprehensive Guide](https://webdevfundamentals.com/mastering-css-text-overflow-a-comprehensive-guide) *(webdevfundamentals.com · 2026-02-22T16:56:11)*
  > &lt;strong&gt;\`\[string\]\`: This allows you to specify a custom string to represent the overflow&lt;/strong&gt;. This string will replace the truncated text. To effectively use \`text-overflow\`, you need to combine it with other CSS properties.
- [CSS Overflow Module Level 4 （日本語訳）](https://triple-underscore.github.io/css-overflow4-ja.html) *(triple-underscore.github.io)*
  > 【 \`~level 3$ の \`overflow-clip-margin＠~CSSOVERFLOW3#propdef-overflow-clip-margin$p には， 当の~boxが\`~scroll容器$である場合の挙動も指定されているが、 ここでは言及されていない （が，それも要求されるであろう）。 】 · 【 省略符（ \`ellipsis^en ） — 印刷用語でいう三点リーダなど。 】 · ◎名 \`text-overflow@p ◎値 \[ \`clip$v \| \`ellipsis$v \|...
- [CSS - text-overflow - とほほのWWW入門](https://www.tohoho-web.com/css/prop/text-overflow.htm) *(tohoho-web.com)*
  > &lt;style&gt; .text-box { width: 15rem; border: 1px solid #ccc; margin-bottom: .5rem; white-space: nowrap; overflow: hidden; } .clip { text-overflow: clip; } .ellipsis { text-overflow: ellipsis; } .string { text-overflow: &quot;・・・&quot;; } &lt;/styl...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17287.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Prototype: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-overflow: value Chromestatus Tue, 25 Aug 2026 05:36:48 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17512.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:51:41 -0700 LGTM1 On Sunday, September 20,...
- [\[blink-dev\] Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17500.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > \[blink-dev\] Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-overflow: value Chromestatus Sun, 20 Sep 2026 22:03:42 -0700 Contact emails \[email&#160;protected\] Explainer htt...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17514.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Ian Kilpatrick Mon, 21 Sep 2026 11:54:12 -0700 What is the interaction with -web...
- [Chrome 151 supports ruby-overhang: none by chrisdavidmills · Pull Request #30823 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30823) *(github.com)* *(Cites: `https://chromestatus.com/feature/6294595288825856`)*
  > FYI, expected Chrome milestone was changed to M157. https://&lt;strong&gt;chromestatus.com/feature/6294595288825856&lt;/strong&gt;
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)* *(Cites: `https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow#string`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2 On Monday, September 21, 2026 at 11:5...
- [CSS Overflow Module Level 4](https://w3c.github.io/csswg-drafts/css-overflow-4) *(w3c.github.io · 2026-01-06T00:00:00)* *(Cites: `https://drafts.csswg.org/css-overflow-4/#text-overflow`)*
  > Elika Etemad; Tab Atkins Jr.; Rossen Atanassov. CSS Flexible Box Layout Module Level 1. URL: https://drafts.csswg.org/css-flexbox/ ... David Baron; Florian Rivoal; Elika Etemad. CSS Overflow Module Level 4.
- [csswg-drafts/css-overflow-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-overflow-4/Overview.bs) *(github.com)* *(Cites: `https://drafts.csswg.org/css-overflow-4/#text-overflow`)*
  > Title: CSS Overflow Module Level 4 · Status: ED · Work Status: Revising · ED: https://&lt;strong&gt;drafts.csswg.org/css-overflow-4&lt;/strong&gt;/ Shortname: css-overflow · Group: csswg · Level: 4 · TR: https://www.w3.org/TR/css-overflow-4/ Editor: L....
- [CSS Overflow Module Level 4](https://www.w3.org/TR/css-overflow-4) *(w3.org · 2023-03-21T00:00:00)* *(Cites: `https://drafts.csswg.org/css-overflow-4/#text-overflow`)*
  > This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than work in progress. Please send feedback by filing issues in GitHub (preferred), includ...
- [content/files/en-us/web/css/css\_overflow/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/css/css_overflow/index.md?plain=1) *(github.com)* *(Cites: `https://drafts.csswg.org/css-overflow-4/#text-overflow`)*
  > - https://drafts.csswg.org/css-overflow-4/   - https://drafts.csswg.org/css-overflow-5/ sidebar: cssref · ---  · &lt;strong&gt;The \*\*CSS overflow\*\* module properties enable you to handle scrollable overflow in visual media&lt;/strong&gt;.

## 📚 Platform Documentation & Specifications

- [Chrome 151 supports ruby-overhang: none by chrisdavidmills · Pull Request #30823 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30823) *(github.com)*
- [csswg-drafts/css-overflow-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-overflow-4/Overview.bs) *(github.com)*
- [CSS Overflow Module Level 4](https://www.w3.org/TR/css-overflow-4) *(w3.org)*
- [content/files/en-us/web/css/css\_overflow/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/css/css_overflow/index.md?plain=1) *(github.com)*
- [Evaluate using CSS \`text-overflow: &lt;string&gt;\` value · Issue #8680 · db-ux-design-system/core-web · GitHub](https://github.com/db-ux-design-system/core-web/issues/8680) *(github.com)*
- [\[css-overflow-4\] Clarification of text-overflow: &lt;string&gt; value; Rendering pipeline · Issue #11683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11683) *(github.com)*
- [csswg-drafts/css-ui-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-ui-4/Overview.bs) *(github.com)*
- [\[css-overflow-4\] Custom ellipsis character · Issue #5071 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/5071) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 12 planned queries — **27 verified relevant**
  - `"chromestatus.com/feature/6294595288825856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow" -site:developer.mozilla.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"drafts.csswg.org/css-overflow-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-overflow: <string> value" API` — *Core feature API query* (8 returned)
  - `"CSS text-overflow: <string> value" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"text-overflow" OR "user-friendly" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-overflow: <string> value" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-overflow: <string> value" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-overflow" custom string guide OR tutorial CSS` — *Finds blog posts and developer tutorials explaining how to use custom string values in CSS text-overflow.* (8 returned)
  - `"text-overflow:" string syntax CSS "css-overflow-4"` — *Locates CSS code examples and syntax documentation for text-overflow with custom string values.* (8 returned)
  - `"text-overflow" custom string "Intent to Ship" OR chromestatus` — *Tracks browser implementation status, Chromium intent to ship, and support matrices for custom string text-overflow.* (8 returned)
  - `"text-overflow" string site:github.com/w3c/csswg-drafts OR site:issues.chromium.org` — *Discovers spec discussions, browser bug reports, and standardisation feedback regarding custom text-overflow strings.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "custom-ellipses", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "custom-ellipses": Chrome 0% passing (stable)*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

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
