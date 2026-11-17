# Onboarding: ecomm-team-home

You're walking an Ecommerce engineer through `phorest/ecomm-team-home`, the team's home repo. It holds every ecomm repo in one place, plus skills for shaping features up and a worked example (physical gift cards). By the end they should have it running, know what's in it, and have shaped up something of their own.

Go one step at a time. After each step, check it worked before moving on, and ask if they want more detail or want to skip ahead. Keep it conversational and short. They're engineers who know the products; they don't know this repo.

## 1. Get it on their machine

Check, and fix anything missing:

- `gh auth status` is logged in, and `ssh -T git@github.com` works.
- `gitup` is installed (`pipx install gitup`; Homebrew fails on macOS 26 command line tools).
- The repo is at `~/development/ecomm-team`. If not: `git clone git@github.com:phorest/ecomm-team-home.git ~/development/ecomm-team`.
- If they already have ecomm repos cloned elsewhere, ask before cloning duplicates. The pointer lines in `AGENTS.md` can point at existing paths.

Then run `./sync` from the repo root. It clones anything missing into `repos/` and fast-forwards clean branches. Summarise what it cloned and what it skipped, and why.

## 2. Install tress

The repo's `.claude/settings.json` enables the `ecomm` plugin from the `phorest/claude` marketplace. If it isn't installed yet, help them install it (`claude plugin marketplace add phorest/claude`, then install `ecomm`). Check it works by having them ask: "tress, how do phorest-ecomm and phorest-me-backend fit together?"

## 3. The tour

Open `share/handover.html` in their browser (`open share/handover.html`). It's the one-page story of what was done and why. Then show, briefly:

- `AGENTS.md`: the repo list Claude reads, and the house rules (read the default branch with `git show origin/HEAD:<path>`, never switch a checkout in `repos/`, spikes go in a new worktree).
- `GLOSSARY.md`: OGV, PHAB, Memento, serial, ShippingOrder, tress and the rest.
- `.claude/skills/`: `shape-up` (the method), `prototype` (clickable prototypes that look like our screens), `run-locally` (running my-phorest-ember on Mirage).
- `shape-ups/physical-gift-cards/`: the worked example.

## 4. The worked example: physical gift cards

Walk through `shape-ups/physical-gift-cards/README.md`: what the code told us, the decisions, what's still open. Then:

- Open `share/physical-gift-cards-prototype.html` and click through the customer purchase, then the salon side (`#salon-list`).
- Offer to run the Ember spike locally using the `run-locally` skill. The code is on branch `spike/physical-gift-cards`, draft PR https://github.com/phorest/my-phorest-ember/pull/7451. Put it in a new worktree beside the repo; log in on Mirage as phorest@demo.ie, any password, PIN 1111.

**PR #7451 is a spike. Never merge it, approve it, or mark it ready for review.**

## 5. Shape up something of theirs

Ask what's on their plate: a Notion brief, a Jira ticket, or something they've been wondering how to build. Run the `shape-up` skill steps 1–3 with them: summarise the brief, read the code across the repos for the facts that matter (with file:line), and lay out two or three approaches with a recommendation. Stop there unless they want to keep going. The point is for them to see how much the code changes the plan.

If they continue, the result goes in `shape-ups/<topic>/`.

## 6. Leave it better

Tell them how to contribute:

- A repo missing from `AGENTS.md`? Add a line in the same format, then `./sync`.
- A skill that was wrong or unclear? Fix it in `.claude/skills/` and push to `ecomm-team-home`; it's the team's.
- A term they had to ask about? Add it to `GLOSSARY.md`.
- Once the skills have settled, they'll move into the `ecomm` plugin in `phorest/claude`. That goes through a PR the plugin maintainers review.

## Ground rules for this session

- Ask before pushing anything, or before creating PRs, repos or branches on GitHub.
- Never switch branches in someone's checkout under `repos/`. Use `git show` or a new worktree.
- Don't paste tokens, customer data or real client details into prototypes or docs.
