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
contributors: [mandate-test-2[bot]]
---

# Questions — INIT-TIF-009

## Q1 — Restaurant staff meet an order support already answered · round 1, 1 of 5

- question: When support accepts or cancels a silent order and the restaurant staff then answer it on the tablet, what happens to the restaurant's answer and what are they told?
- scenario: requirement REQ-04 says the first answer stands and "the second person is told", but the only message (message MSG-02) is for support. A restaurant that answers a minute after support's cancel would have its tap refused by the orders service, and the tablet (outside the three repos, not changed here) shows whatever it shows today. Restaurant staff are an actor the shape affects; the PRD names them only as "affected".
- example: "If restaurant staff answer an order support already answered, the orders service keeps the first answer and refuses the second with a distinguishable response (requirement REQ-04). What the restaurant's tablet shows is unchanged and not covered here; a restaurant may see an unexplained error and cook an order support cancelled. It is a known gap, first among tablet items in Later."
- recommendation: B — The job is the customer's clear answer, and a tablet change is a fourth repo outside the budget, so the gap is named and queued rather than absorbed.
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
- answer: B — Later. The orders service keeps the first answer and refuses the second with a clear, distinguishable response; the tablet is unchanged and not covered; "tablet told when support already answered" goes first among tablet items in Later. The PRD says plainly a restaurant may see an unexplained error and may cook an order support cancelled, and labels what the tablet shows today as assumed. The Tech Lead settles ASM-10 before the gate.
- answered-by: acting
- round: 1
- applies-to: 1
- actor: claude-code
- actor-type: agent

## Q2 — Does the restaurant tablet show an order cancelled by support? · round 1, 2 of 5

- question: When support cancels a waiting order in the console, does the restaurant's tablet show it as cancelled?
- scenario: Support will cancel orders for restaurants that said nothing, but a slow restaurant may still be about to cook it. Support cancels (requirement REQ-10) stand on this fact; the PRD's fallback limits support's cancel to orders waiting 15 minutes or more. A notice to the restaurant would reach a repo outside the budget. This is checkable from code now, so it is asked of the Tech Lead and not carried to grounding.
- example: "Refuted by the Tech Lead (tiffin-restaurants app/subscriber.py, app/routes.py): an order cancelled by support drops off the tablet's waiting list and is not shown as cancelled, with no reason; whether live or on reload is unknown. Support's cancel is limited to orders that have waited at least 15 minutes."
- recommendation: B — The Tech Lead read the code and the tablet has no cancelled state, so the PRD's stated default applies.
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
- answer: B — Refuted. The tablet drops a support-cancelled order from its waiting list; it is never shown as cancelled and shows no reason. Live or on reload is unknown, and the subscriber wiring was not found. Cancel is also allowed from ACCEPTED, which the tablet would never show.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: observed
- checked-by: tech-lead, tiffin-restaurants app/routes.py, app/subscriber.py, app/store.py; tiffin-orders app/routes.py:52-55, app/events.py

## Q3 — Does the orders service already have a retention rule for order records? · round 1, 3 of 6

- question: For assumption ASM-11: does tiffin-orders already delete or expire order records on a rule that would cover answer time and who answered?
- scenario: The PRD adds answer time and the support staff id to each order and says they are kept as long as the order record, under an existing rule. If no rule exists, the staff id is personal data kept with no limit. This is checkable from code, so it is asked of the Tech Lead now and not carried.
- example: "Refuted by the Tech Lead (tiffin-orders app/store.py, app/routes.py, app/events.py): no retention rule exists; orders are an in-process dict kept until restart. The PRD names its own period for the answer fields."
- recommendation: B — The Tech Lead read the code and found no delete, expiry or purge, so the PRD must not claim an existing rule.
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
- answer: B — Refuted. tiffin-orders has no retention rule: orders are an in-process dict with no delete, expiry or purge. The PM must name a period for the answer fields before the gate; building a delete would be an L task (a guess until the first waves are built).
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: observed
- checked-by: tech-lead, tiffin-orders app/store.py, app/routes.py, app/events.py, app/bus.py

## Q4 — How long do we keep who answered an order, now that no retention rule exists? · round 1, 4 of 6

- question: Do we still record the support staff member's id, and if so how long is it kept?
- scenario: The PRD records a support staff member's id on each order they answer (requirement REQ-02, message MSG-02, journey JRN-04). That is personal data. The Tech Lead found no retention rule in tiffin-orders, so "kept as long as the order record" means no limit. A delete is an L task that does not fit 1 wave, and a period nobody enforces is a promise we cannot keep.
- example: "Orders record the answer time and whether the restaurant or support answered. The id of the support staff member is not recorded. Messages say 'answered by support'."
- recommendation: A — It adds no personal data and keeps the budget; nothing in the job needs the individual's id, and it can be added later with its retention rule.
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
- answer: A — Record "support" only, not the staff member. REQ-02, MSG-02 and JRN-04 drop the staff name or id and say "answered by support". The Privacy line keeps only answer time and restaurant-or-support, and its personal-data basis (ASM-12) is removed. ASM-12 closes as not needed. Per-staff accountability goes on the Later list (needs a retention delete and Legal's answer first).
- answered-by: acting
- round: 1
- applies-to: 1

## Q5 — Do we build on the bet that support can work a queue faster than phoning blind? · round 1, 5 of 6

- question: The shape rests on assumption ASM-03: support works a sorted queue faster than they phone restaurants. Do we build on it as a bet with the kill test already written, or check it first?
- scenario: Support "cannot keep up" at dinner. The queue gives a sorted list and one-click accept or cancel, but a person still decides each order. Only real dinner services show whether it is faster. The kill test is already in the PRD: more than 10% unanswered after 15 minutes on 3 or more dinner services in the 4 weeks after release.
- example: "ASM-03 is a bet only real dinner services can settle. Accepted risk, confirmed at release. It is shown false if, on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes; automatic decline then moves to the top of the later list."
- recommendation: A — The kill test and fallback are in the PRD, and being wrong costs about one wave; a time study of phoning would not settle the assumption.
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
- answer: A — Accepted risk, build on the bet. Confirmed or shown false at release: false if, on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes; automatic decline then moves to the top of the later list.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- shown_false_by: more than 10% of orders still unanswered after 15 minutes on 3 or more dinner services in the 4 weeks after release

## Q6 — Which of the nine remaining assumptions do we accept as bets at their defaults? · round 1, 6 of 6

- question: Which of assumption ASM-01, assumption ASM-02, assumption ASM-04, assumption ASM-05, assumption ASM-06, assumption ASM-07, assumption ASM-08, assumption ASM-09 and assumption ASM-13 do we accept as bets at the defaults the PRD names, and which do we go through one by one?
- scenario: All nine are assumed and none can be checked before release; only real use settles them. A live PRD carries no open assumption at the gate, so each is closed as accepted-risk (stage release) or decided on its own. Defaults if false: ASM-01 (orders unanswered per night): size the queue on 2 weeks of data. ASM-02 (a wave is about 6 M): re-size with the Tech Lead. ASM-04 (no launch or date): add a dated trigger. ASM-05 (a notification channel exists outside these repos): push or SMS becomes an L later. ASM-06 (customers return to the app): push or SMS moves up. ASM-07 (no free text): add reasons to the list. ASM-08 (dinner window): re-set once. ASM-09 (the figures): the PM re-sets them once. ASM-13 (30 seconds is enough): use the workable figure.
- example: "ASM-02, ASM-04, ASM-05, ASM-07, ASM-08 and ASM-13 are bets only real use settles. Accepted risk, confirmed at release at the defaults in the assumptions table. ASM-01, ASM-06 and ASM-09 are decided one by one."
- recommendation: A — The six are cheap to reverse and move no other decision; the other three set the problem size, who is left unserved and the number success is judged by.
- rests-on: none of the nine can be checked before release [assumed]; the defaults are in the PRD [observed: docs/prd/INIT-TIF-009/1.md assumptions]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept the six cheap-to-reverse ones (ASM-02, ASM-04, ASM-05, ASM-07, ASM-08, ASM-13) as accepted-risk at their defaults; go through ASM-01, ASM-06 and ASM-09 one by one. | The three that set problem size, who is served and the success number get a real decision | Three more questions next round | accepted-risk |
| **B** | Accept all nine as accepted-risk at their defaults. | Fastest | The figures, problem size and unserved customers pass unseen | accepted-risk |
| **C** | Go through all nine one by one. | Most scrutiny | Nine questions for assumptions nobody can check yet | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accept ASM-02, ASM-04, ASM-05, ASM-07, ASM-08 and ASM-13 as accepted-risk at their PRD defaults, confirmed at release. ASM-01, ASM-06 and ASM-09 are decided one by one next round. ASM-06 and ASM-05 together decide whether customers who leave the app ever hear back.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- shown_false_by: real use after release shows the default does not hold: the 10% unanswered kill test, or the 2-week data re-set

## Q7 — What does the restaurant tablet show when its answer is refused? · round 2, 1 of 5

- question: When support has already answered an order and restaurant staff then tap accept or reject, what does the tablet show them (assumption ASM-14)?
- scenario: requirement REQ-04 says the PRD must tell the truth about what a restaurant sees. The PRD says "a restaurant may see an unexplained error" and marks it assumed (evidence none). The tablet is in tiffin-restaurants, outside the three repos in the budget and not changed in this phase. This is checkable from code, so it is asked of the Tech Lead and not carried to grounding. It is a different case from Q2 (a cancelled order dropping off the waiting list): this is the second tap.
- example: "When the orders service refuses a second answer, tiffin-restaurants passes the tablet a generic server error (HTTP 500) with no reason; the tablet client is not in the code, so how it shows that is unknown."
- recommendation: A — The Tech Lead read tiffin-restaurants and found the refusal is lost and replaced by a bare 500, which is the PRD's assumed case; no other option fits what the code shows.
- rests-on: the tablet client is outside the three repos [observed: docs/prd/INIT-TIF-009/1.md seams]; tiffin-restaurants turns the orders service's 409 into a bare 500 [observed: tiffin-restaurants app/routes.py:24, :30]; how the tablet displays a 500 [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tablet gets an unexplained or generic error; nothing says the order was already answered. | PRD wording stands as written | Restaurant staff stay confused; stays first tablet item in Later | confirmed |
| **B** | Refuted: the tablet shows something else (a silent success, a crash, a retry loop, or an error naming the cause). | PRD says what really happens | A silent success would let a restaurant cook a cancelled order believing its tap worked | refuted |
| **C** | Cannot tell from the code. | Honest | ASM-14 carried to grounding; PRD keeps "may see" wording | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Confirmed with two corrections. tiffin-restaurants turns the orders service's 409 (reason such as order_is_cancelled) into a bare HTTP 500 with the reason dropped; how the tablet shows a 500 is not in the code. Correction 1: the orders service does not always keep the first answer; cancel is allowed from PLACED or ACCEPTED, so support accepts then the restaurant rejects succeeds with no error. A 409 happens only for support accepted then restaurant accepts, support cancelled then restaurant accepts, and support cancelled then restaurant rejects. Correction 2: the tablet drops an order from its waiting list on any event after order.placed, so the second tap mostly happens on a stale screen.
- answered-by: acting
- round: 2
- applies-to: 1
- asked-to: tech-lead
- evidence: observed
- checked-by: tech-lead, tiffin-restaurants app/routes.py:24 and :30, app/subscriber.py:5-8; tiffin-orders app/routes.py:13-21 and :55

## Q8 — Support accepts, then the restaurant rejects: which answer stands? · round 2, 2 of 5

- question: When support has accepted a silent order for a restaurant and the restaurant then taps reject, which answer stands, and what does the customer see?
- scenario: requirement REQ-04 and contract CTR-01 say the first answer stands and a second is refused. The Tech Lead read the code (Q7): that holds only for three cases. The orders service allows cancel from placed or accepted (tiffin-orders app/routes.py:55), so after a support accept, a restaurant reject succeeds and the customer, told yes, is later told no. It is a user-visible outcome and a rule in tiffin-orders (inside the 3-repo budget), so it blocks.
- example: "Once an order has an answer, any later answer is refused by the orders service and the first stands: support accepts, then a restaurant reject changes nothing. A restaurant that cannot make the order must phone support; a tablet message for that is first among tablet items in Later. The restaurant sees the same unexplained error."
- recommendation: A — The job is one clear answer for the customer, and A makes REQ-04 true everywhere for a small change inside the budget; B contradicts the job and C adds a rule the pain does not need.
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
- answer: A — One answer per order. Once support or the restaurant has accepted or cancelled, the orders service refuses any later accept, reject or cancel and the first answer stands; REQ-04 and CTR-01 stay as written. A restaurant that cannot make a support-accepted order cannot say so through the tablet and must phone support; a tablet message for that case goes first among the Later tablet items, and the restaurant sees the same unexplained error. Revise adds an orders-service task so a cancel or reject after any answer gets the same refusal. Assumed: the change fits in tiffin-orders and one wave (Tech Lead sizes it). The owner should know at the merge that restaurants have no tablet way to withdraw an accepted order until the Later item ships.
- answered-by: acting
- round: 2
- applies-to: 1

## Q9 — Do we accept the success figures as a bet? · round 2, 3 of 5

- question: For assumption ASM-09: do we build on the PRD's assumed figures (95% of dinner-time orders answered within 10 minutes; kill at more than 10% unanswered after 15 minutes; support's cancel allowed after 15 minutes; guardrail of at most 15% cancelled) as a bet, with one re-set after 2 weeks of data?
- scenario: Nothing records answer times today, so none of the five figures can be checked before release; only recorded dinner services settle them. Requirements REQ-06, REQ-10 and REQ-14 take their 10- and 15-minute bounds from them, and success is judged by them. A live PRD carries no open assumption, so this closes as accepted-risk or is decided on its own.
- example: "ASM-09 is a bet only recorded dinner services can settle: the figures are accepted as a risk at release. It is shown false if the first 2 weeks of recorded answer times show them clearly unreachable or trivially met; the PM then re-sets them once."
- recommendation: A — Nobody can measure before the answer time is recorded, and the PRD already allows one re-set from real data; waiting only delays the first number.
- rests-on: no answer times are recorded today [observed: docs/prd/INIT-TIF-009/1.md intent]; the five figures are the outline's starting figures [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk at the PRD's figures; the PM may re-set them once after 2 weeks of recorded data, writing the old figure, new figure and the data. | Starts now; the re-set rule is already in the PRD | If the figures are far off, 2 weeks of dinner services are judged against a wrong bar | accepted-risk |
| **B** | Decide other figures now; the old ones are overridden. | A target believed from day one | No data for these either; reopens the bounds in REQ-06, REQ-10, REQ-14 and the message text | overridden |
| **C** | Open: the figures are brought measured at the decision packet. | Honest | Holds the gate; nothing can be measured until the build exists | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accepted risk at the PRD's figures (95% within 10 minutes; kill at more than 10% unanswered after 15 minutes; cancel allowed after 15 minutes; guardrail 15%), confirmed at release. Shown false if the first 2 weeks of recorded answer times show them clearly unreachable or trivially met; the PM then re-sets them once, recording the old figure, new figure and the data. The first 2 weeks are judged against a bar that may be wrong; the one-time re-set is the guard.
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: assumed
- shown_false_by: the first 2 weeks of recorded answer times show the figures clearly unreachable or trivially met

## Q10 — Do customers return to the app while they wait? · round 2, 4 of 5

- question: For assumption ASM-06: do we build on the bet that customers return to the app while they wait, so a status shown in the app reaches them?
- scenario: The customer view (requirements REQ-13 and REQ-16) only reaches someone who has the app open. A customer who closes the app after ordering hears nothing in this phase (push or SMS is Later, and assumption ASM-05 says no notification channel exists in these repos). Only real use shows how many return. The default if false is in the PRD: those customers are unserved and push or SMS moves up; open question OPQ-01 counts them (orders answered more than 15 minutes after placement, as a proxy). A live PRD carries no open assumption.
- example: "ASM-06 is a bet only real use settles: customers return to the app while they wait. Accepted risk, confirmed at release; shown false if, in the first 4 weeks after release, many orders are answered more than 15 minutes after placement and customers still phone support. Push or SMS then moves up the Later list."
- recommendation: A — Push or SMS is an L outside the budget, and the PRD already names the fallback and the proxy that would show it false; deciding now would add cost for a customer count nobody has.
- rests-on: push or SMS needs a channel not in these repos [observed: docs/prd/INIT-TIF-009/1.md Later list, assumption ASM-05]; customers return to the app while they wait [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: build on it; shown false at release if the OPQ-01 proxy shows many late-answered orders and customers still phone support. | Starts now; the fallback and the counting proxy exist | Customers who leave the app still call support until push or SMS ships | accepted-risk |
| **B** | Decide now that customers do not return: bring push or SMS in. | Reaches customers who leave | Needs a channel that does not exist in these repos (an L); outside the 1-wave, 3-repo budget; goes back to the outline | overridden |
| **C** | Open: app session data is brought at the decision packet. | Real evidence before the gate | Holds the gate; the data may not exist | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accepted risk: build on the bet that customers return to the app while they wait; confirmed at release by the PM. Shown false if, in the first 4 weeks after release, many orders are answered more than 15 minutes after placement (the OPQ-01 proxy) and customers still phone support; push or SMS then moves up the Later list. Customers who close the app hear nothing in this phase.
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: assumed
- shown_false_by: in the first 4 weeks after release many orders are answered more than 15 minutes after placement and customers still phone support

## Q11 — Do we size the queue on a guess of unanswered orders? · round 2, 5 of 5

- question: For assumption ASM-01: how many orders go unanswered per night is not measured. Do we build on that as a bet, sizing the queue from recorded data after 2 weeks?
- scenario: The problem size is the support lead's account only (brief MAN-2570); nothing records answer times today, so it cannot be checked before release. It sets how large the support queue is at dinner (requirements REQ-05 and REQ-06) and, with assumption ASM-03, whether one support shift can keep up. The default if false is in the PRD: size the queue on recorded data after 2 weeks and re-set the figures once (assumption ASM-09). A live PRD carries no open assumption.
- example: "ASM-01 is a bet only recorded dinner services settle: how many orders go unanswered per night. Accepted risk, confirmed at release; the first 2 weeks of recorded answer times size the queue, and the figures are re-set once if the count is far off."
- recommendation: A — The build itself records the first real count, and the shape does not change with a larger or smaller count inside one dinner service.
- rests-on: no answer times are recorded today [observed: docs/prd/INIT-TIF-009/1.md intent]; the support lead's account is the only evidence [observed: brief MAN-2570]; the count is small enough for one shift to work [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: build on it; confirmed or shown false from the first 2 weeks of recorded answer times. | Starts now; recording is the first thing this item builds | Support may be over- or under-prepared for the first dinners | accepted-risk |
| **B** | Ask the support lead for a rough count per dinner now, and bring it. | An anecdote before the build | Not a measure; cannot be checked; delays the answer | overridden |
| **C** | Open: a measured number is brought at the decision packet. | Honest | Holds the gate; no number exists until answer times are recorded | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accepted risk: build on it; confirmed at release. The first 2 weeks of recorded answer times confirm it or show it false (a count one support shift cannot work, which also bears on ASM-03); if the count is far off the figures are re-set once (ASM-09).
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: assumed
- shown_false_by: the first 2 weeks of recorded answer times show a count one support shift cannot work
