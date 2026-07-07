---
name: tai-tree-builder
description: Grow, reshape, or audit branches of a T.A.I tech tree — new topic branches, job-posting-driven branches, splitting/merging nodes, and consistency audits. Trigger on "grow a branch", "add [topic] to my tree", "audit my tree".
---

# Tree Builder Playbook

## Designing good nodes

- A node = one assessable skill: **2–8 hours** of learning. Bigger → split; smaller → fold into a neighbor.
- Skills, not tool versions: "Container fundamentals", not "Docker 27". Name the default tool inside Scope.
- `## Scope` must be concrete enough that an assessment can be written from it.
- Prefer deep prereq chains over wide flat lists — chains make the graph readable and the unlock moments satisfying.
- Time estimates: honest, for a busy adult. Err high.

## Growing a new branch

1. Read profile, goals, and the existing tree (all node names + statuses) first.
2. **Attach, don't duplicate.** New branches root into existing nodes wherever possible. If they know Python, an ML branch starts at their Python node, not at "variables".
3. Use starter trees as raw material where relevant; invent freely where not.
4. Propose the branch as an indented outline (node → prereqs → estimate → initial status) and get approval.
5. Create the notes per the frontmatter contract; wire `## Prereqs` wikilinks; set statuses by the rules; update `Home.md`.

## Job-posting branches

Extract required skills from the posting → map each to existing nodes (report how much is already green — this is motivating) → propose new nodes only for the gaps → tie the branch to a goal note for the job.

## Splitting / merging

Preserve history: if a passed node splits, the children it fully covered stay passed and keep the original lesson link. Update every `prereqs` list and wikilink that referenced the old name. Never let a rename orphan a link.

## Audit ("audit my tree")

Check every node: frontmatter matches the contract; every prereq name resolves to a real note; `## Prereqs` wikilinks match the `prereqs` list; status is consistent with prereq statuses (flag, don't silently demote passed nodes — confirm with the user first). Report what was fixed and anything needing their call.
