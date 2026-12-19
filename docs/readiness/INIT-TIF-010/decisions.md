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

# Decisions — INIT-TIF-010

- status: resolved
- cycle: 1
- checked-at: 2026-12-19T03:30:48Z

## Q1 — Sixteen decisions in one packet: keep both waves? · round 1, 1 of 17

- question: The packet has 16 owner decisions, over the cap of 5. Twelve are open facts owned by two outside roles (Release & Ops Lead: 6, Legal Adviser: 5) plus one for the Product Manager; four are PRD review questions. Do you take them all now with both waves kept, or cut the PRD to wave 1 and move wave 2 into a later initiative?
- scenario: Wave 1 (the durable store and what the customer sees) needs the hosting answer (assumption ASM-25), the release timing (assumption ASM-28), and Legal's answers on stored orders and wording (assumption ASM-34, assumption ASM-20). Wave 2 (the deadline) needs N (assumption ASM-11, assumption ASM-14), the paid-order case (assumption ASM-21) and the outage facts (assumption ASM-27). A live PRD cannot carry any open assumption, so wave 2's facts must close now or leave with wave 2.
- example: Scope: this PRD keeps both waves; its open facts are closed one at a time in this packet.
- recommendation: A — The 12 facts are single answers from two roles, not 12 separate problems; cutting wave 2 would reopen a shape you promoted a few minutes ago for a gain of fewer cards.
- rests-on: the facts are owned by Release & Ops and Legal [observed: docs/prd/INIT-TIF-010.md assumptions]; wave 2 is gated on the wave 1 baseline [observed: docs/prd/INIT-TIF-010.md summary]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep both waves: take all 16, one at a time | Nothing is deferred; the PRD stays whole | The most cards; the gate waits for two outside answers | None: the PRD keeps both waves |
| **B** | Cut to wave 1; wave 2 and its facts move to a later initiative | Fewer facts to close now (about 5) | Back into the outline: the shape and budget change; a restarted cycle | back into the cycle |
| **C** | Stop here and decide later | No rush | Nothing moves | None: the packet stays open |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Keep both waves: take all 16, one at a time
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)

## Q2 — Q18 candidate 2: accept its costs knowingly · round 1, 2 of 17

- question: You promoted candidate 2 at Q18 (a durable order store, then an answer deadline; 3 repos, 2 waves). The sweep finds no cost of that choice carried as a callout. Do you accept the choice with its costs on record?
- scenario: The PRD lists no con for candidate 2. The costs the papers do show: about 9.5 M over 2 waves (a wave is about 6 M, a stated guess); wave 2 waits on the wave 1 baseline; in wave 2 a silent restaurant loses the order.
- example: Callout: choosing candidate 2 accepts about 9.5 M over 2 waves, a wave 2 that waits on the wave 1 baseline, and a lost order for a silent restaurant.
- recommendation: A — The costs are already written in the PRD; a callout makes the acceptance explicit without reopening a choice you made with the readiness report in front of you.
- rests-on: the PRD states the budget, the phasing and the exposure [observed: docs/prd/INIT-TIF-010.md summary]; no other cost of candidate 2 is recorded [observed: docs/readiness/INIT-TIF-010/questions.md Q18]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Accept: add one callout naming those three costs | Records the acceptance; no new work | Adds no new information | Adds one callout (source promote, ref Q18 A): budget about 9.5 M over 2 waves, wave 2 gated on the baseline, a silent restaurant loses the order |
| **B** | Add a cost in your own words; it goes into the callout | Captures a cost the papers miss | You must state it now | Adds one callout (source promote, ref Q18 A) with your words |
| **C** | Send back: reconsider the candidate | Keeps the choice open | Goes back into the cycle; delays the gate | back into the cycle |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — Accept: add one callout naming those three costs
- answered-by: owner
- round: 1
- applies-to: 1
- from: review unowned-con Q18-A
- provisional: none (raised by the review sweep)

## Q3 — The red team's rival bet is not in the PRD · round 1, 3 of 17

- question: The red team's cheaper rival (wave 1 only; after N minutes the app offers the customer to cancel and reorder, nothing is cancelled for them) rests on the bet that customers return to the app and act on the offer, with no evidence. Should that bet be recorded in the PRD?
- scenario: You chose candidate 2, which cancels for the customer. The rival is 1 wave instead of 2. The PRD does not hold the rival's bet, so nobody would test it once wave 1 shows how long customers wait.
- example: ASM-36: customers who are offered to cancel and reorder after N minutes return to the app and act on it. Evidence: assumed. Not relied on by this shape.
- recommendation: A — It costs one row and keeps a cheaper path testable after wave 1; the bet is one only real use settles.
- rests-on: the rival is 1 wave, 3 repos [observed: docs/readiness/INIT-TIF-010/report.md red_team]; customers return and act on the offer [assumed]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Accepted risk: record it as a new assumption (ASM-36), confirmed by the Product Manager at release | Keeps the cheaper alternative testable | One more row to track | Adds ASM-36 (evidence assumed, status accepted-risk, confirm by Product Manager at release) and a callout | accepted-risk |
| **B** | Overridden: do not record it; candidate 2 does not rest on it (say why) | No new assumption | The rival's premise is forgotten | Adds a review comment only, with your reason | overridden |
| **C** | Open: you want to think about it; the gate waits | Keeps the rival alive for now | The gate stays closed | Leaves the entry open | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted risk: record it as a new assumption (ASM-36), confirmed by the Product Manager at release
- answered-by: owner
- round: 1
- applies-to: 1
- from: review rival-bet-missing red-team
- provisional: none (raised by the review sweep)
- evidence: assumed

## Q4 — Does the guardrail catch the harm of this shape? · round 1, 4 of 17

- question: The guardrail has three parts: the accepted share must not fall more than 5 points below the wave 1 baseline; the no_answer share stays under 15%; the 11-minute promise holds. Does it catch the harm this shape can cause, or do you add a part?
- scenario: This shape's worst harm is cancelling an order a customer wanted because a restaurant was slow, or cancelling a paid order with money not handled (requirement REQ-34, the paid-order case, still open with the Legal Adviser). The accepted share and the no_answer share catch the first. Nothing in the guardrail catches a paid order cancelled with no refund, because refunds are out of scope.
- example: Guardrail (d): the number of paid orders cancelled with reason no_answer is reported each week during the first 2 weeks after wave 2.
- recommendation: A — Paid orders and refunds are out of scope in the brief, and the Legal Adviser's answers decide the paid-order case; a new measure we cannot yet compute would only be a promise.
- rests-on: refunds and payments are out of scope [observed: the intake brief]; the orders service knows which orders were paid [none]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep the three parts; the paid-order case stays with the Legal Adviser's answers (ASM-21, ASM-30) | No new measure; money is out of scope | A paid order cancelled with no refund is not measured | None: the guardrail stays as written |
| **B** | Add a fourth part: paid orders cancelled as no_answer reported every week | Makes the money harm visible | Needs the orders service to know which orders were paid, which is not yet confirmed | Adds a guardrail part (d) and a reporting line to REQ-09 |
| **C** | Send back: rethink the guardrail | Reopens the success measure | Goes back into the cycle; delays the gate | back into the cycle |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep the three parts; the paid-order case stays with the Legal Adviser's answers (ASM-21, ASM-30)
- answered-by: owner
- round: 1
- applies-to: 1
- from: review guardrail-fit success
- provisional: none (raised by the review sweep)

## Q5 — Fold for Q17 asks for OPQ-02 to exist and to be closed · round 1, 5 of 17

- question: The check says the Q17 fold is not applied because open question OPQ-02 is not defined. The fold lists OPQ-02 both as a target that must exist and as a question that must be closed, which a PRD cannot satisfy. Do you keep OPQ-02 closed and removed (the check is wrong here), or restore it?
- scenario: At Q17 you decided no call count is added in this phase and OPQ-02 (count calls to support) closes (decision PDC-26). The PRD has no open questions. The check treats any row in open questions as still open, so a closed row cannot be kept.
- example: Callout: readiness fold Q17 lists OPQ-02 as a target and as a question to close; PDC-26 closes it and the row is removed.
- recommendation: A — Your Q17 answer is the decision; a check that cannot be satisfied does not change it, and the conflict is recorded where the next reader will see it.
- rests-on: the fold lists OPQ-02 under targets and closes [observed: docs/readiness/INIT-TIF-010/report.md folds]; the check counts every open-question row as open [observed: prayog-skills/scripts/prd_lint.py folds_applied]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep OPQ-02 removed; record in a callout that the check conflicts with the fold and PDC-26 carries the closing | Matches your Q17 answer; no false open question | The gate keeps saying fold-unapplied; it is the check, not the paper, that is wrong | Adds one callout (source review, ref fold-unapplied) naming PDC-26 as the closing; no other edit |
| **B** | Restore OPQ-02 as an open question | Satisfies the target-defined test | Contradicts your Q17 answer; a live PRD would carry an open question that is closed | Adds OPQ-02 back to open questions and removes the Q17 closing sentence |
| **C** | Send back: ask the Platform Engineer to fix the check first | Fixes the cause | Delays the gate | back into the cycle |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep OPQ-02 removed; record in a callout that the check conflicts with the fold and PDC-26 carries the closing
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane fold-unapplied
- provisional: none (raised by the review sweep)

## Q6 — ASM-11: 10 minutes is acceptable to restaurants and cust · round 1, 6 of 17

- question: Assumption ASM-11: 10 minutes is acceptable to restaurants and customers. Is it confirmed, refuted, or accepted as a risk?
- scenario: N is the wait before an unanswered order is cancelled (wave 2). Wave 2 only starts if the wave 1 baseline shows the problem, so a wrong N costs a restated threshold, not a built feature. Real use settles it.
- example: ASM-11 closed (accepted-risk): 10 minutes is acceptable to restaurants and customers.
- recommendation: C — It is a bet real use settles, and wave 2 is gated on a baseline, so a wrong N is cheap to change.
- rests-on: 10 minutes suits restaurants and customers [assumed]; wave 2 is gated on the wave 1 baseline [observed: docs/prd/INIT-TIF-010.md summary]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: you or the role confirm it, and say on whose behalf | Stays as written | Relies on an answer you give now | Closes ASM-11 as confirmed; checked-by the one who confirms | confirmed |
| **B** | Refuted: it is not so; you say what is true | Removes a false premise | Reshapes REQ-25 (the deadline N) and REQ-31 (the 10-minute wording) | Closes ASM-11 as refuted; N changes and the thresholds are restated | refuted |
| **C** | Accepted risk: go on without the check | No delay | If false: N changes and the thresholds are restated | Closes ASM-11 as accepted-risk; adds a callout naming who accepts it (you) | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Accepted risk: go on without the check
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: assumed

## Q7 — ASM-12: no counts or call logs exist today · round 1, 7 of 17

- question: Assumption ASM-12: no counts or call logs exist today. Is it confirmed, refuted, or still open?
- scenario: Support phones restaurants today; the PRD adds no call count because it assumes no log exists (decision PDC-26). If a log existed, the baseline could start earlier.
- example: ASM-12 closed (confirmed): no counts or call logs exist today.
- recommendation: A — The support lead's intake describes phoning with no log mentioned; confirming it as you hold it keeps PDC-26 consistent.
- rests-on: no call log exists [none]; the intake mentions none [observed: the intake brief]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: no log exists; you declare it on the Product Manager's behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-12 as confirmed; checked-by Product Manager; no other edit | confirmed |
| **B** | Refuted: a log exists; you say what is true | Removes a false premise | Reshapes REQ-09 (the wave 1 report) | Closes ASM-12 as refuted; the 'if false' consequence applies: a baseline could be pulled from them | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: no log exists; you declare it on the Product Manager's behalf
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Product Manager
- declared-by: product-manager
- checked-by: owner, declared for product-manager; source: the support lead's intake brief (initiative issue MAN-2617), which names no call log or count

## Q8 — ASM-14: N (about 10 minutes) can be set with the Release · round 1, 8 of 17

- question: Assumption ASM-14: N (about 10 minutes) can be set with the Release & Ops Lead. Is it confirmed, refuted, or still open?
- scenario: N is 10 minutes unless Release & Ops set another before the gate (the PRD's own default). Whether ops will take part is a fact only that role can give.
- example: ASM-14 closed (accepted-risk): N (about 10 minutes) can be set with the Release & Ops Lead.
- recommendation: C — Only the Release & Ops Lead can say; leaving it open makes the gate wait for their answer rather than guessing it.
- rests-on: ops agree to take part [none]; the default N is 10 [observed: docs/prd/INIT-TIF-010.md summary]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: the Release & Ops Lead confirmed it; you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-14 as confirmed; checked-by Release & Ops Lead; no other edit | confirmed |
| **B** | Refuted: the Release & Ops Lead says it is not so; you give what is true | Removes a false premise | Reshapes REQ-25 (the deadline N) and REQ-31 (the 10-minute wording) | Closes ASM-14 as refuted; the 'if false' consequence applies: the Product Manager must set N without ops | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Open: you do not have the answer yet; the gate waits
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Release & Ops Lead

## Q9 — ASM-17: N is not agreed with ops · round 1, 9 of 17

- question: Assumption ASM-17: N is not agreed with ops. Is it confirmed, refuted, or accepted?
- scenario: The same fact as assumption ASM-14 seen from the other side: N has not yet been agreed with Release & Ops.
- example: ASM-17 closed (accepted-risk): N is not agreed with ops.
- recommendation: C — One answer from the Release & Ops Lead closes this and assumption ASM-14; bring it once.
- rests-on: N is not agreed [none]; same fact as ASM-14 [observed: docs/prd/INIT-TIF-010.md assumptions]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: Release & Ops Lead confirmed it and you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-17 as confirmed; checked-by Release & Ops Lead; no other edit | confirmed |
| **B** | Refuted: Release & Ops Lead says it is not so; you give what is true | Removes a false premise | Reshapes REQ-25 (the deadline N) | Closes ASM-17 as refuted; the 'if false' consequence applies: as assumption ASM-14 (N can be set with ops) | refuted |
| **C** | Open: you do not have the answer yet; the gate waits for it | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: Release & Ops Lead confirmed it and you declare it on their behalf
- answered-by: owner
- declared-by: release-ops-lead
- checked-by: owner, declared on behalf of release-ops-lead at Q9; the owner gave no document, so the source is the owner's declaration (not independently evidenced)
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Release & Ops Lead

## Q10 — ASM-20: the customer-facing wording is acceptable · round 1, 10 of 17

- question: Assumption ASM-20: the customer-facing wording is acceptable. Is it confirmed, refuted, or still open?
- scenario: The customer is told waiting, accepted, declined and, in wave 2, that the restaurant did not respond. The wording says nothing about money (decision PDC-12). Only the Legal Adviser can confirm it.
- example: ASM-20 closed (accepted-risk): the customer-facing wording is acceptable.
- recommendation: C — The wording is a promise to customers; only the Legal Adviser can confirm it, so the gate waits for them.
- rests-on: the wording is acceptable [none]; the messages say nothing about money [observed: docs/prd/INIT-TIF-010.md summary]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: the Legal Adviser confirmed it; you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-20 as confirmed; checked-by Legal Adviser; no other edit | confirmed |
| **B** | Refuted: the Legal Adviser says it is not so; you give what is true | Removes a false premise | Reshapes message MSG-01 to message MSG-04 (the customer messages) | Closes ASM-20 as refuted; the 'if false' consequence applies: the PRD follows Legal's wording | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Open: you do not have the answer yet; the gate waits
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Legal Adviser

## Q11 — ASM-21: the existing cancel path behaves the same for a · round 1, 11 of 17

- question: Assumption ASM-21: the existing cancel path behaves the same for a paid order cancelled as no_answer. Is it confirmed, refuted, or still open?
- scenario: A paid order cancelled for no answer must not leave the customer's money unhandled. Payments and refunds are out of scope, so this is about whether the existing path already does the right thing.
- example: ASM-21 closed (accepted-risk): the existing cancel path behaves the same for a paid order cancelled as no_answer.
- recommendation: C — Money is a promise; the Legal Adviser's answer is needed and cannot be guessed.
- rests-on: the existing path handles a paid order the same way [none]; payments are out of scope [observed: the intake brief]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: the Legal Adviser confirmed it; you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-21 as confirmed; checked-by Legal Adviser; no other edit | confirmed |
| **B** | Refuted: the Legal Adviser says it is not so; you give what is true | Removes a false premise | Reshapes REQ-34 (the paid-order case) | Closes ASM-21 as refuted; the 'if false' consequence applies: Legal or the Tech Lead finds money is not handled; the PRD says what happens to it or the shape waits | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the Legal Adviser confirmed it; you declare it on their behalf
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Legal Adviser
- declared-by: legal-adviser
- checked-by: owner, declared on behalf of legal-adviser; the owner gave no document, so the source is the owner's declaration (not independently evidenced)

## Q12 — ASM-30: what the existing cancel path does for a paid or · round 1, 12 of 17

- question: Assumption ASM-30: what the existing cancel path does for a paid order. Is it confirmed, refuted, or accepted?
- scenario: The same fact as assumption ASM-21, stated as a question of what the existing path does.
- example: ASM-30 closed (accepted-risk): what the existing cancel path does for a paid order.
- recommendation: C — One answer from the Legal Adviser closes this and assumption ASM-21.
- rests-on: same fact as ASM-21 [observed: docs/prd/INIT-TIF-010.md assumptions]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: Legal Adviser confirmed it and you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-30 as confirmed; checked-by Legal Adviser; no other edit | confirmed |
| **B** | Refuted: Legal Adviser says it is not so; you give what is true | Removes a false premise | Reshapes REQ-34 (the paid-order case) | Closes ASM-30 as refuted; the 'if false' consequence applies: as assumption ASM-21 (the cancel path for a paid order) | refuted |
| **C** | Open: you do not have the answer yet; the gate waits for it | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: Legal Adviser confirmed it and you declare it on their behalf
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Legal Adviser
- declared-by: legal-adviser
- checked-by: owner, declared on behalf of legal-adviser at Q11; the owner gave no document, so the source is the owner's declaration

## Q13 — ASM-32: the wording is not confirmed by Legal · round 1, 13 of 17

- question: Assumption ASM-32: the wording is not confirmed by Legal. Is it confirmed, refuted, or accepted?
- scenario: The same fact as assumption ASM-20, stated as the absence of confirmation.
- example: ASM-32 closed (accepted-risk): the wording is not confirmed by Legal.
- recommendation: C — One answer from the Legal Adviser closes this and assumption ASM-20.
- rests-on: same fact as ASM-20 [observed: docs/prd/INIT-TIF-010.md assumptions]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: Legal Adviser confirmed it and you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-32 as confirmed; checked-by Legal Adviser; no other edit | confirmed |
| **B** | Refuted: Legal Adviser says it is not so; you give what is true | Removes a false premise | Reshapes message MSG-01 to message MSG-04 and message MSG-13 | Closes ASM-32 as refuted; the 'if false' consequence applies: the PRD follows Legal's wording | refuted |
| **C** | Open: you do not have the answer yet; the gate waits for it | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: Legal Adviser confirmed it and you declare it on their behalf
- answered-by: owner
- declared-by: legal-adviser
- checked-by: owner, declared on behalf of legal-adviser at Q13; the owner gave no document, so the source is the owner's declaration (not independently evidenced)
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Legal Adviser

## Q14 — ASM-34: keeping every customer's order durably (what the · round 1, 14 of 17

- question: Assumption ASM-34: keeping every customer's order durably (what they ordered and where), and the tablet's copy of the last list of waiting orders, falls under the contract basis. Is it confirmed, refuted, or still open?
- scenario: Wave 1 keeps every order, with the address, in a durable store (personal data) and the tablet keeps a copy of the waiting list. Only the Legal Adviser can say the basis and any retention rule.
- example: ASM-34 closed (accepted-risk): keeping every customer's order durably (what they ordered and where), and the tablet's copy of the last list of waiting orders, falls under the contract basis.
- recommendation: C — It is personal data and only the Legal Adviser can answer; wave 1 should not store it before their answer.
- rests-on: orders and addresses fall under the contract basis [none]; wave 1 keeps them durably [observed: docs/prd/INIT-TIF-010.md PDC-07]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: the Legal Adviser confirmed it; you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-34 as confirmed; checked-by Legal Adviser; no other edit | confirmed |
| **B** | Refuted: the Legal Adviser says it is not so; you give the rule | Removes a false premise | Reshapes REQ-01 (the durable order store) | Closes ASM-34 as refuted; the 'if false' consequence applies: Legal sets a retention rule or consent and the store is reworked | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the Legal Adviser confirmed it; you declare it on their behalf
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Legal Adviser
- declared-by: legal-adviser
- checked-by: owner, declared on behalf of legal-adviser; the owner gave no document, so the source is the owner's declaration (not independently evidenced)

## Q15 — ASM-25: a persistent disk or database exists for orders · round 1, 15 of 17

- question: Assumption ASM-25: a persistent disk or database exists for orders. Is it confirmed, refuted, or still open?
- scenario: This is the kill assumption of wave 1: the orders service keeps orders only in memory today, and nothing in the repos names persistent storage in production. Only the hosting owner can say.
- example: ASM-25 closed (accepted-risk): a persistent disk or database exists for orders.
- recommendation: C — It decides whether wave 1 can start at all; only the hosting owner can answer, so the gate waits.
- rests-on: a persistent store exists for orders [none]; orders live only in memory today [observed: tiffin-orders/app/store.py]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: the hosting owner confirmed it; you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-25 as confirmed; checked-by Release & Ops Lead; no other edit | confirmed |
| **B** | Refuted: none exists; you give what is true | Removes a false premise | Reshapes REQ-01 (the durable order store) and REQ-02 (orders found after a restart) | Closes ASM-25 as refuted; the 'if false' consequence applies: the store becomes a bigger task or a separate initiative this one waits for; the budget returns to the outline; wave 1 does not start | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the hosting owner confirmed it; you declare it on their behalf
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Release & Ops Lead
- declared-by: release-ops-lead
- checked-by: owner, declared on behalf of release-ops-lead; the owner gave no document, so the source is the owner's declaration (not independently evidenced)

## Q16 — ASM-27: the orders service restarts rarely enough that a · round 1, 16 of 17

- question: Assumption ASM-27: the orders service restarts rarely enough that a restart while orders wait is an outage, not the normal case. Is it confirmed, refuted, or still open?
- scenario: The 11-minute promise counts outage minutes separately. If restarts are routine, the promise is often qualified.
- example: ASM-27 closed (accepted-risk): the orders service restarts rarely enough that a restart while orders wait is an outage, not the normal case.
- recommendation: C — Release & Ops Lead holds restart history; the gate waits for it.
- rests-on: restart frequency is low [none]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: the Release & Ops Lead confirmed it; you declare it on their behalf | The PRD stays as written | Relies on an answer you must bring now | Closes ASM-27 as confirmed; checked-by Release & Ops Lead; no other edit | confirmed |
| **B** | Refuted: restarts are routine; you give what is true | Removes a false premise | Reshapes REQ-26 (orders that waited through an outage) | Closes ASM-27 as refuted; the 'if false' consequence applies: restarts at dinner time are routine and the 11-minute promise is often qualified by outage time | refuted |
| **C** | Open: you do not have the answer yet; the gate waits | Nothing decided without the fact | The gate stays closed until you bring it | Leaves it open on purpose; the gate waits | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: the Release & Ops Lead confirmed it; you declare it on their behalf
- answered-by: owner
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: none
- asked-to: Release & Ops Lead
- declared-by: release-ops-lead
- checked-by: owner, declared on behalf of release-ops-lead; the owner gave no document, so the source is the owner's declaration (not independently evidenced)

## Q17 — ASM-28: release outside dinner service is possible · round 1, 17 of 17

- question: Assumption ASM-28: release outside dinner service is possible. Is it confirmed, refuted, or accepted as a risk?
- scenario: Releasing during dinner service loses in-memory orders before the store is durable.
- example: ASM-28 closed (accepted-risk): release outside dinner service is possible.
- recommendation: C — It is a bet about operations that the first release settles; the PRD already says orders are lost if it is false.
- rests-on: release outside dinner is possible [assumed]; a restart loses all orders today [observed: tiffin-orders/app/store.py]
- options:

| option | text | pros | cons | edit | closes |
|---|---|---|---|---|---|
| **A** | Confirmed: you or the role confirm it, and say on whose behalf | Stays as written | Relies on an answer you give now | Closes ASM-28 as confirmed; checked-by the one who confirms | confirmed |
| **B** | Refuted: it is not so; you say what is true | Removes a false premise | Reshapes REQ-35 (release outside dinner service) | Closes ASM-28 as refuted; orders are lost at the dinner peak; the release waits or the loss is told to customers | refuted |
| **C** | Accepted risk: go on without the check | No delay | If false: orders are lost at the dinner peak; the release waits or the loss is told to customers | Closes ASM-28 as accepted-risk; adds a callout naming who accepts it (you) | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: you or the role confirm it, and say on whose behalf
- answered-by: owner
- declared-by: release-ops-lead
- checked-by: owner, declared on behalf of release-ops-lead; the owner gave no document, so the source is the owner's declaration (not independently evidenced)
- round: 1
- applies-to: 1
- from: review later-lane assumption-open-at-gate
- provisional: none (raised by the review sweep)
- evidence: assumed
