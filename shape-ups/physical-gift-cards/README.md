# Physical gift cards online

Shaped up on 17 Nov 2026, from the Notion brief [Physical Gift Cards Online. Ask & Q2 Delivery Plan](https://app.notion.com/p/475f40f5755b44f38e17ab86a4c77e0f). Committed for Q2 2027, with Penzone as the driver.

A customer buys a physical gift card online. Staff scan a real card to link it to the already-paid voucher, post it, and mark it sent. The card then redeems like any in-salon card.

## What's here

| Thing | Where | For |
|---|---|---|
| Design doc | [design.md](design.md) | Builders: what exists, the approach, what changes per repo, open decisions |
| Team visual | [share/physical-gift-cards-visual.html](../../share/physical-gift-cards-visual.html) | The meeting: journey, the serial-relink mechanism, repos, approaches, open questions |
| Clickable prototype | [share/physical-gift-cards-prototype.html](../../share/physical-gift-cards-prototype.html) | Customers and salons: purchase flow (steps 1–5), salon fulfilment (6–7), redeem (8). `#salon-list` opens the salon side |
| Ember spike | [my-phorest-ember #7451](https://github.com/phorest/my-phorest-ember/pull/7451) (draft, **do not merge**), branch `spike/physical-gift-cards` | The real app with Mirage data: badges, Awaiting card filter, Physical Cards tab, Link card / Mark as sent / messages on the voucher page |

Open the `share/` files in any browser: double-click after cloning, or drop them in Slack or Drive. `visual.html` and `prototype.html` here are the sources; run `tools/export-pages` after editing them.

## What the code told us

These are the facts that shaped the design. Each was checked in code; the paths are in the design doc.

- **The serial is the barcode.** Memento has no separate card number. A card scanned in the salon goes straight into the serial, which is why it redeems through the normal voucher lookup.
- **Serials can't change through the normal update**, but archiving already rewrites them with a uniqueness check. Linking a card needs one new, guarded Memento endpoint, not a new identifier.
- **Vouchers are spendable from the moment they're paid for.** So for physical orders the customer never sees a code, and Memento already skips the voucher email when there's no recipient email.
- **Issue and expiry dates are mutable.** "Valid for 12 months from the day it ships" needs no backend change.
- **OGV is live.** Voucher purchase is on master in phorest-ecomm and PHAB, so physical cards extend it.
- **Delivery already exists for retail.** Memento `ShippingOrder` has an address and statuses. The salon side lives on the existing Vouchers page in my-phorest-ember, with `{{barcode-scan}}` reused for linking.

## Decisions made

| Decision | Choice |
|---|---|
| How a card links | Replace the voucher serial with the card barcode (approach A) |
| Where it's sold | phorest-ecomm + PHAB (OGV) |
| Where staff fulfil | The Vouchers page in my-phorest-ember. Two list layouts to test with staff: the existing list with badges and filter, or a Physical Cards tab |
| Statuses | Awaiting card → Ready to post → Active, following the online store's order pattern; new `CARD_LINKED` shipping order status |
| Validity | 12 months from the day it ships, set on Mark as sent |
| Messages | Buyer: order confirmation (no code) and "shipped". Salon: new order alert. Recipient: nothing |

## Still open

1. Cancelling a physical order: void the voucher, refund it, or both?
2. What Penzone's card barcodes look like (format and length must fit the serial).
3. How shipping money sits on the purchase without becoming voucher credit (spike).
4. Keeping voucher shipping orders out of the desktop retail Orders list (desktop-ember owners).
5. Which branch fulfils for a multi-location group like Penzone.
