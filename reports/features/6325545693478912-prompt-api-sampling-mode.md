# Prompt API Sampling Mode

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Allows developers to configure language model output variety and creativity in the Prompt API using high-level samplingMode presets. Instead of exposing raw numerical parameters like topK and temperature that vary unpredictably across models, developers can choose semantic presets ranging from "most-predictable" for deterministic extraction to "most-creative" for open-ended brainstorming. The browser maps these presets to optimal sampling hyperparameters for the underlying model, providing developers with reliable response tuning while preserving cross-browser interoperability.  enum LanguageModelSamplingMode {   "most-predictable",      // For strict consistency/factual extraction   "predictable",           // For highly focused outputs   "slightly-predictable",  // For moderately focused, consistent outputs   "balanced",              // The default state for standard prompting   "slightly-creative",     // For moderately varied, expressive outputs   "creative",              // For tasks favoring variety over strict facts   "most-creative"          // For maximum token diversity and brainstorming };  This feature is an enhancement of the Prompt API (https://chromestatus.com/feature/5134603979063296).

### Motivation

Web developers using the Prompt API often need to steer response variance to match their task, such as deterministic decoding for structured data extraction, classification, and tool calling, or higher output diversity for open-ended drafting and brainstorming. Raw numerical hyperparameters (\`temperature\` and \`topK\`) were excluded from the initial Prompt API launch due to cross-browser and cross-model interoperability concerns raised during TAG review (https://github.com/w3ctag/design-reviews/issues/1093), leaving web applications with no way to tune output variability beyond default session behavior.  \`samplingMode\` bridges this gap with seven semantic presets (\`"most-predictable"\` through \`"most-creative"\`) that express developer intent without coupling web code to a single model's hyperparameter scale. User agents map each preset to model-specific sampling configurations and can apply mode-specific inference optimizations (such as greedy speculative decoding in \`"most-predictable"\` sessions).   Live interactive demo: https://isaacahouma.github.io/prompt-api-sampling-presets/

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 350 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Prompt API Sampling Mode replaces raw, model-dependent hyperparameter values like temperature and topK with seven semantic presets ranging from 'most-predictable' to 'most-creative'. Designed in direct response to W3C TAG feedback on cross-model interoperability, the feature enables browser engines to map intent to model-specific inference logic without tightly coupling web code to a single LLM scale. While Chrome and Edge continue advancing built-in AI features, overall engine consensus remains fragmented due to broader concerns over built-in model APIs.

### Recommendations
- Actionable Advice: Development teams using Chrome's built-in AI should migrate away from legacy topK and temperature options to use the samplingMode enum parameter on session creation. Because built-in model APIs remain limited to Chromium browsers, implementations should be structured strictly as progressive enhancements backed by cloud LLM fallbacks.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."
- Standards Activity (Mozilla): Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [ML Prompt API](https://github.com/WebKit/standards-positions/issues/495) [closed]
- **Mozilla:** [Prompt API](https://github.com/mozilla/standards-positions/issues/1213) [closed]
- **W3C TAG:** [Other Spec Review: Prompt API Sampling Mode](https://github.com/w3ctag/design-reviews/issues/1308) [open]

## Web-features Group

*group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 2 other ChromeStatus features*

- Results of the web-features group `languagemodel` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagemodel) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.000002% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/420))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/1213)) · concerns: `interoperability`
- **WebKit:** oppose ([standards position](https://github.com/WebKit/standards-positions/issues/495)) · concerns: `interoperability`, `privacy`, `portability`

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6325545693478912?gate=5196120807571456) *(chromestatus.com)*
  > The \*\*Prompt API Sampling Mode\*\* feature introduces semantic presets (\`LanguageModelSamplingMode\`) to control the variance and creativity of AI outputs in the browser's built-in Prompt API Instead of exposing raw numerical hyperparameters like \`tempe...
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > \*\*Implementation Details:\*\* \*The Prompt API\* guide on Chrome for Developers highlights that web applications should use the \`samplingMode\` parameter on \`LanguageModel.create()\`, whereas legacy extensions and internal debugging flags retained \`topK\` a...
- [web-ai-sdk.dev](https://web-ai-sdk.dev/docs/guides/prompt) *(web-ai-sdk.dev)*
  > \*\*Modern Web AI SDKs (\`@web-ai-sdk/prompt\`):\*\* Third-party developer libraries and abstraction layers have integrated \`samplingMode\` directly into helper wrappers like \`ask()\` and \`createSession()\`, allowing web applications to declare intent cleanly...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to Experiment\] Prompt API Samplin...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Wed, 19 Aug 2026 09:53:55 -07...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Contact emails \[email&#160;protect...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 Aug 2026 10:18:19 -0700 Hi the...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Fri, 21 Aug 2026 10:1...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16477.html) *(mail-archive.com)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Dr-Tarek Mohamed Thu, 07 May 2026 06:09:41 -0700 Thanks for the update S...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16250.html) *(mail-archive.com)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Mike Taylor Wed, 01 Apr 2026 16:42:08 -0700 LGTM to experiment from M148...
- [Prompt API: Sampling Mode Presets Studio](https://isaacahouma.github.io) *(isaacahouma.github.io)*
  > Web applications code to durable ... active model architecture. ... Ready to copy and execute directly in your browser DevTools Console or web application. ...
- [\[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18060.html) *(mail-archive.com)*
  > &lt;strong&gt;Replacing raw&lt;/strong&gt; &lt;strong&gt;parameters with semantic samplingMode presets&lt;/strong&gt; lets each browser map the · developer&#x27;s intent to appropriate model-specific sampling configurations.
- [\[blink-dev\] Intent to Ship: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17968.html) *(mail-archive.com)*
  > We adopted TAG guidance by &lt;strong&gt;replacing raw hyperparameters with samplingMode presets&lt;/strong&gt;, which enable user agents to map semantic developer intent to model-specific sampling configurations.
- [Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18075.html) *(mail-archive.com)*
  > Adoption Examples: &lt;strong&gt;Origin Trial partners (production e-commerce platforms, merchant website builders, and shopping extensions) and open-source projects rely on most-predictable&lt;/strong&gt; and
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17249.html) *(mail-archive.com)*
  > Specifically, we want to &lt;strong&gt;evaluate developer adoption&lt;/strong&gt; of this expanded · spectrum, and validate that the new granularity effectively covers the
- [Re: \[blink-dev\] Intent to Ship: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18095.html) *(mail-archive.com)*
  > We adopted TAG guidance by &lt;strong&gt;replacing raw &gt;&gt;&gt;&gt; hyperparameters with samplingMode presets, which enable user agents to map &gt;&gt;&gt;&gt; semantic developer intent to model-specific sampling&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18103.html) *(mail-archive.com)*
  > &lt;strong&gt;75% of real world tuned usage&lt;/strong&gt;), the main long term compat risk is if · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: Prompt API Sampling Mode · Alex Russell Wed…
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16741.html) *(mail-archive.com)*
  > The first implementation adds &lt;strong&gt;temperature and topK&lt;/strong&gt; &gt; parameters. Here are the changes happening ... temperature, and topk surfaces are unavailable from web page contexts.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to Experiment\] Prompt A...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Wed, 19 Aug 2026 09...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Contact emails \[email&#1...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 Aug 2026 10:18:19 -0...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Fri, 21 Aug...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16477.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Dr-Tarek Mohamed Thu, 07 May 2026 06:09:41 -0700 Thanks for th...
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com · 2026-11-07T13:07:54)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance setti...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Mike Taylor Wed, 01 Apr 2026 16:42:08 -0700 LGTM to experiment...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/LanguageModel) *(developer.mozilla.org)*
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*
- [Update spec algorithms to include samplingMode by isaacahouma · Pull Request #218 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/218) *(github.com)*
- [GitHub - isaacahouma/IsaacAhouma.github.io: Github Pages template for academic personal websites, forked from mmistakes/minimal-mistakes · GitHub](https://github.com/isaacahouma/IsaacAhouma.github.io) *(github.com)*
- [GitHub - webmachinelearning/prompt-api: 💬 A proposal for a web API for prompting browser-provided language models · GitHub](https://github.com/webmachinelearning/prompt-api?tab=readme-ov-file) *(github.com)*
- [Proposal: Introduce Categorical Sampling Modes for the Prompt API · Issue #203 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/203) *(github.com)*
- [Other Spec Review: Prompt API Sampling Mode · Issue #1308 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1308) *(github.com)*
- [Consider adding a "fastest" LanguageModelSamplingMode value · Issue #219 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/219) *(github.com)*
- [GitHub - auraecosystem/webmachinelearning · GitHub](https://github.com/auraecosystem/webmachinelearning) *(github.com)*
- [\[Tag Review\] - Interoperable model parameters · Issue #170 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/170) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/6325545693478912" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/webmachinelearning/prompt-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/prompt-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Prompt API Sampling Mode" API` — *Core feature API query* (8 returned)
  - `"Prompt API Sampling Mode" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `""most-predictable"" OR ""most-creative"" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Prompt API Sampling Mode" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Prompt API Sampling Mode" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Prompt API" "samplingMode" OR "LanguageModelSamplingMode" tutorial OR guide` — *Searches for developer tutorials and guides explaining how to use samplingMode presets in the Prompt API.* (8 returned)
  - `"LanguageModelSamplingMode" OR "samplingMode" site:github.com OR site:webmachinelearning.github.io` — *Finds WebIDL spec definitions and JavaScript code implementation examples of Prompt API sampling modes.* (8 returned)
  - `"Prompt API" "samplingMode" OR "most-predictable" OR "most-creative" Chrome status OR intent to ship` — *Tracks browser vendor announcements, Chrome status updates, and feature adoption for Prompt API sampling presets.* (8 returned)
  - `"Prompt API" "samplingMode" OR "temperature" OR "topK" TAG OR issue OR design review` — *Discovers W3C TAG design reviews, GitHub issue discussions, and developer feedback around sampling parameters versus preset modes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 5 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 7 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "languagemodel", shared with 2 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "languagemodel": no stable pass rate for Chrome yet*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 11 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6325545693478912)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6325545693478912)
- [Specification](https://webmachinelearning.github.io/prompt-api)
- [Chromium Tracking Bug](https://issues.chromium.org/573612811)
