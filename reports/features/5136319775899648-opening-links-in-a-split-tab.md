# Opening links in a split tab

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 (first listed in Chrome 158) | **Category:** Origin trial

## Overview

Split screen scenarios are increasingly common. In addition to dual screen devices (i.e. physical split screen), many browsers have a split tab (i.e. virtual split screen) feature, where two tabs are tiled side-by-side within a single browser window. When using a split tab, there are multiple cases in which users want to open a link and view it side-by-side with the source page.  Today there is no way for a web author to request that a navigation open into a split tab. The existing navigation targets (\_blank, \_self, \_parent, \_top) cannot express this, and windowFeatures only offers popup, which opens a separate, detached browser window. Without popup, window.open() opens the content as a new full-size tab in the current window, which is the only other option available.  This feature provides methods (imperative and declarative) for web authors to request that a link open in a split tab, alongside the current page.

### Motivation

This is a purely missing feature from the Web. Browsers have the ability to display tabs side-by-side, but developers have no way to open tabs this way. No polyfill is possible.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 346 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The 'Opening links in a split tab' feature introduces imperative (\`window.open()\`) and declarative extensions allowing web pages to request side-by-side tab tiling within the browser window. Spearheaded by Chromium and Microsoft Edge contributors, the feature fills a long-standing web platform gap as desktop browsers increasingly offer native split-tab UI. Currently entering an Origin Trial in Chrome 160, the API provides standard navigation control while protecting user privacy by ensuring opened panes cannot observe split dimensions to prevent fingerprinting.

### Recommendations
- Actionable Advice: Web development teams building web applications with document previews, side-by-side comparison, or IDE layouts should test the API via the Chrome 160 Origin Trial or feature flags. Since unsupported browsers gracefully fall back to opening standard full tabs or popups, split-tab requests should be implemented purely as a progressive enhancement.
- In active Origin Trial in Chrome 160. Validate API ergonomics in staging/pilot environments before general availability.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "window/.open() や windowfeatures="split" （未定！）で、リンクを Split Tab で開けるようにする提案、地味に嬉しいやつだ〜。世は Split Tab。 Intent to Experiment:" (40 points, 1 comments).

## Standards Positions

- **WebKit:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/WebKit/standards-positions/issues/741) [open]
- **Mozilla:** [Extend window.open() to split tabs, and add declarative equivalents for window.open() generally](https://github.com/mozilla/standards-positions/issues/1481) [open]

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [window/.open() や windowfeatures="split" （未定！）で、リンクを Split Tab で開けるようにする提案、地味に嬉しいやつだ〜。世は Split Tab。 Intent to Experiment:](https://twitter.com/sakupi01/status/2125908984137961787) — *by @sakupi01, 40 likes/RTs, 1 replies*

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136319775899648?gate=5700436215595008) *(chromestatus.com)*
  > As native split-screen and tiled side-by-side tab features (virtual split screen) have become common in modern web browsers (Chrome, Edge, Arc, Vivaldi, Zen), web developers lacked a standardized way to programmatically request that a link open along...
- [chrome.com](https://developer.chrome.com/blog/split-view-api-extensions) *(developer.chrome.com)*
  > Developers looking to display side-by-side content were forced to use fragile workarounds like custom \`&lt;iframe&gt;\` embeddings, CSS split panes, or browser extension side panels \*\*"Enhance multitasking extensions with the new Tabs Split View API"\*\*
- [stackoverflow.com](https://stackoverflow.com/questions/79925876/is-there-a-javascript-api-to-trigger-the-browser-native-split-screen-feature) *(stackoverflow.com)*
  > Developers looking to display side-by-side content were forced to use fragile workarounds like custom \`&lt;iframe&gt;\` embeddings, CSS split panes, or browser extension side panels \*\*Key Takeaway:\*\* Spearheaded by Chromium engineers (including Mason Freed)...
- [januschka.com](https://www.januschka.com/chromium-split-view-links.html) *(januschka.com)*
  > \*\*"Ctrl+Alt+Click: Opening Links in Split View" by Helmut Januschka\*\* \*\*Key Takeaway:\*\* An engineering deep dive into how Chromium implemented native split navigation under the hood
- [substack.com](https://mikecaulfield.substack.com/p/using-open-link-in-right-view-in) *(mikecaulfield.substack.com)*
  > \*\*"Using 'Open Link in Right View' in Chrome" by Mike Caulfield\*\* \*\*Key Takeaway:\*\* An ecosystem reaction exploring the user experience philosophy of split-tab browsing
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromestatus tool ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experiment M160-...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;protected\] \*E...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;protected\] \*Exp...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestones are you ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at 8:27 AM Yo...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 16:36:44 -0800 On Tue, Nov 10, 2026 at 10:23 AM Y...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9, 2026 at 1...
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)*
  > Prototype window.open() split tab support Add &quot;split&quot;, &quot;splitposition&quot; and &quot;splitsize&quot; window features to window.open(), behind the WindowOpenSplitTab runtime enabled feature. See the explainer at https://&lt;strong&gt;github....
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)*
  > &gt; &gt; &gt;&gt; Would developers have a way to detect support (and fall back to other &gt;&gt; primitives/experiences when the split tab experience is not supported)? &gt;&gt; &gt; &gt; I talk a bit about feature detection in this section of the e...
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)*
  > Contact emails mas...@chromium.org Explainer https://&lt;strong&gt;github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，
- [Allow target navigation at split tab \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.html) *(microsoftedge.github.io)*
  > This proposal supports opening links in a split tab by: &lt;strong&gt;Adding a new value called \_split to the target attribute on the anchor element and the target parameter of the window&lt;/strong&gt;.open API.
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Intent to Experiment: Opening links in a split tab
- [Opened pane — Opening links in a split tab — Chrome 158](https://chrome-platform-showcase.com/v158/opening-links-in-a-split-tab/pane.html) *(chrome-platform-showcase.com)*
  > Opened pane — Opening links in a split tab — Chrome 158 v158 · dom · opened pane Opened pane This page was opened by one of the Opening links in a split tab demos. It reports back what script can actually observe about the container it landed in &mda...
- [Live preview through the handle — Opening links in a split tab — Chrome 158](https://chrome-platform-showcase.com/v158/opening-links-in-a-split-tab/live-preview-handle) *(chrome-platform-showcase.com)*
  > Live preview through the handle — Opening links in a split tab — Chrome 158 v158 · dom · composition Live preview through the handle The explainer keeps the opener relationship on purpose: a design or coding tool can put its editor in one half of a s...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 15:21:32 -0800 Ugh, sorry. The chromest...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17988.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Tue, 10 Nov 2026 08:29:29 -0800 LGTM to experi...
- [\[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17980.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Mon, 09 Nov 2026 14:47:22 -0800 \*Contact emails\* \[email&#160;pro...
- [\[blink-dev\] Intent to Prototype: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17654.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > \[blink-dev\] Intent to Prototype: Opening links in a split tab Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Opening links in a split tab Mason Freed Tue, 06 Oct 2026 09:37:05 -0700 \*Contact emails\* \[email&#160;prote...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:55:47 -0800 What milestone...
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > https://&lt;strong&gt;chromestatus.com/feature/5136319775899648&lt;/strong&gt; · https://github.com/mfreed7/split-tabs ·
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17990.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 09:50:54 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17994.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136319775899648`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Mason Freed Tue, 10 Nov 2026 16:36:44 -0800 On Tue, Nov 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17982.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab Yoav Weiss (@Shopify) Mon, 09 Nov 2026 14:56:28 -0800 On Mon, Nov 9,...
- [Tracking bug for split tabs feature \[570412924\] - Chromium](https://issues.chromium.org/issues/570412924) *(issues.chromium.org)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Prototype window.open() split tab support Add &quot;split&quot;, &quot;splitposition&quot; and &quot;splitsize&quot; window features to window.open(), behind the WindowOpenSplitTab runtime enabled feature. See the explainer at https://&lt;stro...
- [Re: \[blink-dev\] Intent to Experiment: Opening links in a split tab](http://www.mail-archive.com/blink-dev@chromium.org/msg17991.html) *(mail-archive.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > &gt; &gt; &gt;&gt; Would developers have a way to detect support (and fall back to other &gt;&gt; primitives/experiences when the split tab experience is not supported)? &gt;&gt; &gt; &gt; I talk a bit about feature detection in this sectio...
- [blink-dev - Google 群组](https://groups.google.com/a/chromium.org/g/blink-dev?hl=zh-cn) *(groups.google.com)* *(Cites: `https://github.com/mfreed7/split-tabs`)*
  > Contact emails mas...@chromium.org Explainer https://&lt;strong&gt;github.com/mfreed7/split-tabs&lt;/strong&gt; Specification No未读，

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WebKit/standards-positions/issues/741) *(github.com)*
- [Proposal: extend \`window.open()\` to split tabs, and add declarative equivalents for \`window.open()\` generally · Issue #13153 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13153) *(github.com)*
- [github.com](https://github.com/w3ctag/design-reviews/issues/1309) *(github.com)*
- [MSEdgeExplainers/SplitTab/NavigationInSplitTab/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md) *(github.com)*
- [Add the declarative windowfeatures attribute by chromium-wpt-export-bot · Pull Request #64271 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/64271) *(github.com)*
- [A mechanism that enables developers know that certain \`document.open\` capabilities will be allowed before triggering them · Issue #13349 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13349) *(github.com)*
- [Add split view support to \`window.open()\` and a \`windowfeatures\` attribute by mfreed7 · Pull Request #13245 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/13245) *(github.com)*
- [Proposal: Allow sites to target navigations at split tabs · Issue #9644 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/9644) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/5136319775899648" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/mfreed7/split-tabs" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"Opening links in a split tab" API` — *Core feature API query* (8 returned)
  - `"Opening links in a split tab" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "side-by-side" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Opening links in a split tab" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Opening links in a split tab" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"mfreed7/split-tabs" OR "Opening links in a split tab"` — *Locate official explainer documents and web developer blog posts explaining the split tab navigation proposal.* (8 returned)
  - `"split tab" "window.open" OR "target" HTML OR WebIDL` — *Find code examples and API syntax proposals for opening links side-by-side using declarative or imperative Web APIs.* (8 returned)
  - `"split tab" OR "split tabs" "intent to" OR chromestatus site:groups.google.com/a/chromium.org` — *Track Chromium intent-to-prototype or intent-to-ship threads regarding split tab navigation support.* (8 returned)
  - `"split tab" target site:github.com/whatwg OR site:github.com/w3c` — *Discover web standards organization discussions and standards body feedback on split tab proposals.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 2 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 3 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136319775899648)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136319775899648)
- [Chromium Tracking Bug](https://crbug.com/570412924)
