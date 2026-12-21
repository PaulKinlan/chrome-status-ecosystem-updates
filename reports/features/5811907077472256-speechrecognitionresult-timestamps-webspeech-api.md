# SpeechRecognitionResult Timestamps (WebSpeech API)

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

The Web Speech API currently does not expose the acoustic timing bounds of recognized speech segments, making it difficult to associate transcribed text with media timelines or generate synchronized subtitle cues. We propose adding speechStartTime and speechEndTime (double, in seconds relative to stream start) attributes on the SpeechRecognitionResult interface.

### Motivation

The Web Speech API currently does not expose the acoustic start and end timestamps of recognized speech utterances on SpeechRecognitionResult. While SpeechRecognitionEvent.timeStamp conveys when the DOM event occurred, it provides no information about the acoustic boundaries or duration of the speech segment within the source audio stream.  Exposing speechStartTime and speechEndTime (in seconds as a double, matching HTMLMediaElement.currentTime, BaseAudioContext.currentTime, and VTTCue) addresses critical media timeline association capabilities that are currently impossible on the web:  1. Automated Subtitling & Caption Tracks: Constructing frame-accurate subtitle cues (VTTCue(start, end, text)) for recorded or streaming audio/video. 2. Interactive "Click-to-Seek" Navigation: Enabling users to click a phrase in a transcript and immediately seek playback to the exact moment it was spoken. 3. Conferencing & Media Recording Alignment: Synchronizing real-time captions with recorded media tracks or WebRTC playout delay buffers. 4. Text-Based Media Editing: Accurately cutting, splicing, or rearranging audio and video based on transcript text.

## Ecosystem Status

- **Momentum:** High (+90 points since 2026-11-16; footprint 315 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** SpeechRecognitionResult Timestamps introduces speechStartTime and speechEndTime attributes to the Web Speech API, enabling precise alignment between transcribed audio and media timelines. Shipping enabled by default in Chrome 159, the addition addresses critical media synchronization use cases such as frame-accurate WebVTT cue generation, click-to-seek transcript navigation, and live WebRTC captioning. Overall engine consensus is high, with Mozilla officially favoring the change and tracking Gecko implementation.

### Recommendations
- Actionable Advice: Development teams building media players or transcription tools should implement feature detection using \`'speechStartTime' in SpeechRecognitionResult.prototype\` to progressively enable precise timeline seeking and automated VTTCue creation in supported browsers. Applications should maintain DOM event-timestamp fallbacks for browsers where acoustic timestamps are not yet available.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @padenot: "In favour, we'll implement. This isn't big enough to need an entry, I just filed https://bugzilla.mozilla.org/show\_bug.cgi?id=2094157 to track on our ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/WebKit/standards-positions/issues/742) [open]
- **Mozilla:** [Web Speech API: SpeechRecognitionResult Timestamps](https://github.com/mozilla/standards-positions/issues/1483) [closed]

## Web-features Group

*group-level data: web-features [`speech-recognition`](https://webstatus.dev/features/speech-recognition), shared with 8 other ChromeStatus features*

- Share of tests passing in the web-features group `speech-recognition` on [wpt.fyi](https://wpt.fyi/results?q=feature:speech-recognition) (via webstatus.dev) — stable: Chrome 42.9% · Edge 57.1% · Firefox 57.1% · Safari 14.3%; experimental: Chrome 57.1% · Edge 57.1% · Firefox 71.4% · Safari 28.6%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/63))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/170))

## 📰 Ecosystem Blogs & Articles

- [Web Speech API](https://webaudio.github.io/web-speech-api) *(webaudio.github.io)*
  > \*\*Timeline Anchor:\*\* Measured in seconds (offsets relative to the session's \`audiostart\` timeline rather than system clock readings), making them immune to system clock drift or processing delay The specification explicitly establishes that \`speechSt...
- [chromestatus.com](https://chromestatus.com/feature/5811907077472256/activity) *(chromestatus.com)*
  > \*\*Event Update:\*\* \`SpeechRecognitionEvent.timeStamp\` is also stamped with the recognition end time on the audio timeline rather than event construction time The Chrome team highlighted that this is an additive, low-risk change that requires no custom...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Chromium officially introduced \`speechStartTime\` and \`speechEndTime\` behind Chrome 159
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > Chromium officially introduced \`speechStartTime\` and \`speechEndTime\` behind Chrome 159 Featured in the Chrome 159 Beta release rundown, spotlighting speech recognition timestamps alongside HTML Sanitizer API updates, cross-origin prerendering, and We...
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-159-beta) *(stacklumen.com)*
  > Featured in the Chrome 159 Beta release rundown, spotlighting speech recognition timestamps alongside HTML Sanitizer API updates, cross-origin prerendering, and WebTransport enhancements
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Microsoft Edge integrated the updated Chromium implementation, advising developers to adopt the new properties to replace fragile heuristics when syncing transcribed text with video timelines
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-159-speech-timing-metadata) *(alexanderburgos.netlify.app)*
  > Developer guides (such as \*Alexander Burgos' Chrome 159 Timing Metadata Guide\*) and community tech reviews (e.g., \*GIGAZINE\*, \*Swrice\*) examine practical code implementations
- [gigazine.net](https://gigazine.net/gsc_news/en/20261209-google-chrome-159) *(gigazine.net)*
  > Developer guides (such as \*Alexander Burgos' Chrome 159 Timing Metadata Guide\*) and community tech reviews (e.g., \*GIGAZINE\*, \*Swrice\*) examine practical code implementations
- [swrice.com](https://swrice.com/chrome-159-beta) *(swrice.com)*
  > Developer guides (such as \*Alexander Burgos' Chrome 159 Timing Metadata Guide\*) and community tech reviews (e.g., \*GIGAZINE\*, \*Swrice\*) examine practical code implementations
- [chromium.org](https://issues.chromium.org/issues/584561532) *(issues.chromium.org)*
  > Developers and Chromium contributors noted in tracking issues that when ASR engines lack native server-side alignment, browsers can fallback to local \`EnergyEndpointer\` / Voice Activity Detection (VAD) audio onset/offset bounding to supply the timing...
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 2026 14:35:14 -0800 Contact emai...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17986.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Chris Harrelson Mon, 09 Nov 2026 16:47...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Prototype: SpeechRecognitionResult &lt;strong&gt;Timestamps&lt;/strong&gt; · &#x27;Alan Ding&#x27; via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 · \*Contact emails\*…
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus Wed, 15 Jul 2026 20:45:10 -0700...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg18050.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Wed, 18 Nov 2026 10:14:13 -0...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17985.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Mon, 09 Nov 2026 16:44:41 -0800 Than...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon, 09 Nov 2026 12:04:44 -0800 H...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly Grant Thu, 16 Jul 2026 13:24:...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17976.html) *(mail-archive.com)*
  > While &lt;strong&gt;SpeechRecognitionEvent.timeStamp conveys when the DOM event occurred&lt;/strong&gt;, · it provides no information about the acoustic boundaries or duration of the
- [Automatic Subtitles With The Web Speech Recognition API](https://modernwebweekly.substack.com/p/automatic-subtitles-with-the-web) *(modernwebweekly.substack.com · 2026-12-16T16:02:19)*
  > Starting with Chrome 159, the Web Speech &lt;strong&gt;API&lt;/strong&gt; will return &lt;strong&gt;timestamps&lt;/strong&gt; for recognized speech segments.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 2026 14:35:14 -0800 Co...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Feedback so far: Multi-stakeholder feedback: Chromium comments: Positive / In active development &lt;strong&gt;(https://chromestatus.com/feature/5811907077472256)&lt;/strong&gt;
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com · 2026-11-10T00:33:56)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Description: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5811907077472256&lt;/strong&gt;
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17986.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Chris Harrelson Mon, 09 Nov ...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Prototype: SpeechRecognitionResult &lt;strong&gt;Timestamps&lt;/strong&gt; · &#x27;Alan Ding&#x27; via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 · \*Contact emails\*…
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus Wed, 15 Jul 2026 20:4...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg18050.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Wed, 18 Nov 2026 1...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17985.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Mon, 09 Nov 2026 16:44:41 ...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon, 09 Nov 2026 12:04:...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/pull/192`)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly Grant Thu, 16 Jul 2...

## 📚 Platform Documentation & Specifications

- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*
- [WG Revision: Web Speech API: SpeechRecognitionResult Timestamps · Issue #1267 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1267) *(github.com)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com)*
- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*
- [GitHub - alan33d/web-speech-demos: Web Speech API Demos · GitHub](https://github.com/alan33d/web-speech-demos) *(github.com)*
- [Merge SpeechRecognitionResult Timestamps Explainer updates by alan33d · Pull Request #210 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/pull/210) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 45 result(s) found across 13 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/5811907077472256" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/WebAudio/web-speech-api/pull/192" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" API` — *Core feature API query* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"speechrecognitionevent.timestamp" OR "htmlmediaelement.currenttime" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"speechStartTime" "speechEndTime" "SpeechRecognitionResult"` — *Finds technical documentation, WebIDL definitions, and practical JavaScript snippets utilizing speechStartTime and speechEndTime.* (8 returned)
  - `"Web Speech API" ("speechStartTime" OR "timestamps") ("VTTCue" OR "captions" OR "subtitles") tutorial` — *Surfaces tutorials and developer guides demonstrating how to generate synchronized captions and WebVTT cues from speech recognition timestamps.* (8 returned)
  - `"SpeechRecognitionResult" ("speechStartTime" OR "speechEndTime") ("Intent to Prototype" OR "Intent to Ship" OR Chrome)` — *Tracks browser vendor implementations, Chromium platform status, and milestone shipping intents across major engines.* (8 returned)
  - `"web-speech-api" ("speechStartTime" OR "speechEndTime" OR "timestamps") (site:github.com OR site:w3.org)` — *Discovers standards debates, spec pull requests, and developer feedback on GitHub and W3C working groups.* (8 returned)
  - `"Web Speech API" ("click-to-seek" OR "interactive transcript") timestamp "currentTime"` — *Finds articles and architectural writeups exploring audio/video playback alignment with live or recorded transcript text.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "speech-recognition", shared with 8 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "speech-recognition": Chrome 42.9% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5811907077472256)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5811907077472256)
- [Specification](https://github.com/WebAudio/web-speech-api/pull/192)
- [Chromium Tracking Bug](https://crbug.com/528037568)
