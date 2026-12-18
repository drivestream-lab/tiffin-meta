---
id: INIT-TIF-010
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

# INIT-TIF-010: Every order gets a clear yes or no quickly

## job

A customer who has placed an order knows soon afterwards whether their food is coming, at dinner time too. The brief's own way to do this is support phoning silent restaurants from the console; that is one way, not the job. Other shapes for the same job were priced from the code (Q3, Q4): visibility only, a console queue plus waiting wording, an answer deadline, and nudges plus queue. Problem evidence (Q1): frequency and cost are not measured; the support lead says restaurants answer late or never and support cannot keep up at dinner time. Status: assumed. Today support spots the unanswered order in the console and phones the restaurant. Observed in the code: an unanswered order stays `placed` forever; nothing has a timer.

## actors

- Customer: places the order and waits; sees the answer in the app.
- Restaurant staff: accept or reject on the tablet; a silent restaurant now loses the order after N minutes (Q5).
- Support: can still accept or cancel from the console; their cancels record reason `support`.
No other actor can see or change the answer; nothing is sent beyond the app (no push or SMS).

## outcome

Every new order reaches accepted, declined or no answer within a stated time, and the customer sees which, without phoning support.

## non-goals

Payments and refunds (the PRD still says what happens to the money on a paid order cancelled as no_answer), courier assignment, menus and prices, ratings, anything after cooking starts, auto-accepting an order, push or SMS. Later: restaurant nudges, a console queue by wait time (Q3).

## success-measure

Success (Q7): every new order reaches accepted, declined or no_answer within 10 minutes of placed_at, at dinner service (17:00 to 22:00), over the first 2 weeks after release; also the share answered by a restaurant before the deadline and the share of no_answer. Counted from placed_at, answered_at and cancel_reason in the orders service (no new data flow beyond Q5's D1). Guardrail: the accepted share must not fall more than 5 points below the baseline. All numbers are guesses until the first release gives a baseline (Q1).

## why-now

No dated trigger (Q2). The pressure is the daily dinner peak, when support cannot phone every silent restaurant. If nothing ships, customers keep waiting with no answer and phone us; harm high for customers, medium for support.

## kill-assumption

Fails if more than 15% of orders end as no_answer in the first 2 weeks, or any order is still placed after 15 minutes (Q7). The wrong behaviour: the shape cancels orders customers wanted because restaurants stay silent, or a lost timer leaves an order unanswered. The main claim (restaurants are often silent at dinner time) is assumed. Checkable before the PRD gate: whether a timer survives a restart in the production store (Tech Lead, parked).

## states

Order states (Q6): waiting (`placed`; moved out by the restaurant, support or the deadline), accepted (restaurant or support), declined (`cancelled`, reason restaurant), no-answer (`cancelled`, reason no_answer, set by the deadline), other-cancel (reason customer or support). Lifecycle: create in (the clock starts), change in (accept or cancel before the deadline; a late answer is told clearly), retire out (nothing after cooking starts), dependency-lost in (a silent restaurant is still cancelled at the deadline).

## budget

3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 2 waves (Q3). Chosen shape about 6.5 M by the Tech Lead's sizing; a wave is about 6 M, a stated guess.

## scope

Intent: a customer knows soon after ordering whether their food is coming. In: SCP-01 to SCP-05 (record the reason and answer time; the customer sees waiting, accepted or declined; late answers get a clear response; deadline cancel after N minutes; customer told the restaurant didn't respond). Out and later: see non-goals. Fit: phased; the first phase ships useful on its own (Q3).

## assumptions

Carried into the PRD: unanswered orders are frequent at dinner time; no counts exist; N (about 10 minutes) is unset and unconfirmed; the production store and timer survival after restart are unchecked; the restaurants service can use the orders API instead of events; support's cancel records reason support; an accept at the moment the deadline fires gets one clear result; one wave is about 6 M. Parked: restart behaviour (Tech Lead), wording and the paid-order case (Legal Adviser), N (Release & Ops Lead), each by the PRD gate. Also for the PRD: the tablet must say why an order left the queue; each consumer that reads only the status is a task; the extra tablet-to-orders-API call is at most one M task.

## adjacent

None. docs/prd holds no live PRD.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | one job, written without the brief's solution words |
| C2 | asked Q2 | no trigger; the PM chose the dinner peak |
| C3 | asked Q4 | five shapes priced; deadline chosen |
| C4 | asked Q5 | two exposures, one data flow accepted |
| C5 | settled | no live PRD to touch |
| C6 | asked Q7 | kill threshold and wrong behaviour recorded |
| C7 | asked Q7 | success and guardrail with where the count lands |
| C8 | asked Q6 | five states |
| C9 | asked Q6 | four stages, three in |
| C10 | asked Q3 | 3 repos, 2 waves |
| C11 | asked Q1 | evidence assumed, baseline added |
| C12 | asked Q3 | phased |

## questions

### Q1 (checks: C11)

How often does a new order go unanswered, what does it cost, and how is that recorded in the outline?

- **A** Record the support lead's account as assumed, no counts. Pros: No delay; honest. Cons: The success threshold has no baseline.
- **B** Hold the outline until the support lead brings counts, then record them as observed. Pros: A real baseline. Cons: Delays the lane; counts may not exist.
- **C** Record the account as assumed now and add a baseline measurement (unanswered share and wait time per order) to the success measure. Pros: No delay; the first release produces the baseline. Cons: Needs a way to count; the first threshold stays a guess.

Recommendation: C — keeps the lane moving without pretending we have counts, and the release produces the baseline.

Rests on: an unanswered order stays placed with no timer [observed: tiffin-orders/app/routes.py, Tech Lead on MAN-2619]; unanswered orders are frequent enough at dinner time to overwhelm support [assumed]; no counts or call logs exist today [none]

Answer (acting): C — Record the support lead's account as assumed and add a baseline measurement (unanswered share and wait time per order) to the success measure.

### Q2 (checks: C2)

Is there a trigger that makes this worth doing now, and what happens if nothing ships?

- **A** No dated trigger; the daily dinner peak is the reason; harm high for customers, medium for support. Pros: Honest; no invented date. Cons: Nothing forces the order against other work.
- **B** Name a trigger now with its date. Pros: A real date could shape the phases. Cons: Needs a fact nobody has stated.
- **C** Go on with no trigger and harm low. Pros: Frees appetite for other work. Cons: Contradicts the brief.

Recommendation: A — states the pressure the brief gives without inventing a date.

Rests on: an unanswered order stays placed and nothing tells the customer [observed: Tech Lead on MAN-2619]; no launch or campaign date applies [assumed]; dinner-time orders exceed what support can phone [assumed]

Answer (acting): A — No dated trigger; the reason is the daily dinner peak, when support cannot phone every silent restaurant. Harm if nothing ships: high for customers, medium for support.

### Q3 (checks: C10, C12)

How big may this get (repos and waves), and what is in, out and later?

- **A** Budget 3 repos, 1 wave: visibility only; deadline later. Fit phased. Pros: Cheap, one wave. Cons: A silent restaurant still leaves the customer waiting forever.
- **B** Budget 3 repos, 2 waves: A plus an answer deadline (SCP-01..SCP-05); nudges and console queue later. Fit phased. Pros: Smallest budget that gives every order a yes or no. Cons: About 6.5 M is slightly over a wave; depends on N and the store.
- **C** Budget 4 repos, 2 waves: B plus nudges and console queue. Fit budget-raised. Pros: Covers all four in-scope areas. Cons: About 10.5 M; nudges depend on a tablet client we cannot see.

Recommendation: B — the smallest budget that meets the intent and ships useful on its own.

Rests on: shape sizes and repos [observed: Tech Lead on MAN-2619]; one wave is about 6 M [assumed]; the production store keeps timer state across restarts [none]; a value for N can be given by ops [none]; in-app wording is a way to tell the customer [assumed]

Answer (acting): B — Budget 3 repos, 2 waves; in scope SCP-01 to SCP-05; restaurant nudges and console queue later.

### Q4 (checks: C1, C3)

Which shape do we build for the job 'a customer knows soon after ordering whether their food is coming'?

- **A** Build the answer-deadline shape (SCP-01..SCP-05). Pros: Only priced shape in budget that guarantees every order an answer. Cons: Cancels a customer's order; N must be chosen; a restart may lose timer state.
- **B** Build customer visibility only. Pros: Cheapest. Cons: A silent restaurant still leaves the customer waiting forever.
- **C** Build the console queue plus the cheapest slice of visibility. Pros: Relieves support at the peak. Cons: The customer's answer is not guaranteed.
- **D** No-build. Pros: Costs nothing. Cons: The problem stays.

Recommendation: A — the only shape inside the budget that guarantees every order a yes or no.

Rests on: shape sizes and repos [observed: Tech Lead on MAN-2619]; auto-cancel with reason no_answer is a clear no for the customer [assumed]; ops can give a value for N [none]; timer state survives a restart [none]

Answer (acting): A — Build the answer-deadline shape: customer sees waiting, accepted or declined; an unanswered order is cancelled after N minutes with reason no_answer and the customer is told in-app.

### Q5 (checks: C4, C5)

Which exposures and data do we accept?

- **A** Accept E1, E2, D1 and D2 (reason and time also in events). Pros: Everything the shape needs; tablet in step. Cons: Widest data spread to unchecked event consumers.
- **B** Accept E1, E2 and D1; reject D2 (events do not carry the reason). Pros: Data stays in one service. Cons: The restaurants service must ask the orders API.
- **C** Accept E1 and D1 only; reject E2 and D2. Pros: Nothing happens to a restaurant without its say. Cons: The deadline cannot cancel; the job is not met.

Recommendation: B — accepts what the job needs and keeps the reason in one service.

Rests on: events carry no reason or placed_at and nothing notifies the customer [observed: Tech Lead on MAN-2619]; the restaurants service can ask the orders API instead of events [assumed]; no other event consumers exist [none]; the customer-facing wording is acceptable [none]

Answer (acting): B — Accept E1, E2 and D1; reject D2.

### Q6 (checks: C8, C9)

What does each order state mean, who moves it, and which lifecycle stages are in or out?

- **A** Existing statuses plus cancel_reason; create, change, dependency-lost in; retire out. Pros: No new status; one owner per state. Cons: Consumers must read the reason.
- **B** New statuses rejected and expired in tiffin-common. Pros: Clear in every repo. Cons: An L task; raises the budget.
- **C** As A but the customer sees one outcome, not coming, for declined and no answer. Pros: Simplest wording. Cons: The customer cannot tell refusal from silence.

Recommendation: A — meets the job inside the budget without an L task.

Rests on: statuses, the single cancel endpoint and 409 on late answers [observed: Tech Lead on MAN-2619]; a missed timer is caught by the next sweep [none]; support's cancel records reason support [assumed]; an accept at the moment the deadline fires gets one clear result [assumed]

Answer (acting): A — Existing statuses plus cancel_reason; create, change and dependency-lost in; retire out.

### Q7 (checks: C6, C7)

What number says it worked, what number says the shape failed, and what must not get worse?

- **A** 10-minute success, kill at 15% no_answer or any order placed after 15 minutes, guardrail 5 points below baseline. Pros: Can fail; counted from data we keep. Cons: All numbers are guesses.
- **B** As A with a 5-minute deadline and kill at 25% no_answer. Pros: Tighter for the customer. Cons: Harder for restaurants; guardrail likely fires.
- **C** Use your number: the Product Lead sets the three numbers. Pros: No delay. Cons: Hands the choice to someone without counts.

Recommendation: A — numbers that can fail, from data the shape keeps, with the guess named.

Rests on: placed_at stored and answered_at and cancel_reason added by this shape [observed: Tech Lead on MAN-2619 and Q5]; restaurants answer within 10 minutes often enough that a 15% kill line is a real test [assumed]; a timer survives a restart so every order is answered [none]; 10 minutes is acceptable to restaurants and customers [assumed]

Answer (acting): A — with amendments: report also the share answered by a restaurant before the deadline and the share of no_answer; the guardrail baseline is the pre-release accepted share from existing order data if it can be pulled, else week 1 compared with week 2, labelled assumed.

## manifest

```json
{
 "id": "INIT-TIF-010",
 "status": "complete",
 "read": [
  "brief",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "jobs": [
  {
   "name": "customer-knows-soon",
   "actor": "customer"
  }
 ],
 "shapes": [
  {
   "name": "visibility-only",
   "jobs": [
    "customer-knows-soon"
   ],
   "repos": [
    "tiffin-orders",
    "tiffin-restaurants",
    "tiffin-customer-app"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "answer-deadline",
   "jobs": [
    "customer-knows-soon"
   ],
   "repos": [
    "tiffin-orders",
    "tiffin-restaurants",
    "tiffin-customer-app"
   ],
   "verdict": "chosen",
   "q": "Q4",
   "scope": [
    "SCP-01",
    "SCP-02",
    "SCP-03",
    "SCP-04",
    "SCP-05"
   ]
  },
  {
   "name": "console-queue-plus-wording",
   "jobs": [
    "customer-knows-soon"
   ],
   "repos": [
    "tiffin-console",
    "tiffin-orders",
    "tiffin-customer-app"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "deadline-nudges-and-queue",
   "jobs": [
    "customer-knows-soon"
   ],
   "repos": [
    "tiffin-orders",
    "tiffin-restaurants",
    "tiffin-customer-app",
    "tiffin-console"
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
   "what": "the customer sees declined, or the restaurant didn't respond",
   "who": "the customer, who did not enter the restaurant's answer or its absence",
   "q": "Q5"
  },
  {
   "what": "a restaurant that never answers loses the order after N minutes and sees it leave the tablet",
   "who": "the restaurant staff, who did not decide the cancel",
   "q": "Q5"
  }
 ],
 "data_flows": [
  {
   "data": "cancel_reason and answered_at on the order",
   "to": "server-store",
   "who_can_see": "the orders service and, through the orders API, the customer app and restaurants service",
   "q": "Q5"
  }
 ],
 "problem": {
  "frequency": "not measured; at dinner time support cannot phone every silent restaurant",
  "cost": "customers wait with no answer and phone support; support time per call",
  "source": "the support lead's intake",
  "evidence": "assumed",
  "workaround": "support spots the unanswered order in the console and phones the restaurant",
  "settled_by": "Q1"
 },
 "why_now": {
  "trigger": "",
  "settled_by": "Q2"
 },
 "budget": {
  "repos": 3,
  "waves": 2,
  "q": "Q3"
 },
 "scope": {
  "intent": "A customer knows soon after ordering whether their food is coming, at dinner time too.",
  "fit": "phased",
  "q": "Q3",
  "in": [
   {
    "id": "SCP-01",
    "what": "Record why an order was cancelled (cancel_reason) and when it was answered (answered_at)",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-02",
    "what": "The customer sees waiting, accepted or declined",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-03",
    "what": "A late or double answer (and an expired order) gets a clear response on the tablet and console",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-04",
    "what": "An order unanswered after N minutes is cancelled with reason no_answer",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-05",
    "what": "The customer is told in-app that the restaurant didn't respond",
    "settled_by": "Q3"
   }
  ],
  "out": [
   {
    "what": "Payments and refunds",
    "why": "out of scope in the brief; the PRD still says what happens to the money on a paid order cancelled as no_answer",
    "settled_by": "brief"
   },
   {
    "what": "Choosing or assigning a courier",
    "why": "out of scope in the brief",
    "settled_by": "brief"
   },
   {
    "what": "Menus and prices",
    "why": "out of scope in the brief",
    "settled_by": "brief"
   },
   {
    "what": "Ratings",
    "why": "out of scope in the brief",
    "settled_by": "brief"
   },
   {
    "what": "Anything after the restaurant starts cooking",
    "why": "out of scope in the brief",
    "settled_by": "brief"
   },
   {
    "what": "Auto-accepting an unanswered order",
    "why": "commits a restaurant that never agreed",
    "settled_by": "Q3"
   },
   {
    "what": "Push or SMS to the customer",
    "why": "a new channel (an L task) with no sign of one in the repos",
    "settled_by": "Q3"
   }
  ],
  "later": [
   {
    "what": "Restaurant nudges and reminders",
    "why": "depend on a tablet client not in these repos; about 4 M more",
    "settled_by": "Q3"
   },
   {
    "what": "Console queue sorted by wait time",
    "why": "overlaps the deadline once it exists; the budget cannot hold it",
    "settled_by": "Q3"
   }
  ]
 },
 "states": [
  {
   "name": "waiting",
   "meaning": "status placed; the restaurant has not answered",
   "mover": "restaurant (tablet), support (console) or the deadline move it out",
   "settled_by": "Q6",
   "scope": [
    "SCP-02",
    "SCP-04"
   ]
  },
  {
   "name": "accepted",
   "meaning": "status accepted; the restaurant said yes",
   "mover": "restaurant or support",
   "settled_by": "Q6",
   "scope": [
    "SCP-02"
   ]
  },
  {
   "name": "declined",
   "meaning": "status cancelled with reason restaurant; the restaurant said no",
   "mover": "restaurant",
   "settled_by": "Q6",
   "scope": [
    "SCP-01",
    "SCP-02"
   ]
  },
  {
   "name": "no-answer",
   "meaning": "status cancelled with reason no_answer; the restaurant did not answer within N minutes",
   "mover": "the deadline",
   "settled_by": "Q6",
   "scope": [
    "SCP-04",
    "SCP-05"
   ]
  },
  {
   "name": "other-cancel",
   "meaning": "status cancelled with reason customer or support",
   "mover": "the customer or support",
   "settled_by": "Q6",
   "scope": [
    "SCP-01"
   ]
  }
 ],
 "lifecycle": {
  "entity": "order",
  "stages": {
   "create": {
    "scope": "in",
    "q": "Q6",
    "scp": [
     "SCP-04"
    ]
   },
   "change": {
    "scope": "in",
    "q": "Q6",
    "scp": [
     "SCP-01",
     "SCP-03"
    ]
   },
   "retire": {
    "scope": "out",
    "why": "nothing after the restaurant starts cooking is in scope",
    "q": "Q6"
   },
   "dependency-lost": {
    "scope": "in",
    "q": "Q6",
    "scp": [
     "SCP-04"
    ]
   }
  }
 },
 "thresholds": [
  {
   "for": "success",
   "value": "every new order reaches accepted, declined or no_answer within 10 minutes of placed_at, at dinner service (17:00 to 22:00), over the first 2 weeks after release; also report the share answered by a restaurant before the deadline and the share of no_answer; counted from placed_at, answered_at and cancel_reason in the orders service",
   "q": "Q7"
  },
  {
   "for": "kill",
   "value": "more than 15% of orders end as no_answer in the first 2 weeks, or any order is still placed after 15 minutes",
   "behaviour": "the shape cancels orders customers wanted because restaurants stay silent, or a lost timer leaves an order unanswered",
   "q": "Q7"
  },
  {
   "for": "guardrail",
   "value": "the accepted share must not fall more than 5 points below the baseline (the pre-release accepted share from existing order data if it can be pulled, else week 1 compared with week 2)",
   "q": "Q7"
  }
 ],
 "assumptions": [
  {
   "fact": "unanswered orders are frequent enough at dinner time to overwhelm support",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "no launch or campaign date applies",
   "evidence": "assumed"
  },
  {
   "fact": "dinner-time orders exceed what support can phone",
   "evidence": "assumed"
  },
  {
   "fact": "one wave is about 6 M",
   "evidence": "assumed"
  },
  {
   "fact": "in-app wording is a way to tell the customer",
   "evidence": "assumed"
  },
  {
   "fact": "auto-cancel with reason no_answer is a clear no for the customer",
   "evidence": "assumed"
  },
  {
   "fact": "the restaurants service can ask the orders API instead of events",
   "evidence": "assumed"
  },
  {
   "fact": "support's cancel records reason support",
   "evidence": "assumed"
  },
  {
   "fact": "an accept at the moment the deadline fires gets one clear result",
   "evidence": "assumed"
  },
  {
   "fact": "restaurants answer within 10 minutes often enough that a 15% kill line is a real test",
   "evidence": "assumed"
  },
  {
   "fact": "10 minutes is acceptable to restaurants and customers",
   "evidence": "assumed"
  },
  {
   "fact": "no counts or call logs exist today",
   "evidence": "none",
   "of": "problem"
  },
  {
   "fact": "the production store keeps timer state across restarts",
   "evidence": "none"
  },
  {
   "fact": "a value for N can be given by ops",
   "evidence": "none"
  },
  {
   "fact": "a missed timer is caught by the next sweep",
   "evidence": "none"
  },
  {
   "fact": "no other event consumers exist",
   "evidence": "none"
  },
  {
   "fact": "ops can give a value for N",
   "evidence": "none"
  },
  {
   "fact": "timer state survives a restart",
   "evidence": "none"
  },
  {
   "fact": "a timer survives a restart so every order is answered",
   "evidence": "none"
  },
  {
   "fact": "the customer-facing wording is acceptable",
   "evidence": "none"
  }
 ],
 "parked": [
  {
   "check": "C6",
   "fact": "a timer survives a restart in production, so every order is answered",
   "who": "Tech Lead",
   "by": "prd gate",
   "if_no": "the shape's guarantee fails; design the deadline so a missed timer is caught on the next sweep"
  },
  {
   "check": "C4",
   "fact": "the customer-facing wording and the paid-order case are acceptable",
   "who": "Legal Adviser",
   "by": "prd gate",
   "if_no": "the PRD follows Legal's wording and says what happens to the money"
  },
  {
   "check": "C7",
   "fact": "N (about 10 minutes) is acceptable to restaurants and customers",
   "who": "Release & Ops Lead",
   "by": "prd gate",
   "if_no": "the PRD sets N from ops' value and the thresholds are restated"
  }
 ],
 "challenge": {
  "C1": {
   "verdict": "settled"
  },
  "C2": {
   "verdict": "asked",
   "q": "Q2"
  },
  "C3": {
   "verdict": "asked",
   "q": "Q4"
  },
  "C4": {
   "verdict": "asked",
   "q": "Q5"
  },
  "C5": {
   "verdict": "settled"
  },
  "C6": {
   "verdict": "asked",
   "q": "Q7"
  },
  "C7": {
   "verdict": "asked",
   "q": "Q7"
  },
  "C8": {
   "verdict": "asked",
   "q": "Q6"
  },
  "C9": {
   "verdict": "asked",
   "q": "Q6"
  },
  "C10": {
   "verdict": "asked",
   "q": "Q3"
  },
  "C11": {
   "verdict": "asked",
   "q": "Q1"
  },
  "C12": {
   "verdict": "asked",
   "q": "Q3"
  }
 },
 "questions": [
  {
   "id": "Q1",
   "checks": [
    "C11"
   ],
   "question": "How often does a new order go unanswered, what does it cost, and how is that recorded in the outline?",
   "scenario": "The brief gives no counts: no share of orders, wait times or calls per evening. Today support phones the restaurant from the console; an unanswered order stays placed forever (no timer in the code).",
   "example": "Customers who order wait without an answer when the restaurant is late or silent; support phones the restaurant from the console and cannot keep up at dinner time. Frequency and cost are not measured today (source: the support lead's intake, status: assumed).",
   "options": [
    {
     "id": "A",
     "text": "Record the support lead's account as assumed, no counts.",
     "pros": "No delay; honest.",
     "cons": "The success threshold has no baseline."
    },
    {
     "id": "B",
     "text": "Hold the outline until the support lead brings counts, then record them as observed.",
     "pros": "A real baseline.",
     "cons": "Delays the lane; counts may not exist."
    },
    {
     "id": "C",
     "text": "Record the account as assumed now and add a baseline measurement (unanswered share and wait time per order) to the success measure.",
     "pros": "No delay; the first release produces the baseline.",
     "cons": "Needs a way to count; the first threshold stays a guess."
    }
   ],
   "recommendation": "C — keeps the lane moving without pretending we have counts, and the release produces the baseline.",
   "rests_on": "an unanswered order stays placed with no timer [observed: tiffin-orders/app/routes.py, Tech Lead on MAN-2619]; unanswered orders are frequent enough at dinner time to overwhelm support [assumed]; no counts or call logs exist today [none]",
   "answer": "C — Record the support lead's account as assumed and add a baseline measurement (unanswered share and wait time per order) to the success measure.",
   "answered_by": "acting"
  },
  {
   "id": "Q2",
   "checks": [
    "C2"
   ],
   "question": "Is there a trigger that makes this worth doing now, and what happens if nothing ships?",
   "scenario": "The brief names no date or event, only the daily dinner peak when support cannot phone every silent restaurant.",
   "example": "No dated trigger. The pressure is the daily dinner peak, when support cannot phone every silent restaurant. If nothing ships, customers keep waiting with no answer and phone us, and support's workload grows with orders (harm: high for customers, medium for support).",
   "options": [
    {
     "id": "A",
     "text": "No dated trigger; the daily dinner peak is the reason; harm high for customers, medium for support.",
     "pros": "Honest; no invented date.",
     "cons": "Nothing forces the order against other work."
    },
    {
     "id": "B",
     "text": "Name a trigger now with its date.",
     "pros": "A real date could shape the phases.",
     "cons": "Needs a fact nobody has stated."
    },
    {
     "id": "C",
     "text": "Go on with no trigger and harm low.",
     "pros": "Frees appetite for other work.",
     "cons": "Contradicts the brief."
    }
   ],
   "recommendation": "A — states the pressure the brief gives without inventing a date.",
   "rests_on": "an unanswered order stays placed and nothing tells the customer [observed: Tech Lead on MAN-2619]; no launch or campaign date applies [assumed]; dinner-time orders exceed what support can phone [assumed]",
   "answer": "A — No dated trigger; the reason is the daily dinner peak, when support cannot phone every silent restaurant. Harm if nothing ships: high for customers, medium for support.",
   "answered_by": "acting"
  },
  {
   "id": "Q3",
   "checks": [
    "C10",
    "C12"
   ],
   "question": "How big may this get (repos and waves), and what is in, out and later?",
   "scenario": "Tech Lead sizing (MAN-2619): visibility only about 2.5 M; with a deadline about 6.5 M over 3 repos; with nudges and console queue about 10.5 M over 4 repos. A wave is about 6 M, a stated guess.",
   "example": "Budget: 3 repos, 2 waves. In scope: SCP-01 to SCP-05. Out: payments and refunds, courier assignment, menus and prices, ratings, anything after cooking starts, auto-accepting an order, push or SMS. Later: restaurant nudges, a console queue sorted by wait time.",
   "options": [
    {
     "id": "A",
     "text": "Budget 3 repos, 1 wave: visibility only; deadline later. Fit phased.",
     "pros": "Cheap, one wave.",
     "cons": "A silent restaurant still leaves the customer waiting forever."
    },
    {
     "id": "B",
     "text": "Budget 3 repos, 2 waves: A plus an answer deadline (SCP-01..SCP-05); nudges and console queue later. Fit phased.",
     "pros": "Smallest budget that gives every order a yes or no.",
     "cons": "About 6.5 M is slightly over a wave; depends on N and the store."
    },
    {
     "id": "C",
     "text": "Budget 4 repos, 2 waves: B plus nudges and console queue. Fit budget-raised.",
     "pros": "Covers all four in-scope areas.",
     "cons": "About 10.5 M; nudges depend on a tablet client we cannot see."
    }
   ],
   "recommendation": "B — the smallest budget that meets the intent and ships useful on its own.",
   "rests_on": "shape sizes and repos [observed: Tech Lead on MAN-2619]; one wave is about 6 M [assumed]; the production store keeps timer state across restarts [none]; a value for N can be given by ops [none]; in-app wording is a way to tell the customer [assumed]",
   "answer": "B — Budget 3 repos, 2 waves; in scope SCP-01 to SCP-05; restaurant nudges and console queue later.",
   "answered_by": "acting"
  },
  {
   "id": "Q4",
   "checks": [
    "C1",
    "C3"
   ],
   "question": "Which shape do we build for the job 'a customer knows soon after ordering whether their food is coming'?",
   "scenario": "Shapes priced by the Tech Lead on MAN-2619; auto-accept was rejected because it commits a restaurant that never agreed.",
   "example": "Chosen shape: the customer sees waiting, accepted or declined, and an unanswered order is cancelled after N minutes with reason no_answer and the customer told in-app. Not chosen: visibility only, console queue plus wording, no-build.",
   "options": [
    {
     "id": "A",
     "text": "Build the answer-deadline shape (SCP-01..SCP-05).",
     "pros": "Only priced shape in budget that guarantees every order an answer.",
     "cons": "Cancels a customer's order; N must be chosen; a restart may lose timer state."
    },
    {
     "id": "B",
     "text": "Build customer visibility only.",
     "pros": "Cheapest.",
     "cons": "A silent restaurant still leaves the customer waiting forever."
    },
    {
     "id": "C",
     "text": "Build the console queue plus the cheapest slice of visibility.",
     "pros": "Relieves support at the peak.",
     "cons": "The customer's answer is not guaranteed."
    },
    {
     "id": "D",
     "text": "No-build.",
     "pros": "Costs nothing.",
     "cons": "The problem stays."
    }
   ],
   "recommendation": "A — the only shape inside the budget that guarantees every order a yes or no.",
   "rests_on": "shape sizes and repos [observed: Tech Lead on MAN-2619]; auto-cancel with reason no_answer is a clear no for the customer [assumed]; ops can give a value for N [none]; timer state survives a restart [none]",
   "answer": "A — Build the answer-deadline shape: customer sees waiting, accepted or declined; an unanswered order is cancelled after N minutes with reason no_answer and the customer is told in-app.",
   "answered_by": "acting"
  },
  {
   "id": "Q5",
   "checks": [
    "C4",
    "C5"
   ],
   "question": "Which exposures and data do we accept?",
   "scenario": "The shape shows the customer declined / the restaurant didn't respond, lets a silent restaurant lose the order after N minutes, and stores cancel_reason and answered_at; events could also carry them. No live PRDs exist, so adjacent is none.",
   "example": "Accepted exposures: customer sees declined or 'the restaurant didn't respond'; a restaurant that never answers loses the order after N minutes. Accepted data: cancel_reason and answered_at in the orders service only; not in events. Legal confirms wording and the paid-order case before the PRD gate.",
   "options": [
    {
     "id": "A",
     "text": "Accept E1, E2, D1 and D2 (reason and time also in events).",
     "pros": "Everything the shape needs; tablet in step.",
     "cons": "Widest data spread to unchecked event consumers."
    },
    {
     "id": "B",
     "text": "Accept E1, E2 and D1; reject D2 (events do not carry the reason).",
     "pros": "Data stays in one service.",
     "cons": "The restaurants service must ask the orders API."
    },
    {
     "id": "C",
     "text": "Accept E1 and D1 only; reject E2 and D2.",
     "pros": "Nothing happens to a restaurant without its say.",
     "cons": "The deadline cannot cancel; the job is not met."
    }
   ],
   "recommendation": "B — accepts what the job needs and keeps the reason in one service.",
   "rests_on": "events carry no reason or placed_at and nothing notifies the customer [observed: Tech Lead on MAN-2619]; the restaurants service can ask the orders API instead of events [assumed]; no other event consumers exist [none]; the customer-facing wording is acceptable [none]",
   "answer": "B — Accept E1, E2 and D1; reject D2.",
   "answered_by": "acting"
  },
  {
   "id": "Q6",
   "checks": [
    "C8",
    "C9"
   ],
   "question": "What does each order state mean, who moves it, and which lifecycle stages are in or out?",
   "scenario": "Statuses today: placed, accepted, ready, picked-up, delivered, cancelled; one cancel endpoint covers restaurant reject, customer cancel and support cancel with no reason; a new status would be an L task.",
   "example": "Order states: waiting (placed), accepted, declined (cancelled, reason restaurant), no answer (cancelled, reason no_answer), other cancels with reason customer or support. Lifecycle: create in, change in, retire out, dependency-lost in.",
   "options": [
    {
     "id": "A",
     "text": "Existing statuses plus cancel_reason; create, change, dependency-lost in; retire out.",
     "pros": "No new status; one owner per state.",
     "cons": "Consumers must read the reason."
    },
    {
     "id": "B",
     "text": "New statuses rejected and expired in tiffin-common.",
     "pros": "Clear in every repo.",
     "cons": "An L task; raises the budget."
    },
    {
     "id": "C",
     "text": "As A but the customer sees one outcome, not coming, for declined and no answer.",
     "pros": "Simplest wording.",
     "cons": "The customer cannot tell refusal from silence."
    }
   ],
   "recommendation": "A — meets the job inside the budget without an L task.",
   "rests_on": "statuses, the single cancel endpoint and 409 on late answers [observed: Tech Lead on MAN-2619]; a missed timer is caught by the next sweep [none]; support's cancel records reason support [assumed]; an accept at the moment the deadline fires gets one clear result [assumed]",
   "answer": "A — Existing statuses plus cancel_reason; create, change and dependency-lost in; retire out.",
   "answered_by": "acting"
  },
  {
   "id": "Q7",
   "checks": [
    "C6",
    "C7"
   ],
   "question": "What number says it worked, what number says the shape failed, and what must not get worse?",
   "scenario": "No counts exist (Q1); all numbers are guesses until the first release gives a baseline. N is guessed at 10 minutes. Counting uses placed_at, answered_at and cancel_reason already kept in the orders service.",
   "example": "Success: every new order reaches accepted, declined or no_answer within 10 minutes of being placed, at dinner service (17:00 to 22:00), over the first 2 weeks after release. Fails if more than 15% of orders end as no_answer in those 2 weeks, or any order is still placed after 15 minutes. Guardrail: the accepted share must not fall more than 5 points below the baseline.",
   "options": [
    {
     "id": "A",
     "text": "10-minute success, kill at 15% no_answer or any order placed after 15 minutes, guardrail 5 points below baseline.",
     "pros": "Can fail; counted from data we keep.",
     "cons": "All numbers are guesses."
    },
    {
     "id": "B",
     "text": "As A with a 5-minute deadline and kill at 25% no_answer.",
     "pros": "Tighter for the customer.",
     "cons": "Harder for restaurants; guardrail likely fires."
    },
    {
     "id": "C",
     "text": "Use your number: the Product Lead sets the three numbers.",
     "pros": "No delay.",
     "cons": "Hands the choice to someone without counts."
    }
   ],
   "recommendation": "A — numbers that can fail, from data the shape keeps, with the guess named.",
   "rests_on": "placed_at stored and answered_at and cancel_reason added by this shape [observed: Tech Lead on MAN-2619 and Q5]; restaurants answer within 10 minutes often enough that a 15% kill line is a real test [assumed]; a timer survives a restart so every order is answered [none]; 10 minutes is acceptable to restaurants and customers [assumed]",
   "answer": "A — with amendments: report also the share answered by a restaurant before the deadline and the share of no_answer; the guardrail baseline is the pre-release accepted share from existing order data if it can be pulled, else week 1 compared with week 2, labelled assumed.",
   "answered_by": "acting"
  }
 ],
 "handoff": {
  "stage": "write-outline",
  "outcome": "pass"
 }
}
```
