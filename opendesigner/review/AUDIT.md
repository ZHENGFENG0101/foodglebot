# Audit: add.html and pos.html (before the redesign)

Date: 2026-12-07. Sources: the code (`add.html` from GitHub main a387e7a, local `pos.html`), `engine.py audit-page` (25 inconsistencies, 0 token uses against 245 raw values, see `opendesigner/audit.html`), contrast measured with `engine.py contrast`, and screenshots at 390 and 1180 px with stubbed Telegram, Apps Script and webhook (`scratchpad/pw/before/`).

**Verdict:** the two pages look like two different products. add.html uses Telegram blue and a plain list; pos.html is warm with an orange accent and tiles. Both have contrast failures on their main colours, and add.html has keyboard and zoom problems that pos.html already solved.

Ranked by what each fix gives for the work it takes.

| # | Where | Before: what is wrong | After: the fix | Why (source) |
|---|---|---|---|---|
| 1 | Both pages, whole look (seen) | Two brands. add.html: Telegram blue `#2481cc`, system grey cards, emoji title, list rows. pos.html: warm cream, orange `#d9480f`, tiles with category bars. Different names for the same steps: "Done → Review & save → Save" vs "View sale → Complete sale" | One token set, one accent, the same basket line, buttons, status banner and success screen on both pages | Things that look the same behave the same (STD-visual-details-36) |
| 2 | pos.html `--accent:#d9480f` with white text on `.btn`, `#pay`, `.badge` (measured 4.29:1) | White on the orange is below 4.5:1. Only the 19 px bold "Complete sale" counts as large text; "View sale" (16 px) and the ×1 badges (13 px) fail | Darken the accent so white text passes 4.5:1 (e.g. `#c2410c` = 5.17:1) | WCAG 2.2 SC 1.4.3 |
| 3 | add.html: `#2481cc` + white (4.12:1), `.inb` white on `#1e9e55` (3.45:1), hint `#707579` on card `#f1f3f5` (4.18:1) | The Done button, the in-basket pills and the search placeholder are all below 4.5:1 | Use system colours that pass; only take Telegram's theme for the page background and text when they pass | WCAG 2.2 SC 1.4.3 |
| 4 | pos.html `.mode` badge, `#d9480f` on `#fff1e6` at 12 px (3.88:1) | "STOCK OUT · MOCK" label fails contrast | Darker text on the tint | WCAG 2.2 SC 1.4.3 |
| 5 | add.html `li` rows are `<li onclick>` (code, line 216) | Items cannot be reached or opened with a keyboard or switch access; screen readers don't announce them as buttons | Each row is a `<button>` | WCAG 2.2 SC 2.1.1, 4.1.2 |
| 6 | add.html viewport `maximum-scale=1, user-scalable=no` (line 5) | Pinch-zoom is blocked | Remove both | WCAG 2.2 SC 1.4.4 |
| 7 | add.html: no `:focus-visible` style; search `outline:none` (line 30) | No visible focus anywhere | 2 px focus ring at 2 px offset, 3:1 | WCAG 2.2 SC 2.4.7, 1.4.11 |
| 8 | add.html `.xb` close buttons 32 px and 30 px; `.chip` about 33 px tall; `#clr` about 34 px (code) | Below the 44 px touch target the brief asks for | 44 px minimum hit area | STD-mobile-touch-09; brief |
| 9 | pos.html `.scanrow input` border `#e8e2d9` on `#f6f3ee`/white (1.28:1) | The scan field's edge is nearly invisible until focused | Input border at 3:1 | WCAG 2.2 SC 1.4.11 |
| 10 | pos.html focus ring `rgba(217,72,15,.45)` (code line 18) | A 45 % orange ring on cream blends to about `#e9a68a`: 1.84:1 against `#f6f3ee` (measured) | Solid ring colour | WCAG 2.2 SC 1.4.11 |
| 11 | add.html `#toast` (line 75) has no `role=status`; it sits over the list at `bottom:90px` (seen at 390 px: covers two rows and wraps to 5 lines for long names) | Screen readers don't hear "Added …"; the toast hides items | Toast is a live region, one line, name truncated, placed above the bottom bar | WCAG 2.2 SC 4.1.3 |
| 12 | add.html `.sheet` hidden with `translateY(105%)` but keeps its `box-shadow` (seen: grey band at the bottom of every add.html screen) | A dirty shadow at the bottom edge | Hide the sheet with `visibility:hidden` when closed | seen |
| 13 | add.html skeleton `animation: sh 1.2s infinite`; sheets `transition .22s` | No `prefers-reduced-motion` rule at all (pos.html has one) | Same reduced-motion rule as pos.html | WCAG 2.2 SC 2.3.3; brief |
| 14 | pos.html `say(...,"err")` for "Several items match" (line 389) | An ambiguity is shown as an error (red, shake); there is no warning style | Three banner kinds: success, warning, error | STD-visual-details-49 |
| 15 | pos.html after an unknown scan the code stays in the input, so the grid filters to "No items match" (seen at 390 and 1180 px) | One failed scan blanks the whole catalogue | Clear the input after a failed scan; keep the code only in the banner | seen |
| 16 | pos.html `.line` grid `1fr auto auto` at 400 px panel (seen at 1180 px) | Long names wrap to 7 lines beside the stepper | Name on its own row, stepper under it | seen; brief (long names) |
| 17 | pos.html phone: scan placeholder "Scan, or search name / SKU" cut to "Scan, or search name" at 390 px (seen) | Hint cut off | Shorter placeholder; camera button as icon + label that fits | seen |
| 18 | Sizes: pos.html uses 12, 12.5, 13, 14, 15, 16, 17, 18, 19, 21, 24, 28 px; add.html 13, 14, 15, 16, 17, 18, 19, 20, 22, 26, 30 px (code) | 12 and 11 sizes, several within 10 % of each other | About 7 sizes from one scale | preflight 7 |
| 19 | Radii: pos.html 9, 10, 12, 14, 16, 999 px; add.html 3, 10, 11, 12, 14, 20, 999 px (audit-page) | Many corner sizes with no rule | 3 steps: control, card, pill | DC-L04-01 |
| 20 | Spacing: 10, 14, 17, 34 px and others off a 4 px grid (audit-page A-space-*) | Spacing has no scale | 4 px scale | preflight 12 |
| 21 | pos.html chips `role="tab"` without `aria-selected` or tab panels (line 284) | Screen readers announce tabs that don't behave like tabs | Toggle buttons with `aria-pressed` | WCAG 2.2 SC 4.1.2 |
| 22 | pos.html `confirm("Clear this sale?")` (line 469) | Native browser dialog that doesn't match the page and can't be styled | In-page confirm sheet, or Undo | seen; my own idea |
| 23 | Theme: add.html follows Telegram's dark theme through `--tg-theme-*`; pos.html is always light (code) | In Telegram dark mode the two pages differ even more | Decide per direction; the system defines both a light and a dark set | STD-visual-details-24 |

Not checked here: the camera path (BarcodeDetector / html5-qrcode), real Telegram clients, screen-reader output by ear.
