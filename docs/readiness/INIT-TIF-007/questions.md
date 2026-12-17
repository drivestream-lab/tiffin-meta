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

## Q7 — The customer's own cancel · round 2, 1 of 4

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
- answer: A — a customer who cancels their own waiting order sees MSG-03, the same as for any cancel; REQ-17 and JRN-06 step 3 cite MSG-03 instead of "as they do today". The Tech Lead reads today's cancel screen and flags it if the words differ. (Product Lead, MAN-2481)
- answered-by: acting
- round: 2
- applies-to: 1

## Q8 — A guardrail that restaurants cannot move · round 2, 2 of 4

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
- answer: A — drop the late-answer guardrail; keep the acceptance-share guardrail and the 20% kill threshold; REQ-04 still records a late answer as data, not a measure; the support-reopen item in Later names ASM-17 (the support contact tag) as unconfirmed and says the reopen trigger has no signal if the tag cannot exist; B (showing auto-rejected orders on the tablet for 10 minutes) is named as the later-phase fix. (Product Lead, MAN-2482)
- answered-by: acting
- round: 2
- applies-to: 1

## Q9 — Orders already carrying a deadline when the switch or setting changes · round 2, 3 of 4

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
- answer: A — off means off: with the silence outcome off no order is auto-rejected, including orders that already carry a deadline; they stay awaiting-answer. A changed deadline value applies only to orders that get a deadline after the change and does not override the off switch. A customer already shown MSG-01 with a time keeps that text and may wait past it. (Product Lead, MAN-2483)
- answered-by: acting
- round: 2
- applies-to: 1

## Q10 — Closes for three new assumptions · round 2, 4 of 4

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
- blocks: false
- kind: assumption
- answer: B — ASM-30 open: the payment owner is outside the tiffin repos and unnamed; the Product Lead names them (Chief of Staff asked) and brings their answer to the decision packet; the silence outcome stays off (REQ-18) until then. ASM-31 open for the support lead, who brings the baseline of support contacts about auto-rejected orders before the PRD gate. ASM-32 checked now by the Tech Lead (customer app and orders service), confirmed or refuted before the round ends; if false REQ-17 is dropped. (Product Lead, MAN-2484)
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: assumed

## Q11 — Can a customer cancel while waiting? · round 2, 5 of 5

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
- blocks: false
- kind: assumption
- answer: B — refuted. A customer cannot cancel a waiting order from the customer app today: the order page shows one line of text and polls every 10 seconds, with no button or handler, and lib/orders.ts has only getOrder. Today's words: a placed order shows "We've sent your order to the restaurant." and a cancelled order shows "Your order was cancelled." (no follow-up, not MSG-03). The orders service cancel route moves PLACED or ACCEPTED to CANCELLED; which other repo calls it was not read. REQ-17 and JRN-06 have nothing to guard and are dropped, or rewritten as new work that adds a Cancel button (a scope decision). (Tech Lead, MAN-2485)
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: none
- asked-to: tech-lead
- checked-by: tech-lead — tiffin-customer-app/app/orders/[id]/page.tsx:6-23, tiffin-customer-app/lib/orders.ts, tiffin-orders/app/routes.py:52-55 (MAN-2485)

## Q12 — Is one repo (tiffin-orders) enough for cancel on silence? (assumption ASM-05) · round 4, 1 of 10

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
- answer: A — confirmed, with conditions. tiffin-orders alone can start the deadline in place(), cancel at it through the _move path, and keep reason, time and late answer on the order; tiffin-common, tiffin-restaurants, the customer app and the console need no change. The cost is higher than candidate 2 states: the store is an in-memory dict, there is no scheduler and no settings reading, so durable storage, a scheduler and an atomic claim are new work inside tiffin-orders; the deadline job may cancel only a placed order; the late answer is recorded in the existing 409 branch; REQ-07 must say what "without a rebuild" means. ASM-33 stays open.
- answered-by: acting
- round: 4
- applies-to: 2
- actor: claude-code
- actor-type: agent
- asked-to: tech-lead
- evidence: none
- checked-by: tech-lead — tiffin-orders app/routes.py:34-52, 38-39, 73-76, app/store.py:1; tiffin-common tiffin_common/status.py; tiffin-restaurants app/routes.py, subscriber.py; events.py:20-21 (MAN-2493)

## Q13 — Does the customer app's existing accepted line tell the customer the restaurant will make it? (assumption ASM-33) · round 4, 2 of 10

- question: Does the customer app already show a line for an accepted order that tells the customer the restaurant will make it?
- scenario: Candidate 2 changes no customer app words, and MSG-02 (the accepted line) has no words in the PRD because the Tech Lead read only the placed and cancelled lines (MAN-2485). If the app has no line for accepted, it needs a change: a second repo, outside the 1-repo budget. Assumption ASM-33 has evidence none and is checkable in tiffin-customer-app.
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
- answer: A — confirmed. The order page shows "The restaurant is making your food." for an accepted order (WORDS map, tiffin-customer-app/app/orders/[id]/page.tsx:7); MSG-02 uses those words with no app change. For grounding: tiffin-orders returning exactly "accepted" is not checked (the page shows blank for an unknown status); the line would also show for any new accept path; the app has no "rejected" line, so a reject reads correctly only because it maps to cancelled.
- answered-by: acting
- round: 4
- applies-to: 2
- asked-to: tech-lead
- evidence: none
- checked-by: product-lead — tiffin-customer-app/app/orders/[id]/page.tsx:7 (MAN-2494)

## Q14 — Do the other readers of order events handle a timer cancel? (assumption ASM-34) · round 4, 3 of 10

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
- answer: A — confirmed. tiffin-couriers returns immediately unless the event is order.ready (app/subscriber.py:4-9), so a cancel of a placed order is dropped; offers are made only on order.ready, so none exists to clean up; tiffin-restaurants clears the order on any non-placed event (MAN-2493). Only the two catalogue readers were checked, in the local checkout. A cancel after order.ready leaves a stale offer, which is after cooking and out of scope.
- answered-by: acting
- round: 4
- applies-to: 2
- asked-to: tech-lead
- evidence: none
- checked-by: product-lead — tiffin-couriers app/subscriber.py:4-9 (HEAD fc603d8, local checkout); tech-lead — tiffin-restaurants subscriber (MAN-2493); answered in MAN-2495

## Q15 — Which shape does the phase take when silence happens? · round 4, 4 of 10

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
- answer: A — cancel on silence. tiffin-orders alone cancels an order whose 5-minute deadline passes with no answer, using today's cancelled status and keeping the silence reason, the time and any late answer on the order; no new status value and no customer app change. The customer is told only what today's app tells them; that gap is accepted because every order still gets an answer. Reversible: candidate 1's app change can be added later. Still assumed: customers do not need "didn't respond" apart from "cancelled", and a bare "cancelled" at dinner time is tolerable (ASM-35). For the paper: the silence reason must be queryable; state what would make us revisit (repeat contacts after silence cancels, repeat orders); check the cancelled line promises no refund.
- answered-by: acting
- round: 4
- applies-to: 2

## Q16 — How many repos and waves does this phase get? · round 4, 5 of 10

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
- answer: A — 1 repo (tiffin-orders), 1 wave. The durable storage, scheduler and atomic claim sit inside tiffin-orders; if they do not fit one wave, it returns to the Product Lead as a scope change, not a quiet stretch of the budget. Grounding must name that cost and find how many instances run.
- answered-by: acting
- round: 4
- applies-to: 2

## Q17 — What do the waiting, accepted and cancelled lines say, and what can the customer do next? · round 4, 6 of 10

- question: What does the customer see while waiting, when accepted and when cancelled, given the app is not changed?
- scenario: Candidate 2 changes no app words. The customer sees today's lines: waiting "We've sent your order to the restaurant.", accepted "The restaurant is making your food." (Q13), cancelled "Your order was cancelled.". The cancelled line is the same whoever or whatever cancelled, names no reason, no next step and nothing about money. The readiness bar wants every wait and cancel to say what happened and what to do next; fixing that needs an app change, a second repo outside the budget chosen in Q16.
- example: "Messages MSG-01, MSG-02 and MSG-03 are the app's existing lines, unchanged. The cancelled line offers no next step; telling the customer how long to wait, that the restaurant didn't respond and what to do next is Later, revisited on the signal in assumption ASM-35."
- recommendation: C — It keeps the 1-repo budget and names the gap with its signal, which A lacks; B is candidate 1 and contradicts Q15.
- rests-on: the three lines read as stated [observed: Tech Lead MAN-2485, Q13]; a bare "cancelled" is tolerable at dinner time [assumed]; the customer can order again [observed: no cancel and no reopen in this phase, ASM-32]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Today's three lines unchanged; no next step | No app change; no new words | The gap is accepted without a signal to revisit |
| **B** | New words in the app (wait time; "the restaurant didn't respond, you can order again") | Customer told what happened and what to do | A second repo and a Legal check on new words; contradicts Q15 |
| **C** | Today's lines now; wait-time and next-step words are a named later item with a stated signal to revisit | 1 repo; the gap is named with when to reverse it | Same gap as A until the later phase ships |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: C — the customer keeps today's three lines (waiting "We've sent your order to the restaurant.", accepted "The restaurant is making your food.", cancelled "Your order was cancelled."); wait-time and next-step words are a named later item with a stated signal. Recorded as an accepted exception to the next-step bar for the cancelled and waiting lines, pointing to this decision. The PM must make the reversal signal in ASM-35 measurable (metric, where read, threshold, review date), list "a bare cancelled is tolerable at dinner time" as an assumption that can fail, and get the Legal Adviser's check of the cancelled line on a silence cancel (ASM-25); the line must not promise or imply a refund.
- answered-by: acting
- round: 4
- applies-to: 2

## Q18 — Which consequences of cancel on silence do you accept: states, exposure, Later items? · round 4, 7 of 10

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
- answer: A — all three accepted as written: three states (awaiting-answer, accepted, cancelled; silence is the cancelled status with reason, time and late answer on the order); the customer sees today's lines and is told nothing new; four Later items (wait time, "didn't respond" with a next step, refresh-failure words, support reopen from the console) with their triggers (ASM-35, ASM-17, ASM-31). The brief's "support stepping in from the console" is deferred, not met; customers are told no more than today; the support-reopen trigger has no signal if the contact log has no reason tag.
- answered-by: acting
- round: 4
- applies-to: 2

## Q19 — Is "customers need 'didn't respond' told apart from 'cancelled'" an accepted bet? (assumption ASM-35) · round 4, 8 of 10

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
- answer: A — accepted-risk. Assumption ASM-35 is accepted, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead; then the Later customer-words item is brought in. The 30% is a placeholder until support's baseline arrives and is re-set against it at the 4-week review; the signal needs a contact reason tag or a manual tally, put on the switch-on checklist; the abandonment rate on silence-cancelled orders is a second reading with no threshold yet.
- answered-by: acting
- round: 4
- applies-to: 2
- evidence: assumed
- shown_false_by: more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks after the switch

## Q20 — Two new assumptions in candidate 2: ASM-36 and ASM-37 · round 5, 1 of 2

- question: How should assumption ASM-36 and assumption ASM-37 be closed? ASM-36 is a bet only real use settles: a silence-cancelled customer sees today's cancelled line with no reason and no next step. ASM-37 is a code fact nobody has read yet; if false, the customer sees a blank line on accept and the fix is in the customer app (a second repo).
- scenario: Candidate 2 added both after round 4, so no earlier question covered them. ASM-36 is a behaviour bet only real use settles: the customer sees the app's existing cancelled line with no reason and no next step (the exception recorded in product decision PDC-27). It shares its failure signal with assumption ASM-35 (accepted in Q19). ASM-37 is a code fact: the app maps the status "accepted" to "The restaurant is making your food." and shows a blank for a status it does not know; nobody has read what tiffin-orders returns for an accepted order. A live PRD carries no open assumption at the gate.
- example: "ASM-36 accepted-risk, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read as ASM-35. ASM-37 carried to grounding (Tech Lead): if false, the customer sees a blank line on accept and a customer app fix, a second repo, returns to the Product Lead."
- recommendation: A — ASM-36 is a bet only real use settles and already has a signal that can fail, the same one accepted for ASM-35; ASM-37 is a code fact grounding checks in the repo anyway, and the PRD records what changes if it is false.
- rests-on: the app maps "accepted" to its accepted line and shows a blank for an unknown status [observed: tiffin-customer-app/app/orders/[id]/page.tsx, MAN-2485]; tiffin-orders returns exactly "accepted" [assumed]; a bare cancelled line is tolerable [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | ASM-36 accepted-risk, confirm-by the Product Lead at release, shown false by the same signal as ASM-35 (more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks after the switch, proposed, untested; read from support's contact log by the support lead at the 4-week review). ASM-37 carried to grounding for the Tech Lead; if false, a blank line shows on accept and the fix is in the customer app, a second repo, which returns to the Product Lead. | The bet is explicit and can fail; the code fact is checked by the lane that reads the repo; no extra round trip. | ASM-37 stays unchecked until grounding; the 30% is a placeholder until the baseline arrives. | accepted-risk |
| **B** | As A for ASM-36, but the Tech Lead reads tiffin-orders now and confirms or refutes ASM-37 before the round ends. | The accepted line is known to work before the PRD is promoted. | One more round trip; grounding reads it anyway. | accepted-risk |
| **C** | ASM-36 refuted now: bring candidate 1's customer words into this phase. | Safest for the customer. | Contradicts the shape and budget chosen in Q15 and Q16 (one repo, one wave). | refuted |

- raiser: product-manager
- blocks: false
- kind: prd-escalation
- answer: A
- answered-by: owner
- round: 5
- applies-to: 2
- evidence: assumed
- shown_false_by: more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks after the switch

## Q21 — Which candidate do you promote? · round 5, 2 of 2

- question: Which candidate do you promote to the live PRD?
- scenario: Both candidates score handover yes in round 5 (0 material FAILs, 0 Critical, clean lint), so readiness cannot pick; the promote decision is the owner's. Both ship dark until the payment owner confirms how payment is released (requirement REQ-18, assumption ASM-30).
- example: "Candidate 2 is promoted: cancel on silence in tiffin-orders alone, today's cancelled status and today's customer lines, switched on only after the payment owner confirms how payment is released."
- recommendation: A — It fits 1 repo and 1 wave, adds no shared status value or new customer words, and is reversible if more than 30% of silence-cancelled orders are followed by a customer contact in 4 weeks. It gives up telling the customer a wait time or a reason, an accepted exception in product decision PDC-27.
- rests-on: candidate 2 is handover yes [observed: readiness round 5 eval]; tiffin-orders can hold the deadline, scheduler and claim in one wave [assumed]; customers tolerate the bare cancelled line [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Candidate 2: tiffin-orders alone cancels an order whose 5-minute deadline passes with no answer, using today's cancelled status and today's three app lines. | 1 repo and 1 wave; no new shared status value; no new customer words; reversible. | The customer is told no wait time, no reason and no next step; the contact-rate bet (assumptions ASM-35 and ASM-36) is accepted risk; storage, a scheduler and an atomic claim are new work in tiffin-orders; one V5 should-fix. |
| **B** | Candidate 1: auto-timeout with a new auto-rejected status and new customer words. | The customer is told how long to wait, that the restaurant didn't respond, and what to do next; no should-fix. | 3 repos; a new shared status value other readers must tolerate (assumption ASM-29); new words need the Legal Adviser (assumption ASM-25). |
| **C** | Neither: revise. | Another write-prd round. | Readiness is at its round cap, so the escalation question comes first. |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: A
- answered-by: owner
- round: 5
- applies-to: 1,2

## Q22 — Readiness is at its cap: accept, extend, go upstream or stop? · round 8, 1 of 1

- question: Round 8 is at the cap. What do you choose?
- scenario: Candidate 2 (cancel on silence, 1 repo, 1 wave) passes every row except row R15 (success measured). Its success-measure section counts "customer contacts about the outcome of a dinner-time order", two kinds: asking whether the order will be made, and about a silence-cancelled order whatever the question. The owner's outline answer (outline Q8 A) counts only contacts asking whether their order will be made. Candidate 1 is stale after the reshape (3 repos against the outline's 1) and is not a choice.
- example: "The owner accepts row R15: the success measure counts contacts about the outcome of a dinner-time order, including contacts about a silence-cancelled order, a wider count than the outline's words."
- recommendation: B — The failing rows are falling (round 6 none, round 7 a reshape, round 8 one row, lint clean) and the fix is one decision about a counted thing, not a new shape.
- rests-on: candidate 2 passes prd_lint [observed: prd_lint.py on docs/prd/INIT-TIF-007/2.md]; the outline counts only contacts asking whether the order will be made [observed: docs/outline/INIT-TIF-007.md success-measure]; the wider count is the better measure [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | accept R15 as an accepted risk and promote candidate 2 | Fastest; keeps the wider, better count | The success number no longer matches the outline's words |
| **B** | extend once (recommended) | Every row passes on the record | One more round and about 4 more questions |
| **C** | upstream: reshape the outline again | The outline words could change | The finding is not an outline fault; a full cycle |
| **D** | stop the item | No more work | The 1 repo, 1 wave phase does not ship |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B
- answered-by: owner
- round: 8
- applies-to: 2

## Q23 — Accept that the silence switch has no payment gate? (assumption ASM-38) · round 8, 2 of 3

- question: Which do you choose for the silence switch's missing payment gate?
- scenario: The owner's outline answer (outline Q5 C, product decision PDC-30) ships the silence cancel with no payment gate. Rejecting an order does not refund today (Tech Lead, MAN-2473; assumption ASM-15 refuted) and no tiffin repo has payment code, so where a charged customer's money goes is unknown (assumption ASM-30, evidence none). Requirement REQ-15 keeps every customer line free of money words; requirement REQ-18 has the Product Lead's go turn the switch on. Support will see contacts such as "will I be charged" (the success measure counts them).
- example: "The silence switch has no payment gate. A customer may be cancelled while still charged. Until a payment owner is named, the support lead sends every contact from a customer charged for a silence-cancelled order to the Product Lead. No customer text mentions money."
- recommendation: B — It keeps the owner's choice and ends "nobody is accountable"; A leaves the harm with nobody and C overrules the owner.
- rests-on: rejection makes no payment call [observed: Tech Lead MAN-2473]; where the customer's money is handled and who owns it [none]; the owner chose no payment gate [observed: outline Q5 C]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | accept as written, no named contact | Matches the outline answer; 1 repo, 1 wave | A charged, cancelled customer has nobody to answer for it | overridden |
| **B** | accept and name the Product Lead as the contact for 'charged for a cancelled order' reports (recommended) | Keeps the owner's answer; the risk gets one named person; no new repo | The Product Lead carries a money question they cannot fix in code | overridden |
| **C** | do not accept: keep the switch off until a payment owner is named | No customer is cancelled while charged with nobody accountable | Reverses outline Q5 C; the phase may never ship | refuted |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B
- answered-by: owner
- round: 8
- applies-to: 2
- evidence: none

## Q24 — The baseline and the declared figures (assumptions ASM-19, ASM-43 to ASM-45, ASM-48, ASM-49, ASM-50 and ASM-51) · round 8, 3 of 3

- question: How are the baseline and the declared figures closed?
- scenario: Assumption ASM-19 (and its same-fact repeats assumptions ASM-20 to assumption ASM-24, assumption ASM-48, ASM-49, ASM-50 and ASM-51) says the baseline is not measured: how often orders go unanswered at 5 minutes, how many customers are affected, what each contact costs, the contact volume. Assumptions ASM-43, ASM-44 and ASM-45 are the figures about 30% unanswered after 10 minutes and about 20% of dinner-time orders unanswered, 1 to 10 Dec 2026, the owner's declared figures from the support lead with no data file. The kill line, the 50% success target, the 5-point acceptance guardrail and the 10% late-answer guardrail are placeholders until the baseline arrives. These are facts the support lead can check, so accepted-risk is not offered.
- example: "The support lead brings the baseline and the data file for the 1 to 10 Dec 2026 count before the PRD gate; until then the figures stay declared and every threshold is a placeholder."
- recommendation: A — B and C need a file or figures only the owner or the support lead hold; A states the dependency and keeps the gate honest.
- rests-on: no baseline or data file is in a repo [observed: docs/outline/INIT-TIF-007.md problem]; the figures are the owner's declared figures [observed: outline Q2]; the figures are real [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | open: the support lead brings the baseline and data file before the PRD gate (recommended) | Thresholds get set from data; the PRD does not sign on placeholders | The gate waits if the baseline is late | open |
| **B** | confirmed from a named data file | Closes assumptions ASM-43 to ASM-45 now | Needs the file named and read; the 5-minute baseline is still to bring | confirmed |
| **C** | refuted: the figures are wrong | Replaces a guess with a fact | Re-sets the trigger and every threshold | refuted |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: Let us not hang up figures the point here is we should explore the figure and if any tweaks are needed we will do it later, so learn, fix and learn that should be the way forward.
- answered-by: owner
- round: 8
- applies-to: 2
- evidence: none

## Q25 — Four low-stakes assumptions: ASM-46, ASM-47, ASM-57, ASM-58 · round 8, 4 of 4

- question: Accept the four low-stakes assumptions together at their defaults?
- scenario: The four assumptions below are open and none kills the shape. Each has a default the PRD already uses. Assumption ASM-46: the abandonment rate on silence-cancelled orders is a second reading with no threshold; default, it stays a reading and the contact signal of assumption ASM-35 is the one that can fail. Assumption ASM-47: the Legal Adviser's wording on money does not exist yet; default, no customer text mentions money until it does (requirement REQ-15). Assumptions ASM-57 and ASM-58: the support contact log has a reason tag for "will my order be made" (the same fact as assumption ASM-17); default, support tallies contacts by hand or counts total dinner-time contacts per 100 orders, and the tag or tally is on the switch-on checklist (requirement REQ-18).
- example: "The four low-stakes assumptions stay open at their defaults: the abandonment rate is a reading with no threshold; no customer text mentions money until the Legal Adviser writes the wording; support tallies contacts by hand if there is no reason tag."
- recommendation: A — Each default is cheap to reverse and already in the PRD; B spends the owner's time on facts that change nothing before release.
- rests-on: the PRD already states each default [observed: docs/prd/INIT-TIF-007/2.md assumptions]; support has no reason tag today [none]; the Legal Adviser's wording does not exist [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | accept all four at their defaults (recommended) | One answer; nothing is invented | The Legal wording and the reason tag stay unchecked until release | open |
| **B** | go through them one by one | Each close is a deliberate choice | Four more questions for facts that are cheap to change later | open |

- raiser: product-manager
- blocks: false
- kind: prd-escalation
- answer: A
- answered-by: owner
- round: 8
- applies-to: 2
- evidence: none
