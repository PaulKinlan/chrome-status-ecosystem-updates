# CSSPseudoElement.selectorText

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

CSSPseudoElement is a javascript api that allows some limited interactions with pseudo elements from script. This feature adds a minor improvement, namely selectorText property, that returns the string that could be used to select this pseudo element from CSS.

### Motivation

In order to disambiguate pseudo elements (in cases like view transition) it's important that we include more than the base type of the pseudo element, but include the arguments which would be a part of the selector text (e.g. type is ::view-transition-group, but selectorText is ::view-transition-group(foo))

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 220 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`CSSPseudoElement.selectorText\` property enhances the JavaScript \`CSSPseudoElement\` API by returning full CSS selector strings, including parameters for elements like \`::view-transition-group(name)\`. Google Blink is championing the feature and enabling it by default in Chrome 160 to solve pseudo-element disambiguation during animations and transitions. However, cross-browser consensus is still evolving as standard position discussions in WebKit and Mozilla remain open.

### Recommendations
- Actionable Advice: Development teams should adopt \`CSSPseudoElement.selectorText\` using progressive enhancement and feature detection. When target environments include non-Chromium engines, codebases should gracefully fall back to checking \`CSSPseudoElement.type\` or custom parsing routines until cross-engine support expands.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open]
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open]

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5071155760332800?gate=4992563462406144) *(chromestatus.com)*
  > The \`CSSPseudoElement.selectorText\` property is a minor enhancement to the \`CSSPseudoElement\` JavaScript API While the \`CSSPseudoElement\` interface allows JavaScript to inspect and interact with pseudo-elements, the existing \`.type\` property only ret...
- [appspot.com](https://img32-dot-cr-status.appspot.com/feature/5071155760332800) *(img32-dot-cr-status.appspot.com)*
  > \*\*Feature Champion:\*\* Championed by Google Blink developer \`vmpstr@google.com\`
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Explainer htt...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fair question. The typical use c...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if you filed a ...
- [Implement CSSPseudoElement.selectorText \[567978984\] - Chromium](https://issues.chromium.org/issues/567978984) *(issues.chromium.org)*
  > CSSPseudoElement: Retain specified direction for ::scroll-button() Per the CSSWG resolution in https://github.com/w3c/csswg-drafts/issues/14528, user-constructed CSSPseudoElement instances for ::scroll-button() retain the direction keyword specified ...
- [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo) *(drafts.csswg.org)*
  > For most pseudo-elements parent and element will return the same Element; for sub-pseudo-elements, parent will return a CSSPseudoElement while element returns an Element. The selectorText attribute is a string representing the full, normalized select...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fair question. The typ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if yo...

## 📚 Platform Documentation & Specifications

- [CSSPseudoElement - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement) *(developer.mozilla.org)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #744 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/744) *(github.com)*
- [github.com](https://github.com/mdn/mdn/issues) *(github.com)*
- [Document CSSPseudoElement.selectorText · Issue #895 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/895) *(github.com)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [CSSPseudoElement: Implement selectorText by chromium-wpt-export-bot · Pull Request #63158 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63158) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #1423 · chromium-helper/csswg-resolutions · GitHub](https://github.com/chromium-helper/csswg-resolutions/issues/1423) *(github.com)*
- [\[css-pseudo-4\] Clarify ::scroll-button argument for CSSPseudoElement.selectorText by vmpstr · Pull Request #14730 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14730) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #14528 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14528) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 12 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5071155760332800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSSPseudoElement.selectorText" API` — *Core feature API query* (8 returned)
  - `"CSSPseudoElement.selectorText" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"csspseudoelement.selectortext" OR ":view-transition-group" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSSPseudoElement.selectorText" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSSPseudoElement.selectorText" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSSPseudoElement" "selectorText" tutorial OR guide OR "view transition"` — *Find developer tutorials and blog posts demonstrating practical usage of CSSPseudoElement.selectorText, particularly with view transitions.* (8 returned)
  - `"CSSPseudoElement" "selectorText" code OR example OR webidl` — *Search for JavaScript code snippets, API usage examples, and WebIDL specs for CSSPseudoElement.selectorText.* (8 returned)
  - `"CSSPseudoElement" "selectorText" "Intent to Ship" OR "Chromium" OR "WebKit" OR "caniuse"` — *Track browser vendor intent-to-ship announcements, browser implementation status, and release notes for selectorText.* (8 returned)
  - `"CSSPseudoElement" "selectorText" site:github.com/w3c/csswg-drafts OR site:github.com/whatwg` — *Locate spec discussions, standards feedback, and GitHub issues regarding CSSPseudoElement.selectorText in CSSWG.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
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
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5071155760332800)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5071155760332800)
- [Specification](https://drafts.csswg.org/css-pseudo-4/#dom-csspseudoelement-selectortext)
- [Chromium Tracking Bug](https://issues.chromium.org/567978984)
