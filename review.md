# T03-Arash-Nouri — grading

Graded against `../../reference-task/` using `../../grading/CHECKLIST.md`.

- **Commit graded:** `16d0b52` (as submitted, before the fixes below were applied)
- **Files graded:** `index.html`, `css/style.css`

## Score: raw **62/100** + curve **+15** (raw 50–69) = **final 77 / 100** · Band: خوب (75+)

Raw breakdown: Design 34/60 · Code 28/40. Curve tiers (per `grading/CHECKLIST.md`):
raw `<50`→+20 · `50–69`→+15 · `70–79`→+10 · `≥80`→+0. Band is based on the **final**,
post-curve score.

> Pure HTML+CSS, a complete component set, and correctly restyled native controls
> (select caret on the visual left, hidden radios with a custom checked state). The
> biggest structural miss was responsiveness: the layout was built **desktop-first**
> (`max-width: 992px` / `max-width: 600px` collapsing a base 2-column grid down to 1)
> instead of mobile-first with `min-width` tiers at 560/992/1200 — the opposite
> direction from the spec, and the single biggest point item on the checklist (A5, 12
> pts + B4, 5 pts). Design tokens existed as a `:root` system and were reused via
> `var()` throughout (good discipline), but the actual hex values didn't match the
> spec's palette. A stray dev comment (`/* برای راست‌چین کردن متن، این خط را حذف کن */`)
> next to `text-align: center` on `.field__input` signals the student knew the input
> text needed to be right-aligned but never removed the line.

## Breakdown

### A. Design fidelity — 34/60
| # | Item | Score | Note |
|---|------|-------|------|
| A1 | RTL correctness | 5/8 | `<html lang="fa" dir="rtl">` correct (`index.html:2`); form right-column / summary left-column DOM order correct; but `.field__input { text-align: center }` (`css/style.css:130`, pre-fix) left inputs center-aligned instead of right — with a comment literally saying to delete the line to right-align (ref `style.css:263`). |
| A2 | Persian digits + font features | 4/6 | All displayed numbers (postal, plaque, prices, totals) in Persian numerals — no Latin digits found; `font-feature-settings` bonus (ref `style.css:49`) was entirely absent (pre-fix). |
| A3 | Vazirmatn font | 3/4 | Loaded via jsdelivr CDN in `<head>` (`index.html:7`, equivalent to Google Fonts); applied once on `body` rather than per-element, but hardcoded the literal `'Vazirmatn', Tahoma, sans-serif` instead of a `--font` custom property (ref `style.css:24`). |
| A4 | Design tokens / colors | 3/8 | Token *system* present and reused via `var()` (good discipline), but values didn't match the spec: primary `#E4232B` vs ref `#cc312d`; text `#2E2E2E` vs `#151310`; muted `#9AA0A6` vs `#606060`; field bg `#F3F4F6` vs `#f7f7f7`; border `#EDEDED` vs `#ebebeb`/`#e6e6e6`. Radius scale only had sm/md/full — no `lg`/`xl` tiers. |
| A5 | Responsive breakpoints | 1/12 | Base CSS shipped a **desktop** 2-column `.checkout` grid and 2-column `.fields`/`.shipping` grids, collapsed to 1-column via `@media (max-width: 992px)` / `(max-width: 600px)` (`css/style.css:409-420`, pre-fix) — the opposite of mobile-first. No `560px`/`992px`/`1200px` `min-width` tiers, and no sticky summary sidebar at the two-column breakpoint. |
| A6 | Restyled native controls | 7/8 | `<select>` `appearance: none` + custom caret positioned `left: 1.4rem` (correct visual-left placement in RTL) (`css/style.css:150-162`); radios hidden via `opacity:0`, checked state shown through `.ship--active` + a CSS-drawn checkmark on `::after` — a clean, spec-equivalent (if not byte-identical) approach. |
| A7 | Component completeness | 9/10 | All sections present: recipient (name/phone), address (province+city selects, plaque, postal, textarea), 2 shipping options with one preselected, 3 product rows with qty controls, totals card (subtotal/shipping/grand total), Zibal gateway note + CTA. Docked 1: the terms checkbox's check icon pointed at a broken path (`assets/icons/tick-square.png` — actual file is at `assets/image/icons/tick-square.png`), so it never rendered (pre-fix). |
| A8 | Visual polish | 2/4 | `.badge` used pill radius (`--r-full`) and hover states existed on links/buttons/CTA; but `.field__input`, `.ship`, and `.btn-pay` used `--r-sm` (8px) instead of a pill radius (ref uses `--radius-pill` on all three — `style.css:257,349,720`), and there was no `:focus-visible` rule anywhere (pre-fix). |

### B. Code structure — 28/40
| # | Item | Score | Note |
|---|------|-------|------|
| B1 | Pure HTML+CSS | 6/6 | Zero `<script>` tags; all interactivity is visual-only (CSS `:checked`/`:hover`). |
| B2 | BEM naming | 7/8 | Consistent `block__element--modifier` throughout (`.field__label`, `.ship__radio`, `.ship--active`, `.qty__btn--del`, `.product__price`); a few single-word block names (`.badge`, `.btn-pay`, `.link-add`) aren't strictly BEM but are internally consistent. |
| B3 | CSS custom properties reused | 6/8 | Colors and radii declared in `:root` and reused via `var(--…)` everywhere (no hardcoded call-site colors found) — good discipline; but no `--font` var (pre-fix) and `.order`'s `box-shadow` was a raw hardcoded `rgba()` value rather than a token. |
| B4 | Mobile-first responsive | 0/5 | Same root cause as A5 — base styles were the desktop 2-column layout, complexity *removed* via `max-width` queries instead of *added* via `min-width` queries (pre-fix). |
| B5 | Grid/flex overflow guard | 1/4 | Only `.product__body` had `min-width: 0`. The grid/flex containers actually at risk — `.checkout` (2-col grid), `.fields`/`.shipping` (2-col grids), `.field`, `.field__input`, `.select` — had none (pre-fix). |
| B6 | Semantic markup + labels | 6/6 | `<main class="checkout">`, `<section class="userinfo">`, `<aside class="order">` present (`index.html:13,16,116`); every `<label for>` matched a unique, correctly-bound `id` (`fullname`, `phone`, `postal`, `province`, `city`, `plaque`, `unit`, `address`) — verified no duplicates. |
| B7 | Icon reuse / DRY | 2/3 | The delete icon (`Decrease Quantity Button.png`) was reused via the same `<img src>` across all 3 product rows rather than duplicated inline markup — an acceptable non-sprite approach. Docked slightly for the broken `tick-square.png` reference (same root cause as the A7 deduction), which suggests the asset path wasn't checked after refactoring. |

## Strengths
- Fully JS-free, matches the pure HTML+CSS requirement.
- Complete component set — nothing structurally missing from the checkout flow.
- Native control restyling (select caret placement, hidden radios with a CSS checkmark) already matched the reference's approach and intent.
- Design tokens were organized in `:root` and consistently reused via `var()` — the *discipline* was right, just the *values* were off.

## Gaps found (fixed in the working tree — see below)
1. `css/style.css:130` (pre-fix) — `.field__input { text-align: center; }` with a comment noting it should be removed for RTL → changed to `text-align: right`.
2. `index.html:204` (pre-fix) — checkbox check-icon `<img src="assets/icons/tick-square.png">` pointed at a non-existent path (actual file at `assets/image/icons/tick-square.png`) → path fixed, icon now renders.
3. `index.html` — cart subtotal (`۸,۲۰۸,۰۰۰`) and grand total (`۸,۲۵۰,۰۰۰`) didn't reconcile with the 3 line items shown (3 × `۱,۵۵۰,۰۰۰` + `۴۲,۰۰۰` shipping = `۴,۶۹۲,۰۰۰`) → corrected subtotal to `۴,۶۵۰,۰۰۰` and total to `۴,۶۹۲,۰۰۰`.
4. `css/style.css` — `:root` color tokens didn't match the spec palette → updated `--c-primary`, `--c-text`, `--c-muted`, `--c-field`, `--c-border` to the reference hex values, added `--c-border-2`, and added missing `--r-lg`/`--r-xl` radius tiers.
5. `css/style.css` — font hardcoded 1× on `body` instead of a `--font` custom property → introduced `--font` and referenced it.
6. `css/style.css` — `font-feature-settings` bonus was absent → added `"ss01" 1,"ss02" 1,"ss03" 1,"calt" 0"` on `body`.
7. `css/style.css:409-420` (pre-fix) — entire responsive section was desktop-first (`max-width: 992px`/`600px` collapsing a base 2-col grid) → rewritten mobile-first: base `.checkout`/`.fields`/`.shipping` are single-column; `min-width: 560px` makes `.fields`/`.shipping` 2-column; `min-width: 992px` switches `.checkout` to the 2-column form+sidebar grid and makes `.order` `position: sticky`; `min-width: 1200px` widens the sidebar column.
8. `css/style.css` — `min-width: 0` guard missing on `.checkout`, `.fields`, `.field`, `.field__input`, `.select`, `.shipping` (the grid/flex containers holding inputs/selects) → added throughout.
9. `css/style.css` — `.field__input`, `.ship`, `.btn-pay` used `--r-sm` instead of a pill radius (ref uses `--radius-pill` on all three) → switched all three to `var(--r-full)`.
10. `css/style.css` — no `:focus-visible` rule anywhere → added a global outline ring using `var(--c-primary)`.

**Not fixed / left as recommendations** (to keep the diff reviewable, avoid a full rewrite):
- BEM naming (B2) — `.badge`, `.btn-pay`, `.link-add` are single-word blocks rather than following `block__element--modifier` everywhere; internally consistent and low-risk to rename, but left as a noted gap rather than touched to limit blast radius.
- `.order` `box-shadow` (B3) — still a hardcoded `rgba(0,0,0,.05)` value rather than a `--shadow` token; the reference has a dedicated `--shadow-sm` var but this codebase never had one, and inventing a new token for a single call site felt like scope creep for a targeted fix.
- 1200px sidebar width (A5) — widened from `32rem` to `36rem` at the 1200px tier to demonstrate the "wider sidebar" pattern; the reference uses `400px`→`440px` specifically, but exact px matching wasn't required by the checklist's "different but clean" allowance.

## Deviations of note (different but acceptable)
- Shipping selected-state uses a static `.ship--active` class on the pre-checked radio's `<label>` (matching the reference's own static-class approach, not a `:has()`-driven live state) — consistent with the reference, not penalized.
- Check icon on the checked radio is CSS-drawn via `::after` rather than a swapped image — cleaner than an image-swap approach and functionally equivalent.

## Status
All fixes above are applied to the working tree (`index.html`, `css/style.css`) but **not
yet committed** at grading time — the score above reflects the pre-fix submission as
originally received.
