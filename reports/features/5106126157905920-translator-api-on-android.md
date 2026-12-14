# Translator API on Android

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

Exposes the Translator JavaScript Web API on Chrome for Android (including Chrome Custom Tabs). Web applications can translate text locally using on-device models without sending page text to cloud endpoints. The \[TranslatorAPIAllowed\](https://chromeenterprise.google/policies/translator-api-allowed/) enterprise policy is supported on Android to disable the API and prevent model downloads.

### Motivation

Lets mobile web apps translate text locally with low latency and offline support, pairing with the Language Detector API shipped on Chrome for Android in M157.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 405 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Translator API on Android brings client-side, on-device translation to mobile Chromium browsers starting in Chrome 161, building on desktop support and pairing with the mobile Language Detector API. While developers welcome zero-latency, privacy-preserving translation for ephemeral text like chat without cloud API costs, the standard remains effectively Chromium-only. Cross-engine consensus is split, as Mozilla has adopted a negative posture and WebKit has not committed to implementation.

### Recommendations
- Actionable Advice: Implement the API strictly as a progressive enhancement by checking for \`'Translator' in self\` and monitoring readiness using \`Translator.availability()\`. Because mobile availability excludes Firefox, Safari, and Android WebView, teams must preserve robust cloud-based translation fallbacks and handle download states gracefully.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open]
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed]

## Web-features Group

*group-level data: web-features [`translator`](https://webstatus.dev/features/translator)*

- Share of tests passing in the web-features group `translator` on [wpt.fyi](https://wpt.fyi/results?q=feature:translator) (via webstatus.dev) — stable: Chrome 66.7% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 66.7% · Edge 100% · Firefox 0% · Safari 0%
- **Chrome usage:** 0.000003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/426))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0/m/9E0mExkDCgAJ) *(groups.google.com)*
  > It allows web applications to run client-side text translation using lightweight, on-device neural language models without relaying page content to external cloud endpoints Additionally, Android WebView and Android Automotive are explicitly unsupport...
- [TranslatorAPIAllowed: Allow Translator API \| Chrome Enterprise](https://chromeenterprise.google/policies/translator-api-allowed) *(chromeenterprise.google)*
  > To safeguard enterprise environments and managed devices, the \[\`TranslatorAPIAllowed\`\](https://chromeenterprise.google/policies/translator-api-allowed/) enterprise policy disables the API and prevents background language-pack downloads
- [Translator  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/translator) *(developer.chrome.com)*
  > Explains the top-level API interface (\`self.Translator\`) and the migration away from the deprecated \`window.ai.translator\` namespace
- [Client-side translation with AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/translate-on-device) *(developer.chrome.com)*
  > Outlines primary user experiences, such as bidirectional live customer support chat, where text is translated locally before ever leaving the user’s device
- [freecodecamp.org](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > Tracks specification and browser compatibility tables, noting desktop Chrome/Edge support alongside \*\*Chrome for Android (Chrome 161+)\*\* \*\*Source:\*\* \*freeCodeCamp\*
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com)*
  > \*\*Privacy and Cost Benefits:\*\* The web community on forums like Hacker News and tech blogs has praised the shift toward on-device inference \*\*Storage and Memory Footprint Concerns:\*\* A recurring theme in community discussions is device resource consu...
- [medium.com](https://medium.com/tech-pulse-by-collatzinc/chromes-on-device-translator-api-the-dawn-of-truly-intelligent-browsers-5d9a3ad0cc95) *(medium.com)*
  > \*\*Privacy and Cost Benefits:\*\* The web community on forums like Hacker News and tech blogs has praised the shift toward on-device inference \*\*Storage and Memory Footprint Concerns:\*\* A recurring theme in community discussions is device resource consu...
- [Web-Facing Change PSA: Translator API on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0) *(groups.google.com)*
  > Web-Facing Change PSA: Translator API on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: Translator API on Andro...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Wed, 29 Jul 2026 14:1...
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu, 20 Aug 2...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21 Aug 2026 ...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)*
  > Translator API, and work is in progress to bring the Translator API to Android as well &lt;strong&gt;(https://chromestatus.com/feature/5106126157905920)&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Mon, ...
- [\[blink-dev\] Web-Facing Change PSA: Translator API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg18131.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Translator API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Translator API on Android 'Jaewon Lee' via blink-dev Tue, 08 Dec 2026 14:12:04 -0800 \*Contact emails\* \[email&#160;pr...
- [Intent to Ship: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/eCE8jIW2auo/m/3vMI6eQqBAAJ) *(groups.google.com)*
  > Intent to Ship: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Translator API 4,894 views Skip to first unread ...
- [Intent to Extend Experiment: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/5DikAhbCv7M/m/BdQVdE6cAwAJ) *(groups.google.com)*
  > Intent to Extend Experiment: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Translator API 969 vie...
- [\[blink-dev\] Intent to Extend Experiment: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13392.html) *(mail-archive.com)*
  > - Outreach for feedback from the spec community: we&#x27;ve discussed this &lt;strong&gt;API&lt;/strong&gt; a few times at Web ML Community Group meetings. Additionally, feedback from the internationalization spec…
- [\[blink-dev\] Intent to Ship: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13837.html) *(mail-archive.com)*
  > Browsers are increasingly offering language &lt;strong&gt;translation&lt;/strong&gt; to their users. Others, like translation quality, may end up as quality-of-implementation issues, similar to other machine…
- [\[blink-dev\] Re: Intent to Extend Experiment: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13416.html) *(mail-archive.com)*
  > A JavaScript &lt;strong&gt;API&lt;/strong&gt; to provide language &lt;strong&gt;translation&lt;/strong&gt; capabilities to web pages. For the 137-138 extension request, we plan a couple more, namely restricting from cross-origin iframes (but…
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_au/resources/release-notes) *(chromeenterprise.google · 2026-11-18T00:00:00)*
  > …(including Chrome Custom Tabs). &lt;strong&gt;Web applications can translate text locally using on-device models&lt;/strong&gt; without sending page text to cloud…
- [Get started with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/get-started) *(developer.chrome.com · 2026-12-02T00:00:00)*
  > The &lt;strong&gt;Translator API&lt;/strong&gt; works in Chrome on desktop (from Chrome 138) and in &lt;strong&gt;Chrome for Android&lt;/strong&gt; (including Chrome Custom Tabs) on supported…
- [Chrome's Translator API: Add Free, Private Translation to Your Extension \| ExtensionBooster](https://extensionbooster.net/blog/chrome-translator-api-guide-extension-developers) *(extensionbooster.net · 2026-04-08T00:00:00)*
  > Shipping in &lt;strong&gt;Chrome&lt;/strong&gt; 138, this built-in, on-device AI &lt;strong&gt;translation&lt;/strong&gt; engine powered by Gemini Nano lets you add translation to any extension -…
- [Translate text with the Translator API - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/translator-api) *(learn.microsoft.com)*
  > &lt;strong&gt;Translate&lt;/strong&gt; text between different languages by using an expert model that&#x27;s built into Microsoft Edge, from JavaScript code in your website &lt;strong&gt;or&lt;/strong&gt; browser…
- [Using Chrome AI for Translation](https://www.raymondcamden.com/2024/10/29/using-chrome-ai-for-translation) *(raymondcamden.com)*
  > Making use of on-board Chrome &lt;strong&gt;AI&lt;/strong&gt; features for &lt;strong&gt;translation&lt;/strong&gt;. If translation is ready, you get readily, otherwise, after-download.
- [Local browser translation - Empty Space](https://siliconheaven.info/local-browser-translation) *(siliconheaven.info · 2024-12-19T04:39:49)*
  > Google &lt;strong&gt;AI&lt;/strong&gt; capabilities are working to be embedded in your local browser soonish and if you look into the preview builds you can see the…
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes) *(chromeenterprise.google · 2026-12-09T07:03:25)*
  > &lt;strong&gt;The TranslatorAPIAllowed enterprise policy is supported on Android&lt;/strong&gt; to disable the API and prevent model downloads.
- [Chrome 161 Release Notes - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/release-notes/161) *(img536-dot-cr-status.appspot.com)*
  > Exposes the Translator JavaScript Web &lt;strong&gt;API on Chrome for Android&lt;/strong&gt; (including &lt;strong&gt;Chrome Custom Tabs&lt;/strong&gt;).
- [Intent to Ship: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/eCE8jIW2auo/m/mbz4xL7CAgAJ) *(groups.google.com · 2025-06-02T00:00:00)*
  > dom...@&lt;strong&gt;chromium&lt;/strong&gt;.org, kenji...@chromium.org, ay...@chromium.org, mem...@chromium.org, chris...@chromium.org ·…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Web-Facing Change PSA: Translator API on Android](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Web-Facing Change PSA: Translator API on Android Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: Translator AP...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Wed, 29 Jul...
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Translator API, and work is in progress to bring the Translator API to Android as well &lt;strong&gt;(https://chromestatus.com/feature/5106126157905920)&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink...
- [\[blink-dev\] Web-Facing Change PSA: Translator API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg18131.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5106126157905920`)*
  > \[blink-dev\] Web-Facing Change PSA: Translator API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Translator API on Android 'Jaewon Lee' via blink-dev Tue, 08 Dec 2026 14:12:04 -0800 \*Contact emails\* \[ema...
- [Intent to Ship: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/eCE8jIW2auo/m/3vMI6eQqBAAJ) *(groups.google.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > Intent to Ship: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Translator API 4,894 views Skip to fir...
- [Intent to Extend Experiment: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/5DikAhbCv7M/m/BdQVdE6cAwAJ) *(groups.google.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > Intent to Extend Experiment: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Translator A...
- [\[blink-dev\] Intent to Extend Experiment: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13392.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > - Outreach for feedback from the spec community: we&#x27;ve discussed this &lt;strong&gt;API&lt;/strong&gt; a few times at Web ML Community Group meetings. Additionally, feedback from the internationalization spec…
- [2026 \| Activity \| Web Machine Learning \| Community Groups \| Discover W3C groups \| W3C](https://www.w3.org/groups/cg/webmachinelearning/activity/2026) *(w3.org)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > 16 February 2026 Return all supported language pairs &lt;strong&gt;webmachinelearning/translation-api#68&lt;/strong&gt; (1 comment by @byJim) · 1 pull request closed.
- [\[blink-dev\] Intent to Ship: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13837.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > Browsers are increasingly offering language &lt;strong&gt;translation&lt;/strong&gt; to their users. Others, like translation quality, may end up as quality-of-implementation issues, similar to other machine…
- [\[blink-dev\] Re: Intent to Extend Experiment: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13416.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > A JavaScript &lt;strong&gt;API&lt;/strong&gt; to provide language &lt;strong&gt;translation&lt;/strong&gt; capabilities to web pages. For the 137-138 extension request, we plan a couple more, namely restricting from cross-origin iframes (but…
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api/#translator-api`)*
  > The &lt;strong&gt;translator&lt;/strong&gt; and language detector APIs expose the ability to translate text between human languages, and detect the language of such text.
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api/#translator-api`)*
  > A proposal for &lt;strong&gt;translator&lt;/strong&gt; and language detector APIs - michaelwasserman/translation-api

## 📚 Platform Documentation & Specifications

- [2026 \| Activity \| Web Machine Learning \| Community Groups \| Discover W3C groups \| W3C](https://www.w3.org/groups/cg/webmachinelearning/activity/2026) *(w3.org)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [Translator - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator) *(developer.mozilla.org)*
- [Using the Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs/Using) *(developer.mozilla.org)*
- [Translator: create() static method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator/create_static) *(developer.mozilla.org)*
- [Translator: destroy() method](https://developer.mozilla.org/en-US/docs/Web/API/Translator/destroy) *(developer.mozilla.org)*
- [Translator: translate() method](https://developer.mozilla.org/en-US/docs/Web/API/Translator/translate) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 71 result(s) found across 12 planned queries — **31 verified relevant**
  - `"chromestatus.com/feature/5106126157905920" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/webmachinelearning/translation-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/translation-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Translator API on Android" API` — *Core feature API query* (3 returned)
  - `"Translator API on Android" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromeenterprise.google" OR "on-device" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Translator API on Android" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Translator API on Android" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"Translator API" (Android OR "Chrome for Android") (tutorial OR "getting started" OR guide OR walkthrough)` — *Finds developer guides and introductory tutorials demonstrating how to implement on-device translation in mobile web apps.* (8 returned)
  - `("ai.translator.create" OR "translation.createTranslator" OR "translator.translate") ("sourceLanguage" OR "targetLanguage")` — *Discovers practical JavaScript code snippets, implementation examples, and WebIDL parameter patterns for the Translator API.* (8 returned)
  - `"Translator API" "Chrome for Android" (shipped OR "Chrome Custom Tabs" OR "TranslatorAPIAllowed" OR milestone)` — *Tracks platform rollout announcements, browser version availability, enterprise policy details, and feature shipping updates.* (8 returned)
  - `site:news.ycombinator.com OR site:reddit.com/r/javascript OR site:reddit.com/r/webdev "Translator API" ("Android" OR "on-device")` — *Captures community reactions, developer sentiment, and performance critiques regarding client-side translation on Android devices.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 16 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "translator", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "translator": Chrome 66.7% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 10 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5106126157905920)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5106126157905920)
- [Specification](https://webmachinelearning.github.io/translation-api/#translator-api)
- [Chromium Tracking Bug](https://crbug.com/428227642)
