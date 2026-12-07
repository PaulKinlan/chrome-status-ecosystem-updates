# Remove FencedFrame element and window.fence APIs

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Deprecated

## Overview

Fenced frames are nested frames that embed content onto a page without the ability to share data between the fenced frame and its embedder.   window.fence APIs include Fenced frames Ads reporting (FFAR) JS APIs that were created for privacy-safe ads reporting from FFs created using Protected Audience and SelectURL and getNestedConfigs() to support PA component ads.   This intent is for removing both of these. Fenced frames element removal will be two step as detailed below.  With the removal (or stub API replacement) of PA and selectURL, FFs can no longer be navigated and thus it is safe to remove them. Fenced frames are only able to be navigated using the urn:uuid in a FencedFrameConfig\[1\], which can only be created using the return values from runAdAuction and selectURL. These APIs are being deprecated and removed in M152 as per the following Intent threads: Protected Audience\[2\], Shared Storage\[3\].   Plan: Given that the fenced frames element can no longer be navigated, we propose removing the element from the code in the following phases:  1. M156: Keep the fenced frame element and its associated IDL dependencies as stubs. This is to ensure no JS call throws, e.g.calling fenced-frame-element.config.setSharedStorageContext().   2. M156: In the same milestone we will also stub the window.fence APIs completely. Since there is no FF document navigation, these APIs cannot be invoked anymore, so it will be a no-op.  3. M157 Canary/Beta: Begin a controlled rollout of the stub FF HTML element removal via a field trial. Note that removing the element will resolve it to HTMLUnknownElement.   At this point we are requesting approvals for all of the above steps.  4. M157 Stable: Assuming there are no regressions or breakage after reaching 1% stable, we will request additional approval for full removal of the FF element.   \[1\]https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl \[2\]https://groups.google.com/a/chromium.org/g/blink-dev/c/k\_nubsMb97g/m/awPD4IGLBAAJ \[3\]https://groups.google.com/a/chromium.org/g/blink-dev/c/uh5Ke6qyegc/m/WFTFnhyJBAAJ

### Motivation

As described in the summary section, since fenced frames are no longer able to be navigated to a document, once PA and selectURL are removed, we should also remove FFs API for code health and to remove unused APIs from the web platform.

## Ecosystem Status

- **Momentum:** High (+210 points since 2026-11-02; footprint 440 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** Following Chrome's decision to maintain third-party cookies and retire Privacy Sandbox ad APIs like Protected Audience, Chromium is systematically deprecating and removing the \`&lt;fencedframe&gt;\` element and \`window.fence\` APIs. The deprecation plan executes via an initial API stubbing phase in Chrome 156 to avoid runtime JavaScript exceptions, followed by a full removal in Chrome 157 where \`&lt;fencedframe&gt;\` elements resolve to \`HTMLUnknownElement\`. Since Gecko and WebKit never shipped fenced frames, this removal restores full cross-browser convergence around standard partitioned \`&lt;iframe&gt;\` elements.

### Recommendations
- Actionable Advice: Engineering teams should immediately audit their frontend code to remove references to \`&lt;fencedframe&gt;\`, \`window.fence\`, and \`FencedFrameConfig\` calls. Embedded cross-site content should be updated to standard \`&lt;iframe&gt;\` tags using standard security boundaries like CSP frame-ancestors and storage partitioning mechanisms like CHIPS.
- Marked for deprecation in Chrome 156. Audit codebases and migrate to modern standard alternatives.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Fenced frames overview  \|  Privacy Sandbox](https://privacysandbox.google.com/private-advertising/fenced-frame) *(privacysandbox.google.com)*
  > The proposed removal of the \`&lt;fencedframe&gt;\` element and \`window.fence\` APIs stems from changes in Google's Privacy Sandbox roadmap \*\*Source:\*\* \*privacysandbox.google.com / developer.chrome.com\*
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo) *(groups.google.com)*
  > Consequently, Chromium proposed a multi-stage deprecation and removal plan \*\*Phase 2 (M157): Removal\*\* — Complete removal via a controlled rollout
- [chromium.org](https://issues.chromium.org/issues/538634423) *(issues.chromium.org)*
  > \*\*Phase 1 (M156): Stubbing\*\* — The \`&lt;fencedframe&gt;\` element, IDL bindings, and \`window.fence\` APIs were replaced with non-functional stubs to prevent JavaScript code from throwing immediate execution errors \*\*Source:\*\* \*Web Developer Blogs & Chromium ...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v155/remove-fencedframe-element-and-window-fence-apis/conformance) *(chrome-platform-showcase.com)*
  > Unrecognized \`&lt;fencedframe&gt;\` tags in HTML fallback to \`HTMLUnknownElement\` in DOM trees \*\*Feature Detection Nuances:\*\* \`document.createElement('fencedframe')\` no longer returns an instance of \`HTMLFencedFrameElement\`; instead, it returns a generic \`H...
- [chrome.com](https://developer.chrome.com/docs/privacy-sandbox/status) *(developer.chrome.com)*
  > \*\*Source:\*\* \*privacysandbox.google.com / developer.chrome.com\* \*\*Overview:\*\* Official Privacy Sandbox status tables were updated to reflect that \*\*Fenced Frames\*\*, \*\*Protected Audience\*\*, and \*\*Attribution Reporting\*\* APIs were marked as \*"Deprecated...
- [lucamoretti.io](https://lucamoretti.io/journal/fencedframe-element-removal-audit) *(lucamoretti.io)*
  > \*\*Source:\*\* \*Web Developer Blogs & Chromium Bug/Commit Trackers\* \*\*Overview:\*\* Technical blogs breaking down Chrome release updates (M156–M157) highlighted the transition from stubs to complete removal
- [\[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17144.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Chromestatus Tue, 11 Aug 2026 13:17:20 -0700 Contact email...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17323.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 28 Aug 2026 06:22:35 -...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17565.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Mon, 28 Sep 2026 07:59:54 -...
- [Fenced frames element removal dev tools issue \[539672121\] - Chromium](https://issues.chromium.org/issues/539672121) *(issues.chromium.org)*
  > …Frame API removal feature status entry: &lt;strong&gt;https://chromestatus.com/feature/6366274495053824&lt;/strong&gt; Bug: 539672121 Change-Id: I1862d846d24f3b1bbeeb02ac1d40b98392ede649 Reviewed-on…
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18027.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Mike Taylor Mon, 16 Nov 2026 12:15:49 -080...
- [&lt;fencedframe&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/fencedframe) *(web-platform-dx.github.io)*
  > …see: https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo/m/KcvocvF1DQAJ , &lt;strong&gt;https://chromestatus.com/feature/6366274495053824&lt;/strong&gt;
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17173.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Anton Bershanskyi Thu, 13 Aug 2026 23:34:52 -0700 ...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18026.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs 'Xiaochen Zhou' via blink-dev Mon, 16 Nov ...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17175.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 14 Aug 2026 04:37:36 -0700 On ...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17230.html) *(mail-archive.com)*
  > &lt;strong&gt;Fenced frames are nested frames that embed content onto a page&lt;/strong&gt; · without the ability to share data between the fenced frame and its
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17158.html) *(mail-archive.com)*
  > Do you have use counter numbers by any chance? I also have some concern about the plan here. Removing the feature but keeping the idl as stubs for a release sounds like it would break…
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17234.html) *(mail-archive.com)*
  > &lt;strong&gt;Fenced frames are nested frames that embed content onto a page&lt;/strong&gt; · without the ability to share data between the fenced frame and its
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17167.html) *(mail-archive.com)*
  > &lt;strong&gt;Fenced frames are nested frames that embed content onto a page without&lt;/strong&gt; · the ability to share data between the fenced frame and its embedder.
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;These APIs are being deprecated and removed in M152&lt;/strong&gt; as per the following Intent threads: Protected Audience, Shared Storage.
- [&lt;fencedframe&gt;: deprecated, replace it · deadhead](https://deadhead.cevdet.ch/rules/element/fencedframe) *(deadhead.cevdet.ch · 2026-10-01T00:00:00)*
  > The approved &lt;strong&gt;“Intent to Ship: Remove FencedFrame element and window.fence APIs”&lt;/strong&gt; stubs the element in M156 (with a DevTools removal…
- [fenced-frame-src directive, deprecated with fenced frames](https://centralcsp.com/docs/fenced-frame-src) *(centralcsp.com · 2026-11-29T00:00:00)*
  > …APIs into inert stubs, and from &lt;strong&gt;Chrome 157 a staged rollout removes the element entirely&lt;/strong&gt;, so it parses as an unknown element.
- [fenced-frame - external/github.com/web-platform-tests/wpt - Git at Google](https://chromium.googlesource.com/external/github.com/web-platform-tests/wpt/+/refs/heads/epochs/daily/fenced-frame) *(chromium.googlesource.com)*
  > The API you want to use to generate the &lt;strong&gt;fenced&lt;/strong&gt; frame urn. Either &#x27;fledge&#x27;, &#x27;sharedstorage&#x27;, or default (case-insensitive).
- [Fenced Frame: Guidelines for Feature Behavior](https://chromium.googlesource.com/chromium/src/+/master/content/browser/fenced_frame/README.md) *(chromium.googlesource.com)*
  > …completely break the feature, since it will just be acting as if the fenced frame were its own separate tab. Because of that, the &lt;strong&gt;fenced frame should act as the main frame for this call&lt;/strong&gt;.
- [content/browser/fenced\_frame - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/lkgr/content/browser/fenced_frame) *(chromium.googlesource.com)*
  > If you determine that your feature needs a fenced frame to access the outer frame tree (i.e. act as an iframe), you must ensure that &lt;strong&gt;no information can leak across the fenced boundary&lt;/strong&gt;.
- [5 Security Rules of Fenced Frames in Modern Browsers - Sendwin](https://blog.send.win/5-security-rules-of-fenced-frames-in-modern-browsers) *(blog.send.win · 2026-08-07T04:34:47)*
  > Consequently, scripts running inside a &lt;strong&gt;fenced&lt;/strong&gt; frame can still query hardware capability &lt;strong&gt;APIs&lt;/strong&gt;—such as WebGL renderer strings, canvas…
- [Fenced frames overview  \|  Privacy Sandbox](https://developers.google.com/privacy-sandbox/relevance/fenced-frame) *(developers.google.com · 2026-08-14T00:00:00)*
  > Then, the &lt;strong&gt;config object is set as the config attribute on the fenced frame element&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17145.html) *(mail-archive.com)*
  > M154: In the same milestone &lt;strong&gt;we will also remove the window.fence APIs&lt;/strong&gt; · completely. Since there is no FF document navigation, these APIs cannot be
- [fenced-frame-src directive, deprecated with fenced frames](https://centralcsp.com/en/docs/web-security/policies/content-security-policy/directives/fenced-frame-src) *(centralcsp.com · 2026-11-29T00:00:00)*
  > …&lt;fencedframe&gt; element is an inert stub that cannot navigate, and its &lt;strong&gt;removal rolls out from Chrome 157&lt;/strong&gt;. MDN lists it as removed in 156.
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17168.html) *(mail-archive.com)*
  > M155 Stable: Assuming there are no regressions or breakage after &gt;&gt;&gt; reaching 1% stable, &lt;strong&gt;we will request additional approval for full removal&lt;/strong&gt; of &gt;&gt;&gt; the FF element.
- [Privacy Sandbox feature status](https://privacysandbox.google.com/overview/status) *(privacysandbox.google.com · 2026-11-20T00:00:00)*
  > &lt;strong&gt;Deprecated and removed from Chrome&lt;/strong&gt;. · Intent to Ship: Remove FencedFrame element and window.fence APIs · Chrome Platform Status
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17273.html) *(mail-archive.com)*
  > These APIs &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; are being &lt;strong&gt;deprecated and removed in M152&lt;/strong&gt; as per the following Intent &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; threads: Protected Audience, Shared Storage.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17144.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Chromestatus Tue, 11 Aug 2026 13:17:20 -0700 Con...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17323.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 28 Aug 2026 ...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17565.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Mon, 28 Sep 2026 ...
- [Fenced frames element removal dev tools issue \[539672121\] - Chromium](https://issues.chromium.org/issues/539672121) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > …Frame API removal feature status entry: &lt;strong&gt;https://chromestatus.com/feature/6366274495053824&lt;/strong&gt; Bug: 539672121 Change-Id: I1862d846d24f3b1bbeeb02ac1d40b98392ede649 Reviewed-on…
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18027.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Mike Taylor Mon, 16 Nov 2026 12:...
- [&lt;fencedframe&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/fencedframe) *(web-platform-dx.github.io)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > …see: https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo/m/KcvocvF1DQAJ , &lt;strong&gt;https://chromestatus.com/feature/6366274495053824&lt;/strong&gt;
- [Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/30) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17173.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Anton Bershanskyi Thu, 13 Aug 2026 23:34...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18026.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs 'Xiaochen Zhou' via blink-dev Mo...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17175.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 14 Aug 2026 04:37:36...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17230.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > &lt;strong&gt;Fenced frames are nested frames that embed content onto a page&lt;/strong&gt; · without the ability to share data between the fenced frame and its
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17158.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > Do you have use counter numbers by any chance? I also have some concern about the plan here. Removing the feature but keeping the idl as stubs for a release sounds like it would break…
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17234.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > &lt;strong&gt;Fenced frames are nested frames that embed content onto a page&lt;/strong&gt; · without the ability to share data between the fenced frame and its
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17167.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > &lt;strong&gt;Fenced frames are nested frames that embed content onto a page without&lt;/strong&gt; · the ability to share data between the fenced frame and its embedder.

## 📚 Platform Documentation & Specifications

- [Window: fence property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/fence) *(developer.mozilla.org)*
- [&lt;fencedframe&gt; HTML fenced frame element - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fencedframe) *(developer.mozilla.org)*
- [Fenced Frame API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fenced_frame_API) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFencedFrameElement) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/FencedFrameConfig/setSharedStorageContext) *(developer.mozilla.org)*
- [Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/30) *(github.com)*
- [\[rule\] element/fencedframe · Issue #431 · cevdetta/deadhead · GitHub](https://github.com/cevdetta/deadhead/issues/431) *(github.com)*
- [\[rule\] element/fencedframe · Issue #110 · cevdetta/deadhead · GitHub](https://github.com/cevdetta/deadhead/issues/110) *(github.com)*
- [Fence - Web APIs - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Fence) *(developer.mozilla.org)*
- [Window - Web APIs - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Window) *(developer.mozilla.org)*
- [FencedFramesBreakoutNotes](https://www.w3.org/2024/09/fencedframes-20240925.html) *(w3.org)*
- [FencedFrameConfig](https://developer.mozilla.org/en-US/docs/Web/API/FencedFrameConfig) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 47 result(s) found across 12 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/6366274495053824" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/fenced-frame/blob/master/explainer/README.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/fenced-frame" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" API` — *Core feature API query* (7 returned)
  - `"Remove FencedFrame element and window.fence APIs" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.fence" OR "element.config" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"fencedframe" element removal Chrome OR Chromium` — *Discovers news, announcements, and ecosystem impact regarding the removal of the FencedFrame HTML element in Chrome.* (8 returned)
  - `HTMLFencedFrameElement OR window.fence deprecation removal` — *Finds WebIDL specifications, developer documentation, and code examples affected by the removal of HTMLFencedFrameElement and window.fence APIs.* (8 returned)
  - `"fenced frame" deprecation "Protected Audience" OR "Shared Storage"` — *Searches for blog posts and developer guides discussing the retirement of Fenced Frames and associated Privacy Sandbox APIs.* (8 returned)
  - `site:groups.google.com/a/chromium.org/g/blink-dev "Intent to Remove: FencedFrame"` — *Finds official Blink-dev Intent to Remove discussion threads and web platform developer feedback.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6366274495053824)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6366274495053824)
- [Specification](https://wicg.github.io/fenced-frame)
- [Chromium Tracking Bug](https://issues.chromium.org/538634423)
