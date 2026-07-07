# How T.A.I Works

The mechanics behind the vault. Claude follows these rules (they're encoded in `vault/CLAUDE.md` and the skills); this page explains them to humans.

## The tech tree

Every skill is a note in `02-Tech-Trees/`. Notes link to their prerequisites with a `prereqs` list and a wikilink, which is what makes Obsidian's graph render a branching tree.

Each node's frontmatter:

```yaml
---
type: node
tree: Frontend
status: available   # locked | available | in-progress | passed
level: 2            # depth from the tree root, for layout/ordering
prereqs: ["HTML & CSS Fundamentals"]
passed_date:
lesson:             # link to the lesson note once passed
time_estimate: 4h
---
```

### Status rules

- **locked** — one or more prereqs not yet passed. Claude won't teach locked nodes (but will explain what unlocks them).
- **available** — all prereqs passed. Ready to learn.
- **in-progress** — a lesson has started but the assessment isn't passed.
- **passed** — assessment passed, or credited from prior experience during onboarding.

Only Claude changes statuses, and only through these transitions. When a node is passed, Claude re-scans nodes that list it as a prereq and flips any that are now fully unlocked to `available`.

## Credit for prior experience

During onboarding, Claude maps what you already know onto the tree and marks those nodes `passed` with `passed_date` set to the onboarding date and `lesson: credited from experience`. If you claim something borderline, Claude may ask a couple of check questions first — the tree should reflect real knowledge, or the lessons built on it will wobble.

## Lessons

Teaching happens in chat; the artifact is a lesson note in `03-Lessons/` created when you **pass**. It contains: the node, date, a summary of what was covered, your own explanation of the concept (captured during assessment), and pointers into your resources for review. Lesson notes link back to their node, so your graph accumulates a visible learning history.

Claude teaches by:

1. Reading your profile (learning style, experience) and the node's prereq lessons.
2. Checking `00-Profile/My Resources.md` and using what you own first.
3. Explaining, giving examples, and assigning a small hands-on exercise where the topic allows.

## Assessment ("passing" a node)

Say "quiz me" (or Claude offers when a lesson feels complete). A pass requires **mirrored understanding**, not multiple-choice luck:

- 3–6 open questions, at least one applied ("what would happen if…", "how would you build…").
- You must explain the core concept **in your own words** — Claude asks you to teach it back.
- Wrong or shaky answers → Claude reteaches that part and re-asks differently. No penalty; this isn't school.
- Claude does not hand out passes for effort. If it's not solid, the node stays `in-progress` with a note on what to review.

On pass: lesson note written, node → `passed`, downstream nodes unlocked, `Home.md` progress updated, planner updated.

## The planner

`04-Planner/` holds weekly plans. You tell Claude your time budget ("6 hours this week, mostly evenings") and it schedules sessions against available/in-progress nodes, respecting the node `time_estimate`s and your goal priorities. Each session line links to its node; done sessions get checked off. Claude reviews slippage without judgment and replans.

## Growing new branches

Ask for anything: "add a branch for game development with Godot", "grow a branch toward this job posting: …". Claude:

1. Designs the branch, connecting it to existing passed/available nodes rather than duplicating them (a new branch on an existing trunk, not a new tree).
2. Shows you the proposed node list before writing files.
3. Creates the nodes, wires prereqs, and updates the tree map note.

Starter trees in `02-Tech-Trees/Starter-Trees/` are references — Claude copies and adapts relevant parts into *your* tree during onboarding rather than dumping all of them on you.

## Files Claude maintains vs. files you own

Claude maintains: node frontmatter/statuses, lesson notes, planner, `Home.md` dashboards, tree maps.
You own (Claude edits only when you ask): `My Profile.md`, `My Resources.md`, `01-Goals/`.
Everything is Markdown — you can hand-edit anything, and Claude will treat the files as truth next session.
