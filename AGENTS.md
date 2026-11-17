# ecomm-team-home

Start sessions here. This repo holds no product code; it points at the Ecomm team's repos, which are cloned into
`repos/` (gitignored). Each repo keeps its own history, remote and build commands. Read its `CLAUDE.md` / `AGENTS.md` /
`ai/` docs before changing it.

- For how the repos wire together front-to-back (booking, vouchers, retail, infra), invoke the `ecomm:tress` skill from
  the `phorest/claude` marketplace. Don't copy tress content here.
- To turn a brief into a design, prototype and spike, use the `shape-up` skill (`.claude/skills/`). Shaped-up features
  live in `shape-ups/<topic>/`; `shape-ups/physical-gift-cards/` is the worked example.
- Read code from the default branch (`git show origin/HEAD:<path>`; most repos use `master`, my-phorest-ember uses `main`). Never switch a checkout in `repos/` to
  read; people have work in progress there. Spikes go in a new worktree beside the repo.
- Run `./sync` to clone anything missing and fast-forward everything.
- Unfamiliar term (OGV, PHAB, serial, ShippingOrder, tress …)? Check `GLOSSARY.md`.

Ownership source: [Notion → Ownership Catalogue](https://app.notion.com/p/b692748f5f084fb5addcb42cf23141a0) → Software Components, owner = Ecommerce Team.
A few repos you already had cloned elsewhere (e.g. api-facade) point at their existing path; `./sync` handles any path.

## Other Repos

- phorest-ecomm (consumer ecomm monorepo: Next.js website + React Native branded app under `apps/`): ~/development/ecomm-team/repos/phorest-ecomm. Clone from git@github.com:phorest/phorest-ecomm.git if missing.
- Memento (Phorest Cloud core Java backend; shared, not ecomm-owned): ~/development/ecomm-team/repos/Memento. Read its AGENTS.md before changing it. Clone from git@github.com:phorest/Memento.git if missing.
- my-phorest-ember (salon owner web app, Ember Octane + GraphQL; contributed, not ecomm-owned — coordinate with the owning team): ~/development/ecomm-team/repos/my-phorest-ember. Clone from git@github.com:phorest/my-phorest-ember.git if missing.
- online-voucher-service (online gift-voucher purchase and issuance, Ruby on Jets): ~/development/ecomm-team/repos/online-voucher-service. Read its CLAUDE.md before changing it. Clone from git@github.com:phorest/online-voucher-service.git if missing.
- ecommerce-spree (Online Shop: retail product storefront on Spree): ~/development/ecomm-team/repos/ecommerce-spree. Read its CLAUDE.md before changing it. Clone from git@github.com:phorest/ecommerce-spree.git if missing.
- phorest-me-backend (PHAB: online booking backend, Rails): ~/development/ecomm-team/repos/phorest-me-backend. Clone from git@github.com:phorest/phorest-me-backend.git if missing.
- memento-api-facade (Ruby gem wrapping the Memento API, used by the Rails apps): ~/development/ecomm-team/repos/memento-api-facade. Clone from git@github.com:phorest/memento-api-facade.git if missing.
- online-booking-frontend-bootstrap (Sinatra app that bootstraps the online booking frontend): ~/development/ecomm-team/repos/online-booking-frontend-bootstrap. Clone from git@github.com:phorest/online-booking-frontend-bootstrap.git if missing.
- online-bookings-widget (embeddable booking widget, webpack): ~/development/ecomm-team/repos/online-bookings-widget. Clone from git@github.com:phorest/online-bookings-widget.git if missing.
- online-booking-admin-frontend (admin UI for online booking, Rails): ~/development/ecomm-team/repos/online-booking-admin-frontend. Clone from git@github.com:phorest/online-booking-admin-frontend.git if missing.
- phorest-confirmation (appointment confirmation web app, Sinatra): ~/development/ecomm-team/repos/phorest-confirmation. Clone from git@github.com:phorest/phorest-confirmation.git if missing.
- google-booking-service (syncs booking data to Google for Maps "Book now"): ~/development/ecomm-team/repos/google-booking-service. Clone from git@github.com:phorest/google-booking-service.git if missing.
- phorest-planner (online booking planner rules engine): ~/development/ecomm-team/repos/phorest-planner. Read its CLAUDE.md before changing it. Clone from git@github.com:phorest/phorest-planner.git if missing.
- client-loyalty-service (client loyalty, Micronaut): ~/development/ecomm-team/repos/client-loyalty-service. Clone from git@github.com:phorest/client-loyalty-service.git if missing.
- api-facade (GraphQL gateway between my-phorest-ember and Memento; not ecomm-owned): ~/development/api-facade. Clone from git@github.com:phorest/api-facade.git if missing.
- phorest-desktop-ember (desktop manager app incl. retail Online Store → Orders; not ecomm-owned): ~/development/ecomm-team/repos/phorest-desktop-ember. Clone from git@github.com:phorest/phorest-desktop-ember.git if missing.

## Maintenance Repos (not synced)

Owned but in maintenance. Clone on demand into `repos/` only.

- rn-branded-app (old branded app, 467MB): git@github.com:phorest/rn-branded-app.git
- phorest-me-frontend (old online booking frontend): git@github.com:phorest/phorest-me-frontend.git
- online-bookings-ui-tests (untouched since 2018): git@github.com:phorest/online-bookings-ui-tests.git
