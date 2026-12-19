---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.9
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: 0xbeefdead
contributors: [mandate-test-2[bot]]
model: claude-sonnet-5-5
---

# INIT-TIF-012: Every order gets a clear yes or no quickly

## summary

- Job: a customer who has ordered learns soon whether their food is coming, even when the restaurant is silent.
- Shape: an order left unanswered is cancelled automatically after an 8-minute limit with a fixed reason; the customer sees waiting, then the result, the reason and whether they were charged. A config-only on/off switch outside the service lets Operations turn the decline off; the restaurant tablet is not changed (the service refuses a late accept in its own answer).
- Budget: 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave, small appetite (PDC-24). No fourth repo (tiffin-restaurants), no trusted caller identity, no Operations pause screen in the service (decisions PDC-21 to PDC-25 await the owner).
- Carried unchanged: limit 8 minutes (PDC-12); orders with money captured or capture unknown keep waiting with MSG-11, are counted separately and sit outside the 95% working check (PDC-13); a slow restaurant loses the order (PDC-15); success is support contacts per 100 orders at most half of the week before release (PDC-16); Legal's conditions (PDC-10).
- Switch conditions (Security Engineer, ASM-14): a small named access group; a change record the changer cannot edit, with retention confirmed; an alert outside the service to Operations after 30 minutes off, repeating, and the same alert when the switch is unreadable; no second approver; one named owner with a quarterly review. Without the alert the shape falls back to the Operations-pause design (ASM-14 is a kill assumption).
- Accepted risks (owner, Q11): R6 no contract for the service reading the switch; R16 no message to Operations when the switch is off or unreadable; V5 and H1 now fixed in this text.
- Open facts: store, broker, timestamp, sizing (Tech Lead, grounding: ASM-04, ASM-06, ASM-11); that the tablet and console need no change (ASM-13) and that the customer's order read is already limited to the owner without new identity (ASM-15) and that the service can read a config switch with no fourth repo, and the alert and access hold (ASM-16), Tech Lead with the Platform Engineer, grounding, read in one pass; baseline, prepaid share, refund path, countability of support contacts (Release & Ops, MAN-2682, before the gate). All thresholds are guesses.
- Adjacent PRDs: none.

## intent

Customers place an order and then wait, not knowing whether the restaurant will make it. Today a new order shows on the restaurant tablet; when nobody answers, support spots it in the console and phones the restaurant, and at dinner time they cannot keep up. After this ships, every order that is not answered and has nothing captured gets a no on its own once the 8-minute limit passes, and the customer sees it, the reason, and whether they were charged. An order with money captured keeps waiting, and the customer is told so. Restaurant staff and support are not asked to do anything new, and the restaurant tablet is not changed. If the limit proves wrong, Operations turn the automatic decline off with a switch kept outside the service, and orders behave as they do today.

## job

A customer who has ordered learns soon, even when the restaurant is silent, whether their food is coming.

Evidence of the problem (carried from the outline, Q1): frequency is "some orders each dinner service, count unknown"; cost is customers waiting without an answer and phoning support, and support not keeping up at dinner time; source is the support lead's account on MAN-2675 with no production numbers (Release & Ops, MAN-2682); status **assumed**. Workaround today: support spots placed orders in the console and phones the restaurant.

Shapes considered (outline Q3): **A** auto-resolve after a limit (chosen: the only priced shape that gives every order a yes or no inside one wave); **B** reminder then support queue (leaves the answer to restaurant or support; the restaurant tablet client is outside our repos and unsized); **C** customer-side waiting view only (the customer still gets no yes or no); **D** no-build, a better rota (support already cannot keep up). This PRD is shape A with a lighter way to switch it off: a config-only on/off switch outside the service in place of an Operations pause control inside it, and the late accept refused in the service's own answer so the tablet is untouched.

## why-now

No dated trigger (outline Q1). The pain recurs every dinner service. If nothing ships, customers keep phoning support and support keeps falling behind at dinner time.

## success-measure

Counted: support contacts about an unanswered order, per 100 orders (a customer's own behaviour). Threshold: at most half of the same count in the week before release. Window: the first 4 weeks after release. The baseline week is unrepresentative when fewer than 200 orders were placed in it or Release & Ops records an outage of more than 1 hour in it (guesses, ASM-09); then the bar is re-set once from the first 2 weeks after release (PDC-16). If support contacts cannot be counted (ASM-10) the accepted share alone is the guardrail and this PRD says plainly the customer-side number is not measured. All numbers are guesses without a baseline (ASM-09).

Working check (not the success number): at least 95% of new orders with nothing captured get a yes or no within 10 minutes of placing, over the same 4 weeks. Counted from placed and answered times on the order in tiffin-orders (a server-store flow, DF-1). The system's own automatic decline makes this nearly true by design, so it shows the build works and is not read as proof customers are better off. Weeks in which the switch was off for any part are reported with the hours it was off.

Counted separately, never inside the 95%: orders captured and unanswered at the limit (capture unknown counts as captured), per week for the first 4 weeks. The working check and this count are always reported together. If captured orders exceed 20 in 100 orders placed in any week of the 4 (a fifth, a guess), the report says plainly that the job is not done for them and auto-decline with refund becomes the next initiative (a later initiative that depends on a refund path).

Guardrail: the accepted share of orders does not fall more than 5 points against the week before release, over the same 4 weeks.

Kill: ASM-01 (restaurants answer late or never) is an accepted risk settled at release; it is shown false if fewer than 3% of orders reach the limit unanswered over the first 4 weeks after release, and the shape is reopened. The shape is also reopened if more than 20% of orders are auto-declined in any 2 weeks, or more than 10% of auto-declined orders are ones the restaurant then tries to accept (ASM-08): both show it wrongly declines willing restaurants.

## actors

- Customer: waits for the answer and sees the result.
- Restaurant staff: answer on the tablet, which is not changed; a late accept is refused in the service's own answer.
- Support staff: step in from the console as today; see automatic cancels shown as system.
- The system: cancels an unanswered order after the limit.
- Operations (release and ops): turn the automatic decline off and on with a switch kept outside the service (CAP-05); the service takes no caller identity for it; access is a small named group with one named owner (ASM-14), and Operations receive the alert of REQ-18.

## capabilities

| CAP | Capability | Journeys | Scope |
|---|---|---|---|
| CAP-01 | An order the restaurant has not answered within the limit is cancelled automatically, with a fixed reason, recorded and audited; orders with money captured are never auto-declined | JRN-01, JRN-03 | SCP-01 |
| CAP-02 | Exactly one final answer per order: a staff, support or customer answer in time stands, a late accept after an auto-decline is refused in the service's own answer, and automatic cancels are shown as system | JRN-02, JRN-04 | SCP-01 |
| CAP-03 | The customer sees waiting, then the result with its reason and whether they were charged, and sees only their own orders | JRN-01, JRN-02, JRN-03, JRN-05 | SCP-02 |
| CAP-04 | Each order keeps the time it was placed and the time it was answered, and orders captured and unanswered at the limit are counted weekly, so the success number, the working check and the captured count can be read | JRN-01, JRN-02, JRN-03 | SCP-01 |
| CAP-05 | The automatic decline can be switched off and on by a config-only switch outside the service; while off, orders behave as they do today and the customer is told the order is not being cancelled automatically | JRN-05 | SCP-01 |

## requirements

| REQ | CAP | When | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | An order stays placed, with nothing captured, until the limit (8 minutes) passes | The order becomes cancelled with reason "no answer in time", moved by system | live |
| REQ-02 | CAP-01 | An order has money captured, or whether money was captured cannot be determined (unknown counts as captured) | It is not auto-declined; it stays placed past the limit and the customer sees the still-waiting message (MSG-06) | live |
| REQ-03 | CAP-01 | An order is auto-declined | One record exists with the time and a reason from a fixed list; no free text is accepted or stored as a reason | unit |
| REQ-04 | CAP-01 | The order service restarts or is down when an order's limit passes | After it is back the order is auto-declined at the next check, which runs at least once a minute (a guess, ASM-09); no order stays placed past the limit just because of a restart | live |
| REQ-05 | CAP-02 | Restaurant staff or support try to accept an order already auto-declined (a slow restaurant loses the order) | The service refuses the accept in its own answer, with the words of MSG-05; the order stays cancelled and the attempt is counted | live |
| REQ-06 | CAP-02 | An order is answered (accepted or cancelled) by staff, support or the customer at the same time as, or before, the limit | Exactly one final answer stands; the automatic decline does not run on an answered order, and does not run twice | unit |
| REQ-07 | CAP-03 | An order is placed, nothing is captured, and it is unanswered | The customer sees MSG-01: waiting, the time they will know by ("by about" the placed time plus 9 minutes: the 8-minute limit plus the 1-minute check interval of REQ-04 and nfr Performance, so the decline has been applied by then), and that they have not been charged | live |
| REQ-08 | CAP-03 | The order is accepted or cancelled | The customer sees MSG-02 (yes) or MSG-03 / MSG-04 (no, with the reason and whether they were charged) | live |
| REQ-09 | CAP-03 | The customer's app cannot get the order's status | It shows the last known state and MSG-07 | live |
| REQ-10 | CAP-04 | An order is placed, and when it leaves placed | The placed time and the answered time are stored on the order | unit |
| REQ-11 | CAP-02 | Support views an order auto-declined | The mover shows as system, never blank, with the reason (MSG-08) | live |
| REQ-12 | CAP-03 | A customer asks for an order they did not place | Nothing about the order is shown; they see MSG-09 | live |
| REQ-13 | CAP-05 | Operations switch the automatic decline off or on | While off, no order is auto-declined; orders already cancelled stay cancelled and the rest behave as today; on switching on, orders past the limit with nothing captured are cancelled at the next check; each change is recorded where the switch lives with who, when and the previous value, in a record the changer cannot edit and whose retention is confirmed; only a small named access group can change it, with no second approver; the number of orders past the limit while the switch is off is readable | live |
| REQ-14 | CAP-05 | The switch is off and an order is past the limit unanswered | The customer sees MSG-10, never a time they will know by that has passed | live |
| REQ-15 | CAP-04 | An order is captured, or capture is unknown, and is still unanswered when the limit passes | It is counted in that week's captured-and-unanswered count, kept out of the 95% working check, and the count is readable beside the share of all orders | unit |
| REQ-16 | CAP-03 | An order is placed with money captured, or capture cannot be determined, and it is unanswered | The customer sees MSG-11: waiting, no time they will know by, whether they were charged (or that this cannot be confirmed yet), they will be told as soon as it is answered, contact support if needed | live |
| REQ-17 | CAP-05 | The service cannot read the switch (at start or later) | It keeps the last value it read; with none, it behaves as off (orders behave as today) and an order past the limit shows MSG-10; the inability is counted and readable, and raises the alert of REQ-18 | live |
| REQ-18 | CAP-05 | The switch has been off for 30 minutes, or cannot be read | An alert outside the service reaches Operations, and repeats while the condition lasts (MSG-12) | live |

## journeys

| JRN | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. Customer places an order and sees MSG-01 (STA-01 placed, "by about" placed time plus 9 minutes, not charged). 2. The restaurant does not answer. 3. The limit passes; the system cancels the order (STA-03 cancelled, reason "no answer in time", placed and answered times stored). 4. Customer sees MSG-03: not answered in time, not charged, order again or choose another restaurant. | CAP-01, CAP-03, CAP-04 |
| JRN-02 | 1. Customer places an order and sees MSG-01. 2. Restaurant staff accept before the limit (STA-02 accepted). 3. Customer sees MSG-02. 4. The limit passes with no effect on the order. | CAP-02, CAP-03, CAP-04 |
| JRN-03 | 1. A customer whose payment has been captured, or whose capture is unknown, places an order and sees MSG-11: waiting, no promised time, charged or cannot be confirmed yet. 2. The 8-minute limit passes; the order is not auto-declined and stays STA-01 placed. 3. The customer sees MSG-06: still waiting, will be told when answered, contact support if needed. 4. Support phones the restaurant as today. 5. The order is counted in the week's captured-and-unanswered count (REQ-15), outside the 95% working check. | CAP-01, CAP-03, CAP-04 |
| JRN-04 | 1. The order was auto-declined (STA-03). 2. Restaurant staff try to accept it on the tablet. 3. The service refuses in its own answer and the tablet shows it as it shows any refusal; the words are those of MSG-05; the order stays cancelled. 4. Support, viewing the order in the console, sees mover system and the reason (MSG-08). | CAP-02 |
| JRN-05 | 1. Operations switch the automatic decline off, outside the service. 2. Placed orders stay placed past the limit, as today, and a customer whose order is past the limit sees MSG-10; Operations read how many orders are past the limit. 3. After 30 minutes off Operations receive the alert (MSG-12) and it repeats while the switch stays off. 4. Operations switch it on again; orders now past the limit with nothing captured are cancelled at the next check (STA-03), and the customer then sees MSG-03. | CAP-05, CAP-03 |

## negative-paths

| REQ | Category | Condition | Required behaviour | Why it matters |
|---|---|---|---|---|
| REQ-02 | error / partial | Money captured, or capture status unknown | Not auto-declined; waits with MSG-06; counted (REQ-15) | Legal: no customer left charged with no way back |
| REQ-14 | waiting | Decline switched off and the order is past the limit | MSG-10 to the customer | A switched-off decline must not look like a broken promise |
| REQ-04 | unavailable | Order service restart or outage when a limit passes | Resolved at the next check | A restart must not silently bring the old silence back |
| REQ-17 | unavailable | The service cannot read the switch | Last value kept; none means off; MSG-10 for orders past the limit; counted; Operations alerted (REQ-18) | A broken switch must not cancel orders nobody meant to cancel, nor hide that it is broken |
| REQ-01 | waiting | Placed and unanswered | Visible waiting (MSG-01); at the limit it becomes cancelled | The wait has a visible end |
| REQ-05 | error | Accept after an auto-decline | Refused in the service's own answer with the words of MSG-05 | One final answer per order |
| REQ-06 | repeat | Two answers race, or the decline fires twice | One final answer | No double cancel, no cancelled order that was accepted |
| REQ-09 | error / unavailable | The app cannot load status | Last known state and MSG-07 | The customer is not left with a blank |
| REQ-12 | unauthorized | Someone asks for another customer's order | Refused with MSG-09 | The status now carries charge information |
| REQ-16 | waiting | Captured or unknown order, unanswered before the limit | MSG-11, no time promised | Never promise an answer the PRD says may not come |

## contracts

| CTR | Provider | Consumer | Operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | tiffin-orders | tiffin-customer-app | Read an order's answer | state (placed, accepted, cancelled); reason code from the fixed list; whether money was captured (yes, no or unknown); the time the customer will know by (given only when nothing was captured); whether the automatic decline is switched off | Reason is one of the fixed list, never free text; only the customer who placed the order can read it | Not found or not yours: MSG-09; unavailable: MSG-07 |
| CTR-03 | tiffin-common | tiffin-orders | Shared vocabulary of cancel reasons | The fixed reason list, including "no answer in time" | A reason outside the list is rejected | Unknown reason: rejected |

The order list and accept for restaurant staff (tiffin-orders to tiffin-restaurants) is an existing boundary that this item does not change: the service refuses a late accept in its own answer and the tablet is not touched (ASM-13). It is therefore not a new CTR and tiffin-restaurants is not a repo of this phase.

## nfr

- **Security:** only the customer who placed an order can read its answer (REQ-12), by the ownership rule the customer's read already applies today; no new trusted caller identity or role is added in this shape (ASM-15 checks that the rule exists). The automatic decline is moved by system only, no actor input. The switch takes no caller input to the service: it is changed outside the service by a small named access group, and the change is recorded where the switch lives in a record the changer cannot edit (REQ-13, DF-4). The Security Engineer confirmed this design with conditions (MAN-2709, ASM-14): retention of the record confirmed, an alert outside the service to Operations after 30 minutes off, repeating, and the same alert for an unreadable switch (REQ-18), no second approver, one named owner with a quarterly review. Without the alert the shape falls back to the Operations-pause design. Support shares the console and has no switch.
- **Reliability:** an order past its limit is resolved even after a restart (REQ-04); exactly one final answer (REQ-06). The platform today holds timers in process and a restart loses them (Release & Ops, MAN-2682; store and broker unchecked, ASM-06). An order is declined at the next check only when nothing was captured; a captured or unknown order stays placed through a restart. An unreadable switch keeps the last value read (REQ-17).
- **Performance:** an auto-decline is applied within 1 minute of the limit passing (guess; ASM-09).
- **Observability:** every auto-decline is recorded with time and reason (REQ-03); counts of auto-declines, attempted late accepts, answer times, captured-and-unanswered orders, orders past the limit while the switch is off, switch-unreadable events (REQ-17), and support contacts about an unanswered order (per 100 orders) per week are readable for the success, working-check, kill and guardrail numbers. Every switch change is recorded where the switch lives with who, when and the previous value (REQ-13). An alert outside the service reaches Operations after 30 minutes off and whenever the switch is unreadable, repeating (REQ-18); the count of orders past the limit also shows it.
- **Privacy:** no personal data is added to orders; the reason is a fixed code, no free text (Legal, MAN-2683). The charge status shown to a customer is their own. The switch record names the person who changed it (DF-4). Data flows below.
- **Migration:** orders already placed at release are not auto-declined; only orders placed after release get the limit.
- **Rollback:** the automatic decline can be switched off (REQ-13) and orders then behave as today; auto-declined orders stay cancelled.
- **Operations:** the switch is operated by Operations through config access outside the service (ASM-16 asks where it lives, that the service can read it without a fourth repo, and that the alert and access hold; the Platform Engineer checks the alert and access); the baseline, the prepaid facts and whether support contacts can be counted are due from Release & Ops before the gate (MAN-2682, within 2 working days of data access).

**Untrusted input:** none rendered, stored or forwarded; the reason is chosen from a fixed list, never typed; the switch value is set by people with config access, not by an order's author.

**Data flows**

| DF | Data | From | To | Who can see | Kept | Basis |
|---|---|---|---|---|---|---|
| DF-1 | Placed and answered times on the order | the order service | server-store | programme staff counting the success measure | as long as the order is kept (assumed) | legitimate-interest |
| DF-2 | Fixed cancel reason and audit record (time, reason) | the order service | server-store | customer, restaurant staff, support | as long as the order is kept (assumed) | contract |
| DF-3 | The order's result, reason and whether charged | the order service | message to the customer | the customer who placed it | not kept beyond the order | contract |
| DF-4 | Switch change record (who changed it, when, previous value) | the place where the switch lives, outside the service | log | Operations and Security | retention confirmed by Security (MAN-2709); Platform checks it (ASM-16) | legitimate-interest |

**Exposures:** the customer sees the reason, they did not enter it; restaurant staff (outside the company) and support (internal) see automatic cancels shown as system, staff only as far as the unchanged tablet already shows the service's answer (ASM-13). A slow restaurant loses the order: a restaurant that answers after the limit is refused in the service's own answer and the attempt is counted; restaurants may lose sales to a hard cutoff and support takes restaurant calls (PDC-05, PDC-15; answered by the Product Lead on the owner's behalf).

## constraints

- **Budget:** 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave, small appetite (PDC-24, awaiting the owner in the decision packet). Sizing rests on a guess of about 6 M per wave (ASM-04, carried to grounding).
- The limit is 8 minutes (PDC-12). Legal conditions (MAN-2683; the Legal Adviser's own view, customer terms and privacy notice unseen): a customer is never left charged with no way back to their money; until a refund path exists auto-decline covers only orders where nothing was captured; the message says whether they were charged; the reason is a fixed code with no free text; each auto-decline is recorded with time and reason (PDC-10).

## non-goals

**Won't**
- Payments and refunds: the brief rules them out; paid orders are limited by Legal's conditions.
- Choosing or assigning a courier: the brief rules it out.
- Menus and prices: the brief rules it out.
- Ratings: the brief rules it out.
- Anything after the restaurant starts cooking: the brief rules it out.

**Later**
- support-console queue and refresh for unanswered orders: separable and optional S-sized work; support can already accept and cancel in the console.
- per-restaurant answer limit: needs real answer times first.
- auto-decline with refund for orders with money captured: depends on a refund path outside this item; becomes the next initiative if captured orders exceed 20 in 100 orders placed in a week (PDC-13).
- an Operations pause control inside the service with a named role, a trusted caller identity, an in-service audit record and a notice on the restaurant tablet: costs a fourth repo and a trusted identity the service lacks today; wait until the switch proves too blunt (PDC-23).

Adjacent live PRDs: none; no live PRD exists in docs/prd. Discovered surface: what happens to prepaid orders (inside the Won't "payments and refunds"): decided in PDC-13, captured orders keep waiting and are counted; auto-decline with refund is the Later item above.

## assumptions

| ASM | Assumption | Evidence | Dependent REQ | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | restaurants answer late or never | assumed | REQ-01 | Kill: reopen the shape | PM, release; shown false if fewer than 3% of orders reach the limit unanswered over the first 4 weeks | accepted-risk (PDC-14) |
| ASM-02 | support cannot keep up at dinner time | assumed | REQ-01 | No change to the build; the benefit is smaller | PM, release; shown false if support contacts about unanswered orders are already low at dinner time | accepted-risk (PDC-17) |
| ASM-03 | a production count of unanswered orders is obtainable | none | REQ-10 | The success number stays a guess | Release & Ops Lead, prd-gate (MAN-2682) | open |
| ASM-04 | sizing guess of about 6 M per wave | assumed | REQ-01 | The budget is reopened | Tech Lead, grounding | open, carried to grounding (PDC-17) |
| ASM-05 | auto-cancel of an already-paid order is handled by a later payments initiative | assumed | REQ-02 | Paid orders keep waiting (PDC-13) | PM, prd-gate | open |
| ASM-06 | real store and broker behind the in-memory stand-ins | none | REQ-04 | Timers need a durable store: over the budget, reshape | Tech Lead, grounding | open, carried to grounding (PDC-17) |
| ASM-07 | paid orders may exist and auto-cancel may leave them paid | assumed | REQ-02 | No paid orders: the paid-order rule is unused | Release & Ops Lead, prd-gate (MAN-2682) | open |
| ASM-08 | a late accept after an auto-decline is rare enough to refuse | assumed | REQ-05 | Kill when more than 10% of auto-declined orders are tried-accept | PM, release; shown false by more than 10% of auto-declined orders being tried-accept | accepted-risk (PDC-17) |
| ASM-09 | 10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour | assumed | REQ-01 | Numbers replaced from the baseline | PM, release; shown false if the baseline shows they do not fit dinner-time behaviour | accepted-risk (PDC-17) |
| ASM-10 | support contacts about unanswered orders can be counted | none | REQ-07 | The accepted share alone is the guardrail and the PRD says the customer-side number is not measured | Release & Ops Lead, prd-gate (MAN-2682) | open |
| ASM-11 | a stored placed and answered timestamp can be added to the order | assumed | REQ-10 | The success measure cannot be counted: reshape | Tech Lead, grounding | open, carried to grounding (PDC-17) |
| ASM-12 | prepaid share and refund path (whether customers are charged before the restaurant answers), raised by readiness, not by the outline | none | REQ-02 | Captured orders keep waiting and are counted (PDC-13) | Release & Ops Lead, prd-gate (MAN-2682) | open |
| ASM-13 | the late-accept refusal and the mover label are enforced in tiffin-orders, and the tablet and the console show the service's answer as they show any answer today, so neither needs a change. Likely reason it holds: the service already answers an accept on a cancelled order | none | REQ-05, REQ-11 | tiffin-restaurants (or tiffin-console) is a repo of this phase and the budget (PDC-24) is reopened: the owner decides (the Operations-pause shape with 4 repos, or a larger appetite) | Tech Lead, grounding, first check, read together with ASM-15 and ASM-16 (MAN-2708) | open, carried to grounding (PDC-21) |
| ASM-14 | a config-only switch changed outside the service is enough for turning the automatic decline off and on, under the Security Engineer's conditions: a small named access group; a change record the changer cannot edit, retention confirmed; an alert outside the service to Operations after 30 minutes off, repeating; an unreadable switch raises the same alert; no second approver; one named owner with a quarterly review | observed | REQ-13, REQ-17, REQ-18 | Without the alert the shape falls back to the Operations-pause design: the owner decides | Security Engineer (MAN-2709) | confirmed with conditions (Security Engineer, MAN-2709); kill assumption |
| ASM-15 | the customer's order read already returns only the customer's own orders without a new trusted caller identity, so REQ-12 holds without adding identity. Source: the Security Engineer said the service has no trusted caller identity (MAN-2696); this shape adds none and relies on whatever ownership rule the customer read has | none | REQ-12 | A trusted caller identity must be added: the 4-repo Operations-pause design or a larger appetite; the owner decides | Tech Lead, grounding, first check, read together with ASM-13 and ASM-16 (MAN-2708) | open, carried to grounding (PDC-23) |
| ASM-16 | the running service can read a config switch kept outside it without a change in a fourth repo, the place where the switch lives keeps a history of who changed it and when that the changer cannot edit, and the alert to Operations (30 minutes off, unreadable switch) and the named access group can be set up there | none | REQ-13, REQ-17, REQ-18 | The switch needs a control of its own or a fourth repo: the budget is reopened and the owner decides (cut the switch, or the Operations-pause design) | Tech Lead, grounding, first check, with the Platform Engineer for the alert, access and change history (MAN-2708) | open, carried to grounding (PDC-23) |

Carried to grounding (Tech Lead), each shape-breaking when false (kills_shape): ASM-04 if false the budget is reopened; ASM-06 if false a durable store is needed, over the budget, reshape; ASM-11 if false the success measure cannot be counted, reshape; ASM-13 if false tiffin-restaurants or tiffin-console is a repo of this phase and the budget (PDC-24) is reopened; ASM-15 if false a trusted caller identity must be added, which is the candidate 1 cost; ASM-16 if false the switch needs a control or a fourth repo. The Tech Lead checks ASM-13, ASM-15 and ASM-16 first, in one reading of the code (MAN-2708); the Platform Engineer checks the alert and access within ASM-16. A false answer after signing costs a reshape.

## decisions

| PDC | Kind | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|---|
| PDC-01 | problem-evidence | Problem assumed, no dated trigger, baseline owned by Release & Ops before the gate | A, B, C | B | The shape does not hinge on the numbers but the measure needs a baseline | Outline Q1 (How do we record the size of the problem and the reason for now?) |
| PDC-02 | budget | 4 repos, 1 wave, small appetite (replaced by PDC-24: this shape drops tiffin-restaurants) | A, B, C | A | Only priced shape guaranteeing every order an answer in one wave | Outline Q2 (How big may this item get?) |
| PDC-03 | scope-change | SCP-01 and SCP-02 in, console queue later, phased | A, B, C | A | Console work is separable and optional | Outline Q2 |
| PDC-04 | shape | Auto-resolve after a limit | A, B, C, D | A | B and C leave the customer or support as the bottleneck | Outline Q3 (Which shape does the job?) |
| PDC-05 | exposure | Customer sees reason; staff and support see automatic cancels as system; a slow restaurant loses the order | accept or not | accept | A no that is shown is the point of the shape | Outline Q3 |
| PDC-06 | data-flow | Reason code and audit record; result message to the customer | n/a | recorded | Needed to show and audit the answer | Outline Q3 |
| PDC-07 | data-flow | Placed and answered times on the order | n/a | recorded | Needed to count the success measure | Outline Q5 |
| PDC-08 | domain-state | placed, accepted, cancelled with reason; no new status; create in, change out, retire n/a, dependency-lost in | A, B, C | A | One final answer per order without a new status; mover shows as system | Outline Q4 (What does each order state mean?) |
| PDC-09 | success | 95% in 10 minutes over 4 weeks; kill at 20% auto-declined or 10% tried-accept; guardrail (carried; the 95% is a working check and the kills remain, see PDC-16) | A, B, C | A | Numbers that can fail and are countable | Outline Q5 (What number says shape A worked?) |
| PDC-10 | user-visible | Legal's conditions carried into the PRD | n/a | carried | Legal Adviser's answer on MAN-2683, stated as their own view | write-prd, Legal answer MAN-2683 |
| PDC-11 | scope | Order lifecycle: create in, change out (late accept refused), retire n/a, dependency-lost in | A, B, C | A | A late accept as a reversal would be a new status, outside the budget | Outline Q4 |
| PDC-12 | user-visible | The limit is 8 minutes | A 8 minutes, B 5 minutes, C 10 minutes | A | Inside the 10-minute window with margin; the baseline can correct it (ASM-09) | Readiness Q1 (The limit: how long a new order may go unanswered), Product Lead on the owner's behalf, MAN-2687; owner confirms in the decision packet |
| PDC-13 | scope-change | Captured orders keep waiting with MSG-06, are excluded from the 95% working check and counted separately; unknown capture counts as captured; over a fifth (20 in 100 orders placed in a week) the PRD says plainly the job is not done for them; auto-decline with refund is a later initiative depending on a refund path | A keep in the count, B exclude and count separately, C wait for a refund path | B | Keeps Legal's condition and the budget and stops a design rule from making the headline unreachable; the separate count keeps the gap visible | Readiness Q2 (Orders with money already captured), Product Lead on the owner's behalf, MAN-2688; owner confirms |
| PDC-14 | assumption | ASM-01 is an accepted risk settled at release; shown false if fewer than 3% of orders reach the limit unanswered over the first 4 weeks; the 20% and 10% kills stay as shape-behaviour kills | A low-side signal added, B keep wording, C pre-release check | A | The bet can fail in the right direction; both ends are watched | Readiness Q3 (what shows the bet wrong), Product Lead on the owner's behalf, MAN-2689; owner confirms |
| PDC-15 | exposure | A slow restaurant loses the order; a late accept is refused (here in the service's own answer, with the words of MSG-05) and counted | A accept, B warning on the tablet, C grace period | A | Only option inside the budget with a kill signal; B and C are bigger than this item | Readiness Q4 (A willing but slow restaurant loses the order), Product Lead on the owner's behalf, MAN-2690; owner confirms |
| PDC-16 | success | Success is support contacts about an unanswered order per 100 orders at most half of the week before release over 4 weeks; 95% in 10 minutes for orders with nothing captured stays as a working check; fallback to the accepted share if contacts cannot be counted | A keep, B add customer-side number, C replace | B | A number a customer's behaviour decides, that can fail, without dropping the carried measure | Readiness Q5 (The success measure is nearly true by design), Product Lead on the owner's behalf, MAN-2691; owner confirms |
| PDC-17 | assumption | ASM-02, ASM-08, ASM-09 accepted risk with their signals; ASM-04, ASM-06, ASM-11 carried to grounding; ASM-03, ASM-05, ASM-07, ASM-10, ASM-12 are facts for Release & Ops and the PM, brought before the gate | A group, B one by one, C accept all | A | Each assumption closed the way its truth can be known | Readiness Q6 (The remaining open assumptions), Product Lead on the owner's behalf, MAN-2692; owner confirms |
| PDC-18 | assumption | ASM-13 carried to grounding with the Tech Lead as the first check (replaced by PDC-21: this shape has no pause control) | A carry to grounding, B cut the console from scope now, C bring the console in now | A | The facts come from the code; the likely reason it holds is stated | Readiness Q7 (ASM-13), Product Lead on the owner's behalf, MAN-2698; owner confirms |
| PDC-19 | assumption | ASM-14 confirmed by the Security Engineer with conditions: a named Operations role, an audit record and a 30-minute paused alert, no second approver (replaced by PDC-22: this shape has no in-service role or alert) | A confirmed with conditions, B refuted, C keep open | A | A confirmed answer from the owner of access is a close | Readiness Q8 (ASM-14), Product Lead on the owner's behalf, MAN-2699, declared by the Security Engineer (MAN-2696); owner confirms |
| PDC-20 | scope-change | Caller identity is carried to grounding as the kill assumption ASM-15; if false the owner decides to cut the pause control, make it config-only, or raise the appetite (replaced by PDC-23: this shape is the config-only choice) | A carry to grounding, B cut the pause control now, C bring identity in now | A | The job depends on REQ-12 and REQ-17, already in the PRD, so this is a feasibility fact for the Tech Lead, not new scope | Readiness Q9 (ASM-15), Product Lead on the owner's behalf, MAN-2700; provisional, the owner confirms |
| PDC-21 | assumption | ASM-13 narrowed: only whether the unchanged tablet and console show the service's own refusal and mover; carried to grounding with ASM-15 and ASM-16 | A carry to grounding, B bring the tablet in now | A | The tablet client is outside our repos and unsized; the likely reason it holds is stated; the rival exists to avoid that repo | Readiness round 6, red-team rival promoted at the cap (Q11); provisional, the owner decides in the decision packet |
| PDC-22 | assumption | ASM-14 confirmed with conditions: a small named access group; a change record the changer cannot edit, retention confirmed; an alert outside the service to Operations after 30 minutes off, repeating; an unreadable switch raises the same alert; no second approver; one named owner with a quarterly review | A confirmed with the Security conditions, B ask again | A | The Security Engineer confirmed this design with conditions (MAN-2709) | Readiness round 6, red-team rival promoted at the cap (Q11); provisional, the owner decides in the decision packet |
| PDC-23 | scope-change | Drop the trusted caller identity and role, the Operations pause control inside the service and the fourth repo; replace the pause control by a config-only on/off switch outside the service; REQ-12 relies on the customer read's existing ownership rule (ASM-15) and the switch on ASM-16 | A drop and replace (this PRD), B keep the Operations pause control (4 repos), C cut the pause control | A | Same job in 3 repos and 1 wave; the owner named the config-only switch among the options of readiness Q9 | Readiness round 6, red-team rival promoted at the cap (Q11); provisional, the owner decides in the decision packet |
| PDC-24 | budget | 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave, small appetite | A 3 repos, B 4 repos | A | tiffin-restaurants is not changed; the late accept is refused in the service's own answer | Readiness round 6, red-team rival promoted at the cap (Q11); the owner extended once for this draft (Q10); provisional, the owner decides in the decision packet |
| PDC-25 | data-flow | The switch change record (who, when, previous value) kept where the switch lives and seen by Operations and Security | recorded or not | recorded | The pause audit of candidate 1 is the only trace of who turned the decline off | Readiness round 6, red-team rival promoted at the cap (Q11); provisional, the owner decides in the decision packet |
| PDC-26 | red-team | Red-team verdict: the rival (config-only switch, no fourth repo) is promoted; ASM-14 is a kill assumption | A promote rival, B keep the Operations-pause design | A | Same job in 3 repos; the fallback stays if ASM-13, ASM-14, ASM-15 or ASM-16 prove false | Readiness round 6 report |
| PDC-27 | promote | Promote the rival with R6, R16, V5 and H1 accepted as risks | A promote, B fix first, C stop | A | owner chose B at the cap: promote with the failing rows accepted as risks | Readiness Q11 (the cap), answered by the owner in person |

18 requirements, 5 capabilities.

**Challenge**

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q3 | one job, customer knows the answer soon |
| C2 | asked Q1 | no dated trigger |
| C3 | asked Q3 | four shapes, A chosen |
| C4 | asked Q3 | exposures to customer, restaurant staff, support |
| C5 | settled | no live PRD |
| C6 | asked Q5 | kill at 20% auto-declined or 10% tried-accept |
| C7 | asked Q5 | 95% within 10 minutes; guardrail |
| C8 | asked Q4 | placed, accepted, cancelled |
| C9 | asked Q4 | create and dependency-lost in |
| C10 | asked Q2 | 3 repos, 1 wave (PDC-24) |
| C11 | asked Q1 | assumed, baseline owned by Release & Ops |
| C12 | asked Q2 | phased |

## seams

| Actor | Repo | Owns |
|---|---|---|
| Order service | tiffin-orders | the limit, the automatic decline, the refusal of a late accept in its own answer, the audit record, placed and answered times, reading the switch |
| Platform | tiffin-common | the fixed cancel reasons |
| Customer | tiffin-customer-app | waiting, result, reason, charge status |
| Restaurant staff | tiffin-restaurants | answering orders on the tablet; not changed by this phase, shows the service's answer as today (ASM-13) |
| Support | tiffin-console | accept and view of orders today; not changed by this phase (ASM-13) |
| Operations | the config-only switch, outside the service | turning the automatic decline off and on; its home and whether the service can read it with no fourth repo are not yet known (ASM-16); the change record kept where it lives (DF-4) |
| Caller identity | none added | this shape adds no trusted caller identity; the customer read's existing ownership rule serves REQ-12 (ASM-15) |

## open-questions

None. The decisions this shape changes are recorded as red-team decisions (PDC-21 to PDC-25) and are asked of the PM by readiness; the assumptions it changes are ASM-13 to ASM-16.

## states

| STA | State | Meaning | Mover | Settled by |
|---|---|---|---|---|
| STA-01 | placed | the customer ordered and the restaurant has not answered | restaurant staff, support, or the system when the limit passes | PDC-08 |
| STA-02 | accepted | the restaurant said yes | restaurant staff or support | PDC-08 |
| STA-03 | cancelled | a no, always with a reason: declined by restaurant, cancelled by customer, cancelled by support, or no answer in time | restaurant staff, customer, support or the system | PDC-08 |

Lifecycle of the order: **create** in (SCP-01, PDC-11); **change** out: a late accept after an automatic decline is not honoured (PDC-08); **retire** n/a: anything after cooking starts is out of scope; **dependency-lost** in (SCP-01, PDC-11): a restart or outage does not leave an order unanswered (REQ-04).

## messages

| MSG | When | Tells the person | REQ |
|---|---|---|---|
| MSG-01 | Order placed with nothing captured, unanswered | Names the restaurant's answer as pending, gives the time they will know by ("by about", placed time plus 9 minutes), says they have not been charged, and says to wait until then or contact support after it | REQ-07 |
| MSG-02 | Order accepted | Says the restaurant accepted and the food is on its way; says whether they were charged, or that it cannot be confirmed yet and to contact support | REQ-08 |
| MSG-03 | Cancelled, no answer in time | Says the restaurant did not answer in time, the order was cancelled, whether they were charged (or that this cannot be confirmed yet and to contact support), and that they can order again or choose another restaurant | REQ-08 |
| MSG-04 | Cancelled for another fixed reason | Says it was cancelled and the reason in plain words from the fixed list, whether they were charged (or that this cannot be confirmed yet and to contact support), and what to do next | REQ-08 |
| MSG-05 | A late accept of an auto-declined order is refused (the words come in the service's own answer; the unchanged tablet shows them as it shows any refusal) | Says the order was cancelled automatically because no answer came in time and cannot be accepted, and to contact support if the customer is still expecting it | REQ-05 |
| MSG-06 | Order charged or charge unknown, unanswered past the limit | Says the restaurant has not answered, the order is not cancelled automatically, they will be told as soon as it answers, and to contact support if needed | REQ-02 |
| MSG-07 | The app cannot get the status | Says the status could not be checked just now, shows the last known state, says it will retry, and to contact support if it persists | REQ-09 |
| MSG-08 | Support views an auto-declined order | Shows the mover as system and the reason; says no one cancelled it by hand | REQ-11 |
| MSG-09 | Someone asks for an order that is not theirs | Says the order cannot be shown and to check they are signed in to the account that placed it | REQ-12 |
| MSG-10 | The decline is switched off, or the switch cannot be read with no value known, and the customer's order is past the limit | Says the restaurant has not answered, the order is not being cancelled automatically right now, they will be told as soon as it is answered, whether they were charged (or that this cannot be confirmed yet), and to contact support if needed; shows no time that has already passed | REQ-14, REQ-17 |
| MSG-11 | Order placed with money captured or capture unknown, unanswered | Says the restaurant has not answered yet, gives no time, says whether they were charged (or that this cannot be confirmed yet), that they will be told as soon as it answers, and to contact support if needed | REQ-16 |
| MSG-12 | The switch has been off for 30 minutes, or cannot be read (an alert outside the service) | Tells Operations that the automatic decline is off or the switch cannot be read, since when, how many orders are past the limit, and that they should switch it on or restore the switch; repeats while it lasts | REQ-18 |

## manifest

```json
{
 "id": "INIT-TIF-012",
 "read": [
  "docs/prd/INIT-TIF-012/2.md",
  "docs/outline/INIT-TIF-012.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-012/questions.md",
  "docs/readiness/INIT-TIF-012/report.md"
 ],
 "sources": [
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-012.md",
   "commit": "e6d09d4ce0bbfc8aeef36855cd86989b6065762e",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "outline",
   "what": "the outline is not signed yet",
   "effect": "the PRD may change if the outline does"
  },
  {
   "source": "release-ops",
   "what": "baseline of unanswered orders, prepaid share and refund path are still open (MAN-2682)",
   "effect": "success, kill and guardrail numbers stay guesses; captured orders keep waiting and are counted until answered"
  },
  {
   "source": "assumption",
   "ref": "ASM-01",
   "what": "restaurants answer late or never",
   "effect": "the shape is reopened if fewer than 3% of orders reach the limit unanswered over 4 weeks",
   "accepted_by": "product-lead on the owner's behalf"
  },
  {
   "source": "assumption",
   "ref": "ASM-02",
   "what": "support cannot keep up at dinner time",
   "effect": "the benefit is smaller; the build is unchanged",
   "accepted_by": "product-lead on the owner's behalf"
  },
  {
   "source": "assumption",
   "ref": "ASM-08",
   "what": "a late accept after an auto-decline is rare enough to refuse",
   "effect": "the shape is reopened if more than 10% of auto-declined orders are tried-accept",
   "accepted_by": "product-lead on the owner's behalf"
  },
  {
   "source": "assumption",
   "ref": "ASM-09",
   "what": "10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour",
   "effect": "numbers are replaced from the baseline",
   "accepted_by": "product-lead on the owner's behalf"
  },
  {
   "source": "run-readiness",
   "ref": "R6",
   "what": "no contract for the service reading the switch kept outside it (REQ-17, DF-4)",
   "effect": "the contract is written at spec or grounding",
   "accepted_by": "owner (Q11)"
  },
  {
   "source": "run-readiness",
   "ref": "R16",
   "what": "no message to Operations when the switch is off or unreadable, beyond the alert (MSG-12)",
   "effect": "Operations learn by the Security alert; the wording is settled at spec",
   "accepted_by": "owner (Q11)"
  },
  {
   "source": "run-readiness",
   "ref": "V5",
   "what": "candidate 2 cited candidate 1",
   "effect": "citations removed from the live PRD",
   "accepted_by": "owner (Q11)"
  },
  {
   "source": "run-readiness",
   "ref": "H1",
   "what": "ASM-14 was marked kills_shape false though refuting it returns to the Operations-pause design",
   "effect": "treated as a kill assumption (kills_shape true)",
   "accepted_by": "owner (Q11)"
  },
  {
   "source": "security",
   "what": "Security Engineer conditions on ASM-14 (MAN-2709) folded into REQ-13, REQ-17, REQ-18 and nfr",
   "effect": "without the alert the shape falls back to the Operations-pause design"
  },
  {
   "source": "assumption",
   "ref": "ASM-13",
   "what": "tablet and console need no change; carried to grounding (MAN-2708)",
   "effect": "if false the budget is reopened and the owner decides"
  },
  {
   "source": "assumption",
   "ref": "ASM-03",
   "what": "a production count of unanswered orders is obtainable",
   "effect": "the success number stays a guess"
  },
  {
   "source": "assumption",
   "ref": "ASM-04",
   "what": "carried to grounding",
   "effect": "the budget is reopened"
  },
  {
   "source": "assumption",
   "ref": "ASM-05",
   "what": "auto-cancel of an already-paid order is handled by a later payments initiative",
   "effect": "paid orders keep waiting and are counted",
   "accepted_by": "product-lead on the owner's behalf"
  },
  {
   "source": "assumption",
   "ref": "ASM-06",
   "what": "carried to grounding",
   "effect": "a durable store is needed: reshape against the budget"
  },
  {
   "source": "assumption",
   "ref": "ASM-07",
   "what": "carried to grounding",
   "effect": "no paid orders: the paid-order rule is unused"
  },
  {
   "source": "assumption",
   "ref": "ASM-10",
   "what": "support contacts about unanswered orders can be counted",
   "effect": "the accepted share alone is the guardrail and the PRD says the customer-side number is not measured"
  },
  {
   "source": "assumption",
   "ref": "ASM-11",
   "what": "carried to grounding",
   "effect": "the success measure cannot be counted: reshape"
  },
  {
   "source": "assumption",
   "ref": "ASM-12",
   "what": "carried to grounding",
   "effect": "captured orders keep waiting and are counted (PDC-13)"
  },
  {
   "source": "assumption",
   "ref": "ASM-13",
   "what": "carried to grounding",
   "effect": "tiffin-restaurants or tiffin-console is a repo of this phase and the budget (PDC-24) is reopened; the owner decides: go back to the Operations-pause shape or raise the appetite"
  },
  {
   "source": "assumption",
   "ref": "ASM-15",
   "what": "carried to grounding",
   "effect": "a trusted caller identity must be added: the candidate 1 cost, or a larger appetite; the owner decides"
  },
  {
   "source": "assumption",
   "ref": "ASM-16",
   "what": "carried to grounding",
   "effect": "the switch needs a control of its own or a fourth repo: the budget is reopened and the owner decides"
  }
 ],
 "outline_questions": [
  "Q1",
  "Q2",
  "Q3",
  "Q4",
  "Q5"
 ],
 "ids": {
  "caps": [
   {
    "id": "CAP-01",
    "journeys": [
     "JRN-01",
     "JRN-03"
    ],
    "scope": [
     "SCP-01"
    ]
   },
   {
    "id": "CAP-02",
    "journeys": [
     "JRN-02",
     "JRN-04"
    ],
    "scope": [
     "SCP-01"
    ]
   },
   {
    "id": "CAP-03",
    "journeys": [
     "JRN-01",
     "JRN-02",
     "JRN-03",
     "JRN-05"
    ],
    "scope": [
     "SCP-02"
    ]
   },
   {
    "id": "CAP-04",
    "journeys": [
     "JRN-01",
     "JRN-02",
     "JRN-03"
    ],
    "scope": [
     "SCP-01"
    ]
   },
   {
    "id": "CAP-05",
    "journeys": [
     "JRN-05"
    ],
    "scope": [
     "SCP-01"
    ]
   }
  ],
  "reqs": [
   {
    "id": "REQ-01",
    "cap": "CAP-01",
    "evidence": "live",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-02",
    "cap": "CAP-01",
    "evidence": "live",
    "journeys": [
     "JRN-03"
    ]
   },
   {
    "id": "REQ-03",
    "cap": "CAP-01",
    "evidence": "unit",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-04",
    "cap": "CAP-01",
    "evidence": "live",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-05",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-06",
    "cap": "CAP-02",
    "evidence": "unit",
    "journeys": [
     "JRN-02"
    ]
   },
   {
    "id": "REQ-07",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-01",
     "JRN-02",
     "JRN-03"
    ]
   },
   {
    "id": "REQ-08",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-01",
     "JRN-02"
    ]
   },
   {
    "id": "REQ-09",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-10",
    "cap": "CAP-04",
    "evidence": "unit",
    "journeys": [
     "JRN-01",
     "JRN-02"
    ]
   },
   {
    "id": "REQ-11",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-12",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-13",
    "cap": "CAP-05",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-14",
    "cap": "CAP-05",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-15",
    "cap": "CAP-04",
    "evidence": "unit",
    "journeys": [
     "JRN-03"
    ]
   },
   {
    "id": "REQ-16",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-03"
    ]
   },
   {
    "id": "REQ-17",
    "cap": "CAP-05",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-18",
    "cap": "CAP-05",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   }
  ],
  "journeys": [
   "JRN-01",
   "JRN-02",
   "JRN-03",
   "JRN-04",
   "JRN-05"
  ],
  "contracts": [
   {
    "id": "CTR-01",
    "provider": "tiffin-orders",
    "consumer": "tiffin-customer-app"
   },
   {
    "id": "CTR-03",
    "provider": "tiffin-common",
    "consumer": "tiffin-orders"
   }
  ],
  "open_questions": [],
  "states": [
   {
    "id": "STA-01",
    "name": "placed",
    "meaning": "the customer ordered and the restaurant has not answered",
    "mover": "restaurant staff, support, or the system when the limit passes",
    "decision": "PDC-08"
   },
   {
    "id": "STA-02",
    "name": "accepted",
    "meaning": "the restaurant said yes",
    "mover": "restaurant staff or support",
    "decision": "PDC-08"
   },
   {
    "id": "STA-03",
    "name": "cancelled",
    "meaning": "a no, always with a reason: declined by restaurant, cancelled by customer, cancelled by support, or no answer in time",
    "mover": "restaurant staff, customer, support or the system",
    "decision": "PDC-08"
   }
  ],
  "messages": [
   {
    "id": "MSG-01",
    "req": "REQ-07",
    "text": "says the restaurant's answer is pending, the time they will know by (\"by about\", placed time plus 9 minutes: the limit plus the check interval), that they have not been charged, and to wait until then or contact support after it"
   },
   {
    "id": "MSG-02",
    "req": "REQ-08",
    "text": "says the restaurant accepted, the food is on its way, and whether they were charged, and when the charge cannot be confirmed yet, says so and to contact support"
   },
   {
    "id": "MSG-03",
    "req": "REQ-08",
    "text": "says the restaurant did not answer in time, the order was cancelled, whether they were charged, and that they can order again or choose another restaurant, and when the charge cannot be confirmed yet, says so and to contact support"
   },
   {
    "id": "MSG-04",
    "req": "REQ-08",
    "text": "says the order was cancelled, the reason in plain words from the fixed list, whether they were charged, and what to do next, and when the charge cannot be confirmed yet, says so and to contact support"
   },
   {
    "id": "MSG-05",
    "req": "REQ-05",
    "text": "says the order was cancelled automatically because no answer came in time and cannot be accepted, and to contact support if the customer still expects it (the words come in the service's own answer)"
   },
   {
    "id": "MSG-06",
    "req": "REQ-02",
    "text": "says the restaurant has not answered, the order is not cancelled automatically (charged or charge unknown), they will be told when it answers, and to contact support if needed"
   },
   {
    "id": "MSG-07",
    "req": "REQ-09",
    "text": "says the status could not be checked just now, shows the last known state, says it will retry, and to contact support if it persists"
   },
   {
    "id": "MSG-08",
    "req": "REQ-11",
    "text": "shows the mover as system and the reason, and says no one cancelled it by hand"
   },
   {
    "id": "MSG-09",
    "req": "REQ-12",
    "text": "says the order cannot be shown and to check they are signed in to the account that placed it"
   },
   {
    "id": "MSG-10",
    "req": "REQ-14",
    "text": "says the restaurant has not answered, the order is not being cancelled automatically right now, they will be told as soon as it is answered, whether they were charged or that it cannot be confirmed yet, and to contact support if needed"
   },
   {
    "id": "MSG-11",
    "req": "REQ-16",
    "text": "says the restaurant has not answered yet, gives no time, says whether they were charged or that it cannot be confirmed yet, that they will be told as soon as it answers, and to contact support if needed"
   },
   {
    "id": "MSG-12",
    "req": "REQ-18",
    "text": "tells Operations the automatic decline is off or the switch cannot be read, since when, how many orders are past the limit, and to switch it on or restore the switch; repeats while it lasts"
   }
  ]
 },
 "problem": {
  "frequency": "some orders each dinner service, count unknown",
  "cost": "customers wait without an answer and phone support; support cannot keep up at dinner time",
  "source": "support lead's brief on MAN-2675; no production numbers (Release & Ops, MAN-2682)",
  "evidence": "assumed",
  "workaround": "support spots placed orders in the console and phones the restaurant"
 },
 "budget": {
  "repos": 3,
  "waves": 1,
  "decision": "PDC-24"
 },
 "scope": {
  "phase": 1,
  "repos": [
   "tiffin-orders",
   "tiffin-common",
   "tiffin-customer-app"
  ],
  "in": [
   {
    "id": "SCP-01",
    "what": "an unanswered order is resolved automatically after a limit, with the reason recorded"
   },
   {
    "id": "SCP-02",
    "what": "the customer sees waiting, then the result with its reason"
   }
  ],
  "wont": [
   {
    "what": "payments and refunds",
    "why": "the brief rules them out; paid orders are limited by Legal's conditions"
   },
   {
    "what": "choosing or assigning a courier",
    "why": "the brief rules it out"
   },
   {
    "what": "menus and prices",
    "why": "the brief rules it out"
   },
   {
    "what": "ratings",
    "why": "the brief rules it out"
   },
   {
    "what": "anything after the restaurant starts cooking",
    "why": "the brief rules it out"
   }
  ],
  "later": [
   {
    "what": "support-console queue and refresh for unanswered orders",
    "why": "separable and optional S-sized work; support can already accept and cancel in the console"
   },
   {
    "what": "per-restaurant answer limit",
    "why": "needs real answer times first"
   },
   {
    "what": "an Operations pause control inside the service with a named role, a trusted caller identity, an audit record and a paused alert, and a notice on the restaurant tablet",
    "why": "costs a fourth repo and a trusted identity the service lacks today; wait until the switch proves too blunt"
   }
  ],
  "discovered": []
 },
 "lifecycle": {
  "entity": "order",
  "stages": {
   "create": {
    "scope": "in",
    "decision": "PDC-11"
   },
   "change": {
    "scope": "out",
    "why": "a late accept after an automatic decline is not honoured",
    "decision": "PDC-11"
   },
   "retire": {
    "scope": "n/a",
    "why": "anything after cooking starts is out of scope"
   },
   "dependency-lost": {
    "scope": "in",
    "decision": "PDC-11"
   }
  }
 },
 "negative_paths": {
  "CAP-01": {
   "error": "REQ-02",
   "empty": "n/a: no list or search is shown by this capability",
   "unavailable": "REQ-04",
   "waiting": {
    "req": "REQ-01",
    "bound": "the limit (8 minutes, PDC-12)"
   },
   "repeat": "REQ-06",
   "unauthorized": "n/a: only the system moves an order at the limit; no actor input",
   "partial": "REQ-02"
  },
  "CAP-02": {
   "error": "REQ-05",
   "empty": "n/a: an order always has a state",
   "unavailable": "REQ-04",
   "waiting": "n/a: this capability shows no waiting state; the customer's wait is CAP-03",
   "repeat": "REQ-06",
   "unauthorized": "n/a: staff and support permissions are unchanged by this item",
   "partial": "n/a: an answer is complete or refused"
  },
  "CAP-03": {
   "error": "REQ-09",
   "empty": "n/a: an order always has a state to show",
   "unavailable": "REQ-09",
   "waiting": {
    "req": "REQ-07",
    "bound": "the limit (8 minutes, PDC-12)"
   },
   "repeat": "n/a: viewing an order is read-only",
   "unauthorized": "REQ-12",
   "partial": "n/a: the status is shown whole or not at all"
  },
  "CAP-04": {
   "error": "n/a: a stored time cannot be refused by an actor",
   "empty": "n/a: no list is shown",
   "unavailable": "REQ-04",
   "waiting": "n/a: nothing is shown to an actor",
   "repeat": "REQ-06",
   "unauthorized": "n/a: times are read by programme staff only, no new access",
   "partial": "n/a: the two times are stored together or the order keeps today's behaviour"
  },
  "CAP-05": {
   "error": "REQ-17",
   "empty": "n/a: no list is shown",
   "unavailable": "REQ-17",
   "waiting": {
    "req": "REQ-14",
    "bound": "while the switch is off"
   },
   "repeat": "n/a: switching off twice is the same as once",
   "unauthorized": "n/a: the service takes no caller input for the switch; access is whoever holds config access, asked of the Security Engineer (ASM-14)",
   "partial": "n/a: the switch covers all orders"
  }
 },
 "success": {
  "counted_by": "actor",
  "counted": "support contacts about an unanswered order, per 100 orders",
  "threshold": "at most half of the week before release",
  "window": "the first 4 weeks after release",
  "lands_in": "pm-notes",
  "working_check": {
   "counted": "orders with nothing captured that get a yes or no within 10 minutes",
   "threshold": "at least 95%",
   "window": "the first 4 weeks after release"
  },
  "separate_count": {
   "counted": "orders captured (or capture unknown) and unanswered at the limit, per week",
   "window": "the first 4 weeks after release",
   "decision": "PDC-13"
  },
  "guardrail": {
   "counted": "the accepted share of orders",
   "threshold": "does not fall more than 5 points against the week before release",
   "window": "the first 4 weeks after release"
  }
 },
 "data_flows": [
  {
   "data": "placed and answered times on the order",
   "from": "the order service",
   "to": "server-store",
   "who_can_see": "programme staff counting the success measure",
   "retention": "as long as the order is kept",
   "basis": "legitimate-interest",
   "decision": "PDC-07"
  },
  {
   "data": "fixed cancel reason and audit record (time, reason)",
   "from": "the order service",
   "to": "server-store",
   "who_can_see": "customer, restaurant staff, support",
   "retention": "as long as the order is kept",
   "basis": "contract",
   "decision": "PDC-06"
  },
  {
   "data": "the order's result, reason and whether charged",
   "from": "the order service",
   "to": "message",
   "who_can_see": "the customer who placed the order",
   "retention": "not kept beyond the order",
   "basis": "contract",
   "decision": "PDC-06"
  },
  {
   "data": "switch change record (who, when, previous value)",
   "from": "the place where the switch lives, outside the service",
   "to": "log",
   "who_can_see": "Operations and Security",
   "retention": "as long as that place keeps its change history",
   "basis": "legitimate-interest",
   "decision": "PDC-25"
  }
 ],
 "untrusted_input": [],
 "nfr": {
  "areas": {
   "security": "specified",
   "reliability": "specified",
   "performance": "specified",
   "observability": "specified",
   "privacy": "specified",
   "migration": "specified",
   "rollback": "specified",
   "operations": "specified"
  }
 },
 "adjacent": [],
 "exposures": [
  {
   "what": "the reason an order was declined automatically and whether the customer was charged",
   "who": "the customer, who did not enter it",
   "audience": "same",
   "basis": "contract",
   "decision": "PDC-05"
  },
  {
   "what": "orders cancelled automatically with the reason no answer in time, mover system",
   "who": "restaurant staff and support, who did not cancel",
   "audience": "external",
   "basis": "legitimate-interest",
   "decision": "PDC-05"
  }
 ],
 "assumptions": [
  {
   "id": "ASM-01",
   "from_outline": "restaurants answer late or never",
   "evidence": "assumed",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-01"
   ],
   "default_if_false": "reopen the shape",
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "status_note": "Accepted risk, settled at release (Product Lead on the owner's behalf, MAN-2689; owner confirms in the decision packet); the 20% and 10% kills stay as shape-behaviour kills.",
   "shown_false_by": "fewer than 3% of orders reach the limit unanswered over the first 4 weeks after release"
  },
  {
   "id": "ASM-02",
   "from_outline": "support cannot keep up at dinner time",
   "evidence": "assumed",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-01"
   ],
   "default_if_false": "the benefit is smaller; the build is unchanged",
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "status_note": "Accepted risk checked at release (Product Lead on the owner's behalf, MAN-2692).",
   "shown_false_by": "support contacts about unanswered orders are already low at dinner time"
  },
  {
   "id": "ASM-03",
   "from_outline": "a production count of unanswered orders is obtainable",
   "evidence": "none",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-10"
   ],
   "default_if_false": "the success number stays a guess",
   "confirm_by": {
    "who": "release-and-ops-lead",
    "stage": "prd-gate"
   },
   "status": "overridden",
   "status_note": "Overridden: the Release & Ops Lead had no production data and committed to an extract within 2 working days of read access (MAN-2682); the default holds meanwhile. The owner confirms in the decision packet."
  },
  {
   "id": "ASM-04",
   "from_outline": "sizing guess of about 6 M per wave",
   "evidence": "assumed",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-01"
   ],
   "default_if_false": "the budget is reopened",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, first check, ASM-13, ASM-15 and ASM-16 read in one pass (MAN-2708)",
   "if_false": "the budget is reopened"
  },
  {
   "id": "ASM-05",
   "from_outline": "auto-cancel of an already-paid order is handled by a later payments initiative",
   "evidence": "assumed",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-02"
   ],
   "default_if_false": "paid orders keep waiting (PDC-13)",
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "status_note": "Accepted risk settled at release: paid orders keep waiting (PDC-13) until a payments initiative gives a refund path.",
   "shown_false_by": "captured orders exceed 20 in 100 orders placed in any week of the first 4 weeks, with no refund path planned"
  },
  {
   "id": "ASM-06",
   "from_outline": "real store and broker behind the in-memory stand-ins",
   "evidence": "none",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-04"
   ],
   "default_if_false": "a durable store is needed: reshape against the budget",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, first check, ASM-13, ASM-15 and ASM-16 read in one pass (MAN-2708)",
   "if_false": "a durable store is needed: reshape against the budget"
  },
  {
   "id": "ASM-07",
   "from_outline": "paid orders may exist and auto-cancel may leave them paid",
   "evidence": "assumed",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-02"
   ],
   "default_if_false": "no paid orders: the paid-order rule is unused",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, from the charge and refund code of the customer app and the order service (the Release & Ops Lead found none in tiffin-orders and had no production data, MAN-2682)",
   "if_false": "no paid orders: the paid-order rule is unused"
  },
  {
   "id": "ASM-08",
   "from_outline": "a late accept after an auto-decline is rare enough to refuse",
   "evidence": "assumed",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-05"
   ],
   "default_if_false": "reopen the shape when more than 10% of auto-declined orders are tried-accept",
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "status_note": "Accepted risk checked at release (Product Lead on the owner's behalf, MAN-2692).",
   "shown_false_by": "more than 10% of auto-declined orders are ones the restaurant then tries to accept"
  },
  {
   "id": "ASM-09",
   "from_outline": "10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour",
   "evidence": "assumed",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-01"
   ],
   "default_if_false": "numbers replaced from the baseline",
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "status_note": "Accepted risk checked at release (Product Lead on the owner's behalf, MAN-2692); the limit is now 8 minutes (PDC-12).",
   "shown_false_by": "the baseline shows the numbers do not fit dinner-time behaviour"
  },
  {
   "id": "ASM-10",
   "from_outline": "support contacts about unanswered orders can be counted",
   "evidence": "none",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-07"
   ],
   "default_if_false": "the accepted share alone is the guardrail and the PRD says the customer-side number is not measured",
   "confirm_by": {
    "who": "release-and-ops-lead",
    "stage": "prd-gate"
   },
   "status": "overridden",
   "status_note": "Overridden: the Release & Ops Lead had no production data and committed to an extract within 2 working days of read access (MAN-2682); the default holds meanwhile. The owner confirms in the decision packet."
  },
  {
   "id": "ASM-11",
   "from_outline": "a stored placed and answered timestamp can be added to the order",
   "evidence": "assumed",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-10"
   ],
   "default_if_false": "the success measure cannot be counted: reshape",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, first check, ASM-13, ASM-15 and ASM-16 read in one pass (MAN-2708)",
   "if_false": "the success measure cannot be counted: reshape"
  },
  {
   "id": "ASM-12",
   "evidence": "none",
   "kills_shape": false,
   "dependent_reqs": [
    "REQ-02"
   ],
   "default_if_false": "captured orders keep waiting and are counted (PDC-13)",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, from the charge and refund code of the customer app and the order service (the Release & Ops Lead found none in tiffin-orders and had no production data, MAN-2682)",
   "if_false": "captured orders keep waiting and are counted (PDC-13)"
  },
  {
   "id": "ASM-13",
   "evidence": "none",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-05",
    "REQ-11"
   ],
   "default_if_false": "tiffin-restaurants or tiffin-console is a repo of this phase and the budget (PDC-24) is reopened; the owner decides: go back to the Operations-pause shape or raise the appetite",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, first check, ASM-13, ASM-15 and ASM-16 read in one pass (MAN-2708)",
   "if_false": "tiffin-restaurants or tiffin-console is a repo of this phase and the budget (PDC-24) is reopened; the owner decides: go back to the Operations-pause shape or raise the appetite"
  },
  {
   "id": "ASM-14",
   "evidence": "observed",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-13",
    "REQ-17",
    "REQ-18"
   ],
   "default_if_false": "the Operations-pause design (4 repos): the owner decides",
   "confirm_by": {
    "who": "security-engineer",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed with conditions by the Security Engineer (MAN-2709): small named access group; change record the changer cannot edit, retention confirmed; alert outside the service to Operations after 30 minutes off, repeating; unreadable switch raises the same alert; no second approver; one named owner with a quarterly review. Without the alert the shape falls back to the Operations-pause design."
  },
  {
   "id": "ASM-15",
   "evidence": "none",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-12"
   ],
   "default_if_false": "a trusted caller identity must be added: the candidate 1 cost, or a larger appetite; the owner decides",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, first check, ASM-13, ASM-15 and ASM-16 read in one pass (MAN-2708)",
   "if_false": "a trusted caller identity must be added: the candidate 1 cost, or a larger appetite; the owner decides"
  },
  {
   "id": "ASM-16",
   "evidence": "none",
   "kills_shape": true,
   "dependent_reqs": [
    "REQ-13",
    "REQ-17",
    "REQ-18"
   ],
   "default_if_false": "the switch needs a control of its own or a fourth repo: the budget is reopened and the owner decides",
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "status_note": "Carried to grounding with the Tech Lead, first check, ASM-13, ASM-15 and ASM-16 read in one pass (MAN-2708); the Platform Engineer checks the alert and access within ASM-16",
   "if_false": "the switch needs a control of its own or a fourth repo: the budget is reopened and the owner decides"
  }
 ],
 "decisions": [
  {
   "id": "PDC-01",
   "kind": "problem-evidence",
   "source_stage": "outline",
   "q": "Q1"
  },
  {
   "id": "PDC-02",
   "kind": "budget",
   "source_stage": "outline",
   "q": "Q2",
   "replaced_by": "PDC-24"
  },
  {
   "id": "PDC-03",
   "kind": "scope-change",
   "source_stage": "outline",
   "q": "Q2"
  },
  {
   "id": "PDC-04",
   "kind": "shape",
   "source_stage": "outline",
   "q": "Q3"
  },
  {
   "id": "PDC-05",
   "kind": "exposure",
   "source_stage": "outline",
   "q": "Q3"
  },
  {
   "id": "PDC-06",
   "kind": "data-flow",
   "source_stage": "outline",
   "q": "Q3"
  },
  {
   "id": "PDC-07",
   "kind": "data-flow",
   "source_stage": "outline",
   "q": "Q5"
  },
  {
   "id": "PDC-08",
   "kind": "domain-state",
   "source_stage": "outline",
   "q": "Q4"
  },
  {
   "id": "PDC-09",
   "kind": "success",
   "source_stage": "outline",
   "q": "Q5"
  },
  {
   "id": "PDC-10",
   "kind": "user-visible",
   "source_stage": "write-prd"
  },
  {
   "id": "PDC-11",
   "kind": "scope",
   "source_stage": "outline",
   "q": "Q4"
  },
  {
   "id": "PDC-12",
   "kind": "user-visible",
   "source_stage": "readiness",
   "q": "Q1"
  },
  {
   "id": "PDC-13",
   "kind": "scope-change",
   "source_stage": "readiness",
   "q": "Q2"
  },
  {
   "id": "PDC-14",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q3"
  },
  {
   "id": "PDC-15",
   "kind": "exposure",
   "source_stage": "readiness",
   "q": "Q4"
  },
  {
   "id": "PDC-16",
   "kind": "success",
   "source_stage": "readiness",
   "q": "Q5"
  },
  {
   "id": "PDC-17",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q6"
  },
  {
   "id": "PDC-18",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q7",
   "replaced_by": "PDC-21"
  },
  {
   "id": "PDC-19",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q8",
   "replaced_by": "PDC-22"
  },
  {
   "id": "PDC-20",
   "kind": "scope-change",
   "source_stage": "readiness",
   "q": "Q9",
   "replaced_by": "PDC-23"
  },
  {
   "id": "PDC-21",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q11"
  },
  {
   "id": "PDC-22",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q11"
  },
  {
   "id": "PDC-23",
   "kind": "scope-change",
   "source_stage": "readiness",
   "q": "Q11"
  },
  {
   "id": "PDC-24",
   "kind": "budget",
   "source_stage": "readiness",
   "q": "Q11"
  },
  {
   "id": "PDC-25",
   "kind": "data-flow",
   "source_stage": "readiness",
   "q": "Q11"
  },
  {
   "id": "PDC-26",
   "kind": "scope-change",
   "source_stage": "promote",
   "q": "Q11"
  },
  {
   "id": "PDC-27",
   "kind": "promote",
   "source_stage": "promote",
   "q": "Q11"
  }
 ],
 "challenge": {
  "C1": "asked",
  "C2": "asked",
  "C3": "asked",
  "C4": "asked",
  "C5": "settled",
  "C6": "asked",
  "C7": "asked",
  "C8": "asked",
  "C9": "asked",
  "C10": "asked",
  "C11": "asked",
  "C12": "asked"
 },
 "promote": {
  "q": "Q11",
  "chosen_n": 2,
  "readiness_recommended": 2,
  "why": "owner chose B at the cap: promote candidate 2 with its failing rows accepted as risks (Q11)",
  "answers": []
 },
 "handoff": {
  "stage": "write-prd",
  "outcome": "promoted",
  "forge": {
   "title": "prd: INIT-TIF-012",
   "body-from": "docs/prd/INIT-TIF-012.md",
   "includable": [
    "docs/prd/INIT-TIF-012.md",
    "docs/readiness/INIT-TIF-012/report.md",
    "docs/readiness/INIT-TIF-012/questions.md"
   ]
  }
 }
}
```
