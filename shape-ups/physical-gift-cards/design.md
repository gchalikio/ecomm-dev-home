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
- **A parallel staff tool.** Staff work from the existing Vouchers section, not a new surface.

## How it works today (verified in code)

- **Online voucher purchase is live in `online-voucher-service`** (gift-cards.phorest.com, Ruby on Jets). Stripe
  PaymentIntent → webhook → `CreateCorePurchase` posts a Memento purchase with a voucher line; Memento generates a random
  serial; `VoucherServiceBean` emails the recipient (serial rendered as CODE_39 barcode) and notifies the salon.
- **OGV is live on master**: voucher purchase moved into `phorest-ecomm` (`apps/website/pages/[subdomain]/buy/voucher/`
  index + customise; E20-496, E20-762 gift vouchers index, E20-763 campaign vouchers, E20-786 BNPL) and PHAB
  (`engines/online_booking_api`: `BasketVoucherItem`, `voucher_configs_controller` / `FetchVoucherConfig`, Phorest Pay
  basket voucher payment; vouchers marked sold `ONLINE`). E20-882 rejects online voucher payments before a voucher's
  redeemable-from date.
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
- **Staff surface exists.** `my-phorest-ember` Manager → Vouchers lists vouchers (serial filter, detail panel), and
  checkout already scans voucher barcodes with the shared `{{barcode-scan}}` modifier. See §4.

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Create the voucher at payment with a random serial and no email; attach a `ShippingOrder`; staff scan the card in the Vouchers section and a new Memento endpoint **replaces the serial** with the card barcode. | Smallest change; reuses purchase, shipping order, the barcode scanner and redemption as-is. A random serial exists until linking (never shown to the customer). |
| B | Take payment, create only the shipping order; create the voucher when staff scan the card. | No serial mutation, but Memento must hold paid money with no voucher — a new "paid, not issued" concept and a hole in voucher liability reporting. More Memento work. |
| C | Add a second barcode identifier on vouchers. | Cleanest model, but every voucher lookup (POS, desktop, reports) must search two fields. Most cross-team work. |

Chosen: **A**, because "less is more if we can reuse" — it touches the fewest systems and leaves redemption alone.

## Design

### 1. Purchase — `phorest-ecomm` + PHAB (on top of OGV)

Physical cards extend the live OGV purchase in `phorest-ecomm` + PHAB. `online-voucher-service` is untouched.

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

### 4. Fulfilment — `my-phorest-ember` Vouchers section (+ `api-facade`)

Staff link cards where they already work with vouchers: Manager → Vouchers → Client vouchers. Verified in code:

- `{{barcode-scan}}` (`app/modifiers/barcode-scan.js`) detects scanner keystrokes (<100ms apart, Enter-terminated) and
  hands the barcode to a callback. Checkout voucher payment (`purchase/basket/voucher-payment`) and the calculator
  keypad (`page/keypad/-type-voucher`) already use it to look vouchers up by serial.
- The voucher list has a serial search filter; the detail panel (`components/vouchers/details`) shows the serial
  (editable only for new vouchers) and already handles the `NON_UNIQUE_SERIAL` validation error.
- Data path: my-phorest-ember → `api-facade` GraphQL (`src/vouchers`) → Memento. `UpdateVoucherInput` carries `serial`,
  but Memento ignores it on update — so a dedicated mutation is needed.

Decision: staff work from the **Vouchers page** in my-phorest-ember — not the desktop Online Store. Two list layouts
are **to be tested with staff**; everything below the list (statuses, detail panel, Link card, Mark as sent,
api-facade, Memento) is the same for both, so build that first and the list choice stays cheap:

- **Option 1 — existing Client vouchers list.** Physical vouchers sit among all vouchers, with the new badges in the
  existing status column and an "Awaiting card" filter.
- **Option 2 — new "Physical cards" tab** beside Client vouchers / Voucher campaigns. An order-style list of physical
  vouchers only, modelled on the online store's Orders list (recipient, amount, shipping choice, purchased, status),
  defaulting to Awaiting card. Opens the same voucher detail panel.

Statuses follow the ecomm online store's order pattern (`phorest-desktop-ember` `online-store/orders.js`: `PAID` →
amber "Unfulfilled", `SENT`/`DELIVERED`/`COMPLETED` → green "Complete", via `ShippingOrder.status`). The existing
status column (`components/vouchers/list/cell-status`, today ACTIVE/EXPIRED/USED/ARCHIVED derived client-side) gains:

| Badge | Shown when | ShippingOrder status |
|---|---|---|
| **Awaiting card** (warning) | paid physical voucher, no card linked | `PAID` |
| **Ready to post** (primary) | card linked, not sent | `CARD_LINKED` — **new** status value in Memento |
| normal ACTIVE / USED / … | card sent | `SENT` |

Changes:

- **List:** the new badges in the existing status column, and an "Awaiting card" checkbox filter beside Show used /
  This branch / Archived.
- **Detail panel:** for a physical voucher, show recipient + delivery address + shipping choice. While awaiting,
  a **Link card** field wired to `{{barcode-scan}}` (typing also works) submits a new `linkVoucherCard` mutation in
  api-facade → the Memento serial endpoint (§3), which also moves the `ShippingOrder` to `CARD_LINKED` in the same
  transaction. Reuse the existing non-unique-serial error display. Once linked, a **Mark as sent** action sets `SENT`.
- **api-facade:** expose the physical-card details and shipping status on the voucher type (voucher → purchase →
  `ShippingOrder`), plus the two mutations.

Rejected: the desktop Online Store → Orders screen — built around retail products, and staff don't scan vouchers there.

Watch: the desktop Online Store → Orders list queries every non-`NEW` shipping order, so voucher shipping orders will
appear there too unless filtered out (small `phorest-desktop-ember` change, or a fulfilment-type/item-type filter on
the Memento query).

### 4b. Validity starts when the card ships

The 12 months (or the salon's configured validity) runs from the day the card is **sent**, not the day it was paid
for, so a card that waits in the fulfilment queue doesn't lose time. On **Mark as sent**, set the voucher's issue date
to today and expiry to today + validity. No Memento change: `issueDate`/`expiryDate` are already mutable
(`VoucherDataTransmuterImpl.mergeMutableProperties`) and api-facade's `updateVoucher` passes them through. Customer
copy says "valid for 12 months from the day it ships"; the shipped email states the expiry date.

### 4c. Messages

| When | Who | What |
|---|---|---|
| Paid | Purchaser | Order confirmation: summary, what happens next, **no voucher code**. |
| Paid | Salon | Existing online-voucher salon email, reworded for physical: "card to post". |
| Paid | Recipient | Nothing. The card is the gift; an email would spoil it or leak a code. |
| Card linked | Nobody | Internal step. |
| Marked sent | Purchaser | "Your gift card has shipped": address, method, optional tracking, arrival estimate, expiry date. Staff can untick it. |

### 5. Redemption

No change. The card's barcode is the voucher's serial, so the existing Voucher payment → calculator → scan flow finds it.

## Constraints

- Vouchers are money: balance integrity, no duplicate credit, audit everything, no PII in logs (tress guardrails).
- Memento, `api-facade` and `my-phorest-ember` are not Ecomm-owned (Ecomm contributes to my-phorest-ember). The serial
  endpoint, mutation and Vouchers-section change need their owners' agreement and capacity, booked in Q1 2027.
- Payment idempotency: a retried or failed payment must not create two purchases/vouchers/shipping orders.

## Risks

- **Vouchers section permission.** Needs `vouchers.view`; linking should need an edit-level voucher permission —
  confirm Penzone's central team has it.
- **Random serial before linking.** Staff could find and redeem it in-salon before the card is linked. Low risk; the
  unredeemed check on linking prevents a linked card ever carrying a partly spent balance silently.

## Open decisions (from the brief, not blocking this design)

- Launch definition: Penzone only, a pilot, or general availability.
- Fulfilment ownership across locations: which branch's Orders screen receives the order, and can a central team
  fulfil for several branches?
- Shipping regions, address validation, and refunding shipping on cancellation.
- Customer-facing "sent" notification: reuse the retail shipping-order emails or not.

## Left to the builder

Endpoint/mutation naming and payloads, where settings live (see §2), list/detail UI treatment for linked vs unlinked, how "sent" is recorded (§4), test
strategy, and rollout flag naming.
