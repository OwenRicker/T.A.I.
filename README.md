# T.A.I — Tech-Tree Teaching Assistant

**Turn Claude into your personal tech teacher, with an Obsidian vault as your visual skill tree.**

T.A.I is an open-source framework that pairs an AI assistant (Claude) with an [Obsidian](https://obsidian.md) vault to map, plan, and track your journey through any area of tech. Instead of starting from a generic curriculum, T.A.I builds around **you**: your existing experience, the resources you already have, and the goals you actually care about.

## How it works

1. **Onboard** — Claude interviews you about your background, goals, available time, and resources (courses you own, books, hardware, subscriptions). Nothing starts from zero: skills you already have are marked *passed* from day one.
2. **Grow your tree** — Claude generates a personal tech tree in your vault: interlinked notes for every skill, from foundations up through your goal roles. Obsidian's graph view renders it as a literal branching skill tree.
3. **Plan** — You set your weekly time budget; Claude fills a planner that maps study sessions to tree nodes.
4. **Learn** — Ask Claude to teach any *available* node. It teaches using your resources and your learning style, building on what you've already passed.
5. **Pass** — When you're ready, Claude quizzes you. You demonstrate understanding by answering questions and explaining concepts back in your own words. Pass, and Claude marks the node complete, records the lesson, and unlocks the next branches.

Your vault is the single source of truth. Everything is plain Markdown — no lock-in, no database, readable forever.

## What's in this repo

| Path | What it is |
|---|---|
| `vault/` | The Obsidian vault template — copy this, open it in Obsidian, and go |
| `skills/` | Claude skills that drive onboarding, tree-building, teaching, assessment, and planning |
| `docs/SETUP.md` | Step-by-step setup for non-developers (10 minutes) |
| `docs/HOW-IT-WORKS.md` | The rules Claude follows — statuses, unlocking, assessment standards |
| `docs/PROMPTS.md` | Copy-paste prompts for every stage |
| `vault/02-Tech-Trees/Starter-Trees/` | Baseline trees: foundations, frontend, backend, data, DevOps, security |

## Quick start

**Requirements:** [Obsidian](https://obsidian.md) (free) and Claude — either the [Claude desktop app](https://claude.ai/download) (easiest) or [Claude Code](https://docs.claude.com/en/docs/claude-code) (terminal).

1. Download or clone this repo.
2. Copy the `vault/` folder somewhere permanent and rename it (e.g. `My Tech Tree`).
3. Open it in Obsidian: **Open folder as vault**.
4. Point Claude at that same folder (Claude desktop: add it as a project folder; Claude Code: `cd` into it and run `claude`).
5. Say: **"Read Start Here and onboard me."**

Full instructions, with screenshots-level detail: [docs/SETUP.md](docs/SETUP.md).

## Design principles

- **Build on what you know.** Prior experience is credited, not ignored. Your tree starts partially complete.
- **Mastery, not completion.** Nodes are passed by demonstrating understanding to Claude, not by checking a box.
- **Your resources first.** Claude teaches from the courses, books, and tools you already have before suggesting new ones.
- **Plain Markdown.** Everything is human-readable and portable. If you stop using Claude, your tree, notes, and lessons remain yours.
- **Any area of tech.** Starter trees cover the major roles, but Claude can grow a branch for anything — game dev, embedded, ML, cloud certs, a specific job posting.

## Contributing

Starter trees, skill improvements, and setup fixes are all welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
