---
name: shopify-speed-playbook
description: Run a Shopify mobile PageSpeed / Core Web Vitals improvement project on a client store's theme without removing features, changing visuals or changing any customer step. Covers score math, hard rules, a versioned test copy and share link, field-then-lab audit, a ceiling test that splits theme cost from third-party cost, first-party fixes with known traps, loading tracking scripts on first interaction with a never-hold list (Shopify pixel manager, checkout and cart providers), verification gates to pass before any score is reported, a bounded agent swarm, client reporting and an owner-approved live push. Use when asked to make a Shopify store faster, raise PSI or Lighthouse scores, fix LCP, TBT, INP or CLS, or start a speed project for another brand.
license: Proprietary (KLOC Technologies)
metadata:
  version: "1.0.0"
  source: "Duroflex perf project, 27-30 Nov 2026 (Lighthouse 13.6)"
---

# Shopify Speed Playbook (mobile PSI and Core Web Vitals on a client theme)

This playbook works with any coding agent. Where it says "browser tool", use whatever drives the user's real Chrome
through the DOM (a Chrome extension tool, Chrome DevTools MCP, or Playwright on the user's profile). Do not use
screenshot-and-click computer use. Where it says "agents", use sub-agents if your harness has them. Without them, run the
same roles one after another.
Supporting files are in this skill's folder: `references/loader.liquid` (the load-on-interaction loader) and
`references/tools.md` (specs for every helper script, so you can rebuild them for the new store).

## 0. Fill in first

Ask the owner once for anything missing. Find the rest yourself (for example, the live theme id comes from Admin
GraphQL `themes(roles:[MAIN])`).

```
BRAND             = {BRAND}              # client name used in notes and reports
STORE_DOMAIN      = {STORE_DOMAIN}       # public domain, e.g. www.brand.com (what shoppers and Google see)
MYSHOPIFY         = {MYSHOPIFY}          # brand.myshopify.com (Admin API host)
LIVE_THEME_ID     = {LIVE_THEME_ID}      # the published theme; never written without an explicit OK
PROJECT_FOLDER    = {PROJECT_FOLDER}     # local folder for notes, pulls, tools, evidence
PAGES_TO_TEST     = {PAGES_TO_TEST}      # 6-10 paths: home, 2-3 PDPs on different templates, 2 collections, a content page, blog
CHECKOUT_PROVIDER = {CHECKOUT_PROVIDER}  # Shopify checkout / GoKwik / Shiprocket / Razorpay Magic / ...
CART_DRAWER_APP   = {CART_DRAWER_APP}    # theme drawer / KwikCart / Rebuy / Upcart / ...
```

Admin access: a custom-app token with `read_themes` and `write_themes` in `PROJECT_FOLDER/.env`
(`SHOPIFY_STORE`, `SHOPIFY_ACCESS_TOKEN`). Never print the token or put it in a URL.

## 1. Goal and score math

Goal for every page in PAGES_TO_TEST, using mobile PageSpeed Insights (Lighthouse):
- Performance 90+
- Accessibility 100
- Best Practices 90+, with a list of anything only a third party can fix
- SEO 100
- Agentic Browsing 4/4

All of this without removing a feature, changing a visual or changing any customer step.

Lighthouse 13.6 mobile weights: **FCP 10, SI 10, LCP 25, TBT 30, CLS 25**. Each metric is scored on a log-normal curve:
0.9 at the "good" mark and 0.5 at the median. Check the Lighthouse version at the foot of a PSI report, and pin the same
version for local runs.

| metric | scores 0.9 at | scores 0.5 at | weight |
|---|---|---|---|
| FCP | 1.8 s | 3.0 s | 10 |
| Speed Index | 3.4 s | 5.8 s | 10 |
| LCP | 2.5 s | 4.0 s | 25 |
| TBT | 200 ms | 600 ms | 30 |
| CLS | 0.10 | 0.25 | 25 |

What each score needs (CLS around 0.02). These come from the curves, which matched real PSI runs within ±2 points:
- **90**: with FCP ≤ 1.8 s and SI ≤ 3.4 s, you need LCP 2.5 s with TBT ≤ ~290 ms, or LCP 3.0 s with TBT ≤ ~200 ms.
  With FCP 2.3 s and SI 4.5 s, you need LCP ≤ 2.5 s and TBT ≤ ~190 ms. Once LCP is 3.5 s or more, 90 is out of reach.
- **60**: with FCP 2.3 s and SI 4.5 s, LCP 4.0 s allows TBT up to ~1,100 ms, LCP 5.0 s up to ~700 ms, and LCP 6.0 s up to ~550 ms.
- TBT and CLS together are 55 % of the score. CLS under 0.1 is usually cheap (25 points). On Shopify stores TBT mostly
  belongs to third parties (see Phase B).
- In Lighthouse's simulation, mobile LCP on Shopify is bounded by TTFB (~0.6 s) plus the HTML download up to the LCP
  element (~1 s for 250 KB). That is why bytes before `<main>` and an early LCP request matter.

Tell the owner these facts at kickoff:
1. `async` and `defer` do not cut TBT. Only three things do: less JS, JS that runs later (after the first input), or JS off the main thread.
2. A single PSI run moves ±5-8 points. Claim nothing from one run.
3. Field data (CrUX) is a 28-day rolling window of the **live** theme. A test theme never shows in it, and published
   changes show fully about 4 weeks later.

## 2. Hard rules

1. **Copy only.** Work on a versioned copy of the live theme, named `v1.x.y | Perf (test copy)`. Never write to the live
   theme or publish without the owner's explicit OK for that specific push. If the owner wants a new copy per change set,
   map retired copy ids to the current one in your tools.
2. **No feature removal, no visual change, no flow change.** That covers:
   - add to cart (ATC), buy now and checkout, the cart drawer
   - pincode and delivery checks, variants, bundles and combos
   - popups, quiz, search, sliders, reviews, EMI widgets, chat
   - every tracking event and its payload

   The owner approves exceptions by name, and you write each one into NOTES.md. Examples from the reference project:
   tiny contrast shade changes, a video's frame-0 poster, and a location prompt on the first tap of the pincode box instead of on load.
3. **Placeholder rule.** Anything loaded later (a lazy section, deferred widget, video or image) shows its placeholder,
   poster, reserved box or loading state until it is ready. Never an empty gap, a jump or a dead button.
4. **First-party fixes first.** Load third parties on interaction (Phase D) only after Phase B proves they are the
   ceiling and the owner agrees, and never touch anything on the never-hold list.
5. **Pull, edit, push.** The push refuses when the theme file changed since your pull. Log every push in CHANGES.md:
   file, what, why, measured before and after, rollback. Treat an unlogged push as a regression.
6. **Browser work in real Chrome through the DOM** (see the top of this file). No computer use.
7. **Report scores, not stories.** Give current numbers per page, the next lever and who owns it. Disclose data trade-offs.
8. **One page-loading tool at a time against the store.** Shopify rate-limits automated loads from one IP, and 429s skew
   the numbers. Leave at least 3 s between loads, and run PSI in at most 4 tabs at once.
9. **Bounded work.** Finish the scope, report and stop. If you are blocked, say why and stop. Never loop on PSI noise.

## 3. Setup

**Folder layout (PROJECT_FOLDER):**
- Notes: `NOTES.md` (goal, rules, test URLs, approved exceptions, "STATE <date>" sections), `CHANGES.md`,
  `FINDINGS.md` (verifier verdicts), `RESULTS.md` (every PSI run), `SCOREBOARD.md` (latest per page),
  `CLAIMS.md`, `REQUESTS.md`
- Theme pulls: `live/` (full pull of live at the start), `orig/<id>/` and `new/<id>/` (per-file pull and edit)
- Evidence: `runs/`, `verify/`

**Copy:** duplicate the live theme and name it `v1.x.y | Perf (test copy)`. Make a full pull of live into `live/`. At the
start the copy equals live. Record both ids in NOTES.md.

**Share link (this is what PSI measures):**
- Open the copy's preview in Chrome and use the preview bar's **Copy link**, then read the clipboard. You get
  `https://<hash>-<shopid>.shopifypreview.com`. Always add `?pb=0`, or Shopify injects the preview bar, which changes
  scores and covers mobile sticky buttons.
- Share links expire. An expired one serves Shopify's generic marketing page, which "scores" ~99. Before every PSI
  batch, confirm the page is the store.
- **Never use `?preview_theme_id=` in PSI.** PSI follows the redirect without the cookie and measures the LIVE theme.

**Share-host artifacts (do not "fix" these):**
- SEO "page is blocked from indexing" (preview robots.txt). It caps SEO at ~69, which means 100 on the real domain when it is the only failure.
- CORS console errors from third-party APIs, web-pixel 404s.
- Search results may not render.
- Some app widgets render differently (for example, a review list 7 px taller per review).
- **The share host renders `content_for_layout` before the layout `<head>`**, so head Liquid that reads paginated objects
  sees the paginated page. Check JSON-LD on www with the preview cookie, never on the share host.

**Flows and pixel checks run on www with the preview cookie:** GET `https://STORE_DOMAIN/?preview_theme_id=<copy>&pb=0`
once in the browser context, then open PLAIN URLs. With `?preview_theme_id` on every URL, Shopify redirects and reorders
the query, and some apps (search) then fail: a harness artifact. On every page, assert that `Shopify.theme.id` is the
expected id.

**After a push**, preview Liquid can lag about 5 minutes. Confirm a marker or debug comment is served before debugging code.

**Tools:** build them in PROJECT_FOLDER from `references/tools.md`:
- Theme: `shop.py`, `pull.py`, `tf.py`, `withlock.py`
- Measuring: `lh.py`, `ceiling.py`
- Checks: `pages.js`, `shots.js` + `diff.py`, `themediff.py`, `journeys.js`, `fastcheckout.js`, `atctime.js`,
  `atctrack.js`, `gatecheck.js`, `scriptmap.js`, `popuptimer.js`, `scrollcls.js`, `ldcheck.py`

Use Playwright for Node and Lighthouse CLI pinned to the PSI version.

## 4. Phase A: audit (field data first, then lab)

**Field data, which is what Google ranks on:**
1. PSI's field section ("Discover what your real users are experiencing") for the origin and each key URL: LCP, INP
   and CLS at p75, pass or fail.
2. CrUX Vis (cruxvis.withgoogle.com) history for the origin and key URLs, phones, month by month. Find when it degraded
   and match that date to an app or theme change. Field INP on Shopify is usually third-party click handlers (GTM's
   document click listener measured 250-311 ms per tap at 4x CPU).
3. Shopify's Web performance dashboard in admin, if available.

**Lab data (PSI in Chrome with your browser tool):**
- URL: `https://pagespeed.web.dev/analysis?url=<urlencoded share URL with ?pb=0&v=N>&form_factor=mobile`. Open your own
  tab and close it when done.
- Read **only the visible mobile report**. The DOM also holds the desktop report, so filter `.lh-gauge__percentage`
  and `.lh-metric` by `offsetParent !== null`.
- Do 2-3 runs per page before claiming any change, with at most 4 PSI tabs at once (8 at once gave outliers). Increase
  `&v=N` every run: PSI caches same-URL results for minutes and returns the cached run with identical numbers.
- Record each run in RESULTS.md:
  - time, page, theme state
  - Perf / A11y / BP / SEO / Agentic
  - FCP / LCP / TBT / CLS / SI
  - the LCP element and LCP subparts (TTFB / load delay / load time / render delay)
  - the top third parties by main-thread time
  - every failing non-performance audit
- Take a baseline on live www and on the fresh copy. They should match.

**Inventory (theme and page):**
- Every script with who inserted it (the parser, or which script) and every frame (`scriptmap.js`).
- The render-blocking list, HTML bytes per section and element count. A heavy theme had 1.5 MB of home HTML: header
  256 KB, product tabs 297 KB.
- Image srcset and sizes against the slot, unsized images, and video bytes inside the trace.
- **Where GTM runs**: a Customer Events custom pixel, an app embed loading a second copy (Stape and similar), and/or
  theme gtag. Inside the Customer Events sandbox, GTM cannot see the page: DOM click, link, form, visibility and scroll
  triggers never fire, yet they are still downloaded and evaluated on every view.
- Duplicates, such as a second Meta pixel or a second Clarity when the app version already runs.

## 5. Phase B: ceiling test (theme cost vs third-party cost)

Run local Lighthouse (same version as PSI, mobile, performance only) on the share link, back to back, in two modes:
- **normal**
- **theme only**: Chrome flag
  `--host-resolver-rules="MAP * ~NOTFOUND, EXCLUDE <share host>, EXCLUDE cdn.shopify.com, EXCLUDE fonts.shopifycdn.com"`,
  so every other host fails DNS

Use 2 runs per mode for home, one PDP and one collection. Compare the two columns with each other, never with PSI: the
local CPU differs.

What it showed in the reference project:
- theme-only cut TBT by about 2/3
- theme JS was about 0.1 s at PSI scale
- what remained was Shopify's web pixel manager (one sandbox per pixel; 15 pixels there), the reviews app, the search app and a marketing bundle

Theme-only breaks checkout and tracking, so it is a measurement, never a candidate change. Before starting Phase C, tell
the owner in one line what first-party work can reach and which third parties decide the rest.

## 6. Phase C: first-party fixes (highest payoff first) and their traps

**C1. Render-blocking CSS.**
- CSS for things hidden at load (cart drawer and notification, search modal, menu drawer, unused list or social CSS)
  goes non-blocking with `media="print" onload="this.media='all'"` or a preload swap.
- Tiny files can be inlined with `inline_asset_content`.
- PSI charges ~150 ms per blocking file.
- *Trap:* header and first-paint CSS stays blocking. Copy the 1-3 rules that keep closed elements closed (drawer
  `position:fixed`, notification hidden) into an inline style so nothing flashes. Prove it with gate G8.

**C2. Parser-blocking scripts printed more than once** (a snippet rendered by several sections). Load the script once
with `defer`, and make consumers read the global at call time or wait for DOMContentLoaded.

**C3. Bytes before `<main>`.** The LCP request starts only when the parser reaches it. Shopify sends headers and body
together, so a Link header starts with the first body bytes and no earlier.
- Move the drawer menu markup into a `<template>` printed after the footer and fill it on first open with the same handlers.
- Collapse mega-menu whitespace (capture it, then strip it).
- **JSON-LD trap:** capture `{% render 'schemas' %}` at its original place in `<head>` and print the captured string
  before `</body>`. If you render it after `content_for_layout`, collection pagination cuts the ItemList (37 items became 16).
- Move big inline JSON (bundle or combo data) only after a money-path test.

**C4. LCP, per template.**
- **Hero video:**
  - Show a frame-0 poster (needs the owner's OK). Preload it with `preload_tag` (also sent as a `Link` header),
    `fetchpriority=high` and a `media` attribute per breakpoint.
  - Load the video only after the poster paints (poster onload, then rAF, capped at 4 s).
  - Load a neighbour slide's media 2.5 s before the autoplay step, on swipe start, or on an arrow or dot tap.
  - Image slides after the first: print a placeholder SVG of the same intrinsic size and swap it in when the slide becomes a neighbour.
- **PDP gallery:** first displayed slide `loading=eager` + `fetchpriority=high`, plus a head preload whose srcset and
  sizes are byte-identical to the img (so the download is reused).
- **Collections:** send the banner or background through `image_url` + `preload_tag`.
- **Blog and content pages:** put `fetchpriority=high` on exactly one image.

**C5. Images.**
- Add a srcset candidate for the PSI phone: 412 CSS px × 1.75 DPR = **721w**.
- Make `sizes` match the real slot (for example `calc(47vw - 14px)`, not `50vw`).
- Give every img width and height, plus `height:auto` in CSS.
- Serve 2x files for small icons (fixes BP "image-size-responsive"). Lazy-load below the fold.
- Make closed bottom sheets and drawers that are `position:fixed; opacity:0` `display:none` until the first input.
  Otherwise their lazy images count as in the viewport and load on every view.
- *Traps:*
  - Apps that render from `<template>` drop `<style>` tags, so put the CSS in an asset file.
  - A srcset without sizes makes `naturalWidth` equal the viewport, which fails BP aspect ratio.
  - Fixed width/height on a box with another aspect ratio fails "incorrect aspect ratio".

**C6. Video.**
- Load below-fold video bytes only when the video is on screen (rootMargin 0). Set the poster a screen ahead.
- Type mp4 sources as `video/mp4; codecs="avc1.42E01E"`. PSI's headless Chrome has no H.264: without the type it downloads
  both the rendition and the original and plays neither.
- Autoplaying hero slides that load inside the trace set Speed Index.

**C7. Rendering cost: `content-visibility:auto` + `contain-intrinsic-size:auto <measured px>` per breakpoint on
below-fold sections.**
- An IntersectionObserver adds a class 1.5 screens ahead that turns containment off, so lazy media starts as before and
  no placeholder is ever on screen.
- A class on `<html>` turns it all off for back/forward, reload, `#anchor` visits and in-page jumps.
- Reference result: layout objects −28 %, paints −14 %.
- *Never* apply it to:
  - sections with `position:fixed` or `sticky` descendants (mobile bottom bar, sticky ATC, fixed filter bar, bottom sheets)
  - sections whose height changes under containment (margin collapse)
  - sections whose load timing you rely on (IntersectionObservers inside fire at load)
- Before choosing sections, apply `contain:layout style paint` to each candidate and measure how far it moves.

**C8. Lazy sections with the Section Rendering API (`/?section_id=<id>`)**, for example hidden product tabs.
- Print skeletons at the real card height and fetch the render when the section is within 25 % of a screen. Fill every
  hidden tab, so a tap shows finished cards.
- *Traps:*
  - SRA output has no `section.index`, so `image_tag` does not add `loading="lazy"`. Set it explicitly, or the hidden
    tabs' images download (+2.9 MB on one scroll in the reference project).
  - App decorators that ran at load (EMI or BNPL lines, review stars) must be re-run through the app's own public
    entry point (for example Snapmint `addCollectionWidgets(...)`), and any style an app gave the first tab must be copied.
  - Verify that card count, text and height equal live at 412 and 1366 px.

**C9. CLS.**
- Reserve every box: width and height, or a non-`auto` aspect-ratio on the video AND its poster.
- **Body grid trap:** `body{display:grid;grid-template-rows:auto auto 1fr auto}` combined with an app that inserts an
  in-flow element before the header (a cart app's host element) puts the header in the `1fr` row. The header stretches
  on load, then shrinks: CLS 0.12-0.25, intermittent, on live too. Fix: `body{display:flex;flex-direction:column}` +
  `main{flex-grow:1}`.
- Attribute shifts with a layout-shift observer that records sources, then check scroll CLS (G7).
- Add fallback font metrics (`size-adjust`) for the web font.

**C10. Timers that count from page start.** A login or marketing popup that opens inside the PSI trace becomes the LCP
(23-42 s in the reference project). With the owner's OK, start its delay at the first real input.

**C11. Triggers for lazy content must be trusted input**: `pointerdown`, `touchstart`, `click`, `wheel` or `keydown`
with `isTrusted`. Some script fires a synthetic `scroll` about 7 s into the load.

**C12. Quick wins in A11y, BP, SEO and Agentic.**
- button, link and select names; approved contrast shades; 24 px tap targets; heading order
- crawlable `href`s; meta descriptions
- geolocation and notification prompts moved off page load
- WebMCP form annotations: for radio groups, put `toolparamdescription` on the `<fieldset>`. Chrome builds one parameter
  per radio group and ignores the attribute on each radio.

**C13. Housekeeping.** Remove unused theme-owned preconnects. Serve images that sit on another store's CDN from this store's CDN.

After each batch: log CHANGES.md, run the gates in section 8, then run PSI 2-3 times per affected page.

## 7. Phase D: load tracking on first interaction (third parties)

**When:** all three must hold:
- Phase B proves third parties own most of TBT
- the first-party batch is verified
- the owner (and marketing) approve the data trade-off below

**Mechanism** (`references/loader.liquid`, rendered as the **first** thing in `<head>` and skipped when `request.design_mode`):
- App embeds are injected just before `</head>`, **not** inside `content_for_header`, so a snippet at the top of
  `<head>` runs before every one of them.
- **Parser-inserted** app scripts: a MutationObserver flips `type` to a non-JS value before the parser runs them
  (observer callbacks run at the microtask checkpoint before each parser script). The preload scanner still downloads
  them: this saves execution, not bytes.
- **Runtime-inserted** scripts: patch `Node.prototype.appendChild` and `insertBefore`, and `Element.prototype.append` and
  `prepend`. Queue the scripts that match the hold list.
- **Release** on the first trusted `pointerdown`, `touchstart`, `keydown`, `wheel` or `mousemove`:
  - never on `scroll` (sliders and tickers scroll by themselves)
  - never on a timer (a lab trace would release it)
- **Then wait** for DOMContentLoaded and a further 2.5 s, so the shopper's own first action finishes first. An immediate
  replay made a first-tap ATC's cart drawer ready at 5.5 s, against 1.9 s on live.
- **Replay** in the original order:
  - scripts that were sync wait for the previous one
  - DOMContentLoaded and load listeners added by replayed scripts fire immediately
  - a `tp:released` event is dispatched
- Inline stubs keep running, so `dataLayer`, `gtag()`, `fbq`, `clarity()` and `Shopify.analytics` queue events until
  the release. Nothing pushed before the release is lost.
- Patch theme code that gives up waiting: a 15 s "SDK ready" bridge must count from the release, and personalization
  polling must keep going until the release.

**Usually held:**
- the main-page GTM copy (from an app embed or theme gtag)
- the vendor libraries that pixels load: Meta `fbevents.js`, Google `gtag.js`, Bing UET
- session-replay tools (Clarity, Hotjar)
- marketing SDKs, especially render-blocking ones (MoEngage, CleverTap, WebEngage)
- web-push bundles that ask for notification permission on load (a BP failure)
- ad pixels (Criteo, Taboola, Outbrain, ChatGPT pixel)
- reCAPTCHA on form pages (~1.5 MB)

**NEVER HOLD:**
- **Shopify's pixel manager `/cdn/wpm/`** (the Customer Events host). When it was held, a first-tap ATC lost GA4, Meta and
  Bing `add_to_cart`, because Shopify only hands an event to pixels that are already running. Releasing it at the first
  tap was still too late and slowed the cart. Hold the vendor libraries the pixels load instead; the pixels queue
  into them.
- **CHECKOUT_PROVIDER and CART_DRAWER_APP**, including their checkout preload frames and SDKs, and Shopify's
  `/checkouts/internal/preloads.js`. Evidence from the reference project:
  - With the checkout integration script held, a checkout tap ~2 s after a first-tap ATC threw "initCheckout undefined",
    and checkout never opened (1 of 2 runs).
  - Released at the first input with a tap guard, checkout never opened within 40 s on a slow line (60 KB/s, 600 ms),
    because its ~950 KB checkout preload had to download at checkout time.
  - Owner rule: checkout providers preload everything before checkout, as Shopify checkout does.
- **Anything a shopper sees or uses:** reviews, EMI and BNPL widgets, chat, search, popups, video, personalization that
  changes content, the cookie or consent banner, and theme code.

**Data trade-off** (disclose in writing and get marketing sign-off):
- Visitors who never touch the page send no held tracking: no GTM-tag hits, Clarity session or marketing-SDK events.
  Shopify's own pixels still run, because the pixel manager is never held.
- GTM **click** triggers miss clicks made before GTM loads (first tap + 2.5 s). dataLayer-event triggers are replayed.

**Reference outcome:**
- PSI 28-49 → 40-55 with checkout untouched
- 56-70 only when the checkout provider was held (rejected for checkout safety)
- Best Practices 65-69 → 88-92
- Accessibility 96-100, Agentic 4/4

The checkout provider's at-load cost (a hidden checkout preload frame plus a duplicate SDK) was the last 10-20 points,
and only the vendor can change it.

## 8. Verification gates (all must pass before any number is reported)

Compare live and the copy on www with the preview cookie, mobile 412×839 (1366×768 too for pixels), one load at a time.
The verifier writes each verdict to FINDINGS.md as `<entry> | PASS / FAIL / LAB-ONLY | evidence`. A FAIL goes back to the
file's owner and is re-tested after the fix. A difference seen in one run (an auto GA4 event, for example) stays
LAB-ONLY until a repeat run confirms it.

- **G1. Theme diff.** Pull the copy and diff it against `live/`. Every changed file must be named in CHANGES.md
  (`themediff.py`).
- **G2. Journeys**, identical to live with 0 new page errors (stop at the checkout UI: type nothing and submit nothing):
  - Cart and checkout: ATC → cart drawer → proceed to checkout → checkout UI visible; side-cart qty +/− and remove; buy now.
  - Product: a variant switch updates the price; pincode and delivery check.
  - Search: icon → type → suggestions → results page.
  - Popups on their timers; menu drawer and submenus; filters, sort and pagination; hero autoplay.
  - Theme dataLayer and gtag payloads byte-identical.
- **G3. First-tap ATC tracking.** ATC is the very first input. 25 s later, the same `add_to_cart` hits as live: GA4
  `/g/collect en=add_to_cart`, Meta `/tr`, Bing, the marketing SDK. Before any input, held hosts stay silent. After one
  tap, hit counts equal live (`atctrack.js`, `gatecheck.js`).
- **G4. Fast and slow checkout.** First-tap ATC, then tap checkout the moment it shows, and time until the checkout UI.
  Run on Slow 4G (150 ms, 200 KB/s) and on 60 KB/s / 600 ms. Pass: no slower than live, 0 errors, 3 of 3 runs (`fastcheckout.js`).
- **G5. Pixel diffs** (`shots.js` + `diff.py`).
  - Capture: an above-the-fold shot with no interaction (load + 6 s), then a full page after a scroll. Freeze videos,
    sliders and iframes; mask timed popups, countdowns and rotating text.
  - Compare: a pixel differs when a channel differs by more than 32; flag shots above 0.5 %. Also compare key rects,
    section heights, document height, headings, loaded and broken images, console errors and network.
  - **Look at the diff sheet of every flagged shot.** Resampling from a closer srcset candidate is fine; any layout or
    text movement is a FAIL.
- **G6. JSON-LD on www** (`ldcheck.py`) for every template, collections included: same blocks and item counts as live.
- **G7. Scroll CLS and jumps** (`scrollcls.js` plus a jump probe).
  - Scroll in 300-600 px steps and record layout-shift entries with their sources and the CLS session window.
  - Pass: nothing on screen moves while standing still, no viewport is ever empty, fixed and sticky elements match
    live, and anchor jumps land and stay.
- **G8. No flash of unstyled content.** Hold every newly non-blocking stylesheet for 12 s. A screenshot taken while they
  are missing must match one taken after they arrive.
- **G9. Placeholders.** Everything lazy shows a poster, a skeleton at the real height, or a reserved box. Never a gap.
- **G10. Other categories.** Local Lighthouse `--no-perf` per page: no new failing A11y, BP, SEO or Agentic audit.
- **G11. Data use.** Bytes over one full scroll are no higher than live (hidden tabs, sheets and videos).
- **G12. Popup timers** (`popuptimer.js`). With no input, popups behave as approved. After an input at t, they open at
  the configured delay after t.

## 9. Agent swarm (bounded)

**Roles:**
- **Lead:** owns NOTES.md, `layout/theme.liquid` conflicts, the third-party loader, live sync and the final report.
  Decides; does not bulk-edit.
- **Workers, by area, with file ownership:**
  - W1 global: layout, header, footer, announcement, global CSS, popups
  - W2 home sections
  - W3 PDP templates and snippets
  - W4 collections, search, content and blog
- **One verifier (V):** never edits theme files. Runs the gates and PSI, and writes FINDINGS.md, RESULTS.md and SCOREBOARD.md.

**Working rules:**
- **Claims:** append `<file> | <agent> | <time>` to CLAIMS.md before editing. Never edit a file someone else claimed;
  write to REQUESTS.md instead (`from → to, what, why`).
- **Change log:** every push gets an id (e.g. `W2-3`) in CHANGES.md with file, what, why, measured and rollback.
- **Lock:** one page-loading tool at a time machine-wide (`withlock.py`); at most 4 PSI tabs.
- **Brief each agent** with: the NOTES.md path, its files, its finish line, the hard rules, the tools, and what
  "measured" means (2-3 PSI runs, or a named local probe).
- **Finish line per agent:** its listed audits pass or are proven third-party, and V has verified them. Cap the number
  of pushes. On a usage limit, write a "STOPPED, resume here" section in NOTES.md.

In the reference project, one fix round plus one round of verifier-driven fixes was the useful span. Runs past that
produced noise, not points.

## 10. Reporting (to the owner and the client)

1. **Scores table per page** with current numbers only:

   | page | Perf (run 1 / run 2) | A11y | BP | SEO* | Agentic | FCP | LCP | TBT | CLS | SI | LCP element |
   |---|---|---|---|---|---|---|---|---|---|---|---|

   Mark share-host SEO with `*` (robots). Keep the baseline to one column at most: the owner wants solutions, not comparisons.
2. **What is third-party and who must fix it:**

   | item | cost (main-thread ms, KB or audit) | owner (marketing/GTM, app vendor, checkout provider) | concrete ask |
   |---|---|---|---|

   Typical asks:
   - Slim the GTM container: drop click and visibility triggers that cannot fire in the Customer Events sandbox,
     paused tags and duplicate pixels.
   - Fire ad tags later.
   - The checkout provider: lazy checkout preload and a single SDK.
   - Marketing SDK: an async loader.
   - Web push: no permission prompt on load.
3. **Data trade-offs for marketing,** in plain words: what stops being counted, for whom, and how to check it (GA4, Ads
   and Meta event counts for 2-3 days before and after).
4. **LAB-ONLY / not verified:** for example real iPhones and Safari, the inside of checkout, and pages not captured.
5. **Field data note:** CrUX covers live only. Check it about 4 weeks after publish.

## 11. Live push protocol

1. Get **explicit owner OK for this push** and quote it in CHANGES.md. OK for an earlier push does not carry over.
2. **Pull live fully, right before.** Diff it against `live/` (the copy's base) to list owner edits made since the copy
   (for example, a hero `autoplay_speed` 8 → 9). Sync them into the copy (log them as `L-n`) and re-verify the affected pages.
3. **Diff live against the copy.** Only files logged in CHANGES.md may differ.
4. **Publish** the copy (it now contains live's edits), or write the logged files to live with the theme==orig guard.
   Keep the old live theme unpublished as the rollback. Do not delete it.
5. **After publishing:**
   - PSI on www
   - JSON-LD on www
   - a journeys smoke test (cart → checkout UI, search)
   - GA4 realtime: page_view and add_to_cart arriving
   - a rollback note in NOTES.md
   - a field-data check-in 4 weeks later
