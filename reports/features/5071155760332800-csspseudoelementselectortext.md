# CSSPseudoElement.selectorText

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

CSSPseudoElement is a javascript api that allows some limited interactions with pseudo elements from script. This feature adds a minor improvement, namely selectorText property, that returns the string that could be used to select this pseudo element from CSS.

### Motivation

In order to disambiguate pseudo elements (in cases like view transition) it's important that we include more than the base type of the pseudo element, but include the arguments which would be a part of the selector text (e.g. type is ::view-transition-group, but selectorText is ::view-transition-group(foo))

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 300 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** CSSPseudoElement.selectorText is an incremental extension to the CSS Pseudo-Elements Level 4 specification that returns the complete selector string for a pseudo-element, preserving arguments for functional pseudo-elements like View Transitions and scroll markers. Driven primarily by Chromium for its Chrome 160 release, the property resolves a key limitation of CSSPseudoElement.type, which only exposes base identifiers. However, cross-browser consensus is still forming, with formal multi-engine interoperability and standard serialization definitions still under active discussion.

### Recommendations
- Actionable Advice: Developers should treat CSSPseudoElement.selectorText as a progressive enhancement, testing for property existence on CSSPseudoElement instances before reading it. Applications requiring cross-browser reliability should maintain fallback heuristics or avoid direct dependency on argument serialization until standards definitions are clarified across all engines.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open]
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open]

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5071155760332800?gate=6118463369248768) *(cr-status.appspot.com)*
  > Previously, the interface only exposed properties such as \`.type\`, which returns only the base identifier (for instance, \`"::view-transition-group"\`) However, modern pseudo-elements—most notably View Transitions (\`::view-transition-group(header)\`, \`:...
- [chromium.org](https://issues.chromium.org/issues/579394085/dupes) *(issues.chromium.org)*
  > However, modern pseudo-elements—most notably View Transitions (\`::view-transition-group(header)\`, \`::view-transition-image-pair(main)\`) and scroll indicators/buttons (\`::scroll-button(...)\`)—rely heavily on functional arguments
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/f40JmhUk6Eo) *(groups.google.com)*
  > \*\*Intent to Ship (blink-dev)\*\*: Authored by Google engineer Vladimir Levin (\`vmpstr\`), the "Intent to Ship: CSSPseudoElement.selectorText" was submitted following the earlier Intent to Prototype \*\*Primary Motivation\*\*: The primary driver highlighted ...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6abd6c0e.b816ca50.7065.0542.GAE%40google.com) *(groups.google.com)*
  > \*\*Intent to Ship (blink-dev)\*\*: Authored by Google engineer Vladimir Levin (\`vmpstr\`), the "Intent to Ship: CSSPseudoElement.selectorText" was submitted following the earlier Intent to Prototype
- [caniuse.com](https://caniuse.com/mdn-api_csspseudoelement_selectortext) *(caniuse.com)*
  > Compatibility matrices reflect experimental status in Chromium behind flags prior to general availability
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Explainer htt...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if you filed a ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Daniel On 2026-11-30 21:34, 'Vladi...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18092.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText 'Vladimir Levin' via blink-dev Mon, 30 Nov 2026 12:34:30 -0800 I've added a comment to h...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18091.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Mon, 30 Nov 2026 11:45:17 -0800 Should this interface have some enumerator ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18107.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText 'Dan Clark' via blink-dev Thu, 03 Dec 2026 18:55:19 -0800 LGTM3 On Wednesday, December 2...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText · Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 · That&#x27;s a fair question.
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18104.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText · Alex Russell Wed, 02 Dec 2026 08:27:59 -0800 · LGTM2, contingent on an explainer…
- [Implement CSSPseudoElement.selectorText \[567978984\] - Chromium](https://issues.chromium.org/issues/567978984) *(issues.chromium.org)*
  > …instances for ::scroll-button() &lt;strong&gt;retain the direction keyword specified in script (whether logical or physical) in selectorText&lt;/strong&gt; and dynamically resolve against current style…
- [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo) *(drafts.csswg.org)*
  > The &lt;strong&gt;selectorText&lt;/strong&gt; attribute is a string representing the full, normalized selector text used to select the pseudo-element.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if yo...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Daniel On 2026-11-30 21:...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18092.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText 'Vladimir Levin' via blink-dev Mon, 30 Nov 2026 12:34:30 -0800 I've added a co...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18091.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Mon, 30 Nov 2026 11:45:17 -0800 Should this interface have some e...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18107.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText 'Dan Clark' via blink-dev Thu, 03 Dec 2026 18:55:19 -0800 LGTM3 On Wednesday, ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText · Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 · That&#x27;s a fair question.
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18104.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText · Alex Russell Wed, 02 Dec 2026 08:27:59 -0800 · LGTM2, contingent on an explainer…

## 📚 Platform Documentation & Specifications

- [w3.org](https://www.w3.org/groups/wg/css/activity) *(w3.org)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #744 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/744) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement) *(developer.mozilla.org)*
- [CSSPseudoElement: Implement selectorText by chromium-wpt-export-bot · Pull Request #63158 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63158) *(github.com)*
- [Document CSSPseudoElement.selectorText · Issue #895 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/895) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #14528 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14528) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #1423 · chromium-helper/csswg-resolutions · GitHub](https://github.com/chromium-helper/csswg-resolutions/issues/1423) *(github.com)*
- [WG Revision: CSSPseudoElement · Issue #1233 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1233) *(github.com)*
- [\[css-pseudo-4\] Clarify ::scroll-button argument for CSSPseudoElement.selectorText by vmpstr · Pull Request #14730 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14730) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5071155760332800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSSPseudoElement.selectorText" API` — *Core feature API query* (8 returned)
  - `"CSSPseudoElement.selectorText" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"csspseudoelement.selectortext" OR ":view-transition-group" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSSPseudoElement.selectorText" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSSPseudoElement.selectorText" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSSPseudoElement" "selectorText"` — *Finds direct Web API references, syntax documentation, and code examples implementing the selectorText property.* (8 returned)
  - `CSSPseudoElement "selectorText" "view-transition" blog OR tutorial` — *Surfaces practical developer guides and articles demonstrating CSSPseudoElement.selectorText in View Transitions workflows.* (8 returned)
  - `"CSSPseudoElement" "selectorText" ("Intent to Ship" OR "Intent to Prototype" OR Chrome OR Chromium)` — *Tracks browser vendor release notes, Intent-to-Ship announcements, and feature deployment status.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "CSSPseudoElement" "selectorText"` — *Discovers CSS Working Group specification debates, design discussions, and developer feedback on selectorText.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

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
