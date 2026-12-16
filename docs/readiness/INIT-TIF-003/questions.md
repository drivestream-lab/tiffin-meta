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

# Questions — INIT-TIF-003

## Q1 — Paid orders that auto-decline: cut, later, or bring in? · round 1, 1 of 6

- question: If auto-declining a paid order needs a refund step, do we cut it (hold the decline for paid orders), push it later, or bring it into this phase? (open question OPQ-01, blocking; also kill assumption ASM-05)
- scenario: Candidate 1 auto-declines a silent order at 5 minutes and tells the customer the order is cancelled, with no mention of money. The brief puts payments and refunds out. If a customer has already paid at placing, a cancelled order with no refund leaves them out of pocket and sends them to support, which is the problem this item exists to remove. Nobody has checked whether payment is taken at placing, so the PRD cannot decide alone.
- example: "An order with payment taken that nobody answers stays waiting and is not auto-declined until the refund step is owned; only orders with no payment taken are auto-declined (open question OPQ-01 closed: cut)."
- recommendation: A — It keeps the approved budget and never cancels a paid order without a refund; grounding then shows how many orders A leaves silent, so C can be asked with a real number instead of a guess.
- rests-on: payment may be taken at placing [assumed]; the brief puts refunds out [observed: docs/outline/INIT-TIF-003.md Q3]; a refund step costs at least 1 repo and 1 wave [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | **Cut:** auto-decline only orders with no payment taken; a paid order stays waiting until the refund step is owned | Stays in 3 repos, 1 wave; never cancels money-bearing orders | If most orders are prepaid, most silent orders stay silent and the job is mostly undone |
| **B** | **Later:** auto-decline all orders; the refund step is a named later phase, support refunds by hand until then | Every silent order gets an answer now | A cancelled, paid order with no automatic refund; support load and a promise gap at launch |
| **C** | **Bring in:** build the minimum refund step in this phase (about +1 repo, +1 wave); budget raised knowingly | Full answer, no money left behind | Budget 4 repos, 2 waves; real cost unknown until grounding shows where payment state lives |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Cut: auto-decline only orders with no payment taken; a paid order stays waiting until the refund step is owned. Known gap: paid orders stay waiting; payment-at-placing check is a grounding task; the refund step is a named later item. Reopen if grounding shows most orders are prepaid.
- answered-by: acting
- round: 1
- applies-to: 1

## Q2 — Is the problem real? Orders unanswered at dinner time · round 1, 2 of 6

- question: Can we close assumption ASM-01 ("orders go unanswered at dinner time"), the claim the whole shape rests on? It is a kill assumption: if false, the shape is reshaped or stopped.
- scenario: The only source is the support lead's intake brief, with no counts (evidence assumed). The order events can show how many orders get no answer or a late answer over the last 4 weeks of dinner service (18:00 to 21:00), but nobody here can read the orders service from the product lane. A repo or data settles it, so it is asked of whoever can check it, the Tech Lead at grounding.
- example: "ASM-01 is carried to grounding, owner the Tech Lead: count orders unanswered or answered after 5 minutes at dinner service over the last 4 weeks. If fewer than 1 in 20 dinner orders go unanswered, the shape is reopened before the gate."
- recommendation: A — A count settles it cheaply and also gives the baseline the guardrail needs; C would leave the success measure with nothing that can fail.
- rests-on: the support lead says orders go unanswered at dinner time [observed: intake brief, no counts]; order events can show answer times [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Carried to grounding:** the Tech Lead counts unanswered and late-answered dinner orders over the last 4 weeks; if they are near zero the shape is reshaped before the gate | Settles it with data before the PRD is signed; the same count is the baseline for the guardrail (assumption ASM-10) | Some work happens before grounding shows the problem is real | carried |
| **B** | **Refuted:** the problem is not real at the stated size, so reshape the outline | Stops early if you already know the rate is low | Nobody has checked; refuting on a hunch drops a problem support reports | refuted |
| **C** | **Overridden:** treat the support lead's word as enough and proceed without a count | No wait | The 20% kill line and the guardrail have no baseline; the success figure cannot fail | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Carried to grounding, owner the Tech Lead: count dinner orders (18:00 to 21:00) over the last 4 weeks that go unanswered or are answered after 5 minutes. If fewer than 1 in 20 go unanswered, the shape is reopened before the gate. "Order events can show answer times" stays assumed until the check confirms it.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- asked-to: tech-lead

## Q3 — Can restaurants answer within 5 minutes at dinner time? · round 1, 3 of 6

- question: Can we close assumption ASM-11 ("restaurants can see and answer the tablet within 5 minutes at dinner time")? It is a kill assumption: if false, auto-declines exceed 20% and the shape declines food restaurants would have made.
- scenario: No one has checked this; evidence is none. Only restaurant operations can say how busy restaurants are at 18:00 to 21:00 and whether anyone watches the tablet. It is an outside party's answer, so the PM brings it, declared on that party's behalf; the code cannot settle it, and the late-answer rate from the count of assumption ASM-01 is only a proxy, which never confirms.
- example: "ASM-11 stays open until restaurant operations states how many dinner-service orders its restaurants can answer within 5 minutes; the PM brings that answer before the gate. If fewer than 80% can, the deadline or the shape is reopened."
- recommendation: C — Nobody in this lane has restaurant operations' answer, and a confirmed close without one would pass a kill assumption on a guess; C waits for it without stopping the other work.
- rests-on: restaurants answer orders by accepting or rejecting on the tablet [observed: docs/outline/INIT-TIF-003.md]; restaurants can see and answer within 5 minutes at dinner time [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Confirmed:** restaurant operations says restaurants can answer within 5 minutes at dinner time (declared; name who and the source when you record it) | Closes the kill assumption now; the deadline stays 5 minutes | Needs an actual statement from restaurant operations; without one it is a guess | confirmed |
| **B** | **Refuted:** restaurant operations says they cannot, so reshape (longer deadline or reminders, the latter over budget) | Avoids shipping a deadline restaurants miss | Reshape, and the outline's 5-minute decision is reopened | refuted |
| **C** | **Open, PM brings it:** the answer is not in hand yet, so it waits in the decision packet and the PM brings restaurant operations' answer at resolve-decisions; promote waits for it | Honest; costs nothing now; keeps the gate from passing on a guess | The PRD cannot be promoted until the answer arrives | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — Open, PM brings it: ASM-11 stays open until restaurant operations states how many dinner-service orders its restaurants can answer within 5 minutes. The PM brings that answer (who said it, the source, the 80% figure) before the gate. If fewer than 80% can, the deadline or the shape is reopened.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: product-manager

## Q4 — Does the auto-decline wording promise or blame nothing? · round 1, 4 of 6

- question: Does assumption ASM-12 hold: that the neutral auto-decline wording makes no promise and assigns no blame?
- scenario: The customer sees message MSG-04 ("the restaurant could not confirm the order in time and the order is cancelled; can place a new order or choose another restaurant; no fault, no promise, no money") when nobody at the restaurant answered. Staff or support who try to accept see message MSG-06. The reason "no restaurant answer by the deadline" shows on every surface. Refunds are out of scope and a paid order is not auto-declined (Q1). The Legal Adviser is the one who can say.
- example: "Legal confirmed that MSG-04 and the recorded reason make no promise and assign no blame, provided they never mention a refund or fault."
- recommendation: A — The wording names no fault, promise or money, so a confirm is the likely answer once Legal can quote its sources.
- rests-on: the wording promises nothing and blames no one [assumed]; no new personal data is added [observed: docs/prd/INIT-TIF-003/1.md nfr Privacy]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Confirmed:** the wording and reason make no promise and no blame (name the Legal source) | Closes ASM-12; wording can go to spec | Needs a statement quoting a Legal source | confirmed |
| **B** | **Refuted:** the wording needs a change (say what) | Fixed before release, not after | Wording reopened in the PRD | refuted |
| **C** | **Open:** Legal cannot say yet; it waits in the decision packet for the PM to bring Legal's answer | Honest | The PRD cannot be promoted until Legal answers | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — Open. Legal Adviser could not confirm: no Legal sources (terms, partner agreement, privacy notice) are in the repo. Their own reading (not a confirmation): no promise or blame in MSG-04, MSG-06 or the reason, safe only while paid orders are held back from auto-decline and the wording never mentions a refund or fault. Notes for the PRD: MSG-06 says "the customer has been told", true only if the customer has seen MSG-04 (REQ-06 says the next time they look), so soften it; the reason sits on an order tied to an identifiable customer, so label it "no new personal data; on the existing order record"; partner agreement terms on describing a restaurant's conduct need checking. The PM brings Legal's answer with quoted sources before the gate.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: legal

## Q5 — Access: no permission change; nobody can accept an auto-declined order · round 1, 5 of 7

- question: Does assumption ASM-13 hold: that no console or tablet permission changes, and support cannot accept an auto-declined order?
- scenario: Requirement REQ-03 says anyone (restaurant staff on the tablet, support in the console) who tries to accept an auto-declined order is refused and the order stays auto-declined. The console today lets support accept or reject for a restaurant; whether that path works on an auto-declined order is unchecked (assumption ASM-08). The PRD changes only tiffin-orders, tiffin-common and tiffin-customer-app. The Security Engineer can check the code.
- example: "Security confirmed that no console or tablet permission changes, and that tiffin-orders refuses acceptance of an auto-declined order from any caller."
- recommendation: A — REQ-03 puts the refusal on the order itself, so a confirm needs no permission change; the confirmation must be Security's own check of the code.
- rests-on: the order refuses acceptance whatever the console does [assumed]; no permission change is needed [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Confirmed:** no permission change is needed and the order itself refuses acceptance from any surface (name the source) | Closes ASM-13; REQ-03's refusal stands | Rests on a read of the code, not live config | confirmed |
| **B** | **Refuted:** a permission change or a console path to accept is needed (say what) | Found before the gate | A permission change joins scope with Security's review; the budget may grow | refuted |
| **C** | **Open:** Security cannot say yet; it waits in the decision packet | Honest | The PRD cannot be promoted until Security answers | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Confirmed with two conditions, by the Security Engineer from a read of the code (no live config checked): no console or tablet permission change; tiffin-orders refuses accept and cancel on any status other than placed. Conditions for the PRD: (1) auto-declined is its own status in tiffin-common, not a reuse of cancelled, with a test that accept and cancel on it are refused and leave it unchanged; (2) auto-decline must be atomic against a staff answer at the deadline (REQ-11). Notes: the refusal the order returns is not MSG-06, the console shows another text, and the tablet turns the refusal into an unhandled error, both unchanged by this PRD; add a small audit trail (actor system, decline time, reason on the order and its event). tiffin-orders has no authentication today, out of scope, to be raised separately.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: security-engineer
- checked-by: security-engineer, tiffin-orders/app/routes.py (accept() moves only from placed, else 409), tiffin-restaurants/app/routes.py, tiffin-console/lib/orders.ts

## Q6 — The refusal staff and support see on unchanged surfaces: later, cut, or bring in? · round 1, 6 of 7

- question: What do staff and support see when they try to accept an auto-declined order, given requirement REQ-03 promises them message MSG-06 but the tablet and console are not changed?
- scenario: Restaurant staff on the tablet (tiffin-restaurants) or support in the console (tiffin-console) press accept on an order that auto-declined a moment ago, likely at the 5-minute boundary at dinner time. Candidate 1 says they see MSG-06, but also that the tablet and console are not changed, so MSG-06 cannot reach them. Security's read of the code shows the tablet turns the refusal into an unhandled error and the console shows a generic "already answered" text. This is discovered surface (about 2 repos beyond the 3-repo budget), so the PM decides.
- example: "Anyone who tries to accept an auto-declined order is refused and the order stays auto-declined (REQ-03). Showing staff and support a clear explanation on the tablet and the console is Later (needs tiffin-restaurants and tiffin-console); until then the tablet may show an error, a known gap."
- recommendation: A — The rule that matters (nobody can flip an auto-decline) holds without touching the two repos; a plain Later entry keeps the explanation planned instead of lost.
- rests-on: the order refuses acceptance from every surface [observed: tiffin-orders/app/routes.py, read by the Security Engineer]; the tablet shows an unhandled error on that refusal [observed: tiffin-restaurants/app/routes.py, read by the Security Engineer]; changing both surfaces costs about 2 repos and 1 wave [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | **Later:** this phase the order refuses and stays unchanged; MSG-06 is dropped from REQ-03; tablet and console wording goes in the Later list; the tablet's error is a named known gap | Stays in 3 repos, 1 wave; the safety rule holds | Staff on the tablet may see an error with no explanation |
| **B** | **Cut:** not this item at all; same this phase, no Later entry | Smallest paper | The gap is never planned |
| **C** | **Bring in:** change tiffin-restaurants and tiffin-console so both show MSG-06 (about +2 repos, +1 wave) | Staff and support always get a clear explanation | Budget becomes 5 repos, 2 waves |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Later: this phase the order itself refuses accept and cancel on an auto-declined order and it stays auto-declined (REQ-03); MSG-06 is dropped from REQ-03 for staff and support; clearer wording on the tablet (tiffin-restaurants) and the console (tiffin-console) goes in the Later list; the tablet's unhandled error is a named known gap. Security's conditions stand: auto-declined is its own status, and auto-decline is atomic against a staff answer at the deadline.
- answered-by: acting
- round: 1
- applies-to: 1

## Q7 — The low-stakes assumptions, together · round 1, 7 of 7

- question: How do we close the remaining open assumptions that do not kill the shape? They are cheap to reverse, and each has a default if false.
- scenario: Eight assumptions are still open, none a kill assumption. Seven are facts only the service code or order events settle, and this lane cannot read the code: assumption ASM-02 (order events can show answer times), ASM-04 (a defined outcome needs a new status in tiffin-common), ASM-06 (the tablet already surfaces a changed status to staff), ASM-07 (status names, and where cooking starts, fall in them), ASM-08 (the console's accept-for-someone would work on an auto-declined order), ASM-09 (the orders service records placed and answered times) and ASM-10 (today's unanswered and late rates). One is the PM's: ASM-03 (no launch date or event is tied to this item).
- example: "ASM-02, ASM-04, ASM-06, ASM-07, ASM-08, ASM-09 and ASM-10 are carried to grounding, owner the Tech Lead; each default if false stands until checked. ASM-03 is the PM's to confirm at the prd gate."
- recommendation: A — They are code facts a repo settles cheaply, and each already names what changes if it is false; C would sign unchecked facts and B asks eight questions for low-stakes things.
- rests-on: the code answers each [assumed]; each default if false is cheap to reverse [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Carried:** the seven code facts go to grounding, owner the Tech Lead, each with its default if false; ASM-03 stays with the PM at the prd gate | Each is checked by who can check it; no guess is signed | They stay open until grounding; a false one can add scope | carried |
| **B** | **Open, one by one:** go through them one at a time at promote | Each gets a decision of its own | Eight more questions for little risk | open |
| **C** | **Overridden:** accept all eight at their defaults without a check | Fastest | A false one surfaces late, at spec or build | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Carried: ASM-02, ASM-04, ASM-06, ASM-07, ASM-08, ASM-09 and ASM-10 go to grounding, owner the Tech Lead; each default if false stands until checked. ASM-03 stays with the PM to confirm at the prd gate. If ASM-04 is false the budget shrinks to 2 repos, and the PRD records that. If ASM-02 or ASM-09 is false a recording step joins scope, which comes back to the PM.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q8 — Can a declined order end without touching payments? · round 1, 8 of 8

- question: Can we close assumption ASM-05 ("a declined order can be ended without touching payments, refunds being out of scope")?
- scenario: The cut decided in Q1 works only if the system can tell, for each waiting order, whether payment has been taken, and can end an unpaid order with no payment step. Nobody has checked where payment state lives or whether it is on the order. The code settles this, so it is asked of the Tech Lead at grounding. If it is false, the cut cannot be built as written and the refund question (open question OPQ-01) returns.
- example: "ASM-05 is carried to grounding, owner the Tech Lead: check that an order's payment state is readable by tiffin-orders and that an order with no payment taken can be auto-declined with no payment step. If false, the refund question (OPQ-01) reopens before the gate."
- recommendation: A — It is a code fact the Tech Lead settles cheaply, and the cut keeps paid orders safe while it is open; B and C act without a check on a kill assumption.
- rests-on: payment state is readable on the order [assumed]; an unpaid order can be ended without a payment step [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Carried to grounding:** the Tech Lead checks, in tiffin-orders, that payment state is readable on the order and that an unpaid order can be ended with no payment step; if false, the refund question reopens before the gate | Settles it where the code is; the cut protects the paid case meanwhile | Open until grounding; a false answer reopens scope | carried |
| **B** | **Refuted:** payment cannot be told from the order, so the cut cannot be built; reshape the outline | Stops now if you already know | Nobody has checked; a reshape on a hunch | refuted |
| **C** | **Overridden:** build as written without a check | No wait | A kill assumption signed unchecked; the cut may be unbuildable | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Carried to grounding, owner the Tech Lead: check in tiffin-orders that an order's payment state is readable and that an order with no payment taken can be auto-declined with no payment step. If either fails, the refund question (OPQ-01, Q1 option C) reopens before the gate. Both facts stay assumed until grounding.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q9 — Do most dinner orders go unpaid at placing? · round 2, 1 of 1

- question: Is it true that most dinner-service orders are placed with no payment taken, so that auto-declining only those orders still does the job (new kill assumption ASM-14)?
- scenario: Candidate 1 auto-declines only orders with no payment taken. An order with payment taken stays waiting past 5 minutes and shows message MSG-07; nobody ends it until a refund step exists (Q1, answered A, cut: "Reopen if grounding shows most orders are prepaid"). So the whole shape rests on how many dinner orders carry payment at placing. If most do, most silent orders stay silent, the 99% success figure fails on paid orders alone (requirement REQ-12), and the job is mostly undone. That condition is written only as prose in the constraints; it has no assumption id, no owner and no default, so nobody is on the hook to check it. "Payment taken" is also undefined: a card hold or pre-authorisation that is never captured would leave a customer's money held after an auto-decline, the same harm the cut was meant to avoid.
- example: "ASM-14: most dinner-service orders (18:00 to 21:00) are placed with no payment taken; a card hold or pre-authorisation counts as payment taken. Carried to grounding, owner the Tech Lead, who counts dinner orders by payment state at placing over the last 4 weeks. If more than half have payment taken, PDC-10 (cut) reopens before the gate with the refund step's cost. It kills the shape if false."
- recommendation: A — The count is one more column in a count grounding already makes, and the hold rule is a safe default. B waits on a figure nobody here has; C spends budget before the need is shown.
- rests-on: payment may be taken at placing [assumed]; Q1 answer A reopens the cut if most orders are prepaid [observed: docs/readiness/INIT-TIF-003/questions.md Q1]; grounding can read payment state at placing [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Carried to grounding, owner the Tech Lead:** record ASM-14 "most dinner orders have no payment taken at placing; a card hold counts as payment taken". The Tech Lead counts dinner orders (18:00 to 21:00, last 4 weeks) by payment state at placing, in the same pass as the assumption ASM-01 and assumption ASM-10 counts. If more than half have payment taken (or a hold), the cut (product decision PDC-10) reopens before the gate with the refund step's cost. | A count settles it from data grounding already pulls; no kill assumption is signed on a guess; the hold rule closes the money gap now. | The shape stands unchecked until grounding; if false, work done before the check is lost. | carried |
| **B** | **Open, PM brings it:** ASM-14 stays open until the PM brings the paid share from payments or finance data, with who said it and the source. It waits in the decision packet. | Uses real figures from whoever owns payments. | Delays the gate if the PM has no figure; no named check meanwhile. | open |
| **C** | **Overridden, bring the refund step in:** drop the cut; raise the budget by about 1 repo and 1 wave so every silent order, paid or not, is auto-declined with a refund. | Removes the prepaid dependency; every silent order gets an answer. | Budget 4 repos, 2 waves; reopens the brief's payments-out line; cost unknown until grounding. | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Carried to grounding, owner the Tech Lead: ASM-14 "most dinner orders have no payment taken at placing; a card hold counts as payment taken". The Tech Lead counts dinner orders (18:00 to 21:00, last 4 weeks) by payment state at placing, in the same pass as the assumption ASM-01 and assumption ASM-10 counts. If more than half have payment taken or a hold, product decision PDC-10 (the cut) reopens before the gate with the refund step's cost. It kills the shape if false.
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: assumed
