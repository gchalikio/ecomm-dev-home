---
name: prototype
description: Use when a clickable prototype of a Phorest consumer flow (phorest-ecomm online booking, gift cards, checkout) or salon-app screen (my-phorest-ember Manager, Vouchers, Purchase) is needed to show customers, salons or the team - "mock it up", "something we can show Penzone", "clickable flow".
---

# Clickable prototypes of Phorest screens

One self-contained HTML page, published as a private artifact, that looks like the real product and walks a whole flow. People open a link; nothing to install or deploy.

## Rules

- **Model the real screens.** Read the live code first (copy, layout, tokens below). A prototype that looks like Phorest gets real feedback; a generic one gets comments about the generic look.
- **No customer branding.** Use a placeholder salon name ("Maple & Main Salon + Spa") and give the toolbar a **salon colour** picker; the presenter sets the customer's colour live (take it from their website). Never their name, logo or domain on a published page.
- **No real payment fields.** Show a mocked payment element and a visible "Prototype: no payment is taken" note.
- **Match the market.** Locale, currency, address format (US: state + ZIP), and the words they use ("gift card" in the US, "voucher" in IE/UK).
- **A prototype toolbar on top**: jump-to-step buttons, device toggle (desktop / mobile frame), salon colour, Start over. Use `#name` hashes so each step has a link.
- **Fill it with realistic data**, pre-filled forms, and the unhappy paths that matter (validation, duplicates, "already used").
- **One state object shared across views**, so an order placed on the customer side shows up in the salon app.

## phorest-ecomm (consumer web) — React Native Web, styled-components

Tokens: `libs/app/src/styles/themes/flora.json`. Copy: `libs/app/resources/strings/en.json` (namespaces `voucher.*`, `purchaseCheckout.*`, `checkout.*`).

| Token | Value |
|---|---|
| Font | Montserrat; title1 18/600, subTitle1 16/600, body1 16/400, body2 14/400, body3 12/400 |
| Brand | `main` is the salon's colour (default `#7b2e9b`). The only salon-driven colour |
| Neutrals | `#FFFFFF` `#F7F8F9` (page bg) `#E6E9ED` `#CED4DD` `#B5BECD` `#9CA8BC` (borders) `#7E8DA7` `#5B6C86` `#3F4C5E` `#252B36` `#090B0D` |
| States | success `#2ECC71`, error `#D63649`, info `#027BA8`, info1 `#D5F4FF` / info8 `#00384D` (banners) |
| Buttons | MainButton: 60px tall, radius 6, `main` background, white 18/600, shadow `2px 2px 4px #282F3C40` |
| Inputs | 40px, radius 4, 1px `#9CA8BC`, 12px padding |
| Layout | 1024px container, white 72px header with the salon name as text, WebHeader (back chevron, centred 16/600 title, bottom border), sticky bottom "tally" bar with radius 16 top corners |

No step indicator in the real flow. Screens: `/buy/voucher` (list) → `/buy/voucher/customise` → `/buy/check-out` → `/buy/check-out/success`.

## my-phorest-ember (salon app) — Ember + Tailwind

Tokens: `config/tailwind.js`. Copy: `translations/en.json` (en-us overrides for US wording).

| Token | Value |
|---|---|
| Font | Inter |
| Primary button | yellow `#FBBF24`, hover `#F59E0B`, black text, radius 4 |
| Badges | rounded-full, 12px/500. success `#BBF7D0`/`#166534`, warning `#FEEDA9`/`#92400E`, info `#BFDBFE`/`#1E40AF`, danger `#FECACA`/`#991B1B`, default `#E5E7EB` |
| Chrome | left sidebar over a gradient `linear-gradient(90deg, rgb(0,160,110), rgb(13,97,93) 32%, rgb(255,174,51) 71%, rgb(255,128,128))`, branch selector, big clock, nav (Appointments, Clients, Consultations, Marketing, Purchase, Manager, Chat); content in a white rounded-xl panel |
| Pages | `Page::Layout` header 64px with back button and title, `Ui::Tabs`, filter bar, table, bottom actions bar (`bg-theme` sky) with "+ Add …" primary |

## How to build it

1. Call the Artifact tool with `action: "quickstart"` (intent `other`), then write one HTML file in `shape-ups/<topic>/prototype.html`.
2. Vanilla JS: a `render()` per screen from one state object; event delegation on the app root.
3. Syntax-check the scripts (`node --check` on the extracted `<script>` blocks) before publishing.
4. Publish privately; the owner shares it from the page's Share menu.

Worked example: `shape-ups/physical-gift-cards/prototype.html` (customer purchase + salon fulfilment + redeem).
