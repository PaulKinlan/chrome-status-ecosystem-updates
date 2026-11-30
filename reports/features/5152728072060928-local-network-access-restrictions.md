# Local network access restrictions

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** Stepped rollout

## Overview

Chrome 142 restricted the ability to make requests to the user's local network, gated behind a permission prompt. A local network request is any request from a public website to a local IP address or loopback, or from a local website (for example, intranet) to loopback.   Gating the ability for websites to perform these requests behind a permission mitigates the risk of cross-site request forgery attacks against local network devices such as routers, and reduces the ability of sites to use these requests to fingerprint the user's local network.  This permission is restricted to secure contexts. If granted, the permissions additionally relax mixed content blocking for local network requests (since many local devices are not able to obtain publicly trusted TLS certificates for various reasons).  This work supersedes a prior effort called \[Private Network Access\](https://chromestatus.com/feature/5737414355058688), which used preflight requests to have local devices opt in. For more information on this feature, see \[Adapting your website for new Local Network Access restrictions in Chrome\](https://docs.google.com/document/d/1QQkqehw8umtAgz5z0um7THx-aoU251p705FbIQjDuGs/edit?usp=sharing).  Chrome 145 introduced more granular permissions for websites requesting access to a user's local network. The previous single \`local-network-access permission\` is being split into two distinct permissions:  \* \`local-network\`: Grants access to IP addresses in the local network space (for example, intranets, internal devices). \* \`loopback-network\`: Grants access to loopback IP addresses (for example, \`localhost\`, \`127.0.0.1\`).  The old \`local-network\` permission will remain as an alias, ensuring existing configurations and permissions policies continue to function as expected.   This change provides both users and Admins with more precise control over how websites interact with internal network resources. Current enterprise policies managing local network access will not be affected by this change.  Chrome 146 introduces two new enterprise policies for managing local network access restrictions:  \[LocalNetworkAccessIpAddressSpaceOverrides\](https://chromeenterprise.google/policies/#LocalNetworkAccessIpAddressSpaceOverrides) and  \[LocalNetworkAccessPermissionsPolicyDefaultEnabled\](https://chromeenterprise.google/policies/#LocalNetworkAccessPermissionsPolicyDefaultEnabled). These policies can be set using \[custom configurations\](https://support.google.com/chrome/a/answer/14749672).  Chrome 147 expands Local Network Access restrictions to include WebSocket and WebTransport connections.  In Chrome 156, the \[LocalNetworkAccessRestrictionsTemporaryOptOut\](https://chromeenterprise.google/policies/#LocalNetworkAccessRestrictionsTemporaryOptOut) policy will be removed.

### Motivation

Currently public websites can probe a user's local network, perform CSRF attacks against vulnerable local devices, and generally abuse the user's browser as a "confused deputy" that has access inside the user's local network or software on their local machine. Gating the ability for sites to make local network requests behind a permission prompt helps stop the exploitation of vulnerable devices and servers from the drive-by-web, and gives users control over which sites can probe their local network.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-10-26; footprint 645 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Local Network Access (LNA) replaces the earlier Private Network Access (PNA) CORS-preflight model by shifting cross-network request enforcement to explicit browser permission prompts in secure contexts. Chromium initiated rollout in Chrome 142 and refined permissions in Chrome 145 by introducing granular \`local-network\` and \`loopback-network\` controls, targeting full stepped enforcement by Chrome 156. Firefox has actively implemented LNA checks and enterprise administrative policies, while Safari/WebKit maintains a positive standards posture, creating strong multi-engine alignment around protecting local networks from web-driven attacks.

### Recommendations
- Actionable Advice: Development teams relying on local companion tools, loopback endpoints, or intranet hardware must ensure initiating web applications run strictly in Secure Contexts (HTTPS) and incorporate feature queries for \`local-network\` and \`loopback-network\`. Organizations managing internal web portals should utilize enterprise policies like \`LocalNetworkAccessAllowedForUrls\` to allowlist critical internal tools during the rollout transition.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`local-network-access`](https://webstatus.dev/features/local-network-access), shared with 7 other ChromeStatus features*

- Results of the web-features group `local-network-access` on [wpt.fyi](https://wpt.fyi/results?q=feature:local-network-access) (webstatus.dev has no pass rates for it)

## Packages & Polyfills

- [qz-lna](https://www.npmjs.com/package/qz-lna) `v0.1.3` — Helpers for Local Network Access restrictions

## 📰 Ecosystem Blogs & Articles

- [New permission prompt for Local Network Access  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/local-network-access) *(developer.chrome.com)*
  > The \*\*Local Network Access (LNA)\*\* specification replaces Chrome's earlier \*\*Private Network Access (PNA)\*\* effort While PNA relied on CORS preflight requests—which proved difficult for legacy local devices and hardware to implement—LNA shifts securi...
- [openreplay.com](https://blog.openreplay.com/chrome-local-network-access-lna-permission) *(blog.openreplay.com)*
  > While PNA relied on CORS preflight requests—which proved difficult for legacy local devices and hardware to implement—LNA shifts security enforcement to explicit browser permission prompts Google outlines why LNA was introduced: preventing Cross-Site...
- [Local Network Access  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access) *(developer.chrome.com)*
  > \*\*Chrome 145\*\*: Split access into two granular permissions: \`local-network\` (intranets, local LAN IPs) and \`loopback-network\` (localhost, \`127.0.0.1\`) They emphasize that LNA requires pages to be served in a \*\*Secure Context (HTTPS)\*\*
- [authon.dev](https://blog.authon.dev/why-every-website-wants-to-access-your-local-network-and-what-to-do-about-it) *(blog.authon.dev)*
  > \*\*Public\*\*: Globally routable IPs \*\*Local\*\*: Private network ranges (RFC 1918 ranges such as \`10.0.0.0/8\`, \`192.168.0.0/16\`, \`.local\` domains)
- [dev.to](https://dev.to/johnettagaweraks/local-network-access-permissions-do-not-replace-server-authorization-3fob) *(dev.to)*
  > \*\*DEV Community\*\* (\*"Local Network Access Permissions Do Not Replace Server Authorization"\*) Focuses on the security boundaries of LNA
- [uillinois.edu](https://help.uillinois.edu/TDClient/37/uic/KB/Article/2993/How-do-I-edit-Google-Chrome-Local-Network-Access-Permissions) *(help.uillinois.edu)*
  > \*\*Enterprise Authentication & Desktop Companions\*\* (\*Box Tools, Okta FastPass, Cisco Duo Desktop\*) Security tools and web apps that rely on local loopback agents (e.g., identity providers verifying desktop health via \`127.0.0.1\`) saw immediate user i...
- [northwestern.edu](https://services.northwestern.edu/TDClient/30/Portal/KB/PrintArticle?ID=2819) *(services.northwestern.edu)*
  > \*\*Enterprise Authentication & Desktop Companions\*\* (\*Box Tools, Okta FastPass, Cisco Duo Desktop\*) Security tools and web apps that rely on local loopback agents (e.g., identity providers verifying desktop health via \`127.0.0.1\`) saw immediate user i...
- [okta.com](https://support.okta.com/help/s/article/configure-chrome-to-suppress-the-local-network-access-prompt-for-okta-fastpass?language=en_US) *(support.okta.com)*
  > Organizations like Duo and Okta published deployment guides advising enterprise admins to set \`LocalNetworkAccessAllowedForUrls\` via Group Policy / MDM to suppress permission prompts for trusted enterprise URLs
- [neodynamic.com](https://www.neodynamic.com/articles/JSPrintManager-LNA) *(neodynamic.com)*
  > Organizations like Duo and Okta published deployment guides advising enterprise admins to set \`LocalNetworkAccessAllowedForUrls\` via Group Policy / MDM to suppress permission prompts for trusted enterprise URLs \*\*Hardware & GIS Solutions\*\* (\*JSPrintM...
- [esri.com](https://support.esri.com/en-us/knowledge-base/what-to-know-about-new-permission-prompt-in-google-chro-000039171) *(support.esri.com)*
  > \*\*Hardware & GIS Solutions\*\* (\*JSPrintManager, Esri ArcGIS, Microsoft eCDN\*) Software using local printing bridges, local web map servers, or WebRTC peer-to-peer enterprise streaming published operational guides
- [microsoft.com](https://learn.microsoft.com/en-us/ecdn/how-to/configure-local-network-access-policy) *(learn.microsoft.com)*
  > \*\*Hardware & GIS Solutions\*\* (\*JSPrintManager, Esri ArcGIS, Microsoft eCDN\*) Software using local printing bridges, local web map servers, or WebRTC peer-to-peer enterprise streaming published operational guides
- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Develop...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Lo...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Local networ...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Local Ne...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14572.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Mike Taylor Mon, 08 Sep 2025 07:20:51 -0...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Loc...
- [Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate()](https://groups.google.com/a/chromium.org/g/blink-dev/c/8AK8V4fSZFU/m/rnM8z5EABQAJ) *(groups.google.com · 2026-02-19T06:59:28)*
  > Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate() Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Int...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY) *(groups.google.com)*
  > https://github.com/WICG/local-network-access/blob/main/explainer.md · https://wicg.github.io/local-network-access · &lt;strong&gt;Chrome 141 restricts the ability for sites to make requests to the user&#x27;s local network, gated behind a permission prompt...
- [\[blink-dev\] Intent to Extend Experiment: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg15683.html) *(mail-archive.com)*
  > Explainer https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt; Specification https://wicg.github.io/local-network-access Design docs https://github.com/explainers-by-googlers/local-network-access https://docs.google.co...
- [\[blink-dev\] Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14529.html) *(mail-archive.com)*
  > Explainer https://github.com/WICG/local-network-access/blob/main/explainer.md Specification https://wicg.github.io/local-network-access Summary &lt;strong&gt;Chrome 141 restricts the ability for sites to make requests to the user&#x27;s local network, gate...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14536.html) *(mail-archive.com)*
  > Best, Alex On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; Contact emails &gt; &gt; cth...@chromium.org &gt; &gt; Explainer &gt; &gt; https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt;...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14537.html) *(mail-archive.com)*
  > &gt; &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; &gt;&gt; Contact emails &gt;&gt; &gt;&gt; cth...@chromium.org &gt;&gt; &gt;&gt; Explainer &gt;&gt; &gt;&gt; https://&lt;strong&gt;githu...
- [Local Network Access](https://wicg-github-io.translate.goog/local-network-access/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(wicg-github-io.translate.goog)*
  > This section lays out that implementers perform local network access checks after obtaining the connection but before continuing to perform the fetch using that connection. To address wicg/local-network-access issue #103 we will need to instead integ...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY/m/hk8YuZDWHgAJ) *(groups.google.com)*
  > https://github.com/WICG/local-network-access/blob/main/explainer.md · https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt;
- [Intent to Ship: Local Network Access allowing same-origin fetches to potentially trustworthy origins](https://groups.google.com/a/chromium.org/g/blink-dev/c/hMfzJiqb6d0) *(groups.google.com)*
  > Both Private Network Access and Local Network Access mean the same thing for now. ... Either email addresses are anonymous for this group or you need the view member email addresses permission to view the original message ... Sorry for the confusion ...
- [Adapting your website for new Local Network Access restrictions in Microsoft Edge \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/ms-edge-local-network-access) *(learn.microsoft.com)*
  > When requesting a permission, it ... you use it for. The Permissions API &lt;strong&gt;allows you to query whether a user granted (or denied) a given permission, and thus customize your UI accordingly&lt;/strong&gt;....
- [Preparing Your Web App for Chrome's Local-Network-Access Policies \| Paul Serban](https://blog.paulserban.eu/post/preparing-your-web-app-for-chromes-local-network-access-policies) *(blog.paulserban.eu · 2026-02-28T00:00:00)*
  > Added the following headers to the IoT device&#x27;s API server responses: Access-Control-Allow-Origin: https://iot-dashboard.example.com Access-Control-Allow-Private-Network: true ... Enhanced UI messaging to guide users to grant permissions if prom...
- [Browser Local Network Access (LNA) Permission Guide](https://nhimg.org/browser-local-network-access-guide) *(nhimg.org · 2026-11-11T17:00:14)*
  > This guide explains what the permission covers, how it replaced the earlier Private Network Access preflight design, what breaks when it is enforced, and how to manage it with Chrome and Edge enterprise policies.
- [How to Debug Blocked Requests: Local-Network-Access in Chrome \| Paul Serban](https://blog.paulserban.eu/post/how-to-debug-blocked-requests-local-network-access-in-chrome) *(blog.paulserban.eu · 2026-02-13T00:00:00)*
  > We&#x27;ll also provide code examples, step-by-step techniques, and actionable insights. Local-Network-Access restrictions &lt;strong&gt;protect users from unauthorized access to their local devices&lt;/strong&gt; (like routers, IoT devices, and local servers).
- [Best Practices for Configuring Local Network Permissions in Chrome \| Paul Serban](https://blog.paulserban.eu/post/best-practices-for-configuring-local-network-permissions-in-chrome) *(blog.paulserban.eu · 2026-09-04T15:45:32)*
  > Moreover, nested iframes require properly delegated permissions. Without the &lt;strong&gt;allow=&quot;local-network-access&quot; attribute, any embedded iframes attempting local network access will be blocked by Chrome, even if the top-level page has perm...
- [Local Network Access \| OpenPWA](https://openpwa.net/reference/capabilities/local-network-access) *(openpwa.net · 2026-09-10T00:00:00)*
  > Two policy-controlled features gate those requests, each with a default allowlist of &#x27;self&#x27;: local-network for requests to a local address and loopback-network for requests to a loopback address. The older single name local-network-access r...
- [Intent to Ship: Local Network Access restrictions for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/FsKB9x1grTc) *(groups.google.com)*
  > Gecko: Shipped/Shipping (https://github.com/mozilla/standards-positions/issues/1260) Firefox is shipping LNA but does not support the BG Fetch API WebKit: No signal (https://github.com/WebKit/standards-positions/issues/520) Web developers: No signals...
- [Local Network Access iFrame Restrictions Causing Development Problems - Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/5646980/local-network-access-iframe-restrictions-causing-d) *(learn.microsoft.com · 2025-12-04T00:00:00)*
  > &lt;strong&gt;With the release of Chrome v143 and Edge v143, Local Network Access restrictions have been implemented&lt;/strong&gt;. Due to this, our Teams app development has been halted as it now throws CORS errors in the dev environment.
- [Chrome Local Network Access for APIs and WebSockets \| Localtonet Blog](https://localtonet.com/blog/chrome-local-network-access-apis-websockets) *(localtonet.com · 2026-09-18T08:57:40)*
  > Explain that the user must &lt;strong&gt;open Chrome&#x27;s controls for the current site, enter Site settings, find the local-network permission listed by that Chrome release, and change or reset the decision&lt;/strong&gt;.
- [Chrome Local Network Access Prompt: Localhost Dev Fixes \| InstaTunnel](https://instatunnel.my/blog/chromes-local-network-access-prompt-what-breaks-for-localhost-dev-and-when-a-tunnel-is-the-wrong-fix) *(instatunnel.my · 2026-10-31T04:52:44)*
  > An embedded frame needs the permission delegated by the embedding page through Permissions Policy. &lt;strong&gt;Chrome 142 to 144 use allow=&quot;local-network-access&quot;.&lt;/strong&gt; From Chrome 145 you can name local-network or loopback-network (Cloudfla...
- [Error message - Local network access permission denied](https://www.dynamsoft.com/web-twain/docs/faq/chromium-142-local-network-access-issue.html) *(dynamsoft.com · 2025-11-04T00:00:00)*
  > // Helper: query the first supported permission name from a list. &lt;strong&gt;async function queryFirstSupportedPermission(names) { for (const name of names) { try { const result = await navigator.&lt;/strong&gt;permissions.query({ name }); return { name, stat...
- [Chrome 142's Local Network Access Permission: What It Breaks and How to Ship a Fix \| Trade Assistance LLC](https://trade-assistance.com/blog/chrome-142-local-network-access-permission) *(trade-assistance.com · 2026-05-27T00:00:00)*
  > If your code talks to device.vendor.com and that name resolves to RFC1918 space, add targetAddressSpace: &quot;local&quot; to the fetch options. Same for loopback when you&#x27;re hitting localhost or a public name that resolves to 127.0.0.1. The ann...
- [Chrome 156 Blocks Local Network? How to Grant Access (2026)](https://www.superchargebrowser.com/library/chrome-156-local-network-access) *(superchargebrowser.com · 2026-09-25T00:00:00)*
  > Loopback is 127.0.0.0/8 and ::1. One edge case: carrier-grade NAT uses 100.64.0.0/10, which can still trip the prompt on a public site. The LocalNetworkAccessIpAddressSpaceOverrides policy &lt;strong&gt;lets a fleet reclassify it&lt;/strong&gt;.
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=156) *(chromeenterprise.google)*
  > Chrome 146 introduces two new enterprise policies for managing local network access restrictions: LocalNetworkAccessIpAddressSpaceOverrides and LocalNetworkAccessPermissionsPolicyDefaultEnabled.
- [Chrome browser 146 Enterprise and Education release notes](https://storage.googleapis.com/support-kms-prod/hJV1RX4CcolDo0ldZOwjEddPf3mccfYHcEoD) *(storage.googleapis.com · 2026-02-25T00:00:00)*
  > Chrome 146 introduces two new enterprise policies for managing local network access · restrictions: LocalNetworkAccessIpAddressSpaceOverrides and · LocalNetworkAccessPermissionsPolicyDefaultEnabled.
- [Chrome and Edge Embedding Issues (Local Network Access) - Curator by InterWorks Documentation](https://docs.curator.interworks.com/embedding_using_analytics/tableau_dashboards/chrome_edge_embedding_issues) *(docs.curator.interworks.com · 2026-09-03T02:41:23)*
  > Key policies: LocalNetworkAcce... LocalNetworkAccessPermissionsPolicyDefaultEnabled (Edge 146+) - &lt;strong&gt;Let iframes inherit the permission granted to allowlisted top-level sites&lt;/strong&gt;...
- [LocalNetworkAccessPermissionsPolicyDefaultEnabled: Allow Local Network Access (LNA) requests in subframes without explicit delegation \| Chrome Enterprise](https://chromeenterprise.google/policies/local-network-access-permissions-policy-default-enabled) *(chromeenterprise.google)*
  > By default, the permissions for ... delegated. &lt;strong&gt;This policy can be used to override this default behavior so that LNA permissions are default inherited into subframes, unless explicitly denied in permissions policy&lt;/strong&gt;....
- [r/webdev on Reddit: Why are so many websites now asking to "access your local network?"](https://www.reddit.com/r/webdev/comments/1t22lta/why_are_so_many_websites_now_asking_to_access) *(reddit.com · 2026-05-02T21:38:17)*
  > &lt;strong&gt;LNA permission was recently added (eary 2026) as a requirement to access local private networks&lt;/strong&gt;, where before it wasn&#x27;t a requirement and these websites were just doing it anyways.
- [r/webdev on Reddit: I've never seen this before... What does it mean?](https://www.reddit.com/r/webdev/comments/1pu40e8/ive_never_seen_this_before_what_does_it_mean) *(reddit.com · 2025-12-23T20:19:48)*
  > Suddenly chrome was throwing this prompt when the browser tries to access the ... It’s technically true but I feel sounds much more invasive than what we were trying to do. It’s like if the only option when installing an app was to grant it all permi...
- [r/sysadmin on Reddit: Local Network Access breaking iframes](https://www.reddit.com/r/sysadmin/comments/1qdti85/local_network_access_breaking_iframes) *(reddit.com · 2026-01-15T19:39:28)*
  > &quot;yes we broke our own products by implementing this change, yes we knew it was going to break them, yes we are working on it, no we can&#x27;t give you an ETA.&quot; &quot;Also, the only supported future configuration is to make all of your inte...
- [r/sysadmin on Reddit: Local Network Access & iFrames (Chrome Enterprise Update)](https://www.reddit.com/r/sysadmin/comments/1opd9sd/local_network_access_iframes_chrome_enterprise) *(reddit.com · 2025-11-05T19:54:06)*
  > Reload this page to allow the connection.&quot;, which seems normal with the change they made in the update. The issue that solves this is &lt;strong&gt;disabling Local Network Access Checks in chrome://flags&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready f...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Pro...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Lo...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype...
- [Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets](https://www.mail-archive.com/blink-dev@chromium.org/msg14572.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: Local network access restrictions for WebSockets Mike Taylor Mon, 08 Sep 2025 0...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Exper...
- [Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate()](https://groups.google.com/a/chromium.org/g/blink-dev/c/8AK8V4fSZFU/m/rnM8z5EABQAJ) *(groups.google.com · 2026-02-19T06:59:28)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate() Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/29) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance set...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY) *(groups.google.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > https://github.com/WICG/local-network-access/blob/main/explainer.md · https://wicg.github.io/local-network-access · &lt;strong&gt;Chrome 141 restricts the ability for sites to make requests to the user&#x27;s local network, gated behind a permiss...
- [\[blink-dev\] Intent to Extend Experiment: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg15683.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Explainer https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt; Specification https://wicg.github.io/local-network-access Design docs https://github.com/explainers-by-googlers/local-network-access https://docs...
- [\[blink-dev\] Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14529.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Explainer https://github.com/WICG/local-network-access/blob/main/explainer.md Specification https://wicg.github.io/local-network-access Summary &lt;strong&gt;Chrome 141 restricts the ability for sites to make requests to the user&#x27;s local net...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14536.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Best, Alex On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; Contact emails &gt; &gt; cth...@chromium.org &gt; &gt; Explainer &gt; &gt; https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.m...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14537.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > &gt; &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; &gt;&gt; Contact emails &gt;&gt; &gt;&gt; cth...@chromium.org &gt;&gt; &gt;&gt; Explainer &gt;&gt; &gt;&gt; https://&lt;st...
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Note: This specification replaces Private Network Access, which was at https://github.com/WICG/private-network-access/ This is the repository for the Local Network Access specification.
- [Local Network Access](https://wicg-github-io.translate.goog/local-network-access/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(wicg-github-io.translate.goog)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > This section lays out that implementers perform local network access checks after obtaining the connection but before continuing to perform the fetch using that connection. To address wicg/local-network-access issue #103 we will need to ins...
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Note: This specification replaces Private Network Access, which was at https://github.com/WICG/private-network-access/ This is the repository for the Local Network Access specification.
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Component: DOM: Core &amp; HTML → DOM: Networking · Whiteboard: \[necko-triaged\] URL: https://wicg.github.io/private-networ... See Also: → https://github.com/mozilla/standards-positions/issues/143 · Summary: Do something with CORS rfc 1918 →...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY/m/hk8YuZDWHgAJ) *(groups.google.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > https://github.com/WICG/local-network-access/blob/main/explainer.md · https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt;
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com · 2026-01-09T00:43:55)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > I see that 5.4.4.3 of https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt;/#local-network-access-check does have some &quot;prompt the user&quot; language, so presumably that corresponds to &quot;local-network&quot;.
- [Intent to Ship: Local Network Access allowing same-origin fetches to potentially trustworthy origins](https://groups.google.com/a/chromium.org/g/blink-dev/c/hMfzJiqb6d0) *(groups.google.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Both Private Network Access and Local Network Access mean the same thing for now. ... Either email addresses are anonymous for this group or you need the view member email addresses permission to view the original message ... Sorry for the ...

## 📚 Platform Documentation & Specifications

- [Local network access - Security - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Local_network_access) *(developer.mozilla.org)*
- [Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/29) *(github.com)*
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)*
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)*
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)*
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/security/local-network-access.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/security/local-network-access.md) *(github.com)*
- [content/files/en-us/web/http/reference/headers/permissions-policy/local-network/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/reference/headers/permissions-policy/local-network/index.md?plain=1) *(github.com)*
- [Permissions-Policy: loopback-network directive - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/loopback-network) *(developer.mozilla.org)*
- [web-twain-docs/\_articles/faq/chromium-142-local-network-access-issue.md at master · dynamsoft-docs/web-twain-docs · GitHub](https://github.com/dynamsoft-docs/web-twain-docs/blob/master/_articles/faq/chromium-142-local-network-access-issue.md) *(github.com)*
- [Local network access restrictions · Issue #1127 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1127) *(github.com)*
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/wicg/local-network-access) *(github.com)*
- [Distinct private networks can attack each other · Issue #28 · WICG/private-network-access · GitHub](https://github.com/wicg/private-network-access/issues/28) *(github.com)*
- [Permissions-Policy: local-network-access directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network-access) *(developer.mozilla.org)*
- [Permissions-Policy: local-network directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 12 planned queries — **51 verified relevant**
  - `"chromestatus.com/feature/5152728072060928" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/local-network-access/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/local-network-access" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Local network access restrictions" API` — *Core feature API query* (8 returned)
  - `"Local network access restrictions" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"local-network-access permission" OR "local-network" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Local network access restrictions" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Local network access restrictions" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Local Network Access" Chrome permission prompt tutorial OR guide` — *Find developer blogs, tutorials, and migration guides explaining how to adapt websites for Chrome's Local Network Access permission prompts.* (8 returned)
  - `"local-network" OR "loopback-network" "Permissions-Policy" OR navigator.permissions code example` — *Locate real-world JavaScript code snippets, Permissions Policy headers, and WebIDL API usage for local and loopback network permissions.* (8 returned)
  - `"LocalNetworkAccessIpAddressSpaceOverrides" OR "LocalNetworkAccessPermissionsPolicyDefaultEnabled" enterprise policy` — *Discover Chrome enterprise policy updates, administrative controls, and adoption rules for managing local network access restrictions.* (8 returned)
  - `"Local Network Access" OR "Private Network Access" breaking changes site:github.com/WICG OR site:news.ycombinator.com OR site:reddit.com` — *Search web developer discussions, community feedback, and reported issues regarding breaking changes caused by local network gating.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **1 verified relevant**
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
