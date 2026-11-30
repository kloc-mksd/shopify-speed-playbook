# Tools to rebuild in PROJECT_FOLDER

Every tool below was used in the reference project. Rebuild each one for the new store: small scripts, one job each.
They run with Python 3 + `requests` and Node + Playwright, plus Lighthouse CLI pinned to the version PSI shows.

All page-loading tools take the machine-wide lock (`withlock.py`), so only one page load hits the store at a time.
Shopify answers bursts of automated loads with 429s, which skew numbers. Store-specific selectors are marked
**(adapt)**, mainly the cart drawer for CART_DRAWER_APP and the checkout UI for CHECKOUT_PROVIDER.

## Theme I/O (Admin GraphQL, read + guarded write)

**`shop.py`**: a `gql(query, variables)` helper.
- Reads `SHOPIFY_STORE` and `SHOPIFY_ACCESS_TOKEN` from `.env` and posts to `https://<store>/admin/api/<version>/graphql.json`.
- Retries transient connection resets, timeouts and chunked-encoding errors (backing off 2 s, 4 s, 6 s).
- Raises when the response has `errors`.

**`pull.py <theme_id> [outdir]`**: full text pull.
- Pages through `theme(id){ files(first:250, after:$cursor){ nodes{ filename checksumMd5 body{ ... on OnlineStoreThemeFileBodyText{content} } } } }`.
- Writes each file with `newline=''` to keep CRLF bytes exact.
- Lists binary files with their md5 in `_binary.txt` and the theme's name, role and updatedAt in `_meta.txt`.
- Used for `live/` at the start, before every live push, and by `themediff.py`.

**`tf.py <theme_id|main> pull|dry|go|rollback <file...>`**: the per-file edit loop.
- `pull` writes the theme's current file to `orig/<key>/` and to `new/<key>/`. It skips `new/` if a copy is already
  there, so in-progress edits survive.
- You edit only `new/`.
- `dry` prints `theme==orig` and `theme==new` for each file.
- `go` uploads `new/` files with `themeFilesUpsert`, but **only if the theme file still equals `orig/`**. Otherwise it
  stops with "theme changed since pull: re-pull and re-apply".
- `rollback` uploads `orig/`.
- After any write it reads the files back and compares them byte for byte.
- Guards and traps:
  - Refuse any write to a theme whose role is `MAIN` unless `--live-ok` is passed. Pass it only after the owner's OK.
  - Compare **bytes**, not text: reading as text turns CRLF theme files into LF, and `go` then refuses forever.
  - Large files (for example a 572 KB vendor JS) come back as `OnlineStoreThemeFileBodyUrl`; download the URL.
  - Map retired test-copy ids to the current copy (a `TEST_THEME_IDS` file whose last id is the current one), and keep
    the local dir key fixed, so edits carry over when the owner re-cuts the copy.
  - If a `FREEZE` file exists (the lead is re-cutting the copy), refuse `go` and `rollback`.

**`port.py <file...>`**: copies files from an earlier verified snapshot onto the current copy through `tf.py`
(pull, overwrite `new/`, go). Assert first that live has not changed for those files (`base/` equals `live/`).

**`withlock.py <cmd...>`**: runs a command while holding `PROJECT_FOLDER/.lh.lock`.
- The lock is created with `O_CREAT|O_EXCL`.
- Waiting means polling every 5 s.
- A lock older than 15 minutes counts as stale and is removed.

## Measuring

**PSI reader (browser tool, in the user's Chrome)**
- Open `https://pagespeed.web.dev/analysis?url=<encodeURIComponent(shareUrl + '?pb=0&v=' + N)>&form_factor=mobile`,
  wait for the report, then run this in the page:
  ```js
  const vis = [...document.querySelectorAll('.lh-gauge__percentage')].filter(e => e.offsetParent !== null).map(e => e.textContent);
  const m = [...document.querySelectorAll('.lh-metric')].filter(e => e.offsetParent !== null)
    .map(e => [e.querySelector('.lh-metric__title')?.textContent, e.querySelector('.lh-metric__value')?.textContent]);
  ({ vis, m })
  ```
- The gauges are Performance, Accessibility, Best Practices, SEO and Agentic, in order. The DOM also contains the
  hidden desktop report; ignore it.
- Use at most 4 tabs at once and a new `v=N` per run.
- Also read the "LCP breakdown" (subparts) and "Reduce JavaScript execution time / third parties" tables when diagnosing.

**`lh.py <label> <url> [--perf-only|--no-perf] [--runs N]`**: local Lighthouse, mobile.
- Runs every category, or a subset, with `--chrome-flags=--headless=new` and `--max-wait-for-load=60000`, and saves
  `runs/<label>-<n>.json`.
- Prints: scores, the five metrics, the LCP element (from `lcp-breakdown-insight`), and every failing non-performance
  audit with its weight and up to 4 example nodes or URLs.
- Runs that include performance take the lock. The local CPU is slower than PSI's, so compare test and live back to
  back, never with PSI.
- `--no-perf` is the fast check for A11y, BP, SEO and Agentic.

**`ceiling.py [runs]`**: the Phase B ceiling test.
- For home, one PDP and one collection on the share link, runs Lighthouse with `--only-categories=performance --form-factor=mobile`
  in two modes, `normal` and `theme`.
- `theme` adds `--host-resolver-rules="MAP * ~NOTFOUND, EXCLUDE <share host>, EXCLUDE cdn.shopify.com, EXCLUDE fonts.shopifycdn.com"`.
- Prints `page mode perf FCP LCP TBT SI CLS` per run.

## Shared harness config

**`verify/pages.js`**: imported by every Node probe.
- `BASE = https://STORE_DOMAIN`, `TEST` (the last id in `TEST_THEME_IDS`), `LIVEID`, and `PAGES` (name → path).
- Viewports in `VPS`:
  - mobile 412×839, `isMobile`, `hasTouch`, Pixel 7 Chrome UA
  - desktop 1366×768
- `url(side, path)`: the share host + `?pb=0` for side `share`, otherwise `BASE + path`.
- `prep(ctx, side)`: for side `test` (or `livep`), GET `BASE/?preview_theme_id=<id>&pb=0` once in the context to set the
  preview cookie. Pages are then opened at PLAIN URLs, because `?preview_theme_id` on every URL makes Shopify redirect
  and reorder the query, and some apps break.
- `expectTheme(side)`: each probe asserts `Shopify.theme.id` equals it and fails loudly on a mismatch.

## Verification probes (Node + Playwright; live vs test; one load per lock hold)

**`verify/shots.js <side> <outdir> [pages] [viewports]` + `verify/diff.py <outdir> <A> <B> [pages]`** (gate G5)
- `shots.js` takes, per page and viewport:
  - an above-the-fold shot with no interaction at load + 6 s
  - a slow scroll for lazy loading, a freeze, then full-page shots
  - a probe with key-element rects and CSS, section heights, doc height, element and image counts, loaded and broken
    images, H1/H2, title, canonical, fonts, open popups, videos with readyState, dataLayer event names, every request
    (type, bytes, status, phase) and console errors
- The freeze pauses videos at 0, sets sliders to slide 0, hides iframes, and masks timed popups, countdowns, the
  rotating announcement and video frames.
- `diff.py`:
  - counts a pixel as different when any channel differs by more than 32, and flags a shot above 0.5 % or with a height difference
  - writes an A | B | diff sheet (changed pixels red) for each flagged shot
  - prints differences in rects, sections, fields, headings, dataLayer and network (requests, KB by type, hosts gone or new, 4xx) and console errors
- Ignore live-vs-live noise of about 0.5 % in element and image counts.

**`verify/themediff.py`** (gate G1): pulls the copy into `verify/pull-test` and diffs every file against `live/`.
Prints LOGGED or UNLOGGED per file (whether CHANGES.md names it) with +/− line counts, writes unified diffs, and lists
binary checksum differences.

**`lead/journeys.js <side> <out.json> [flows]`** (gate G2), read-only, with an anonymous cart only.
- Flows:
  - buy now or checkout: ATC → drawer → checkout button → checkout UI visible, then stop
  - side cart: +, − and remove, read back from `/cart.js`
  - search: icon, type, suggestions, Enter, results count
- **(adapt)** cart drawer selectors. The reference project's drawer lived in a `shadow-dom-container` shadow root.

**`lead/fastcheckout.js <side> [4g|slow]`** (gate G4)
- ATC is the first input. When the drawer's checkout button shows, tap it, then measure: ms from ATC to button, and ms
  from tap to a visible checkout iframe or page (height > 400).
- `4g` emulates 150 ms latency, 200 KB/s down and 90 KB/s up. `slow` emulates 600 ms, 60 KB/s down and 30 KB/s up.
- Also records whether the checkout provider's script had loaded, whether the gate had released, and page errors.

**`lead/atctime.js <side> <warm 0|1>`**: ms from the ATC click until the drawer shows its checkout button.
`warm=1` makes one neutral input 10 s before. Use it to tune the release pause.

**`lead/atctrack.js <side>`** (gate G3): ATC is the first input; record tracking hits for 25 s.
- Meta: `facebook.com/tr ev=`
- GA4: `/g/collect en=`
- Bing: `bat.bing.com/action ea=`
- the marketing SDK's report calls
- Print the hits before input and after the ATC.

**`lead/gatecheck.js <side> <path>`**: held hosts before input, then after one real tap.
- Matches requests for main GTM, `/cdn/wpm/`, the marketing SDK, Clarity, Meta `/tr`, GA4 collect and page_view, Bing,
  ad pixels, `checkouts/internal/preloads`, web push and the checkout provider.
- Also reports the gate queue length, whether it released, the `fbq` / `clarity` / SDK globals, the frame count and page errors.

**`lead/scriptmap.js <side> <path>`** (Phase A inventory). An init script wraps `appendChild`, `insertBefore`, `append`
and `prepend` to record each inserted script's src and a short stack (who inserted it). After load + 15 s it prints:
- parser-inserted scripts: head or body, sync, async or defer
- script-inserted scripts with their inserter
- every frame

**`lead/popuptimer.js <side> <touchAtMs|none>`** (gate G12): when a timed popup becomes visible, with or without an input
at a given time. **(adapt)** the popup selector.

**`lead/scrollcls.js <side> <path>`** (gate G7): a buffered PerformanceObserver on `layout-shift` (skipping
`hadRecentInput`) records time, value, scrollY and each source node with its previous and current y and height.
- Scroll in 300 px wheel steps, pausing 700 ms after each.
- Print the shift count, the sum, CLS as the max session window (1 s gap, 5 s cap), and the top shifts with sources.

**Jump probe** (gate G7, part of `verify/`): stop every 600 px and check:
- whether the element at the viewport centre moves while standing still
- whether the viewport is empty
- the page height
- the fixed and sticky elements present

Then `scrollIntoView` the footer and check it stays put. Compare live and test.

**FOUC probe** (gate G8): route-block the newly non-blocking stylesheets for 12 s, take a full screenshot, release them,
and take another in the same page view. The two must match, apart from moving content such as sliders and timers.

**`cvcheck`** (before C7): apply `contain: layout style paint` to each candidate section and measure how far it and the
content below it move. List any `position:fixed/sticky` descendants. Only sections that move 0 px and contain no
fixed or sticky elements are eligible.

**`lead/ldcheck.py`** (gate G6): over plain HTTP with two cookie jars (live preview and test preview, each set by one
`?preview_theme_id` GET), fetch each page with a cache-buster. Extract every `application/ld+json` block, parse it,
and print SAME or DIFF, with the blocks only one side has.
