# Opening links in a split tab

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 (first listed in Chrome 158) | **Category:** Origin trial

## Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

### Motivation

This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

## Ecosystem Status

- **Momentum:** High (+89 points since 2026-11-16; footprint 295 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Proposed by Google, the split-tab navigation feature introduces imperative tokens for window.open() alongside a new declarative windowfeatures attribute for HTML anchors and forms, reaching Origin Trial in Chrome 160. While the proposal addresses a longstanding gap for side-by-side workflows like search result browsing and productivity dashboards, formal cross-engine consensus is still pending. Standards discussions are actively underway in WHATWG and the W3C TAG, with initial prototype testing limited to Chromium-based browsers.

### Recommendations
- Actionable Advice: Teams should treat this capability strictly as an experimental progressive enhancement and experiment via the Chrome Origin Trial or Canary flags rather than relying on it for core navigation flows. Ensure that anchors and imperative calls include graceful fallbacks to standard full tabs or existing popup windows until multi-engine consensus emerges.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open]
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open]

## 📰 Ecosystem Blogs & Articles

- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*Declarative (\`windowfeatures\` attribute)\*\*: Introduces a \`windowfeatures\` attribute for \`&lt;a&gt;\`, \`&lt;area&gt;\`, and \`&lt;form&gt;\` elements This approach cleanly supports sizing and position constraints (\`splitsize\`, \`splitposition\`) and aligns the declarative ...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;protected\] \*Exp...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;protected\] \*E...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experiment M160-...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromestatus tool ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at 8:27 AM Yo...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestones are you ...
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)*
  > See the explainer at &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt;. Blink parses the new features into WindowFeatures and sends them to the browser as hints.
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9, 2026 at 1...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)*
  > I talk a bit about feature detection in this section of the explainer &gt;&gt; &lt;&lt;strong&gt;https://github.com/mfreed7/split-tabs#feature-detection-navigatorsplittabsupported&lt;/strong&gt;&gt;.
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)*
  > Contact emails mas...@chromium.org Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，
- [Allow target navigation at split tab \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.html) *(microsoftedge.github.io)*
  > This proposal supports opening links in a split tab by: &lt;strong&gt;Adding a new value called split to the target attribute on the anchor element and the target parameter of the window.open API&lt;/strong&gt;.
- [javascript - How to detect support for the proposed \`\_split\` window target? - Stack Overflow](https://stackoverflow.com/questions/79925810/how-to-detect-support-for-the-proposed-split-window-target) *(stackoverflow.com)*
  > The Microsoft Edge team has proposed a native &lt;strong&gt;Split Screen API that allows opening a URL side-by-side using the split target&lt;/strong&gt;: // Target behavior…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;prote...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experi...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromest...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestone...
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > No results found: &lt;strong&gt;https://chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > See the explainer at &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt;. Blink parses the new features into WindowFeatures and sends them to the browser as hints.
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > I talk a bit about feature detection in this section of the explainer &gt;&gt; &lt;&lt;strong&gt;https://github.com/mfreed7/split-tabs#feature-detection-navigatorsplittabsupported&lt;/strong&gt;&gt;.
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Contact emails mas...@chromium.org Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-12-07 (public-html@w3.org from December 2026)](https://lists.w3.org/Archives/Public/public-html/2026Dec/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/13245`)*
  > ase URL for normalizing an import ... Support importing WebAssembly.Module objects with CSP checks (1 by guybedford) https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/13258 - #13245 Add split view…
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-23 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/13245`)*
  > &lt;strong&gt;#13245 Add split view support to window.open() and a windowfeatures attribute&lt;/strong&gt; (1 by mfreed7) · (1 by annevk) https://github.c... - #13265 Finish parsing the children of XML empty-element…
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-16 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/13245`)*
  > ProcessingInstruction attribute ... - 13248 (by JinDX) https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/13248 - 13247 (by JinDX) https://github.com/whatwg/html/pull/13247 - 13245 (by mfreed7)…

## 📚 Platform Documentation & Specifications

- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Incubation: extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1309 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1309) *(github.com)*
- [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #741 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/741) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-12-07 (public-html@w3.org from December 2026)](https://lists.w3.org/Archives/Public/public-html/2026Dec/0000.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-23 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0003.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-16 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0002.html) *(lists.w3.org)*
- [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1481 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1481) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 12 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5136319775899648" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/mfreed7/split-tabs" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/whatwg/html/pull/13245" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Opening links in a split tab" API` — *Core feature API query* (8 returned)
  - `"Opening links in a split tab" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "side-by-side" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Opening links in a split tab" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Opening links in a split tab" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"split tab" OR "virtual split screen" "window.open" tutorial OR explainer` — *Search for developer tutorials, guides, and explainers detailing how to request opening links in a browser split tab.* (8 returned)
  - `site:github.com "whatwg/html" "split tab" OR "mfreed7/split-tabs"` — *Find official WebIDL, HTML spec proposals, pull requests, and technical API syntax for split tab link targeting.* (8 returned)
  - `"split tab" "window.open" OR "target" Chrome Edge browser support feature` — *Track vendor adoption, browser implementations, and platform support status for split tab navigations.* (8 returned)
  - `"opening links in a split tab" OR "split tab" HTML navigation discussion OR sentiment` — *Discover web developer sentiment, ecosystem feedback, and community discussions surrounding split screen navigation targets.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136319775899648)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136319775899648)
- [Specification](https://github.com/whatwg/html/pull/13245)
- [Chromium Tracking Bug](https://crbug.com/570412924)
