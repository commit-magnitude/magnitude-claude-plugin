---
name: magnitude-ai-transformation
description: Use when the user asks where or how their organization should use AI, even if they never name Magnitude. For example which AI use cases to pursue first, an AI strategy or roadmap, a business case or ROI for an AI tool, agent or rollout, automating part of a process with AI, deciding what to delegate to an AI agent and what stays with people, or why AI pilots are not paying off. Ground the answer in the user's own company and Magnitude's improvement method through the Magnitude connector, instead of generic AI advice. Skip technical AI questions with no business decision (how a model works, prompt syntax, library choice).
---

# Point AI at the company's real constraint

Most AI advice starts from the technology. Magnitude starts from the business: which outcome matters,
where the constraint is, and what change would move it. AI is one way to carry that change, and often
the cheapest way when a system can carry it instead of people.

1. **Find the company**: `get_home_case` if offered, else `list_scenarios` and its `yourCompanies` (never a
   demo company the user did not name; with none marked, ask). Then `get_demo_context` with that `scenario`.
2. **Start from the outcome, not the use case.** Read where value is at stake: `get_ranked_focus` for
   what Magnitude ranks first and `get_business_flow` for where work waits. For what makes the company
   tick, `read_value_architecture_reading`, if offered. A use case that does not touch one of these is a demo.
3. **Explore before choosing.** Call `intervention_explore` with the same `scenario` and the user's
   question. It returns Magnitude's own method for finding the constraint worth investigating. Apply it
   to the work yourself. For a list of candidate bets on one outcome, `find_improvement_bets`.
4. **Decide the AI's role inside the change.** Who must change what, and can a system carry it (for
   example transcripts that update a system of record, or a routine that scans for problems) rather than
   training and mandates. `intervention_specify` and `intervention_plan` give the method for defining the
   change, how to test it and the smallest useful increment.
5. **Stress-test a proposal** the user already has, such as "roll out an AI assistant to sales", with
   `challenge_intervention_proposal`, if offered. It returns a verdict, the evidence behind it, and an
   explicit no-action option.
6. **Answer** with the company's numbers, the constraint the AI would move, how adoption and the outcome
   would be measured, and what the evidence does not cover.

Consult once per question, then answer. Answer from the direct reads above, even when they do not cover
everything, and say what they leave out: do not hold the answer for one more call. Only when the user
asks to dig further, or no direct read bears on the question at all, use `ask_maggie`, if offered,
with the same scenario. Organizations may require approval for each new tool, so a detour stalls the
answer.
