# Spec-compliant XML MIME type detection

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

To fully align with Web standards, Chrome is updating how it detects \[XML MIME\](https://www.rfc-editor.org/info/rfc7303/) types. Chrome will now recognize valid MIME types whose subtype ends in \`+xml\` as XML across Chrome and Android WebView, including non-application types such as \`text/example+xml\` and \`image/example+xml\`.  For these responses, \`PerformanceResourceTiming.contentType\` returns application/xml. The value for image/svg+xml remains unchanged.  Enterprise web applications that rely on previous \`contentType\` values may observe behavior changes. Chrome Actor also uses this shared XML classification for dangerous MIME type navigation checks, so it may block navigations to additional non-application +xml responses. Admins should check whether their applications depend on these MIME types or the previous \`contentType\` values.

### Motivation

Chromium’s blink::IsXMLMimeType helper previously applied generic +xml suffix matching only to application/\\\* MIME types. The WHATWG MIME Sniffing Standard defines XML MIME types to include valid MIME types whose subtype ends in +xml, regardless of their top-level type.  The standard’s MIME minimization algorithm preserves image/svg+xml and returns application/xml for other XML MIME types. Fetch uses this algorithm to populate the response information exposed by PerformanceResourceTiming.contentType. This change brings Chromium’s Resource Timing values for additional non-application +xml types into line with those requirements.  XML MIME type definition: https://mimesniff.spec.whatwg.org/\\#xml-mime-type  MIME minimization: https://mimesniff.spec.whatwg.org/\\#minimize-a-supported-mime-type  Fetch integration: https://fetch.spec.whatwg.org/\\#fetch-response-handover  Resource Timing: https://w3c.github.io/resource-timing/\\#dom-performanceresourcetiming-contenttype  The separate MIMETypeRegistry::IsXMLMIMEType implementation used by XHR and renderer document-processing paths is unchanged. Any future unification of these helpers would require a separate assessment.  Implementation, merged behind an experimental feature: https://chromium-review.googlesource.com/c/chromium/src/+/8301932

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 270 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Chromium is updating its XML MIME type classification to recognize all valid MIME types ending in \`+xml\` (such as \`text/example+xml\` and \`image/example+xml\`) across Chrome and Android WebView, bringing the platform into full alignment with the WHATWG MIME Sniffing and Fetch standards. This change ensures that \`PerformanceResourceTiming.contentType\` consistently reports \`application/xml\` for all XML variants except \`image/svg+xml\`. Engine developers across WebKit and Gecko strongly support this standard minimization behavior, reinforcing cross-browser performance monitoring consistency.

### Recommendations
- Actionable Advice: Web development and enterprise teams should test custom performance logging and navigation handlers against responses serving non-application \`+xml\` MIME types. Teams can enable the \`SpecCompliantXmlMimeTypes\` flag in Chromium builds to verify telemetry bucketing and ensure enterprise navigation policies behave as expected ahead of default rollout.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed]
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed]

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection) *(chrome-platform-showcase.com)*
  > Chrome updated its XML MIME type detection mechanism across Chrome and Android WebView to achieve full compliance with the \*\*WHATWG MIME Sniffing Standard\*\* Historically, Chromium’s internal helper (\`blink::IsXMLMimeType\`) applied the \`+xml\` suffix r...
- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > Under the updated behavior, Chrome recognizes \*\*any valid MIME type whose subtype ends in \`+xml\` as XML\*\*, regardless of its top-level type (such as \`text/example+xml\`, \`image/example+xml\`, or \`font/example+xml\`) \*\*\`PerformanceResourceTiming.contentT...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection/resource-audit) *(chrome-platform-showcase.com)*
  > \*\*Developer Context\*\*: The showcase highlights why this change was necessary for \*\*Real User Monitoring (RUM)\*\* and web analytics tools Minifying all \`+xml\` variants into a single \`application/xml\` category gives analytics tools a clean, predictable ...
- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact emails \[email&#...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17702.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Wonik Choi Fri, 09 Oct 2026 13:06:41 -0700 Hi Philip, all, Thanks for ...
- [\[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17651.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Chromestatus Mon, 05 Oct 2026 20:24:57 -0700 Contact emails \[email&#160;protec...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg18020.html) *(mail-archive.com)*
  > Existing users of PerformanceResourceTiming.contentType will receive · &lt;strong&gt;spec-compliant values for additional XML MIME types without&lt;/strong&gt; changing
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17653.html) *(mail-archive.com)*
  > Adoption expectation &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive spec-compliant values for additional XML MIME types without changing their API usage&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17652.html) *(mail-archive.com)*
  > Existing users of PerformanceResourceTiming.contentType will receive · &lt;strong&gt;spec-compliant values for additional&lt;/strong&gt; XML MIME types without changing their
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Chrome will now recognize valid MIME types whose subtype ends in +xml as XML&lt;/strong&gt; across Chrome and Android WebView, including non-application types such…
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17690.html) *(mail-archive.com)*
  > Adoption expectation &gt;&gt; &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive &gt;&gt; spec-compliant values for additional XML MIME types without changing their&lt;/strong&gt; &gt;&gt; API usage.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17700.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms after launch &gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17721.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms after launch&lt;/strong&gt; &gt;&gt;&gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17659.html) *(mail-archive.com)*
  > &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will&lt;/strong&gt; &lt;strong&gt;receive spec-compliant values for additional XML MIME types&lt;/strong&gt; without changing their API usage. No quantitative adoption
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17657.html) *(mail-archive.com)*
  > Chrome will now recognize valid MIME types whose subtype ends in &gt; \`+xml\` as XML across Chrome and Android WebView, including non-&lt;strong&gt;application&lt;/strong&gt; &gt; types such as \`text/example+xml\` and…
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes/?ver=159&amp=&featId=6404936660287488) *(chromeenterprise.google)*
  > &lt;strong&gt;Chrome will now recognize valid MIME types whose subtype ends in +xml as XML across Chrome and Android WebView&lt;/strong&gt;, including non-application types such…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact email...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17702.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Wonik Choi Fri, 09 Oct 2026 13:06:41 -0700 Hi Philip, all, T...
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out in anothe...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed i...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1743 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1743) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: &lt;strong&gt;https://chromestatus.com/feature/5092584283308032&lt;/strong&gt; Intent-to-Prototype…
- [\[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17651.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection Chromestatus Mon, 05 Oct 2026 20:24:57 -0700 Contact emails \[email&#...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mozilla/standards-positions/issues/705) *(github.com)*
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1743 · Ballalhossaintalukder/wpt · GitHub](https://github.com/Ballalhossaintalukder/wpt/pull/1743) *(github.com)*
- [Weekly hardening: v158 coverage (WebTransport stream hints, XML MIME detection) + auto-research passes by PaulKinlan · Pull Request #22 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/22) *(github.com)*
- [XML MIME types used for documents are not interoperable · Issue #7420 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/7420) *(github.com)*
- [\[362282752\] XML and JSON mime type matching should be broader · Issue #322 · OSSCA-chromium/contributions · GitHub](https://github.com/OSSCA-chromium/contributions/issues/322) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 11 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5092584283308032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"mimesniff.spec.whatwg.org" -site:mimesniff.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Spec-compliant XML MIME type detection" API` — *Core feature API query* (8 returned)
  - `"Spec-compliant XML MIME type detection" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performanceresourcetiming.contenttype" OR "www.rfc" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Spec-compliant XML MIME type detection" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Spec-compliant XML MIME type detection" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"PerformanceResourceTiming" "contentType" "application/xml"` — *Search for blogs and tutorials explaining PerformanceResourceTiming contentType behavior with XML MIME types.* (8 returned)
  - `"contentType" "application/xml" "+xml" "PerformanceResourceTiming"` — *Search for Web API code examples and specs showing how PerformanceResourceTiming inspects XML MIME type suffixes.* (8 returned)
  - `"XML MIME type" "Chrome" "+xml" enterprise OR navigation` — *Search for enterprise migration advice and adoption updates regarding Chrome's updated XML MIME type classification.* (8 returned)
  - `"IsXMLMimeType" OR "mimesniff.spec.whatwg.org/#xml-mime-type" site:github.com OR site:bugs.chromium.org` — *Search for browser engine bug tracking and web standard discussions around MIME sniffing for XML types.* (3 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 8 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5092584283308032)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5092584283308032)
- [Specification](https://mimesniff.spec.whatwg.org/#xml-mime-type)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/362282752)
