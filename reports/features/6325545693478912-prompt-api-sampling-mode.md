# Prompt API Sampling Mode

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Allows developers to configure language model output variety and creativity in the Prompt API using high-level samplingMode presets. Instead of exposing raw numerical parameters like topK and temperature that vary unpredictably across models, developers can choose semantic presets ranging from "most-predictable" for deterministic extraction to "most-creative" for open-ended brainstorming. The browser maps these presets to optimal sampling hyperparameters for the underlying model, providing developers with reliable response tuning while preserving cross-browser interoperability.  enum LanguageModelSamplingMode {   "most-predictable",      // For strict consistency/factual extraction   "predictable",           // For highly focused outputs   "slightly-predictable",  // For moderately focused, consistent outputs   "balanced",              // The default state for standard prompting   "slightly-creative",     // For moderately varied, expressive outputs   "creative",              // For tasks favoring variety over strict facts   "most-creative"          // For maximum token diversity and brainstorming };  This feature is an enhancement of the Prompt API (https://chromestatus.com/feature/5134603979063296).

### Motivation

Web developers using the Prompt API often need to steer response variance to match their task, such as deterministic decoding for structured data extraction, classification, and tool calling, or higher output diversity for open-ended drafting and brainstorming. Raw numerical hyperparameters (\`temperature\` and \`topK\`) were excluded from the initial Prompt API launch due to cross-browser and cross-model interoperability concerns raised during TAG review (https://github.com/w3ctag/design-reviews/issues/1093), leaving web applications with no way to tune output variability beyond default session behavior.  \`samplingMode\` bridges this gap with seven semantic presets (\`"most-predictable"\` through \`"most-creative"\`) that express developer intent without coupling web code to a single model's hyperparameter scale. User agents map each preset to model-specific sampling configurations and can apply mode-specific inference optimizations (such as greedy speculative decoding in \`"most-predictable"\` sessions).   Live interactive demo: https://isaacahouma.github.io/prompt-api-sampling-presets/

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 440 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The Prompt API Sampling Mode replaces erratic raw numerical parameters like temperature and top-K with seven standardized semantic presets (ranging from 'most-predictable' to 'most-creative') to tune on-device language models. While Chromium advances the feature into default availability for Chrome 160 with backing from Microsoft Edge, it remains a single-engine experiment on the broader web. Overall consensus is deeply divided, as major non-Chromium browser vendors remain opposed to built-in prompt surfaces due to unresolved cross-engine interoperability and portability issues.

### Recommendations
- Actionable Advice: Treat the built-in Prompt API strictly as an optional progressive enhancement, guarding all invocations behind feature and availability checks while maintaining cloud-based API or WebGPU/WASM fallbacks. Web teams migrating existing Chrome trial code should drop deprecated raw hyperparameter knobs like temperature and adopt semantic presets like 'most-predictable' for deterministic workloads.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @michaelwasserman: "Thank you, @hober; we appreciate your consideration and for the opportunity to discuss these concerns. I’d like to respond with some thoughts and ques..."
- Standards Activity (Mozilla): Latest discussion from @michaelwasserman: "Chrome Prompt API folks have sent a \[blink-dev I2S\](https://groups.google.com/a/chromium.org/g/blink-dev/c/iR6R7-nQeHI) with some \[updated thoughts\](h..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [ML Prompt API](https://github.com/WebKit/standards-positions/issues/495) [closed]
- **Mozilla:** [Prompt API](https://github.com/mozilla/standards-positions/issues/1213) [closed]
- **W3C TAG:** [Other Spec Review: Prompt API Sampling Mode](https://github.com/w3ctag/design-reviews/issues/1308) [open]

## Web-features Group

*group-level data: web-features [`languagemodel`](https://webstatus.dev/features/languagemodel), shared with 3 other ChromeStatus features*

- Results of the web-features group `languagemodel` on [wpt.fyi](https://wpt.fyi/results?q=feature:languagemodel) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.000002% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/420))
- **Mozilla:** negative ([standards position](https://github.com/mozilla/standards-positions/issues/1213)) · concerns: `interoperability`
- **WebKit:** oppose ([standards position](https://github.com/WebKit/standards-positions/issues/495)) · concerns: `interoperability`, `privacy`, `portability`

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/VPTW2uuRKx4) *(groups.google.com)*
  > The \*\*Prompt API Sampling Mode\*\* (\`LanguageModelSamplingMode\`) is a standard enhancement to the Web Platform’s Built-in Prompt API \*\*Source:\*\* Chromium Blink-dev (\*Intent to Ship: Prompt API Sampling Mode\*) & W3C TAG Review (#1308 / #1093)
- [etiennenoel.com](https://ai.etiennenoel.com/prompt-api) *(ai.etiennenoel.com)*
  > The \*\*Prompt API Sampling Mode\*\* (\`LanguageModelSamplingMode\`) is a standard enhancement to the Web Platform’s Built-in Prompt API Numerical options (\`topK\`, \`temperature\`) and \`LanguageModel.params()\` are formally restricted and deprecated outside o...
- [exploractical.com](https://exploractical.com/blog/2026/token-kettle) *(exploractical.com)*
  > Rather than exposing model-specific numerical knobs like \`temperature\` and \`topK\`, which behave inconsistently across diverse client hardware and model architectures, the API introduces \*\*seven semantic presets\*\* \*\*The "Interoperability Heat Crisis":...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/fd8bd3fe8b1a3b469bf72414702aabd056e2c691) *(chromium.googlesource.com)*
  > The underlying user agent maps these descriptive presets to optimal sampling parameters for whatever local model is running (e.g., Gemini Nano in Chromium)
- [The Prompt API  \|  AI in Chrome  \|  Chrome for Developers](https://developer.chrome.com/docs/ai/prompt-api) *(developer.chrome.com)*
  > \*\*Article:\*\* \*The Prompt API \| AI in Chrome\* Numerical options (\`topK\`, \`temperature\`) and \`LanguageModel.params()\` are formally restricted and deprecated outside of Chrome Extensions
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/CcmbK3X2bZQ/m/dVY-wkS4DAAJ) *(groups.google.com)*
  > \*\*Key Details:\*\* Google championed this change following W3C Technical Architecture Group (TAG) review guidance concerning "Interoperable model parameters
- [exploractical.com](https://exploractical.com) *(exploractical.com)*
  > \*\*The "Interoperability Heat Crisis":\*\* This technical deep-dive discusses why numerical temperature values fail in cross-browser web specifications
- [web-ai-sdk.dev](https://web-ai-sdk.dev/docs/packages/prompt) *(web-ai-sdk.dev)*
  > \*\*Adoption:\*\* Independent wrapper SDKs have implemented first-class support for \`samplingMode\` When calling helper functions like \`ask()\` or \`createSession()\`, developers can pass high-level intents alongside \`responseConstraint\` (JSON Schema / RegEx...
- [web-ai-sdk.dev](https://web-ai-sdk.dev/docs/guides/prompt) *(web-ai-sdk.dev)*
  > When calling helper functions like \`ask()\` or \`createSession()\`, developers can pass high-level intents alongside \`responseConstraint\` (JSON Schema / RegEx constraints) to ensure consistent execution
- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Contact emails \[email&#160;protect...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to Experiment\] Prompt API Samplin...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Wed, 19 Aug 2026 09:53:55 -07...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 Aug 2026 10:18:19 -0700 Hi the...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18075.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Daniel Bratell Wed, 25 Nov 2026 07:51:12 -0800 LGTM to extend the origin...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16250.html) *(mail-archive.com)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Mike Taylor Wed, 01 Apr 2026 16:42:08 -0700 LGTM to experiment from M148...
- [Prompt API: Sampling Mode Presets Studio](https://isaacahouma.github.io) *(isaacahouma.github.io)*
  > Hyperparameter Abstraction: Under the W3C Prompt API specification, &lt;strong&gt;samplingMode deliberately abstracts away model-specific hyperparameters&lt;/strong&gt; (such as temperature, top-k, and top-p).
- [\[blink-dev\] Intent to Ship: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17968.html) *(mail-archive.com)*
  > We adopted TAG guidance by &lt;strong&gt;replacing raw hyperparameters with samplingMode presets&lt;/strong&gt;, which enable user agents to map semantic developer intent to model-specific sampling configurations.
- [\[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18060.html) *(mail-archive.com)*
  > &lt;strong&gt;Replacing raw&lt;/strong&gt; &lt;strong&gt;parameters with semantic samplingMode presets&lt;/strong&gt; lets each browser map the · developer&#x27;s intent to appropriate model-specific sampling configurations.
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17253.html) *(mail-archive.com)*
  > Specifically, we want to &lt;strong&gt;evaluate developer adoption&lt;/strong&gt; of this expanded spectrum, and validate that the new granularity effectively covers the previously identified dead zones.
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17250.html) *(mail-archive.com)*
  > Specifically, we want to &lt;strong&gt;evaluate developer adoption of this expanded&lt;/strong&gt; &gt;&gt; spectrum, and validate that the new granularity effectively covers the &gt;&gt; previously identified dead zones.
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17249.html) *(mail-archive.com)*
  > Specifically, we want to &lt;strong&gt;evaluate developer adoption&lt;/strong&gt; of this expanded · spectrum, and validate that the new granularity effectively covers the
- [Re: \[blink-dev\] Intent to Ship: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18163.html) *(mail-archive.com)*
  > We adopted TAG guidance by &lt;strong&gt;replacing &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; raw &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; hyperparameters with samplingMode presets&lt;/strong&gt;, which enable user agents to &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; map &gt;&gt;&gt;&gt;&g...
- [Appendix A — Browser AI Field Guide: Setup, APIs, States, Diagnostics and Configuration - Programmer.ie: Modern AI programming](https://www.programmer.ie/books/browser-ai-from-first-principles/25-appendix) *(programmer.ie · 2026-09-07T23:00:00)*
  > Key: &lt;strong&gt;samplingMode&lt;/strong&gt;; Where: Enrolled web experiments; Purpose: Semantic sampling policy; Important note: Not available on ordinary pages by default

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16245.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Deepti Bogadi Wed, 01 Apr 2026 12:47:58 -0700 Contact emails \[email&#1...
- [\[Intent to Experiment\] Prompt API Sampling Parameters](https://groups.google.com/a/chromium.org/g/blink-dev/c/4KvH5XEBYtE) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[Intent to Experiment\] Prompt API Sampling Parameters Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; \[Intent to Experiment\] Prompt A...
- [\[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17233.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters 'Isaac Ahouma' via blink-dev Wed, 19 Aug 2026 09...
- [Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg17243.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Continue Experimenting: Prompt API Sampling Parameters Mike Taylor Thu, 20 Aug 2026 10:18:19 -0...
- [Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode](http://www.mail-archive.com/blink-dev@chromium.org/msg18075.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Prompt API Sampling Mode Daniel Bratell Wed, 25 Nov 2026 07:51:12 -0800 LGTM to extend ...
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com · 2026-11-07T13:07:54)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > \[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance setti...
- [Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters](http://www.mail-archive.com/blink-dev@chromium.org/msg16250.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6325545693478912`)*
  > Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Skip to site navigation (Press enter) Re: \[blink-dev\] \[Intent to Experiment\] Prompt API Sampling Parameters Mike Taylor Wed, 01 Apr 2026 16:42:08 -0700 LGTM to experiment...

## 📚 Platform Documentation & Specifications

- [Other Spec Review: Prompt API Sampling Mode · Issue #1308 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1308) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Prompt_API) *(developer.mozilla.org)*
- [\[platform-watch\] Chrome 160: Prompt API samplingMode enabled by default (tone check becomes greedy for all users) · Issue #63 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/issues/63) *(github.com)*
- [GitHub - isaacahouma/prompt-api-sampling-presets: Interactive playground, repeatability testbed, and performance benchmark for Chromium Prompt API samplingMode presets. · GitHub](https://github.com/isaacahouma/prompt-api-sampling-presets) *(github.com)*
- [Update spec algorithms to include samplingMode by isaacahouma · Pull Request #218 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/pull/218) *(github.com)*
- [GitHub - isaacahouma/IsaacAhouma.github.io: Github Pages template for academic personal websites, forked from mmistakes/minimal-mistakes · GitHub](https://github.com/isaacahouma/IsaacAhouma.github.io) *(github.com)*
- [GitHub - webmachinelearning/prompt-api: 💬 A proposal for a web API for prompting browser-provided language models · GitHub](https://github.com/webmachinelearning/prompt-api?tab=readme-ov-file) *(github.com)*
- [prompt-api/README.md at main · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/blob/main/README.md) *(github.com)*
- [Proposal: Introduce Categorical Sampling Modes for the Prompt API · Issue #203 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/203) *(github.com)*
- [Consider adding a "fastest" LanguageModelSamplingMode value · Issue #219 · webmachinelearning/prompt-api · GitHub](https://github.com/webmachinelearning/prompt-api/issues/219) *(github.com)*
- [Create prompt-api.html.md with detailed Prompt API docs by auraecosystem · Pull Request #1 · auraecosystem/scientists · GitHub](https://github.com/auraecosystem/scientists/pull/1) *(github.com)*
- [Update prompt-api.md by auraecosystem · Pull Request #19 · auraecosystem/scientists · GitHub](https://github.com/auraecosystem/scientists/pull/19) *(github.com)*
- [GitHub - auraecosystem/webmachinelearning · GitHub](https://github.com/auraecosystem/webmachinelearning) *(github.com)*
- [GitHub - Zezo-Ai/prompt-api: 💬 A proposal for a web API for prompting browser-provided language models · GitHub](https://github.com/Zezo-Ai/prompt-api) *(github.com)*
- [Playground: release status as of 2026-11-30 (Chrome 158, Firefox 161, samplingMode trial to 165, Edge 159 sampling OT) by devin-ai-integration\[bot\] · Pull Request #74 · dzienisz/comment-vibe · GitHub](https://github.com/dzienisz/comment-vibe/pull/74) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 12 planned queries — **29 verified relevant**
  - `"chromestatus.com/feature/6325545693478912" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/webmachinelearning/prompt-api" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"webmachinelearning.github.io/prompt-api" -site:webmachinelearning.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Prompt API Sampling Mode" API` — *Core feature API query* (8 returned)
  - `"Prompt API Sampling Mode" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `""most-predictable"" OR ""most-creative"" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Prompt API Sampling Mode" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Prompt API Sampling Mode" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Prompt API" "samplingMode" ("most-predictable" OR "most-creative" OR "balanced")` — *Finds code examples and WebIDL implementation patterns demonstrating how to configure session sampling presets in JavaScript.* (8 returned)
  - `"Prompt API" ("samplingMode" OR "sampling presets") (tutorial OR guide OR "how to")` — *Discovers community developer guides and tutorials demonstrating how to tune output creativity and predictability in Built-in AI.* (8 returned)
  - `site:github.com ("webmachinelearning/prompt-api" OR "w3ctag/design-reviews") "samplingMode"` — *Surfaces standards discussions, W3C TAG deliberations, and rationale for replacing raw temperature and topK with semantic presets.* (8 returned)
  - `"Prompt API" "samplingMode" ("Intent to" OR "ChromeStatus" OR "Chrome Canary" OR "Gemini Nano")` — *Tracks browser vendor release notes, intent-to-ship threads, and ecosystem announcements regarding sampling mode availability.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 6 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "languagemodel", shared with 3 other ChromeStatus feature(s)*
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
