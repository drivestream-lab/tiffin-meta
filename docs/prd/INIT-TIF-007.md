---
id: INIT-TIF-007
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.9
supersedes: null
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
contributors: [mandate-test-2[bot]]
on-behalf-of: 0xbeefdead
model: claude-sonnet-5-5
---

# PRD: INIT-TIF-007 — Every order gets a clear yes or no quickly

## summary

Job: a customer learns quickly, at dinner time too, whether the restaurant will make their order. Shape (cancel on silence; tiffin-orders alone, 1 repo, 1 wave; the owner's answer, PDC-05 and PDC-23): every new order gets a 5-minute response deadline (a setting); when it passes with no answer, tiffin-orders cancels the order using today's cancelled status, and keeps the reason (no response), the time and any late answer on the order (D1). The customer app, the shared status type, the tablet and the console are not touched: the customer sees the app's existing three lines (waiting, accepted, cancelled), so this shape adds no new status value, no app change and no new words. What it gives up: the customer is not told how long they may wait, and is not told the restaurant didn't respond (ASM-35, ASM-36); both are Later and need the customer app. The silence outcome ships behind a switch that is off at release. **There is no payment gate on the switch** (the owner's answer, PDC-30): rejecting an order does not refund today (ASM-15, refuted), no payment owner is named (ASM-30), so a customer may be cancelled while still charged and nobody is accountable for it. No customer text promises money safety or a 7-day refund until a payment owner is named and the Legal Adviser writes the wording (REQ-15). Because this touches a customer's money, the owner accepted the risk (readiness Q23 B, PDC-34): the Product Lead is the named contact for reports of a customer charged for a cancelled order until a payment owner exists, the go checklist records it (REQ-18), and a real report turns the switch off and returns the question to the owner (ASM-38, overridden). There is no trigger and no ship-by date: the phase goes on because dinner-time support load is already beyond capacity (the owner's answer, PDC-50). The support lead's 1 to 10 Dec 2026 figures (about 20% of dinner-time orders unanswered, about 30% after 10 minutes) are the owner's declared figures, not a trigger. Support's dinner-time load is not relieved by this phase: "support stepping in from the console" (reopen, restaurant reminders, the console queue) is Later, not built. The kill line is a rise of more than 10 points above the measured dinner-time baseline for 2 weeks (placeholder, proposed, untested). The problem is assumed and the baseline is not in (ASM-19 to ASM-24). The decisions on shape, budget, states, exposure, words and Later items were answered by the owner or on the owner's behalf (acting) and are carried. The cost sits inside tiffin-orders: durable storage for deadlines, a scheduler and an atomic claim of a due order (constraints); if they do not fit one wave, the phase returns to the Product Lead as a scope change.

## intent

Today a customer who orders waits without knowing; some restaurants answer late and some never answer, and the customer learns the outcome only by calling. Support spots unanswered orders in the console and phones the restaurant, and at dinner time cannot keep up. After this ships **and the silence outcome is switched on**, every new order reaches accepted or cancelled within the response deadline, and the customer sees the app's existing waiting line, then its existing accepted or cancelled line. A customer whose order was cancelled for silence sees the same line as for any cancel: "Your order was cancelled." Until the switch is on (REQ-18) the customer sees what they see today. Support's dinner-time load is not relieved by this phase: support cannot see or reopen a silence-cancelled order, and restaurant reminders and the console queue are later. No customer text says anything about money (REQ-15).

## job

A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01). The brief's words: "Customers place an order and then wait without knowing whether the restaurant will make it. Some restaurants answer late and some never answer, and the customer finds out only when they call us."

**Problem evidence.** How often: about 20% of dinner-time orders unanswered today and about 30% after 10 minutes, 1 to 10 Dec 2026 (the owner's declared figures from the support lead; the data file is not in a repo). Cost: the customer waits without knowing and phones support; support phones the restaurant and cannot keep up at dinner time. Source: the support lead's brief and the owner's declared figure; no data file on record. Status: **assumed** (ASM-01, ASM-43, ASM-44). Workaround today: support spots unanswered orders in the console and phones the restaurant. The support lead brings the baseline (share of dinner-time orders unanswered in 5 minutes, support calls per night, minutes per call) and the data file before the PRD gate (ASM-19 to ASM-24).

**Accepted consequences** (owner review Q34 A). The customer is told no wait time, no reason and no next step (owner: Product Lead; signal ASM-35). Durable storage for deadlines, a scheduler and an atomic claim of a due order are new work in tiffin-orders (owner: Tech Lead; if they do not fit one wave the phase returns to the Product Lead as a scope change).

**Shapes considered.** cancel on silence (this candidate, PDC-23; 1 repo); auto-timeout with a new status value and new customer words (candidate 1; 3 repos); console-first (1 repo, tiffin-console: console flags unanswered orders; still needs a person per order at dinner time); full (5 repos, over budget); no-build (more support staff; a cost every night, does not scale).

## why-now

There is no trigger and no ship-by date (the owner's answer, decision packet Q29 B, PDC-50): the phase goes on because dinner-time support load is already beyond capacity (the brief: "At dinner time we can't keep up"). The support lead's count for 1 to 10 Dec 2026, about 20% of dinner-time orders unanswered (about 30% after 10 minutes), is the owner's declared figure and is not the trigger (no data file; ASM-43, ASM-44). If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support. Because the phase ships behind a switch that is off at release, the customer's gain starts when the Product Lead gives the go (REQ-18).

## success-measure

Counted by the customer's own action: customer contacts asking whether their order will be made, per 100 dinner-time orders, fall against the baseline by at least 50% (proposed, untested; the support lead sets the target at the PRD gate) within 4 weeks **of the silence outcome being switched on in production**. These are the owner's words (outline Q8 A) and the count is not widened. **The success number does not count until the switch is on:** before then every order behaves as today and a fall or rise in contacts says nothing about this change. It is read from support's contact log by the support lead. If there is no reason tag (ASM-17): support tallies contacts by hand for the period, or total dinner-time contacts per 100 orders is counted. A customer whose order was cancelled for silence may contact support with a different question (why, where is my food, will I be charged); those contacts are not in this number, so it does not see the contacts this shape creates. They are read separately as the signal of ASM-35 and of the "will I be charged" reports of REQ-18, and having a tag or tally that separates them is on the switch-on checklist (REQ-18). Counting them in the success number as well would be a wider measure than the owner's; the PM does not widen it alone. This also does not see orders where the customer never contacted support; the abandonment rate on silence-cancelled orders (customers who do not order again) is a second reading, with no threshold yet (ASM-35, ASM-46). This shape does not tell the customer how long to wait or why the order was cancelled, so contacts may fall less than under candidate 1 (ASM-35).

**Guardrail.** (Owner review Q40 A: a third reading is added: any report of a customer charged for a cancelled order turns the switch off, REQ-18; it has no threshold.) Restaurant acceptance share no more than 5 points below baseline, and no more than 10% of silence-cancelled orders answered by the restaurant within 10 minutes after the deadline, over the 4 weeks after the switch is on. Both are declared placeholders (the owner's outline answer, PDC-10); the owner does not wait for the baseline, and the figures are re-set from it after release (PDC-36). The second reading is weak: a silence-cancelled order drops off the tablet, so the count of late answers reads near zero whatever restaurants do (PDC-18); the late answer is recorded on the order (REQ-04) so it can be counted, and the acceptance share is the guardrail that can fail. The second reading can pass while customers still wait; the first guardrail (acceptance share) carries the real protection (Product Lead, MAN-2525; weak by design, carried from the owner).

**Kill assumption.** Fails if cancellations for silence (reason: no response, D1) rise more than 10 points above the measured dinner-time baseline of unanswered orders at 5 minutes, for 2 consecutive weeks after the switch is on (placeholder, proposed, untested; PDC-32). The 20% line and the 30%-after-10-minutes line are dropped. Then the shape cancels orders restaurants would have made: customers lose food they wanted and restaurants lose sales. The line is a declared placeholder: the owner does not wait for the baseline (PDC-36), and the line is re-set from the measured baseline after release (ASM-19).

## actors

- The customer: learns the outcome from the app's existing lines. The customer app offers no cancel today, so the customer does not cancel in this phase (ASM-32, refuted).
- Restaurant staff: accept or reject on the tablet, as today. A silence-cancelled order drops off their tablet (the tablet shows only orders still waiting); they are not shown it and cannot reopen it.
- Support staff: not changed in this phase. The console lists only orders still waiting, so support does not see a silence-cancelled order and cannot reopen it; the workaround is phoning the restaurant, as today (left out by the brief; named here).
- The orders service: moves the order at the deadline (a system actor).
- No payment owner is named, and none is a dependency of this phase (the owner's answer, PDC-30). The Product Lead is the named contact for reports of a customer charged for a cancelled order until a payment owner exists (REQ-18, ASM-38).

## capabilities

| CAP | Capability | Journeys | Scope |
|---|---|---|---|
| CAP-01 | Every new order gets a response deadline and reaches a yes or no, even when the restaurant is silent, including orders already waiting when the outcome is switched on | JRN-01, JRN-02, JRN-05 | SCP-01 |
| CAP-02 | The odd cases of silence are handled: late answer, unreachable tablet, answer and deadline together | JRN-02, JRN-03 | SCP-01 |
| CAP-03 | The deadline and the outcome for silence are settings | JRN-02 | SCP-01 |
| CAP-04 | The customer sees waiting, then yes or no, in the app's existing lines | JRN-01, JRN-02 | SCP-02 |
| CAP-06 | A silence cancel adds no payment action, and no customer text promises money safety or a refund; the silence outcome ships behind a switch that is off at release, with no payment gate | JRN-02, JRN-05 | SCP-01 |

Support reopening a silence-cancelled order is not a capability of this phase: see Later in `non-goals`.

## requirements

| REQ | CAP | Condition and observable result | Evidence |
|---|---|---|---|
| REQ-01 | CAP-01 | When a customer places an order, the order is awaiting-answer (today's placed status) and, with the silence outcome on, carries a response deadline (5 minutes unless the setting says otherwise). | live |
| REQ-02 | CAP-01 | When restaurant staff accept or reject the order before its deadline, the order becomes accepted or cancelled (a restaurant's no ends as cancelled, as today), the deadline stops applying, and the customer sees that outcome. | live |
| REQ-03 | CAP-01 | With the silence outcome on, when the deadline passes and the restaurant has neither accepted nor rejected, the order becomes cancelled (today's status, no new value), and its outcome, reason (no response) and time are recorded on the order (D1). The deadline cancels only an order that is still awaiting-answer: never an accepted one, although today's cancel path would also take an accepted order. The cancel follows the path a restaurant's no takes and adds nothing to it (REQ-15). | live |
| REQ-04 | CAP-02 | When the restaurant accepts or rejects an order that was cancelled for silence, the order stays cancelled, the customer is told nothing more, and the late answer and its time are recorded as data on the order (D1), in the place where today an answer to an order that is no longer waiting is refused (where exactly is a spec choice); it is not a measure (PDC-18). | live |
| REQ-05 | CAP-02 | When the restaurant's tablet cannot be reached or reports nothing, the order is treated as silence: the deadline still applies and the order is cancelled at it. | live |
| REQ-06 | CAP-02 | When a restaurant answer, a support cancel and the deadline arrive at the same moment, exactly one outcome stands (the one recorded first), and the customer sees one outcome. | unit |
| REQ-07 | CAP-03 | The response deadline and the outcome given to silence are settings that can be changed without a rebuild: they are environment variables of the orders service, and a change takes effect when the service restarts (no new store or screen for settings). A runtime store that applies a change at once is heavier (new storage and a way to edit it, in the one repo and one wave) and is Later; this paper chooses the light option because the phase's budget is one wave and the switch changes rarely, and the cost is that turning the outcome off at dinner time takes a restart to apply. In production the silence outcome is off at release (REQ-18). With it off, no order is cancelled for silence, including an order that already carries a deadline: it stays awaiting-answer and the customer keeps the text they see today (MSG-01). A changed deadline value applies only to orders that get a deadline after the change and never overrides the off switch. | inspection |
| REQ-08 | CAP-04 | While an order is awaiting-answer, the customer sees the app's existing waiting line (MSG-01). This phase does not tell the customer how long they may wait at most (Later; ASM-35). | live |
| REQ-09 | CAP-04 | When an order becomes accepted or cancelled, the customer sees the app's existing line for it (MSG-02, MSG-03). A cancelled order shows MSG-03 whoever or whatever ended it: the restaurant saying no, support, or the deadline passing; the customer is not told which. None says anything about money (REQ-15). This phase changes none of the app's words (PDC-27); the Legal Adviser checks MSG-03 for use on a silence cancel, and it must neither promise nor imply a refund (ASM-25). **Until the Legal Adviser confirms, no refund, money-safety or timing promise is made to the customer** (Product Lead, MAN-2525). | live |
| REQ-15 | CAP-06 | A silence cancel adds no payment action of its own: it follows the same path as a restaurant rejection, which makes no payment call today (Tech Lead, MAN-2473). Rejection does not refund today. No requirement, message or journey of this PRD says or implies money back, and no customer text promises money safety or a 7-day refund until a payment owner is named and the Legal Adviser writes the wording. | inspection |
| REQ-16 | CAP-01 | When the silence outcome is switched on, an order that is already awaiting-answer and has no deadline gets one counted from the moment of the switch (the full setting, 5 minutes unless changed), not from when it was placed; no order is cancelled at the instant of the switch. Orders that already have a deadline keep it only while the outcome stays on; if it is switched off, REQ-07 applies and none of them is cancelled for silence. | live |
| REQ-18 | CAP-06 | The silence outcome is off in production at release and stays off until (a) the Product Lead has given the go on the initiative's issue, and (b) support has a contact reason tag, or a manual tally, that separates contacts asking whether the order will be made (the success measure) and contacts about a silence-cancelled order (the signal of ASM-35 and of 'charged for a cancelled order' reports, not part of the success number) from other contacts. The Release & Ops Lead then turns the setting on, after checking (b); nobody else does. **There is no payment gate** (PDC-30): the go does not wait for a payment owner, and the risk is stated plainly: a customer may be cancelled while still charged, and until a payment owner exists the Product Lead is the named contact for reports of a customer charged for a cancelled order (ASM-30, ASM-38; the owner's answer, readiness Q23 B). The go checklist records that contact. A real report of a customer charged for a cancelled order turns the switch off and returns the question to the owner. | inspection |

No requirement covers a failed refresh: the app is not changed, so what it shows then is unchanged and out of scope (Later). The numbers are retired, not reused; so are the first draft's support-reopen requirements (PDC-16).

## journeys

| JRN | Journey and numbered steps (actor action, what they see) | CAPs |
|---|---|---|
| JRN-01 | **The restaurant answers in time.** (1) The customer places an order and sees the app's waiting line (MSG-01, STA-01). (2) The restaurant's staff accept it on the tablet, as today (STA-02). (3) The customer sees the app's accepted line (MSG-02, STA-02). (4) If staff reject it instead, the order ends cancelled and the customer sees the app's cancelled line (MSG-03, STA-03). | CAP-01, CAP-04 |
| JRN-02 | **The restaurant does not answer (silence outcome on).** (1) The customer places an order and sees the waiting line, with no time promised (MSG-01, STA-01). (2) Nobody at the restaurant answers, or the tablet cannot be reached; the deadline passes. (3) The order moves to cancelled, with outcome, reason (no response) and time recorded (STA-03); it drops off the restaurant's tablet and is not in the console list. (4) At its next refresh (within 10 seconds) the customer sees the cancelled line, "Your order was cancelled." (MSG-03); it does not say the restaurant did not respond. (5) No payment action is taken by this change and the customer is told nothing about money (REQ-15). | CAP-01, CAP-02, CAP-03, CAP-04, CAP-06 |
| JRN-03 | **The restaurant answers after the deadline.** (1) An order is already cancelled for silence and the customer has seen the cancelled line (STA-03, MSG-03). (2) Restaurant staff then accept or reject it, if their tablet still lets them. (3) The order stays cancelled; the customer sees nothing new; the late answer and time are recorded. | CAP-02 |
| JRN-05 | **The outcome is switched on in production.** (1) The Product Lead gives the go on the initiative's issue, with the checklist of REQ-18 recorded (the Product Lead named as the contact for 'charged for a cancelled order' reports, ASM-38); support has the reason tag or manual tally ready (REQ-18). (2) The Release & Ops Lead turns the silence outcome on (a setting change applied at a restart, REQ-07). (3) Orders already waiting get a deadline counted from that moment (REQ-16). (4) From then on journeys JRN-02 and JRN-03 apply, and the success measure starts counting. | CAP-01, CAP-06 |

## negative-paths

| CAP | Path | REQ | Required behaviour | Why it matters |
|---|---|---|---|---|
| CAP-01 | error, unavailable, waiting | REQ-03 | Silence ends in cancelled at the 5-minute bound (a setting), once the outcome is on | The customer is never left waiting with no end |
| CAP-01 | empty | n/a | Every order is created awaiting-answer; there is no empty case | |
| CAP-01 | repeat | n/a | A second answer from staff is the late answer of REQ-04 | |
| CAP-01 | unauthorized | n/a | Existing access unchanged | |
| CAP-01 | partial | REQ-16 | Orders already waiting at the switch get a deadline counted from the switch | No customer is cancelled the instant the outcome is turned on |
| CAP-02 | error, unavailable | REQ-05 | An unreachable tablet counts as silence | A down restaurant must not leave the customer waiting |
| CAP-02 | repeat | REQ-04 | A late answer changes nothing and is recorded | The customer is not given a second, contradicting outcome |
| CAP-02 | partial | REQ-06 | Answer, support cancel and deadline together: one outcome | No double outcome |
| CAP-02 | waiting | n/a | The customer app has no cancel (ASM-32, refuted); the deadline is the only way out of waiting | |
| CAP-02 | empty, unauthorized | n/a | No new empty case; existing access unchanged | |
| CAP-03 | all | REQ-07 | A setting has no failure the customer sees; turning silence off stops every silence cancel, orders with a deadline included, and returns to today once the service has restarted (REQ-07) | A rollback at dinner time takes the time of a restart |
| CAP-04 | error, unavailable | n/a | Unchanged and out of scope: this phase does not change what the app shows when a refresh fails, and this paper does not describe it (the refresh-failure words are Later) | The app is not touched; what it shows today was not read |
| CAP-04 | waiting | REQ-03 | The wait ends at the deadline (5 minutes, a setting); the customer is not told the bound (Later) | The wait has an end, but the customer cannot see it |
| CAP-04 | repeat | n/a | Reloading shows the same status | |
| CAP-04 | empty, unauthorized, partial | n/a | An order always has one status; existing access unchanged | |
| CAP-06 | all | REQ-15 | No payment action of its own; no message about money; off at release and on only at the Product Lead's go (REQ-18); no payment gate | A customer may be cancelled while still charged and nobody is accountable (ASM-38); the Product Lead accepts that before the PRD signs |

## contracts

N/A: no contract is added or changed. The orders service already tells the customer app an order's status, and this shape adds no value to it: a silence cancel is today's cancelled status, and the reason and time stay on the order inside tiffin-orders (D1). The shared status type (tiffin-common) is not changed.

## nfr

- **Security:** specified. Nobody can reopen a silence-cancelled order in this phase, and a restaurant cannot reopen by answering late (REQ-04). Only the Release & Ops Lead turns the silence outcome on, on the Product Lead's go (REQ-18). Existing access is unchanged.
- **Reliability:** specified. Silence includes an unreachable tablet (REQ-05); one outcome stands when an answer, a cancel and the deadline coincide (REQ-06).
- **Performance:** specified. With the outcome on, the customer sees the outcome within the response deadline (5 minutes, a setting) plus the time to refresh the status: the customer app polls every 10 seconds (Tech Lead, MAN-2485), so the customer sees it within 5 minutes and 10 seconds at most.
- **Observability:** specified. Outcome, reason and time are recorded on every silence-cancelled order (D1) so the kill threshold can be counted; a late answer is recorded there too, as data.
- **Privacy:** specified. D1 holds an outcome, a reason and a time, and nothing about the customer beyond the order (ASM-27). The customer wording is today's, unchanged; the Legal Adviser checks its use on a silence cancel (ASM-25).
- **Migration and compatibility:** specified. No shared type, contract or customer app change; the order record gains a reason, a time and a late-answer note inside tiffin-orders. Orders in flight at the switch: REQ-16 (switch on) and REQ-07 (switch off). Other readers of order events see a cancel they already know (ASM-34).
- **Rollback:** specified. Turning the silence outcome off returns to today's behaviour with no rebuild, applied by a restart of the orders service (REQ-07): from that restart no order is cancelled for silence, including one that already carries a deadline, which stays awaiting-answer. An order already cancelled stays so.
- **Operations:** specified. The deadline and the outcome are settings read at restart (REQ-07); the outcome is off in production until the Product Lead's go and the reason tag or tally exist (REQ-18); support still phones restaurants in this phase.

**Data flow D1.** Outcome, reason (no response) and time, and a late answer, are kept on the order in the orders service. Who can see it: the orders service's own record; neither the console nor the restaurant tablet shows it (Tech Lead, MAN-2476). Retention: with the order record, under its existing retention; the silence reason must be queryable so the kill threshold and the contact measure can be counted. Basis: contract (it is part of fulfilling the order). Decided in PDC-08 and carried unchanged: this shape keeps the same data in the same place.

**Untrusted input.** None beyond what the order already carries: the restaurant's answer comes from the existing tablet path and is only accepted while the order is awaiting-answer (REQ-04).

## constraints

Budget: 1 repo (tiffin-orders), 1 wave (PDC-24). Cost inside that repo, found by the Tech Lead (ASM-05): the order store is in memory with no scheduler and no reading of settings today (MAN-2493), so durable storage for deadlines, a scheduler and an atomic claim of a due order are new work in tiffin-orders; how many instances of the service run is unknown and grounding names it. If this does not fit one wave, or a second repo is needed, it returns to the Product Lead as a scope change; the budget is not quietly stretched. The deadline and the outcome are settings. Nothing is built in tiffin-common, tiffin-customer-app, tiffin-restaurants or tiffin-console. The brief's "support stepping in from the console" is deferred, not met by this phase (PDC-16).

## non-goals

**Won't:**
- payments and refunds: out of scope in the brief. This PRD adds no payment action (REQ-15) and has no payment gate on the switch (PDC-30). No customer text promises money safety or a 7-day refund until a payment owner is named and the Legal Adviser writes the wording. Rejecting an order does not refund today (ASM-15, refuted). Where the customer's money is handled is not known (ASM-30): a customer may be cancelled while still charged and nobody is accountable; the owner accepted this (readiness Q23 B, PDC-34); the Product Lead is the named contact for reports of a customer charged for a cancelled order, and a real report turns the switch off and returns the question to the owner (REQ-18, ASM-38).
- a customer cancel: none exists in the app (ASM-32, refuted; PDC-31); it would be new work in a second repo
- choosing or assigning a courier: out of scope in the brief
- menus and prices: out of scope in the brief
- ratings: out of scope in the brief
- anything after the restaurant starts cooking: out of scope in the brief

**Later:**
- wait-time and next-step words for the customer (ASM-35, ASM-36): needs the customer app, a second repo; brought in if the Q9 signal fires. Trigger to revisit: more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch (ASM-35). This also covers "the restaurant didn't respond" in new words checked by the Legal Adviser and the app's wording when a refresh fails.
- support reopen from the console: needs tiffin-console, a second repo; the console list shows only placed orders and the orders service accepts only waiting orders. Trigger to revisit: support contacts about silence-cancelled orders (ASM-17, ASM-31); no signal if that reason tag cannot exist. A late-answer count is not used: a silence-cancelled order drops off the tablet, so it would read near zero (PDC-18). The later-phase fix for late answers is to show silence-cancelled orders on the restaurant tablet for 10 minutes (tiffin-restaurants, a further repo). The brief's "support stepping in from the console" is therefore deferred; in this phase a silence cancel is final for the customer, who can order again.
- restaurant tablet reminders (tiffin-restaurants): needs a second repo
- console queue and timer for support (tiffin-console): needs a second repo

**Adjacent live PRD lines:** none. No live PRD exists in docs/prd, so no line is touched.

## assumptions

| ASM | Assumption | Evidence | Dependent REQs | Default if false | Confirm-by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | Restaurants often fail to answer new orders at dinner time (the support lead's account and the owner's declared figure, about 20% of dinner-time orders unanswered, 1 to 10 Dec 2026; no data file) | assumed | REQ-03 | Few orders go unanswered; the shape adds little: re-shape toward console-first or stop | support-lead, prd-gate | accepted-risk (Product Lead, MAN-2525): baseline unverified, the first read of the real contact log replaces it and the success number is not valid until then; shown false if fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log |
| ASM-02 | Same fact as ASM-01, as the outline recorded it again: Restaurants often fail to answer at dinner time | assumed | REQ-03 | As ASM-01 | support-lead, prd-gate | accepted-risk (Product Lead, MAN-2525): baseline unverified, the first read of the real contact log replaces it and the success number is not valid until then; shown false if fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log |
| ASM-03 | Same fact as ASM-01, as the outline recorded it again: restaurants often never answer | assumed | REQ-03 | As ASM-01 | support-lead, prd-gate | accepted-risk (Product Lead, MAN-2525): baseline unverified, the first read of the real contact log replaces it and the success number is not valid until then; shown false if fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log |
| ASM-04 | The trigger is the support lead's 1 to 10 Dec 2026 count (about 20% of dinner-time orders unanswered, about 30% after 10 minutes); no dated event and no ship-by date exists | assumed | — | A date turns up: re-plan the order of work, not the shape | product-lead, prd-gate | overridden (the owner, readiness Q29 B: there is no trigger; the phase goes on because dinner-time support load is already beyond capacity) |
| ASM-05 | 1 repo (tiffin-orders) is enough for the chosen shape: it can set the deadline, cancel at it, and keep the reason, time and any late answer on the order | observed | REQ-01, REQ-03, REQ-04 | A second repo is a scope change that returns to the Product Lead; candidate 1 stands | tech-lead, grounding | confirmed (PDC-29): the deadline can be set when the order is placed, the cancel goes through the path a restaurant's no takes, and reason, time and late answer are kept on the order; checked by the Tech Lead in tiffin-orders app/routes.py:34-52, 73-76 and app/store.py:1 (MAN-2493). The cost is higher than first stated: see constraints |
| ASM-06 | Same fact as ASM-05, as the outline recorded it again: the repos are enough | observed | REQ-01, REQ-03 | As ASM-05 | tech-lead, grounding | confirmed, as ASM-05 (Tech Lead, MAN-2493) |
| ASM-07 | Repo counts per shape are estimates | assumed | REQ-01 | The shape is re-priced; a larger count returns to the Product Lead | tech-lead, grounding | carried to grounding |
| ASM-08 | The restaurant tablet and the support console can show an auto-rejected status without a code change | observed | REQ-03 | — | tech-lead, grounding | refuted: the tablet removes any order that is not waiting and the console list shows only waiting orders, so neither shows it (Tech Lead, MAN-2476); no change is needed because this phase does not rely on them showing it, and E2 and E3 are dropped; moot in this shape, which adds no new status (owner review Q36 A) |
| ASM-09 | Same fact as ASM-08, as the outline recorded it again: whether they show a new status without change | observed | REQ-03 | — | tech-lead, grounding | refuted, as ASM-08; moot in this shape, which adds no new status (owner review Q36 A) |
| ASM-10 | Same fact as ASM-08, as the outline recorded it again: the tablet or console can show auto-rejected without change | observed | REQ-03 | — | tech-lead, grounding | refuted, as ASM-08; moot in this shape, which adds no new status (owner review Q36 A) |
| ASM-11 | 5 minutes is a fair response deadline | assumed | REQ-03, REQ-07 | The deadline is a setting: change the value, no rebuild | legal-adviser, prd-gate | accepted-risk (Product Lead, MAN-2525): restricted wording, no refund, money-safety or timing promise until the Legal Adviser confirms; shown false if the Legal Adviser's answer sets a different deadline, or a customer reports a wrong promise about the wait |
| ASM-12 | Same fact as ASM-11, as the outline recorded it again: 5 minutes is a fair wait | assumed | REQ-03, REQ-07 | As ASM-11 | legal-adviser, prd-gate | accepted-risk (Product Lead, MAN-2525): restricted wording, no refund, money-safety or timing promise until the Legal Adviser confirms; shown false if the Legal Adviser's answer sets a different deadline, or a customer reports a wrong promise about the wait |
| ASM-13 | How an offline tablet reports itself is not known | none | REQ-05 | An offline tablet is treated as silence and the order is cancelled at the deadline, as REQ-05 says; if the tablet cannot be told apart from a slow answer, REQ-05 is unchanged but the baseline of silent orders is read with that in mind | tech-lead, grounding | carried to grounding |
| ASM-14 | Same fact as ASM-13, as the outline recorded it again: how an offline tablet is reported | none | REQ-05 | As ASM-13 | tech-lead, grounding | carried to grounding |
| ASM-15 | Rejecting an order already refunds or releases the customer's payment | observed | REQ-15 | — | tech-lead, grounding | refuted: the cancel path makes no payment call and no tiffin repo has payment code (Tech Lead, MAN-2473). Replaced by PDC-13: ship dark, REQ-15, REQ-18, ASM-30 |
| ASM-16 | Same fact as ASM-15, as the outline recorded it again: refund behaviour on rejection | observed | REQ-15 | — | tech-lead, grounding | refuted, as ASM-15 |
| ASM-17 | The support contact log has a reason tag for 'will my order be made' | none | — | Support tags contacts by hand for a sample period, or total dinner-time contacts per 100 orders is counted | support-lead, prd-gate | accepted-risk (Product Lead, MAN-2525): baseline unverified, the first read of the real contact log replaces it and the success number is not valid until then; shown false if support has no reason tag and no manual tally can separate the contacts by the switch-on check (REQ-18) |
| ASM-18 | Same fact as ASM-17, as the outline recorded it again: a reason tag exists in support's contact log | none | — | As ASM-17 | support-lead, prd-gate | accepted-risk (Product Lead, MAN-2525): baseline unverified, the first read of the real contact log replaces it and the success number is not valid until then; shown false if support has no reason tag and no manual tally can separate the contacts by the switch-on check (REQ-18) |
| ASM-19 | Baseline: how often orders go unanswered, how many customers are affected, what each contact costs, and the contact volume are not measured | none | — | The success target, guardrails and kill threshold are declared placeholders and are re-set after release | support-lead, release | overridden (the owner, readiness Q24: does not wait for the baseline) |
| ASM-20 | Same fact as ASM-19, as the outline recorded it again: frequency of silence and contact volume | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-21 | Same fact as ASM-19, as the outline recorded it again: no frequency or cost data exists | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-22 | Same fact as ASM-19, as the outline recorded it again: how many customers are affected | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-23 | Same fact as ASM-19, as the outline recorded it again: how often orders go unanswered | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-24 | Same fact as ASM-19, as the outline recorded it again: how often silence happens | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-25 | The Legal Adviser's view on the deadline and on showing today's customer line, "Your order was cancelled.", for an order cancelled because the restaurant did not answer is not known; the line must not promise or imply a refund | none | REQ-09 | Legal's wording replaces the MSG text; the requirement is unchanged | legal-adviser, prd-gate | accepted-risk (Product Lead, MAN-2525): restricted wording, no refund, money-safety or timing promise until the Legal Adviser confirms; shown false if the Legal Adviser's answer changes the cancelled line, or a customer reports they were told of a refund or a time |
| ASM-26 | Same fact as ASM-25, as the outline recorded it again: Legal's view on the wording | none | REQ-09 | As ASM-25 | legal-adviser, prd-gate | accepted-risk (Product Lead, MAN-2525): restricted wording, no refund, money-safety or timing promise until the Legal Adviser confirms; shown false if the Legal Adviser's answer changes the cancelled line, or a customer reports they were told of a refund or a time |
| ASM-27 | D1 (outcome, reason, time on the order) holds no personal data beyond the order | none | REQ-03 | Ask the Legal Adviser for the basis and retention before the gate | legal-adviser, prd-gate | confirmed (checked by the PM from the PRD's own D1 wording; it rests on this wording; if the spec adds who answered or any customer field, D1 changes and the Legal Adviser is asked) |
| ASM-28 | The support console's existing accept action works on an auto-rejected order and the orders service takes it as a reopen | observed | — | — | tech-lead, grounding | refuted: the orders accept only allows a waiting order and the console list is filtered to waiting orders (Tech Lead, MAN-2476); reopen is Later |
| ASM-29 | Other readers of the order status (couriers, any other consumer) are unaffected by this shape: it adds no status value | none | — | None for this shape: it adds no new status value and no contract, so no reader has to tolerate one; it rests on ASM-34 (a cancel no restaurant staff made), which is confirmed | tech-lead, grounding | carried to grounding (candidate 1's assumption; here it asks only that the Tech Lead sees no reader depends on a value this shape does not add) |
| ASM-30 | Where the customer's money is handled and who owns it is not known; no payment owner is named, and the silence switch has no payment gate (the owner's answer, PDC-30) | none | REQ-15, REQ-18 | A customer is cancelled while still charged and nobody is accountable; the owner accepted it (ASM-38, overridden); the Product Lead is the named contact for such reports, and a real report turns the switch off and returns the question to the owner | payment-owner, release | overridden (the owner, outline Q5 C): ship with no payment gate; no payment owner is named; see ASM-38 |
| ASM-31 | Restaurants answer late, after a silence cancel, often enough to need a support reopen; the signal is support contacts about silence-cancelled orders (ASM-17) | none | — | No reopen is built; the Later item stays Later | support-lead, prd-gate | accepted-risk (Product Lead, MAN-2525): baseline unverified, the first read of the real contact log replaces it and the success number is not valid until then; shown false if more than 30% of silence-cancelled orders are followed by a restaurant's late answer or a customer contact in the 4 weeks after the switch |
| ASM-32 | A customer can cancel an order today while it is awaiting an answer | observed | — | — | tech-lead, grounding | refuted: the customer app order page shows one line of text and polls every 10 seconds, with no cancel button or handler; today it shows "We've sent your order to the restaurant." while placed and "Your order was cancelled." when cancelled (Tech Lead, MAN-2485: tiffin-customer-app/app/orders/[id]/page.tsx:6-23, lib/orders.ts). The customer-cancel requirement and journey are dropped; a Cancel button is Later |

| ASM-33 | The customer app's existing line for an accepted order tells the customer the restaurant will make it | observed | REQ-09 | The app needs a line: a second repo, which returns to the Product Lead | tech-lead, grounding | confirmed: "The restaurant is making your food." (tiffin-customer-app/app/orders/[id]/page.tsx:7); read by the Product Lead acting for the owner, MAN-2494 |
| ASM-34 | Other readers of order events (the restaurant and courier services) already handle a cancel that no restaurant staff made, and treat it as any cancel | observed | REQ-03 | Those readers need a change: a second repo, which returns to the Product Lead; or the cancel is held until they do | tech-lead, grounding | confirmed: tiffin-couriers ignores every event except order.ready (app/subscriber.py:4-9) and tiffin-restaurants clears the order on any event that is not placed (Tech Lead, MAN-2493; answered in MAN-2495); only the two catalogue readers were checked, in the local checkout; a cancel after order.ready is after cooking and out of scope |
| ASM-35 | Customers need to be told "the restaurant didn't respond" and how long to wait, apart from "cancelled" and the app's waiting line (the red team's assumption; candidate 1 does it) | assumed | REQ-08, REQ-09 | More than 30% of silence-cancelled orders are followed by a customer contact: bring the Later customer-words item in, as candidate 1 shows | product-lead, release | accepted-risk (answered acting for the owner): shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead, reviewed by the Product Lead at the 4-week review; the abandonment rate on silence-cancelled orders is a second reading with no threshold yet; the 30% is a placeholder, re-set against the baseline at that review; the reason tag or manual tally is on the switch-on checklist (REQ-18); still true (owner review Q37, Q38, Q39 A): the bet is that a bare 'cancelled' is enough |
| ASM-36 | A bare "Your order was cancelled." is tolerable to a customer at dinner time, with no reason and no next step | assumed | REQ-09 | More than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch: bring the Later customer-words item in; the same signal as ASM-35 | product-lead, release | accepted-risk (answered by the owner, Q20 A): shown false by more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch (proposed, untested); read as ASM-35, from the same contact log, at the same review; confirm-by the Product Lead at release |
| ASM-37 | tiffin-orders returns exactly "accepted" for an accepted order, which the app maps to its line | none | REQ-09 | The customer sees a blank line on accept (the app shows blank for a status it does not know): a fix in the app, a second repo, which returns to the Product Lead | tech-lead, grounding | carried to grounding |
| ASM-38 | The silence switch has no payment gate and no customer text mentions money until a payment owner is named and the Legal Adviser writes the wording; a customer may be cancelled while still charged | none | REQ-15, REQ-18 | The Product Lead is the named contact for reports of a customer charged for a cancelled order until a payment owner exists; a real report turns the switch off and returns the question to the owner | product-lead, prd-gate | overridden by the owner (readiness Q23 B): the go checklist in REQ-18 records the contact |
| ASM-39 | The durable storage for deadlines, a scheduler and an atomic claim of a due order fit one wave inside tiffin-orders | assumed | REQ-01, REQ-03, REQ-06 | It returns to the Product Lead as a scope change: a second wave or a second repo | tech-lead, grounding | carried to grounding for the Tech Lead |
| ASM-40 | How many instances of tiffin-orders run is not known | none | REQ-03, REQ-06 | Grounding names it; the atomic claim of a due order is needed whatever the count | tech-lead, grounding | carried to grounding for the Tech Lead |
| ASM-41 | Same fact as ASM-39, as the outline recorded it again: the new work fits one wave | assumed | REQ-01, REQ-03 | As ASM-39 | tech-lead, grounding | carried to grounding, as ASM-39 |
| ASM-42 | Same fact as ASM-39, as the outline recorded it again: the durable storage, scheduler and atomic claim fit one wave | assumed | REQ-01, REQ-03 | As ASM-39 | tech-lead, grounding | carried to grounding, as ASM-39 |
| ASM-43 | About 30% of orders are unanswered after 10 minutes (the owner's declared figure from the support lead, 1 to 10 Dec 2026; data file not in a repo) | assumed | REQ-03 | The shape adds less than believed: the success and kill lines are re-set against the measured baseline | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-44 | About 20% of dinner-time orders are unanswered (the owner's declared figure from the support lead, 1 to 10 Dec 2026; data file not in a repo) | assumed | REQ-03 | As ASM-43 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-45 | Same fact as ASM-44, as the outline recorded it again: about 20% of dinner-time orders unanswered today | assumed | REQ-03 | As ASM-44 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-46 | The abandonment rate on silence-cancelled orders (customers who do not order again) is a second reading with no threshold | none | REQ-09 | It stays a reading; the contact signal of ASM-35 is the one that can fail | product-lead, release | overridden (owner's Q25 A, PDC-37): the default stands |
| ASM-47 | The Legal Adviser's wording on money (a refund or money-safety promise) does not exist yet | none | REQ-15 | No customer text mentions money until it does (REQ-15) | legal-adviser, release | overridden (owner's Q25 A, PDC-37): the default stands |
| ASM-48 | Same fact as ASM-19, as the outline recorded it again: the baseline at 5 minutes and support contact volume are not measured | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-49 | Same fact as ASM-19, as the outline recorded it again: a measured dinner-time baseline of unanswered orders at 5 minutes | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-50 | Same fact as ASM-19, as the outline recorded it again: a measured dinner-time baseline | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-51 | Same fact as ASM-19, as the outline recorded it again: a measured baseline of unanswered orders and contact volume | none | — | As ASM-19 | support-lead, release | overridden (the owner, readiness Q24: figures stay declared placeholders, re-set after release) |
| ASM-52 | Same fact as ASM-35, as the outline recorded it again: customers do not need 'didn't respond' told apart from 'cancelled' | assumed | — | As ASM-35 | product-lead, release | accepted-risk (as ASM-35); still true (owner review Q37, Q38, Q39 A): the bet is that a bare 'cancelled' is enough |
| ASM-53 | Same fact as ASM-35, as the outline recorded it again: customers do not need 'didn't respond' apart from 'cancelled' | assumed | — | As ASM-35 | product-lead, release | accepted-risk (as ASM-35); still true (owner review Q37, Q38, Q39 A): the bet is that a bare 'cancelled' is enough |
| ASM-54 | Same fact as ASM-36, as the outline recorded it again: a bare 'cancelled' is tolerable at dinner time | assumed | — | As ASM-36 | product-lead, release | accepted-risk (as ASM-36) |
| ASM-55 | Same fact as ASM-30, as the outline recorded it again: where the customer's money is handled and who owns it | none | — | As ASM-30 | payment-owner, release | overridden (as ASM-30) |
| ASM-56 | Same fact as ASM-30, as the outline recorded it again: who owns the customer's money | none | — | As ASM-30 | payment-owner, release | overridden (as ASM-30) |
| ASM-57 | Same fact as ASM-17, as the outline recorded it again: Support contact log has a reason tag for this | none | — | As ASM-17 | support-lead, prd-gate | overridden (owner's Q25 A, PDC-37): the default stands |
| ASM-58 | Same fact as ASM-17, as the outline recorded it again: the support contact log has a reason tag for this | none | — | As ASM-17 | support-lead, prd-gate | overridden (owner's Q25 A, PDC-37): the default stands |
Closes made in readiness round 1 were answered by the Product Lead on the owner's behalf and go to the owner in the decision packet before the gate: ASM-04 to ASM-10, ASM-15, ASM-16, ASM-28 closed; ASM-07, ASM-13, ASM-14, ASM-29 carried; ASM-01 to ASM-03 and ASM-17 to ASM-24 wait for the support lead's baseline; ASM-11, ASM-12 and ASM-25 to ASM-27 wait for the Legal Adviser; ASM-30 for the payment owner; ASM-31 for the support lead. ASM-32 was refuted (PDC-21). Round 4 closes were also answered acting and go to the owner in the packet: ASM-05 and ASM-06 confirmed (PDC-29), ASM-33 and ASM-34 confirmed, ASM-35 accepted-risk (PDC-27). ASM-08 to ASM-10 and ASM-28 speak of an auto-rejected status that this shape does not have; they stay refuted and nothing here relies on them. The same-fact pairs close together.

## decisions

| PDC | Kind | Question | Options | Chosen | Why and source |
|---|---|---|---|---|---|
| PDC-01 | problem-evidence | How often does an order go unanswered and what does each cost? (outline) | A record as assumed with a named baseline item; B PM gives numbers; C park | A, with the baseline (share of dinner-time orders unanswered in N minutes, support calls per night, minutes per call) brought by the support lead before the PRD gate; 'quickly' stays a word until N is set | Honest: no figures exist and the paper must not invent them (Product Lead, MAN-2463) |
| PDC-02 | problem-evidence | What makes this the time and what happens if nothing ships? (outline Q2) | A the PM names the support lead's 1 to 10 Dec 2026 count as the trigger, no ship-by date; B no trigger; C queue behind other work | Replaced by PDC-50 (the owner chose B). Provisional A: the trigger is the support lead's 1 to 10 Dec 2026 count (about 20% unanswered, about 30% after 10 minutes); no ship-by date; harm high for customers, medium for support | Uses only the figures the owner declared and invents no date; named by the PM after the owner chose that the PM names a trigger (packet Q24 B); answered by the Product Lead acting; goes to the owner in the packet |
| PDC-03 | budget | How many repos and waves? (outline) | A 3 repos, 1 wave, phased; B 5 repos, 2 waves; C 1 repo, 1 wave | A: tiffin-orders, tiffin-common, tiffin-customer-app; 1 wave | The smallest budget that gives the customer an answer, which is the intent (MAN-2465) Replaced in candidate 2 by PDC-24. |
| PDC-04 | scope-change | Which items ship first? (outline) | SCP-01 and SCP-02 now; reminders and console queue later | SCP-01 and SCP-02 in; restaurant reminders and console queue later; the brief's out-of-scope list is out | The first phase ships alone and gives every order an answer; support's console load is not relieved by it (MAN-2465) |
| PDC-05 | shape | Which shape? (outline) | A auto-timeout; B console-first; C no-build | A, auto-timeout | B still needs a person per order at dinner time; C costs money every night and leaves the customer waiting; the deadline is a setting so the shape rolls back without a rebuild (MAN-2466) Replaced in candidate 2 by PDC-23. |
| PDC-06 | domain-state | What outcome does silence give and who can change it? (outline) | A silence is no, support may reopen; B silence is yes; C hand to support | A: auto-rejected; the customer is told 'restaurant didn't respond'; a late answer changes nothing; deadline and outcome are settings. The "support can reopen" part is Later (PDC-16) | A clear no never makes a promise the restaurant did not make (MAN-2467) Replaced in candidate 2 by PDC-25. |
| PDC-07 | exposure | Which exposures are accepted? (outline) | A E1 and D1, E2 and E3 as assumptions; B E1 and D1 only; C all with tablet and console changes | A, item by item: E1 customer sees waiting, then yes or 'restaurant didn't respond' (Legal checks wording). E2 (restaurant staff) and E3 (support) are dropped: the tablet and console do not show the status (ASM-08 refuted, PDC-16) | Covers the customer and the measurement without widening scope (MAN-2468) Replaced in candidate 2 by PDC-26. |
| PDC-08 | data-flow | Is D1 accepted as kept data? (outline) | accepted with a check for personal data | D1 (outcome, reason and time on the order) accepted; the PM checks it holds no personal data beyond the order, else asks the Legal Adviser (ASM-27) | Needed to count the success measure and the guardrails (MAN-2468) |
| PDC-09 | domain-state | Are the states and lifecycle accepted? (outline) | A as written; B drop support reopen; C dependency-lost out | A, with B applied later by PDC-16: awaiting-answer, accepted, cancelled (today's end status; the outline's "rejected"), auto-rejected; create in, change in, retire n/a, dependency-lost in (an offline tablet is silence) | One meaning and one mover per state (MAN-2469) Replaced in candidate 2 by PDC-25. |
| PDC-10 | success | What deadline, success number and guardrail? (outline Q8) | A proposed numbers; B same measures, support lead sets targets; C PM's own | A: deadline 5 minutes, a setting, assumed; success on customer contacts per 100 dinner-time orders against the baseline within 4 weeks of the switch being on (PDC-13); the support lead sets the target at the PRD gate (50% proposed, untested); guardrails: acceptance share no more than 5 points below baseline, and no more than 10% of silence-cancelled orders answered within 10 minutes after the deadline (weak, placeholders); the kill line is PDC-32 | No baseline exists, so thresholds chosen now may be too easy or impossible; the figures are declared placeholders re-set after release (the owner, readiness Q32 A, PDC-53) (Product Lead acting; goes to the owner in the packet) |
| PDC-11 | scope | Which lifecycle stages are in scope? (outline) | as PDC-09 | create in, change in, retire n/a, dependency-lost in | Follows PDC-09; the order's life after cooking starts is out of scope in the brief (MAN-2469) |
| PDC-12 | assumption | Does rejecting an order already refund or release the customer's payment? (readiness: ASM-15) | A confirmed; B refuted; C open | B, refuted: the cancel path makes no payment call and the order has no payment field; restaurant rejection, customer cancel and support cancel all end as cancelled | Read from the code by the Tech Lead (MAN-2473); answered for the owner by the Product Lead (acting, MAN-2474) |
| PDC-13 | scope-change | What does the PRD say about the customer's money now that rejection does not refund? (readiness) | A cut, state it plainly; B later, ship dark; C bring in a payment release | B, later, ship dark: no payment action added, no sentence about money in any customer message, the silence outcome stays off in production until the payment owner confirms; the success number does not count until the switch is on; Release & Ops Lead turns it on on the Product Lead's go (REQ-18). **Replaced by PDC-30** (the owner dropped the payment owner's confirmation) | Keeps the brief's scope and budget and never tells a charged customer no through this change; waiting costs a switch, not a build. Answered by the Product Lead acting for the owner (MAN-2474); goes to the owner in the decision packet |
| PDC-14 | assumption | Is silence at dinner time real? (readiness: ASM-01) | A confirmed; B refuted; C open | C, open: the support lead brings the baseline before the PRD gate | No figures exist and none are invented (Product Lead acting, MAN-2475) Baseline wait superseded by PDC-36 (readiness Q24). |
| PDC-15 | assumption | Are 3 repos enough? (readiness: ASM-05) | A confirmed; B refuted; C open | A, confirmed with a condition: enough for the status, the timer and the customer view; the customer app needs the new key; support reopen is not possible without a fourth repo | Tech Lead read the code (MAN-2476); answered acting for the owner Replaced in candidate 2 by PDC-29. |
| PDC-16 | scope-change | Can support see and reopen a silence-cancelled order in this phase? (readiness: the console reopen question) | A later; B cut; C bring in a fourth repo | A, later: the reopen capability and its requirements move to Later with the trigger in `non-goals`; its journey, E2 and E3 are dropped; REQ-04 stays; the brief's console step-in is deferred; "restaurants answer late often enough to need a reopen" is open (ASM-31) | Keeps 3 repos and 1 wave (Product Lead acting, MAN-2477); goes to the owner in the decision packet |
| PDC-17 | assumption | How are the other open assumptions closed? (readiness) | A accept the recommended closes; B code-fact closes only; C one by one | A: ASM-04, ASM-06 confirmed; ASM-08, 09, 10, 16, 28 refuted; ASM-07, 13, 14, 29 carried to grounding (Tech Lead); ASM-02, 03, 17 to 24 open for the support lead; ASM-11, 12, 25, 26, 27 open for the Legal Adviser | Each close follows what the Tech Lead found or names who brings the answer (Product Lead acting, MAN-2478) |
| PDC-18 | success | Which guardrail tells us the shape is not cancelling orders restaurants would have made, given that a silence-cancelled order disappears from the tablet? (readiness) | A drop the late-answer guardrail; B show silence-cancelled orders on the tablet for 10 minutes; C keep it and say it is weak | A: acceptance share (5 points) and the 20% kill threshold stay; REQ-04 records a late answer as data, not a measure; the support-reopen trigger is support contacts about silence-cancelled orders (ASM-17, ASM-31) and has no signal if the tag cannot exist; B is the later-phase fix | A measure the design makes true by itself protects no one (Product Lead acting, MAN-2482); goes to the owner in the decision packet |
| PDC-19 | domain-state | What happens to orders that carry a deadline when the switch or the setting changes? (readiness) | A off means off; B deadlines already set stand; C recompute | A: with the outcome off no order is silence-cancelled, including one already carrying a deadline; a changed deadline value applies only to orders that get a deadline after the change and never overrides the off switch | The off switch is the rollback and must stop silence cancels at once (Product Lead acting, MAN-2483); goes to the owner in the decision packet |
| PDC-20 | assumption | How are ASM-30, ASM-31 and ASM-32 closed? (readiness) | A carried; B check ASM-32 now; C one by one | B: ASM-30 open (payment owner unnamed; later overridden by PDC-30); ASM-31 open (support lead); ASM-32 checked now (PDC-21) | Each unknown has an owner and nothing is invented (Product Lead acting, MAN-2484) |
| PDC-21 | assumption | Can a customer cancel while waiting? (readiness: ASM-32) | A confirmed; B refuted; C open | B, refuted: the customer app has no cancel; the customer-cancel requirement, journey and negative paths are dropped; a Cancel button is Later (new scope) | Read from the code by the Tech Lead (MAN-2485, tiffin-customer-app/app/orders/[id]/page.tsx:6-23) |
| PDC-22 | user-visible | What does a cancelled order show? (readiness) | A one message for the cancelled state; B keep today's text; C new message | A: a cancelled order shows MSG-03 whoever ended it; after PDC-21 this applies to a restaurant or support cancel only; the app's words change from today's two lines to MSG-01 and MSG-03, checked by the Legal Adviser (ASM-25) | One state, one wording (Product Lead acting, MAN-2481); goes to the owner in the decision packet Replaced in candidate 2 by PDC-27. |

| PDC-23 | shape | Which shape does the phase take when silence happens? (readiness) | A cancel on silence; B auto-timeout (candidate 1); C console-first | A: tiffin-orders alone cancels an order whose 5-minute deadline passes with no answer, using today's cancelled status and keeping the reason, time and any late answer on the order; no new status value, no customer app change | Removes the new shared status value, the app change and new words; costs the customer being told why (ASM-35). Reversible: candidate 1's app change can be added later. Answered by the Product Lead acting for the owner (MAN-2494 to MAN-2495); goes to the owner in the decision packet |
| PDC-24 | budget | How many repos and waves does this phase get? (readiness) | A 1 repo, 1 wave; B 1 repo, 2 waves; C 3 repos, 1 wave | A: tiffin-orders, 1 wave. The durable storage, scheduler and atomic claim sit inside tiffin-orders; if they do not fit one wave it returns to the Product Lead as a scope change, not a quiet stretch of the budget; grounding names that cost and finds how many instances run (constraints) | Nothing shows one wave is too small, the outcome stays dark until the payment owner answers, and a miss comes back as a scope change. Answered acting; goes to the owner in the packet |
| PDC-25 | domain-state | Do you accept three states (awaiting-answer, accepted, cancelled), with silence kept as data? (readiness) | A accept as written; B accept some; C reject | A, accepted as written together with PDC-26 and PDC-28: a silence cancel is the cancelled status with reason (no response), time and late answer as data on the order (D1); a late answer changes nothing; deadline and outcome are settings; support reopen stays Later (PDC-16) | One status the whole system already knows; cost: a downstream reader tells silence from a restaurant's no only by the reason on the order (ASM-34, confirmed). Answered acting; goes to the owner in the packet |
| PDC-26 | exposure | What does the customer see, and is it accepted? (readiness) | A as written; B some; C reject | A: E1, the customer sees waiting, then yes or cancelled, in today's words and is told nothing new; nothing new is shown to restaurant staff or support | No new words to check; the customer learns less (ASM-35, ASM-36). Answered acting, with PDC-25; goes to the owner in the packet |
| PDC-27 | user-visible | What do the waiting, accepted and cancelled lines say, and what can the customer do next? (readiness) | A today's lines, no next step; B new words (candidate 1); C today's lines now, wait-time and next-step words a named Later item with a signal | C: MSG-01 to MSG-03 are today's three lines, unchanged; wait-time and next-step words are a named Later item, revisited on the signal in ASM-35. **Accepted exception to the next-step bar:** the cancelled and waiting lines name no next step and no wait time; the exception is this decision | Keeps 1 repo and names the gap with when to reverse it; the cancelled line must neither promise nor imply a refund (ASM-25). Answered acting; goes to the owner in the packet |
| PDC-28 | scope-change | Which customer-facing items does this shape leave for Later? (readiness) | A later; B cut; C bring in | A, later, with their triggers: how long to wait, "the restaurant didn't respond" with a next step, the refresh-failure words, and support seeing and reopening a silence-cancelled order from the console; the brief's "support stepping in from the console" is deferred, not met | Keeps 1 repo; the brief's "what the customer is told while waiting and once there is an answer" is met only as today; the support-reopen trigger has no signal if the contact log has no reason tag (ASM-17). Answered acting, with PDC-25; goes to the owner in the packet |
| PDC-29 | assumption | Is one repo enough? (readiness: ASM-05) | A confirmed; B refuted; C carried | A, confirmed with conditions: tiffin-orders alone can start the deadline when the order is placed, cancel at it through the path a restaurant's no takes, and keep reason, time and late answer on the order; no other repo changes. The deadline cancels only an awaiting-answer order; the late answer is recorded where an answer to a non-waiting order is refused today; REQ-07 says what "without a rebuild" means | Read in the code by the Tech Lead (MAN-2493); the cost inside the repo is in constraints. Answered acting; goes to the owner in the packet |
| PDC-30 | scope-change | Who is the payment owner that confirms how a charged customer gets their money back, and if nobody can be named, do we drop the dependency on one? (outline Q5) | A keep the switch dark until a payment owner is named; B name the payment owner now; C drop the dependency and ship with no payment gate | C, the owner's answer: no payment gate on the switch; the payment owner is not a dependency. No customer text promises money safety or a 7-day refund until a payment owner is named and the Legal Adviser writes the wording. The Product Lead recommended A; the owner chose C | The owner decided. What C leaves out: a customer may be cancelled while still charged and nobody is accountable; this touches a customer's money, so the Product Lead confirms acceptance before the PRD signs (ASM-38). Replaces PDC-13 (the payment owner's confirmation) Product Lead confirmation superseded by PDC-34 (readiness Q23 B). |
| PDC-31 | scope-change | Where does the customer app offer cancel on a waiting order today? (outline Q6) | A none exists, drop ASM-32 and the customer-cancel requirement; B it exists; C build a Cancel button | A, the owner's answer: no customer cancel exists; ASM-32, the customer-cancel requirement and its journey step are dropped | Read from the code by the Tech Lead (MAN-2485: tiffin-customer-app/app/orders/[id]/page.tsx:6-23); the paper matches the code. Carried from readiness Q11 (PDC-21) |
| PDC-32 | success | How do we state the kill threshold so it can fail against today's baseline? (outline Q7) | A change from baseline: more than 10 points above the measured dinner-time baseline for 2 weeks; B more than 40% for 2 weeks; C keep the 20% and 30% lines | A, the owner's answer: kill if silence-cancels rise more than 10 points above the measured dinner-time baseline for 2 weeks (placeholder, proposed, untested); the 20% and 30%-after-10-minutes lines are dropped | Measuring change from the baseline can fail either way and does not depend on the 20% guess; it needs the baseline first (ASM-19) |
| PDC-33 | assumption | Is 'a bare cancelled is tolerable and customers do not need didn't respond' an accepted bet? (outline Q9) | A accept with a signal that can fail; B refuse and build the words now; C accept without a signal | A: accepted-risk (ASM-35, ASM-36), confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested) | The only honest close for a bet that real use settles. Carried from the owner's readiness answer (PDC-27); answered by the Product Lead acting for the owner |
| PDC-34 | assumption | Accept that the silence switch has no payment gate? (readiness Q23, ASM-38) | A accept, no named contact; B accept and name the Product Lead as the contact; C keep the switch off | B, the owner's answer: ASM-38 closes overridden; the Product Lead is the named contact for 'charged for a cancelled order' reports until a payment owner exists; the go checklist in REQ-18 records it; a real report turns the switch off and returns the question to the owner |
| PDC-35 | assumption | Escalation at the cap (readiness Q22): extend once? | A accept, B extend once, C upstream, D stop | B, the owner's answer: one extra round, used to fix R15, fold the owner's packet answers and Q23 to Q25 |
| PDC-36 | assumption | How are the baseline and the declared figures closed? (readiness Q24, ASM-19, ASM-43 to ASM-45, ASM-48 to ASM-51) | A open until the support lead brings the baseline; B confirmed from a data file; C refuted | The owner's own answer: the owner does not wait for the baseline; the figures and thresholds stay declared placeholders and are re-set after release (the assumptions close overridden) |
| PDC-37 | assumption | Four low-stakes assumptions at their defaults? (readiness Q25, ASM-46, ASM-47, ASM-57, ASM-58) | A accept at defaults; B one by one | A, the owner's answer: they stay open at their defaults |
| PDC-38 | budget | How many repos and waves? (packet Q5, the owner's changed answer) | A 1 repo, 1 wave; B 1 repo, 2 waves; C 3 repos, 1 wave | C, replaced by PDC-24: the outline (f3498bd) carries the budget the owner settled (1 repo, 1 wave) |
| PDC-39 | assumption | Is silence at dinner time real? (packet Q9, ASM-01) | A confirmed from the support lead's figures | A, replaced by PDC-14: the outline keeps ASM-01 as declared figures, not a data file |
| PDC-40 | assumption | The other open assumptions (packet Q11) | go through one by one | Replaced by PDC-17: carried by the outline |
| PDC-41 | user-visible | The customer's own cancel (packet Q12) | C a new message | Replaced by PDC-27: the customer app offers no cancel (ASM-32 refuted), so no message is added |
| PDC-42 | success | A guardrail restaurants cannot move (packet Q13) | C keep the guardrail as written and say it is weak | Replaced by PDC-18: the guardrail is carried as written, with its weakness stated |
| PDC-43 | domain-state | Orders already carrying a deadline when the switch changes (packet Q14) | C recompute | Replaced by PDC-19: off means off (REQ-07) |
| PDC-44 | assumption | Three new assumptions (packet Q15) | C one by one | Replaced by PDC-20: carried by the outline |
| PDC-45 | assumption | Can a customer cancel while waiting? (packet Q16, ASM-32) | A confirmed | Replaced by PDC-21: the outline records ASM-32 refuted by the Tech Lead's reading of the app |
| PDC-46 | user-visible | What do the waiting, accepted and cancelled lines say? (packet Q20) | B new words in the app | Replaced by PDC-27: the app's three existing lines, no new words (the outline answer) |
| PDC-47 | problem-evidence | What makes this the time? (packet Q24) | B the PM names a trigger | Replaced by PDC-02: the trigger is the support lead's 1 to 10 Dec 2026 count |
| PDC-48 | domain-state | Do you accept these states and stages? (packet Q27) | B drop support reopen | Replaced by PDC-25: support reopen is Later |
| PDC-49 | success | What deadline, success number, guardrail and kill threshold? (packet Q28) | A the proposed numbers as given | Replaced by PDC-10: the numbers are carried as declared placeholders (PDC-36) |
| PDC-50 | problem-evidence | What makes this the time? (readiness packet Q29, from outline Q2) | A the support lead's 1 to 10 Dec 2026 count is the trigger; B no trigger, go on because dinner-time support load is already beyond capacity; C no trigger, harm low, queue behind other work | B: no trigger; go on because dinner-time support load is already beyond capacity; no ship-by date | The owner's answer (answered-by: owner), differing from the provisional A; replaces PDC-02. The 1 to 10 Dec 2026 count is no longer a trigger |
| PDC-51 | assumption | How often does an order go unanswered, what does each cost, and how much do we trust the numbers? (readiness packet Q30, from outline Q1) | A overridden: assumed from the support lead's account and the owner's declared figures, baseline re-set after release; B confirmed; C open | A, overridden: the problem stays assumed; the owner's words: "We just monitor and log and do nothing here. We will derive the baseline" | The owner's answer (answered-by: owner); same as the provisional answer, extended by the declared figures; ASM-01 stays assumed |
| PDC-52 | domain-state | What does the order become when the deadline passes with no answer, which states and exposures follow, and what is Later? (readiness packet Q31, from outline Q4) | A three states (awaiting-answer, accepted, cancelled), E1, E2, D1 and the four Later items as written; B a distinct auto-rejected state and new words; C support reopen now | A: as written. The PM's check that D1 holds no personal data beyond the order is still owed, else the Legal Adviser is asked | The owner's answer (answered-by: owner); same as the provisional answer; one repo |
| PDC-53 | success | What success number and guardrail do we write? (readiness packet Q32, from outline Q8) | A the measures as written, 50%, 5 points and 10% as declared placeholders re-set after release; B numbers fixed now; C the PM's own | A: the measures as written; 50%, 5 points and 10% are declared placeholders re-set from the baseline after release | The owner's answer (answered-by: owner); the line that the PM does not sign on placeholders alone is removed. The second guardrail (late answers) is weak by design |
| PDC-54 | assumption | Is 'a bare cancelled is tolerable and customers do not need didn't respond' an accepted bet? (readiness packet Q33, from outline Q9) | A accepted-risk with a signal that can fail; B refuted; C overridden, no signal | A: accepted-risk; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (placeholder), read by the support lead and reviewed by the Product Lead | The owner's answer (answered-by: owner); same as the provisional answer; ASM-35 |
| PDC-55 | promote | Which candidate is promoted? (readiness Q21) | candidate 1 (auto-timeout); candidate 2 (cancel on silence) | Candidate 2: the owner chose it in person, taking the recommendation, and gave no reason of their own beyond it. Also recorded: D1 checked by the PM (ASM-27); ASM-46, ASM-47, ASM-57, ASM-58 closed at their defaults (PDC-37) | Handover yes, 0 material FAILs in readiness round 12; candidate 1 is stale |
| PDC-56 | assumption | Does the customer app's existing accepted line tell the customer the restaurant will make it? (readiness Q13, ASM-33) | A confirmed; B refuted | A: ASM-33 is confirmed: the order page already shows "The restaurant is making your food." for an accepted order, so MSG-02 uses those words with no app change | Keeps 1 repo; no new words. The owner's answer |
| PDC-57 | assumption | Do other readers of order events tolerate a cancel that no restaurant staff made? (readiness Q14, ASM-34) | A confirmed; B refuted | A: ASM-34 is confirmed: tiffin-couriers and tiffin-restaurants tolerate a cancel of a placed order that no restaurant staff made | Keeps 1 repo; no reader changes. The owner's answer |
| PDC-58 | assumption | Is 'customers need told apart didn't respond' an accepted bet? (readiness Q19, ASM-35) | A accepted-risk; B refuted; C overridden | A: ASM-35 is accepted-risk: shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (placeholder) | A bet real use settles, with a signal that can fail. The owner's answer |

Size note: 12 requirements over 5 capabilities, 2.4 per capability, within the schema's bound.

**Challenge** (carried from the outline):

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked (PDC-05) | one job, one actor; shape chosen on the job |
| C2 | asked (PDC-50) | no trigger; go on because dinner-time support load is already beyond capacity; no ship-by date |
| C3 | asked (PDC-05) | auto-timeout, console-first, full, no-build |
| C4 | asked (PDC-07) | E1, E2 and D1 accepted; money: no gate, no money words (PDC-30) |
| C5 | asked (PDC-31) | no live PRD; a customer cancel does not exist in the app |
| C6 | asked (PDC-32) | kill: silence-cancels more than 10 points above the measured dinner-time baseline for 2 weeks (placeholder, proposed, untested) |
| C7 | asked (PDC-10) | contacts per 100 orders; guardrails |
| C8 | asked (PDC-09) | states and movers; silence outcome |
| C9 | asked (PDC-09) | stages in, in, n/a, in |
| C10 | asked (PDC-24) | 1 repo, 1 wave |
| C11 | asked (PDC-01) | assumed, baseline due |
| C12 | asked (PDC-04) | phased; wait-time and next-step words Later |

## seams

- Customer → tiffin-customer-app (existing, not changed): sees waiting, then accepted or cancelled, in today's words; no cancel.
- Orders service → tiffin-orders: owns the deadline, the cancel at it and D1.
- Shared status type → tiffin-common (existing, not changed): no new value.
- Restaurant staff → tiffin-restaurants (existing tablet, not changed): accept or reject; the tablet drops an order that is no longer waiting.
- Support staff → tiffin-console (existing, not changed): lists waiting orders only; does not see a silence-cancelled order. The workaround is the phone.
- Payment owner → none named; not a dependency of this phase (PDC-30, ASM-30, ASM-38).

## open-questions

None. The first draft's question on the console reopen is closed by PDC-16: it is Later. What this shape newly raised is decided in PDC-23 to PDC-29, answered on the owner's behalf (acting) and going to the owner in the decision packet.

## states

| STA | State | Meaning | Moved by | Settled by |
|---|---|---|---|---|
| STA-01 | awaiting-answer | The restaurant has not said yes or no and, with the silence outcome on, the deadline has not passed (today's placed status). | restaurant staff (accept or reject), the deadline passing | PDC-25 |
| STA-02 | accepted | The restaurant said yes. | restaurant staff (as today) | the brief ("accepts or rejects it") |
| STA-03 | cancelled | The order ended without being made: the restaurant said no, support cancelled, or the deadline passed with no answer (the reason is kept on the order, D1). Final in this phase for a silence cancel; a late restaurant answer changes nothing. | restaurant staff, support (as today), the orders service at the deadline | PDC-25 |

This shape has three states; silence ends as cancelled. Reopen by support is Later (PDC-16): no state or mover for it here.

**Lifecycle of the order (before cooking starts).** create: in (every order is created awaiting-answer; with the outcome on it carries a deadline; PDC-11). change: in (answer, deadline, support cancel; PDC-11). retire: n/a, the order's life after cooking starts is out of scope in the brief. dependency-lost: in (an offline tablet is treated as silence, REQ-05; PDC-11).

## messages

| MSG | REQ | Words or wording rule |
|---|---|---|
| MSG-01 | REQ-08 | The app's existing waiting line, unchanged: "We've sent your order to the restaurant." (Tech Lead, MAN-2485). Says what has happened; promises no time. What to do next: nothing, and the app does not say so; telling the customer how long to wait is Later. An accepted exception to the next-step bar, recorded in PDC-27. |
| MSG-02 | REQ-09 | The app's existing accepted line, unchanged: "The restaurant is making your food." (tiffin-customer-app/app/orders/[id]/page.tsx:7; ASM-33 confirmed). Says the restaurant will make it; nothing more to do. For grounding: that tiffin-orders returns exactly "accepted" for an accepted order is unchecked, and the app shows a blank for a status it does not know (ASM-37). |
| MSG-03 | REQ-09 | The app's existing cancelled line, unchanged: "Your order was cancelled." (Tech Lead, MAN-2485). Shown whoever or whatever cancelled the order, including a silence cancel; it does not say who or why, says nothing about money, and offers no next step (a next step and "the restaurant didn't respond" are Later). An accepted exception to the next-step bar, recorded in PDC-27. The Legal Adviser checks its use on a silence cancel, and it must neither promise nor imply a refund (ASM-25). |

The messages for "the restaurant didn't respond" and for a failed refresh are not part of this shape; their numbers are retired, not reused.

## manifest


```json
{
  "id": "INIT-TIF-007",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/prd/INIT-TIF-007/1.md",
    "docs/outline/INIT-TIF-007.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-TIF-007/report.md",
    "docs/readiness/INIT-TIF-007/questions.md",
    "docs/readiness/INIT-TIF-007/decisions.md"
  ],
  "sources": [
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-007.md",
      "commit": "f3498bd9d1218b836237ae6e4b3fd9764ea1c8c0",
      "status": "unsigned"
    },
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-007/1.md",
      "commit": "afa247cdb8a9f97556622e72b69b62316701b592",
      "status": "unsigned"
    },
    {
      "artifact": "readiness-report",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/readiness/INIT-TIF-007/report.md",
      "commit": "43f2e39aec0d0334c8b2f5097d7dfb30e964f9f2",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "outline",
      "what": "the outline is not signed on the integration branch yet",
      "effect": "if the outline changes, this PRD changes with it"
    },
    {
      "source": "assumption",
      "ref": "ASM-07",
      "what": "ASM-07 is carried to grounding for the Tech Lead",
      "effect": "The shape is re-priced; a larger count returns to the Product Lead"
    },
    {
      "source": "assumption",
      "ref": "ASM-13",
      "what": "ASM-13 is carried to grounding for the Tech Lead",
      "effect": "An offline tablet is treated as silence and the order is cancelled at the deadline (REQ-05 unchanged); if it cannot be told from a slow answer, the baseline of silent orders is read with that in mind"
    },
    {
      "source": "assumption",
      "ref": "ASM-14",
      "what": "ASM-14 is carried to grounding for the Tech Lead",
      "effect": "as ASM-13"
    },
    {
      "source": "assumption",
      "ref": "ASM-29",
      "what": "ASM-29 is carried to grounding for the Tech Lead",
      "effect": "None for this shape: it adds no new status value and no contract; it rests on ASM-34, which is confirmed"
    },
    {
      "source": "assumption",
      "ref": "ASM-37",
      "what": "ASM-37 is carried to grounding for the Tech Lead",
      "effect": "The customer sees a blank line on accept: a fix in the app, a second repo, which returns to the Product Lead"
    },
    {
      "source": "assumption",
      "ref": "ASM-35",
      "what": "ASM-35 is accepted as a risk: customers may need to be told the restaurant didn't respond",
      "effect": "Shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch; then the Later customer-words item is brought in",
      "accepted_by": "product-lead, acting for the owner (readiness)"
    },
    {
      "source": "assumption",
      "ref": "ASM-36",
      "what": "ASM-36 is accepted as a risk: a bare \"Your order was cancelled.\" may not be enough for a customer at dinner time",
      "effect": "Shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (read as ASM-35); then the Later customer-words item is brought in",
      "accepted_by": "owner (readiness Q20, A)"
    },
    {
      "source": "prd-candidate",
      "what": "candidate 1 is unsigned: it is a draft until the PRD gate",
      "effect": "this rival repeats what candidate 1 settled and changes only what it names in reopens; if candidate 1 changes, this one is re-read"
    },
    {
      "source": "readiness-report",
      "what": "the readiness report is unsigned",
      "effect": "its answers were given by the Product Lead on the owner's behalf (acting) and stand provisionally until the owner confirms them in the decision packet"
    },
    {
      "source": "assumption",
      "ref": "ASM-39",
      "what": "ASM-39 is carried to grounding for the Tech Lead",
      "effect": "It returns to the Product Lead as a scope change: a second wave or a second repo"
    },
    {
      "source": "assumption",
      "ref": "ASM-40",
      "what": "ASM-40 is carried to grounding for the Tech Lead",
      "effect": "Grounding names the count; the atomic claim of a due order is needed whatever it is"
    },
    {
      "source": "assumption",
      "ref": "ASM-41",
      "what": "ASM-41 is carried to grounding for the Tech Lead",
      "effect": "It returns to the Product Lead as a scope change: a second wave or a second repo"
    },
    {
      "source": "assumption",
      "ref": "ASM-42",
      "what": "ASM-42 is carried to grounding for the Tech Lead",
      "effect": "It returns to the Product Lead as a scope change: a second wave or a second repo"
    },
    {
      "source": "assumption",
      "ref": "ASM-52",
      "what": "ASM-52 is accepted as a risk, as ASM-35",
      "effect": "More than 30% of silence-cancelled orders are followed by a customer contact: bring the Later customer-words item in",
      "accepted_by": "owner (readiness Q20 A) and product-lead acting for the owner (readiness)"
    },
    {
      "source": "assumption",
      "ref": "ASM-53",
      "what": "ASM-53 is accepted as a risk, as ASM-35",
      "effect": "More than 30% of silence-cancelled orders are followed by a customer contact: bring the Later customer-words item in",
      "accepted_by": "owner (readiness Q20 A) and product-lead acting for the owner (readiness)"
    },
    {
      "source": "assumption",
      "ref": "ASM-54",
      "what": "ASM-54 is accepted as a risk, as ASM-36",
      "effect": "More than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch: bring the Later customer-words item in",
      "accepted_by": "owner (readiness Q20 A) and product-lead acting for the owner (readiness)"
    },
    {
      "source": "assumption",
      "ref": "ASM-01",
      "what": "ASM-01 is accepted as a risk: the baseline is unverified",
      "effect": "Shown false if fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log",
      "accepted_by": "product-lead, ruling MAN-2525, acting for the owner"
    },
    {
      "source": "assumption",
      "ref": "ASM-02",
      "what": "ASM-02 is accepted as a risk: the baseline is unverified",
      "effect": "Shown false if fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log",
      "accepted_by": "product-lead, ruling MAN-2525, acting for the owner"
    },
    {
      "source": "assumption",
      "ref": "ASM-03",
      "what": "ASM-03 is accepted as a risk: the baseline is unverified",
      "effect": "Shown false if fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log",
      "accepted_by": "product-lead, ruling MAN-2525, acting for the owner"
    },
    {
      "source": "assumption",
      "ref": "ASM-11",
      "what": "ASM-11 is accepted as a risk: Legal's view is not known; restricted wording stands",
      "effect": "Shown false if the Legal Adviser's answer sets a different deadline, or a customer reports a wrong promise about the wait",
      "accepted_by": "product-lead, ruling MAN-2525 (fallback closure: no promise is made until the Legal Adviser confirms)"
    },
    {
      "source": "assumption",
      "ref": "ASM-12",
      "what": "ASM-12 is accepted as a risk: Legal's view is not known; restricted wording stands",
      "effect": "Shown false if the Legal Adviser's answer sets a different deadline, or a customer reports a wrong promise about the wait",
      "accepted_by": "product-lead, ruling MAN-2525 (fallback closure: no promise is made until the Legal Adviser confirms)"
    },
    {
      "source": "assumption",
      "ref": "ASM-17",
      "what": "ASM-17 is accepted as a risk: the baseline is unverified",
      "effect": "Shown false if support has no reason tag and no manual tally can separate the contacts by the switch-on check (REQ-18)",
      "accepted_by": "product-lead, ruling MAN-2525, acting for the owner"
    },
    {
      "source": "assumption",
      "ref": "ASM-18",
      "what": "ASM-18 is accepted as a risk: the baseline is unverified",
      "effect": "Shown false if support has no reason tag and no manual tally can separate the contacts by the switch-on check (REQ-18)",
      "accepted_by": "product-lead, ruling MAN-2525, acting for the owner"
    },
    {
      "source": "assumption",
      "ref": "ASM-25",
      "what": "ASM-25 is accepted as a risk: Legal's view is not known; restricted wording stands",
      "effect": "Shown false if the Legal Adviser's answer changes the cancelled line, or a customer reports they were told of a refund or a time",
      "accepted_by": "product-lead, ruling MAN-2525 (fallback closure: no promise is made until the Legal Adviser confirms)"
    },
    {
      "source": "assumption",
      "ref": "ASM-26",
      "what": "ASM-26 is accepted as a risk: Legal's view is not known; restricted wording stands",
      "effect": "Shown false if the Legal Adviser's answer changes the cancelled line, or a customer reports they were told of a refund or a time",
      "accepted_by": "product-lead, ruling MAN-2525 (fallback closure: no promise is made until the Legal Adviser confirms)"
    },
    {
      "source": "assumption",
      "ref": "ASM-31",
      "what": "ASM-31 is accepted as a risk: the baseline is unverified",
      "effect": "Shown false if more than 30% of silence-cancelled orders are followed by a restaurant's late answer or a customer contact in the 4 weeks after the switch",
      "accepted_by": "product-lead, ruling MAN-2525, acting for the owner"
    }
  ],
  "outline_questions": [
    "Q1",
    "Q2",
    "Q3",
    "Q4",
    "Q5",
    "Q6",
    "Q7",
    "Q8",
    "Q9"
  ],
  "ids": {
    "caps": [
      {
        "id": "CAP-01",
        "journeys": [
          "JRN-01",
          "JRN-02",
          "JRN-05"
        ],
        "scope": [
          "SCP-01"
        ]
      },
      {
        "id": "CAP-02",
        "journeys": [
          "JRN-02",
          "JRN-03"
        ],
        "scope": [
          "SCP-01"
        ]
      },
      {
        "id": "CAP-03",
        "journeys": [
          "JRN-02"
        ],
        "scope": [
          "SCP-01"
        ]
      },
      {
        "id": "CAP-04",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ],
        "scope": [
          "SCP-02"
        ]
      },
      {
        "id": "CAP-06",
        "journeys": [
          "JRN-02",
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
          "JRN-01"
        ]
      },
      {
        "id": "REQ-03",
        "cap": "CAP-01",
        "evidence": "live",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-04",
        "cap": "CAP-02",
        "evidence": "live",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-05",
        "cap": "CAP-02",
        "evidence": "live",
        "journeys": [
          "JRN-02"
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
        "evidence": "inspection",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-08",
        "cap": "CAP-04",
        "evidence": "live",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-09",
        "cap": "CAP-04",
        "evidence": "live",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-15",
        "cap": "CAP-06",
        "evidence": "inspection",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-16",
        "cap": "CAP-01",
        "evidence": "live",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-18",
        "cap": "CAP-06",
        "evidence": "inspection",
        "journeys": [
          "JRN-05"
        ]
      }
    ],
    "journeys": [
      "JRN-01",
      "JRN-02",
      "JRN-03",
      "JRN-05"
    ],
    "contracts": [],
    "open_questions": [],
    "states": [
      {
        "id": "STA-01",
        "name": "awaiting-answer",
        "meaning": "The restaurant has not said yes or no and, with the silence outcome on, the deadline has not passed (today's placed status).",
        "mover": "restaurant staff (accept or reject), the deadline passing",
        "decision": "PDC-25"
      },
      {
        "id": "STA-02",
        "name": "accepted",
        "meaning": "The restaurant said yes.",
        "mover": "restaurant staff (as today)",
        "settled_by": "brief"
      },
      {
        "id": "STA-03",
        "name": "cancelled",
        "meaning": "The order ended without being made: the restaurant said no, support cancelled, or the deadline passed with no answer (the reason is kept on the order, D1). Final in this phase for a silence cancel; a late restaurant answer changes nothing.",
        "mover": "restaurant staff, support (as today), the orders service at the deadline",
        "decision": "PDC-25"
      }
    ],
    "messages": [
      {
        "id": "MSG-01",
        "req": "REQ-08",
        "text": "The app's existing waiting line, unchanged: \"We've sent your order to the restaurant.\" (Tech Lead, MAN-2485). Says what has happened; promises no time. What to do next: nothing, and the app does not say so; telling the customer how long to wait is Later. An accepted exception to the next-step bar, recorded in PDC-27."
      },
      {
        "id": "MSG-02",
        "req": "REQ-09",
        "text": "The app's existing accepted line, unchanged: \"The restaurant is making your food.\" (tiffin-customer-app/app/orders/[id]/page.tsx:7; ASM-33 confirmed). Says the restaurant will make it; nothing more to do. That tiffin-orders returns exactly \"accepted\" is unchecked (ASM-37)."
      },
      {
        "id": "MSG-03",
        "req": "REQ-09",
        "text": "The app's existing cancelled line, unchanged: \"Your order was cancelled.\" (Tech Lead, MAN-2485). Shown whoever or whatever cancelled the order, including a silence cancel; it does not say who or why, says nothing about money, and offers no next step (a next step and \"the restaurant didn't respond\" are Later; ). An accepted exception to the next-step bar, recorded in PDC-27. The Legal Adviser checks its use on a silence cancel, and it must neither promise nor imply a refund (ASM-25)."
      }
    ]
  },
  "problem": {
    "frequency": "about 20% of dinner-time orders unanswered today and about 30% after 10 minutes, 1 to 10 Dec 2026 (owner's declared figures from the support lead; data file not in a repo)",
    "cost": "customer waits without knowing and phones support; support phones the restaurant and cannot keep up at dinner time",
    "source": "support lead's brief and the owner's declared figure; no data file on record",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant"
  },
  "budget": {
    "repos": 1,
    "waves": 1,
    "decision": "PDC-24"
  },
  "scope": {
    "phase": 1,
    "repos": [
      "tiffin-orders"
    ],
    "in": [
      {
        "id": "SCP-01",
        "what": "every new order gets a 5-minute response deadline and, if nobody answers, is cancelled with the silence reason, time and any late answer kept on the order, behind a switch"
      },
      {
        "id": "SCP-02",
        "what": "the customer sees today's three lines: waiting, accepted, cancelled; no app change"
      }
    ],
    "wont": [
      {
        "what": "payments and refunds, including any customer text promising money safety or a 7-day refund",
        "why": "out of scope in the brief; no payment gate on the switch (Q5); no money words until a payment owner is named and Legal writes them"
      },
      {
        "what": "a customer cancel",
        "why": "none exists in the app; new work in another repo (Q6)"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "out of scope in the brief"
      },
      {
        "what": "menus and prices",
        "why": "out of scope in the brief"
      },
      {
        "what": "ratings",
        "why": "out of scope in the brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "out of scope in the brief"
      }
    ],
    "later": [
      {
        "what": "wait-time and next-step words for the customer (ASM-35, ASM-36)",
        "why": "needs the customer app, a second repo; brought in if the Q9 signal fires"
      },
      {
        "what": "support reopen from the console",
        "why": "needs tiffin-console, a second repo; the console list shows only placed orders"
      },
      {
        "what": "restaurant tablet reminders (tiffin-restaurants)",
        "why": "needs a second repo"
      },
      {
        "what": "console queue and timer for support (tiffin-console)",
        "why": "needs a second repo"
      }
    ]
  },
  "lifecycle": {
    "entity": "order (before cooking starts)",
    "stages": {
      "create": {
        "scope": "in",
        "decision": "PDC-11"
      },
      "change": {
        "scope": "in",
        "decision": "PDC-11"
      },
      "retire": {
        "scope": "n/a",
        "why": "the order's life after cooking starts is out of scope in the brief"
      },
      "dependency-lost": {
        "scope": "in",
        "decision": "PDC-11"
      }
    }
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-03",
      "empty": "n/a: every order is created awaiting-answer",
      "unavailable": "REQ-03",
      "waiting": {
        "req": "REQ-03",
        "bound": "5 minutes (setting)"
      },
      "repeat": "n/a: a second answer is the late answer of REQ-04",
      "unauthorized": "n/a: existing access unchanged",
      "partial": "REQ-16"
    },
    "CAP-02": {
      "error": "REQ-05",
      "empty": "n/a: no new empty case",
      "unavailable": "REQ-05",
      "waiting": "n/a: the customer app has no cancel (ASM-32, refuted); the deadline is the only way out of waiting",
      "repeat": "REQ-04",
      "unauthorized": "n/a: existing access unchanged",
      "partial": "REQ-06"
    },
    "CAP-03": {
      "error": "n/a: a setting has no customer-visible failure",
      "empty": "n/a: a setting always has a value",
      "unavailable": "n/a: settings are read when the deadline is set",
      "waiting": "n/a: no wait of its own",
      "repeat": "n/a: changing a setting twice is the last value",
      "unauthorized": "n/a: existing operations access unchanged",
      "partial": "n/a: one value per setting"
    },
    "CAP-04": {
      "error": "n/a: unchanged and out of scope: this phase does not change what the app shows when a refresh fails (its words are Later)",
      "empty": "n/a: an order always has a status",
      "unavailable": "n/a: unchanged and out of scope: this phase does not change what the app shows when a refresh fails (its words are Later)",
      "waiting": {
        "req": "REQ-03",
        "bound": "5 minutes (setting)"
      },
      "repeat": "n/a: reloading shows the same status and sends no new message",
      "unauthorized": "n/a: existing access unchanged",
      "partial": "n/a: an order has one status"
    },
    "CAP-06": {
      "error": "n/a: no payment action is added",
      "empty": "n/a: no payment action is added",
      "unavailable": "n/a: no payment action is added",
      "waiting": "n/a: no payment action is added",
      "repeat": "n/a: no payment action is added",
      "unauthorized": "n/a: no payment action is added",
      "partial": "REQ-15"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "customer contacts asking whether their order will be made, per 100 dinner-time orders, from support's contact log, using a reason tag or manual tally",
    "threshold": "fall by at least 50% against baseline (proposed, untested; the support lead sets the target at the PRD gate)",
    "window": "within 4 weeks of the silence outcome being switched on in production (does not count before)",
    "lands_in": "pm-notes",
    "guardrail": {
      "counted": "restaurant acceptance share; share of silence-cancelled orders answered by the restaurant within 10 minutes after the deadline (weak); reports of a customer charged for a cancelled order (third reading, no threshold)",
      "threshold": "acceptance no more than 5 points below baseline, and no more than 10% of silence-cancelled orders answered within 10 minutes after the deadline (placeholders until the baseline arrives); any report of a customer charged for a cancelled order turns the switch off (REQ-18)",
      "window": "4 weeks after the silence outcome is switched on"
    }
  },
  "data_flows": [
    {
      "data": "order outcome, reason and time, and a late answer (D1)",
      "from": "orders service",
      "to": "server-store",
      "who_can_see": "the orders service's own record; neither the console nor the tablet shows it",
      "retention": "with the order record, under its existing retention",
      "basis": "contract",
      "decision": "PDC-08"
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
      "what": "customer sees waiting, then yes or cancelled, in the app's existing words (E1)",
      "who": "customer",
      "audience": "same",
      "basis": "contract",
      "decision": "PDC-26"
    }
  ],
  "assumptions": [
    {
      "id": "ASM-01",
      "evidence": "assumed",
      "kills_shape": true,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "restaurants often fail to answer at dinner time (support lead's account and the owner's declared figure; no data file)",
      "status_note": "accepted-risk (Product Lead, MAN-2525): a known unknown, not a default swapped in; the baseline is unverified: the first read of the real contact log replaces it, and the success number is not valid until then",
      "shown_false_by": "fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-02",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "Restaurants often fail to answer at dinner time",
      "status_note": "accepted-risk (Product Lead, MAN-2525): a known unknown, not a default swapped in; the baseline is unverified: the first read of the real contact log replaces it, and the success number is not valid until then",
      "shown_false_by": "fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-03",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "restaurants often never answer",
      "status_note": "accepted-risk (Product Lead, MAN-2525): a known unknown, not a default swapped in; the baseline is unverified: the first read of the real contact log replaces it, and the success number is not valid until then",
      "shown_false_by": "fewer than about 20% of dinner-time orders are unanswered in the first real read of the order log",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-04",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "prd-gate"
      },
      "status": "overridden",
      "status_note": "overridden by the owner (readiness Q29 B): there is no trigger; the phase goes on because dinner-time support load is already beyond capacity; no ship-by date exists",
      "from_outline": "a trigger of the support lead's 1 to 10 Dec 2026 count is accepted; no dated event exists"
    },
    {
      "id": "ASM-05",
      "evidence": "observed",
      "kills_shape": true,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "confirmed",
      "from_outline": "3 repos is enough for the chosen shape",
      "status_note": "confirmed (PDC-29): the Tech Lead checked that tiffin-orders alone can set the deadline, cancel through the path a restaurant's no takes and keep reason, time and late answer on the order (tiffin-orders app/routes.py:34-52, 73-76, app/store.py:1; MAN-2493); the cost inside the repo is in constraints"
    },
    {
      "id": "ASM-06",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "confirmed",
      "from_outline": "3 repos is enough",
      "status_note": "as ASM-05 (Tech Lead, MAN-2493)"
    },
    {
      "id": "ASM-07",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "repo counts per shape are estimates",
      "if_false": "The shape is re-priced; a larger count returns to the Product Lead",
      "status_note": "carried to grounding for the Tech Lead (PDC-17, Product Lead acting, MAN-2478)"
    },
    {
      "id": "ASM-08",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "from_outline": "the restaurant tablet and console can show an auto-rejected status without code change",
      "status_note": "Tech Lead MAN-2476: the tablet removes any order that is not waiting and the console list shows only waiting orders; neither shows auto-rejected; no change is relied on; moot in this shape, which adds no new status (owner review Q36 A)"
    },
    {
      "id": "ASM-09",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "from_outline": "whether they show a new status without change",
      "status_note": "Tech Lead MAN-2476: the tablet removes any order that is not waiting and the console list shows only waiting orders; neither shows auto-rejected; no change is relied on; moot in this shape, which adds no new status (owner review Q36 A)"
    },
    {
      "id": "ASM-10",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "from_outline": "the tablet or console can show auto-rejected without change",
      "status_note": "Tech Lead MAN-2476: the tablet removes any order that is not waiting and the console list shows only waiting orders; neither shows auto-rejected; no change is relied on; moot in this shape, which adds no new status (owner review Q36 A)"
    },
    {
      "id": "ASM-11",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "5 minutes is a fair response deadline",
      "dependent": null,
      "status_note": "accepted-risk (Product Lead, MAN-2525): Restricted wording until the Legal Adviser answers: no refund, money-safety or timing promise is made to the customer (REQ-15, MSG-03); the Legal Adviser is asked for the real answer in a separate issue",
      "shown_false_by": "the Legal Adviser's answer sets a different deadline, or a customer reports a wrong promise about the wait",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-12",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "5 minutes is a fair wait",
      "status_note": "accepted-risk (Product Lead, MAN-2525): Restricted wording until the Legal Adviser answers: no refund, money-safety or timing promise is made to the customer (REQ-15, MSG-03); the Legal Adviser is asked for the real answer in a separate issue",
      "shown_false_by": "the Legal Adviser's answer sets a different deadline, or a customer reports a wrong promise about the wait",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-13",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "how an offline tablet reports itself",
      "if_false": "An offline tablet is treated as silence and the order is cancelled at the deadline (REQ-05 unchanged); if it cannot be told from a slow answer, the baseline of silent orders is read with that in mind",
      "status_note": "carried to grounding for the Tech Lead (PDC-17, Product Lead acting, MAN-2478)"
    },
    {
      "id": "ASM-14",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "how an offline tablet is reported",
      "if_false": "as ASM-13",
      "status_note": "carried to grounding for the Tech Lead (PDC-17, Product Lead acting, MAN-2478)"
    },
    {
      "id": "ASM-15",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "from_outline": "whether rejecting an order already triggers a refund",
      "status_note": "Tech Lead MAN-2473: the cancel path makes no payment call and no tiffin repo has payment code. The shape was replaced by the owner-level answer in PDC-13 (ship dark), so this PRD no longer rests on ASM-15."
    },
    {
      "id": "ASM-16",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "from_outline": "refund behaviour on rejection is unknown",
      "status_note": "as ASM-15, Tech Lead MAN-2473"
    },
    {
      "id": "ASM-17",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "the support contact log has a reason tag for 'will my order be made'",
      "status_note": "accepted-risk (Product Lead, MAN-2525): a known unknown, not a default swapped in; the baseline is unverified: the first read of the real contact log replaces it, and the success number is not valid until then",
      "shown_false_by": "support has no reason tag and no manual tally can separate the contacts by the switch-on check (REQ-18)",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-18",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "a reason tag exists in support's contact log",
      "status_note": "accepted-risk (Product Lead, MAN-2525): a known unknown, not a default swapped in; the baseline is unverified: the first read of the real contact log replaces it, and the success number is not valid until then",
      "shown_false_by": "support has no reason tag and no manual tally can separate the contacts by the switch-on check (REQ-18)",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-19",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "baseline of unanswered orders at 5 minutes and of support contact volume",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release"
    },
    {
      "id": "ASM-20",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "frequency of silence and contact volume",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-21",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "no frequency or cost data exists",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-22",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "how many customers are affected",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-23",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "how often orders go unanswered",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-24",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "how often silence happens",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-25",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "the Legal Adviser's check that the cancelled line on a silence cancel promises or implies no refund (ASM-25)",
      "status_note": "accepted-risk (Product Lead, MAN-2525): Restricted wording until the Legal Adviser answers: no refund, money-safety or timing promise is made to the customer (REQ-15, MSG-03); the Legal Adviser is asked for the real answer in a separate issue",
      "shown_false_by": "the Legal Adviser's answer changes the cancelled line, or a customer reports they were told of a refund or a time",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-26",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "Legal's view on the wording",
      "status_note": "accepted-risk (Product Lead, MAN-2525): Restricted wording until the Legal Adviser answers: no refund, money-safety or timing promise is made to the customer (REQ-15, MSG-03); the Legal Adviser is asked for the real answer in a separate issue",
      "shown_false_by": "the Legal Adviser's answer changes the cancelled line, or a customer reports they were told of a refund or a time",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-27",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "prd-gate"
      },
      "status": "confirmed",
      "from_outline": "D1 holds no personal data beyond the order",
      "status_note": "confirmed by the PM from the PRD's own D1 wording (readiness round 12, PDC-08, PDC-52): D1 holds an outcome, the fixed reason (no response), a time and the restaurant's late answer with its time; nothing about the customer beyond the order, kept on the order record under its retention. Limit: it rests on this wording; if the spec adds who answered or any customer field, D1 changes and the Legal Adviser is asked"
    },
    {
      "id": "ASM-28",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "status_note": "Tech Lead MAN-2476: orders accept only allows a waiting order and the console list is filtered to waiting; reopen is Later (PDC-16)"
    },
    {
      "id": "ASM-29",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "if_false": "None for this shape: it adds no new status value and no contract, so no reader has to tolerate one; it rests on ASM-34, which is confirmed",
      "status_note": "carried to grounding for the Tech Lead (PDC-17, Product Lead acting, MAN-2478); this shape adds no new status value and no contract, so it asks only that the Tech Lead sees no reader depends on a value this shape does not add; it rests on ASM-34"
    },
    {
      "id": "ASM-30",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "payment-owner",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "where the customer's money is handled and who owns it (no payment owner named; ASM-30)",
      "status_note": "overridden by the owner (outline Q5 C): no payment gate on the switch, and no payment owner is a dependency. Evidence stays none: nobody has shown where the customer's money is handled. The risk is stated in REQ-18 and ASM-38; the Product Lead confirms acceptance before the PRD signs"
    },
    {
      "id": "ASM-31",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "restaurants answer late, after a silence cancel, often enough to need a support reopen (PDC-16)",
      "status_note": "accepted-risk (Product Lead, MAN-2525): a known unknown, not a default swapped in; the baseline is unverified: the first read of the real contact log replaces it, and the success number is not valid until then",
      "shown_false_by": "more than 30% of silence-cancelled orders are followed by a restaurant's late answer or a customer contact in the 4 weeks after the switch",
      "if_false": "As the row says"
    },
    {
      "id": "ASM-32",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "status_note": "Tech Lead MAN-2485: the customer app has no cancel button or handler (tiffin-customer-app/app/orders/[id]/page.tsx:6-23, lib/orders.ts); customer-cancel requirement and journey dropped; a Cancel button is Later",
      "from_outline": "a customer can cancel an order today while it is awaiting an answer (readiness)"
    },
    {
      "id": "ASM-33",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "confirmed",
      "if_false": "The app needs a line: a second repo, which returns to the Product Lead",
      "status_note": "confirmed: the order page shows \"The restaurant is making your food.\" for an accepted order (tiffin-customer-app/app/orders/[id]/page.tsx:7); read by the Product Lead acting for the owner (MAN-2494); that tiffin-orders returns exactly \"accepted\" is unchecked and is ASM-37"
    },
    {
      "id": "ASM-34",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "confirmed",
      "if_false": "Those readers need a change: a second repo, which returns to the Product Lead",
      "status_note": "confirmed: tiffin-couriers returns unless the event is order.ready (app/subscriber.py:4-9, HEAD fc603d8, local checkout; Product Lead acting, MAN-2495); tiffin-restaurants clears the order on any event that is not placed (Tech Lead, MAN-2493); only the two catalogue readers were checked; a cancel after order.ready is after cooking and out of scope"
    },
    {
      "id": "ASM-35",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "accepted-risk (owner, readiness Q33 A, PDC-54; also PDC-27): shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested); read from support's contact log by the support lead, reviewed by the Product Lead at the 4-week review; the abandonment rate on silence-cancelled orders is a second reading with no threshold yet; the 30% is re-set against the baseline at the review; the reason tag or manual tally is on the switch-on checklist (REQ-18); still true (owner review Q37 A, Q38 A, Q39 A): the bet is that a bare 'cancelled' is enough, without 'the restaurant didn't respond'",
      "shown_false_by": "more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch",
      "if_false": "More than 30% of silence-cancelled orders are followed by a customer contact: bring the Later customer-words item in",
      "from_outline": "customers do not need 'didn't respond' told apart from 'cancelled' (ASM-35); also the red team's rival bet: Customers need 'the restaurant didn't respond' told apart from 'cancelled'. Evidence: None."
    },
    {
      "id": "ASM-36",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "if_false": "More than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch: bring the Later customer-words item in",
      "shown_false_by": "more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch",
      "status_note": "accepted-risk (owner, Q20 A): read as ASM-35, from the same contact log, at the same review; confirm-by the Product Lead at release",
      "from_outline": "a bare 'cancelled' is tolerable at dinner time (ASM-36)"
    },
    {
      "id": "ASM-37",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "if_false": "The customer sees a blank line on accept (the app shows blank for a status it does not know): a fix in the app, a second repo, which returns to the Product Lead",
      "status_note": "carried to grounding for the Tech Lead (PDC-27 and ASM-33)"
    },
    {
      "id": "ASM-38",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "prd-gate"
      },
      "status": "overridden",
      "status_note": "overridden by the owner (readiness Q23 B): the switch ships with no payment gate; the Product Lead is the named contact for reports of a customer charged for a cancelled order until a payment owner exists; the go checklist (REQ-18) records it; a real report turns the switch off and returns the question to the owner"
    },
    {
      "id": "ASM-39",
      "evidence": "assumed",
      "kills_shape": true,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "the durable storage, scheduler and atomic claim fit one wave inside tiffin-orders",
      "status_note": "carried to grounding for the Tech Lead",
      "if_false": "It returns to the Product Lead as a scope change: a second wave or a second repo"
    },
    {
      "id": "ASM-40",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "how many instances of tiffin-orders run",
      "status_note": "carried to grounding for the Tech Lead",
      "if_false": "Grounding names the count; the atomic claim of a due order is needed whatever it is"
    },
    {
      "id": "ASM-41",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "the new work fits one wave",
      "status_note": "carried to grounding for the Tech Lead",
      "if_false": "It returns to the Product Lead as a scope change: a second wave or a second repo"
    },
    {
      "id": "ASM-42",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "from_outline": "the durable storage, scheduler and atomic claim fit one wave",
      "status_note": "carried to grounding for the Tech Lead",
      "if_false": "It returns to the Product Lead as a scope change: a second wave or a second repo"
    },
    {
      "id": "ASM-43",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "about 30% of orders unanswered after 10 minutes, 1 to 10 Dec 2026",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release"
    },
    {
      "id": "ASM-44",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "about 20% of dinner-time orders unanswered, 1 to 10 Dec 2026",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release"
    },
    {
      "id": "ASM-45",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "about 20% of dinner-time orders unanswered today",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-46",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "the abandonment rate on silence-cancelled orders is a second reading with no threshold",
      "status_note": "overridden at its default (owner's readiness Q25 A, PDC-37): no evidence either way; the default stands. A live PRD cannot carry an open assumption, so it is closed here as the owner's decision at its default"
    },
    {
      "id": "ASM-47",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "Legal's wording on money",
      "status_note": "overridden at its default (owner's readiness Q25 A, PDC-37): no evidence either way; the default stands. A live PRD cannot carry an open assumption, so it is closed here as the owner's decision at its default"
    },
    {
      "id": "ASM-48",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "the baseline at 5 minutes and support contact volume are not measured",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-49",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "a measured dinner-time baseline of unanswered orders at 5 minutes",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-50",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "a measured dinner-time baseline",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-51",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "a measured baseline of unanswered orders and contact volume",
      "status_note": "overridden by the owner (readiness Q24 answer: the owner does not wait for the baseline): the figures and thresholds stay declared placeholders and are re-set after release (as the same fact in ASM-19 or ASM-44)"
    },
    {
      "id": "ASM-52",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "customers do not need 'didn't respond' told apart from 'cancelled'",
      "status_note": "as ASM-35: accepted-risk (PDC-27, answered acting for the owner): shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested); read from support's contact log by the support lead, reviewed by the Product Lead at the 4-week review; the abandonment rate on silence-cancelled orders is a second reading with no threshold yet; the 30% is re-set against the baseline at the review; the reason tag or manual tally is on the switch-on checklist (REQ-18); still true (owner review Q37 A, Q38 A, Q39 A): the bet is that a bare 'cancelled' is enough, without 'the restaurant didn't respond'",
      "shown_false_by": "more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch",
      "if_false": "More than 30% of silence-cancelled orders are followed by a customer contact: bring the Later customer-words item in"
    },
    {
      "id": "ASM-53",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "customers do not need 'didn't respond' apart from 'cancelled'",
      "status_note": "as ASM-35: accepted-risk (PDC-27, answered acting for the owner): shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested); read from support's contact log by the support lead, reviewed by the Product Lead at the 4-week review; the abandonment rate on silence-cancelled orders is a second reading with no threshold yet; the 30% is re-set against the baseline at the review; the reason tag or manual tally is on the switch-on checklist (REQ-18); still true (owner review Q37 A, Q38 A, Q39 A): the bet is that a bare 'cancelled' is enough, without 'the restaurant didn't respond'",
      "shown_false_by": "more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch",
      "if_false": "More than 30% of silence-cancelled orders are followed by a customer contact: bring the Later customer-words item in"
    },
    {
      "id": "ASM-54",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "a bare 'cancelled' is tolerable at dinner time",
      "status_note": "as ASM-36: accepted-risk (owner, Q20 A): read as ASM-35, from the same contact log, at the same review; confirm-by the Product Lead at release",
      "shown_false_by": "more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch",
      "if_false": "More than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch: bring the Later customer-words item in"
    },
    {
      "id": "ASM-55",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "payment-owner",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "where the customer's money is handled and who owns it",
      "status_note": "as ASM-30: overridden by the owner (outline Q5 C): no payment gate on the switch, and no payment owner is a dependency. Evidence stays none: nobody has shown where the customer's money is handled. The risk is stated in REQ-18 and ASM-38; the Product Lead confirms acceptance before the PRD signs"
    },
    {
      "id": "ASM-56",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "payment-owner",
        "stage": "release"
      },
      "status": "overridden",
      "from_outline": "who owns the customer's money",
      "status_note": "as ASM-30: overridden by the owner (outline Q5 C): no payment gate on the switch, and no payment owner is a dependency. Evidence stays none: nobody has shown where the customer's money is handled. The risk is stated in REQ-18 and ASM-38; the Product Lead confirms acceptance before the PRD signs"
    },
    {
      "id": "ASM-57",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "prd-gate"
      },
      "status": "overridden",
      "from_outline": "Support contact log has a reason tag for this",
      "status_note": "overridden at its default (owner's readiness Q25 A, PDC-37): no evidence either way; the default stands. A live PRD cannot carry an open assumption, so it is closed here as the owner's decision at its default"
    },
    {
      "id": "ASM-58",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "support-lead",
        "stage": "prd-gate"
      },
      "status": "overridden",
      "from_outline": "the support contact log has a reason tag for this",
      "status_note": "overridden at its default (owner's readiness Q25 A, PDC-37): no evidence either way; the default stands. A live PRD cannot carry an open assumption, so it is closed here as the owner's decision at its default"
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
      "kind": "problem-evidence",
      "source_stage": "outline",
      "q": "Q2",
      "replaced_by": "PDC-50"
    },
    {
      "id": "PDC-03",
      "kind": "budget",
      "source_stage": "outline",
      "q": "Q3",
      "replaced_by": "PDC-24"
    },
    {
      "id": "PDC-04",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q3"
    },
    {
      "id": "PDC-05",
      "kind": "shape",
      "source_stage": "outline",
      "q": "Q3",
      "replaced_by": "PDC-23"
    },
    {
      "id": "PDC-06",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q4",
      "replaced_by": "PDC-25"
    },
    {
      "id": "PDC-07",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q4",
      "replaced_by": "PDC-26"
    },
    {
      "id": "PDC-08",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q4"
    },
    {
      "id": "PDC-09",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q4",
      "replaced_by": "PDC-25"
    },
    {
      "id": "PDC-10",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q8"
    },
    {
      "id": "PDC-11",
      "kind": "scope",
      "source_stage": "outline",
      "q": "Q4"
    },
    {
      "id": "PDC-12",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q1"
    },
    {
      "id": "PDC-13",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q2",
      "replaced_by": "PDC-30"
    },
    {
      "id": "PDC-14",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q3"
    },
    {
      "id": "PDC-15",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q4",
      "replaced_by": "PDC-29"
    },
    {
      "id": "PDC-16",
      "kind": "scope-change",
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
      "kind": "success",
      "source_stage": "readiness",
      "q": "Q8"
    },
    {
      "id": "PDC-19",
      "kind": "domain-state",
      "source_stage": "readiness",
      "q": "Q9"
    },
    {
      "id": "PDC-20",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q10"
    },
    {
      "id": "PDC-21",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q11"
    },
    {
      "id": "PDC-22",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q7",
      "replaced_by": "PDC-27"
    },
    {
      "id": "PDC-23",
      "kind": "shape",
      "source_stage": "readiness",
      "q": "Q15"
    },
    {
      "id": "PDC-24",
      "kind": "budget",
      "source_stage": "readiness",
      "q": "Q16"
    },
    {
      "id": "PDC-25",
      "kind": "domain-state",
      "source_stage": "readiness",
      "q": "Q18"
    },
    {
      "id": "PDC-26",
      "kind": "exposure",
      "source_stage": "readiness",
      "q": "Q18"
    },
    {
      "id": "PDC-27",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q17"
    },
    {
      "id": "PDC-28",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q18"
    },
    {
      "id": "PDC-29",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q12"
    },
    {
      "id": "PDC-30",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q5"
    },
    {
      "id": "PDC-31",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q6"
    },
    {
      "id": "PDC-32",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q7"
    },
    {
      "id": "PDC-33",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q9"
    },
    {
      "id": "PDC-34",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q23"
    },
    {
      "id": "PDC-35",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q22"
    },
    {
      "id": "PDC-36",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q24"
    },
    {
      "id": "PDC-37",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q25"
    },
    {
      "id": "PDC-38",
      "kind": "budget",
      "source_stage": "owner",
      "q": "Q5",
      "replaced_by": "PDC-24"
    },
    {
      "id": "PDC-39",
      "kind": "assumption",
      "source_stage": "owner",
      "q": "Q9",
      "replaced_by": "PDC-14"
    },
    {
      "id": "PDC-40",
      "kind": "assumption",
      "source_stage": "owner",
      "q": "Q11",
      "replaced_by": "PDC-17"
    },
    {
      "id": "PDC-41",
      "kind": "user-visible",
      "source_stage": "owner",
      "q": "Q12",
      "replaced_by": "PDC-27"
    },
    {
      "id": "PDC-42",
      "kind": "success",
      "source_stage": "owner",
      "q": "Q13",
      "replaced_by": "PDC-18"
    },
    {
      "id": "PDC-43",
      "kind": "domain-state",
      "source_stage": "owner",
      "q": "Q14",
      "replaced_by": "PDC-19"
    },
    {
      "id": "PDC-44",
      "kind": "assumption",
      "source_stage": "owner",
      "q": "Q15",
      "replaced_by": "PDC-20"
    },
    {
      "id": "PDC-45",
      "kind": "assumption",
      "source_stage": "owner",
      "q": "Q16",
      "replaced_by": "PDC-21"
    },
    {
      "id": "PDC-46",
      "kind": "user-visible",
      "source_stage": "owner",
      "q": "Q20",
      "replaced_by": "PDC-27"
    },
    {
      "id": "PDC-47",
      "kind": "problem-evidence",
      "source_stage": "owner",
      "q": "Q24",
      "replaced_by": "PDC-02"
    },
    {
      "id": "PDC-48",
      "kind": "domain-state",
      "source_stage": "owner",
      "q": "Q27",
      "replaced_by": "PDC-25"
    },
    {
      "id": "PDC-49",
      "kind": "success",
      "source_stage": "owner",
      "q": "Q28",
      "replaced_by": "PDC-10"
    },
    {
      "id": "PDC-50",
      "kind": "problem-evidence",
      "source_stage": "owner",
      "q": "Q29"
    },
    {
      "id": "PDC-51",
      "kind": "assumption",
      "source_stage": "owner",
      "q": "Q30",
      "replaced_by": "PDC-14"
    },
    {
      "id": "PDC-52",
      "kind": "domain-state",
      "source_stage": "owner",
      "q": "Q31",
      "replaced_by": "PDC-25"
    },
    {
      "id": "PDC-53",
      "kind": "success",
      "source_stage": "owner",
      "q": "Q32",
      "replaced_by": "PDC-10"
    },
    {
      "id": "PDC-54",
      "kind": "assumption",
      "source_stage": "owner",
      "q": "Q33",
      "replaced_by": "PDC-33"
    },
    {
      "id": "PDC-55",
      "kind": "promote",
      "source_stage": "promote",
      "q": "Q21"
    },
    {
      "id": "PDC-56",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q13"
    },
    {
      "id": "PDC-57",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q14"
    },
    {
      "id": "PDC-58",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q19"
    }
  ],
  "challenge": {
    "C1": "asked",
    "C2": "asked",
    "C3": "asked",
    "C4": "asked",
    "C5": "asked",
    "C6": "asked",
    "C7": "asked",
    "C8": "asked",
    "C9": "asked",
    "C10": "asked",
    "C11": "asked",
    "C12": "asked"
  },
  "promote": {
    "q": "Q21",
    "chosen_n": 2,
    "readiness_recommended": 2,
    "why": "The owner chose candidate 2 in person, taking the recommendation, and gave no reason of their own beyond it.",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "forge": {
      "title": "prd: INIT-TIF-007",
      "body-from": "docs/prd/INIT-TIF-007.md",
      "includable": [
        "docs/prd/INIT-TIF-007.md",
        "docs/readiness/INIT-TIF-007/report.md",
        "docs/readiness/INIT-TIF-007/questions.md"
      ]
    }
  },
  "reopens": [
    {
      "ref": "PDC-05",
      "why": "the shape changes: cancel on silence in place of auto-timeout with a new status value"
    },
    {
      "ref": "PDC-06",
      "why": "silence ends as today's cancelled status, not as a new auto-rejected status; the customer is not told the restaurant didn't respond"
    },
    {
      "ref": "PDC-07",
      "why": "the customer sees the app's existing lines, not new words; E1 changes"
    },
    {
      "ref": "PDC-09",
      "why": "three states, not four: auto-rejected does not exist in this shape"
    },
    {
      "ref": "PDC-15",
      "why": "the Tech Lead confirmed 3 repos for candidate 1; whether tiffin-orders alone is enough is unchecked (ASM-05)"
    },
    {
      "ref": "PDC-22",
      "why": "no app change, so the app's words stay today's, not MSG-03 as candidate 1 words it"
    }
  ],
  "review": {
    "cycle": 3,
    "status": "resolved",
    "entries": [
      {
        "q": "Q34",
        "from": "review unowned-con Q21-A",
        "answer": "A",
        "declared_by": null
      },
      {
        "q": "Q35",
        "from": "review rival-bet-missing red-team",
        "answer": "A",
        "declared_by": null
      },
      {
        "q": "Q36",
        "from": "review moot-assumption ASM-08",
        "answer": "A",
        "declared_by": null
      },
      {
        "q": "Q37",
        "from": "review moot-assumption ASM-35",
        "answer": "A",
        "declared_by": null
      },
      {
        "q": "Q38",
        "from": "review moot-assumption ASM-52",
        "answer": "A",
        "declared_by": null
      },
      {
        "q": "Q39",
        "from": "review moot-assumption ASM-53",
        "answer": "A",
        "declared_by": null
      },
      {
        "q": "Q40",
        "from": "review guardrail-fit success",
        "answer": "A",
        "declared_by": null
      }
    ],
    "comments": [
      "Carried to grounding for the Tech Lead: ASM-07, ASM-13, ASM-14, ASM-29, ASM-37, ASM-39, ASM-40, ASM-41, ASM-42.",
      "The owner accepted, unverified: the baseline (ASM-01, ASM-02, ASM-03, ASM-17, ASM-18, ASM-31, accepted-risk); the Legal wording restriction (ASM-11, ASM-12, ASM-25, ASM-26, accepted-risk: no refund, money or timing promise until the Legal Adviser answers); ASM-46, ASM-47, ASM-57, ASM-58 closed overridden at default because lint forced it though the owner said stay open (keeping them open needs a pin change by Platform); the second guardrail (10% late answers) is weak by design."
    ]
  }
}
```
