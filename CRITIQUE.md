# CRITIQUE — Nadeef

Bar: `C:\Users\Mohmed\.config\opencode\skills\build-site\references\brand-critique.md`.
Protocol: capture 390 / 768 / 1440, measure, list FAILs with numbers, fix, re-capture.
A round only passes with zero FAILs. Every number below was measured in the live page.

## Round 1 — first build (the one Hassan rejected the class of)

| # | FAIL | measured | fix |
|---|---|---|---|
| 1 | Receipt slip far too narrow | 228px wide (needed 410) — `margin-inline-start:auto` on a grid item turns it into fit-content | `width:100%` + `justify-self:end` → **420px** |
| 2 | One flat surface end to end | every section on `#F2EADA` | paper bands: header, how, areas, faq → 3 surfaces used with a reason |
| 3 | Accent doing too many jobs | 6 accent roles on the first screen (logo, dot, CTA, slip total, link, hover) vs the rule of 3 | logo mark → ink; accent left on CTA, slip total, eyebrow dot |
| 4 | Tap targets under 44px at 390 | header CTA **39px**, nav links **36px**, text link **26px** | `min-height:44px` on all three → measured 44/44/44 |
| 5 | Orphan in the areas list | "فيصل ·" alone on line 2, trailing separator | list + CSS separators, then `white-space:nowrap` per area |
| 6 | Dead space in the big quote | ~100px of empty card under 3 lines (`justify-content:space-between`) | quote grid: full-width quote on top, two below, `cite` flows under the text |
| 7 | FAQ marker detached from its question | marker sat at the opposite edge (`justify-content:space-between`) | marker first in flow, 19px box, 2px strokes |
| 8 | Price panel's fringe invisible | `#E8DBC4` teeth on `#F2EADA` page = no contrast | teeth dropped there, panel gets a border + stitched note; teeth stay on the slip and the CTA band where they read |
| 9 | Headline ran the full container at 768 | one line, 720px wide, no measure control | `max-width:34rem` → **2 lines at 544px** |
| 10 | Header floated | nav pushed to mid-page, CTA marooned | nav next to the brand, CTA takes the far edge |
| 11 | Step icons too small | 26px in a 52px box | 30px in a 56px box, paper fill so the thread reads |
| 12 | Anchors landed under the sticky header | — | `scroll-margin-top:104px` |

## Round 2 — after the fixes

Verified: slip 420×416 with the brand row, surfaces alternate, contrast ink/wool **15.4:1**,
ink-soft/wool **8.4:1**, cream/madder **6.2:1**, no horizontal scroll (`scrollWidth` 390 = viewport 390).

New FAILs:

| # | FAIL | measured | fix |
|---|---|---|---|
| 1 | Big quote still held two rows | card 2 rows tall, ~120px empty under the text | spans the full width as one row, two quotes below |
| 2 | Area separators broke the layout | `·` marks floating in the flex gaps, worst at 390 | back to inline text flow, separators in the type rhythm |
| 3 | FAQ marker too faint | 15px box, 9px/1px strokes | 19px box, 11px/2px strokes |
| 4 | Close band half empty | copy right, CTA left, ~400px of nothing between | two columns: copy / action + phone, vertically centred |
| 5 | Nav still floating | ~500px gap between brand and nav | nav follows the brand, CTA takes `margin-inline-start:auto` |

## Round 3 — after the fixes

Verified: quote grid (full-width quote + 2), close band 2 columns with the phone number, FAQ
markers beside the question, nav tight to the brand, 768 headline 2 lines / 544px, areas inline.

One FAIL left:

| # | FAIL | fix |
|---|---|---|
| 1 | "الشيخ زايد" split across two lines in the areas list | `white-space:nowrap` on each area |

## Final — zero FAILs

| Section of the checklist | Result |
|---|---|
| Type | 2 families (Reem Kufi display / IBM Plex Sans Arabic text), one scale, body 17px @ 1.7, lead 18px @ 1.9, h1 clamp(2.3–4.1rem) |
| Colour | one accent `#A8342A`; 3 roles; ink 15.4:1, soft 8.4:1, cream on madder 6.2:1; no gradient, no glow |
| Space | 4–96 scale, section padding clamp(3–5.25rem), one container 1120 / gutter clamp(18–40) |
| Composition | one signature object (the receipt slip), no two sections share a skeleton, no 3-card row, teeth on 2 surfaces only |
| Voice | Egyptian Arabic, no lorem, no emoji, concrete prices and times, placeholders marked in the footer |
| Mobile | 390: `scrollWidth` = 390, body 17px, all targets ≥44px except the brand link and the inline footer link |
| A11y | lang/dir, one h1, skip link, icon-only controls labelled, details/summary operable |
| Craft | 1px hairlines, tabular figures for prices, dotted leaders, no doubled borders |

## Known gaps (not claimed as done)

- No OG image: the page carries `og:title` / `og:description` only. A real PNG preview needs an image asset.
- Hover / active / focus states are defined in CSS and were not captured in a screenshot; the visual proof covers resting state at three widths.
- The reviews are placeholder testimonials and say so in the footer ("صفحة نموذجية").
