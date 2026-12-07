# Local network access restrictions

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Stepped rollout

## Overview

Chrome 142 restricted the ability to make requests to the user's local network, gated behind a permission prompt. A local network request is any request from a public website to a local IP address or loopback, or from a local website (for example, intranet) to loopback.   Gating the ability for websites to perform these requests behind a permission mitigates the risk of cross-site request forgery attacks against local network devices such as routers, and reduces the ability of sites to use these requests to fingerprint the user's local network.  This permission is restricted to secure contexts. If granted, the permissions additionally relax mixed content blocking for local network requests (since many local devices are not able to obtain publicly trusted TLS certificates for various reasons).  This work supersedes a prior effort called \[Private Network Access\](https://chromestatus.com/feature/5737414355058688), which used preflight requests to have local devices opt in. For more information on this feature, see \[Adapting your website for new Local Network Access restrictions in Chrome\](https://docs.google.com/document/d/1QQkqehw8umtAgz5z0um7THx-aoU251p705FbIQjDuGs/edit?usp=sharing).  Chrome 145 introduced more granular permissions for websites requesting access to a user's local network. The previous single \`local-network-access permission\` is being split into two distinct permissions:  \* \`local-network\`: Grants access to IP addresses in the local network space (for example, intranets, internal devices). \* \`loopback-network\`: Grants access to loopback IP addresses (for example, \`localhost\`, \`127.0.0.1\`).  The old \`local-network\` permission will remain as an alias, ensuring existing configurations and permissions policies continue to function as expected.   This change provides both users and Admins with more precise control over how websites interact with internal network resources. Current enterprise policies managing local network access will not be affected by this change.  Chrome 146 introduces two new enterprise policies for managing local network access restrictions:  \[LocalNetworkAccessIpAddressSpaceOverrides\](https://chromeenterprise.google/policies/#LocalNetworkAccessIpAddressSpaceOverrides) and  \[LocalNetworkAccessPermissionsPolicyDefaultEnabled\](https://chromeenterprise.google/policies/#LocalNetworkAccessPermissionsPolicyDefaultEnabled). These policies can be set using \[custom configurations\](https://support.google.com/chrome/a/answer/14749672).  Chrome 147 expands Local Network Access restrictions to include WebSocket and WebTransport connections.  In Chrome 156, the \[LocalNetworkAccessRestrictionsTemporaryOptOut\](https://chromeenterprise.google/policies/#LocalNetworkAccessRestrictionsTemporaryOptOut) policy will be removed.

### Motivation

Currently public websites can probe a user's local network, perform CSRF attacks against vulnerable local devices, and generally abuse the user's browser as a "confused deputy" that has access inside the user's local network or software on their local machine. Gating the ability for sites to make local network requests behind a permission prompt helps stop the exploitation of vulnerable devices and servers from the drive-by-web, and gives users control over which sites can probe their local network.

## Ecosystem Status

- **Momentum:** Moderate (+50 points since 2026-11-09; footprint 695 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Local Network Access (LNA) restrictions supersede the earlier Private Network Access preflight proposal by requiring HTTPS secure contexts and explicit user permission prompts before public websites can reach local or loopback address spaces. Chromium is actively deploying this security posture through granular permissions (\`local-network\` and \`loopback-network\`), while Mozilla Gecko and Apple WebKit express broad consensus on the core security objectives.

### Recommendations
- Actionable Advice: Development teams should ensure all web applications making local or loopback requests run exclusively in Secure Contexts (HTTPS) and audit subresource fetch operations targeting local IP ranges. Teams developing local companion apps or internal tools should test using browser flags and enterprise allowlists while implementing graceful fallbacks for denied permission prompts.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`local-network-access`](https://webstatus.dev/features/local-network-access), shared with 7 other ChromeStatus features*

- Results of the web-features group `local-network-access` on [wpt.fyi](https://wpt.fyi/results?q=feature:local-network-access) (webstatus.dev has no pass rates for it)

## Packages & Polyfills

- [qz-lna](https://www.npmjs.com/package/qz-lna) `v0.1.3` — Helpers for Local Network Access restrictions

## 📰 Ecosystem Blogs & Articles

- [New permission prompt for Local Network Access  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/local-network-access) *(developer.chrome.com)*
  > The \*\*Local Network Access (LNA)\*\* specification (formerly \*Private Network Access\* or \*PNA\*) introduces a security model in Chromium browsers designed to prevent public websites from silently probing or attacking local network resources \*\*The Proble...
- [appspot.com](https://cr-status.appspot.com/feature/5152728072060928?gate=5199213979500544) *(cr-status.appspot.com)*
  > The \*\*Local Network Access (LNA)\*\* specification (formerly \*Private Network Access\* or \*PNA\*) introduces a security model in Chromium browsers designed to prevent public websites from silently probing or attacking local network resources \*\*The Proble...
- [Local Network Access  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access) *(developer.chrome.com)*
  > \*\*The Solution:\*\* Rather than relying solely on server-side CORS preflight opt-ins (the previous PNA approach), Chrome gated local network and loopback requests behind explicit \*\*user permission prompts\*\* and \*\*Secure Contexts (HTTPS)\*\* \*\*"Local Netw...
- [chromeenterprise.google](https://chromeenterprise.google/policies/local-network-access-restrictions-temporary-opt-out) *(chromeenterprise.google)*
  > \*\*Chrome 156 / M163:\*\* Sunset of temporary enterprise opt-out policies (\`LocalNetworkAccessRestrictionsTemporaryOptOut\`)
- [dev.to](https://dev.to/johnettagaweraks/local-network-access-permissions-do-not-replace-server-authorization-3fob) *(dev.to)*
  > \*\*"Local Network Access Permissions Do Not Replace Server Authorization" (DEV Community):\*\* Highlights a crucial security distinction: browser permission prompts only gate \*\*reachability\*\*; they do not grant \*\*authorization\*\*
- [daily.dev](https://daily.dev/posts/explainers-by-googlers-local-network-access-a-proposal-to-restrict-sites-from-accessing-a-users-lo-qspky3bf4) *(daily.dev)*
  > \*\*Hacker News & Community Discussions:\*\* Developers noted that while the permission prompt protects end-users, it changes web app behavior for internal tools, requiring explicit user consent before a web dashboard can interact with a local agent
- [northwestern.edu](https://services.northwestern.edu/TDClient/30/Portal/KB/PrintArticle?ID=2819) *(services.northwestern.edu)*
  > \*\*Identity & Authentication Providers (Okta & Duo Security / Cisco):\*\* Desktop single-sign-on (SSO) tools such as \*\*Okta FastPass\*\* and \*\*Duo Desktop\*\* rely on local loopback servers running on \`127.0.0.1\` to complete hardware/device checks during br...
- [okta.com](https://support.okta.com/help/s/article/configure-chrome-to-suppress-the-local-network-access-prompt-for-okta-fastpass?language=en_US) *(support.okta.com)*
  > \*\*Identity & Authentication Providers (Okta & Duo Security / Cisco):\*\* Desktop single-sign-on (SSO) tools such as \*\*Okta FastPass\*\* and \*\*Duo Desktop\*\* rely on local loopback servers running on \`127.0.0.1\` to complete hardware/device checks during br...
- [cisco.com](https://community.cisco.com/t5/secure-access-announcements/google-chrome-version-142-and-microsoft-edge-143-changes/ta-p/5376481) *(community.cisco.com)*
  > When Chrome rolled out LNA, users suddenly saw unexpected browser popups asking for permission to connect to local devices during routine logins
- [uillinois.edu](https://help.uillinois.edu/TDClient/37/uic/KB/Article/2993/How-do-I-edit-Google-Chrome-Local-Network-Access-Permissions) *(help.uillinois.edu)*
  > \*\*Hardware & Desktop Integration SDKs (Dynamsoft, Box Tools):\*\* Web applications interacting with local hardware (e.g., web-based document scanners via Dynamsoft Web TWAIN or local file agents like Box Tools) broke until updated
- [dynamsoft.com](https://www.dynamsoft.com/web-twain/docs/faq/chromium-142-local-network-access-issue.html) *(dynamsoft.com)*
  > \*\*Hardware & Desktop Integration SDKs (Dynamsoft, Box Tools):\*\* Web applications interacting with local hardware (e.g., web-based document scanners via Dynamsoft Web TWAIN or local file agents like Box Tools) broke until updated
- [google.com](https://support.google.com/chrome/thread/414807583/local-network-permission-issue?hl=en) *(support.google.com)*
  > Developers updated their client-side code to query the Permissions API (\`navigator.permissions.query({ name: 'loopback-network' })\`) and added UI state indicators prompting users to grant access when accessing local devices \*\*Enforce Secure Contexts ...
- [reddit.com](https://www.reddit.com/r/webdev/comments/1pu40e8/ive_never_seen_this_before_what_does_it_mean) *(reddit.com)*
  > \*\*Developer Experience & Troubleshooting (Reddit \`/r/webdev\`):\*\* Developers encountered issues where staging builds failed to connect to local API mocks or hardware peripherals because requests were silently blocked prior to permission prompts, or be...
- [chromium.org](https://issues.chromium.org/issues/457771799) *(issues.chromium.org)*
  > Developers encountered issues where staging builds failed to connect to local API mocks or hardware peripherals because requests were silently blocked prior to permission prompts, or because \`&lt;iframe&gt;\` sandboxes lacked explicit \`allow\` attributes \*\*U...
- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Develop...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Lo...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Local networ...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Loc...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Local Ne...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14572.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Mike Taylor Mon, 08 Sep 2025 07:20:51 -0...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14676.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Hubert Chao Sat, 20 Sep 2025 12:51:13 -0...
- [Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate()](https://groups.google.com/a/chromium.org/g/blink-dev/c/8AK8V4fSZFU/m/rnM8z5EABQAJ) *(groups.google.com · 2026-02-19T06:59:28)*
  > Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate() Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Int...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY) *(groups.google.com)*
  > A local network request is &lt;strong&gt;any request from a public website to a local IP address or loopback&lt;/strong&gt;, or from a local website (e.g.
- [\[blink-dev\] Intent to Extend Experiment: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg15683.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Extend Experiment: &lt;strong&gt;Local network access&lt;/strong&gt; restrictions · Chromestatus Tue, 27 Jan 2026 13:08:07 -0800 · Contact emails \[email…
- [\[blink-dev\] Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14529.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Ship: &lt;strong&gt;Local network access&lt;/strong&gt; restrictions · Chris Thompson Tue, 02 Sep 2025 20:36:56 -0700 · Contact emails cth...@chromium.org…
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14536.html) *(mail-archive.com)*
  > Best, Alex On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; Contact emails &gt; &gt; cth...@chromium.org &gt; &gt; &lt;strong&gt;Explainer&lt;/strong&gt; &gt; &gt;…
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14537.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Re: Intent to Ship: &lt;strong&gt;Local network access&lt;/strong&gt; restrictions · Alex Russell Wed, 03 Sep 2025 07:23:32 -0700 · Sorry, failed to spot the long…
- [Local Network Access](https://wicg-github-io.translate.goog/local-network-access/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(wicg-github-io.translate.goog)*
  > To address &lt;strong&gt;wicg/local-network-access issue #103&lt;/strong&gt; we will need to instead integrate into Step 4.6 of obtain a connection to perform checks after resolving the origin but before the actual…
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY/m/hk8YuZDWHgAJ) *(groups.google.com)*
  > A &lt;strong&gt;local network&lt;/strong&gt; request is any request from a public website to a local IP address or loopback, or from a local website (e.g.
- [Intent to Ship: Local Network Access allowing same-origin fetches to potentially trustworthy origins](https://groups.google.com/a/chromium.org/g/blink-dev/c/hMfzJiqb6d0) *(groups.google.com)*
  > https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;local-network-access&lt;/strong&gt;/#secure-context-restriction · Sorry for the confusion about the spec name. We&#x27;ve recently changed our stance…
- [Adapting your website for new Local Network Access restrictions in Microsoft Edge \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/ms-edge-local-network-access) *(learn.microsoft.com)*
  > &lt;strong&gt;The Permissions API allows you to query whether a user granted (or denied) a given permission&lt;/strong&gt;, and thus customize your UI accordingly.
- [Using navigator.permissions.query for Local Network Access in Chrome \| Paul Serban](https://blog.paulserban.eu/post/using-navigatorpermissionsquery-for-local-network-access-in-chrome) *(blog.paulserban.eu · 2026-10-02T16:24:00)*
  > This blog post digs into the &lt;strong&gt;navigator.permissions.query API&lt;/strong&gt; and explains how to use it to check and &lt;strong&gt;manage Chrome&#x27;s local-network-access&lt;/strong&gt;…
- [Building Secure Local Network Applications in the Era of LNA Restrictions \| Paul Serban](https://blog.paulserban.eu/post/building-secure-local-network-applications-in-the-era-of-lna-restrictions) *(blog.paulserban.eu · 2026-10-02T16:24:00)*
  > One of the most valuable tools for developers adapting to LNA is the &lt;strong&gt;Permissions API&lt;/strong&gt;.
- [Browser Local Network Access (LNA) Permission Guide](https://nhimg.org/browser-local-network-access-guide) *(nhimg.org · 2026-11-11T17:00:14)*
  > This &lt;strong&gt;guide&lt;/strong&gt; explains what the permission covers, how it replaced the earlier Private &lt;strong&gt;Network Access&lt;/strong&gt; preflight design, what breaks when it…
- [Best Practices for Configuring Local Network Permissions in Chrome \| Paul Serban](https://blog.paulserban.eu/post/best-practices-for-configuring-local-network-permissions-in-chrome) *(blog.paulserban.eu · 2026-09-04T15:45:32)*
  > For nested iframes, &lt;strong&gt;permissions must be granted at each level in the hierarchy&lt;/strong&gt;.
- [How to Debug Blocked Requests: Local-Network-Access in Chrome \| Paul Serban](https://blog.paulserban.eu/post/how-to-debug-blocked-requests-local-network-access-in-chrome) *(blog.paulserban.eu · 2026-02-13T00:00:00)*
  > &lt;strong&gt;Access&lt;/strong&gt;-Control-Allow-Private-&lt;strong&gt;Network&lt;/strong&gt;: Introduced for LNA, this must be set to true for preflight requests originating from private…
- [Local Network Access \| OpenPWA](https://openpwa.net/reference/capabilities/local-network-access) *(openpwa.net · 2026-09-10T00:00:00)*
  > &lt;strong&gt;Chrome applies the check to fetch(), subresource loads (&lt;img&gt;, &lt;script&gt;, CSS), and iframe navigations&lt;/strong&gt;, and to service and shared…
- [Intent to Ship: Local Network Access restrictions for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/FsKB9x1grTc) *(groups.google.com)*
  > However, overall usage of Background Fetch is extremely low. Chromestatus: Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Requires code in //chrome?
- [Chrome's Local Network Access: What It Breaks and How to Fix It \| Steele O'Brien Consulting](https://steeleobrienconsulting.com/blog/chrome-local-network-access) *(steeleobrienconsulting.com · 2026-03-01T00:00:00)*
  > Iframe attributes. If you control the iframe, &lt;strong&gt;add allow=&quot;local-network-access&quot; to the element&lt;/strong&gt;.
- [Chrome's Local Network Access (LNA) Permission Explained](https://blog.openreplay.com/chrome-local-network-access-lna-permission) *(blog.openreplay.com · 2026-03-08T00:00:00)*
  > LNA replaces the earlier &lt;strong&gt;Private Network Access&lt;/strong&gt; (PNA) approach, which relied on impractical server-side CORS preflights on &lt;strong&gt;local&lt;/strong&gt; devices.
- [Preparing Your Web App for Chrome's Local-Network-Access Policies \| Paul Serban](https://blog.paulserban.eu/post/preparing-your-web-app-for-chromes-local-network-access-policies) *(blog.paulserban.eu · 2026-02-28T00:00:00)*
  > …true &lt;strong&gt;Access-Control-Allow-Private-Network: true&lt;/strong&gt; · Failing to include this header results in blocked…
- [Why Every Website Wants to Access Your Local Network (And What to Do About It) \| Authon Blog](https://blog.authon.dev/why-every-website-wants-to-access-your-local-network-and-what-to-do-about-it) *(blog.authon.dev · 2026-05-03T20:42:15)*
  > What About Other Browsers? &lt;strong&gt;Add PNA headers to every local service you build. Make Access-Control-Allow-Private-Network: true part of your CORS middleware from day one&lt;/strong&gt;.
- [Chrome 142's Local Network Access Permission: What It Breaks and How to Ship a Fix \| Trade Assistance LLC](https://trade-assistance.com/blog/chrome-142-local-network-access-permission) *(trade-assistance.com · 2026-05-27T00:00:00)*
  > The rule is simple to state: &lt;strong&gt;public → local or public → loopback triggers LNA&lt;/strong&gt;.
- [Chrome 156 Blocks Local Network? How to Grant Access (2026)](https://www.superchargebrowser.com/library/chrome-156-local-network-access) *(superchargebrowser.com · 2026-09-25T00:00:00)*
  > 146 · &lt;strong&gt;Added LocalNetworkAccessIpAddressSpaceOverrides and LocalNetworkAccessPermissionsPolicyDefaultEnabled&lt;/strong&gt;.
- [Microsoft Edge Browser Policy Documentation LocalNetworkAccessIpAddressSpaceOverrides \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/localnetworkaccessipaddressspaceoverrides) *(learn.microsoft.com · 2026-09-11T00:00:00)*
  > Group Policy (ADMX) info: &lt;strong&gt;GP unique name: LocalNetworkAccessIpAddressSpaceOverrides&lt;/strong&gt; · GP name: Override IP address space mappings
- [Chrome and Edge Embedding Issues (Local Network Access) - Curator by InterWorks Documentation](https://docs.curator.interworks.com/embedding_using_analytics/tableau_dashboards/chrome_edge_embedding_issues) *(docs.curator.interworks.com · 2026-09-03T02:41:23)*
  > &lt;strong&gt;LocalNetworkAccessIpAddressSpaceOverrides (Edge 146+) - Reclassify IP ranges&lt;/strong&gt; (e.g., 100.64.0.0/10=public for Zscaler’s carrier-grade NAT…
- [Chrome 156 Removes Your Local Network Opt-Out. Or M163 Does.](https://reptile.haus/journal/chrome-156-local-network-access-opt-out-removal-enterprise-policy-migration-2026) *(reptile.haus · 2026-09-16T09:37:21)*
  > &lt;strong&gt;LocalNetworkAccessIpAddressSpaceOverrides and LocalNetworkAccessPermissionsPolicyDefaultEnabled&lt;/strong&gt; are both dynamic\_refresh: false and…
- [Microsoft Edge Browser Policy Documentation LocalNetworkAccessPermissionsPolicyDefaultEnabled \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/localnetworkaccesspermissionspolicydefaultenabled) *(learn.microsoft.com · 2026-05-07T00:00:00)*
  > Controls whether Local Network Access (LNA) permissions are inherited by cross-origin subframes.
- [Microsoft Edge Browser Policy Documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies) *(learn.microsoft.com · 2026-12-02T11:12:39)*
  > LocalNetworkAccessIpAddressSpaceOverrides · &lt;strong&gt;Override IP address space mappings&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready f...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Pro...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Lo...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Exper...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14572.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Mike Taylor Mon, 08 Sep 2025 0...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14676.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Hubert Chao Sat, 20 Sep 2025 1...
- [Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate()](https://groups.google.com/a/chromium.org/g/blink-dev/c/8AK8V4fSZFU/m/rnM8z5EABQAJ) *(groups.google.com · 2026-02-19T06:59:28)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate() Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY) *(groups.google.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > A local network request is &lt;strong&gt;any request from a public website to a local IP address or loopback&lt;/strong&gt;, or from a local website (e.g.
- [\[blink-dev\] Intent to Extend Experiment: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg15683.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Extend Experiment: &lt;strong&gt;Local network access&lt;/strong&gt; restrictions · Chromestatus Tue, 27 Jan 2026 13:08:07 -0800 · Contact emails \[email…
- [\[blink-dev\] Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14529.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Ship: &lt;strong&gt;Local network access&lt;/strong&gt; restrictions · Chris Thompson Tue, 02 Sep 2025 20:36:56 -0700 · Contact emails cth...@chromium.org…
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14536.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Best, Alex On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; Contact emails &gt; &gt; cth...@chromium.org &gt; &gt; &lt;strong&gt;Explainer&lt;/strong&gt; &gt; &gt;…
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14537.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Re: Intent to Ship: &lt;strong&gt;Local network access&lt;/strong&gt; restrictions · Alex Russell Wed, 03 Sep 2025 07:23:32 -0700 · Sorry, failed to spot the long…
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > …Network Access, which was at https://github.com/WICG/private-network-access/ &lt;strong&gt;This is the repository for the Local Network Access specification&lt;/strong&gt;.
- [Local Network Access](https://wicg-github-io.translate.goog/local-network-access/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(wicg-github-io.translate.goog)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > To address &lt;strong&gt;wicg/local-network-access issue #103&lt;/strong&gt; we will need to instead integrate into Step 4.6 of obtain a connection to perform checks after resolving the origin but before the actual…
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > A proposal to restrict sites from &lt;strong&gt;accessing&lt;/strong&gt; a users&#x27; &lt;strong&gt;local network&lt;/strong&gt; without permission
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY/m/hk8YuZDWHgAJ) *(groups.google.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > A &lt;strong&gt;local network&lt;/strong&gt; request is any request from a public website to a local IP address or loopback, or from a local website (e.g.
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com · 2026-01-09T00:43:55)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > I see that 5.4.4.3 of https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;local-network-access&lt;/strong&gt;/#local-network-access-check does have some &quot;prompt the user&quot; language…
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > NEW (nobody) in Core - DOM: Networking. Last updated 2026-10-02. URL: https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/private-networ... → https://wicg.github.io/&lt;strong&gt;local-network&lt;/strong&gt;-...
- [Intent to Ship: Local Network Access allowing same-origin fetches to potentially trustworthy origins](https://groups.google.com/a/chromium.org/g/blink-dev/c/hMfzJiqb6d0) *(groups.google.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;local-network-access&lt;/strong&gt;/#secure-context-restriction · Sorry for the confusion about the spec name. We&#x27;ve recently changed our stance…
- [Request for Position: Local Network Access · Issue #520 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/520) *(github.com · 2025-06-26T17:03:32)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;local-network-access&lt;/strong&gt;/ · concerns: venueThis proposal is ... requires meaningful user consent to allowFeature…

## 📚 Platform Documentation & Specifications

- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)*
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)*
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com)*
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)*
- [Request for Position: Local Network Access · Issue #520 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/520) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/security/local-network-access.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/security/local-network-access.md) *(github.com)*
- [Local network access - Security - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Local_network_access) *(developer.mozilla.org)*
- [content/files/en-us/web/http/reference/headers/permissions-policy/local-network/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/reference/headers/permissions-policy/local-network/index.md?plain=1) *(github.com)*
- [Local network access restrictions · Issue #1127 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1127) *(github.com)*
- [Production Office Add-ins Cannot Connect to Desktop Applications in Chrome 142+ - Missing local-network-access Permissions Policy · Issue #6281 · OfficeDev/office-js · GitHub](https://github.com/OfficeDev/office-js/issues/6281) *(github.com)*
- [Local Network Access Broken in Chrome 142 (not Mac Privacy Settings) · Issue #2244 · orbstack/orbstack · GitHub](https://github.com/orbstack/orbstack/issues/2244) *(github.com)*
- [Local Network Access prompt breaks legitimate web–desktop integrations and invalidates previous Private Network Access compliance · Issue #61 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/61) *(github.com)*
- [Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/29) *(github.com)*
- [\[Breaking Change\] Local Network Access (LNA) in WebView2 · Issue #126 · MicrosoftEdge/WebView2Announcements · GitHub](https://github.com/MicrosoftEdge/WebView2Announcements/issues/126) *(github.com)*
- [LNA · qzind/tray Wiki · GitHub](https://github.com/qzind/tray/wiki/LNA) *(github.com)*
- [ssoSilent fails in upcoming version of Chrome (142) · Issue #8100 · AzureAD/microsoft-authentication-library-for-js · GitHub](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues/8100) *(github.com)*
- [Permissions-Policy: local-network-access directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network-access) *(developer.mozilla.org)*
- [Permissions-Policy: local-network directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **53 verified relevant**
  - `"chromestatus.com/feature/5152728072060928" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/local-network-access/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/local-network-access" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Local network access restrictions" API` — *Core feature API query* (8 returned)
  - `"Local network access restrictions" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"local-network-access permission" OR "local-network" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Local network access restrictions" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Local network access restrictions" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Local Network Access" OR "Private Network Access" chrome permission tutorial` — *Find developer tutorials and guides explaining how to update web apps for Chrome's local network access permissions.* (8 returned)
  - `"local-network" OR "loopback-network" permissions policy chrome` — *Look for WebIDL syntax, permissions policy headers, and JavaScript permission queries for local and loopback network access.* (8 returned)
  - `"LocalNetworkAccessIpAddressSpaceOverrides" OR "LocalNetworkAccessPermissionsPolicyDefaultEnabled"` — *Search for enterprise policy implementations and corporate deployment strategies for local network access restrictions.* (8 returned)
  - `"Local Network Access" chrome breaking change OR issue site:github.com OR site:bugs.chromium.org` — *Discover developer discussions, bug reports, and ecosystem impact regarding local network access restrictions.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **14 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **1 verified relevant**
- **web-features mapping:** *group "local-network-access", shared with 7 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "local-network-access": no stable pass rate for Chrome yet*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5152728072060928)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5152728072060928)
- [Specification](https://wicg.github.io/local-network-access)
- [Chromium Tracking Bug](https://crbug.com/394009026)
