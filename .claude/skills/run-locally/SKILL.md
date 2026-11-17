---
name: run-locally
description: Use when starting, running or testing my-phorest-ember (the salon web app) on a Mac for a spike or demo - dev server won't start, "Port 4201 is already in use", "Cannot find module ... corepack/pnpm", Mirage logins, feature flags, "Browser timeout exceeded" in tests, "There can be only one fragment named", "Cannot return null for non-nullable field Money.amount".
---

# Running my-phorest-ember locally

## Quick start (Mirage demo data, no real API)

```bash
git -C ~/development/ecomm-team/repos/my-phorest-ember fetch origin
git -C ~/development/ecomm-team/repos/my-phorest-ember worktree add -b spike/<topic> ~/development/my-phorest-ember-<topic> origin/main
cd ~/development/my-phorest-ember-<topic>
export PATH=$HOME/.nvm/versions/node/v24.20.0/bin:$PATH   # Node 24.20.0, see .nvmrc
corepack pnpm install --frozen-lockfile
DEV_SSL=false corepack pnpm start --port 4210 --strictPort
```

Any free port works (`lsof -nP -iTCP:<port> -sTCP:LISTEN` shows who has it). `DEV_SSL=false` is always needed unless you've set up mkcert. Open `http://localhost:4210/#m=true` and log in: type the email and any password, then the PIN on the next screen.

| Email | PIN | Branch |
|---|---|---|
| phorest@demo.ie | 1111 | IE (default seed data, € amounts) |
| phorest@demo.de | 2222 | DE |
| phorest@demo.com | 3333 | all branches |

## Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `Cannot find module .../corepack/v1/pnpm/.../pnpm.cjs` | Default shell Node is too old | Put Node 24.20.0 from nvm first on PATH |
| `Port 4201 is already in use` | Another worktree's dev server | Pick another port with `--strictPort`; don't kill someone else's server |
| Real logins fail / Mirage didn't start | `USE_PROXY=true` means real dev API | Leave it unset for Mirage, or add `#m=true` to the URL (sticks per tab) |
| HTTPS / mkcert asks for sudo | Local SSL | `DEV_SSL=false` |
| Need a feature flag on | — | Every boolean flag is forced ON locally. Register new flags in `config/environment.js` `localFlags` (alphabetical, `false`); gate the entry point, not the route |
| Your `main` checkout looks out of date (`.hbs` + `.js` components) | `origin/main` has moved to `.gjs` | Always branch new worktrees from `origin/main` |
| `There can be only one fragment named "moneyFields"` | A nested fragment re-imports one its parent already imports | Import shared fragments once, in the top-level fragment |
| `Cannot return null for non-nullable field Money.amount` on a new nested type | Mirage's auto-resolver doesn't resolve nested objects on a model-less type | Add an explicit resolver for the type (e.g. `VoucherPhysicalCard: { shippingPrice, shippingAddress }`) in `app/mirage/routes/graphql-handler.js` |
| Translations | Non-English files (`de.json`, `en-us.json` …) are synced by LingoHub | Add keys to `en.json` only |
| `Browser timeout exceeded: 10s` in tests | Node runs under Rosetta, so testem launches x86 Chrome | Wrapper script `exec arch -arm64 "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" "$@"`, a copy of `testem.cjs` with `browser_paths: { Chrome: '<wrapper>' }` and `browser_disconnect_timeout: 300`, then `corepack pnpm run build:test && corepack pnpm exec ember test --path=dist/ --config-file=<copy> --filter="<module name>"` |

## Before you hand it over

- `corepack pnpm exec eslint <changed files>`, `ember-template-lint <changed hbs/gjs>`, `prettier --check`.
- `corepack pnpm exec vite build --mode development --outDir <tmp>` catches template compile errors lint misses.
- Read `CLAUDE.md` and `docs/agent-rules/` in the repo; they're specific and current.
