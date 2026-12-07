# Web haptics JavaScript API

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** In developer trial (Behind a flag)

## Overview

Provides a JavaScript API for triggering semantic haptic feedback, such as hints, ticks, alignment confirmations, and boundary signals. User agents translate these semantic effects into platform-appropriate haptic feedback based on the available hardware and operating system.

### Motivation

Web developers currently have limited options for providing tactile feedback. The existing \`navigator.vibrate()\` API is primarily designed around mobile devices and requires developers to specify low-level vibration patterns. This does not map well to platforms that expose higher-level semantic haptic effects or different types of haptic hardware.  A semantic API allows developers to express the intent of the feedback rather than its physical vibration pattern, giving user agents flexibility to select an appropriate effect for the underlying platform and hardware.

## Ecosystem Status

- **Momentum:** Moderate (+70 points since 2026-11-09; footprint 200 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Web Haptics JavaScript API (featuring methods like navigator.playHaptics()) is currently available for developer trial behind experimental flags starting in Chrome and Edge 156, championed by Microsoft and Google within the WICG. The API replaces raw, pattern-based vibration calls with high-level semantic intents—such as ticks, boundary signals, and alignment snaps—that map directly to native operating system haptic hardware. Engine consensus is currently limited to Chromium, as neither WebKit nor Gecko has committed to implementation signals.

### Recommendations
- Actionable Advice: Web developers should treat Web Haptics strictly as an optional progressive enhancement for enhancing interaction delight rather than for essential UI state. Teams can experiment with navigator.playHaptics() in Chrome or Edge Canary behind runtime flags, while ensuring fallbacks exist for browsers and devices that lack modern haptic hardware.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [techvogue.blog](https://techvogue.blog/blog/how-wicg-web-haptics-api-brings) *(techvogue.blog)*
  > \*\*Chromium Issue #531787872 & Design Docs:\*\* Chromium implementation entries show early experimental code landing in Blink/Edge Discusses the real-world developer interest behind the spec, highlighting backing from desktop web applications like \*\*Sla...
- [\[blink-dev\] Intent to Prototype: Web Haptics API](http://www.mail-archive.com/blink-dev@chromium.org/msg16948.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Web Haptics API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Haptics API 'Alexander Kyereboah' via blink-dev Wed, 08 Jul 2026 11:41:59 -0700 \*Contact emails\* \[email&#160;protected\] , \[ema...
- [Web Haptics API \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/Haptics/explainer.html) *(microsoftedge.github.io)*
  > Web Haptics API \| MSEdgeExplainers MSEdgeExplainers Web Haptics API Authors: Nesh Gandhe , Kevin Babbitt , Limin Zhu Status of this Document This document is a starting point for engaging the community and standards bodies in developing collaborative...
- [A HapticsDevice API for the Web](https://raw.githubusercontent.com/MicrosoftEdge/MSEdgeExplainers/main/HapticsDevice/explainer.md) *(raw.githubusercontent.com)*
  > # A HapticsDevice API for the Web Consider all sections required unless otherwise noted. Authors: \[Scott Low\](https://github.com/scottlow), \[Steve Becker\](https://github.com/SteveBeckerMSFT), \[Mario Bianucci\](https://github.com/mabian-ms), \[Ben Mathw...
- [Web Haptics APIを語りたい - Speaker Deck](https://speakerdeck.com/ryokatsuse/web-haptics-api-o-kataritai) *(speakerdeck.com · 2026-09-16T00:00:00)*
  > Web Haptics APIを語りたい by ryokatsuse - Speaker Deck Speaker Deck Sign up for free Menu Search Web Haptics APIを語りたい Search ryokatsuse September 16, 2026 340 0 Share Embed '&gt;Copy iframe code Copy JS code Copy link Start on current slide Web Haptics APIを語...
- [The Missing Sense: Why Your Design System Can't Feel Anything](https://kevincoyle.co.uk/blog/haptics-design-systems) *(kevincoyle.co.uk · 2026-03-03T00:00:00)*
  > Semantic Token: haptic-success; Web (Vibration API): &lt;strong&gt;\[50, 50, 50\]&lt;/strong&gt;; iOS (UIKit): .success; Android: CONFIRM
- [lochie/web-haptics \| DeepWiki](https://deepwiki.com/lochie/web-haptics) *(deepwiki.com · 2026-03-02T18:43:33)*
  > Live demo — mobile users can trigger each &lt;strong&gt;haptic&lt;/strong&gt; preset and feel the effect directly on their device · Documentation — desktop users see…
- [Feel the Web — Haptics API](https://liminzhu.github.io/BlinkOn21HapticsTalk) *(liminzhu.github.io)*
  > Extending navigator.vibrate() — &lt;strong&gt;bolting semantic effects&lt;/strong&gt; onto a pattern-based API is awkward; feature detection breaks; carries abuse stigma
- [Web Haptic Feedback: Why It Refuses to Be More Tactile](https://swmansion.com/blog/haptic-feedback-on-the-web-why-the-web-deliberately-refuses-to-be-as-tactile-as-native-apps) *(swmansion.com)*
  > Web Haptic Feedback: Why It Refuses to Be More Tactile Mobile app development Haptic Feedback on the Web: Why the Web Deliberately Refuses to Be as Tactile as Native Apps? Katarzyna Smoleń • Aug 18, 2026 • 10 min read In this article Share this artic...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Web Haptics API](http://www.mail-archive.com/blink-dev@chromium.org/msg16948.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5167864517623808`)*
  > \[blink-dev\] Intent to Prototype: Web Haptics API Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Web Haptics API 'Alexander Kyereboah' via blink-dev Wed, 08 Jul 2026 11:41:59 -0700 \*Contact emails\* \[email&#160;protect...
- [Web Haptics API \| MSEdgeExplainers](https://microsoftedge.github.io/MSEdgeExplainers/Haptics/explainer.html) *(microsoftedge.github.io)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Web Haptics API \| MSEdgeExplainers MSEdgeExplainers Web Haptics API Authors: Nesh Gandhe , Kevin Babbitt , Limin Zhu Status of this Document This document is a starting point for engaging the community and standards bodies in developing col...
- [New incubation: Web Haptics API from Limin Zhu (Edge) on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0009.html) *(lists.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Hi everyone, Per disucssion in Web Haptics API � Issue #262 � WICG/proposals&lt;https://&lt;strong&gt;github&lt;/strong&gt;.com/WICG/proposals/issues/262&gt;, we adopted &lt;strong&gt;WICG/web-haptics&lt;/strong&gt;: Web Haptics…
- [design-reviews#1284: Incubation: Web Haptics API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1284) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Where and by whom is the work is being done? &lt;strong&gt;GitHub repo: https://github.com/WICG/web-haptics&lt;/strong&gt;/ · Standards group(s) that you expect ... ready: WICG for the imperative API, CSSWG for the…
- [Re: New incubation: Web Haptics API from Marcos Caceres on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0010.html) *(lists.w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > The CSS WG resolved to accept &lt;strong&gt;haptics&lt;/strong&gt; as a work item at their spring F2F \[1\], noting the proposal needs reworking based on their discussion.
- [A HapticsDevice API for the Web](https://raw.githubusercontent.com/MicrosoftEdge/MSEdgeExplainers/main/HapticsDevice/explainer.md) *(raw.githubusercontent.com)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > # A HapticsDevice API for the Web Consider all sections required unless otherwise noted. Authors: \[Scott Low\](https://github.com/scottlow), \[Steve Becker\](https://github.com/SteveBeckerMSFT), \[Mario Bianucci\](https://github.com/mabian-ms), ...
- [Web Haptics APIを語りたい - Speaker Deck](https://speakerdeck.com/ryokatsuse/web-haptics-api-o-kataritai) *(speakerdeck.com · 2026-09-16T00:00:00)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > Web Haptics APIを語りたい by ryokatsuse - Speaker Deck Speaker Deck Sign up for free Menu Search Web Haptics APIを語りたい Search ryokatsuse September 16, 2026 340 0 Share Embed '&gt;Copy iframe code Copy JS code Copy link Start on current slide Web Hap...
- [Cascading Style Sheets (CSS) Working Group Teleconference – 29 October 2026](https://www.w3.org/2026/10/29-css-minutes.html) *(w3.org)* *(Cites: `https://github.com/WICG/web-haptics`)*
  > \[shows comparison table\] &lt;kyerebo&gt; &lt;strong&gt;https:// github.com/ WICG/ web-haptics&lt;/strong&gt;/ tree/ liminzhu-option-b-fragment#proposed-approach ·

## 📚 Platform Documentation & Specifications

- [New incubation: Web Haptics API from Limin Zhu (Edge) on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0009.html) *(lists.w3.org)*
- [design-reviews#1284: Incubation: Web Haptics API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1284) *(tag-github-bot.w3.org)*
- [Re: New incubation: Web Haptics API from Marcos Caceres on 2026-04-28 (public-new-work@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-new-work/2026Apr/0010.html) *(lists.w3.org)*
- [Cascading Style Sheets (CSS) Working Group Teleconference – 29 October 2026](https://www.w3.org/2026/10/29-css-minutes.html) *(w3.org)*
- [Add W3C security and privacy questionnaire by kyerebo · Pull Request #4 · WICG/web-haptics · GitHub](https://github.com/WICG/web-haptics/pull/4) *(github.com)*
- [MSEdgeExplainers/Haptics/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/Haptics/explainer.md) *(github.com)*
- [GitHub - kyerebo/web-haptics: Web Haptics API · GitHub](https://github.com/kyerebo/web-haptics) *(github.com)*
- [Web Haptics API · Issue #262 · WICG/proposals · GitHub](https://github.com/WICG/proposals/issues/262) *(github.com)*
- [Web Haptics API · Issue #747 · WebKit/standards-positions](https://github.com/WebKit/standards-positions/issues/747) *(github.com)*
- [web-haptics/HOWTO.md at main · WICG/web-haptics · GitHub](https://github.com/WICG/web-haptics/blob/main/HOWTO.md) *(github.com)*
- [\[Haptics\] Feedback for Web Haptics API · Issue #1241 · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/issues/1241) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 11 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5167864517623808" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"github.com/WICG/web-haptics" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"Web haptics JavaScript API" API` — *Core feature API query* (2 returned)
  - `"Web haptics JavaScript API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.vibrate()" OR "vibrate()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Web haptics JavaScript API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Web haptics JavaScript API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"web haptics" OR "semantic haptics" API tutorial OR guide` — *Find practical tutorials and developer guides covering the new Web Haptics API.* (8 returned)
  - `"WICG/web-haptics" OR "navigator.haptics" WebIDL OR code` — *Locate code examples, WebIDL interface definitions, and syntax details for semantic haptics.* (8 returned)
  - `"web haptics" "intent to" OR "Chromium" OR "WebKit"` — *Check browser vendor adoption, implementation status, and standards position for Web Haptics.* (8 returned)
  - `"navigator.vibrate" "web haptics" OR "semantic haptics"` — *Discover community sentiment and comparisons between legacy vibration APIs and semantic haptics.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **1 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 6 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5167864517623808)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5167864517623808)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/531787872)
