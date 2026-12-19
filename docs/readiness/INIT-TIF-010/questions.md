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

## Q7 — Wave 2 success: what counts, if the 11-minute promise is the product's own · round 2, 1 of 4

- question: What is the wave 2 success number, given that the 11-minute promise (requirement REQ-25, the deadline cancel) is guaranteed by the product and not by anything restaurants or customers do?
- scenario: Candidate 2's success measure says "counted from what restaurant staff and customers did" and its manifest says `success.counted_by: actor`. Its wave 2 threshold is "every new order reaches accepted, declined or no_answer within 11 minutes of placed_at while the service is up". The deadline guarantees that by design (N of 10 minutes plus a sweep of up to 1 minute), so it can fail only through a bug or an outage. The outline's carried words (Q7, Q10) were "what the product did, not a customer action", and the check (R15) fails a success number that counts the product's own output. Wave 1 already records and reports (requirement REQ-09, the baseline report) the share a restaurant answered, the share a customer cancelled while still waiting, and the wait per order.
- example: Success, wave 2: over the first 2 weeks after wave 2, the share of dinner-service orders (17:00 to 22:00) that the customer cancels while still waiting is at least one third lower than in the wave 1 baseline. Guardrail: every order placed while the service is up reaches accepted, declined or no_answer within 11 minutes of placed_at; outage minutes are reported and not counted. Guardrail: accepted share not more than 5 points below the baseline. Kill unchanged.
- recommendation: A — It is a number a customer's own action can make fail, from data the PRD already reports, and it keeps the 11-minute promise as a visible guardrail instead of calling it success.
- rests-on: the orders service records a cancel by the customer while waiting (requirements REQ-03 and REQ-09) [observed: docs/prd/INIT-TIF-010/2.md REQ-03 and REQ-09]; enough customers cancel while waiting at wave 1 for a one-third drop to show [assumed]; no call log exists for support calls (assumption ASM-12) [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the 11-minute promise as a guardrail on the product (outage minutes reported; kill at 15 service-up minutes as now). The success number is a customer action: the share of dinner-service orders the customer cancels while still waiting is at least one third lower than the wave 1 baseline over the first 2 weeks after wave 2. | Can fail: customers who still give up while waiting show the job was not done. Counted from data requirement REQ-09 already reports. Words and `counted_by: actor` agree. | The one third is a guess until wave 1 gives the baseline; a near-zero baseline makes it meaningless, and then open question OPQ-02 (the support call count) is the fallback. |
| **B** | Success is a restaurant action: the share of orders a restaurant answers before the deadline is at least the wave 1 baseline. | Counted from the same recorded data. | Measures the restaurants, not whether the customer knows; it repeats the accepted-share guardrail. |
| **C** | Keep the 11-minute promise as the success number and say it is the product's guarantee; the outline is reopened to change what counts. | Honest to the outline's words. | Cannot fail except by a bug; the check refuses it and it costs a reshape round. |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep the 11-minute promise as a guardrail on the product; the wave 2 success number is the share of dinner-service orders the customer cancels while still waiting, at least one third lower than the wave 1 baseline over the first 2 weeks after wave 2. Two conditions from the Product Lead: (1) the one third is a guess until wave 1 gives the baseline; if the baseline is near zero or too small to show a drop, the Product Lead sets the "too small" line once the baseline is in and the success number falls back to OPQ-02 (needs a call log, ASM-12); (2) a fall in customer cancels counts as success only while the no_answer share stays under the 15% kill line and the accepted share stays inside its guardrail, because part of any drop is mechanical.
- answered-by: acting
- round: 2
- applies-to: 2

## Q8 — The number that gates wave 2 (open question OPQ-01) · round 2, 2 of 4

- question: What share of dinner-service orders left unanswered by a restaurant 10 minutes after they were placed, over the 2-week wave 1 baseline, makes unanswered orders frequent enough to release wave 2 (the deadline, requirements REQ-18 to REQ-34)?
- scenario: Wave 1 stores every order and reports the baseline (requirement REQ-09). Requirement REQ-23 switches the deadline on only if the share is at or above a number the Product Lead sets; below it, orders keep waiting as in wave 1 and the deadline waits for a later initiative. The PRD cannot pass the gate without the number (open question OPQ-01 is blocking; its default is that wave 2 is not released). No count exists today (assumption ASM-12), so every figure is a guess until wave 1 reports. The kill assumption ASM-01 ("unanswered orders are frequent enough to overwhelm support") is accepted as a risk and is shown false by this same baseline. A wave 1 release with no wave 2 leaves customers waiting with no bound (message MSG-11 promises no time).
- example: The deadline (wave 2) is released only if, over the 2-week wave 1 baseline, 10% or more of dinner-service orders (17:00 to 22:00) were not answered by a restaurant 10 minutes after they were placed. Below 10%, orders stay waiting as in wave 1 and the deadline waits for a later initiative.
- recommendation: A — It is high enough to mean a real share of customers is waiting and it sits below the 15% kill line, so a released wave 2 can pass its own test.
- rests-on: no count of unanswered orders exists (assumption ASM-12) [none]; support cannot phone every silent restaurant at dinner time (assumption ASM-31) [assumed]; the 15% no_answer kill line is a guess (assumption ASM-10) [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 10% or more | High enough that a real share of customers is waiting, low enough that a small count does not hold wave 2 back. | Wave 2 would cancel some orders a restaurant would have answered at minute 11 to 15. |
| **B** | 20% or more | Wave 2 ships only when the problem is plainly large. | Up to 1 customer in 5 waits with no deadline; sits above the 15% no_answer kill line, so wave 2 could not pass its own kill test. |
| **C** | 5% or more | Wave 2 ships almost whatever the baseline shows. | A small problem pays for a deadline that cancels customers' orders; near the noise of a 2-week count. |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — 10% or more. Wave 2 is released only if 10% or more of dinner-service orders (17:00 to 22:00) went unanswered by a restaurant 10 minutes after they were placed, over the 2-week wave 1 baseline; below 10% the deadline waits for a later initiative. Product Lead notes: the gate range is 10% up to 15%, and if the baseline comes in above 15% wave 2 would trip its own kill line, so ASM-10 or N must be revisited before release (one line in OPQ-01); both numbers are guesses until wave 1 reports; MSG-11 must keep promising no time.
- answered-by: acting
- round: 2
- applies-to: 2

## Q9 — How do we close ASM-25, the persistent store for orders, when nobody can check the production hosting? · round 2, 3 of 4

- question: Assumption ASM-25 is "a persistent disk or database exists for orders". It is a kill assumption: wave 1 (requirements REQ-01 and REQ-02, the durable order store) does not start without it. How should it close?
- scenario: I asked the Tech Lead's repo check, the Release & Ops Lead (MAN-2643) and the Platform Engineer (MAN-2644). All three found the same in the repo: orders are an in-process dictionary (app/store.py), there is no database URL, volume, Dockerfile or deploy manifest, and the CI file only echoes text. None of them has access to the production hosting account, so nobody could confirm or refute it. Only whoever owns the production hosting of tiffin-orders can settle it, and the repos do not say who that is. The shape rests on it: if none exists the store becomes a bigger task or a separate initiative, the budget goes back to the outline and the candidate is reshaped.
- example: "Wave 1 does not start until the hosting owner of tiffin-orders confirms a persistent disk or database that survives restart and redeploy; the Product Lead brings that confirmation before the gate."
- recommendation: C — a kill assumption should not be accepted as a risk or refuted without a check; the check is one question to the hosting owner.
- rests-on: orders live only in process memory in the repo [observed: tiffin-orders app/store.py, checked by the Tech Lead, the Release & Ops Lead and the Platform Engineer]; the production hosting offers persistence [none]; the hosting owner is not named in the repos [observed: MAN-2643, MAN-2644]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: a persistent disk or database exists or can be attached within this phase (you name who checked and where). | Wave 1 stands as written, about 4.5 M, inside the budget. | Needs someone who has seen the real hosting; nobody has so far. | confirmed |
| **B** | Refuted: none exists and none can be attached within this phase. | Learned now, before any build; the budget question is raised at once. | Reshapes the candidate (back to the outline) on the evidence of the repo alone, which does not describe the production hosting. | refuted |
| **C** | Open: the Product Lead brings the answer from the hosting owner before the gate. The answer waits in the decision packet and wave 1 stays not cleared to start until it is brought. | Does not reshape on a guess and does not accept an unchecked kill assumption. | Promote waits (owner-decides) until the answer arrives; if it is then "none", the reshape comes later. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Open. The Product Lead brings the answer from the hosting owner of tiffin-orders before the gate; wave 1 does not start until a persistent disk or database that survives restart and redeploy is confirmed. The repos do not name the hosting owner, so the owner names them. If the answer is none, the candidate is reshaped or a separate store initiative is opened, and the owner decides which.
- answered-by: acting
- round: 2
- applies-to: 2
- asked-to: release-ops-lead
- evidence: none

## Q10 — How do we close the assumptions only outside parties or the Product Manager can settle? · round 2, 4 of 4

- question: How should the five assumptions that candidate 2 added, and that are still open, be closed so none is left open at the gate?
- scenario: The assumptions candidate 2 carried from the earlier rounds keep the closes that Q5 and Q6 gave them (accepted risk, carried to grounding, or open for the decision packet). Five are new in candidate 2 and are still `open` because only someone outside this lane can settle them: assumption ASM-27 (the orders service restarts rarely enough that a restart while orders wait is an outage, not routine) and assumption ASM-28 (a release outside dinner service, 17:00 to 22:00, is possible), both the Release & Ops Lead's; assumption ASM-30 and assumption ASM-32 (what the existing cancel path does for a paid order cancelled as no_answer, and that the customer wording is acceptable), and assumption ASM-34 (keeping every customer's order durably falls under the contract basis), all the Legal Adviser's. A live PRD carries no open assumption. Q6 already set the pattern: outside answers are brought at the decision packet.
- example: "ASM-27 and ASM-28 are brought by the Product Lead from the Release & Ops Lead, and ASM-30, ASM-32 and ASM-34 from the Legal Adviser, at the decision packet."
- recommendation: A — these are facts and promises only Release & Ops and Legal can settle; accepting them as bets is refused, and asking each separately costs five questions against the round cap.
- rests-on: the five assumptions are open in the PRD [observed: docs/prd/INIT-TIF-010/2.md, assumptions table]; no counts or call logs exist [none]; Release & Ops and Legal have not been asked about N, wording or retention [observed: Q6 answered A in round 1, questions.md]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Open, brought by the Product Lead at the decision packet: the Release & Ops answers (ASM-27, ASM-28) and the Legal answers (ASM-30, ASM-32, ASM-34) before the gate. | Each question goes to the one person who can answer it, once. | The PRD cannot be signed until the packet is answered (promote waits, owner-decides). | open |
| **B** | Ask the Release & Ops Lead and the Legal Adviser now, one question each, then close from their answers. | Real answers before the packet. | Two more waits; the Release & Ops Lead has already said they cannot see production. | confirmed |
| **C** | Accept all five as risks at their PRD defaults. | No wait. | Wording, money and personal data are promises only Legal can answer, and N is a checkable fact; the check refuses a risk accepted on those. | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Open. The Product Lead brings the Release & Ops answers (ASM-27, ASM-28) and the Legal answers (ASM-30, ASM-32, ASM-34) to the decision packet before the gate. Legal answers ASM-34 before wave 1 stores customer data and ASM-30 and ASM-32 before wave 2 is released.
- answered-by: acting
- round: 2
- applies-to: 2
- evidence: assumed

## Q11 — Orders still waiting when wave 2 switches on · round 3, 1 of 2

- question: When wave 2 switches the deadline on, what happens to orders that are already waiting, some for days?
- scenario: Wave 1 keeps every order durably and, by design, an unanswered order stays `placed` with no deadline (message MSG-11 promises no time). Wave 2 is built only if at least 10% of dinner-service orders were unanswered 10 minutes after placed (product decision PDC-17), so by the time wave 2 lands the store holds at least two weeks of such orders, still waiting. Requirement REQ-25 cancels an order that "has waited N minutes (10) from placed_at", which on switch-on is true of every one of them at once. The PRD is silent: no requirement says what those orders get, what the customer who ordered last week sees, or whether they count. Left alone they would trip the kill line on day one; cancelled as no_answer they would push the no_answer share past the 15% kill line and swamp the success number.
- example: "When wave 2 is switched on, every order already waiting is cancelled once with reason no_answer, outside dinner service. The customer sees MSG-04 when they next open it. These orders are reported separately and are not counted in the no_answer share, the success measure or the guardrails of wave 2."
- recommendation: B — it is the only option that keeps "every order ends in a yes or a no" and keeps the kill line and the success number honest, with no new state or message.
- rests-on: the store keeps unanswered orders as placed with no deadline in wave 1 [observed: docs/prd/INIT-TIF-010/2.md REQ-01, REQ-02, MSG-11]; at least 10% of dinner orders are unanswered when wave 2 is built [observed: docs/prd/INIT-TIF-010/2.md PDC-17]; the existing cancel path can run on week-old orders [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Leave them: the deadline applies only to orders placed after wave 2 is on; older waiting orders stay waiting (MSG-11) | Nothing is cancelled that nobody asked to cancel; no burst | Customers keep seeing "waiting" on week-old orders; breaks "every order ends in a yes or a no"; the kill line must exclude them or fail on day one |
| **B** | Clear them once: at switch-on, outside dinner service (17:00 to 22:00), every order already waiting is cancelled with reason no_answer; the customer sees message MSG-04 the next time they open it; they are reported separately and left out of the no_answer share, the success number and the guardrails | Honest (the restaurant never answered); reuses the existing reason, state and message; every order ends in a yes or a no; the counts stay clean | A customer sees "did not respond" on an old order; one burst of cancels at switch-on |
| **C** | Clear them once as an unknown cancel: as B, but the reason is unknown and the customer sees the plain "This order was cancelled" (message MSG-05), not MSG-04 | Does not blame a restaurant for an order from last week | Needs a rule for the tablet and the reason; a second meaning for one reason value |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B — At switch-on, outside 17:00 to 22:00, cancel every order still placed once, with reason no_answer; the customer sees MSG-04 the next time they open it. Report these cancels separately as legacy backlog and leave them out of the no_answer share, the success number, the 15% kill line and the 15-minute guardrail. The switch-on is an explicit release step run by Release & Ops with the backlog count recorded before the burst; add an assumption that the existing cancel path works on week-old orders, checked by the Tech Lead at grounding. A late restaurant answer on a cleared order gets the same refusal as SCP-05.
- answered-by: acting
- round: 3
- applies-to: 2

## Q12 — Which customer cancels count for the wave 2 success number · round 3, 2 of 2

- question: The wave 2 success number (product decision PDC-20) is the share of dinner-service orders the customer cancels while still waiting, at least one third below the wave 1 baseline. Over what time after the order is placed are those cancels counted, in both periods?
- scenario: In wave 1 an unanswered order waits with no end, so a customer can cancel at minute 12, 30 or 90. In wave 2 the deadline cancels it at about minute 10 to 11, so a customer can no longer cancel after that. Counted as written (any cancel while waiting), the share falls even if no customer is any happier, because the late-cancel chances are gone. The success number is then true by design, which the PRD itself admits ("part of any drop is mechanical"), and its two conditions do not remove that. Counting only cancels in the first N minutes after placed, in both periods, compares like with like.
- example: "Wave 2 success: over the first 2 weeks after wave 2, the share of dinner-service orders (17:00 to 22:00) that the customer cancels within 10 minutes of placed_at while still waiting is at least one third lower than the same share in the wave 1 baseline. Orders cleared at switch-on are left out."
- recommendation: A — it is the smallest change that makes the number able to fail: both periods are counted over the same first 10 minutes, and it uses data the PRD already reports.
- rests-on: the orders service records a customer cancel and its time [observed: docs/prd/INIT-TIF-010/2.md REQ-03, REQ-04]; enough customers cancel within 10 minutes to show a drop [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Count only customer cancels made within N minutes (10) of placed_at, in the wave 1 baseline and in wave 2; at least one third lower | Same window both periods, so the deadline cannot make it true by itself; a customer's own action; same data (requirement REQ-09 and requirement REQ-03) | A smaller count, so a near-zero baseline is more likely (the open question OPQ-02 fallback applies) |
| **B** | Keep it as written: every customer cancel while waiting, any time | No change; larger count | Partly mechanical: it can pass with no customer better off |
| **C** | Replace it: the share of customers who reorder from the same restaurant within a day of an answered order | Measures a good outcome | New data we do not record; goes back to the outline |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Count only customer cancels within 10 minutes of placed_at, in both the wave 1 baseline and wave 2. The window stays fixed at 10 minutes even if Release & Ops change N; if N goes below 10 the window must be at most N and the baseline re-cut. Orders cleared at switch-on are left out. The wave 1 report (REQ-09) gives the customer-cancel share both within 10 minutes and as any cancel while waiting. The OPQ-02 fallback stays, and the two guardrail conditions stay (no_answer under 15%, accepted share inside its guardrail).
- answered-by: acting
- round: 3
- applies-to: 2

## Q13 — Tablet keeps a copy of waiting orders · round 4, 1 of 2

- question: Should the restaurant's tablet keep a copy of the last list of waiting orders it read, and show it (marked possibly out of date) when the orders service cannot be read?
- scenario: The requirement REQ-11 says that if the tablet cannot read the orders API, it keeps showing the last list it has read, marked out of date (message MSG-17). That list holds what each customer ordered and where, stored on the tablet. Product decision PDC-07 (B, accept E1, E2 and D1, reject D2) covers only orders kept in the orders service, so no owner decision accepts this flow, and the PRD labels it "D2", the id of the rejected events flow. A new data flow is an owner decision.
- example: A: "Data flow D3: the last list of waiting orders the tablet read from the orders service, kept on the tablet so it can show a list when a read fails. Visible to that restaurant's staff only. Replaced at the next successful read. Basis: contract." B: "When the tablet cannot read the orders API it shows only MSG-17; nothing is kept on the tablet."
- recommendation: A — the data stays with the restaurant that already sees these orders for a short time, and staff keep a list when an order is most likely to be missed.
- rests-on: the tablet shows orders its restaurant's staff already see [assumed]; a read failure of the orders API happens at times [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept the tablet copy as its own data flow: client-storage, that restaurant's staff only, replaced at the next successful read, basis contract | Staff keep seeing open orders when a read fails; no change to the requirement or message or the budget | Customer order details sit on a tablet outside the orders service; Legal has not confirmed it (assumption ASM-34) |
| **B** | Reject it: when the read fails the tablet shows only MSG-17 and no list; nothing is kept | No customer data held on the tablet | Staff may not know an order is waiting during a read failure |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — The tablet keeps a copy of the last list of waiting orders, recorded as its own new data flow (D3, not D2) with its own decision id and without citing PDC-07: stored on the tablet only, visible only to staff of the restaurant that owns the orders, basis contract, replaced at the next successful read. Conditions added by the Product Lead from Legal's conditional view (not a firm Legal answer): a hard retention cap of 24 hours or the end of the service day; cleared on logout and when the tablet is deregistered or reset; a device lock or app login before the list shows; kept out of device backups and logs. Carry the tablet copy as an open Legal item (ASM-34 stays open; Legal needs the agreements in docs/advice/legal/, whether tablets are restaurant-owned and whether staff log in individually). Fallback: if Legal says no or the conditions do not fit the appetite, switch to B.
- answered-by: acting
- round: 4
- applies-to: 2

## Q14 — Fresh orders at switch-on · round 4, 2 of 2

- question: When the deadline is switched on and clears the orders left waiting from wave 1 (requirement REQ-39, decided at Q11 B), should it also cancel an order placed only a few minutes earlier that has not yet waited N minutes (10)?
- scenario: The requirement REQ-39 cancels every order still placed at switch-on with reason no_answer, and the customer sees message MSG-04, "did not respond in time". Switch-on is outside 17:00 to 22:00 but restaurants can still take orders then. An order placed two minutes before switch-on is cancelled while its restaurant still has most of its 10 minutes, and the message is untrue. Q11 settled the old backlog, not orders that are not overdue.
- example: B: "At switch-on, outside 17:00 to 22:00, every order that has waited N minutes or more from placed_at is cancelled once with reason no_answer and reported as legacy backlog. An order placed less than N minutes earlier follows the normal deadline from its own placed_at and counts as a normal wave 2 order."
- recommendation: B — it is the only option where the message is true for every order and no good order is lost; the extra rule is one line and the group is small.
- rests-on: orders can be placed outside 17:00 to 22:00 [assumed]; the orders service can tell how long an order has waited at switch-on [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Clear all, as written | One rule | A good order is lost; MSG-04 untrue for it |
| **B** | Clear only orders that have waited N minutes (10) from placed_at; newer ones follow the normal deadline (requirement REQ-25) from their own placed_at and count as normal wave 2 orders | MSG-04 true for every cancelled order; no good order lost | Two groups to tell apart; the backlog count (requirement REQ-40) uses the same cut |
| **C** | Clear all, but an order that waited under N minutes gets the plain cancel message (message MSG-05) | One rule; no false blame | A good order is still lost |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B — At switch-on only orders that have already waited N minutes (10) from placed_at are cleared, each once with reason no_answer and reported as legacy backlog; an order placed less than N minutes earlier follows the normal deadline (REQ-25) from its own placed_at and counts in the normal wave 2 numbers (no_answer share, success number, 15% kill line, 11-minute guardrail). REQ-39 reads "every order still placed that has waited N minutes or more from placed_at"; REQ-40 records the backlog count with the same cut; ASM-35 adds that the orders service can tell how long an order has waited at switch-on (Tech Lead, grounding). The cut moves with N.
- answered-by: acting
- round: 4
- applies-to: 2

## Q15 — Round 5 of 5 is used up: accept, extend, go upstream or stop? · round 5, 1 of 1

- question: Round 5 of 5 is used up. Accept, extend once, go upstream or stop?
- scenario: Release & Ops switch the deadline on (requirement REQ-40). An order placed 8 minutes earlier is still waiting; requirement REQ-39 leaves it to the normal deadline, so it is cancelled 2 minutes later, but requirement REQ-24 and message MSG-01 tell it "about 10 minutes" and requirement REQ-25 covers only orders placed after the switch-on.
- example: "MSG-01 shows the time the restaurant has left: about {N} minutes for an order placed after switch-on; about {N − W} minutes for an order that had waited W minutes at switch-on. REQ-25 covers every order that has waited N minutes with no answer, whenever it was placed."
- recommendation: B — One wording gap, count falling every round, no decision needed beyond the extension.
- rests-on: requirement REQ-24 applies to every waiting order once the deadline is on [observed: docs/prd/INIT-TIF-010/2.md]; requirement REQ-39 and decision PDC-24 leave orders under N minutes old to the normal deadline [observed: docs/prd/INIT-TIF-010/2.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept | No more rounds | The live PRD carries a known contradiction |
| **B** | Extend once (recommended) | Count is falling; the fix is a few lines | One more round; no second extension |
| **C** | Upstream | Resets the count | The cause is not before this loop |
| **D** | Stop | Ends the loop | Nothing is wrong with the scope |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B
- answered-by: owner
- round: 5
- applies-to: 2

## Q16 — Round 6 (the one extension) is used up: accept, upstream or stop? · round 6, 1 of 1

- question: Round 6 is used up and one should-fix remains (V5): accept, go upstream or stop?
- scenario: Candidate 2 as revised for Q15 fixes the time-left contradiction (requirement REQ-24, requirement REQ-25, message MSG-01, journey JRN-05, journey JRN-09) and the D3 retention wording (requirement REQ-11, product decision PDC-23). The status notes of assumption ASM-13, assumption ASM-18 and assumption ASM-19 and the prose cells of ASM-13 and ASM-18 still cite "readiness (Q4, Tech Lead)", a paper deleted at the PRD gate. No requirement, message or number is affected. Q15 used the one extension.
- example: Accepted risk V5 (should-fix): the notes of ASM-13, ASM-18 and ASM-19 cite "readiness (Q4, Tech Lead)", a paper deleted at the PRD gate. No requirement or message is affected. Cleared when promote words them as "Refuted by the Tech Lead from tiffin-orders/app/store.py (product decision PDC-05)".
- recommendation: A — Only a should-fix is left and the findings fall every round (round 5: two critical and one should-fix; round 6: one should-fix). No cause lies upstream.
- rests-on: the only failing row is V5, should-fix [observed: docs/prd/INIT-TIF-010/2.md ASM-13, ASM-18, ASM-19]; no second extension is allowed [observed: Q15 used it]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept (recommended) | Promote candidate 2 with V5 recorded as an accepted risk; promote rewords the citations. | - |
| **B** | Upstream | Reshape the outline; discards 6 rounds and Q1 to Q15. | - |
| **C** | Stop | End the loop with the reason. | - |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: A
- answered-by: owner
- round: 6
- applies-to: 2

## Q17 — Count calls to support about an unanswered order? (open question OPQ-02) · round 6, 2 of 2

- question: Does this phase add a count of calls to support about an unanswered order, or keep the success measure as it is?
- scenario: Success is counted from what the orders service records of customers (their early cancels), not from calls to support. No call log exists today (assumption assumption ASM-12). Open question open question OPQ-02 asks whether to add a call count per dinner service; it is also the fallback success number if the wave 1 baseline of customer cancels is near zero (decisions product decision PDC-20 and product decision PDC-22). Non-blocking, default A.
- example: Success is counted from customer cancels the orders service records. No call count is added in this phase. If the wave 1 baseline is too small to show a drop, the Product Lead sets the "too small" line and proposes a replacement measure then; a call count would be a later initiative that needs a call log first.
- recommendation: A — It is the default and no call log exists; the wave 1 baseline produces the first counts, while B and C add cost before any count exists.
- rests-on: no call log exists today [none: ASM-12]; the wave 1 report gives early customer cancels [observed: docs/prd/INIT-TIF-010/2.md requirement REQ-09]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the measure as it is (recommended) | OPQ-02 closes; if the baseline is too small, the Product Lead proposes a replacement then. | - |
| **B** | Add the call count once a log exists | A later initiative adds the log; outside this phase. | - |
| **C** | Hold the PRD until counts exist | Blocks the release on data nobody has. | - |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: A
- answered-by: owner
- round: 6
- applies-to: 2

## Q18 — Which candidate do you promote? · round 6, 3 of 3

- question: Which candidate do you promote: candidate 2, candidate 1, or neither (revise)?
- scenario: Candidate 2 is handover yes with one accepted should-fix (V5, Q16). Candidate 1 is handover no (fails R1, R4, R8, R12, R15, R17, R18). Promote is the PM's decision; the promote step executes it.
- example: Candidate 2 is promoted. V5 is cleared by rewording the refuted-assumption notes; open question OPQ-02 closes with the measure unchanged.
- recommendation: A — It is the only candidate with handover yes, and its one should-fix is accepted at Q16.
- rests-on: candidate 2 has zero material FAILs and zero critical [observed: round 6 scoring]; candidate 1 fails seven material rows [observed: docs/readiness/INIT-TIF-010/report.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Candidate 2 (recommended) | Durable store then deadline; 3 repos, 2 waves. | - |
| **B** | Candidate 1 | Handover no with material fails; not promotable. | - |
| **C** | Neither: revise | Another revise; needs a fresh escalation. | - |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: A
- answered-by: owner
- round: 6
- applies-to: 1, 2
