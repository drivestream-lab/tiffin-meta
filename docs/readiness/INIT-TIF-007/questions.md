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

# Questions — INIT-TIF-007

## Q1 — Does rejecting an order already refund or release the customer's payment? (assumption ASM-15) · round 1, 1 of 3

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
- answer: B — refuted. Rejecting an order in tiffin-orders does not refund or release any payment; the code has no payment concept (POST /orders/{id}/cancel, tiffin-orders/app/routes.py:52-55, makes no payment call, the order has no payment field). Restaurant rejection, customer cancel and support cancel all end as cancelled, so there is no separate rejected status. Payments may be handled outside these repos; the code cannot say.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: tech-lead — tiffin-orders/app/routes.py:52-55, tiffin-orders/app/events.py, grep for refund/payment/stripe/charge across tiffin-* repos (MAN-2473)

## Q2 — Payment on an auto-rejected order, now that rejection does not refund? · round 1, 2 of 3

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
- answer: B — Later, ship dark. The PRD stays in the brief's scope. An auto-rejection and a reopen add no payment action; rejecting an order does not refund today (Tech Lead, MAN-2473); where the customer's money is handled is a dependency owned by the Product Lead and the PRD names the payment owner and the question for them; MSG-04 says nothing about money; the silence outcome (REQ-07 setting) stays off in production until the payment owner confirms how payment is released. REQ-15 is reworded so an auto-rejection follows the restaurant-rejection path, which makes no payment call, and never implies money back. The success number is stated as not counting until the switch is on, and the PRD says who turns it on and on what evidence. (Product Lead, MAN-2474)
- answered-by: acting
- round: 1
- applies-to: 1
- replaces: ASM-15

## Q3 — Is silence at dinner time real? (assumption ASM-01) · round 1, 3 of 4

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
- answer: C — ASM-01 stays open. The support lead brings the baseline (share of dinner-time orders unanswered in N minutes, support calls per night, minutes per call) before the PRD gate; ASM-19 waits on the same figures; success number, guardrails and kill threshold stay provisional and the PRD is not signed on the placeholders. (Product Lead, MAN-2475)
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q4 — Are 3 repos enough for the auto-timeout shape? (assumption ASM-05) · round 1, 4 of 4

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
- answer: A — confirmed, with one condition. The three repos are enough for the status value (tiffin-common status type), the timer (tiffin-orders) and the customer view (tiffin-customer-app needs the new key, it renders blank on an unknown status). The restaurant tablet ignores the status value and the console never reads cancelled, so neither needs a change for the status. Condition: support accepting an auto-rejected order cannot work as built. The orders accept only allows placed (a change inside tiffin-orders), and the console list is filtered to placed, so support would never see the order; showing it needs a tiffin-console change, a fourth repo.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: assumed
- checked-by: tech-lead — tiffin-common status type, tiffin-restaurants subscriber and routes, tiffin-console orders list, tiffin-customer-app order page, tiffin-orders routes (MAN-2476)

## Q5 — Can support see and reopen an auto-rejected order? (open question OPQ-01) · round 1, 5 of 5

- question: Does this phase let support see and reopen an auto-rejected order from the console, or is that later, cut, or brought in at the cost of a fourth repo?
- scenario: The Tech Lead found that the orders service accept only allows placed orders and the console list is filtered to placed, so support would never see an auto-rejected order. Showing it is a tiffin-console change, a fourth repo. Candidate 1 assumes support sees and reopens these orders (journey JRN-04, requirements REQ-11 to REQ-14).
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
- answer: A — Later. Support seeing and reopening an auto-rejected order is out of this phase: 3 repos, 1 wave. CAP-05 and REQ-11 to REQ-14 move to the Later list, with the trigger that the baseline shows how many auto-rejected orders the restaurant then answers late. JRN-04, exposure E3 and ASM-08 are dropped from this phase or restated as the phone workaround; the PRD does not claim support steps in from the console and says plainly that the brief's console step-in is deferred. REQ-04 stays. "Restaurants answer late often enough to need a reopen" is listed as an open assumption, not built on. (Product Lead, MAN-2477)
- answered-by: acting
- round: 1
- applies-to: 1

## Q6 — The other open assumptions of candidate 1 · round 1, 6 of 6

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
- blocks: false
- kind: assumption
- answer: A — accept all the recommended closes. Confirmed: ASM-06 (with the Tech Lead's condition) and ASM-04. Refuted: ASM-08, ASM-09, ASM-10, ASM-16, ASM-28. Carried to grounding (Tech Lead): ASM-07, ASM-13, ASM-14, ASM-29. Open for the support lead with the baseline before the PRD gate: ASM-02, ASM-03, ASM-17 to ASM-24. Open for the Legal Adviser, the PM brings the answer before the gate: ASM-11, ASM-12, ASM-25, ASM-26, ASM-27. (Product Lead, MAN-2478)
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- checked-by: tech-lead — tiffin-restaurants subscriber and routes, tiffin-console orders list, tiffin-orders routes (MAN-2473, MAN-2476)
