# CSSPseudoElement.selectorText

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

CSSPseudoElement is a javascript api that allows some limited interactions with pseudo elements from script. This feature adds a minor improvement, namely selectorText property, that returns the string that could be used to select this pseudo element from CSS.

### Motivation

In order to disambiguate pseudo elements (in cases like view transition) it's important that we include more than the base type of the pseudo element, but include the arguments which would be a part of the selector text (e.g. type is ::view-transition-group, but selectorText is ::view-transition-group(foo))

## Ecosystem Status

- **Momentum:** High (+170 points since 2026-11-30; footprint 390 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** CSSPseudoElement.selectorText is a CSSOM enhancement designed to return full, normalized selector strings—including arguments—for parameterized pseudo-elements such as view transition groups or carousel scroll buttons. Chromium leads implementation by enabling it by default in Chrome 160, resolving a long-standing limitation where \`CSSPseudoElement.type\` only returned base keywords. However, full cross-browser interoperability is not yet achieved as WebKit and Mozilla have open standards reviews and have not yet implemented the API.

### Recommendations
- Actionable Advice: Web development teams should treat \`CSSPseudoElement.selectorText\` as a progressive enhancement using runtime property checks (\`'selectorText' in CSSPseudoElement.prototype\`). For cross-browser applications, maintain fallback string parsing or rely on \`CSSPseudoElement.type\` until Firefox and Safari signal implementation schedules.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open]
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open]

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5071155760332800) *(cr-status.appspot.com)*
  > \*\*The Problem:\*\* The existing \`CSSPseudoElement.type\` property only exposes the base pseudo-element keyword (such as \`"::view-transition-group"\` or \`"::scroll-button"\`) With the arrival of modern parameterized pseudo-elements (like View Transitions L...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > With the arrival of modern parameterized pseudo-elements (like View Transitions Level 2 and CSS Carousel scroll markers), scripts could not easily determine the arguments or disambiguate between multiple pseudo-elements of the same base type
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/f40JmhUk6Eo) *(groups.google.com)*
  > \*\*Sources:\*\* \*Chrome Platform Status\* and \*Blink-dev Intent to Ship\* Proposed and implemented by Blink engineers (notably Vladimir Levin and Daniil Sakhapov)
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > Officially shipped enabled-by-default in \*\*Chrome 160\*\*
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*Sources:\*\* \*web.dev Blog ("New to the web platform")\* and \*Microsoft Edge 160 Platform Release Notes\* Highlighted in the web platform release notes for \*\*Chrome 160\*\* and \*\*Edge 160\*\* alongside companion CSS additions (such as the CSS \`corner-\*\` sh...
- [microsoft.com](https://learn.microsoft.com/es-es/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > \*\*Sources:\*\* \*web.dev Blog ("New to the web platform")\* and \*Microsoft Edge 160 Platform Release Notes\* Highlighted in the web platform release notes for \*\*Chrome 160\*\* and \*\*Edge 160\*\* alongside companion CSS additions (such as the CSS \`corner-\*\` sh...
- [meziantou.net](https://framework.meziantou.net/api/Meziantou.Framework.WebPlatform.Css.Om.CssPseudoElement.html) *(framework.meziantou.net)*
  > Positioned as part of the broader effort to make pseudo-elements first-class programmatic citizens in JavaScript (complementing APIs like \`Element.pseudo()\` and Web Animations on pseudo-elements)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/f40JmhUk6Eo/m/1_gKQ4B_AQAJ) *(groups.google.com)*
  > Reaction across the standards bodies has treated this as an uncontroversial, necessary ergonomic gap-fill Because the baseline \`CSSPseudoElement\` interface is already part of the CSSOM, providing the full selector representation aligns \`CSSPseudoElem...
- [stackoverflow.com](https://stackoverflow.com/questions/5041494/selecting-and-manipulating-css-pseudo-elements-such-as-before-and-after-usin) *(stackoverflow.com)*
  > Because the baseline \`CSSPseudoElement\` interface is already part of the CSSOM, providing the full selector representation aligns \`CSSPseudoElement\` with existing CSSOM structures like \`CSSRule.selectorText\`
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Explainer htt...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if you filed a ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Daniel On 2026-11-30 21:34, 'Vladi...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18092.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText 'Vladimir Levin' via blink-dev Mon, 30 Nov 2026 12:34:30 -0800 I've added a comment to h...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fair question. The typical use c...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18091.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Mon, 30 Nov 2026 11:45:17 -0800 Should this interface have some enumerator ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18104.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText · Alex Russell Wed, 02 Dec 2026 08:27:59 -0800 · LGTM2, contingent on an explainer…
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18107.html) *(mail-archive.com)*
  > &lt;strong&gt;CSSPseudoElement is a javascript api that allows some limited&lt;/strong&gt; · interactions with pseudo elements from script. This feature adds a minor
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > &lt;strong&gt;The selectorText property returns the string that you can use to select the pseudo-element in CSS&lt;/strong&gt;, such as ::before or ::scroll-marker.
- [Implement CSSPseudoElement.selectorText \[567978984\] - Chromium](https://issues.chromium.org/issues/567978984) *(issues.chromium.org)*
  > …instances for ::scroll-button() &lt;strong&gt;retain the direction keyword specified in script (whether logical or physical) in selectorText&lt;/strong&gt; and dynamically resolve against current style…
- [Chrome Platform Status](https://img464-dot-cr-status.appspot.com/feature/5071155760332800) *(img464-dot-cr-status.appspot.com)*
  > Chrome Platform Status

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if yo...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Daniel On 2026-11-30 21:...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18092.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText 'Vladimir Levin' via blink-dev Mon, 30 Nov 2026 12:34:30 -0800 I've added a co...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fair question. The typ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18091.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Mon, 30 Nov 2026 11:45:17 -0800 Should this interface have some e...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18104.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText · Alex Russell Wed, 02 Dec 2026 08:27:59 -0800 · LGTM2, contingent on an explainer…
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18107.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > &lt;strong&gt;CSSPseudoElement is a javascript api that allows some limited&lt;/strong&gt; · interactions with pseudo elements from script. This feature adds a minor

## 📚 Platform Documentation & Specifications

- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [w3.org](https://www.w3.org/TR/css-pseudo-4) *(w3.org)*
- [csswg-drafts/css-pseudo-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-pseudo-4/Overview.bs) *(github.com)*
- [github.com](https://github.com/danielsakhapov/CSSPseudoElementDoc) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/mdn/issues) *(github.com)*
- [github.com](https://github.com/mdn/browser-compat-data/releases) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/labels/css-pseudo-4) *(github.com)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #744 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/744) *(github.com)*
- [CSSPseudoElement: Implement selectorText by chromium-wpt-export-bot · Pull Request #63158 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63158) *(github.com)*
- [Document CSSPseudoElement.selectorText · Issue #895 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/895) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #1423 · chromium-helper/csswg-resolutions · GitHub](https://github.com/chromium-helper/csswg-resolutions/issues/1423) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #14528 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14528) *(github.com)*
- [\[css-pseudo-4\] Clarify ::scroll-button argument for CSSPseudoElement.selectorText by vmpstr · Pull Request #14730 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14730) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5071155760332800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSSPseudoElement.selectorText" API` — *Core feature API query* (8 returned)
  - `"CSSPseudoElement.selectorText" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"csspseudoelement.selectortext" OR ":view-transition-group" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSSPseudoElement.selectorText" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSSPseudoElement.selectorText" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSSPseudoElement" "selectorText" (tutorial OR guide OR blog)` — *Finds developer tutorials, blog writeups, and guides explaining CSSPseudoElement.selectorText and how to use it in modern web development.* (8 returned)
  - `"CSSPseudoElement" "selectorText" ("::view-transition" OR "pseudoElement")` — *Discovers real-world JavaScript code snippets and API usage patterns involving CSSPseudoElement.selectorText with parameterized pseudo-elements.* (8 returned)
  - `"CSSPseudoElement" "selectorText" ("intent to ship" OR "intent to prototype" OR Chrome OR WebKit)` — *Surfaces browser vendor announcements, release notes, and intent-to-ship threads tracking the implementation status of CSSPseudoElement.selectorText.* (8 returned)
  - `"CSSPseudoElement" "selectorText" (site:github.com/w3c OR site:github.com/whatwg OR site:issues.chromium.org)` — *Targets standard body debates, spec issues, and browser bug tracker discussions regarding the design and behavior of CSSPseudoElement.selectorText.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 18 result(s) found — **18 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 5 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5071155760332800)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5071155760332800)
- [Specification](https://drafts.csswg.org/css-pseudo-4/#dom-csspseudoelement-selectortext)
- [Chromium Tracking Bug](https://issues.chromium.org/567978984)
