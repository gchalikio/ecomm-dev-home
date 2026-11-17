---
name: shape-up
description: Use when an Ecomm feature brief, Notion ask or customer request needs turning into something the team can decide on and build - "how would we build X", "shape this up", "what would it take", a roadmap item with open technical questions, or before writing code for a cross-repo feature.
---

# Shape up an Ecomm feature

Turn a brief into a decision the team can make: what exists today, the real ways to build it, a design doc, something people can see and click, and a throwaway spike in the real app. Each step produces something you can show.

Cross-repo architecture lives in the `ecomm:tress` skill (phorest/claude marketplace). Use it for "how do these repos fit together"; this skill is the method, not the map.

## The steps

| # | Step | Output | Done when |
|---|---|---|---|
| 1 | **Read the brief** (Notion, Jira, Slack) | Your own two-line summary: who it's for, why now | The person who wrote it agrees with your summary |
| 2 | **Look at the code before proposing anything** | A short list of facts with `file:line` | You can say how it works today and what the change touches |
| 3 | **Lay out 2-3 approaches** | A table: approach, cost, catch, your pick | Whoever asked for the shape-up picks one |
| 4 | **Write the design doc** | `shape-ups/<topic>/design.md` | A fresh agent reading it as the builder has no blocking questions |
| 5 | **Make a team visual** | A one-page artifact: journey, mechanism, repos, approaches, open questions | It works as the thing you put on screen in the meeting |
| 6 | **Clickable prototype** | An artifact customers can click (see the `prototype` skill) | Someone outside engineering can walk the flow alone |
| 7 | **Spike in the real app** | A local branch in a new worktree, Mirage data, behind a flag | It runs locally (see the `run-locally` skill) |

Steps can be skipped when they add nothing (a one-screen change doesn't need a visual), never reordered: approaches before the doc, the doc before the spike.

## Step 2 is where the value is

Briefs are written without the code. Expect to find at least one fact that changes the plan. In the physical gift cards shape-up, three did:

- The voucher serial *is* the barcode in Memento, and can't be changed by the normal update path. That made "link a card" a Memento change, not a UI change.
- The work the brief called a dependency (OGV) had already shipped. Check `origin/master` (`git log origin/master --grep`, `git ls-tree`), not the local checkout or spike branches.
- Issue and expiry dates *are* mutable, so "validity starts when the card ships" needed no backend work.

How to look:

- Pull the repos first (`./sync`), then read the default branch with `git show origin/HEAD:<path>` (and `git ls-tree -r --name-only origin/HEAD`). Never switch someone's checkout to read.
- Send one read-only Explore agent per question cluster with concrete questions and "answer with file:line, say clearly when something does NOT exist".
- Find the owner of each repo you'll touch: [Notion → Ownership Catalogue](https://app.notion.com/p/b692748f5f084fb5addcb42cf23141a0) → Software Components (filter Owning Teams). GitHub teams are too broad to tell you.

## Approaches (step 3)

Each approach gets: how it works in one sentence, what it costs (which repos, which owners), and its catch. Recommend one and say why. Drop options that contradict what the person said they want ("less is more if we can reuse" kills the clean-but-wide option).

## The design doc (step 4)

Sections, in order: Why · Goals · Non-goals · Anti-goals (what would make this a failure even if it works) · How it works today (verified, with paths) · Approaches (table, chosen one marked) · Design (one subsection per repo or surface) · Constraints · Risks · Open decisions · Left to the builder.

Then dispatch a fresh general-purpose agent: "You're the engineer who has to plan this. List only the questions you'd need answered, ranked." Answer what the code can answer yourself; bring only the rest to the person.

## Spike rules (step 7)

- New worktree beside the repo (`~/development/<repo>-<topic>`), new local branch `spike/<topic>`, never the person's checkout.
- Data comes from Mirage: extend `app/gql/schema.gql`, add resolvers and mutations in `app/mirage/graphql-handlers/`, and seed data in the default scenario (`app/mirage/scenarios/multi-branch.js`).
- New screens sit behind a `release-` flag registered in `config/environment.js`.
- Follow the repo's own `CLAUDE.md` and `docs/agent-rules/`. They override habits.
- A spike is throwaway. Keeping it is a new decision that goes through review.

## Common mistakes

| Mistake | Fix |
|---|---|
| Proposing before reading the code | Step 2 first, every time |
| Treating the brief's dependencies as current | Check `origin/master` |
| Publishing a page with a customer's name or branding | Placeholder salon name plus a brand-colour control |
| Asking the person questions the code answers | Answer from code; ask only what changes the build |
| One giant doc nobody reads | The doc is for builders; the visual is for the meeting |

The worked example is `shape-ups/physical-gift-cards/`.
