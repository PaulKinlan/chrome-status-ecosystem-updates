# Voice search UI on Chrome for Android (Google App Voice Plate)

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Updates the Omnibox and New Tab Page voice search experience on Chrome for Android to invoke the Google App's Voice Plate UI for speech transcription when Google is the default search engine and the Google App is available. Replaces the legacy Android system speech recognizer dialog for that flow while keeping existing enterprise controls intact. The AudioCaptureAllowed policy continues to govern voice search without requiring a new policy.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 10 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** This entry represents an internal browser shell enhancement rather than a web-facing platform API, updating Chrome for Android's Omnibox and New Tab Page to delegate voice searches to the Google App Voice Plate UI. Because it alters browser chrome behavior rather than DOM interfaces, it does not alter web content rendering or developer-facing capabilities. Standard browser engine consensus is inapplicable here, with both WebKit and Gecko registering no signals or involvement in this platform-specific integration.

### Recommendations
- Actionable Advice: Web developers do not need to take any action or update application code, as this change does not affect the runtime environment or web-exposed speech APIs. Enterprise administrators should simply verify that their existing AudioCaptureAllowed policies remain active if voice capture needs to be managed or restricted across managed devices.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://chromestatus.com/feature/5149597570826240) *(chromestatus.com)*
  > Chrome Platform Status

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 43 result(s) found across 10 planned queries — **0 verified relevant**
  - `"chromestatus.com/feature/5124733904486400" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" API` — *Core feature API query* (1 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(google" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Voice search UI on Chrome for Android (Google App Voice Plate)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Chrome for Android" "voice search" ("Voice Plate" OR "Google App") Omnibox` — *Finds feature rollout coverage, Chromium announcements, and tech news about Chrome for Android adopting the Google App Voice Plate.* (6 returned)
  - `"Chrome" Android voice search ("Voice Plate" OR "speech recognizer") (site:reddit.com OR site:support.google.com)` — *Discovers user sentiment, troubleshooting threads, and feedback regarding the transition from the Android system speech recognizer to the Voice Plate.* (1 returned)
  - `Chrome enterprise policy "AudioCaptureAllowed" "voice search" Android` — *Identifies policy configuration documentation and admin guide references for AudioCaptureAllowed controlling the new voice UI.* (3 returned)
  - `"Chrome for Android" "voice search" "Voice Plate" blog OR hands-on OR review` — *Surfaces tech blog deep-dives, developer summaries, and hands-on overviews detailing the New Tab Page and Omnibox voice search experience.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 4 result(s) found — **1 verified relevant**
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

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124733904486400)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124733904486400)
