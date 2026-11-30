# SpeechRecognitionResult Timestamps (WebSpeech API)

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

The Web Speech API currently does not expose the acoustic timing bounds of recognized speech segments, making it difficult to associate transcribed text with media timelines or generate synchronized subtitle cues. We propose adding speechStartTime and speechEndTime (double, in seconds relative to stream start) attributes on the SpeechRecognitionResult interface.

### Motivation

The Web Speech API currently does not expose the acoustic start and end timestamps of recognized speech utterances on SpeechRecognitionResult. While SpeechRecognitionEvent.timeStamp conveys when the DOM event occurred, it provides no information about the acoustic boundaries or duration of the speech segment within the source audio stream.  Exposing speechStartTime and speechEndTime (in seconds as a double, matching HTMLMediaElement.currentTime, BaseAudioContext.currentTime, and VTTCue) addresses critical media timeline association capabilities that are currently impossible on the web:  1. Automated Subtitling & Caption Tracks: Constructing frame-accurate subtitle cues (VTTCue(start, end, text)) for recorded or streaming audio/video. 2. Interactive "Click-to-Seek" Navigation: Enabling users to click a phrase in a transcript and immediately seek playback to the exact moment it was spoken. 3. Conferencing & Media Recording Alignment: Synchronizing real-time captions with recorded media tracks or WebRTC playout delay buffers. 4. Text-Based Media Editing: Accurately cutting, splicing, or rearranging audio and video based on transcript text.

## Ecosystem Status

- **Momentum:** Moderate (+90 points since 2026-11-09; footprint 235 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** The SpeechRecognitionResult Timestamps proposal for the Web Speech API addresses a long-standing developer pain point by adding acoustic boundary attributes to match media timelines. The feature is moving forward with positive multi-engine reception, notably landing in Chrome 159 and gaining supportive standards positioning from Mozilla.

### Recommendations
- Actionable Advice: Web teams building media transcription or subtitle-syncing tools should test the feature using current Chrome releases, employing feature-detection for \`speechStartTime\` and \`speechEndTime\` with fallback handling for older engines.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/WebKit/standards-positions/issues/742) [open]
- **Mozilla:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/mozilla/standards-positions/issues/1483) [closed]

## Web-features Group

*group-level data: web-features [`speech-recognition`](https://webstatus.dev/features/speech-recognition), shared with 8 other ChromeStatus features*

- Share of tests passing in the web-features group `speech-recognition` on [wpt.fyi](https://wpt.fyi/results?q=feature:speech-recognition) (via webstatus.dev) — stable: Chrome 57.1% · Edge 57.1% · Firefox 57.1% · Safari 14.3%; experimental: Chrome 57.1% · Edge 57.1% · Firefox 71.4% · Safari 28.6%
- **Chrome usage:** 0.00023% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/63))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/170))

## 📰 Ecosystem Blogs & Articles

- [github.io](https://webaudio.github.io/web-speech-api) *(webaudio.github.io)*
  > \*\*Technical Highlights:\*\* \`speechStartTime\` and \`speechEndTime\` act as relative offsets on the session audio timeline rather than system clock readings, preserving accuracy regardless of audio playout latency or clock drift
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 \*Contact emails\* \[...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus Wed, 15 Jul 2026 20:45:10 -0700...
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 2026 14:35:14 -0800 Contact emai...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17976.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon, 09 Nov 2026 12:04:44 -0800 H...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg18050.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Wed, 18 Nov 2026 10:14:13 -0...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly Grant Thu, 16 Jul 2026 13:24:...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17985.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Mon, 09 Nov 2026 16:44:41 -0800 Than...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17986.html) *(mail-archive.com)*
  > Not &gt;&gt;&gt; currently supported on Android or Android WebView: Android WebView does not &gt;&gt;&gt; support the SpeechRecognition API, and Chrome on Android delegates to the &gt;&gt;&gt; OS-level Android SpeechRecognizer service, which does not...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > The Web Speech API currently does not expose the acoustic timing bounds of recognized speech segments, making it difficult to associate transcribed text with media timelines or generate synchronized subtitle cues. We propose adding speechStartTime an...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 \*Contact...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus Wed, 15 Jul 2026 20:4...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Chromium comments: Positive / In active development (https://&lt;strong&gt;chromestatus.com/feature/5811907077472256&lt;/strong&gt;)
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com · 2026-11-10T00:33:56)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > ChromeStatus: https://&lt;strong&gt;chromestatus.com/feature/5811907077472256&lt;/strong&gt;
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com · 2026-08-22T03:37:06)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Chromium comments: Positive / In active development (https://&lt;strong&gt;chromestatus.com/feature/5811907077472256&lt;/strong&gt;)
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 2026 14:35:14 -0800 Co...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17976.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) 'Dan Clark' via blink-dev Mon, 09 No...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon, 09 Nov 2026 12:04:...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg18050.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Wed, 18 Nov 2026 1...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly Grant Thu, 16 Jul 2...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17985.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/pull/192`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Mon, 09 Nov 2026 16:44:41 ...

## 📚 Platform Documentation & Specifications

- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognitionResult) *(developer.mozilla.org)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com)*
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com)*
- [Add Speaker Diarization (Speaker Turn Attribution) to SpeechRecognition · Issue #226 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/226) *(github.com)*
- [Merge SpeechRecognitionResult Timestamps Explainer updates by alan33d · Pull Request #210 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/pull/210) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 40 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5811907077472256" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"github.com/WebAudio/web-speech-api/pull/192" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" API` — *Core feature API query* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"speechrecognitionevent.timestamp" OR "htmlmediaelement.currenttime" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"SpeechRecognitionResult" ("speechStartTime" OR "speechEndTime") VTTCue` — *Searches for developer tutorials and guides demonstrating how to generate subtitle cues using SpeechRecognitionResult acoustic timestamps.* (8 returned)
  - `"SpeechRecognitionResult" "speechStartTime" "speechEndTime" site:github.com/WebAudio/web-speech-api` — *Locates the exact specification PRs, WebIDL definitions, and explainer documentation for speech timestamp properties.* (0 returned)
  - `("speechStartTime" OR "speechEndTime") ("Intent to Prototype" OR "Intent to Ship" OR "Chromium" OR "WebKit")` — *Monitors browser engine implementation tracking bugs, standards position announcements, and browser vendor adoption.* (8 returned)
  - `"Web Speech API" ("timestamp" OR "timing") transcript "VTTCue" OR "click-to-seek" site:github.com OR site:news.ycombinator.com` — *Finds community discussions and developer use-case feedback regarding missing timing metadata in Web Speech API transcriptions.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "speech-recognition", shared with 8 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "speech-recognition": Chrome 57.1% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5811907077472256)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5811907077472256)
- [Specification](https://github.com/WebAudio/web-speech-api/pull/192)
- [Chromium Tracking Bug](https://crbug.com/528037568)
