# Remove FencedFrame element and window.fence APIs

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Deprecated

## Overview

Fenced frames are nested frames that embed content onto a page without the ability to share data between the fenced frame and its embedder.   window.fence APIs include Fenced frames Ads reporting (FFAR) JS APIs that were created for privacy-safe ads reporting from FFs created using Protected Audience and SelectURL and getNestedConfigs() to support PA component ads.   This intent is for removing both of these. Fenced frames element removal will be two step as detailed below.  With the removal (or stub API replacement) of PA and selectURL, FFs can no longer be navigated and thus it is safe to remove them. Fenced frames are only able to be navigated using the urn:uuid in a FencedFrameConfig\[1\], which can only be created using the return values from runAdAuction and selectURL. These APIs are being deprecated and removed in M152 as per the following Intent threads: Protected Audience\[2\], Shared Storage\[3\].   Plan: Given that the fenced frames element can no longer be navigated, we propose removing the element from the code in the following phases:  1. M156: Keep the fenced frame element and its associated IDL dependencies as stubs. This is to ensure no JS call throws, e.g.calling fenced-frame-element.config.setSharedStorageContext().   2. M156: In the same milestone we will also stub the window.fence APIs completely. Since there is no FF document navigation, these APIs cannot be invoked anymore, so it will be a no-op.  3. M157 Canary/Beta: Begin a controlled rollout of the stub FF HTML element removal via a field trial. Note that removing the element will resolve it to HTMLUnknownElement.   At this point we are requesting approvals for all of the above steps.  4. M157 Stable: Assuming there are no regressions or breakage after reaching 1% stable, we will request additional approval for full removal of the FF element.   \[1\]https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl \[2\]https://groups.google.com/a/chromium.org/g/blink-dev/c/k\_nubsMb97g/m/awPD4IGLBAAJ \[3\]https://groups.google.com/a/chromium.org/g/blink-dev/c/uh5Ke6qyegc/m/WFTFnhyJBAAJ

### Motivation

As described in the summary section, since fenced frames are no longer able to be navigated to a document, once PA and selectURL are removed, we should also remove FFs API for code health and to remove unused APIs from the web platform.

## Ecosystem Status

- **Momentum:** Moderate (+150 points since 2026-10-19; footprint 400 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** Following Chrome's strategic pivot on third-party cookie handling and the removal of underlying Privacy Sandbox primitives like Protected Audience and Shared Storage selectURL, the \`&lt;fencedframe&gt;\` element and \`window.fence\` APIs are being phased out. Chromium is stubbing these interfaces in Chrome 156 before initiating a full removal rollout in Chrome 157, where \`&lt;fencedframe&gt;\` will resolve to \`HTMLUnknownElement\`. Because non-Chromium browser engines never implemented fenced frames, this removal eliminates un-navigable platform clutter and aligns Chrome back toward baseline web standards.

### Recommendations
- Actionable Advice: Development teams using \`&lt;fencedframe&gt;\` or \`window.fence\` in Privacy Sandbox trials should immediately migrate embedded contexts to standard \`&lt;iframe&gt;\` elements paired with storage partitioning and explicit message passing. Codebases should remove references to \`FencedFrameConfig\` and \`window.fence\` before Chrome 157 to avoid unexpected fallback behavior when the element resolves to \`HTMLUnknownElement\`.
- Marked for deprecation in Chrome 156. Audit codebases and migrate to modern standard alternatives.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [adplayer.pro](https://adplayer.pro/glossary/fenced-frames) *(adplayer.pro)*
  > The \*\*Fenced Frame (\`&lt;fencedframe&gt;\`) element\*\* and \*\*\`window.fence\` APIs\*\* were originally introduced as part of Google's Privacy Sandbox initiative They provided an isolated frame context designed to securely embed cross-site content (such as ad cre...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo/?hl=hi) *(groups.google.com)*
  > They provided an isolated frame context designed to securely embed cross-site content (such as ad creatives from Protected Audience auctions or Shared Storage \`selectURL\`) without allowing data sharing between the embedded content and the embedding p...
- [chromium.org](https://issues.chromium.org/539672121) *(issues.chromium.org)*
  > Details developer debugging: A Chrome DevTools warning issue will trigger whenever a \`&lt;fencedframe&gt;\` element is instantiated during the stub phase \*\*Issues\*\*: Issue \`538634423\` (\*Fenced Frames stub and removal\*) and Issue \`539672121\` (\*Add DevTools i...
- [Fenced frames overview  \|  Privacy Sandbox](https://privacysandbox.google.com/private-advertising/fenced-frame) *(privacysandbox.google.com)*
  > Guides developers to revert back to standard partitioned \`&lt;iframe&gt;\` elements or alternative privacy-preserving techniques \*\*Page\*\*: \*Fenced Frames Overview & Feature Status\*
- [chromium.org](https://issues.chromium.org/issues/538634423) *(issues.chromium.org)*
  > \*\*Issues\*\*: Issue \`538634423\` (\*Fenced Frames stub and removal\*)
- [\[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17144.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Chromestatus Tue, 11 Aug 2026 13:17:20 -0700 Contact email...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17323.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 28 Aug 2026 06:22:35 -...
- [Fenced frames element removal dev tools issue \[539672121\] - Chromium](https://issues.chromium.org/issues/539672121) *(issues.chromium.org)*
  > Fenced frames: Add DevTools issue ...k/renderer/core/frame/deprecation/README.md &lt;strong&gt;Fenced Frame API removal&lt;/strong&gt; feature status entry: https://chromestatus.com/feature/6366274495053824 Bug: 539672121 Change-Id: I1862d846d24f3b1bbeeb02ac1d40...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17565.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Mon, 28 Sep 2026 07:59:54 -...
- [&lt;fencedframe&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/fencedframe) *(web-platform-dx.github.io)*
  > For more information, see: https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo/m/KcvocvF1DQAJ , https://&lt;strong&gt;chromestatus.com/feature/6366274495053824&lt;/strong&gt;
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17173.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Anton Bershanskyi Thu, 13 Aug 2026 23:34:52 -0700 ...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17158.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Vladimir Levin Wed, 12 Aug 2026 08:59:55 -0700 Do ...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17175.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 14 Aug 2026 04:37:36 -0700 On ...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17230.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Xiaochen Zhou Wed, 19 Aug 2026 08:33:21 -0700 &gt; Do...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17145.html) *(mail-archive.com)*
  > \[1\] https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl \[2\] https://groups.google.com/a/chromium.org/g/blink-dev/c/k\_nubsMb97g/m/awPD4IGLBAAJ \[3\] https://groups.google.com...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17167.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \[1\] &gt;&gt; https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl &gt;&gt; &gt;&gt; \[2\] &gt;&gt; https://groups.google.com/a/chromium.org/g/blink-dev/c/k\_...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17273.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; \[1\] &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl &gt;&gt;&gt;&gt;...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17168.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; \[1\] &gt;&gt;&gt; https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl &gt;&gt;&gt; &gt;&gt;&gt; \[2\] &gt;&gt;&gt; https://groups.google.com/a/chrom...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg18026.html) *(mail-archive.com)*
  > Fenced frames element &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; removal will be two step as detailed below. &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; With the removal (or stub API replacement) of PA and selectURL, &gt;&gt;&gt;&gt;&gt;&gt;&gt;&g...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > Fenced frames element removal will be two step as detailed below. With the removal (or stub API replacement) of PA and selectURL, FFs can no longer be navigated and thus it is safe to remove them. Fenced frames are only able to be navigated using the...
- [&lt;fencedframe&gt;: deprecated, replace it · deadhead](https://deadhead.cevdet.ch/rules/element/fencedframe) *(deadhead.cevdet.ch · 2026-10-01T00:00:00)*
  > The approved “Intent to Ship: Remove FencedFrame element and window.fence APIs” &lt;strong&gt;stubs the element in M156 (with a DevTools removal warning) and runs a removal field trial on Canary and Beta in M157&lt;/strong&gt;.
- [5 Security Rules of Fenced Frames in Modern Browsers - Sendwin](https://blog.send.win/5-security-rules-of-fenced-frames-in-modern-browsers) *(blog.send.win · 2026-08-07T04:34:47)*
  > By correlating resource fetch durations with known asset catalog sizes, an aggressive tracking script running on the top-level site can infer which specific advertisement or content element was rendered inside the fenced frame. Fenced frames execute ...
- [Fenced frames overview  \|  Privacy Sandbox](https://developers.google.com/privacy-sandbox/relevance/fenced-frame) *(developers.google.com · 2026-08-14T00:00:00)*
  > Once you have obtained the config, you can assign it to a fenced frame&#x27;s config attribute to navigate the frame to the resource represented by the config. Earlier versions of Chrome don&#x27;t support the resolveToConfig property, so you must st...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17234.html) *(mail-archive.com)*
  > With the removal &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; (or &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; stub API replacement) of PA and selectURL, FFs can no longer be &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; navigated &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; and thus it is safe to ...
- [SMS OTP same-TLD gate bypass in fenced frames via GetMainFrame origin confusion \[562225226\] - Chromium](https://issues.chromium.org/issues/562225226) *(issues.chromium.org)*
  > The patch re-exposes the already-implemented script-constructed-config path (FencedFrameConfig::Create, HTMLFencedFrameElement::NavigateToConfig() documents &quot;config\_ was constructed from script&quot;; browser-side FencedFrame::Navigate accepts s...
- [Search Conversations](https://groups.google.com/a/chromium.org/g/blink-dev/search?q=Intent+to+Ship) *(groups.google.com)*
  > Intent to Ship: Remove FencedFrame element and window.fence APIs
- [docs.rodeo - &lt;fencedframe&gt;: The Fenced Frame element](https://docs.rodeo/en-US/docs/Web/HTML/Reference/Elements/fencedframe) *(docs.rodeo)*
  > To set what content will be shown in a &lt;fencedframe&gt;, a utilizing API (such as Protected Audience or Shared Storage) generates a {{domxref(&quot;FencedFrameConfig&quot;)}} object, which is then set as the value of the &lt;fencedframe&gt;&#x27;s...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17144.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Remove FencedFrame element and window.fence APIs Chromestatus Tue, 11 Aug 2026 13:17:20 -0700 Con...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17323.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 28 Aug 2026 ...
- [Fenced frames element removal dev tools issue \[539672121\] - Chromium](https://issues.chromium.org/issues/539672121) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Fenced frames: Add DevTools issue ...k/renderer/core/frame/deprecation/README.md &lt;strong&gt;Fenced Frame API removal&lt;/strong&gt; feature status entry: https://chromestatus.com/feature/6366274495053824 Bug: 539672121 Change-Id: I1862d846d24f3b1bbe...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17565.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Mon, 28 Sep 2026 ...
- [&lt;fencedframe&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/fencedframe) *(web-platform-dx.github.io)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > For more information, see: https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo/m/KcvocvF1DQAJ , https://&lt;strong&gt;chromestatus.com/feature/6366274495053824&lt;/strong&gt;
- [Release merge\_pr\_62917 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62917) *(github.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > This CL &lt;strong&gt;removes internal fenced frames code while continuing to support the FF stub as per the I2S for fenced frames removal&lt;/strong&gt;: https://chromestatus.com/feature/6366274495053824
- [Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/30) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17173.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6366274495053824`)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Anton Bershanskyi Thu, 13 Aug 2026 23:34...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17158.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Vladimir Levin Wed, 12 Aug 2026 08:59:55...
- [design-reviews#838: Specification review for fenced frames](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/838) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > Regarding the explainer feedback, I was really hopeful that https://&lt;strong&gt;github.com/WICG/fenced-frame/blob/master/explainer/README.md&lt;/strong&gt; would be sufficient to review.
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17175.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Shivani Sharma Fri, 14 Aug 2026 04:37:36...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17230.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs Xiaochen Zhou Wed, 19 Aug 2026 08:33:21 ...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17145.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > \[1\] https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl \[2\] https://groups.google.com/a/chromium.org/g/blink-dev/c/k\_nubsMb97g/m/awPD4IGLBAAJ \[3\] https://groups....
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17167.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > &gt;&gt; &gt;&gt; \[1\] &gt;&gt; https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl &gt;&gt; &gt;&gt; \[2\] &gt;&gt; https://groups.google.com/a/chromium.org/g/blin...
- [Re: \[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17273.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; \[1\] &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl &gt;&g...
- [\[blink-dev\] Re: Intent to Ship: Remove FencedFrame element and window.fence APIs](http://www.mail-archive.com/blink-dev@chromium.org/msg17168.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/fenced-frame/blob/master/explainer/README.md`)*
  > &gt;&gt;&gt; &gt;&gt;&gt; \[1\] &gt;&gt;&gt; https://source.chromium.org/chromium/chromium/src/+/main:third\_party/blink/renderer/core/html/fenced\_frame/fenced\_frame\_config.idl &gt;&gt;&gt; &gt;&gt;&gt; \[2\] &gt;&gt;&gt; https://groups.google.c...

## 📚 Platform Documentation & Specifications

- [Window: fence property - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/fence) *(developer.mozilla.org)*
- [&lt;fencedframe&gt; HTML fenced frame element - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fencedframe) *(developer.mozilla.org)*
- [Fenced Frame API - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fenced_frame_API) *(developer.mozilla.org)*
- [Release merge\_pr\_62917 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_62917) *(github.com)*
- [Remove FencedFrame element and window.fence APIs · Issue #30 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/30) *(github.com)*
- [design-reviews#838: Specification review for fenced frames](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/838) *(tag-github-bot.w3.org)*
- [\[rule\] element/fencedframe · Issue #110 · cevdetta/deadhead · GitHub](https://github.com/cevdetta/deadhead/issues/110) *(github.com)*
- [Fence - Web APIs - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Fence) *(developer.mozilla.org)*
- [GitHub - WICG/fenced-frame: Proposal for a strong boundary between a page and its embedded content · GitHub](https://github.com/wicg/fenced-frame) *(github.com)*
- [GitHub - WICG/shared-storage: Explainer for proposed web platform Shared Storage API · GitHub](https://github.com/wicg/shared-storage) *(github.com)*
- [HTMLFencedFrameElement - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFencedFrameElement) *(developer.mozilla.org)*
- [HTMLFencedFrameElement: config property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFencedFrameElement/config) *(developer.mozilla.org)*
- [FencedFrameConfig](https://developer.mozilla.org/en-US/docs/Web/API/FencedFrameConfig) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 12 planned queries — **35 verified relevant**
  - `"chromestatus.com/feature/6366274495053824" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/fenced-frame/blob/master/explainer/README.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/fenced-frame" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" API` — *Core feature API query* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.fence" OR "element.config" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Remove FencedFrame element and window.fence APIs" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"fencedframe" OR "HTMLFencedFrameElement" OR "window.fence" deprecation OR removal OR migration` — *Discover blog posts and developer guides explaining the deprecation and removal strategy for FencedFrames.* (8 returned)
  - `"HTMLFencedFrameElement" OR "window.fence" OR "FencedFrameConfig" site:chromium.org OR site:github.com/WICG` — *Locate technical spec discussions, WebIDL interface definitions, and code commits for stubbing and removing window.fence.* (5 returned)
  - `"Intent to Deprecate and Remove" "FencedFrame" OR "window.fence" site:groups.google.com/a/chromium.org/g/blink-dev` — *Search Blink-dev mailing list threads discussing the multi-phase removal plan for FencedFrame elements.* (1 returned)
  - `"fencedframe" OR "HTMLFencedFrameElement" "HTMLUnknownElement" OR "Protected Audience"` — *Track web developer sentiment and web compatibility impact as fenced frames fall back to HTMLUnknownElement.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Dev.to Community Blogs:** 6 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6366274495053824)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6366274495053824)
- [Specification](https://wicg.github.io/fenced-frame)
- [Chromium Tracking Bug](https://issues.chromium.org/538634423)
