# Language Detector API on Android

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank). This allows web applications to detect text languages locally on mobile devices using fast, privacy-preserving, and offline-capable on-device machine learning models and not rely on cloud endpoints.

### Motivation

Exposing the Language Detector API on Chrome for Android allows web applications to perform fast, privacy-preserving, and offline-capable language identification directly within mobile browsers.

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-09; footprint 360 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Language Detector API on Android expands Chrome's Built-in AI platform to mobile devices, offering fast, privacy-preserving, and offline-capable text language identification without relying on cloud endpoints. While Chromium-based browsers actively push this capability, cross-browser interoperability remains limited as non-Chromium engines have not implemented the specification. Consequently, the API serves as an effective local optimization within Chromium rather than a universally available web standard.

### Recommendations
- Actionable Advice: Web development teams should adopt the Language Detector API strictly as a progressive enhancement, verifying support using feature detection (\`window.LanguageDetector\`) before instantiation. Apps requiring guaranteed cross-browser support must maintain a fallback to WebAssembly-based local models or server-side detection services for non-Chromium browsers.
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

- [Language Detection  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > The \*\*Language Detector API\*\* on Chrome for Android (Clank) exposes an on-device machine learning model via JavaScript to identify the language of a text string directly on mobile devices \*\*Privacy & Security:\*\* All text stays on the local device; no...
- [appspot.com](https://cr-status.appspot.com/feature/5087964794322944) *(cr-status.appspot.com)*
  > The \*\*Language Detector API\*\* on Chrome for Android (Clank) exposes an on-device machine learning model via JavaScript to identify the language of a text string directly on mobile devices Part of Chrome's broader "Built-in AI" web platform initiative...
- [Language detection with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > Part of Chrome's broader "Built-in AI" web platform initiative, this API enables web applications to run fast, offline-capable, and privacy-preserving language detection without uploading text to external cloud endpoints \*\*Guide & Best Practices:\*\* G...
- [iodigital.com](https://techhub.iodigital.com/articles/building-a-translation-demo-with-chromes-built-in-ai-apis) *(techhub.iodigital.com)*
  > \*\*Privacy & Security:\*\* All text stays on the local device; no data is sent to server endpoints \*\*iO Tech Hub (\*Dave Bitter\*):\*\* In \*"Building a Translation Demo with Chrome Built-in AI APIs"\*, the author demonstrates a practical client-side applicat...
- [freecodecamp.org](https://www.freecodecamp.org/news/how-to-build-a-translator-with-chrome-s-built-in-ai) *(freecodecamp.org)*
  > \*\*Performance & Cost:\*\* Eliminates network round-trips, reduces API costs for cloud translation services, and enables full offline operation \*\*Browser Engine Adoption:\*\* MDN highlights browser engine status—while Chromium-based browsers (Chrome Deskt...
- [raymondcamden.com](https://www.raymondcamden.com/2025/08/13/adding-programming-language-detection-with-built-in-chrome-ai) *(raymondcamden.com)*
  > \*\*DEV Community & Developer Ecosystem:\*\* Articles across DEV Community and individual developer blogs (e.g., \*Raymond Camden\*) reflect strong enthusiasm for client-side AI primitives
- [dev.to](https://dev.to/phalgunv/chrome-built-in-ai-apis-a-hands-on-guide-to-language-detection-translation-summarization-and-114k) *(dev.to)*
  > \*\*DEV Community & Developer Ecosystem:\*\* Articles across DEV Community and individual developer blogs (e.g., \*Raymond Camden\*) reflect strong enthusiasm for client-side AI primitives
- [google.com](https://chromewebstore.google.com/detail/built-in-ai/aekdeffgkjegkdbdnkllpaeakcapfjdb) *(chromewebstore.google.com)*
  > Community discussions focus on the performance boost for mobile web apps, the reduction in server infrastructure overhead, and the emergence of community polyfills (such as Transformers.js backends) to bridge support gaps in unsupported browsers
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu, 20 Aug 2...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21 Aug 2026 ...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12:05:51 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Mon, ...
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13525.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Language Detector API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Language Detector API Deepti Bogadi Mon, 28 Apr 2025 16:35:00 -0700 Hi Alex, Overall we have received positive feedback from t...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)*
  > …Translator JavaScript Web APIs on Chrome for &lt;strong&gt;Android (Clank)&lt;/strong&gt;. This allows web applications to detect text languages and perform text translation locally on mobile devices using fast…
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com · 2025-06-28T05:38:52)*
  > While this might be useful, be mindful: it&#x27;s experimental · the &quot;specification&quot; is nowhere near a standards track: https://&lt;strong&gt;webmachinelearning&lt;/strong&gt;.&lt;strong&gt;github&lt;/strong&gt;.io/translation-api/
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13723.html) *(mail-archive.com)*
  > &#x27;Christine Hollingsworth&#x27; via blink-dev Fri, 16 May 2025 11:44:13 -0700 &lt;strong&gt;We&#x27;d like to fully support this API on Android, and it&#x27;s going to take some&lt;/strong&gt; additional implementation work to make…
- [\[blink-dev\] Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13517.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Skip to site navigation (Press enter) · \[blink-dev\] Intent to Ship: Language Detector API · Deepti Bogadi Fri, 25 Apr 2025 13:58:07 -0700 ·…
- [Intent to Ship: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/sWcHBe9wpbo/m/H8Xp7NXTCQAJ) *(groups.google.com)*
  > In our implementation, the expectedInputLanguages constructor parameter does not influence the downloading behavior: it just causes creation to fail if the web &lt;strong&gt;developer&lt;/strong&gt; includes an…
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13712.html) *(mail-archive.com)*
  > …· &#x27;Ashley Newson&#x27; via blink-dev Thu, 15 May 2025 07:11:29 -0700 · Hi folks, &lt;strong&gt;I see that the Language Detection API blink feature has been flipped to enabled-by-default for all platforms&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13720.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: &lt;strong&gt;Language Detector API&lt;/strong&gt; · &#x27;Christine Hollingsworth&#x27; via blink-dev Fri, 16 May 2025 08:31:49 -0700 · Hi Ashley…
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13721.html) *(mail-archive.com)*
  > Christian Biesinger Fri, 16 May 2025 08:40:00 -0700 · Activation &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; This feature would definitely benefit from having polyfills, &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&g...
- [Chrome's Language Detection API: On-Device and Free](https://extensionbooster.net/blog/chrome-language-detection-api-guide-extension-developers) *(extensionbooster.net · 2026-04-08T00:00:00)*
  > The &lt;strong&gt;Chrome Language Detection API&lt;/strong&gt; and Translator API are designed to work together. Your extension has users worldwide - but do you know what language they’re typing in?
- [Language Detector API - Chrome Platform Status](https://chromestatus.com/feature/6494349985841152) *(chromestatus.com)*
  > We cannot provide a description for this page right now
- [Detect languages with the Language Detector API - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/languagedetector-api) *(learn.microsoft.com · 2026-06-01T00:00:00)*
  > // Create a Language &lt;strong&gt;Detector&lt;/strong&gt; session with options. Detect the language of text by using a model that&#x27;s built into Microsoft Edge, from…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12:05:51 -0700 Contact...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink...
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5087964794322944`)*
  > Uh oh! &lt;strong&gt;https://chromestatus.com/feature/5087964794322944 will need a run on Android&lt;/strong&gt;. Sorry, something went wrong.
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13525.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > \[blink-dev\] Re: Intent to Ship: Language Detector API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Language Detector API Deepti Bogadi Mon, 28 Apr 2025 16:35:00 -0700 Hi Alex, Overall we have received positive feedb...
- [\[blink-dev\] Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17096.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > …Translator JavaScript Web APIs on Chrome for &lt;strong&gt;Android (Clank)&lt;/strong&gt;. This allows web applications to detect text languages and perform text translation locally on mobile devices using fast…
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > The &lt;strong&gt;translator&lt;/strong&gt; and language detector APIs expose the ability to translate text between human languages, and detect the language of such text.
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > 🌏 A proposal for &lt;strong&gt;translator&lt;/strong&gt; and language detector APIs - michaelwasserman/translation-api
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com · 2025-06-28T05:38:52)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > While this might be useful, be mindful: it&#x27;s experimental · the &quot;specification&quot; is nowhere near a standards track: https://&lt;strong&gt;webmachinelearning&lt;/strong&gt;.&lt;strong&gt;github&lt;/strong&gt;.io/translation-api/

## 📚 Platform Documentation & Specifications

- [Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/language-detection.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/language-detection.md) *(github.com)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [Using the Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs/Using) *(developer.mozilla.org)*
- [LanguageDetector - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector) *(developer.mozilla.org)*
- [LanguageDetector: detect() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/detect) *(developer.mozilla.org)*
- [edge-developer/microsoft-edge/web-platform/languagedetector-api.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/languagedetector-api.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 12 planned queries — **27 verified relevant**
  - `"chromestatus.com/feature/5087964794322944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/webmachinelearning/translation-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/translation-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Language Detector API on Android" API` — *Core feature API query* (1 returned)
  - `"Language Detector API on Android" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"privacy-preserving" OR "offline-capable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Language Detector API on Android" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Language Detector API on Android" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Language Detector API" OR "LanguageDetector" tutorial OR guide "Chrome for Android"` — *Search for developer tutorials, blog posts, and practical guides on using the Language Detector API on Chrome for Android.* (8 returned)
  - `"LanguageDetector" OR "ai.languageDetector" "detect" code example JavaScript` — *Find real-world JavaScript code snippets and syntax examples for on-device language detection.* (8 returned)
  - `"Language Detector API" OR "translation-api" "Chrome for Android" OR "Clank"` — *Track implementation status, Chrome releases, and ecosystem adoption for Android browsers.* (8 returned)
  - `"Language Detector API" OR "LanguageDetector" site:github.com OR site:news.ycombinator.com OR site:reddit.com` — *Discover developer discussions, feedback, and sentiment across web developer communities.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 16 result(s) found — **1 verified relevant**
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
