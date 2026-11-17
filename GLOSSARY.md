# Glossary

Words you'll hit working across the ecomm repos. For how the systems wire together, ask for `ecomm:tress`.

## Systems and repos

| Term | Meaning |
|---|---|
| **Memento** | Phorest's core Java backend and the source of truth for businesses, branches, clients, purchases and vouchers. Repo `Memento`. Not ecomm-owned. |
| **memento-api-facade** | Ruby gem the Rails apps use to call Memento. |
| **PHAB** | `phorest-me-backend`, the Rails backend for online booking and online purchases. Most API code lives in `engines/online_booking_api`. |
| **phorest-ecomm** | The salon's consumer site and branded app: a Next.js website plus a React Native app in one monorepo (`apps/website`, `apps/mobile`). |
| **OGV** | Online gift vouchers: buying vouchers on the salon's site. Now live in phorest-ecomm + PHAB (`/buy/voucher`). |
| **online-voucher-service** | The older OGV site (gift-cards.phorest.com), Ruby on Jets. Being replaced by OGV in phorest-ecomm. |
| **Online Shop** | Retail product storefront, repo `ecommerce-spree` (Spree). Owns delivery fees and free-delivery thresholds. |
| **my-phorest-ember** | The salon staff web app (Ember): Appointments, Clients, Purchase, Manager → Vouchers and more. Not ecomm-owned; ecomm contributes. |
| **phorest-desktop-ember** | Ember screens embedded in the desktop app, including the retail Manager → Online Store → Orders. |
| **api-facade** | The GraphQL gateway between my-phorest-ember and Memento. my-phorest-ember keeps a copy of its schema in `app/gql/schema.gql`. |
| **tress** | `ecomm:tress`, the ecomm cross-repo assistant skill in the `phorest/claude` plugin marketplace. It holds the map of how the repos fit together. |

## Domain

| Term | Meaning |
|---|---|
| **Business / branch** | A business is the salon company; a branch is one location. Settings and orders are usually per branch. |
| **Client card** | A salon's client record in Memento. |
| **Purchase / basket** | A sale in Memento, made of basket items (services, products, vouchers) and payments. |
| **Voucher / gift card** | The same thing. IE and UK copy says "voucher"; the US (`en-us`) says "gift card". |
| **Serial** | A voucher's identifier in Memento, and also its barcode. A card scanned in the salon becomes the serial. Unique within a business. |
| **Issue / expiry date** | When a voucher becomes valid and when it runs out. Both can be edited after creation; the serial can't (except through archiving or the physical-card link). |
| **ShippingOrder** | Memento's delivery record attached to a purchase: address, delivery or pickup, cost, and status (NEW, PAID, SENT, DELIVERED, READY_FOR_PICKUP, COMPLETED). Used by Online Shop. |
| **Physical gift card** | A voucher bought online and posted as a real card. See `shape-ups/physical-gift-cards/`. |
| **Penzone** | Penzone Salons + Spas, a US salon group in Columbus, Ohio. The customer behind physical gift cards. |

## Ways of working

| Term | Meaning |
|---|---|
| **Home repo** | This repo: where Claude sessions start, pointing at every ecomm repo. Pattern `<team>-team-home`. |
| **Shape-up** | Our method for turning a brief into a decision: read the code, approaches, design doc, visual, prototype, spike. See the `shape-up` skill. |
| **Spike** | A throwaway build in the real app to learn something. Lives on a local `spike/<topic>` branch in its own worktree. Keeping it is a separate decision. |
| **Worktree** | A second checkout of a repo on its own branch (`git worktree add`). Spikes go beside the repo, e.g. `~/development/my-phorest-ember-<topic>`. |
| **Mirage** | The fake API in my-phorest-ember for local dev and tests. Add `#m=true` to the URL; demo logins are in the `run-locally` skill. |
| **Feature flag** | LaunchDarkly flags named `release-…`, `ops-…` or `debug-…`. In my-phorest-ember every flag is on in local dev. |
| **LingoHub** | Syncs translations. It owns every non-English file, so new strings go in `en.json` only. |
| **Ownership Catalogue** | The Notion database of who owns which software component: [Ownership Catalogue](https://app.notion.com/p/b692748f5f084fb5addcb42cf23141a0) → Software Components. |
