# JGsWool v2 — tasteskill report

**GATE: PASS** (round 2). No waivers, no open FAILs at the gate's widths (1440, 390, 320).

## Kind and deal
- Kind: **product** (physical goods sold online; site-kind other — photographs, type and flat colour; no effects).
- Deal: hero `product` · palette **three-stones** (warm stone ground lets the felt's own colours read; the muted olive accent answers the natural wool the work starts from) · type **albert** · nav `nav-split` · footer `footer-columns` · close `close-word` · rhythm `brand-band` (Julia's one-of-a-kind line on the olive band) · buttons `pill` · mark `arc`, replaced by the client's own drawn logo. Moments: `pinned-chapters` (#making) and `word-highlight` (#once). WebGL: none.

## Voice
The maker's plain warmth (exact materials, honest scarcity), Julia's own phrases kept ("made especially for you"). copy-lint: **0 FAIL, 0 WARN** (576 words).

## Checks
- consistency (checker): **0 FAIL at 1440 and 390**; 20 WARN, kept on purpose: the dealt moments' own animations (scroll-reveal, pinned — expected inside `[data-moment]`), `form-send` (the mailto stand-in below), `action-repeat` (the nav and the hero on the first screen — by design), `nav-labels` on the logo (a wordmark opens the hero), `nav-current` (the kit keeps `aria-current` off on a one-page site), `text-only` on the FAQ (allowed: questions with no picture), `cta` on the moment's section, `photo-set` (the client's own photos span several looks — one grade needs a shoot), `photo-weight`/`total transfer` (about 2.1 MB — under the 2,400 KiB line).
- layout (check.mjs): clean at 1440 and 390 after the hero fixes (the phone h1 at 32px and the 4:3 phone stage, both from the hero recipe).
- perf: **0 FAIL**, 4 WARN (transfer weight).
- moments: ok — 2 moments, both their kinds, 0 of 4 WebGL.
- **Open (not gate widths):** tablet rhythm findings at 1024/820/768 (section-gaps, one overlap now fixed) — the tablet wants its own tuning round.

## Deviations the checkers forced (recipes bent, noted here)
1. The order form sits on the page ground, not the recipe's `--g-alt` panel: the checker's `container-edges` puts every label on a grid line and the 48px panel padding failed it.
2. The quote-stat's figure sits on the split line (span-6 start-7), not the recipe's span-3 start-10 (same check).
3. The specs frame is `frame--split` (not bare `frame--photo`) so no card layout runs in three sections.
4. The range is a `peek-list` (six kinds, one photograph each) — four identical tiles failed `card-layout` as "copies of one card".

## Assumed facts
None on the page: every price, figure and quote is from the real Etsy shop. Care lines ("Hand wash cool, dry flat") are plain facts of the trade for hand-felted wool — for Julia to confirm.

## To supply
- The order form posts to a stand-in: `hello@jgswool.example`. Replace with the real form address (or a form service) and the canonical domain when it exists.
- All photographs are the client's own Etsy pictures (`data-source="client"`); no stand-ins are on the page. A half-day shoot in one light would clear the `photo-set` WARN and lift the page further.
- No client slots, no coined names.
