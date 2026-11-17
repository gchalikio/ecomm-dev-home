# ecomm-team-home

One place to work on the Ecommerce team's codebase with Claude Code: every ecomm repo pulled down, skills for shaping features up, and a worked example.

## Start

```bash
git clone git@github.com:phorest/ecomm-team-home.git ~/development/ecomm-team
cd ~/development/ecomm-team
./sync          # clones missing repos into repos/, fast-forwards the rest
claude          # start sessions here, not inside a single repo
```

`./sync` needs [gitup](https://github.com/earwig/git-repo-updater) (`pipx install gitup`; Homebrew fails on macOS 26 command line tools). It only fast-forwards clean branches, and it tells you what it skipped.

## What's in it

| Path | What |
|---|---|
| `ONBOARDING.md` | The guided walkthrough Claude runs for a new teammate: setup, tour, worked example, then shaping up something of theirs |
| `GLOSSARY.md` | Systems, domain words and ways of working, in one page |
| `AGENTS.md` | The repo list (`## Other Repos`), and the instructions Claude reads first. `CLAUDE.md` imports it |
| `repos/` | The clones, gitignored. Each keeps its own history, remote and `CLAUDE.md` |
| `.claude/skills/shape-up` | The method: brief → read the code → approaches → design doc → team visual → clickable prototype → spike |
| `.claude/skills/prototype` | Building clickable prototypes that look like phorest-ecomm and my-phorest-ember, with the real tokens and copy |
| `.claude/skills/run-locally` | Running my-phorest-ember on a Mac for spikes and demos, and the setup problems that cost us time |
| `shape-ups/` | One folder per shaped-up feature. Start with `physical-gift-cards/` |
| `share/` | Standalone pages anyone can open in a browser: `handover.html` first. Regenerate with `tools/export-pages` |

For how the repos wire together, ask for `ecomm:tress`. It's the `ecomm` plugin from the `phorest/claude` marketplace, and `.claude/settings.json` here prompts you to install it the first time you run `claude` in this folder. This repo doesn't copy that map; it points at it.

## Adding a repo

Add a line under `## Other Repos` in `AGENTS.md`, in the same format, and run `./sync`.

## Shaping up something new

Open Claude here and say "shape up <the Notion link>". The `shape-up` skill takes it from there, and the result goes in `shape-ups/<topic>/`.
