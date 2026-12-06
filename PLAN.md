# JGsWool v2 — page plan (tasteskill)

## Line 1 — kind
**product** (physical products sold online: one-of-a-kind hand-felted wool and silk wearables; JGsWool, Julia Garina, Glendale, Arizona; on Etsy since 2014). `<html data-type="product">`, `site-kind: other`. Nothing happens at a door, so it is a product, not a place.

## Line 2 — the deal
hero `product` (the product photograph edge to edge down to the fold) · palette **three-stones** (a warm stone ground lets the felt's own colours read; the muted olive accent answers the natural wool the work starts from) · type **albert** (Albert Sans, one quiet sans in two weights — the calm a garment gallery needs) · nav `nav-split` · footer `footer-columns` · close `close-word` · rhythm `brand-band` (one section on the brand ground, second half) · buttons `pill` · mark `arc` — replaced by the client's own logo (the drawn dress form), the deal noted and not drawn. Moments: `pinned-chapters` (how a piece is made, three steps) and `word-highlight` (Julia's one-of-a-kind statement on the brand band). Radius soft. No effect, no ground class (kind other).

## Voice card
Voice: the maker's own plain warmth (register 5 exact materials + 10 honest scarcity), Julia's own phrases kept. Pairs: exact over pretty; the piece is the subject; "I" only where Julia speaks. Sentences mostly 8–16 words. Humour: none on prices or the FAQ. House words: piece, felted, merino, silk, one of a kind. Never: "luxury", virtue words, exclamation marks, invented facts.

## Sections (as built; changes from the first draft are the checker's own fixes)
1. **hero** (`product`) — the seamless dress at the waterfall, edge to edge to the fold. h1 names the category and the state; lead carries the hard fact (448 pieces sold since 2014); button "Order a piece" + link "See the pieces". 1 screen.
2. **product-statement** (`#about`) — what JGsWool is in one h2, then one wide photograph. 1 screen.
3. **range** (`#pieces`) — built as `peek-list` (the checker rejects four identical tiles as "copies of one card"): six kinds as rows with from-prices, each row its own photograph that changes on hover; the row ids serve the nav menu. 1 screen (2 on a phone).
4. **split-text-left** (`#craft`) — the material and what it does (three real facts from Julia's announcement), photograph of the felt, and Nadia's real review merged as quote-stat with the 5.0 figure (the checker's edge rules moved the stat to the split line). 1 screen.
5. **pinned-chapters** (`#making`, moment 1) — how a piece is made, three steps beside one frame that changes per step. 2 screens live.
6. **specs** (`#specs`) — Wool materials and care as `rows--spec` beside a photograph (frame--split, so no card layout repeats three times). 1 screen.
7. **statement** (`#once`, moment 2, `word-highlight`) on `.ground-brand` — Julia's own line: "Every piece is one of a kind, and it is made especially for you." 1 screen.
8. **photo-pair** (`#wear`) — two pieces worn outside, 4:3, one line above saying what they show. 1 screen.
9. **faq** (`#faq`) — five buyer questions, answers open and short (the phone rhythm). 1 screen.
10. **order** (`#order`) — text and the form on the left, the photograph on the right (the checker wants a visual on both container lines); the form posts to a `mailto:` stand-in. 1 screen.
11. **footer.closing** — close-word (h2 + "Order a piece" + JGsWool set across) + footer-columns (nav words, legal row). 1 screen.

## Fact allocation (each fact once)
- 448 pieces sold since 2014 → hero lead
- Thirty-one pieces now → the range's line (#pieces)
- one of a kind, made once → the statement (#once)
- 5.0 from 28 reviews on Etsy → the proof stat (#craft); Nadia's real quote beside it
- Free shipping within the US → the close line (its one rightful place)
- Warmth / moisture 35% / 20,000 bends → the material facts (#craft), from Julia's own shop announcement

## Assumed
None on the page: every price, figure and quote comes from the real Etsy shop. The reply line is omitted (the brief gives no response time). The contact address is the stand-in `hello@jgswool.example` inside the forms' mailto (never printed), listed in the report for the client to replace. Privacy/Terms are left out (no company details in the brief).

## Photo plan (all the client's own, from their Etsy shop; data-source="client")
hero 1 · statement 1 · line-up 4 · craft 1 · making 3 · specs 1 · pair 2 · order 1 = 14 frames, each used once. The logo (drawn dress form) is the client's own illustration, still, in the nav and the footer.
