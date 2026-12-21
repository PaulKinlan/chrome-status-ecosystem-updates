# Translator API on Android

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

Exposes the Translator JavaScript Web API on Chrome for Android (including Chrome Custom Tabs). Web applications can translate text locally using on-device models without sending page text to cloud endpoints. The \[TranslatorAPIAllowed\](https://chromeenterprise.google/policies/translator-api-allowed/) enterprise policy is supported on Android to disable the API and prevent model downloads.

### Motivation

Lets mobile web apps translate text locally with low latency and offline support, pairing with the Language Detector API shipped on Chrome for Android in M157.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 445 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Translator API expands Chromium's built-in AI capabilities to mobile devices by enabling on-device, local translation by default in Chrome 161 for Android, building on previous availability in desktop Chrome and Edge. While it offers clear cost, latency, and privacy advantages by keeping ephemeral user content out of cloud endpoints, it remains confined exclusively to the Chromium ecosystem. Broad web standard adoption remains stalled due to differing engine philosophies regarding model delivery, device resource burdens, and plain-text versus DOM-aware architectures.

### Recommendations
- Actionable Advice: Treat the Translator API strictly as an optional progressive enhancement by feature-detecting the global Translator object and handling download states via availability checks and user gestures. Web engineering teams must maintain cloud-based or server-side translation fallbacks for Firefox, Safari, and resource-constrained Android devices.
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

- [appspot.com](https://20130808.cr-status.appspot.com/feature/5106126157905920) *(20130808.cr-status.appspot.com)*
  > The \*\*Translator API on Android\*\* brings on-device, client-side language translation to mobile web applications via Chrome for Android and Chrome Custom Tabs Starting in \*\*Chrome 161 on Android\*\*, developers can use the standard JavaScript \`Translato...
- [How to Build a Translator with Chrome’s Built-In AI](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > By processing translations locally using browser-managed models, web applications can translate user-generated or ephemeral text with low latency, reduced cloud costs, and enhanced user privacy \*\*Use Cases:\*\* Ideal for dynamic, user-generated content...
- [chromeenterprise.google](https://chromeenterprise.google/policies/translator-api-allowed) *(chromeenterprise.google)*
  > Explains administrative controls for managed Android environments Enabling or leaving the policy unset permits the API and model downloads, while disabling it blocks access to local AI translation models
- [medium.com](https://medium.com/tech-pulse-by-collatzinc/chromes-on-device-translator-api-the-dawn-of-truly-intelligent-browsers-5d9a3ad0cc95) *(medium.com)*
  > Ecosystem reaction highlights the paradigm shift toward "Privacy-First Web Apps Moving AI workloads off centralized cloud endpoints saves backend compute costs and keeps sensitive user text contained strictly within the device sandbox
- [Translator  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/translator) *(developer.chrome.com)*
  > Moving AI workloads off centralized cloud endpoints saves backend compute costs and keeps sensitive user text contained strictly within the device sandbox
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
- [Intent to Extend Experiment: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/5DikAhbCv7M/m/BdQVdE6cAwAJ) *(groups.google.com)*
  > Intent to Extend Experiment: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Translator API 980 vie...
- [Intent to Ship: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/eCE8jIW2auo/m/3vMI6eQqBAAJ) *(groups.google.com)*
  > Intent to Ship: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Translator API 5,004 views Skip to first unread ...
- [\[blink-dev\] Intent to Extend Experiment: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13392.html) *(mail-archive.com)*
  > - Outreach for feedback from the spec community: we&#x27;ve discussed this &lt;strong&gt;API&lt;/strong&gt; a few times at Web ML Community Group meetings. Additionally, feedback from the internationalization spec…
- [\[blink-dev\] Intent to Ship: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13837.html) *(mail-archive.com)*
  > Browsers are increasingly offering language &lt;strong&gt;translation&lt;/strong&gt; to their users. Others, like translation quality, may end up as quality-of-implementation issues, similar to other machine…
- [\[blink-dev\] Re: Intent to Extend Experiment: Translator API](https://www.mail-archive.com/blink-dev@chromium.org/msg13416.html) *(mail-archive.com)*
  > A JavaScript &lt;strong&gt;API&lt;/strong&gt; to provide language &lt;strong&gt;translation&lt;/strong&gt; capabilities to web pages. For the 137-138 extension request, we plan a couple more, namely restricting from cross-origin iframes (but…
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com · 2025-06-28T05:38:52)*
  > While this might be useful, be mindful: it&#x27;s experimental · the &quot;specification&quot; is nowhere near a standards track: https://&lt;strong&gt;webmachinelearning&lt;/strong&gt;.&lt;strong&gt;github&lt;/strong&gt;.io/translation-api/
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes) *(chromeenterprise.google · 2026-12-09T00:00:00)*
  > &lt;strong&gt;Web applications can translate text locally using on-device models&lt;/strong&gt; without sending page text to cloud endpoints.
- [Chrome 161 Beta Adds Color Mix \| App Developer Magazine](https://appdevelopermagazine.com/chrome-161-beta-adds-color-mix) *(appdevelopermagazine.com · 2026-12-18T18:13:04)*
  > On the platform side, the &lt;strong&gt;Translator API arrives on Chrome for Android&lt;/strong&gt;, including Chrome Custom Tabs.
- [Using Chrome AI for Translation](https://www.raymondcamden.com/2024/10/29/using-chrome-ai-for-translation) *(raymondcamden.com)*
  > Making use of on-board Chrome &lt;strong&gt;AI&lt;/strong&gt; features for &lt;strong&gt;translation&lt;/strong&gt;. At the top level, you&#x27;ve got a window.translation object.
- [Adding Translation with a Web Component and Chrome AI](https://www.raymondcamden.com/2024/11/07/adding-translation-with-a-web-component-and-chrome-ai) *(raymondcamden.com)*
  > Using Chrome&#x27;s new Generative &lt;strong&gt;AI&lt;/strong&gt; features to add &lt;strong&gt;translation&lt;/strong&gt;. If you want to see the complete code, and try a demo yourself, you can find it on my…
- [Building a Translation Demo with the Chrome Built-in AI APIs](https://techhub.iodigital.com/articles/building-a-translation-demo-with-chromes-built-in-ai-apis) *(techhub.iodigital.com · 2025-10-29T00:00:00)*
  > A deep dive into the Chrome &lt;strong&gt;Translation&lt;/strong&gt; and Language Detection APIs, featuring a live demo with multilingual product reviews and…
- [🎄 Instant Local Translation with Chrome 🌐 - DEV Community](https://dev.to/zenoplex/instant-local-translation-with-chrome-1d7p) *(dev.to · 2024-12-14T15:53:58)*
  > The &lt;strong&gt;Translation&lt;/strong&gt; Challenge Let&#x27;s face it, translation services are everywhere.
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > &lt;strong&gt;The TranslatorAPIAllowed enterprise policy is supported on Android to disable the API&lt;/strong&gt; and prevent model downloads.
- [Client-side translation with AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/translate-on-device) *(developer.chrome.com · 2024-11-13T00:00:00)*
  > The Translator API works in Chrome on desktop (from Chrome 138) and in &lt;strong&gt;Chrome for Android (including Chrome Custom Tabs) on supported&lt;/strong&gt;…
- [Chrome Dev 161.0.8198.0 for Android Moves Toward On-Device Translation for Web Apps · DevFeed](https://devfeed.tech/articles/chrome-dev-161-0-8198-0-for-android-moves-toward-on-device-translation-for-web-apps-173139) *(devfeed.tech · 2026-12-05T16:58:00)*
  > Google plans to bring the on-device &lt;strong&gt;Translator API to Chrome 161 for Android&lt;/strong&gt;.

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
- [Intent to Extend Experiment: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/5DikAhbCv7M/m/BdQVdE6cAwAJ) *(groups.google.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > Intent to Extend Experiment: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Translator A...
- [Intent to Ship: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/eCE8jIW2auo/m/3vMI6eQqBAAJ) *(groups.google.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > Intent to Ship: Translator API Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Translator API 5,004 views Skip to fir...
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
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com · 2025-06-28T05:38:52)* *(Cites: `https://webmachinelearning.github.io/translation-api/#translator-api`)*
  > While this might be useful, be mindful: it&#x27;s experimental · the &quot;specification&quot; is nowhere near a standards track: https://&lt;strong&gt;webmachinelearning&lt;/strong&gt;.&lt;strong&gt;github&lt;/strong&gt;.io/translation-api/

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Translator) *(developer.mozilla.org)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/translator.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/translator.md) *(github.com)*
- [2026 \| Activity \| Web Machine Learning \| Community Groups \| Discover W3C groups \| W3C](https://www.w3.org/groups/cg/webmachinelearning/activity/2026) *(w3.org)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [GitHub - webmachinelearning/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/WICG/translation-api) *(github.com)*
- [Translator API on the on-device model, with no Google component by OneManNoCode · Pull Request #34 · OneManNoCode/MoltBrowser · GitHub](https://github.com/OneManNoCode/MoltBrowser/pull/34) *(github.com)*
- [GitHub - wooii/a\_translator · GitHub](https://github.com/wooii/a_translator) *(github.com)*
- [translation-api/README.md at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/README.md) *(github.com)*
- [GitHub - zh30/native-translate: Private, local‑first translation using Chrome's built‑in AI Translator & Language Detector. No cloud calls, no telemetry — your content never leaves the browser. · GitHub](https://github.com/zh30/native-translate) *(github.com)*
- [GitHub - emwil23/TranslateApp: A translator that gets your tone: 125 languages, six tones, Hinglish, conversation, camera and document translation, on your device first. · GitHub](https://github.com/emwil23/TranslateApp) *(github.com)*
- [Translator: destroy() method](https://developer.mozilla.org/en-US/docs/Web/API/Translator/destroy) *(developer.mozilla.org)*
- [Translator: translate() method](https://developer.mozilla.org/en-US/docs/Web/API/Translator/translate) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 12 planned queries — **34 verified relevant**
  - `"chromestatus.com/feature/5106126157905920" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/webmachinelearning/translation-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/translation-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Translator API on Android" API` — *Core feature API query* (3 returned)
  - `"Translator API on Android" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromeenterprise.google" OR "on-device" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Translator API on Android" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Translator API on Android" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"Translator API" ("Chrome for Android" OR "Android") tutorial OR guide` — *Searches for practical tutorials and developer guides covering the Translator API on Chrome for Android.* (6 returned)
  - `("ai.translator" OR "createTranslator" OR "Translation API") JS code example` — *Finds real-world JavaScript code snippets and WebIDL usage of the built-in Translator API.* (8 returned)
  - `"TranslatorAPIAllowed" OR ("Translator API" "Chrome for Android" policy OR release)` — *Discovers official announcements, enterprise policy details, and adoption status for the Android platform.* (8 returned)
  - `"Translator API" ("built-in AI" OR "on-device") site:github.com OR site:news.ycombinator.com OR site:reddit.com` — *Tracks developer sentiment, community discussions, and feedback on local translation web models.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 16 result(s) found — **1 verified relevant**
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
