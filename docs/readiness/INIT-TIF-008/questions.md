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

# Questions — INIT-TIF-008

## Q1 — How long may an order wait before support is flagged (N1), before it is cancelled (N2), and how soon after a restart must overdue orders resolve? · round 1, 1 of 7

- question: How long may an order wait before support is flagged (N1) and before it is cancelled (N2), and how soon after a restart must overdue orders resolve?
- scenario: the brief's intent is a customer who knows "soon" after ordering, "at dinner time too". REQ-01 (the deadline cancels an unanswered order), REQ-10 (support's overdue queue) and the waiting bound for CAP-01 (the deadline capability) and CAP-03 (customer wording) hang on N2; N1 is when support sees an order as overdue. A bound that is not a duration cannot be built or tested, and "promptly" in REQ-02 (restart catch-up) lets the spec guess. Nobody records restaurant answer times today, so any number is a bet, revised at the release baseline (product decision PDC-09, assumption ASM-02 that some restaurants never answer, assumption ASM-04 that restaurants sometimes accept late).
- example: "N1 is 3 minutes after the order was placed and N2 is 10 minutes. Both are starting values, revised by the Product Manager at the release baseline. After the orders service restarts, an order already past N2 becomes no-answer within 1 minute of the service being back."
- recommendation: A — it is the shortest wait that still leaves support a real window to phone before the cancel, and the kill threshold (10% no-answer, 2 weeks) and the rollback already guard against N2 being too short. A real number now beats an unset one, and numbers are cheap to change after release.
- rests-on: restaurants rarely take longer than 10 minutes to accept [assumed]; nothing records restaurant answer times today [observed: PRD problem and evidence, PDC-01]; support can phone a restaurant inside the N1 to N2 window [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | N1 = 3 minutes, N2 = 10 minutes, restart catch-up within 1 minute of the service being back; all revised at the release baseline | A final answer within 10 minutes; support has 7 minutes to phone before the cancel | 10 minutes may cancel orders a slow restaurant would still take at dinner peak (ASM-04) |
| **B** | N1 = 5 minutes, N2 = 15 minutes, catch-up within 2 minutes | Fewer wrongful cancels; more time for support | A customer waits up to 15 minutes; weaker answer to "soon" |
| **C** | Leave N1 and N2 unset until the baseline; set only the catch-up (1 minute) | No guess about restaurant behaviour | The waiting bound is not a duration, so nothing to test or sign; the PRD stays not ready |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — N1 = 3 minutes and N2 = 10 minutes from when the order was placed; after a restart an order already past N2 becomes no-answer within 1 minute of the service being back; all starting values revised at the release baseline
- answered-by: acting
- round: 1
- applies-to: 1

## Q2 — Does a waiting customer get a cancel button in this item? · round 1, 2 of 7

- question: Should a customer who is waiting for an answer be able to withdraw the order from the app, or is that cut or left for a later phase?
- scenario: the PRD found a surface the outline did not scope (discovered surface, open question OPQ-01): the customer app has no cancel button, so a waiting customer can only wait until N2 (10 minutes). The order state cancelled-by-customer (state STA-06) exists but its only mover is "the customer, through the orders service", which no customer can reach today. Bringing it in adds a capability to tiffin-customer-app, already inside the budget (5 repos, 3 waves); the Tech Lead has not sized it. Cutting or deferring leaves STA-06 and the guardrail on the customer-cancel rate (success decision PDC-09) counting a path no customer has.
- example: "A cancel button for a waiting customer is a later phase. Until then a waiting customer sees the answer by N2 (10 minutes) at the latest, or contacts support. The state cancelled-by-customer (STA-06) is kept in the shared statuses but has no customer-facing mover in this item."
- recommendation: A — the brief asks for an answer for every order, which N2 already guarantees; a withdraw button is a different job with its own cases (cancelling after an accept, refunds, which are out of scope). It is cheap to add later and adds spec work now.
- rests-on: the customer app has no cancel button today [observed: PRD actors and OPQ-01]; the cancel button costs about 0 extra repos [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Later: not in this item; named in the PRD's Later list; the customer waits at most 10 minutes (N2) or contacts support | Keeps scope and budget as signed; the answer still arrives by N2 | A customer who changed their mind cannot withdraw for up to 10 minutes; STA-06 has no customer mover until then |
| **B** | Bring in: a cancel button for a waiting order, in this phase, at about 0 extra repos and no extra wave (estimate, not sized by the Tech Lead) | A customer can withdraw at any time; STA-06 and its guardrail become real | Adds a capability, requirements and a message to a PRD already at 12 requirements; the size is unchecked, so the budget could grow |
| **C** | Cut: not this item and not planned | Smallest PRD | STA-06 and its guardrail stay with no mover; the wait is the customer's only option |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: A — Later: a waiting customer does not get a cancel button in this item; the wait is at most N2 or a contact with support
- answered-by: acting
- round: 1
- applies-to: 1

## Q3 — Does production keep orders across a restart of the orders service? · round 1, 3 of 7

- question: Does the production orders service keep placed orders (status and time placed) when it restarts, or does it hold them only in memory?
- scenario: the shape cancels every unanswered order at N2 (10 minutes), and requirement REQ-02 says an order already past N2 resolves within 1 minute of the service being back. That only works if the order and its time placed survive a restart. The PRD lists this as assumption ASM-08 (production persistence of orders) and assumption ASM-09 (production keeps orders across a restart), the same fact, both kill assumptions. If orders do not survive a restart, wave 1 needs new storage, which changes the budget (5 repos, 3 waves, decision PDC-02) and goes back to the Product Lead before more is built.
- example: "Carried to grounding: the Tech Lead checks in /ground-prd whether orders and their time placed survive a restart of the orders service. If they do not, wave 1 needs storage and the budget and waves go back to the Product Lead before more is built."
- recommendation: C — this lane cannot read the service code, and the check belongs to the grounding step; the PRD already says what happens if it is false.
- rests-on: the product-side note says only in-memory stores appear in the code [observed: assumption ASM-08 note in the PRD]; production setup unchecked [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: production keeps orders and their time placed across a restart | requirement REQ-01 and REQ-02 stand as written; budget unchanged | Relies on a check of the production setup | confirmed |
| **B** | Refuted: orders are held only in memory in production | The truth is known before the spec | Wave 1 needs new storage; budget and waves go back to the Product Lead; REQ-02 is reworked | refuted |
| **C** | Carried to grounding: the Tech Lead checks it in the ground-prd step against the service repo; if false, budget and waves go back to the Product Lead | No delay now; checked against the real repo | The kill assumption stays open past this round | carried |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — carried to grounding: the Tech Lead could not reach the orders service repo or production setup from this workspace and checks it in ground-prd; REQ-02 is not safe until then
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: Tech Lead

## Q4 — Does Support tally, or will it start tallying, calls asking where an order is? · round 1, 4 of 7

- question: Is there a tally of customers' calls asking where an order is or whether it was accepted, per dinner peak, or will Support start one before release?
- scenario: the PRD's success number is "customers' calls to support asking where an order is or whether it was accepted, counted per dinner peak, fall at least 50% against the release baseline within 4 weeks". The count comes from Support's own tally. That is assumption ASM-07 ("support tallies or can start tallying status-chasing calls"), a kill assumption owned by Support, who is not on this team. Without a baseline by the release gate the number cannot be judged and the gate goes back to the owner; no order-store-only number is swapped in. The success decision is PDC-09.
- example: "Support tallies calls asking where an order is, per dinner peak (owner: the support lead). The tally lands in the Product Manager's notes. The release gate waits for the baseline."
- recommendation: C — only Support can say whether a tally exists, and nobody on this team can check it; confirming it would be a guess, and refuting it reshapes the measure for no reason.
- rests-on: the success number needs a baseline of calls before release [observed: PRD success-measure]; Support can start a tally before release [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: Support has a tally today, or has agreed to start one before release (the answer names who in Support checked) | Success and kill numbers stand as written; ASM-07 closes | Needs a named Support source | confirmed |
| **B** | Refuted: Support cannot tally these calls | Known before the spec; the success measure is reshaped now | The success number is replaced, reopening PDC-09 | refuted |
| **C** | Open: the Product Manager brings Support's answer at /resolve-decisions; the PRD does not sign until then | No guess; the baseline is not invented | The gate waits for Support to answer | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — open: the Product Manager brings Support's answer (a named person in Support, whether a tally exists or will start, how it separates status-chasing calls per dinner peak, weeks of baseline by the release gate) at /resolve-decisions; the PRD does not sign until then
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q5 — Do we release on the bet that few restaurants would accept an order after N2 (10 minutes)? · round 1, 5 of 7

- question: Assumption ASM-04, "restaurants sometimes accept late", is a kill assumption nobody can check before release: do we accept the risk and let real use settle it, or decide differently now?
- scenario: at N2 (10 minutes) an unanswered order is cancelled automatically, and a late accept is refused (requirement REQ-03). If many restaurants would have accepted at minute 12, the shape cancels orders it should have kept. No data exists on restaurant answer times (problem evidence, decision PDC-01). The kill threshold from the success decision PDC-09 is no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks; a guardrail says the accepted-or-later share must not fall more than 2 points. The rollback switches the deadline off.
- example: "ASM-04 (restaurants sometimes accept late) is an accepted risk: release with N2 = 10 minutes. It is shown false by no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks, or by the accepted-or-later share falling more than 2 points. Release records restaurant answer times from the first day, including orders answered after N2, and N2 is revised at the baseline."
- recommendation: A — only real use can show how restaurants behave, and the kill threshold, the guardrail and the rollback bound the harm; waiting for data nobody records delays the answer customers need.
- rests-on: nobody records restaurant answer times today [observed: PRD problem and evidence, PDC-01]; restaurants rarely take longer than 10 minutes to accept [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: release with N2 = 10 minutes; real use settles it | No delay; the kill threshold and rollback already guard it | Orders a restaurant would have taken may be cancelled until the threshold trips | accepted-risk |
| **B** | Overridden: the Product Lead sets a longer N2 now (for example 15 minutes) on judgement | Fewer wrongful cancels from day one | Weaker answer to "soon"; a number with no evidence | overridden |
| **C** | Open: the Product Manager brings restaurant answer times at /resolve-decisions; the PRD does not sign until then | A number with evidence | Nobody records answer times today, so it may never be answerable before release | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — accepted risk: release with N2 = 10 minutes; record restaurant answer times from day one including orders answered after N2; N2 is revised at the baseline; the PRD says plainly that restaurants rarely taking longer than 10 minutes is assumed, not observed
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- shown_false_by: no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks, or the accepted-or-later share falling more than 2 points

## Q6 — Does the customer-facing wording, or the new record of who answered each order, need legal review before the PRD is signed? · round 1, 6 of 8

- question: Does the wording a customer sees about their order, or the record kept about each answer, raise a legal or promise issue?
- scenario: this is assumption ASM-10: "customer-facing wording needs no legal review", evidence none, asked of the Legal Adviser; if false the wording is changed before the PRD is signed. The customer sees the same neutral words (message MSG-03) for a declined order, an order the restaurant did not answer by the deadline, and an order support cancelled; no reason, no restaurant named as the cause. The orders store keeps per order the answer, who or what answered, and when, visible to support staff and the product team, kept as long as the order itself is kept, basis legitimate interest (decision PDC-06). Payments and refunds are out of scope.
- example: "Confirmed by the Legal Adviser: the customer wording (message MSG-01, MSG-02 and MSG-03) and the answer record need no change before signing." Or: "Open: the Legal Adviser needs the customer terms and privacy notice, confirmation that who answered is a role or system label and not a person's name, and confirmation that the order flow charges nothing."
- recommendation: A — the wording makes no promise beyond "we will show the answer here", gives no reason and blames no restaurant, and the record holds no new personal data; but this is the Legal Adviser's call.
- rests-on: messages MSG-01 to MSG-03 are neutral and promise only that the answer will show on the page [observed: PRD messages]; the record adds no personal data [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: no legal review is needed; wording and record stand as written | PRD unchanged; ASM-10 closes | Relies on the Legal Adviser's reading | confirmed |
| **B** | Refuted: review is needed, with the change required | Fixed before signing | Wording or record is reworked | refuted |
| **C** | Open: the Legal Adviser needs more facts first; the Product Manager brings the answer at /resolve-decisions | Nothing guessed | The PRD does not sign until answered | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — open: the Legal Adviser cannot confirm without the customer terms and privacy notice in docs/advice/legal/, confirmation that who answered is a role or system label and not a person's name or ID, and confirmation that nothing is charged by the order flow; on the wording alone MSG-01 to MSG-03 promise only that the answer will show on the page, but that is a view, not a ruling; the PRD does not sign on ASM-10 until then
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: Legal Adviser

## Q7 — Does access to the new answer record, or to the console accept and cancel actions, need a security change before the PRD is signed? · round 1, 7 of 9

- question: Is it safe for the console to let support accept or cancel an order with no login, and for restaurants to answer orders as the code works today?
- scenario: this is assumption ASM-11: "access to the new answer record, and any support login, needs no security change", evidence none, asked of the Security Engineer; if false the access rule is changed before the PRD is signed. The PRD says the console has no login and none is added (support login and audit beyond the logged outcome record are out of scope). Support can accept or cancel a waiting order from the console (requirement REQ-11), recording which support person acted. The restaurant tablet accepts or declines through contract CTR-02 and the console through contract CTR-03. The record holds the answer, who or what answered, and when.
- example: "Refuted by the Security Engineer: a restaurant can answer only its own orders; only console traffic can do a support accept or cancel; the support person's identity comes from the company's access layer, never a form field; reads of the answer record are limited to support and the product team."
- recommendation: C — this item adds two actions that change an order's outcome and a refusal rule between restaurants, yet the PRD says the console has no login; the access rule is the Security Engineer's call, and A or B beats C if they can check today's code.
- rests-on: the console has no login today [observed: PRD nfr Security]; support is the only actor with console access [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: no security change is needed | PRD unchanged; ASM-11 closes | The console and tablet routes stay open to anyone who can reach them | confirmed |
| **B** | Refuted: a security change is needed, with the rule | Fixed before signing | Adds access rules and may add scope (a scope-change question follows) | refuted |
| **C** | Open: the Security Engineer needs more facts first | Nothing guessed | The PRD does not sign until answered | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — refuted, critical: the restaurant tablet route never uses the restaurant id in the URL, so any restaurant can accept or reject any order; the orders service has no caller check on accept or cancel, so anyone who can reach it can answer any order; the who-answered field would be forgeable and which support person (REQ-11) cannot be met with no login. Smallest fix: the orders service refuses an answer unless the caller's restaurant matches the order's restaurant, identity from something the tablet cannot choose; only console traffic may do support accept and cancel, with the console behind the company's existing access layer (not an in-app login, so the non-goal stands); the support person's identity comes from that access layer or which person is dropped from REQ-11; reads of the answer record limited to support and the product team, with no customer address or phone in it. Risk left: if the console is public today the gap is critical even before this item; verifying the support person may need a platform change, which is a scope question
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: Security Engineer
- checked-by: Security Engineer, read tiffin-restaurants/app/routes.py and tiffin-orders/app/routes.py (code and PRD only; deployment and exposure not checked)

## Q8 — Do we record which support person accepted or cancelled an order, or only that support did? · round 1, 8 of 9

- question: Requirement REQ-11 says the console records "which support person and when". The console has no login, so the person cannot be known; do we bring identity in now, or record the role only and leave the person for later?
- scenario: Security (Q7) refuted assumption ASM-11. Its smallest fix: the orders service refuses an answer unless the caller's restaurant matches the order's restaurant; only console traffic can do a support accept or cancel, with the console behind the company's existing access layer; the support person's identity comes from that access layer, or "which person" is dropped from REQ-11. Verifying the person may need a platform change, a new repo or wave beyond the signed scope (discovered surface). Legal (Q6) asked that "who answered" be a role or system label, not a name or ID. The two access rules stay in this item whichever option is chosen.
- example: "An order answered by support records that support acted, and when; it does not record which person. Recording which support person acted is a later phase. A restaurant can answer only its own orders, and support accept and cancel work only from the console."
- recommendation: A — the brief needs every order to get an answer, not an audit of staff; A keeps the budget, removes the forgeable field Security flagged and closes Legal's role-label point.
- rests-on: the console has no login today [observed: Security Engineer's reading of the code, Q7]; an access layer exists for the console [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Later: this item records "support" as the role, with the time; recording which person acted is named in the PRD's Later list | Stays inside 5 repos and 3 waves; no personal data about staff; answers Legal's point | Support cannot tell which colleague acted |
| **B** | Bring in: identify the support person through the company's access layer in this phase; cost unsized | An audit trail of who acted | Budget may rise; adds personal data about staff; depends on an access layer that may not exist |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — later: support is recorded as the role with the time, not which person; recording which support person acted goes on the Later list; a restaurant answers only its own orders and support actions work only from the console; the PRD says plainly the person is not recorded and why; someone from Platform or Security confirms the access layer exists, and if it is missing it is raised as discovered surface
- answered-by: acting
- round: 1
- applies-to: 1

## Q9 — Do we accept the five low-stakes bets together, at their defaults, and let release settle them? · round 1, 9 of 9

- question: Five assumptions only real use or the release baseline can settle; none changes the shape if false. Accept them all at their defaults, or carry the sizing one (assumption ASM-05) to the Tech Lead's grounding?
- scenario: each is an assumption in the PRD, evidence assumed, open. A live PRD carries no open assumption, so each needs a close before the gate. Assumption ASM-01: support is overwhelmed at dinner time (if false, the support queue in capability CAP-04 matters less; shown false if status-chasing calls are under 10% of dinner-peak support contacts). assumption ASM-02: some restaurants never answer (if false, N2 is lengthened; shown false if fewer than 1 in 20 orders are unanswered at N1). assumption ASM-03: the problem is as big as the support lead says (if false, the success number is re-set; shown false if the baseline has too few calls to see a 50% fall). ASM-05: sizes of 1 to 3 waves (if false, the budget goes back to the Product Lead; shown false if wave 1 shows the timer needs more than one wave; Q7's access rules add work). assumption ASM-06: customers who see only "could not be accepted" will not call support more (if false, the wording gains a reason or a next step; shown false if support contacts per no-answer order exceed the baseline rate).
- example: "ASM-01, ASM-02, ASM-03 and ASM-06 are accepted risks, settled by the release baseline; each has its signal and default. ASM-05 (sizes of 1 to 3 waves) is carried to grounding, where the Tech Lead sizes the work, including the access rules."
- recommendation: B — the four measurement bets only real use can settle, and their defaults are cheap; the size is a fact the Tech Lead can check against the code, and Q7 added work.
- rests-on: the signals are measurable at the release baseline [assumed]; Q7's access rules add work to tiffin-restaurants and tiffin-orders [observed: Security Engineer's answer to Q7]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept all five as risks at their defaults; the signals show them false after release | No delay; every default is cheap to change | ASM-05 may be wrong sooner than release | accepted-risk |
| **B** | Accept ASM-01, ASM-02, ASM-03 and ASM-06 as risks; carry ASM-05 to the Tech Lead's grounding, which sizes the access rules too | The sizing is checked against the real repos before more is built | ASM-05 stays open past this round | carried |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: B — ASM-01, ASM-02, ASM-03 and ASM-06 accepted as risks settled by the release baseline, each with its default and signal; ASM-05 carried to grounding, where the Tech Lead sizes the work against the real repos including the access rules in tiffin-restaurants and tiffin-orders
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- shown_false_by: the release baseline signals named per assumption (status-chasing calls under 10% of dinner-peak contacts; fewer than 1 in 20 orders unanswered at N1; too few calls to see a 50% fall; support contacts per no-answer order above the baseline rate)

## Q10 — Does the company's existing access layer already stand in front of the console? · round 2, 1 of 1

- question: Can we sign a PRD that relies on the console being protected by the company's existing access layer (assumption ASM-12), or must that be checked first?
- scenario: After round 1's Q7 (assumption ASM-11 refuted), requirement REQ-14 says support accept and cancel work only from the console, which sits behind the company's existing access layer and not a login of its own (product decision PDC-16, product decision PDC-17). Nobody has checked that the layer exists; the Security Engineer read code only, not deployment. If it does not exist, REQ-14 cannot be met inside the 5 repos and 3 waves budget and becomes discovered surface; if the console is public today the gap is critical even before this item.
- example: Open: the Product Manager brings Platform's or Security's confirmation that the company's access layer stands in front of the console, at /resolve-decisions; the PRD does not sign until then.
- recommendation: C — Nobody in this lane can read deployment, so A or B would be a guess; C leaves the check with the party that can do it, and a refuted answer is already handled by assumption ASM-12's default.
- rests-on: the console has no login of its own today [observed: tiffin-orders/app/routes.py]; an access layer exists in front of the console [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: Platform or Security checked and the layer stands in front of the console | ASM-12 closes; REQ-14 stands as written | Someone must check deployment now | confirmed |
| **B** | Refuted: no such layer; raise as discovered surface with its cost; the PM decides cut, later or bring-in | Finds the gap before signing | May raise the budget or move requirement REQ-14 to Later, reshaping capability CAP-05 | refuted |
| **C** | Open: the PM brings Platform's or Security's answer at /resolve-decisions; the PRD does not sign until then | Nothing guessed; the lane keeps moving | Signing waits on one outside answer | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — open: the PRD does not sign until Platform or Security confirms in writing, from the deployment and not from code, what stands in front of the console and how it was checked; the Product Manager brings it at /resolve-decisions; if refuted it is raised as discovered surface with its cost
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: none
- asked-to: Security Engineer
