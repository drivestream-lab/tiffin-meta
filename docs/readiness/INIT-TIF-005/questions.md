---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: judge
actor: claude-code
actor-type: agent
model: claude-sonnet-5-5
on-behalf-of: mandate
---

# Questions — INIT-TIF-005

## Q1 — Orders placed while the restaurant is closed · round 1, 1 of 14

- question: What does this item do with an order placed while the restaurant is closed (outside 11:00 to 23:30 or the restaurant's own hours): cut, later, or bring in?
- scenario: A customer places an order at 23:45 or before opening. The outline's scope does not say what happens, requirement REQ-01 starts the clock only when the restaurant is open, and the candidate lists it as discovered surface. Without a decision a customer in that case gets no answer, which breaks the goal of every order answered by 10 minutes.
- example: An order placed while the restaurant is closed is answered at once as cancelled with the reason "restaurant closed"; the customer is told when the restaurant opens; it is reported apart and is not in the 10-minute measure.
- recommendation: A — The job fails for these customers otherwise, and the cost is one message and one report line. It is cheap to reverse because it is a setting-sized rule.
- rests-on: opening hours are 11:00 to 23:30 every day [observed: intake § Context, Opening hours are 11:00 to 23:30 every day]; whether the product lets a customer order while closed today [assumed: ASM-04]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in: Tiffin answers it at once as cancelled, reason "restaurant closed", the customer is told (message MSG-05), it is reported apart from the measure | The customer gets a true answer at once; no order is left without one | Adds one message and one report line to the first release |
| **B** | Later: this item does not handle it; such orders are listed apart and not counted | Smaller first release | Those customers still wait with no answer; the goal is not met for them |
| **C** | Cut: not this item, no promise | Nothing added | Same customer outcome as B and no list |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Bring in: Tiffin answers an order placed while the restaurant is closed at once as cancelled, reason "restaurant closed", the customer is told (MSG-05), and it is reported apart from the measure. Decided by the PM: every order needs a true answer and the cost is one message and one report line.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-01, R18

## Q2 — When the 14-day restaurant notice must start · round 1, 2 of 14

- question: On what date must the 14-day written notice to restaurants start so that the 4 weeks and 31 March 2027 hold?
- scenario: The year-end target needs four full weeks live before 31 March 2027 (the kill line counts four weeks), and the partner agreement needs 14 days' written notice before the handling changes. The build takes 4 weeks. The candidate does not fix a date; the partner team needs one to plan the phone calls to the 40 largest.
- example: The partner team sends the notice in the first week after the PRD is signed and no later than 17 February 2027; the handling goes live no earlier than 14 days after every active restaurant was notified and no later than 3 March 2027.
- recommendation: A — Only A keeps both the 14-day promise and four live weeks inside 31 March. B and C each give up one line of the objective.
- rests-on: restaurants get 14 days' written notice [observed: intake § Context, Tiffin gives the partner 14 days' written notice before changing how orders reach the partner or how the partner must handle them.]; the target date is 31 March 2027 [observed: intake § Context, Tiffin's year runs from April to March, so "year end" in its targets is 31 March 2027.]; the partner team can notify every active restaurant in that time [assumed: ASM-11]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Notice goes out in the first week after the PRD is signed, in parallel with the build; go-live is the later of the end of the build and 14 days after every restaurant was notified; latest notice 17 February 2027, latest go-live 3 March 2027 | Notice and build run together; the four live weeks fit before 31 March | The notice names a date before the build is certain, so a slip means a corrected notice |
| **B** | Notice starts only when the build is done | The date is certain | 14 more days; four live weeks no longer fit before 31 March 2027 |
| **C** | Move the target date | No pressure on the notice | Changes the objective's measure date; goes back to the outline |

- raiser: product-manager
- blocks: true
- kind: scope
- answer: A — The notice goes out in the first week after the PRD is signed, in parallel with the build, no later than 17 February 2027; go-live is the later of the end of the build and 14 days after every restaurant was notified, no later than 3 March 2027. Decided by the PM: it is the only option that keeps both the 14-day promise and four live weeks inside 31 March 2027.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-02, R1

## Q3 — What a support cancel before the deadline makes of the order · round 1, 3 of 14

- question: When support cancels an order for "restaurant told us by phone" or "restaurant closed" before the 8 minutes are up, which status does the order take and what does the customer read?
- scenario: requirement REQ-14 lets support cancel before the deadline for those two reasons, and journey JRN-03 moves the order to STA-04 (cancelled-no-answer, "the restaurant did not answer in time"), and message MSG-04 tells the customer "did not answer in time". But the restaurant did answer (it phoned), or it was closed. The status would be untrue when shown, against objective line OBJ-03 and customer terms C3, and STA-04 would mean two things.
- example: Before the deadline support can accept or reject for the restaurant; a restaurant that told support by phone it cannot take the order, or is closed, is a reject and the customer sees declined (MSG-03). Support cancels only at or after the deadline, and that order is cancelled-no-answer.
- recommendation: A — It keeps the four statuses the outline settled and every status true when shown. B and C each need a new status or a less true message.
- rests-on: the four states and their meanings [observed: outline Q5 answer]; each status is true when shown [observed: intake § Context, each status is true when we show it]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Before the deadline support can accept or reject only; "restaurant told us by phone" or "restaurant closed" is a reject, so the order becomes declined (domain state STA-03, message MSG-03). Support's cancel is allowed only at or after the deadline, giving STA-04 | Every status keeps one meaning and is true when shown; no new status | Support loses a cancel before the deadline; the reasons list becomes reject reasons |
| **B** | Add a fifth status "cancelled by restaurant request" with its own message | Exact wording for the customer | A new status for the first release and for restaurants; the outline settled four |
| **C** | Keep STA-04 and change MSG-04 to say "we cancelled your order" without a reason | Fewest edits | The customer is told less than is true; hides who answered |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Before the deadline support can accept or reject for the restaurant; a restaurant that told support by phone it cannot take the order, or is closed, is a reject and the customer sees declined (MSG-03). Support cancels only at or after the deadline, and that order is cancelled-no-answer. Decided by the PM: keeps four statuses, each true when shown.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R17, H1, V4

## Q4 — A customer cancelling their own waiting order · round 1, 4 of 14

- question: Does this item cover a customer cancelling their own order while it waits: cut, later, or bring in?
- scenario: The outline names the customer as someone who waits and is told, and nothing else. A customer who orders by mistake may cancel while the clock runs, which would be a third party answering the same order as the restaurant and Tiffin (requirement REQ-08, requirement REQ-09, journey JRN-07). Whether the app allows it today is not known from these papers.
- example: This item does not add or change a customer's own cancel. Whatever the customer can do today, if it ends the waiting order it is one of the answers under the one-winner rule (REQ-08), recorded with who and why, and the customer sees the winner's status.
- recommendation: A — The first release is already full at 4 weeks and A keeps the outline's scope, while the one-winner rule keeps objective line OBJ-02 true if the case exists.
- rests-on: the budget is 4 weeks and SCP-05 flexes first [observed: outline Q1 answer]; a customer can cancel a waiting order today [assumed: ASM-02]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not change what a customer can do today; if they can cancel today, it counts as an answer under REQ-08's one-winner rule | Scope unchanged; one rule for any answer | The customer-cancel case is unspecified until the impact map shows if it exists |
| **B** | Later: a separate item decides it | Named and kept | Same as A in this release |
| **C** | Bring in: specify the customer's cancel, its message and its record | Complete answer story | New surface in a 4-week budget; the first release must cover scope item SCP-01 to scope item SCP-04 and scope item SCP-06 |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Cut: this item does not add or change a customer's own cancel. Whatever the customer can do today, if it ends the waiting order it is one of the answers under the one-winner rule (REQ-08), recorded with who and why. Decided by the PM: the first release is full at 4 weeks.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R12, R18

## Q5 — Where the customer's charge fires · round 1, 5 of 14

- question: Tech Lead, from the code: does the customer's charge fire at the moment the restaurant accepts, and can a cancel follow a charge today?
- scenario: The shape fails if a charged order can show as cancelled (the kill line). Requirements REQ-08 and REQ-09 and objective line OBJ-02 rest on where the charge fires. The outline records that accept and cancel can both succeed and that a cancel is allowed after accept (MAN-3360) but not where the charge happens. The kill assumption is asked now, since a refutation reshapes the PRD.
- example: Confirmed by the Tech Lead: the charge fires only on accept (orders/routes accept path) and a cancel after accept can be refused by the order's state.
- recommendation: A — Settling it now costs one yes or no and protects the whole shape; carrying it risks wasted work if it is false.
- rests-on: a cancel is allowed after accept and both can succeed [observed: outline Q3, MAN-3360]; where the charge fires [none: ASM-01]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the charge fires on accept, in one place, and a guard on the order's state can stop a cancel after it | Requirements REQ-08 and REQ-09 stand as written | Relies on the Tech Lead's reading of the code | confirmed |
| **B** | Refuted: the charge fires elsewhere or in more than one place, so a cancel can follow a charge | Found before the build | Reshape: OBJ-02 needs a different guard, scope and appetite may change | refuted |
| **C** | Carried to the impact map with if false: the order store guards it | No wait | The shape may be built on a fact that kills it; work before the check is lost | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Carried to the impact map, owned by the Tech Lead, with if false: the order store guards it. The Tech Lead checked the code (MAN-3364): cancel() accepts orders in PLACED or ACCEPTED (tiffin-orders/app/routes.py:53-55), so today a cancel can follow an accept, and no charge code was found in the five indexed repos, so where the charge fires is unconfirmed. REQ-08 and REQ-09 therefore add a guard the build must make, and the impact map must find where the charge fires; if a cancel can follow a charge, the order store guards it (OBJ-02). Decided by the PM.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-01, R8
- asked-to: tech-lead
- evidence: none

## Q6 — Whether lost new-order events explain today's unanswered orders · round 1, 6 of 14

- question: Tech Lead, from the code: can a new-order event be lost before it reaches the restaurant's tablet today, so that some of the 2% unanswered orders never reached the restaurant?
- scenario: If it can, the clock would cancel orders the restaurant never saw. The accept rate would fall toward the 94% guardrail and the restaurant would be blamed. The candidate's default says the record must say so and that the no-penalty requirement REQ-07 must not count it, which REQ-07 does not yet say.
- example: Confirmed by the Tech Lead: the new-order event is sent once and is not retried (orders/events), so a lost event leaves the order waiting without the restaurant seeing it.
- recommendation: B — The answer is a yes or no from the code; settling it now fixes REQ-07 either way, and the guardrail is on the 94% accept rate.
- rests-on: about 2% of orders are unanswered [observed: intake § Context, About 2% of orders are still unanswered 10 minutes after they were placed]; the accept rate is 94% [observed: intake § Context, The restaurant accept rate is 94%]; whether an event is lost [none: ASM-03]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: events can be lost today and explain part of the 2% | Revise adds a cancel reason "the order did not reach the restaurant" and excludes it from the restaurant's record (REQ-07) | One more reason and a count to build | confirmed |
| **B** | Refuted: no new-order event is lost today; unanswered orders reached the restaurant | Requirements stand as written | None | refuted |
| **C** | Carried to the impact map with if false: the accept rate falls and the restaurant is blamed | No wait | The guardrail may break after release | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed by the Tech Lead (MAN-3364): a new-order event can be lost today. place() publishes order.placed once with no retry (tiffin-orders/app/routes.py:25-31); Bus.send only appends to an in-memory list (tiffin-orders/app/bus.py:7-8); the tablet queue is in memory (tiffin-restaurants/app/subscriber.py:4-9). Caveat: the bus may be a stub and production may run a real broker.
- answered-by: tech-lead
- round: 1
- applies-to: 1
- targets: ASM-03, R8
- asked-to: tech-lead
- evidence: none
- checked-by: Tech Lead, tiffin-orders/app/routes.py:25-31, tiffin-orders/app/bus.py:7-8, tiffin-restaurants/app/subscriber.py:4-9 (MAN-3364)

## Q7 — Support recording a restaurant's phoned answer · round 1, 7 of 14

- question: Legal Adviser: may support's recording of a restaurant's phoned accept or reject count as the restaurant's own answer under customer terms C1 and C2?
- scenario: Requirement REQ-14 lets support accept for a restaurant, which charges the customer. If it does not count as the restaurant's own accept, a customer is charged for an order the restaurant did not accept.
- example: Support may accept or reject on a restaurant's phoned answer; it counts as the restaurant's own answer under C1 and C2.
- recommendation: A — The Legal Adviser owns this fact; the PRD is written to it, so a yes closes it now.
- rests-on: an order is a request until the restaurant accepts [observed: intake § Context, An order is a request until the restaurant accepts it.]; the customer is charged on acceptance [observed: intake § Context, The customer is charged on acceptance; nothing is charged or held before]; whether support's record counts [none: ASM-07]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: it counts as the restaurant's accept or reject | Requirements stand as written | Depends on the Legal Adviser's reading | confirmed |
| **B** | Refuted: it does not; support may only reject or cancel and accepting is left to the restaurant | Found before the build | The requirement changes to the default | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed by the Legal Adviser (MAN-3365) with conditions: support may record an accept or reject the restaurant actually phoned in; support never accepts for a restaurant that gave no answer; the order record notes who at the restaurant said it, when, by phone, and that support entered it.
- answered-by: legal-adviser
- round: 1
- applies-to: 1
- targets: ASM-07, R8
- asked-to: legal-adviser
- evidence: none
- checked-by: Legal Adviser, customer terms C1 and C2 (graph summaries, wording to be checked against the source) (MAN-3365)

## Q8 — What the waiting message may say · round 1, 8 of 14

- question: Legal Adviser: may the waiting message say Tiffin cancels an order the restaurant does not answer, without promising a time, under customer terms C3?
- scenario: Message MSG-01 tells the customer "If they do not answer, we cancel the order and tell you". A message that overstates a promise is a legal risk, and requirement REQ-10 asks legal to review the wording.
- example: The waiting message says Tiffin cancels an order the restaurant does not answer and gives no time.
- recommendation: A — The Legal Adviser owns this fact; the PRD is written to it, so a yes closes it now.
- rests-on: each status is true when shown and no delivery time is promised [observed: intake § Context, we do not promise a delivery time we cannot keep]; whether the sentence is a promise [none: ASM-08]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the sentence may be said as written | Requirements stand as written | Depends on the Legal Adviser's reading | confirmed |
| **B** | Refuted: it may not; the wording is cut to "waiting for the restaurant" | Found before the build | The requirement changes to the default | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed by the Legal Adviser (MAN-3365) with conditions: "If they do not answer, we cancel the order and tell you" is allowed with no time promised, only if Tiffin always cancels and tells the customer for every unanswered order; otherwise the wording is "waiting for the restaurant". The CEO decides changes to customer promises, so the wording needs their confirmation.
- answered-by: legal-adviser
- round: 1
- applies-to: 1
- targets: ASM-08, R8
- asked-to: legal-adviser
- evidence: none
- checked-by: Legal Adviser, customer terms C3, C4 and partner agreement P3 (MAN-3365)

## Q9 — Counting the 8 minutes from the placed time · round 1, 9 of 14

- question: Legal Adviser: may the restaurant's 8 minutes under partner agreement P2, "of receiving it", be counted from the time the order was placed?
- scenario: Requirements REQ-01 and REQ-05 start the clock at placement so that the 10-minute line holds. If the agreement means receipt by the restaurant, the clock starts later and the 10-minute line holds only if receipt is within 2 minutes.
- example: The 8 minutes run from the time the order was placed.
- recommendation: A — The Legal Adviser owns this fact; the PRD is written to it, so a yes closes it now.
- rests-on: the partner has 8 minutes of receiving it [observed: intake § Context, The partner accepts or rejects each order within 8 minutes of receiving it during its opening hours.]; whether placed time counts [none: ASM-09]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: placed time may be the start | Requirements stand as written | Depends on the Legal Adviser's reading | confirmed |
| **B** | Refuted: the clock starts at receipt, so the 10-minute line holds only when receipt is within 2 minutes | Found before the build | The requirement changes to the default | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — Refuted by the Legal Adviser (MAN-3365): partner agreement P2 says "within 8 minutes of receiving it", so the restaurant's clock runs from receipt, not placement. Tiffin may count from placement for its own clock and its 10-minute measure, but anything the restaurant sees or is held to must run from receipt; engineering must confirm a receipt time is recorded.
- answered-by: legal-adviser
- round: 1
- applies-to: 1
- targets: ASM-09, R8
- asked-to: legal-adviser
- evidence: none
- checked-by: Legal Adviser, partner agreement P2, P3 (MAN-3365)

## Q10 — Whether the announcement and email are written notice · round 1, 10 of 14

- question: Legal Adviser: is an announcement in the partner app plus an email, with a phone call to the 40 largest, written notice under partner agreement P4?
- scenario: Requirement REQ-18 relies on it for the 14-day notice and objective line OBJ-04. If it is not enough, another written form is added before go-live.
- example: Restaurants are given written notice by an announcement in the partner app plus an email at least 14 days before, the 40 largest also by phone.
- recommendation: A — The Legal Adviser owns this fact; the PRD is written to it, so a yes closes it now.
- rests-on: 14 days' written notice is required [observed: intake § Context, Tiffin gives the partner 14 days' written notice before changing how orders reach the partner or how the partner must handle them.]; restaurants are told by announcement and email [observed: intake § Context, Restaurants are told of changes by an announcement in the partner app plus an email]; whether it is written notice [none: ASM-10]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: that is written notice | Requirements stand as written | Depends on the Legal Adviser's reading | confirmed |
| **B** | Refuted: it is not; another written form is added | Found before the build | The requirement changes to the default | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed by the Legal Adviser (MAN-3365) with conditions: the email, sent to each partner's address on file at least 14 days before go-live, is the legal notice; it is logged for every partner and bounces are chased; the new handling is not applied to a partner before 14 days after its email. The app announcement is supporting and the phone call to the 40 largest is a courtesy; neither counts as notice. The agreement does not define written notice, so check its notices clause.
- answered-by: legal-adviser
- round: 1
- applies-to: 1
- targets: ASM-10, R8
- asked-to: legal-adviser
- evidence: none
- checked-by: Legal Adviser, partner agreement P4 (MAN-3365)

## Q11 — Whether the partner team can notify every restaurant in time · round 1, 11 of 14

- question: Business Owner (partner team): can the partner team notify every active restaurant, phone the 40 largest and log it within the time before go-live?
- scenario: Requirement REQ-18 holds the handling until every active restaurant was notified 14 days earlier. If the team cannot, go-live moves later and the 31 March 2027 target is at risk.
- example: The partner team can notify about 300 active restaurants by announcement and email and phone the 40 largest within a week of sign-off.
- recommendation: A — The Business Owner owns this fact; the PRD is written to it, so a yes closes it now.
- rests-on: the partner team has 6 people and phones the 40 largest [observed: intake § Context, Partner team: 6 people; tells restaurants about changes and phones the 40 largest partners.]; the time needed [none: ASM-11]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: it can, in the first week after sign-off | Requirements stand as written | Depends on the Business Owner's reading | confirmed |
| **B** | Refuted: it cannot in that time; go-live moves later | Found before the build | The requirement changes to the default | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: The Business Owner could not confirm from the business graph (MAN-3366): the partner team has 6 people and phones the 40 largest, but call capacity in the signing week and how delivery is logged are not held. Their view is that a week is probably enough. The partner team lead brings the answer.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-11, R8
- asked-to: business-owner
- evidence: none
- brought-by: partner team lead, by the PRD gate

## Q12 — Three code facts no decision rests on: carry them · round 1, 12 of 14

- question: Tech Lead: are the three code facts confirmed, refuted, or carried to the impact map? They are who owns the tablet app and whether it can be changed (assumption ASM-02), the format and time zone of opening hours (assumption ASM-04), and whether a customer message channel exists (assumption ASM-05).
- scenario: No decision of this PRD rests on them: the nudge may flex, the unreadable-hours fallback (requirement REQ-20) already covers the hours format, and the app status is the minimum for the customer message. The impact map reads the code and closes each; carrying them costs no wait.
- example: ASM-02, ASM-04 and ASM-05 are code facts carried to the impact map, owned by the Tech Lead, each with the default the PRD states if false.
- recommendation: C — None of the three changes the shape or a requirement, and each has a default that keeps the objective.
- rests-on: the nudge may flex [observed: outline Q2 answer]; the tablet app's owner [none: ASM-02]; the hours format [none: ASM-04]; a message channel [assumed: ASM-05]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the Tech Lead checked the code and each holds as written | Facts known before the build | A wait for a check that no decision needs | confirmed |
| **B** | Refuted: the Tech Lead checked and at least one is false | The default applies at once | The nudge drops out, or the fallback or app status stands | refuted |
| **C** | Carried to the impact map with if false: ASM-02 drops the nudge, ASM-04 means the fallback applies to every restaurant, ASM-05 leaves the app status only | No wait; each has a default that keeps the objective | The fact is checked after the PRD is signed | carried |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — Carried to the impact map: ASM-02, ASM-04 and ASM-05 are code facts, owned by the Tech Lead, each with the default the PRD states if false. Decided by the PM: none changes the shape.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-02, ASM-04, ASM-05, R8
- item-closes: ASM-02=carried, ASM-04=carried, ASM-05=carried
- asked-to: tech-lead
- evidence: ASM-02=none, ASM-04=none, ASM-05=assumed

## Q13 — Does the restaurant nudge stay in on a bet · round 1, 13 of 14

- question: Is the nudge (a reminder to the restaurant while an order waits) kept on the bet that a nudged restaurant answers sooner, with a release signal that shows it wrong?
- scenario: Requirement REQ-16 sends a reminder at 3 and 6 minutes. Only real use shows whether a nudged restaurant answers sooner; the nudge may flex and the clock answers anyway.
- example: A restaurant that is nudged answers sooner. This is a bet, shown false by fewer than 20% of nudged orders answered within 2 minutes after a nudge, at release.
- recommendation: A — The nudge may flex, costs little to leave in, and the signal ends the doubt; the clock still answers every order either way.
- rests-on: the nudge may flex [observed: outline Q2 answer]; a nudged restaurant answers sooner [assumed: ASM-06]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept the bet, shown false by fewer than 20% of nudged orders answered within 2 minutes after a nudge, checked at release | Keeps the nudge; a clear signal | A nudge that does nothing is built for a release | accepted-risk |
| **B** | Drop the nudge now | Smaller release | Loses a possible gain in accept rate and answer time | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accept the bet: a restaurant that is nudged answers sooner, shown false by fewer than 20% of nudged orders answered within 2 minutes after a nudge, checked at release. Decided by the PM: the nudge may flex and the clock answers anyway.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-06, R8
- evidence: assumed

## Q14 — The customer message channel beyond the app status · round 1, 14 of 14

- question: Does the first release send the customer a message beyond the app status, and which?
- scenario: The outline accepted a service message to the customer but left the channel to this PRD. Requirement REQ-11 tells the customer within 60 seconds. Whether a channel exists is assumption ASM-05, carried to the impact map; the answer sets the default the spec uses.
- example: The customer sees the final answer in the app status within 60 seconds; if a message channel already exists, the same answer is sent once as a service message, not marketing.
- recommendation: A — It keeps the budget and the objective's "told" line through the app status, and it is cheap to change later.
- rests-on: a message about the order's answer is a service message [observed: intake § Context, A message telling the customer about their order's answer is a service message, not marketing.]; a channel exists [assumed: ASM-05]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | App status only; a message channel only if one exists today | No new channel to build; a service message under a channel that exists | The customer who does not open the app learns late |
| **B** | Require a message channel (a push or a text) in the first release | Customer learns at once | May not exist and cannot be built in 4 weeks; breaks the appetite |

- raiser: product-manager
- blocks: false
- kind: user-visible
- answer: A — App status only; a message channel only if one exists today. Decided by the PM: it keeps the budget and the objective's told line.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-03, R9

## Q15 — Is the time the restaurant received an order recorded today · round 2, 1 of 3

- question: Tech Lead: for assumption ASM-12, does the code today record the time the restaurant received each new order, as a value that can be read back (yes or no, citing the file)?
- scenario: The restaurant's 8 minutes run from receipt (partner agreement P2, decision PDC-28). Requirements REQ-01, REQ-02, REQ-05 and REQ-25 count from that time. If no receipt time is recorded, the build adds one, or no restaurant can be held to a deadline and every cancel is Tiffin's own 9-minute limit. The decision to count from receipt rests on it, and nobody has checked it (assumption ASM-12, evidence none).
- example: The Tech Lead confirms from the code that the tablet's receipt of a new order is stored with the order, so the restaurant's 8 minutes can be counted from it.
- recommendation: A — The Tech Lead owns this fact and can read it from the code now, so a yes closes it and the requirements stand. Only a no changes what we build.
- rests-on: the restaurant's 8 minutes run from receipt [observed: Q9]; a receipt time is recorded today [none: ASM-12]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: a receipt time is recorded today, citing the file | Requirements REQ-01, REQ-02, REQ-05 and REQ-25 stand as written | Depends on the Tech Lead's reading of the code | confirmed |
| **B** | Refuted: no receipt time is recorded today | Found before the build; the PRD can say the build adds it, or fall to its default | REQ-01 and REQ-05 change to the default: every cancel is Tiffin's 9-minute limit and counts nothing against the restaurant | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — Refuted by the Tech Lead from the code (MAN-3369): the order stores only placed_at; the new-order event and the restaurant's tablet list carry no receipt time, and a search for received, acknowledged and seen terms found nothing. The build would add a received_at on the order, set once on first receipt, by a call from the restaurant service to the orders service; setting it only in the subscriber would not survive a restart.
- answered-by: tech-lead
- round: 2
- applies-to: 1
- targets: ASM-12, R8
- asked-to: tech-lead
- evidence: none
- checked-by: Tech Lead, tiffin-orders app/routes.py and app/events.py, tiffin-restaurants app/subscriber.py and app/store.py (MAN-3369)

## Q16 — May the restaurant be shown Tiffin's own 9-minute limit · round 2, 2 of 3

- question: Legal Adviser: for assumption ASM-13, does showing the restaurant that Tiffin also cancels at 9 minutes after placement, with no penalty, hold it to less than the 8 minutes of receiving the order that partner agreement P2 gives it?
- scenario: The shape cancels at the earliest of the restaurant's 8 minutes from receipt, Tiffin's 9 minutes after placement, and closing time (decision PDC-28). The notice (requirement REQ-19), the reminders (requirement REQ-16, message MSG-09) and the restaurant's tablet message (message MSG-06) tell the restaurant that limit. If showing it holds the restaurant to less than its 8 minutes, the restaurant is shown only its own 8 minutes, and an order past Tiffin's limit goes to the top of support's list instead of being cancelled (ASM-13, evidence none).
- example: The Legal Adviser confirms from partner agreement P2 and P3 that telling restaurants Tiffin also cancels at 9 minutes after placement, counting nothing against them, does not shorten their 8 minutes from receipt.
- recommendation: A — The Legal Adviser owns this fact and can check it from the agreement now, so a yes closes it and the notice is written once. A no changes the shape's cancel, so it should be found before the notice.
- rests-on: the restaurant's 8 minutes run from receipt [observed: Q9]; showing Tiffin's own limit holds it to no less [none: ASM-13]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: it may be shown, with no penalty, and does not hold the restaurant to less than 8 minutes | Requirements REQ-01, REQ-05, REQ-09, REQ-19, MSG-06 and MSG-09 stand as written | Depends on the Legal Adviser's reading of the agreement | confirmed |
| **B** | Refuted: it may not; the restaurant is shown only its 8 minutes from receipt | Found before the notice goes out | Tiffin's limit is not shown or cancelled on; the 10-minute line holds only when receipt is within about 1 minute | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed by the Legal Adviser (MAN-3370) with conditions: P2 binds only the restaurant and P3 allows the cancel, so showing Tiffin's 9-minute limit does not shorten the 8 minutes. Conditions: only a missed 8 minutes from receipt counts as unanswered; say 'an order cancelled at Tiffin's limit is not counted against you', never a general 'no penalty'; the CEO decides that promise; the tablet shows the cancel time that will really apply, never an 8-minute countdown Tiffin's cancel cuts short; the 14-day notice precedes the automatic cancel; the agreement never defines 'a reasonable time', so a restaurant could argue otherwise, and a counsel-approved reading would firm it up.
- answered-by: legal-adviser
- round: 2
- applies-to: 1
- targets: ASM-13, R8
- asked-to: legal-adviser
- evidence: none
- checked-by: Legal Adviser, partner agreement v3.0 P2, P3, P4 (MAN-3370)

## Q17 — What an order does when the automatic cancel is off · round 2, 3 of 3

- question: Product Manager: when the automatic cancel is off for a restaurant (operations stopped it, requirement REQ-06, or the restaurant was not reached by go-live, requirement REQ-24), is that restaurant's order accepted as outside the 10-minute line, brought back inside it, or is the stop removed?
- scenario: REQ-06 says waiting orders stay waiting and stay in support's list while the cancel is off, and REQ-24 starts every restaurant not reached 14 days earlier with it off. requirement REQ-10 and the waiting-path row say the customer's waiting "never" lasts later than 10 minutes, and objective line OBJ-01 says every order has a final answer by 10 minutes. The paper holds both; at dinner an order of such a restaurant can wait past 10 minutes with only support to answer it.
- example: While the automatic cancel is off for a restaurant, its orders stay waiting in support's list from their deadline, marked "needs an answer now" (MSG-13), and are counted in the 10-minute measure; the waiting message stays true (message MSG-01).
- recommendation: A — It keeps the stop the outline gave operations and the go-live date, and it keeps the measure honest. B puts the 10-minute line back on the 8 people who cannot keep up today.
- rests-on: operations may switch the cancel off [observed: outline decision PDC-02]; a restaurant not reached by go-live starts with the cancel off [observed: REQ-24]; support cannot keep up at dinner [observed: intake § Context, Support team: 25 people, 8 on shift at dinner, working in the console, by phone and by chat.]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept: while the cancel is off, orders of that restaurant stay in the measure and in support's list (marked as running out of time at its deadline, message MSG-13); REQ-10 and the waiting-path row say the waiting ends at the final answer, or stays while the cancel is off for the restaurant | Keeps the stop and the 3 March go-live; the measure stays honest | The 10-minute line is not guaranteed for those restaurants; counts against the 0.5% target |
| **B** | Bring inside: for a restaurant with the cancel off, support is told at 8 minutes and must answer by 9.5 minutes; the order is cancelled by support at the deadline | Every order still has a person answering by 10 minutes | Adds work at dinner for 8 people; the line depends on support keeping up, which is today's problem |
| **C** | Remove the unreached-restaurant start: go-live waits until every active restaurant was emailed 14 days earlier; only operations' stop leaves the line | Only an emergency stop leaves the 10-minute line | Go-live may pass 3 March 2027 and the four live weeks before 31 March |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Accept: while the automatic cancel is off for a restaurant, its orders stay in the 10-minute measure and in support's list, marked 'needs an answer now' (MSG-13) from the deadline; the waiting path says the wait ends at the final answer, or stays while the cancel is off for the restaurant; the waiting message stays true (MSG-01). Decided by the PM: it keeps the stop the outline gave operations and the 3 March go-live, and keeps the measure honest; B would put the 10-minute line back on the 8 people who cannot keep up today.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: R4, V4

## Q18 — Does this item add the restaurant's receipt time · round 2, 4 of 4

- question: Product Manager: assumption ASM-12 is refuted, since no receipt time is recorded today. Does this item add the record of when the restaurant received an order (bring in), or fall back to counting every cancel from placement (cut)?
- scenario: The Tech Lead found (Q15) that only the placed time is stored. The restaurant's 8 minutes run from receipt (partner agreement P2, decision PDC-28), requirement REQ-01 starts them there, and requirement REQ-16 reminds the restaurant 3 and 6 minutes after receipt. The Legal Adviser (Q16) adds that without a receipt time Tiffin cannot show a cancel was within a reasonable time or that an 8-minute miss was real. This is discovered surface in the first release (scope item SCP-01, 4 weeks).
- example: The order record keeps the time the restaurant's tablet first received the order, set once and never moved by a retry; the restaurant's 8 minutes and its reminders count from it.
- recommendation: A — The partner agreement and the reminders both rest on receipt, and the cost is one field set once. B keeps the date but drops the fairness the Legal Adviser's conditions need.
- rests-on: no receipt time is recorded today [observed: Q15]; the restaurant's 8 minutes run from receipt [observed: Q9]; cost is S or M across two repos [observed: Q15]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in: the order keeps the time the restaurant first received it; the restaurant's 8 minutes, the reminders and the count against the restaurant run from it | The restaurant is held only to what P2 says; the Legal Adviser's proof exists | New work across the orders and restaurant services within 4 weeks; the Tech Lead sizes it S or M |
| **B** | Cut: no receipt time; every cancel is Tiffin's 9-minute limit after placement and counts nothing against the restaurant; reminders run from placement | No new record; the 10-minute line is fully held | Restaurants are never counted for a missed 8 minutes; reminders and the later listing review lose their basis |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Bring in: the order keeps the time the restaurant first received it, set once and never moved by a retry; the restaurant's 8 minutes, its reminders and the count against it run from it. Decided by the PM: the partner agreement and the Legal Adviser's conditions rest on receipt, and the cost is one field set once; the impact map sizes it against the 4 weeks.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: ASM-12

## Q19 — Which candidate do you promote · round 3, 1 of 1

- question: Which candidate is promoted: candidate 1, the only one, or a revision first?
- scenario: Candidate 2 is the red team's no-rival record, so candidate 1 is the only candidate and there is nothing to compare. Readiness handed candidate 1 over (round 3, handover yes, no material finding). The Product Manager owns the promote answer; the recommendation is advice.
- example: Candidate 1 is promoted; the red team found no rival, readiness handed it over in round 3, and the fold closes V3 and V5.
- recommendation: A — Candidate 1 is the only candidate and meets every line of the objective; the two findings are wording and belong to the fold. Another round would settle nothing new.
- rests-on: candidate 2 is the no-rival record [observed: docs/prd/INIT-TIF-005/2.md red_team verdict]; readiness handed candidate 1 over [observed: docs/readiness/INIT-TIF-005/report.md, round 3]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1 | Readiness passed it; the red team found no rival with another shape; the objective is carried word for word | The two should-fix findings (V3: requirement REQ-24 says "tells me"; V5: bare question numbers) wait for the fold |
| **B** | Revise candidate 1 first | The two wording findings are fixed before promotion | Another round for findings readiness judged should-fix, not blocking |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — Promote candidate 1. Decided by the PM: it is the only candidate, readiness handed it over in round 3 with no material finding, the red team found no rival, and the two should-fix findings go to the fold.
- answered-by: owner
- round: 3
- applies-to: 1, 2
- targets: E1
