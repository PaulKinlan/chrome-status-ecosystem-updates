# Prompt API Sampling Mode

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Allows developers to configure language model output variety and creativity in the Prompt API using high-level samplingMode presets. Instead of exposing raw numerical parameters like topK and temperature that vary unpredictably across models, developers can choose semantic presets ranging from "most-predictable" for deterministic extraction to "most-creative" for open-ended brainstorming. The browser maps these presets to optimal sampling hyperparameters for the underlying model, providing developers with reliable response tuning while preserving cross-browser interoperability.  enum LanguageModelSamplingMode {   "most-predictable",      // For strict consistency/factual extraction   "predictable",           // For highly focused outputs   "slightly-predictable",  // For moderately focused, consistent outputs   "balanced",              // The default state for standard prompting   "slightly-creative",     // For moderately varied, expressive outputs   "creative",              // For tasks favoring variety over strict facts   "most-creative"          // For maximum token diversity and brainstorming };  This feature is an enhancement of the Prompt API (https://chromestatus.com/feature/5134603979063296).

### Motivation

Web developers using the Prompt API often need to steer response variance to match their task, such as deterministic decoding for structured data extraction, classification, and tool calling, or higher output diversity for open-ended drafting and brainstorming. Raw numerical hyperparameters (\`temperature\` and \`topK\`) were excluded from the initial Prompt API launch due to cross-browser and cross-model interoperability concerns raised during TAG review (https://github.com/w3ctag/design-reviews/issues/1093), leaving web applications with no way to tune output variability beyond default session behavior.  \`samplingMode\` bridges this gap with seven semantic presets (\`"most-predictable"\` through \`"most-creative"\`) that express developer intent without coupling web code to a single model's hyperparameter scale. User agents map each preset to model-specific sampling configurations and can apply mode-specific inference optimizations (such as greedy speculative decoding in \`"most-predictable"\` sessions).   Live interactive demo: https://isaacahouma.github.io/prompt-api-sampling-presets/

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 330 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Prompt API Sampling Mode ships enabled by default in Chrome 160, replacing model-specific scalar parameters (\`temperature\` and \`topK\`) with seven semantic presets ranging from \`"most-predictable"\` to \`"most-creative"\` in accordance with W3C TAG guidance. While Chromium continues to advance on-device Web AI capabilities, Mozilla and WebKit maintain negative and opposing positions on the parent Prompt API over cross-engine interoperability, portability, and privacy concerns.

### Recommendations
- Actionable Advice: Web development teams building on-device AI features should use \`samplingMode\` as a progressive enhancement, verifying \`LanguageModel\` support before session creation and maintaining server-side LLM fallbacks for unsupported engines. Use \`"most-predictable"\` or \`"predictable"\` for structured JSON output or entity classification, while avoiding legacy model-specific \`temperature\` or \`topK\` properties.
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

- [chromestatus.com](https://chromestatus.com/feature/5134603979063296) *(chromestatus.com)*
  > The \*\*Prompt API Sampling Mode\*\* is an enhancement to the Web Platform’s built-in AI Prompt API
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/VPTW2uuRKx4) *(groups.google.com)*
  > The \*\*Prompt API Sampling Mode\*\* is an enhancement to the Web Platform’s built-in AI Prompt API Instead of requiring web developers to manually calibrate raw, model-specific numerical parameters such as \`temperature\`, \`topK\`, or \`topP\` (which behave ...
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > Instead of requiring web developers to manually calibrate raw, model-specific numerical parameters such as \`temperature\`, \`topK\`, or \`topP\` (which behave unpredictably when moving across different AI model architectures or browser engines), this feat...
- [web-ai-sdk.dev](https://web-ai-sdk.dev/docs/guides/prompt) *(web-ai-sdk.dev)*
  > Developers pass a \`samplingMode\` parameter to \`LanguageModel.create()\` or \`LanguageModel.availability()\` using seven standard enum values \*\*\`web-ai-sdk\` (Open Source SDK Wrapper)\*\*
- [thinktecture.com](https://labs.thinktecture.com/local-small-language-models-in-the-browser-a-first-glance-at-chromes-built-in-ai-and-prompt-api-with-gemini-nano) *(labs.thinktecture.com)*
  > \| \*\*Data Extraction & Form Filling\*\* \| \`"most-predictable"\` \| Guarantees deterministic greedy decoding with minimal variance, crucial when extracting entities or generating JSON schemas
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to Experiment\] Prompt API Samplin...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Wed, 19 Aug 2026 09:53:55 -07...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 Aug 2026 10:18:19 -0700 Hi the...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Contact emails \[email&#160;protect...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Fri, 21 Aug 2026 10:1...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16477.html) *(mail-archive.com)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Dr-Tarek Mohamed Thu, 07 May 2026 06:09:41 -0700 Thanks for the update S...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16250.html) *(mail-archive.com)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Mike Taylor Wed, 01 Apr 2026 16:42:08 -0700 LGTM to experiment from M148...
- [Prompt API: Sampling Mode Presets Studio](https://isaacahouma.github.io) *(isaacahouma.github.io)*
  > 💡 Hyperparameter Abstraction: Under the W3C Prompt API specification, samplingMode deliberately abstracts away model-specific hyperparameters (such as temperature, top-k, and top-p).
- [\[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18060.html) *(mail-archive.com)*
  > Automated testing of sampling parameter effects on probabilistic model response is not readily feasible; instead we conduct rounds of evaluations on configuration updates. Flag name on about://flags prompt-api-sampling-mode Finch feature name AIPromp...
- [\[blink-dev\] Intent to Ship: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17968.html) *(mail-archive.com)*
  > User agents map each preset to model-specific sampling configurations and can apply mode-specific inference optimizations (such as greedy speculative decoding in \`&quot;most-predictable&quot;\` sessions). Live interactive demo: https://isaacahouma.git...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18075.html) *(mail-archive.com)*
  > /Web developers/: Positive (https://github.com/webmachinelearning/prompt-api/issues/203#issuecomment-4676828673) Relative to the current shipped baseline (no sampling control on the web, since raw temperature and topK were excluded per TAG guidance),...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17249.html) *(mail-archive.com)*
  > &lt;strong&gt;We will use this data and &gt; developer feedback to conduct more concerted medium-term mode evaluations&lt;/strong&gt;. &gt; Specifically, we want to evaluate developer adoption of this expanded &gt; spectrum, and validate that the new granularity...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to Experiment\] Prompt A...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Wed, 19 Aug 2026 09...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 Aug 2026 10:18:19 -0...
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Contact emails \[email&#1...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Fri, 21 Aug...
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com · 2026-11-07T13:07:54)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance setti...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16477.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Dr-Tarek Mohamed Thu, 07 May 2026 06:09:41 -0700 Thanks for th...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Mike Taylor Wed, 01 Apr 2026 16:42:08 -0700 LGTM to experiment...

## 📚 Platform Documentation & Specifications

- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*
- [Update spec algorithms to include samplingMode by isaacahouma · Pull Request #218 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/218) *(github.com)*
- [Other Spec Review: Prompt API Sampling Mode · Issue #1308 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1308) *(github.com)*
- [GitHub - webmachinelearning/prompt-api: 💬 A proposal for a web API for prompting browser-provided language models · GitHub](https://github.com/webmachinelearning/prompt-api?tab=readme-ov-file) *(github.com)*
- [GitHub - isaacahouma/IsaacAhouma.github.io: Github Pages template for academic personal websites, forked from mmistakes/minimal-mistakes · GitHub](https://github.com/isaacahouma/IsaacAhouma.github.io) *(github.com)*
- [Consider adding a "fastest" LanguageModelSamplingMode value · Issue #219 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/219) *(github.com)*
- [Proposal: Introduce Categorical Sampling Modes for the Prompt API · Issue #203 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/203) *(github.com)*
- [Give samplingMode precedence over legacy topK and temperature by isaacahouma · Pull Request #225 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/225) *(github.com)*
- [Remove experimental labels from samplingMode in spec and explainer by isaacahouma · Pull Request #226 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/226) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/6325545693478912" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/webmachinelearning/prompt-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/prompt-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Prompt API Sampling Mode" API` — *Core feature API query* (8 returned)
  - `"Prompt API Sampling Mode" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `""most-predictable"" OR ""most-creative"" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Prompt API Sampling Mode" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Prompt API Sampling Mode" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Prompt API" "samplingMode" OR "sampling presets" tutorial OR guide` — *Finds developer guides and blog posts explaining how to use samplingMode presets in the Prompt API.* (8 returned)
  - `"LanguageModelSamplingMode" OR "samplingMode" "most-predictable" OR "most-creative"` — *Searches for JS and WebIDL code examples implementing the samplingMode enum presets.* (8 returned)
  - `site:github.com/webmachinelearning/prompt-api OR site:github.com/w3ctag/design-reviews "samplingMode" OR "sampling parameters"` — *Tracks W3C WebML working group and TAG design discussions around sampling preset standardization.* (8 returned)
  - `"Prompt API" "samplingMode" OR "temperature" OR "topK" Chrome "built-in AI"` — *Discovers community feedback comparing high-level sampling presets against traditional raw hyperparameters like topK and temperature.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 6 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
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
