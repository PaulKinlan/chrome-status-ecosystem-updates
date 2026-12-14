# SpeechRecognitionResult Timestamps (WebSpeech API)

> **Report Week:** 2026-W51 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

The Web Speech API currently does not expose the acoustic timing bounds of recognized speech segments, making it difficult to associate transcribed text with media timelines or generate synchronized subtitle cues. We propose adding speechStartTime and speechEndTime (double, in seconds relative to stream start) attributes on the SpeechRecognitionResult interface.

### Motivation

The Web Speech API currently does not expose the acoustic start and end timestamps of recognized speech utterances on SpeechRecognitionResult. While SpeechRecognitionEvent.timeStamp conveys when the DOM event occurred, it provides no information about the acoustic boundaries or duration of the speech segment within the source audio stream.  Exposing speechStartTime and speechEndTime (in seconds as a double, matching HTMLMediaElement.currentTime, BaseAudioContext.currentTime, and VTTCue) addresses critical media timeline association capabilities that are currently impossible on the web:  1. Automated Subtitling & Caption Tracks: Constructing frame-accurate subtitle cues (VTTCue(start, end, text)) for recorded or streaming audio/video. 2. Interactive "Click-to-Seek" Navigation: Enabling users to click a phrase in a transcript and immediately seek playback to the exact moment it was spoken. 3. Conferencing & Media Recording Alignment: Synchronizing real-time captions with recorded media tracks or WebRTC playout delay buffers. 4. Text-Based Media Editing: Accurately cutting, splicing, or rearranging audio and video based on transcript text.

## Ecosystem Status

- **Momentum:** Moderate (+70 points since 2026-11-16; footprint 295 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Adding \`speechStartTime\` and \`speechEndTime\` to \`SpeechRecognitionResult\` addresses a decade-old limitation in the Web Speech API by providing acoustic timing bounds relative to the audio session stream rather than main-thread event dispatch timestamps. Chrome has scheduled desktop enablement for Chrome 159 following satisfied W3C TAG design reviews and merged specification changes. The extension unlocks mission-critical media capabilities including frame-accurate WebVTT cue generation, click-to-seek transcript navigation, and synchronized WebRTC live captions.

### Recommendations
- Actionable Advice: Web teams building subtitle generators or transcript navigators should adopt progressive enhancement by checking for \`'speechStartTime' in SpeechRecognitionResult.prototype\` and mapping results directly to \`VTTCue\` constructors. For unsupported browsers or platforms without acoustic boundaries, applications should continue gracefully falling back to speech event timing heuristics.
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

- [chromestatus.com](https://chromestatus.com/feature/5811907077472256/activity) *(chromestatus.com)*
  > Because main-thread queuing and on-device machine learning inference introduce variable latency, developers could not reliably sync text with audio timelines This directly aligns with \`HTMLMediaElement.currentTime\`, \`BaseAudioContext.currentTime\`, an...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/922e7056487d58cd75326fb3d4bf44ba65de3dfb) *(chromium.googlesource.com)*
  > \*\*Units & Timeline:\*\* Measured in \*\*seconds\*\* (as standard \`double\` values) relative to the start of the audio stream (\`audiostart\`, where $t = 0.0\\,\\text{s}$) \*\*Privacy & Fallback:\*\* Timestamps are quantized to a 2ms step to mitigate timing side-cha...
- [Web Speech API](https://webaudio.github.io/web-speech-api) *(webaudio.github.io)*
  > \*\*Timeline Stability:\*\* These are offsets along the session audio timeline rather than wall-clock readings (\`performance.now()\` or \`Date.now()\`), insulating them from system clock drift or processing delay
- [netlify.app](https://alexanderburgos.netlify.app/blog/chrome-159-speech-timing-metadata) *(alexanderburgos.netlify.app)*
  > \*\*Timeline Stability:\*\* These are offsets along the session audio timeline rather than wall-clock readings (\`performance.now()\` or \`Date.now()\`), insulating them from system clock drift or processing delay \*\*Key Takeaways:\*\* Developers previously att...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/31d016e498545117956dd4fc792c7a8fc989ecf9) *(chromium.googlesource.com)*
  > If a backend does not supply acoustic boundaries, it falls back to a sentinel value of \`0.0\`
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a5853be.712dbee4.e31b3.03ed.GAE%40google.com) *(groups.google.com)*
  > Originally prototyped as \`audioStartTime\` and \`audioEndTime\` in milliseconds (\`DOMHighResTimeStamp\`), the attributes were renamed to \`speechStartTime\` and \`speechEndTime\` (mirroring the API's existing \`speechstart\` and \`speechend\` event names) and co...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Microsoft Edge Web Platform Release Notes\* The feature graduated from Dev Trial to \*\*Stable in Chromium 159\*\* (released early December 2026) across desktop platforms (macOS, Windows, Linux, and ChromeOS)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/X-mFPzgH6Os) *(groups.google.com)*
  > The feature graduated from Dev Trial to \*\*Stable in Chromium 159\*\* (released early December 2026) across desktop platforms (macOS, Windows, Linux, and ChromeOS) Android support is slated for follow-up work
- [veyraeditor.com](https://veyraeditor.com/blog/chrome-159-stable-developers) *(veyraeditor.com)*
  > The feature graduated from Dev Trial to \*\*Stable in Chromium 159\*\* (released early December 2026) across desktop platforms (macOS, Windows, Linux, and ChromeOS)
- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 2026 14:35:14 -0800 Contact emai...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 \*Contact emails\* \[...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus Wed, 15 Jul 2026 20:45:10 -0700...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly Grant Thu, 16 Jul 2026 13:24:...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17985.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Mon, 09 Nov 2026 16:44:41 -0800 Than...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17986.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Chris Harrelson Mon, 09 Nov 2026 16:47...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon, 09 Nov 2026 12:04:44 -0800 H...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg18050.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Wed, 18 Nov 2026 10:14:13 -0...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17976.html) *(mail-archive.com)*
  > While &lt;strong&gt;SpeechRecognitionEvent.timeStamp conveys when the DOM event occurred&lt;/strong&gt;, · it provides no information about the acoustic boundaries or duration of the
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Intent to Ship: &lt;strong&gt;SpeechRecognitionResult Timestamps&lt;/strong&gt; (WebSpeech API) LGTM3 On Mon, Nov 9, 2026 at 4:44 PM Alan Ding &lt;alan...@chromium.org&gt; wrote: Thanks Alex forunread, Intent to Ship…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17954.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Fri, 06 Nov 2026 14:35:14 -0800 Co...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps](http://www.mail-archive.com/blink-dev@chromium.org/msg16987.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps 'Alan Ding' via blink-dev Thu, 16 Jul 2026 09:30:24 -0700 \*Contact...
- [\[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16981.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Chromestatus Wed, 15 Jul 2026 20:4...
- [\[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg16997.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: SpeechRecognitionResult Timestamps (WebSpeech API) Reilly Grant Thu, 16 Jul 2...
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Feedback so far: Multi-stakeholder feedback: Chromium comments: Positive / In active development &lt;strong&gt;(https://chromestatus.com/feature/5811907077472256)&lt;/strong&gt;
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17985.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Mon, 09 Nov 2026 16:44:41 ...
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com · 2026-11-10T00:33:29)* *(Cites: `https://chromestatus.com/feature/5811907077472256`)*
  > Other information: ChromeStatus: &lt;strong&gt;https://chromestatus.com/feature/5811907077472256&lt;/strong&gt;
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17986.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Chris Harrelson Mon, 09 Nov ...
- [\[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg17979.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alex Russell Mon, 09 Nov 2026 12:04:...
- [Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API)](http://www.mail-archive.com/blink-dev@chromium.org/msg18050.html) *(mail-archive.com)* *(Cites: `https://github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: SpeechRecognitionResult Timestamps (WebSpeech API) Alan Ding Wed, 18 Nov 2026 1...

## 📚 Platform Documentation & Specifications

- [Add SpeechRecognitionResult Timestamps · Issue #191 · WebAudio/web-speech-api · GitHub](https://github.com/WebAudio/web-speech-api/issues/191) *(github.com)*
- [w3.org](https://lists.w3.org/Archives/Public/public-webapps-github/2026Aug/0314.html) *(lists.w3.org)*
- [GitHub - alan33d/web-speech-demos: Web Speech API Demos · GitHub](https://github.com/alan33d/web-speech-demos) *(github.com)*
- [design-reviews#1267: WG Revision: Web Speech API: SpeechRecognitionResult Timestamps](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1267) *(tag-github-bot.w3.org)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #1483 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1483) *(github.com)*
- [Web Speech API: SpeechRecognitionResult Timestamps · Issue #742 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/742) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5811907077472256" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WebAudio/web-speech-api/blob/main/explainers/speech-recognition-result-timestamps.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/WebAudio/web-speech-api/pull/192" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" API` — *Core feature API query* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"speechrecognitionevent.timestamp" OR "htmlmediaelement.currenttime" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SpeechRecognitionResult Timestamps (WebSpeech API)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"speechStartTime" "speechEndTime" "SpeechRecognitionResult"` — *Finds technical specifications, WebIDL declarations, and code snippets illustrating the speechStartTime and speechEndTime properties on SpeechRecognitionResult.* (8 returned)
  - `"Web Speech API" ("speechStartTime" OR "timestamps") ("VTTCue" OR "subtitles" OR "captions") tutorial` — *Discovers tutorials, articles, and developer guides on generating synchronized subtitles and cues from Web Speech API recognition events.* (8 returned)
  - `site:chromestatus.com OR site:groups.google.com/a/chromium.org "SpeechRecognitionResult" timestamps` — *Tracks browser vendor adoption, intents to prototype/ship, and standards progress across browser engines like Chromium.* (8 returned)
  - `"Web Speech API" ("word timestamps" OR "speechStartTime" OR "acoustic timing") site:github.com OR site:stackoverflow.com` — *Uncovers developer discussions, feature requests, and community workarounds addressing the lack of acoustic timestamps in the Web Speech API.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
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
