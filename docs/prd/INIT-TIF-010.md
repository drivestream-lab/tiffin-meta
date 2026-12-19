---
id: INIT-TIF-010
supersedes: null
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

# INIT-TIF-010: Every order gets a clear yes or no quickly

## summary

- Job: a customer who has placed an order knows soon whether their food is coming, at dinner time too.
- Shape (PDC-05), phased over two waves (PDC-03, PDC-04). Wave 1: every order is kept so a restart no longer loses it, with the time it was placed, the time it was answered and the reason it was cancelled, and the customer sees waiting, accepted or declined (SCP-01, SCP-02, SCP-06). Wave 2, only if the wave 1 baseline shows 10% or more of dinner-service orders unanswered by a restaurant 10 minutes after they were placed (PDC-17, REQ-23): an order nobody answers is cancelled after N minutes (N is 10 unless Release & Ops set another value before the gate, ASM-14, ASM-17) with reason `no_answer`, the customer is told, and a late answer gets a clear refusal (SCP-03, SCP-04, SCP-05). At switch-on, outside dinner service, every order that has already waited N minutes or more from `placed_at` is cancelled once with reason `no_answer` and reported separately as legacy backlog, left out of every wave 2 number; an order placed less than N minutes before switch-on follows the normal deadline from its own `placed_at`, is told the time it has left (N minus the minutes it had waited) and counts in the wave 2 numbers (REQ-24, REQ-25, REQ-39, REQ-40, PDC-24).
- Budget (PDC-03): medium appetite, 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 2 waves; about 9.5 M by the Tech Lead's sizing (wave 1 about 4.5 M, wave 2 about 5 M), a wave being about 6 M (a stated guess).
- Success (PDC-09, PDC-13): wave 1 reports the baseline; wave 2 cuts the share of dinner-service orders the customer cancels within 10 minutes of placing them, while still waiting, by at least one third against the same share in the wave 1 baseline, over the first 2 weeks after wave 2 (PDC-22). This number measures only early cancels: a customer who would have cancelled later is not counted. The 11-minute promise (every order answered within 11 minutes of being placed while the service is up, outage time reported) is a guardrail, not the success number. Kill: wave 1 shows few unanswered orders, more than 15% `no_answer` (legacy backlog not counted), or an order waiting 15 minutes of service-up time.
- Out of this phase: the support console (a fourth repo, later initiative, PDC-11); the customer message says nothing about money (PDC-12).
- Adjacent PRDs: none. Supersedes: none.
- Open: ASM-14 (N can be set with Release & Ops) and ASM-20 (the customer wording is acceptable) are still open: the owner left them open while confirming the same facts as ASM-17 and ASM-32, and must reconcile them; the prd gate waits. The owner declared the hosting answer for the store (ASM-25, the wave 1 kill assumption), the restart and release facts (ASM-27, ASM-28), the paid-order case (ASM-21, ASM-30), the wording (ASM-32), N (ASM-17) and the contract basis for stored orders (ASM-34) on behalf of those roles, with no document (PDC-19). If the baseline comes in above 15%, wave 2 would trip its own kill line, so ASM-10 or N must be revisited before release.

## intent

Today a new order appears on the restaurant's tablet and staff accept or reject it. When nobody does, the order stays "placed" forever and the customer is told nothing. Support finds it in the console and phones the restaurant; at dinner time they cannot keep up, so customers phone us. Separately, the orders service keeps orders only in its memory, so a restart loses every order, and nothing records when an order was placed, answered or why it was cancelled.

After wave 1, no order is lost on a restart, the customer sees whether the restaurant has accepted, declined or not yet answered, and for the first time we can count how often restaurants stay silent at dinner time. After wave 2, if that count says the problem is real, every order ends in a yes or a no without anyone phoning: the restaurant answers or, after N minutes, the order is cancelled and the customer is told the restaurant did not respond. The orders that have already waited N minutes or more when the deadline is switched on are cleared once, outside dinner service, so no order stays waiting for days; a newer order keeps the time it has left and is told so. Support keeps phoning restaurants as today; the console is not changed in this phase.

## job

A customer who has placed an order knows soon afterwards whether their food is coming, at dinner time too. The brief's own way, support phoning silent restaurants from the console, is one way, not the job.

Shapes considered (priced by the Tech Lead from the code, MAN-2619 and re-sized on MAN-2636): a durable store alone (not chosen: the customer still sees nothing); a durable store with customer visibility (not chosen alone: a silent restaurant still leaves the customer waiting); a durable store then an answer deadline (about 9.5 M, 3 repos, 2 waves; chosen, PDC-05); a deadline with no store (not chosen: a restart loses the orders and their timers, and there is no baseline); a console queue with waiting wording (not chosen: relieves support but guarantees the customer nothing, 4 repos); restaurant nudges plus a queue (not chosen: depends on a tablet client we cannot see, 4 repos); no-build (not chosen: the problem stays).

Problem evidence: frequency is not measured; at dinner time support cannot phone every silent restaurant. Cost: customers wait with no answer and phone support; support time per call. Source: the support lead's intake. Status: assumed (ASM-01, PDC-01). Today's workaround: support spots the unanswered order in the console and phones the restaurant. Observed in the code (Tech Lead): an unanswered order stays `placed` forever, nothing has a timer, and orders and `placed_at` live only in the orders service's memory, so a restart loses every order (Tech Lead, from tiffin-orders/app/store.py).

## why-now

No dated trigger (PDC-02). The pressure is the daily dinner peak, when support cannot phone every silent restaurant. If nothing ships, customers keep waiting with no answer and phone us, and every order is lost whenever the orders service restarts; harm is high for customers and medium for support. "No launch or campaign date applies" is assumed (ASM-02).

## success-measure

Counted thing: orders placed at dinner service (17:00 to 22:00), counted from what the customers did to them, as the orders service records it. Wave 1 produces the baseline over its first 2 weeks: the share of orders no restaurant answered 10 minutes after they were placed, the share answered by a restaurant, the share the customer cancelled while still waiting within 10 minutes of placed_at and the share cancelled while still waiting at any time, the wait per order, the most orders passing 10 minutes in one minute, and every order still found after a restart (REQ-02, REQ-09).

Wave 2 success (PDC-22): the share of dinner-service orders that the customer cancels within 10 minutes of placed_at while the order is still waiting is at least one third lower than the same share in the wave 1 baseline, over the first 2 weeks after wave 2. Both periods are counted over the same first 10 minutes, so the deadline cannot make the number true by itself: it cannot cancel an order before minute 10. The window stays 10 minutes even if Release & Ops change N; if N goes below 10 the window is at most N and the wave 1 baseline is re-cut to the same window. Orders cleared at switch-on are left out (REQ-39). The owner is told what this does and does not show: it measures only early cancels, so a customer who would have cancelled at minute 12 or 90 in wave 1 is not counted in either period. This is a customer's own action: customers who still give up early show the job was not done. Two conditions: (1) the one third is a guess until wave 1 gives the baseline; if the baseline is near zero or too small to show a drop, the Product Lead sets the "too small" line once the baseline is in, and proposes a replacement measure then; no call count is added in this phase (PDC-26), because no call log exists (ASM-12); (2) a fall in customer cancels counts as success only while the no_answer share stays under the 15% kill line and the accepted share stays inside its guardrail. The wave 1 report (REQ-09) gives the customer-cancel share both within 10 minutes and as any cancel while waiting.

The 11-minute promise is the product's own guarantee and is kept as a guardrail: while the orders service is up, every new order reaches accepted, declined or no_answer within 11 minutes of placed_at (N of 10 minutes plus the sweep of up to 1 minute, PDC-13), over the first 2 weeks after wave 2. Outage minutes are reported, not hidden, and an order that waited through an outage is counted separately: it is cancelled within 1 minute of the service being back (REQ-26). Orders cleared at switch-on are reported separately as legacy backlog and are not part of this guardrail or of the no_answer share (REQ-39). Also reported are the share answered by a restaurant before the deadline and the share of no_answer. The count lands in pm-notes.

Guardrail: (a) the accepted share must not fall more than 5 points below the baseline taken in wave 1, over the same 2 weeks of wave 2; (b) the no_answer share stays under the 15% kill line (legacy backlog excluded); (c) the 11-minute promise holds as stated above.

Kill: the wave 1 baseline shows less than 10% of dinner-service orders unanswered by a restaurant 10 minutes after they were placed (the wave 2 gate, PDC-17), or, in wave 2, more than 15% of orders end as no_answer in the first 2 weeks, or an order placed while the service was up is still waiting 15 minutes after placed_at counting only minutes the service was up (outage minutes excluded and reported). The orders cleared at switch-on (legacy backlog, REQ-39) are in none of these counts: not in the no_answer share, not in the 15% line, not in the 15-minute line. If the baseline comes in above 15%, wave 2 would trip its own kill line, so ASM-10 or N must be revisited before release. The wrong behaviour this would show: wave 2 cancels orders customers wanted because restaurants stay silent, or a missed sweep leaves an order unanswered. All numbers are guesses until wave 1 gives a baseline (PDC-01).

## actors

- Customer: places the order, waits, and sees the answer in the app.
- Restaurant staff: accept or reject on the tablet; in wave 2 a silent restaurant loses the order N minutes after it was placed.
- Support: still phones restaurants; the console is not changed in this phase (PDC-11). Support is told before the wave 1 release (REQ-36).
- Release & Ops: choose the release time and confirm the storage (CAP-06); run the wave 2 switch-on as an explicit release step, with the backlog count recorded first (REQ-40).
- The deadline is not a person. It is the timed rule that cancels an unanswered order; it is named as a mover of state, not an actor.

No other actor can see or change the answer. Nothing is sent beyond the app: no push, no SMS. Couriers and the support console already read the orders API; nothing here changes the status values they read (REQ-10).

## capabilities

| ID | Capability | Journeys | Scope |
|---|---|---|---|
| CAP-01 | Every order is kept so it survives a restart, with when it was placed, when it was answered and why it was cancelled; the unanswered share can be counted | JRN-01, JRN-02, JRN-03, JRN-04 | SCP-01 |
| CAP-02 | The customer sees whether the restaurant has accepted, declined or not yet answered | JRN-01, JRN-02, JRN-03 | SCP-02 |
| CAP-03 | A late, double or racing answer gets one clear refusal on the tablet; staff see why an order left their queue (wave 2) | JRN-06, JRN-07 | SCP-03 |
| CAP-04 | An order nobody answers within N minutes is cancelled with reason no_answer, also after an outage; orders that have already waited N minutes or more at switch-on are cleared once; released only if the baseline says it is worth it (wave 2) | JRN-05, JRN-07, JRN-08, JRN-09 | SCP-04 |
| CAP-05 | The customer is told in the app that the restaurant did not respond, with no words about money (wave 2) | JRN-05, JRN-08, JRN-09 | SCP-05 |
| CAP-06 | The wave 1 release loses the orders held in memory, so it lands outside dinner service and support and customers are told | JRN-04 | SCP-06 |

## requirements

Wave 1 requirements are REQ-01 to REQ-17 and REQ-35 to REQ-38; wave 2 requirements are REQ-18 to REQ-34, REQ-39 and REQ-40.

| ID | Cap | When | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A customer places an order | The order is kept with the time it was placed so that it survives a restart of the orders service | live |
| REQ-02 | CAP-01 | The orders service restarts while orders are waiting or accepted | Afterwards every order is found with the same status, placed time, answered time and cancel reason; none is lost | live |
| REQ-03 | CAP-01 | An order is rejected on the tablet or cancelled by the customer | The order records who cancelled it: restaurant or customer. A cancel by anyone the service cannot tell is the restaurant or the customer records reason unknown, never restaurant | unit |
| REQ-04 | CAP-01 | An order is accepted or cancelled | The order records the time it left waiting as answered_at; an order still waiting has none | unit |
| REQ-05 | CAP-01 | An answer is being saved and the save fails part way | The status, reason and time are saved together or not at all; the caller (the tablet or the customer app) is told to try again (MSG-16) and the order stays as it was | unit |
| REQ-06 | CAP-01 | An order is placed and the orders cannot be kept (the store cannot be written) | The order is not accepted and the customer is told to try again (MSG-12); an order is never confirmed that is not kept | unit |
| REQ-07 | CAP-01 | The same cancel is sent twice | The second returns the existing result and does not change the recorded reason or answered_at | unit |
| REQ-08 | CAP-01 | A cancel request tries to say why it was cancelled | The reason is set from who acted and cannot be named by the request, so a customer cancel can never look like a restaurant decline | unit |
| REQ-09 | CAP-01 | Two weeks of dinner service have passed since wave 1 shipped | A report gives, for dinner service, the share of orders no restaurant answered 10 minutes after they were placed, the share a restaurant answered, the share the customer cancelled while waiting, and the wait per order, and the most orders that passed 10 minutes unanswered in one minute; the customer-cancel share is given both for cancels within 10 minutes of placed_at and for any cancel while waiting; it is the baseline | live |
| REQ-10 | CAP-01 | Any consumer of orders (the couriers service, the console, events) reads only the status | It sees `cancelled` for every cancel and no new status value; it does not break | inspection |
| REQ-11 | CAP-01 | The restaurants service restarts | The tablet shows again every order still waiting, as the orders service lists them; none disappears because the restaurants service restarted; if the tablet cannot read the orders API, it keeps showing the last list it has read, marked as possibly out of date, and says so (MSG-17); that list is kept on the tablet only, shown only to that restaurant's staff after a device lock or app login, replaced at the next successful read, kept for 24 hours or until the end of the service day, whichever comes first, cleared on logout and when the tablet is deregistered or reset, and kept out of device backups and logs (data flow D3, PDC-23) | live |
| REQ-12 | CAP-02 | The order is waiting | The customer sees that the restaurant has not answered yet (MSG-11) | live |
| REQ-13 | CAP-02 | The restaurant accepts the order | The customer sees it is accepted (MSG-02) within 30 seconds whenever the app is open | live |
| REQ-14 | CAP-02 | The restaurant declines the order | The customer sees it is declined by the restaurant (MSG-03) within 30 seconds, and can tell it from silence (MSG-04) | live |
| REQ-15 | CAP-02 | The order is cancelled by the customer or by someone the service cannot identify as the restaurant (support, for now) | The customer sees it is cancelled, naming the customer when it was theirs (MSG-05); never "declined" | live |
| REQ-16 | CAP-02 | The customer app cannot get the order's state | The customer sees that the state cannot be checked now and that the order is not lost (MSG-06); it never shows a guessed state | live |
| REQ-17 | CAP-02 | The customer opens an order the orders service does not know | The customer sees that the order cannot be found and what to do (MSG-13) | live |
| REQ-18 | CAP-03 | Staff accept or reject an order the deadline has already cancelled | The answer is refused, the order stays cancelled, and the tablet says it was cancelled for no answer and that nothing more is needed (MSG-07); the same refusal applies to an order cleared at switch-on (REQ-39) | unit |
| REQ-19 | CAP-03 | Someone answers an order that has already been accepted or cancelled by another (a second tablet or the same staff twice) | The answer is refused with the order's current state, who set it and when (MSG-08); the order is unchanged | unit |
| REQ-20 | CAP-03 | An accept and the deadline arrive at the same moment | Exactly one outcome is recorded: if the accept is recorded first the order is accepted and the deadline does nothing; if the deadline is recorded first the accept is refused as in REQ-18. The order is never both, and the customer never sees it accepted and then cancelled | unit |
| REQ-21 | CAP-03 | An order leaves the tablet's queue for any reason other than the staff's own answer | The tablet shows why: the customer cancelled or no answer came in time, with the time (MSG-09) | live |
| REQ-22 | CAP-03 | The tablet cannot get the reason for an order that left its queue | The tablet still shows the order as no longer open and says the reason cannot be shown now (MSG-10) | live |
| REQ-23 | CAP-04 | The wave 1 baseline (REQ-09) is complete | The deadline is switched on only if 10% or more of dinner-service orders were unanswered by a restaurant 10 minutes after they were placed, over the 2-week baseline (PDC-17); below 10% orders stay waiting as in wave 1 and the deadline waits for a later initiative; above 15% wave 2 would trip its own kill line, so ASM-10 or N must be revisited before release; the switch-on itself is the release step of REQ-40 | inspection |
| REQ-24 | CAP-04 | The deadline is on and an order is waiting | The customer sees how much time the restaurant has left to answer: about N minutes for an order placed after the switch-on, about N minus W minutes for an order that had already waited W minutes (W under N) at the switch-on, and that the order will then be cancelled (MSG-01) | live |
| REQ-25 | CAP-04 | An order, whenever it was placed (before or after the switch-on), has waited N minutes (10) from placed_at with no answer while the service is up | It is cancelled with reason no_answer and answered_at set, no later than 1 minute after N, so within 11 minutes of placed_at; an order that had already waited W minutes (W under N) at the switch-on is cancelled after N minus W more minutes, no later than 1 minute after N from its own placed_at | live |
| REQ-26 | CAP-04 | The orders service was down or restarted while orders passed N | Every overdue order is cancelled no later than 1 minute after the service is back; the minutes the service was down do not count toward the 15-minute kill line and are reported | live |
| REQ-27 | CAP-04 | The deadline checks an order that is already accepted or cancelled | It is not touched: an accepted order is never cancelled by the deadline | unit |
| REQ-28 | CAP-04 | The deadline cancels some overdue orders and fails on others | Each order is cancelled on its own; the failed ones are cancelled at the next check, no later than 1 minute afterwards | unit |
| REQ-29 | CAP-04 | The deadline checks the same order twice | The order is cancelled once; reason and answered_at are not rewritten | unit |
| REQ-30 | CAP-04 | Any number of orders up to the most the wave 1 baseline recorded passing N in one minute (REQ-09), plus a margin the Tech Lead sets at grounding, pass N in the same minute | All are cancelled within 1 minute of passing N | live |
| REQ-31 | CAP-04 | N is changed | There is one agreed value of N (10 minutes unless Release & Ops set another before the gate, ASM-14, ASM-17) for every restaurant, and a change is a release, so MSG-01 and MSG-04 never disagree with the deadline | inspection |
| REQ-32 | CAP-05 | An order is cancelled with reason no_answer | The customer sees the restaurant did not respond, that the order is cancelled, and what they can do next, with no words about money (MSG-04) | live |
| REQ-33 | CAP-05 | The customer was not looking when the deadline fired | The next time they open the app they see MSG-04 on that order; nothing is sent to them outside the app | live |
| REQ-34 | CAP-05 | A customer who paid sees the no_answer message | The message makes no promise about money; the customer is not told what happens to money; whatever the existing cancel path does for a paid order, including a paid order cleared at switch-on (REQ-39), is unchanged by this PRD and unknown until Legal and the Tech Lead confirm it (ASM-21, ASM-30) | inspection |
| REQ-35 | CAP-06 | The wave 1 release is scheduled | It lands outside dinner service (17:00 to 22:00); orders held in memory when it lands are lost | inspection |
| REQ-36 | CAP-06 | Before the wave 1 release lands | Support is told when it lands, that orders placed before it will be lost, and what to say to a customer who asks (MSG-14) | inspection |
| REQ-37 | CAP-06 | A customer whose order was lost at the release opens it | The customer sees that the order cannot be found and that they can order again (MSG-13) | live |
| REQ-38 | CAP-06 | Staff answer an order on the tablet that the orders service no longer knows | The answer is refused, the tablet removes the order and says it no longer exists (MSG-15) | live |
| REQ-39 | CAP-04 | The deadline is switched on and orders from wave 1 are still waiting (placed before the switch-on, some for days, some only minutes ago) | Outside dinner service (17:00 to 22:00), every order still placed that has waited N minutes (10) or more from placed_at is cancelled once with reason no_answer and answered_at set; each is cancelled on its own and a failed one at the next check (as REQ-28); the customer sees MSG-04 the next time they open it (REQ-33); a late restaurant answer on one gets the refusal of MSG-07 (REQ-18). These cancels are reported separately as legacy backlog and are left out of the no_answer share, the wave 2 success number, the 15% kill line and the 15-minute guardrail; an order that has waited less than N minutes at switch-on is not cleared: it follows REQ-25 from its own placed_at and counts in the no_answer share, the wave 2 success number, the 15% kill line and the 11-minute guardrail like any order placed after switch-on; so MSG-04 is true for every order this clears; the cut moves with N | live |
| REQ-40 | CAP-04 | Release & Ops switch the deadline on | The switch-on is an explicit release step run by Release & Ops, outside 17:00 to 22:00, and the count of orders that have waited N minutes (10) or more from placed_at is recorded before the clearing runs, with the same cut the clearing uses, so the legacy backlog can be told from later no_answer cancels; money for a cleared paid order stays as ASM-21 and ASM-30 leave it, and Legal and Release & Ops confirm no refund step is needed | inspection |

## journeys

| ID | Journey | Steps | CAPs |
|---|---|---|---|
| JRN-01 | The restaurant accepts (wave 1) | 1. Customer places the order and sees waiting (STA-01, MSG-11). 2. Restaurant staff see the new order on the tablet. 3. Staff accept it; the order records the time it left waiting (STA-02). 4. Customer opens or watches the app and sees accepted (STA-02, MSG-02). | CAP-01, CAP-02 |
| JRN-02 | The restaurant declines (wave 1) | 1. Customer places the order and sees waiting (STA-01, MSG-11). 2. Staff reject it on the tablet; the order is declined with reason restaurant (STA-03). 3. Customer sees declined by the restaurant, with what to do next (STA-03, MSG-03). | CAP-01, CAP-02 |
| JRN-03 | The orders service restarts (wave 1) | 1. Customer has placed an order and sees waiting (STA-01, MSG-11). 2. The orders service restarts. 3. The order is still there; staff on the tablet still see it (also after the restaurants service restarts). 4. Customer opens the app and sees the same state as before (STA-01, MSG-11), or the answer if one came. | CAP-01, CAP-02 |
| JRN-04 | The wave 1 release (wave 1) | 1. Support is told the release time and that orders placed before it will be lost (MSG-14). 2. The release lands outside 17:00 to 22:00. 3. A customer who ordered just before it opens the order and sees it cannot be found, and can order again (MSG-13). 4. Staff who still have it on the tablet answer it and are told it no longer exists (MSG-15). 5. From now on every order is kept (REQ-01). | CAP-01, CAP-06 |
| JRN-05 | Nobody answers (wave 2) | 1. Customer places the order and sees waiting with the time left, about N minutes for an order placed after the switch-on and about N minus W for one that had already waited W minutes at the switch-on (STA-01, MSG-01). 2. N minutes from its placed_at pass with no answer; the deadline cancels it with reason no_answer (STA-04). 3. Staff, if they look at the tablet, see the order gone with the reason (MSG-09). 4. Customer sees the restaurant did not respond and what to do next (STA-04, MSG-04). | CAP-04, CAP-05 |
| JRN-06 | Staff answer too late (wave 2) | 1. The deadline has cancelled the order (STA-04). 2. Staff, who still have it open, press accept. 3. The tablet refuses and says it was cancelled for no answer and nothing more is needed (MSG-07). 4. The order stays cancelled. | CAP-03 |
| JRN-07 | Accept and deadline at the same moment (wave 2) | 1. The order reaches N at the instant staff accept. 2. One outcome is recorded. 3. If accept won: staff see accepted (STA-02), the customer sees accepted (MSG-02). 4. If the deadline won: staff see MSG-07 and the customer sees MSG-04 (STA-04). 5. Nobody sees both. | CAP-03, CAP-04 |
| JRN-08 | The service is down while orders pass N (wave 2) | 1. Customers have orders waiting and the orders service goes down. 2. Orders pass N while it is down. 3. The service comes back; every overdue order is cancelled within 1 minute (STA-04). 4. Customers who open the app see MSG-04 on them. 5. The outage minutes are reported. | CAP-04, CAP-05 |
| JRN-09 | The deadline is switched on (wave 2) | 1. Release & Ops pick a time outside 17:00 to 22:00 and record how many orders have waited N minutes (10) or more (REQ-40). 2. They switch the deadline on; every such order is cancelled once with reason no_answer (STA-04); an order placed less than N minutes earlier is left to the normal deadline (REQ-25) and is shown the time it has left, N minus the W minutes it had waited (MSG-01). 3. A customer who ordered days ago opens the app and sees the restaurant did not respond and what to do next (STA-04, MSG-04). 4. Staff who still have such an order on the tablet and press accept are refused and told it was cancelled (MSG-07). 5. The cancels are reported as legacy backlog, apart from the no_answer share and the success number; newer orders count in those numbers. | CAP-04, CAP-05, CAP-03 |

## negative-paths

| CAP | Path | REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|---|---|
| CAP-01 | error | REQ-05 | A save fails part way | Saved together or not at all; caller told to retry | A cancelled order without a reason would be mislabelled |
| CAP-01 | empty | n/a | Orders held in memory at release are lost (CAP-06), so every kept order was created with these fields | n/a | n/a |
| CAP-01 | unavailable | REQ-06 | The store cannot be written when an order is placed | The order is not accepted; the customer is told to try again | A confirmed order that is not kept is lost on the next restart |
| CAP-01 | waiting | n/a | The capability only records answers; the wait is shown by CAP-02 and bounded by CAP-04 | n/a | n/a |
| CAP-01 | repeat | REQ-07 | The same cancel sent twice | One recorded result | A repeat must not change the reason or time |
| CAP-01 | unauthorized | REQ-08 | A request tries to name its own reason | The service sets it from who acted | A customer cancel must not pass as a restaurant decline |
| CAP-01 | partial | REQ-05 | Reason saved but status not, or the reverse | Neither changes | Status and reason must never disagree |
| CAP-02 | error | REQ-16 | The app cannot get the state | MSG-06, no guessed state | A wrong "accepted" is worse than no answer |
| CAP-02 | empty | REQ-17 | The orders service does not know the order | MSG-13 | The customer must be told, not shown a blank |
| CAP-02 | unavailable | REQ-16 | The orders service is unreachable | MSG-06 | The customer must know the order is not lost |
| CAP-02 | waiting | REQ-12 | The order is waiting | MSG-11 in wave 1; from wave 2 MSG-01 with the time left (about N minutes, or N minus W for an order that had waited W minutes at switch-on); bound: none in wave 1, from wave 2 N (10 minutes) from placed_at, so the time left is N for an order placed after the switch-on and N minus W for one that had waited W minutes at switch-on, after which CAP-04 cancels | A wait with no end is the problem; wave 1 does not end it, wave 2 does |
| CAP-02 | repeat | n/a | Reopening the app only reads; it changes nothing | n/a | n/a |
| CAP-02 | unauthorized | n/a | No new access: a customer already sees only their own orders | n/a | n/a |
| CAP-02 | partial | REQ-15 | The order is cancelled and the service cannot say by whom | Shown as cancelled without a cause | Old data and unknown actors must still show something true |
| CAP-03 | error | REQ-18 | An answer to an order the deadline cancelled | Refused with MSG-07 | Staff must know the answer did not count |
| CAP-03 | empty | n/a | A tablet with no left-queue orders shows nothing new | n/a | n/a |
| CAP-03 | unavailable | REQ-22 | The tablet cannot get the reason | MSG-10 | The order must still be shown as gone |
| CAP-03 | waiting | n/a | The wait belongs to CAP-04 | n/a | n/a |
| CAP-03 | repeat | REQ-19 | A second answer to an answered order | Refused with MSG-08 | A double tap must not change the order |
| CAP-03 | unauthorized | n/a | No new access; who may answer which order is unchanged | n/a | n/a |
| CAP-03 | partial | REQ-20 | Accept and deadline at once | Exactly one stands | The customer must never see accepted then cancelled |
| CAP-04 | error | REQ-28 | One cancel fails | Retried at the next check | A lost cancel leaves an order unanswered |
| CAP-04 | empty | n/a | No waiting orders means nothing to cancel | n/a | n/a |
| CAP-04 | unavailable | REQ-26 | The service was down or restarted | Overdue orders cancelled within 1 minute of return; outage time excluded from the 15-minute line and reported | A promise that ignores outages is false; hiding them hides the kill case |
| CAP-04 | waiting | REQ-25 | The order is waiting | Bound N = 10 minutes from its placed_at (an order that had waited W minutes at switch-on has N minus W left), then cancelled within 1 minute | Waiting must end |
| CAP-04 | repeat | REQ-29 | Checked twice | Cancelled once | No rewrite of reason or time |
| CAP-04 | unauthorized | n/a | The deadline is not an actor and has no input a user supplies | n/a | n/a |
| CAP-04 | partial | REQ-28 | Some overdue orders cancelled, some not | Each independent; rest at the next check | One failure must not hold back the others |
| CAP-05 | error | REQ-16 | The app cannot show the outcome | MSG-06 | No false outcome |
| CAP-05 | empty | n/a | No no_answer orders means no message | n/a | n/a |
| CAP-05 | unavailable | REQ-16 | The orders service is unreachable | MSG-06 | The customer must know the order is not lost |
| CAP-05 | waiting | n/a | The wait is shown by CAP-02 and bounded by CAP-04 | n/a | n/a |
| CAP-05 | repeat | REQ-33 | The customer opens the app again later | Same message still shown | Not seeing it once must not lose it |
| CAP-05 | unauthorized | n/a | No new access | n/a | n/a |
| CAP-05 | partial | REQ-34 | A paid customer sees a message that is silent about money | No promise about money; what the existing cancel path does is unchanged and unconfirmed (ASM-21, ASM-30) | A false promise about refunds is out of scope and unchecked |
| CAP-06 | error | REQ-37 | A customer opens an order lost at the release | MSG-13, can order again | A blank or error screen sends them to phone us |
| CAP-06 | empty | n/a | No order is in progress when the release lands, so nothing is lost | n/a | n/a |
| CAP-06 | unavailable | REQ-38 | Staff answer an order the service no longer knows | Refused; the tablet removes it (MSG-15) | Staff must stop chasing an order that is gone |
| CAP-06 | waiting | n/a | The release is a single event | n/a | n/a |
| CAP-06 | repeat | n/a | The release happens once | n/a | n/a |
| CAP-06 | unauthorized | n/a | No new access | n/a | n/a |
| CAP-06 | partial | REQ-35 | The release cannot be placed outside dinner service | It is held until it can | A release in the dinner peak loses the most orders |

## contracts

| ID | Provider | Consumer | Operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | tiffin-orders | tiffin-customer-app | Read an order | Status (unchanged values); cancel reason (restaurant, customer, no_answer or unknown); the time the order left waiting; from wave 2, the time by which the restaurant must answer | No new status value; reason is only ever set by the service; an unknown order is reported as not found | Unreachable or failed read: the app shows MSG-06; not found: MSG-13 |
| CTR-02 | tiffin-orders | tiffin-restaurants | List waiting orders; read an order's reason; answer or cancel an order | Same fields as CTR-01; on a refused answer, the order's current state, who set it and when | The restaurants service reads the reason and rebuilds its list from here, not from events (PDC-07); an answer to an answered order never changes it; events carry no reason | A refused answer returns the current state and reason so the tablet can say MSG-07, MSG-08 or MSG-15 |

Events stay as they are: they do not carry the reason or times (PDC-07). The support console is an existing consumer of the orders API and is not changed (PDC-11).

## nfr

- Security: the cancel reason is set by the orders service from who acted, never by the request (REQ-08). No new access for anyone. A cancel from an actor the service cannot identify is recorded as reason unknown, never as restaurant (REQ-03).
- Reliability: orders are kept so a restart no longer loses them (REQ-02); a deadline that is late is caught at the next check, within 1 minute (REQ-26, REQ-28). Wave 1 does not start until the hosting owner confirms a persistent disk or database exists for orders (ASM-25): a store that is wiped on redeploy would not help.
- Performance: an overdue order is cancelled within 1 minute of passing N, also at the dinner peak (REQ-30); the customer sees a change within 30 seconds when the app is open (REQ-13). The 30 seconds is a guess (ASM-22).
- Observability: the orders service can report, per day and per dinner service, the share of orders answered by a restaurant, accepted, declined, cancelled by the customer and no_answer, the wait per order, the outage minutes and any order still waiting beyond 15 service-up minutes (REQ-09), with the customer-cancel share both within 10 minutes of placed_at and as any cancel while waiting. The orders cleared at switch-on (legacy backlog, REQ-39) are reported on their own line with the backlog count recorded before the switch-on (REQ-40) and are not in the no_answer share, the success number, the kill line or the 15-minute guardrail. This is how the baseline, the success measure and the kill line are counted.
- Privacy: see the data flow below. The reason and times are about the order and the restaurant's answer; every order, which carries what the customer ordered and where, is now kept durably instead of in memory (ASM-34). The tablet keeps the last list of orders it read from the orders service when the next read fails (REQ-11, data flow D3, PDC-23): the viewers are that restaurant's staff after a device lock or app login, it is replaced at the next successful read and kept for 24 hours or until the end of the service day, whichever comes first, cleared on logout and on deregistration or reset, and kept out of device backups and logs; the basis is contract. The tablet copy is an open Legal item (ASM-34): Legal gave a conditional view only and needs the agreements in docs/advice/legal/, whether tablets are restaurant-owned and whether staff log in individually or share a login; if Legal says no or the conditions do not fit the appetite, the fallback is no list, MSG-17 only (PDC-23 option B). The customer-facing wording and the paid-order case are for Legal to confirm (ASM-20, ASM-21, ASM-30, ASM-32).
- Untrusted input: none new. The cancel reason takes one of four fixed values set by the service; no free text is stored or shown.
- Data flow D3 (PDC-23): the last list of waiting orders the tablet read from the orders service (what each order holds, including what was ordered and where), kept on the tablet so it can still show a list when a read fails (REQ-11). Visible to that restaurant's staff only, who already see these orders. Retention: replaced at the next successful read, and in any case kept for 24 hours or until the end of the service day, whichever comes first; cleared on logout and when the tablet is deregistered or reset. Shown only after a device lock or app login; kept out of device backups and logs. Basis: contract (needed to run the restaurant's orders); Legal confirms before the gate (ASM-34). Not sent anywhere else.
- Data flow D1 (PDC-07): every order with `placed_at`, `answered_at` and `cancel_reason`, from the orders service, kept in the orders store, visible to the orders service and, through the orders API, to the customer app and the restaurants service. Retention: as long as the orders service keeps order records; this phase adds no deletion rule. Basis: contract (needed to run the order); Legal confirms before the gate. Not sent in events (the events flow D2 is rejected), not logged beyond the order record.
- Migration: orders in memory when wave 1 lands are lost (REQ-35, REQ-36, CAP-06); there is no back-fill. Wave 2 adds no schema migration, but at switch-on the orders that have waited N minutes or more are cleared once (REQ-39, REQ-40).
- Rollback: if the deadline is switched off, orders stay waiting as in wave 1 and the stored fields stay on the order; nothing already cancelled is reinstated, including the orders cleared at switch-on. Wave 1 cannot be rolled back to memory without losing orders again.
- Operations: the switch-on of wave 2 is an explicit release step run by Release & Ops outside 17:00 to 22:00, with the backlog count recorded first (REQ-40). N is one agreed value (10 minutes, ASM-14, ASM-17 to be confirmed by the Release & Ops Lead); changing it is a release (REQ-31). The release time of wave 1 is chosen outside dinner service (REQ-35).
- Money: payments and refunds are out of scope. This PRD adds no money behaviour and the customer message says nothing about money (PDC-12). What the existing cancel path does for a paid order is not known; it is for Legal and the Tech Lead to confirm (ASM-21, ASM-30).

## constraints

- Budget (PDC-03): medium appetite, 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app) and 2 waves. The Tech Lead sized the chosen shape at about 9.5 M (wave 1 about 4.5 M, wave 2 about 5 M) against a wave of about 6 M, a stated guess (ASM-04, ASM-26). That leaves little margin. The appetite is not extended by default; growth past about two waves is a new decision.
- Wave 1 does not start until the hosting owner of tiffin-orders confirms a persistent disk or database for orders that survives restart and redeploy (ASM-25); the Product Lead brings that answer before the gate (PDC-18). If there is none, the store becomes a bigger task or a separate initiative this one waits for, and the budget comes back to the outline.
- Wave 2 is built and released only if the wave 1 baseline shows 10% or more of dinner-service orders unanswered by a restaurant 10 minutes after they were placed (PDC-17, REQ-23). Above 15% wave 2 would trip its own kill line, so ASM-10 or N must be revisited before release.
- The restaurants service reads orders through the orders API, not events (PDC-07).
- Every consumer that reads only the status is its own task to list and check at grounding; this PRD names the requirement (REQ-10), not the list (ASM-24, ASM-16).
- No new order status (an L task that would raise the budget, PDC-08).
- The customer is told in the app only: no push, no SMS.

## non-goals

**Won't**
- Payments and refunds: out of scope in the brief; this PRD adds no money behaviour and the customer message says nothing about money.
- Choosing or assigning a courier: out of scope in the brief.
- Menus and prices: out of scope in the brief.
- Ratings: out of scope in the brief.
- Anything after the restaurant starts cooking: out of scope in the brief.
- Auto-accepting an unanswered order: commits a restaurant that never agreed.
- Push or SMS to the customer: a new channel (an L task) with no sign of one in the repos.
- Money behaviour for a paid order cancelled as no_answer: payments and refunds are out of the brief; this initiative adds none and says nothing about money to the customer, so the wording makes no promise about what the existing cancel path does.

**Later**
- Changes to the support console (a fourth repo), including recording a support cancel with reason support, which needs the orders service to know who cancels: cut from this phase by the owner's delegate (PDC-11); a later initiative takes it. Until then a cancel from an actor the service cannot identify is recorded as reason unknown (REQ-03).
- Restaurant nudges and reminders: depend on a tablet client not in these repos; about 4 M more.
- Console queue sorted by wait time: overlaps the deadline once it exists; the budget cannot hold it.

**Adjacent live PRDs:** none. `docs/prd` holds no live PRD.

**Surfaces met and where they stand:** the customer (in), restaurant staff on the tablet (in), support (phones as today; console out, Later), couriers and other consumers of the orders API and events (unchanged status values, checked at grounding, REQ-10), release and operations (in, CAP-06).

**Discovered:** none beyond the console, which the outline already decided (cut, PDC-11).

## assumptions

| ID | Assumption | Evidence | Dependent REQs | If false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | unanswered orders are frequent enough at dinner time to overwhelm support | assumed | REQ-23, REQ-25 | The shape is not worth its cost; kill | Product Manager, release; shown false if the wave 1 baseline shows few orders unanswered by a restaurant | accepted-risk |
| ASM-02 | no launch or campaign date applies | assumed | none | A date reshapes the phases | Product Manager, release | accepted-risk |
| ASM-03 | dinner-time orders exceed what support can phone | assumed | REQ-23 | Support relief is smaller than hoped | Product Manager, release | accepted-risk |
| ASM-04 | one wave is about 6 M | assumed | none | The budget fit changes | Tech Lead, grounding | carried |
| ASM-05 | in-app wording is a way to tell the customer | assumed | REQ-12, REQ-32, REQ-33 | Customers still phone; a channel is needed | Product Manager, release | accepted-risk |
| ASM-06 | auto-cancel with reason no_answer is a clear no for the customer | assumed | REQ-32 | Wording is reworked; customers phone anyway | Product Manager, release | accepted-risk |
| ASM-07 | the restaurants service can ask the orders API instead of events | assumed | REQ-11, REQ-21, REQ-22 | A second path needs building; the budget rises | Tech Lead, grounding | carried |
| ASM-08 | support's cancel records reason support | assumed | REQ-03, REQ-15 | Until the console initiative, a support cancel is recorded as unknown (REQ-03) | Tech Lead, grounding | carried |
| ASM-09 | an accept at the moment the deadline fires gets one clear result | assumed | REQ-20 | The race needs a different rule | Tech Lead, grounding | carried |
| ASM-10 | restaurants answer within 10 minutes often enough that a 15% kill line is a real test | assumed | REQ-25 | The kill line is too loose or too tight | Product Manager, release | accepted-risk |
| ASM-11 | 10 minutes is acceptable to restaurants and customers | assumed | REQ-25, REQ-31 | N changes and the thresholds are restated | Release & Ops Lead, release | accepted-risk |
| ASM-12 | no counts or call logs exist today | declared | REQ-09 | A baseline can be pulled from them | Product Manager, prd-gate | confirmed |
| ASM-13 | the production store keeps timer state across restarts | observed | none | Closed: refuted by the Tech Lead from tiffin-orders/app/store.py (PDC-05); orders and their time live only in process memory, so wave 1 makes the store durable (PDC-05) | Tech Lead | refuted |
| ASM-14 | N (about 10 minutes) can be set with the Release & Ops Lead | none | REQ-25, REQ-31 | The PM must set N without ops | Release & Ops Lead, prd-gate | open |
| ASM-15 | a missed sweep is caught by the next sweep | none | REQ-26, REQ-28 | Orders can stay waiting; the kill line fires | Tech Lead, grounding | carried |
| ASM-16 | no other event consumers exist | none | REQ-10 | Another consumer must be checked | Tech Lead, grounding | carried |
| ASM-17 | N is not agreed with ops | declared | REQ-25 | As ASM-14 | Release & Ops Lead, prd-gate | confirmed |
| ASM-18 | timer state survives a restart | observed | none | Closed: refuted by the Tech Lead from tiffin-orders/app/store.py, as ASM-13 (PDC-05) | Tech Lead | refuted |
| ASM-19 | a timer survives a restart so every order is answered | observed | none | Closed: refuted by the Tech Lead from tiffin-orders/app/store.py, as ASM-13 (PDC-05); this was the kill assumption of the earlier shape | Tech Lead | refuted |
| ASM-20 | the customer-facing wording is acceptable | none | MSG-01 to MSG-04 | The PRD follows Legal's wording | Legal Adviser, prd-gate | open |
| ASM-21 | the existing cancel path behaves the same for a paid order cancelled as no_answer | declared | REQ-34 | Legal or the Tech Lead finds money is not handled; the PRD says what happens to it or the shape waits | Legal Adviser, prd-gate | confirmed |
| ASM-22 | a customer who has the app open sees a change within 30 seconds | assumed | REQ-13, REQ-14 | The number is changed | Tech Lead, grounding | carried |
| ASM-23 | the console shows the orders API's refusal and the no_answer cancel as they are, with no console change | none | REQ-19 | The console initiative is pulled earlier | Tech Lead, grounding | carried |
| ASM-24 | every consumer that reads only the status treats a no_answer cancel as an ordinary cancel | none | REQ-10 | Each such consumer is a task | Tech Lead, grounding | carried |
| ASM-25 | a persistent disk or database exists for orders | declared | REQ-01, REQ-02 | The store becomes a bigger task or a separate initiative this one waits for; the budget returns to the outline; wave 1 does not start | Release & Ops Lead, prd-gate | confirmed |
| ASM-26 | one wave is about 6 M and the chosen shape is about 9.5 M over 2 waves | assumed | none | The budget fit changes | Tech Lead, grounding | carried |
| ASM-27 | the orders service restarts rarely enough that a restart while orders wait is an outage, not the normal case | declared | REQ-26 | Restarts at dinner time are routine and the 11-minute promise is often qualified by outage time | Release & Ops Lead, prd-gate | confirmed |
| ASM-28 | release outside dinner service is possible | declared | REQ-35 | Orders are lost at the dinner peak; the release waits or the loss is told to customers | Release & Ops Lead, prd-gate | confirmed |
| ASM-29 | unanswered orders are frequent | assumed | REQ-23 | As ASM-01 | Product Manager, release | accepted-risk |
| ASM-30 | what the existing cancel path does for a paid order | declared | REQ-34 | As ASM-21 | Legal Adviser, prd-gate | confirmed |
| ASM-31 | support cannot phone every silent restaurant at dinner time | assumed | REQ-23 | Support relief is smaller than hoped | Product Manager, release | accepted-risk |
| ASM-32 | the wording is not confirmed by Legal | declared | MSG-01 to MSG-04, MSG-13 | The PRD follows Legal's wording | Legal Adviser, prd-gate | confirmed |
| ASM-33 | the tablet's list can be rebuilt from the orders API after a restaurants service restart | none | REQ-11 | The tablet loses waiting orders on a restart; a task is added | Tech Lead, grounding | carried |
| ASM-34 | keeping every customer's order durably (what they ordered and where) falls under the contract basis, and so does the tablet's copy of the last list of waiting orders (D3, PDC-23) | declared | REQ-01 | Legal sets a retention rule or consent; the store is reworked | Legal Adviser, prd-gate | confirmed |
| ASM-35 | the existing cancel path works on orders placed days or weeks earlier, so the one-off clearing at switch-on can cancel them; and the orders service can tell how long an order has waited at switch-on, so only orders that have waited N minutes or more are cleared, and the time left to show a waiting order (N minus the wait so far) can be read from placed_at | none | REQ-24, REQ-39 | The clearing needs its own cancel step, or old orders stay waiting and the kill line must exclude them; the budget may rise | Tech Lead, grounding | carried |
| ASM-36 | customers who are offered to cancel and reorder after N minutes return to the app and act on it (the red team's rival bet; not relied on by this shape) | assumed | none | A cheaper 1-wave shape would have worked | Product Manager, release; shown false if wave 1 shows customers who wait past N minutes do not return | accepted-risk |

Kill assumptions: ASM-01 (accepted as a risk, settled by the wave 1 baseline) and ASM-25 (wave 1 does not start without it). ASM-13, ASM-18 and ASM-19 were the kill assumptions of the earlier shape, a deadline on orders held in memory; they are refuted, and this shape is the answer to them. Assumptions that repeat one fact (ASM-01 and ASM-29, ASM-03 and ASM-31, ASM-14 and ASM-17, ASM-21 and ASM-30, ASM-20 and ASM-32) are carried separately because the outline carries them separately.

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | How the problem's evidence is recorded | A assumed, no counts; B hold for counts; C assumed plus a baseline | C | Keeps the lane moving without pretending we have counts; wave 1 produces the baseline | Outline, "How often does a new order go unanswered" (Q1) |
| PDC-02 | Why now | A no dated trigger; B name a date; C harm low | A | States the pressure the brief gives without inventing a date | Outline, "Is there a trigger" (Q2) |
| PDC-03 | Budget: medium appetite, 3 repos, 2 waves, phased | A medium 3 repos 2 waves phased; B small 1 wave; C small deadline without a store | A | The problem needs both the store and the deadline; the store and the baseline come first and the deadline is gated on the baseline | Outline, "How big may this get" (Q3) |
| PDC-04 | Scope: SCP-01, SCP-02, SCP-06 in wave 1; SCP-03, SCP-04, SCP-05 in wave 2 | as PDC-03 | A | Wave 1 ships useful on its own; wave 2 is released only if the baseline shows the problem is frequent | Outline, "How big may this get" (Q3) |
| PDC-05 | Shape: durable store then deadline | A durable store then deadline; B store and visibility only; C deadline without a store; D no-build | A | The only priced shape in budget that keeps its promise after a restart, with a baseline before the costly part | Outline, "Which shape do we build" (Q4) |
| PDC-06 | Exposures accepted: the customer sees declined or that the restaurant did not respond; a silent restaurant loses the order (wave 2) | A E1, E2, D1, D2; B E1, E2, D1; C E1, D1 | B | Accepts what the job needs and keeps the reason in one service | Outline, "Which exposures and data do we accept" (Q5) |
| PDC-07 | Data accepted: every order with placed_at, answered_at and cancel_reason kept durably in the orders service; reason and time not in events | as PDC-06 | B | Data stays in one service; the restaurants service asks the orders API | Outline, "Which exposures and data do we accept" (Q5) |
| PDC-08 | States: existing statuses plus cancel_reason | A existing statuses plus reason; B new statuses; C one outcome for decline and silence | A | Meets the job inside the budget without an L task | Outline, "What does each order state mean" (Q6) |
| PDC-09 | Success, kill and guardrail numbers (the wave 2 success number is replaced by PDC-22) | A 10 minutes / 15% / 5 points; B 5 minutes / 25%; C Product Lead sets | A, amended: report the share answered before the deadline and the share of no_answer; count only while the service is up and report outage minutes; the baseline comes from wave 1; the Product Lead sets the wave 2 go number | Numbers that can fail, from data the shape keeps, with the guess named | Outline, "What number says it worked" (Q7) |
| PDC-10 | Lifecycle: create, change and dependency-lost in; retire out; dependency-lost covers a lost order store and a silent restaurant | as PDC-08 | A | Meets the job inside the budget; nothing after cooking starts is in scope | Outline, "What does each order state mean" (Q6) |
| PDC-11 | The support console is cut from this phase and a later initiative takes it | A cut; B later; C bring in (4 repos) | A | The job is met without the console and the budget stays at 3 repos | Outline, "Does this phase change the support console" (Q8), carried from readiness Q1 |
| PDC-12 | The customer message says nothing about money | A say nothing; B not charged; C refund on its way | A | Promises nothing we have not checked; Legal's answer can change it later | Outline, "When a paid order is cancelled ... does the message say anything about money" (Q9), carried from readiness Q2 |
| PDC-13 | The success promise is 11 minutes, and the message says N minutes | A 11 minutes, "about N"; B 10 minutes with a tighter sweep; C keep "10 minutes" | A | Matches what customers wait: N plus the sweep of up to 1 minute | Outline, "Does the success measure promise 10 minutes or nearly 11" (Q10), carried from readiness Q3 |
| PDC-14 | Unanswered orders being frequent is accepted as a risk settled by the wave 1 baseline | A accepted risk; B refuted; C confirmed | A | No count exists; only wave 1 produces one | Outline, "Are unanswered orders frequent enough" (Q11), carried from readiness Q5 |
| PDC-15 | Open assumptions are closed by group: bets accepted at release, code facts carried to grounding with the Tech Lead, N and Legal answers brought before the gate, the no-counts fact checked by the PM at the gate | A by group; B also ask outside parties now; C one at a time | A | Each group has its right owner | Outline, "How do we close the remaining open assumptions" (Q12), carried from readiness Q6 |
| PDC-16 | Size: 38 requirements over 6 capabilities, more than 3 per capability | n/a | n/a | Each capability has seven negative paths and spans two waves; the extra requirements are the negative paths, the outage rule and the release handling the earlier candidate lacked | write-prd |
| PDC-17 | The wave 2 gate: release wave 2 only if 10% or more of dinner-service orders were unanswered by a restaurant 10 minutes after they were placed, over the 2-week baseline | A 10% or more; B 20% or more; C 5% or more | A | High enough that a real share of customers is waiting, low enough that a small count does not hold wave 2 back, and below the 15% kill line; above 15% ASM-10 or N is revisited before release; MSG-11 promises no time. Both numbers are guesses until wave 1 reports | Readiness, "The number that gates wave 2" (Q8), answered by the Product Lead acting for the owner |
| PDC-18 | ASM-25 (a persistent store for orders) stays open: the Product Lead brings the hosting owner's answer before the gate; wave 1 does not start until then; if none, reshape or a store initiative | A confirmed; B refuted; C open | C | A kill assumption is not accepted or refuted without a check; nobody in the team can see production hosting | Readiness, "How do we close ASM-25" (Q9) |
| PDC-19 | ASM-27, ASM-28 (Release & Ops) and ASM-30, ASM-32, ASM-34 (Legal) stay open for the decision packet; the closes under PDC-14 and PDC-15 stand | A open for the packet; B ask now; C accept as risks | A | Only those parties can settle them; Legal answers ASM-34 before wave 1 stores customer data and ASM-30, ASM-32 before wave 2 is released | Readiness, "How do we close the assumptions only outside parties can settle" (Q10) |
| PDC-20 | Wave 2 success is the share of dinner-service orders the customer cancels while still waiting, at least one third below the wave 1 baseline, over the first 2 weeks after wave 2; the 11-minute promise is a guardrail; a near-zero or too-small baseline is for the Product Lead to judge, who proposes a replacement measure then (no call count, PDC-26), and a drop counts only while no_answer is under 15% and the accepted share is inside its guardrail. Replaced by PDC-22, which counts only the first 10 minutes | A customer cancels one third lower, 11 minutes a guardrail; B restaurant answers at least the baseline; C 11 minutes as success | A | A customer's own action can make it fail, from data REQ-09 already reports; it replaces the success threshold of PDC-09, whose 11-minute figure counted what the product did | Readiness, "Wave 2 success" (Q7) |
| PDC-21 | Orders still waiting from wave 1 when the deadline is switched on: cleared once (replaced by PDC-24, which clears only orders that have waited N minutes or more) at switch-on, outside 17:00 to 22:00, with reason no_answer, shown to the customer as MSG-04, reported as legacy backlog and left out of the no_answer share, the success number, the 15% kill line and the 15-minute guardrail; the switch-on is a Release & Ops release step with the backlog count recorded first | A leave them waiting; B clear once as no_answer; C clear once as unknown (MSG-05) | B | The restaurant never answered, so the existing reason, state and message are true; every order ends in a yes or a no; counts stay clean. A customer sees "did not respond" on an old order and there is one burst of cancels. Settled by the Product Lead acting for the owner, provisional until the decision packet | Readiness, "Orders still waiting when wave 2 switches on" (Q11) |
| PDC-22 | Wave 2 success counts only customer cancels within 10 minutes of placed_at while the order is still waiting, in the wave 1 baseline and in wave 2, at least one third lower; the window stays 10 minutes (at most N if N goes below 10, baseline re-cut); orders cleared at switch-on are left out; REQ-09 reports the share within 10 minutes and as any cancel while waiting; a near-zero or too-small baseline is for the Product Lead to judge, who proposes a replacement measure then (no call count, PDC-26); the two guardrail conditions stay | A count only cancels within 10 minutes in both periods; B keep any cancel while waiting; C reorder share | A | Both periods are counted over the same first 10 minutes, so the deadline cannot make the number true by itself; it uses data REQ-09 already reports. The owner is told it measures only early cancels. Settled by the Product Lead acting for the owner, provisional until the decision packet. It replaces PDC-20 | Readiness, "Which customer cancels count for the wave 2 success number" (Q12) |
| PDC-23 | The tablet keeps a copy of the last list of waiting orders it read, as its own data flow D3 (not PDC-07's rejected events flow D2): tablet storage only, that restaurant's staff only, basis contract, replaced at the next successful read; conditions: kept for 24 hours or until the end of the service day, whichever comes first, cleared on logout and when the tablet is deregistered or reset, shown only after a device lock or app login, kept out of device backups and logs. ASM-34 and the tablet copy stay open Legal items | A accept D3 with the conditions; B reject it, MSG-17 only and nothing kept | A | Staff keep a list when an order is most likely to be missed and the data stays with the restaurant that already sees it. Fallback: if Legal says no or the conditions do not fit the appetite, switch to B. Settled by the Product Lead acting for the owner, provisional until the decision packet; the conditions come from Legal's conditional view, not a firm Legal answer | Readiness, "Tablet keeps a copy of waiting orders" (Q13) |
| PDC-24 | At switch-on only orders that have waited N minutes (10) or more from placed_at are cleared once, outside 17:00 to 22:00, with reason no_answer, shown as MSG-04 and reported as legacy backlog; an order placed less than N minutes earlier follows the normal deadline (REQ-25) from its own placed_at and counts in the wave 2 numbers (no_answer share, success number, 15% kill line, 11-minute guardrail); the backlog count uses the same cut; the cut moves with N. Replaces PDC-21 | A clear all; B clear only orders that have waited N minutes; C clear all, plain message for newer ones | B | MSG-04 is true for every cancelled order and no good order is lost. Settled by the Product Lead acting for the owner, provisional until the decision packet | Readiness, "Fresh orders at switch-on" (Q14) |
| PDC-25 | Round 6 of the readiness loop is used up with one should-fix left (V5, notes citing a deleted paper): accept, go upstream or stop | A accept; B upstream; C stop | A | Only a should-fix was left, no requirement, message or number is affected, and the findings fell every round; promote rewords the notes to cite the code path or PDC-05. Answered by the owner | Readiness, "Round 6 (the one extension) is used up" (Q16) |
| PDC-26 | The success measure stands as it is: no count of calls to support is added in this phase; the open question about a call count is closed; if the wave 1 baseline is too small to show a drop, the Product Lead sets the "too small" line and proposes a replacement measure then | A keep the measure as it is; B add the call count once a log exists; C hold the PRD until counts exist | A | No call log exists (ASM-12); the wave 1 baseline gives the first counts; B and C add cost before any count exists. Answered by the owner | Readiness, "Count calls to support about an unanswered order?" (Q17) |
| PDC-27 | Promote candidate 2 to the live PRD | A candidate 2; B candidate 1; C neither, revise | A | "i look at it and i like that candidate" (the owner); candidate 2 is the only candidate with handover yes; candidate 1 fails seven material rows | Promote, "Which candidate do you promote?" (Q18) |

**Challenge**

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | one job, written without the brief's solution words |
| C2 | asked | PDC-02 |
| C3 | asked | PDC-05 |
| C4 | asked | PDC-06, PDC-07, PDC-12 |
| C5 | settled | no live PRD to touch |
| C6 | asked | PDC-09, PDC-14, PDC-15 |
| C7 | asked | PDC-09, PDC-13 |
| C8 | asked | PDC-08 |
| C9 | asked | PDC-10 |
| C10 | asked | PDC-03 |
| C11 | asked | PDC-01 |
| C12 | asked | PDC-03, PDC-11 |

## seams

- Customer → tiffin-customer-app: sees waiting, accepted, declined, cancelled, not found and, in wave 2, no answer.
- Restaurant staff → tiffin-restaurants (the tablet): answers orders, sees why an order left the queue, and its list is rebuilt from the orders API; reads the reason from the orders API.
- Support → tiffin-console (not changed, PDC-11): accepts or cancels as today; phones restaurants; is told before the wave 1 release.
- Orders, their times and reason, and in wave 2 the deadline → tiffin-orders: owns the order, its answer, the reason, the store and the deadline.
- Release → Release & Ops Lead: owns the wave 1 release time and the storage.

## open-questions

None. The one open question, whether to add a count of calls to support, was closed by the owner at Q17: the success measure stands as it is and no call count is added in this phase (PDC-26).

## states

| ID | State | Meaning | Mover | Settled by |
|---|---|---|---|---|
| STA-01 | waiting | status placed; the restaurant has not answered | The restaurant (tablet), support (console) or, in wave 2, the deadline moves it out | PDC-08 |
| STA-02 | accepted | status accepted; the restaurant said yes | Restaurant or support | PDC-08 |
| STA-03 | declined | status cancelled with reason restaurant; the restaurant said no | Restaurant | PDC-08 |
| STA-04 | no-answer | status cancelled with reason no_answer; the restaurant did not answer within N minutes of the order being placed (wave 2) | The deadline | PDC-08 |
| STA-05 | other-cancel | status cancelled with reason customer or, for a cancel by an actor the service cannot identify, unknown; reason support only once a later initiative lets the service tell who is acting | The customer or support | PDC-08 |

Lifecycle of the order (PDC-10): create is in (the order is kept durably from the moment it is placed, with placed_at); change is in (an accept or cancel, recorded with answered_at and the reason, and in wave 2 a late answer told clearly); retire is out (nothing after the restaurant starts cooking is in scope); dependency-lost is in (a lost order store is handled by refusing orders that cannot be kept, and orders lost at the wave 1 release are told to the customer; a silent restaurant is cancelled at the deadline in wave 2, overdue orders are cancelled within 1 minute of the service being back, and orders that have waited N minutes or more from placed_at when the deadline is switched on are cleared once with reason no_answer, REQ-39; newer ones follow the normal deadline).

## messages

| ID | When it shows | What it tells the person | REQ |
|---|---|---|---|
| MSG-01 | Customer, while the order is waiting and the deadline is on (wave 2) | "Waiting for {restaurant} to confirm your order. They have about {time left} minutes; if they do not answer, we will cancel it and tell you." ({time left} is N for an order placed after the switch-on, and N minus W for an order that had already waited W minutes at the switch-on.) Says what is happening and what will happen next | REQ-24 |
| MSG-02 | Customer, order accepted | "{restaurant} accepted your order." Says it is coming; nothing to do | REQ-13 |
| MSG-03 | Customer, restaurant declined | "{restaurant} cannot make your order, so it is cancelled. You can order again or choose another restaurant." | REQ-14 |
| MSG-04 | Customer, no answer, including an order cleared at switch-on (wave 2) | "{restaurant} did not respond in time, so your order is cancelled. You can order again or choose another restaurant." Says nothing about money (PDC-12) | REQ-32 |
| MSG-05 | Customer, cancelled by the customer or by someone not identified | Names who cancelled when known ("You cancelled this order") and says they can order again; with an unknown actor it says "This order was cancelled." and that they can order again | REQ-15 |
| MSG-06 | Customer, the state cannot be checked | "We cannot check your order right now. Your order is not lost; try again in a moment." | REQ-16 |
| MSG-07 | Tablet, an answer to an order the deadline or the switch-on clearing cancelled (wave 2) | "This order was cancelled at {time} because no answer came in time. It cannot be accepted now. Nothing more to do." | REQ-18 |
| MSG-08 | Tablet, an answer to an order already answered (wave 2) | "This order was already {accepted or cancelled} by {the restaurant, the customer or someone else} at {time}. Nothing more to do." | REQ-19 |
| MSG-09 | Tablet, an order left the queue not by the staff's answer (wave 2) | Wording rule: names the reason (the customer cancelled, or no answer came in time) and the time, and says nothing more is needed | REQ-21 |
| MSG-10 | Tablet, the reason cannot be shown (wave 2) | "This order is no longer open. We cannot show why right now." | REQ-22 |
| MSG-11 | Customer, while the order is waiting in wave 1 (no deadline yet) | "Waiting for {restaurant} to confirm your order. We will show the answer here as soon as they give it." Says what is happening and where the answer will appear; promises no time | REQ-12 |
| MSG-12 | Customer, the order cannot be placed because it cannot be kept | "We could not place your order. Nothing has been ordered; please try again in a moment." | REQ-06 |
| MSG-13 | Customer, the order cannot be found (unknown or lost at the release) | "We cannot find this order. If you placed it just before our update, it may have been lost; please order again." | REQ-17 |
| MSG-14 | Support, before the wave 1 release | Wording rule: names the release time, says orders placed before it will be lost, and says what to tell a customer who asks (order again, and that the loss was announced) | REQ-36 |
| MSG-15 | Tablet, an answer to an order the service no longer knows | "This order no longer exists, so it cannot be answered. It has been removed from your list. Nothing more to do." | REQ-38 |
| MSG-16 | Staff on the tablet or the customer in the app, an answer or a cancel could not be saved | "We could not save that. Nothing has changed; please try again in a moment." Says what happened and what to do | REQ-05 |
| MSG-17 | Staff on the tablet, the list of waiting orders cannot be read from the orders service | "We cannot load your orders right now. The list below may be out of date; try again in a moment." Says what happened and what to do | REQ-11 |

## manifest

```json
{
 "id": "INIT-TIF-010",
 "candidate": null,
 "supersedes": null,
 "read": [
  "docs/outline/INIT-TIF-010.md",
  "docs/prd/INIT-TIF-010/1.md",
  "docs/readiness/INIT-TIF-010/questions.md",
  "docs/readiness/INIT-TIF-010/report.md",
  "config/service-catalog-drivestream-lab.yaml",
  "prayog-skills/skills/write-prd/references/prd-schema.md"
 ],
 "sources": [
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-010.md",
   "commit": "0ebdd050b868afe98c706e638bf97ddad1dd295f",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "run-readiness",
   "ref": "V5",
   "what": "V5 (should-fix): the notes of ASM-13, ASM-18 and ASM-19 cited a paper deleted at the PRD gate; reworded at promote to cite the code path and PDC-05",
   "effect": "none on any requirement, message or number",
   "accepted_by": "owner (Q16, PDC-25)"
  },
  {
   "source": "outline",
   "what": "the outline is committed on the initiative branch and not yet on the integration branch",
   "effect": "the PRD may change if the outline does"
  },
  {
   "source": "assumption",
   "ref": "ASM-01",
   "what": "unanswered orders are frequent enough at dinner time to overwhelm support",
   "effect": "if false, the shape is not worth its cost",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-02",
   "what": "no launch or campaign date applies",
   "effect": "if false, the stated default applies",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-03",
   "what": "dinner-time orders exceed what support can phone",
   "effect": "if false, the stated default applies",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-04",
   "what": "one wave is about 6 M",
   "effect": "the budget fit changes; the Tech Lead restates the sizes"
  },
  {
   "source": "assumption",
   "ref": "ASM-05",
   "what": "in-app wording is a way to tell the customer",
   "effect": "if false, the stated default applies",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-06",
   "what": "auto-cancel with reason no_answer is a clear no for the customer",
   "effect": "if false, the stated default applies",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-07",
   "what": "the restaurants service can ask the orders API instead of events",
   "effect": "a second path is built; the budget rises"
  },
  {
   "source": "assumption",
   "ref": "ASM-08",
   "what": "support's cancel records reason support",
   "effect": "until the console initiative, a support cancel is recorded as unknown (REQ-03); nothing in this phase changes"
  },
  {
   "source": "assumption",
   "ref": "ASM-09",
   "what": "an accept at the moment the deadline fires gets one clear result",
   "effect": "the race needs a different rule"
  },
  {
   "source": "assumption",
   "ref": "ASM-10",
   "what": "restaurants answer within 10 minutes often enough that a 15% kill line is a real test",
   "effect": "if false, the stated default applies",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-15",
   "what": "a missed sweep is caught by the next sweep",
   "effect": "orders can stay waiting; the kill line fires"
  },
  {
   "source": "assumption",
   "ref": "ASM-16",
   "what": "no other event consumers exist",
   "effect": "another consumer must be checked and may need a task"
  },
  {
   "source": "assumption",
   "ref": "ASM-22",
   "what": "a customer who has the app open sees a change within 30 seconds",
   "effect": "the number in REQ-13 and REQ-14 is changed"
  },
  {
   "source": "assumption",
   "ref": "ASM-23",
   "what": "the console shows the orders API's refusal and the no_answer cancel as they are, with no console change",
   "effect": "the console initiative is pulled earlier"
  },
  {
   "source": "assumption",
   "ref": "ASM-24",
   "what": "every consumer that reads only the status treats a no_answer cancel as an ordinary cancel",
   "effect": "each such consumer is a task"
  },
  {
   "source": "assumption",
   "ref": "ASM-26",
   "what": "one wave is about 6 M and the chosen shape is about 9.5 M over 2 waves",
   "effect": "the budget fit changes; the Tech Lead restates the sizes"
  },
  {
   "source": "assumption",
   "ref": "ASM-29",
   "what": "unanswered orders are frequent",
   "effect": "if false, the shape is not worth its cost",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-31",
   "what": "support cannot phone every silent restaurant at dinner time",
   "effect": "if false, the stated default applies",
   "accepted_by": "Product Lead acting for the owner (PDC-14, PDC-15)"
  },
  {
   "source": "assumption",
   "ref": "ASM-35",
   "what": "the existing cancel path works on orders placed days or weeks earlier, and the orders service can tell how long an order has waited at switch-on",
   "effect": "the clearing at switch-on needs its own cancel step or its own wait-time cut, or old orders stay waiting; the budget may rise"
  },
  {
   "source": "assumption",
   "ref": "ASM-33",
   "what": "tablet list rebuilt from the orders API after a restaurants restart",
   "effect": "the tablet loses waiting orders when the restaurants service restarts; a task is added"
  },
  {
   "source": "promote",
   "ref": "Q18 A",
   "what": "choosing candidate 2 accepts about 9.5 M over 2 waves (a wave is about 6 M, a stated guess), a wave 2 that waits on the wave 1 baseline, and a lost order for a silent restaurant",
   "effect": "the budget may rise; wave 2 may never ship; a restaurant that stays silent loses the order",
   "accepted_by": "owner (resolve-decisions Q2)"
  },
  {
   "source": "review",
   "ref": "fold-unapplied",
   "what": "readiness fold Q17 lists OPQ-02 as a target and as a question to close; the check cannot be satisfied both ways, PDC-26 closes the question and its row is removed",
   "effect": "the prd gate check keeps reporting fold-unapplied; the paper follows the owner's answer, not the check",
   "accepted_by": "owner (resolve-decisions Q5)"
  },
  {
   "source": "assumption",
   "ref": "ASM-11",
   "what": "10 minutes is acceptable to restaurants and customers",
   "effect": "if false, N changes and the thresholds are restated",
   "accepted_by": "owner (resolve-decisions Q6)"
  },
  {
   "source": "assumption",
   "ref": "ASM-36",
   "what": "customers return to the app and act on an offer after N minutes (the rival's bet)",
   "effect": "if true, a cheaper 1-wave shape would have worked; nothing here relies on it",
   "accepted_by": "owner (resolve-decisions Q3)"
  },
  {
   "source": "review",
   "ref": "declared-answers",
   "what": "ASM-17, ASM-21, ASM-30, ASM-32, ASM-34, ASM-25, ASM-27 and ASM-28 were confirmed by the owner on behalf of the Legal Adviser or the Release & Ops Lead without a document",
   "effect": "if the role later says otherwise the assumption reopens; ASM-25 is the wave 1 kill assumption",
   "accepted_by": "owner (resolve-decisions Q9, Q11, Q12, Q13, Q14, Q15, Q16, Q17)"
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
  "Q9",
  "Q10",
  "Q11",
  "Q12"
 ],
 "ids": {
  "caps": [
   {
    "id": "CAP-01",
    "journeys": [
     "JRN-01",
     "JRN-02",
     "JRN-03",
     "JRN-04"
    ],
    "scope": [
     "SCP-01"
    ]
   },
   {
    "id": "CAP-02",
    "journeys": [
     "JRN-01",
     "JRN-02",
     "JRN-03"
    ],
    "scope": [
     "SCP-02"
    ]
   },
   {
    "id": "CAP-03",
    "journeys": [
     "JRN-06",
     "JRN-07"
    ],
    "scope": [
     "SCP-03"
    ]
   },
   {
    "id": "CAP-04",
    "journeys": [
     "JRN-05",
     "JRN-07",
     "JRN-08",
     "JRN-09"
    ],
    "scope": [
     "SCP-04"
    ]
   },
   {
    "id": "CAP-05",
    "journeys": [
     "JRN-05",
     "JRN-08",
     "JRN-09"
    ],
    "scope": [
     "SCP-05"
    ]
   },
   {
    "id": "CAP-06",
    "journeys": [
     "JRN-04"
    ],
    "scope": [
     "SCP-06"
    ]
   }
  ],
  "reqs": [
   {
    "id": "REQ-01",
    "cap": "CAP-01",
    "evidence": "live",
    "journeys": [
     "JRN-01",
     "JRN-04"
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
     "JRN-02"
    ]
   },
   {
    "id": "REQ-04",
    "cap": "CAP-01",
    "evidence": "unit",
    "journeys": [
     "JRN-01",
     "JRN-02"
    ]
   },
   {
    "id": "REQ-05",
    "cap": "CAP-01",
    "evidence": "unit",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-06",
    "cap": "CAP-01",
    "evidence": "unit",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-07",
    "cap": "CAP-01",
    "evidence": "unit",
    "journeys": [
     "JRN-02"
    ]
   },
   {
    "id": "REQ-08",
    "cap": "CAP-01",
    "evidence": "unit",
    "journeys": [
     "JRN-02"
    ]
   },
   {
    "id": "REQ-09",
    "cap": "CAP-01",
    "evidence": "live",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-10",
    "cap": "CAP-01",
    "evidence": "inspection",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-11",
    "cap": "CAP-01",
    "evidence": "live",
    "journeys": [
     "JRN-03"
    ]
   },
   {
    "id": "REQ-12",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-01",
     "JRN-03"
    ]
   },
   {
    "id": "REQ-13",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-01"
    ]
   },
   {
    "id": "REQ-14",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-02"
    ]
   },
   {
    "id": "REQ-15",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-02"
    ]
   },
   {
    "id": "REQ-16",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-03"
    ]
   },
   {
    "id": "REQ-17",
    "cap": "CAP-02",
    "evidence": "live",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-18",
    "cap": "CAP-03",
    "evidence": "unit",
    "journeys": [
     "JRN-06"
    ]
   },
   {
    "id": "REQ-19",
    "cap": "CAP-03",
    "evidence": "unit",
    "journeys": [
     "JRN-06"
    ]
   },
   {
    "id": "REQ-20",
    "cap": "CAP-03",
    "evidence": "unit",
    "journeys": [
     "JRN-07"
    ]
   },
   {
    "id": "REQ-21",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-22",
    "cap": "CAP-03",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-23",
    "cap": "CAP-04",
    "evidence": "inspection",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-24",
    "cap": "CAP-04",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-25",
    "cap": "CAP-04",
    "evidence": "live",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-26",
    "cap": "CAP-04",
    "evidence": "live",
    "journeys": [
     "JRN-08"
    ]
   },
   {
    "id": "REQ-27",
    "cap": "CAP-04",
    "evidence": "unit",
    "journeys": [
     "JRN-07"
    ]
   },
   {
    "id": "REQ-28",
    "cap": "CAP-04",
    "evidence": "unit",
    "journeys": [
     "JRN-08"
    ]
   },
   {
    "id": "REQ-29",
    "cap": "CAP-04",
    "evidence": "unit",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-30",
    "cap": "CAP-04",
    "evidence": "live",
    "journeys": [
     "JRN-08"
    ]
   },
   {
    "id": "REQ-31",
    "cap": "CAP-04",
    "evidence": "inspection",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-32",
    "cap": "CAP-05",
    "evidence": "live",
    "journeys": [
     "JRN-05",
     "JRN-08"
    ]
   },
   {
    "id": "REQ-33",
    "cap": "CAP-05",
    "evidence": "live",
    "journeys": [
     "JRN-05",
     "JRN-08"
    ]
   },
   {
    "id": "REQ-34",
    "cap": "CAP-05",
    "evidence": "inspection",
    "journeys": [
     "JRN-05"
    ]
   },
   {
    "id": "REQ-35",
    "cap": "CAP-06",
    "evidence": "inspection",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-36",
    "cap": "CAP-06",
    "evidence": "inspection",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-37",
    "cap": "CAP-06",
    "evidence": "live",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-38",
    "cap": "CAP-06",
    "evidence": "live",
    "journeys": [
     "JRN-04"
    ]
   },
   {
    "id": "REQ-39",
    "cap": "CAP-04",
    "evidence": "live",
    "journeys": [
     "JRN-09"
    ]
   },
   {
    "id": "REQ-40",
    "cap": "CAP-04",
    "evidence": "inspection",
    "journeys": [
     "JRN-09"
    ]
   }
  ],
  "journeys": [
   "JRN-01",
   "JRN-02",
   "JRN-03",
   "JRN-04",
   "JRN-05",
   "JRN-06",
   "JRN-07",
   "JRN-08",
   "JRN-09"
  ],
  "contracts": [
   {
    "id": "CTR-01",
    "provider": "tiffin-orders",
    "consumer": "tiffin-customer-app"
   },
   {
    "id": "CTR-02",
    "provider": "tiffin-orders",
    "consumer": "tiffin-restaurants"
   }
  ],
  "open_questions": [],
  "states": [
   {
    "id": "STA-01",
    "name": "waiting",
    "meaning": "status placed; the restaurant has not answered",
    "mover": "The restaurant (tablet), support (console) or, in wave 2, the deadline moves it out",
    "decision": "PDC-08"
   },
   {
    "id": "STA-02",
    "name": "accepted",
    "meaning": "status accepted; the restaurant said yes",
    "mover": "Restaurant or support",
    "decision": "PDC-08"
   },
   {
    "id": "STA-03",
    "name": "declined",
    "meaning": "status cancelled with reason restaurant; the restaurant said no",
    "mover": "Restaurant",
    "decision": "PDC-08"
   },
   {
    "id": "STA-04",
    "name": "no-answer",
    "meaning": "status cancelled with reason no_answer; the restaurant did not answer within N minutes of the order being placed (wave 2)",
    "mover": "The deadline",
    "decision": "PDC-08"
   },
   {
    "id": "STA-05",
    "name": "other-cancel",
    "meaning": "status cancelled with reason customer or, for a cancel by an actor the service cannot identify, unknown; reason support only once a later initiative lets the service tell who is acting",
    "mover": "The customer or support",
    "decision": "PDC-08"
   }
  ],
  "messages": [
   {
    "id": "MSG-01",
    "req": "REQ-24",
    "text": "\"Waiting for {restaurant} to confirm your order. They have about {time left} minutes; if they do not answer, we will cancel it and tell you.\" ({time left} is N for an order placed after the switch-on, and N minus W for an order that had already waited W minutes at the switch-on.) Says what is happening and what will happen next"
   },
   {
    "id": "MSG-02",
    "req": "REQ-13",
    "text": "\"{restaurant} accepted your order.\" Says it is coming; nothing to do"
   },
   {
    "id": "MSG-03",
    "req": "REQ-14",
    "text": "\"{restaurant} cannot make your order, so it is cancelled. You can order again or choose another restaurant.\""
   },
   {
    "id": "MSG-04",
    "req": "REQ-32",
    "text": "\"{restaurant} did not respond in time, so your order is cancelled. You can order again or choose another restaurant.\" Says nothing about money (PDC-12)"
   },
   {
    "id": "MSG-05",
    "req": "REQ-15",
    "text": "Names who cancelled when known (\"You cancelled this order\") and says they can order again; with an unknown actor it says \"This order was cancelled.\" and that they can order again"
   },
   {
    "id": "MSG-06",
    "req": "REQ-16",
    "text": "\"We cannot check your order right now. Your order is not lost; try again in a moment.\""
   },
   {
    "id": "MSG-07",
    "req": "REQ-18",
    "text": "\"This order was cancelled at {time} because no answer came in time. It cannot be accepted now. Nothing more to do.\""
   },
   {
    "id": "MSG-08",
    "req": "REQ-19",
    "text": "\"This order was already {accepted or cancelled} by {the restaurant, the customer or someone else} at {time}. Nothing more to do.\""
   },
   {
    "id": "MSG-09",
    "req": "REQ-21",
    "text": "Wording rule: names the reason (the customer cancelled, or no answer came in time) and the time, and says nothing more is needed"
   },
   {
    "id": "MSG-10",
    "req": "REQ-22",
    "text": "\"This order is no longer open. We cannot show why right now.\""
   },
   {
    "id": "MSG-11",
    "req": "REQ-12",
    "text": "\"Waiting for {restaurant} to confirm your order. We will show the answer here as soon as they give it.\" Says what is happening and where the answer will appear; promises no time"
   },
   {
    "id": "MSG-12",
    "req": "REQ-06",
    "text": "\"We could not place your order. Nothing has been ordered; please try again in a moment.\""
   },
   {
    "id": "MSG-13",
    "req": "REQ-17",
    "text": "\"We cannot find this order. If you placed it just before our update, it may have been lost; please order again.\""
   },
   {
    "id": "MSG-14",
    "req": "REQ-36",
    "text": "Wording rule: names the release time, says orders placed before it will be lost, and says what to tell a customer who asks (order again, and that the loss was announced)"
   },
   {
    "id": "MSG-15",
    "req": "REQ-38",
    "text": "\"This order no longer exists, so it cannot be answered. It has been removed from your list. Nothing more to do.\""
   },
   {
    "id": "MSG-16",
    "req": "REQ-05",
    "text": "\"We could not save that. Nothing has changed; please try again in a moment.\" Says what happened and what to do"
   },
   {
    "id": "MSG-17",
    "req": "REQ-11",
    "text": "\"We cannot load your orders right now. The list below may be out of date; try again in a moment.\" Says what happened and what to do"
   }
  ]
 },
 "problem": {
  "frequency": "not measured; at dinner time support cannot phone every silent restaurant",
  "cost": "customers wait with no answer and phone support; support time per call",
  "source": "the support lead's intake",
  "evidence": "assumed",
  "workaround": "support spots the unanswered order in the console and phones the restaurant; today an order is also lost whenever the orders service restarts"
 },
 "budget": {
  "repos": 3,
  "waves": 2,
  "decision": "PDC-03"
 },
 "scope": {
  "phase": 1,
  "repos": [
   "tiffin-orders",
   "tiffin-restaurants",
   "tiffin-customer-app"
  ],
  "in": [
   {
    "id": "SCP-01",
    "what": "Wave 1: keep every order durably, with placed_at, answered_at and cancel_reason, so a restart no longer loses orders and the unanswered share can be counted"
   },
   {
    "id": "SCP-02",
    "what": "Wave 1: the customer sees waiting, accepted or declined"
   },
   {
    "id": "SCP-03",
    "what": "Wave 2: a late or double answer gets a clear refusal on the tablet (not the console)"
   },
   {
    "id": "SCP-04",
    "what": "Wave 2, released only if the wave 1 baseline shows unanswered orders are frequent: an order unanswered after N minutes is cancelled with reason no_answer, overdue orders are cancelled within 1 minute of the service being back, and orders that have already waited N minutes or more at switch-on are cleared once (newer ones follow the normal deadline)"
   },
   {
    "id": "SCP-05",
    "what": "Wave 2: the customer is told in-app that the restaurant didn't respond, with no words about money"
   },
   {
    "id": "SCP-06",
    "what": "Wave 1 release: orders in memory when the release lands are lost; release outside dinner service (17:00 to 22:00) and tell support beforehand"
   }
  ],
  "wont": [
   {
    "what": "Payments and refunds",
    "why": "out of scope in the brief; this PRD adds no money behaviour and the customer message says nothing about money"
   },
   {
    "what": "Choosing or assigning a courier",
    "why": "out of scope in the brief"
   },
   {
    "what": "Menus and prices",
    "why": "out of scope in the brief"
   },
   {
    "what": "Ratings",
    "why": "out of scope in the brief"
   },
   {
    "what": "Anything after the restaurant starts cooking",
    "why": "out of scope in the brief"
   },
   {
    "what": "Auto-accepting an unanswered order",
    "why": "commits a restaurant that never agreed"
   },
   {
    "what": "Push or SMS to the customer",
    "why": "a new channel (an L task) with no sign of one in the repos"
   },
   {
    "what": "Money behaviour for a paid order cancelled as no_answer",
    "why": "payments and refunds are out of the brief; this initiative adds none and says nothing about money to the customer, so the wording makes no promise about what the existing cancel path does"
   }
  ],
  "later": [
   {
    "what": "Changes to the support console (a fourth repo), including recording a support cancel with reason support, which needs the orders service to know who cancels",
    "why": "cut from this phase by the owner's delegate (PDC-11); a later initiative takes it"
   },
   {
    "what": "Restaurant nudges and reminders",
    "why": "depend on a tablet client not in these repos; about 4 M more"
   },
   {
    "what": "Console queue sorted by wait time",
    "why": "overlaps the deadline once it exists; the budget cannot hold it"
   }
  ],
  "discovered": []
 },
 "lifecycle": {
  "entity": "order",
  "stages": {
   "create": {
    "scope": "in",
    "decision": "PDC-10"
   },
   "change": {
    "scope": "in",
    "decision": "PDC-10"
   },
   "retire": {
    "scope": "out",
    "why": "nothing after the restaurant starts cooking is in scope",
    "decision": "PDC-10"
   },
   "dependency-lost": {
    "scope": "in",
    "decision": "PDC-10"
   }
  }
 },
 "negative_paths": {
  "CAP-01": {
   "error": "REQ-05",
   "empty": "n/a: orders held in memory at release are lost (CAP-06), so every kept order was created with these fields",
   "unavailable": "REQ-06",
   "waiting": "n/a: the capability only records answers; the wait is shown by CAP-02 and bounded by CAP-04",
   "repeat": "REQ-07",
   "unauthorized": "REQ-08",
   "partial": "REQ-05"
  },
  "CAP-02": {
   "error": "REQ-16",
   "empty": "REQ-17",
   "unavailable": "REQ-16",
   "waiting": {
    "req": "REQ-12",
    "bound": "none in wave 1; 10 minutes (N) from wave 2"
   },
   "repeat": "n/a: reopening the app only reads the order",
   "unauthorized": "n/a: no new access; the app already shows an order only to its customer",
   "partial": "REQ-15"
  },
  "CAP-03": {
   "error": "REQ-18",
   "empty": "n/a: a tablet with no left-queue orders shows nothing new",
   "unavailable": "REQ-22",
   "waiting": "n/a: the wait is bounded by CAP-04",
   "repeat": "REQ-19",
   "unauthorized": "n/a: no new access; who may answer which order is unchanged",
   "partial": "REQ-20"
  },
  "CAP-04": {
   "error": "REQ-28",
   "empty": "n/a: no waiting orders means nothing to cancel",
   "unavailable": "REQ-26",
   "waiting": {
    "req": "REQ-25",
    "bound": "10 minutes (N) from the order's placed_at, so N minus W for an order that had waited W minutes at switch-on; cancelled within 1 minute after"
   },
   "repeat": "REQ-29",
   "unauthorized": "n/a: the deadline is not an actor and has no input a user supplies",
   "partial": "REQ-28"
  },
  "CAP-05": {
   "error": "REQ-16",
   "empty": "n/a: no no_answer orders means no message",
   "unavailable": "REQ-16",
   "waiting": "n/a: the wait is shown by CAP-02 and bounded by CAP-04",
   "repeat": "REQ-33",
   "unauthorized": "n/a: no new access",
   "partial": "REQ-34"
  },
  "CAP-06": {
   "error": "REQ-37",
   "empty": "n/a: no order in progress at the release means nothing is lost",
   "unavailable": "REQ-38",
   "waiting": "n/a: the release is a single event",
   "repeat": "n/a: the release happens once",
   "unauthorized": "n/a: no new access",
   "partial": "REQ-35"
  }
 },
 "success": {
  "counted_by": "actor",
  "counted": "orders placed at dinner service (17:00 to 22:00), counted from what customers did, as the orders service records it. Wave 1: the baseline (share unanswered by a restaurant 10 minutes after placed, share answered, share the customer cancelled while still waiting within 10 minutes of placed_at and as any cancel while waiting, wait per order, peak orders passing 10 minutes in one minute) with every order found after a restart. Wave 2: the share of orders the customer cancels within 10 minutes of placed_at while still waiting, orders cleared at switch-on left out",
  "threshold": "wave 1: every order found after a restart and the baseline reported; wave 2: the share the customer cancels within 10 minutes of placed_at while still waiting is at least one third lower than the same share in the wave 1 baseline (window 10 minutes, at most N if N goes below 10 with the baseline re-cut; orders cleared at switch-on left out); if the baseline is near zero or too small to show a drop (a line the Product Lead sets once the baseline is in) the Product Lead proposes a replacement measure then (no call count, PDC-26); a drop counts only while the no_answer share (legacy backlog excluded) stays under the 15% kill line and the accepted share stays inside its guardrail",
  "window": "wave 1: its first 2 weeks of dinner service; wave 2: the first 2 weeks after wave 2",
  "lands_in": "pm-notes",
  "guardrail": {
   "counted": "the accepted share of dinner-service orders; the no_answer share (orders cleared at switch-on reported separately and left out); and the 11-minute promise (every order placed while the service is up reaches accepted, declined or no_answer within 11 minutes of placed_at, outage minutes reported)",
   "threshold": "accepted share not more than 5 points below the wave 1 baseline; no_answer share under 15%, legacy backlog excluded; every such order answered within 11 minutes of placed_at, overdue orders after an outage cancelled within 1 minute of the service being back",
   "window": "the first 2 weeks after wave 2"
  }
 },
 "data_flows": [
  {
   "data": "every order with placed_at, answered_at and cancel_reason, kept durably",
   "from": "the orders service",
   "to": "server-store",
   "who_can_see": "the orders service and, through the orders API, the customer app and the restaurants service",
   "retention": "as long as the orders service keeps order records; no deletion rule is added in this phase",
   "basis": "contract",
   "decision": "PDC-07"
  },
  {
   "data": "the last list of waiting orders the tablet read from the orders service, kept so it can still show a list when a read fails (REQ-11)",
   "from": "the orders service",
   "to": "client-storage",
   "who_can_see": "that restaurant's staff on the tablet only",
   "retention": "replaced at the next successful read; 24 hours or until the end of the service day, whichever comes first; cleared on logout and on deregistration or reset; shown only after a device lock or login; kept out of device backups and logs",
   "basis": "contract",
   "decision": "PDC-23"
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
   "what": "the customer sees declined, or the restaurant didn't respond",
   "who": "the customer, who did not enter the restaurant's answer or its absence",
   "audience": "external",
   "basis": "not-personal",
   "decision": "PDC-06"
  },
  {
   "what": "a restaurant that never answers loses the order after N minutes (wave 2) and sees it leave the tablet",
   "who": "the restaurant staff, who did not decide the cancel",
   "audience": "same",
   "basis": "not-personal",
   "decision": "PDC-06"
  }
 ],
 "assumptions": [
  {
   "id": "ASM-01",
   "from_outline": "unanswered orders are frequent enough at dinner time to overwhelm support",
   "evidence": "assumed",
   "kills_shape": true,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "the wave 1 baseline shows few orders unanswered by a restaurant at dinner service",
   "status_note": "Accepted risk (PDC-14): no count exists; the wave 1 baseline settles it. A kill assumption."
  },
  {
   "id": "ASM-02",
   "from_outline": "no launch or campaign date applies",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "a launch date is named",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-03",
   "from_outline": "dinner-time orders exceed what support can phone",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "support reports it phoned every silent restaurant",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-04",
   "from_outline": "one wave is about 6 M",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the budget fit changes; the Tech Lead restates the sizes",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-05",
   "from_outline": "in-app wording is a way to tell the customer",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "customers still phone support about the answer",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-06",
   "from_outline": "auto-cancel with reason no_answer is a clear no for the customer",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "customers phone support about a no_answer cancel",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-07",
   "from_outline": "the restaurants service can ask the orders API instead of events",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "a second path is built; the budget rises",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-08",
   "from_outline": "support's cancel records reason support",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "until the console initiative, a support cancel is recorded as unknown (REQ-03); nothing in this phase changes",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-09",
   "from_outline": "an accept at the moment the deadline fires gets one clear result",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the race needs a different rule",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-10",
   "from_outline": "restaurants answer within 10 minutes often enough that a 15% kill line is a real test",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "the first 2 weeks of wave 2 show no_answer far from 15%",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-11",
   "from_outline": "10 minutes is acceptable to restaurants and customers",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "release-ops-lead",
    "stage": "release"
   },
   "status": "accepted-risk",
   "status_note": "Accepted as a risk by the owner at /resolve-decisions (Q6); settled by real use, N can be restated.",
   "shown_false_by": "restaurants or customers do not accept a 10-minute wait in the first 2 weeks of wave 2"
  },
  {
   "id": "ASM-12",
   "from_outline": "no counts or call logs exist today",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of product-manager; no document was given, so the source is the owner's declaration. The support lead's intake names no call log.",
   "declared_by": "product-manager"
  },
  {
   "id": "ASM-13",
   "evidence": "observed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "prd-gate"
   },
   "status": "refuted",
   "status_note": "Refuted by the Tech Lead from tiffin-orders/app/store.py (PDC-05): orders are an in-process dict, no scheduler or database); the earlier shape's timer cannot survive a restart, so this shape makes the store durable first."
  },
  {
   "id": "ASM-14",
   "from_outline": "N (about 10 minutes) can be set with the Release & Ops Lead",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "release-ops-lead",
    "stage": "prd-gate"
   },
   "status": "open"
  },
  {
   "id": "ASM-15",
   "from_outline": "a missed sweep is caught by the next sweep",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "orders can stay waiting; the kill line fires",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-16",
   "from_outline": "no other event consumers exist",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "another consumer must be checked and may need a task",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-17",
   "from_outline": "N is not agreed with ops",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "release-ops-lead",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "declared_by": "release-ops-lead",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of release-ops-lead; no document was given, so the source is the owner's declaration. The same fact as ASM-14, which the owner left open at Q8."
  },
  {
   "id": "ASM-18",
   "evidence": "observed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "prd-gate"
   },
   "status": "refuted",
   "status_note": "Refuted by the Tech Lead from tiffin-orders/app/store.py, as ASM-13 (PDC-05)."
  },
  {
   "id": "ASM-19",
   "evidence": "observed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "prd-gate"
   },
   "status": "refuted",
   "status_note": "Refuted by the Tech Lead from tiffin-orders/app/store.py, as ASM-13 (PDC-05); it was the kill assumption of the earlier shape."
  },
  {
   "id": "ASM-20",
   "from_outline": "the customer-facing wording is acceptable",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "legal-adviser",
    "stage": "prd-gate"
   },
   "status": "open"
  },
  {
   "id": "ASM-21",
   "from_outline": "the existing cancel path behaves the same for a paid order cancelled as no_answer",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "legal-adviser",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of legal-adviser; no document was given, so the source is the owner's declaration.",
   "declared_by": "legal-adviser"
  },
  {
   "id": "ASM-22",
   "from_outline": "a customer who has the app open sees a change within 30 seconds",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the number in REQ-13 and REQ-14 is changed",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-23",
   "from_outline": "the console shows the orders API's refusal and the no_answer cancel as they are, with no console change",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the console initiative is pulled earlier",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-24",
   "from_outline": "every consumer that reads only the status treats a no_answer cancel as an ordinary cancel",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "each such consumer is a task",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-25",
   "from_outline": "a persistent disk or database exists for orders",
   "evidence": "declared",
   "kills_shape": true,
   "confirm_by": {
    "who": "release-ops-lead",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of release-ops-lead; no document was given, so the source is the owner's declaration. The wave 1 kill assumption is cleared on that declaration.",
   "declared_by": "release-ops-lead"
  },
  {
   "id": "ASM-26",
   "from_outline": "one wave is about 6 M and the chosen shape is about 9.5 M over 2 waves",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the budget fit changes; the Tech Lead restates the sizes",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-27",
   "from_outline": "the orders service restarts rarely enough that a restart while orders wait is an outage, not the normal case",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "release-ops-lead",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of release-ops-lead; no document was given, so the source is the owner's declaration.",
   "declared_by": "release-ops-lead"
  },
  {
   "id": "ASM-28",
   "from_outline": "release outside dinner service is possible",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "release-ops-lead",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of release-ops-lead; no document was given, so the source is the owner's declaration.",
   "declared_by": "release-ops-lead"
  },
  {
   "id": "ASM-29",
   "from_outline": "unanswered orders are frequent",
   "evidence": "assumed",
   "kills_shape": true,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "the wave 1 baseline shows few orders unanswered by a restaurant at dinner service",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-30",
   "from_outline": "what the existing cancel path does for a paid order",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "legal-adviser",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of legal-adviser; no document was given, so the source is the owner's declaration. Same fact as ASM-21 (Q11).",
   "declared_by": "legal-adviser"
  },
  {
   "id": "ASM-31",
   "from_outline": "support cannot phone every silent restaurant at dinner time",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "support reports it phoned every silent restaurant",
   "status_note": "Accepted as a risk by the Product Lead acting for the owner (PDC-15); settled by real use, shown false as stated."
  },
  {
   "id": "ASM-32",
   "from_outline": "the wording is not confirmed by Legal",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "legal-adviser",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "declared_by": "legal-adviser",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of legal-adviser; no document was given, so the source is the owner's declaration. The same fact as ASM-20, which the owner left open at Q10."
  },
  {
   "id": "ASM-33",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the tablet loses waiting orders when the restaurants service restarts; a task is added",
   "status_note": "Carried to grounding with the Tech Lead as owner (PDC-15)."
  },
  {
   "id": "ASM-35",
   "evidence": "none",
   "kills_shape": false,
   "confirm_by": {
    "who": "tech-lead",
    "stage": "grounding"
   },
   "status": "carried",
   "if_false": "the clearing needs its own cancel step, or old orders stay waiting and the kill line must exclude them; the budget may rise",
   "status_note": "Raised by PDC-21 and widened by PDC-24 to the wait-time cut; carried to grounding with the Tech Lead as owner."
  },
  {
   "id": "ASM-34",
   "evidence": "declared",
   "kills_shape": false,
   "confirm_by": {
    "who": "legal-adviser",
    "stage": "prd-gate"
   },
   "status": "confirmed",
   "status_note": "Confirmed by the owner at /resolve-decisions, declared on behalf of legal-adviser; no document was given, so the source is the owner's declaration.",
   "declared_by": "legal-adviser"
  },
  {
   "id": "ASM-36",
   "from_outline": "customers who are offered to cancel and reorder after N minutes return to the app and act on it (the red team's rival bet, not relied on by this shape)",
   "evidence": "assumed",
   "kills_shape": false,
   "confirm_by": {
    "who": "product-manager",
    "stage": "release"
   },
   "status": "accepted-risk",
   "shown_false_by": "wave 1 shows customers who wait past N minutes do not return to the app",
   "status_note": "Recorded at /resolve-decisions (Q3) so the cheaper rival stays testable; accepted as a risk by the owner."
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
   "q": "Q2"
  },
  {
   "id": "PDC-03",
   "kind": "budget",
   "source_stage": "outline",
   "q": "Q3"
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
   "q": "Q4"
  },
  {
   "id": "PDC-06",
   "kind": "exposure",
   "source_stage": "outline",
   "q": "Q5"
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
   "q": "Q6"
  },
  {
   "id": "PDC-09",
   "kind": "success",
   "source_stage": "outline",
   "q": "Q7"
  },
  {
   "id": "PDC-10",
   "kind": "scope",
   "source_stage": "outline",
   "q": "Q6"
  },
  {
   "id": "PDC-11",
   "kind": "scope-change",
   "source_stage": "outline",
   "q": "Q8",
   "carried_from": "readiness Q1"
  },
  {
   "id": "PDC-12",
   "kind": "user-visible",
   "source_stage": "outline",
   "q": "Q9",
   "carried_from": "readiness Q2"
  },
  {
   "id": "PDC-13",
   "kind": "success",
   "source_stage": "outline",
   "q": "Q10",
   "carried_from": "readiness Q3"
  },
  {
   "id": "PDC-14",
   "kind": "assumption",
   "source_stage": "outline",
   "q": "Q11",
   "carried_from": "readiness Q5"
  },
  {
   "id": "PDC-15",
   "kind": "assumption",
   "source_stage": "outline",
   "q": "Q12",
   "carried_from": "readiness Q6"
  },
  {
   "id": "PDC-16",
   "kind": "scope",
   "source_stage": "write-prd"
  },
  {
   "id": "PDC-17",
   "kind": "success",
   "source_stage": "readiness",
   "q": "Q8"
  },
  {
   "id": "PDC-18",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q9"
  },
  {
   "id": "PDC-19",
   "kind": "assumption",
   "source_stage": "readiness",
   "q": "Q10"
  },
  {
   "id": "PDC-20",
   "kind": "success",
   "source_stage": "readiness",
   "q": "Q7",
   "replaced_by": "PDC-22"
  },
  {
   "id": "PDC-21",
   "kind": "user-visible",
   "source_stage": "readiness",
   "q": "Q11",
   "replaced_by": "PDC-24"
  },
  {
   "id": "PDC-22",
   "kind": "success",
   "source_stage": "readiness",
   "q": "Q12"
  },
  {
   "id": "PDC-23",
   "kind": "data-flow",
   "source_stage": "readiness",
   "q": "Q13"
  },
  {
   "id": "PDC-24",
   "kind": "user-visible",
   "source_stage": "readiness",
   "q": "Q14"
  },
  {
   "id": "PDC-25",
   "kind": "prd-escalation",
   "source_stage": "readiness",
   "q": "Q16"
  },
  {
   "id": "PDC-26",
   "kind": "success",
   "source_stage": "readiness",
   "q": "Q17",
   "closes": [
    "OPQ-02"
   ]
  },
  {
   "id": "PDC-27",
   "kind": "promote",
   "source_stage": "promote",
   "q": "Q18"
  }
 ],
 "challenge": {
  "C1": "settled",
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
  "q": "Q18",
  "chosen_n": 2,
  "readiness_recommended": 2,
  "why": "i look at it and i like that candidate",
  "answers": []
 },
 "handoff": {
  "stage": "write-prd",
  "outcome": "promoted",
  "forge": {
   "title": "prd: INIT-TIF-010",
   "body-from": "docs/prd/INIT-TIF-010.md",
   "includable": [
    "docs/prd/INIT-TIF-010.md",
    "docs/readiness/INIT-TIF-010/report.md",
    "docs/readiness/INIT-TIF-010/questions.md"
   ]
  }
 },
 "review": {
  "cycle": 1,
  "status": "resolved",
  "entries": [
   {
    "q": "Q2",
    "from": "review unowned-con Q18-A",
    "answer": "A",
    "declared_by": null
   },
   {
    "q": "Q3",
    "from": "review rival-bet-missing red-team",
    "answer": "A",
    "declared_by": null
   },
   {
    "q": "Q4",
    "from": "review guardrail-fit success",
    "answer": "A",
    "declared_by": null
   },
   {
    "q": "Q5",
    "from": "review later-lane fold-unapplied",
    "answer": "A",
    "declared_by": null
   },
   {
    "q": "Q1",
    "from": "review later-lane assumption-open-at-gate",
    "answer": "A (assumptions Q6 to Q17: ASM-11 accepted-risk; ASM-12, 21, 30, 34, 25, 27, 28 confirmed by declaration; ASM-14, 17, 20, 32 left open for the outside party's answer)",
    "declared_by": "legal-adviser, release-ops-lead, product-manager"
   }
  ],
  "comments": [
   "ASM-04, 07, 08, 09, 15, 16, 22, 23, 24, 26, 33 and 35 are carried to grounding: the Tech Lead checks them there",
   "ASM-14 (Q8) and ASM-20 (Q10) were left open by the owner while their paired facts ASM-17 (Q9) and ASM-32 (Q13) were confirmed: the owner must reconcile the pairs; the prd gate waits for ASM-14 and ASM-20",
   "The owner declared six facts on behalf of an outside role with no document (see the declared-answers callout)"
  ]
 }
}
```
