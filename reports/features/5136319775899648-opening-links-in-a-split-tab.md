# Opening links in a split tab

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** In developer trial (Behind a flag)

## Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

### Motivation

This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 206 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The proposed 'Opening links in a split tab' feature enables web applications to imperatively and declaratively request side-by-side split tab navigations. Currently in developer trial behind experimental flags in Chromium (Chrome 158), the feature solves a missing web platform primitive for side-by-side document workflows without falling back to detached popup windows. Formal cross-browser consensus is in its initial phase, with standards position requests actively submitted across major engine vendors.

### Recommendations
- Actionable Advice: Developers should follow a progressive enhancement strategy, using feature detection to request split tab window features where supported while maintaining standard fallback tab behaviors. Product teams with side-by-side viewing needs can test the experimental flag in Chromium to provide real-world feedback to the specification author.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "\[blink-dev\] Intent to Experiment: Opening links in a split tab  画面分割ができるデバイス向けに、window . openで splitを指定できるようにする話し  https" (2 points, 0 comments).

## Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open]
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open]

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [\[blink-dev\] Intent to Experiment: Opening links in a split tab  画面分割ができるデバイス向けに、window . openで splitを指定できるようにする話し  https](https://twitter.com/flano_yuki/status/2120368913624211619) — *by @flano\_yuki, 2 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > The proposed \*\*"Opening links in a split tab"\*\* Web Platform specification (authored by Mason Freed from Google/Chromium via WICG and WHATWG HTML) While extensions utilize \`splitViewId\`, \`createSplit()\`, and \`unsplit()\` for extension-level tab manage...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;protected\] \*E...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 16:36:44 -0800 On Tue, Nov 10, 2026 at 10:23 AM Y...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at 8:27 AM Yo...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9, 2026 at 1...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestones are you ...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;protected\] \*Exp...
- [Allow target navigation at split tab \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.html) *(microsoftedge.github.io)*
  > This proposal supports opening links in a split tab by: &lt;strong&gt;Adding a new value called \_split to the target attribute on the anchor element and the target parameter of the window&lt;/strong&gt;.open API.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 16:36:44 -0800 On Tue, Nov 10, 2026 at ...
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10...
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > https://&lt;strong&gt;chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs ·
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9,...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestone...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;prote...

## 📚 Platform Documentation & Specifications

- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [Release merge\_pr\_64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_64271) *(github.com)*
- [Incubation: extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1309 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1309) *(github.com)*
- [Prototype window.open() split tab support by chromium-wpt-export-bot · Pull Request #63914 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63914) *(github.com)*
- [Proposal: Allow sites to target navigations at split tabs · Issue #9644 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/9644) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 11 planned queries — **15 verified relevant**
  - `"chromestatus.com/feature/5136319775899648" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/mfreed7/split-tabs" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"Opening links in a split tab" API` — *Core feature API query* (8 returned)
  - `"Opening links in a split tab" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "side-by-side" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Opening links in a split tab" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Opening links in a split tab" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"split tab" navigation OR "split-tabs" web explainer tutorial` — *Find blogs and guides explaining split tab navigation proposals and implementations.* (8 returned)
  - `github.com/mfreed7/split-tabs OR "window.open" "split tab"` — *Search for proposed API syntax and code examples for opening links side-by-side in a split tab.* (8 returned)
  - `"split tab" OR "split tabs" site:chromestatus.com OR site:github.com/whatwg/html` — *Track web standard proposals and browser vendor implementation status for split tab features.* (8 returned)
  - `"split tab" link OR navigation site:news.ycombinator.com OR site:reddit.com` — *Gather community feedback and discussions on split tab web navigation functionality.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 1 result(s) found — **1 verified relevant**

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136319775899648)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136319775899648)
- [Chromium Tracking Bug](https://crbug.com/570412924)
