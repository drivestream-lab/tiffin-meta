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
supersedes: null
---

# INIT-TIF-016 — Every order gets a clear yes or no quickly (PRD)

## summary
- Job: a customer who has placed an order knows within 11 minutes whether the food is coming, at dinner time too, without calling support.
- Shape (PDC-03): an order nobody answers is declined automatically 10 minutes after it was placed, and the customer sees the result with its reason. Budget 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (PDC-14). The restaurants' tablet changes in one place only: its accept route shows staff the refusal (PDC-12).
- One answer per order: the restaurant's accept and the automatic decline never both succeed; a declined order is final, and an accept after the decline is recorded is refused, and staff who tap it read "This order was declined and cannot be made." (MSG-07).
- Cost of this shape (PDC-12): nothing takes a declined order off the restaurant's tablet and staff are not told before they tap; they learn only when they tap accept and read MSG-07, which names no customer, no reason and no blame. Staff may make an order the customer was told is declined before they tap; nothing is charged either way.
- A way to stop the automatic decline that takes effect within 5 minutes, and operations are told if it does not; it applies only to orders placed while it is on. Support keeps the console's existing accept and cancel actions while an order waits; the console is not changed (PDC-10).
- Success: support contacts about unanswered orders per 100 orders fall by at least half over 4 weeks (PDC-07). Guardrail: delivered orders per 100 placed fall by no more than 3 points.
- Adjacent changes: none; no live PRD exists. Supersedes: none.
- Release conditions outside the build (PDC-09): restaurants are told before switch-on, and the Legal Adviser confirms the partner agreement allows an automatic decline; the switch is rehearsed before launch. The notice is the only way staff learn of the rule before a tap. Also before switch-on: the retention period of the order record is named (owner: the Chief of Staff; not known today), and support has the script "the restaurant did not answer in time" (PDC-13).
- Size: about 5.5 to 6 M against a stated guess of 6 M per wave, so no slack; sized by the Tech Lead from the code (ASM-03, MAN-2817).
- Open: the problem's frequency is assumed (ASM-01; early read ASM-10); no authorisation hold (ASM-14); one production instance, which Release & Ops cannot confirm yet and commits to set before switch-on (ASM-16); the retention period of the order record (a release condition, Chief of Staff). After an outage, orders past their 10th minute are declined within 1 minute of recovery (REQ-15, PDC-16).

## intent
Today a new order shows on the restaurant's tablet and someone there accepts or rejects it. When nobody does, the customer waits without knowing, and finds out only by calling support; support spots such orders in the console and phones the restaurant, and at dinner time cannot keep up. After this PRD, every new order ends in a clear yes or no without a person phoning anyone: the customer sees waiting, then the result with its reason. Support stops phoning restaurants for unanswered orders and keeps the console's existing accept and cancel actions. Restaurant staff are not told by the tablet that an order was declined; they find out when they tap accept and read that the order was declined and cannot be made.

## job
Job: the customer who has placed an order knows within 11 minutes whether the food is coming (the 10-minute bound plus 1). Shapes considered (PDC-03): auto-decline after 10 minutes, with or without a tablet change (chosen, with the late accept refused in words staff read on the tablet and no other tablet change: the only priced shape that gives every order an answer inside 3 repos and one wave), reminders to restaurants only (no guaranteed answer), a console overdue queue (support still phones each restaurant), no-build (the problem stays).

Problem evidence (carried; status **assumed**, PDC-01): how often orders go unanswered is unknown; the support lead reported it, nobody counted it. Cost: customers wait without an answer; support phones restaurants and cannot keep up at dinner time. Source: the support lead's brief, no count. Workaround today: support spots unanswered orders in the console and phones the restaurant. Support's tally, kept from two weeks before release, gives the baseline.

## why-now
No dated trigger (PDC-01). The reason is the standing dinner-time overload. If nothing ships: harm is high to customers who wait without an answer and medium to support, who keep phoning restaurants.

## success-measure
- Counted thing: contacts from customers to support about unanswered orders, per 100 orders placed, counted by support in its tally (an action of the customer; no new data flow).
- Threshold: fall by at least half against the two-week tally kept before release.
- Window: the 4 weeks after switch-on.
- Where it lands: the support lead's tally (pm-notes).
- Guardrail: delivered orders per 100 placed fall by no more than 3 points, over the same 4 weeks against the same weeks before switch-on. A guardrail breach is also a kill signal.
- Kill: the contacts fall by less than a quarter after 4 weeks, or the tally baseline was never kept (PDC-07).
- Early read: if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks, then reshape before switch-on (ASM-10).
- The 4 weeks, the quarter, the 3 points, the 1 in 5 and the 1 in 10 (console-message line, ASM-17) are proposals (ASM-09); the tally runs two weeks before release (ASM-12).

## actors
- Customer: places the order, waits, sees the result and its reason.
- Restaurant staff: accept or reject on the tablet; an accept after the decline is recorded is refused and they read "This order was declined and cannot be made." (MSG-07); a declined order is not taken off the tablet and staff are not told of the decline until they tap (PDC-12); told before switch-on that unanswered orders are declined after 10 minutes (release condition, PDC-09).
- Support: steps in through the console's existing accept and cancel actions, only while an order is waiting. The console is not changed: a refused change shows support nothing, and support does not see the stored decline reason (PDC-10, PDC-13); for a customer who calls about a declined order support has a script: "the restaurant did not answer in time" (PDC-13).
- Operations: stops (and restarts) the automatic decline, and is told when a change has not taken effect in time.
- Courier: not affected; a declined order never reaches one.

## capabilities
| CAP | Capability | Journeys | Scope |
|---|---|---|---|
| CAP-01 | An order nobody answers is declined automatically 10 minutes after it was placed | JRN-02 | SCP-01 |
| CAP-02 | Every order ends with one answer: accept and decline never both succeed, a declined order is final, an accept after the decline is recorded is refused | JRN-03, JRN-04 | SCP-02 |
| CAP-03 | The customer sees waiting, then the result with its reason | JRN-01, JRN-02 | SCP-03 |
| CAP-04 | Operations can stop the automatic decline, taking effect within 5 minutes, and are told when it has not | JRN-05 | SCP-04 |
| CAP-05 | The automatic decline applies only to orders placed after switch-on; support steps in with the console's existing accept and cancel actions, unchanged | JRN-04, JRN-05 | SCP-05 |

## requirements
| REQ | CAP | When | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | An order placed while the automatic decline is on has had no answer (restaurant accept or reject, support accept or cancel) 10 minutes after it was placed | The order becomes declined with the reason "no answer in time", no later than 1 minute after the 10th minute (ASM-08) | live |
| REQ-02 | CAP-01 | An order is answered (accepted, rejected or cancelled by support) before the 10th minute | It is never declined automatically; its answer stands | unit |
| REQ-03 | CAP-02 | The restaurant tries to accept an order that is already declined | The accept is refused, the order stays declined, and the staff member reads on the tablet "This order was declined and cannot be made." (MSG-07): no customer, no reason, no blame | live |
| REQ-04 | CAP-02 | An accept (restaurant or support) and the automatic decline reach the same order at the same moment, or an accept arrives after the 10th minute and before the decline is recorded (at most 1 minute after the 10th minute, REQ-01) | Exactly one takes effect: whichever is recorded first; the other is refused. The same holds for a restaurant reject or a support cancel against the automatic decline. The customer never sees one answer replaced by another | unit |
| REQ-05 | CAP-02 | Anyone (restaurant, support) tries to accept, reject or cancel an order that already has a final answer | The order does not change. On the tablet, a tap on accept shows the staff member MSG-07; the console is unchanged and shows support nothing, as today (PDC-10). Repeating an accept on an order already accepted, or a reject on one already rejected, leaves the order as it is, with no error | unit |
| REQ-06 | CAP-03 | The customer opens or returns to the order page while the order waits | The page shows waiting with no time promised (MSG-01); once the order is declined or accepted, the next time the page is opened or refreshed it shows the result (REQ-07, REQ-08), so a wait ends in an answer within 11 minutes of ordering | live |
| REQ-07 | CAP-03 | The order becomes accepted | The page shows accepted (MSG-02) | live |
| REQ-08 | CAP-03 | The order becomes declined (restaurant reject, no answer in time, or support cancel) | The page shows declined with its reason: MSG-03 only when the stored reason is "no answer in time", MSG-04 for a restaurant reject, MSG-05 for a support cancel, and MSG-06 for any other or unrecognised reason; no wording mentions money | live |
| REQ-09 | CAP-03 | The customer opens a declined order that has no stored reason (cancelled before this change) or whose reason is not "no answer in time", restaurant reject or support cancel | The page shows declined without a reason (MSG-06); it never shows MSG-03 unless the stored reason is "no answer in time" | live |
| REQ-10 | CAP-03 | The order page cannot get the order's status | The page says it cannot show the order now and to try again (MSG-09); it never shows a wrong answer | inspection |
| REQ-11 | CAP-04 | Operations switch the automatic decline off | Within 5 minutes (ASM-07) no order is declined automatically, including orders whose 10 minutes ended after the change and orders whose decline was pending before a restart: each decline checks the switch at the moment it fires, and the check reads the setting as it is then, with no stored copy older than 4 minutes. Orders waiting stay waiting and are answered by the restaurant or support through their existing accept and reject actions; orders already declined stay declined | live |
| REQ-12 | CAP-04 | Anyone other than operations tries to change the switch | The setting does not change; only operations can change it | inspection |
| REQ-13 | CAP-05 | The automatic decline is switched on, or on again after being off, by the same change operations use to switch it off | It takes effect within the same 5 minutes. Orders already waiting, and orders placed while it was off, are never declined automatically; only orders placed after switch-on are | live |
| REQ-14 | CAP-05 | Support opens a waiting order in the console | Support can accept or cancel it with the same actions the console offered before this change; nothing new to learn. When a change is refused because the order is already declined, the console shows nothing new, as today (PDC-10) | inspection |
| REQ-15 | CAP-01 | The service that declines orders has been unavailable and comes back with orders past their 10th minute still waiting | Those orders, if the switch is on and nobody answered, are declined within 1 minute of recovery (PDC-16) | live |
| REQ-17 | CAP-04 | Operations changed the switch (off or on) and 5 minutes later automatic declines still behave as before the change | The operations contact on duty is told by a written notice, sent to the contact they already use to reach the operations team, that the change has not taken effect, which change it was and since when (MSG-11); no new tool is needed | live |

## journeys
| JRN | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. The customer places an order and sees waiting (STA-01, MSG-01). 2. The restaurant accepts on the tablet within 10 minutes; the tablet shows the order as accepted. 3. The customer returns to the order page and sees accepted (STA-02, MSG-02). | CAP-03 |
| JRN-02 | 1. The customer places an order and sees waiting (STA-01, MSG-01). 2. Nobody at the restaurant answers. 3. At the 10th minute the order becomes declined (STA-03); the customer, returning to the page, sees declined and that the restaurant did not answer in time (MSG-03). 4. If the restaurant had rejected instead, the customer sees MSG-04; if support cancelled, MSG-05. | CAP-01, CAP-03 |
| JRN-03 | 1. Restaurant staff see a new order on the tablet. 2. They do not answer within 10 minutes; the order is declined (STA-03). 3. A staff member taps accept late and reads "This order was declined and cannot be made." (MSG-07). The order stays declined. A staff member who does not tap sees nothing change on the tablet (PDC-12). | CAP-02 |
| JRN-04 | 1. Support sees a waiting order in the console, in the same list as before this change (STA-01). 2. Support accepts it (STA-02) or cancels it (STA-03; the customer sees MSG-05). 3. On an order already declined, support tries to accept or cancel; the order does not change and the console shows no message, as today (PDC-10). | CAP-02, CAP-05 |
| JRN-05 | 1. Operations see the automatic decline misbehaving (for example good orders declined). 2. They switch it off; within 5 minutes no order is declined automatically and waiting orders stay waiting; if 5 minutes pass and declines continue, they receive the notice that it has not taken effect (MSG-11). 3. Later they switch it on again, the same way; only orders placed after that are declined automatically (REQ-13). | CAP-04, CAP-05 |

## negative-paths
| CAP | Path | REQ | Required behaviour | Why it matters |
|---|---|---|---|---|
| CAP-01 | error: restaurant answers at minute 10 | REQ-04 | One answer wins; the other is refused | The customer must never see an answer change |
| CAP-01 | unavailable | REQ-15 | Overdue orders are declined within 1 minute of recovery | Orders must not wait for ever because a service was down |
| CAP-01 | waiting | REQ-01 | An order waits at most 10 minutes (+1) before it is declined | Waiting needs a bound after which it is an answer |
| CAP-01 | repeat | REQ-05 | A repeated answer changes nothing | Double taps on the tablet must not error or flip the order |
| CAP-01 | partial | n/a | The tablet may still show a declined order as new until staff tap, and then they read MSG-07; accepted cost (PDC-12), softened by the notice before switch-on (PDC-09) | The tablet is not told of a decline before a tap in this shape |
| CAP-02 | error | REQ-03 | An accept after the decline is recorded is refused and staff read MSG-07 | The answer never changes, and staff are told not to make the order |
| CAP-02 | empty | n/a | No order exists to accept; the tablet only offers existing orders | Nothing to specify |
| CAP-02 | unavailable | REQ-15 | Same as CAP-01 | Same |
| CAP-02 | waiting | REQ-01 | Same as CAP-01 | Same |
| CAP-02 | repeat | REQ-05 | Same as CAP-01 | Same |
| CAP-02 | unauthorized | n/a | Existing access rules for the tablet and console are unchanged | No new access |
| CAP-02 | partial | n/a | Same as CAP-01 | Same |
| CAP-03 | error | REQ-10 | The page says it cannot show the status | A wrong or blank page misleads the customer |
| CAP-03 | empty | REQ-09 | An old cancelled order shows declined without a reason | Old orders have no stored reason |
| CAP-03 | unavailable | REQ-10 | Same as error | Same |
| CAP-03 | waiting | REQ-06 | The page shows waiting; after the bound (REQ-01) it shows the result | The wait ends in an answer |
| CAP-03 | repeat | REQ-06 | Opening the page again shows the current answer | Customers return to the page |
| CAP-03 | unauthorized | n/a | A customer sees only their own orders, as before this change | No new access |
| CAP-03 | partial | REQ-10 | Status shown only when complete | Never show a wrong answer |
| CAP-04 | error | REQ-12 | A non-operator cannot change the switch | The switch stops orders being declined |
| CAP-04 | empty | n/a | The switch always has a value | Nothing to specify |
| CAP-04 | unavailable | REQ-17 | If the change has not taken effect within 5 minutes, operations are told by a written notice (MSG-11) | Operations need to know it took effect |
| CAP-04 | waiting | REQ-11 | The switch takes effect within 5 minutes | "Quickly" needs a bound |
| CAP-04 | repeat | REQ-11 | Switching off twice changes nothing | Operations may repeat under stress |
| CAP-04 | unauthorized | REQ-12 | Only operations | Misuse would decline or keep orders wrongly |
| CAP-04 | partial | REQ-11 | Orders already declined stay declined | The answer never changes |
| CAP-05 | error | REQ-05 | Support on a declined order is refused and the order does not change; the console shows no message, as today (PDC-10) | The answer never changes |
| CAP-05 | empty | n/a | No waiting orders: the console shows none, as before this change | Nothing to specify |
| CAP-05 | unavailable | n/a | The console's availability is unchanged | Out of this PRD |
| CAP-05 | waiting | REQ-13 | Orders waiting at switch-on stay waiting for restaurant or support | Switch-on must not surprise customers |
| CAP-05 | repeat | REQ-05 | Same | Same |
| CAP-05 | unauthorized | n/a | Existing console access unchanged | No new access |
| CAP-05 | partial | REQ-13 | Orders placed while off stay exempt after switch-on | Switch-on applies only to new orders |

## contracts
| CTR | Provider | Consumer | Operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | tiffin-orders | tiffin-customer-app | Read an order's status | Status waiting, accepted or declined; for declined, the reason: restaurant declined, no answer in time, or cancelled by support; an old cancelled order has no reason, and an unrecognised reason is treated as none | A declined or accepted order never changes; reason never mentions money | Status unavailable: the app shows MSG-09 |
| CTR-02 | tiffin-orders | tiffin-restaurants | Accept an order | Accepted, or refused with the words of MSG-07 when the order is declined; the tablet's accept shows the words to staff | A declined order is never accepted; the words carry no customer, no reason and no blame | Refused: the tablet shows MSG-07 |

The tablet (tiffin-restaurants) calls the same accept and reject operations of tiffin-orders as before this change. The one change is that tiffin-orders words the refusal of a late accept (MSG-07) and the tablet's accept shows those words to staff (CTR-02, PDC-12); today the tablet drops the refusal and staff see a generic error (Tech Lead, MAN-2817). The console (tiffin-console) calls the same orders operations as before this change and is not changed (PDC-10). When it tries to change a declined order, the change is refused and the console shows nothing, as today (ASM-15 refuted, PDC-10).

## nfr
- **Security:** only operations change the switch (REQ-12). Existing access rules for customer, tablet and console are unchanged. Nothing about charging or holding money is shown or stored (ASM-14). The decline reason comes from a fixed list; no free text is rendered or stored, so there is no untrusted input.
- **Reliability:** one answer per order, exactly once (REQ-04); overdue orders are declined after an outage (REQ-15).
- **Performance:** decline within 1 minute of the 10th minute (REQ-01); the switch, off or on, takes effect within 5 minutes (REQ-11, REQ-13). The 5 minutes is confirmed with conditions (ASM-07); the 1 minute is confirmed by the Tech Lead from the code: the sweep runs every 30 seconds, worst case about 10:30 (ASM-08).
- **Observability:** every automatic decline and every refused late accept is countable per day, so operations see the switch misbehave and can tell a change has not taken effect (REQ-11, REQ-17).
- **Privacy:** the stored decline reason is attached to a customer's order, so it is personal data (Legal Adviser, MAN-2795, MAN-2819); it is the only new data kept. Seen by the customer only (PDC-13). Restaurant staff see only MSG-07, which names no customer, no reason and no blame; support sees no reason because the console is not changed (PDC-10) and uses the script "the restaurant did not answer in time". Legal's conditions (MAN-2819): the reason is erased or exported together with the order; the retention period of the order record is named before switch-on, and it is not known today (a release condition owned by the Chief of Staff; no number is invented here); basis: contract (fulfilling the order). Nothing is sent to a third party; no message goes to customers (push, SMS, email); the operations notice (MSG-11, REQ-17) goes to the operations contact and carries no personal data.
- **Migration/compatibility:** orders placed before switch-on are untouched (REQ-13); old cancelled orders have no reason (REQ-09).
- **Rollback:** the switch (CAP-04) stops new automatic declines within 5 minutes; declined orders stay declined.
- **Operations (ASM-07, confirmed with conditions by the Release & Ops Lead, MAN-2796):** the switch is a setting change only, with no new tool; tiffin-orders runs exactly 1 instance while the order store is in memory (Release & Ops, MAN-2804); pending decline timers survive a restart and each decline checks the switch when it fires; the sweep reads the setting on every run, with no cache longer than 4 minutes; the switch lives only in tiffin-orders; switching on uses the same path as switching off; before launch the switch is rehearsed, and if the change takes more than 4 minutes to take effect it becomes a runtime setting before signing. Release & Ops (MAN-2818) cannot confirm today's instance count: they commit to set exactly 1 instance and record the real count before switch-on, and there is no go-live otherwise (ASM-16). Support has the script "the restaurant did not answer in time" for calls about a declined order (PDC-13).

## constraints
- Budget: 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (PDC-14), about 5.5 to 6 M against a stated guess of 6 M per wave (a guess until our first waves are built), so no slack. Sized by the Tech Lead from the code (ASM-03, MAN-2817): the automatic decline L (no timer exists today), the one-answer rule S, the stored reason S, the switch S, the refusal words S, the tablet's accept showing the refusal about 0.5 M, the customer-app wording S to M. If the budget is exceeded, cut extra customer-app wording first, keeping the late-accept refusal and the off switch.
- Risks (Tech Lead, MAN-2817): the automatic decline works from the time the order was placed (the sweeper works from placed_at) and goes through the same locked move path as accept and cancel, so REQ-04 holds only if it does; "declined" is a reason on the existing cancelled status, not a new status.
- No new order status that every repo must take: a declined order is an existing cancelled order that carries a reason.
- The tablet changes only in showing staff the refusal of a late accept (PDC-12); no console change (PDC-10): support gets no message when a change is refused, as today; no push, SMS or email.
- Legal's conditions on the decline wording are written in REQ-08 and REQ-09 (ASM-04, confirmed with conditions). Legal's conditions on the stored reason and the staff refusal (MAN-2819, PDC-13) are written in nfr Privacy and MSG-07.
- Release conditions outside the build (PDC-09): before switch-on, restaurants are told that an order nobody answers within 10 minutes is declined, and the Legal Adviser confirms the partner agreement allows an automatic decline (PDC-09); the default sender is the Release & Ops Lead. If the agreement does not allow it, the automatic decline waits (a hold, not a rescope). No tablet banner or in-app notice: that would be build. Also before switch-on: the retention period of the order record is named (owner: the Chief of Staff; unknown today, no number invented), and support is given the script "the restaurant did not answer in time" (PDC-13).
- Before launch the Release & Ops Lead rehearses the switch (nfr operations).

## non-goals
**Won't**
- Payments and refunds: nothing is charged before the restaurant accepts.
- Courier choice or assignment: not part of the answer.
- Menus, prices and ratings: not part of the answer.
- Anything after the restaurant starts cooking: the answer is already given.
- A new order status in every repo: an L task beyond the budget; a reason on cancelled does the job.
- Support overriding a declined order: the customer's answer never changes.
- A console change (a message when a change is refused, a queue): outside the budget (PDC-14, PDC-10).
- A tablet banner or in-app notice telling restaurants about the rule: it would be build; the notice before switch-on is a release condition outside the build (PDC-09).

**Later**
- console overdue queue: the brief lists it as later.
- reminders to restaurants: the brief lists it as later.
- limit per restaurant: the brief lists it as later.
- a console message when a change is refused: support sees nothing today and keeps that (PDC-10); bring it in first if support repeats taps or phones about declined orders in 1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on (a proposal, ASM-09; ASM-17).
- taking a declined order off the tablet, and telling staff before they tap: bring it in first if staff still make food for declined orders after switch-on (PDC-12, ASM-18).
- the stored reason visible to support in the console: bring it in first if there are calls where support could not explain a decline (PDC-15, ASM-19).
- push, SMS or email to the customer: outside the budget; revisit if the success number is missed.

Adjacent lines: none; no live PRD exists. Discovered surface: taking a declined order off the tablet and telling staff before they tap are later (PDC-12); the reason visible to support in the console is later (PDC-15); telling restaurants before switch-on and the partner-agreement check, brought in as a release condition outside the build (no repo, no wave; PDC-09). A console message when a change is refused is later (PDC-10).

## assumptions
| ASM | Assumption | Evidence | REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | how often orders go unanswered today and what each costs (reported, not counted) | assumed | REQ-01 | Reshape: the problem may be too small | PM, release (support's tally); shown false if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks (a proposal, ASM-09) | accepted-risk |
| ASM-02 | orders data could give a past count | assumed | none | The tally is the only baseline | Tech Lead, grounding | carried |
| ASM-03 | this shape is about 5.5 to 6 M (about 5 to 5.5 M without the tablet's accept route) against a wave guess of 6 M, which is still unproven | observed | REQ-01 to REQ-15, REQ-17 | The budget is exceeded: cut extra customer-app wording first; keep the late-accept refusal and the off switch | Tech Lead (MAN-2817), checked from the code, done | confirmed |
| ASM-04 | Legal confirms the decline wording (MSG-03 to MSG-06 say nothing about money); conditions: MSG-03 only when the stored reason is "no answer in time", otherwise MSG-06 (REQ-08, REQ-09); no authorisation hold on the order (engineering confirms, ASM-14) | declared | REQ-08, REQ-09 | Wording changes before release | Legal Adviser (MAN-2795), done | confirmed |
| ASM-05 | the refusal tiffin-orders already returns for an order that can no longer be accepted reaches the tablet as text staff can read | observed | REQ-03 | Refuted: it is an error code the tablet drops, so staff see a generic error. tiffin-orders words the refusal (S) and the tablet's accept route shows it (about 0.5 M, tiffin-restaurants): PDC-12, PDC-14 | Tech Lead (MAN-2817), checked from the code, done | refuted |
| ASM-06 | the order page counts as told | assumed | REQ-06, REQ-08 | A customer who never reopens the page is not told; push, SMS or email comes sooner | PM, release (order-page visits and the tally) | accepted-risk |
| ASM-07 | switching the automatic decline off or on is a setting change only and takes effect within 5 minutes; conditions: tiffin-orders runs exactly 1 instance while the store is in memory; pending decline timers survive a restart and each decline checks the switch when it fires; the sweep reads the setting on every run, with no cache longer than 4 minutes; the switch lives only in tiffin-orders; switching on uses the same path; a rehearsal over 4 minutes makes it a runtime setting | declared | REQ-11, REQ-13, REQ-17 | The switch becomes a runtime setting before signing | Release & Ops Lead (MAN-2796), done | confirmed |
| ASM-08 | the decline is recorded within 1 minute of the 10th minute: the sweep runs every 30 seconds, worst case about 10:30 | declared | REQ-01, REQ-15 | The bound is widened; wording about "10 minutes" is softened | Tech Lead (MAN-2797), checked from the code, done | confirmed |
| ASM-09 | 4 weeks, a quarter, 3 points, the early-read line of 1 in 5 (20%) of all support contacts, and the console-message line of 1 in 10 (10%) of all support contacts in the 4 weeks after switch-on are proposals | assumed | none | The owner sets other numbers | PM, release | accepted-risk |
| ASM-10 | support contacts are driven by unanswered orders (the kill assumption) | assumed | REQ-01 | The shape does not move the number; stop and reshape. Shown false by contacts about unanswered orders per 100 orders falling by less than a quarter after 4 weeks; reshape before switch-on if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks (a proposal, ASM-09) | PM, release | accepted-risk |
| ASM-11 | customers revisit the order page while waiting | assumed | REQ-06, REQ-08 | A customer who never reopens the page is not told; push, SMS or email comes sooner | PM, release | accepted-risk |
| ASM-12 | the tally runs two weeks before release | assumed | none | No baseline: the kill rule applies | PM, release | accepted-risk |
| ASM-13 | orders data can give delivered per 100 placed | assumed | none | The guardrail cannot be read; the owner names another | Tech Lead, grounding | carried |
| ASM-14 | there is no authorisation hold on an order before the restaurant accepts, so a decline has nothing to release (Legal's condition on ASM-04) | none | REQ-08 | The decline wording and the switch-on wait for Legal to review again | Tech Lead, grounding | carried |
| ASM-15 | the console already shows a refusal when it tries to change a declined order | declared | REQ-05 | Refuted: the console throws and shows nothing (Tech Lead, MAN-2797). The console is not changed and the promise to tell support is removed (PDC-10) | Tech Lead (MAN-2797), done | refuted |
| ASM-16 | in production there is one instance of tiffin-orders | none | REQ-01, REQ-11, REQ-15 | If several instances hold separate stores, the owner decides before signing; Release & Ops sets exactly 1 instance and records the real count before switch-on, with no go-live otherwise (MAN-2818) | Tech Lead, grounding (Release & Ops confirms before they sign) | carried |
| ASM-17 | support does not repeat taps or phone restaurants about declined orders it cannot see refused | assumed | REQ-05, REQ-14 | If contacts about declined orders support could not see refused are 1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on (a proposal, ASM-09), bring the console message when a change is refused in first (PDC-10) | PM, release; shown false by support's tally after switch-on | accepted-risk |
| ASM-18 | a refusal at tap time is enough: staff do not make food for declined orders after switch-on | assumed | REQ-03 | Staff still make food for declined orders after switch-on: bring in taking the declined order off the tablet and telling staff before they tap (PDC-12) | PM, release; shown false if staff still make food for declined orders after switch-on | accepted-risk |
| ASM-19 | support can explain a decline to a customer with the script "the restaurant did not answer in time" and without seeing the reason | assumed | REQ-08 | Bring in the reason visible to support in the console (PDC-13) | PM, release; shown false by calls where support could not explain a decline | accepted-risk |

Outline assumptions carried word for word (`from_outline` in the manifest): ASM-01 to ASM-03, ASM-05, ASM-06, ASM-09 to ASM-13 above (ASM-10 is the outline's kill assumption). ASM-04, ASM-07, ASM-08, ASM-14 to ASM-19 are new to the PRD. Closed: ASM-10 (kill assumption accepted), the six bets (ASM-02 and ASM-13 carried), ASM-03 (confirmed, MAN-2817), ASM-04 and ASM-07 (confirmed with conditions), ASM-05 (refuted, MAN-2817), ASM-08 (confirmed), ASM-15 (refuted, PDC-10). Carried: ASM-02, ASM-13, ASM-14, ASM-16.

## decisions
| PDC | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Problem evidence recorded as assumed; tally is the baseline; no dated trigger | A assumed + tally; B past count first; C owner names a trigger | A | No delay; the tally gives the number anyway | Outline Q1 "How do we record the problem's evidence and the reason for now?" |
| PDC-02 | Budget 3 repos, 1 wave; console untouched | A 3 repos; B plus console (4); C 2 repos | A | Smallest budget that does the whole job with a tablet change | Outline Q2 "How many repos and waves, and what is in, out and later?" |
| PDC-03 | Shape: auto-decline after 10 minutes | A auto-decline; B reminders; C console queue; D no-build | A | The only shape that gives every order an answer | Outline Q3 "Which shape does the job inside the budget?" |
| PDC-04 | Accept the two exposures (customer, tablet); support is not shown the reason (PDC-10) | A accept, order page counts as told; B wait for push/SMS; C tablet ignores late accept | A | Fits the budget; the brief names no channel | Outline Q4 "Do we accept what the customer, tablet and support see, and the stored reason?" |
| PDC-05 | Accept the stored reason (data flow); replaced by PDC-13 in this shape | same as PDC-04 | A | Same | Outline Q4 (same question) |
| PDC-06 | States waiting, accepted, declined; support acts only while waiting; declined is final | A support acts while waiting; B support may accept auto-declined; C cancel only | A | Keeps the brief's one hard rule: the answer never changes | Outline Q5 "What are the order's states, and may support accept an auto-declined order?" |
| PDC-08 | Lifecycle of the order: create, change and dependency lost in; retire n/a | A support acts while waiting, declined final | A | Same as PDC-06 | Outline Q5 (same question) |
| PDC-09 | Restaurants told before switch-on, and the partner agreement checked, as a release condition outside the build | A bring in outside the build; B later; C cut | A | No build cost, answers Legal's request, and a surprise decline is the likeliest launch complaint; default sender the Release & Ops Lead | The decision on telling restaurants before the rule changes, asked of the Product Lead |
| PDC-11 | Budget 2 repos (tiffin-orders, tiffin-customer-app), 1 wave; the tablet and the console are not changed. Replaced by PDC-14: the refusal staff would read does not reach the tablet today (ASM-05 refuted) | A 2 repos; B 3 repos; C 4 repos | B | The tablet must show the refusal for staff to be told anything | The decision on the budget and what staff are told of a decline, asked of the Product Lead |
| PDC-12 | Staff learn of a decline only when they tap accept and then read "This order was declined and cannot be made." (MSG-07: no customer, no reason, no blame); tiffin-orders words the refusal (S) and the tablet's accept route shows it (about 0.5 M, tiffin-restaurants). Taking the declined order off the tablet and telling staff before they tap are later. Bet: refusal at tap time is enough (ASM-18) | A accept the cost, refusal read at tap, notice before switch-on (PDC-09); B bring in taking the order off the tablet; C cut | A | Fits the wave; nothing is charged either way and the customer's answer is unaffected | The decision on the budget and what staff are told of a decline, asked of the Product Lead (answered for the owner; the owner confirms) |
| PDC-13 | The stored decline reason is seen by the customer only; support sees nothing and has the script "the restaurant did not answer in time". Legal's conditions (MAN-2819): erased or exported with the order; refusal words say only that the order was declined and cannot be made; the retention period of the order record is named before switch-on (not known; a release condition owned by the Chief of Staff, no number invented). The reason visible to support in the console is later | A accept; B show support the reason in the console (a fourth repo) | A | Fewer people see personal data; replaces PDC-05 | The decision on who sees the stored reason, asked of the Product Lead (answered for the owner; the owner confirms) |
| PDC-15 | The stored reason visible to support in the console is later, with the signal "calls where support could not explain a decline" | A later; B bring in (a fourth repo); C cut | A | Support has the script instead; keeps 3 repos and 1 wave | The decision on who sees the stored reason, asked of the Product Lead (answered for the owner; the owner confirms) |
| PDC-14 | Budget 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave, about 5.5 to 6 M, no slack; the console is not changed. Replaces PDC-11 | A 3 repos; B 2 repos (staff never read the refusal); C 4 repos | A | Smallest budget in which staff read why an accept is refused; sized by the Tech Lead (MAN-2817) | The decision on the budget and what staff are told of a decline, asked of the Product Lead (answered for the owner; the owner confirms) |
| PDC-16 | After an outage, orders past their 10th minute are declined within 1 minute of recovery | A declined within 1 minute of recovery; B left for support | A | Every order gets an answer even after an outage; support cannot keep up at dinner time | Readiness Q9 (the owner's answer, on a card) |
| PDC-17 | Promote candidate 2: the declined order stays on the tablet and staff are told when they tap accept (MSG-07). Candidate 2 fits one wave (about 5.5 to 6 M against 6 M); candidate 1 does not (about 6 to 6.5 M) | A candidate 2; B candidate 1 | A | Fits the appetite; readiness recommended candidate 2 | Promote Q8 (the owner's answer, on a card) |
| PDC-07 | Success halving over 4 weeks; kill under a quarter or no tally; guardrail 3 points | A; B owner's numbers; C success only | A | The brief's number plus the required kill and guardrail | Outline Q6 "What number says it worked, what says it failed, and what must not get worse?" |
| PDC-10 | The console is not changed: support gets no message on a refused change, as today; the message is later | A later; B bring the console message in (4 repos); C cut the promise only | A | Keeps 3 repos and 1 wave; the Tech Lead found the console shows nothing today (ASM-15 refuted) | The decision on the console's refusal message, asked of the Product Lead |

Answered, not asked again: outline Q1 to Q6 (PDC-01, PDC-02, PDC-03, PDC-04, PDC-06, PDC-07, PDC-08) and the later answers on telling restaurants and on the console message (PDC-09, PDC-10) and the assumption closes of the first four rounds. Answered since for the owner by the Product Lead, which the owner confirms: the budget and what staff are told (PDC-11 replaced by PDC-14; PDC-12) and who sees the stored reason (PDC-05 replaced by PDC-13; PDC-15).

Product Lead constraints carried (no race at minute 10, an off switch taking effect within 5 minutes inside the 3 repos, orders placed after switch-on only, support with the existing console and declined final, Legal confirms the wording) are REQ-04, REQ-11, REQ-13, REQ-14, REQ-05 and ASM-04; the console is unchanged and shows no refusal message (PDC-10).

**Challenge** (carried from the outline)
| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | job written without the brief's solution words |
| C2 | asked | no dated trigger (PDC-01) |
| C3 | asked | four shapes priced (PDC-03) |
| C4 | asked | two exposures, one stored reason (PDC-04, PDC-12, PDC-13) |
| C5 | asked | no live PRD touched (PDC-04) |
| C6 | asked | kill threshold and wrong behaviour (PDC-07) |
| C7 | asked | success and guardrail (PDC-07) |
| C8 | asked | states and who moves them (PDC-06) |
| C9 | asked | lifecycle stages (PDC-06) |
| C10 | asked | 3 repos, 1 wave (PDC-14, PDC-02) |
| C11 | asked | assumed evidence (PDC-01) |
| C12 | asked | fits at about 5.5 to 6 M with no slack (PDC-14) |

## seams
- Customer → tiffin-customer-app → sees waiting and the result with its reason.
- Restaurant staff → tablet in tiffin-restaurants (its accept route shows the refusal) → accepts or rejects; reads MSG-07 on a late accept; is not told of a decline otherwise.
- Operations, the 10-minute timer, the one-answer rule, the stored reason and the switch → tiffin-orders.
- Support → tiffin-console (unchanged) → calls tiffin-orders to accept or cancel while waiting; a refused change shows nothing.

## open-questions
None. After an outage, orders past their 10th minute are declined within 1 minute of recovery (REQ-15, PDC-16).

## states
| STA | State | Meaning | Who moves it | Settled by |
|---|---|---|---|---|
| STA-01 | waiting | The order is placed and the restaurant has not answered; the customer sees waiting | Restaurant accepts or rejects; the 10-minute auto-decline; support accepts or cancels | PDC-06 |
| STA-02 | accepted | The restaurant will make the order | Restaurant or support, only while waiting | PDC-06 |
| STA-03 | declined | The order is closed with a reason; the answer is final | Restaurant reject, the auto-decline, or support cancel | PDC-06 |

Lifecycle of the order: create **in** (placed orders start waiting, REQ-01); change **in** (REQ-04, REQ-05); retire **n/a** (orders end as delivered or cancelled outside this initiative); dependency lost **in** (service down, REQ-15).

## messages
| MSG | When | What it tells the person | REQ |
|---|---|---|---|
| MSG-01 | Customer, order waiting | "Waiting for the restaurant to confirm your order. You can leave this page and come back; the answer will be here." No time is promised | REQ-06 |
| MSG-02 | Customer, accepted | "The restaurant accepted your order and is getting started." | REQ-07 |
| MSG-03 | Customer, declined for no answer | "The restaurant did not answer in time, so your order was not accepted. You can order again or choose another restaurant." Shown only when the stored reason is "no answer in time", otherwise MSG-06. Says nothing about money; wording confirmed by Legal with that condition (ASM-04) | REQ-08 |
| MSG-04 | Customer, restaurant rejected | "The restaurant could not take your order. You can order again or choose another restaurant." | REQ-08 |
| MSG-05 | Customer, support cancelled | "Our support team cancelled this order. You can order again or choose another restaurant." | REQ-08 |
| MSG-06 | Customer, declined order with no stored reason, or a reason other than "no answer in time" that no other message covers | "This order was not accepted. You can order again or choose another restaurant." | REQ-09 |
| MSG-07 | Restaurant staff, a tap on accept for a declined order | "This order was declined and cannot be made." Says only that; names no customer, no reason and no blame (Legal Adviser, MAN-2819). tiffin-orders words it and the tablet's accept shows it | REQ-03 |
| MSG-09 | Customer, status cannot be read | "We can't show your order right now. Please try again in a moment." | REQ-10 |
| MSG-11 | Operations contact on duty, a switch change not taken effect after 5 minutes | Wording rule: says which change (off or on) was made and when, that automatic declines still behave as before it, and that the change has not taken effect; no tool name needed | REQ-17 |

## manifest

```json
{
  "id": "INIT-TIF-016",
  "supersedes": null,
  "read": [
    "docs/outline/INIT-TIF-016.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "docs/readiness/INIT-TIF-016/report.md",
    "docs/readiness/INIT-TIF-016/questions.md",
    "docs/prd/INIT-TIF-016/2.md"
  ],
  "sources": [
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-016.md",
      "commit": "5d9ac07842e01e13f8c5941fba3c6a68267b42d1",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "outline",
      "what": "the outline is on the initiative branch, not on the integration branch",
      "effect": "the PRD may change if the outline does"
    },
    {
      "source": "assumption",
      "ref": "ASM-01",
      "what": "contacts about unanswered orders per 100 orders fall by less than half of the two-week baseline over 4 weeks, or are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-02",
      "what": "carried to tech-lead at grounding",
      "effect": "The tally is the only baseline"
    },
    {
      "source": "assumption",
      "ref": "ASM-06",
      "what": "customers who never reopen the page contact support about the order",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-09",
      "what": "the owner sets other numbers",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-11",
      "what": "order-page visits while waiting are rare",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-12",
      "what": "the tally was not kept for two weeks before release",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-13",
      "what": "carried to tech-lead at grounding",
      "effect": "the guardrail cannot be read; the owner names another"
    },
    {
      "source": "assumption",
      "ref": "ASM-10",
      "what": "contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks of the automatic decline",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-14",
      "what": "carried to tech-lead at grounding",
      "effect": "the decline wording and the switch-on wait for Legal to review again"
    },
    {
      "source": "assumption",
      "ref": "ASM-17",
      "what": "support repeats taps or phones restaurants about declined orders it cannot see refused",
      "effect": "the PRD goes on knowingly; shown false by support's tally after switch-on; if 1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on, bring the console message in first",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-16",
      "what": "one production instance of tiffin-orders is not confirmed",
      "effect": "if several instances hold separate stores, the owner decides before signing; no go-live until Release & Ops records the real count"
    },
    {
      "source": "assumption",
      "ref": "ASM-18",
      "what": "staff still make food for declined orders after switch-on",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    },
    {
      "source": "assumption",
      "ref": "ASM-19",
      "what": "calls where support could not explain a decline",
      "effect": "the PRD goes on knowingly; shown false by the stated measure",
      "accepted_by": "product-manager (acting)"
    }
  ],
  "outline_questions": [
    "Q1",
    "Q2",
    "Q3",
    "Q4",
    "Q5",
    "Q6"
  ],
  "ids": {
    "caps": [
      {
        "id": "CAP-01",
        "journeys": [
          "JRN-02"
        ],
        "scope": [
          "SCP-01"
        ]
      },
      {
        "id": "CAP-02",
        "journeys": [
          "JRN-03",
          "JRN-04"
        ],
        "scope": [
          "SCP-02"
        ]
      },
      {
        "id": "CAP-03",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ],
        "scope": [
          "SCP-03"
        ]
      },
      {
        "id": "CAP-04",
        "journeys": [
          "JRN-05"
        ],
        "scope": [
          "SCP-04"
        ]
      },
      {
        "id": "CAP-05",
        "journeys": [
          "JRN-04",
          "JRN-05"
        ],
        "scope": [
          "SCP-05"
        ]
      }
    ],
    "reqs": [
      {
        "id": "REQ-01",
        "cap": "CAP-01",
        "evidence": "live",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-02",
        "cap": "CAP-01",
        "evidence": "unit",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-03",
        "cap": "CAP-02",
        "evidence": "live",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-04",
        "cap": "CAP-02",
        "evidence": "unit",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-05",
        "cap": "CAP-02",
        "evidence": "unit",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-06",
        "cap": "CAP-03",
        "evidence": "live",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-07",
        "cap": "CAP-03",
        "evidence": "live",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-08",
        "cap": "CAP-03",
        "evidence": "live",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-09",
        "cap": "CAP-03",
        "evidence": "live",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-10",
        "cap": "CAP-03",
        "evidence": "inspection",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-11",
        "cap": "CAP-04",
        "evidence": "live",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-12",
        "cap": "CAP-04",
        "evidence": "inspection",
        "journeys": [
          "JRN-05"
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
        "evidence": "inspection",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-15",
        "cap": "CAP-01",
        "evidence": "live",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-17",
        "cap": "CAP-04",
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
        "meaning": "the order is placed and the restaurant has not answered; the customer sees waiting",
        "mover": "restaurant accepts or rejects; the 10-minute auto-decline; support accepts or cancels",
        "decision": "PDC-06"
      },
      {
        "id": "STA-02",
        "name": "accepted",
        "meaning": "the restaurant will make the order",
        "mover": "restaurant or support, only while waiting",
        "decision": "PDC-06"
      },
      {
        "id": "STA-03",
        "name": "declined",
        "meaning": "the order is closed with a reason; the answer is final",
        "mover": "restaurant reject, the auto-decline, or support cancel",
        "decision": "PDC-06"
      }
    ],
    "messages": [
      {
        "id": "MSG-01",
        "req": "REQ-06",
        "text": "Waiting for the restaurant to confirm; you can leave and come back; no time promised"
      },
      {
        "id": "MSG-02",
        "req": "REQ-07",
        "text": "The restaurant accepted your order and is getting started"
      },
      {
        "id": "MSG-03",
        "req": "REQ-08",
        "text": "Shown only when the stored reason is no answer in time, otherwise MSG-06. The restaurant did not answer in time, so your order was not accepted; you can order again or choose another restaurant; nothing about money"
      },
      {
        "id": "MSG-04",
        "req": "REQ-08",
        "text": "The restaurant could not take your order; you can order again or choose another restaurant"
      },
      {
        "id": "MSG-05",
        "req": "REQ-08",
        "text": "Our support team cancelled this order; you can order again or choose another restaurant"
      },
      {
        "id": "MSG-06",
        "req": "REQ-09",
        "text": "This order was not accepted; you can order again or choose another restaurant (declined with no stored reason or another reason)"
      },
      {
        "id": "MSG-07",
        "req": "REQ-03",
        "text": "This order was declined and cannot be made; names no customer, no reason and no blame"
      },
      {
        "id": "MSG-09",
        "req": "REQ-10",
        "text": "We can't show your order right now; try again in a moment"
      },
      {
        "id": "MSG-11",
        "req": "REQ-17",
        "text": "Wording rule: says which switch change was made and when, that automatic declines still behave as before, and the change has not taken effect"
      }
    ]
  },
  "problem": {
    "frequency": "unknown; the support tally gives the baseline",
    "cost": "customers wait without an answer; support phones restaurants and cannot keep up at dinner time",
    "source": "support lead's brief; no count",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant"
  },
  "budget": {
    "repos": 3,
    "waves": 1,
    "decision": "PDC-14"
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
        "what": "decline an unanswered new order after 10 minutes"
      },
      {
        "id": "SCP-02",
        "what": "refuse a late accept; the order stays declined"
      },
      {
        "id": "SCP-03",
        "what": "customer sees waiting, then the result with its reason"
      },
      {
        "id": "SCP-04",
        "what": "a quick way to stop the auto-decline"
      },
      {
        "id": "SCP-05",
        "what": "applies only to orders placed after switch-on; support steps in through the console as today, which shows nothing on a refused change"
      }
    ],
    "wont": [
      {
        "what": "payments and refunds",
        "why": "nothing is charged before accept"
      },
      {
        "what": "courier choice or assignment",
        "why": "not part of the answer"
      },
      {
        "what": "menus, prices and ratings",
        "why": "not part of the answer"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "the answer is already given"
      },
      {
        "what": "a new order status in every repo",
        "why": "an L task beyond the budget; a reason on cancelled does the job"
      },
      {
        "what": "support overriding a declined order",
        "why": "the customer's answer never changes"
      },
      {
        "what": "a console change (a message when a change is refused, a queue)",
        "why": "outside the budget (PDC-14, PDC-10)"
      },
      {
        "what": "a tablet banner or in-app notice for restaurants",
        "why": "it would be build; the notice is a release condition outside the build"
      }
    ],
    "later": [
      {
        "what": "console overdue queue",
        "why": "brief lists it as later"
      },
      {
        "what": "reminders to restaurants",
        "why": "brief lists it as later"
      },
      {
        "what": "limit per restaurant",
        "why": "brief lists it as later"
      },
      {
        "what": "push, SMS or email to the customer",
        "why": "outside the budget; revisit if the success number is missed"
      },
      {
        "what": "a console message when a change is refused",
        "why": "support sees nothing today and keeps that; bring it in first if support repeats taps or phones about declined orders in 1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on (a proposal, ASM-09; PDC-10, ASM-17)"
      },
      {
        "what": "taking a declined order off the tablet, and telling staff before they tap",
        "why": "bring it in first if staff still make food for declined orders after switch-on (PDC-12, ASM-18)"
      },
      {
        "what": "the stored reason visible to support in the console",
        "why": "bring it in first if there are calls where support could not explain a decline (PDC-15, ASM-19)"
      }
    ],
    "discovered": [
      {
        "what": "restaurants told before switch-on that an unanswered order is declined after 10 minutes, and the Legal Adviser confirms the partner agreement allows it",
        "cost": {
          "repos": 0,
          "waves": 0
        },
        "choice": "bring-in",
        "decision": "PDC-09"
      },
      {
        "what": "a console message when a change is refused (support sees nothing today)",
        "cost": {
          "repos": 1,
          "waves": 0
        },
        "choice": "later",
        "decision": "PDC-10"
      },
      {
        "what": "taking a declined order off the restaurants' tablet and telling staff before they tap",
        "cost": {
          "repos": 0,
          "waves": 1
        },
        "choice": "later",
        "decision": "PDC-12"
      },
      {
        "what": "the stored reason visible to support in the console",
        "cost": {
          "repos": 1,
          "waves": 0
        },
        "choice": "later",
        "decision": "PDC-15"
      }
    ]
  },
  "lifecycle": {
    "entity": "order",
    "stages": {
      "create": {
        "scope": "in",
        "decision": "PDC-08"
      },
      "change": {
        "scope": "in",
        "decision": "PDC-08"
      },
      "retire": {
        "scope": "n/a",
        "why": "orders end as delivered or cancelled outside this initiative"
      },
      "dependency-lost": {
        "scope": "in",
        "decision": "PDC-08"
      }
    }
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-04",
      "empty": "n/a: every order is placed with an answer pending",
      "unavailable": "REQ-15",
      "waiting": {
        "req": "REQ-01",
        "bound": "10 minutes plus 1"
      },
      "repeat": "REQ-05",
      "unauthorized": "n/a: no new access",
      "partial": "n/a: the tablet may still show a declined order as new until staff tap, and then they read MSG-07; accepted cost (PDC-12), softened by the notice before switch-on (PDC-09)"
    },
    "CAP-02": {
      "error": "REQ-03",
      "empty": "n/a: the tablet only offers existing orders",
      "unavailable": "REQ-15",
      "waiting": {
        "req": "REQ-01",
        "bound": "10 minutes plus 1"
      },
      "repeat": "REQ-05",
      "unauthorized": "n/a: existing access rules unchanged",
      "partial": "n/a: same as CAP-01 (PDC-12)"
    },
    "CAP-03": {
      "error": "REQ-10",
      "empty": "REQ-09",
      "unavailable": "REQ-10",
      "waiting": {
        "req": "REQ-06",
        "bound": "10 minutes plus 1"
      },
      "repeat": "REQ-06",
      "unauthorized": "n/a: a customer sees only their own orders, as today",
      "partial": "REQ-10"
    },
    "CAP-04": {
      "error": "REQ-12",
      "empty": "n/a: the switch always has a value",
      "unavailable": "REQ-17",
      "waiting": {
        "req": "REQ-11",
        "bound": "5 minutes"
      },
      "repeat": "REQ-11",
      "unauthorized": "REQ-12",
      "partial": "REQ-11"
    },
    "CAP-05": {
      "error": "REQ-05",
      "empty": "n/a: no waiting orders shows none, as before this change",
      "unavailable": "n/a: the console's availability is unchanged",
      "waiting": {
        "req": "REQ-13",
        "bound": "10 minutes plus 1"
      },
      "repeat": "REQ-05",
      "unauthorized": "n/a: existing console access unchanged",
      "partial": "REQ-13"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "customer contacts to support about unanswered orders, per 100 orders placed, in support's tally",
    "threshold": "fall by at least half against the two-week tally kept before release",
    "window": "the 4 weeks after switch-on",
    "lands_in": "pm-notes",
    "guardrail": {
      "counted": "delivered orders per 100 placed",
      "threshold": "falls by no more than 3 points",
      "window": "the same 4 weeks against the same weeks before switch-on"
    }
  },
  "data_flows": [
    {
      "data": "decline reason stored with the order",
      "from": "tiffin-orders",
      "to": "server-store",
      "who_can_see": "customer",
      "retention": "as long as the order record is kept; the period is not known, a release condition owned by the Chief of Staff; erased or exported with the order",
      "basis": "contract",
      "decision": "PDC-13"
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
      "what": "declined result with its reason on the order page",
      "who": "customer",
      "audience": "same",
      "basis": "contract",
      "decision": "PDC-04"
    },
    {
      "what": "refused late accept on the tablet",
      "who": "restaurant staff",
      "audience": "external",
      "basis": "contract",
      "decision": "PDC-04"
    }
  ],
  "assumptions": [
    {
      "id": "ASM-01",
      "from_outline": "how often orders go unanswered today and what each costs (reported, not counted)",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk: only real use settles it; shown false if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks (a proposal, ASM-09), or by the 4-week result against the tally.",
      "shown_false_by": "contacts about unanswered orders per 100 orders fall by less than half of the two-week baseline over 4 weeks, or are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks"
    },
    {
      "id": "ASM-02",
      "from_outline": "orders data could give a past count",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "if_false": "The tally is the only baseline",
      "status_note": "Carried to the Tech Lead's grounding."
    },
    {
      "id": "ASM-03",
      "from_outline": "a wave holds about 6 M",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "confirmed",
      "status_note": "Confirmed by the Tech Lead from the code (MAN-2817): about 5 to 5.5 M for orders and the customer app, 5.5 to 6 M with the tablet accept route; the wave guess of 6 M is still unproven. Risks: the decline works from placed_at through the locked move path; declined is a reason field, not a new status.",
      "if_false": "cut extra customer-app wording first; keep the late-accept refusal and the off switch",
      "declared_by": "tech-lead"
    },
    {
      "id": "ASM-04",
      "evidence": "declared",
      "kills_shape": false,
      "confirm_by": {
        "who": "legal-adviser",
        "stage": "prd-gate"
      },
      "status": "confirmed",
      "declared_by": "legal-adviser",
      "status_note": "Confirmed with conditions by the Legal Adviser (MAN-2795): MSG-03 only when the stored reason is no answer in time, otherwise MSG-06 (REQ-08, REQ-09); no authorisation hold, which engineering confirms (ASM-14). Legal Adviser again (MAN-2819), yes with conditions on the stored reason and the staff refusal: erased or exported with the order; refusal words say only that the order was declined and cannot be made; retention period named before switch-on (not known, Chief of Staff); support script \"the restaurant did not answer in time\"."
    },
    {
      "id": "ASM-05",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "if_false": "tiffin-orders words the refusal (S) and the tablet accept route shows it (about 0.5 M, tiffin-restaurants): brought in, budget 3 repos (PDC-12, PDC-14)",
      "status_note": "Refuted by the Tech Lead from the code (MAN-2817): tiffin-orders returns 409 order_is_cancelled and the tablet accept route drops it, so staff see a generic error and never read the text.",
      "declared_by": "tech-lead",
      "from_outline": "tablet client not seen, its size unchecked"
    },
    {
      "id": "ASM-06",
      "from_outline": "the order page counts as told",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk: settled by order-page visits and the tally; default if false as written.",
      "shown_false_by": "customers who never reopen the page contact support about the order"
    },
    {
      "id": "ASM-07",
      "evidence": "declared",
      "kills_shape": false,
      "confirm_by": {
        "who": "release-ops-lead",
        "stage": "prd-gate"
      },
      "status": "confirmed",
      "declared_by": "release-ops-lead",
      "status_note": "Confirmed with conditions by the Release & Ops Lead (MAN-2796, MAN-2804): setting change only; exactly 1 instance of tiffin-orders while the store is in memory; timers survive a restart and the decline checks the switch when it fires; the sweep reads the setting on every run with no cache longer than 4 minutes; switch only in tiffin-orders; a rehearsal over 4 minutes makes it a runtime setting; switching on uses the same path (REQ-11, REQ-13, nfr operations). Whether the production deployment is one instance is carried as ASM-16."
    },
    {
      "id": "ASM-08",
      "evidence": "declared",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "confirmed",
      "status_note": "Confirmed by the Tech Lead from the code (MAN-2797): the sweep runs every 30 seconds, worst case about 10:30; the 1-minute bound is kept (REQ-01, REQ-15).",
      "declared_by": "tech-lead",
      "if_false": "widen the 1-minute bound and soften the 10-minute wording"
    },
    {
      "id": "ASM-09",
      "from_outline": "4 weeks, a quarter and 3 points are proposals",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk: the owner may set other numbers; the early-read line of 1 in 5 (20%) and the console-message line of 1 in 10 (10%) of all support contacts are also proposals; default if false as written.",
      "shown_false_by": "the owner sets other numbers"
    },
    {
      "id": "ASM-11",
      "from_outline": "customers revisit the order page while waiting",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk: settled by order-page visits; default if false as written.",
      "shown_false_by": "order-page visits while waiting are rare"
    },
    {
      "id": "ASM-12",
      "from_outline": "the tally runs two weeks before release",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk: if the tally does not run two weeks before release there is no baseline and the kill rule applies.",
      "shown_false_by": "the tally was not kept for two weeks before release"
    },
    {
      "id": "ASM-13",
      "from_outline": "orders data can give delivered per 100 placed",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "if_false": "the guardrail cannot be read; the owner names another",
      "status_note": "Carried to the Tech Lead's grounding."
    },
    {
      "id": "ASM-10",
      "evidence": "assumed",
      "kills_shape": true,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "from_outline": "support contacts are driven by unanswered orders",
      "status_note": "Accepted risk: the kill assumption; the 4-week kill rule tests it, and the two pre-release tally weeks give an early read: reshape before switch-on if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks (a proposal, ASM-09).",
      "shown_false_by": "contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks of the automatic decline"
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
      "if_false": "the decline wording and the switch-on wait for Legal to review again",
      "status_note": "Carried to the Tech Lead's grounding."
    },
    {
      "id": "ASM-15",
      "evidence": "declared",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "refuted",
      "if_false": "the console shows nothing or an error: raised to the Product Lead, a console change is outside the budget",
      "status_note": "Refuted by the Tech Lead from the code (MAN-2797): the console throws and shows support nothing when a change is refused. The console is not changed and the promise to tell support is removed (PDC-10).",
      "declared_by": "tech-lead"
    },
    {
      "id": "ASM-16",
      "evidence": "none",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "grounding"
      },
      "status": "carried",
      "if_false": "if several instances hold separate stores, the owner decides before signing; Release & Ops sets exactly 1 instance and records the real count before switch-on, no go-live otherwise",
      "status_note": "Carried to the Tech Lead at grounding; the Release & Ops Lead (MAN-2818) cannot confirm the count today, commits to set exactly 1 instance and record the real count before switch-on, and Release & Ops confirms before they sign."
    },
    {
      "id": "ASM-17",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk (PDC-10): the console shows support nothing on a refused change; support will repeat taps or phone about declined orders. If 1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on, bring the console message in first (a proposal, ASM-09).",
      "shown_false_by": "support's tally after switch-on shows contacts about declined orders that support could not see refused at 1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on"
    },
    {
      "id": "ASM-18",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk (PDC-12): staff learn of a decline only when they tap accept and read MSG-07; settled by use after switch-on.",
      "shown_false_by": "staff still make food for declined orders after switch-on"
    },
    {
      "id": "ASM-19",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted risk (PDC-13): support sees no reason and uses the script \"the restaurant did not answer in time\"; settled by support's calls after switch-on.",
      "shown_false_by": "calls where support could not explain a decline"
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
      "q": "Q2"
    },
    {
      "id": "PDC-03",
      "kind": "shape",
      "source_stage": "outline",
      "q": "Q3"
    },
    {
      "id": "PDC-04",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q4"
    },
    {
      "id": "PDC-05",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q4",
      "replaced_by": "PDC-13"
    },
    {
      "id": "PDC-06",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q5"
    },
    {
      "id": "PDC-07",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q6"
    },
    {
      "id": "PDC-08",
      "kind": "scope",
      "source_stage": "outline",
      "q": "Q5"
    },
    {
      "id": "PDC-09",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q2"
    },
    {
      "id": "PDC-10",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q5"
    },
    {
      "id": "PDC-11",
      "kind": "budget",
      "source_stage": "readiness",
      "q": "Q8",
      "replaced_by": "PDC-14"
    },
    {
      "id": "PDC-12",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q8"
    },
    {
      "id": "PDC-13",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q9"
    },
    {
      "id": "PDC-14",
      "kind": "budget",
      "source_stage": "readiness",
      "q": "Q8"
    },
    {
      "id": "PDC-15",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q9"
    },
    {
      "id": "PDC-16",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q9"
    },
    {
      "id": "PDC-17",
      "kind": "promote",
      "source_stage": "promote",
      "q": "Q8"
    }
  ],
  "challenge": {
    "C1": "settled",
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
    "q": "Q8",
    "chosen_n": 2,
    "readiness_recommended": 2,
    "why": "Promote candidate 2: the declined order stays on the tablet and staff are told when they tap accept (message MSG-07).",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "forge": {
      "title": "prd: INIT-TIF-016",
      "body-from": "docs/prd/INIT-TIF-016.md",
      "includable": [
        "docs/prd/INIT-TIF-016.md",
        "docs/readiness/INIT-TIF-016/report.md",
        "docs/readiness/INIT-TIF-016/questions.md"
      ]
    }
  },
  "reopens": [
    {
      "ref": "PDC-05",
      "why": "the stored reason is seen by the customer only: staff see only the refusal words and support sees nothing"
    }
  ],
  "review": {
    "cycle": 2,
    "status": "resolved",
    "entries": [
      {
        "q": "Q13",
        "from": "review unowned-con Q8-B",
        "answer": "A: accept the cost; ASM-18 stays an accepted risk; taking the declined order off the tablet stays Later",
        "declared_by": "owner"
      },
      {
        "q": "Q14",
        "from": "review guardrail-fit success",
        "answer": "A: keep the guardrail as it is; wasted food stays covered by ASM-18's signal",
        "declared_by": "owner"
      }
    ],
    "comments": [
      "Sweep notes: ASM-02, ASM-13, ASM-14 and ASM-16 are carried to grounding (Tech Lead; Release & Ops confirms the instance count before sign-off).",
      "Neither answer changed the PRD text.",
      "PDC-12 to PDC-15 were answered for the owner by the Product Lead and are confirmed with the PRD at the gate; they were not asked again here."
    ]
  },
  "open_questions": []
}
```
