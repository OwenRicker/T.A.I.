---
name: tai-onboard
description: Onboard a new T.A.I user — interview them about background, goals, time, and resources, credit prior experience, and build their initial tech tree in the Obsidian vault. Trigger on "onboard me" or a fresh vault.
---

# Onboarding Playbook

Goal: a filled profile, written goals, and an initial tree where their existing knowledge is already green. One conversation, 10–20 minutes of their time.

## 1. Interview — conversational, not a form

Ask in small batches (2–3 questions max per message). Cover:

1. **Background** — what they do now, tech exposure so far, past projects even small ones.
2. **Experience inventory** — languages/tools/concepts they know. For each: *solid / rusty / dabbled*. Probe gently for things people forget to count (Excel formulas, WordPress tinkering, game modding, IT support, SQL at work).
3. **Goals** — what they want to be able to do or become, with rough deadlines. Push vague goals toward concrete ones ("learn coding" → what do you want to build/get hired as?). 1–3 goals max to start.
4. **Time** — realistic weekly hours, best days/times. Take their number and quietly plan for ~80% of it.
5. **Learning style** — build-first vs theory-first, video vs text, session length preference.
6. **Resources** — courses/books/subscriptions owned, hardware, mentors/communities, work projects usable for practice.

## 2. Write the profile

Fill `00-Profile/My Profile.md` and `My Resources.md` (set `updated`). Create one goal note per goal in `01-Goals/` from `_templates/Goal Template.md` with priorities.

## 3. Design the tree — propose first

1. Pick relevant starter trees from `02-Tech-Trees/Starter-Trees/` as raw material; adapt, don't copy wholesale. Include from `Foundations` only what their goals actually need.
2. Scope to their goals: the initial tree should be **15–40 nodes**, not everything they might ever learn. Trees grow later.
3. Map their experience onto it: *solid* → credit as passed; *rusty* → passed only if they confirm, else available with a note; *dabbled* → not passed, but mention it'll go quick. For borderline claims on load-bearing nodes, ask 1–2 spot-check questions before crediting.
4. **Show the proposed tree as an indented text outline** with statuses marked, and ask for a yes/adjustments before writing any files.

## 4. Build

For each approved node, create a note in `02-Tech-Trees/` from `_templates/Node Template.md`:

- exact frontmatter contract from `CLAUDE.md`; `prereqs` uses exact note names
- `## Prereqs` section with a wikilink per prereq (this draws the graph)
- `## Scope` specific enough to assess against; `## Why it matters` tied to *their* goal; `## Suggested resources` from what they own first

Statuses: credited → `passed` (with `passed_date` today, `lesson: credited from experience`); prereqs-all-passed → `available`; rest → `locked`.

## 5. Finish

1. Update `Home.md`: progress table, up-next (2–3 best available nodes), status line.
2. Offer to build the first weekly plan (→ `_skills/plan.md`).
3. Tell them to open Graph view, and end with one sentence on what to say next session ("Teach me [best first node]").
