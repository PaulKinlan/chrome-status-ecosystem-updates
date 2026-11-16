# JPEG XL decoding support (image/jxl) in blink

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

Adds support for decoding JPEG XL (image/jxl) images in Blink using jxl-rs, a memory-safe pure Rust decoder (https://github.com/libjxl/jxl-rs). JPEG XL is a modern image format standardized as ISO/IEC 18181 that offers progressive decoding for improved perceived loading performance, support for wide color gamut, HDR, and high bit depth, and support for animation.

### Motivation

(see Summary)

## Ecosystem Status

- **Momentum:** Moderate (+120 points since 2026-10-19; footprint 480 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** JPEG XL (image/jxl) decoding support has achieved broad cross-browser consensus following Chrome 155 and Firefox 158 enabling the format by default, joining Safari 17's existing native implementation. This major milestone was unlocked by jxl-rs, a pure Rust memory-safe decoder developed by Google Research that eliminated security concerns surrounding legacy C++ image decoders in browser renderer processes. The web developer community has embraced the update due to JPEG XL's superior lossless compression, fine-grained progressive rendering, and lossless JPEG transcoding capabilities.

### Recommendations
- Actionable Advice: Web development teams should begin deploying JPEG XL using progressive enhancement via the HTML \`&lt;picture&gt;\` tag (\`&lt;source type="image/jxl"&gt;\`) or server-side HTTP \`Accept\` header content negotiation to preserve fallback compatibility. Teams should evaluate JPEG XL alongside AVIF, reserving JPEG XL for photographic assets needing fast progressive loading, 16-bit HDR depth, or bit-for-bit lossless compression.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Addy Osmani on X: "Sneak Preview: JPEG XL decoding working in Chrome - 65% smaller than a JPEG at comparable quality. JXL aims to offer better image quality at low sizes, progressive decoding, lossless JPEG recompression and more: https://t.co/sErChStUHZ" / X" (0 points, 0 comments).

## Web-features Group

*group-level data: web-features [`jpegxl`](https://webstatus.dev/features/jpegxl), shared with 2 other ChromeStatus features*

- Share of tests passing in the web-features group `jpegxl` on [wpt.fyi](https://wpt.fyi/results?q=feature:jpegxl) (via webstatus.dev) — stable: Chrome 96.9% · Edge 4.6% · Firefox 98.5% · Safari 58.5%; experimental: Chrome 98.5% · Edge 4.6% · Firefox 98.5% · Safari 58.5%
- **Chrome usage:** 0.02% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/418))
- **Mozilla:** neutral ([standards position](https://github.com/mozilla/standards-positions/issues/522))

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Addy Osmani on X: "Sneak Preview: JPEG XL decoding working in Chrome - 65% smaller than a JPEG at comparable quality. JXL aims to offer better image quality at low sizes, progressive decoding, lossless JPEG recompression and more: https://t.co/sErChStUHZ" / X](https://twitter.com/addyosmani/status/1379841205098311681?lang=en) — *by @addyosmani, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Jyrki Alakuijala 🇺🇦 on X: "Good news. Flickr and SmugMug give support for JXL integration into browsers. https://t.co/jg3obQPQqN" / X](https://twitter.com/jyzg/status/1478526627625771008) — *by @jyzg, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Axel Rauschmayer (also on 🦣) on X: "JPEG XL looks interesting: – Focus on fast decoding. Encoding speed is still decent. – Supports progressive decoding. – “it preserves detail quite a bit better than AVIF” https://t.co/fMTYr7QvTw Browser support: https://t.co/S8td8wR3eM" / X](https://twitter.com/rauschma/status/1484529073409957896) — *by @rauschma, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Joan León 🏞️⚡️ on X: "I'm playing with JPEG XL Codec 😊 https://t.co/wQWjugHyZZ #WebPerf #ImagePerf #Image #JPEGXL #JPEG #JXL https://t.co/FO5jYhxWJH" / X](https://twitter.com/nucliweb/status/1426057135155261441) — *by @nucliweb, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Jon Sneyers 🟣 on X: "I wrote a blog post to give an overview/comparison of the next-gen image codecs #JXL, #AVIF, #WebP, predicting once again the end of the #JPEG, but this time for real (I hope). https://t.co/CEIQim8iVN" / X](https://twitter.com/jonsneyers/status/1363889625702543367) — *by @jonsneyers, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [imglab on X: "JPEG XL Beta support is here! A week after Google officially removed JPEG XL from Chrome we have added Beta support for this format. Try it now with our free plan! https://t.co/0naO0jSyTp #jpegxl #jxl #imageoptimization #webperf #webdev" / X](https://twitter.com/imglab_io/status/1603389415702683648) — *by @imglab\_io, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/jpeg-xl-returns-chrome-155-image-performance) *(trade-assistance.com)*
  > The Web Platform feature \*\*"JPEG XL decoding support (image/jxl) in blink"\*\* marks the official return of native JPEG XL decoding to Chromium using \*\*\`jxl-rs\`\*\* \*\*Feature Set:\*\* JPEG XL (ISO/IEC 18181) brings progressive decoding (improving perceived...
- [chrome.com](https://developer.chrome.com/blog/jpeg-xl-in-chrome) *(developer.chrome.com)*
  > The Web Platform feature \*\*"JPEG XL decoding support (image/jxl) in blink"\*\* marks the official return of native JPEG XL decoding to Chromium using \*\*\`jxl-rs\`\*\* \*\*Memory Safety First:\*\* Rather than re-integrating the legacy C++ reference decoder (\`li...
- [JPEG XL in Chrome - What Changes Now Chrome 155 Ships It](https://mochify.app/guides/jpeg-xl-chrome-support) *(mochify.app)*
  > \*\*Memory Safety First:\*\* Rather than re-integrating the legacy C++ reference decoder (\`libjxl\`), Chromium integrated \`jxl-rs\`—a pure, memory-safe Rust implementation developed to mitigate browser security risks (such as out-of-bounds reads and heap o...
- [dev.to](https://dev.to/axrisi/image-compression-in-chrome-jpeg-xl-returns-with-a-rust-decoder-1m55) *(dev.to)*
  > \*\*Performance:\*\* \`jxl-rs\` utilizes SIMD vectorization abstractions (\`jxl\_simd\`) to deliver decode speeds competitive with C++ implementations while maintaining safety guarantees \*\*Article:\*\* \*"Image compression in Chrome: JPEG XL returns with a Rust ...
- [ycombinator.com](https://news.ycombinator.com/item?id=49421758) *(news.ycombinator.com)*
  > \*\*Articles & Discussions:\*\* \*Mozilla Hacks\* / \*Hacker News\* ("Intent to Ship: JPEG XL") The adoption of \`jxl-rs\` by both Firefox and Chrome turned JPEG XL into a cross-browser, memory-safe standard (alongside WebKit/Safari, which added support in Saf...
- [ycombinator.com](https://news.ycombinator.com/item?id=49991227) *(news.ycombinator.com)*
  > \*\*Articles & Discussions:\*\* \*Mozilla Hacks\* / \*Hacker News\* ("Intent to Ship: JPEG XL") \*\*Summary:\*\* Mozilla revealed that they had previously challenged Google Research to build a safe, performant Rust-based decoder before Firefox would ship JPEG XL...
- [januschka.com](https://www.januschka.com/chromium-jxl-one-year-later.html) *(januschka.com)*
  > \*\*Technical Deep-Dive:\*\* \*"JPEG XL, One Year Later"\* (\*Helmut Januschka's Tech Blog\*) \*\*Summary:\*\* Offers an inside look at integrating \`jxl-rs\` directly into Blink's graphics pipeline
- [\[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17256.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Chromestatus Mon, 24 Aug 2026 04:08:38 -0700 Contact emails \[ema...
- [Intent to Ship: JPEG XL decoding support (image/jxl) in blink](https://groups.google.com/a/chromium.org/g/blink-dev/c/-gDojQbDPRI) *(groups.google.com)*
  > Intent to Ship: JPEG XL decoding support (image/jxl) in blink Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: JPEG XL decoding support...
- [Ready for Trial: JPEG XL decoding support (image/jxl) in blink](https://groups.google.com/a/chromium.org/g/blink-dev/c/NttEYOmuB5U/m/Hqojb5WdAwAJ) *(groups.google.com)*
  > Ready for Trial: JPEG XL decoding support (image/jxl) in blink Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Trial: JPEG XL decodin...
- [Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17257.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Yoav Weiss (@Shopify) Mon, 24 Aug 2026 05:16:33 -0700 LG...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17266.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink 'Luca Versari' via blink-dev Mon, 24 Aug 2026 09:15:41 -...
- [Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17258.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Yoav Weiss (@Shopify) Mon, 24 Aug 2026 06:20:20 -0700 I ...
- [Intent to ship: JPEG XL](https://groups.google.com/a/mozilla.org/g/dev-platform/c/3YMV4MS34KA?pli=1) *(groups.google.com)*
  > Standard: ISO/IEC 18181, https://&lt;strong&gt;www.iso.org/standard/85066.html&lt;/strong&gt;
- [\[dev-platform\] Intent to ship: JPEG XL](http://www.mail-archive.com/dev-platform@mozilla.org/msg01866.html) *(mail-archive.com)*
  > Bug to turn on by default: https://bugzilla.mozilla.org/show\_bug.cgi?id=2065096 Standard: &lt;strong&gt;ISO/IEC 18181&lt;/strong&gt;, https://www.iso.org/standard/85066.html Standards body: ISO/IEC Platform coverage: all Preference: image.jxl.enabled Standards p...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17265.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink Luca Versari Mon, 24 Aug 2026 09:15:38 -0700 Mozilla als...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17289.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Gecko\*: Shipped/Shipping also migrating to rust version &gt;&gt; &gt;&gt; \*WebKit\*: Shipped/Shipping WebKit currently uses the C++ decoder. &gt;&gt; &gt;&gt; \*Web developers\*: Strongly positive &gt;&gt; &gt;&gt; \*Other signals\*: &g...
- [JPEG XL decoding support (image/jxl) in blink (tracking bug) \[40168998\] - Chromium](https://issues.chromium.org/issues/40168998) *(issues.chromium.org)*
  > https://chromium.googlesource.... &lt;firsching@google.com&gt; Date: Mon Apr 26 14:00:20 2021 &lt;strong&gt;Add blink web-tests for jxl images. We add web-tests for JPEG XL images, including virtual tests with activated \`--enable-feature=JXL\` flag&lt;/strong&gt;...
- [Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17261.html) *(mail-archive.com)*
  > On Mon, Aug 24, 2026 at 2:15 PM ... https://www.iso.org/standard/85066.html \*Summary\* Adds support for decoding JPEG XL (image/jxl) images in Blink using &lt;strong&gt;jxl-rs&lt;/strong&gt;, a memory-safe pure Rust decoder (https://github.com/libjxl/&lt;strong&gt;jxl-...
- [Re: \[blink-dev\] Intent to Prototype: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg15274.html) *(mail-archive.com)*
  > Facebook is &gt;&gt;&gt; exploring to use JPEG XL.\*Initial public proposal &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Support decoding image/jxl behind a feature flag which is turned off by &gt;&gt;&gt; default on all platforms.
- [Re: \[blink-dev\] Intent to Prototype: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg15330.html) *(mail-archive.com)*
  > It is based on Google&#x27;s PIK and &gt;&gt;&gt;&gt; Cloudinary&#x27;s FUIF, and is in the final steps of standardization with &gt;&gt;&gt;&gt; ISO.&lt;strong&gt;This feature enables image/jxl decoding support in the blink &gt;&gt;&gt;&gt; renderer&lt;/stron...
- [Intent to Prototype: JPEG XL decoding support (image/jxl) in blink](https://groups.google.com/a/chromium.org/g/blink-dev/c/WjCKcBw219k/m/8zzn4E39BgAJ) *(groups.google.com)*
  > As for the WebAssembly implementation, the jxl\_dec.wasm file is 821 KB \[3\] (290 KB gzipped) and it can only run after DOM tree is ready and JS is parsed, so it will never be as performant as the native JPEG XL decoder and it will not work when JS is ...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17291.html) *(mail-archive.com)*
  > &gt; &gt; The speed obtainable by lossless JXL is significantly better than what the &gt; email above suggests - first of all, &lt;strong&gt;jxl\_cli&#x27;s --speedtest option will run &gt; two decodes by default&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17262.html) *(mail-archive.com)*
  > The cmyk-basic-conversion-reftest.html failure is &gt;&gt;&gt; being fixed in &gt;&gt;&gt; https://chromium-review.git.corp.google.com/c/chromium/src/+/8275513 &gt;&gt;&gt; &gt;&gt;&gt; \*Flag name on about://flags\* &gt;&gt;&gt; enable-jxl-image-forma...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17288.html) *(mail-archive.com)*
  > The cmyk-basic-conversion-reftest.html failure is &gt; being fixed in &gt; https://chromium-review.git.corp.google.com/c/chromium/src/+/8275513 &gt; &gt; \*Flag name on about://flags\* &gt; enable-jxl-image-format &gt; &gt; \*Finch feature name\* &gt; JX...
- [Converting Images to JPEG XL: The Practical Guide for 2026](https://mochify.app/guides/converting-images-to-jpeg-xl) *(mochify.app · 2026-10-26T12:00:00)*
  > See our guide on optimizing hero images for web performance for more on this. Do not serve JPEG XL as your only format. A standalone &lt;img src=&quot;image.jxl&quot;&gt; will display a broken image in Edge, in any Chrome or Firefox that has not yet ...
- [What is JPEG XL: do we really need another image format? \| DebugBear](https://www.debugbear.com/blog/jpeg-xl-image-format) *(debugbear.com · 2026-02-05T19:45:41)*
  > There is no question that the JXL format would offer improvements in image format compression and combine a lot of features from other image formats. But &lt;strong&gt;JXL does not offer any new features to web imagery&lt;/strong&gt;.
- [JPEG XL and Core Web Vitals: what you need to know now that Chrome ships it](https://www.corewebvitals.io/pagespeed/jpeg-xl-core-web-vitals-support) *(corewebvitals.io · 2026-03-03T00:00:00)*
  > Key parameters: &lt;strong&gt;-d for distance (0 = lossless, 1.0 to 2.0 for web quality lossy), -e for effort (1 to 9, default 7), and -p for progressive encoding&lt;/strong&gt;. For JPEG inputs, cjxl input.jpg output.jxl performs lossless transcoding by default...
- [JPEG XL: What It Is and Should You Use It? \| ImgTweak Blog](https://imgtweak.com/blog/jpeg-xl-what-it-is-and-should-you-use-it) *(imgtweak.com · 2026-02-10T00:00:00)*
  > Faster decoding than AVIF &lt;strong&gt;JPEG XL decodes faster than AVIF in benchmarks&lt;/strong&gt;. AVIF, being derived from video codec technology, has computational costs that can affect browser performance on lower-powered devices.
- [HTML JPEG XL support](https://www.jpegxl.io/html) *(jpegxl.io)*
  > Creating a great visual experience ... do so by implementing the srcSet attribute. &lt;strong&gt;&lt;picture&gt; &lt;source sizes=&quot;(max-width: 640px) 100vw, 640px&quot; srcSet=&quot;/image-1280.jxl 1280w, /image-640.jxl 640w, /image-320.jxl 320w&quot;...
- [Does your browser support the new image format JPEG XL? \| NSpeaks](https://nspeaks.com/jpeg-xl-browser-support) *(nspeaks.com · 2021-05-10T00:00:00)*
  > Firefox Nightly (90.0a1+) supports JPEG XL. To achieve that, you need to set the value of image.jxl.enabled to true on the about:config page.
- [Implementation Guide — JPEG XL](https://jpegxl.com/guide) *(jpegxl.com)*
  > picture-element.html · &lt;picture&gt; &lt;source srcset=&quot;hero.jxl&quot; type=&quot;image/jxl&quot;&gt; &lt;img src=&quot;hero.jpg&quot; loading=&quot;lazy&quot;&gt; &lt;/picture&gt; Browsers evaluate tags top-to-bottom, picking the first suppor...
- [JPEG XL in Chrome: Image Fallback and Rollout Guide](https://techpulsesite.com/jpeg-xl-chrome-image-fallback-guide) *(techpulsesite.com · 2026-10-12T12:47:57)*
  > The HTML picture element offers alternative sources and retains a final image element. Its source type declares a MIME type; the browser skips an unsupported type. &lt;strong&gt;JPEG XL&lt;/strong&gt; uses image/jxl.
- [What is JPEG XL (JXL)? The complete guide \| TinyPNG](https://tinypng.com/blog/jpegxl) *(tinypng.com · 2026-11-11T18:53:02)*
  > The browser picks the first format it can display: &lt;strong&gt;&lt;picture&gt; &lt;source srcset=&quot;product.jxl&quot; type=&quot;image/jxl&quot;&gt;&lt;/strong&gt; &lt;source srcset=&quot;product.avif&quot; type=&quot;image/avif&quot;&gt; &lt;img src=&quot;...
- [r/rust on Reddit: Shipping JPEG XL in Chrome (via jxl-rs, a decoder written in Rust)](https://www.reddit.com/r/rust/comments/1x03ajn/shipping_jpeg_xl_in_chrome_via_jxlrs_a_decoder) *(reddit.com · 2026-10-07T17:51:32)*
  > jxl-rs v0.2.0 (and 0.2.1) released in the last couple days with a variety of performance enhancements (including several commits integrating SIMD instructions) ... JPEG XL is objectively better than WebP in almost every way - so why are most browsers...
- [How Real Is the JPEG XL Comeback — 8 Months After Chromium's Reversal, Verified From the Source — TT Lab Blog](https://ttlab.hopto.org/blog/2026-07-17-jpeg-xl-chromium-reversal-actual-status?lang=en) *(ttlab.hopto.org · 2026-07-17T00:00:00)*
  > In short, from Chrome 145 through 151 (the current stable), the decoder is in the binary but off by default. Second, the &quot;contributions welcome&quot; model played out literally. The owner of this flag recorded in flag-metadata.json is not a Goog...
- [Google Revisits JPEG XL in Chromium After Earlier Removal \| Hacker News](https://news.ycombinator.com/item?id=46021179) *(news.ycombinator.com · 2025-11-29T20:35:11)*
  > But JPEG-XL is being quite widely used now, from PDF, medical images, camera lossless, as well as being evaluated in different stage of cinema / artist workflow production. Hopefully the rust decoder will be ready soon · And from the wording, it seem...
- [Chrome Jpegxl Issue Reopened \| Hacker News](https://news.ycombinator.com/item?id=46033330) *(news.ycombinator.com · 2025-12-04T19:21:14)*
  > https://groups.google.com/a/chromium.org/g/blink-dev/c/WjCKc · just a different team in a different country :D
- [Chromium Has Merged JpegXL \| Hacker News](https://news.ycombinator.com/item?id=46597927) *(news.ycombinator.com · 2026-01-19T13:19:44)*
  > Oldie goodie article with charts, comparing webp, jpegxl, avif, jpeg etc. avif is SLOW · Wow. Nice. Big improvement if JPEG and PNG can be replaced by one codec
- [JPEG-XL Image Support Returns To Latest Chrome/Chromium Code - Slashdot](https://slashdot.org/story/26/01/13/2026229/jpeg-xl-image-support-returns-to-latest-chromechromium-code) *(slashdot.org)*
  > &lt;strong&gt;After widespread backlash over its 2022 decision to remove JPEG-XL support&lt;/strong&gt;, Google has quietly restored the image format in the latest Chrome/Chromium codebase. Phoronix reports: Back in December they merged jxl-rs as a pure Rust-bas...
- [Chrome Spent 5 Years Telling Everyone Nobody Wanted JPEG XL. In 2026 It Shipped It Anyway \| by Shivashish Yadav \| Soursen \| Oct, 2026 \| Medium](https://medium.com/soursen/chrome-spent-5-years-telling-everyone-nobody-wanted-jpeg-xl-in-2026-it-shipped-it-anyway-00aafff70730) *(medium.com · 2026-10-26T12:07:05)*
  > A company that size presenting ... Someone built the decoder. &lt;strong&gt;jxl-rs, a JPEG XL decoder written in pure Rust, was merged into Chromium, and the flag became available in Chromium 145&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17256.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Chromestatus Mon, 24 Aug 2026 04:08:38 -0700 Contact e...
- [Intent to Ship: JPEG XL decoding support (image/jxl) in blink](https://groups.google.com/a/chromium.org/g/blink-dev/c/-gDojQbDPRI) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > Intent to Ship: JPEG XL decoding support (image/jxl) in blink Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: JPEG XL decodi...
- [JPEG XL decoding support (image/jxl) in blink · Issue #1086 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1086) *(github.com · 2026-07-29T21:39:58)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > JPEG XL decoding support (image/jxl) in blink · Issue #1086 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reloa...
- [Ready for Trial: JPEG XL decoding support (image/jxl) in blink](https://groups.google.com/a/chromium.org/g/blink-dev/c/NttEYOmuB5U/m/Hqojb5WdAwAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > Ready for Trial: JPEG XL decoding support (image/jxl) in blink Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Trial: JPEG ...
- [Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30575) *(github.com)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > JPEG XL, https://&lt;strong&gt;chromestatus.com/feature/5114042131808256&lt;/strong&gt;
- [JPEG XL and WebGPU · Issue #6879 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/issues/6879) *(github.com · 2026-08-25T03:12:32)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > What, if anything, should happen with JPEG XL and WebGPU? Firefox, Safari, and Chrome have all announced they are shipping https://&lt;strong&gt;chromestatus.com/feature/5114042131808256&lt;/strong&gt;?gate=6594362739916800 I ...
- [JPEG-XL is be enabled in Firefox 157 and Chrome 155 by tunetheweb · Pull Request #7565 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/pull/7565) *(github.com)* *(Cites: `https://chromestatus.com/feature/5114042131808256`)*
  > Oh and I&#x27;ve also got them to update the planned version in chromestatus: https://&lt;strong&gt;chromestatus.com/feature/5114042131808256&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17257.html) *(mail-archive.com)* *(Cites: `https://www.iso.org/standard/85066.html`)*
  > Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Yoav Weiss (@Shopify) Mon, 24 Aug 2026 05:16:3...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17266.html) *(mail-archive.com)* *(Cites: `https://www.iso.org/standard/85066.html`)*
  > \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink 'Luca Versari' via blink-dev Mon, 24 Aug 2026 ...
- [Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17258.html) *(mail-archive.com)* *(Cites: `https://www.iso.org/standard/85066.html`)*
  > Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: JPEG XL decoding support (image/jxl) in blink Yoav Weiss (@Shopify) Mon, 24 Aug 2026 06:20:2...
- [Intent to ship: JPEG XL](https://groups.google.com/a/mozilla.org/g/dev-platform/c/3YMV4MS34KA?pli=1) *(groups.google.com)* *(Cites: `https://www.iso.org/standard/85066.html`)*
  > Standard: ISO/IEC 18181, https://&lt;strong&gt;www.iso.org/standard/85066.html&lt;/strong&gt;
- [\[dev-platform\] Intent to ship: JPEG XL](http://www.mail-archive.com/dev-platform@mozilla.org/msg01866.html) *(mail-archive.com)* *(Cites: `https://www.iso.org/standard/85066.html`)*
  > Bug to turn on by default: https://bugzilla.mozilla.org/show\_bug.cgi?id=2065096 Standard: &lt;strong&gt;ISO/IEC 18181&lt;/strong&gt;, https://www.iso.org/standard/85066.html Standards body: ISO/IEC Platform coverage: all Preference: image.jxl.enabled S...
- [\[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink](http://www.mail-archive.com/blink-dev@chromium.org/msg17265.html) *(mail-archive.com)* *(Cites: `https://www.iso.org/standard/85066.html`)*
  > \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: JPEG XL decoding support (image/jxl) in blink Luca Versari Mon, 24 Aug 2026 09:15:38 -0700 M...

## 📚 Platform Documentation & Specifications

- [JPEG XL decoding support (image/jxl) in blink · Issue #1086 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1086) *(github.com)*
- [Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30575) *(github.com)*
- [JPEG XL and WebGPU · Issue #6879 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/issues/6879) *(github.com)*
- [JPEG-XL is be enabled in Firefox 157 and Chrome 155 by tunetheweb · Pull Request #7565 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/pull/7565) *(github.com)*
- [Add JXL image decoder using jxl-rs · chromium/chromium@3badff2 · GitHub](https://github.com/chromium/chromium/commit/3badff27281339878293e935a5e0fbb41da553bf) *(github.com)*
- [JXL Image HTML Code · GitHub](https://gist.github.com/navjotjsingh/6c4c0b4024c62f993c9a4a89f9236c2b) *(gist.github.com)*
- [JPEG XL image format · Issue #700 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/700) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 11 planned queries — **42 verified relevant**
  - `"chromestatus.com/feature/5114042131808256" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"www.iso.org/standard/85066.html" -site:www.iso.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"JPEG XL decoding support (image/jxl) in blink" API` — *Core feature API query* (8 returned)
  - `"JPEG XL decoding support (image/jxl) in blink" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR "jxl-rs" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"JPEG XL decoding support (image/jxl) in blink" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"JPEG XL decoding support (image/jxl) in blink" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"JPEG XL" "image/jxl" tutorial OR guide "web performance"` — *Finds developer tutorials and guides for serving JPEG XL images on modern web pages.* (8 returned)
  - `"<source type=\"image/jxl\">" OR "image/jxl" HTML picture element code example` — *Searches for real-world HTML markup and CSS image format fallbacks using image/jxl.* (8 returned)
  - `"JPEG XL" Blink OR Chromium "jxl-rs" OR "Intent to Ship" OR "Intent to Experiment"` — *Tracks Chrome and Blink implementation status, feature flags, and shipping announcements for JPEG XL.* (8 returned)
  - `"JPEG XL" "jxl-rs" Chromium Rust decoder community discussion OR debate` — *Gathers ecosystem feedback and developer sentiment regarding the integration of a pure Rust JPEG XL decoder in Blink.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **6 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "jpegxl", shared with 2 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "jpegxl": Chrome 96.9% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5114042131808256)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5114042131808256)
- [Specification](https://www.iso.org/standard/85066.html)
