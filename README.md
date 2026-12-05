# Green Matter

Planters 3D-printed from recycled PETG (rPETG).

Static site: `index.html` plus the STL models in `models/`. No build step.

- **Live:** https://www.greenmatter.live/
- **Run locally:** `python3 -m http.server 8000`, then open http://localhost:8000
- **Change colours:** edit the `COLOURS: edit here` block at the top of the `<style>` in `index.html`.
- **Change products:** edit the `PRODUCTS` list under `Edit the shop here` in `index.html`.
- **Checkout (PayBox):** edit the `ORDER` block under `Edit the shop here` in `index.html`:
  - `paybox`: your PayBox payment link.
  - `sendBy`: `'whatsapp'` or `'email'`, how the order details reach you.
  - `whatsapp`: your number in international format, digits only (e.g. `972501234567`).
  - `email`: your address, used when `sendBy` is `'email'`.
  - `shipping`: shipping price per order in ₪ (`0` = free).

  While a value still says `PLACEHOLDER`, its checkout button shows "opens soon" instead of sending the customer anywhere.
  The customer sends the order (with an order number such as `GM-12345`), then pays the total in PayBox and writes that number in the payment note. Check the payment in your PayBox app before printing.

Every push to `main` updates the live site.
