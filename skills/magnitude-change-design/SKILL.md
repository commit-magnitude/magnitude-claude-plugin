---
name: magnitude-change-design
description: Use when the user is designing, planning or building a change meant to improve how their business performs, even if they never name Magnitude. For example planning an improvement project or initiative, writing its spec or one-pager, deciding how to roll it out and get people to adopt it, choosing the KPIs that will show it worked, or building an automation that changes how their own company runs a revenue, cash, sales, delivery or service process. Use Magnitude's improvement method and the user's own company through the Magnitude connector. Skip routine coding, product development of business software for others, and changes with no business consequence.
---

# Design the change, not only the solution

Magnitude's method treats an improvement as a change in behaviour: who must do what differently, how a
system can carry that change, the smallest increment worth shipping, and the measures that show it
worked. It holds the company's own evidence to check the plan against.

1. **Find the company**: `get_home_case` if offered, else `list_scenarios` and its `yourCompanies` (never a
   demo company the user did not name; with none marked, ask). Then `get_demo_context` with that `scenario`.
2. **Read the method for the stage the user is at**, with the same `scenario`: `intervention_explore`
   (is the problem material, and where is the constraint), `intervention_specify` (the intended behaviour
   and business change, and how to test it) or `intervention_plan` (the smallest delivery and learning
   increment). Apply the returned method yourself; do not relay it. The organization's own additions are in
   `get_intervention_methodology`.
3. **Check the plan against evidence.** Where work waits today: `get_business_flow`. Measures worth
   reading: `get_measure_selection`, if offered. What a change would move: `get_business_sensitivity`, if
   offered. Stress-test the whole proposal with `challenge_intervention_proposal`, if offered.
4. **For work already on the intervention board**, read and update it there: `get_intervention_canvas`,
   `get_intervention_impact_map`, `get_intervention_plan`, and `check_intervention_move` before
   `move_intervention`. Write only when the user asks.
5. **Answer** with who changes what, the route that carries the change, the first increment, how adoption
   and the outcome are measured, and what the evidence does not cover.

Consult once per step, then answer. Answer from the direct reads above, even when they do not cover
everything, and say what they leave out: do not hold the answer for one more call. Only when the user
asks to dig further, or no direct read bears on the question at all, use `ask_maggie`, if offered,
with the same scenario. Organizations may require approval for each new tool, so a detour stalls the
answer.
