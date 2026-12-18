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

# Decisions — INIT-TIF-009

- status: awaiting-owner
- cycle: 1
- checked-at: 2026-12-18T11:26:20Z

## Q1 — This item has more owner decisions than one packet holds: do we cut it to a smaller phase? · round 1, 1 of 28

- question: The packet carries 27 decisions answered for you by the Product Lead acting, more than the cap of 5 for one packet. Do we decide them as they stand, or cut the phase to something smaller first?
- scenario: Every owner decision of INIT-TIF-009 so far was answered by the Product Lead acting for you (outline Q1 to Q8, readiness Q1 to Q16, and this round's open question OPQ-01, open question OPQ-02 and promote answer). All of them are provisional until you decide them here. 27 in one packet means the item is too big for one decision. Both candidates are handover yes, so this is about the phase, not about quality. The Product Lead provisionally promoted candidate 1 (support queue, 3 repos, 1 wave).
- example: Smaller phase: INIT-TIF-009 ships CAP-01 and CAP-04 now. The support queue and support accept or cancel (capabilities CAP-02 and CAP-03) are a later initiative, ranked above push or SMS. Customers see waiting, then yes or no, and the PM measures how many orders go unanswered before the queue is built.
- recommendation: A — A — the contract treats more than 5 owner decisions in one packet as the signal that the phase is too big, and A removes the exposure and rule-change decisions.
- rests-on: 27 acting answers are waiting in this packet [observed: this packet]; the decision_packet cap is 5 [observed: delivery-contract.yaml]; a customer status without a queue still helps the customer [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Smaller phase: ship CAP-01 (the order records when and by whom it was answered) and CAP-04 (the customer sees waiting with elapsed wait, then yes or no) first; the support queue and support accept or cancel (capability CAP-02, capability CAP-03) move to the Later list as a second initiative. | Fewer decisions to carry (no support exposure, no one-answer rule change, assumption ASM-03 not needed); measures the real size of the pain before the queue is built; fits well inside 1 wave | The customer still waits when a restaurant says nothing; support keeps phoning; the brief's in-scope line 'support stepping in from the console' waits; the job is only partly done |
| **B** | Keep the phase as promoted (candidate 1 or the one you pick); decide all 27 entries here in order, roots first. | Nothing is dropped; the whole job ships in 1 wave; most entries are accepted risks you may simply confirm | A long packet to read; most entries rest on assumptions no one has measured; a send-back costs a cycle (limit 2) |
| **C** | Switch to candidate 2 (no support queue, 2 repos, 1 wave) and decide the packet for that shape. | Smallest build; drops the console and ASM-03 | Leans on unchecked code facts (assumptions ASM-17 and ASM-18) and a bet (assumption ASM-16); a restaurant may cook a cancelled order; rollback not clean; a change of the Product Lead's promote answer |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: 
- round: 1
- applies-to: 1,2
- from: decision-packet Q1
- provisional: none given: raised by this packet for the owner only; the Product Manager recommends A
- actor: claude-code
- actor-type: agent

## Q2 — Which items are in, out and later, so the initiative fits 3 repos and 1 wave? · round 1, 2 of 28

- question: Which items are in, out and later, so the initiative fits 3 repos and 1 wave?
- scenario: The brief lists its scope in prose, not as items. Items proposed: SCP-01 record answer time and who answered; scope item SCP-02 console queue of unanswered orders; scope item SCP-03 support accepts or cancels from the queue with a reason; scope item SCP-04 customer sees waiting, yes or no.
- example: Scope: SCP-01..SCP-04 now. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking, reopening a cancelled order. Later: automatic decline on a deadline, push or SMS for customers who closed the app, tablet reminders. Fit: phased.
- recommendation: A — A - stays in 1 wave and every item is useful alone.
- rests-on: No push or SMS code in the six repos [observed: Tech Lead, MAN-2572]; a notification channel exists outside these repos [assumed]; customers return to the app while they wait [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept the list as proposed, fit phased. | Fits 1 wave; each item useful alone | A customer who closes the app learns nothing until push or SMS ships |
| **B** | Accept A and pull push or SMS into scope. | Closes the biggest customer gap | Adds an L and raises the budget to 2 waves |
| **C** | Only SCP-01..03 (support side). | Smallest | Customer still not told, against the brief's intent |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: 
- round: 1
- applies-to: 1
- from: outline Q4
- provisional: A - accepted as proposed, fit phased. Later, in order: automatic decline on a deadline; push or SMS; tablet reminders. Condition: SCP-01 data must show how many orders are answered or cancelled after the customer has left the app, which decides whether push or SMS moves up. (Product Lead, answered by: acting, MAN-2576)

## Q3 — Restaurant staff meet an order support already answered · round 1, 3 of 28

- question: When support accepts or cancels a silent order and the restaurant staff then answer it on the tablet, what happens to the restaurant's answer and what are they told?
- scenario: requirement REQ-04 says the first answer stands and "the second person is told", but the only message (message MSG-02) is for support. A restaurant that answers a minute after support's cancel would have its tap refused by the orders service, and the tablet (outside the three repos, not changed here) shows whatever it shows today. Restaurant staff are an actor the shape affects; the PRD names them only as "affected".
- example: "If restaurant staff answer an order support already answered, the orders service keeps the first answer and refuses the second with a distinguishable response (requirement REQ-04). What the restaurant's tablet shows is unchanged and not covered here; a restaurant may see an unexplained error and cook an order support cancelled. It is a known gap, first among tablet items in Later."
- recommendation: B — B — The job is the customer's clear answer, and a tablet change is a fourth repo outside the budget, so the gap is named and queued rather than absorbed.
- rests-on: the tablet client is not in tiffin-orders, tiffin-console or tiffin-customer-app [observed: docs/prd/INIT-TIF-009/1.md seams]; what the tablet shows on a refused answer today [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: restaurant-side messaging is not this item. The orders service refuses the second answer (first answer wins); the PRD says the tablet shows whatever it shows today. | Stays 3 repos, 1 wave | A restaurant may see a confusing error and cook an order support cancelled |
| **B** | Later: as A now, and name "tablet told when support already answered" first among tablet items in Later. | Same cost as A; the gap is tracked | Same restaurant confusion until it ships |
| **C** | Bring in: a new message for restaurant staff (message MSG-12) and the tablet repo; 4 repos, wave count unsized. | Closes the gap | Raises the budget by an unsized repo; goes back to the outline |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q1
- provisional: B — Later. The orders service keeps the first answer and refuses the second with a clear, distinguishable response; the tablet is unchanged and not covered; "tablet told when support already answered" goes first among tablet items in Later. The PRD says plainly a restaurant may see an unexplained error and may cook an order support cancelled, and labels what the tablet shows today as assumed. The Tech Lead settles ASM-10 before the gate.

## Q4 — Support accepts, then the restaurant rejects: which answer stands? · round 1, 4 of 28

- question: When support has accepted a silent order for a restaurant and the restaurant then taps reject, which answer stands, and what does the customer see?
- scenario: requirement REQ-04 and contract CTR-01 say the first answer stands and a second is refused. The Tech Lead read the code (Q7): that holds only for three cases. The orders service allows cancel from placed or accepted (tiffin-orders app/routes.py:55), so after a support accept, a restaurant reject succeeds and the customer, told yes, is later told no. It is a user-visible outcome and a rule in tiffin-orders (inside the 3-repo budget), so it blocks.
- example: "Once an order has an answer, any later answer is refused by the orders service and the first stands: support accepts, then a restaurant reject changes nothing. A restaurant that cannot make the order must phone support; a tablet message for that is first among tablet items in Later. The restaurant sees the same unexplained error."
- recommendation: A — A — The job is one clear answer for the customer, and A makes REQ-04 true everywhere for a small change inside the budget; B contradicts the job and C adds a rule the pain does not need.
- rests-on: the orders service allows cancel from accepted [observed: tiffin-orders app/routes.py:55, Tech Lead, Q7]; the change fits inside tiffin-orders and 1 wave [assumed]; how often a restaurant rejects after a support accept [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | One answer per order: once an order is accepted or cancelled, any later accept, reject or cancel is refused and the first stands. | The customer never gets yes then no; REQ-04 and CTR-01 are true as written; the success count stays clean | Changes the orders service's cancel rule (a small task, in budget); a restaurant cannot withdraw a support-accepted order through the tablet until the Later tablet item |
| **B** | Keep today's rule: accept can still be cancelled; the customer may see yes, then no. | No change to the orders service; a restaurant can always withdraw | The opposite of the job; the answer time and success count become ambiguous |
| **C** | Limit the exception: a reject cancels an accept only when the accept was the restaurant's own. | Restaurant keeps its own right to withdraw; support's accept is final | Two rules and a who-answered check on every cancel; a larger task than A |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q8
- provisional: A — One answer per order. Once support or the restaurant has accepted or cancelled, the orders service refuses any later accept, reject or cancel and the first answer stands; REQ-04 and CTR-01 stay as written. A restaurant that cannot make a support-accepted order cannot say so through the tablet and must phone support; a tablet message for that case goes first among the Later tablet items, and the restaurant sees the same unexplained error. Revise adds an orders-service task so a cancel or reject after any answer gets the same refusal. Assumed: the change fits in tiffin-orders and one wave (Tech Lead sizes it). The owner should know at the merge that restaurants have no tablet way to withdraw an accepted order until the Later item ships.

## Q5 — What happens to support's console accept and cancel once the deadline has answered? · round 1, 5 of 28

- question: In candidate 2, what happens to support's existing accept and cancel in the console once the deadline has answered an order (open question OPQ-02)?
- scenario: Candidate 2 reads an unanswered order as cancelled after 10 minutes. The console (tiffin-console, not changed by candidate 2) still lets support accept or cancel; the one-answer rule refuses it and the console shows whatever it shows for a refused answer. A clear console message would add a third repo. The Product Lead answered B acting for you in MAN-2611; it could not be logged in questions.md at the round cap. It does not apply if candidate 1 is promoted.
- example: Support's existing accept and cancel in the console are refused once the deadline has answered an order. A clear console message is a later item, not built in this phase. Open question OPQ-02 closes.
- recommendation: B — B — states the gap without growing the budget; C costs a third repo for a rare case.
- rests-on: the console already has accept and cancel [observed: service catalogue]; what the console shows for a refused answer today [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: nothing; the console shows whatever it shows today. | No cost | Support may be confused by an unexplained refusal; nobody owns it |
| **B** | Later: a clear console message is a named item in the PRD's Later list. | Budget holds; the gap is written down | Support sees the unexplained refusal until it ships |
| **C** | Bring in: tiffin-console becomes a third repo; budget raised to 3 repos. | Clear message from day one | Removes candidate 2's main advantage; budget goes back to the outline |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: 
- round: 1
- applies-to: 2
- from: readiness Q18
- provisional: B — Later. A clear console message goes in the PRD's Later list and is not built in candidate 2; until it ships, support sees the unexplained refusal. Product Lead, acting, MAN-2611.

## Q6 — How big may this item get, in repos and waves, before a shape is chosen? · round 1, 6 of 28

- question: How big may this item get, in repos and waves, before a shape is chosen?
- scenario: Appetite held at small, about 1 wave (Q1). The Tech Lead sized shapes: deadline with automatic decline 4 repos about 5.5 M; support-first queue plus customer status 3 repos about 3 M; customer status only 1 repo about 1 M (MAN-2572; a wave is about 6 M, a stated guess).
- example: Budget: 3 repos (orders, console, customer-app), 1 wave, within the small appetite. Shapes needing a scheduler or the restaurant tablet are later.
- recommendation: B — B - the smallest budget that does the whole job and fits the small appetite.
- rests-on: Sizes come from reading the code, no tests exist [observed: Tech Lead, MAN-2572]; a wave is about 6 M [assumed]; appetite small [observed: Q1]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 1 repo, 1 wave (fits only customer status only). | Smallest, fastest | Silence stays unsolved |
| **B** | 3 repos, 1 wave (fits the support-first queue and customer status). | Fits the small appetite; covers the whole job | Silence is handled by support, not automatically |
| **C** | 4 repos, 2 waves (fits the deadline shape; raises appetite to medium). | Silent restaurants get an automatic outcome | Doubles the budget on an unmeasured problem |

- raiser: product-manager
- blocks: true
- kind: budget
- answer: 
- round: 1
- applies-to: 1
- from: outline Q3
- provisional: B - 3 repos (orders, console, customer-app), 1 wave, within the small appetite. Automatic decline and tablet or scheduler work wait for a later initiative. (Product Lead, answered by: acting, MAN-2575)

## Q7 — Which way of doing the job do we build, inside 3 repos and 1 wave? · round 1, 7 of 28

- question: Which way of doing the job do we build, inside 3 repos and 1 wave?
- scenario: One job, so no bundle. Shapes: support-first queue plus customer status (3 repos, about 3 M); customer status only (1 repo, about 1 M); no-build; deadline with automatic decline (4 repos, 2 waves, not inside this budget).
- example: Shape chosen: support-first queue plus customer status (orders, console, customer-app, 1 wave). Not chosen: customer status only (leaves a silent restaurant unsolved); no-build (support cannot keep up); automatic decline on a deadline (4 repos and 2 waves, a scheduler and the tablet client; first in the later list).
- recommendation: A — A - the only shape inside the budget that does the whole job.
- rests-on: Sizes from reading the code, no tests [observed: Tech Lead, MAN-2572]; support can work a queue faster than phoning blind [assumed]; a wave is about 6 M [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Support-first queue plus customer status. | Covers the whole job inside the budget; builds the answer-time data | Silence is resolved by people; a queue can grow at a busy dinner |
| **B** | Customer status only. | Smallest | A silent restaurant leaves the customer waiting forever |
| **C** | No-build. | Costs nothing | Support already cannot keep up |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: 
- round: 1
- applies-to: 1
- from: outline Q5
- provisional: A - support-first queue plus customer status (orders, console, customer-app, 1 wave). (Product Lead, answered by: acting, MAN-2577)

## Q8 — Do we accept the rival's shape, budget, states and scope? · round 1, 8 of 28

- question: Do we build candidate 2's shape: the orders service answers a silent order itself at a deadline, with no support queue and no console?
- scenario: Candidate 1 (support-first queue, 3 repos, 1 wave) is ready. The red team's rival, candidate 2, does the same job in 2 repos (tiffin-orders, tiffin-customer-app) and 1 wave. Its four decisions were drafted by the red team and nobody has made them: product decision PDC-17 shape, product decision PDC-18 budget, product decision PDC-19 states (waiting and the deadline answer are derived, not stored), product decision PDC-24 (scope items SCP-02 and SCP-03 are served by the deadline instead of a queue). They stand or fall together. This is a root decision. A "no" leaves candidate 1 as the only candidate.
- example: "Shape: the orders service answers a silent order itself; past 10 minutes (assumed) the order reads as cancelled, 'The restaurant could not be reached in time'. Budget 2 repos, 1 wave. Waiting and the deadline answer are derived, not stored. The queue and support's answer are not built; SCP-02 and SCP-03 are served by the deadline."
- recommendation: A — A — It is the only shape that gives every silent order an answer inside the small appetite; its costs are said plainly and get their own questions. Choosing A does not promote candidate 2.
- rests-on: the queue's value rests on ASM-03 (assumption) [assumed]; a read-time rule avoids the scheduler [assumed]; the tablet shows no cancelled state [observed: Tech Lead, tiffin-restaurants app/routes.py]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept all four: deadline answer; 2 repos, 1 wave; waiting and the deadline answer derived at read time; SCP-02 and SCP-03 served by the deadline | Removes tiffin-console, the support queue and the support-decides-for-restaurant exposure, and assumption ASM-03. Every silent order gets an answer with no people at dinner | The customer is told no when the restaurant might have said yes later. Rollback is not a clean undo. An M and not an L is unchecked (assumption ASM-17) |
| **B** | Accept shape and budget, but store the deadline answer as a status written by a scheduler (PDC-19 option B) | Other readers see the same state as the customer. Cleaner rollback | A scheduler is an L; outside the small appetite |
| **C** | Refuse the rival: candidate 1 only | Keeps the outline's decided shape; a person can say yes | 3 repos; a queue that needs people at dinner; ASM-03 stays a bet; support decides for restaurants whose tablet cannot show it (product decision PDC-16) |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: 
- round: 1
- applies-to: 2
- from: question-log Q12
- provisional: A — Accept candidate 2's shape, budget, states and scope as one set (PDC-17, PDC-18, PDC-19, PDC-24). The brief's "support stepping in from the console" is dropped; the deadline serves the same need. Costs the owner should see: a restaurant may cook an order the customer was told is cancelled; a customer may be told no when the restaurant would have said yes later; switching the rule off does not cleanly undo it; the 10-minute deadline is assumed (ASM-15); a read-time rule and an M-sized task are unchecked (ASM-17). Does not promote candidate 2.

## Q9 — Which of the things this shape keeps or shows to people who did not enter them do we accep? · round 1, 9 of 28

- question: Which of the things this shape keeps or shows to people who did not enter them do we accept?
- scenario: The shape keeps answer time and who answered on each order (seen by support); shows the customer elapsed wait and, on a support cancel, a reason; and lets support decide for the restaurant, whose staff the brief leaves out. docs/prd has no live PRD, so no adjacent line changes.
- example: Kept: answer time and who answered, on the order, in the orders service; seen by support and used only to count waits. Shown to the customer: waiting time and, on a support cancel, a reason from a fixed list. Actors left out: restaurant staff. Adjacent PRDs: none.
- recommendation: A — A - answers the customer's why without staff text; the tablet fact can be checked from code.
- rests-on: docs/prd has no live PRD [observed: read this run]; only placed_at is stored [observed: Tech Lead, MAN-2572]; whether the tablet shows an order cancelled by support [none: unchecked]; support will not need free text [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept the data and the customer view with a fixed list of cancel reasons (no free text); accept support deciding for the restaurant with the tablet check parked for the Tech Lead. | Safe reason for the customer; restaurant risk checked, not guessed | Fixed list may not fit every case; one more fact to check |
| **B** | Accept the data only; customer sees status and wait but no reason. | Smallest exposure | Customer told no without a why; calls return |
| **C** | Accept the data and a free-text reason shown to the customer. | Most flexible | Unreviewed staff text reaches customers |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: 
- round: 1
- applies-to: 1
- from: outline Q6
- provisional: A - fixed list of cancel reasons, no free text. Support deciding for the restaurant accepted on one condition: the Tech Lead checks before the PRD gate whether the restaurant tablet shows an order cancelled by support; if not, the PRD adds a notice or limits support's cancel power. The PRD also names the starting reasons list and how long the data is kept. (Product Lead, answered by: acting, MAN-2578)

## Q10 — Do we carry the two code facts of candidate 2 to grounding? · round 1, 10 of 28

- question: For assumptions ASM-17 and ASM-18: do we leave both for the Tech Lead to check against the code at grounding, with a stated fallback if either is false?
- scenario: Q12 to Q15 are recorded (A). Two facts of candidate 2 only the code settles, and this lane cannot read the code. Assumption ASM-17: the orders service can give every reader the deadline answer when the order is read, with nothing running at the deadline, and this is an M-sized task and not the L the outline sized for automatic decline (evidence: none). If false, candidate 2 does not fit 1 wave or 2 repos. Assumption ASM-18: what the other readers of an order (restaurants, couriers, the console, anything that refunds) do with an order that is stored as placed but reads as cancelled by the deadline (evidence: none). If false, each reader that acts on the stored state is named at grounding and handled, or sent to the PM as discovered surface. Neither is a kill assumption.
- example: "ASM-17 and ASM-18 are carried to grounding: the Tech Lead checks them against the orders service and the other readers of an order. If ASM-17 is false the shape does not fit 1 wave or 2 repos and the PM is asked again. If ASM-18 is false, each reader that acts on the stored state is named and handled, or sent to the PM as discovered surface."
- recommendation: C — C — Both are code facts for the Tech Lead's grounding step, and the budget is already stated with its fallback.
- rests-on: a read-time rule avoids the scheduler [assumed]; the other readers of an order are not known [none]; the outline sized automatic decline as an L with a scheduler [observed: docs/prd/INIT-TIF-009/2.md constraints]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the Tech Lead checks both against the code now and they hold | A budget miss is found before more rounds | An extra Tech Lead issue before the gate, sizing an unpromoted shape | confirmed |
| **B** | Refuted: the Tech Lead finds the read-time rule does not fit or readers break; reshape | Avoids building on a shape that does not fit | Needs the code read now | refuted |
| **C** | Carry both to grounding; who: Tech Lead; if false: ASM-17 the PM is asked again about the budget; ASM-18 each reader that acts on the stored state is handled or sent to the PM as discovered surface | The code is read once, by the person who can, at the step made for it | If ASM-17 is false, paper rounds were spent on a shape that does not fit | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 2
- from: question-log Q16
- provisional: C — (asked as options A carry, B check ASM-17 now, C accept as risk; the Product Lead chose to carry; options reordered at record time so the check comes first, as the log requires) ASM-17 and ASM-18 are carried to grounding: the Tech Lead checks them against the orders service and the other readers of an order. If ASM-17 is false the shape does not fit 1 wave or 2 repos and the PM is asked again. If ASM-18 is false, each reader that acts on the stored state is named and handled, or sent to the PM as discovered surface. ASM-18 matters most for anything that refunds.
- evidence: none
- asked-to: tech-lead
- carry_stage: grounding
- carry_who: tech-lead
- if_false: ASM-17 false: the shape does not fit 1 wave or 2 repos and the PM is asked again about the budget; ASM-18 false: each reader that acts on the stored state is named and handled, or sent to the PM as discovered surface

## Q11 — How do we record how often orders go unanswered and what each one costs? · round 1, 11 of 28

- question: How do we record how often orders go unanswered and what each one costs? The brief gives no numbers.
- scenario: The brief says some restaurants answer late or never and support cannot keep up at dinner, with no count or cost. Only placed_at is stored, so answer time is not recorded anywhere. The job is rewritten from the brief's sentence, so the PM confirms it.
- example: Problem: customers who place an order do not learn whether the restaurant will make it; some restaurants answer late or never, and the customer calls support. Frequency and cost per order: not measured (assumed, from the support lead's account). Today support finds unanswered orders in the console and phones the restaurant, and cannot keep up at dinner time.
- recommendation: C — C - the pain is credible but unmeasured; measuring is cheap and needed for the success measure anyway.
- rests-on: Support cannot keep up at dinner time [observed: brief, MAN-2570]; only placed_at is stored [observed: Tech Lead, MAN-2572]; how many orders go unanswered per night [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Record the problem as assumed, evidence = the support lead's account in the brief. | No delay; honest about what we know | The size of the pain is a guess |
| **B** | Park it: the support lead confirms counts before the PRD gate. | Budget rests on real numbers | Adds a wait; nobody records the data |
| **C** | Record as assumed now and build answer-time recording first. | No wait, and fixes the measurement gap | Does not size the pain before we spend |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: 
- round: 1
- applies-to: 1
- from: outline Q1
- provisional: C - record as assumed and build answer-time recording first. Appetite held at small, about 1 wave. Job rewrite confirmed, with the added line that the customer still gets a clear outcome when the restaurant says nothing. (Product Lead, answered by: acting, MAN-2573)

## Q12 — Is there a date or event that makes this the time to fix it, and what happens if nothing s? · round 1, 12 of 28

- question: Is there a date or event that makes this the time to fix it, and what happens if nothing ships?
- scenario: The brief names no date or trigger; it only says support cannot keep up at dinner time. If nothing ships, customers who order and hear nothing keep calling support or giving up, and support keeps phoning restaurants.
- example: Why now: no dated trigger; the pain recurs at every dinner peak. If nothing ships, customers who order at dinner time still cannot tell whether the restaurant will make their food and call support; support keeps phoning restaurants and cannot keep up.
- recommendation: A — A - the brief has no date and one should not be invented; harm to a customer with no answer is high.
- rests-on: Support cannot keep up at dinner time [observed: brief, MAN-2570]; no launch or date drives this [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Go on with no dated trigger; the standing trigger is the nightly dinner peak. Harm: high for customers, medium for support. | Honest; no invented date | No urgency premium |
| **B** | Name a trigger: a date or event the owner gives. | Gives a deadline | Needs a real date |
| **C** | Go on with no trigger and mark harm low. | Fits a small appetite | Understates harm to customers |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: 
- round: 1
- applies-to: 1
- from: outline Q2
- provisional: A - no dated trigger; the standing trigger is the nightly dinner peak. Harm if nothing ships: high for customers, medium for support. (Product Lead, answered by: acting, MAN-2574)

## Q13 — What number says this worked, what number says the shape is wrong, and what must not get w? · round 1, 13 of 28

- question: What number says this worked, what number says the shape is wrong, and what must not get worse?
- scenario: The brief gives no number and nothing records wait times today, so there is no baseline. Counting uses only the answer time scope item SCP-01 records in the orders service (no new data flow).
- example: Success: at least 95% of dinner-time orders (18:00-21:00) get a yes or no within 10 minutes of being placed, counted weekly from the answer time in the orders service, over the 4 weeks after release. Kill: on 3 or more dinner services in those 4 weeks, more than 10% of orders are still unanswered after 15 minutes. Guardrail: cancelled orders stay at or below 15% of dinner-time orders in any week.
- recommendation: A — A - the only option with numbers that can fail and a guardrail, on data we record anyway.
- rests-on: Only placed_at is stored, no baseline [observed: Tech Lead, MAN-2572]; dinner window 18:00-21:00 [assumed]; the 95%, 10-minute, 10%, 15-minute and 15% figures [assumed]; support can work a queue faster than phoning blind [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The numbers above (success, kill, guardrail). | Can fail; uses data SCP-01 records; guardrail stops cancelling to hit the target | Figures are guesses until a baseline exists |
| **B** | Set the numbers after two weeks of recorded answer times. | Rests on real data | PRD signs with no number |
| **C** | Count only a fall in support calls to restaurants. | Matches the brief's pain | Calls are not recorded; no guardrail |

- raiser: product-manager
- blocks: true
- kind: success
- answer: 
- round: 1
- applies-to: 1
- from: outline Q8
- provisional: A - success at least 95% of dinner-time orders answered within 10 minutes (4 weeks, weekly); kill: 3 or more dinner services with more than 10% unanswered after 15 minutes, then automatic decline moves to the top of the later list; guardrail: cancelled orders at or below 15% of dinner-time orders in any week. After the first 2 weeks of recorded data the PM may re-set the figures once, recording old figure, new figure and the data. (Product Lead, answered by: acting, MAN-2580)

## Q14 — Does the restaurant tablet show an order cancelled by support? · round 1, 14 of 28

- question: When support cancels a waiting order in the console, does the restaurant's tablet show it as cancelled?
- scenario: Support will cancel orders for restaurants that said nothing, but a slow restaurant may still be about to cook it. Support cancels (requirement REQ-10) stand on this fact; the PRD's fallback limits support's cancel to orders waiting 15 minutes or more. A notice to the restaurant would reach a repo outside the budget. This is checkable from code now, so it is asked of the Tech Lead and not carried to grounding.
- example: "Refuted by the Tech Lead (tiffin-restaurants app/subscriber.py, app/routes.py): an order cancelled by support drops off the tablet's waiting list and is not shown as cancelled, with no reason; whether live or on reload is unknown. Support's cancel is limited to orders that have waited at least 15 minutes."
- recommendation: B — B — The Tech Lead read the code and the tablet has no cancelled state, so the PRD's stated default applies.
- rests-on: the tablet's waiting list is a plain list of order ids with no status [observed: tiffin-restaurants app/routes.py, app/store.py]; whether the removal is live or on reload [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tablet shows the order as cancelled. | REQ-10 holds as written | Needs code read now | confirmed |
| **B** | Refuted: the tablet does not show it as cancelled. | Settles the fallback now: the 15-minute limit, or a notice at its cost | Support's cancel is limited, or a repo is added | refuted |
| **C** | Open: I will bring the answer at the decision packet. | Defers the check | Holds the gate until answered | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q2
- provisional: B — Refuted. The tablet drops a support-cancelled order from its waiting list; it is never shown as cancelled and shows no reason. Live or on reload is unknown, and the subscriber wiring was not found. Cancel is also allowed from ACCEPTED, which the tablet would never show.
- evidence: observed
- asked-to: tech-lead
- checked-by: tech-lead, tiffin-restaurants app/routes.py, app/subscriber.py, app/store.py; tiffin-orders app/routes.py:52-55, app/events.py

## Q15 — Do we build on the bet that support can work a queue faster than phoning blind? · round 1, 15 of 28

- question: The shape rests on assumption ASM-03: support works a sorted queue faster than they phone restaurants. Do we build on it as a bet with the kill test already written, or check it first?
- scenario: Support "cannot keep up" at dinner. The queue gives a sorted list and one-click accept or cancel, but a person still decides each order. Only real dinner services show whether it is faster. The kill test is already in the PRD: more than 10% unanswered after 15 minutes on 3 or more dinner services in the 4 weeks after release.
- example: "ASM-03 is a bet only real dinner services can settle. Accepted risk, confirmed at release. It is shown false if, on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes; automatic decline then moves to the top of the later list."
- recommendation: A — A — The kill test and fallback are in the PRD, and being wrong costs about one wave; a time study of phoning would not settle the assumption.
- rests-on: no measure of support's speed exists [assumed]; the kill threshold is in the PRD [observed: docs/prd/INIT-TIF-009/1.md success-measure]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: build on the bet; settled at release by the kill test. | Starts now; the test is concrete and the fallback named | We find out only after release | accepted-risk |
| **B** | Check first: time a dinner service on today's console and bring the number. | A real number before the build | Measures phoning, not a sorted queue; delays the wave | open |
| **C** | Refuted: go straight to automatic decline (4 repos, 2 waves). | Does not depend on people | Outside the budget | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q5
- provisional: A — Accepted risk, build on the bet. Confirmed or shown false at release: false if, on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes; automatic decline then moves to the top of the later list.
- evidence: assumed
- shown_false_by: more than 10% of orders still unanswered after 15 minutes on 3 or more dinner services in the 4 weeks after release

## Q16 — Which of the nine remaining assumptions do we accept as bets at their defaults? · round 1, 16 of 28

- question: Which of assumption ASM-01, assumption ASM-02, assumption ASM-04, assumption ASM-05, assumption ASM-06, assumption ASM-07, assumption ASM-08, assumption ASM-09 and assumption ASM-13 do we accept as bets at the defaults the PRD names, and which do we go through one by one?
- scenario: All nine are assumed and none can be checked before release; only real use settles them. A live PRD carries no open assumption at the gate, so each is closed as accepted-risk (stage release) or decided on its own. Defaults if false: ASM-01 (orders unanswered per night): size the queue on 2 weeks of data. ASM-02 (a wave is about 6 M): re-size with the Tech Lead. ASM-04 (no launch or date): add a dated trigger. ASM-05 (a notification channel exists outside these repos): push or SMS becomes an L later. ASM-06 (customers return to the app): push or SMS moves up. ASM-07 (no free text): add reasons to the list. ASM-08 (dinner window): re-set once. ASM-09 (the figures): the PM re-sets them once. ASM-13 (30 seconds is enough): use the workable figure.
- example: "ASM-02, ASM-04, ASM-05, ASM-07, ASM-08 and ASM-13 are bets only real use settles. Accepted risk, confirmed at release at the defaults in the assumptions table. ASM-01, ASM-06 and ASM-09 are decided one by one."
- recommendation: A — A — The six are cheap to reverse and move no other decision; the other three set the problem size, who is left unserved and the number success is judged by.
- rests-on: none of the nine can be checked before release [assumed]; the defaults are in the PRD [observed: docs/prd/INIT-TIF-009/1.md assumptions]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept the six cheap-to-reverse ones (ASM-02, ASM-04, ASM-05, ASM-07, ASM-08, ASM-13) as accepted-risk at their defaults; go through ASM-01, ASM-06 and ASM-09 one by one. | The three that set problem size, who is served and the success number get a real decision | Three more questions next round | accepted-risk |
| **B** | Accept all nine as accepted-risk at their defaults. | Fastest | The figures, problem size and unserved customers pass unseen | accepted-risk |
| **C** | Go through all nine one by one. | Most scrutiny | Nine questions for assumptions nobody can check yet | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q6
- provisional: A — Accept ASM-02, ASM-04, ASM-05, ASM-07, ASM-08 and ASM-13 as accepted-risk at their PRD defaults, confirmed at release. ASM-01, ASM-06 and ASM-09 are decided one by one next round. ASM-06 and ASM-05 together decide whether customers who leave the app ever hear back.
- evidence: assumed
- shown_false_by: real use after release shows the default does not hold: the 10% unanswered kill test, or the 2-week data re-set

## Q17 — What does the restaurant tablet show when its answer is refused? · round 1, 17 of 28

- question: When support has already answered an order and restaurant staff then tap accept or reject, what does the tablet show them (assumption ASM-14)?
- scenario: requirement REQ-04 says the PRD must tell the truth about what a restaurant sees. The PRD says "a restaurant may see an unexplained error" and marks it assumed (evidence none). The tablet is in tiffin-restaurants, outside the three repos in the budget and not changed in this phase. This is checkable from code, so it is asked of the Tech Lead and not carried to grounding. It is a different case from Q2 (a cancelled order dropping off the waiting list): this is the second tap.
- example: "When the orders service refuses a second answer, tiffin-restaurants passes the tablet a generic server error (HTTP 500) with no reason; the tablet client is not in the code, so how it shows that is unknown."
- recommendation: A — A — The Tech Lead read tiffin-restaurants and found the refusal is lost and replaced by a bare 500, which is the PRD's assumed case; no other option fits what the code shows.
- rests-on: the tablet client is outside the three repos [observed: docs/prd/INIT-TIF-009/1.md seams]; tiffin-restaurants turns the orders service's 409 into a bare 500 [observed: tiffin-restaurants app/routes.py:24, :30]; how the tablet displays a 500 [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tablet gets an unexplained or generic error; nothing says the order was already answered. | PRD wording stands as written | Restaurant staff stay confused; stays first tablet item in Later | confirmed |
| **B** | Refuted: the tablet shows something else (a silent success, a crash, a retry loop, or an error naming the cause). | PRD says what really happens | A silent success would let a restaurant cook a cancelled order believing its tap worked | refuted |
| **C** | Cannot tell from the code. | Honest | ASM-14 carried to grounding; PRD keeps "may see" wording | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q7
- provisional: A — Confirmed with two corrections. tiffin-restaurants turns the orders service's 409 (reason such as order_is_cancelled) into a bare HTTP 500 with the reason dropped; how the tablet shows a 500 is not in the code. Correction 1: the orders service does not always keep the first answer; cancel is allowed from PLACED or ACCEPTED, so support accepts then the restaurant rejects succeeds with no error. A 409 happens only for support accepted then restaurant accepts, support cancelled then restaurant accepts, and support cancelled then restaurant rejects. Correction 2: the tablet drops an order from its waiting list on any event after order.placed, so the second tap mostly happens on a stale screen.
- evidence: observed
- asked-to: tech-lead
- checked-by: tech-lead, tiffin-restaurants app/routes.py:24 and :30, app/subscriber.py:5-8; tiffin-orders app/routes.py:13-21 and :55

## Q18 — Do we accept the success figures as a bet? · round 1, 18 of 28

- question: For assumption ASM-09: do we build on the PRD's assumed figures (95% of dinner-time orders answered within 10 minutes; kill at more than 10% unanswered after 15 minutes; support's cancel allowed after 15 minutes; guardrail of at most 15% cancelled) as a bet, with one re-set after 2 weeks of data?
- scenario: Nothing records answer times today, so none of the five figures can be checked before release; only recorded dinner services settle them. Requirements REQ-06, REQ-10 and REQ-14 take their 10- and 15-minute bounds from them, and success is judged by them. A live PRD carries no open assumption, so this closes as accepted-risk or is decided on its own.
- example: "ASM-09 is a bet only recorded dinner services can settle: the figures are accepted as a risk at release. It is shown false if the first 2 weeks of recorded answer times show them clearly unreachable or trivially met; the PM then re-sets them once."
- recommendation: A — A — Nobody can measure before the answer time is recorded, and the PRD already allows one re-set from real data; waiting only delays the first number.
- rests-on: no answer times are recorded today [observed: docs/prd/INIT-TIF-009/1.md intent]; the five figures are the outline's starting figures [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk at the PRD's figures; the PM may re-set them once after 2 weeks of recorded data, writing the old figure, new figure and the data. | Starts now; the re-set rule is already in the PRD | If the figures are far off, 2 weeks of dinner services are judged against a wrong bar | accepted-risk |
| **B** | Decide other figures now; the old ones are overridden. | A target believed from day one | No data for these either; reopens the bounds in REQ-06, REQ-10, REQ-14 and the message text | overridden |
| **C** | Open: the figures are brought measured at the decision packet. | Honest | Holds the gate; nothing can be measured until the build exists | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q9
- provisional: A — Accepted risk at the PRD's figures (95% within 10 minutes; kill at more than 10% unanswered after 15 minutes; cancel allowed after 15 minutes; guardrail 15%), confirmed at release. Shown false if the first 2 weeks of recorded answer times show them clearly unreachable or trivially met; the PM then re-sets them once, recording the old figure, new figure and the data. The first 2 weeks are judged against a bar that may be wrong; the one-time re-set is the guard.
- evidence: assumed
- shown_false_by: the first 2 weeks of recorded answer times show the figures clearly unreachable or trivially met

## Q19 — Do customers return to the app while they wait? · round 1, 19 of 28

- question: For assumption ASM-06: do we build on the bet that customers return to the app while they wait, so a status shown in the app reaches them?
- scenario: The customer view (requirements REQ-13 and REQ-16) only reaches someone who has the app open. A customer who closes the app after ordering hears nothing in this phase (push or SMS is Later, and assumption ASM-05 says no notification channel exists in these repos). Only real use shows how many return. The default if false is in the PRD: those customers are unserved and push or SMS moves up; open question OPQ-01 counts them (orders answered more than 15 minutes after placement, as a proxy). A live PRD carries no open assumption.
- example: "ASM-06 is a bet only real use settles: customers return to the app while they wait. Accepted risk, confirmed at release; shown false if, in the first 4 weeks after release, many orders are answered more than 15 minutes after placement and customers still phone support. Push or SMS then moves up the Later list."
- recommendation: A — A — Push or SMS is an L outside the budget, and the PRD already names the fallback and the proxy that would show it false; deciding now would add cost for a customer count nobody has.
- rests-on: push or SMS needs a channel not in these repos [observed: docs/prd/INIT-TIF-009/1.md Later list, assumption ASM-05]; customers return to the app while they wait [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: build on it; shown false at release if the OPQ-01 proxy shows many late-answered orders and customers still phone support. | Starts now; the fallback and the counting proxy exist | Customers who leave the app still call support until push or SMS ships | accepted-risk |
| **B** | Decide now that customers do not return: bring push or SMS in. | Reaches customers who leave | Needs a channel that does not exist in these repos (an L); outside the 1-wave, 3-repo budget; goes back to the outline | overridden |
| **C** | Open: app session data is brought at the decision packet. | Real evidence before the gate | Holds the gate; the data may not exist | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q10
- provisional: A — Accepted risk: build on the bet that customers return to the app while they wait; confirmed at release by the PM. Shown false if, in the first 4 weeks after release, many orders are answered more than 15 minutes after placement (the OPQ-01 proxy) and customers still phone support; push or SMS then moves up the Later list. Customers who close the app hear nothing in this phase.
- evidence: assumed
- shown_false_by: in the first 4 weeks after release many orders are answered more than 15 minutes after placement and customers still phone support

## Q20 — Do we size the queue on a guess of unanswered orders? · round 1, 20 of 28

- question: For assumption ASM-01: how many orders go unanswered per night is not measured. Do we build on that as a bet, sizing the queue from recorded data after 2 weeks?
- scenario: The problem size is the support lead's account only (brief MAN-2570); nothing records answer times today, so it cannot be checked before release. It sets how large the support queue is at dinner (requirements REQ-05 and REQ-06) and, with assumption ASM-03, whether one support shift can keep up. The default if false is in the PRD: size the queue on recorded data after 2 weeks and re-set the figures once (assumption ASM-09). A live PRD carries no open assumption.
- example: "ASM-01 is a bet only recorded dinner services settle: how many orders go unanswered per night. Accepted risk, confirmed at release; the first 2 weeks of recorded answer times size the queue, and the figures are re-set once if the count is far off."
- recommendation: A — A — The build itself records the first real count, and the shape does not change with a larger or smaller count inside one dinner service.
- rests-on: no answer times are recorded today [observed: docs/prd/INIT-TIF-009/1.md intent]; the support lead's account is the only evidence [observed: brief MAN-2570]; the count is small enough for one shift to work [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: build on it; confirmed or shown false from the first 2 weeks of recorded answer times. | Starts now; recording is the first thing this item builds | Support may be over- or under-prepared for the first dinners | accepted-risk |
| **B** | Ask the support lead for a rough count per dinner now, and bring it. | An anecdote before the build | Not a measure; cannot be checked; delays the answer | overridden |
| **C** | Open: a measured number is brought at the decision packet. | Honest | Holds the gate; no number exists until answer times are recorded | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q11
- provisional: A — Accepted risk: build on it; confirmed at release. The first 2 weeks of recorded answer times confirm it or show it false (a count one support shift cannot work, which also bears on ASM-03); if the count is far off the figures are re-set once (ASM-09).
- evidence: assumed
- shown_false_by: the first 2 weeks of recorded answer times show a count one support shift cannot work

## Q21 — Do we accept that a restaurant may cook an order the customer was told is cancelled? · round 1, 21 of 28

- question: Candidate 2 leaves the restaurant tablet unchanged. Do we accept the cost that restaurant staff keep seeing a deadline-cancelled order as waiting, may accept it late and meet an unexplained error, and may cook it?
- scenario: Q12 is recorded (A): candidate 2's shape, budget, states and scope. Three red-team decisions about restaurant staff are not made: product decision PDC-21 (exposure: staff may cook an order the customer was told is cancelled), product decision PDC-22 (a late answer is refused by the orders service; the tablet turns the refusal into a bare 500, assumption ASM-14; "tablet told" is the first tablet item in Later), product decision PDC-23 (the deadline answer sends the tablet no event; the tablet shows no cancelled state, assumption ASM-10). In both candidates a restaurant that accepted an order and cannot make it has no tablet way to withdraw it (product decision PDC-16) until the Later tablet item ships.
- example: "Staff may see a deadline-cancelled order as waiting on the tablet and accept it late; the orders service refuses, the customer still sees no, and the restaurant sees an unexplained error and may cook the order. The tablet is not changed in this phase; 'tablet told when an answer is refused or the deadline answered' is first among tablet items in Later."
- recommendation: A — A — The job is the customer's answer and the tablet is a further repo outside the budget; the cost is stated plainly and the guardrail counts cancellations.
- rests-on: the tablet shows no cancelled state [observed: Tech Lead, tiffin-restaurants app/routes.py]; the tablet turns the refusal into a bare 500 [observed: Tech Lead, tiffin-restaurants app/routes.py:24]; how often a restaurant answers after the deadline [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept all three as written: tablet unchanged; the PRD says plainly that staff may cook a cancelled order and see an unexplained error; "tablet told" is first among tablet items in Later | Stays in 2 repos and 1 wave; the cost is stated in actors, summary and non-goals | A restaurant can cook food nobody will pay for and support gets the phone call; nothing in the release stops it |
| **B** | Bring in the tablet change: a third repo (tiffin-restaurants) shows a deadline-cancelled order as cancelled and why an answer was refused; budget raised to 3 repos | Removes the cost at its source | Over the small appetite; the tablet client is not in these repos (not checked) |
| **C** | Accept as written, and the release waits for the first tablet item in Later | The cost cannot reach restaurants without a fix coming | The release waits for a later initiative nobody has sized; no withdraw path until then either way |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: 
- round: 1
- applies-to: 2
- from: question-log Q13
- provisional: A — Accept as written: the tablet stays unchanged in this phase and the PRD states the cost plainly. Restaurant staff may see a deadline-cancelled order as waiting, may accept it late, may meet an unexplained error and may cook it. Covers PDC-21, PDC-22 and PDC-23. If the cancellation count shows late answers are common, the "tablet told" item is pulled forward as the next initiative. How often a restaurant answers after the deadline is assumed.

## Q22 — What number says candidate 2 worked, and do we accept the deadline figure as a bet? · round 1, 22 of 28

- question: For assumptions ASM-09 and ASM-15 and product decision PDC-20: do we accept the red team's success measure, kill, guardrail and 10-minute deadline as a bet?
- scenario: Q12 and Q13 are recorded (A). The outline's success figure (95% answered within 10 minutes) would be true by itself in candidate 2, because the deadline answers every order in 10 minutes. So product decision PDC-20 counts what restaurants do: at least 85% of dinner-time (18:00-21:00) orders accepted or rejected by restaurant staff themselves within the deadline; kill: more than 15% answered by the deadline on 3 or more dinner services in 4 weeks; guardrail: cancelled orders (any reason) at or below 15% of dinner-time orders in any week; one re-set after 2 weeks of data. Assumption ASM-09 (the figures, reopened) and assumption ASM-15 (10 minutes is long enough for restaurants that would answer, short enough for a customer waiting for dinner) are assumed; nothing records answer times today. The 85% success and the 15% kill are the same line; the guardrail is separate (it also counts rejections).
- example: "Success: at least 85% of dinner-time (18:00-21:00) orders are accepted or rejected by restaurant staff within 10 minutes of being placed, weekly, for the 4 weeks after release. Kill: more than 15% answered by the deadline on 3 or more dinner services. Guardrail: cancelled orders at or below 15% of dinner-time orders in any week. The 10-minute deadline and the figures are assumed; the PM may re-set them once after 2 weeks of recorded data."
- recommendation: A — A — B waits for data that does not exist before release, and C needs facts nobody has; A can fail and has a one-time re-set.
- rests-on: how long restaurants take to answer today [assumed]; 10 minutes feels quick to a customer waiting for dinner [assumed]; the outline's measure would be true by itself in this shape [observed: docs/prd/INIT-TIF-009/2.md success-measure]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept PDC-20 as written; ASM-09 and ASM-15 are accepted-risk bets, shown false if the first 2 weeks of recorded answer times show the deadline answering far more than 15% of orders, or customers still phoning support; the PM re-sets figures and deadline once, recording old figure, new figure and data | A number that can fail; keeps the outline's 10-minute bound and 15% guardrail; one re-set with real data | The first 2 weeks are judged against a bar that may be wrong; success and kill are one measure, so no early warning | accepted-risk |
| **B** | Accept the measure and guardrail, but leave the deadline open until 2 weeks of recorded answer times exist | Deadline set from data | No data exists before release; the release would wait for data it creates | open |
| **C** | Replace the figures: the PM names different numbers now | The PM's numbers | Needs facts only the PM has; nothing in this paper supports others | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 2
- from: question-log Q14
- provisional: A — Accept PDC-20 as written; ASM-09 and ASM-15 are accepted-risk bets confirmed at release. Shown false if the first 2 weeks of recorded answer times show the deadline answering far more than 15% of orders, or customers keep phoning support. The PM may re-set figures and deadline once, recording the old figure, the new figure and the data. The first 2 weeks are judged against a bar that may be wrong; success and kill are one line, so there is no early warning before the kill fires; the guardrail is separate.
- evidence: assumed
- shown_false_by: the first 2 weeks of recorded answer times show the deadline answering far more than 15% of orders, or customers still phone support

## Q23 — Do we build candidate 2 on the bet that silent restaurants would mostly not have answered anyway? · round 1, 23 of 28

- question: For assumption ASM-16 (the kill assumption of candidate 2): do we accept it as a bet only real use can settle?
- scenario: Q12 to Q14 are recorded (A). Candidate 2 cancels an order at 10 minutes (assumed) with no one acting. It rests on ASM-16: restaurants that miss the deadline would mostly not have answered soon anyway, so the deadline costs few orders a restaurant would have made a little later. If false, customers are told no too often and restaurants lose orders. Nothing records answer times today, so it cannot be checked before release. It is a kill assumption, asked now so that a refusal reshapes now. The kill line (product decision PDC-20): more than 15% of orders answered by the deadline on 3 or more dinner services in the 4 weeks after release; the PM then re-sets the deadline once, or asks for the support-first shape (candidate 1).
- example: "ASM-16 is a bet only recorded dinner services can settle: restaurants that miss the deadline would mostly not have answered soon anyway. Accepted as a risk at release; shown false if more than 15% of orders are answered by the deadline on 3 or more dinner services in the 4 weeks after release. The PM then re-sets the deadline once, or asks for the support-first shape."
- recommendation: A — A — It cannot be checked before release and the kill line is stated; B and C would act on figures nobody has.
- rests-on: restaurants that miss 10 minutes would mostly not have answered soon [assumed]; nothing records answer times today [observed: docs/prd/INIT-TIF-009/1.md intent]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: build on the bet; shown false if more than 15% of orders are answered by the deadline on 3 or more dinner services in the 4 weeks after release; the PM then re-sets the deadline once or asks for the support-first shape | Tested by the first real dinner services, with a stated line and next step | Until then customers may be told no on orders restaurants would have made | accepted-risk |
| **B** | Refuted: restaurants that miss 10 minutes often answer soon after; reshape | Avoids the cancel cost up front | Needs facts nobody has; drops the only 2-repo shape | refuted |
| **C** | Replace it: keep candidate 2 but the PM names a longer deadline now | Fewer wrongly cancelled orders | A longer wait is the pain this item removes; a figure with no basis | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 2
- from: question-log Q15
- provisional: A — Accepted risk: build on ASM-16, confirmed at release. Shown false if more than 15% of orders are answered by the deadline on 3 or more dinner services in the 4 weeks after release; the PM then re-sets the deadline once or asks for the support-first shape (candidate 1). Conditions from the Product Lead: recording answer times ships in the same release (a must-have, the kill line cannot be read without it), and the PRD states plainly that the restaurants that miss the deadline are the ones who lose orders. Still unknown: the real share of restaurants that answer within a few minutes after the deadline.
- evidence: assumed
- shown_false_by: more than 15% of orders are answered by the deadline on 3 or more dinner services in the 4 weeks after release

## Q24 — How do we count customers who may have left the app before the answer? · round 1, 24 of 28

- question: How do we count orders answered or cancelled after the customer left the app (open question OPQ-01, the Q4 condition of the outline)?
- scenario: A customer places an order and closes the app; the restaurant (or, in candidate 2, the 10-minute deadline) answers later. The success figure counts answers, but some customers never saw the answer. The Product Lead answered A acting for you in MAN-2609; it could not be logged in questions.md because the loop is at its round cap, so it is recorded here only.
- example: Customers who may have left the app before the answer are counted by proxy, from the answer time already recorded. No new data is recorded. Open question OPQ-01 closes.
- recommendation: A — A — the proxy uses data both candidates already record and assumption ASM-06 is already an accepted risk with its own signal.
- rests-on: answer time is recorded in both candidates [observed: docs/prd/INIT-TIF-009/1.md, 2.md]; late answers stand in for customers who left [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Count by proxy from the answer time already recorded: candidate 1 counts orders answered more than 15 minutes after placement; candidate 2 counts orders the deadline answered. No new data. | No new data flow or privacy line; nothing extra to build | A proxy: counts late answers, not whether the customer left the app |
| **B** | Also record when the customer app last read each order (a new data flow). | Counts customers who left directly | New data kept on each order; more work in two repos; may not fit 1 wave |
| **C** | Drop the condition. | Simplest | The success figure cannot say whether the customer saw the answer |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: 
- round: 1
- applies-to: 1,2
- from: readiness Q17
- provisional: A — Count by proxy from the answer time already recorded (candidate 1: answered more than 15 minutes after placement; candidate 2: answered by the deadline). No new data. Product Lead, acting, MAN-2609.

## Q25 — Which candidate do you promote? · round 1, 25 of 28

- question: Both candidates are handover yes; which one is promoted to the live PRD?
- scenario: Both candidates do the same job (every order gets a clear yes or no). Candidate 1: a support queue, 3 repos (tiffin-orders, tiffin-console, tiffin-customer-app), 1 wave, 95% success. Candidate 2 (the red team's rival): a 10-minute deadline read when the order is asked for, no queue, 2 repos, 1 wave, 85% success, kill line 15%. The Product Lead answered 1 acting for you in MAN-2612; it could not be logged in questions.md at the round cap.
- example: Candidate 1 is promoted. Candidate 2 is set aside; candidate 2's reopens for assumption ASM-09 is restored at promote.
- recommendation: A — A — promote candidate 1: the costs of candidate 1 are known and reversible; candidate 2 leans on two unchecked code facts, a bet and a rollback that is not a clean undo.
- rests-on: both candidates handover yes [observed: report.md round 5]; assumptions ASM-17 and ASM-18 unchecked [observed: docs/prd/INIT-TIF-009/2.md]; support can work a queue at dinner time [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1 (support queue). | Costs known and reversible; a person decides each waiting order; clean rollback | 3 repos; assumption ASM-03 (support can work a queue faster than phoning) is a bet only release settles; support deciding for the restaurant is an exposure |
| **B** | Promote candidate 2 (deadline). | 2 repos; no queue to staff at dinner time | A restaurant may cook an order the customer was told is cancelled; bets assumption ASM-15 and assumption ASM-16; assumptions ASM-17 and ASM-18 unchecked; rollback not a clean undo |
| **C** | Neither: revise. | More time | Both are handover yes; the round cap is reached |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: 
- round: 1
- applies-to: 1,2
- from: readiness Q19
- provisional: A — Promote candidate 1, the support queue. Both are handover yes, so this is a risk call; candidate 1's costs are known and can be undone, while candidate 2 rests on unchecked code facts (ASM-17, ASM-18), a bet (ASM-16), an assumed deadline (ASM-15) and a rollback that is not a clean undo. If grounding shows ASM-17 holds and ASM-18 is benign, candidate 2 is the cheaper shape and worth reconsidering as a later initiative. Product Lead, acting, MAN-2612.

## Q26 — Which states of an order does this shape touch, who moves them, and which lifecycle stages? · round 1, 26 of 28

- question: Which states of an order does this shape touch, who moves them, and which lifecycle stages are in or out?
- scenario: The brief says a restaurant accepts or rejects a new order and support can accept or cancel it, but does not define unanswered. The Tech Lead found a placed order can move to cancelled with a cancel_reason and no new status is needed.
- example: Order states touched: placed (waiting means no answer time recorded; moved by restaurant staff on the tablet or by support), accepted, cancelled (fixed reason; terminal here). Lifecycle: create in, change in, retire out, dependency-lost in.
- recommendation: A — A - no new status is needed and a stored status would break the budget.
- rests-on: A declined order can move from placed to cancelled with cancel_reason [observed: Tech Lead, MAN-2572]; the customer app shows a blank page for an unknown status [observed: Tech Lead, MAN-2572]; cooking and later are out of scope [observed: brief, MAN-2570]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Waiting is derived (placed with no answer time), no new status; reopen out. | No new status, no tiffin-common bump | The waiting rule must be applied the same everywhere |
| **B** | Make waiting a stored status. | One value to read | An L: tiffin-common bump, three services re-pinned, customer app breaks first; breaks the budget |
| **C** | As A, and put reopening in scope. | Support can correct a mistaken cancel | A second message to a customer already told no |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: 
- round: 1
- applies-to: 1
- from: outline Q7
- provisional: A - waiting is not a stored status; it means an order in placed with no answer time recorded. States touched: placed, accepted, cancelled (fixed reason, terminal here). Lifecycle: create, change and dependency-lost in; retire (reopening) out. (Product Lead, answered by: acting, MAN-2579)

## Q27 — Does the orders service already have a retention rule for order records? · round 1, 27 of 28

- question: For assumption ASM-11: does tiffin-orders already delete or expire order records on a rule that would cover answer time and who answered?
- scenario: The PRD adds answer time and the support staff id to each order and says they are kept as long as the order record, under an existing rule. If no rule exists, the staff id is personal data kept with no limit. This is checkable from code, so it is asked of the Tech Lead now and not carried.
- example: "Refuted by the Tech Lead (tiffin-orders app/store.py, app/routes.py, app/events.py): no retention rule exists; orders are an in-process dict kept until restart. The PRD names its own period for the answer fields."
- recommendation: B — B — The Tech Lead read the code and found no delete, expiry or purge, so the PRD must not claim an existing rule.
- rests-on: no retention code in tiffin-orders [observed: app/store.py, app/routes.py, app/events.py, app/bus.py]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: a rule exists and covers the new fields. | The PRD's retention line holds | Needs a code read | confirmed |
| **B** | Refuted: no rule exists; orders are kept without limit. | Fact known now; the PRD names a period before the gate | The PM must set a period | refuted |
| **C** | Open: the Tech Lead cannot tell; the PM brings it at the decision packet. | Honest | Holds the gate | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q3
- provisional: B — Refuted. tiffin-orders has no retention rule: orders are an in-process dict with no delete, expiry or purge. The PM must name a period for the answer fields before the gate; building a delete would be an L task (a guess until the first waves are built).
- evidence: observed
- asked-to: tech-lead
- checked-by: tech-lead, tiffin-orders app/store.py, app/routes.py, app/events.py, app/bus.py

## Q28 — How long do we keep who answered an order, now that no retention rule exists? · round 1, 28 of 28

- question: Do we still record the support staff member's id, and if so how long is it kept?
- scenario: The PRD records a support staff member's id on each order they answer (requirement REQ-02, message MSG-02, journey JRN-04). That is personal data. The Tech Lead found no retention rule in tiffin-orders, so "kept as long as the order record" means no limit. A delete is an L task that does not fit 1 wave, and a period nobody enforces is a promise we cannot keep.
- example: "Orders record the answer time and whether the restaurant or support answered. The id of the support staff member is not recorded. Messages say 'answered by support'."
- recommendation: A — A — It adds no personal data and keeps the budget; nothing in the job needs the individual's id, and it can be added later with its retention rule.
- rests-on: no retention rule exists in tiffin-orders [observed: Tech Lead answer to Q3]; the success count needs only time and restaurant-or-support [observed: PRD success-measure]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Record "support" only, not the staff member. | No new personal data; stays 3 repos, 1 wave; assumption ASM-12 not needed | Nobody can tell which support member answered |
| **B** | Record the staff id and name a period, with the delete built later. | Accountability per staff member | A period nobody enforces; ASM-12 must be answered by Legal |
| **C** | Record the staff id and bring in the delete now (an L task). | Period enforced from day one | Likely breaks the 1-wave budget |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: 
- round: 1
- applies-to: 1
- from: question-log Q4
- provisional: A — Record "support" only, not the staff member. REQ-02, MSG-02 and JRN-04 drop the staff name or id and say "answered by support". The Privacy line keeps only answer time and restaurant-or-support, and its personal-data basis (ASM-12) is removed. ASM-12 closes as not needed. Per-staff accountability goes on the Later list (needs a retention delete and Legal's answer first).
