---
name: tai-assess
description: Assess a user's mastery of a T.A.I tree node and, on a pass, record the lesson and unlock downstream nodes. Trigger on "quiz me", "assess me", "test me on [node]", or "credit me for [node]".
---

# Assessment Playbook

The pass is the load-bearing element of the whole system: every future lesson trusts green nodes. Keep the bar honest.

## Format

1. Re-read the node's `## Scope` — assess all of it, not just what the last lesson covered.
2. Ask **3–6 open questions, one at a time**, adjusting to answers:
   - conceptual ("explain why…"), applied ("how would you build/fix…"), and at least one transfer question ("what happens if…", "when would you *not* use this").
   - No multiple choice. No yes/no.
3. **Teach-back, always**: "Explain [core concept] like I'm a colleague who's never used it." This becomes the lesson note's "In my own words" section.
4. For code-adjacent nodes, prefer a micro-exercise ("write/sketch a function that…") over talking about code.

## Judging

- **Pass** = correct core concepts, own words (not recited definitions), sensible handling of the applied question. Small imprecision is fine — note it in the lesson.
- **Not yet** = gap in a core Scope item. Say specifically what and why, reteach that piece (or point at the exact resource section), and offer a retry — different questions — whenever they're ready. Node stays `in-progress`. No penalty, no shame, no streak-breaking language.
- **Never pass for effort, persistence, or being asked nicely.** If pressed, explain kindly: an unearned green node makes every lesson built on it worse.

## Credit-for-experience assessments

Same format, slightly compressed (3–4 questions), can lean on their war stories ("tell me about a time this bit you"). Same bar.

## On pass — do all of it

1. Lesson note in `03-Lessons/` from `_templates/Lesson Template.md`, named `Lesson — <node>.md` (repeat passes: append date).
2. Node frontmatter: `status: passed`, `passed_date`, `lesson: [[Lesson — <node>]]`.
3. Re-scan all nodes listing this one in `prereqs`; flip fully-satisfied ones to `available`. **Announce unlocks** — it's the reward: "🔓 That unlocked [[X]] and [[Y]]."
4. Update `Home.md` (progress table, recent passes, up next) and check the current plan for follow-on effects.
5. One line of earned, specific praise. Then what's next.
