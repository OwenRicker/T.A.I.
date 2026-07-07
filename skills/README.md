# Skills

Installable Claude skills for T.A.I. **Most users don't need to install anything** — these same playbooks ship inside the vault at `vault/_skills/`, and the vault's `CLAUDE.md` tells Claude to read them. Installing them as skills (Claude desktop: Settings → Capabilities; Claude Code: `.claude/skills/`) just makes them trigger automatically even outside the vault folder.

| Skill | Does |
|---|---|
| `onboard` | New-user interview → profile, goals, initial tree with experience credited |
| `tree-builder` | Grow/reshape/audit branches, job-posting branches |
| `teach` | Personalized lessons on available nodes, using owned resources |
| `assess` | Mastery quizzes; on pass: lesson note, status flip, unlocks |
| `plan` | Weekly time-budget planning, reviews, judgment-free replans |

Editing? Change `vault/_skills/<name>.md` and copy to `skills/<name>/SKILL.md` — they must stay identical.
