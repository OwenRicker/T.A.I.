# Setup Guide

Ten minutes, no coding required. You'll install two free apps, copy one folder, and send one message.

## 1. Install Obsidian

Obsidian is a free note-taking app that displays your tech tree as a visual graph.

1. Download from [obsidian.md](https://obsidian.md) and install.
2. Open it once so it finishes first-run setup. You can skip the tutorial.

## 2. Get Claude

Pick one — the desktop app is easiest:

**Option A — Claude desktop app (recommended for most people)**
1. Download from [claude.ai/download](https://claude.ai/download) and sign in.
2. You'll need a plan that supports file/folder access (Cowork mode).

**Option B — Claude Code (for terminal users)**
1. Follow the install instructions at [docs.claude.com/en/docs/claude-code](https://docs.claude.com/en/docs/claude-code).

## 3. Create your vault

1. Download this repo: green **Code** button → **Download ZIP** → unzip. (Or `git clone` it.)
2. Copy the `vault` folder to somewhere permanent, like `Documents`, and rename it — e.g. `My Tech Tree`. **Copy it out** — don't work inside the downloaded repo, so you can update the repo later without touching your data.
3. In Obsidian: **File → Open folder as vault** (on the vault picker screen: **Open folder as vault**) and choose your copied folder.
4. When asked about trusting the vault, choose **Trust author and enable plugins** (the vault ships with no third-party plugins; this just enables core ones like Graph view).

## 4. Connect Claude to your vault

**Claude desktop app:** open Cowork, and when it asks which folder to work in, select your vault folder (e.g. `My Tech Tree`). Do this each session — Claude reads the vault's `CLAUDE.md` automatically and will know the rules.

**Claude Code:** open a terminal, `cd` into your vault folder, run `claude`.

## 5. Onboard

Send this message:

> Read "Start Here" and onboard me.

Claude will interview you — background, goals, time, resources — then build your personal tech tree. When it's done, open Obsidian's **Graph view** (ribbon icon on the left, or Ctrl/Cmd+G) to see it.

## 6. Daily use

Start each session by pointing Claude at the same vault folder, then just talk:

- **"What should I work on today?"** — Claude checks your planner and tree.
- **"Teach me [node name]."** — a lesson built on what you've passed, using your resources.
- **"Quiz me on [node name]."** — pass and the tree updates itself.
- **"I have 5 hours this week, plan it."** — planner refresh.

More prompts: [PROMPTS.md](PROMPTS.md).

## Recommended Obsidian settings (optional, 2 minutes)

- **Graph view → Groups**: add a group with query `["status":"passed"]` colored green, `["status":"available"]` blue, `["status":"locked"]` gray, `["status":"in-progress"]` yellow. Your tree now shows progress at a glance.
- **Settings → Core plugins**: make sure **Graph view**, **Backlinks**, and **Templates** are on (they are by default).
- Optional community plugin: **Dataview** enables the auto-updating tables in `Home.md`. Not required — Claude maintains the manual lists either way.

## Troubleshooting

- **Claude doesn't seem to know the rules** → make sure you connected the *vault folder itself* (the one containing `CLAUDE.md` and `Start Here.md`), not a parent folder.
- **Graph looks like a hairball** → in Graph view settings, turn off "Existing files only", and filter with `path:02-Tech-Trees`.
- **A node seems wrongly locked/unlocked** → just tell Claude; it will re-check prerequisites and fix the frontmatter.
