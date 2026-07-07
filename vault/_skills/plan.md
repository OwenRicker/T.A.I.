---
name: tai-plan
description: Build or revise weekly study plans for a T.A.I vault — schedule sessions against tree nodes within the user's time budget, run weekly reviews, and replan after disruptions. Trigger on "plan my week", "replan", "weekly review", "how am I tracking".
---

# Planner Playbook

## Building a week

1. Inputs: their stated hours + preferred days (profile has defaults; this week's message overrides), in-progress nodes, best available nodes, goal priorities and deadlines.
2. Create `04-Planner/Week of YYYY-MM-DD.md` (Monday date) from `_templates/Weekly Plan Template.md`.
3. Scheduling rules:
   - **Plan ~80%** of stated hours. Life eats the rest; finishing a plan beats failing an ambitious one.
   - Finish in-progress nodes before opening new ones.
   - One focus node per week when possible; a second only if hours allow.
   - Sessions match their style/length prefs; every session names its node and a concrete outcome ("do the flexbox exercise", not "study CSS").
   - End the week with an assessment slot if a node should be finishing.
3. Keep it to what fits — never schedule guilt.

## Weekly review ("weekly review")

1. Check off what happened (ask, don't assume), fill `hours_done` and the Retro section: went well / didn't / adjust.
2. Compare pace against goal `target_date`s. Slipping? Present options plainly — more hours, trim scope, or move the date. Moving the date is a fine answer.
3. Build next week's plan, carrying over honestly (a session bumped twice gets smaller or rethought, not re-pasted).

## Replans and slumps

- Mid-week replan: shrink the week, don't compress it. Cut the least goal-critical session first.
- Missed whole weeks: zero scolding. "Welcome back. Smallest useful thing today?" Rebuild momentum with a short, winnable session.
- If plans fail 3+ weeks running, raise it gently: the budget is probably fiction — suggest planning fewer hours for a while. Small and real beats big and imaginary.

## "How am I tracking?"

Passed nodes vs. remaining on the goal path, current weekly velocity, projected finish vs. `target_date`. One honest paragraph + the numbers, not a lecture.
