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

# Decisions — INIT-TIF-007

- status: resolved
- cycle: 3
- checked-at: 2026-12-17T12:45:05Z

## Q1 — The packet holds 27 decisions, over the cap of 5: keep this phase or cut it? · round 1, 1 of 28

- question: The packet carries 27 decisions that were answered for you (acting) over five rounds, more than the cap of 5 in one packet. Do you keep the phase as candidate 2 shapes it, or cut it to a smaller one?
- scenario: Candidate 2 is promoted (Q21), one repo and one wave. The count of decisions comes from three rounds on candidate 1 plus Q12 to Q19 on candidate 2, not from the size of the build. A smaller phase would leave out the silence outcome itself, which is the brief's job.
- example: Keep the phase as candidate 2 shapes it; decide the 27 in this packet in order, roots first. Nothing is cut; support stepping in from the console stays Later.
- recommendation: A — The build is one repo and one wave and every part serves the brief's job; the high count is history, and cutting a part would drop the silence outcome or the switch that keeps it dark.
- rests-on: the phase is one repo and one wave [observed: candidate 2 budget, PDC-24]; no part of it can be cut without losing the job [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the phase as candidate 2 shapes it and decide the 27 in order, roots first. | Nothing is cut; the job is whole. | 27 decisions to read, most of them history. |
| **B** | Cut to the deadline, cancel and switch only (requirements requirement REQ-01, requirement REQ-03, requirement REQ-07, requirement REQ-18) and move the odd cases to Later. | Smaller to review and to build. | Late answers, an unreachable tablet and orders in flight at the switch are left unhandled; a customer can still be cancelled twice or left waiting. |
| **C** | Stop and re-plan the item. | Starts from a smaller job. | Throws away three rounds of settled work. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Keep the phase as candidate 2 shapes it and decide the 27 in order, roots first.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q21
- provisional: A — Keep the phase as candidate 2 shapes it.

## Q2 — Payment on an auto-rejected order, now that rejection does not refund? · round 1, 2 of 28

- question: What does the PRD say about the customer's money when an order is auto-rejected or reopened, now that the refund assumption ASM-15 is refuted?
- scenario: The Tech Lead found that rejecting an order makes no payment call and no `tiffin-*` repo has payment code. Requirement REQ-15 (treated as a restaurant rejection for payment) therefore does nothing for the customer, and message MSG-04 could be shown to a customer who is still charged. The brief puts payments and refunds out of scope.
- example: "An auto-rejection and a reopen add no payment action. Rejecting an order does not refund today; where the customer's money is handled is a dependency owned by the Product Lead. MSG-04 says nothing about money."
- recommendation: B — It keeps the brief's scope and budget and never tells a charged customer no through this change. The setting already exists, so waiting costs a switch and no build.
- rests-on: rejection makes no payment call [observed: tiffin-orders cancel endpoint, Tech Lead MAN-2473]; payments may be handled outside these repos [assumed]; no payments service is in the service catalogue [observed: config service catalogue]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut, state it plainly: payment stays out of scope; the PRD says no payment action is added, rejection does not refund today, and where money is handled is a named dependency. | Keeps 3 repos and 1 wave. | A customer may be told no while still charged. |
| **B** | Later, ship dark: as A, and the silence outcome stays off in production (setting of requirement REQ-07) until the payment owner confirms how payment is released. | Never tells a charged customer no through this change; no scope growth. | The answer does not reach customers until the payment owner confirms. |
| **C** | Bring in: a narrow payment release on auto-rejection and reopen is part of this phase. | The customer is told no and money is handled. | At least a fourth repo and probably a second wave. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: B — Later, ship dark: as A, and the silence outcome stays off in production (setting of requirement REQ-07) until the payment owner confirms how payment is released.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q2
- provisional: B — Later, ship dark. The PRD stays in the brief's scope. An auto-rejection and a reopen add no payment action; rejecting an order does not refund today (Tech Lead, MAN-2473); where the customer's money is handled is a dependency owned by the Product Lead and the PRD names the payment owner and the question for them; MSG-04 says nothing about money; the silence outcome (REQ-07 setting) stays off in production until the payment owner confirms how payment is released. REQ-15 is reworded so an auto-rejection follows the restaurant-rejection path, which makes no payment call, and never implies money back. The success number is stated as not counting until the switch is on, and the PRD says who turns it on and on what evidence. (Product Lead, MAN-2474)

## Q3 — Can support see and reopen an auto-rejected order? (open question OPQ-01) · round 1, 3 of 28

- question: Does this phase let support see and reopen an auto-rejected order from the console, or is that later, cut, or brought in at the cost of a fourth repo?
- scenario: The Tech Lead found that the orders service accept only allows placed orders and the console list is filtered to placed, so support would never see an auto-rejected order. Showing it is a tiffin-console change, a fourth repo. Candidate 1 assumes support sees and reopens these orders (journey JRN-04, requirements requirement REQ-11 to requirement REQ-14).
- example: "Support reopening an auto-rejected order is later: it needs a tiffin-console change (a fourth repo). In this phase an auto-rejected order is final for the customer; the customer can order again."
- recommendation: A — The outline already put the console queue later and a fourth repo is the Product Lead's to approve. The phase still gives every order a yes or no, which is the intent.
- rests-on: the console list is filtered to placed [observed: tiffin-console orders list, Tech Lead MAN-2476]; the orders accept only allows placed [observed: tiffin-orders routes, Tech Lead MAN-2476]; restaurants answer late often enough to need a reopen [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Later: no console change this phase; the reopen capability CAP-05 and requirements REQ-11 to REQ-14 move to the Later list. | Keeps 3 repos and 1 wave. | The brief's console step-in is deferred. |
| **B** | Cut: as A, decided as final. | Simplest paper. | Same cost to customers and restaurants as A. |
| **C** | Bring in: tiffin-console becomes a fourth repo. | Delivers support stepping in. | Budget raised from 3 to 4 repos knowingly. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Later: no console change this phase; the reopen capability CAP-05 and requirements REQ-11 to REQ-14 move to the Later list.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q5
- provisional: A — Later. Support seeing and reopening an auto-rejected order is out of this phase: 3 repos, 1 wave. CAP-05 and REQ-11 to REQ-14 move to the Later list, with the trigger that the baseline shows how many auto-rejected orders the restaurant then answers late. JRN-04, exposure E3 and assumption ASM-08 are dropped from this phase or restated as the phone workaround; the PRD does not claim support steps in from the console and says plainly that the brief's console step-in is deferred. requirement REQ-04 stays. "Restaurants answer late often enough to need a reopen" is listed as an open assumption, not built on. (Product Lead, MAN-2477)

## Q4 — Which shape does the phase take when silence happens? · round 1, 4 of 28

- question: Does silence end as today's cancelled status (cancel on silence, candidate 2), or as a new auto-rejected status with new customer words (auto-timeout, candidate 1), or is support only given a queue (console-first)?
- scenario: The brief wants every order to get a clear yes or no quickly and the customer told what is happening. Both shapes give every order an outcome at the 5-minute deadline; they differ in what the customer sees and what is built. Q12 to Q14 settled that candidate 2 needs 1 repo, that the accepted line already says yes, and that the other readers tolerate a timer cancel.
- example: "Shape: cancel on silence. tiffin-orders alone cancels an order whose deadline passes with no answer, using today's cancelled status; no new status value and no customer app change."
- recommendation: A — It does the same job at one repo and removes the new shared value and new words; what it gives up is a bet real use settles, and candidate 1's app change can be added later.
- rests-on: one repo is enough [observed: Tech Lead MAN-2493, answer to Q12]; customers need "didn't respond" apart from "cancelled" [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cancel on silence: tiffin-orders cancels at the deadline using today's cancelled status; no new status value, no customer app change | Removes the shared status value, the app change and new words; 1 repo | The customer learns less; silence is told from a restaurant's no only by the reason on the order |
| **B** | Auto-timeout with a new auto-rejected status and new words | Tells the customer how long to wait and that the restaurant didn't respond | 3 repos, a shared status value, new words to check with the Legal Adviser |
| **C** | Console-first: support sees unanswered orders | 1 repo | Still needs a person per order at dinner time; does not do the job |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: A — Cancel on silence: tiffin-orders cancels at the deadline using today's cancelled status; no new status value, no customer app change
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q15
- provisional: A — cancel on silence. tiffin-orders alone cancels an order whose 5-minute deadline passes with no answer, using today's cancelled status and keeping the silence reason, the time and any late answer on the order; no new status value and no customer app change. The customer is told only what today's app tells them; that gap is accepted because every order still gets an answer. Reversible: candidate 1's app change can be added later. Still assumed: customers do not need "didn't respond" apart from "cancelled", and a bare "cancelled" at dinner time is tolerable (assumption ASM-35). For the paper: the silence reason must be queryable; state what would make us revisit (repeat contacts after silence cancels, repeat orders); check the cancelled line promises no refund.

## Q5 — How many repos and waves does this phase get? · round 1, 5 of 28

- question: How many repos and waves does the cancel-on-silence phase get?
- scenario: The outline's budget was 3 repos and 1 wave. Candidate 2 builds in tiffin-orders only. Q12 confirmed one repo is enough but found new work inside it: durable storage, a scheduler and an atomic claim (the store is an in-memory dict with no scheduler), and nobody knows yet how many instances run or whether that fits one wave.
- example: "Budget: 1 repo (tiffin-orders), 1 wave. The durable storage, scheduler and atomic claim sit inside tiffin-orders; if they do not fit one wave, it returns to the Product Lead as a scope change."
- recommendation: A — Nothing shows one wave is too small, the outcome stays dark until the payment owner answers, and a miss comes back as a scope change.
- rests-on: one repo is enough [observed: Tech Lead MAN-2493, answer to Q12]; the storage, scheduler and claim fit one wave [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 1 repo, 1 wave | Smallest; a miss returns to the Product Lead as a scope change | The storage, scheduler and claim may not fit one wave |
| **B** | 1 repo, 2 waves | Honest to the Tech Lead's cost | Raises the budget on a guess; the customer waits longer |
| **C** | 3 repos, 1 wave (candidate 1's budget) | Matches candidate 1 | Gives up the point of the rival: it removes no cost |

- raiser: product-manager
- blocks: true
- kind: budget
- answer: C — 3 repos, 1 wave (candidate 1's budget)
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q16
- provisional: A — 1 repo (tiffin-orders), 1 wave. The durable storage, scheduler and atomic claim sit inside tiffin-orders; if they do not fit one wave, it returns to the Product Lead as a scope change, not a quiet stretch of the budget. Grounding must name that cost and find how many instances run.

## Q6 — How many repos and waves may this item take, and which in-scope items ship first? · round 1, 6 of 28

- question: How many repos and waves may this item take, and which in-scope items ship first?
- scenario: The brief lists four in-scope areas but no size. Candidate shapes priced from the service catalogue: no-build 0 repos; console-first 1 (tiffin-console); auto-timeout 3 (tiffin-orders, tiffin-common, tiffin-customer-app); full 5.
- example: Budget: 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave. In scope: SCP-01 every new order gets a response deadline and a clear outcome; SCP-02 the customer sees waiting, then yes or no. Later: restaurant reminders and the console queue. Out: payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts.
- recommendation: A — the smallest budget that gives the customer an answer, which is the intent.
- rests-on: Customer app consumes orders-api [observed: service catalogue]; order status type lives in tiffin-common [observed: service catalogue]; repo counts per shape are estimates [assumed]; how often orders go unanswered [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Budget 3 repos, 1 wave; phased: scope item SCP-01 and scope item SCP-02 now, reminders and console queue later | Standalone first phase; every order gets an answer | Support's console load not relieved until later |
| **B** | Budget 5 repos, 2 waves; full scope | Covers the whole brief | Largest cost; wave 2 rests on lessons not yet had |
| **C** | Budget 1 repo, 1 wave; console-first only | Cheapest | Customer hears nothing until support acts |

- raiser: product-manager
- blocks: true
- kind: budget
- answer: A — Budget 3 repos, 1 wave; phased: scope item SCP-01 and scope item SCP-02 now, reminders and console queue later
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q3
- provisional: A. Budget 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave; SCP-01 and SCP-02 in; restaurant reminders and console queue later; payments and refunds, courier choice, menus and prices, ratings, anything after cooking out. Support's dinner-time console load is not relieved by this item. A fourth repo is a scope change that returns to the Product Lead. (Product Lead, MAN-2465)

## Q7 — Which shape do we build for this job, inside the 3-repo, 1-wave budget? · round 1, 7 of 28

- question: Which shape do we build for this job, inside the 3-repo, 1-wave budget?
- scenario: Shapes were priced in round 1; 'full' (5 repos) is over budget. One job, one actor (the customer).
- example: Shape: auto-timeout. Orders service gives each new order a response deadline; if the restaurant has not accepted or rejected by then, the order reaches a clear outcome; the customer app shows waiting, then yes or no. Not chosen: console-first (does not remove the per-order human step at dinner time); no-build (staffing cost grows with orders).
- recommendation: A — the only shape within budget where every order gets an answer without a person.
- rests-on: Support cannot keep up at dinner time [observed: brief]; orders service owns an order's life and customer app consumes it [observed: service catalogue]; 3 repos is enough [assumed]; how often silence happens [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | auto-timeout across tiffin-orders, tiffin-common, tiffin-customer-app | Every order gets an answer with no human | Changes an order's fate without the restaurant's say; silence must be defined |
| **B** | console-first in tiffin-console | Smallest; builds on today | Still one person per order at dinner time |
| **C** | no-build: more support staff | No engineering | Cost every night; does not scale |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: A — auto-timeout across tiffin-orders, tiffin-common, tiffin-customer-app
- answered-by: owner
- owner-note: asked which shape stands when Q4 (cancel on silence) and Q7 disagree, the owner chose: cancel on silence stands (Q4 A); auto-timeout is not built
- round: 1
- applies-to: 2
- from: outline Q4
- provisional: A, auto-timeout. B still needs a person per order at dinner time; C costs money every night and leaves the customer waiting. The deadline can be a setting so the shape rolls back without a rebuild. (Product Lead, MAN-2466)

## Q8 — Does rejecting an order already refund or release the customer's payment? (assumption ASM-15) · round 1, 8 of 28

- question: Does rejecting an order in tiffin-orders today already refund or release the customer's payment?
- scenario: INIT-TIF-007 PRD candidate 1 gives every unanswered order an auto-rejection after 5 minutes (requirement REQ-03). Requirement REQ-15 says the customer's payment for an auto-rejected order is treated exactly as for an order the restaurant rejected today. That holds only if rejection already refunds or releases payment. assumption ASM-15 is a kill assumption with evidence none, and payments are out of scope in the brief.
- example: "Rejecting an order in tiffin-orders makes no payment call (tiffin-orders/app/routes.py:52-55); an auto-rejection uses the same path, so payment is unchanged."
- recommendation: A — The fact is in the code, and the shape rests on it. Refuted now costs one round, and refuted after build costs customers' money.
- rests-on: rejection behaviour in tiffin-orders [observed: tiffin-orders routes, cancel endpoint, lines 52 to 55]; payments may be handled outside these repos [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: rejection already refunds or releases payment, and an auto-rejection can use the same path. | REQ-15 holds as written. | Needs the code read now. | confirmed |
| **B** | Refuted: rejection does not refund or release payment. | Learned now, before more rounds. | The shape reshapes, or payment handling is decided as a scope question. | refuted |
| **C** | Open: the PM brings the answer later. | No effort now. | A kill assumption stays open. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — Refuted: rejection does not refund or release payment.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q1
- provisional: B — refuted. Rejecting an order in tiffin-orders does not refund or release any payment; the code has no payment concept (POST /orders/{id}/cancel, tiffin-orders/app/routes.py:52-55, makes no payment call, the order has no payment field). Restaurant rejection, customer cancel and support cancel all end as cancelled, so there is no separate rejected status. Payments may be handled outside these repos; the code cannot say.
- evidence: none
- asked-to: tech-lead
- checked-by: tech-lead — tiffin-orders/app/routes.py:52-55, tiffin-orders/app/events.py, grep for refund/payment/stripe/charge across tiffin-* repos (MAN-2473)

## Q9 — Is silence at dinner time real? (assumption ASM-01) · round 1, 9 of 28

- question: Do restaurants often fail to answer new orders at dinner time, and where does the support lead's baseline stand?
- scenario: The auto-timeout shape (requirement REQ-03) rests on assumption ASM-01, which today has only the support lead's account in the brief and no figures. The success number, guardrails and the 20% kill threshold are placeholders until the baseline (assumption ASM-19) arrives. If few orders go unanswered, the shape adds little.
- example: "ASM-01 stays open. The support lead brings the baseline (share of dinner-time orders unanswered in N minutes, support calls per night, minutes per call) before the PRD gate. The PRD is not signed on the placeholders."
- recommendation: C — Nobody has the figures yet, and inventing them would make the success and kill numbers look settled. C is the only truthful close.
- rests-on: restaurants often fail to answer at dinner time [assumed: support lead's account in the brief]; no figures exist [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the support lead brought figures that show regular silence at dinner time. | Shape and thresholds rest on data. | No figures are in. | confirmed |
| **B** | Refuted: the figures show few unanswered orders. | Stops a build that adds little. | Reshapes toward console-first or stops. | refuted |
| **C** | Open: the PM brings the support lead's baseline before the PRD gate; promote waits. | No number is invented; thresholds stay provisional. | The PRD cannot be signed until the baseline arrives. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the support lead brought figures that show regular silence at dinner time.
- answered-by: owner
- owner-note: owner's figure, declared: about 30% of orders unanswered after 10 minutes (support lead), 1 to 10 Dec 2026
- round: 1
- applies-to: 2
- from: question-log Q3
- provisional: C — ASM-01 stays open. The support lead brings the baseline (share of dinner-time orders unanswered in N minutes, support calls per night, minutes per call) before the PRD gate; ASM-19 waits on the same figures; success number, guardrails and kill threshold stay provisional and the PRD is not signed on the placeholders. (Product Lead, MAN-2475)
- evidence: declared
- declared-by: support-lead
- checked-by: support-lead — about 30% of orders unanswered after 10 minutes, a figure given by the owner; the support lead's own data file is not yet in a repo

## Q10 — Are 3 repos enough for the auto-timeout shape? (assumption ASM-05) · round 1, 10 of 28

- question: Can tiffin-orders, tiffin-common and tiffin-customer-app alone deliver the auto-timeout shape?
- scenario: The budget is 3 repos and 1 wave. Assumption ASM-05 says that is enough and is a kill assumption. There is no separate rejected status today, so a new auto-rejected value is needed, and the tablet and console must tolerate it.
- example: "A new auto-rejected value in the shared status type is ignored by the restaurant tablet and the console; the timer lives in tiffin-orders; the customer app gains one new status key."
- recommendation: A — The shape is in budget only if the status can change without touching the tablet or console, and the Tech Lead had already read most of this code.
- rests-on: there is no separate rejected status today [observed: tiffin-orders cancel endpoint, Tech Lead MAN-2473]; the tablet and console tolerate a new status value [observed: tiffin-restaurants subscriber and tiffin-console orders list, Tech Lead MAN-2476]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the three repos are enough for the status, the timer and the customer view. | Budget holds. | Support accepting after an auto-reject needs more. | confirmed |
| **B** | Refuted: a fourth repo or a second wave is needed. | Learned now. | Scope change returns to the Product Lead. | refuted |
| **C** | Open: the Tech Lead settles it at grounding. | No effort now. | A kill assumption stays open. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the three repos are enough for the status, the timer and the customer view.
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: assumed
- asked-to: tech-lead
- checked-by: tech-lead — tiffin-common status type, tiffin-restaurants subscriber and routes, tiffin-console orders list, tiffin-customer-app order page, tiffin-orders routes (MAN-2476)
- from: question-log Q4
- provisional: A — confirmed, with one condition. The three repos are enough for the status value (tiffin-common status type), the timer (tiffin-orders) and the customer view (tiffin-customer-app needs the new key, it renders blank on an unknown status). The restaurant tablet ignores the status value and the console never reads cancelled, so neither needs a change for the status. Condition: support accepting an auto-rejected order cannot work as built. The orders accept only allows placed (a change inside tiffin-orders), and the console list is filtered to placed, so support would never see the order; showing it needs a tiffin-console change, a fourth repo.

## Q11 — The other open assumptions of candidate 1 · round 1, 11 of 28

- question: How should the assumptions assumption ASM-02, assumption ASM-03, assumption ASM-04, assumption ASM-06, assumption ASM-07, assumption ASM-09, assumption ASM-10, assumption ASM-11, assumption ASM-12, assumption ASM-13, assumption ASM-14, assumption ASM-16, assumption ASM-17, assumption ASM-18, assumption ASM-20, assumption ASM-21, assumption ASM-22, assumption ASM-23, assumption ASM-24, assumption ASM-25, assumption ASM-26, assumption ASM-27, assumption ASM-28 and assumption ASM-29 be closed?
- scenario: Candidate 1 still lists them open and a live PRD carries no open assumption at the gate. Most repeat an outline fact in other words. The Tech Lead's reading (MAN-2473, MAN-2476) settles several, and the rest need data nobody has yet.
- example: "ASM-02, 03, 17 to 24 stay open for the support lead; ASM-11, 12, 25, 26, 27 stay open for the Legal Adviser; ASM-07, 13, 14, 29 are carried to grounding; ASM-06 and ASM-04 confirmed; assumption ASM-08, 09, 10, 16, 28 refuted."
- recommendation: A — Each close follows what the Tech Lead found or names who brings the missing answer; none invents a fact.
- rests-on: the tablet and console ignore the new status [observed: tiffin-restaurants subscriber and tiffin-console orders list, Tech Lead MAN-2476]; accept only allows a placed order [observed: tiffin-orders routes, Tech Lead MAN-2476]; the baseline and Legal's view do not exist yet [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept the recommended closes: code facts as the Tech Lead found; ASM-07, ASM-13, ASM-14 and ASM-29 carried to grounding; the support lead's and the Legal Adviser's items open for the PM to bring; ASM-04 confirmed. | One answer; every unknown has an owner. | A wrong close is caught only at grounding or the gate. | carried |
| **B** | Accept the code-fact closes and ASM-04; go through the support lead and Legal rows one by one. | Settles what is checked. | Another round trip each. | open |
| **C** | Go through all one by one. | Full control. | Over the round's question cap. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Go through all one by one.
- answered-by: owner
- owner-note: individual closes by the owner: ASM-01, 02, 03 confirmed (owner figure about 30% unanswered after 10 min, support lead, 1 to 10 Dec 2026); ASM-04 confirmed; ASM-06 confirmed; ASM-07 carried to grounding; ASM-08, 09, 10 refuted; ASM-11, 12 confirmed by owner (5 min fair); ASM-13, 14 carried to grounding; ASM-16 refuted; ASM-17, 18 closed (total dinner-time contacts per 100 orders is counted); ASM-19 to 24 owner declared 20% unanswered, about 5% customers affected, about INR 120 per contact (not reconciled with 30% after 10 min); ASM-25, 26 owner spoke to Legal and wants refund words (money safe, automatic refund in 7 days) in the customer line, refund and payment in a separate PRD; ASM-27 confirmed by owner; ASM-28 refuted; ASM-29 confirmed
- round: 1
- applies-to: 2
- evidence: assumed
- checked-by: tech-lead — tiffin-restaurants subscriber and routes, tiffin-console orders list, tiffin-orders routes (MAN-2473, MAN-2476)
- from: question-log Q6
- provisional: A — accept all the recommended closes. Confirmed: ASM-06 (with the Tech Lead's condition) and ASM-04. Refuted: ASM-08, ASM-09, ASM-10, ASM-16, ASM-28. Carried to grounding (Tech Lead): ASM-07, ASM-13, ASM-14, ASM-29. Open for the support lead with the baseline before the PRD gate: ASM-02, ASM-03, ASM-17 to ASM-24. Open for the Legal Adviser, the PM brings the answer before the gate: ASM-11, ASM-12, ASM-25, ASM-26, ASM-27. (Product Lead, MAN-2478)

## Q12 — The customer's own cancel · round 1, 12 of 28

- question: What does a customer see when they cancel their own order while it is waiting for the restaurant?
- scenario: Requirement REQ-17 and journey JRN-06 (step 3) say the customer "sees the cancel as they do today". Nothing in this PRD says what that is. Requirement REQ-09 and message MSG-03 say what a customer sees when an order becomes cancelled ("Your order was cancelled and will not be made", then order again or choose another restaurant). A cancelled order is one state (state STA-03) whoever cancels it, so the PRD must say whether a customer who cancelled themselves sees MSG-03 or something else. Left as it is, the build guesses a customer-visible message.
- example: "REQ-17: when the customer cancels an order that is awaiting-answer, the order ends cancelled, the deadline stops applying, the customer sees MSG-03, and the order is never auto-rejected afterwards."
- recommendation: A — The PRD already defines one state with one meaning, and A is the only option that adds no new words and needs no fact nobody has. B waits on a lookup, C adds copy for a case that is not the job.
- rests-on: the customer can cancel a waiting order today [assumed]; the words the customer sees on their own cancel today are not known [assumed]; MSG-03 does not name who cancelled [observed: docs/prd/INIT-TIF-007/1.md, MSG-03]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | One message for the cancelled state: a customer who cancels sees MSG-03 as for any cancel; REQ-17 and JRN-06 cite MSG-03 instead of "as today". | One state, one wording; no new copy; Legal checks one sentence. | Changes today's screen if today's text differs; "does not say who cancelled" is a little odd to the person who did it. |
| **B** | Keep today's text: the customer's own cancel keeps whatever the app says today, and the PRD names those words (the Tech Lead reads them first). | Nothing changes for a flow that works. | Two texts for one state; the PRD cannot be signed until someone reads today's words. |
| **C** | New message: add a message for the customer's own cancel ("You cancelled your order. It will not be made.") with its next step. | Says exactly what happened to the person who did it. | New copy for a case this phase did not need; one more sentence for the Legal Adviser. |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: C — New message: add a message for the customer's own cancel ("You cancelled your order. It will not be made.") with its next step.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q7
- provisional: A — a customer who cancels their own waiting order sees MSG-03, the same as for any cancel; REQ-17 and JRN-06 step 3 cite MSG-03 instead of "as they do today". The Tech Lead reads today's cancel screen and flags it if the words differ. (Product Lead, MAN-2481)

## Q13 — A guardrail that restaurants cannot move · round 1, 13 of 28

- question: Which guardrail tells us the shape is not cancelling orders restaurants would have made, given that an auto-rejected order disappears from the restaurant's tablet?
- scenario: The success measure's guardrail says "no more than 10% of auto-rejected orders answered by the restaurant within 10 minutes after the deadline (counted from data flow D1)", and the Later item for support reopen is to be revisited when that count shows restaurants answering late (assumption ASM-31). But the PRD itself says an auto-rejected order drops off the restaurant's tablet and staff cannot see it (the actors section, journey JRN-02 step 3; the Tech Lead found the tablet removes any order that is not waiting). So staff can answer late only in the short gap before their tablet refreshes. The count will read near zero whether or not restaurants are slow but open, so the guardrail cannot fail and the reopen trigger cannot fire. The acceptance-share guardrail and the 20% kill threshold are not affected.
- example: "Guardrail: restaurant acceptance share no more than 5 points below baseline over the 4 weeks after the switch is on. Kill: auto-rejections over 20% of dinner-time orders for 2 consecutive weeks. A late restaurant answer is recorded on the order (REQ-04) but is not a measure, because staff cannot see an auto-rejected order. Support reopen is revisited if support contacts about auto-rejected orders show it is needed."
- recommendation: A — It removes a number the design makes true by itself and keeps the two measures that can fail, without raising the budget. B is the honest fix for the measure but belongs to a later phase.
- rests-on: the tablet removes any order that is not waiting [observed: Tech Lead, MAN-2476]; a support contact tag for "will my order be made" exists [assumed]; restaurants answer late often enough to need a reopen [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Drop the late-answer guardrail. Keep the acceptance-share guardrail (no more than 5 points below baseline) and the kill threshold (auto-rejections over 20% of dinner-time orders for 2 weeks). The reopen item is revisited when support is contacted about auto-rejected orders (needs the reason tag, assumption ASM-17). Requirement REQ-04 still records a late answer, but it is not a measure. | Every remaining measure can fail; no repo added. | The reopen trigger depends on a contact tag nobody has confirmed exists. |
| **B** | Make the late answer countable: the tablet keeps showing an auto-rejected order for 10 minutes so staff can still answer. | The guardrail means what it says. | A change in tiffin-restaurants, a fourth repo; breaks the budget (3 repos, 1 wave) and contradicts the Later list. |
| **C** | Keep the guardrail as written and say it is weak: it will read near zero. | No change to the paper. | A measure that cannot fail looks like protection and gives none; customers could lose food restaurants would have made with no signal. |

- raiser: product-manager
- blocks: true
- kind: success
- answer: C — Keep the guardrail as written and say it is weak: it will read near zero.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q8
- provisional: A — drop the late-answer guardrail; keep the acceptance-share guardrail and the 20% kill threshold; REQ-04 still records a late answer as data, not a measure; the support-reopen item in Later names ASM-17 (the support contact tag) as unconfirmed and says the reopen trigger has no signal if the tag cannot exist; B (showing auto-rejected orders on the tablet for 10 minutes) is named as the later-phase fix. (Product Lead, MAN-2482)

## Q14 — Orders already carrying a deadline when the switch or setting changes · round 1, 14 of 28

- question: When the silence outcome is switched off, or the deadline setting is changed, what happens to orders that already carry a deadline?
- scenario: Requirement REQ-16 says orders that already have a deadline keep it. Requirement REQ-07 says that with the silence outcome off an unanswered order stays awaiting-answer, and the rollback section says turning it off returns to today's behaviour. These disagree for an order placed before the switch is turned off: it carries a deadline, and the customer was told "You will hear from us within 5 minutes" (message MSG-01). The build would guess whether that order is still auto-rejected. The same gap exists if the deadline value is changed while orders wait. Turning the outcome off is the rollback if auto-rejection goes wrong, so the answer decides what a rollback does at dinner time.
- example: "Requirement REQ-07: when the silence outcome is switched off, no order is auto-rejected, including an order that already carries a deadline; it stays awaiting-answer and the customer sees MSG-01 without a time. A changed deadline value applies only to orders that get a deadline after the change."
- recommendation: A — The point of the off setting is to stop auto-rejection when it goes wrong, and B keeps it going. The cost of A is the state customers are in today.
- rests-on: orders carrying a deadline exist at the moment of a switch-off [assumed]; the customer sees MSG-01 with a time while the outcome is on [observed: docs/prd/INIT-TIF-007/1.md, MSG-01]; the rollback is meant to return to today's behaviour [observed: docs/prd/INIT-TIF-007/1.md, nfr Rollback]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Off means off: when the outcome is switched off, no order is auto-rejected, including orders that already carry a deadline; they stay awaiting-answer as today. A changed deadline value applies only to orders that get a deadline after the change. | The rollback stops auto-rejection at once; one rule. | Customers already told "within 5 minutes" are then left waiting as they are today. |
| **B** | Deadlines already set stand: orders that carry a deadline are still auto-rejected at it after the switch is turned off; only orders without one stay waiting. | Customers get the answer they were promised. | The rollback keeps cancelling orders for up to the deadline length after it is pulled. |
| **C** | Recompute: the switch and the setting apply to every waiting order at once (off removes deadlines; a new value restarts each deadline from the change). | One rule for all waiting orders. | A restarted deadline breaks the time customers were told; more to build and test. |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: C — Recompute: the switch and the setting apply to every waiting order at once (off removes deadlines; a new value restarts each deadline from the change).
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q9
- provisional: A — off means off: with the silence outcome off no order is auto-rejected, including orders that already carry a deadline; they stay awaiting-answer. A changed deadline value applies only to orders that get a deadline after the change and does not override the off switch. A customer already shown MSG-01 with a time keeps that text and may wait past it. (Product Lead, MAN-2483)

## Q15 — Closes for three new assumptions · round 1, 15 of 28

- question: How should assumption ASM-30, assumption ASM-31 and assumption ASM-32 be closed?
- scenario: The revised PRD added three assumptions that no question has covered. Assumption ASM-30: the customer's payment is handled outside the tiffin repos and its owner (named by the Product Lead) can say how payment is released on an order that ends unmade; the silence outcome stays off in production until then (requirement REQ-18). Assumption ASM-31: restaurants answer late, after an auto-rejection, often enough to need a support reopen; after Q8 its trigger is support contacts about auto-rejected orders, not a late-answer count. Assumption ASM-32: a customer can cancel an order today while it is awaiting an answer (requirement REQ-17 guards that case). A live PRD carries no open assumption at the gate, and an owner or outside party's answer that is not here yet is brought by the PM and waits in the decision packet.
- example: "ASM-30 open (payment owner, named by the Product Lead, release); ASM-31 open (support lead, prd-gate); ASM-32 carried to grounding (Tech Lead): if false, REQ-17 is dropped and the deadline is the only way out of waiting."
- recommendation: B — ASM-32 is a code fact the Tech Lead already has open; asking now costs one reply and removes a guess from two requirements. ASM-30 and ASM-31 are answers nobody has yet, so open with an owner is the only truthful close.
- rests-on: the customer's payment is handled outside the tiffin repos [assumed]; support contacts about auto-rejected orders can be told apart [assumed]; the customer can cancel a waiting order today [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Recommended closes: ASM-30 open, the Product Lead names the payment owner and brings the answer; ASM-31 open for the support lead with the baseline; ASM-32 carried to grounding for the Tech Lead (if false, REQ-17 is dropped). | Each unknown has an owner and a stage; nothing invented. | The PRD cannot be signed until the payment owner and the support lead have answered; a wrong ASM-32 is caught only at grounding. | carried |
| **B** | As A, but ASM-32 is checked now: the Tech Lead reads the customer app and the orders service today and confirms or refutes it before the round ends. | The paper is right before it is promoted; REQ-17 and the cancel message do not rest on a guess. | One more round trip. | open |
| **C** | Go through the three one by one. | Full control. | Over the round's pace; three more questions. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Go through the three one by one.
- answered-by: owner
- owner-note: owner then closed the three one by one: ASM-30 refuted (payment handled inside the tiffin repos; the Tech Lead found no payment code in any tiffin repo, MAN-2473, so this contradicts the code read); ASM-31 refuted (restaurants rarely answer late; no data given); ASM-32 confirmed (a customer can cancel today; the Tech Lead found no cancel in the customer app, MAN-2485, and no location was given)
- round: 1
- applies-to: 2
- evidence: assumed
- from: question-log Q10
- provisional: B — ASM-30 open: the payment owner is outside the tiffin repos and unnamed; the Product Lead names them (Chief of Staff asked) and brings their answer to the decision packet; the silence outcome stays off (REQ-18) until then. ASM-31 open for the support lead, who brings the baseline of support contacts about auto-rejected orders before the PRD gate. ASM-32 checked now by the Tech Lead (customer app and orders service), confirmed or refuted before the round ends; if false REQ-17 is dropped. (Product Lead, MAN-2484)

## Q16 — Can a customer cancel while waiting? · round 1, 16 of 28

- question: Can a customer cancel their own order today while it is still waiting for the restaurant, and what do they see when they do?
- scenario: Assumption ASM-32 says a customer can cancel a waiting order today. Requirement REQ-17 and journey JRN-06 rest on it. The orders service cancel route (POST /orders/{id}/cancel, tiffin-orders/app/routes.py:52-55, which the Tech Lead read for MAN-2473) ends an order as cancelled, but nobody has said whether the customer app offers it to the customer, or what words it shows afterwards. If a customer cannot cancel, REQ-17 has nothing to guard and is dropped. If the words differ from message MSG-03, the owner decides whether that change is acceptable.
- example: "Confirmed: the customer app order page offers Cancel while the order is placed (tiffin-customer-app/<file>:<line>) and calls POST /orders/{id}/cancel; afterwards it shows '<words>'."
- recommendation: A — The Tech Lead holds the code and it costs one read; C leaves two requirements resting on a belief. The code decides between A and B, and the question is asked so the fact is read, not guessed.
- rests-on: the orders service can end an order as cancelled [observed: tiffin-orders/app/routes.py:52-55, MAN-2473]; the customer app offers cancel while an order waits [assumed]; the words shown after a customer cancels [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: a customer can cancel a waiting order today; say where (file, line) and the words shown afterwards. | REQ-17 and JRN-06 stand as written. | If the words differ from MSG-03, the owner is asked. | confirmed |
| **B** | Refuted: a customer cannot cancel a waiting order today; say what they can do. | The paper is right before promotion. | REQ-17 and JRN-06 are dropped and the cancel row in the negative paths changes. | refuted |
| **C** | Open: carried to grounding for the Tech Lead as it stands. | No work now. | REQ-17 and the cancel message rest on a guess until grounding. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: a customer can cancel a waiting order today; say where (file, line) and the words shown afterwards.
- answered-by: owner
- owner-note: the owner confirmed a customer can cancel a waiting order, against the Tech Lead's reading that the customer app has no cancel button (MAN-2485); the file, line and words shown afterwards were not given
- round: 1
- applies-to: 2
- evidence: none
- asked-to: tech-lead
- checked-by: tech-lead — tiffin-customer-app/app/orders/[id]/page.tsx:6-23, tiffin-customer-app/lib/orders.ts, tiffin-orders/app/routes.py:52-55 (MAN-2485)
- from: question-log Q11
- provisional: B — refuted. A customer cannot cancel a waiting order from the customer app today: the order page shows one line of text and polls every 10 seconds, with no button or handler, and lib/orders.ts has only getOrder. Today's words: a placed order shows "We've sent your order to the restaurant." and a cancelled order shows "Your order was cancelled." (no follow-up, not MSG-03). The orders service cancel route moves PLACED or ACCEPTED to CANCELLED; which other repo calls it was not read. REQ-17 and JRN-06 have nothing to guard and are dropped, or rewritten as new work that adds a Cancel button (a scope decision). (Tech Lead, MAN-2485)

## Q17 — Is one repo (tiffin-orders) enough for cancel on silence? (assumption ASM-05) · round 1, 17 of 28

- question: Can tiffin-orders alone set a 5-minute deadline on each new order, cancel at it through today's cancelled status, and keep reason, time and late answer on the order?
- scenario: Candidate 2 builds only in tiffin-orders. The Tech Lead confirmed 3 repos for candidate 1 (assumption ASM-05, as the outline recorded it) but read only the cancel route, not a timer and a kept reason. Assumption ASM-05 is a kill assumption: if false, candidate 2 needs a second repo and falls outside its 1-repo budget.
- example: "Assumption ASM-05 confirmed: tiffin-orders starts the deadline when an order is placed, cancels at it through the path a restaurant rejection takes, and keeps reason, time and late answer on the order (Tech Lead, MAN-2493)."
- recommendation: A — The fact is checkable today and the shape rests on it, so it is asked now with the Tech Lead as checker.
- rests-on: tiffin-orders owns the order status and the cancel path [observed: Tech Lead MAN-2476]; tiffin-orders can run a timer and keep extra fields [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: tiffin-orders can do all three | Candidate 2 stands at 1 repo and 1 wave | Rests on one code read | confirmed |
| **B** | Refuted: a second repo or shared change is needed | Learned now, before the gate | Candidate 2 loses its cost advantage | refuted |
| **C** | Carried to grounding (Tech Lead, /ground-prd) | Cheap now | A kill assumption stays unsettled while the shape is judged | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: tiffin-orders can do all three
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: none
- asked-to: tech-lead
- checked-by: tech-lead — tiffin-orders app/routes.py:34-52, 38-39, 73-76, app/store.py:1; tiffin-common tiffin_common/status.py; tiffin-restaurants app/routes.py, subscriber.py; events.py:20-21 (MAN-2493)
- from: question-log Q12
- provisional: A — confirmed, with conditions. tiffin-orders alone can start the deadline in place(), cancel at it through the _move path, and keep reason, time and late answer on the order; tiffin-common, tiffin-restaurants, the customer app and the console need no change. The cost is higher than candidate 2 states: the store is an in-memory dict, there is no scheduler and no settings reading, so durable storage, a scheduler and an atomic claim are new work inside tiffin-orders; the deadline job may cancel only a placed order; the late answer is recorded in the existing 409 branch; requirement REQ-07 must say what "without a rebuild" means. assumption ASM-33 stays open.

## Q18 — Does the customer app's existing accepted line tell the customer the restaurant will make it? (assum · round 1, 18 of 28

- question: Does the customer app already show a line for an accepted order that tells the customer the restaurant will make it?
- scenario: Candidate 2 changes no customer app words, and message MSG-02 (the accepted line) has no words in the PRD because the Tech Lead read only the placed and cancelled lines (MAN-2485). If the app has no line for accepted, it needs a change: a second repo, outside the 1-repo budget. Assumption ASM-33 has evidence none and is checkable in tiffin-customer-app.
- example: "Assumption ASM-33 confirmed: the order page shows 'The restaurant is making your food.' for accepted (tiffin-customer-app/app/orders/[id]/page.tsx:7)."
- recommendation: A — The fact is checkable today and the accepted message needs its words.
- rests-on: the app shows one line of text and polls every 10 seconds [observed: Tech Lead MAN-2485]; the accepted line exists and says yes [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the app shows a line that says the restaurant will make it (words and file quoted) | MSG-02 gets real words; candidate 2 stays at 1 repo | Rests on one code read | confirmed |
| **B** | Refuted: the app shows nothing useful for accepted | Learned now; PM decides cut, later or bring-in | Candidate 2 needs a second repo or stops telling the customer yes | refuted |
| **C** | Carried to grounding (Tech Lead, /ground-prd) | Cheap now | MSG-02 stays without words; a user-visible message unsettled | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the app shows a line that says the restaurant will make it (words and file quoted)
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: none
- asked-to: tech-lead
- checked-by: product-lead — tiffin-customer-app/app/orders/[id]/page.tsx:7 (MAN-2494)
- from: question-log Q13
- provisional: A — confirmed. The order page shows "The restaurant is making your food." for an accepted order (WORDS map, tiffin-customer-app/app/orders/[id]/page.tsx:7); MSG-02 uses those words with no app change. For grounding: tiffin-orders returning exactly "accepted" is not checked (the page shows blank for an unknown status); the line would also show for any new accept path; the app has no "rejected" line, so a reject reads correctly only because it maps to cancelled.

## Q19 — Do the other readers of order events handle a timer cancel? (assumption ASM-34) · round 1, 19 of 28

- question: Do the services that read order events already tolerate a cancel that no restaurant staff made, for an order still placed?
- scenario: Candidate 2 cancels an order at the deadline with no restaurant action. Assumption ASM-34 (evidence none) says the readers of order events handle it. The catalogue lists two readers, tiffin-restaurants (read by the Tech Lead, MAN-2493) and tiffin-couriers (unread). If a reader breaks or misleads, it needs a change: a second repo, outside the 1-repo budget.
- example: "Assumption ASM-34 confirmed: tiffin-restaurants clears the order on any non-placed event; tiffin-couriers ignores every event except order.ready (tiffin-couriers/app/subscriber.py:4-9)."
- recommendation: A — One small read away from certain, and C leaves a cross-repo dependency unchecked.
- rests-on: tiffin-restaurants tolerates it [observed: Tech Lead MAN-2493]; tiffin-couriers consumes order-events [observed: config/service-catalog-drivestream-lab.yaml]; tiffin-couriers tolerates it [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: both readers take it as any cancel (sources quoted) | Candidate 2 stays at 1 repo | Rests on two code reads | confirmed |
| **B** | Refuted: a reader breaks or misleads (say how) | Learned now | Candidate 2 needs a second repo or holds the cancel | refuted |
| **C** | Carried to grounding (Tech Lead, /ground-prd) | Cheap now | A cross-repo risk stays unchecked | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: both readers take it as any cancel (sources quoted)
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: none
- asked-to: tech-lead
- checked-by: product-lead — tiffin-couriers app/subscriber.py:4-9 (HEAD fc603d8, local checkout); tech-lead — tiffin-restaurants subscriber (MAN-2493); answered in MAN-2495
- from: question-log Q14
- provisional: A — confirmed. tiffin-couriers returns immediately unless the event is order.ready (app/subscriber.py:4-9), so a cancel of a placed order is dropped; offers are made only on order.ready, so none exists to clean up; tiffin-restaurants clears the order on any non-placed event (MAN-2493). Only the two catalogue readers were checked, in the local checkout. A cancel after order.ready leaves a stale offer, which is after cooking and out of scope.

## Q20 — What do the waiting, accepted and cancelled lines say, and what can the customer do next? · round 1, 20 of 28

- question: What does the customer see while waiting, when accepted and when cancelled, given the app is not changed?
- scenario: Candidate 2 changes no app words. The customer sees today's lines: waiting "We've sent your order to the restaurant.", accepted "The restaurant is making your food." (Q13), cancelled "Your order was cancelled.". The cancelled line is the same whoever or whatever cancelled, names no reason, no next step and nothing about money. The readiness bar wants every wait and cancel to say what happened and what to do next; fixing that needs an app change, a second repo outside the budget chosen in Q16.
- example: "Messages message MSG-01, message MSG-02 and message MSG-03 are the app's existing lines, unchanged. The cancelled line offers no next step; telling the customer how long to wait, that the restaurant didn't respond and what to do next is Later, revisited on the signal in assumption ASM-35."
- recommendation: C — It keeps the 1-repo budget and names the gap with its signal, which A lacks; B is candidate 1 and contradicts Q15.
- rests-on: the three lines read as stated [observed: Tech Lead MAN-2485, Q13]; a bare "cancelled" is tolerable at dinner time [assumed]; the customer can order again [observed: no cancel and no reopen in this phase, assumption ASM-32]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Today's three lines unchanged; no next step | No app change; no new words | The gap is accepted without a signal to revisit |
| **B** | New words in the app (wait time; "the restaurant didn't respond, you can order again") | Customer told what happened and what to do | A second repo and a Legal check on new words; contradicts Q15 |
| **C** | Today's lines now; wait-time and next-step words are a named later item with a stated signal to revisit | 1 repo; the gap is named with when to reverse it | Same gap as A until the later phase ships |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B — New words in the app (wait time; "the restaurant didn't respond, you can order again")
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q17
- provisional: C — the customer keeps today's three lines (waiting "We've sent your order to the restaurant.", accepted "The restaurant is making your food.", cancelled "Your order was cancelled."); wait-time and next-step words are a named later item with a stated signal. Recorded as an accepted exception to the next-step bar for the cancelled and waiting lines, pointing to this decision. The PM must make the reversal signal in ASM-35 measurable (metric, where read, threshold, review date), list "a bare cancelled is tolerable at dinner time" as an assumption that can fail, and get the Legal Adviser's check of the cancelled line on a silence cancel (assumption ASM-25); the line must not promise or imply a refund.

## Q21 — Which consequences of cancel on silence do you accept: states, exposure, Later items? · round 1, 21 of 28

- question: Do you accept the three states, the customer's exposure and the four Later items that follow from cancel on silence?
- scenario: Cancel on silence changes what candidate 1 had settled. (1) States: awaiting-answer, accepted, cancelled; a silence cancel is today's cancelled status, with the reason (no response), time and late answer as data on the order (D1); a late restaurant answer changes nothing; the cost is that a reader tells silence from a restaurant's no only by the reason on the order. (2) Exposure: the customer sees waiting, then yes or cancelled in today's words and is not told it was for silence; nothing new is shown to restaurant staff or support. (3) Later items, each needing a second repo: how long to wait; "the restaurant didn't respond" with a next step; the refresh-failure words; support seeing and reopening a silence-cancelled order from the console, so "support stepping in from the console" is deferred, not met.
- example: "States: awaiting-answer, accepted, cancelled; a silence cancel is the cancelled status with reason, time and late answer on the order. Exposure: the customer sees today's lines. Later: wait time, 'didn't respond' with a next step, refresh-failure words, and support reopen from the console."
- recommendation: A — Each follows from the shape and the budget already chosen, and the Later items carry named triggers.
- rests-on: the tablet and console list only waiting orders [observed: Tech Lead MAN-2476]; the cancel reaches other readers as any cancel [observed: Q14]; the later items need a second repo [observed: Tech Lead MAN-2476, MAN-2485]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept all three as written | One answer; keeps 1 repo | The brief's "support stepping in" and "told while waiting" are met only as today |
| **B** | Accept some (name which, and what to change in the rest) | Decides each on its merits | The paper changes where you disagree |
| **C** | Reject all: bring support's console step-in or the customer words into this phase | Meets more of the brief | A second repo; contradicts Q15 and Q16 |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Accept all three as written
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q18
- provisional: A — all three accepted as written: three states (awaiting-answer, accepted, cancelled; silence is the cancelled status with reason, time and late answer on the order); the customer sees today's lines and is told nothing new; four Later items (wait time, "didn't respond" with a next step, refresh-failure words, support reopen from the console) with their triggers (assumption ASM-35, assumption ASM-17, assumption ASM-31). The brief's "support stepping in from the console" is deferred, not met; customers are told no more than today; the support-reopen trigger has no signal if the contact log has no reason tag.

## Q22 — Is "customers need 'didn't respond' told apart from 'cancelled'" an accepted bet? (assumption ASM-35 · round 1, 22 of 28

- question: Do you accept assumption ASM-35 as a risk, with a signal that would show it false?
- scenario: Candidate 2 shows a silence-cancelled customer the same bare "Your order was cancelled." as one whose restaurant said no. If customers need to know the restaurant did not answer, or what to do next, contacts and abandoned orders stay high and candidate 1's customer words must be brought in (a second repo). Assumption ASM-35 is a behaviour bet only real use settles; it needs a measure and a threshold that would show it false.
- example: "Assumption ASM-35 accepted-risk, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead; then the Later customer-words item is brought in."
- recommendation: A — It is the only honest close for a bet real use settles, and its signal can fail; the threshold stays a placeholder until the baseline arrives.
- rests-on: support's contact log can tell contacts about a silence-cancelled order from other contacts [none]; a bare "cancelled" is tolerable [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted-risk, shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead, reviewed by the Product Lead; then the Later customer-words item is brought in | The bet is explicit, can fail, and names who reads it and when | The 30% is a placeholder until support's baseline arrives; needs a contact reason tag or a manual tally | accepted-risk |
| **B** | Accepted-risk with a different signal or threshold (name it) | Fits what support can measure | You supply a number nobody has | accepted-risk |
| **C** | Refuted now: bring candidate 1's customer words into this phase | Safest for the customer | Contradicts Q15 to Q17 and the 1-repo budget | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted-risk, shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead, reviewed by the Product Lead; then the Later customer-words item is brought in
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: assumed
- from: question-log Q19
- provisional: A — accepted-risk. Assumption ASM-35 is accepted, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead; then the Later customer-words item is brought in. The 30% is a placeholder until support's baseline arrives and is re-set against it at the 4-week review; the signal needs a contact reason tag or a manual tally, put on the switch-on checklist; the abandonment rate on silence-cancelled orders is a second reading with no threshold yet.
- shown_false_by: more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks after the switch

## Q23 — How often does an order go unanswered, what does each cost, and how much do we trust those? · round 1, 23 of 28

- question: How often does an order go unanswered, what does each cost, and how much do we trust those numbers?
- scenario: The brief says restaurants answer late or never and support phones them, but gives no count, cost or source. The job wording is mine and needs the PM's confirmation.
- example: Restaurants leave some new orders unanswered, mostly at dinner time. Support finds them in the console and phones the restaurant; the customer waits without knowing. Frequency and cost per call are not yet measured [assumed: support lead's account].
- recommendation: A — takes the brief at its word without inventing figures and carries the gap as a visible assumption.
- rests-on: Restaurants often fail to answer at dinner time [assumed: support lead's brief]; support phones restaurants from the console today [observed: brief and service catalogue]; no frequency or cost data exists [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Record the problem as assumed from the support lead's account, no numbers; baseline confirmed before the PRD gate | Fastest and honest | Success numbers rest on a guessed baseline |
| **B** | PM gives the numbers now and they are recorded as observed | Real baseline | Delays the outline |
| **C** | Park it: the support lead confirms the figures by the PRD gate | Outline proceeds with a named owner | Scope may be planned on a smaller problem than believed |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: A — Record the problem as assumed from the support lead's account, no numbers; baseline confirmed before the PRD gate
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q1
- provisional: A, with an addition: record the problem as assumed and make the baseline (share of dinner-time orders with no answer in N minutes, support calls per night, minutes per call) a named open item the support lead brings before the PRD gate. Job wording confirmed, extended to the customer who waits and never hears back; support console and phone workflow stays in scope; 'quickly' stays a word until N is set from the baseline. (Product Lead, MAN-2463)

## Q24 — What makes this the time to do it, and what happens if nothing ships? · round 1, 24 of 28

- question: What makes this the time to do it, and what happens if nothing ships?
- scenario: The brief says support can't keep up at dinner time but names no date or trigger. A decision to do it is not a trigger.
- example: No dated trigger. Support cannot cover unanswered orders at dinner time today. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support.
- recommendation: A — follows the brief's own words and invents no date.
- rests-on: Support cannot keep up at dinner time [observed: brief]; no dated trigger exists [assumed]; how many customers are affected [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | No dated trigger; go on because dinner-time support load is already beyond capacity; harm high for customers, medium for support | Honest, no invented date | Nothing to be late against |
| **B** | PM names a trigger (date, campaign, growth target) | Gives a deadline | Needs a fact not given |
| **C** | No trigger and harm low: queue behind other work | Frees capacity | Contradicts the brief |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: B — PM names a trigger (date, campaign, growth target)
- answered-by: owner
- owner-note: the owner chose that the PM names a trigger but named none (no date, campaign or target given); no dated trigger is on file
- round: 1
- applies-to: 2
- from: outline Q2
- provisional: A. No dated trigger. Support cannot cover unanswered orders at dinner time today. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support. (Product Lead, MAN-2464)

## Q25 — When the deadline passes with no answer, what outcome does the order reach, and who can st? · round 1, 25 of 28

- question: When the deadline passes with no answer, what outcome does the order reach, and who can still change it?
- scenario: The brief wants a clear yes or no but does not say which one silence gives or what a late answer does. Support can accept or cancel orders in the console today.
- example: When a restaurant has not accepted or rejected within the response deadline, the order is automatically rejected as unanswered and the customer is told no. A late answer does not change it; support can still reopen it from the console. Money outcomes are out of scope.
- recommendation: A — a clear no never makes a promise the restaurant did not make.
- rests-on: Support can accept or cancel orders in the console today [observed: service catalogue]; restaurants often never answer [assumed: support lead's account]; refund behaviour on rejection is unknown [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Silence = no: auto-rejected as unanswered; late answer changes nothing; support may reopen | Never commits a restaurant to an unseen order; clear no | Restaurants about to accept lose the order |
| **B** | Silence = yes: auto-accepted | Fewer lost orders | Promises food nobody agreed to make |
| **C** | Silence = hand to support, 'needs support' | Humans decide hard cases | Support cannot keep up; console queue is later |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Silence = no: auto-rejected as unanswered; late answer changes nothing; support may reopen
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q5
- provisional: A. Silence means no: the order is auto-rejected as unanswered and the customer told no; a late answer changes nothing; support can reopen from the console and the reopen must tell the customer again. Customer text says 'restaurant didn't respond'. Whether rejection already triggers a refund is a dependency for the Tech Lead. Deadline and outcome are settings. (Product Lead, MAN-2467)

## Q26 — Which exposures and kept data do you accept? · round 1, 26 of 28

- question: Which exposures and kept data do you accept?
- scenario: E1 customer sees waiting, then yes or 'restaurant didn't respond'; E2 restaurant staff see the order auto-rejected; E3 support sees it marked auto-rejected; D1 outcome, reason and time stored on the order. No live PRD exists, so no adjacent line is touched.
- example: Exposures: the customer sees waiting, then yes or 'restaurant didn't respond' (E1). Restaurant staff and support may see the order as auto-rejected for no response (E2, E3), if existing status display allows; Tech Lead to confirm. Data kept: outcome, reason and time on the order in the orders service, to count the success measure (D1).
- recommendation: A — covers the customer and the measurement and records the rest as an assumption rather than widening scope.
- rests-on: Orders service owns an order's life [observed: service catalogue]; restaurants shows the new order on the tablet and console shows open orders [observed: service catalogue]; whether they show a new status without change [none]; Legal's view on the wording [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept E1 and D1; E2 and E3 as assumptions for the Tech Lead; any restaurants/console change is a scope change | Customer and measurement covered in budget | Tablet or console may not show the status |
| **B** | Accept E1 and D1 only; E2 and E3 out | Cleanest budget | Restaurants see orders vanish unexplained |
| **C** | Accept all four including tablet and console changes | Everyone sees the same truth | Breaks the 3-repo budget |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — Accept E1 and D1; E2 and E3 as assumptions for the Tech Lead; any restaurants/console change is a scope change
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q6
- provisional: A, item by item. E1 accepted, Legal Adviser checks the wording. E2 and E3 accepted only as assumptions; a change in tiffin-restaurants or tiffin-console is a scope change back to the Product Lead. D1 accepted; PM checks it holds no personal data beyond the order, else ask Legal. (Product Lead, MAN-2468)

## Q27 — Do you accept these order states and lifecycle stages? · round 1, 27 of 28

- question: Do you accept these order states and lifecycle stages?
- scenario: The primary entity is the order up to the moment cooking starts. States: awaiting-answer, accepted, rejected, auto-rejected. Stages: create in, change in, retire n/a, dependency-lost in (an offline tablet is treated as silence).
- example: Order states before cooking: awaiting-answer, accepted, rejected, auto-rejected (no response). Moves: restaurant staff accept or reject; the orders service auto-rejects at the deadline; support may accept, cancel or reopen from the console (reopen is an action, recorded on the order). A late restaurant answer does not change an auto-rejected order. Stages: create in, change in, retire n/a, dependency-lost in (treated as silence).
- recommendation: A — follows the brief's accept/reject words and Q5; every state has one owner.
- rests-on: Staff accept or reject on the tablet and support can accept or cancel in the console [observed: brief and service catalogue]; the tablet or console can show auto-rejected without change [assumed]; how an offline tablet is reported [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept the states and stage calls as written | One meaning and one mover per state; late answer and reopen defined | Restaurant-down is treated as silence |
| **B** | Drop support reopen | Smaller | Support cannot correct a wrong auto-reject; conflicts with Q5 |
| **C** | Mark dependency-lost out | Fairer to restaurants that are down | Unreachable restaurant still leaves the customer waiting |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: B — Drop support reopen
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q7
- provisional: A. Reopened by support is an action that leaves the order awaiting-answer or accepted, recorded on the order (D1); it is not a sixth state. At the PRD gate the Product Lead checks that a reopen after the customer was told no cannot leave a wrong or double message, and that the paper says what happens to the customer's payment on auto-reject and reopen. (Product Lead, MAN-2469)

## Q28 — What deadline, success number, guardrail and kill threshold do we write? · round 1, 28 of 28

- question: What deadline, success number, guardrail and kill threshold do we write?
- scenario: A success number the design makes true by itself is useless, so success is measured on what the customer and support experience, against the Q1 baseline, which is still assumed.
- example: Success: customer contacts asking whether their order will be made fall by at least 50% (proposed, untested) per 100 dinner-time orders within 4 weeks of release, counted from the support contact log. Guardrail: restaurant acceptance share no more than 5 points below baseline; no more than 10% of auto-rejected orders answered within 10 minutes after the deadline. Kill: auto-rejections over 20% of dinner-time orders for 2 consecutive weeks; the shape then cancels orders restaurants would have made.
- recommendation: B — no baseline exists, so thresholds chosen now may be too easy or impossible.
- rests-on: Support cannot keep up at dinner time [observed: brief]; frequency of silence and contact volume [none]; a reason tag exists in support's contact log [none]; 5 minutes is a fair wait [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Use the proposed numbers as given | Ready now | Numbers untested against a baseline |
| **B** | Same measures; the support lead sets the targets from the baseline by the PRD gate; 50%, 5 points and 10% stay as placeholders; kill 20% provisional default | Numbers grounded in data | Parked thresholds; gate waits if baseline is late |
| **C** | PM gives own numbers or measures | PM judgement | Needs input now |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Use the proposed numbers as given
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q8
- provisional: B, with changes. Deadline 5 minutes, a setting, assumed. Success measure: customer contacts about whether the order will be made per 100 dinner-time orders against baseline within 4 weeks; support lead sets the target at the PRD gate, 50% placeholder 'proposed, untested'. Fallback if there is no reason tag: support tags contacts by hand for a sample period, or total dinner-time contacts per 100 orders. Guardrails from D1: restaurant acceptance share against baseline; share of auto-rejected orders answered within 10 minutes after the deadline; 5 points and 10% placeholders. Kill: auto-rejections above 20% of dinner-time orders for 2 consecutive weeks, provisional, applies if the baseline is late. If the support lead's numbers are not in by the gate the PM will not sign on placeholders alone. Success does not see orders with no support contact; the guardrail covers slow-but-open restaurants. (Product Lead, MAN-2470)

## Q29 — What makes this the time to do it, and what happens if nothing ships? · round 2, 1 of 5

- question: What makes this the time to do it, and what happens if nothing ships?
- scenario: The brief says support can't keep up at dinner time but names no date or trigger. You chose that the PM names a trigger (packet Q24 B); the Product Lead acting for the PM named the support lead's 1 to 10 Dec 2026 count, and you now confirm it or choose another.
- example: Trigger: the support lead's count for 1 to 10 Dec 2026, about 20% of dinner-time orders unanswered (about 30% after 10 minutes), at a volume support cannot phone through. No ship-by date exists. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support.
- recommendation: A — It uses only figures you declared and invents no date; B and C leave the PRD with nothing to be late against.
- rests-on: support cannot keep up at dinner time [observed: brief]; about 20% of dinner-time orders unanswered, 1 to 10 Dec 2026 [assumed: owner's declared figure, no data file in a repo]; no ship-by date exists [observed: owner, packet Q11.2]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The trigger is the support lead's 1 to 10 Dec 2026 count (about 20% of dinner-time orders unanswered, about 30% after 10 minutes); no ship-by date. | A real, checkable trigger; no invented date. | The figures are your declared ones; the data file is not in a repo. |
| **B** | No trigger; go on because dinner-time support load is already beyond capacity. | Honest, no invented date. | Nothing to be late against. |
| **C** | No trigger and harm low: queue behind other work. | Frees capacity. | Contradicts the brief. |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: B — No trigger; go on because dinner-time support load is already beyond capacity.
- answered-by: owner
- round: 2
- applies-to: 2
- from: outline Q2
- provisional: A. The PM names the support lead's 1 to 10 Dec 2026 count as the trigger; no ship-by date. (Product Lead acting for the PM, outline Q2)

## Q30 — How often does an order go unanswered, what does each cost, and how much do we trust those numbers? · round 2, 2 of 5

- question: How often does an order go unanswered, what does each cost, and how much do we trust those numbers?
- scenario: The brief gives no count, cost or source. The outline records the problem as assumed from the support lead's account and your declared figures; the data file is not in a repo. You decide whether the problem stays assumed or waits for the file (the PRD does not wait for the baseline, your Q24 answer; assumption ASM-01 is the claim).
- example: Restaurants leave some new orders unanswered, mostly at dinner time. Support finds them in the console and phones the restaurant; the customer waits without knowing. The figures (about 20% unanswered at 5 minutes, about 30% after 10 minutes, about INR 120 per contact) are the support lead's declared ones, 1 to 10 Dec 2026; the problem stays assumed until the data file is in a repo.
- recommendation: A — It takes the brief at its word, keeps your Q24 decision not to wait, and carries the gap as a visible assumption.
- rests-on: restaurants often fail to answer at dinner time [assumed: support lead's brief and your declared figure, no data file]; support phones restaurants from the console today [observed: brief]; contact volume is not measured [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Overridden by you: record the problem as assumed from the support lead's account and your declared figures; the data file is brought after release and the figures re-set from it. | Fastest and honest; matches your Q24 answer. | Success numbers rest on a declared, untested baseline. | overridden |
| **B** | Confirmed: you give the numbers now and they are recorded as observed. | A real baseline. | Delays the PRD; the data file does not exist yet. | confirmed |
| **C** | Open: park it: the support lead confirms the figures before the PRD gate. | A named owner for the figures. | Contradicts your Q24 answer that the PRD does not wait. | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Overridden by you: record the problem as assumed from the support lead's account and your declared figures; the data file is brought after release and the figures re-set from it.
- answered-by: owner
- round: 2
- applies-to: 2
- from: outline Q1
- provisional: A, with an addition: the problem is assumed, the baseline is a named open item for the support lead, job wording confirmed, support's console step-in stays in scope as Later, 'quickly' stays a word until a figure is set. (Product Lead acting for the PM, outline Q1; since extended by your declared figures)
- evidence: declared

## Q31 — When the deadline passes with no answer, what does the order become, which states and exposures follow, and what is Later? · round 2, 3 of 5

- question: When the deadline passes with no answer, what does the order become, which states and exposures follow, and what is Later?
- scenario: Cancel on silence uses today's cancelled status. Support reopen from the console would be a second repo. The order leaves the restaurant's tablet at the cancel, and the customer sees only today's lines.
- example: Three states: awaiting-answer, accepted, cancelled; silence is the cancelled status with the reason, time and any late answer kept on the order, which a late answer does not change. Exposures: the customer sees today's lines (E1); the order leaves the tablet at the cancel (E2); data kept: reason, time and late answer on the order (D1). Later: wait time, a 'didn't respond' line with a next step, refresh-failure words, support reopen from the console.
- recommendation: A — It follows the shape and the one-repo budget you set (packet Q5, Q15) and adds no repo.
- rests-on: a restaurant reject and a customer or support cancel all end as cancelled today [observed: Tech Lead MAN-2473]; the tablet clears an order on any non-placed event [observed: Tech Lead MAN-2493]; D1 holds no personal data beyond the order [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept three states (awaiting-answer, accepted, cancelled), E1, E2, D1 and the four Later items as written. | One meaning per state; no new status value; one repo. | The brief's support step-in from the console is Later; an offline tablet is treated as silent. |
| **B** | Add a distinct auto-rejected state and new words in the app. | Silence is told apart from a reject. | Three repos; breaks the budget you set. |
| **C** | Add support reopen from the console now. | Support can correct a wrong cancel. | A second repo; breaks the budget you set. |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Accept three states (awaiting-answer, accepted, cancelled), E1, E2, D1 and the four Later items as written.
- answered-by: owner
- round: 2
- applies-to: 2
- from: outline Q4
- provisional: A. All three accepted as written; the PM checks that D1 holds no personal data beyond the order, else asks the Legal Adviser. (Product Lead acting for the PM, outline Q4)

## Q32 — What success number and guardrail do we write? · round 2, 4 of 5

- question: What success number and guardrail do we write?
- scenario: The brief names no number. The outline's reading counts customer contacts asking whether their order will be made, per 100 dinner-time orders. You have decided (Q24) that the PRD does not wait for the baseline and the figures stay declared placeholders re-set after release. The Product Lead's earlier line 'the PM will not sign on placeholders alone' no longer holds and is removed.
- example: Success: customer contacts asking whether their order will be made, per 100 dinner-time orders, fall against baseline (50% proposed, untested) within 4 weeks of the switch being on, counted in support's contact log. Guardrail: restaurant acceptance share no more than 5 points below baseline; no more than 10% of silence-cancelled orders answered within 10 minutes after the deadline (weak). Contacts about a silence-cancelled order are read separately (assumption ASM-35, requirement REQ-18).
- recommendation: A — It is your Q24 answer applied to the measure; B and C need a baseline that does not exist.
- rests-on: support cannot keep up at dinner time [observed: brief]; support's contact log has a reason tag [none]; a measured baseline [none]; 5 minutes is a fair wait [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Use the measures as written, with 50%, 5 points and 10% as declared placeholders re-set from the baseline after release. | Ready now; matches your Q24 answer. | Untested thresholds; the second guardrail (late answers) reads near zero whatever restaurants do. |
| **B** | Use the numbers as given with no later change. | Fixed now. | Untested against any baseline. |
| **C** | The PM gives own numbers or measures. | PM judgement. | Needs input now. |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Use the measures as written, with 50%, 5 points and 10% as declared placeholders re-set from the baseline after release.
- answered-by: owner
- round: 2
- applies-to: 2
- from: outline Q8
- provisional: A, with changes. Deadline 5 minutes, a setting. Success counts contacts asking whether the order will be made; the 50%, 5 points and 10% are placeholders. The line that the PM will not sign on placeholders alone no longer holds. (Product Lead acting for the PM, outline Q8)

## Q33 — Is 'a bare cancelled is tolerable and customers do not need didn't respond' an accepted bet? · round 2, 5 of 5

- question: Is 'a bare cancelled is tolerable and customers do not need didn't respond' an accepted bet?
- scenario: Cancel on silence tells the customer only 'Your order was cancelled.' Whether that is enough at dinner time is not known (assumption ASM-35). You accepted this bet in the earlier packet; the Product Lead acting for the PM recorded it again in the outline.
- example: Accepted-risk, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested); then the Later customer-words item is brought in.
- recommendation: A — It is the only honest close for a bet that real use settles; B breaks your budget and C cannot fail.
- rests-on: the contact log has a reason tag for this [none]; a bare 'cancelled' is tolerable at dinner time [assumed]; the owner accepted this before (packet Q22 A) [observed: decisions.md cycle 1]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted-risk: accept the risk with a signal that can fail: more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks (placeholder), read by the support lead and reviewed by the Product Lead. | Explicit, can fail, names who reads it. | The 30% is a placeholder; needs a contact reason tag or a manual tally. | accepted-risk |
| **B** | Refuted: refuse the risk and build the words now. | No bet. | Three repos. | refuted |
| **C** | Overridden: accept without a signal. | Nothing to measure. | The bet can never be shown false. | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted-risk: accept the risk with a signal that can fail: more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks (placeholder), read by the support lead and reviewed by the Product Lead.
- answered-by: owner
- round: 2
- applies-to: 2
- from: outline Q9
- provisional: A. Accepted-risk, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch. (Product Lead acting for the PM, outline Q9)
- evidence: assumed

## Q34 — Do you accept the unowned cost of cancel on silence (Q21-A)? · round 3, 1 of 7

- question: Do you accept the cons of option A of Q21 that the PRD does not yet carry as its own line?
- scenario: Q21-A accepted that the customer is told no wait time, no reason and no next step (assumption ASM-35, assumption ASM-36), and that storage, a scheduler and an atomic claim are new work in tiffin-orders. The PRD names these in prose but no one owns them as one accepted consequence.
- example: Accepted consequences: the customer is told no wait time, reason or next step (owner Product Lead; signal assumption ASM-35); storage, scheduler and atomic claim are new work in tiffin-orders (owner Tech Lead; a miss returns to the Product Lead).
- recommendation: A — It records what you already accepted in Q21 A and gives each cost an owner, without changing scope.
- rests-on: Q21 A answered by owner [observed: decisions.md Q21]; the extra work fits one wave [assumed]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Accept as written: add one 'Accepted consequences' line with owners | Each con has a named owner and a trigger; no scope change | Adds one line to the PRD | add an Accepted consequences line to the PRD summary with owners |
| **B** | Accept the customer-words gap only; tiffin-orders work stays a Tech Lead grounding item | Smaller edit | The engineering cost has no owner at the gate | add the customer-words line only |
| **C** | Reject: bring customer words into this phase | Meets more of the brief | Second repo; contradicts Q15/Q16 and the 1-repo budget; goes back into the cycle | back into the cycle (a root) |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Accept as written: add one 'Accepted consequences' line with owners
- answered-by: owner
- round: 3
- applies-to: 2
- from: review unowned-con Q21-A
- provisional: A — Accept as written (add one Accepted consequences line with owners)

## Q35 — Does the red-team rival's bet need its own assumption? · round 3, 2 of 7

- question: The red team's rival rests on 'Customers need the restaurant didn't respond told apart from cancelled. Evidence: None.' Is that bet an assumption of this PRD?
- scenario: The rival shape is in the record but its bet is not an assumption id in the PRD, so a reader cannot see it is accepted. assumption ASM-35, assumption ASM-52 and assumption ASM-53 say the same thing in other words.
- example: ASM-xx — Same fact as assumption ASM-35, from the red team's rival: customers need 'the restaurant didn't respond' told apart from 'cancelled'. accepted-risk as assumption ASM-35.
- recommendation: A — The fact is the same as assumption ASM-35, so one signal covers it; a new bet would need a second number nobody has.
- rests-on: the rival's bet equals assumption ASM-35 [observed: report.md red team]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Tie it to ASM-35: add a same-fact row closed accepted-risk as ASM-35 | One bet, one signal, no duplicate | Another same-fact row | add a same-fact assumption row closed as assumption ASM-35 | accepted-risk |
| **B** | Add it as a new assumption with its own signal | Separate signal | Duplicates assumption ASM-35 and needs a second number nobody has | add a new assumption row with its own signal | accepted-risk |
| **C** | Leave as is: the rival is history, not a bet of this PRD | No edit | A reader cannot trace the rival to a closed bet | none | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Tie it to ASM-35: add a same-fact row closed accepted-risk as ASM-35
- answered-by: owner
- round: 3
- applies-to: 2
- from: review rival-bet-missing red-team
- provisional: A — Tie it to ASM-35 as a same-fact row
- evidence: assumed

## Q36 — Is assumption ASM-08 (refuted) moot in this shape? · round 3, 3 of 7

- question: ASM-08 (refuted) speaks of an auto-rejected status the tablet and console can show; this shape has no such status. Moot, or still true for another reason?
- scenario: assumption ASM-08 was refuted by the Tech Lead (the Tech Lead check): the tablet drops non-waiting orders and the console lists only waiting ones. This shape uses today's cancelled status and does not rely on either showing it.
- example: assumption ASM-08, assumption ASM-09, assumption ASM-10: refuted (Tech Lead, the Tech Lead check); moot in this shape, which adds no new status; the support-visibility gap is a Later item.
- recommendation: A — Nothing in the shape relies on the status being shown, and the gap is already a Later item.
- rests-on: the tablet and console list only waiting orders [observed: Tech Lead the Tech Lead check]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Moot: mark ASM-08, ASM-09, ASM-10 'moot in this shape', refuted fact kept as history | Clear; nothing relies on them | One note added | mark assumption ASM-08, 09, 10 moot in this shape, status refuted kept | refuted |
| **B** | Still true: keep refuted and add why it matters (support cannot see silence-cancelled orders) | Keeps the fact visible | It is already in the Later item; duplicate | keep refuted, add a reason note | refuted |
| **C** | Reopen: build the tablet and console view now | Meets 'support stepping in' | Second repo; contradicts Q21 | back into the cycle (a root) | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Moot: mark ASM-08, ASM-09, ASM-10 'moot in this shape', refuted fact kept as history
- answered-by: owner
- round: 3
- applies-to: 2
- from: review moot-assumption ASM-08
- provisional: A — Moot, kept as history
- evidence: observed
- checked-by: Tech Lead MAN-2476 (the tablet and console list only waiting orders)

## Q37 — Is assumption ASM-35 in its current wording moot or still carried? · round 3, 4 of 7

- question: ASM-35 (accepted-risk) speaks of 'didn't respond', which this shape dropped. Moot, or still true for another reason?
- scenario: The shape tells the customer only 'cancelled', so the question is exactly whether customers need more. The bet is not moot; it is the main bet of the shape. The lint fires only on wording.
- example: assumption ASM-35 — Customers do not need 'the restaurant didn't respond' told apart from a bare 'cancelled'. accepted-risk; shown false by more than 30% of silence-cancelled orders followed by a contact in 4 weeks (proposed, untested).
- recommendation: A — It is the bet the shape stands on and its signal can fail.
- rests-on: you accepted assumption ASM-35 in Q22 and Q33 [observed: decisions.md]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Still true: re-word to 'a bare cancelled', keep accepted-risk and the 30% signal | Keeps the live bet and its signal | 30% is a placeholder until the baseline | re-word assumption ASM-35 to say a bare cancelled; status and 30% signal unchanged | accepted-risk |
| **B** | Moot: drop it | Fewer rows | Loses the signal that brings customer words in | mark assumption ASM-35 moot and drop its signal | overridden |
| **C** | Still true, with a different signal (name it) | Fits what support can measure | You supply a number nobody has | change the signal in assumption ASM-35 to the one named | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Still true: re-word to 'a bare cancelled', keep accepted-risk and the 30% signal
- answered-by: owner
- round: 3
- applies-to: 2
- from: review moot-assumption ASM-35
- provisional: A — Still true; re-word to match the shape, keep the 30% signal
- evidence: assumed

## Q38 — Is assumption ASM-52 moot or still carried? · round 3, 5 of 7

- question: ASM-52 repeats ASM-35 in other words (the outline recorded it again). Moot, or still true?
- scenario: assumption ASM-52 is a same-fact duplicate of assumption ASM-35 and closes as assumption ASM-35.
- example: assumption ASM-52 — Same fact as assumption ASM-35. accepted-risk (as assumption ASM-35).
- recommendation: A — Same fact, same signal; the row stays traceable.
- rests-on: assumption ASM-52 is the same fact as assumption ASM-35 [observed: PRD assumptions table]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Still true as a same-fact row of ASM-35; close as ASM-35 | One signal covers both | Duplicate rows remain | re-word assumption ASM-52 as a same-fact row of assumption ASM-35 | accepted-risk |
| **B** | Moot: merge into ASM-35 and drop the row | Cleaner table | Loses the trace to the outline | merge assumption ASM-52 into assumption ASM-35 | accepted-risk |
| **C** | Give it its own signal | Separate reading | A second number nobody has | give assumption ASM-52 its own signal | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Still true as a same-fact row of ASM-35; close as ASM-35
- answered-by: owner
- round: 3
- applies-to: 2
- from: review moot-assumption ASM-52
- provisional: A — Still true, same-fact row of ASM-35
- evidence: assumed

## Q39 — Is assumption ASM-53 moot or still carried? · round 3, 6 of 7

- question: ASM-53 repeats ASM-35 in other words. Moot, or still true?
- scenario: As assumption ASM-52: a same-fact duplicate of assumption ASM-35.
- example: assumption ASM-53 — Same fact as assumption ASM-35. accepted-risk (as assumption ASM-35).
- recommendation: A — Same fact, same signal.
- rests-on: assumption ASM-53 is the same fact as assumption ASM-35 [observed: PRD assumptions table]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Still true as a same-fact row of ASM-35; close as ASM-35 | One signal covers both | Duplicate rows remain | re-word assumption ASM-53 as a same-fact row of assumption ASM-35 | accepted-risk |
| **B** | Moot: merge into ASM-35 and drop the row | Cleaner table | Loses the trace to the outline | merge assumption ASM-53 into assumption ASM-35 | accepted-risk |
| **C** | Give it its own signal | Separate reading | A second number nobody has | give assumption ASM-53 its own signal | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Still true as a same-fact row of ASM-35; close as ASM-35
- answered-by: owner
- round: 3
- applies-to: 2
- from: review moot-assumption ASM-53
- provisional: A — Still true, same-fact row of ASM-35
- evidence: assumed

## Q40 — Do the guardrails catch the harm this shape can cause? · round 3, 7 of 7

- question: Does the guardrail (acceptance share within 5 points; at most 10% late answers) catch the harm cancel on silence can cause?
- scenario: The harm: orders cancelled that a restaurant would have made, and customers cancelled while still charged. The acceptance-share guardrail can fail. The late-answer reading is weak by design: a silence-cancelled order leaves the tablet, so late answers read near zero (product decision PDC-18). Neither guardrail sees a customer charged for a cancelled order; that is covered only by the Product Lead contact and the switch-off in requirement REQ-18.
- example: Guardrails: (1) restaurant acceptance share no more than 5 points below baseline; (2) no more than 10% late answers (weak by design); (3) any report of a customer charged for a cancelled order turns the switch off (requirement REQ-18).
- recommendation: A — It keeps the budget and puts the one harm that costs a customer money on the guardrail list.
- rests-on: late answers read near zero [observed: product decision PDC-18]; a payment owner does not exist [observed: assumption ASM-30]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep as written and add charged-for-cancelled reports as a third reading with the REQ-18 switch-off rule | Names the money harm in the guardrail section; no new number | A reading with no threshold but a stop rule | add a third guardrail reading to the success section and the switch-off rule |
| **B** | Keep as written, no third reading | No edit | The harm that touches money has no guardrail line | none |
| **C** | Replace the late-answer reading (show silence-cancelled orders on the tablet for 10 minutes) | A reading that can fail | Needs the tablet: second repo | back into the cycle (a root) |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep as written and add charged-for-cancelled reports as a third reading with the REQ-18 switch-off rule
- answered-by: owner
- round: 3
- applies-to: 2
- from: review guardrail-fit success
- provisional: A — Keep, with charged-for-cancelled reports as third reading
