# Foodgle Stocktake Manager: product

## Who it is for
Staff of one small food business (a stall, café or central kitchen) with a few dozen to a few hundred stock items. One shared Google Sheet is the record. Nobody here is an "inventory person"; stock is a chore done between other jobs.

| Who | Where | What they do | What gets in their way |
|---|---|---|---|
| Kitchen / store staff | Phone, inside Telegram (add.html) | Book deliveries **in**: find each item, enter how much arrived, save | One hand full (a box, a clipboard), gloves, bad signal in the store room, long item names from suppliers |
| Counter staff / cashier | Counter tablet or laptop with a USB scanner or camera (pos.html) | Take stock **out**: scan or tap what left, pick a reason, complete | A queue, noise, looking away from the screen while scanning, needing to know at a glance that the scan worked |
| Owner / supervisor | Telegram chat | Reads the summary messages and the Sheet reports | Wrong counts caused by double scans or wrong units |

## The job
Every movement of stock gets recorded the moment it happens, in seconds, without opening the Sheet. In: delivery arrives, staff log it from their phone. Out: an item is sold, used, wasted or damaged, and the counter logs it with a reason.

## Tone
- **Calm and certain.** Every action answers right away: what happened, to which item, how many, and how to undo it.
- **Plain words, kitchen words.** "Add to delivery", "Take out of stock", "Wastage". No jargon like "SKU adjustment" on buttons (the SKU is shown as a small reference only).
- **Short.** Labels are a verb and an object. Messages name the item and the number.
- **Never blames.** "No item found for "ZZZ999". Try the name instead." not "Invalid code".

## Positioning (draft — please correct)
- **For:** small food businesses that run on Telegram and Google Sheets and can't justify a POS subscription with an inventory add-on.
- **Problem:** stock in a shared Sheet drifts because updating it is slow and nobody does it on the spot.
- **Claim:** record stock in or out in under ten seconds from the phone or counter you already have, with the Sheet updated and the team told in Telegram.
- **Proof:** *open — only you have it* (e.g. timed demo runs, the Stocktaking Report before/after, a supervisor's quote).

## What it is not
- Not a payment POS: no prices, tenders or receipts for customers. "Sale" means stock leaving.
- Not a full stocktake app: the count flow lives in the Telegram bot, not on these pages.

## Constraints that shape the design
- Static single files on GitHub Pages; no build step, framework, CDN or web fonts (system fonts only). Telegram script and the html5-qrcode fallback are the only outside scripts.
- add.html runs inside Telegram's webview, which has its own light/dark theme and header.
- 390 px phones through 1280 px tablets, no horizontal scroll, long supplier item names.
- WCAG 2.2 AA, 44 px targets, reduced motion, screen-reader announcement of every scan.
- A final-year project demo: it should read as a finished product in screenshots and live.

## Research basis (2026-12-07)
- Square Retail POS: item grid with a top layer of quick links (categories), stock count on tiles; sellers complained about names cut off on tiles. ([Square redesign](https://squareup.com/us/en/the-bottom-line/inside-square/square-pos-redesign), [visual browse](https://squareup.com/ca/en/the-bottom-line/inside-square/visual-browse), [help 7751](https://my.squareup.com/help/us/en/article/7751))
- Shopify POS: configurable smart grid; tiles react to the cart; badges only for actionable info; inventory scanner uses +/− then "Review scan" before applying. ([smart grid](https://help.shopify.com/en/manual/sell-in-person/getting-started/smart-grid), [tile](https://shopify.dev/docs/api/pos-ui-extensions/2026-10/web-components/actions/tile), [scanner](https://help.shopify.com/en/manual/shopify-admin/shopify-app/inventory-scanner))
- Toast Retail: count by search or camera scan beside the search bar; a USB scanner should type straight in, not go through the camera button; shared barcodes prompt a choice. ([stock counts](https://support.toasttab.com/en/article/Use-Stock-Counts-to-Manage-Retail-Inventory), [scanner](https://support.toasttab.com/en/article/using-a-scanner), [barcodes](https://support.toasttab.com/en/article/Get-Help-With-Barcodes-and-Scanning))
- Sortly: "Quick Actions" (add, subtract, set quantity) straight from a scan; optional confirm-after-each-scan. ([quick actions](https://help.sortly.com/hc/en-us/articles/360012367432))
