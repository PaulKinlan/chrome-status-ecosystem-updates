# Language Detector API on Android

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank). This allows web applications to detect text languages locally on mobile devices using fast, privacy-preserving, and offline-capable on-device machine learning models and not rely on cloud endpoints.

### Motivation

Exposing the Language Detector API on Chrome for Android allows web applications to perform fast, privacy-preserving, and offline-capable language identification directly within mobile browsers.

## Ecosystem Status

- **Momentum:** Quiet (-90 points since 2026-11-16; footprint 370 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Language Detector API enables fast, privacy-preserving, on-device language identification without cloud round-trips, expanding from desktop Chrome to Chrome for Android in milestone 157. While supported in Chromium-based browsers including Chrome and Microsoft Edge, it currently lacks baseline availability due to resistance from other engine maintainers. Developer enthusiasm for zero-cost, local inference is strong, but adoption remains cautious given single-engine reliance and absence from Android WebView.

### Recommendations
- Actionable Advice: Adopt the Language Detector API strictly as a progressive enhancement guarded by feature detection (\`'LanguageDetector' in self\`), triggering instantiation from explicit user interactions like button clicks. Production architectures must retain a lightweight client-side fallback library or server-side API to support Safari, Firefox, and Android WebView environments.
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
- **Chrome usage:** 0.0019% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/425))

## 📰 Ecosystem Blogs & Articles

- [Language detection with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > The \*\*Language Detector API on Android\*\* brings Chromium’s built-in, on-device language detection capabilities directly to mobile web apps running on Chrome for Android (\*Clank\*) and Chrome Custom Tabs This eliminates network latency, provides offlin...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/0h0ewrz-Kh0/m/9E0mExkDCgAJ) *(groups.google.com)*
  > The \*\*Language Detector API on Android\*\* brings Chromium’s built-in, on-device language detection capabilities directly to mobile web apps running on Chrome for Android (\*Clank\*) and Chrome Custom Tabs Part of the broader W3C WebML/WICG Built-in AI s...
- [appspot.com](https://cr-status.appspot.com/feature/5087964794322944) *(cr-status.appspot.com)*
  > Confirms the rollout on Chrome for Android (M157+), following its earlier arrival on Desktop (Chrome 138+) \*\*Target scope\*\*: Fully supported in Chrome for Android and Chrome Custom Tabs, but \*\*disabled in Android WebView\*\* because WebView does not bu...
- [Language Detection  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > Emphasizes that triggering model downloads via \`LanguageDetector.create()\` requires a \*\*user gesture\*\* (such as a button tap) to avoid throwing a \`NotAllowedError\` if the model needs on-demand downloading Outlines core use cases: pre-flighting text f...
- [youtube.com](https://www.youtube.com/shorts/6_UvymnKhQw) *(youtube.com)*
  > \*\*Availability check\*\*: Querying \`LanguageDetector.availability()\` (which returns states such as \`'available'\`, \`'downloadable'\`, or \`'unavailable'\`) Focuses on testing the API on physical Android devices using an \`adb reverse\` tunnel over \`localhost...
- [dev.to](https://dev.to/phalgunv/chrome-built-in-ai-apis-a-hands-on-guide-to-language-detection-translation-summarization-and-114k) *(dev.to)*
  > \*\*Detection\*\*: Calling \`detector.detect(text)\` returning an array of candidate languages tagged with confidence scores Real-world implementations show the Language Detector API chained directly to the on-device \`Translator\` API
- [Building a Translation Demo with the Chrome Built-in AI APIs](https://techhub.iodigital.com/articles/building-a-translation-demo-with-chromes-built-in-ai-apis) *(techhub.iodigital.com)*
  > Real-world implementations show the Language Detector API chained directly to the on-device \`Translator\` API Community members have praised the low latency and zero-cloud dependency, which makes features like live comment localization or multi-langua...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/languagedetector-api) *(learn.microsoft.com)*
  > \*\*Browser Interoperability\*\*: While Chrome and Edge support the spec, Mozilla and WebKit have maintained a more cautious stance regarding text-only built-in AI models versus DOM-aware translation standards
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu, 20 Aug 2...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12:05:51 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21 Aug 2026 ...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Mon, ...
- [Intent to Ship: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/sWcHBe9wpbo/m/H8Xp7NXTCQAJ) *(groups.google.com)*
  > Note that although the &lt;strong&gt;translator API&lt;/strong&gt; and language detector APIs both live in a single specification, they can be implemented independently, and this Intent is only for the language…
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13723.html) *(mail-archive.com)*
  > &#x27;Christine Hollingsworth&#x27; via blink-dev Fri, 16 May 2025 11:44:13 -0700 &lt;strong&gt;We&#x27;d like to fully support this API on Android, and it&#x27;s going to take some&lt;/strong&gt; additional implementation work to make…
- [\[blink-dev\] Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13517.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Skip to site navigation (Press enter) · \[blink-dev\] Intent to Ship: Language Detector API · Deepti Bogadi Fri, 25 Apr 2025 13:58:07 -0700 ·…
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13712.html) *(mail-archive.com)*
  > …· &#x27;Ashley Newson&#x27; via blink-dev Thu, 15 May 2025 07:11:29 -0700 · Hi folks, &lt;strong&gt;I see that the Language Detection API blink feature has been flipped to enabled-by-default for all platforms&lt;/strong&gt;.
- [Language Detector API - Chrome Platform Status](https://chromestatus.com/feature/6494349985841152) *(chromestatus.com)*
  > We cannot provide a description for this page right now
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com · 2026-08-26T00:00:00)*
  > The &lt;strong&gt;Language Detector API&lt;/strong&gt; works in Chrome on desktop (from Chrome 138) and in &lt;strong&gt;Chrome for Android&lt;/strong&gt; (including Chrome Custom Tabs) from…
- [Intent to Experiment: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/XTy-FmWjW3g/m/mvoX6poNAAAJ) *(groups.google.com)*
  > Alternative architectures are possible and we&#x27;re exploring the implications of the current one through the &lt;strong&gt;origin trial&lt;/strong&gt; process.
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13520.html) *(mail-archive.com)*
  > False &gt; &gt; Measurement &gt; &gt; ... on &lt;strong&gt;Android &gt; &gt; 129 &gt; &gt; Origin trial WebView first &gt; &gt; 130 &gt; &gt; Origin trial WebView last&lt;/strong&gt; &gt; &gt; 135 &gt; &gt; &gt; Anticipated spec changes &gt; &gt; None but the AP...
- [Re: \[blink-dev\] Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13550.html) *(mail-archive.com)*
  > False &gt; &gt; Measurement &gt; &gt; ... on &lt;strong&gt;Android &gt; &gt; 129 &gt; &gt; Origin trial WebView first &gt; &gt; 130 &gt; &gt; Origin trial WebView last&lt;/strong&gt; &gt; &gt; 135 &gt; &gt; &gt; Anticipated spec changes &gt; &gt; None but the AP...
- [How to Build a Translator with Chrome’s Built-In AI](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > How to Build a Translator with Chrome’s Built-In AI November 17, 2026 / #AI How to Build a Translator with Chrome’s Built-In AI David Aniebo Most translation features work the same way. The user types text, your app sends it to a translation API, and...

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
  > Uh oh! &lt;strong&gt;https://chromestatus.com/feature/5087964794322944 will need a run on Android&lt;/strong&gt;. Sorry, something went wrong.
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > translation-api/index.bs at main · webmachinelearning/translation-api · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. Yo...
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reloa...
- [Intent to Ship: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/sWcHBe9wpbo/m/H8Xp7NXTCQAJ) *(groups.google.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > Note that although the &lt;strong&gt;translator API&lt;/strong&gt; and language detector APIs both live in a single specification, they can be implemented independently, and this Intent is only for the language…

## 📚 Platform Documentation & Specifications

- [Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [LanguageDetector - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector) *(developer.mozilla.org)*
- [github.com](https://gist.github.com/senoritadeveloper01/173e6757285804d5a2dc9c7144500dae) *(gist.github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/expectedInputLanguages) *(developer.mozilla.org)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [Using the Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs/Using) *(developer.mozilla.org)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/language-detection.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/language-detection.md) *(github.com)*
- [LanguageDetector: detect() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/detect) *(developer.mozilla.org)*
- [translation-api/README.md at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/README.md) *(github.com)*
- [Input formats for translation and language detection · Issue #60 · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/issues/60) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/5087964794322944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/webmachinelearning/translation-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/translation-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Language Detector API on Android" API` — *Core feature API query* (1 returned)
  - `"Language Detector API on Android" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"privacy-preserving" OR "offline-capable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Language Detector API on Android" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Language Detector API on Android" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Language Detector API" OR "LanguageDetector" (Chrome OR Android) tutorial OR guide` — *Discovers community guides, blog posts, and practical tutorials for using the on-device Language Detector API on mobile Chrome.* (8 returned)
  - `"translation.createDetector" OR "ai.languageDetector" OR "LanguageDetector.create" detect` — *Finds code snippets, implementation examples, and JavaScript API syntax for language detection using WebML APIs.* (8 returned)
  - `"Language Detector API" ("Chrome for Android" OR Clank) ("Intent to Ship" OR "Origin Trial")` — *Tracks chromium announcements, development milestones, and ecosystem rollout details for Chrome on Android.* (8 returned)
  - `"Language Detector API" OR "LanguageDetector" (site:github.com/webmachinelearning/translation-api OR site:news.ycombinator.com OR site:reddit.com)` — *Surfaces community feedback, developer sentiment, and open spec discussions across developer forums and repository issues.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "languagedetector", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "languagedetector": Chrome 25% passing (stable)*
- **Sources cited by the AI synthesis:** 8 result(s) found — **7 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 10 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5087964794322944)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5087964794322944)
- [Specification](https://webmachinelearning.github.io/translation-api)
- [Chromium Tracking Bug](https://crbug.com/549896512)
