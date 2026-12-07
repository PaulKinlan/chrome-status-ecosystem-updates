# CSSPseudoElement.selectorText

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

CSSPseudoElement is a javascript api that allows some limited interactions with pseudo elements from script. This feature adds a minor improvement, namely selectorText property, that returns the string that could be used to select this pseudo element from CSS.

### Motivation

In order to disambiguate pseudo elements (in cases like view transition) it's important that we include more than the base type of the pseudo element, but include the arguments which would be a part of the selector text (e.g. type is ::view-transition-group, but selectorText is ::view-transition-group(foo))

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 220 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** CSSPseudoElement.selectorText enhances the CSSPseudoElement JavaScript API by exposing full, normalized selector strings—such as ::view-transition-group(hero)—rather than bare base type names. Shipping in Chrome 160, the property addresses critical disambiguation and round-tripping needs when programmatically manipulating or animating parameterized pseudo-elements. Engine consensus remains in development as non-Chromium vendors continue evaluating spec serialization details.

### Recommendations
- Actionable Advice: Web development teams should adopt CSSPseudoElement.selectorText via progressive enhancement, employing feature detection before passing parameterized pseudo-element strings into animation or styling methods. Production apps should maintain fallback logic for non-Chromium browsers until Firefox and Safari implement the property.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @vmpstr: "Ah, I see. First principles definitions are somewhat atypical in CSS specs: I haven't seen many (if any) references to serializers and only a few refe..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/WebKit/standards-positions/issues/744) [open]
- **Mozilla:** [\[css-pseudo\] CSSPseudoElement.selectorText](https://github.com/mozilla/standards-positions/issues/1489) [open]

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/csspseudoelement-selectortext) *(chrome-platform-showcase.com)*
  > This worked fine for simple pseudo-elements like \`::before\` or \`::after\`, but returned only the bare, unparameterized base name for newer CSS features—such as returning \`"::view-transition-group"\` for \`::view-transition-group(hero)\` or \`"::scroll-but...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Explainer htt...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;protected\] Exp...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fair question. The typical use c...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Daniel On 2026-11-30 21:34, 'Vladi...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if you filed a ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18104.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Wed, 02 Dec 2026 08:27:59 -0800 LGTM2, contingent on an explainer that prov...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18091.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Mon, 30 Nov 2026 11:45:17 -0800 Should this interface have some enumerator ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18092.html) *(mail-archive.com)*
  > I&#x27;ve added a comment to https://&lt;strong&gt;github&lt;/strong&gt;.com/w3ctag/design-reviews/issues/1233#issuecomment-7196789457 and also linked to the CSSWG discussion in the subsequent comment.
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18107.html) *(mail-archive.com)*
  > &lt;strong&gt;CSSPseudoElement is a javascript api that allows some limited&lt;/strong&gt; · interactions with pseudo elements from script. This feature adds a minor
- [Implement CSSPseudoElement.selectorText \[567978984\] - Chromium](https://issues.chromium.org/issues/567978984) *(issues.chromium.org)*
  > …instances for ::scroll-button() &lt;strong&gt;retain the direction keyword specified in script (whether logical or physical) in selectorText&lt;/strong&gt; and dynamically resolve against current style…
- [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo) *(drafts.csswg.org)*
  > The &lt;strong&gt;selectorText&lt;/strong&gt; attribute is a string representing the full, normalized selector text used to select the pseudo-element.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17623.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Wed, 30 Sep 2026 13:08:14 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18054.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Chromestatus Thu, 19 Nov 2026 11:42:48 -0800 Contact emails \[email&#160;protected\] Exp...
- [\[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg17640.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSSPseudoElement.selectorText Chromestatus Thu, 01 Oct 2026 13:38:46 -0700 Contact emails \[email&#160;prot...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18079.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Vladimir Levin Wed, 25 Nov 2026 08:11:35 -0800 That's a fair question. The typ...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18102.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5071155760332800`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Daniel Bratell Wed, 02 Dec 2026 07:55:02 -0800 LGTM1 /Daniel On 2026-11-30 21:...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18055.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Jeffrey Yasskin Thu, 19 Nov 2026 12:36:31 -0800 A question you might get if yo...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18104.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Wed, 02 Dec 2026 08:27:59 -0800 LGTM2, contingent on an explainer...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18091.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText Alex Russell Mon, 30 Nov 2026 11:45:17 -0800 Should this interface have some e...
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18092.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > I&#x27;ve added a comment to https://&lt;strong&gt;github&lt;/strong&gt;.com/w3ctag/design-reviews/issues/1233#issuecomment-7196789457 and also linked to the CSSWG discussion in the subsequent comment.
- [Re: \[blink-dev\] Intent to Ship: CSSPseudoElement.selectorText](http://www.mail-archive.com/blink-dev@chromium.org/msg18107.html) *(mail-archive.com)* *(Cites: `https://github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md`)*
  > &lt;strong&gt;CSSPseudoElement is a javascript api that allows some limited&lt;/strong&gt; · interactions with pseudo elements from script. This feature adds a minor

## 📚 Platform Documentation & Specifications

- [\[css-pseudo\] CSSPseudoElement.selectorText · Issue #1489 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1489) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleRule/selectorText) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CSSPseudoElement/element) *(developer.mozilla.org)*
- [CSSPseudoElement: Implement selectorText by chromium-wpt-export-bot · Pull Request #63158 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63158) *(github.com)*
- [\[css-pseudo-4\] CSSPseudoElement.selectorText parameter for ::scroll-button · Issue #14528 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14528) *(github.com)*
- [\[css-pseudo-4\] Clarify ::scroll-button argument for CSSPseudoElement.selectorText by vmpstr · Pull Request #14730 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14730) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 46 result(s) found across 12 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5071155760332800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/vmpstr/htmldemos/blob/master/csspseudo/README.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSSPseudoElement.selectorText" API` — *Core feature API query* (8 returned)
  - `"CSSPseudoElement.selectorText" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"csspseudoelement.selectortext" OR ":view-transition-group" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSSPseudoElement.selectorText" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSSPseudoElement.selectorText" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSSPseudoElement.selectorText" OR ("CSSPseudoElement" "selectorText")` — *Find exact code examples, API syntax references, and WebIDL definitions for CSSPseudoElement.selectorText.* (8 returned)
  - `"CSSPseudoElement" "selectorText" ("view transition" OR "view-transition")` — *Discover developer tutorials and blog posts showing how to inspect pseudo-elements with selectorText during view transitions.* (8 returned)
  - `"CSSPseudoElement" "selectorText" ("Intent to Ship" OR chromestatus OR bugzilla OR webkit)` — *Track browser vendor implementation progress, intents to ship, and engine support for the selectorText property.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "selectorText" "CSSPseudoElement"` — *Locate standard discussions and issue threads within the CSS Working Group draft repository regarding pseudo element selectors.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **4 verified relevant**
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
