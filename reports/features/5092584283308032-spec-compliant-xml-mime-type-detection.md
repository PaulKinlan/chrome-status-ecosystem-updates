# Spec-compliant XML MIME type detection

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

To fully align with Web standards, Chrome is updating how it detects \[XML MIME\](https://www.rfc-editor.org/info/rfc7303/) types. Chrome will now recognize valid MIME types whose subtype ends in \`+xml\` as XML across Chrome and Android WebView, including non-application types such as \`text/example+xml\` and \`image/example+xml\`.  For these responses, \`PerformanceResourceTiming.contentType\` returns application/xml. The value for image/svg+xml remains unchanged.  Enterprise web applications that rely on previous \`contentType\` values may observe behavior changes. Chrome Actor also uses this shared XML classification for dangerous MIME type navigation checks, so it may block navigations to additional non-application +xml responses. Admins should check whether their applications depend on these MIME types or the previous \`contentType\` values.

### Motivation

Chromium’s blink::IsXMLMimeType helper previously applied generic +xml suffix matching only to application/\\\* MIME types. The WHATWG MIME Sniffing Standard defines XML MIME types to include valid MIME types whose subtype ends in +xml, regardless of their top-level type.  The standard’s MIME minimization algorithm preserves image/svg+xml and returns application/xml for other XML MIME types. Fetch uses this algorithm to populate the response information exposed by PerformanceResourceTiming.contentType. This change brings Chromium’s Resource Timing values for additional non-application +xml types into line with those requirements.  XML MIME type definition: https://mimesniff.spec.whatwg.org/\\#xml-mime-type  MIME minimization: https://mimesniff.spec.whatwg.org/\\#minimize-a-supported-mime-type  Fetch integration: https://fetch.spec.whatwg.org/\\#fetch-response-handover  Resource Timing: https://w3c.github.io/resource-timing/\\#dom-performanceresourcetiming-contenttype  The separate MIMETypeRegistry::IsXMLMIMEType implementation used by XHR and renderer document-processing paths is unchanged. Any future unification of these helpers would require a separate assessment.  Implementation, merged behind an experimental feature: https://chromium-review.googlesource.com/c/chromium/src/+/8301932

## Ecosystem Status

- **Momentum:** Emerging (+10 points since 2026-11-30; footprint 300 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium 160 updates the internal XML detection logic to recognize all valid MIME types ending in the '+xml' suffix—regardless of top-level type, such as text/\*+xml or image/\*+xml—fully aligning with the WHATWG MIME Sniffing Standard. For affected responses, 'PerformanceResourceTiming.contentType' now reports the minimized 'application/xml' value, and shared navigation safety guards apply XML checks more consistently. Cross-engine consensus remains strong, as both WebKit and Gecko previously backed the WHATWG MIME minimization behavior for Resource Timing.

### Recommendations
- Actionable Advice: Teams maintaining Real User Monitoring (RUM) libraries or enterprise intranet applications should audit client-side parsers consuming 'PerformanceResourceTiming.contentType' to handle 'application/xml' returned for non-application '+xml' payloads. Administrators should also verify navigation workflows involving custom XML subtypes to ensure tightened navigation guards do not interrupt expected download or viewing behaviors.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed]
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed]

## 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > Under the \*\*WHATWG MIME Sniffing Standard\*\* and \*\*RFC 7303\*\*, any valid MIME type ending in \`+xml\`—including non-application types such as \`text/example+xml\`, \`image/example+xml\`, or \`font/example+xml\`—must be parsed and recognized as an XML MIME typ...
- [chromestatus.com](https://chromestatus.com/feature/5092584283308032/activity) *(chromestatus.com)*
  > \*\*Security & Navigation impact:\*\* Chrome Actor and Chromium's dangerous MIME type navigation guards share this XML classification logic, meaning navigations to unexpected \`+xml\` payloads could be blocked or treated strictly as XML Detailed enterprise...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/HoHP5xZmw1o/m/sf5GLMJTEAAJ) *(groups.google.com)*
  > Wonik Choi and Chromium engineers filed the Intent to bring Blink’s network handling into spec compliance behind the \`SpecCompliantXmlMimeTypes\` flag
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-160-beta) *(stacklumen.com)*
  > Tracks default enablement across Chromium desktop and Android WebView, targeted for \*\*Chrome 160\*\* Independent tech and frontend blogs covered the feature as part of broader Chromium release roundups
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Outlines the specific behavior shift for \`PerformanceResourceTiming.contentType\` and advises enterprise IT administrators to audit internal web apps and proxy configurations that rely on previous MIME values
- [microsoft.com](https://learn.microsoft.com/es-es/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Microsoft published release notes reflecting the Chromium upstream changes Edge release documentation particularly called out the need to verify client-side metrics and performance monitoring libraries that parse \`contentType\` for analytics
- [microsoft.com](https://learn.microsoft.com/pt-br/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Edge release documentation particularly called out the need to verify client-side metrics and performance monitoring libraries that parse \`contentType\` for analytics
- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact emails \[email&#...
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary=https://chromium-review.googl...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17723.html) *(mail-archive.com)*
  > &lt;strong&gt;Chrome is updating how it Detects XML MIME types to fully align&lt;/strong&gt; with Web standards. Chrome will now recognize valid MIME types whose subtype
- [\[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17651.html) *(mail-archive.com)*
  > The change &lt;strong&gt;broadens the MIME types classified as XML by blink::IsXMLMimeType&lt;/strong&gt;. It does not change the existing response-access checks that govern exposure of
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17653.html) *(mail-archive.com)*
  > Adoption expectation &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive spec-compliant values for additional XML MIME types without changing their API usage&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17657.html) *(mail-archive.com)*
  > What chrome is proposing here is to transform the &lt;strong&gt;MIME type&lt;/strong&gt; into · Please list open issues (e.g. links ... feature specification) whose resolution may &gt; introduce web &lt;strong&gt;compat&lt;/strong&gt;/interop risk…
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > Microsoft Edge now &lt;strong&gt;detects XML MIME&lt;/strong&gt; types as defined in the MIME Sniffing standard.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg18020.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms&lt;/strong&gt; after launch &gt;&gt;&gt;&gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17690.html) *(mail-archive.com)*
  > Adoption expectation &gt;&gt; &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive &gt;&gt; spec-compliant values for additional XML MIME types without changing their&lt;/strong&gt; &gt;&gt; API usage.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17700.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms after launch &gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17721.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms after launch&lt;/strong&gt; &gt;&gt;&gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes.
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17652.html) *(mail-archive.com)*
  > Adoption expectation &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive spec-compliant values for additional XML MIME types without changing their API usage&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17659.html) *(mail-archive.com)*
  > &lt;strong&gt;Chromium currently applies generic +xml suffix matching only&lt;/strong&gt; to · application/ MIME types, although the WHATWG MIME Sniffing Standard defines any valid MIME type whose subtype ends in +xml
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes) *(chromeenterprise.google · 2026-12-09T00:00:00)*
  > For these responses, &lt;strong&gt;PerformanceResourceTiming.contentType returns application/xml&lt;/strong&gt;. The value for image/svg+xml remains unchanged.
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > For these responses, &lt;strong&gt;PerformanceResourceTiming.contentType returns application/xml&lt;/strong&gt;. The value for image/svg+xml remains unchanged.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > For these responses, &lt;strong&gt;PerformanceResourceTiming.contentType returns application/xml&lt;/strong&gt;. The value for image/svg+xml remains unchanged.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact email...
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com · 2026-09-26T04:31:52)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to re...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed i...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: &lt;strong&gt;https://chromestatus.com/feature/5092584283308032&lt;/strong&gt; · See Commits and Changes for more details.
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary=https://chromium-re...

## 📚 Platform Documentation & Specifications

- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)*
- [Weekly hardening: v158 coverage (WebTransport stream hints, XML MIME detection) + auto-research passes by PaulKinlan · Pull Request #22 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/22) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 11 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/5092584283308032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"mimesniff.spec.whatwg.org" -site:mimesniff.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Spec-compliant XML MIME type detection" API` — *Core feature API query* (8 returned)
  - `"Spec-compliant XML MIME type detection" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performanceresourcetiming.contenttype" OR "www.rfc" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Spec-compliant XML MIME type detection" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Spec-compliant XML MIME type detection" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"PerformanceResourceTiming" "contentType" "application/xml" "+xml"` — *Locate code patterns and WebIDL usage around PerformanceResourceTiming contentType returning application/xml for +xml MIME types.* (8 returned)
  - `"XML MIME type" "Chrome" OR "Chromium" "+xml" "contentType"` — *Discover developer guides and technical articles explaining Chrome's spec-compliant XML MIME type detection change.* (8 returned)
  - `"IsXMLMimeType" OR "mimesniff" "+xml" "PerformanceResourceTiming"` — *Track developer feedback, issue tracker discussions, and bug reports regarding MIME sniffing minimization and XML classification.* (8 returned)
  - `"PerformanceResourceTiming.contentType" "application/xml" "+xml" enterprise OR webview` — *Find enterprise advisories and breaking change notices for applications relying on previous PerformanceResourceTiming contentType values.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **7 verified relevant**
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
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 8 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5092584283308032)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5092584283308032)
- [Specification](https://mimesniff.spec.whatwg.org/#xml-mime-type)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/362282752)
