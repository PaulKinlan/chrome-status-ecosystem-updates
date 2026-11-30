# Spec-compliant XML MIME type detection

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

To fully align with Web standards, Chrome is updating how it detects \[XML MIME\](https://www.rfc-editor.org/info/rfc7303/) types. Chrome will now recognize valid MIME types whose subtype ends in \`+xml\` as XML across Chrome and Android WebView, including non-application types such as \`text/example+xml\` and \`image/example+xml\`.  For these responses, \`PerformanceResourceTiming.contentType\` returns application/xml. The value for image/svg+xml remains unchanged.  Enterprise web applications that rely on previous \`contentType\` values may observe behavior changes. Chrome Actor also uses this shared XML classification for dangerous MIME type navigation checks, so it may block navigations to additional non-application +xml responses. Admins should check whether their applications depend on these MIME types or the previous \`contentType\` values.

### Motivation

Chromium’s blink::IsXMLMimeType helper previously applied generic +xml suffix matching only to application/\\\* MIME types. The WHATWG MIME Sniffing Standard defines XML MIME types to include valid MIME types whose subtype ends in +xml, regardless of their top-level type.  The standard’s MIME minimization algorithm preserves image/svg+xml and returns application/xml for other XML MIME types. Fetch uses this algorithm to populate the response information exposed by PerformanceResourceTiming.contentType. This change brings Chromium’s Resource Timing values for additional non-application +xml types into line with those requirements.  XML MIME type definition: https://mimesniff.spec.whatwg.org/\\#xml-mime-type  MIME minimization: https://mimesniff.spec.whatwg.org/\\#minimize-a-supported-mime-type  Fetch integration: https://fetch.spec.whatwg.org/\\#fetch-response-handover  Resource Timing: https://w3c.github.io/resource-timing/\\#dom-performanceresourcetiming-contenttype  The separate MIMETypeRegistry::IsXMLMIMEType implementation used by XHR and renderer document-processing paths is unchanged. Any future unification of these helpers would require a separate assessment.  Implementation, merged behind an experimental feature: https://chromium-review.googlesource.com/c/chromium/src/+/8301932

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 290 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Chrome 160 refactors Chromium's underlying XML MIME classification helper to align fully with the WHATWG MIME Sniffing Standard. By recognizing any valid MIME type ending in \`+xml\` regardless of its top-level category (e.g., \`text/example+xml\`), Chrome now minimizes these non-SVG XML responses to \`application/xml\` in \`PerformanceResourceTiming.contentType\`. This update resolves subtle cross-browser interoperability gaps across Resource Timing and Fetch specification handovers.

### Recommendations
- Actionable Advice: Development teams should review client-side monitoring and telemetry code inspecting \`PerformanceResourceTiming.contentType\` to ensure logic accounts for \`application/xml\` on generic \`+xml\` resources. Enterprise administrators should also test custom \`+xml\` mime-type endpoints behind flag configurations like \`--enable-features=SpecCompliantXmlMimeTypes\` to confirm navigation safety checks perform as intended.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @yoavweiss: "That works for me, thank you!! :)..."
- Standards Activity (Mozilla): Latest discussion from @Yelihi: "Hi,  I’m following up on the existing position on PerformanceResourceTiming.contentType. During Blink’s \[Intent to Ship discussion\](https://groups.goo..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Content-type in Resource Timing](https://github.com/WebKit/standards-positions/issues/88) [closed]
- **Mozilla:** [Content-type in Resource Timing](https://github.com/mozilla/standards-positions/issues/705) [closed]

## 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/u/1/issues/566254394) *(issuetracker.google.com)*
  > Chrome updated its XML MIME type detection to achieve full specification compliance with the \[WHATWG MIME Sniffing Standard\](https://mimesniff.spec.whatwg.org/#xml-mime-type) Under the updated behavior, Chromium recognizes \*\*any valid MIME type whose...
- [gendn.dev](https://gendn.dev/v160/spec-compliant-xml-mime-type-detection) *(gendn.dev)*
  > Initial intents and implementations began around Chrome 158 and shipped by default in \*\*Chrome / Edge 160\*\* \*\*Summary:\*\* The official entry and \*Intent to Prototype / Ship\* published by Google Chromium engineers details the underlying code refactorin...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6a922400.e8a51b51.6abb3.033c.GAE%40google.com) *(groups.google.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Google Groups (\`blink-dev\`)\* The change resolves subtle cross-browser interoperability discrepancies when reading resource timings via \`PerformanceResourceTiming\`
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v158/spec-compliant-xml-mime-type-detection/custom-subtype) *(chrome-platform-showcase.com)*
  > \*\*Test Local Builds:\*\* Testing can be performed behind the runtime flag \`--enable-features=SpecCompliantXmlMimeTypes\` or via \`chrome://flags\` on pre-160 builds
- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact emails \[email&#...
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary=https://chromium-review.googl...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg18020.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \*Availability expectation\* &gt;&gt;&gt;&gt;&gt;&gt; Expected to be available by default on Blink platforms after launch &gt;&gt;&gt;&gt;&gt;&gt; approval and default enablement of SpecCompliantXmlMime...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17653.html) *(mail-archive.com)*
  > \*Adoption expectation\* Existing users of PerformanceResourceTiming.contentType will receive spec-compliant values for additional XML MIME types without changing their API usage.
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17652.html) *(mail-archive.com)*
  > \*Availability expectation\* Expected to be available by default on Blink platforms after launch approval and default enablement of SpecCompliantXmlMimeTypes. \*Adoption expectation\* Existing users of PerformanceResourceTiming.contentType will receive s...
- [\[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17651.html) *(mail-archive.com)*
  > Availability expectation Expected to be available by default on Blink platforms after launch approval and default enablement of SpecCompliantXmlMimeTypes. Adoption expectation Existing users of PerformanceResourceTiming.contentType will receive spec-...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Tracking bug #446920095 ↗ (opens in new window) \| ChromeStatus.com entry \| Spec ↗ (opens in new window) \| Docs ↗ (opens in new window) \| Explainer ↗ (opens in new window) \| Explainer ↗ (opens in new window) To fully align with Web standards, Chrome i...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17690.html) *(mail-archive.com)*
  > The occurrence of &gt;&gt; affected non-application &quot;+xml&quot; MIME types is not separately measured by &gt;&gt; this implementation. &gt;&gt; &gt;&gt; \*Availability expectation\* &gt;&gt; Expected to be available by default on Blink platforms a...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17700.html) *(mail-archive.com)*
  > The occurrence of &gt;&gt;&gt; affected non-application &quot;+xml&quot; MIME types is not separately measured by &gt;&gt;&gt; this implementation. &gt;&gt;&gt; &gt;&gt;&gt; \*Availability expectation\* &gt;&gt;&gt; Expected to be available by default ...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17659.html) *(mail-archive.com)*
  > The occurrence of affected non-application &quot;+xml&quot; MIME types is not separately measured by this implementation. \*Availability expectation\* Expected to be available by default on Blink platforms after launch approval and default enablement o...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17721.html) *(mail-archive.com)*
  > The occurrence of &gt;&gt;&gt;&gt;&gt; affected non-application &quot;+xml&quot; MIME types is not separately measured by &gt;&gt;&gt;&gt;&gt; this implementation. &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \*Availability expectation\* &gt;&gt;&gt;&gt;&...
- [\[blink-dev\] Re: Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17657.html) *(mail-archive.com)*
  > Chrome will now recognize valid MIME types whose subtype ends in &gt; \`+xml\` as XML across Chrome and Android WebView, including non-application &gt; types such as \`text/example+xml\` and \`image/example+xml\`. For these &gt; responses, \`PerformanceReso...
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17705.html) *(mail-archive.com)*
  > Chrome will now recognize valid MIME types whose subtype &gt;&gt;&gt;&gt; ends in \`+xml\` as XML across Chrome and Android WebView, including &gt;&gt;&gt;&gt; non-application types such as \`text/example+xml\` and \`image/example+xml\`. &gt;&gt;&gt;&gt; F...
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes/?ver=158&amp=&featId=5152834368700416) *(chromeenterprise.google)*
  > Enterprise web applications that ... classification for dangerous MIME type navigation checks, so &lt;strong&gt;it may block navigations to additional non-application +xml responses&lt;/strong&gt;....
- [Re: \[blink-dev\] Intent to Ship: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17703.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt; Enterprise &gt;&gt;&gt;&gt;&gt;&gt;&gt; web applications that rely on previous \`contentType\` values may observe &gt;&gt;&gt;&gt;&gt;&gt;&gt; behavior changes. Chrome Actor also uses this shared XML classification &gt;&gt;...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Enterprise web applications that rely on previous \`contentType\` values may observe behavior changes. Chrome Actor also uses this shared XML classification for dangerous MIME type navigation checks, so &lt;strong&gt;it may block navigations to additional no...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection](http://www.mail-archive.com/blink-dev@chromium.org/msg17329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Spec-compliant XML MIME type detection Chromestatus Fri, 28 Aug 2026 17:12:57 -0700 Contact email...
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > ChromeStatus entry: https://&lt;strong&gt;chromestatus.com/feature/5092584283308032&lt;/strong&gt;
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com · 2026-09-26T04:31:52)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to re...
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed i...
- [2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27's Blog](https://www.charlie27.com/2026/09/2026-09-27-chrome-%E6%93%B4%E5%A4%A7-xml-mime-%E9%A1%9E%E5%9E%8B%E5%88%A4%E5%AE%9A%E7%AF%84%E5%9C%8D) *(charlie27.com · 2026-09-26T23:22:03)* *(Cites: `https://chromestatus.com/feature/5092584283308032`)*
  > 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 - Charlie27&#039;s Blog Skip to content charlie / dev 前端前線 2026 年 9 月 27 日 2026-09-27 — Chrome 擴大 +xml MIME 類型判定範圍 primary=https://chromestatus.com/feature/5092584283308032 primary=https://chromium-re...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mozilla/standards-positions/issues/705) *(github.com)*
- [github.com](https://github.com/WebKit/standards-positions/issues/88) *(github.com)*
- [Release merge\_pr\_62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62420) *(github.com)*
- [Spec-compliant XML MIME type detection · Issue #1548 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1548) *(github.com)*
- [Recognize \*+xml MIME types behind SpecCompliantXmlMimeTypes by chromium-wpt-export-bot · Pull Request #62420 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/62420) *(github.com)*
- [Weekly hardening: v158 coverage (WebTransport stream hints, XML MIME detection) + auto-research passes by PaulKinlan · Pull Request #22 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/22) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 61 result(s) found across 11 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5092584283308032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"mimesniff.spec.whatwg.org" -site:mimesniff.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Spec-compliant XML MIME type detection" API` — *Core feature API query* (8 returned)
  - `"Spec-compliant XML MIME type detection" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"performanceresourcetiming.contenttype" OR "www.rfc" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Spec-compliant XML MIME type detection" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Spec-compliant XML MIME type detection" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `Chrome "XML MIME type" OR "contentType" "+xml" performance resource timing` — *Finds developer guides and articles explaining Chrome's alignment with WHATWG MIME Sniffing for +xml subtypes and PerformanceResourceTiming.* (8 returned)
  - `PerformanceResourceTiming contentType "application/xml" "+xml"` — *Searches for API usage code snippets where PerformanceResourceTiming contentType reflects minimized XML MIME types.* (8 returned)
  - `Chrome "+xml" MIME type enterprise navigation block OR break` — *Discovers enterprise advisories and breaking change reports for Chrome navigation checks on non-application +xml MIME types.* (8 returned)
  - `site:issues.chromium.org "IsXMLMimeType" OR "+xml" MIME sniffing` — *Tracks Chromium issue tracker discussions around unifying XML MIME type detection and WHATWG MIME Sniffing compliance.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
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
