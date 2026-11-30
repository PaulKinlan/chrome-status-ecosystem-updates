# Prerendering cross-origin iframes

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Prerenders cross-origin iframes with an opt-in response header.    Browsers will now prerender all cross-origin frames if the top-level frame's HTTP response includes the Supports-Loading-Mode: prerender-cross-origin-frames.

### Motivation

By default, navigational prerendering delays the loading of all cross-origin iframes until the referring page activates the prerendered page.  However, there are some cases where cross-origin iframes are particularly important to an application, such that delaying them negates many of the benefits of prerendering.

## Ecosystem Status

- **Momentum:** Moderate (+70 points since 2026-11-02; footprint 335 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Prerendering cross-origin iframes extends the Speculation Rules API by allowing top-level prerendered pages to explicitly opt in—via the HTTP 'Supports-Loading-Mode: prerender-cross-origin-frames' header—to load critical embedded frames prior to user activation. Enabled by default in Chrome 159, this mechanism solves performance bottlenecks for iframe-heavy application architectures like payment checkouts and embedded widgets without sacrificing default privacy protections against unrequested third-party tracking. However, broader cross-browser adoption remains limited, with non-Chromium engines taking a cautious approach to the larger speculation rules ecosystem.

### Recommendations
- Actionable Advice: Development teams operating embed-heavy applications should implement the HTTP 'Supports-Loading-Mode: prerender-cross-origin-frames' header on key prerender targets as a progressive enhancement. Because speculative prerendering is inherently non-breaking, non-supporting browsers will safely fallback to deferring cross-origin iframes until page activation.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Prerendering cross-origin iframes](https://github.com/WebKit/standards-positions/issues/636) [open]
- **Mozilla:** [Prerendering cross-origin iframes](https://github.com/mozilla/standards-positions/issues/1376) [open]
- **W3C TAG:** [Incubation: Prerendering cross-origin iframes](https://github.com/w3ctag/design-reviews/issues/1207) [closed]

## Web-features Group

*group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

- Share of tests passing in the web-features group `speculation-rules` on [wpt.fyi](https://wpt.fyi/results?q=feature:speculation-rules) (via webstatus.dev) — stable: Chrome 75.3% · Edge 92.9% · Firefox 0% · Safari 13.5%; experimental: Chrome 76.1% · Edge 94.8% · Firefox 34.9% · Safari 27.2%
- **Chrome usage:** 0.13% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/317))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/620)) · concerns: `complexity`

## 📰 Ecosystem Blogs & Articles

- [Supports-Loading-Mode - Expert Guide to HTTP headers](https://http.dev/supports-loading-mode) *(http.dev)*
  > By default, navigational prerendering defers loading cross-origin \`&lt;iframe&gt;\` elements until the user actually activates (navigates to) the prerendered page Alongside tokens like \`fenced-frame\` and \`credentialed-prerender\`, MDN outlines the \`prerender...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v147/prerendering-cross-origin-iframes) *(chrome-platform-showcase.com)*
  > While this default behavior saves network bandwidth and protects user privacy against unrequested third-party tracking, it poses a performance issue for pages relying heavily on critical third-party embeds (e.g., YouTube video players, Stripe payment...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a45fcf5.198129d7.1d0cd0.0014.GAE%40google.com) *(groups.google.com)*
  > \*\*Key Discussion:\*\* Technical guides illustrate how to test and debug cross-origin iframe prerendering using Chrome DevTools (under the \*\*Application &gt; Speculation Rules\*\* panel) \*\*Firefox & Safari:\*\* Currently marked as "No Signal" / Open standards ...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22:54:06 -0700 Contact emails \[e...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 23:04:56 -0700 Contact emails ...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Contact emails \[email&#160;protec...
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Prerendering cross-...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17240.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Yoichi Osato Wed, 19 Aug 2026 21:34:04 -0700 Update on...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17843.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Yoichi Osato Wed, 21 Oct 2026 18:53:10 -0700 &gt; This Intent mentions an OT; was t...
- [Intent to Experiment: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyGHPL8Z6IY) *(groups.google.com)*
  > Intent to Experiment: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Prerendering cros...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17949.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Yoichi Osato Thu, 05 Nov 2026 19:40:17 -0800 FYI: Due to some additional impleme...
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17867.html) *(mail-archive.com)*
  > Thanks, Alex On Wednesday, October ...n/prerendering.html &lt;https://wicg.github.io/nav-speculation/prerendering.html&gt; \*Summary\* &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;....
- [\[blink-dev\] Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17737.html) *(mail-archive.com)*
  > Explainer https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md Specification https://wicg.github.io/nav-speculation/prerendering.html Summary &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/st...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17858.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; Thanks, &gt;&gt; &gt;&gt; Alex &gt;&gt; &gt;&gt; ... &gt;&gt;&gt; https://wicg.github.io/nav-speculation/prerendering.html &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;Prerenders cross-origin iframes with an opt-in respo...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17819.html) *(mail-archive.com)*
  > Thanks, Alex On Wednesday, October ... \*Specification\* &gt; https://wicg.github.io/nav-speculation/prerendering.html &gt; &gt; \*Summary\* &gt; &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;....
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17871.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Thanks, &gt;&gt;&gt; &gt;&gt;&gt; Alex &gt;&gt;&gt; ... &gt;&gt;&gt;&gt; https://wicg.github.io/nav-speculation/prerendering.html &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &lt;strong&gt;Prerenders cross-origin i...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > By default (that is, without using that response header), &lt;strong&gt;when a page is prerendered, the browser delays loading its cross-origin iframes until the prerendered page is activated&lt;/strong&gt;. When cross-origin iframes are critical to your applica...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17879.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Other signals\*: &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*WebView application risks\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Does this intent deprecate or change behavior of existing APIs, such &gt;&gt;&gt;&gt; that it has poten...
- [Prerender pages in Chrome for instant page navigations  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/prerender-pages) *(developer.chrome.com · 2026-11-13T00:00:00)*
  > Supports-Loading-Mode: prerender-cross-origin-frames
- [Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg16921.html) *(mail-archive.com)*
  > On Thu, Jul 2, 2026 at 1:54 AM ... \*Specification\* &gt; https://wicg.github.io/nav-speculation/prerendering.html &gt; &gt; \*Summary\* &gt; &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;....
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM/m/q_EQ5ceXHgAJ) *(groups.google.com)*
  > &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;. Browsers will now prerender all cross-origin frames if the top-level frame&#x27;s HTTP response includes the Supports-Loading-Mode: prerender-cross-origin-frames.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22:54:06 -0700 Contact...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 23:04:56 -0700 Conta...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Contact emails \[email&#...
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Prerender...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17240.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Yoichi Osato Wed, 19 Aug 2026 21:34:04 -0700...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17843.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Yoichi Osato Wed, 21 Oct 2026 18:53:10 -0700 &gt; This Intent mentions an...
- [Intent to Experiment: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyGHPL8Z6IY) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Experiment: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Prerend...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17949.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Yoichi Osato Thu, 05 Nov 2026 19:40:17 -0800 FYI: Due to some addition...
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17867.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > Thanks, Alex On Wednesday, October ...n/prerendering.html &lt;https://wicg.github.io/nav-speculation/prerendering.html&gt; \*Summary\* &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;....
- [\[blink-dev\] Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17737.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > Explainer https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md Specification https://wicg.github.io/nav-speculation/prerendering.html Summary &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response ...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17858.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > &gt;&gt; &gt;&gt; Thanks, &gt;&gt; &gt;&gt; Alex &gt;&gt; &gt;&gt; ... &gt;&gt;&gt; https://wicg.github.io/nav-speculation/prerendering.html &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;Prerenders cross-origin iframes with an op...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17819.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > Thanks, Alex On Wednesday, October ... \*Specification\* &gt; https://wicg.github.io/nav-speculation/prerendering.html &gt; &gt; \*Summary\* &gt; &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;....
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17871.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Thanks, &gt;&gt;&gt; &gt;&gt;&gt; Alex &gt;&gt;&gt; ... &gt;&gt;&gt;&gt; https://wicg.github.io/nav-speculation/prerendering.html &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &lt;strong&gt;Prerenders cros...
- [Incubation: Prerendering cross-origin iframes · Issue #1207 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1207) *(github.com · 2026-03-23T06:12:18)* *(Cites: `https://wicg.github.io/nav-speculation/prerendering.html`)*
  > GitHub repo: https://&lt;strong&gt;wicg.github.io/nav-speculation/prerendering.html&lt;/strong&gt; · Primary contacts: Yoichi Osato (@yoichio), Google · Hiroki Nakagawa (@nhiroki), Google · Organization/project driving the design: Google · This work is...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Supports-Loading-Mode) *(developer.mozilla.org)*
- [Prerendering cross-origin iframes · Issue #636 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/636) *(github.com)*
- [Prerendering cross-origin iframes · Issue #1376 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1376) *(github.com)*
- [Incubation: Prerendering cross-origin iframes · Issue #1207 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1207) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/148.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/148.md) *(github.com)*
- [GitHub - victorhuangwq/prerender-test · GitHub](https://github.com/victorhuangwq/prerender-test) *(github.com)*
- [Prerendering cross-origin iframes · Issue #1474 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1474) *(github.com)*
- [Clarify opt-in requirement for nested same-origin iframes by yoichio · Pull Request #442 · WICG/nav-speculation · GitHub](https://github.com/WICG/nav-speculation/pull/442) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/5112398709129216" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/nav-speculation/prerendering.html" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Prerendering cross-origin iframes" API` — *Core feature API query* (8 returned)
  - `"Prerendering cross-origin iframes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"cross-origin" OR "opt-in" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Prerendering cross-origin iframes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Prerendering cross-origin iframes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Supports-Loading-Mode" "prerender-cross-origin-frames" tutorial OR guide` — *Finds practical tutorials and developer guides covering the Supports-Loading-Mode header for cross-origin iframe prerendering.* (8 returned)
  - `"Supports-Loading-Mode: prerender-cross-origin-frames" OR "prerender-cross-origin-frames"` — *Discovers exact header usage and Speculation Rules API syntax for enabling cross-origin iframe prerendering.* (8 returned)
  - `"prerender-cross-origin-frames" chromestatus OR "intent to ship" OR "WICG"` — *Searches for browser implementation updates, Intent to Ship discussions, and standards adoption status.* (8 returned)
  - `"prerendering cross-origin iframes" OR "prerender-cross-origin-frames" site:github.com OR site:news.ycombinator.com` — *Identifies developer discussions, spec issues, and community feedback regarding cross-origin iframe prerendering performance.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "speculation-rules", shared with 15 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "speculation-rules": Chrome 75.3% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5112398709129216)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5112398709129216)
- [Specification](https://wicg.github.io/nav-speculation/prerendering.html)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/440387014)
