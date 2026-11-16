# Pause media playback on not-visible iframes

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

Adds a "media-playback-while-not-visible" permission policy to allow embedders to pause audible media playback of embedded iframes which are currently hidden - i.e. "display" property set to "none"; "visibility" property set to "hidden"; or zero-area (width or height equal to 0). While hidden, attempts made by the embedded iframe to render audible media will be blocked. When the frame is shown again the prohibitions should be lifted. This should allow developers to build more user-friendly experiences and to also improve the performance by letting the browser handle the playback of content that is not visible to users.

### Motivation

Web applications that host embedded media content via iframes may wish to respond to application input by temporarily hiding the media content. These applications may not want to unload the entire iframe when it's not rendered since it could generate user-perceptible performance and experience issues when showing the media content again. At the same time, the user could have a negative experience if the media continues to play and emit audio when not rendered. This proposal aims to provide web applications with the ability to control embedded media content in such a way that guarantees their users have a good experience when the iframe's render status is changed.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-10-19; footprint 375 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`media-playback-while-not-visible\` Permission Policy, spearheaded by Microsoft Edge engineers in the WICG, enables embedder pages to automatically pause audible media playback in hidden iframes without destroying or unloading the underlying DOM element. Scheduled to ship by default in Chrome 155 following Origin Trials across M137–M145, the feature directly addresses phantom background audio from collapsed or hidden iframe overlays. Engine consensus is highly favorable, backed by a positive position from Mozilla Gecko and active standards reviews in WebKit.

### Recommendations
- Actionable Advice: Development teams should test the feature in Chromium using feature flags or Origin Trials, applying \`allow="media-playback-while-not-visible"\` to iframe elements hosting media players. Because permission policies degrade gracefully in non-supporting engines, teams can safely implement this attribute today as a progressive enhancement to prevent unexpected background audio.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "This is \`positive\`. As mentioned in a call to Gabriel, Gecko currently has complex logic to achieve this, for power efficiency reasons, and it would b..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** ["media-playback-while-not-visible" Permission Policy](https://github.com/WebKit/standards-positions/issues/409) [open]
- **Mozilla:** ["media-playback-while-not-visible" Permission Policy](https://github.com/mozilla/standards-positions/issues/1082) [closed]

## 📰 Ecosystem Blogs & Articles

- [microsoft.com](https://developer.microsoft.com/microsoft-edge/origin-trials/trials/4d251c7a-1324-4943-a9ba-7ad5526f16fd) *(developer.microsoft.com)*
  > \*\*Trigger Conditions:\*\* An iframe is considered hidden/not visible if its CSS \`display\` property is set to \`none\`, its \`visibility\` property is set to \`hidden\` or \`collapse\`, or its dimensions are set to zero area (\`width\` or \`height\` equal to 0) \*\*E...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/D0j1igiVHR8) *(groups.google.com)*
  > This permission policy delegates visibility-aware media control directly to the browser runtime Chrome’s developer documentation emphasizes that embedders no longer need to manage complex postMessage protocols or DOM element tearing down just to sile...
- [chrome.com](https://developer.chrome.com/blog/chrome-155-beta) *(developer.chrome.com)*
  > \*\*Chrome Platform Status & Chrome Release Notes:\*\* Featured in official Chromium release logs (aiming for shipping around Chrome 155, with origin trials in M137–M145) \| \*\*Chrome / Chrome Status\*\*
- [windowslatest.com](https://www.windowslatest.com/2025/06/04/microsoft-could-help-reduce-unexpected-audio-or-video-playback-in-chrome) *(windowslatest.com)*
  > \*\*Tech Media & Developer Blogs:\*\* Tech outlets (such as \*Windows Latest\*) and web dev blogs noted Microsoft's active contribution to Chromium to reduce phantom background audio on e-commerce, media, and SPA (Single Page Application) sites
- [\[blink-dev\] Intent to Prototype: Pause media playback on not-rendered iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg10759.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Pause media playback on not-rendered iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Pause media playback on not-rendered iframes 'Gabriel Brito' via blink-dev Thu, 27 Jun 2024 12:03:52 ...
- [\[blink-dev\] Intent to Experiment: Pause media playback on not-rendered iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg13456.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Pause media playback on not-rendered iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Pause media playback on not-rendered iframes Chromestatus Mon, 21 Apr 2025 13:59:05 -0700 Contact e...
- [\[blink-dev\] Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17375.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Pause media playback on not-visible iframes Chromestatus Fri, 04 Sep 2026 09:49:31 -0700 Contact emails \[email&#...
- [\[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17400.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Yoav Weiss (@Shopify) Wed, 09 Sep 2026 03:56:48 -0700 LGTM1 ...
- [Intent to Prototype: Pause media playback on not-rendered iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/D0j1igiVHR8/m/PmfLqigIAQAJ) *(groups.google.com · 2024-06-27T00:00:00)*
  > https://&lt;strong&gt;chromestatus.com/feature/5082950457884672&lt;/strong&gt;?gate=6024578269970432 · This intent message was generated by · Chrome Platform Status. Reply all · Reply to author · Forward · 0 new messages ·
- [\[blink-dev\] Intent to Prototype: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg11735.html) *(mail-archive.com)*
  > There are scenarios where the UA must be able to interrupt audio playback on its own: - Interrupt an AudioContext when another application requires exclusive access to audio hardware; - Audio Session API (https://w3c.github.io/audio-session/) - &lt;stro...
- [\[blink-dev\] Re: Intent to Experiment: Pause media playback on not-rendered iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg13477.html) *(mail-archive.com)*
  > On Tuesday, April 22, 2025 at 5:59:10 ...edia\_pausing.md Specification None Summary &lt;strong&gt;Adds a &quot;media-playback-while-not-rendered&quot; permission policy to allow embedder websites to pause media playback of embedded iframes which aren&#x27;...
- [Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17418.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Chris Harrelson Wed, 09 Sep 2026 08:57:35 -0700 LGTM...
- [Re: \[blink-dev\] Intent to Ship: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg13185.html) *(mail-archive.com)*
  > However, other Web APIs&#x27; &gt; specifications will depend on the &quot;interrupted&quot; state and can have web &gt; tests that expect the AudioContext to be interrupted in some situations: &gt; For example: - https://www.w3.org/TR/audio-session/...
- [\[blink-dev\] Intent to Ship: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg13167.html) *(mail-archive.com)*
  > However, other Web APIs&#x27; specifications will depend on the &quot;interrupted&quot; state and can have web tests that expect the AudioContext to be interrupted in some situations: For example: - https://www.w3.org/TR/audio-session/ - https://&lt;str...
- [Re: \[blink-dev\] Intent to Ship: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg13216.html) *(mail-archive.com)*
  > However, other Web APIs&#x27; &gt;&gt; specifications will depend on the &quot;interrupted&quot; state and can have web &gt;&gt; tests that expect the AudioContext to be interrupted in some situations: &gt;&gt; For example: - https://www.w3.org/TR/au...
- [Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17406.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Mike Taylor Wed, 09 Sep 2026 07:45:22 -0700 LGTM2 On...
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/155) *(chromestatus.com · 2026-10-06T00:00:00)*
  > &lt;strong&gt;Adds a &quot;media-playback-while-not-visible&quot; permission policy to allow embedders to pause audible media playback of embedded iframes which are currently hidden&lt;/strong&gt; - i.e. &quot;display&quot; property set to &quot;none&quot;; &quo...
- [Microsoft Edge 155 web platform release notes (Oct. 8, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/155) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > ... Text Modules ({ type: &quot;text&quot; }) in Import attributes, at MDN. &lt;strong&gt;The media-playback-while-not-visible permission policy allows you to pause any audible media playback of embedded iframes which are currently hidden&lt;/strong&gt;.
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > &lt;strong&gt;Adds a media-playback-while-not-visible permission policy to let embedders control whether embedded iframes which are currently hidden&lt;/strong&gt;. That includes iframes with the display property set to none, visibility property set to hidden, o...
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > &lt;strong&gt;Adds a media-playback-while-not-visible permission policy to let embedders control whether embedded iframes which are currently hidden&lt;/strong&gt;. That includes iframes with the display property set to none, visibility property set to hidden, o...
- [Chrome 155 Adds JPEG XL, Post-Quantum Crypto and Wallet IDs](https://www.digitbin.com/chrome-155-jpeg-xl-features) *(digitbin.com · 2026-10-04T09:38:44)*
  > Chrome 155 also adds a media-playback-while-not-visible permission policy.
- [Chrome 155 Release Date: What's New? — ShopperCove](https://www.shoppercove.com/blog/chrome-155-stable-jpeg-xl-css-changes-october-2026) *(shoppercove.com · 2026-10-23T10:24:38)*
  > A new media-playback-while-not-visible permission policy &lt;strong&gt;lets an embedding page control audible media in iframes that are hidden, meaning display: none, visibility: hidden, or zero width or height&lt;/strong&gt;.
- [Microsoft's feature will pause media playback when video is not loaded in Chrome, Edge](https://www.windowslatest.com/2024/07/19/microsofts-feature-will-pause-media-playback-when-video-is-not-loaded-in-chrome-edge) *(windowslatest.com)*
  > Microsoft&#039;s feature will pause media playback when video is not loaded in Chrome, Edge Facebook Mail RSS Twitter Youtube Windows 11 Windows 10 Windows 10 PC Apps & Games Privacy Policy Contact Us About us Select Theme: System Light Dim Dark Sear...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Pause media playback on not-rendered iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg10759.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5082950457884672`)*
  > \[blink-dev\] Intent to Prototype: Pause media playback on not-rendered iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Pause media playback on not-rendered iframes 'Gabriel Brito' via blink-dev Thu, 27 Jun 2024...
- [\[blink-dev\] Intent to Experiment: Pause media playback on not-rendered iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg13456.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5082950457884672`)*
  > \[blink-dev\] Intent to Experiment: Pause media playback on not-rendered iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Pause media playback on not-rendered iframes Chromestatus Mon, 21 Apr 2025 13:59:05 -0700...
- [\[blink-dev\] Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17375.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5082950457884672`)*
  > \[blink-dev\] Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Pause media playback on not-visible iframes Chromestatus Fri, 04 Sep 2026 09:49:31 -0700 Contact email...
- [\[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17400.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5082950457884672`)*
  > \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Yoav Weiss (@Shopify) Wed, 09 Sep 2026 03:56:48 -0...
- [Intent to Prototype: Pause media playback on not-rendered iframes](https://groups.google.com/a/chromium.org/g/blink-dev/c/D0j1igiVHR8/m/PmfLqigIAQAJ) *(groups.google.com · 2024-06-27T00:00:00)* *(Cites: `https://chromestatus.com/feature/5082950457884672`)*
  > https://&lt;strong&gt;chromestatus.com/feature/5082950457884672&lt;/strong&gt;?gate=6024578269970432 · This intent message was generated by · Chrome Platform Status. Reply all · Reply to author · Forward · 0 new messages ·
- [\[blink-dev\] Intent to Prototype: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg11735.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5082950457884672`)*
  > There are scenarios where the UA must be able to interrupt audio playback on its own: - Interrupt an AudioContext when another application requires exclusive access to audio hardware; - Audio Session API (https://w3c.github.io/audio-session...
- [\[blink-dev\] Re: Intent to Experiment: Pause media playback on not-rendered iframes](https://www.mail-archive.com/blink-dev@chromium.org/msg13477.html) *(mail-archive.com)* *(Cites: `https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/iframe_media_pausing.md`)*
  > On Tuesday, April 22, 2025 at 5:59:10 ...edia\_pausing.md Specification None Summary &lt;strong&gt;Adds a &quot;media-playback-while-not-rendered&quot; permission policy to allow embedder websites to pause media playback of embedded iframes which ...
- [Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17418.html) *(mail-archive.com)* *(Cites: `https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/iframe_media_pausing.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Chris Harrelson Wed, 09 Sep 2026 08:57:35 ...
- [Re: \[blink-dev\] Intent to Ship: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg13185.html) *(mail-archive.com)* *(Cites: `https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/iframe_media_pausing.md`)*
  > However, other Web APIs&#x27; &gt; specifications will depend on the &quot;interrupted&quot; state and can have web &gt; tests that expect the AudioContext to be interrupted in some situations: &gt; For example: - https://www.w3.org/TR/audi...
- [\[blink-dev\] Intent to Ship: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg13167.html) *(mail-archive.com)* *(Cites: `https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/iframe_media_pausing.md`)*
  > However, other Web APIs&#x27; specifications will depend on the &quot;interrupted&quot; state and can have web tests that expect the AudioContext to be interrupted in some situations: For example: - https://www.w3.org/TR/audio-session/ - ht...
- [Re: \[blink-dev\] Intent to Ship: AudioContext Interrupted State](https://www.mail-archive.com/blink-dev@chromium.org/msg13216.html) *(mail-archive.com)* *(Cites: `https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/iframe_media_pausing.md`)*
  > However, other Web APIs&#x27; &gt;&gt; specifications will depend on the &quot;interrupted&quot; state and can have web &gt;&gt; tests that expect the AudioContext to be interrupted in some situations: &gt;&gt; For example: - https://www.w3...
- [Pausing iframe media when not visible · Issue #1468 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1468) *(github.com · 2026-09-23T22:11:37)* *(Cites: `https://wicg.github.io/iframe-media-pausing`)*
  > Explainer: https://github.com/WICG/iframe-media-pausing/blob/main/explainer.md · https://&lt;strong&gt;wicg.github.io/iframe-media-pausing&lt;/strong&gt;/ web-platform-dx/web-features#4292 ·
- [Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes](http://www.mail-archive.com/blink-dev@chromium.org/msg17406.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/iframe-media-pausing`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Pause media playback on not-visible iframes Mike Taylor Wed, 09 Sep 2026 07:45:22 -070...

## 📚 Platform Documentation & Specifications

- ["media-playback-while-not-visible" Permission Policy · Issue #4292 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4292) *(github.com)*
- [media-playback-while-not-visible Permission Policy · Issue #1387 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1387) *(github.com)*
- [github.com](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/HOWTO.md) *(github.com)*
- ["media-playback-while-not-visible" Permission Policy · Issue #409 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/409) *(github.com)*
- [Pausing iframe media when not visible · Issue #1468 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1468) *(github.com)*
- [Allow embedders to dynamically mute iframe audio without pausing playback · Issue #2699 · WebAudio/web-audio-api · GitHub](https://github.com/WebAudio/web-audio-api/issues/2699) *(github.com)*
- [feat(features): register pending web-features entries with BCD keys and groups by rviscomi · Pull Request #1668 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/pull/1668) *(github.com)*
- [iframe-media-pausing/explainer.md at main · WICG/iframe-media-pausing · GitHub](https://github.com/WICG/iframe-media-pausing/blob/main/explainer.md) *(github.com)*
- [Proposal: pause iframe media when not rendered · Issue #10208 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/10208) *(github.com)*
- [Media Working Group TPAC meeting – 14 November 2025](https://www.w3.org/2025/11/14-mediawg-minutes.html) *(w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 12 planned queries — **27 verified relevant**
  - `"chromestatus.com/feature/5082950457884672" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/IframeMediaPause/iframe_media_pausing.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/iframe-media-pausing" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"Pause media playback on not-visible iframes" API` — *Core feature API query* (8 returned)
  - `"Pause media playback on not-visible iframes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"not-visible" OR "media-playback-while-not-visible" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Pause media playback on not-visible iframes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Pause media playback on not-visible iframes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"media-playback-while-not-visible" permission policy tutorial OR guide` — *Find developer guides and tutorials explaining how to use the media-playback-while-not-visible permission policy for hidden iframes.* (4 returned)
  - `"media-playback-while-not-visible" iframe allow attribute syntax` — *Discover practical HTML and HTTP header code examples demonstrating the media-playback-while-not-visible permission policy.* (8 returned)
  - `"media-playback-while-not-visible" OR "iframe media pausing" site:chromestatus.com OR "intent to"` — *Track browser implementation status, Intent to Ship discussions, and adoption roadmaps across Edge and Chrome.* (2 returned)
  - `"iframe-media-pausing" OR "media-playback-while-not-visible" site:github.com OR site:w3.org` — *Uncover specification discussions, GitHub issue feedback, and standards proposals for auto-pausing media in non-visible iframes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 7 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5082950457884672)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5082950457884672)
- [Specification](https://wicg.github.io/iframe-media-pausing)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/351354996)
