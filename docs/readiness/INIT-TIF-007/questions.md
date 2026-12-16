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
