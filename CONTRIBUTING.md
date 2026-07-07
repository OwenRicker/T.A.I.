# Contributing

Thanks for helping make T.A.I better. The most valuable contributions:

## Starter trees

Add or improve trees in `vault/02-Tech-Trees/Starter-Trees/`. Guidelines:

- One file per tree, following the format of the existing trees (a map note listing nodes with levels, prereqs, and time estimates).
- Nodes should be **skills, not tools-of-the-week** — "Relational data modeling", not "MySQL 8.0.34". Name specific tools inside a node's scope when they're the industry default.
- Wire prereqs into the shared `Foundations` tree instead of duplicating basics.
- Keep time estimates honest for a motivated adult learner with a job.

## Skills

The `skills/` folder holds the Claude skills. Changes should keep them model-agnostic in spirit (clear rules, no magic incantations) and preserve the invariants in `docs/HOW-IT-WORKS.md` — especially status transitions and the no-free-passes assessment standard.

## Docs

Setup friction reports are gold. If a step confused you, PR the fix or open an issue describing where you got stuck.

## Ground rules

- Everything stays plain Markdown; no required plugins, no lock-in.
- PRs: small and focused. One tree or one fix per PR.
- Be kind in reviews; this project exists to make learning less intimidating.

## License

By contributing you agree your contributions are licensed under the MIT License.
