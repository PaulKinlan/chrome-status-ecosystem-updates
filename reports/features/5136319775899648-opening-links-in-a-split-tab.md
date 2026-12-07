# Opening links in a split tab

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 (first listed in Chrome 158) | **Category:** Origin trial

## Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

### Motivation

This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

## Ecosystem Status

- **Momentum:** High (+139 points since 2026-11-16; footprint 345 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The 'Opening links in a split tab' feature is currently undergoing an Origin Trial in Chrome 160, led by Google and Microsoft Edge engineers to give web authors native declarative and imperative controls for side-by-side tab navigation. Developer interest is high as split-tab productivity workflows have become standard across modern desktop browsers. However, official cross-engine standardization remains in early stages within WHATWG discussions.

### Recommendations
- Actionable Advice: Development teams should test side-by-side link capabilities in Chrome 160 origin trials or developer flags to explore split-view user experiences for research and dashboard workflows. All implementations should strictly employ progressive enhancement so that navigation falls back seamlessly to standard full-size tab target behaviors in un-supported browsers.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open]
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open]

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > As virtual split-screen (split-tab) functionality has become standard across major desktop browsers (including Chrome, Microsoft Edge, Firefox, Arc, and Vivaldi), users frequently view two pages side-by-side However, the Web Platform historically lac...
- [reddit.com](https://www.reddit.com/r/webdev/comments/1pq832l/split_view_is_so_good_for_webdev) *(reddit.com)*
  > As virtual split-screen (split-tab) functionality has become standard across major desktop browsers (including Chrome, Microsoft Edge, Firefox, Arc, and Vivaldi), users frequently view two pages side-by-side \*\*Productivity Gains\*\*: Developers and use...
- [Enhance multitasking extensions with the new Tabs Split View API  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/split-view-api-extensions) *(developer.chrome.com)*
  > \*\*Article\*\*: \*Enhance multitasking extensions with the new Tabs Split View API\* (Chrome for Developers / developer.chrome.com) Details Chrome’s rollout of native browser Split View (introduced starting in Chrome 145) and the subsequent WebExtension A...
- [januschka.com](https://www.januschka.com/chromium-split-view-links.html) *(januschka.com)*
  > \*\*Article\*\*: \*Ctrl+Alt+Click: Opening Links in Split View\* (by Helmut Januschka) Explores Chromium/Blink internals behind split view navigations
- [google.com](https://chromewebstore.google.com/detail/split-view-open-links-in/homfdecehccfkjlbjihjnpfbcjedmipo) *(chromewebstore.google.com)*
  > \*\*Productivity Gains\*\*: Developers and users strongly welcome native side-by-side link opening for research tools, reference documentation, search results browsing, and side-by-side dashboards
- [youtube.com](https://www.youtube.com/watch?v=SrKnHSj1bLs&vl=en) *(youtube.com)*
  > \*\*Productivity Gains\*\*: Developers and users strongly welcome native side-by-side link opening for research tools, reference documentation, search results browsing, and side-by-side dashboards
- [reddit.com](https://www.reddit.com/r/chrome/comments/1qndnld/open_link_in_split_view_option_is_sooooo_annoying) *(reddit.com)*
  > \*\*UX Concerns\*\*: Some community discussions center around context menu real-estate, accidental split-clicks, and ensuring browser vendor settings allow users to override or disable author-requested split tabs if desired
- [\[video\] Use Split View in Chrome - Google Chrome Community](https://support.google.com/chrome/community-video/406018757/use-split-view-in-chrome?hl=en) *(support.google.com)*
  > \*\*UX Concerns\*\*: Some community discussions center around context menu real-estate, accidental split-clicks, and ensuring browser vendor settings allow users to override or disable author-requested split tabs if desired
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experiment M160-...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromestatus tool ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestones are you ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at 8:27 AM Yo...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 16:36:44 -0800 On Tue, Nov 10, 2026 at 10:23 AM Y...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10, 2026 at ...
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)*
  > Relevant links: - https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/5136319775899648&lt;/strong&gt; - https://github.com/mfreed7/split-tabs Bug: 570412924 Change-Id: Ied5f1dd716eff9a1166b4520bdc3b767e30ac4e9 Reviewed-on…
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;protected\] \*E...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9, 2026 at 1...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 Contact emails \[email protected\] Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt;
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)*
  > Contact emails mas...@chromium.org Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，
- [Allow target navigation at split tab \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.html) *(microsoftedge.github.io)*
  > This proposal supports opening links in a split tab by: &lt;strong&gt;Adding a new value called split to the target attribute on the anchor element and the target parameter of the window.open API&lt;/strong&gt;.
- [Is there a JavaScript API to trigger the browser-native "Split Screen" feature - Stack Overflow](https://stackoverflow.com/questions/79925876/is-there-a-javascript-api-to-trigger-the-browser-native-split-screen-feature) *(stackoverflow.com)*
  > I want to programmatically trigger the browser-native &lt;strong&gt;split&lt;/strong&gt;-screen feature in modern browsers (Edge, Firefox, Chrome) from a web application.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experi...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromest...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestone...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at ...
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > &lt;strong&gt;https://chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 16:36:44 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 10:23:54 -0800 On Tue, Nov 10...
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Relevant links: - https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/&lt;strong&gt;feature/5136319775899648&lt;/strong&gt; - https://github.com/mfreed7/split-tabs Bug: 570412924 Change-Id: Ied5f1dd716eff9a1166b4520bdc3b767e30ac4e9 Reviewed-on…
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9,...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 Contact emails \[email protected\] Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt;
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Contact emails mas...@chromium.org Explainer &lt;strong&gt;https://github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，

## 📚 Platform Documentation & Specifications

- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*
- [Add split view support to \`window.open()\` and a \`windowfeatures\` attribute by mfreed7 · Pull Request #13245 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/13245) *(github.com)*
- [Incubation: extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1309 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1309) *(github.com)*
- [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally · Issue #1481 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1481) *(github.com)*
- [Proposal: Allow sites to target navigations at split tabs · Issue #9644 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/9644) *(github.com)*
- [Prototype window.open() split tab support by chromium-wpt-export-bot · Pull Request #63914 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63914) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 11 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5136319775899648" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/mfreed7/split-tabs" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"Opening links in a split tab" API` — *Core feature API query* (8 returned)
  - `"Opening links in a split tab" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "side-by-side" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Opening links in a split tab" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Opening links in a split tab" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"split tab" OR "split tabs" link target web developer guide tutorial` — *Find developer guides and blog posts explaining side-by-side split tab link opening.* (8 returned)
  - `"split-tabs" OR "split tab" "window.open" OR "target" API syntax code example` — *Locate WebIDL definitions, window.open syntax, and HTML target attribute code samples for split tabs.* (8 returned)
  - `"split tab" OR "split tabs" "Chromium" OR "Chromestatus" OR "Intent to" browser support` — *Identify browser vendor implementation status and ecosystem adoption for split tab features.* (8 returned)
  - `site:github.com "mfreed7/split-tabs" OR ("split tab" navigation WHATWG HTML issue)` — *Search for standards discussions, GitHub issue threads, and web standards community feedback on split tabs.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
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

- **Specification:** ○ Not available
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136319775899648)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136319775899648)
- [Chromium Tracking Bug](https://crbug.com/570412924)
