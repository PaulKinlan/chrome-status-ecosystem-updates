# Permissions Policy: focus-without-user-activation

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Gives embedders control over programmatic focus from embedded content via the \`focus-without-user-activation\` permissions policy. When the policy is denied for the initiating frame, programmatic focus changes (from \`element.focus()\`, \`autofocus\`, \`window.focus()\`, and the focusing steps for dialogs and popovers) are blocked unless that frame has transient user activation or focus is already within its subtree. This does not prevent dialogs or popovers from opening. User-initiated focus such as clicking or tabbing is never affected. Chromium's existing restriction on autofocus in cross-origin iframes is unchanged: the policy can further restrict autofocus, but allowing it does not enable autofocus in a cross-origin frame.  The policy can be set via a \`Permissions-Policy\` HTTP response header or the iframe \`allow\` attribute. Focus delegation is supported: a parent frame that has focus can programmatically pass focus to a child iframe, even if the child has the policy denied, and once a frame has focus it can move focus within its own subtree.

### Motivation

Embedded third-party content such as ads, widgets, and iframes can programmatically steal input focus from the top-level page without any user interaction, silently redirecting keystrokes and creating security and accessibility problems. This was originally reported by engineers working on advertising security for large publishers.  Today developers have no reliable way to prevent it: the sandbox attribute disables JavaScript entirely, breaking most embedded content, and JavaScript focus-reclaiming hacks using blur listeners or polling are unreliable, cause visible focus flickering, and do not scale across multiple iframes. This policy provides fine-grained, declarative control over programmatic focus from embedded content.

## Ecosystem Status

- **Momentum:** High (+100 points since 2026-11-16; footprint 475 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`focus-without-user-activation\` Permissions Policy addresses a long-standing vulnerability where embedded third-party frames silently hijack user focus and keystrokes without prior user interaction. Originating from collaboration between Microsoft and Google and shipping enabled by default in Chromium browsers, the specification integrates directly into the WHATWG HTML standard with solid architectural consensus. The feature resolves acute security and accessibility headaches for host applications and publishers while preserving legitimate internal focus delegation.

### Recommendations
- Actionable Advice: Publishers and app host platforms should adopt \`focus-without-user-activation\` immediately as a progressive enhancement via HTTP \`Permissions-Policy\` headers or iframe \`allow\` attributes to secure embedded widgets and ads. Because older or non-supporting browsers safely ignore unrecognized policy tokens, enabling it now provides immediate defense-in-depth across Chromium-based browsers without risking backwards compatibility.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @aprotyas: "Given our supportive position, there's now a bug tracking the WebKit implementation for \`focus-without-user-activation\`: https://bugs.webkit.org/show\_..."
- Standards Activity (Mozilla): Latest discussion from @ffiori: "cc @smaug---- @zcorpan..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\`focus-without-user-activation\` feature policy](https://github.com/WebKit/standards-positions/issues/406) [closed]
- **Mozilla:** [\`focus-without-user-activation\` feature policy](https://github.com/mozilla/standards-positions/issues/1080) [open]
- **W3C TAG:** ['focus-without-user-activation' permissions policy](https://github.com/w3ctag/design-reviews/issues/1066) [closed]

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/f82b2575-2d9c-44db-9d2b-50c0b55d863c%40chromium.org) *(groups.google.com)*
  > Led by Microsoft engineers (Fernando Fiori, Daniel Clark) in collaboration with Google An Origin Trial ran from Chrome 149 through Chrome 152 before reaching general desktop and Android availability in Chrome 158
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/34f4ce76618b0b38da98f21bd9c33884f981a4ce) *(chromium.googlesource.com)*
  > Led by Microsoft engineers (Fernando Fiori, Daniel Clark) in collaboration with Google Specifies the algorithmic integration into the HTML focus steps
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/security?hl=zh-tw) *(developer.chrome.com)*
  > In official Chrome developer security guidelines, Google added \`focus-without-user-activation\` to the recommended suite of Permissions Policies for modern web defense
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/security?hl=de) *(developer.chrome.com)*
  > In official Chrome developer security guidelines, Google added \`focus-without-user-activation\` to the recommended suite of Permissions Policies for modern web defense
- [loaiamr.com](https://www.loaiamr.com/blog/focus-without-user-activation-iframes) *(loaiamr.com)*
  > Tutorials and developer blogs celebrated this feature as the long-overdue solution to "focus theft
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: P...
- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus Wed, 08 Apr 2026 16:33:18 -0700...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Mon, ...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](https://www.mail-archive.com/blink-dev@chromium.org/msg16301.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Mike Taylor Thu, 09 Apr 2026 07:28:0...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17811.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Wed, 21 Oct 2026 06:09:59 -0700 I th...
- [\[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17736.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Wed, 14 Oct 2026 22:57:23...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17798.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Mon, 19 Oct 2026 18:09:12 -0700 This...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17777.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;Permissions Policy&lt;/strong&gt;: &lt;strong&gt;focus-without-user-activation&lt;/strong&gt; · Alex Russell Mon, 19 Oct 2026 11:17:45 -0700 · LGTM1, pending…
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16442.html) *(mail-archive.com)*
  > No concerns - good luck on the trial! On 5/4/26 1:38 p.m., &#x27;Fernando Fiori&#x27; via blink-dev wrote: · Google Groups &quot;blink-dev&quot; group.
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > The &lt;strong&gt;focus-without-user-activation permissions policy&lt;/strong&gt; gives you control over programmatic focus changes that are made by a web page that&#x27;s…
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17742.html) *(mail-archive.com)*
  > &lt;strong&gt;Microsoft Teams has already adopted the focus-without-user-activation&lt;/strong&gt; &lt;strong&gt;permissions policy and rolled it out in public preview&lt;/strong&gt;. They&#x27;re expected to
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17755.html) *(mail-archive.com)*
  > &lt;strong&gt;permissions policy and rolled it out in public preview&lt;/strong&gt;. They&#x27;re expected to · use the feature by default as soon as it ships.
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17840.html) *(mail-archive.com)*
  > &lt;strong&gt;Microsoft Teams has already adopted&lt;/strong&gt; the &lt;strong&gt;focus-without-user-activation permissions policy and rolled it out&lt;/strong&gt; · public preview. They&#x27;re expected to use the feature by default as soon
- [Chrome 148 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-148-beta) *(developer.chrome.com · 2026-04-08T00:00:00)*
  > &lt;strong&gt;You can set the policy through a Permissions-Policy HTTP response header or the iframe allow attribute&lt;/strong&gt;. Focus delegation is supported.
- [focus-without-user-activation](https://csplite.com/fp176) *(csplite.com)*
  > HTTP security headers Content-Security-&lt;strong&gt;Policy&lt;/strong&gt; and Feature-Policy, how to protect against XSS, substitution and injection Ads, how to ensure the anonymity and privacy of Internet users
- [Google Chrome 158 stable version released, adding features such as web app installation and WebHID support for the Android version. - GIGAZINE](https://gigazine.net/gsc_news/en/20261118-google-chrome-158) *(gigazine.net · 2026-11-18T00:00:00)*
  > …large amounts of audio data. - &lt;strong&gt;The &#x27;focus-without-user-activation&#x27; permission will be added to the Permissions Policy&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17808.html) *(mail-archive.com)*
  > Gives embedders control over programmatic focus from embedded content · &lt;strong&gt;via the focus-without-user-activation permissions policy&lt;/strong&gt;. When the
- [Intent to Ship: Feature Policy 'focus-without-user-activation'](https://groups.google.com/a/chromium.org/g/blink-dev/c/pnUiTrLHHmw/m/CDN1s3F1BQAJ) *(groups.google.com)*
  > A feature policy to restrict the use of programmatic &lt;strong&gt;focus&lt;/strong&gt;, when not triggered by &lt;strong&gt;user activation&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Exp...
- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus Wed, 08 Apr 2026 16:3...
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com · 2026-08-14T17:31:47)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. R...
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com · 2026-11-18T08:26:58)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Source: chrome 158.0.8127.36 &lt;strong&gt;(https://chromestatus.com/feature/5179186249465856)&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](https://www.mail-archive.com/blink-dev@chromium.org/msg16301.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Mike Taylor Thu, 09 Apr 20...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17811.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Wed, 21 Oct 2026 06:09:59 ...
- [\[HTTP\] Add Permissions-Policy directive focus-without-user-activation by bershanskiy · Pull Request #31173 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31173) *(github.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Sources: - &lt;strong&gt;https://chromestatus.com/feature/5179186249465856&lt;/strong&gt; -… Browser compatibility data for Web technologies as displayed on MDN - \[HTTP\] Add…
- [\[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17736.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Wed, 14 Oct 202...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17798.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Mon, 19 Oct 2026 18:09:12 ...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17777.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;Permissions Policy&lt;/strong&gt;: &lt;strong&gt;focus-without-user-activation&lt;/strong&gt; · Alex Russell Mon, 19 Oct 2026 11:17:45 -0700 · LGTM1, pending…
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16442.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > No concerns - good luck on the trial! On 5/4/26 1:38 p.m., &#x27;Fernando Fiori&#x27; via blink-dev wrote: · Google Groups &quot;blink-dev&quot; group.

## 📚 Platform Documentation & Specifications

- [webappsec-permissions-policy/policies/focus-without-user-activation.md at main · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/blob/main/policies/focus-without-user-activation.md) *(github.com)*
- [Permissions Policy - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy) *(developer.mozilla.org)*
- [w3.org](https://www.w3.org/groups/wg/webappsec/activity) *(w3.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/406) *(github.com)*
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com)*
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com)*
- [\[HTTP\] Add Permissions-Policy directive focus-without-user-activation by bershanskiy · Pull Request #31173 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31173) *(github.com)*
- [Add focus-without-user-activation permissions policy · Issue #4487 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4487) *(github.com)*
- [\[focus-without-user-activation\] Update explainer by ffiori · Pull Request #584 · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/pull/584) *(github.com)*
- [focus-without-user-activation permissions policy · Issue #990 · web-platform-dx/developer-signals · GitHub](https://github.com/web-platform-dx/developer-signals/issues/990) *(github.com)*
- [The hidden attribute](https://html.spec.whatwg.org/multipage/interaction.html) *(html.spec.whatwg.org)*
- [Remove focus-without-user-activation from the security guide by rviscomi · Pull Request #3652 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/pull/3652) *(github.com)*
- [webappsec-permissions-policy/policies/focus-without-user-activation.md at main · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/blob/main/policies/focus-without-user-activation.md?plain=1) *(github.com)*
- [\[focus-without-user-activation\] Clarify focus behavior across browsing contexts when policy is denied · Issue #11839 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11839) *(github.com)*
- [feature-policy/policies/focus-without-user-activation.md at master · jpchase/feature-policy · GitHub](https://github.com/jpchase/feature-policy/blob/master/policies/focus-without-user-activation.md) *(github.com)*
- [Feature Policy: \`focus-without-user-activation\` by siliu1 · Pull Request #10672 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/10672) *(github.com)*
- [\[focus-without-user-activation\] Base permission on the initiating document by ffiori · Pull Request #11519 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/11519) *(github.com)*
- [Should \`focus-without-user-activation\` be able to allow cross-origin autofocus? · Issue #13105 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13105) *(github.com)*
- [\[focus-without-user-activation\] Parent frame should be able to focus a child with policy denied · Issue #12032 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12032) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **35 verified relevant**
  - `"chromestatus.com/feature/5179186249465856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"html.spec.whatwg.org" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" API` — *Core feature API query* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"focus-without-user-activation" OR "element.focus()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (3 returned)
  - `"focus-without-user-activation" permissions policy (guide OR tutorial OR "how to")` — *Discovers practical guides and developer tutorials explaining how to configure the focus-without-user-activation policy to stop focus stealing.* (8 returned)
  - `"Permissions-Policy: focus-without-user-activation" OR "allow=\"focus-without-user-activation"` — *Targets code snippets and configuration examples demonstrating HTTP response headers and iframe allow attributes in practice.* (8 returned)
  - `"focus-without-user-activation" ("intent to ship" OR "standards-positions" OR "Chromium")` — *Finds browser vendor implementation status, intent-to-ship threads, and standard position discussions across Chromium, Mozilla, and WebKit.* (8 returned)
  - `"focus-without-user-activation" (site:github.com/whatwg OR site:github.com/w3c OR site:groups.google.com)` — *Surfaces specification discussions, issue tracker debates, and web developer feedback regarding programmatic focus restrictions.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 7 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5179186249465856)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5179186249465856)
- [Specification](https://html.spec.whatwg.org/#focus-without-user-activation-feature)
- [Chromium Tracking Bug](https://crbug.com/40095111)
