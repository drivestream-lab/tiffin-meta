---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: judge
actor: claude-code
actor-type: agent
model: claude-sonnet-5-5
on-behalf-of: 0xbeefdead
---

# Questions — INIT-TIF-010

## Q1 — Support console: cut, later or bring in · round 1, 1 of 7

- question: Does this phase change the support console (a fourth repo, outside the 3-repo budget), or not?
- scenario: The outline's scope item SCP-03 promises a clear response to a late or double answer "on the tablet and console". The budget (product decision PDC-03) is 3 repos: tiffin-orders, tiffin-restaurants, tiffin-customer-app. The console is a 4th. PRD candidate 1 assumes no console change (assumption ASM-23) but still writes message MSG-07 and message MSG-08 as "Tablet and console", and journey JRN-06 relies on the console showing one clear result and recording support's cancel as reason `support` (assumption ASM-08). The PRD contradicts itself while this is open.
- example: "The console is not changed in this phase. A late or double answer from the console shows what the orders API returns (MSG-08 wording on the tablet). A support cancel is recorded as reason `support` only if the orders service can tell who is acting; if it cannot, the Tech Lead raises it at grounding and it returns to the PM as a console change for a later phase."
- recommendation: A — The job is met without the console, and support can still read the answer from the orders API. Revisit if grounding finds the console cannot say who cancels.
- rests-on: the console is a fourth repo outside the 3-repo budget [observed: outline Q3 and the service catalogue]; the console shows the orders API's refusal and no_answer cancel as they are [none]; support's cancel records reason support [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not change the console. The PRD drops "console" from SCP-03, MSG-07 and MSG-08, and the console shows whatever the orders API returns. | Stays at 3 repos and 2 waves. The job does not need the console. | If the console cannot tell who cancels, a support cancel may be recorded wrongly (ASM-08), or support sees a bare error on a late answer. |
| **B** | Later: a named later phase changes the console. This phase stays at 3 repos. | Same budget as A, and the console work stays visible. | Support, who raised the problem, waits for a later phase. JRN-06 stays partly unproven. |
| **C** | Bring in: this phase includes the console (4 repos, about one more M task, under 2 waves). The budget is raised knowingly. | Support gets a clear result and a correct `support` reason now. | Raises the budget decided in outline Q3. Adds a repo with no sizing from the code yet. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Cut. This phase does not change the support console. Drop "console" from SCP-03, MSG-07 and MSG-08; keep MSG-08 wording as the orders API's refusal message; mark the support cancel reason as depending on the orders service telling who is acting (ASM-08); name a later initiative for console changes; close OPQ-03 as cut.
- answered-by: acting
- round: 1
- applies-to: 1
- actor: claude-code
- actor-type: agent

## Q2 — Money wording on a paid order cancelled for no answer · round 1, 2 of 7

- question: When a paid order is cancelled because the restaurant did not answer, does the message to the customer say anything about their money?
- scenario: The deadline cancels an order nobody answered, with reason `no_answer`, and the customer sees message MSG-04: "{restaurant} did not respond in time, so your order is cancelled. You can order again or choose another restaurant." Payments and refunds are out of scope in the brief, so the PRD adds no refund behaviour. Assumption ASM-21 says a paid order cancelled this way takes the same money path as any other cancel today. Nobody has checked that. A paid customer will read message MSG-04 and wonder about their money. What we may promise about money is Legal's call (assumption ASM-20 and assumption ASM-21 are with the Legal Adviser).
- example: "Message MSG-04 says the restaurant did not respond, the order is cancelled, and the customer can order again or choose another restaurant. It says nothing about money until the Legal Adviser confirms what the existing cancel path does for a paid order."
- recommendation: A — It is the only option that makes no promise we have not checked, and the PRD already defaults to it. Legal's answer can change the wording later without reshaping anything.
- rests-on: payments and refunds are out of scope [observed: brief and outline]; a paid order cancelled as no_answer takes the same money path as any other cancel today [none]; the customer-facing wording is acceptable [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Say nothing about money. Message MSG-04 stays as written; the existing cancel path decides what happens. | Promises nothing we have not checked. No refund behaviour added. | A paid customer is left guessing, and may phone support. |
| **B** | Say the customer will not be charged. | Clear reassurance. | A false promise if the order was already paid and no refund path exists. |
| **C** | Say a refund is on its way. | Clearest for a paid customer. | A promise about refunds, which are out of scope and untested. |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — Say nothing about money (closes open question OPQ-01). MSG-04 stays as written and the existing cancel path decides what happens; Legal's answer on ASM-20 and ASM-21 can change it later.
- answered-by: acting
- round: 1
- applies-to: 1

## Q3 — What "within 10 minutes" means in the success measure · round 1, 3 of 7

- question: Does the success measure promise an answer within 10 minutes, or within nearly 11?
- scenario: The outline's success measure (outline question Q7) says every new order reaches accepted, declined or no_answer "within 10 minutes of placed_at". The PRD adds "counted in whole minutes" and lets the deadline sweep (requirements REQ-18, REQ-20 and REQ-22) cancel up to 1 minute after N. So an order cancelled at 10 minutes 59 seconds counts as "within 10 minutes". Message MSG-01 tells the customer "If they do not answer within {N} minutes, we will cancel it", so a customer can wait almost 11 minutes against a message that says 10. The deadline also makes this number true by design, and the manifest field `success.counted_by` says "actor" while the PRD's own note says the count is what the product did. Whether to add a customer-side count is the separate open question OPQ-02, asked at the promote step.
- example: "Success: every new order placed at dinner service (17:00 to 22:00) reaches accepted, declined or no_answer within 11 minutes of placed_at (N of 10 minutes plus the sweep of up to 1 minute), over the first 2 weeks. Message MSG-01 says the restaurant has about {N} minutes. Counted from placed_at, answered_at and cancel_reason in the orders service; this is what the product did, not a customer action."
- recommendation: A — It is the only option that is honest without a feasibility check. B can be revisited if a tighter sweep proves cheap.
- rests-on: the deadline sweep can cancel up to 1 minute after N [observed: requirements REQ-22 and REQ-18 in candidate 1]; the outline's success wording is "within 10 minutes" [observed: outline Q7]; a sweep of a few seconds fits the budget [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | State the measure honestly: every order answered within 11 minutes of placed_at (N plus the 1-minute sweep), and message MSG-01 says "about {N} minutes". The kill line is unchanged. | Matches what customers actually wait. No change to the sweep. | Changes the outline's "10 minutes" and the customer wording to "about". |
| **B** | Keep exactly 10 minutes: tighten the sweep so the deadline fires at N within seconds, and count to the second. | Keeps the outline's number and MSG-01 as written. | Needs a tighter sweep at the dinner peak; its cost against the budget is unchecked. |
| **C** | Keep "10 minutes, counted in whole minutes" as written. | No change. | Reads as 10, can mean nearly 11; MSG-01 over-promises by up to a minute. |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — The success measure becomes "within 11 minutes of placed_at" (N of 10 minutes plus the sweep of up to 1 minute); MSG-01 says "about {N} minutes"; the kill line is unchanged; the manifest success.counted_by is set to match the prose (what the product did); OPQ-02 stays open for the promote question.
- answered-by: acting
- round: 1
- applies-to: 1

## Q4 — Does the orders service keep timer state across a restart? · round 1, 4 of 7

- question: Assumptions ASM-13 ("the production store keeps timer state across restarts"), ASM-18 ("timer state survives a restart") and ASM-19 ("a timer survives a restart so every order is answered") are one fact. Is it true that an order that passes N while the orders service is down or restarting is still cancelled after the service is back?
- scenario: The shape is a deadline: an order nobody answers within N minutes is cancelled with reason no_answer. Requirement REQ-18 says that after a restart every overdue order is cancelled no later than 1 minute after the service is back, and requirement REQ-20 says a missed cancel is caught at the next check. The Tech Lead observed in the sizing that nothing has a timer today and an unanswered order stays `placed`. If the timer or the order lives only in the service's memory, a restart loses it and orders stay unanswered, which is the kill case (any order still `placed` after 15 minutes).
- example: "The orders service finds overdue orders again after a restart: it sweeps stored placed_at values every minute, so an order that passed N while the service was down is cancelled within 1 minute of its return."
- recommendation: A — The fact is checkable now by the Tech Lead; accepting it unchecked is not offered because it is a kill assumption.
- rests-on: an unanswered order stays placed and nothing has a timer today [observed: tiffin-orders/app/routes.py, Tech Lead sizing on MAN-2619]; placed_at is stored on the order [observed: the same sizing]; the production store keeps timer state across restarts [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: overdue orders are found again after a restart. | The shape stands as written. | Relies on the check being right in production. | confirmed |
| **B** | Refuted: a restart loses the timer and nothing re-finds overdue orders. | The PRD is reshaped now, before any build. | The shape's guarantee is at risk and the budget may rise. | refuted |
| **C** | Carried to grounding: the repo cannot settle it. | Does not hold readiness for a fact only a running system shows. | The kill assumption stays unproven until grounding. | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — Refuted. The orders and their placed_at live only in process memory (a dict in app/store.py), so a restart loses the orders as well as any timer; a sweep over stored placed_at has nothing to read. REQ-18 and REQ-20 cannot be met by adding a sweep alone: the shape needs a durable order store first, which is an L task and raises the budget. The production store could not be inspected and nothing in the repo or meta repo names one. Closes ASM-13, ASM-18 and ASM-19 as refuted.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: tech-lead
- checked-by: Tech Lead, tiffin-orders/app/store.py (orders is an in-process dict), tiffin-orders/app/routes.py:28 (placed_at set on that dict), tiffin-orders/app/bus.py (in-process stand-in for the broker); no scheduler, background task, startup hook or database in the repo

## Q5 — Are unanswered orders frequent enough to overwhelm support? · round 1, 5 of 7

- question: Assumption ASM-01 says unanswered orders are frequent enough at dinner time to overwhelm support. It is a kill assumption and the claim that makes the job worth its cost.
- scenario: The support lead's intake says restaurants answer late or never, and at dinner time support cannot keep up. Nobody has a count (assumption ASM-12 says no counts or call logs exist, and the orders live only in memory, so past stuck orders cannot be counted from order data). If unanswered orders are rare, the shape costs a lot to relieve a small problem. Only real use can settle this, so it cannot be confirmed before release.
- example: "ASM-01 stays an assumption, accepted as a risk: unanswered orders are frequent enough to overwhelm support at dinner time. It is shown false by the first 2 weeks after release showing few orders unanswered by a restaurant; the check is the share answered by a restaurant before the deadline."
- recommendation: A — No count exists to confirm or refute it, and only the first release produces one.
- rests-on: no counts or call logs exist today [none]; support cannot phone every silent restaurant at dinner time [assumed]; the first 2 weeks produce the share answered by a restaurant [observed: the success measure in candidate 1]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: go on and let the first 2 weeks after release show it; shown false if few orders go unanswered by a restaurant. | The only honest close for a bet real use settles. No delay. | If false, the build cost is spent before we know. | accepted-risk |
| **B** | Refuted: there is data that unanswered orders are rare at dinner time. | Stops a costly build early. | The shape goes back to the outline or to no-build. | refuted |
| **C** | Confirmed: there are counts or call logs showing the problem is large. | A real baseline for the success measure. | Needs data that assumption ASM-12 says does not exist. | confirmed |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted risk. ASM-01 stays an assumption and a kill assumption, shown false if the first 2 weeks after release show few orders unanswered by a restaurant; the check is the share answered before the deadline. The Product Lead agrees the candidate goes back to the outline (Q4) and suggests costing a small first slice that stores each order's placed_at and answer time durably, and proposing a medium appetite for the owner to confirm once.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q6 — How do we close the remaining open assumptions? · round 1, 6 of 7

- question: Twenty assumptions in the candidate are still open. How should each group be settled so nothing is left open at the gate?
- scenario: The candidate is going back to the outline because the timer assumption was refuted (Q4), so the remaining open assumptions are asked once, together, by group. Group 1, market and behaviour bets only real use settles: assumption ASM-02, assumption ASM-03, assumption ASM-05, assumption ASM-06 and assumption ASM-10. Group 2, facts for the Tech Lead that only the code settles: assumption ASM-04, assumption ASM-07, assumption ASM-08, assumption ASM-09, assumption ASM-15, assumption ASM-16, assumption ASM-22, assumption ASM-23 and assumption ASM-24. Group 3, answers from outside parties: assumption ASM-11, assumption ASM-14 and assumption ASM-17 (N, with the Release and Ops Lead), and assumption ASM-20 and assumption ASM-21 (wording and the paid-order money path, with the Legal Adviser). Group 4, a fact the Product Manager checks: assumption ASM-12.
- example: "ASM-02, ASM-03, ASM-05, ASM-06 and ASM-10 are accepted risks, shown false by the first 2 weeks after release. ASM-04, ASM-07, ASM-08, ASM-09, ASM-15, ASM-16, ASM-22, ASM-23 and ASM-24 are carried to grounding, owned by the Tech Lead. ASM-11, ASM-14, ASM-17, ASM-20 and ASM-21 are brought by the Product Manager at the decision packet. ASM-12 is checked by the Product Manager at the gate."
- recommendation: A — The shape is going back to the outline, so asking outside parties about N and wording now risks asking twice. Legal must still answer ASM-20 and ASM-21 before the gate.
- rests-on: the candidate is reshaped because the timer assumption was refuted [observed: Q4, Tech Lead on tiffin-orders/app/store.py]; N is not yet agreed with ops [none]; the customer wording is not yet confirmed by Legal [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | By group, without asking outside parties yet: accept group 1 as accepted risks at their defaults; carry group 2 to grounding with the Tech Lead as owner; leave group 3 open for the Product Manager to bring at the decision packet; the Product Manager checks ASM-12 at the gate. | Nothing is asked of people about a shape that is about to change. Each group has its right owner. | Group 3 stays open until the packet. | accepted-risk |
| **B** | As A, but also ask the Release and Ops Lead for N and the Legal Adviser for the wording now. | Real answers before the reshape. | Two more waits on a shape that is changing. | open |
| **C** | One at a time. | Each gets its own decision. | Twenty questions, over the round cap of 15. | carried |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Group 1 (ASM-02, ASM-03, ASM-05, ASM-06, ASM-10) accepted risks at their PRD defaults, each shown false in the first 2 weeks after release. Group 2 (ASM-04, ASM-07, ASM-08, ASM-09, ASM-15, ASM-16, ASM-22, ASM-23, ASM-24) carried to grounding with the Tech Lead as owner, each with what changes if false and a re-check after the reshape. Group 3 (ASM-11, ASM-14, ASM-17, ASM-20, ASM-21) stays open; the Product Manager brings the Release and Ops and Legal answers at the decision packet, and Legal must answer ASM-20 and ASM-21 before the PRD gate. Group 4 (ASM-12) is checked by the Product Manager at the gate.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
