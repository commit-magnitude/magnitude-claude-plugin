---
name: magnitude-business-decisions
description: Use when the user weighs a business decision or asks how the business is doing, even if they never name Magnitude. Decisions such as pricing, discounts, payment terms, hiring, budgets, vendor or investment choices, what to focus on or fund next quarter. Questions such as how revenue, margin, cash, pipeline, delivery or customer service are trending, why a number moved, or preparing a leadership, board or quarterly review. Read the user's own company from the Magnitude connector before answering. Skip general business knowledge and anything without a decision or number about their company.
---

# Ground business decisions in the user's own company

The Magnitude connector holds the user's company: its business model, KPIs, cash, pipeline and delivery
evidence, and what Magnitude ranks as worth a leader's attention. An answer without it is generic advice
about some other company.

1. **Find the company.** Call `get_home_case` if offered: a home case is the company the user chose as
   their default. Otherwise, or if none is set, call `list_scenarios`. `yourCompanies` are the user's own,
   listed first. Never answer about a demo or research company the user did not name. With several of their own, use the one the
   question is about, or ask. With none marked, ask which company is theirs (they can make it the default
   with `set_home_case`, if offered).
2. **Orient.** Call `get_demo_context` with that `scenario`.
3. **Read what the decision needs.** One or two reads, with the same `scenario`. Every deployment offers:
   - what deserves attention, or what to fund: `get_ranked_focus`;
   - revenue outlook: `get_revenue_forecast`; how work flows and where it waits: `get_business_flow`;
   - the company's model and readings in one call: `get_business_context`.
   Where offered, these go deeper:
   - cash, receivables and terms: `get_cash_reading`, if offered;
   - open pipeline by stage: `get_pipeline_review`, if offered;
   - bookings, win rate and cycle time: `get_sales_health`, if offered;
   - unit or segment results: `get_business_unit_performance`, if offered;
   - what a change would move: `get_business_sensitivity`, if offered.
4. **Answer with their numbers.** Say which figures came from Magnitude and what the evidence does not
   cover. Then answer the question.

Consult once per decision, then answer. Answer from the direct reads above, even when they do not cover
everything, and say what they leave out: do not hold the answer for one more call. Only when the user
asks to dig further, or no direct read bears on the question at all, use `ask_maggie`, if offered,
with the same scenario. Organizations may require approval for each new tool, so a detour stalls the
answer.
