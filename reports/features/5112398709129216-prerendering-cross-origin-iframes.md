# Prerendering cross-origin iframes

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Prerenders cross-origin iframes with an opt-in response header.    Browsers will now prerender all cross-origin frames if the top-level frame's HTTP response includes the Supports-Loading-Mode: prerender-cross-origin-frames.

### Motivation

By default, navigational prerendering delays the loading of all cross-origin iframes until the referring page activates the prerendered page.  However, there are some cases where cross-origin iframes are particularly important to an application, such that delaying them negates many of the benefits of prerendering.

## Ecosystem Status

- **Momentum:** Moderate (+20 points since 2026-11-16; footprint 375 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Prerendering cross-origin iframes addresses a major limitation in speculative navigation by letting pages opt in—via the HTTP response header 'Supports-Loading-Mode: prerender-cross-origin-frames'—to loading vital cross-origin embeds during a prerender rather than delaying them until activation. The feature has shipped enabled by default in Chromium-based browsers like Chrome and Edge 159 following successful origin trials. However, cross-engine adoption remains unilateral, as neither WebKit nor Gecko has implemented or formally endorsed the mechanism.

### Recommendations
- Actionable Advice: Web teams running shell architectures or critical cross-origin embedded widgets can safely deploy the 'Supports-Loading-Mode: prerender-cross-origin-frames' HTTP header today as a non-breaking progressive enhancement for Chromium users. Non-supporting engines and older clients will simply ignore the header and defer iframe loading until activation without runtime errors.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (W3C TAG): Latest discussion from @yoichio: "Still in discussion, but we lean to allow the nesting with some restriction. Roughly: - Allow if the nested iframe's origin is same to parent frame - ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Prerendering cross-origin iframes](https://github.com/WebKit/standards-positions/issues/636) [open]
- **Mozilla:** [Prerendering cross-origin iframes](https://github.com/mozilla/standards-positions/issues/1376) [open]
- **W3C TAG:** [Incubation: Prerendering cross-origin iframes](https://github.com/w3ctag/design-reviews/issues/1207) [closed]

## Web-features Group

*group-level data: web-features [`speculation-rules`](https://webstatus.dev/features/speculation-rules), shared with 15 other ChromeStatus features*

- Share of tests passing in the web-features group `speculation-rules` on [wpt.fyi](https://wpt.fyi/results?q=feature:speculation-rules) (via webstatus.dev) — stable: Chrome 75.6% · Edge 93.6% · Firefox 0.2% · Safari 27.3%; experimental: Chrome 76.9% · Edge 94.2% · Firefox 34.9% · Safari 27.3%
- **Chrome usage:** 0.12% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/317))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/620)) · concerns: `complexity`

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/0jYzrf5N_H4/m/Qdj3Fy0RAgAJ) *(groups.google.com)*
  > Explains how to inspect and debug speculative iframe prerendering in the \*\*Chrome DevTools Application panel\*\* under \*Preloading &gt; Speculations\* \*\*Focus:\*\* Browser rollout milestones and origin trial outcomes
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/t8qFaLM4okQ/m/FT3Xy8klAAAJ) *(groups.google.com)*
  > \*\*Focus:\*\* Browser rollout milestones and origin trial outcomes Tested across Chrome desktop and Android releases via Origin Trials (milestones 147–152+) to gather real-world developer telemetry
- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Prerendering cross-...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Contact emails \[email&#160;protec...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22:54:06 -0700 Contact emails \[e...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 23:04:56 -0700 Contact emails ...
- [Intent to Experiment: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyGHPL8Z6IY) *(groups.google.com)*
  > Intent to Experiment: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Prerendering cros...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17819.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Alex Russell Wed, 21 Oct 2026 08:25:12 -0700 Do we have a sense for which sorts ...
- [\[blink-dev\] Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17737.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Prerendering cross-origin iframes Chromestatus Wed, 14 Oct 2026 23:30:31 -0700 Contact emails \[email&#160;protected\] Expla...
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17867.html) *(mail-archive.com)*
  > &lt;strong&gt;The entire speculative loading feature is a progressive&lt;/strong&gt; · enhancement, so in general risks are low in this area.
- [Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17240.html) *(mail-archive.com)*
  > Interoperability and Compatibility · The entire &lt;strong&gt;speculative&lt;/strong&gt; loading feature is a progressive enhancement, so
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17858.html) *(mail-archive.com)*
  > &lt;strong&gt;The entire speculative loading feature is a progressive enhancement, so&lt;/strong&gt; · in general risks are low in this area.
- [Google Chrome 159 for Developers: What Ships on 8 December \| Publisha](https://publisha.in/articles/google-chrome-159-developers-sanitizer-prerender-scroll-snap) *(publisha.in · 2026-12-08T11:08:00)*
  > &lt;strong&gt;Supports-Loading-Mode: prerender-cross-origin-frames&lt;/strong&gt; The header goes on the page being prerendered, not the page that triggers it and not…
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > …cross-origin iframes along with the page, &lt;strong&gt;use the following HTTP response header&lt;/strong&gt;: &lt;strong&gt;Supports-Loading-Mode: prerender-cross-origin-frames&lt;/strong&gt;
- [Microsoft Edge Origin Trials](https://developer.microsoft.com/en-us/microsoft-edge/origin-trials/trials/46c24517-496a-4a6b-a4d3-604b08620d43) *(developer.microsoft.com)*
  > &lt;strong&gt;Prerenders cross-origin iframes&lt;/strong&gt; with an opt-in response header. Browsers will now prerender all cross-origin frames if the top-level frame&#x27;s HTTP response includes the…
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17843.html) *(mail-archive.com)*
  > …from developers about the utility of x-origin iframe pre-rendering? Yes, one of our customers shows significant &lt;strong&gt;performance improvement(68%!)&lt;/strong&gt; on speculative loading with this feature.
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17879.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Feature is used by specific partner(s) to provide functionality within 12 months of launch in Chrome.
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17871.html) *(mail-archive.com)*
  > &lt;strong&gt;Browsers will now prerender all cross-origin frames if the top-level&lt;/strong&gt; · 12 months of launch in Chrome.
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17949.html) *(mail-archive.com)*
  > &lt;strong&gt;Prerenders cross-origin iframes with an opt-in response header&lt;/strong&gt;. Browsers will now prerender all cross-origin frames if the top-level
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com · 2026-12-08T00:00:00)*
  > Browsers will now prerender all cross-origin frames if the top-level frame&#x27;s HTTP response &lt;strong&gt;includes the Supports-Loading-Mode&lt;/strong&gt;…
- [Chrome 147  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/147) *(developer.chrome.com)*
  > Browsers now prerender all cross-origin frames if the top-level frame&#x27;s HTTP response includes &lt;strong&gt;Supports-Loading-Mode: prerender-cross-origin-frames&lt;/strong&gt;.
- [Prerender pages in Chrome for instant page navigations \| Web Platform \| Chrome for Developers](https://developer.chrome.com/docs/web-platform/prerender-pages) *(developer.chrome.com)*
  > Prerender pages in Chrome for instant page navigations \| Web Platform \| Chrome for Developers Skip to main content / English Deutsch Español – América Latina Français Indonesia Italiano Nederlands Polski Português – Brasil Tiếng Việt Türkçe Русский...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Prototype: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/KP1f2UTqCgM) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Prototype: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Prerender...
- [\[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg14520.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Prerendering cross-origin iframes Chromestatus Mon, 01 Sep 2025 21:21:22 -0700 Contact emails \[email&#...
- [\[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16919.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes Chromestatus Wed, 01 Jul 2026 22:54:06 -0700 Contact...
- [\[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg16200.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Prerendering cross-origin iframes 'Yoichi Osato' via blink-dev Thu, 26 Mar 2026 23:04:56 -0700 Conta...
- [Intent to Experiment: Prerendering cross-origin iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/CyGHPL8Z6IY) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Intent to Experiment: Prerendering cross-origin iframes Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: Prerend...
- [Prerendering cross-origin iframes · Issue #34 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/34) *(github.com · 2026-09-21T08:09:46)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > Prerendering cross-origin iframes · Issue #34 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your s...
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17819.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes Alex Russell Wed, 21 Oct 2026 08:25:12 -0700 Do we have a sense for wh...
- [\[blink-dev\] Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17737.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5112398709129216`)*
  > \[blink-dev\] Intent to Ship: Prerendering cross-origin iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Prerendering cross-origin iframes Chromestatus Wed, 14 Oct 2026 23:30:31 -0700 Contact emails \[email&#160;protec...
- [Re: \[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17867.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > &lt;strong&gt;The entire speculative loading feature is a progressive&lt;/strong&gt; · enhancement, so in general risks are low in this area.
- [Re: \[blink-dev\] Intent to Extend Experiment: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17240.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > Interoperability and Compatibility · The entire &lt;strong&gt;speculative&lt;/strong&gt; loading feature is a progressive enhancement, so
- [\[blink-dev\] Re: Intent to Ship: Prerendering cross-origin iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17858.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md`)*
  > &lt;strong&gt;The entire speculative loading feature is a progressive enhancement, so&lt;/strong&gt; · in general risks are low in this area.

## 📚 Platform Documentation & Specifications

- [w3.org](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1207) *(tag-github-bot.w3.org)*
- [Prerendering cross-origin iframes · Issue #34 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/34) *(github.com)*
- [GitHub - WICG/nav-speculation: Proposal to enable privacy-enhanced preloading · GitHub](https://github.com/WICG/nav-speculation) *(github.com)*
- [GitHub - victorhuangwq/prerender-test · GitHub](https://github.com/victorhuangwq/prerender-test) *(github.com)*
- [Prerendering cross-origin iframes · Issue #636 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/636) *(github.com)*
- [Incubation: Prerendering cross-origin iframes · Issue #1207 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1207) *(github.com)*
- [Clarify opt-in requirement for nested same-origin iframes by yoichio · Pull Request #442 · WICG/nav-speculation · GitHub](https://github.com/WICG/nav-speculation/pull/442) *(github.com)*
- [Prerendering cross-origin iframes · Issue #1376 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1376) *(github.com)*
- [Prerendering cross-origin iframes · Issue #1474 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1474) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/148.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/148.md) *(github.com)*
- [Supports-Loading-Mode header - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Supports-Loading-Mode) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 12 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/5112398709129216" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/nav-speculation/blob/main/prerendering-cross-origin-iframes.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/nav-speculation/prerendering.html" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Prerendering cross-origin iframes" API` — *Core feature API query* (8 returned)
  - `"Prerendering cross-origin iframes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"cross-origin" OR "opt-in" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Prerendering cross-origin iframes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Prerendering cross-origin iframes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"prerender-cross-origin-frames" OR "Supports-Loading-Mode" blog OR tutorial OR guide` — *Find blog posts and practical guides explaining how to enable cross-origin iframe prerendering using HTTP headers.* (8 returned)
  - `"Supports-Loading-Mode: prerender-cross-origin-frames" OR "prerender-cross-origin-frames" speculation rules` — *Discover code snippets, HTTP header implementations, and Speculation Rules API syntax for prerendering cross-origin frames.* (8 returned)
  - `"prerender-cross-origin-frames" OR "Prerendering cross-origin iframes" site:chromestatus.com OR site:developer.chrome.com` — *Search for official browser support updates, Chrome platform status entries, and developer documentation.* (8 returned)
  - `"prerender-cross-origin-frames" OR "prerendering cross-origin iframes" site:github.com OR "intent to ship"` — *Locate developer discussions, Intent to Ship threads, and GitHub specification issues regarding cross-origin iframe prerendering.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "speculation-rules", shared with 15 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "speculation-rules": Chrome 75.6% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5112398709129216)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5112398709129216)
- [Specification](https://wicg.github.io/nav-speculation/prerendering.html)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/440387014)
