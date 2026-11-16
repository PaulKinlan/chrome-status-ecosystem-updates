# Language Detector API on Android

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank). This allows web applications to detect text languages locally on mobile devices using fast, privacy-preserving, and offline-capable on-device machine learning models and not rely on cloud endpoints.

### Motivation

Exposing the Language Detector API on Chrome for Android allows web applications to perform fast, privacy-preserving, and offline-capable language identification directly within mobile browsers.

## Ecosystem Status

- **Momentum:** Emerging (+50 points since 2026-10-19; footprint 460 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Language Detector API brings privacy-preserving, local language identification directly to web applications on mobile devices via Chrome for Android. While Google and Microsoft continue expanding Chrome and Edge's built-in AI capabilities, cross-browser availability remains restricted to Chromium engines. As a result, the feature represents an innovative display-time enhancement rather than a universal web baseline.

### Recommendations
- Actionable Advice: Web application teams should adopt the Language Detector API using feature detection (\`'LanguageDetector' in self\`) and availability checks as a progressive enhancement. Production apps must maintain lightweight WebAssembly or server-side fallback detectors for non-Chromium browsers such as Firefox and Safari.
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

- [dev.to](https://dev.to/phalgunv/chrome-built-in-ai-apis-a-hands-on-guide-to-language-detection-translation-summarization-and-114k) *(dev.to)*
  > The \*\*Language Detector API\*\* (part of Chrome’s Built-in AI Web Platform APIs) exposes client-side language detection capabilities to JavaScript web applications \*\*DEV Community:\*\* \*"Exploring Chrome’s Built-In AI APIs: A Hands-On Guide"\*
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection) *(developer.chrome.com)*
  > By leveraging fast, privacy-preserving, and offline-capable on-device machine learning models (managed directly by Chrome for Android/Clank), web developers can identify text input languages locally on mobile devices without relying on external cloud...
- [biggo.com](https://finance.biggo.com/news/c21af77f-b6d9-46f8-9c5b-ab8496f0a1cd) *(finance.biggo.com)*
  > By leveraging fast, privacy-preserving, and offline-capable on-device machine learning models (managed directly by Chrome for Android/Clank), web developers can identify text input languages locally on mobile devices without relying on external cloud...
- [chrome.com](https://developer.chrome.com/docs/ai/language-detection) *(developer.chrome.com)*
  > \*\*Article:\*\* \*"Language detection with built-in AI"\* by Thomas Steiner \*\*Highlights:\*\* Details how the Language Detector API integrates into Chrome's built-in AI architecture
- [iodigital.com](https://techhub.iodigital.com/articles/building-a-translation-demo-with-chromes-built-in-ai-apis) *(techhub.iodigital.com)*
  > \*\*Implementation:\*\* Demonstrates feature detection (\`'LanguageDetector' in self\`), checking model readiness via \`window.LanguageDetector.availability()\`, and initiating downloads on demand \*\*iO Tech Hub Blog:\*\* \*"Building a Translation Demo with the ...
- [raymondcamden.com](https://www.raymondcamden.com/2025/08/13/adding-programming-language-detection-with-built-in-chrome-ai) *(raymondcamden.com)*
  > \*\*Ecosystem Experiments (Raymond Camden’s Web Log):\*\* \*"Adding Programming Language Detection with Built-in Chrome AI"\* \*\*Highlights:\*\* Explores developer reactions and edge cases, contrasting natural language detection via the \`LanguageDetector\` API...
- [\[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17245.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Thu, 20 Aug 2...
- [\[blink-dev\] Web-Facing Change PSA: Language Detector API on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17765.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Language Detector API on Android 'Jaewon Lee' via blink-dev Fri, 16 Oct 2026 12:05:51 -0700 Contact emails \[e...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17246.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Daniel Bratell Fri, 21 Aug 2026 ...
- [Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android](http://www.mail-archive.com/blink-dev@chromium.org/msg17267.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Language Detector and Translator APIs on Android 'Jaewon Lee' via blink-dev Mon, ...
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13525.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Language Detector API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Language Detector API Deepti Bogadi Mon, 28 Apr 2025 16:35:00 -0700 Hi Alex, Overall we have received positive feedback from t...
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com · 2025-06-28T05:38:52)*
  > const translator = await Translator.create({ sourceLanguage: &#x27;en&#x27;, targetLanguage: &#x27;fr&#x27;, }); · await translator.translate(&#x27;Where is the next bus stop, please?&#x27;);
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > Exposes the LanguageDetector JavaScript Web API on Chrome for Android (Clank).
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13723.html) *(mail-archive.com)*
  > We&#x27;d like to fully support this API on Android, and it&#x27;s going to take some additional implementation work to make that happen. As a result, we&#x27;re prioritizing desktop support for this release · On Fri, May 16, 2025 at 11:39 AM Christi...
- [Intent to Ship: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/sWcHBe9wpbo/m/H8Xp7NXTCQAJ) *(groups.google.com)*
  > So the maximum number of fingerprinting bits is 1, and usually 0 since you can only distinguish between downloaded vs. un-downloaded shortly after new browser installations. In our implementation, the expectedInputLanguages constructor parameter does...
- [\[blink-dev\] Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13517.html) *(mail-archive.com)*
  > We anticipate seeing an ecosystem of such polyfills grow as more developers experiment with this API. WebView application risks Does this intent deprecate or change behavior of existing APIs, such that it has potentially high risk for Android WebView...
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13712.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Language Detector API · &#x27;Ashley Newson&#x27; via blink-dev Thu, 15 May 2025 07:11:29 -0700 · Hi folks, I see that the Language Detection API blink feature has been flipp...
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13720.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Language Detector API · &#x27;Christine Hollingsworth&#x27; via blink-dev Fri, 16 May 2025 08:31:49 -0700 · Hi Ashley, thank you for bringing this to our attention! This API ...
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13721.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; Activation &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; This feature w...
- [\[November 2026 Latest\] Chrome 157 Released! What's New? A Thorough Guide to 213 Security Fixes, Android Text Input, Improved Translation, New CSS for Engineers, and On-Device AI!｜P.E.Jp](https://note.com/vast_flax7410/n/n29cff09ed2e2?hl=en) *(note.com · 2026-11-05T20:33:11)*
  > For engineers: &lt;strong&gt;Support for &quot;Language Detector API (on-device AI language detection)&quot; on Android, HTML-in-canvas, and expanded features for the Sanitizer API&lt;/strong&gt;.
- [What’s New in Google Chrome 157? Features and Security Fixes](https://windows101tricks.com/google-chrome) *(windows101tricks.com · 2026-11-07T16:16:47)*
  > The most notable user-facing platform addition is the Language Detector API on Android. It &lt;strong&gt;allows compatible websites to identify text languages using an on-device machine learning model, with offline support when the required model is instal...
- [Intent to Experiment: Language Detector API](https://groups.google.com/a/chromium.org/g/blink-dev/c/XTy-FmWjW3g) *(groups.google.com · 2024-08-15T00:00:00)*
  > This API will likely frequently be used in concert with the translator API (https://chromestatus.com/feature/5172811302961152). Our current implementation is tied up with the browser&#x27;s built-in language detection, which runs on the main thread.
- [Get started with built-in AI  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/get-started) *(developer.chrome.com · 2024-05-20T00:00:00)*
  > The Translator and Language Detector APIs use expert models.
- [LanguageDetector interface - WebIDLpedia](https://dontcallmedom.github.io/webidlpedia/names/LanguageDetector.html) *(dontcallmedom.github.io)*
  > \[Exposed=Window, SecureContext\] interface LanguageDetector { static Promise&lt;LanguageDetector&gt; create( optional LanguageDetectorCreateOptions options = {} ); static Promise&lt;Availability&gt; availability( optional LanguageDetectorCreateCoreOpt...
- [Detect languages with the Language Detector API - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/languagedetector-api) *(learn.microsoft.com · 2026-06-01T00:00:00)*
  > Creating a session instructs the browser to load the language detection model in memory, so that the model can be used. Before you can detect the language, create a new session by using the LanguageDetector.create() method:
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13595.html) *(mail-archive.com)*
  > False Measurement kV8AILanguageDetector\_Detect\_Method Estimated milestones Shipping on desktop 137 Origin trial desktop first 130 Origin trial desktop last 135 Origin trial extension 1 end milestone 138 DevTrial on desktop 129 Origin trial Android fi...
- [Built-in AI APIs  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.google.cn/docs/ai/built-in-apis) *(developer.chrome.google.cn · 2024-09-12T00:00:00)*
  > The Language Detector API is &lt;strong&gt;available from Chrome 138 stable&lt;/strong&gt;. You can use this API to detect the language of input text.
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13520.html) *(mail-archive.com)*
  > &gt; &gt; False &gt; &gt; Measurement &gt; &gt; kV8AILanguageDetector\_Detect\_Method &gt; &gt; Estimated milestones &gt; &gt; Shipping on desktop &gt; &gt; 137 &gt; &gt; Origin trial desktop first &gt; &gt; 130 &gt; &gt; Origin trial desktop last &gt;...
- [Re: \[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13549.html) *(mail-archive.com)*
  > Hi, I see that Mozilla has published an explainer &lt;https://github.com/mozilla/explainers/blob/main/translation.md&gt; for an (alternate?) translation API. I realize that their explainer may not cover language detection, but language detection is p...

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
- [\[blink-dev\] Re: Intent to Ship: Language Detector API](https://www.mail-archive.com/blink-dev@chromium.org/msg13525.html) *(mail-archive.com)* *(Cites: `https://github.com/webmachinelearning/translation-api`)*
  > \[blink-dev\] Re: Intent to Ship: Language Detector API Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Language Detector API Deepti Bogadi Mon, 28 Apr 2025 16:35:00 -0700 Hi Alex, Overall we have received positive feedb...
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > translation-api/index.bs at main · webmachinelearning/translation-api · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. Yo...
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > The event is a ProgressEvent whose loaded property is between 0 and 1, and whose total property is always 1. (The exact number of total or downloaded bytes are not exposed; see the discussion in webmachinelearning/writing-assistance-apis is...
- [Web Translator API \| Hacker News](https://news.ycombinator.com/item?id=44374748) *(news.ycombinator.com · 2025-06-28T05:38:52)* *(Cites: `https://webmachinelearning.github.io/translation-api`)*
  > const translator = await Translator.create({ sourceLanguage: &#x27;en&#x27;, targetLanguage: &#x27;fr&#x27;, }); · await translator.translate(&#x27;Where is the next bus stop, please?&#x27;);

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs) *(developer.mozilla.org)*
- [LanguageDetector - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector) *(developer.mozilla.org)*
- [Updates for Chrome 157 beta by Elchi3 · Pull Request #30893 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30893) *(github.com)*
- [translation-api/index.bs at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/index.bs) *(github.com)*
- [GitHub - michaelwasserman/translation-api: 🌏 A proposal for translator and language detector APIs · GitHub](https://github.com/michaelwasserman/translation-api) *(github.com)*
- [LanguageDetector: detect() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/detect) *(developer.mozilla.org)*
- [Using the Translator and Language Detector APIs - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Translator_and_Language_Detector_APIs/Using) *(developer.mozilla.org)*
- [LanguageDetector: create() static method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetector/create_static) *(developer.mozilla.org)*
- [translation-api/README.md at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/README.md) *(github.com)*
- [translation-api/security-privacy-questionnaire.md at main · webmachinelearning/translation-api · GitHub](https://github.com/webmachinelearning/translation-api/blob/main/security-privacy-questionnaire.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/languagedetector-api.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/languagedetector-api.md) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/built-in-ai/language-detection.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/built-in-ai/language-detection.md) *(github.com)*
- [Chrome built-in AI feature status · Issue #3982 · chromiumembedded/cef · GitHub](https://github.com/chromiumembedded/cef/issues/3982) *(github.com)*
- [GitHub - SrPio/local-translate: Private, on-device translation for Chrome using the built-in Translator API. No servers, no API keys. · GitHub](https://github.com/SrPio/local-translate) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 12 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/5087964794322944" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/webmachinelearning/translation-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/translation-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Language Detector API on Android" API` — *Core feature API query* (2 returned)
  - `"Language Detector API on Android" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"privacy-preserving" OR "offline-capable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Language Detector API on Android" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Language Detector API on Android" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"Language Detector API" AND ("Chrome for Android" OR "Clank") AND (tutorial OR guide OR "explainer")` — *Searches for developer guides, blog posts, and tutorials introducing the Language Detector API on mobile Chrome.* (8 returned)
  - `("ai.languageDetector" OR "LanguageDetector") AND ("detect" OR "create") AND ("JavaScript" OR "WebIDL")` — *Discovers real-world code snippets, API usage patterns, and WebIDL specifications for browser-based language detection.* (8 returned)
  - `"Language Detector API" AND ("Intent to Ship" OR "Chromium status" OR "Chrome Platform Status")` — *Tracks platform status updates, Intent to Ship discussions, and browser rollout announcements for Android.* (8 returned)
  - `("Language Detector API" OR "translation-api") AND ("offline" OR "privacy") AND (site:github.com OR site:news.ycombinator.com OR site:reddit.com)` — *Finds developer feedback, privacy considerations, and community discussions around on-device language detection.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 2 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 6 result(s) found — **0 verified relevant**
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
