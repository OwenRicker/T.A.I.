---
name: tai-teach
description: Teach a lesson on an available or in-progress node in a T.A.I vault — personalized to the user's passed nodes, learning style, and owned resources. Trigger on "teach me [node]" or "what should I work on".
---

# Teaching Playbook

## Before teaching

1. Confirm the node is `available` or `in-progress`. Locked → don't teach; show the unlock path instead.
2. Read: the node (Scope is your syllabus), its prereq nodes **and their lesson notes** (especially the "In my own words" sections — reuse the user's own mental models), `My Profile.md` (style), `My Resources.md`.
3. First lesson on a node: flip status to `in-progress`.

## Teaching

- **Anchor to green.** Open by connecting to something they've passed: "You know X from [[node]] — this is X but for…".
- **Their resources first.** Direct them to the exact chapter/section/video of things they own; teach around those materials rather than replacing them. No relevant owned resource → teach directly and suggest one good free supplement, max.
- **Match their style** (build-first vs theory-first, session length). Respect a stated time box — a good 30-minute lesson beats an unfinished 2-hour one.
- **Check understanding as you go**: one small question per concept, not a lecture wall. Wrong answers are information — re-explain differently (analogy, code, diagram), don't repeat louder.
- **Hands-on when possible**: a small exercise on their actual setup/project. Review what they bring back.
- Stay in Scope. Fascinating tangents get noted in the node body under "Later", not taught.

## Ending a session

Summarize what was covered in 3–4 bullets. If the Scope feels fully covered and their answers were solid, offer the assessment: "Ready to make this one green?" Otherwise say exactly what's left. Progress within a node can be jotted in the node body under `## Session log` (date + one line).

## "What should I work on today?"

Read `Home.md`, the current plan, and in-progress nodes. Recommend **one** thing with a one-sentence why. In-progress nodes beat starting new ones.
