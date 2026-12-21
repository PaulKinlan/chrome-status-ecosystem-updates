# WebAppLaunch: user activation on focus-existing launch delivery

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Grants transient user activation to an installed web app's existing window when a launch is delivered into it through the launch\_handler "focus-existing" client mode. Today the launchQueue consumer runs without activation even though the user clicked a link, shortcut, file, or share that caused the launch, so the page cannot call activation-gated APIs such as window.open() or requestFullscreen() in response. With activation granted at delivery, apps that use focus-existing to avoid duplicate windows can still open a separate window when the launched URL belongs to a different document or workspace, in the same way a click on a Notification created by the page already activates that page.

### Motivation

launch\_handler "focus-existing" routes every launch into the most recently used app window and delivers LaunchParams with no user activation, so the launchQueue consumer cannot open a window for a launch that belongs to a different document or workspace, nor call other activation-gated APIs. Each launch is one user action outside the app. Precedent: a click on a Notification created by the page activates that page; notificationclick grants a service worker window interaction. Developer report: https://github.com/WICG/manifest-incubations/issues/141

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-30; footprint 160 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Enabled by default starting in Chrome 160, this enhancement resolves a long-standing limitation in the Web App Launch Handler specification by granting transient user activation to an installed PWA's existing window upon delivering a launch under the 'focus-existing' mode. This change allows launchQueue consumers to execute activation-gated APIs like window.open() or requestFullscreen() without triggering popup blockers, unlocking multi-window document and workspace routing for desktop PWAs. However, the underlying Launch Handler API remains confined to Chromium browsers, leaving overall cross-engine interoperability in limited availability.

### Recommendations
- Actionable Advice: PWAs utilizing 'focus-existing' can immediately take advantage of transient activation inside window.launchQueue.setConsumer callbacks to open secondary windows or request permissions in Chromium environments. Teams should continue strictly guarding these patterns behind launchQueue feature detection and provide standard multi-tab fallbacks for Safari and Firefox users.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.014% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

## 📰 Ecosystem Blogs & Articles

- [progressivewebapps.com](https://progressivewebapps.com/capabilities/file-handling) *(progressivewebapps.com)*
  > Consequently, the \`launchQueue\` callback could not execute activation-gated APIs—calls to \`window.open()\` were blocked by popup blockers, and requests like \`requestFullscreen()\` or certain file-permission prompts were rejected \*\*Sources:\*\* \*Progressi...
- [chromestatus.com](https://chromestatus.com/feature/5191118118584320/activity) *(chromestatus.com)*
  > \*\*Summary:\*\* The official entry outlines the ergonomics and rationale for the change Chrome tracks this activation under the internal notification type \`UserActivationNotificationType.kWebAppLaunch\`
- [progressivewebapps.com](https://progressivewebapps.com/capabilities/file-system) *(progressivewebapps.com)*
  > \*\*Additive and Zero-Friction:\*\* For existing PWAs using \`focus-existing\`, no manifest changes or API signature updates are required—activation-gated APIs inside existing \`setConsumer()\` handlers simply begin working without throwing \`SecurityError\` o...
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Chromestatus W...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Grants transient &lt;strong&gt;user activation&lt;/strong&gt; to an installed web app&#x27;s existing window when a &lt;strong&gt;launch is delivered&lt;/strong&gt; into it through the launch\_handler &quot;focus-existing&quot; client mode.
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > WebAppLaunch: user activation on focus-existing launch delivery &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the&lt;/strong&gt;…
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > …launch\_handler manifest member, and a launch is delivered to an existing window of the app, the &lt;strong&gt;app&#x27;s window now receives transient user activation&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Chro...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [github.com](https://github.com/WICG/manifest-incubations/issues) *(github.com)*
- [github.com](https://github.com/WICG/web-app-launch/blob/main/sw_launch_event.md) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Give launch queue consumer a user activation effect when user opens a file or a shortcut · Issue #141 · WICG/manifest-incubations · GitHub](https://github.com/WICG/manifest-incubations/issues/141) *(github.com)*
- [sw\_launch\_event: add the multiple-but-limited windows use case by dmurph · Pull Request #100 · WICG/web-app-launch · GitHub](https://github.com/WICG/web-app-launch/pull/100) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/5191118118584320" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/WICG/web-app-launch/blob/main/launch_handler.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"wicg.github.io/web-app-launch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" API` — *Core feature API query* (6 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"launchQueue.setConsumer" "focus-existing" "window.open"` — *Finds code samples and real-world JavaScript usage handling launches in existing windows to open child windows or documents.* (8 returned)
  - `"launch_handler" "focus-existing" ("user activation" OR "transient activation")` — *Discovers developer guides, web.dev articles, and blog tutorials explaining user activation behaviors in focus-existing launch mode.* (8 returned)
  - `site:github.com/WICG ("web-app-launch" OR "manifest-incubations") "focus-existing" "user activation"` — *Surfaces specification discussions, developer requests, and WG debates on granting activation to existing windows on launch.* (0 returned)
  - `("Chrome" OR "Chromium") "intent to" "focus-existing" ("launch_handler" OR "launchQueue")` — *Tracks browser engine implementation milestones, intent to ship announcements, and platform release status for launch delivery activation.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "app-launch-handler", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "app-launch-handler" has no test results*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5191118118584320)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5191118118584320)
- [Specification](https://wicg.github.io/web-app-launch/#dfn-prepare-an-application-context)
- [Chromium Tracking Bug](https://crbug.com/583976233)
