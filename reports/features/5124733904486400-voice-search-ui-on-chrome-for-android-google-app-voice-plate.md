# Voice search UI on Chrome for Android (Google App Voice Plate)

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Updates the Omnibox and New Tab Page voice search experience on Chrome for Android to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available. Replaces the legacy Android system speech recognizer dialog for that flow while keeping existing enterprise controls intact. The AudioCaptureAllowed policy continues to govern voice search without requiring a new policy.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 40 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** Shipping in Chrome 160 for Android, this update modernizes the Omnibox and New Tab Page voice search experience by delegating speech transcription to the Google App's Voice Plate UI when Google is set as the default search engine. Replacing the legacy Android system speech recognizer dialog, the feature maintains existing IT governance under the AudioCaptureAllowed enterprise policy without introducing new administrative overhead. Because this is an internal browser shell integration rather than a web-exposed platform API, browser consensus and web specification efforts are not applicable.

### Recommendations
- Actionable Advice: Web developers do not need to take action or update website code, as this feature strictly modifies native browser UI behavior rather than JavaScript runtime APIs. Web teams building custom voice experiences on web pages should continue relying on standard Web Speech APIs with proper feature detection.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Updated Voice Search UI on Chrome for Android (Google App Voice Plate) — Chrome 160 — chrome platform showcase](https://chrome-platform-showcase.com/v160/updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate) *(chrome-platform-showcase.com)*
  > Updated Voice Search UI on Chrome for Android (Google App Voice Plate) — Chrome 160 — chrome platform showcase v160 · miscellaneous · android · browser ui Updated Voice Search UI on Chrome for Android (Google App Voice Plate) Chrome on Android now se...
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5149597570826240?gate=6168985979715584) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [conformance — v160 · updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate](https://chrome-platform-showcase.com/v160/updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate/conformance) *(chrome-platform-showcase.com)*
  > conformance — v160 · updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate Skip to main content CP Chrome Platform Showcase &larr; back to v160 · updated-voice-search-ui-on-chrome-for-android-google-app-voice-plate conformance · v160 v...
- [phonearena.com](https://www.phonearena.com/news/new-voice-search-ui-android-version-google-search_id177471) *(phonearena.com)*
  > Tech outlets like \*PhoneArena\* and \*Chrome Unboxed\* discuss this move as part of Google’s ongoing modernization of Android’s voice search interfaces Tying Chrome’s Omnibox voice transcription directly to the Google App's Voice Plate aligns the mobile...

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 41 result(s) found across 10 planned queries — **0 verified relevant**
  - `"chromestatus.com/feature/5124733904486400" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" API` — *Core feature API query* (1 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(google" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (4 returned)
  - `"Chrome for Android" "Voice Plate" OR "voice search" UI` — *Searches for developer guides and articles covering the new Voice Plate UI in Chrome for Android.* (8 returned)
  - `"Omnibox" "Voice Plate" OR "Google App" "speech transcription" chrome` — *Looks for technical implementation details and code references for the Omnibox Voice Plate speech integration.* (2 returned)
  - `"AudioCaptureAllowed" "Chrome for Android" OR "Voice Plate" enterprise policy` — *Finds enterprise documentation and feature rollout updates regarding AudioCaptureAllowed and Voice Plate.* (1 returned)
  - `"Chrome for Android" "voice search" "Voice Plate" site:reddit.com OR site:news.ycombinator.com` — *Gathers user and developer community discussions about the Google App Voice Plate UI rollout.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 3 result(s) found — **1 verified relevant**

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124733904486400)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124733904486400)
