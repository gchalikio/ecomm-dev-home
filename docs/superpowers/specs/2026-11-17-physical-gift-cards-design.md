# Physical gift cards online — design

Brief: [Physical Gift Cards Online. Ask & Q2 Delivery Plan](https://app.notion.com/p/475f40f5755b44f38e17ab86a4c77e0f) (Notion). Jira: PID-22.
Committed for Q2 2027. Penzone is the commercial driver.

## Why

Salons like Penzone sell physical gift cards online today on their old platform: the customer pays online, a central
team loads a physical card with the value, packs it and ships it. Moving to Phorest must not break that. Phorest can
already sell and redeem physical cards in the salon; what's missing is the online purchase → physical fulfilment
journey. Success is an end-to-end service, not a "physical" radio button on a checkout.

## Goals

- A customer buys a physical gift card online: picks physical, a value, recipient + delivery address, shipping option, pays.
- One voucher, one balance, created once at payment.
- Staff see the paid order, scan the physical card to link it, ship it, mark it sent.
- The card redeems exactly like an in-salon card today: Voucher payment type → calculator icon in the search bar → scan.
- Digital online vouchers and in-salon voucher sale/redemption keep working untouched.

## Non-goals (separate decisions, per the brief)

- Carrier integrations, generated shipping labels, customer-facing tracking.
- Card printing, stock management, card suppliers.
- New voucher artwork/templates, scheduled sending, bonus/service vouchers.
- Redesigning in-salon voucher sale or redemption.
- Salon pickup (on the OGV roadmap, not a Penzone requirement).

## Anti-goals

- **Two ways to spend the same money.** The customer must never receive a usable serial/barcode for a physical order —
  no voucher email, no serial on the confirmation. The card is the only thing that carries the voucher.
- **Second sale at fulfilment.** Linking a card never takes a payment or creates a voucher.
- **A parallel staff tool.** Staff work from the existing Online Store → Orders screen, not a new surface.

## How it works today (verified in code)

- **Online voucher purchase is live in `online-voucher-service`** (gift-cards.phorest.com, Ruby on Jets). Stripe
  PaymentIntent → webhook → `CreateCorePurchase` posts a Memento purchase with a voucher line; Memento generates a random
  serial; `VoucherServiceBean` emails the recipient (serial rendered as CODE_39 barcode) and notifies the salon.
- **OGV** — moving voucher purchase into `phorest-ecomm` + `phorest-me-backend` (PHAB) — exists only as unmerged spikes:
  `spike/E20-7/ogv-impl` (phorest-ecomm: `VoucherPurchaseScreen`, `VoucherRecipientForm`, `VoucherAmountPicker`,
  `pages/[subdomain]/buy/voucher.tsx`) and `spike/E20-7/ogv-endpoints` (PHAB: `BasketVoucherItem` type `VOUCHER` with
  `recipient_email/name`, `sender_name`, `send_option`, `serial_number`, `client_card_ref`; `GET /api/voucher_config`;
  Memento basket payload).
- **Memento `Voucher`** (`mem_voucher`): the **serial is the barcode** — no separate identifier. In-salon staff scan a
  card straight into the serial at sale time. Serial is unique per business (`VoucherUniqueSerialNumberManager`).
  `VoucherDataTransmuterImpl.mergeEntity` treats serial as immutable by convention, but `VoucherArchiveManager` already
  rewrites it in place (archive postfix) with a uniqueness check. Purchases and redemption payments reference the
  voucher entity, not the serial string.
- **Vouchers are spendable immediately.** No pending/active state; `voucherRedeemableFrom` is campaign-only and not
  checked at redemption.
- **Shipping exists for retail.** Memento `Purchase` has a `ShippingOrder` (address, DELIVERY/PICK_UP, shipping cost,
  status NEW → PAID → SENT → DELIVERED / READY_FOR_PICKUP → COMPLETED, notifications). `ecommerce-spree` creates it via
  `Memento::CreateShippingOrder` after checkout and owns delivery fee settings (`phorest_ecommerce_settings`:
  `shipping_cost`, `free_delivery_threshold`, `free_delivery_enabled`).
- **Staff surface exists.** `phorest-desktop-ember` Manager → Online Store → Orders lists shipping orders, shows
  delivery/pickup details and payment, and has an order-status dropdown. Route requires `MANAGER_SETTINGS` and the
  branch to be Stripe-connected or have `onlineStoreEnabled` — Stripe-connected voucher sellers pass.

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Create the voucher at payment with a random serial and no email; attach a `ShippingOrder`; staff scan the card on the existing order screen and a new Memento endpoint **replaces the serial** with the card barcode. | Smallest change; reuses purchase, shipping order, Orders screen and redemption as-is. A random serial exists until linking (never shown to the customer). |
| B | Take payment, create only the shipping order; create the voucher when staff scan the card. | No serial mutation, but Memento must hold paid money with no voucher — a new "paid, not issued" concept and a hole in voucher liability reporting. More Memento work. |
| C | Add a second barcode identifier on vouchers. | Cleanest model, but every voucher lookup (POS, desktop, reports) must search two fields. Most cross-team work. |

Chosen: **A**, because "less is more if we can reuse" — it touches the fewest systems and leaves redemption alone.

## Design

### 1. Purchase — `phorest-ecomm` + PHAB (on top of OGV)

Physical cards ship as part of OGV in `phorest-ecomm`, not in `online-voucher-service`. OGV landing is therefore a
prerequisite (see Risks).

- Voucher purchase screen gets a **digital / physical** choice, shown only when the branch has physical cards enabled.
- Physical adds: recipient name, delivery address, shipping option with price, and a total including shipping before payment.
- PHAB's `BasketVoucherItem` gains a physical flag and the delivery details; the Memento purchase is created with the
  voucher line (no `serial_number` supplied → Memento generates one), **no recipient email**, plus the shipping cost.
- After payment, PHAB creates the `ShippingOrder` (DELIVERY, address, shipping cost) against the purchase, the same way
  `ecommerce-spree` does for retail.
- Confirmation (page and purchaser receipt) says a physical card has been ordered and will be posted. **No serial, no barcode.**
- Suppressing the voucher email needs no Memento change: `VoucherServiceBean.create` only queues it when
  `Voucher.canBeSentViaEmail()` (recipient email not blank). The salon notification email still goes out for online
  payments — that's the staff's "new order" signal and stays.

### 2. Settings

Per-branch: physical cards enabled, and shipping options with prices (Penzone: free standard, paid priority).
Builder's call where these live: extend Memento `OnlineGiftCardSettings`, or reuse the retail delivery settings model.
Prefer whichever OGV's `GET /api/voucher_config` already reads from.

### 3. Linking — Memento

New endpoint on the voucher resource, e.g. `PUT /business/{b}/voucher/{id}/serial`, that replaces the serial with the
scanned barcode. Rules:

- Only for vouchers sold `ONLINE` that belong to a purchase with a `ShippingOrder` (i.e. physical).
- Only while unredeemed (remaining balance == original balance) and not already linked.
- Barcode must be unique in the business — reuse `VoucherUniqueSerialNumberManager`; a duplicate is a clear error.
- Audited: old serial, new serial, user, time.
- Relinking (wrong scan, lost card → new card) is allowed for an authorised user while unredeemed; same uniqueness
  rule, audited. The old serial stops working the moment it's replaced, which is exactly what reissue needs.

Remove the "cannot be changed" assumption only on this path; general voucher updates keep serial immutable.

### 4. Fulfilment — `phorest-desktop-ember`

Voucher orders appear in Online Store → Orders like retail orders. On the order detail, a voucher line gets a
**Link card** action: scan or type the barcode → calls the Memento endpoint → shows the linked card number. Staff then
set status to SENT using the existing dropdown. Orders awaiting a card should be easy to spot (e.g. linked/unlinked
shown on the list) — builder's call on the exact treatment.

### 5. Redemption

No change. The card's barcode is the voucher's serial, so the existing Voucher payment → calculator → scan flow finds it.

## Constraints

- Vouchers are money: balance integrity, no duplicate credit, audit everything, no PII in logs (tress guardrails).
- Memento and `phorest-desktop-ember` are not Ecomm-owned. The serial endpoint and the Orders screen change need their
  owners' agreement and capacity, booked in Q1 2027.
- Payment idempotency: a retried or failed payment must not create two purchases/vouchers/shipping orders.

## Risks

- **OGV must land before or with this.** If OGV slips, physical cards slip with it. Mitigation: build the Memento
  endpoint and desktop Link card action first — they don't depend on which purchase site calls them.
- **Orders screen gating.** Salons not Stripe-connected and without the online store enabled are redirected to
  onboarding. Fine for Stripe voucher sellers; confirm for Penzone.
- **Random serial before linking.** Staff could find and redeem it in-salon before the card is linked. Low risk; the
  unredeemed check on linking prevents a linked card ever carrying a partly spent balance silently.

## Open decisions (from the brief, not blocking this design)

- Launch definition: Penzone only, a pilot, or general availability.
- Fulfilment ownership across locations: which branch's Orders screen receives the order, and can a central team
  fulfil for several branches?
- Shipping regions, address validation, and refunding shipping on cancellation.
- Customer-facing "sent" notification: reuse the retail shipping-order emails or not.

## Left to the builder

Endpoint naming and payloads, where settings live (see §2), list/detail UI treatment for linked vs unlinked, test
strategy, and rollout flag naming.
