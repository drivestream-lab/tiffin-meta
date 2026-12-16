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

# Questions — INIT-TIF-005

## Q1 — Record late accept attempts against the order? · round 1, 1 of 7

- question: Do we accept one extra record per refused late accept (the attempt and its time, kept with the order) so the kill number can be counted?
- scenario: INIT-TIF-005 candidate 1. Requirement REQ-06 records the attempt and its time so the kill number can be counted (open question OPQ-01). The kill is more than 10% of deadline declines followed by a late accept attempt. Without the record the kill cannot be counted. It is a new data flow (late attempt, to server-store, visible to support and the restaurant, kept as long as the order, basis not-personal), a one-way door, so it blocks spec. The refusal itself is message MSG-05.
- example: When a restaurant tries to accept an order that was declined at the deadline, the accept is refused and the attempt and its time are recorded against the order, naming no person. The count of such orders over the 4 weeks after wave 1 is the kill number.
- recommendation: A — It is the only option that lets the stated kill threshold fail on evidence, and it holds no personal data. Without it the kill clause is untestable.
- rests-on: late accept attempts reach the orders service [none]; the record names no person [observed: PRD nfr Privacy]; kill threshold 10% [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Record each refused late accept (attempt + time) against the order; no person named | Kill number counted from the order record; the requirement stands as written | One new stored record per late attempt; assumption ASM-11 (late attempts reach the orders service) must hold, else the kill cannot be counted |
| **B** | Do not record; measure the kill another way (e.g. sample restaurant calls to support) | No new data flow | Kill number becomes a guess or hand count; the 10% threshold cannot be shown false; the requirement and the data flow are dropped |
| **C** | Record only a count per order, no time | Smaller record | Cannot tell attempts after the deadline from those just before it; weaker kill signal |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — Record each refused late accept (attempt + time) against the order; no person named
- answered-by: acting
- round: 1
- applies-to: 1

## Q2 — Is support told when a restaurant makes a late accept attempt? · round 1, 2 of 7

- question: When a restaurant tries to accept an order already declined at the deadline, should support see that on the order in the console, or is it only counted?
- scenario: Candidate 1 of INIT-TIF-005. The attempt is refused and recorded (requirement REQ-06). Open question OPQ-02 (non-blocking, owner PM, default A) left undecided whether support is told. Support can accept or cancel waiting orders only in wave 2 (requirement REQ-11); a declined order cannot be revived in wave 1 (state STA-03). Showing the attempt is a new thing support sees (internal staff, not personal data). It is cheap to change later, so it does not block.
- example: The late accept attempt and its time are counted for the kill number only; support does not see it on the order.
- recommendation: A — A declined order is final in wave 1, so support has no action that seeing the attempt would unlock; B can be added later using the measured count of attempts.
- rests-on: a declined order cannot be revived in wave 1 [observed: PRD state STA-03 and decision PDC-07]; late attempts are rare enough to leave unseen [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Counted only; support is not told | Smallest console change; wave 2 stays as scoped | A restaurant that tried to accept a declined order and the customer are not linked for support; nobody phones the restaurant |
| **B** | Shown on the order in the console ("restaurant tried to accept at the time") | Support can phone the restaurant and help the customer | Adds a field and a message to the console; a declined order still cannot be revived, so support can act only outside the system |

- raiser: product-manager
- blocks: false
- kind: exposure
- answer: A — Counted only; support is not told
- answered-by: acting
- round: 1
- applies-to: 1

## Q3 — Can the restaurant see "declined at deadline"? Cut, later or bring in · round 1, 3 of 7

- question: The outline accepted that restaurant staff may find an order decided without them, on the condition that the restaurant can see it was "declined at deadline". Without touching the tablet that may not show. What do we do about it?
- scenario: Candidate 1 of INIT-TIF-005. Open question OPQ-03 (non-blocking, owner PM, default later). The PRD touches 3 repos in 2 waves and does not change the restaurant tablet (repo tiffin-restaurants). Showing the restaurant the deadline decline needs a tablet change: cost 1 repo, 1 wave. This is discovered surface, put as cut, later or bring-in. A restaurant that tries to accept is told by message MSG-05 (requirement REQ-05); one that does not try never sees the decline (assumption ASM-14, the tablet shows a refusal in readable words, is unchecked). Bring-in raises the budget.
- example: Restaurant sight of "declined at deadline" without the tablet is later: it needs one more repo (tiffin-restaurants) and one wave, and is revisited with tablet reminders once the share of deadline declines and the count of late accept attempts are measured.
- recommendation: B — The late-accept record decided in Q1 will measure how many restaurants are affected before we pay for a fourth repo; bring-in changes the budget before any evidence.
- rests-on: the tablet is a separate repo that this phase does not change [observed: PRD constraints]; the tablet shows a refused accept in words staff can read [none]; restaurant staff mostly answer before the deadline [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: not this item; the restaurant learns only through the refusal if it tries to accept | Budget stays 3 repos, 2 waves | Staff may keep preparing declined food until they try; the outline condition is dropped, not met |
| **B** | Later: named in the PRD's Later list next to tablet reminders, revisited once deadline declines are measured | Budget holds; measured data shows whether it is needed; both tablet items can share one 4th-repo wave | Staff exposed to an order decided without them for at least this phase |
| **C** | Bring in: add the tablet repo, 1 wave, restaurants see "declined at deadline" | Restaurants see why an order vanished; fewer wasted meals | Budget rises to 4 repos and a third wave; reshapes the PRD; delays wave 1 |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: B — Later: named in the PRD's Later list next to tablet reminders, revisited once deadline declines are measured
- answered-by: acting
- round: 1
- applies-to: 1

## Q4 — Should a push or text message tell the customer when the app is closed? Cut, later or bring in · round 1, 4 of 7

- question: The PRD tells the customer in the app only. A customer who orders and then closes the app learns the outcome only on opening it. Do we add a push or text message?
- scenario: Candidate 1 of INIT-TIF-005. Open question OPQ-04 (non-blocking, owner PM, default later). Requirement REQ-08 shows the outcome on the order screen only. A message sent outside the app is a new data flow and a new exposure (a message to a person), needing a notification channel in tiffin-customer-app and likely consent, and the Legal Adviser answers what we may send. A customer told nothing outside the app may phone support, the cost this item is meant to remove. Discovered surface, so cut, later or bring-in.
- example: A push or text message to the customer when the app is closed is later: this phase tells the customer in the app only; it is revisited once calls to support about waiting orders are measured and the Legal Adviser has answered on consent.
- recommendation: B — In-app status removes the need to phone for customers who look; whether closed-app customers still call is unmeasured, and a message outside the app brings consent that the Legal Adviser must settle first.
- rests-on: the PRD tells the customer in the app only [observed: PRD requirements REQ-07 to REQ-09]; closed-app customers will still phone support [assumed]; consent needs are unknown [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: the app only, no message outside it | No consent or channel work; 2 waves hold | Customers who close the app still wait without knowing; they may phone support |
| **B** | Later: named in the PRD's Later list; revisit once calls to support are measured (assumption ASM-12) | Budget holds; consent can be settled first; evidence decides | Closed-app customers are not told in this phase |
| **C** | Bring in: push or text at the outcome, a 3rd wave, consent settled with the Legal Adviser | Reaches closed-app customers | Third wave; new data flow and consent; delays wave 1 |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: B — Later: named in the PRD's Later list; revisit once calls to support are measured
- answered-by: acting
- round: 1
- applies-to: 1

## Q5 — Can the orders service record a timed outcome for a silent order without touching the restaurant tablet? · round 1, 5 of 8

- question: Assumption ASM-05 (a kill assumption: the shape rests on it): the order service can record a timed outcome without touching the tablet. Evidence none (checkable); confirm-by tech lead, grounding. Is it confirmed, refuted, or carried?
- scenario: Candidate 1 of INIT-TIF-005. Requirement REQ-01: an order placed for 5 minutes with no answer becomes declined with source "deadline" and the time recorded; requirement REQ-03: if the decision could not be applied it is retried and stays visible. The budget is 3 repos (tiffin-orders, tiffin-customer-app, tiffin-console) and 2 waves; the tablet is untouched. If the orders service cannot decide a silent order by itself, the shape does not hold at its budget. This round now has 8 questions (raised from 7).
- example: Assumption ASM-05 is refuted as written (checked by the tech lead in tiffin-orders): the waiting state lives in the orders service, so the tablet repo does not return; but there is no declined state, no timer, no source or time on an outcome, and no retry.
- recommendation: B — The tech lead read the source and found these gaps; a check by the person who can check beats carrying it.
- rests-on: the waiting state lives in tiffin-orders and the accept API allows only placed to accepted [observed: tiffin-orders app/routes.py, read by the tech lead]; no declined state exists in the shared order status [observed: tiffin-common OrderStatus, read by the tech lead]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tech lead checked the orders service code and it can hold a timer and set a declined state with source and time | REQ-01 and REQ-03 stand; budget holds | Needs a check; the code does not show it | confirmed |
| **B** | Refuted: the orders service cannot do this as the PRD states it (no declined state, no timer, no source or time on an outcome, no retry) | Learned before spec, with real costs | Reshapes unless the product manager decides a replacement now | refuted |
| **C** | Carried to grounding: not checked now | No delay | A refutation after the gate costs a reshape after every round | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — Refuted as written: the tablet repo does not return, but there is no declined state, no timer, no source or time on an outcome, and no retry or persistence for REQ-03
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: tech-lead, source tiffin-orders app/routes.py and tiffin-common OrderStatus (read, not run)

## Q6 — Is "declined" a new order state, or the existing "cancelled" with a source of "deadline"? · round 1, 6 of 8

- question: State STA-03 "declined" and requirement REQ-01 say the order becomes declined with source "deadline". The orders service has no declined state. Which do we decide?
- scenario: Candidate 1 of INIT-TIF-005. Requirement REQ-05 already says "declined or cancelled", two words. The budget is 3 repos (tiffin-orders, tiffin-customer-app, tiffin-console) and 2 waves. A new distinct state means a change in tiffin-common (the shared order status), a 4th repo, which is discovered surface. Reusing "cancelled" with a source and a time keeps 3 repos, and "declined" becomes the customer's word (message MSG-03 is already neutral). The timer and the persistence and retry design for requirement REQ-03 stay open for grounding. This replaces refuted assumption ASM-05.
- example: "Declined" is the customer's and the PRD's word for the existing cancelled outcome; the order records the source (restaurant, deadline, support, or customer) and the time. No new shared order state is added, so the phase stays at 3 repos and 2 waves.
- recommendation: A — It keeps the budget and every earlier answer, gives the customer the same clear no, and the source field the PRD already requires carries the difference. B pays a fourth repo for a label.
- rests-on: the shared status has no declined state [observed: Q5, tech lead's check of tiffin-common]; decision source and time are recorded per order [observed: PRD PDC-06]; a restaurant-cancelled order can be told apart by source [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | One outcome, two names: the product's "declined" is the existing "cancelled" with source (restaurant, deadline or support) and time; no new shared state | Budget holds at 3 repos and 2 waves; the candidate is revised, not reshaped | Counts must filter by source; the source needs a customer value so a customer cancel is not shown as declined |
| **B** | Bring in: add a distinct declined state in tiffin-common (4th repo, 1 more wave) | One word everywhere; cleaner counts | Budget rises to 4 repos and 3 waves before any evidence; reshapes the PRD |
| **C** | Go back to the outline (reshape) | Honest if the cost is unacceptable | Throws away answered rounds; needs the owner's budget decision |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: A — One outcome, two names: "declined" is the customer's and the PRD's word for the existing cancelled outcome; the order records the source and the time; no new shared order state
- answered-by: acting
- round: 1
- applies-to: 1

## Q7 — Are late accept attempts visible to the orders service, so the kill number can be counted? · round 1, 7 of 9

- question: Assumption ASM-11 (a kill assumption): late accept attempts are visible to the orders service. Evidence none (checkable); confirm-by tech lead, grounding. If false, the kill number cannot be counted and the shape is reshaped.
- scenario: Candidate 1 of INIT-TIF-005. The kill is more than 10% of deadline declines followed by a late accept attempt from the restaurant in 4 weeks. Requirement REQ-05 refuses a restaurant's accept on a decided order (message MSG-05); requirement REQ-06 records the attempt and its time (decision Q1). This round has 9 questions (raised from 8).
- example: Assumption ASM-11 is confirmed (checked by the tech lead in tiffin-orders, app/routes.py): every late accept sent reaches the orders service, which can store the attempt and its time against the order, on durable storage for the 4-week window.
- recommendation: A — It is a checkable fact the kill number rests on, and the tech lead read the only accept path.
- rests-on: POST /orders/{id}/accept is the only accept path and returns 409 on a cancelled order [observed: tiffin-orders app/routes.py, read by the tech lead]; a refreshed tablet hides a declined order, so the count is attempts sent, not intent [observed: tiffin-restaurants app/subscriber.py, read by the tech lead]; no other callers outside the repos [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tech lead checked the code; every late accept sent reaches tiffin-orders and the attempt and time can be stored | Kill number can be counted; REQ-06 stands | The endpoint must change and storage must be durable | confirmed |
| **B** | Refuted: some late attempts never reach the orders service | Learned before spec | Reshape, or a tablet change (4th repo) | refuted |
| **C** | Carried to grounding | No delay | A late refutation costs a reshape after the gate | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed, with two conditions: the accept endpoint must record the attempt and its time on a refusal, and the record needs durable storage for the 4-week window
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: tech-lead, source tiffin-orders app/routes.py and tiffin-restaurants app/subscriber.py (read, not run)

## Q8 — The accept endpoint cannot tell a restaurant from support. Count every refused accept, or add a caller field? · round 1, 8 of 9

- question: Assumption ASM-15 (a kill assumption in the manifest): restaurants answer through the orders API's accept today, so a refusal is a change in tiffin-orders only. The tech lead's reading (Q7): the accept endpoint is in tiffin-orders only; both tiffin-restaurants and tiffin-console call it with no caller field.
- scenario: Candidate 1 of INIT-TIF-005. The kill counts late accept attempts "from the restaurant" (requirement REQ-06, decision Q1). With no caller field, a refused accept by support (wave 2, the race in requirement REQ-12) would be counted as a restaurant's. Adding a caller field means the caller changes: tiffin-restaurants is not in the budget, a 4th repo. Budget: 3 repos, 2 waves.
- example: Assumption ASM-15 is confirmed (tech lead's reading in Q7): the accept endpoint is in tiffin-orders only. Every refused accept on a decided order is recorded with its time, whatever its caller; the kill counts these as late accept attempts, and support's few stay a known, small overcount.
- recommendation: A — The kill is a rough 10% bar; support's refused accepts are the rare race, so overcounting is small and a fourth repo to separate them is a poor trade before any evidence.
- rests-on: the accept endpoint has no caller field and both restaurants and console call it [observed: tiffin-orders app/routes.py, read by the tech lead in Q7]; support rarely accepts an order that is already decided [assumed]; no caller outside the repos [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: count every refused accept on a decided order, whatever the caller; the kill reads "late accept attempts" | ASM-15 closes; refusal and record stay in tiffin-orders; 3 repos hold | Kill number slightly overcounts; the words "from the restaurant" are dropped | confirmed |
| **B** | Refuted: add a caller field, so tiffin-restaurants and tiffin-console change; 4th repo, 1 wave | Kill counts restaurants only | Budget rises before any evidence; reshapes the PRD | refuted |
| **C** | Carried to grounding: tech lead checks whether callers can be told apart without a caller field | No delay | The kill wording stays unsettled | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: every refused accept on a decided order is counted whatever the caller; the kill reads "late accept attempts"; a caller field is added later as a budget change if support accepts exceed about 1 in 10 of refused accepts
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: tech-lead, source tiffin-orders app/routes.py (read in Q7, not run)

## Q9 — Who handles the refund when a paid order is auto-declined at the deadline? · round 1, 9 of 10

- question: Refunds are out of scope (the brief), but an order declined by the deadline for a customer who has already paid leaves them without food and possibly out of pocket. Who handles it, and what is the customer told?
- scenario: Candidate 1 of INIT-TIF-005. Message MSG-03 tells the customer only "This order could not be accepted" and that they can order again or choose another restaurant; it says nothing about money. The PRD says support handles refunds case by case until a separate item exists. Assumption ASM-07 (a declined or unanswered order needs no refund work in this item) has evidence none; whether payment is taken at placement is checkable. If it is, every deadline decline strands a payment, and at up to 15% of orders (the success bound) support handles it by hand at the dinner peak. The Legal Adviser answers what we may promise a customer about money. This round has 10 questions (raised from 9).
- example: If an order the customer has already paid for is declined at the deadline, support refunds it by hand until a separate refund item exists; the Product Lead opens that item before wave 1 ships. This item changes nothing about payments.
- recommendation: B — It keeps payments out of scope as the brief asks, but names the handler and a date, so a stranded payment is not left to chance at a 15% volume.
- rests-on: payments and refunds are out of scope [observed: the brief]; message MSG-03 says nothing about money [observed: PRD messages]; payment is taken at placement [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Out of scope as written: support handles refunds case by case until a separate refund item exists; the message stays money-free | Budget and scope hold | The handler is unnamed and undated; load lands on support at the peak |
| **B** | A plus naming: support is the handler; the PRD states the expected volume (up to 15% of orders); the Product Lead opens the separate refund item before wave 1 ships | Same budget; the gap has an owner and a date | The refund item is a hard dependency before ship; wave 1 slips if it slips |
| **C** | Bring in: the message and flow cover refunds (a payments change to be priced) | Customer's money dealt with at the decline | Payments are out by the brief; raises the budget before the facts |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: B — Support refunds by hand; the PRD names support as handler and states the expected volume (up to 15% of orders); the Product Lead opens the separate refund item before wave 1 ships; the message stays money-free
- answered-by: acting
- round: 1
- applies-to: 1

## Q10 — Are unanswered orders frequent enough to matter? · round 1, 10 of 10

- question: Assumption ASM-02 (a kill assumption: the whole shape rests on it): unanswered orders are frequent enough to matter. Evidence assumed (only the support lead's account in the brief, no counts). Confirm-by product manager, release. Shown false by: the count of unanswered orders in the first 4 weeks is tiny.
- scenario: Candidate 1 of INIT-TIF-005. If silent restaurants are rare, the 5-minute deadline, the console view and the customer status are built for a small problem, and the success bound (at most 15% deadline declines) passes trivially. Nobody has counted. The related assumption ASM-12 (frequency and cost, support lead's account only) is parked to the PRD gate with the support lead.
- example: Assumption ASM-02 is accepted as a risk: unanswered orders being frequent enough to matter is a bet that only live use settles; it is shown false if the count of unanswered orders in the first 4 weeks after wave 1 is tiny, checked at release by the product manager.
- recommendation: A — A market bet that only real use settles is the right case for accepted risk, wave 1 can be switched off, and the PRD states what would show it false.
- rests-on: the support lead says support cannot keep up at dinner [observed: the brief]; there is no count of unanswered orders [observed: PRD problem evidence]; wave 1 can be switched off [observed: PRD nfr Rollback]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: go on; checked at release; shown false if unanswered orders in the first 4 weeks are tiny | No delay; wave 1 can be switched off | If false, 3 repos and 2 waves are built for a small problem | accepted-risk |
| **B** | The Product Lead brings the support lead's weekly count of unanswered orders | Replaces a belief with a number before spec | Waits on the support lead; a tiny count stops or re-scopes now | confirmed |
| **C** | Refuted: unanswered orders are rare | Learned before spec | Reshape or stop | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted risk: checked at release; shown false if the count of unanswered orders in the first 4 weeks is tiny
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q11 — What do we do with the remaining open assumptions that do not kill the shape? · round 1, 11 of 11

- question: Nine assumptions are still open and were never asked. Which closes do we take, together?
- scenario: Candidate 1 of INIT-TIF-005. A live PRD carries no open assumption at the gate. These are low-stakes and cheap to reverse: assumption ASM-01 (the console can count unanswered orders; checkable, tech lead, grounding), assumption ASM-03 (a restaurant can answer just after the deadline), assumption ASM-04 (the tablet may still show an order after it is declined), assumption ASM-06 (declined orders cost fewer sales than waiting orders), assumption ASM-08 (wrongful declines are rare enough to live without reversal in wave 1), assumption ASM-09 (5 minutes is quick enough for a customer yet long enough for a busy kitchen), assumption ASM-10 (the baseline acceptance rate is obtainable; checkable, support lead, PRD gate), assumption ASM-13 (the 15%, 10% and 5-point limits are proposals), assumption ASM-16 (tablet faults are not a large share of restaurant silences). Settled elsewhere: assumption ASM-02 (Q10), assumption ASM-05 (Q5, Q6), assumption ASM-07 (Q9, grounding), assumption ASM-11 (Q7), assumption ASM-12 (support lead, PRD gate), assumption ASM-14 (the tablet's refusal text, grounding), assumption ASM-15 (Q8). A checkable fact is checked or carried, never accepted as risk; only a bet that real use settles is accepted as risk.
- example: Assumptions ASM-01 and ASM-10 are carried (ASM-01 to grounding, owner tech lead, if false the count is built in the orders API; ASM-10 to the support lead at the PRD gate). Assumptions ASM-03, ASM-04, ASM-06, ASM-08, ASM-09, ASM-13 and ASM-16 are accepted as risks, each checked at release by the product manager against its stated shown-false test.
- recommendation: A — The two checkable facts go to whoever can check them, and the seven bets only live use can settle each already name what shows them false; none kills the shape and wave 1 can be switched off.
- rests-on: each bet names its shown-false test [observed: PRD manifest assumptions]; wave 1 can be switched off [observed: PRD nfr Rollback]; the baseline rate is obtainable [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Subset by kind: carry ASM-01 to grounding (tech lead) and ASM-10 to the support lead at the PRD gate; accept the seven bets (ASM-03, 04, 06, 08, 09, 13, 16) as risks checked at release against their own shown-false tests | Each close fits when its truth can be known; no delay | The seven are unmeasured until release | accepted-risk |
| **B** | Go through them one by one (nine more questions) | Maximum scrutiny | Past the round's cap of 15 questions; delay for low stakes | carried |
| **C** | Accept only the three tied to the numbers (ASM-08, 09, 13) as risks now; carry the other six to the PRD gate | Focus on what the numbers rest on | Six stay open into the gate, which refuses open assumptions | accepted-risk |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — ASM-01 carried to grounding (tech lead) and ASM-10 carried to the support lead at the PRD gate; ASM-03, ASM-04, ASM-06, ASM-08, ASM-09, ASM-13 and ASM-16 accepted as risks, checked at release against their shown-false tests
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
