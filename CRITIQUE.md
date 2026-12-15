# CRITIQUE — Nadeef

Bar: `C:\Users\Mohmed\.config\opencode\skills\build-site\references\brand-critique.md`.
Protocol: capture 390 / 768 / 1440, measure, list FAILs with numbers, fix, re-capture.
A round only passes with zero FAILs. Every number below was measured in the page itself
(rects, computed styles, contrast ratios), not estimated.

## Round 1 — first build (the one Hassan rejected the class of)

| # | FAIL | measured | fix |
|---|---|---|---|
| 1 | Receipt slip far too narrow | 228px wide (needed 410) — `margin-inline-start:auto` on a grid item turns it into fit-content | `width:100%` + `justify-self:end` → **420px** |
| 2 | One flat surface end to end | every section on `#F2EADA` | paper bands: header, how, areas, faq → 3 surfaces used with a reason |
| 3 | Accent doing too many jobs | 6 accent roles on the first screen (logo, dot, CTA, slip total, link, hover) vs the rule of 3 | logo mark → ink; accent left on CTA, slip total, eyebrow |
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

## Round 4 — zero FAILs (the state reported as "done")

Verified at 390 / 768 / 1440: slip 420px, contrast 15.4 / 8.4 / 6.2, `scrollWidth` 390 = 390,
areas list one line, quote grid, close band 2 columns, only two sub-44px targets (brand link
23px, footer inline link 23px).

## Round 5 — Hassan's review of round 4

Seven FAILs, each one real. Measured before → after:

| # | FAIL (his words) | measured before | fix | measured after |
|---|---|---|---|---|
| 1 | logo mark + eyebrow "diamond" are generic glyphs | mark = a CSS square with a rotated square inside (19px), eyebrow = a 6px rotated square, favicon the same shape. Not Unicode text, but it reads as a stock geometric glyph | mark redrawn as **SVG**: a receipt with a zigzag bottom edge and one inner rule, `stroke-width:1.5` (same weight as the slip's rules); used in the header, the slip's brand row, and the favicon. Eyebrow dot deleted — the badge now carries a **3px madder bar on its start edge** | `svg.mark__ico` + `svg.slip__ico` present; Unicode symbol characters in the page: **0** |
| 2 | areas section half empty at 1440 | one heading + one wrapped line of 12 districts in a 1040px band; the whole left half blank | districts became a **ruled two-column set** (القاهرة 6 / الجيزة 6) with a 2px ink top rule, hairline rows, counts in tabular figures; the copy column is stretched so its link sits on the table's baseline | table **531×334**, copy column **453×334**, gap 56, section height 423 (no empty quadrant) |
| 3 | big quote full width, ~600px void on the other side | quote capped at 34ch (510px) inside a 1040px card; the other ~290px empty | quote now fills its column (**734px**), and the attribution became a **receipt stub** in a 200px margin column: dotted rows القطعة / المشكلة + the name pinned to the card's bottom, separated by a hairline | quote 734px, stub 200px, gap 40, no void |
| 4 | at 390 the fixed bar sits on the receipt | bar always on, `body` padding 88px only at the page end | bar is **hidden until the hero CTA leaves the screen** (IntersectionObserver on `.hero__act .btn`), and the footer carries the bar's real height | at rest: `visibility:hidden`, translated off-screen, rect top 855 > viewport 844, `aria-hidden="true"`; footer padding = dock height 73px; at the page end nothing is under the bar (`under: []`) |
| 5 | "الخميس 5 م" is ambiguous | `الخميس 5 م` | written out | `الخميس، 5 مساءً` / `السبت، 5 مساءً` |
| 6 | the bar also shows at 768 | media query was `max-width:760px`, i.e. the breakpoint was never chosen | **decided: the bar exists only ≤767px** | at 768 `display:none` (measured), no footer padding, no dock |
| 7 | ~200px of nothing between the hero and the next heading | every section carried `padding-block: clamp(3rem,6vw,5.25rem)` on **both** sides, so two sections stacked 84+84 = 168px plus line box ≈ 200px | one half-padding token `--sec: clamp(1.75rem,3.4vw,2.75rem)`; the gap between sections is the sum of two halves | gaps at 1440: **89 / 89 / 90 / 89 / 89**; at 390: **57 / 57 / 58 / 57 / 57** |

Three more the round caught on its own:

| # | FAIL | measured | fix |
|---|---|---|---|
| 8 | letter-spacing on Arabic (the checklist forbids it) | 6 rules carried `.01–.05em` on Arabic text (h1/h2, eyebrow, slip kind/foot, panel head, group h3) | all removed; audit now reports **0** |
| 9 | two tap targets under 44px | brand link **23.2px**, footer WhatsApp link **23px** | `min-height:44px` on both; audit now reports **0** at all three widths |
| 10 | focus ring invisible on the CTA band and the footer | global ring was madder on madder / madder on ink | cream ring on both (`outline-color:#FFF6EA`); measured on 7 interactive elements |

### Confirmations asked for

**"Dopa" in the page: 0.** `document.documentElement.outerHTML` match count 0, and the same for
`index.html` and `styles.css` on disk. The brand is Nadeef's own: ورقة جوخ + حبر + مادر واحد.

**Interaction states, per element (measured, not claimed):**

| element | hover | active | focus-visible |
|---|---|---|---|
| brand link | name + mark → madder | opacity .7 | 2px madder, offset 3px |
| nav link | ink text + madder underline | madder text + `#86281F` underline | 2px madder, offset 3px |
| primary CTA | `#A8342A → #86281F`, lift 1px, shadow 2px→4px, stitch 42%→70% | shadow back to 1px, no lift | 2px madder, offset 3px |
| inline link (شوف الأسعار) | madder text + darker rule | madder-deep, rule 2px | 2px madder, offset 3px |
| FAQ summary | madder text, marker border madder, 7% madder fill | madder-deep text | 2px madder, offset −2px (inside the row) |
| CTA band button | cream → #fff | `#E8DBC4` fill | 2px **cream**, offset 4px |
| footer link | cream text + cream rule | cream text + madder rule | 2px **cream**, offset 3px |

## Round 5 verified — zero FAILs

| Section of the checklist | Result |
|---|---|
| Type | 2 families, one scale, body 17px @ 1.7, lead 18px @ 1.9, h1 clamp(2.3–4.1rem); letter-spacing on Arabic: 0 |
| Colour | one accent `#A8342A`, 3 roles; ink/wool **15.4:1**, soft/wool **8.4:1**, cream/madder **6.2:1**, madder on wool-deep **4.8:1**; no gradient, no glow |
| Space | one `--sec` rhythm: section gaps 89/89/90/89/89 at 1440, 57/57/58/57/57 at 390 |
| Composition | one signature object (the slip) with two echoes (stub in the quote, teeth on the CTA band); no 3-card row; the areas band is a ruled table, not a wrapped line |
| Voice | Egyptian Arabic, no lorem, no emoji, concrete prices and times, placeholders declared in the footer |
| Mobile | 390: `scrollWidth` 390 = viewport, all targets ≥44px (**0 under**), bar hidden while the hero CTA is on screen, nothing under the bar at the page end |
| A11y | lang/dir, one h1, skip link, every interactive element has hover + active + a visible focus ring, `details/summary` operable, icons `aria-hidden` with text labels |
| Craft | 1px hairlines, tabular figures for prices and counts, dotted leaders, no doubled borders, SVG marks at the same stroke weight as the rules |


## Round 6 — the five new sections (6–10) applied to the page

The checklist grew five sections (eye comfort, marketing, the idea, voice, sources/craft/imagery).
Applied to Nadeef, here is what each one caught.

| New section | Caught | State |
|---|---|---|
| 6 · Eye comfort | step copy is capped at **38ch** and the 390 lead lands at ~**41 characters per line** — both under the 52–72 band | **OPEN** — needs a measure pass, not fixed yet |
| 6 · Eye comfort | section rhythm 89 / 89 / 89 at 1440 and 57 / 57 / 57 at 390, i.e. 2.1× the paragraph gap | passes |
| 6 · Eye comfort | focal points in the 390 first viewport: headline, filled CTA, photograph = **3** | passes |
| 6 · Eye comfort | body contrast 8.4:1 (ink-soft on wool) — inside 7–12, not maxed | passes |
| 7 · Marketing | first viewport had **no proof and no image**; the fold was promise + mechanism + action only | fixed: the photo carries the object, and the 48h / no-deposit / 7-day row sits in the fold |
| 7 · Marketing | the action appeared twice (hero, close) — nothing where the price decision happens | fixed: same CTA wording added directly under the price panel |
| 7 · Marketing | "what if it goes wrong" was answered only in the promise band, after the price | passes (objection band before the price in reading order is a later refinement) |
| 8 · The idea | the page had a signature object but **no sentence** stating the concept, and no swap test on record | fixed: the sentence and the swap test are now in BRIEF.md |
| 8 · The idea | the slip appeared in one role only (the hero) | fixed: it returns as the attribution stub in the big quote — two roles, both carrying information |
| 9 · Voice | no banned-phrase audit had ever been run | passes: no "متميز / احترافي / نسعى لتقديم أفضل الخدمات"; the FAQ admits what does not come out (البقع اللي غيّرت لون الخيط) and the testimonial admits a late pickup |
| 10 · Sources | BRIEF.md had references as taste, **not as takeaways** | fixed: four references, each with what was taken from it |
| 10 · Sources | typefaces were chosen without a stated reason | fixed: both now carry a reason and a fallback |
| 10 · Imagery | **the page had no photograph at all** — drawn icons only, for a business about physical objects | fixed: two generated photographs, each with a stated job, one light direction, palette tied to the tokens |

### Round 6, second pass — what the loop caught on its own first attempt

The first round-6 capture was measured and read before it was called done. Four things failed and were fixed:

| FAIL | Measured before | Fixed to | Measured after |
|---|---|---|---|
| the delivery photo was a 16:9 band, so at 390 the wrapped rug was an unreadable beige slice | 390: **354 × 199** from a 4:5 source (45% of the frame height) | aspect 4:5 at every width — the source is already 4:5, so nothing is cropped | 390: **354 × 443**, 1440: **502 × 627** |
| the caption was one 2-line block floating beside a 565px photo: 185px of dead space above and below it | caption 74px tall in a 627px column | label + 22px statement + fine print, separated by rules, vertically centred | column block **216px** in a 627px column, no orphan line |
| the statement's last line was a single word (`استلمته.`) | 3 lines, 1 word on the last | statement shortened, `text-wrap:balance` | 2 balanced lines at 390 and 1440 |
| the fine print's last line was a single word (`بلاستيك.`) | 2 lines, 1 word on the last | full measure at ≤767px + `text-wrap:balance` | 2 balanced lines at 390 |

Recorded so it is not re-investigated: the caption was **not** clipped. `scrollHeight == clientHeight` (44 / 44) at 390 in the first capture; the edge that looked like a cut was the section boundary 28px below the text.

### Round 6, open items (not claimed as passing)

1. **Section 6's measure band is wrong as written.** 52–72 characters per line is unreachable at 390px: a 354px column at 17px carries about 41 Arabic characters. Proposed amendment: **≥768px → 52–72ch, ≤420px → 36–46ch**.
2. **The band also does not apply to card copy.** The three step cards measure 38ch at 1440; reaching 52ch would need 500px columns and would break the 3-up grid. Proposed amendment: the band governs running prose (lead, sub, quote, FAQ, captions), not grid cards.
3. **The fixed dock covers whatever is at the bottom edge**, including a section heading at 390. It is gated to ≤767px and its height is paid as footer padding, but while scrolling it will sit over content. Accepted as the cost of a persistent action; noted, not hidden.

## Known gaps (not claimed as done)

- No OG image: `og:title` / `og:description` only. The hero photograph could be cropped to one in a later pass.
- The reviews are placeholder testimonials and say so in the footer ("صفحة نموذجية"). The two photographs are generated and declared as illustrative in BRIEF.md and by that same footer line.
- The mobile bar needs 8 lines of inline JS (the page's only script). "Hidden while the hero CTA is
  on screen" cannot be done reliably in CSS alone; flagged rather than faked with a sticky hack.
- Screenshots are of the viewport at three widths; hover/active/focus are verified by computed
  style and by one captured focus state, not by a picture of every state.
