# Opening links in a split tab

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 (first listed in Chrome 158) | **Category:** Origin trial

## Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

### Motivation

This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

## Ecosystem Status

- **Momentum:** Moderate (+69 points since 2026-11-16; footprint 275 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The proposal to extend window.open() and introduce a declarative windowfeatures attribute for split tabs is currently in an active Chromium Origin Trial spanning Chrome 160 to Chrome 170. It addresses a long-standing web platform gap where modern browsers offer side-by-side tab tiling to users, but web authors have no programmatic or declarative control to trigger it. While Chromium is aggressively pushing the WHATWG specification pull request and W3C TAG review, neither WebKit nor Gecko has committed to implementation yet.

### Recommendations
- Actionable Advice: Treat split-tab features purely as an optional progressive enhancement, as non-supporting engines will fall back to normal target='\_blank' or window navigation. Teams building complex multi-pane experiences should evaluate the API in Chrome's Origin Trial or Canary flags while avoiding critical UX dependence on side-by-side tiling.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open]
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open]

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > However, web developers historically had no way to request or trigger this layout programmatically Standard target keywords (\`\_blank\`, \`\_self\`, \`\_parent\`, \`\_top\`)
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;protected\] \*E...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;protected\] \*Exp...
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
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9, 2026 at 1...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)*
  > I talk a bit about feature detection in this section of the explainer &gt;&gt; &lt;&lt;strong&gt;https://github.com/mfreed7/split-tabs#feature-detection-navigatorsplittabsupported&lt;/strong&gt;&gt;.
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)*
  > Contact emails mas...@chromium.org Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，
- [Allow target navigation at split tab \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.html) *(microsoftedge.github.io)*
  > This proposal supports opening links in a split tab by: &lt;strong&gt;Adding a new value called split to the target attribute on the anchor element and the target parameter of the window.open API&lt;/strong&gt;.
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > This feature provides &lt;strong&gt;methods (imperative and declarative) for web authors to request that a link open in a split tab&lt;/strong&gt;, alongside the current page.
- [Chrome Platform Status](https://chromestatus.com/feature/5675755719622656) *(chromestatus.com)*
  > We cannot provide a description for this page right now

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;pro...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;prote...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experi...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromest...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at ...
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > No results found: &lt;strong&gt;https://chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestone...
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > See the explainer at &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt;. Blink parses the new features into WindowFeatures and sends them to the browser as hints.
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > I talk a bit about feature detection in this section of the explainer &gt;&gt; &lt;&lt;strong&gt;https://github.com/mfreed7/split-tabs#feature-detection-navigatorsplittabsupported&lt;/strong&gt;&gt;.
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Contact emails mas...@chromium.org Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，

## 📚 Platform Documentation & Specifications

- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*
- [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1481 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1481) *(github.com)*
- [Proposal: Allow sites to target navigations at split tabs · Issue #9644 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/9644) *(github.com)*
- [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #741 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/741) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 13 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5136319775899648" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/mfreed7/split-tabs" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/whatwg/html/pull/13245" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Opening links in a split tab" API` — *Core feature API query* (8 returned)
  - `"Opening links in a split tab" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "side-by-side" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Opening links in a split tab" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Opening links in a split tab" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"opening links in a split tab" OR "split tabs" "Intent to Prototype" OR "Intent to Ship"` — *Discovers Chromium and vendor intent threads tracking the implementation and release lifecycle of split tab link opening.* (8 returned)
  - `"split tabs" (site:github.com/mozilla/standards-positions OR site:github.com/WebKit/standards-positions OR site:chromestatus.com)` — *Finds browser vendor consensus and official standards positions from Mozilla and WebKit on split tab navigation.* (4 returned)
  - `"split-tabs" OR "split tab" site:github.com/whatwg/html "pull/13245" OR "mfreed7/split-tabs"` — *Surfaces specification discussions, design debates, and reviewer feedback on the WHATWG HTML standard pull request.* (3 returned)
  - `"split tab" ("target=" OR "window.open" OR "windowFeatures") html explainer` — *Locates code snippets, proposed HTML attributes, and WebIDL window.open feature syntax for opening split tab destinations.* (8 returned)
  - `"split tabs" browser side-by-side navigation web developers blog` — *Retrieves developer blog posts, coverage, and practical guides detailing multi-tab and split screen navigation workflows.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136319775899648)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136319775899648)
- [Specification](https://github.com/whatwg/html/pull/13245)
- [Chromium Tracking Bug](https://crbug.com/570412924)
