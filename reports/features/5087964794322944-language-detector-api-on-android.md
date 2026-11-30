# Language Detector API on Android

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank). This allows web applications to detect text languages locally on mobile devices using fast, privacy-preserving, and offline-capable on-device machine learning models and not rely on cloud endpoints.

### Motivation

Exposing the Language Detector API on Chrome for Android allows web applications to perform fast, privacy-preserving, and offline-capable language identification directly within mobile browsers.

## Ecosystem Status

- **Momentum:** Moderate (+90 points since 2026-11-02; footprint 470 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Language Detector API has expanded to Chrome for Android, letting web applications execute fast, offline text identification natively via on-device models. While developers appreciate eliminating heavy third-party JavaScript libraries or cloud calls, cross-engine alignment remains fractured due to Mozilla's negative standards position and slow progress from WebKit.

### Recommendations
- Actionable Advice: Treat the Language Detector API as a progressive enhancement. Always verify availability via feature-detection (\`'LanguageDetector' in self\`) and fall back to traditional lightweight JS libraries or server-side analysis for non-Chromium browsers.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @tomayac: "&gt; We have an open Pull Request to implement the proposed API into Mastodon, but we are waiting to have at least 2 browser engines support the proposal..."
- Standards Activity (Mozilla): Latest discussion from @sandstrom: "&gt; We are negative on this proposal. While we plan to describe the reasons further in \[our proposal\](https://github.com/mozilla/explainers/blob/main/tr..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Web Translation API](https://github.com/WebKit/standards-positions/issues/339) [open]
- **Mozilla:** [Web Translation API](https://github.com/mozilla/standards-positions/issues/1015) [closed]

## Web-features Group

*group-level data: web-features [`languagedetector`](https://webstatus.dev/features/languagedetector), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `languagedetector` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagedetector) (via webstatus.dev) — stable: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%; experimental: Chrome 25% · Edge 75% · Firefox 25% · Safari 25%
- **Chrome usage:** 0.0024% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/425))

## 📰 Ecosystem Blogs & Articles

- [youtube.com](https://www.youtube.com/watch?v=8ybAFjH7bpM) *(youtube.com)*
  > The \*\*Language Detector API\*\* is part of Chrome's broader initiative to bring \*\*Built-in AI Web APIs\*\* directly to the browser
- [dev.to](https://dev.to/phalgunv/chrome-built-in-ai-apis-a-hands-on-guide-to-language-detection-translation-summarization-and-114k) *(dev.to)*
  > The \*\*Language Detector API\*\* is part of Chrome's broader initiative to bring \*\*Built-in AI Web APIs\*\* directly to the browser \*\*freeCodeCamp & DEV Community (\*Exploring Chrome's Built-In AI APIs\*):\*\* Tutorials demonstrate how to build full, end-to-e...
- [appspot.com](https://cr-status.appspot.com/feature/5087964794322944) *(cr-status.appspot.com)*
  > Previously shipped on desktop Chrome, the API expands to mobile web apps via \*\*Chrome for Android (Clank)\*\* Instead of relying on heavy third-party JavaScript libraries (like \`franc\` or \`languagedetect\`) or sending sensitive user text to cloud endpoi...
- [chromegeek.com](https://www.chromegeek.com/chrome-157-beta-language-detector-android) *(chromegeek.com)*
  > Previously shipped on desktop Chrome, the API expands to mobile web apps via \*\*Chrome for Android (Clank)\*\* \*\*API Lifecycle & Probing:\*\* Developers check browser capability via \`await LanguageDetector.availability()\` before calling \`LanguageDetector....
- [Language Detection  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > Instead of relying on heavy third-party JavaScript libraries (like \`franc\` or \`languagedetect\`) or sending sensitive user text to cloud endpoints, web applications on Android can now perform fast, privacy-preserving, offline-capable text language ide...
- [Language detection with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > \*\*Key Content:\*\* Chrome’s official guides ("\*Language detection with built-in AI\*" and "\*Modern Web Guidance: Language Detection\*") cover the core mechanics and API lifecycles
- [freecodecamp.org](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > \*\*Browser Compatibility Note:\*\* MDN highlights that while Chrome and Edge support the API on desktop (and now Chrome Android), Firefox and Safari do not currently support it They walk developers through setting up fallback heuristics when browser sup...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v130/language-detector-api) *(chrome-platform-showcase.com)*
  > \*\*freeCodeCamp & DEV Community (\*Exploring Chrome's Built-In AI APIs\*):\*\* Tutorials demonstrate how to build full, end-to-end pipelines (Input → \`LanguageDetector\` → \`Translator\` API) They walk developers through setting up fallback heuristics when b...
- [youtube.com](https://www.youtube.com/shorts/6_UvymnKhQw) *(youtube.com)*
  > Demonstrates testing typed capability probes using \`availability()\`, debugging model states over local development channels (e.g., \`adb reverse\`), and handling mobile hardware constraints safely Developers should feature-detect (\`'LanguageDetector' i...
- [raymondcamden.com](https://www.raymondcamden.com/2025/08/13/adding-programming-language-detection-with-built-in-chrome-ai) *(raymondcamden.com)*
  > \*\*Raymond Camden's Developer Blog:\*\* Explores practical web application use cases, drawing a clear distinction between identifying spoken languages using the \`LanguageDetector\` API versus analyzing code/programming languages using prompt-based LLM AP...
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu, 20 Aug 2...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12:05:51 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21 Aug 2026 ...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Mon, ...
- [Intent to Extend Experiment: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/5DikAhbCv7M/m/BdQVdE6cAwAJ?hl=zh-cn) *(groups.google.com)*
  > Outreach for feedback from the spec community: we&#x27;ve discussed this API a few times at Web ML Community Group meetings. Additionally, feedback from the internationalization spec community was helpful in resolving https://&lt;strong&gt;github.com/webma...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Wed, 29 Jul 2026 14:1...
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13525.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Language Detector API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Language Detector API Deepti Bogadi Mon, 28 Apr 2025 16:35:00 -0700 Hi Alex, Overall we have received positive feedback from t...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank).
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13723.html) *(mail-archive.com)*
  > We&#x27;d like to fully support this API on Android, and it&#x27;s going to take some additional implementation work to make that happen. As a result, we&#x27;re prioritizing desktop support for this release · On Fri, May 16, 2025 at 11:39 AM Christi...
- [\[blink-dev\] Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13517.html) *(mail-archive.com)*
  > We anticipate seeing an ecosystem of such polyfills grow as more developers experiment with this API. WebView application risks Does this intent deprecate or change behavior of existing APIs, such that it has potentially high risk for Android WebView...
- [Intent to Ship: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/sWcHBe9wpbo/m/H8Xp7NXTCQAJ) *(groups.google.com)*
  > So the maximum number of fingerprinting bits is 1, and usually 0 since you can only distinguish between downloaded vs. un-downloaded shortly after new browser installations. In our implementation, the expectedInputLanguages constructor parameter does...
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13712.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Language Detector API · &#x27;Ashley Newson&#x27; via blink-dev Thu, 15 May 2025 07:11:29 -0700 · Hi folks, I see that the Language Detection API blink feature has been flipp...
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13720.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Language Detector API · &#x27;Christine Hollingsworth&#x27; via blink-dev Fri, 16 May 2025 08:31:49 -0700 · Hi Ashley, thank you for bringing this to our attention! This API ...
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13520.html) *(mail-archive.com)*
  > We anticipate seeing an ecosystem of such polyfills &gt; grow as more developers experiment with this API. &gt; &gt; &gt; WebView application risks &gt; &gt; Does this intent deprecate or change behavior of existing APIs, such that &gt; it has potent...
- [How to Use Chrome’s Built-in Gemini Nano APIs: Translator & Language Detector \| by Harsh Gautam \| Medium](https://theharshgautam.medium.com/how-to-use-chromes-built-in-gemini-nano-apis-translator-language-detector-2368e9019d6e) *(theharshgautam.medium.com · 2025-09-07T08:58:13)*
  > Learn how to use Chrome’s Gemini Nano Translator &amp; LanguageDetector APIs to build fast, private, multilingual web apps.
- [Building a Translation Demo with the Chrome Built-in AI APIs](https://techhub.iodigital.com/articles/building-a-translation-demo-with-chromes-built-in-ai-apis) *(techhub.iodigital.com · 2025-10-29T00:00:00)*
  > // Old way (Chrome 138): window.ai.translator.create() window.ai.languageDetector.create() // New way (Chrome 141): window.Translator.create() window.LanguageDetector.create() The APIs moved from being nested under window.ai to being global objects. ...
- [Building with Chrome’s Built-in AI: A Comprehensive Guide to Translation and Language Detection APIs \| by hao yin \| Medium](https://medium.com/@yinhaocomeon/building-with-chromes-built-in-ai-a-comprehensive-guide-to-translation-and-language-detection-dbaa8e53310a) *(medium.com · 2025-11-06T05:38:51)*
  > async function detectLanguage(text) { // Check for API availability if (!window.LanguageDetector) { return null; } // Verify capability const availability = await window.LanguageDetector.availability(); if (availability === &#x27;no&#x27;) { return n...
- [Detect languages with the Language Detector API - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/languagedetector-api) *(learn.microsoft.com · 2026-06-01T00:00:00)*
  > Creating a session instructs the browser to load the language detection model in memory, so that the model can be used. Before you can detect the language, create a new session by using the LanguageDetector.create() method:
- [Build a language detection app with Chrome's Language Detection API in Angular - DEV Community](https://dev.to/railsstudent/build-a-language-detection-app-with-chromes-built-in-ai-in-angular-24kp) *(dev.to · 2025-01-05T15:00:08)*
  > First, &lt;strong&gt;the Angular application calls the API to create a language detector and use it to detect the language code of the inputted text&lt;/strong&gt;. Then, it invokes a helper function to map the language code into the language name.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12:05:51 -0700 Contact...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > https://&lt;strong&gt;chromestatus.com/feature/5087964794322944&lt;/strong&gt; will need a run on Android.
- [Intent to Extend Experiment: Translator API](https://groups.google.com/a/chromium.org/g/blink-dev/c/5DikAhbCv7M/m/BdQVdE6cAwAJ?hl=zh-cn) *(groups.google.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > Outreach for feedback from the spec community: we&#x27;ve discussed this API a few times at Web ML Community Group meetings. Additionally, feedback from the internationalization spec community was helpful in resolving https://&lt;strong&gt;github...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Wed, 29 Jul...
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13525.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > \[blink-dev\] Re: Intent to Ship: Language Detector API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Language Detector API Deepti Bogadi Mon, 28 Apr 2025 16:35:00 -0700 Hi Alex, Overall we have received positive feedb...
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > The translator and language detector APIs &lt;strong&gt;expose the ability to translate text between human languages, and detect the language of such text&lt;/strong&gt;. They are complementary to any built-in browser UI features for these purposes, gi...
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > The event is a ProgressEvent whose loaded property is between 0 and 1, and whose total property is always 1. (The exact number of total or downloaded bytes are not exposed; see the discussion in webmachinelearning/writing-assistance-apis is...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector) *(developer.mozilla.org)*
- [github.com](https://github.com/elevenlabs/captions.events/blob/main/CHROME_LANGUAGE_DETECTOR.md) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/detect) *(developer.mozilla.org)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/language-detection.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/language-detection.md) *(github.com)*
- [Using the Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs/Using) *(developer.mozilla.org)*
- [translation-api/README.md at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/README.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/languagedetector-api.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/languagedetector-api.md) *(github.com)*
- [Language Detector API · Issue #3717 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/3717) *(github.com)*
- [Issues · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/issues) *(github.com)*
- [Web Machine Learning · GitHub](https://github.com/webmachinelearning) *(github.com)*
- [translation-api/security-privacy-questionnaire.md at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/security-privacy-questionnaire.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 12 planned queries — **32 verified relevant**
  - `"chromestatus.com/feature/5087964794322944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/webmachinelearning/translation-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/translation-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Language Detector API on Android" API` — *Core feature API query* (2 returned)
  - `"Language Detector API on Android" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"privacy-preserving" OR "offline-capable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Language Detector API on Android" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Language Detector API on Android" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Language Detector API" OR "LanguageDetector" "Chrome for Android" tutorial OR guide` — *Search for developer tutorials and practical blog posts demonstrating how to use the Language Detector API on Chrome for Android.* (8 returned)
  - `"translation-api" OR "LanguageDetector" "createLanguageDetector" OR "ai.languageDetector" OR "canDetect"` — *Find JavaScript code snippets, WebIDL definitions, and API syntax examples for on-device language detection.* (8 returned)
  - `"Language Detector API" "Chrome for Android" OR Clank "intent to ship" OR "chromestatus"` — *Discover browser vendor announcements, Intent to Ship threads, and official availability status on Chrome for Android.* (8 returned)
  - `"Language Detector API" OR "webmachinelearning/translation-api" site:github.com OR site:news.ycombinator.com OR site:dev.to` — *Gauge developer feedback, sentiment, and technical community discussions around built-in AI language detection.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **14 verified relevant**
- **Twitter / X API v2:** *found 3 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 16 result(s) found — **2 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "languagedetector", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "languagedetector": Chrome 25% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 10 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5087964794322944)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5087964794322944)
- [Specification](https://webmachinelearning.github.io/translation-api)
- [Chromium Tracking Bug](https://crbug.com/549896512)
