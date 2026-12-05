# Green Matter

Planters 3D-printed from recycled PETG (rPETG).

Static site with no build step. Every push to `main` updates the live site.

- **Live:** https://www.greenmatter.live/
- **Run locally:** `python3 -m http.server 8000`, then open http://localhost:8000

## Files

| File | What it is |
|---|---|
| `index.html` | The shop: hero, process, collection, material, cart and checkout |
| `terms.html` | Terms of sale |
| `cancel.html` | Cancel an order (linked from the home page footer, as Israeli law requires) |
| `privacy.html` | Privacy notice |
| `accessibility.html` | Accessibility statement |
| `404.html` | "Page not found" page |
| `models/` | STL files for the 3D previews |
| `fonts/`, `vendor/three/` | Fonts and the 3D library, hosted here so no outside service is contacted |
| `assets/page.css` | Shared style for the text pages |

## Editing the shop (`index.html`)

- **Colours:** the `COLOURS: edit here` block at the top of the `<style>`.
- **Products and prices:** the `PRODUCTS` list under `Edit the shop here`.
- **Checkout:** the `ORDER` block under `Edit the shop here`:
  - `instagram`: the Instagram username orders go to, without the `@`.
  - `shipping`: shipping price per order in ₪ (`0` = free). If you change it, also change the shipping line in section 3 of `terms.html`.

## How ordering works

1. The customer fills the cart and taps **Order via Instagram**.
2. The site copies a message with the items, prices, shipping, total and an order reference such as `GM-12345`, and opens a chat with you (`ig.me/m/<username>`).
3. The customer pastes the message and sends it.
4. You reply to confirm, collect the delivery details, and send your PayBox payment link.

`ig.me` chat links work for professional (business or creator) Instagram accounts. On a personal account the link may open your profile instead, where the customer taps **Message**.

The cart is saved in the customer's own browser, so it is still there if they leave for Instagram and come back.

### Confirmation message to send in the chat

Israeli law requires you to send the customer the order details in writing. Paste this into the chat once you confirm an order, and fill in the brackets:

```
Thanks! Your order [GM-12345] is confirmed:
[items, sizes, colours and prices]
Shipping: ₪[25]. Total: ₪[total].

Pay with PayBox here: [your PayBox link]. Please write [GM-12345] in the payment note.
We print and dispatch within 5–7 working days of payment, to [delivery address].

Seller: Green Matter, [your full name], [ID/business number], [address], [phone], [email].
You can cancel within 14 days of receiving the products or this message, whichever is later (4 months for customers aged 65+, people with disabilities and new immigrants). Cancellation fee: 5% of the price or ₪100, whichever is lower, unless the product is faulty or late.
Terms: https://www.greenmatter.live/terms.html
Cancel: https://www.greenmatter.live/cancel.html
```

## Details still to fill in

The legal pages show highlighted placeholders such as `[phone number]`. Replace each one with your real details:

- `[owner's full legal name]`, `[ID or business number]`, `[postal address]`, `[phone number]`, `[email address]` in `terms.html`, `cancel.html`, `privacy.html` and `accessibility.html`.
- In `cancel.html`, set `data-mail="you@example.com"` on the `<body>` tag to turn on the **Send by email** button.

The legal pages were written from public summaries of Israeli law (Consumer Protection Law sections 14C and 14I, Protection of Privacy Law Amendment 13, and the 2013 Service Accessibility Regulations). They are not legal advice. Have them reviewed by an Israeli lawyer, and consider adding Hebrew versions.
