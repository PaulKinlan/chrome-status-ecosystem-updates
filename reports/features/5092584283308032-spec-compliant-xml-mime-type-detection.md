# Spec-compliant XML MIME type detection

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

To fully align with Web standards, Chrome is updating how it detects \[XML MIME\](https://www.rfc-editor.org/info/rfc7303/) types. Chrome will now recognize valid MIME types whose subtype ends in \`+xml\` as XML across Chrome and Android WebView, including non-application types such as \`text/example+xml\` and \`image/example+xml\`.  For these responses, \`PerformanceResourceTiming.contentType\` returns application/xml. The value for image/svg+xml remains unchanged.  Enterprise web applications that rely on previous \`contentType\` values may observe behavior changes. Chrome Actor also uses this shared XML classification for dangerous MIME type navigation checks, so it may block navigations to additional non-application +xml responses. Admins should check whether their applications depend on these MIME types or the previous \`contentType\` values.

### Motivation

Chromium’s blink::IsXMLMimeType helper previously applied generic +xml suffix matching only to application/\\\* MIME types. The WHATWG MIME Sniffing Standard defines XML MIME types to include valid MIME types whose subtype ends in +xml, regardless of their top-level type.  The standard’s MIME minimization algorithm preserves image/svg+xml and returns application/xml for other XML MIME types. Fetch uses this algorithm to populate the response information exposed by PerformanceResourceTiming.contentType. This change brings Chromium’s Resource Timing values for additional non-application +xml types into line with those requirements.  XML MIME type definition: https://mimesniff.spec.whatwg.org/\\#xml-mime-type  MIME minimization: https://mimesniff.spec.whatwg.org/\\#minimize-a-supported-mime-type  Fetch integration: https://fetch.spec.whatwg.org/\\#fetch-response-handover  Resource Timing: https://w3c.github.io/resource-timing/\\#dom-performanceresourcetiming-contenttype  The separate MIMETypeRegistry::IsXMLMIMEType implementation used by XHR and renderer document-processing paths is unchanged. Any future unification of these helpers would require a separate assessment.  Implementation, merged behind an experimental feature: https://chromium-review.googlesource.com/c/chromium/src/+/8301932

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 310 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium is aligning its XML classification with the WHATWG MIME Sniffing Standard by treating all valid MIME types ending in '+xml' as XML across Blink and Android WebView, rather than restricting generic matching to 'application/\*' types. This change primarily impacts Resource Timing, where 'PerformanceResourceTiming.contentType' now minimizes non-application XML types like 'text/example+xml' to 'application/xml'. Cross-engine consensus supports the overarching specification, establishing this update as a low-friction standards-conformance cleanup rather than a novel API.

### Recommendations
- Actionable Advice: Audit Real User Monitoring dashboards, analytics parsers, and custom client logic that branch on raw MIME types to ensure they expect 'application/xml' for custom '+xml' payloads. Enterprise administrators testing intranet applications can evaluate behavior using the experimental 'SpecCompliantXmlMimeTypes' flag prior to full rollouts.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed]
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed]

## 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > \*\*"Spec-compliant XML MIME type detection"\*\* aligns Chromium's XML MIME type classification with the \[WHATWG MIME Sniffing Standard\](https://mimesniff.spec.whatwg.org/#xml-mime-type) and \[RFC 7303\](https://www.rfc-editor.org/info/rfc7303/) Under this...
- [appspot.com](https://cr-status.appspot.com/feature/5092584283308032?gate=6431044604657664) *(cr-status.appspot.com)*
  > \*\*"Spec-compliant XML MIME type detection"\*\* aligns Chromium's XML MIME type classification with the \[WHATWG MIME Sniffing Standard\](https://mimesniff.spec.whatwg.org/#xml-mime-type) and \[RFC 7303\](https://www.rfc-editor.org/info/rfc7303/) Under this...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a922400.e8a51b51.6abb3.033c.GAE%40google.com) *(groups.google.com)*
  > Previously, Chromium’s internal helper (\`blink::IsXMLMimeType\`) only matched generic \`+xml\` suffixes on \`application/\*\` MIME types \*\*Overview:\*\* The Intent to Prototype and Intent to Ship threads outline the motivation behind Chromium issue \*\*crbug.c...
- [chromestatus.com](https://chromestatus.com/feature/5092584283308032/activity) *(chromestatus.com)*
  > \*\*Enterprise & RUM Monitoring\*\*: Real User Monitoring (RUM) dashboards and enterprise web apps that branch on specific \`contentType\` strings (like \`text/example+xml\`) will now see \`"application/xml"\` \*\*Analytics and RUM Vendors:\*\* Performance monitor...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > The enterprise-facing notices explicitly advise systems administrators and enterprise app developers to audit internal tools \*\*Key Takeaway:\*\* Enterprise applications that rely on custom or legacy non-application XML types need to evaluate whether th...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > \*\*Overview:\*\* The Intent to Prototype and Intent to Ship threads outline the motivation behind Chromium issue \*\*crbug.com/362282752\*\* (\*"XML and JSON mime type matching should be broader"\*)
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection/custom-subtype) *(chrome-platform-showcase.com)*
  > \*\*Flag Fallback:\*\* If enterprise environments experience unexpected navigation blocks or analytics grouping regressions, the behavior can be toggled using the Chromium feature flag \`--enable-blink-features=SpecCompliantXmlMimeTypes\` (or disabled if r...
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
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes) *(chromeenterprise.google · 2026-12-09T07:03:25)*
  > &lt;strong&gt;Chrome will now recognize valid MIME types whose subtype ends in +xml as XML across Chrome&lt;/strong&gt; and Android WebView, including non-application…
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg18020.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms&lt;/strong&gt; after launch &gt;&gt;&gt;&gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17690.html) *(mail-archive.com)*
  > Adoption expectation &gt;&gt; &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive &gt;&gt; spec-compliant values for additional XML MIME types without changing their&lt;/strong&gt; &gt;&gt; API usage.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17700.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms after launch &gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17652.html) *(mail-archive.com)*
  > Adoption expectation &lt;strong&gt;Existing users of PerformanceResourceTiming.contentType will receive spec-compliant values for additional XML MIME types without changing their API usage&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17721.html) *(mail-archive.com)*
  > Availability expectation &gt;&gt;&gt;&gt;&gt; &lt;strong&gt;Expected to be available by default on Blink platforms after launch&lt;/strong&gt; &gt;&gt;&gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMimeTypes.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17658.html) *(mail-archive.com)*
  > …subtype ends in +xml as an XML MIME type. &gt; As a result, non-application types such as text/example+xml are not &gt; &lt;strong&gt;minimized to application/xml in PerformanceResourceTiming.contentType&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17704.html) *(mail-archive.com)*
  > &lt;strong&gt;This CL changes blink::IsXMLMimeType&lt;/strong&gt;, which is used by Resource Timing · minimization and Actor’s MIME checks.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17705.html) *(mail-archive.com)*
  > This change implements the existing &lt;strong&gt;XML MIME&lt;/strong&gt; type &gt;&gt;&gt;&gt; definition and MIME type minimization rules in the WHATWG MIME Sniffing &gt;&gt;&gt;&gt; Standard.
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17659.html) *(mail-archive.com)*
  > &lt;strong&gt;Chromium currently applies generic +xml suffix matching only&lt;/strong&gt; to · application/ MIME types, although the WHATWG MIME Sniffing Standard defines any valid MIME type whose subtype ends in +xml

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact email...
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com · 2026-09-26T04:31:52)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to re...
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out in anothe...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed i...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: &lt;strong&gt;https://chromestatus.com/feature/5092584283308032&lt;/strong&gt; · See Commits and Changes for more details.
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary=https://chromium-re...

## 📚 Platform Documentation & Specifications

- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #3366 · Oleksandr-prog/wpt · GitHub](https://github.com/Oleksandr-prog/wpt/pull/3366) *(github.com)*
- [Weekly hardening: v158 coverage (WebTransport stream hints, XML MIME detection) + auto-research passes by PaulKinlan · Pull Request #22 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/22) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 11 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5092584283308032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"mimesniff.spec.whatwg.org" -site:mimesniff.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Spec-compliant XML MIME type detection" API` — *Core feature API query* (8 returned)
  - `"Spec-compliant XML MIME type detection" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performanceresourcetiming.contenttype" OR "www.rfc" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Spec-compliant XML MIME type detection" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Spec-compliant XML MIME type detection" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"PerformanceResourceTiming.contentType" ("XML MIME" OR "application/xml") "MIME sniffing"` — *Find technical guides and explainers exploring how WHATWG MIME sniffing affects Resource Timing contentType values.* (8 returned)
  - `"performance.getEntriesByType('resource')" "contentType" "application/xml"` — *Locate JavaScript code snippets and API usage patterns inspecting PerformanceResourceTiming contentType properties.* (8 returned)
  - `"Intent to Ship" OR "Intent to Prototype" "XML MIME" OR "IsXMLMimeType" chromium` — *Track Chromium release announcements, vendor intents, and roadmap updates for XML MIME type detection alignment.* (8 returned)
  - `("PerformanceResourceTiming" OR "Resource Timing") ("+xml" OR "image/example+xml") (breakage OR regression OR blocked)` — *Discover developer discussions, enterprise issue tracking, and feedback regarding navigation or timing breakages caused by +xml handling.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 5 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 8 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5092584283308032)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5092584283308032)
- [Specification](https://mimesniff.spec.whatwg.org/#xml-mime-type)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/362282752)
