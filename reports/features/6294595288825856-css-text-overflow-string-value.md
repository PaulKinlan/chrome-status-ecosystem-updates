# CSS text-overflow: &lt;string&gt; value

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Adds a &lt;string&gt; value to the text-overflow property.  This allows web authors to specify a custom string (e.g., "(more)") to indicate that text has been clipped. This provides more design flexibility and can be used to create more user-friendly and context-aware overflow indicators.

### Motivation

Chromium's text-overflow implementation only supports the clip and ellipsis keywords, so authors who want a different truncation indicator must truncate the text themselves in JavaScript or overlay a positioned pseudo-element on the end of the line. Supporting the specified &lt;string&gt; value lets the browser truncate the text and render the author's chosen indicator together.

## Ecosystem Status

- **Momentum:** Quiet (-60 points since 2026-11-16; footprint 255 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS \`text-overflow: &lt;string&gt;\` property value specified in CSS Overflow Module Level 4 enables web authors to specify custom truncation indicators (such as \`'(more)'\` or \`' \[...\]'\`) natively rather than relying only on standard ellipses or clips. Following years where Firefox was the sole engine supporting this syntax, cross-engine interoperability has finally arrived with Chromium enabling it by default and WebKit merging its implementation patch. Developer perception is strongly favorable as it eliminates fragile JavaScript-based DOM and canvas measurement routines previously required to customize truncation affordances.

### Recommendations
- Actionable Advice: Teams should adopt the feature immediately using standard CSS progressive enhancement, declaring \`text-overflow: ellipsis;\` directly before \`text-overflow: '(more)';\` so unsupported or legacy clients degrade gracefully to standard ellipses.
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
  > The CSS property \*\*\`text-overflow: &lt;string&gt;\`\*\* (part of the \[CSS Overflow Module Level 4\](https://drafts.csswg.org/css-overflow-4/#text-overflow) specification) expands \`text-overflow\` beyond the traditional \`clip\` and \`ellipsis\` keywords \*\*Browser A...
- [netlify.app](https://alexanderburgos.netlify.app/blog/custom-text-overflow-strings-chrome-157) *(alexanderburgos.netlify.app)*
  > The CSS property \*\*\`text-overflow: &lt;string&gt;\`\*\* (part of the \[CSS Overflow Module Level 4\](https://drafts.csswg.org/css-overflow-4/#text-overflow) specification) expands \`text-overflow\` beyond the traditional \`clip\` and \`ellipsis\` keywords Examines th...
- [dev.to](https://dev.to/8bitenterprise/css-text-overflow-now-takes-custom-text-in-chrome-157-heres-what-works-and-what-doesnt-3e1b) *(dev.to)*
  > It enables authors to define a custom string—such as \`" (more)"\`, \`" \[...\]"\`, \`" →"\`, or even an empty string \`""\`—to indicate that single-line text has been clipped \*\*Requirements:\*\* Just like \`text-overflow: ellipsis\`, it applies to block container...
- [Strings in text-overflow: A Win for Truncated Text! \| CSS-Tricks](https://css-tricks.com/css-text-overflow-strings) *(css-tricks.com)*
  > \*\*Requirements:\*\* Just like \`text-overflow: ellipsis\`, it applies to block containers along the inline direction and requires \`white-space: nowrap\` (or \`text-wrap: nowrap\`) and an \`overflow\` setting other than \`visible\` (e.g., \`overflow: hidden\`) \*\*B...
- [google.com](https://support.google.com/chrome/thread/371654985/request-for-adding-support-for-the-string-value-in-css-text-overflow-property-for-chromium-chrome?hl=en) *(support.google.com)*
  > \*\*Elimination of "JS Measuring" Hacks:\*\* Developers have welcomed the native implementation, as substituting \`...\` with affordances like \`"+2"\` or \`" (more)"\` previously required calculating bounding boxes via canvas or DOM measurement scripts that d...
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
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;Adds a &lt;string&gt; value to the text-overflow property&lt;/strong&gt;. Discover web platform features, deprecations, and developer updates shipped in…
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17519.html) *(mail-archive.com)*
  > …&gt;&gt;&gt;&gt; pseudo-element on the end of the line. &lt;strong&gt;Supporting the specified &lt;string&lt;/strong&gt;&gt; &gt;&gt;&gt;&gt; value lets the browser truncate the text and render the author&#x27;s chosen &gt;&gt;&gt;&gt; indicator together.
- [Re: \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17547.html) *(mail-archive.com)*
  > &lt;strong&gt;Adds a &lt;string&gt; value to the text-overflow property&lt;/strong&gt;. This allows web · authors to specify a custom string (e.g., &quot;(more)&quot;) to indicate that text
- [Chrome 157 ships text-overflow: string, 15 years after Firefox · Azeem Hassni](https://azeemhassni.com/blog/wire-chrome-157-text-overflow-custom-string) *(azeemhassni.com · 2026-11-02T20:40:15)*
  > Chrome 157, in stable from 3 November, &lt;strong&gt;adds a &lt;string&gt; value to the CSS text-overflow property&lt;/strong&gt;.
- [Mastering CSS \`text-overflow\`: A Comprehensive Guide](https://webdevfundamentals.com/mastering-css-text-overflow-a-comprehensive-guide) *(webdevfundamentals.com · 2026-02-22T16:56:11)*
  > \[string\]: &lt;strong&gt;This allows you to specify a custom string to represent the overflow&lt;/strong&gt;. This string will replace the truncated text.
- [Mastering CSS \`text-overflow\`: A Beginner's Guide To Text Clipping](https://webdevelopmentdebugged.com/mastering-css-text-overflow-a-beginners-guide-to-text-clipping-2) *(webdevelopmentdebugged.com · 2026-02-23T02:39:48)*
  > .text-container { width: 200px; overflow: hidden; white-space: nowrap; &lt;strong&gt;text-overflow: &quot;...Read More&quot;; / Custom string&lt;/strong&gt; / }
- [text-overflow - CSS: Cascading Style Sheets](https://udn.realityripple.com/docs/Web/CSS/text-overflow) *(udn.realityripple.com)*
  > It can be clipped, display an ellipsis (&#x27;…&#x27;), or &lt;strong&gt;display a custom string&lt;/strong&gt;. The source for this interactive example is stored in a GitHub repository.
- [text-overflow - CSS \| MDN](https://devdoc.net/web/developer.mozilla.org/en-US/docs/Web/CSS/text-overflow.html) *(devdoc.net · 2017-07-05T00:00:00)*
  > To clip at the transition between characters you can specify &lt;strong&gt;text-overflow&lt;/strong&gt; as an empty string, if that is supported in your target browsers: text-overflow: &#x27;&#x27;;.
- [text-overflow \| Codrops](https://tympanus.net/codrops/css_reference/text-overflow) *(tympanus.net · 2016-12-11T00:00:00)*
  > &lt;strong&gt;text-overflow: &quot; &quot;; / adds a white space&lt;/strong&gt; / text-overflow: &quot;...&quot; &quot;...&quot;; / two-value syntax.
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/nxS-FiaEZM0/m/_086uukUCgAJ) *(groups.google.com)*
  > Intent to Ship: CSS text-overflow: &lt;string&gt; value Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: CSS text-overflow: &lt;string&gt; v...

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
- [\[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value](http://www.mail-archive.com/blink-dev@chromium.org/msg17513.html) *(mail-archive.com)* *(Cites: `https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow#string`)*
  > \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS text-overflow: &lt;string&gt; value Alex Russell Mon, 21 Sep 2026 11:51:54 -0700 LGTM2 On Monday, Septembe...

## 📚 Platform Documentation & Specifications

- [CSS text-overflow: &lt;string&gt; value · Issue #710 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/710) *(github.com)*
- [text-overflow - CSS \| MDN - Cach3](https://developer.mozilla.org.cach3.com/en-US/docs/Web/CSS/text-overflow) *(developer.mozilla.org.cach3.com)*
- [\[css-overflow-4\] Clarification of text-overflow: &lt;string&gt; value; Rendering pipeline · Issue #11683 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11683) *(github.com)*
- [\[css-overflow-4\] Clarify mandatory behavior for text-overflow with scrolling · Issue #11291 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11291) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/6294595288825856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow" -site:developer.mozilla.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"drafts.csswg.org/css-overflow-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-overflow: <string> value" API` — *Core feature API query* (8 returned)
  - `"CSS text-overflow: <string> value" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"text-overflow" OR "user-friendly" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-overflow: <string> value" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-overflow: <string> value" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-overflow" custom string css tutorial OR guide` — *Finds developer guides and blog tutorials explaining how to use a custom string instead of standard ellipsis in CSS text-overflow.* (8 returned)
  - `"text-overflow: \"" OR "text-overflow: '" css example` — *Discovers practical CSS snippets and code examples demonstrating the syntax of string values applied to text-overflow.* (8 returned)
  - `"text-overflow" "<string>" "Intent to Ship" OR "Chrome" OR "Firefox"` — *Tracks browser vendor release notes, implementation status, and Intent-to-Ship announcements across Chromium and Gecko.* (8 returned)
  - `site:github.com/w3c/csswg-drafts/issues "text-overflow" string` — *Surfaces CSS Working Group specification discussions, edge cases, and design feedback on text-overflow string values.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 6 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "custom-ellipses", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "custom-ellipses": Chrome 0% passing (stable)*
- **Sources cited by the AI synthesis:** 2 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6294595288825856)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6294595288825856)
- [Specification](https://drafts.csswg.org/css-overflow-4/#text-overflow)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/41492459)
