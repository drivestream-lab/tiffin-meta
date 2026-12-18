---
id: INIT-TIF-008
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.9
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: 0xbeefdead
contributors: []
model: claude-sonnet-5-5
---

# INIT-TIF-008: Every order gets a clear yes or no quickly

## job

**The job:** a customer who places an order learns soon whether their food is coming, at dinner time too, even when the restaurant stays silent. This is written without the brief's solution words; the brief's own way (a faster phone-round by support from the console) is one way to do it. Shapes considered, each priced in catalogue repos: auto-cancel at a deadline (tiffin-common, tiffin-orders, tiffin-restaurants, tiffin-customer-app); escalate to support at N1 then auto-cancel at N2 (those four plus tiffin-console), **chosen in Q3**; visibility only, with wording and an overdue queue but no deadline (tiffin-customer-app, tiffin-console, tiffin-orders), which leaves a silent restaurant unanswered; no-build, which leaves the problem.

**Problem and evidence (C11, Q1).** Some restaurants answer late and some never; the customer finds out only by calling support. No counts exist, so the problem is `assumed` from the support lead's account in the brief. Today support spots unanswered `placed` orders in the console and phones the restaurant; at dinner time they cannot keep up. Observed in code (Tech Lead, MAN-2535): the console lists `placed` orders with the restaurant phone, no timer exists in any repo, and nothing is sent to the customer.

## actors

- **Customer**: places the order, sees waiting, accepted or could not be accepted; can cancel only through the orders service (the app has no cancel button).
- **Restaurant staff** (left out by the brief): see unanswered orders on the tablet; the order leaves the tablet at N2 and a late accept is refused (X2, Q4).
- **Support agent**: sees overdue orders in the console, can accept or cancel, logged and distinguishable from a customer cancel (SCP-04).
- **The deadline (time)**: moves an unanswered order to no-answer at N2.
- Couriers are not touched: they hear only about ready orders, and anything after cooking is out of scope.

## outcome

A customer who orders gets a yes or a no within N2, and is told which, without calling anyone. Support sees what is overdue and can step in before the deadline; nothing is left unanswered if nobody does.

## why-now

Trigger: the recurring dinner-time peak, when support cannot phone restaurants fast enough; no fixed date (settled in Q1). If nothing ships: harm is high to customers at dinner time, who wait with no answer and call, and to support, who cannot keep up.

## non-goals

Out of scope: payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking (all from the brief); a new notification channel (push, email, SMS); support login and audit beyond the logged outcome record (Q2). No live PRD exists in `docs/prd`, so no adjacent line is touched.

## adjacent

None. `docs/prd` holds no live PRD.

## budget

5 repos, 3 waves (Q2): tiffin-common, tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console. Wave 1 is tiffin-common plus tiffin-orders (new statuses, timer) and must settle whether orders survive a restart before waves 2 (customer app, tablet cleanup) and 3 (console) go on. If the timer cannot be made reliable it returns to the Product Manager before more is built.

## scope

Intent: every new order gets a clear yes or no from the restaurant or, failing that, by a deadline, and the customer is told. Fit: **fits** the budget, by waves (Q2).
- **SCP-01** a deadline with an automatic outcome for unanswered new orders, restart-safe.
- **SCP-02** an answer status for every order (waiting, accepted, no) with a real decline marker and a recorded answer.
- **SCP-03** customer wording for waiting, accepted and could not be accepted.
- **SCP-04** a support queue (age-sorted, overdue-flagged, auto-refreshing) and stepping in from the console, logged.

Out: see non-goals. Later: telling a customer who has left the page, which needs a notification channel the budget does not hold; the customer app polls every 10 seconds, so until then the customer sees the answer only while the page is open.

## states

The order's states up to the answer (Q5): waiting (past N1 it is overdue, an age computed from `placed_at` and shown to support, not an order status); accepted (the restaurant, or support on its behalf); declined (the restaurant); no-answer (the deadline, at N2; the customer is told could not be accepted); cancelled by support; cancelled by customer. Only no-answer and declined are new shared statuses. The timer derives from `placed_at` and the stored status, never from in-memory state.

Lifecycle of the order (Q5): create **in** (the clock starts; SCP-01); change **in** (accept, decline, cancel while waiting; SCP-04); retire **out** (after the answer the order leaves this item; cooking and later are out of scope); dependency-lost **in** (a tablet that never shows the order, or a timer that loses it on a restart; SCP-01).

## kill-assumption

**Fails if** no-answer cancellations exceed 10% of dinner-peak orders in 2 consecutive weeks, or status-chasing calls fall less than 20% by week 4. Wrong behaviour of the shape: it cancels orders a restaurant would have taken, losing orders. The brief's main claim is `assumed` (support lead's account). The one checkable fact the shape could die on, that production keeps orders across a restart, is parked with the Tech Lead by the prd gate; if no, the timer is built to recover from stored status and the budget is re-put to the Product Lead.

## success-measure

**Success:** status-chasing calls to support per dinner peak fall at least 50% against the release baseline within 4 weeks of release. Counted from the support team's own tally (assumed to exist or be started by Support before release; with no baseline by the release gate the number cannot be judged and the gate goes back to the owner). Order outcomes land in the orders store as the recorded answer (a data flow to `server-store`, Q4).

**Guardrails:** orders reaching accepted-or-later as a share of placed orders do not fall more than 2 points against the baseline; the customer-cancel rate does not rise more than 2 points against the baseline. All numbers are bets, revised after the release baseline (Q6).

## assumptions

Carried into the PRD: some restaurants never answer and support is overwhelmed at dinner time (assumed, of problem); restaurants sometimes accept late (assumed; signal: the share of auto-cancelled orders a restaurant would have accepted, from the recorded answer); size estimates of 1 to 3 waves (assumed); customers who see only could not be accepted will not call support more (assumed; signal: support contact rate on no-answer orders against the baseline); Support tallies status-chasing calls before release (assumed); production keeps orders across a restart (none, parked with the Tech Lead); customer-facing wording needs no legal review (none, parked with the Legal Adviser and Security Engineer).

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 job, not solution | settled | job written without the brief's console or phone words; brief: "We want every order to get a clear yes or no quickly." |
| C2 why now | asked Q1 | dinner-time peak, no fixed date |
| C3 shape | asked Q3 | four shapes; escalate-then-cancel chosen |
| C4 actors | asked Q4 | customer and restaurant staff exposures; one data flow |
| C5 adjacent PRDs | settled | `docs/prd` is empty |
| C6 kill | asked Q6 | 10% no-answer; restart persistence parked |
| C7 success | asked Q6 | 50% fewer calls; two guardrails |
| C8 states | asked Q5 | six states; overdue is an age |
| C9 lifecycle | asked Q5 | create, change, dependency-lost in; retire out |
| C10 budget | asked Q2 | 5 repos, 3 waves |
| C11 problem evidence | asked Q1 | assumed, support lead's account |
| C12 scope | asked Q2 | SCP-01 to SCP-04; fits |

## questions

Asked of the Product Lead, one at a time, answered `acting` (the owner decision packet puts each to the owner before the gate). Each question's options, recommendation and answer are in the manifest.

- **Q1** (C11, C2): How sure are we the problem is as big as the brief says, and what makes this the time to fix it? Answer: A — problem assumed (support lead's account); trigger is the recurring dinner-time peak with no fixed date; baseline measured at release covering unanswered orders, restaurant answer times and support calls per dinner peak. Paper must not present assumed numbers as facts.
- **Q2** (C10, C12): How many repos and waves may this item take, and which parts are in, out, or later? Answer: B — budget 5 repos and 3 waves (tiffin-common, tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console); SCP-01 to SCP-04 in; payments, courier, menus, ratings, post-cooking, new notification channel and support login and audit out; telling a customer who has left the page later. Wave 1 is common plus orders and must settle the persistence unknown before waves 2 and 3. If the timer cannot be made reliable it comes back to the Product Manager before more is built.
- **Q3** (C3): What does the system do when a restaurant never answers? Answer: B — escalate to support at N1, auto-cancel at N2 if nobody acts; customer told waiting, then accepted or could not be accepted. N1 and N2 are placeholders set from the release baseline and N2 is what quickly means. Orders must survive a restart; a late accept after N2 must be refused so an order is never both cancelled and accepted.
- **Q4** (C4): Under the chosen shape, who sees or receives something they did not enter, and what is recorded about each answer? Answer: B — neutral wording to the customer, order leaves the tablet and a late accept is refused, each answer recorded with who or what answered and when; reason stays on the support side and in the baseline. A support cancel must be logged and distinguishable from a customer cancel. Ask the Legal Adviser about the customer text and Security about access to the new record.
- **Q5** (C8, C9): Which states of an order does this item own, who moves each, and which lifecycle stages are in scope? Answer: B — states waiting, accepted, declined, no-answer, cancelled by support, cancelled by customer; overdue is an age computed from placed_at once N1 has passed, not an order status; only no-answer and declined are new shared statuses. Stages: create in, change in, retire out, dependency-lost in. The timer must derive from placed_at and the stored status, not in-memory state, and survives-a-restart must be confirmed or refuted before the design is signed.
- **Q6** (C6, C7): What number says this worked, what number says the shape is wrong, and what must not get worse? Answer: A — taken as written, plus a second guardrail: the customer-cancel rate from the orders store, same 2-point tolerance against the baseline. The support call tally is an assumption owned by Support, to be started before release; with no baseline by the release gate the success number cannot be judged and the gate goes back to the owner. No order-store-only number is swapped in. Numbers are revised after the release baseline.

## manifest

```json
{
 "id": "INIT-TIF-008",
 "status": "complete",
 "read": [
  "brief",
  "config/service-catalog-drivestream-lab.yaml",
  "prayog-skills/skills/write-outline/SKILL.md",
  "prayog-skills/skills/write-outline/references/challenge.md",
  "prayog-skills/references/question-message.md",
  "prayog-skills/references/manifest-core.md",
  "prayog-skills/delivery-contract.yaml"
 ],
 "jobs": [
  {
   "name": "customer-learns-soon-if-food-is-coming",
   "actor": "customer"
  }
 ],
 "shapes": [
  {
   "name": "auto-cancel-at-deadline",
   "jobs": [
    "customer-learns-soon-if-food-is-coming"
   ],
   "repos": [
    "tiffin-common",
    "tiffin-orders",
    "tiffin-restaurants",
    "tiffin-customer-app"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "escalate-to-support-then-cancel",
   "jobs": [
    "customer-learns-soon-if-food-is-coming"
   ],
   "repos": [
    "tiffin-common",
    "tiffin-orders",
    "tiffin-restaurants",
    "tiffin-customer-app",
    "tiffin-console"
   ],
   "verdict": "chosen",
   "q": "Q3",
   "scope": [
    "SCP-01",
    "SCP-02",
    "SCP-03",
    "SCP-04"
   ]
  },
  {
   "name": "visibility-only",
   "jobs": [
    "customer-learns-soon-if-food-is-coming"
   ],
   "repos": [
    "tiffin-customer-app",
    "tiffin-console",
    "tiffin-orders"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "no-build",
   "jobs": [],
   "repos": [],
   "verdict": "not-chosen"
  }
 ],
 "adjacent": [],
 "exposures": [
  {
   "what": "the customer sees could not be accepted at N2, an outcome they did not trigger",
   "who": "the customer",
   "q": "Q4"
  },
  {
   "what": "restaurant staff see an unanswered order leave the tablet at N2 and a late accept refused",
   "who": "restaurant staff",
   "q": "Q4"
  }
 ],
 "data_flows": [
  {
   "data": "each order's answer (accepted, declined, no answer by deadline, cancelled by support, cancelled by customer) and when",
   "to": "server-store",
   "who_can_see": "support staff and the product team",
   "q": "Q4"
  }
 ],
 "problem": {
  "frequency": "not counted: some restaurants answer late and some never, worst at the dinner-time peak",
  "cost": "customers wait without an answer and call support; support cannot keep up at dinner time",
  "source": "the support lead's account in the brief",
  "evidence": "assumed",
  "workaround": "support spots unanswered placed orders in the console and phones the restaurant",
  "settled_by": "Q1"
 },
 "why_now": {
  "trigger": "the recurring dinner-time peak, when support cannot phone restaurants fast enough; no fixed date",
  "settled_by": "Q1"
 },
 "budget": {
  "repos": 5,
  "waves": 3,
  "q": "Q2"
 },
 "scope": {
  "intent": "Every new order gets a clear yes or no from the restaurant or, failing that, by a deadline, and the customer is told.",
  "fit": "fits",
  "q": "Q2",
  "in": [
   {
    "id": "SCP-01",
    "what": "a deadline with an automatic outcome for unanswered new orders, restart-safe",
    "settled_by": "Q2"
   },
   {
    "id": "SCP-02",
    "what": "an answer status for every order (waiting, accepted, no) with a real decline marker and a recorded answer",
    "settled_by": "Q2"
   },
   {
    "id": "SCP-03",
    "what": "customer wording for waiting, accepted and could not be accepted",
    "settled_by": "Q2"
   },
   {
    "id": "SCP-04",
    "what": "a support queue (age-sorted, overdue-flagged, auto-refreshing) and stepping in from the console, logged",
    "settled_by": "Q2"
   }
  ],
  "out": [
   {
    "what": "payments and refunds",
    "why": "the brief puts them out of scope",
    "settled_by": "brief"
   },
   {
    "what": "choosing or assigning a courier",
    "why": "the brief puts it out of scope",
    "settled_by": "brief"
   },
   {
    "what": "menus and prices",
    "why": "the brief puts them out of scope",
    "settled_by": "brief"
   },
   {
    "what": "ratings",
    "why": "the brief puts them out of scope",
    "settled_by": "brief"
   },
   {
    "what": "anything after the restaurant starts cooking",
    "why": "the brief puts it out of scope",
    "settled_by": "brief"
   },
   {
    "what": "a new notification channel (push, email, SMS)",
    "why": "the job is met while the customer has the page open; a channel is a new service",
    "settled_by": "Q2"
   },
   {
    "what": "support login and audit beyond the logged outcome record",
    "why": "not needed to give every order an answer",
    "settled_by": "Q2"
   }
  ],
  "later": [
   {
    "what": "telling a customer who has left the page",
    "why": "needs a notification channel (push, email or SMS) that the budget does not hold; the customer app polls every 10 seconds, so until then the customer sees the answer only while the page is open",
    "settled_by": "Q2"
   }
  ]
 },
 "states": [
  {
   "name": "waiting",
   "meaning": "the order is placed and the restaurant has not answered; past N1 it is overdue (an age shown to support, not a status)",
   "mover": "the customer's order puts it here; the restaurant, support or the deadline moves it out",
   "settled_by": "Q5",
   "scope": [
    "SCP-01",
    "SCP-02"
   ]
  },
  {
   "name": "accepted",
   "meaning": "the restaurant, or support on its behalf, said yes",
   "mover": "the restaurant tablet or the console",
   "settled_by": "Q5",
   "scope": [
    "SCP-02",
    "SCP-04"
   ]
  },
  {
   "name": "declined",
   "meaning": "the restaurant said no",
   "mover": "the restaurant tablet",
   "settled_by": "Q5",
   "scope": [
    "SCP-02"
   ]
  },
  {
   "name": "no-answer",
   "meaning": "nobody answered by N2 and the order was cancelled; the customer is told could not be accepted",
   "mover": "the deadline (time)",
   "settled_by": "Q5",
   "scope": [
    "SCP-01",
    "SCP-02",
    "SCP-03"
   ]
  },
  {
   "name": "cancelled-by-support",
   "meaning": "support cancelled the order before an answer",
   "mover": "support from the console",
   "settled_by": "Q5",
   "scope": [
    "SCP-04"
   ]
  },
  {
   "name": "cancelled-by-customer",
   "meaning": "the customer cancelled before an answer",
   "mover": "the customer, through the orders service (the app has no cancel button today)",
   "settled_by": "Q5",
   "scope": [
    "SCP-02"
   ]
  }
 ],
 "lifecycle": {
  "entity": "order",
  "stages": {
   "create": {
    "scope": "in",
    "q": "Q5",
    "scp": [
     "SCP-01"
    ]
   },
   "change": {
    "scope": "in",
    "q": "Q5",
    "scp": [
     "SCP-04"
    ]
   },
   "retire": {
    "scope": "out",
    "why": "after the answer the order leaves this item; cooking and later are out of scope",
    "q": "Q5"
   },
   "dependency-lost": {
    "scope": "in",
    "q": "Q5",
    "scp": [
     "SCP-01"
    ]
   }
  }
 },
 "thresholds": [
  {
   "for": "success",
   "value": "status-chasing calls to support per dinner peak fall at least 50% against the release baseline within 4 weeks of release",
   "q": "Q6"
  },
  {
   "for": "kill",
   "value": "no-answer cancellations exceed 10% of dinner-peak orders in 2 consecutive weeks, or status-chasing calls fall less than 20% by week 4",
   "behaviour": "the shape cancels orders a restaurant would have taken, losing orders",
   "q": "Q6"
  },
  {
   "for": "guardrail",
   "value": "orders reaching accepted-or-later as a share of placed orders do not fall more than 2 points against the baseline",
   "q": "Q6"
  },
  {
   "for": "guardrail",
   "value": "the customer-cancel rate does not rise more than 2 points against the baseline",
   "q": "Q6"
  }
 ],
 "assumptions": [
  {
   "fact": "support is overwhelmed at dinner time",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "some restaurants never answer",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "the problem is as big as the support lead says",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "restaurants sometimes accept late",
   "evidence": "assumed"
  },
  {
   "fact": "sizes of 1 to 3 waves",
   "evidence": "assumed"
  },
  {
   "fact": "customers who see only could not be accepted will not call support more",
   "evidence": "assumed"
  },
  {
   "fact": "support tallies or can start tallying status-chasing calls",
   "evidence": "assumed"
  },
  {
   "fact": "production persistence of orders",
   "evidence": "none"
  },
  {
   "fact": "production keeps orders across a restart",
   "evidence": "none"
  },
  {
   "fact": "customer-facing wording needs no legal review",
   "evidence": "none"
  }
 ],
 "parked": [
  {
   "check": "C6",
   "fact": "production keeps orders across a restart (the code shows only in-memory stores)",
   "who": "Tech Lead",
   "by": "prd gate",
   "if_no": "the timer must be built to recover from stored status and placed_at, and the budget and waves are re-put to the Product Lead before more is built"
  },
  {
   "check": "C4",
   "fact": "customer-facing wording needs no legal review, and access to the new answer record and any support login needs no security change",
   "who": "Legal Adviser and Security Engineer",
   "by": "prd gate",
   "if_no": "the wording or the access rule is changed before the PRD is signed"
  }
 ],
 "challenge": {
  "C1": {
   "verdict": "settled"
  },
  "C2": {
   "verdict": "asked",
   "q": "Q1"
  },
  "C3": {
   "verdict": "asked",
   "q": "Q3"
  },
  "C4": {
   "verdict": "asked",
   "q": "Q4"
  },
  "C5": {
   "verdict": "settled"
  },
  "C6": {
   "verdict": "asked",
   "q": "Q6"
  },
  "C7": {
   "verdict": "asked",
   "q": "Q6"
  },
  "C8": {
   "verdict": "asked",
   "q": "Q5"
  },
  "C9": {
   "verdict": "asked",
   "q": "Q5"
  },
  "C10": {
   "verdict": "asked",
   "q": "Q2"
  },
  "C11": {
   "verdict": "asked",
   "q": "Q1"
  },
  "C12": {
   "verdict": "asked",
   "q": "Q2"
  }
 },
 "questions": [
  {
   "id": "Q1",
   "checks": [
    "C11",
    "C2"
   ],
   "question": "How sure are we the problem is as big as the brief says, and what makes this the time to fix it?",
   "scenario": "The brief gives no counts and no date; the only source is the support lead's account, so the problem is assumed. The dinner-time peak, when support cannot phone fast enough, is the one occasion it hints at. Nothing in code records restaurant answer times.",
   "example": "Support reports that at dinner time some restaurants answer late or never, and customers learn this only by calling. No counts exist yet (assumed). The dinner-time peak is the trigger; there is no fixed date.",
   "options": [
    {
     "id": "A",
     "text": "Go on with the problem recorded as assumed (support lead's account); trigger is the recurring dinner-time peak, no fixed date; release must measure a baseline.",
     "pros": "Moves now; every later number gets a baseline from real use",
     "cons": "Budget and thresholds rest on a guess until the baseline exists"
    },
    {
     "id": "B",
     "text": "Go on with the problem assumed and name no trigger.",
     "pros": "Simplest paper",
     "cons": "Nothing says when now ends; weakens prioritisation"
    },
    {
     "id": "C",
     "text": "Pause until the support lead brings real counts.",
     "pros": "Numbers are real before sizing",
     "cons": "Delays the lane; the counts may not exist because nothing records who answered or when"
    }
   ],
   "recommendation": "A \u2014 the owner's approach is to learn after release, nobody can produce counts today, and the dinner-time peak is the one trigger the brief hints at.",
   "rests_on": "support is overwhelmed at dinner time [assumed]; some restaurants never answer [assumed]; the console lists placed orders with the restaurant phone and nothing notifies the customer [observed: MAN-2535]; no data records restaurant answer times [observed: MAN-2535]",
   "answer": "A \u2014 problem assumed (support lead's account); trigger is the recurring dinner-time peak with no fixed date; baseline measured at release covering unanswered orders, restaurant answer times and support calls per dinner peak. Paper must not present assumed numbers as facts.",
   "answered_by": "acting"
  },
  {
   "id": "Q2",
   "checks": [
    "C10",
    "C12"
   ],
   "question": "How many repos and waves may this item take, and which parts are in, out, or later?",
   "scenario": "The catalogue has six repos. No timer exists in any repo, a new status forces a tiffin-common bump in every consumer, the customer app shows one line per status, the console has no age sort or overdue flag and its cancel is silent. Sizes are the Tech Lead's estimates.",
   "example": "Budget: 5 repos, 3 waves. In scope: SCP-01 deadline and automatic outcome; SCP-02 an answer status for every order; SCP-03 customer wording; SCP-04 support queue and stepping in. Out: payments and refunds, courier assignment, menus and prices, ratings, anything after cooking starts, a new notification channel, support login and audit. Later: telling a customer who has left the page.",
   "options": [
    {
     "id": "A",
     "text": "Budget 1 repo, 1 wave (tiffin-console): age-sorted overdue queue only. Fit: phased.",
     "pros": "Cheapest; ships fast",
     "cons": "Does not give every order an answer; phoning stays manual"
    },
    {
     "id": "B",
     "text": "Budget 5 repos, 3 waves (common, orders, restaurants, customer-app, console) with SCP-01 to SCP-04. Fit: fits, by waves.",
     "pros": "Covers every item the brief lists in scope; no person needed at dinner time",
     "cons": "Biggest; timer reliability unknown"
    },
    {
     "id": "C",
     "text": "Budget 3 repos, 2 waves (common, orders, customer-app): deadline plus customer wording; support stays on today's console. Fit: phased.",
     "pros": "Answers every order with the fewest repos",
     "cons": "Support's part, named in the brief, is left as is"
    }
   ],
   "recommendation": "B \u2014 the brief puts all four parts in scope and A alone leaves phoning manual; C is the fallback if the budget is cut.",
   "rests_on": "no timer in any repo [observed: MAN-2535]; a new status forces a tiffin-common bump across consumers [observed: MAN-2535]; sizes of 1 to 3 waves [assumed]; production persistence of orders [none]",
   "answer": "B \u2014 budget 5 repos and 3 waves (tiffin-common, tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console); SCP-01 to SCP-04 in; payments, courier, menus, ratings, post-cooking, new notification channel and support login and audit out; telling a customer who has left the page later. Wave 1 is common plus orders and must settle the persistence unknown before waves 2 and 3. If the timer cannot be made reliable it comes back to the Product Manager before more is built.",
   "answered_by": "acting"
  },
  {
   "id": "Q3",
   "checks": [
    "C3"
   ],
   "question": "What does the system do when a restaurant never answers?",
   "scenario": "An unanswered order stays placed forever; only a person phoning moves it. Shapes priced in repos: auto-cancel (common, orders, restaurants, customer-app), escalate-then-cancel (those plus console), visibility-only (customer-app, console, orders), no-build. N1 and N2 are unknown because nothing records answer times.",
   "example": "A new order waits for the restaurant. After N1 minutes it is flagged overdue and shown to support, who may phone the restaurant and accept or cancel. If nobody has acted by N2 minutes it is cancelled with a reason of restaurant did not answer. The customer is told waiting for the restaurant, then accepted or could not be accepted.",
   "options": [
    {
     "id": "A",
     "text": "Auto-cancel at the deadline.",
     "pros": "Final answer for every order, simplest timer",
     "cons": "Cancels orders a busy restaurant would have taken; support's part stays as today"
    },
    {
     "id": "B",
     "text": "Escalate to support at N1, auto-cancel at N2 if nobody acts.",
     "pros": "Every order still gets a final answer at dinner peak; support can save an order",
     "cons": "Largest build; customer waits N2; N1 and N2 unknown until baseline"
    },
    {
     "id": "C",
     "text": "Visibility only: wording and overdue queue, no deadline.",
     "pros": "Smallest; no wrongly cancelled orders",
     "cons": "Silent restaurants still leave customers waiting"
    },
    {
     "id": "D",
     "text": "No-build.",
     "pros": "Nothing to get wrong",
     "cons": "The problem stays"
    }
   ],
   "recommendation": "B \u2014 it guarantees an answer for every order and keeps the support role the brief names; support is optional so dinner-time overload cannot leave an order unanswered.",
   "rests_on": "restaurants sometimes accept late [assumed]; no timer, no timed-out status, silent support cancel [observed: MAN-2535]; production keeps orders across a restart [none]",
   "answer": "B \u2014 escalate to support at N1, auto-cancel at N2 if nobody acts; customer told waiting, then accepted or could not be accepted. N1 and N2 are placeholders set from the release baseline and N2 is what quickly means. Orders must survive a restart; a late accept after N2 must be refused so an order is never both cancelled and accepted.",
   "answered_by": "acting"
  },
  {
   "id": "Q4",
   "checks": [
    "C4"
   ],
   "question": "Under the chosen shape, who sees or receives something they did not enter, and what is recorded about each answer?",
   "scenario": "X1: at N2 the customer sees could not be accepted, with or without a reason. X2: restaurant staff see the order leave the tablet and a late accept is refused. X3: each order records its answer (accepted, declined, no answer by deadline, cancelled by support, cancelled by customer) with when, in the orders store. Support cancel is silent and unlogged today. No live PRD is touched.",
   "example": "At N2 an unanswered order is cancelled and the customer is told could not be accepted. Restaurant staff see it leave the tablet; a late accept is refused. Each order records who or what answered it and when, kept in the orders store, visible to support, and used to measure the baseline.",
   "options": [
    {
     "id": "A",
     "text": "Accept X1 with the reason shown to the customer, X2 and X3.",
     "pros": "Customer knows it was not their fault",
     "cons": "Names the restaurant's failure to the customer; needs wording sign-off"
    },
    {
     "id": "B",
     "text": "Accept X1 with neutral wording (no reason shown to the customer; reason on the support side), X2 and X3.",
     "pros": "Answer without blaming a restaurant; support and baseline keep the reason",
     "cons": "Customer cannot tell a decline from a timeout, which may prompt a support call"
    },
    {
     "id": "C",
     "text": "Accept X1 (neutral) and X2; do not accept X3.",
     "pros": "No new data kept",
     "cons": "Decline marker and baseline need the record; success cannot be measured"
    }
   ],
   "recommendation": "B \u2014 every customer gets the answer without publishing a restaurant's failure, and the reason stays where support and measurement need it.",
   "rests_on": "support cancel is silent and unlogged today [observed: MAN-2535]; a late accept after cancel is refused by the 409 guard in _move [observed: MAN-2535]; customers who see only could not be accepted will not call support more [assumed]; customer-facing wording needs no legal review [none]",
   "answer": "B \u2014 neutral wording to the customer, order leaves the tablet and a late accept is refused, each answer recorded with who or what answered and when; reason stays on the support side and in the baseline. A support cancel must be logged and distinguishable from a customer cancel. Ask the Legal Adviser about the customer text and Security about access to the new record.",
   "answered_by": "acting"
  },
  {
   "id": "Q5",
   "checks": [
    "C8",
    "C9"
   ],
   "question": "Which states of an order does this item own, who moves each, and which lifecycle stages are in scope?",
   "scenario": "Today reject, customer cancel and support cancel are all cancelled, and placed is the only waiting state. The brief says nothing more about states. Whether overdue is a status or an age changes the size of the shared status change.",
   "example": "States up to the answer: waiting (with an overdue age past N1 shown to support); accepted; declined; no-answer (cancelled at N2); cancelled by support; cancelled by customer. Stages: create in, change in, retire out, dependency-lost in.",
   "options": [
    {
     "id": "A",
     "text": "Seven states with overdue as its own order status; create in, change in, retire out, dependency-lost in.",
     "pros": "Every state explicit and countable",
     "cons": "A second new shared status; bigger common bump"
    },
    {
     "id": "B",
     "text": "Overdue is an age shown in the console, not a status; only no-answer and declined are new statuses; same stages as A.",
     "pros": "Smallest shared change",
     "cons": "Overdue cannot be counted from status alone"
    },
    {
     "id": "C",
     "text": "As B but dependency-lost out.",
     "pros": "Smaller scope",
     "cons": "A deadline that loses orders on restart breaks the guarantee"
    }
   ],
   "recommendation": "B \u2014 the customer only needs waiting, yes or no, and overdue is already computable from placed_at; dependency-lost stays in because the guarantee fails without it.",
   "rests_on": "placed_at is set and returned by the orders service [observed: MAN-2535]; a new status forces a tiffin-common bump in every consumer [observed: MAN-2535]; production keeps orders across a restart [none]; customers can cancel only through the orders service, not the app [observed: MAN-2535]",
   "answer": "B \u2014 states waiting, accepted, declined, no-answer, cancelled by support, cancelled by customer; overdue is an age computed from placed_at once N1 has passed, not an order status; only no-answer and declined are new shared statuses. Stages: create in, change in, retire out, dependency-lost in. The timer must derive from placed_at and the stored status, not in-memory state, and survives-a-restart must be confirmed or refuted before the design is signed.",
   "answered_by": "acting"
  },
  {
   "id": "Q6",
   "checks": [
    "C6",
    "C7"
   ],
   "question": "What number says this worked, what number says the shape is wrong, and what must not get worse?",
   "scenario": "Every order getting a yes or no by N2 is true once a timer fires, so it cannot be the success number. The order counts land in the orders store (the Q4 outcome record); the support call count comes from the support team's own tally, which nobody has confirmed exists. All numbers are bets until the release baseline exists.",
   "example": "Success: status-chasing calls to support per dinner peak fall at least 50% against the release baseline within 4 weeks. Guardrail: accepted-or-later orders as a share of placed orders do not fall more than 2 points. Kill: no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks, or calls fall less than 20% by week 4; the shape then cancels orders restaurants would have taken.",
   "options": [
    {
     "id": "A",
     "text": "Success: calls fall at least 50% in 4 weeks; guardrail: accepted-or-later share not down more than 2 points; kill: no-answer above 10% of dinner-peak orders for 2 weeks, or calls down under 20% by week 4.",
     "pros": "Success can fail; guardrail protects orders; numbers revised after baseline",
     "cons": "Numbers are bets; call tally may not exist"
    },
    {
     "id": "B",
     "text": "Same measures; numbers set at the release gate after two weeks of baseline.",
     "pros": "Numbers rest on real data",
     "cons": "Signed paper with no thresholds"
    },
    {
     "id": "C",
     "text": "Order-store counts only, no support call tally.",
     "pros": "Fully measurable from the orders store",
     "cons": "Measures what the system does, not what people notice; true by construction"
    }
   ],
   "recommendation": "A \u2014 the only choice whose success number can fail and tracks what support and customers feel; guardrail and kill guard against over-cancelling.",
   "rests_on": "support tallies or can start tallying status-chasing calls [assumed]; the outcome record carries enough to count no-answer and accepted orders [observed: Q4]; restaurants sometimes accept late [assumed]; the problem is as big as the support lead says [assumed]",
   "answer": "A \u2014 taken as written, plus a second guardrail: the customer-cancel rate from the orders store, same 2-point tolerance against the baseline. The support call tally is an assumption owned by Support, to be started before release; with no baseline by the release gate the success number cannot be judged and the gate goes back to the owner. No order-store-only number is swapped in. Numbers are revised after the release baseline.",
   "answered_by": "acting"
  }
 ],
 "handoff": {
  "stage": "write-outline",
  "outcome": "pass"
 }
}
```
