---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: mandate
contributors: ["mandate-test-2[bot]"]
model: claude-sonnet-5-5
supersedes: null
---

# PRD — INIT-TIF-005: Every new order gets a clear yes or no quickly

## summary

Job: a customer knows soon after ordering whether their food is coming, also at dinner time: every order has a final answer within 10 minutes of being placed (about 80 orders a day have none today). Shape: an answer clock. Every new order carries a deadline, the earliest of the restaurant's 8 minutes counted from when it received the order (partner agreement P2), Tiffin's own limit of 9 minutes after placement, and closing time; at it Tiffin cancels the order and tells the customer. Support sees orders running out of time, accepts or rejects for a restaurant that phoned its answer, and cancels at the deadline; restaurants get 14 days' written notice (an email) before the handling starts, go-live planned for 3 March 2027 and held until every restaurant has had its 14 days. An order placed while the restaurant is closed is answered at once. The nudge to the restaurant may flex. Why this shape: it is the only one that guarantees a final answer without a person at dinner (PDC-03). Adjacent changes: none; supersedes: none. The order record gains the time the restaurant first received the order (none is kept today; PDC-35). While operations' emergency stop holds the automatic cancel off for a restaurant its orders stay in the measure and in support's list, so the 10-minute line is not guaranteed for them (PDC-34). Overridden by the PM: ASM-11 (the partner team's capacity; a no moves go-live, never shortens the notice); closed in this round: ASM-12 (refuted: the item adds the receipt time), ASM-13 (confirmed with the Legal Adviser's conditions); carried to the impact map: ASM-01 (kill assumption: where the charge fires), ASM-02, ASM-04, ASM-05; bet: ASM-06. Budget: 4 weeks; by 31 March 2027.

## intent

Today a customer who orders waits without knowing; some restaurants answer late and some never answer. The workaround is support spotting the order in the console and phoning the restaurant; at dinner (55% of orders) the 8 people on shift cannot keep up. After this: every order ends with one clear answer, accepted, declined, or cancelled because no answer came in time, within 10 minutes of being placed, the customer is told, support steps in from a list sorted by urgency, and restaurants know the rule 14 days before it starts.

## job

A customer who orders gets, soon after, a clear answer on whether their food is coming, also at dinner time. Today some restaurants answer late and some never do; the customer finds out only by calling us. The console is one way to do the job (support phones the restaurant); it is not the job.

Evidence: about 2% of orders (about 80 a day, mostly at dinner) are unanswered 10 minutes after placement; 2.5 per 100 orders bring a support contact about an unanswered order, 28% of all support contacts (source: the intake's context, 03-goals-and-numbers.md; observed). Today support spots the order in the console and phones the restaurant, and cannot keep up at dinner.

Shapes considered: answer-clock (chosen, PDC-03 "Which shape gets every new order a final answer?"), support-led (smallest change, but depends on 8 people at the busiest hour and does not reach 0.5%), restaurant-alerts-only (never answers for a restaurant that is away; may not be changeable by us), no-build (the 2% and 2.5 per 100 stay).

## why-now

The year-end target (31 March 2027) is under 0.5% unanswered and under 1 contact per 100 orders. Dinner carries 55% of orders and support already cannot keep up. If nothing ships, about 80 customers a day wait with no answer and the contacts continue (harm: high, to customers and to restaurants who fear blame). The date is also bound by the 14-day notice and the four full weeks live the kill line needs: the notice goes out no later than 17 February 2027 and go-live is planned for 3 March 2027 and waits for the last restaurant's 14 days, so a restaurant not reached puts 31 March 2027 at risk (REQ-24, ASM-11).

## success-measure

Counted: the share of orders still without a final answer 10 minutes after they were placed (restaurants, support or Tiffin give the answer), and the customer contacts to support about an order nobody answered per 100 orders. Orders placed while the restaurant is closed are answered at once and reported apart (REQ-23); every order placed in opening hours is in the count (PDC-14), including the orders of a restaurant whose automatic cancel is off (PDC-34). Threshold: under 0.5% and under 1 per 100 orders (2% and 2.5 today). Window: each calendar week, by 31 March 2027. It lands in the product notes: counted weekly from the order record (each order's placed time, receipt time and final-answer time) and support's tally.

**Guardrail:** contribution at Rs 25 or more per order, and the restaurant accept rate not below 94%, every month.

**Kill line:** any charged order shown as cancelled, or more than 1% of orders unanswered at 10 minutes after four full weeks live.

## actors

- Customers: wait, then are told (the brief's actors).
- Restaurant staff on the tablet: answer, often while cooking or serving; they may also phone support with an answer.
- Support (8 on shift at dinner): see orders running out of time; accept or reject for a restaurant that phoned its answer; cancel at the deadline.
- Partner team (6): tells restaurants of the change by email; phones the 40 largest.
- Operations (4, one on call): may switch the automatic cancel off.
- Couriers: only affected through the answer; out of scope.

## capabilities

| CAP | Capability | Scope | Journeys |
|---|---|---|---|
| CAP-01 | Every new order carries an answer deadline and ends with one final answer by 10 minutes; an order placed while the restaurant is closed is answered at once | SCP-01 | JRN-01, JRN-02, JRN-05, JRN-08 |
| CAP-02 | Tiffin cancels an order that nobody answered by its deadline, records who and why, and operations can stop it | SCP-02 | JRN-02 |
| CAP-03 | One final answer per order: a charged order is never cancelled, a cancelled order never charged | SCP-01, SCP-02 | JRN-07 |
| CAP-04 | The customer sees a true status while waiting and is told when there is an answer | SCP-03 | JRN-01, JRN-02, JRN-04, JRN-08 |
| CAP-05 | Support sees orders running out of time, answers for a restaurant that phoned, and cancels at the deadline | SCP-04 | JRN-03 |
| CAP-06 | The restaurant is reminded while an order waits and told when someone else answers for it (may flex) | SCP-05 | JRN-02, JRN-03 |
| CAP-07 | Restaurants are told in writing 14 days before the new handling starts, and it starts only after that | SCP-06 | JRN-06 |

## requirements

| REQ | CAP | When | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | An order is placed while the restaurant is open | The order is waiting and carries an answer deadline: the earliest of 8 minutes after the restaurant received it (partner agreement P2), 9 minutes after it was placed (Tiffin's time limit), and the closing time. The 8 minutes start from receipt, never from placement; the receipt time is the first time the restaurant received the order, set once and never moved by a retry (PDC-35) | Test with a clock; a dinner-load run shows every order carries one; a retried delivery leaves the receipt time unchanged |
| REQ-02 | CAP-01 | Any order gets a final answer | The order record keeps the placed time, the time the restaurant first received it (set once, never moved by a retry; no receipt time is kept today, so this item adds it, PDC-35), the final-answer time and who gave it, for every order, so the weekly count of orders without an answer at 10 minutes can be produced | Inspection of the record; the weekly count reproduced by hand for one day |
| REQ-03 | CAP-01 | An order is placed less than 9 minutes before the restaurant's closing time | The answer deadline is the closing time; if unanswered then, Tiffin cancels it with the reason "the restaurant closed before answering"; the final answer is always within 10 minutes of placing | Test: orders placed at 23:25 and 23:29 |
| REQ-04 | CAP-01 | The service restarts or an order's event is lost while orders wait, or the handling starts while orders wait | Every waiting order keeps its deadline; on recovery or start an order already past its deadline is cancelled within 30 seconds and counted as such; no waiting order disappears | Restart test during a dinner-load run; start test with orders already waiting |
| REQ-25 | CAP-01 | The restaurant has not received the order (no receipt recorded) by Tiffin's time limit | Within 30 seconds of the limit Tiffin cancels it with the reason "the order did not reach the restaurant"; the restaurant's record does not count it (REQ-07) | Test with the tablet cut off |
| REQ-23 | CAP-01 | An order is placed while the restaurant is closed (outside 11:00 to 23:30 or the restaurant's own hours) | The order is answered at once as declined (STA-03) with the reason "restaurant closed"; nothing is charged; the customer is told when the restaurant opens (MSG-05); it is reported apart and is not in the 10-minute measure | Test at 23:45 and before opening; the report line inspected |
| REQ-20 | CAP-01 | A restaurant's opening hours cannot be read | The order gets the standard deadline (REQ-01 without the closing time) and operations is told which restaurant's hours are unreadable (MSG-12) | Test with a malformed hours value |
| REQ-05 | CAP-02 | Nobody has answered by the deadline | Within 30 seconds Tiffin cancels the order, its status becomes cancelled-no-answer (STA-04), nothing is charged, and the record keeps "Tiffin's clock" and one reason: "the restaurant did not answer within its 8 minutes of receiving it", "Tiffin's time limit was reached before the restaurant's 8 minutes ended", "the order did not reach the restaurant" (REQ-25) or "the restaurant closed before answering" (REQ-03) | Test with a clock; record inspected for each reason |
| REQ-21 | CAP-02 | The automatic cancel fails to record | The order shows at the top of support's list marked "needs an answer now" (MSG-13) until someone answers it | Fault-injection test |
| REQ-06 | CAP-02 | Operations decides to stop the automatic cancel, for all restaurants or one | Only the operations role can (anyone else is refused, MSG-14); it takes effect within 1 minute without a release; waiting orders then stay waiting and stay in support's list, marked "needs an answer now" (MSG-13) from their deadline, and stay in the 10-minute measure (PDC-34); the record shows who switched it and why | Run on the target: switch off, then on |
| REQ-07 | CAP-02 | Tiffin cancels an order | This item applies no penalty, fee or listing change to the restaurant; only a cancel for "the restaurant did not answer within its 8 minutes of receiving it" is counted against the restaurant (a missed 8 minutes from receipt, the only thing counted as unanswered), and the first one in a calendar week carries no penalty (partner agreement P3); the other three reasons are kept against the restaurant apart, never counted against it | Inspection; partner team confirms |
| REQ-08 | CAP-03 | Two answers reach one order together (restaurant accept and Tiffin's cancel, support and restaurant, or any other answer including a customer's own cancel if the product allows one today) | Exactly one wins; the other is refused with a message to whoever sent it (MSG-07, MSG-08); the order never shows two answers; each answer is recorded with who and why | Concurrency test: 1,000 simultaneous accept and cancel pairs |
| REQ-09 | CAP-03 | Someone tries to cancel an accepted order, or accept a cancelled one | Refused with a message that says what the order is now (MSG-16 for an accepted order, MSG-07 for a cancelled one); an accepted order is charged and never shows cancelled, a cancelled order is never charged. Today a cancel is accepted after an accept, so this item adds the refusal | Test of every pair of states; the charge ledger reconciled for a day |
| REQ-10 | CAP-04 | An order is waiting | The customer sees "waiting", is told nothing is charged yet and no delivery time is given (MSG-01); the sentence is true whether or not the automatic cancel is on; the waiting ends at the final answer, or stays while the automatic cancel is off for the restaurant (PDC-34) | Screenshot test with the cancel on and off; wording review by legal |
| REQ-11 | CAP-04 | An order gets its final answer | Within 60 seconds the customer sees the status (accepted, declined or cancelled-no-answer) and is told by a service message, not marketing (MSG-02, MSG-03, MSG-04); declined and cancelled-no-answer read differently | Test per status; message log |
| REQ-12 | CAP-04 | The message cannot be sent, or would be sent twice | At most one message per answer; a failed send is retried for 5 minutes and logged; the app status is true all the same | Test: forced failure and forced duplicate |
| REQ-13 | CAP-05 | Support opens the list during opening hours | Waiting orders are listed least time left first, each with its age, restaurant and time left (no customer name), up to date within 15 seconds; when none wait the list says so (MSG-10) | Observation at dinner; list compared with the record |
| REQ-14 | CAP-05 | Support answers for a restaurant | Support on shift (anyone else is refused, MSG-15) can accept or reject only on an answer the restaurant actually phoned in, never for a restaurant that gave no answer; the reason is "restaurant told us by phone" or, for a reject, "restaurant closed"; the record keeps who at the restaurant said it, when, by phone, and that support entered it, with an optional note. Support cancels only at or after the deadline (reason "no answer at the deadline"); before it a cancel is refused (MSG-17) | Test per action; record inspected |
| REQ-15 | CAP-05 | The order was already answered when support acts, or two support people act at once | The second is refused with a message saying what the order is now (MSG-08); nothing changes | Concurrency test |
| REQ-22 | CAP-05 | The list cannot be refreshed | The list says since when it is out of date and what to do (MSG-11) | Test with the feed cut |
| REQ-16 | CAP-06 | An order has waited 3 minutes and again 6 minutes after the restaurant received it, without an answer | The restaurant's tablet shows a reminder (MSG-09) with the order's real deadline, never an 8-minute countdown that Tiffin's own cancel cuts short, at most two per order | Run on the target; may flex |
| REQ-17 | CAP-06 | Tiffin or support answers for a restaurant | The restaurant sees on its tablet which order, who answered and why (MSG-06); an attempt to answer afterwards is refused (MSG-07) | Test; may flex |
| REQ-18 | CAP-07 | Before the handling changes | Every active restaurant is sent a written email, to the address on file, at least 14 days before the handling starts for it (the legal notice); the email is logged for every restaurant and a bounce is chased by the partner team until delivered; the announcement in the partner app supports it and the phone call to the 40 largest is a courtesy, neither counts as notice | Notice log inspected for every active restaurant; the partner team's list of the 40 |
| REQ-19 | CAP-07 | The notice is written | It says what changes, including that the restaurant's 8 minutes run from when it received the order and that Tiffin also cancels at 9 minutes after placement and that an order cancelled at Tiffin's limit is not counted against the restaurant (never a general "no penalty" promise, which the CEO decides), from which date, what the restaurant should do, that a first unanswered order in a calendar week carries no penalty, and who to call | Wording review by legal and the partner team; legal checks the agreement's notices clause and that no general "no penalty" is promised |
| REQ-24 | CAP-07 | The notice date and go-live are set | The email goes out in the first week after the PRD is signed, in parallel with the build, no later than 17 February 2027; go-live is the later of the end of the build and 14 days after every active restaurant was emailed, planned for 3 March 2027; the handling is never applied to a restaurant before 14 days after its own email, and no restaurant starts with the automatic cancel off: a restaurant whose email has not been delivered holds go-live for all until it is, and the partner team lead tells operations and support the date it moves to, the same day it is known (31 March 2027 is then at risk, ASM-11); the automatic cancel is never applied before the notice | Dates checked against the notice log |

## journeys

| JRN | Steps | CAPs |
|---|---|---|
| JRN-01 | Restaurant accepts: 1. Customer places an order; sees "waiting" (STA-01, MSG-01). 2. Restaurant staff see it on the tablet and accept. 3. The order becomes accepted (STA-02); the customer is charged and told (MSG-02). | CAP-01, CAP-04 |
| JRN-02 | Restaurant does not answer: 1. Customer places an order; sees waiting (MSG-01). 2. At 3 and 6 minutes after the restaurant received it the restaurant sees a reminder (MSG-09). 3. At the deadline Tiffin cancels it (STA-04); nothing is charged. 4. The customer is told it was cancelled because no answer came in time, and what to do (MSG-04). 5. The restaurant sees that Tiffin cancelled and why (MSG-06). | CAP-01, CAP-02, CAP-04, CAP-06 |
| JRN-03 | Support steps in: 1. Support opens the list; sees the order with least time left first. 2. Phones the restaurant. 3. If the restaurant gives an answer, support records accept or reject, who said it and when (STA-02 or STA-03); before the deadline support cannot cancel (MSG-17). 4. If there is still no answer at the deadline, support cancels (STA-04). 5. The customer and restaurant are told (MSG-02, MSG-03, MSG-04, MSG-06). | CAP-05, CAP-06 |
| JRN-04 | Restaurant declines: 1. Customer sees waiting. 2. Restaurant declines. 3. The order becomes declined (STA-03); nothing is charged; the customer is told they can order elsewhere (MSG-03). | CAP-04 |
| JRN-05 | Near closing: 1. Customer orders at 23:26; sees waiting (MSG-01). 2. At 23:30 with no answer Tiffin cancels it (STA-04), reason "restaurant closed before answering". 3. The customer is told (MSG-04 wording rule: names the closing). | CAP-01 |
| JRN-06 | Notice to restaurants: 1. The partner team emails every active restaurant, in the first week after signing. 2. Announces it in the partner app and phones the 40 largest. 3. Records each restaurant's email delivered and chases bounces. 4. Operations switches the handling on only when every active restaurant was emailed 14 days earlier. | CAP-07 |
| JRN-07 | Two answers at once: 1. The restaurant taps accept at the deadline as the clock cancels. 2. One wins. 3. The other sender sees a refusal (MSG-07 or MSG-08); the customer sees only the winner's status. | CAP-03 |
| JRN-08 | Order while closed: 1. Customer orders at 23:45. 2. The order is declined at once with the reason "restaurant closed" (STA-03). 3. The customer is told the restaurant is closed and when it opens (MSG-05). | CAP-01, CAP-04 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-20 | Hours unreadable (error) | Standard deadline; operations told | A clock must never start from a guess nobody sees |
| REQ-25 | Order never reached the restaurant (unavailable) | Cancelled at Tiffin's limit, not counted against the restaurant | A lost event must not blame the restaurant or leave the customer without an answer |
| REQ-04 | Restart, lost event or start with waiting orders (partial) | Deadlines survive; orders past deadline cancelled within 30 seconds | A restart at dinner must not lose every waiting order |
| REQ-01 | Waiting (CAP-01) | Bound: 9 minutes after placement, then the cancel | Waiting has its own state and ends |
| REQ-21 | Automatic cancel fails (error, CAP-02) | Top of support's list, "needs an answer now" | OBJ-01 still holds with a person |
| REQ-05 | Waiting (CAP-02) | Bound: 30 seconds after the deadline | Leaves 30 seconds before the 10-minute line |
| REQ-06 | Unauthorized stop; partial stop | Only operations; one restaurant or all | A wrong cancel must be stoppable |
| REQ-08 | Repeat or unauthorized answer | One wins, other refused | OBJ-02 |
| REQ-09 | Cancel after accept | Refused | A charged order never shows cancelled |
| REQ-12 | Message fails, duplicates (error, partial, repeat) | One per answer, retried, status true | "Sent twice or not at all" |
| REQ-10 | Waiting (CAP-04) | Status true; ends at the final answer, never later than 10 minutes while the automatic cancel is on; while it is off for the restaurant the wait stays and the order is in support's list (PDC-34) | OBJ-03; the accepted gap in OBJ-01 for a restaurant with the cancel off |
| REQ-13 | Empty; waiting | MSG-10; list within 15 seconds | Support at dinner must see a true list |
| REQ-22 | List stale (unavailable, partial) | Says since when | A stale list is worse than none |
| REQ-14 | Unauthorized; cancel before the deadline | Only support on shift; no cancel before the deadline | Accepting charges a customer; a status must stay true |
| REQ-15 | Already answered; two people (error, repeat) | Refused with the order's state | Two people phoning one restaurant |
| REQ-16 | Waiting (CAP-06) | At 3 and 6 minutes after receipt, at most two | Not a flood on a busy tablet |
| REQ-18 | Email bounces (error, unavailable, partial) | Chased until delivered and logged; no start for that restaurant before 14 days after delivery | Partner agreement P4 |
| REQ-24 | Waiting 14 days; restaurant not reached by go-live | Handling starts only after 14 days for every restaurant; go-live waits for the last one, never starting a restaurant with the cancel off | No restaurant is held to a rule it was not told |
| REQ-23 | Order while closed (CAP-01 empty) | Answered at once; reported apart | No order is left without an answer |

CAP-06's remaining paths: a reminder the tablet misses changes nothing, because the clock and support still answer (n/a), no unauthorized actor, no repeat beyond REQ-16. CAP-07 empty and repeat: n/a, every restaurant is emailed once; a resend on correction is the partner team's own.

## contracts

No new boundary is written in the product lane. The logical operations are in the requirements (REQ-05 cancel, REQ-08 one winner, REQ-11 tell the customer, REQ-13 list). Where each lands, and whether a boundary between services is crossed, is for the impact map and the contract lane.

## nfr

- **Security:** only support on shift answers for a restaurant (REQ-14); only operations switches the automatic cancel (REQ-06); a refused action is recorded.
- **Reliability:** deadlines survive a restart (REQ-04); one winner per order (REQ-08, REQ-09); a failed cancel falls to support (REQ-21).
- **Performance:** cancel within 30 seconds of the deadline (REQ-05); customer told within 60 seconds (REQ-11); list within 15 seconds (REQ-13); stop within 1 minute (REQ-06).
- **Observability:** the weekly count from placed, receipt and answer times (REQ-02); orders cancelled by the clock (per reason), by support, and by restaurant counted per week; orders cancelled with an unreadable-hours flag listed (REQ-20); orders placed while closed reported apart (REQ-23).
- **Privacy:** the customer's message is a service message, not marketing (the context). The record keeps who and why for 3 years (privacy notice R1, R3), including the name of the restaurant person who phoned an answer (the Legal Adviser's condition, PDC-21). Support's list shows the order, restaurant, age and time left, and no customer name (PDC-04, exposure).
- **Migration/compatibility:** orders waiting when the handling starts keep their placed time and get a deadline; any already past its deadline is cancelled within 30 seconds of the start, the same rule as a restart (REQ-04).
- **Rollback:** operations switches the automatic cancel off (REQ-06); the orders of that restaurant then wait for support and count in the measure (PDC-34); the reminder (REQ-16) and the status wording can be left unchanged.
- **Operations:** the 8-minute, 9-minute and 10-minute values and the reminder times are settings changed by operations (the context: changing a setting in production is their job).

Untrusted inputs: support's free note on a reason (stored in the record; shown as plain text, never as markup, and limited to 200 characters; PDC-10); the name of the restaurant person who phoned (same handling); a restaurant's opening-hours text (read; unreadable gets REQ-20; PDC-11). Data flows: who changed a status and why, to the order record, kept 3 years, seen by support and operations (PDC-05); each order's placed, receipt and final-answer time, to the weekly count, seen by product, support and operations (PDC-06); the customer's message, to the customer only, within the app status and, only if one exists today, a message channel (PDC-12); the email notice log, to the store we run, seen by the partner team and legal, kept 3 years (PDC-29); each cancel against its restaurant, with its reason, seen by the partner team and operations, kept 3 years (PDC-30); the name of the restaurant person who phoned an answer, in the order record, seen by support and operations, kept 3 years (PDC-31).

## constraints

Budget: 4 weeks, by 31 March 2027 for the targets (PDC-01, "How many weeks is getting every new order a final answer worth?"). If the work needs more, scope is cut (SCP-05 first), never the goal. Hard limits: the restaurant's 8 minutes run from receipt (partner agreement P2); 14 days' written notice before the handling changes, by email (P4); no charge before acceptance (customer terms C2); no promised delivery time (C3).

## non-goals

**Won't:**
- Payments and refunds: nothing is charged before acceptance, so no money moves for an unanswered order.
- Choosing or assigning a courier: not needed for an answer; the answer only decides whether a pickup happens.
- Menus and prices: not part of getting an answer.
- Ratings: not part of getting an answer.
- Anything after the restaurant starts cooking: the answer is final by then.

**Later:**
- A review of the listing of restaurants with repeated unanswered orders: a separate rule with the partner team; this item only keeps the record.
- A promised delivery time shown to the customer: we do not promise a time we cannot keep.
- Sending an unanswered order to another restaurant: a different job with its own customer promise.

Adjacent live-PRD lines: none; no live PRD touches this initiative. **Discovered, brought in:** an order placed while the restaurant is closed is answered at once (REQ-23, PDC-15). **Discovered, brought in:** the record of when the restaurant first received an order, set once (REQ-02, PDC-35). **Discovered, cut:** a customer's own cancel of a waiting order: this item does not add or change it; whatever the customer can do today, if it ends the waiting order, is one of the answers under the one-winner rule (REQ-08, PDC-18). The waiting message does not say that Tiffin cancels (PDC-22); a later release may add that sentence once the customer terms allow it.

## assumptions

| ASM | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | Where the customer's charge fires, so a cancel can never follow a charge | none | REQ-08, REQ-09 | The order store guards it (OBJ-02); kill line | Tech Lead, impact (code) | carried: today a cancel is accepted after an accept and no charge code was found, so REQ-09 adds the guard and the impact map finds where the charge fires |
| ASM-02 | Who owns the tablet app and whether it can be changed, which decides the restaurant nudge (SCP-05) | none | REQ-16, REQ-17 | SCP-05 drops out | Tech Lead, impact (code) | carried |
| ASM-03 | Whether a lost new-order event explains today's never-answered orders | observed | REQ-04, REQ-05, REQ-07, REQ-25 | n/a: confirmed; a lost order is cancelled as "did not reach the restaurant" and never counted against the restaurant | Tech Lead, readiness (code) | confirmed |
| ASM-04 | The format and time zone of each restaurant's opening and closing time, so no clock starts when the restaurant is closed | none | REQ-03, REQ-20, REQ-23 | The clock cannot stop at closing; REQ-20 applies to every restaurant | Tech Lead, impact (code) | carried |
| ASM-05 | A way to send the customer a message exists or can be built within the appetite; otherwise the app status is the minimum | assumed | REQ-11, REQ-12 | App status only | Tech Lead, impact (code) | carried |
| ASM-06 | A restaurant that is nudged answers sooner than one that is not | assumed | REQ-16 | The nudge is dropped; the clock still gives the answer. Bet: shown false if fewer than 20% of nudged orders are answered within 2 minutes after a nudge | PM, release (bet) | accepted-risk |
| ASM-07 | Support recording a restaurant's phoned answer counts as the restaurant's own accept or reject (customer terms C1, C2) | observed | REQ-14 | n/a: confirmed with the Legal Adviser's conditions, now REQ-14 | Legal Adviser, readiness (fact) | confirmed |
| ASM-08 | The waiting message may say Tiffin cancels an order the restaurant does not answer, without promising a time (customer terms C3) | observed | REQ-10, MSG-01 | n/a: confirmed on condition; the first release does not use the sentence (PDC-22) | Legal Adviser, readiness (fact) | confirmed |
| ASM-09 | The 8 minutes (partner agreement P2, "of receiving it") may be counted from the placed time | observed | REQ-01, REQ-05 | Refuted: the 8 minutes run from receipt (PDC-28) | Legal Adviser, readiness (fact) | refuted |
| ASM-10 | Announcement in the partner app plus an email, with phone for the 40 largest, is written notice under partner agreement P4 | observed | REQ-18 | n/a: confirmed in part: the email is the notice (REQ-18) | Legal Adviser, readiness (fact) | confirmed |
| ASM-11 | The partner team can notify every active restaurant, phone the 40 largest, and have it logged within the time before go-live | none | REQ-18, REQ-24 | Go-live moves later and 31 March 2027 is at risk | Partner team lead, brought by the PRD gate (fact) | overridden: the PM decides without the partner team's answer; if it cannot notify every restaurant in time, go-live waits for the last 14 days (REQ-24) and 31 March 2027 is at risk; the partner team lead's answer, when it comes, may only move the date |
| ASM-12 | The time the restaurant received an order is recorded today | observed | REQ-01, REQ-02, REQ-05, REQ-25 | n/a: refuted by the Tech Lead's code check (PDC-32): only the placed time is kept, so this item adds the receipt time, set once at first receipt (PDC-35) | Tech Lead, readiness (code) | refuted |
| ASM-13 | Showing the restaurant Tiffin's own earlier time limit (9 minutes after placement), with no penalty, does not hold it to less than 8 minutes of receiving the order (partner agreement P2) | observed | REQ-01, REQ-05, REQ-07, REQ-16, REQ-19, MSG-06, MSG-09 | n/a: confirmed with the Legal Adviser's conditions (PDC-33), now in REQ-07, REQ-16, REQ-19 and MSG-06; residual risk: the agreement never defines "a reasonable time", so a restaurant could argue otherwise | Legal Adviser, readiness (fact) | confirmed |

ASM-01 is a kill assumption: if a cancel can follow a charge the shape fails (kill line). Closes: ASM-03 by the Tech Lead from the code (the new-order event is published once without retry and held in memory, so it can be lost; the bus may be a stub and production may run a real broker). ASM-07, ASM-08, ASM-09 and ASM-10 by the Legal Adviser from the customer terms and the partner agreement. ASM-11: the Business Owner could not confirm it from the business graph; the partner team lead brings the answer. ASM-12 and ASM-13 were raised by the clock decision (PDC-28): ASM-12 refuted by the Tech Lead from the code (only the placed time is kept; PDC-32), ASM-13 confirmed by the Legal Adviser from partner agreement v3.0 P2, P3 and P4 (PDC-33); a counsel-approved reading of "a reasonable time" would firm it up.

## decisions

| PDC | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Appetite | 4 weeks; 6 weeks | 4 weeks | The intake states it; cut scope, never the goal | outline, "How many weeks is getting every new order a final answer worth?" |
| PDC-02 | What the item takes on | in SCP-01 to SCP-06, nudge may flex; only cancel and status | SCP-01 to SCP-06 | Every line serves the 10-minute goal | outline, "What does this item take on, what is out, and what waits?" |
| PDC-03 | Shape | answer clock; support-led; restaurant alerts only; no build | answer clock | Only it guarantees a final answer without a person | outline, "Which shape gets every new order a final answer?" |
| PDC-04 | Exposures | all four accepted; status and record only; record and list only | all accepted; the list shows no customer name | Customers must be told; support must see which restaurant to phone, not who ordered | outline, "What may people see or receive that they did not enter, and what is kept?" |
| PDC-05 | Data flow: who changed a status and why | n/a | accepted, 3 years | privacy notice R1, R3 | outline, "What may people see or receive that they did not enter, and what is kept?" |
| PDC-06 | Data flow: placed, receipt and answer times to the weekly count | n/a | accepted | Needed to count the success measure | outline, "What counts as success, what must not get worse, and what would show the shape wrong?" |
| PDC-07 | A fourth status | add; add but defer dependency-lost; show cancel as declined | add cancelled-no-answer, shown apart from declined | Customer terms C3: each status true when shown | outline, "What are the order's states, who moves each, and which stages are in scope?" |
| PDC-08 | Lifecycle | create, change, dependency-lost in; retire out | as listed | After cooking is out of scope | outline, "What are the order's states, who moves each, and which stages are in scope?" |
| PDC-09 | Success, guardrail, kill line | those numbers; success only | those numbers | A wrong cancel hurts quietly and needs a stop | outline, "What counts as success, what must not get worse, and what would show the shape wrong?" |
| PDC-10 | Support's free note | none; plain text up to 200 characters | plain text up to 200 characters | Needed to say why; safe as text | write-prd, user-visible |
| PDC-11 | Opening-hours text | trust; treat unreadable as standard | unreadable gets the standard deadline | A guess nobody sees must not start a clock | write-prd, user-visible |
| PDC-12 | Customer message channel | app status; app status plus a message channel | app status only; a channel only if one exists today | It keeps the budget and the objective's "told" line; cheap to change later | readiness, "The customer message channel beyond the app status" |
| PDC-13 | Near closing | deadline is closing time; the full limit regardless | closing time | A restaurant cannot answer after it has closed, and 10 minutes still holds | write-prd, scope |
| PDC-14 | Counting orders placed near closing | count; exclude | count: every order placed in opening hours is in the 10-minute measure | Excluding them would hide the dinner-end orders | write-prd, scope |
| PDC-15 | Orders placed while the restaurant is closed | bring in; later; cut | bring in: declined at once, reported apart (REQ-23) | Every order needs a true answer; the cost is one message and one report line | readiness, "Orders placed while the restaurant is closed" |
| PDC-16 | When the 14-day notice starts | first week after signing, in parallel; only when the build is done; move the target date | first week after signing, no later than 17 February 2027; go-live planned for 3 March 2027 and waiting for the last restaurant's 14 days (REQ-24) | The only option that keeps the 14-day promise and aims at four live weeks before 31 March 2027; a restaurant not reached moves go-live (the Product Lead's route, after readiness round 2) | readiness, "When the 14-day restaurant notice must start" |
| PDC-17 | What a support cancel before the deadline makes of the order | accept or reject only before the deadline; a fifth status; keep STA-04 with vaguer words | accept or reject only; cancel at or after the deadline | Keeps four statuses, each true when shown | readiness, "What a support cancel before the deadline makes of the order" |
| PDC-18 | A customer cancelling their own waiting order | cut; later; bring in | cut: not added or changed; whatever exists is one of the answers under the one-winner rule | The first release is full at 4 weeks | readiness, "A customer cancelling their own waiting order" |
| PDC-19 | Where the charge fires (ASM-01) | confirmed; refuted; carried | carried to the impact map, Tech Lead, if false the order store guards it | The Tech Lead's code check found a cancel can follow an accept and no charge code; the build adds the guard | readiness, "Where the customer's charge fires" |
| PDC-20 | Lost new-order events (ASM-03) | confirmed; refuted; carried | confirmed: events can be lost | The Tech Lead's code check; adds the reason "the order did not reach the restaurant" (REQ-25, REQ-07) | readiness, "Whether lost new-order events explain today's unanswered orders" |
| PDC-21 | Support recording a phoned answer (ASM-07) | confirmed; refuted | confirmed with conditions, now in REQ-14 | The Legal Adviser's reading of customer terms C1 and C2 | readiness, "Support recording a restaurant's phoned answer" |
| PDC-22 | What the waiting message says (ASM-08) | confirmed; refuted | confirmed; the first release uses wording that says nothing about cancelling (MSG-01) | The cancel sentence is allowed only if Tiffin always cancels and tells, and the CEO decides customer promises; the cancel can be switched off (REQ-06), so the message must be true either way | readiness, "What the waiting message may say" |
| PDC-23 | Counting the 8 minutes from placement (ASM-09) | confirmed; refuted | refuted: the restaurant's 8 minutes run from receipt | The Legal Adviser's reading of partner agreement P2 | readiness, "Counting the 8 minutes from the placed time" |
| PDC-24 | Announcement and email as written notice (ASM-10) | confirmed; refuted | confirmed with conditions: the email is the notice | The Legal Adviser's reading of partner agreement P4 | readiness, "Whether the announcement and email are written notice" |
| PDC-25 | The partner team's capacity (ASM-11) | confirmed; refuted | overridden by the PM at promote: the partner team lead brings the answer; a no moves go-live | The Business Owner could not confirm it from the business graph | readiness, "Whether the partner team can notify every restaurant in time" |
| PDC-26 | Three code facts nothing rests on (ASM-02, ASM-04, ASM-05) | confirmed; refuted; carried | carried to the impact map, Tech Lead, each with its default | None changes the shape; carrying costs no wait | readiness, "Three code facts no decision rests on: carry them" |
| PDC-27 | The nudge (ASM-06) | accept the bet; drop the nudge | accept the bet, shown false by fewer than 20% of nudged orders answered within 2 minutes after a nudge, at release | The nudge may flex and the clock answers anyway | readiness, "Does the restaurant nudge stay in on a bet" |
| PDC-28 | The answer clock's start | from placement; from receipt with Tiffin's own limit of 9 minutes after placement; from receipt only | the earliest of 8 minutes after receipt, 9 minutes after placement and closing time; only a missed 8 minutes after receipt counts against the restaurant | The restaurant is held to nothing that runs from placement (P2); the customer's 10 minutes still hold, with 30 seconds for the cancel; raises ASM-12, ASM-13, the receipt time in the record, the reasons in REQ-05 and the notice wording (REQ-19) | readiness, "Counting the 8 minutes from the placed time" |
| PDC-29 | Data flow: the email notice log | n/a | to the store we run, seen by the partner team and legal, 3 years | Legal condition: the email is logged for every partner; it is the proof of the notice | readiness, "Whether the announcement and email are written notice" |
| PDC-30 | Data flow: each cancel kept against its restaurant | n/a | to the order record, with reason, seen by the partner team and operations, 3 years | The later review of repeated unanswered orders needs the count; no penalty now (REQ-07) | readiness, "Whether lost new-order events explain today's unanswered orders" |
| PDC-31 | Data flow: the name of the restaurant person who phoned | n/a | to the order record, seen by support and operations, 3 years | Legal condition: the record notes who at the restaurant said it, when, by phone | readiness, "Support recording a restaurant's phoned answer" |
| PDC-32 | The receipt time is recorded today (ASM-12) | confirmed; refuted | refuted: only the placed time is kept | The Tech Lead's code check; the clock decision (PDC-28) needs a receipt time | readiness, "Is the time the restaurant received an order recorded today" |
| PDC-33 | Showing the restaurant Tiffin's own 9-minute limit (ASM-13) | confirmed; refuted | confirmed with conditions: only a missed 8 minutes from receipt counts as unanswered; say "an order cancelled at Tiffin's limit is not counted against you", never a general "no penalty"; the tablet shows the cancel time that really applies; the 14-day notice precedes the automatic cancel | The Legal Adviser's reading of partner agreement P2, P3 and P4 | readiness, "May the restaurant be shown Tiffin's own 9-minute limit" |
| PDC-34 | What an order does while the automatic cancel is off | accept; bring inside; remove the unreached-restaurant start | accept for operations' emergency stop only: its orders stay in the 10-minute measure and in support's list marked "needs an answer now"; the waiting ends at the final answer or stays while the stop lasts; the 10-minute line is not guaranteed for those restaurants while it lasts. The start of a restaurant not reached by go-live with the cancel off is removed: go-live waits, as PDC-16 already decided (the Product Lead's route); Q17's answer A covers only the stop and the measure, not this removal, and it is recorded here as the paper owner's own scope choice because it leaves only an emergency stop outside the line | Keeps the stop operations has; keeps the measure honest; bringing it inside would put the line on the 8 people who cannot keep up | readiness, "What an order does when the automatic cancel is off" |
| PDC-35 | Does this item add the restaurant's receipt time | bring in; cut | bring in: the order keeps the time the restaurant first received it, set once and never moved by a retry; the 8 minutes, the reminders and the count against the restaurant run from it | The partner agreement and the Legal Adviser's conditions rest on receipt; the cost is one field set once, sized by the impact map against the 4 weeks | readiness, "Does this item add the restaurant's receipt time" |
| PDC-36 | Which candidate is promoted | candidate 1; revise candidate 1 first | candidate 1: it is the only candidate, readiness handed it over in round 3 with no material finding, the red team found no rival, and the two should-fix findings (REQ-24's wording, bare question numbers in ASM-12, ASM-13 and PDC-34) are folded here | The red team's record leaves one candidate; another round would settle nothing new | promote, "Which candidate do you promote" |
| PDC-37 | The partner team's capacity (ASM-11), the owner's packet answer (Q1) | confirmed; refuted; overridden | overridden (C), decided by the PM as owner with no partner team answer (the Business Owner could not confirm it, MAN-3366): the PRD stands as written; if the partner team cannot notify every restaurant in time, go-live waits for the last restaurant's 14 days and the notice is never shortened (REQ-24); 31 March 2027 is then at risk; the partner team lead's answer, when it comes, may only move the date | The PRD is not held for an answer nobody on the team can give; the cost of a no is a later date, never a shorter notice | decision packet Q1, answered by the owner |
| PDC-38 | The cost of promoting candidate 1 as it stands (Q2) | accept, the fold closes both wording findings; name them as open in the PRD | accept (A), decided by the PM as owner: the two findings were wording only (REQ-24 names the partner team lead, question numbers written with their question) and are closed in this fold; nothing about the build changes | A callout would add text about wording, not the product | decision packet Q2, answered by the owner |
| PDC-39 | Whether the guardrail catches the harm of cancelling orders automatically (Q3) | accept as written; add a weekly count of automatic cancels later reversed by support | accept as written (A), decided by the PM as owner: the kill line names the worst harm (a charged order shown as cancelled), operations can stop the automatic cancel within 1 minute (REQ-06), and the accept rate and support contacts show the rest; a reversed-cancel count waits for a later initiative | A new measure and report line is outside what the release needs | decision packet Q3, answered by the owner |

**Challenge**: C1 asked, PDC-03 (job stated without the console; shapes weighed); C2 settled (brief); C3 asked, PDC-03; C4 asked, PDC-04; C5 settled (no live PRDs); C6 asked, PDC-06; C7 asked, PDC-06; C8 asked, PDC-07; C9 asked, PDC-07; C10 asked, PDC-01; C11 settled (brief); C12 asked, PDC-02.

## seams

Customers: see status and messages. Restaurant staff: answer on the tablet and are told when Tiffin or support answers. Support: owns the list and the answers they give. Operations: owns the settings and the stop switch. Partner team: owns the notice. Tiffin's clock: owns the cancel. No repository is named in the product lane.

## open-questions

None. The three questions of the first round are settled: orders placed while closed (brought in, REQ-23, PDC-15), the notice start date (REQ-24, PDC-16) and the customer message channel (app status only, PDC-12). Spec would not guess a user-visible outcome.

## states

| STA | State | Meaning | Mover | Settled by |
|---|---|---|---|---|
| STA-01 | waiting | The restaurant has not answered yet; nothing is charged | Entered when the order is placed; left by the restaurant, support or Tiffin's clock | brief |
| STA-02 | accepted | The restaurant said yes, itself or by phone to support; the customer is charged | The restaurant, or support recording the restaurant's phoned yes | brief |
| STA-03 | declined | The restaurant did not take the order: it said no (itself or by phone to support), or it was closed when the order was placed; nothing is charged; the reason is kept | The restaurant, support recording a phoned no, or Tiffin at once for a closed restaurant | PDC-17 |
| STA-04 | cancelled-no-answer | Nobody gave a final answer by the order's deadline and Tiffin or support cancelled it; nothing is charged; the reason is kept | Tiffin's clock, or support at or after the deadline | PDC-07 |

Lifecycle of the order: create in (REQ-01, REQ-23); change in (REQ-05, REQ-14); retire out (after cooking starts is out of scope); dependency lost in (REQ-04, REQ-20, REQ-25: the restaurant or its tablet is unavailable, the clock still runs).

## messages

| MSG | When | What it tells | REQ |
|---|---|---|---|
| MSG-01 | The order is waiting, whether or not the automatic cancel is on | "Waiting for <restaurant> to accept. You have not been charged. We will tell you as soon as there is an answer." No delivery time, no promise to cancel | REQ-10 |
| MSG-02 | Accepted | "<Restaurant> accepted your order. You are charged now." No delivery time | REQ-11 |
| MSG-03 | Declined | "<Restaurant> could not take your order. You have not been charged. You can order from another restaurant." | REQ-11 |
| MSG-04 | Cancelled, no answer | "We did not get an answer from <restaurant> in time, so we cancelled your order. You have not been charged. You can order again or choose another restaurant." Wording rule: names the closing when the reason is closing | REQ-11 |
| MSG-05 | Order placed while closed | "<Restaurant> is closed. We have not placed your order and you have not been charged. It opens at <time>." | REQ-23 |
| MSG-06 | Restaurant's tablet: Tiffin or support answered for it | Names the order, who answered, and why; says the order can no longer be changed; for Tiffin's time limit or an order that did not reach it, says "an order cancelled at Tiffin's limit is not counted against you" (never a general "no penalty"); shows the cancel time that really applies | REQ-17 |
| MSG-07 | Restaurant tries to answer a cancelled order | "This order was cancelled at <time> because no answer came in time. It cannot be accepted." | REQ-17 |
| MSG-08 | Anyone tries to answer an already-answered order | "This order was already <accepted/declined/cancelled> at <time>. Nothing changed." | REQ-15 |
| MSG-09 | Reminder to the restaurant | "New order waiting <n> minutes: accept or decline before <time>." (the time is the order's deadline) | REQ-16 |
| MSG-10 | Support's list is empty | "No orders are waiting." | REQ-13 |
| MSG-11 | Support's list is stale | "This list was last updated at <time>. Refresh or tell operations." | REQ-22 |
| MSG-12 | Operations is told a restaurant's hours cannot be read | "The opening hours of <restaurant> cannot be read. Its orders use the standard deadline. Correct the hours." | REQ-20 |
| MSG-13 | Support's list marks an order Tiffin could not cancel | "Needs an answer now: <Tiffin could not cancel this order / the automatic cancel is off for this restaurant>. Phone <restaurant>, or cancel it at or after <time>." | REQ-21, REQ-06 |
| MSG-14 | Someone other than operations tries to switch the automatic cancel | "Only operations can switch the automatic cancel. Ask operations on call." | REQ-06 |
| MSG-15 | Someone other than support on shift tries to answer for a restaurant | "Only support on shift can answer for a restaurant. Ask support." | REQ-14 |
| MSG-16 | Someone tries to cancel an accepted order | "This order was accepted at <time> and can no longer be cancelled." | REQ-09 |
| MSG-17 | Support tries to cancel before the deadline | "This order cannot be cancelled before <time>. If the restaurant phoned that it cannot take it, reject it." | REQ-14 |

## manifest

```json
{
  "review": {
    "cycle": 2,
    "status": "resolved",
    "entries": [
      {"q": "Q2", "from": "review unowned-con Q19-A", "answer": "A — Accept; the fold closes both wording findings"},
      {"q": "Q3", "from": "review guardrail-fit success", "answer": "A — Accept as written"}
    ],
    "comments": ["Q1 (ASM-11) answered C, overridden by the PM as owner: the Business Owner could not confirm it (MAN-3366); a no only moves go-live. The fold applies it.", "Sweep notes: ASM-01, ASM-02, ASM-04 and ASM-05 are carried to the impact map for the Tech Lead."]
  },
  "id": "INIT-TIF-005",
  "supersedes": null,
  "read": ["docs/outline/INIT-TIF-005.md", ".prayog/service-catalog-drivestream-lab.yaml", "docs/readiness/INIT-TIF-005/questions.md", "docs/readiness/INIT-TIF-005/report.md", "docs/readiness/INIT-TIF-005/decisions.md"],
  "outline_questions": ["Q1", "Q2", "Q3", "Q4", "Q5", "Q6"],
  "objective": {
    "outcome": "A customer knows soon after ordering whether their food is coming, also at dinner time: every order has a final answer within 10 minutes of being placed.",
    "measure": "Share of orders still unanswered 10 minutes after placement, under 0.5% by 31 March 2027 (2% today), and support contacts about an unanswered order under 1 per 100 orders (2.5 today)",
    "must_hold": [
      {"id": "OBJ-01", "line": "Every order has a final answer (restaurant accept, restaurant reject, or Tiffin cancel) by 10 minutes after it was placed, given by the restaurant, by support or by Tiffin"},
      {"id": "OBJ-02", "line": "A customer is charged only for an order the restaurant accepted: a charged order never shows as cancelled and a cancelled order is never charged"},
      {"id": "OBJ-03", "line": "Every status shown to the customer is true when shown, and no delivery time is promised that cannot be kept"},
      {"id": "OBJ-04", "line": "Restaurants get 14 days' written notice before the handling changes, and a first unanswered order in a calendar week carries no penalty"},
      {"id": "OBJ-05", "line": "Every change of an order's status keeps who made it and why"},
      {"id": "OBJ-06", "line": "Contribution stays at Rs 25 or more per order"}
    ],
    "first_release_must": ["SCP-01", "SCP-02", "SCP-03", "SCP-04", "SCP-06"],
    "may_flex": ["SCP-05"],
    "serves": {
      "programme": "Tiffin's goal this year is reliability: every order gets an answer and arrives as promised, while contribution stays at Rs 25 or more per order.",
      "jobs": ["get-a-final-answer"]
    }
  },
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01", "JRN-02", "JRN-05", "JRN-08"], "scope": ["SCP-01"]},
      {"id": "CAP-02", "journeys": ["JRN-02"], "scope": ["SCP-02"]},
      {"id": "CAP-03", "journeys": ["JRN-07"], "scope": ["SCP-01", "SCP-02"]},
      {"id": "CAP-04", "journeys": ["JRN-01", "JRN-02", "JRN-04", "JRN-08"], "scope": ["SCP-03"]},
      {"id": "CAP-05", "journeys": ["JRN-03"], "scope": ["SCP-04"]},
      {"id": "CAP-06", "journeys": ["JRN-02", "JRN-03"], "scope": ["SCP-05"]},
      {"id": "CAP-07", "journeys": ["JRN-06"], "scope": ["SCP-06"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "test with a clock; dinner-load run", "journeys": ["JRN-01", "JRN-02"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "inspection of the record; weekly count reproduced by hand", "journeys": ["JRN-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "test: orders at 23:25 and 23:29", "journeys": ["JRN-05"]},
      {"id": "REQ-04", "cap": "CAP-01", "evidence": "restart test during a dinner-load run; start test with orders waiting", "journeys": ["JRN-02"]},
      {"id": "REQ-25", "cap": "CAP-01", "evidence": "test with the tablet cut off", "journeys": ["JRN-02"]},
      {"id": "REQ-23", "cap": "CAP-01", "evidence": "test at 23:45 and before opening; report line inspected", "journeys": ["JRN-08"]},
      {"id": "REQ-20", "cap": "CAP-01", "evidence": "test with a malformed hours value", "journeys": ["JRN-01"]},
      {"id": "REQ-05", "cap": "CAP-02", "evidence": "test with a clock; record inspected for each reason", "journeys": ["JRN-02"]},
      {"id": "REQ-21", "cap": "CAP-02", "evidence": "fault-injection test", "journeys": ["JRN-02"]},
      {"id": "REQ-06", "cap": "CAP-02", "evidence": "run on the target: switch off and on; refusal for another role", "journeys": ["JRN-02"]},
      {"id": "REQ-07", "cap": "CAP-02", "evidence": "inspection; partner team confirms", "journeys": ["JRN-02"]},
      {"id": "REQ-08", "cap": "CAP-03", "evidence": "concurrency test of 1,000 pairs", "journeys": ["JRN-07"]},
      {"id": "REQ-09", "cap": "CAP-03", "evidence": "test of every pair of states; charge ledger reconciled", "journeys": ["JRN-07"]},
      {"id": "REQ-10", "cap": "CAP-04", "evidence": "screenshot test with the cancel on and off; wording review by legal", "journeys": ["JRN-01", "JRN-02"]},
      {"id": "REQ-11", "cap": "CAP-04", "evidence": "test per status; message log", "journeys": ["JRN-01", "JRN-02", "JRN-04"]},
      {"id": "REQ-12", "cap": "CAP-04", "evidence": "test with forced failure and duplicate", "journeys": ["JRN-02"]},
      {"id": "REQ-13", "cap": "CAP-05", "evidence": "observation at dinner; list compared with the record", "journeys": ["JRN-03"]},
      {"id": "REQ-14", "cap": "CAP-05", "evidence": "test per action; record inspected", "journeys": ["JRN-03"]},
      {"id": "REQ-15", "cap": "CAP-05", "evidence": "concurrency test", "journeys": ["JRN-03", "JRN-07"]},
      {"id": "REQ-22", "cap": "CAP-05", "evidence": "test with the feed cut", "journeys": ["JRN-03"]},
      {"id": "REQ-16", "cap": "CAP-06", "evidence": "run on the target", "journeys": ["JRN-02"]},
      {"id": "REQ-17", "cap": "CAP-06", "evidence": "test", "journeys": ["JRN-02", "JRN-03"]},
      {"id": "REQ-18", "cap": "CAP-07", "evidence": "notice log inspected for every active restaurant; partner team's list of the 40", "journeys": ["JRN-06"]},
      {"id": "REQ-19", "cap": "CAP-07", "evidence": "wording review by legal and the partner team; notices clause checked", "journeys": ["JRN-06"]},
      {"id": "REQ-24", "cap": "CAP-07", "evidence": "dates checked against the notice log", "journeys": ["JRN-06"]}
    ],
    "journeys": ["JRN-01", "JRN-02", "JRN-03", "JRN-04", "JRN-05", "JRN-06", "JRN-07", "JRN-08"],
    "contracts": [],
    "open_questions": [],
    "states": [
      {"id": "STA-01", "name": "waiting", "meaning": "The restaurant has not answered yet; nothing is charged", "mover": "Entered when the order is placed; left by the restaurant, support or Tiffin's clock", "settled_by": "brief"},
      {"id": "STA-02", "name": "accepted", "meaning": "The restaurant said yes, itself or by phone to support; the customer is charged", "mover": "The restaurant, or support recording the restaurant's phoned yes", "settled_by": "brief"},
      {"id": "STA-03", "name": "declined", "meaning": "The restaurant did not take the order: it said no (itself or by phone to support), or it was closed when the order was placed; nothing is charged; the reason is kept", "mover": "The restaurant, support recording a phoned no, or Tiffin at once for a closed restaurant", "decision": "PDC-17"},
      {"id": "STA-04", "name": "cancelled-no-answer", "meaning": "Nobody gave a final answer by the order's deadline and Tiffin or support cancelled it; nothing is charged; the reason is kept", "mover": "Tiffin's clock, or support at or after the deadline", "decision": "PDC-07"}
    ],
    "messages": [
      {"id": "MSG-01", "req": "REQ-10", "text": "Waiting for the restaurant; not charged; we will tell you as soon as there is an answer; no delivery time and no promise to cancel"},
      {"id": "MSG-02", "req": "REQ-11", "text": "The restaurant accepted; you are charged now; no delivery time"},
      {"id": "MSG-03", "req": "REQ-11", "text": "The restaurant could not take your order; not charged; you can order from another restaurant"},
      {"id": "MSG-04", "req": "REQ-11", "text": "We did not get an answer from the restaurant in time so we cancelled; not charged; you can order again or choose another; names the closing when that was the reason"},
      {"id": "MSG-05", "req": "REQ-23", "text": "The restaurant is closed; we have not placed your order; you have not been charged; it opens at the time shown"},
      {"id": "MSG-06", "req": "REQ-17", "text": "Names the order, who answered and why; says it can no longer be changed; for Tiffin's time limit or an order that did not reach it, says an order cancelled at Tiffin's limit is not counted against the restaurant, never a general no penalty; shows the cancel time that really applies"},
      {"id": "MSG-07", "req": "REQ-17", "text": "The order was cancelled at the time shown because no answer came in time; it cannot be accepted"},
      {"id": "MSG-08", "req": "REQ-15", "text": "The order was already accepted, declined or cancelled at the time shown; nothing changed"},
      {"id": "MSG-09", "req": "REQ-16", "text": "A new order has waited some minutes; accept or decline before the order's deadline shown"},
      {"id": "MSG-10", "req": "REQ-13", "text": "No orders are waiting"},
      {"id": "MSG-11", "req": "REQ-22", "text": "The list was last updated at the time shown; refresh or tell operations"},
      {"id": "MSG-12", "req": "REQ-20", "text": "The opening hours of the restaurant cannot be read; its orders use the standard deadline; correct the hours"},
      {"id": "MSG-13", "req": "REQ-21", "text": "Needs an answer now: Tiffin could not cancel this order, or the automatic cancel is off for this restaurant; phone the restaurant or cancel it at or after the time shown"},
      {"id": "MSG-14", "req": "REQ-06", "text": "Only operations can switch the automatic cancel; ask operations on call"},
      {"id": "MSG-15", "req": "REQ-14", "text": "Only support on shift can answer for a restaurant; ask support"},
      {"id": "MSG-16", "req": "REQ-09", "text": "The order was accepted at the time shown and can no longer be cancelled"},
      {"id": "MSG-17", "req": "REQ-14", "text": "The order cannot be cancelled before the time shown; if the restaurant phoned that it cannot take it, reject it"}
    ]
  },
  "problem": {
    "frequency": "About 2% of orders (about 80 a day, mostly at dinner) are unanswered after 10 minutes; 2.5 per 100 orders bring a support contact about an unanswered order",
    "cost": "Customers wait without knowing and call; those contacts are 28% of all support contacts at about Rs 6 each per order; restaurants fear blame",
    "source": "03-goals-and-numbers.md and support's tally, last quarter, as the intake's context states",
    "evidence": "observed",
    "workaround": "Support spots the order in the console and phones the restaurant; at dinner they cannot keep up"
  },
  "budget": {"weeks": 4, "by": "31 March 2027, the targets' year end", "decision": "PDC-01"},
  "scope": {
    "phase": 1,
    "in": [
      {"id": "SCP-01", "what": "Every new order has an answer deadline and ends with one final answer (accept, reject or Tiffin cancel) by 10 minutes after it was placed"},
      {"id": "SCP-02", "what": "When the restaurant has not answered in its 8 minutes, Tiffin cancels the order and records who did it and why"},
      {"id": "SCP-03", "what": "The customer sees a true status while waiting and is told when there is an answer, including a Tiffin cancel"},
      {"id": "SCP-04", "what": "Support sees orders running out of time, most urgent first, and can accept, reject or cancel for the restaurant"},
      {"id": "SCP-05", "what": "The restaurant is nudged while an order waits, before its 8 minutes run out"},
      {"id": "SCP-06", "what": "Restaurants are told 14 days before the new handling starts"}
    ],
    "wont": [
      {"what": "Payments and refunds", "why": "Nothing is charged before acceptance, so no money moves for an unanswered order"},
      {"what": "Choosing or assigning a courier", "why": "Not needed for an answer; the answer only decides whether a pickup happens"},
      {"what": "Menus and prices", "why": "Not part of getting an answer"},
      {"what": "Ratings", "why": "Not part of getting an answer"},
      {"what": "Anything after the restaurant starts cooking", "why": "The answer is final by then"}
    ],
    "later": [
      {"what": "A review of the listing of restaurants with repeated unanswered orders", "why": "A separate rule with the partner team; this item only keeps the record"},
      {"what": "A promised delivery time shown to the customer", "why": "We do not promise a time we cannot keep"},
      {"what": "Sending an unanswered order to another restaurant", "why": "A different job with its own customer promise"}
    ],
    "discovered": [
      {"what": "Refusing or answering an order placed while the restaurant is closed", "choice": "bring-in", "decision": "PDC-15"},
      {"what": "A customer cancelling their own waiting order", "choice": "cut", "decision": "PDC-18"},
      {"what": "Recording when the restaurant first received an order", "choice": "bring-in", "decision": "PDC-35"}
    ]
  },
  "lifecycle": {"entity": "order", "stages": {
    "create": {"scope": "in", "decision": "PDC-08"},
    "change": {"scope": "in", "decision": "PDC-08"},
    "retire": {"scope": "out", "why": "What happens after cooking starts is out of scope", "decision": "PDC-08"},
    "dependency-lost": {"scope": "in", "decision": "PDC-08"}
  }},
  "negative_paths": {
    "CAP-01": {"error": "REQ-20", "empty": "REQ-23", "unavailable": "REQ-25", "waiting": {"req": "REQ-01", "bound": "9 minutes after placement"}, "repeat": "REQ-08", "unauthorized": "n/a: the customer takes no action on the clock", "partial": "REQ-04"},
    "CAP-02": {"error": "REQ-21", "empty": "n/a: nothing to cancel when every order is answered", "unavailable": "REQ-06", "waiting": {"req": "REQ-05", "bound": "30 seconds after the deadline"}, "repeat": "REQ-08", "unauthorized": "REQ-06", "partial": "REQ-06"},
    "CAP-03": {"error": "REQ-08", "empty": "n/a: no answer to refuse", "unavailable": "REQ-04", "waiting": "n/a: refusals are immediate", "repeat": "REQ-08", "unauthorized": "REQ-09", "partial": "n/a: one winner or none"},
    "CAP-04": {"error": "REQ-12", "empty": "REQ-23", "unavailable": "REQ-12", "waiting": {"req": "REQ-10", "bound": "10 minutes while the automatic cancel is on"}, "repeat": "REQ-12", "unauthorized": "n/a: customers see only their own orders, unchanged by this item", "partial": "REQ-12"},
    "CAP-05": {"error": "REQ-15", "empty": "REQ-13", "unavailable": "REQ-22", "waiting": {"req": "REQ-13", "bound": "15 seconds"}, "repeat": "REQ-15", "unauthorized": "REQ-14", "partial": "REQ-22"},
    "CAP-06": {"error": "n/a: a missed reminder changes nothing because the clock and support still answer", "empty": "n/a: no reminder when nothing waits", "unavailable": "n/a: an offline tablet is covered by the clock and support", "waiting": {"req": "REQ-16", "bound": "9 minutes after placement"}, "repeat": "REQ-16", "unauthorized": "n/a: no restaurant action added", "partial": "n/a: reminders are independent"},
    "CAP-07": {"error": "REQ-18", "empty": "n/a: every active restaurant is notified", "unavailable": "REQ-18", "waiting": {"req": "REQ-24", "bound": "14 days"}, "repeat": "n/a: a resend on correction is the partner team's own", "unauthorized": "n/a: no restaurant action", "partial": "REQ-24"}
  },
  "success": {
    "counted_by": "actor",
    "counted": "Share of orders still without a final answer from the restaurant, support or Tiffin 10 minutes after placement, and customer contacts to support about an order nobody answered per 100 orders",
    "threshold": "Under 0.5% unanswered and under 1 contact per 100 orders, by 31 March 2027",
    "window": "each calendar week, counted weekly from the order record and support's tally",
    "lands_in": "pm-notes",
    "guardrail": {"counted": "Contribution per order, and the restaurant accept rate", "threshold": "Contribution at Rs 25 or more per order and accept rate not below 94%", "window": "every month"}
  },
  "data_flows": [
    {"data": "Who changed an order's status and why", "from": "support, Tiffin's clock and the restaurant", "to": "the order record, in the store we run, kept 3 years", "who_can_see": "support and operations", "retention": "3 years", "basis": "order records kept 3 years (privacy notice R1, R3)", "decision": "PDC-05"},
    {"data": "Each order's placed time, receipt time and final-answer time", "from": "the order record", "to": "the weekly count of unanswered orders", "who_can_see": "product, support and operations", "retention": "3 years with the order record", "basis": "not-personal", "decision": "PDC-06"},
    {"data": "The customer's answer message", "from": "Tiffin", "to": "the customer, in the app status and, only if one exists today, a message channel", "who_can_see": "the customer", "retention": "the message log is kept with the order record, 3 years", "basis": "service message about the customer's own order, not marketing (privacy notice R6)", "decision": "PDC-12"},
    {"data": "The email notice to each restaurant, its address, send time and delivery or bounce", "from": "the partner team", "to": "the notice log, in the store we run", "who_can_see": "the partner team and legal", "retention": "3 years", "basis": "proof of the written notice under partner agreement P4", "decision": "PDC-29"},
    {"data": "Each Tiffin cancel kept against its restaurant, with its reason", "from": "Tiffin's clock", "to": "the order record, in the store we run", "who_can_see": "the partner team and operations", "retention": "3 years with the order record", "basis": "not-personal", "decision": "PDC-30"},
    {"data": "The name of the restaurant person who phoned an answer, the time, and that support entered it", "from": "support", "to": "the order record, in the store we run", "who_can_see": "support and operations", "retention": "3 years with the order record", "basis": "proof of the restaurant's own answer (customer terms C1 and C2), the Legal Adviser's condition", "decision": "PDC-31"}
  ],
  "untrusted_input": [
    {"input": "Support's free note on a reason", "used_where": "stored in the order record and shown to support and operations", "handling": "plain text only, never markup, limited to 200 characters", "decision": "PDC-10"},
    {"input": "The name of the restaurant person who phoned an answer, typed by support", "used_where": "stored in the order record and shown to support and operations", "handling": "plain text only, never markup, limited to 200 characters", "decision": "PDC-10"},
    {"input": "A restaurant's opening and closing hours text", "used_where": "read to set the deadline", "handling": "an unreadable value gets the standard deadline and is reported to operations", "decision": "PDC-11"}
  ],
  "nfr": {"areas": {"security": "specified", "reliability": "specified", "performance": "specified", "observability": "specified", "privacy": "specified", "migration": "specified", "rollback": "specified", "operations": "specified"}},
  "adjacent": [],
  "exposures": [
    {"what": "A message to the customer that their order was answered or cancelled", "who": "the customer, who did not ask for a message", "audience": "same", "basis": "service message about the customer's own order, not marketing (privacy notice R6)", "decision": "PDC-04"},
    {"what": "A notice to the restaurant that Tiffin cancelled its unanswered order", "who": "restaurant staff", "audience": "external", "basis": "not-personal", "decision": "PDC-04"},
    {"what": "The list of orders running out of time, with their restaurants and no customer name", "who": "support staff on shift", "audience": "internal", "basis": "not-personal", "decision": "PDC-04"}
  ],
  "assumptions": [
    {"id": "ASM-01", "from_outline": "Where the customer's charge fires, so a cancel can never follow a charge", "evidence": "none", "kills_shape": true, "kind": "code", "confirm_by": {"who": "tech-lead", "stage": "impact"}, "status": "carried", "status_note": "Carried to the impact map by the PM (readiness: Where the customer's charge fires). The Tech Lead checked the code (MAN-3364): a cancel is accepted after an accept today and no charge code was found, so where the charge fires is unconfirmed; REQ-09 adds the guard and the impact map finds where the charge fires.", "if_false": "A cancel can follow a charge: the order store guards it (OBJ-02)"},
    {"id": "ASM-02", "from_outline": "Who owns the tablet app and whether it can be changed, which decides the restaurant nudge (SCP-05)", "evidence": "none", "kills_shape": false, "kind": "code", "confirm_by": {"who": "tech-lead", "stage": "impact"}, "status": "carried", "status_note": "Carried by the PM (readiness: Three code facts no decision rests on): none changes the shape.", "if_false": "SCP-05 drops out; the clock and support still answer"},
    {"id": "ASM-03", "from_outline": "Whether a lost new-order event explains today's never-answered orders", "evidence": "observed", "kills_shape": false, "kind": "code", "confirm_by": {"who": "tech-lead", "stage": "readiness"}, "status": "confirmed", "status_note": "Confirmed by the Tech Lead from the code (MAN-3364): the new-order event is published once without retry and held in memory, so it can be lost. Caveat: the bus may be a stub and production may run a real broker."},
    {"id": "ASM-04", "from_outline": "The format and time zone of each restaurant's opening and closing time, so no clock starts when the restaurant is closed", "evidence": "none", "kills_shape": false, "kind": "code", "confirm_by": {"who": "tech-lead", "stage": "impact"}, "status": "carried", "status_note": "Carried by the PM (readiness: Three code facts no decision rests on).", "if_false": "The clock cannot stop at closing; REQ-20 applies to every restaurant"},
    {"id": "ASM-05", "from_outline": "A way to send the customer a message exists or can be built within the appetite; otherwise the app status is the minimum", "evidence": "assumed", "kills_shape": false, "kind": "code", "confirm_by": {"who": "tech-lead", "stage": "impact"}, "status": "carried", "status_note": "Carried by the PM (readiness: Three code facts no decision rests on).", "if_false": "App status only"},
    {"id": "ASM-06", "from_outline": "A restaurant that is nudged answers sooner than one that is not", "evidence": "assumed", "kills_shape": false, "kind": "bet", "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "accepted-risk", "status_note": "Accepted by the PM (readiness: Does the restaurant nudge stay in on a bet): the nudge may flex and the clock answers anyway.", "shown_false_by": "fewer than 20% of nudged orders answered within 2 minutes after a nudge"},
    {"id": "ASM-07", "evidence": "observed", "kills_shape": false, "kind": "fact", "confirm_by": {"who": "legal-adviser", "stage": "readiness"}, "status": "confirmed", "status_note": "Confirmed by the Legal Adviser (MAN-3365), customer terms C1 and C2, with conditions now in REQ-14: only a restaurant's actual phoned answer; never for a restaurant that gave none; the record notes who, when, by phone, entered by support."},
    {"id": "ASM-08", "evidence": "observed", "kills_shape": false, "kind": "fact", "confirm_by": {"who": "legal-adviser", "stage": "readiness"}, "status": "confirmed", "status_note": "Confirmed by the Legal Adviser (MAN-3365), customer terms C3, only if Tiffin always cancels and tells for every unanswered order, and the CEO confirms customer promises; the first release does not use the sentence (PDC-22)."},
    {"id": "ASM-09", "evidence": "observed", "kills_shape": false, "kind": "fact", "confirm_by": {"who": "legal-adviser", "stage": "readiness"}, "status": "refuted", "status_note": "Refuted by the Legal Adviser (MAN-3365), partner agreement P2 and P3: the restaurant's 8 minutes run from receipt; Tiffin may count from placement for its own limit and its 10-minute measure. Now PDC-28."},
    {"id": "ASM-10", "evidence": "observed", "kills_shape": false, "kind": "fact", "confirm_by": {"who": "legal-adviser", "stage": "readiness"}, "status": "confirmed", "status_note": "Confirmed by the Legal Adviser (MAN-3365), partner agreement P4, with conditions now in REQ-18 and REQ-24: the email is the notice; the announcement and the phone call do not count; check the agreement's notices clause."},
    {"id": "ASM-11", "evidence": "none", "kills_shape": false, "kind": "fact", "confirm_by": {"who": "business-owner", "stage": "readiness"}, "status": "overridden", "status_note": "The Business Owner could not confirm it from the business graph (MAN-3366). The PM, as owner of the product lane, decides without evidence either way: REQ-24 holds go-live until every restaurant has had its 14 days, so the cost of a no is a later date (31 March 2027 at risk), never a shorter notice. The partner team lead brings the answer by the PRD gate.", "brought_by": "partner team lead, by the PRD gate"},
    {"id": "ASM-12", "evidence": "observed", "kills_shape": false, "kind": "code", "confirm_by": {"who": "tech-lead", "stage": "readiness"}, "status": "refuted", "status_note": "Refuted by the Tech Lead from the code (MAN-3369, tiffin-orders and tiffin-restaurants): only the placed time is stored and no receipt time is carried. The item adds the receipt time, set once at first receipt and surviving a restart (PDC-35).", "raised_by": "readiness Q9"},
    {"id": "ASM-13", "evidence": "observed", "kills_shape": false, "kind": "fact", "confirm_by": {"who": "legal-adviser", "stage": "readiness"}, "status": "confirmed", "status_note": "Confirmed by the Legal Adviser (MAN-3370), partner agreement v3.0 P2, P3 and P4, with conditions now in REQ-07, REQ-16, REQ-19, REQ-24 and MSG-06: only a missed 8 minutes from receipt counts as unanswered; never a general no penalty; the tablet shows the cancel time that really applies; the 14-day notice comes first. Residual risk: the agreement never defines a reasonable time.", "raised_by": "readiness Q9"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "budget", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "scope-change", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "shape", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-04", "kind": "exposure", "source_stage": "outline", "q": "Q4"},
    {"id": "PDC-05", "kind": "data-flow", "source_stage": "outline", "q": "Q4"},
    {"id": "PDC-06", "kind": "data-flow", "source_stage": "outline", "q": "Q6"},
    {"id": "PDC-07", "kind": "domain-state", "source_stage": "outline", "q": "Q5"},
    {"id": "PDC-08", "kind": "scope", "source_stage": "outline", "q": "Q5"},
    {"id": "PDC-09", "kind": "success", "source_stage": "outline", "q": "Q6"},
    {"id": "PDC-10", "kind": "user-visible", "source_stage": "write-prd"},
    {"id": "PDC-11", "kind": "user-visible", "source_stage": "write-prd"},
    {"id": "PDC-12", "kind": "data-flow", "source_stage": "readiness", "q": "Q14", "knock_on": ["MSG-01", "REQ-11", "REQ-12"]},
    {"id": "PDC-13", "kind": "scope", "source_stage": "write-prd"},
    {"id": "PDC-14", "kind": "scope", "source_stage": "write-prd"},
    {"id": "PDC-15", "kind": "scope-change", "source_stage": "readiness", "q": "Q1", "knock_on": ["REQ-23", "MSG-05", "JRN-08", "STA-03"]},
    {"id": "PDC-16", "kind": "scope", "source_stage": "readiness", "q": "Q2", "knock_on": ["REQ-24", "REQ-18", "REQ-19"]},
    {"id": "PDC-17", "kind": "domain-state", "source_stage": "readiness", "q": "Q3", "knock_on": ["REQ-14", "STA-03", "STA-04", "MSG-04", "MSG-17", "JRN-03"]},
    {"id": "PDC-18", "kind": "scope-change", "source_stage": "readiness", "q": "Q4", "knock_on": ["REQ-08", "MSG-08"]},
    {"id": "PDC-19", "kind": "assumption", "source_stage": "readiness", "q": "Q5", "knock_on": ["REQ-09", "MSG-16"]},
    {"id": "PDC-20", "kind": "assumption", "source_stage": "readiness", "q": "Q6", "knock_on": ["REQ-07", "REQ-25"]},
    {"id": "PDC-21", "kind": "assumption", "source_stage": "readiness", "q": "Q7", "knock_on": ["REQ-14"]},
    {"id": "PDC-22", "kind": "assumption", "source_stage": "readiness", "q": "Q8", "knock_on": ["REQ-10", "MSG-01"]},
    {"id": "PDC-23", "kind": "assumption", "source_stage": "readiness", "q": "Q9", "knock_on": ["REQ-01", "REQ-05", "REQ-16", "MSG-09"]},
    {"id": "PDC-24", "kind": "assumption", "source_stage": "readiness", "q": "Q10", "knock_on": ["REQ-18", "REQ-24"]},
    {"id": "PDC-25", "kind": "assumption", "source_stage": "readiness", "q": "Q11"},
    {"id": "PDC-26", "kind": "assumption", "source_stage": "readiness", "q": "Q12"},
    {"id": "PDC-27", "kind": "assumption", "source_stage": "readiness", "q": "Q13"},
    {"id": "PDC-28", "kind": "scope", "source_stage": "readiness", "q": "Q9", "refines": "PDC-23", "knock_on": ["REQ-01", "REQ-02", "REQ-03", "REQ-05", "REQ-07", "REQ-16", "REQ-19", "REQ-25", "MSG-04", "MSG-06", "MSG-07", "MSG-09"]},
    {"id": "PDC-29", "kind": "data-flow", "source_stage": "readiness", "q": "Q10"},
    {"id": "PDC-30", "kind": "data-flow", "source_stage": "readiness", "q": "Q6"},
    {"id": "PDC-31", "kind": "data-flow", "source_stage": "readiness", "q": "Q7"},
    {"id": "PDC-32", "kind": "assumption", "source_stage": "readiness", "q": "Q15", "knock_on": ["REQ-02"]},
    {"id": "PDC-33", "kind": "assumption", "source_stage": "readiness", "q": "Q16", "knock_on": ["REQ-07", "REQ-16", "REQ-19", "MSG-06"]},
    {"id": "PDC-34", "kind": "scope-change", "source_stage": "readiness", "q": "Q17", "knock_on": ["REQ-06", "REQ-10", "REQ-24", "MSG-13"]},
    {"id": "PDC-35", "kind": "scope-change", "source_stage": "readiness", "q": "Q18", "knock_on": ["REQ-01", "REQ-02"]},
    {"id": "PDC-36", "kind": "promote", "source_stage": "promote", "q": "Q19", "knock_on": ["REQ-24", "ASM-12", "ASM-13", "PDC-34"]},
    {"id": "PDC-37", "kind": "assumption", "source_stage": "owner", "q": "Q1", "knock_on": ["REQ-24", "ASM-11"]},
    {"id": "PDC-38", "kind": "promote", "source_stage": "owner", "q": "Q2"},
    {"id": "PDC-39", "kind": "success", "source_stage": "owner", "q": "Q3"}
  ],
  "challenge": {"C1": "asked", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "settled", "C6": "asked", "C7": "asked", "C8": "asked", "C9": "asked", "C10": "asked", "C11": "settled", "C12": "asked"},
  "callouts": [
    {"source": "assumption", "ref": "ASM-11", "what": "Whether the partner team can notify every active restaurant, phone the 40 largest and log it in time is unconfirmed", "effect": "If false go-live moves later, the 14-day notice is kept, and 31 March 2027 is at risk"},
    {"source": "assumption", "ref": "ASM-01", "what": "Where the charge fires is unconfirmed; a cancel is accepted after an accept today", "effect": "The impact map must find where the charge fires; if a cancel can follow a charge, the order store guards it"},
    {"source": "assumption", "ref": "ASM-02", "what": "Who owns the tablet app is unchecked", "effect": "If false the nudge (SCP-05) drops out"},
    {"source": "assumption", "ref": "ASM-04", "what": "The format and time zone of opening hours are unchecked", "effect": "If false the unreadable-hours rule (REQ-20) applies to every restaurant"},
    {"source": "assumption", "ref": "ASM-05", "what": "Whether a customer message channel exists is unchecked", "effect": "If false the app status is the only way the customer is told"},
    {"source": "assumption", "ref": "ASM-06", "what": "That a nudged restaurant answers sooner is a bet", "effect": "The nudge may be dropped at release if the signal shows it false", "accepted_by": "product-manager"}
  ],
  "promote": {"q": "Q19", "chosen_n": 1, "why": "it is the only candidate, readiness handed it over in round 3 with no material finding, the red team found no rival, and the two should-fix findings go to the fold"},
  "handoff": {"stage": "write-prd", "outcome": "folded", "forge": {"title": "prd: INIT-TIF-005", "body-from": "docs/prd/INIT-TIF-005.md", "includable": ["docs/prd/INIT-TIF-005.md", "docs/readiness/INIT-TIF-005/report.md", "docs/readiness/INIT-TIF-005/questions.md"]}}
}
```
