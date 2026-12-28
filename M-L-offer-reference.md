# M&L — reference for everything tied to the 48-hour offer
Written 24 Dec 2026, 1:05 AM Cairo (updated 1:20 AM). This is the list to work from when the offer closes (Mon 28 Dec, 6:00 PM Cairo) and when anything has to go back to how it was.

## 1. The offer window (single source of truth)
Both store repos, `index.html`, the first inline `<script>`:
- `offerStart = 2026-12-26T18:00:00+02:00`
- `offerEnd   = 2026-12-28T18:00:00+02:00`
- Helpers in the same block: `mlOfferActive()`, `mlOfferPct()` (25 inside / 15 outside), `mlOfferDiscount()`, `mlUnit()`, `mlOfferBanner()`, `mlOfferEnd`.
- Evaluated in the visitor's browser. Nothing on a server flips at 6 PM; the page and the bot each read the clock.

## 2. Base prices that were raised for the offer (20 products)
Left column = the price live now (the base the 25% comes off). Right column = the price before the raise. This is the same map as `window.mlPriceRevert` in `index.html`, which is the machine-readable version.

| now | before | product | id |
|---|---|---|---|
| 750 | 650 | بوكس هدية رجالي بالاسم 🎁 | p040 |
| 700 | 550 | بوكس هدية رجالي سيلفر 🤍 | p039 |
| 700 | 550 | بوكس هدية رجالي أسود 🖤 | p038 |
| 400 | 350 | كومبو 6 أساور 🔥 | p025 |
| 400 | 350 | كومبو 3 سلاسل جولد ✨ | p042 |
| 400 | 350 | الطقم الكامل 👑 | p027 |
| 350 | 300 | طقم سلسلة وإسورة الدائرة ✨ | p041 |
| 300 | 250 | كومبو القمر الأسود 🖤 | p002 |
| 300 | 250 | كومبو القمر الأبيض 🤍 | p003 |
| 300 | 250 | كومبو الرجالي الأسود 🖤 | p005 |
| 300 | 250 | كومبو الانفنتي ♾️ | p016 |
| 300 | 250 | كومبو 4 أساور ✨ | p031 |
| 300 | 250 | كومبو 3 أساور جولد ✨ | p033 |
| 300 | 250 | سلسلة الأسد 🦁 | p037 |
| 300 | 250 | ساعة رولكس هاي كوبي ⌚ | p014 |
| 275 | 225 | كومبو الساعة والسوار الأسود 🖤 | p035 |
| 275 | 225 | سلسلة الكريستال الملون الطويلة 🌈 | p034 |
| 225 | 200 | طقم آية الكرسي 💫 | p011 |
| 225 | 200 | سلسلة استاليس بيور رجالي 😎 | p045 |
| 225 | 200 | أساور وايد فخمة ✨ | p020 |

The four featured pieces were not raised for the offer: تشكيلة السلاسل 200, طقم آية الكرسي ٣ قطع 250, طقم ٤ خواتم سوليتير 200, طقم لازوردي ٤ قطع 300.

**Important:** the raises do NOT revert by themselves. At 6 PM Monday the 25% simply stops being applied, so every raised product jumps back UP to its raised base (e.g. the name box goes 562.50 → 750). If Kimo wants the old prices back after the offer, that is a separate price edit using the table above. This is the one decision that needs him before Monday.

### 2b. Applied 28 Dec 2026, evening Cairo (Kimo's decision, Telegram 290981400 + 290984786)
The handover was done as a catalogue edit, not a revert:
- بوكس هدية رجالي بالاسم (p040): 750 -> **700**
- بوكس هدية رجالي أسود (p038) and سيلفر (p039): 700 -> **500** each
- The other 17 raised pieces: back to the original base in the table above (p025 350, p042 350, p027 350, p041 300, p002 250, p003 250, p005 250, p014 250, p016 250, p031 250, p033 250, p037 250, p034 225, p035 225, p011 200, p020 200, p045 200).
- Unchanged: the four featured pieces (200/250/200/300), the 27 bracelets (99), the 15%-over-500 banner.
- Bot: `bot/catalog.json` prices for the same 20 ids, the men's-box price line, and the price range in `bot/index.html` (now 99-700).
- `mlPriceRevert` in `index.html` is now only the pre-raise record; it still matches the 17, not the three boxes.

## 3. What happens on its own at 6:00 PM Monday (no action needed)
- Product cards: struck prices and «عرض 48 ساعة» badges disappear; base prices show.
- Cart and checkout: the 25% line is replaced by the usual 15% off baskets of 500+; the label reads 15%.
- Marquee banner: reverts to «خصم 15% على أي أوردر من 500 جنيه 🔥».
- Offer section sub-line: switches to «الأسعار الأساسية» (English: "Base prices"). This state was added on 24 Dec; before that the page had only "before" and "during".
- Bot: the clock text it receives every turn switches to «العرض انتهى…», and a new rule forbids it from offering any discount, saying the offer is running or coming back. Asked about the offer, it says it ended Monday 28 December 6 PM.

## 4. Changes shipped on 24 Dec that are meant to stay
Site (`Web-site-M-L` and `ml-accessories`, bundle `assets/index-mlfix1.js` + `index.html`):
1. In-page order panel (`window.mlOrder` in `index.html`): shows the order message, copy button, WhatsApp link, tel: 01148434241, «أرسلت الطلب». Cart clears only on «أرسلت الطلب».
2. Cart saved to `localStorage` under `ml_cart` and restored on load.
3. Discount label reads the clock at render (a getter), no longer frozen at page load.
4. Exact 15% in piasters (`Math.round(total*15)/100`) instead of rounding to whole pounds.
5. Offer sub-line: three states (before / during / after).
6. Store's bot preview card: the «افتح المساعد» button sits under the preview instead of over it.

Bot (`ml-assistant/bot/index.html`):
7. Header is a flex row, so the title and the WhatsApp button no longer overlap at phone width.
8. Greeting is neutral: «أهلًا بحضرتك في M&L! 👋 ممكن تسأل عن التشكيلة والأسعار والشحن والدفع.»
9. A message with no Arabic letters is sent to the model with an instruction to answer in English.
10. Price range corrected to «الأسعار الأساسية من 100 لـ750 جنيه للقطعة» (was 100–350, which stopped being true when the boxes went to 700–750).
11. Explicit after-offer rule added to the prompt.


12. (24 Dec, after the first report) Bot sends the product photo in the chat. The page already had the renderer (`addCards`, `[[صورة:ID]]`); what was missing was a rule for anything other than the four featured pieces, and any rule for "show me a picture", so the model deflected to the site link. Added: a rule covering all 48 catalogue ids, an explicit photo-request rule that forbids saying images cannot be shown, and a client-side fallback (`guessIds`) that adds the product card when the reply names a product but the model forgot the marker. Verified live on the men's gift box, the lion chain, and a photo request; no card is added for non-product questions.

## 5. Strings that were replaced (for a clean revert, if wanted)
- Offer sub-line before the window, old: «الأسعار الأساسية — خصم 25% على كل المنتجات بيبدأ السبت 6 مساءً» → new (Kimo approved): «خصم 25% على كل المنتجات — من السبت 26 ديسمبر 6 مساءً لحد الاثنين 28 ديسمبر 6 مساءً»
- Offer sub-line after the close: «الأسعار الأساسية» (new state, added 24 Dec).
- Bot price line, old: «الأسعار من 100 لـ350 جنيه للقطعة.» → new: «الأسعار الأساسية من 100 لـ750 جنيه للقطعة (خلال العرض بتنزل 25%، وبعد العرض ترجع لسعرها الأساسي اللي في الكتالوج).»
- Bot greeting, old: «أهلًا بيك في M&L! 👋 أساعدك إزاي؟ تقدر تسألني عن التشكيلة والأسعار والشحن والدفع.»

## 6. Rollback pointers
- Previous store bundle is still in both repos as `assets/index-D1ky6Q50j (3).js` (store) and `assets/index-D1ky6Q50j (2).js` (mirror); pointing `index.html` back at it undoes all six site changes at once.
- Commits on 24 Dec (all reversible): store — "Add patched bundle…", "Point index.html at the patched bundle…"; mirror — "Mirror: patched bundle…", "Mirror: patched index.html…"; bot — "Rename index (4).html to index.html", "Bot: reply in English…", "Bot: true price range 100-750 and an explicit after-offer rule".
- Mirror must stay byte-identical to the store apart from the two `og:` URLs.

## 7. Known, deliberately untouched
- The bot calls the model straight from the page, so the model key ships to the browser. Closing that properly needs a server-side proxy; not done yet.
- The offer section heading «عرض الـ 48 ساعة» stays on the page after the close, with «الأسعار الأساسية» under it. If the section should disappear entirely after Monday, that is a copy decision for Kimo.

## 8. Fire collection added 27 Dec 2026 (27 hand chains at 99 EGP, outside the offer)

Added on the morning of Sun 27 Dec for the 12:00 Cairo launch. These pieces are **outside the 48-hour offer on purpose**: 99 EGP is the final price, the cart and the order message must show 99 with no discount taken, and the bot must quote 99.

- Products: `p1795710000101` … `p1795710000128` (27 products; `p1795710000113` has a second photo `p1795710000113b.webp`). All in `catalog/` as webp. Each object in `index.html`'s bundle carries `fire:!0`.
- Prices: 99 each. They are **not** in `mlPriceRevert` and must never be.
- Own section: the bundle renders `<section id="collection">` («تشكيلة الأساور الجديدة» / "New bracelet collection") between the 48-hour offer section and the combos section. The 27 are filtered **out** of the main products grid (`y.filter(...&&!e.fire)`), so the 48 existing products are unchanged.
- Discount exemption (three places, all additive):
  1. `index.html` → `window.mlUnit(price, now, fire)` returns `price` untouched when `fire` is set; the three call sites pass `e.fire`.
  2. Cart drawer: `C=window.mlOfferDiscount(<sum of non-fire items only>)`.
  3. Checkout: `y=window.mlOfferDiscount(<sum of non-fire items only>)`, so the order message prints `الإجمالي` only (the `totals` helper drops the discount line when the discount is 0).
  Struck-through base prices and the 500-EGP basket hint are suppressed for `fire` pieces.
- Verified on 27 Dec before deploy (local render + headless Chrome): fire-only cart = 198 for two pieces with no discount line; mixed cart (99 + 300) = 399 − 75 = 324; regular 300 → 225 unchanged.
- Bot (`ml-assistant/bot`): 27 new entries in `catalog.json` with `"final": true` and price 99; `catalogText()` appends «(سعر نهائي — مفيش عليه أي خصم)»; SYSTEM has a paragraph saying the 99 pieces are outside the 25% offer. Price range line updated to 99–750.
- Rollback: drop the `fire` objects from the products array, the `id="collection"` section, the three discount-exemption edits, and the 27 catalog.json entries + the bot paragraph. The 28 images can stay in `catalog/` harmlessly.
