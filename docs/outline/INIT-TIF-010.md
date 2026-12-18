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
contributors: [mandate-test-2[bot]]
model: claude-sonnet-5-5
---

# INIT-TIF-010: Every order gets a clear yes or no quickly

## job

A customer who has placed an order knows soon afterwards whether their food is coming, at dinner time too. The brief's own way is support phoning silent restaurants from the console; that is one way, not the job. Shapes weighed (Q3, Q4): a durable store alone, a durable store with customer visibility, a durable store then an answer deadline, a deadline with no store, a console queue with waiting wording, and nudges plus queue. Problem evidence (Q1, Q11): frequency and cost are not measured; the support lead says restaurants answer late or never and support cannot keep up at dinner time. Status: assumed. Today support spots the unanswered order in the console and phones the restaurant. Observed in the code: an unanswered order stays `placed` forever, nothing has a timer, and orders and `placed_at` live only in the orders service's memory, so a restart loses every order (readiness Q4).

## actors

- Customer: places the order and waits; sees the answer in the app.
- Restaurant staff: accept or reject on the tablet; in wave 2 a silent restaurant loses the order after N minutes (Q5).
- Support: still phones restaurants; the console is not changed in this phase (Q8).
No other actor can see or change the answer; nothing is sent beyond the app (no push or SMS).

## outcome

Wave 1: no order is lost on a restart, and the customer sees waiting, accepted or declined. Wave 2, if the baseline says it is worth it: every new order reaches accepted, declined or no answer within a stated time while the service is up, and the customer sees which, without phoning support.

## non-goals

Payments and refunds (this initiative adds no money behaviour and the customer message says nothing about money, Q9), courier assignment, menus and prices, ratings, anything after cooking starts, auto-accepting an order, push or SMS. Later: console changes including recording a support cancel (Q8), restaurant nudges, a console queue by wait time.

## success-measure

Q7, Q10. Wave 1: every order survives a restart and the share of orders not answered by a restaurant at dinner service (17:00 to 22:00) is reported over 2 weeks as the baseline. Wave 2: while the orders service is up, every new order reaches accepted, declined or no_answer within 11 minutes of placed_at (N plus the 1-minute sweep) over the first 2 weeks; also the share answered by a restaurant before the deadline and the share of no_answer. Counted by the orders service from placed_at, answered_at and cancel_reason: what the product did, not a customer action (one data flow, Q5). Outage minutes are reported, not hidden. Guardrail: the accepted share must not fall more than 5 points below the wave 1 baseline. All numbers are guesses until wave 1.

## why-now

No dated trigger (Q2). The pressure is the daily dinner peak, when support cannot phone every silent restaurant. If nothing ships, customers keep waiting with no answer and phone us, and every order is lost whenever the orders service restarts; harm high for customers, medium for support.

## kill-assumption

Fails if the wave 1 baseline shows few orders unanswered by a restaurant at dinner service (the number is the Product Lead's, parked for the PRD), or, in wave 2, more than 15% of orders end as no_answer in 2 weeks, or an order placed while the service was up is still placed 15 minutes after placed_at (outage excluded and reported) (Q7, Q11). The wrong behaviour: wave 2 cancels orders customers wanted because restaurants stay silent, or a missed sweep leaves an order unanswered. The main claim (restaurants are often silent at dinner time) is assumed. Checkable before the PRD gate: whether a persistent disk or database exists for orders (Release & Ops, parked; none evidenced so far).

## states

Order states (Q6): waiting (`placed`; moved out by the restaurant, support or, in wave 2, the deadline), accepted (restaurant or support), declined (`cancelled`, reason restaurant), no-answer (`cancelled`, reason no_answer, set by the deadline), other-cancel (reason customer, or support later). Lifecycle: create in (kept durably), change in (accept or cancel; a late answer is told clearly in wave 2), retire out (nothing after cooking starts), dependency-lost in (a lost order store, and a silent restaurant).

## budget

3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 2 waves (Q3). Chosen shape about 9.5 M by the Tech Lead's sizing (MAN-2636): wave 1 about 4.5 M, wave 2 about 5 M. A wave is about 6 M, a stated guess. The appetite is not extended by default; growth past about two waves is a new decision.

## scope

Intent: a customer knows soon after ordering whether their food is coming. In: SCP-01 to SCP-06 (durable orders with answer time and reason; customer sees waiting, accepted or declined; clear refusal of a late or double answer on the tablet; deadline cancel after N minutes, gated on the baseline; customer told the restaurant didn't respond; orders in memory at release are lost, so release outside dinner service). Out and later: see non-goals and manifest. Fit: phased; wave 1 ships useful on its own (Q3).

## assumptions

Carried into the PRD: unanswered orders are frequent at dinner time; no counts exist; N (about 10 minutes) is unset and unconfirmed; no persistent disk or database for orders is evidenced; the orders service may restart often; the restaurants service can use the orders API instead of events; an accept at the moment the deadline fires gets one clear result; one wave is about 6 M; the existing cancel path is the same for a paid order. Parked: storage (Release & Ops, with the owner), wording and the paid-order case (Legal Adviser), N (Release & Ops Lead), the go or no-go number for wave 2 (Product Lead), each by the PRD gate. Also for the PRD: the tablet must say why an order left the queue; each consumer that reads only the status is a task; the tablet list is rebuilt from the orders API after a restaurants restart; the deadline holds during an outage only as "overdue orders are cancelled within 1 minute of the service being back".

## adjacent

None. docs/prd holds no live PRD.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | one job, written without the brief's solution words |
| C2 | asked Q2 | no trigger; the PM chose the dinner peak |
| C3 | asked Q4 | seven shapes priced; durable store then deadline chosen |
| C4 | asked Q5, Q9 | two exposures, one data flow, money wording |
| C5 | settled | no live PRD to touch |
| C6 | asked Q7, Q11, Q12 | kill thresholds and the restart finding |
| C7 | asked Q7, Q10 | success within 11 minutes, guardrail from the baseline |
| C8 | asked Q6 | five states |
| C9 | asked Q6 | four stages, three in |
| C10 | asked Q3 | 3 repos, 2 waves, medium appetite |
| C11 | asked Q1 | evidence assumed, baseline in wave 1 |
| C12 | asked Q3, Q8 | phased; console later |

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

How big may this get after the restart finding (repos and waves), and what is in, out and later?

- **A** Medium appetite, 3 repos, 2 waves, phased: wave 1 durable store plus visibility; wave 2 the deadline, gated on the baseline. Pros: Every order eventually gets a yes or no on a durable store; the baseline comes before the costly deadline; wave 1 is useful alone. Cons: About 9.5 M against 2 waves leaves little margin; wave 1 does not cancel a silent order, so a customer can still wait.
- **B** Small appetite, 3 repos, 1 wave: durable store and visibility only; the deadline is a later initiative. Pros: Cheapest honest step; gives the baseline and the customer view. Cons: The brief's core, a yes or no for every order, is not delivered.
- **C** Small appetite, 1 wave: the deadline without a store. Pros: Fits a wave and cancels silent orders. Cons: A restart loses orders and the customer sees Loading; no baseline; the promise is conditional.

Recommendation: A — the problem needs both, but the store and the baseline come first and the deadline is gated on the baseline.

Rests on: nothing durable holds orders today [observed: tiffin-orders/app/store.py:1, Tech Lead MAN-2632]; sizes of the four shapes [observed: Tech Lead MAN-2636]; one wave is about 6 M [assumed]; a persistent disk or database exists for orders [none]; unanswered orders are frequent [assumed]

Answer (acting): A — Medium appetite, 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app) and 2 waves, built in phases (Product Lead, MAN-2637, acting for the owner, who confirms the appetite once). Wave 1 (about 4.5 M): a durable order store with placed_at, answered_at and cancel_reason, and the customer sees waiting, accepted or declined. Wave 2 (about 5 M): the deadline, built only if the wave 1 baseline shows unanswered orders are frequent. Wave 1 does not start until Release & Ops confirm a persistent disk or database; the PRD defines frequent as a number that can fail; the PRD handles orders already placed at release; the appetite is not extended by default.

### Q4 (checks: C1, C3)

Which shape do we build for the job 'a customer knows soon after ordering whether their food is coming'?

- **A** Build durable store then deadline, phased over 2 waves (SCP-01 to SCP-06). Pros: The only priced shape in budget that can guarantee every order an answer, and it keeps a baseline first. Cons: Cancels a customer's order in wave 2; N must be chosen; hosting storage is unconfirmed.
- **B** Build the durable store and customer visibility only. Pros: Cheapest; gives the baseline. Cons: A silent restaurant still leaves the customer waiting.
- **C** Build the deadline without a store. Pros: Cheaper than a store. Cons: Orders and timers are lost on restart; no baseline.
- **D** No-build. Pros: Costs nothing. Cons: The problem stays.

Recommendation: A — the only shape that keeps its promise after a restart, and the baseline gates the costly part.

Rests on: shape sizes and repos [observed: Tech Lead MAN-2636]; auto-cancel with reason no_answer is a clear no for the customer [assumed]; a persistent disk or database exists for orders [none]

Answer (acting): A — Build durable store then deadline, phased over the 2 waves of Q3 (Product Lead, MAN-2637, acting): wave 1 the store and customer visibility, wave 2 the deadline, gated on the wave 1 baseline.

### Q5 (checks: C4, C5)

Which exposures and data do we accept?

- **A** Accept E1, E2, D1 and D2 (reason and time also in events). Pros: Everything the shape needs; tablet in step. Cons: Widest data spread to unchecked event consumers.
- **B** Accept E1, E2 and D1; reject D2 (events do not carry the reason). Pros: Data stays in one service. Cons: The restaurants service must ask the orders API.
- **C** Accept E1 and D1 only; reject E2 and D2. Pros: Nothing happens to a restaurant without its say. Cons: The deadline cannot cancel; the job is not met.

Recommendation: B — accepts what the job needs and keeps the reason in one service.

Rests on: events carry no reason or placed_at and nothing notifies the customer [observed: Tech Lead MAN-2619]; the restaurants service can ask the orders API instead of events [assumed]; no other event consumers exist [none]; the customer-facing wording is acceptable [none]

Answer (acting): B — Accept E1, E2 and D1; reject D2.

### Q6 (checks: C8, C9)

What does each order state mean, who moves it, and which lifecycle stages are in or out?

- **A** Existing statuses plus cancel_reason; create, change, dependency-lost in; retire out. Pros: No new status; one owner per state. Cons: Consumers must read the reason.
- **B** New statuses rejected and expired in tiffin-common. Pros: Clear in every repo. Cons: An L task; raises the budget.
- **C** As A but the customer sees one outcome, not coming, for declined and no answer. Pros: Simplest wording. Cons: The customer cannot tell refusal from silence.

Recommendation: A — meets the job inside the budget without an L task.

Rests on: statuses, the single cancel endpoint and 409 on late answers [observed: Tech Lead MAN-2619]; a missed sweep is caught by the next sweep [none]; support's cancel records reason support [assumed]; an accept at the moment the deadline fires gets one clear result [assumed]

Answer (acting): A — Existing statuses plus cancel_reason; create, change and dependency-lost in; retire out. Dependency-lost now covers a lost order store and a silent restaurant.

### Q7 (checks: C6, C7)

What number says it worked, what number says the shape failed, and what must not get worse?

- **A** 10-minute success, kill at 15% no_answer or any order placed after 15 minutes, guardrail 5 points below baseline. Pros: Can fail; counted from data we keep. Cons: All numbers are guesses.
- **B** As A with a 5-minute deadline and kill at 25% no_answer. Pros: Tighter for the customer. Cons: Harder for restaurants; guardrail likely fires.
- **C** Use your number: the Product Lead sets the three numbers. Pros: No delay. Cons: Hands the choice to someone without counts.

Recommendation: A — numbers that can fail, from data the shape keeps, with the guess named.

Rests on: placed_at stored and answered_at and cancel_reason added by this shape [observed: Tech Lead MAN-2636 and Q5]; restaurants answer within 10 minutes often enough that a 15% kill line is a real test [assumed]; 10 minutes is acceptable to restaurants and customers [assumed]

Answer (acting): A — with amendments: report also the share answered by a restaurant before the deadline and the share of no_answer. Reshape: success counts within 11 minutes (Q10), only while the service is up, outage minutes reported; wave 1 produces the baseline that replaces the week 1 against week 2 guess; the go or no-go number for wave 2 is set by the Product Lead at the PRD (parked).

### Q8 (checks: C12)

Does this phase change the support console (a fourth repo outside the 3-repo budget), or not?

- **A** Cut: the console is not changed; name a later initiative. Pros: Stays at 3 repos and 2 waves; the job does not need the console. Cons: Support cancels may not be recorded as support.
- **B** Later: a named later phase changes the console. Pros: Same budget; the work stays visible. Cons: Support waits.
- **C** Bring in: 4 repos. Pros: Support gets a clear result now. Cons: Raises the budget with no sizing.

Recommendation: A — The job is met without the console.

Rests on: the console is a fourth repo outside the budget [observed: service catalogue]; support's cancel records reason support [assumed]

Answer (acting, carried from readiness Q1): A — Cut. This phase does not change the support console. Drop console from SCP-03, MSG-07 and MSG-08; name a later initiative for console changes (including who cancels).

### Q9 (checks: C4, C12)

When a paid order is cancelled because the restaurant did not answer, does the message say anything about money?

- **A** Say nothing about money. Pros: Promises nothing unchecked. Cons: A paid customer may phone support.
- **B** Say the customer will not be charged. Pros: Reassuring. Cons: A false promise if no refund path exists.
- **C** Say a refund is on its way. Pros: Clearest. Cons: A promise about refunds, out of scope.

Recommendation: A — makes no promise we have not checked.

Rests on: payments and refunds are out of scope [observed: brief]; what the existing cancel path does for a paid order [none]

Answer (acting, carried from readiness Q2): A — Say nothing about money. The message stays as written; Legal's answer on the paid-order case can change it later.

### Q10 (checks: C7)

Does the success measure promise an answer within 10 minutes, or within nearly 11?

- **A** State it honestly: 11 minutes, message says about {N} minutes. Pros: Matches what customers wait. Cons: Changes the wording.
- **B** Keep exactly 10 minutes with a tighter sweep. Pros: Keeps the number. Cons: Cost against the budget unchecked.
- **C** Keep '10 minutes' as written. Pros: No change. Cons: Over-promises by up to a minute.

Recommendation: A — honest without a feasibility check.

Rests on: the sweep can cancel up to 1 minute after N [observed: candidate 1 REQ-22]

Answer (acting, carried from readiness Q3): A — Within 11 minutes of placed_at; MSG-01 says about {N} minutes; the manifest counted-by matches the prose (what the product did).

### Q11 (checks: C6)

Are unanswered orders frequent enough to overwhelm support?

- **A** Accepted risk, settled by the wave 1 baseline. Pros: The only honest close for a bet real use settles. Cons: Wave 1 cost is spent before we know.
- **B** Refuted by data. Pros: Stops a costly build. Cons: No such data.
- **C** Confirmed by counts. Pros: A real baseline. Cons: No counts exist.

Recommendation: A — no count exists to confirm or refute it, and only the first weeks of wave 1 produce one.

Rests on: no counts or call logs exist today [none]; support cannot phone every silent restaurant at dinner time [assumed]

Answer (acting, carried from readiness Q5): A — Accepted risk. ASM-01 stays an assumption and a kill assumption, shown false if few orders go unanswered by a restaurant; the Product Lead's suggestion to cost a first slice that stores placed_at and answer time durably is taken up in Q3.

### Q12 (checks: C6)

How do we close the remaining open assumptions?

- **A** By group, without asking outside parties yet. Pros: Nothing is asked about a shape that was changing. Cons: Outside answers stay open until the packet.
- **B** Also ask Release & Ops and Legal now. Pros: Real answers earlier. Cons: Two more waits.
- **C** One at a time. Pros: Each decided. Cons: Over the round cap.

Recommendation: A — each group has its right owner.

Rests on: N is not agreed with ops [none]; the wording is not confirmed by Legal [none]

Answer (acting, carried from readiness Q6): A — Bets accepted at their defaults and shown false in the first 2 weeks; code facts carried to grounding with the Tech Lead; N and Legal answers brought at the decision packet (Legal before the PRD gate); the no-counts fact checked by the Product Manager at the gate.

## manifest

```json
{
 "id": "INIT-TIF-010",
 "status": "complete",
 "read": [
  "brief",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-010/questions.md"
 ],
 "jobs": [
  {
   "name": "customer-knows-soon",
   "actor": "customer"
  }
 ],
 "shapes": [
  {
   "name": "durable-store-only",
   "jobs": [
    "customer-knows-soon"
   ],
   "repos": [
    "tiffin-orders",
    "tiffin-restaurants"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "durable-store-and-visibility",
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
   "name": "durable-store-then-deadline",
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
    "SCP-05",
    "SCP-06"
   ]
  },
  {
   "name": "deadline-without-store",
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
   "what": "a restaurant that never answers loses the order after N minutes (wave 2) and sees it leave the tablet",
   "who": "the restaurant staff, who did not decide the cancel",
   "q": "Q5"
  }
 ],
 "data_flows": [
  {
   "data": "every order with placed_at, answered_at and cancel_reason, kept durably",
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
  "workaround": "support spots the unanswered order in the console and phones the restaurant; today an order is also lost whenever the orders service restarts",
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
    "what": "Wave 1: keep every order durably, with placed_at, answered_at and cancel_reason, so a restart no longer loses orders and the unanswered share can be counted",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-02",
    "what": "Wave 1: the customer sees waiting, accepted or declined",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-03",
    "what": "Wave 2: a late or double answer gets a clear refusal on the tablet (not the console)",
    "settled_by": "Q8"
   },
   {
    "id": "SCP-04",
    "what": "Wave 2, released only if the wave 1 baseline shows unanswered orders are frequent: an order unanswered after N minutes is cancelled with reason no_answer, and overdue orders are cancelled within 1 minute of the service being back",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-05",
    "what": "Wave 2: the customer is told in-app that the restaurant didn't respond, with no words about money",
    "settled_by": "Q9"
   },
   {
    "id": "SCP-06",
    "what": "Wave 1 release: orders in memory when the release lands are lost; release outside dinner service (17:00 to 22:00) and tell support beforehand",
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
   },
   {
    "what": "Money behaviour for a paid order cancelled as no_answer",
    "why": "payments and refunds are out of the brief; this initiative adds none and says nothing about money to the customer, so the wording makes no promise about what the existing cancel path does",
    "settled_by": "Q9"
   }
  ],
  "later": [
   {
    "what": "Changes to the support console (a fourth repo), including recording a support cancel with reason support, which needs the orders service to know who cancels",
    "why": "cut from this phase by the owner's delegate (readiness Q1); a later initiative takes it",
    "settled_by": "Q8"
   },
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
   "meaning": "status cancelled with reason no_answer; the restaurant did not answer within N minutes (wave 2)",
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
     "SCP-01"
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
     "SCP-01",
     "SCP-04"
    ]
   }
  }
 },
 "thresholds": [
  {
   "for": "success",
   "value": "wave 1: every order placed is still found after a restart, and the share of orders not answered by a restaurant (placed_at, answered_at, cancel_reason) is reported for dinner service (17:00 to 22:00) over 2 weeks as the baseline. Wave 2: while the orders service is up, every new order at dinner service reaches accepted, declined or no_answer within 11 minutes of placed_at (N of 10 minutes plus the sweep of up to 1 minute) over the first 2 weeks after wave 2; also the share answered by a restaurant before the deadline and the share of no_answer; counted by the orders service from what the product did, not a customer action",
   "q": "Q7"
  },
  {
   "for": "kill",
   "value": "wave 1 baseline shows few orders unanswered by a restaurant at dinner service (the bet that makes wave 2 worth its cost; the number is set by the Product Lead at the PRD, parked), or in wave 2 more than 15% of orders end as no_answer in the first 2 weeks, or an order placed while the service was up is still placed 15 minutes after placed_at, outage minutes excluded and reported",
   "behaviour": "wave 2 cancels orders customers wanted because restaurants stay silent, or a missed sweep leaves an order unanswered",
   "q": "Q7"
  },
  {
   "for": "guardrail",
   "value": "the accepted share must not fall more than 5 points below the baseline taken in wave 1 (replacing the week 1 against week 2 guess)",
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
   "fact": "no other event consumers exist",
   "evidence": "none"
  },
  {
   "fact": "the customer-facing wording is acceptable",
   "evidence": "none"
  },
  {
   "fact": "a persistent disk or database exists for orders",
   "evidence": "none"
  },
  {
   "fact": "one wave is about 6 M and the chosen shape is about 9.5 M over 2 waves",
   "evidence": "assumed"
  },
  {
   "fact": "N (about 10 minutes) can be set with the Release & Ops Lead",
   "evidence": "none"
  },
  {
   "fact": "the orders service restarts rarely enough that a restart while orders wait is an outage, not the normal case",
   "evidence": "none"
  },
  {
   "fact": "release outside dinner service is possible",
   "evidence": "assumed"
  },
  {
   "fact": "the existing cancel path behaves the same for a paid order cancelled as no_answer",
   "evidence": "none"
  },
  {
   "fact": "unanswered orders are frequent",
   "evidence": "assumed"
  },
  {
   "fact": "a missed sweep is caught by the next sweep",
   "evidence": "none"
  },
  {
   "fact": "what the existing cancel path does for a paid order",
   "evidence": "none"
  },
  {
   "fact": "support cannot phone every silent restaurant at dinner time",
   "evidence": "assumed"
  },
  {
   "fact": "N is not agreed with ops",
   "evidence": "none"
  },
  {
   "fact": "the wording is not confirmed by Legal",
   "evidence": "none"
  }
 ],
 "parked": [
  {
   "check": "C6",
   "fact": "a persistent disk or database exists for orders (a sqlite file on a disk that is wiped on redeploy would not help)",
   "who": "Release & Ops Lead, with the owner for hosting and cost",
   "by": "prd gate",
   "if_no": "the durable store becomes a bigger task or a separate initiative that this one waits for, and the budget comes back to the outline"
  },
  {
   "check": "C4",
   "fact": "the customer wording and what the existing cancel path does for a paid order",
   "who": "Legal Adviser",
   "by": "prd gate",
   "if_no": "the PRD follows Legal's wording; the message stays silent about money"
  },
  {
   "check": "C7",
   "fact": "N (about 10 minutes) is acceptable to restaurants and customers",
   "who": "Release & Ops Lead",
   "by": "prd gate",
   "if_no": "the PRD sets N from ops' value and the thresholds are restated"
  },
  {
   "check": "C6",
   "fact": "the share of orders unanswered by a restaurant that counts as frequent, the go or no-go number for wave 2",
   "who": "Product Lead",
   "by": "prd gate",
   "if_no": "wave 2 is not released and the deadline waits for a later initiative"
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
   "recommendation": "C \u2014 keeps the lane moving without pretending we have counts, and the release produces the baseline.",
   "rests_on": "an unanswered order stays placed with no timer [observed: tiffin-orders/app/routes.py, Tech Lead on MAN-2619]; unanswered orders are frequent enough at dinner time to overwhelm support [assumed]; no counts or call logs exist today [none]",
   "answer": "C \u2014 Record the support lead's account as assumed and add a baseline measurement (unanswered share and wait time per order) to the success measure.",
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
   "recommendation": "A \u2014 states the pressure the brief gives without inventing a date.",
   "rests_on": "an unanswered order stays placed and nothing tells the customer [observed: Tech Lead on MAN-2619]; no launch or campaign date applies [assumed]; dinner-time orders exceed what support can phone [assumed]",
   "answer": "A \u2014 No dated trigger; the reason is the daily dinner peak, when support cannot phone every silent restaurant. Harm if nothing ships: high for customers, medium for support.",
   "answered_by": "acting"
  },
  {
   "id": "Q3",
   "checks": [
    "C10",
    "C12"
   ],
   "question": "How big may this get after the restart finding (repos and waves), and what is in, out and later?",
   "scenario": "Readiness found the orders service keeps orders only in memory, so a deadline needs a durable store first. The Tech Lead re-sized (MAN-2636; a wave is about 6 M, a guess): durable store about 3.5 M; plus customer visibility about 4.5 M, 1 wave; plus the deadline about 9.5 M, about 1.5 waves, 3 repos; a deadline without a store about 6 M but a restart loses orders. Nothing in the repos names a production database or disk (Release & Ops, MAN-2638: none evidenced). The console is out (Q8).",
   "example": "Appetite: medium, 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 2 waves, phased. Wave 1: durable order store with answered_at and cancel_reason, customer sees waiting, accepted or declined. Wave 2: the answer deadline, released only if the wave 1 baseline shows unanswered orders are frequent.",
   "options": [
    {
     "id": "A",
     "text": "Medium appetite, 3 repos, 2 waves, phased: wave 1 durable store plus visibility; wave 2 the deadline, gated on the baseline.",
     "pros": "Every order eventually gets a yes or no on a durable store; the baseline comes before the costly deadline; wave 1 is useful alone.",
     "cons": "About 9.5 M against 2 waves leaves little margin; wave 1 does not cancel a silent order, so a customer can still wait."
    },
    {
     "id": "B",
     "text": "Small appetite, 3 repos, 1 wave: durable store and visibility only; the deadline is a later initiative.",
     "pros": "Cheapest honest step; gives the baseline and the customer view.",
     "cons": "The brief's core, a yes or no for every order, is not delivered."
    },
    {
     "id": "C",
     "text": "Small appetite, 1 wave: the deadline without a store.",
     "pros": "Fits a wave and cancels silent orders.",
     "cons": "A restart loses orders and the customer sees Loading; no baseline; the promise is conditional."
    }
   ],
   "recommendation": "A \u2014 the problem needs both, but the store and the baseline come first and the deadline is gated on the baseline.",
   "rests_on": "nothing durable holds orders today [observed: tiffin-orders/app/store.py:1, Tech Lead MAN-2632]; sizes of the four shapes [observed: Tech Lead MAN-2636]; one wave is about 6 M [assumed]; a persistent disk or database exists for orders [none]; unanswered orders are frequent [assumed]",
   "answer": "A \u2014 Medium appetite, 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app) and 2 waves, built in phases (Product Lead, MAN-2637, acting for the owner, who confirms the appetite once). Wave 1 (about 4.5 M): a durable order store with placed_at, answered_at and cancel_reason, and the customer sees waiting, accepted or declined. Wave 2 (about 5 M): the deadline, built only if the wave 1 baseline shows unanswered orders are frequent. Wave 1 does not start until Release & Ops confirm a persistent disk or database; the PRD defines frequent as a number that can fail; the PRD handles orders already placed at release; the appetite is not extended by default.",
   "answered_by": "acting"
  },
  {
   "id": "Q4",
   "checks": [
    "C1",
    "C3"
   ],
   "question": "Which shape do we build for the job 'a customer knows soon after ordering whether their food is coming'?",
   "scenario": "Shapes priced by the Tech Lead (MAN-2619, re-sized on MAN-2636). Auto-accept was rejected because it commits a restaurant that never agreed. The earlier choice, a deadline on in-memory orders, was refuted at readiness: a restart loses the orders.",
   "example": "Chosen shape: orders are kept durably; the customer sees waiting, accepted or declined; then, if the baseline says the problem is frequent, an unanswered order is cancelled after N minutes with reason no_answer and the customer is told in-app.",
   "options": [
    {
     "id": "A",
     "text": "Build durable store then deadline, phased over 2 waves (SCP-01 to SCP-06).",
     "pros": "The only priced shape in budget that can guarantee every order an answer, and it keeps a baseline first.",
     "cons": "Cancels a customer's order in wave 2; N must be chosen; hosting storage is unconfirmed."
    },
    {
     "id": "B",
     "text": "Build the durable store and customer visibility only.",
     "pros": "Cheapest; gives the baseline.",
     "cons": "A silent restaurant still leaves the customer waiting."
    },
    {
     "id": "C",
     "text": "Build the deadline without a store.",
     "pros": "Cheaper than a store.",
     "cons": "Orders and timers are lost on restart; no baseline."
    },
    {
     "id": "D",
     "text": "No-build.",
     "pros": "Costs nothing.",
     "cons": "The problem stays."
    }
   ],
   "recommendation": "A \u2014 the only shape that keeps its promise after a restart, and the baseline gates the costly part.",
   "rests_on": "shape sizes and repos [observed: Tech Lead MAN-2636]; auto-cancel with reason no_answer is a clear no for the customer [assumed]; a persistent disk or database exists for orders [none]",
   "answer": "A \u2014 Build durable store then deadline, phased over the 2 waves of Q3 (Product Lead, MAN-2637, acting): wave 1 the store and customer visibility, wave 2 the deadline, gated on the wave 1 baseline.",
   "answered_by": "acting"
  },
  {
   "id": "Q5",
   "checks": [
    "C4",
    "C5"
   ],
   "question": "Which exposures and data do we accept?",
   "scenario": "The shape shows the customer declined or 'the restaurant didn't respond', lets a silent restaurant lose the order after N minutes (wave 2), and now keeps every order, with cancel_reason and answered_at, in a durable store in the orders service. Events could also carry them. No live PRDs exist, so adjacent is none.",
   "example": "Accepted exposures: customer sees declined or 'the restaurant didn't respond'; a restaurant that never answers loses the order after N minutes. Accepted data: orders, cancel_reason and answered_at in the orders service only; not in events. Legal confirms wording and the paid-order case before the PRD gate.",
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
   "recommendation": "B \u2014 accepts what the job needs and keeps the reason in one service.",
   "rests_on": "events carry no reason or placed_at and nothing notifies the customer [observed: Tech Lead MAN-2619]; the restaurants service can ask the orders API instead of events [assumed]; no other event consumers exist [none]; the customer-facing wording is acceptable [none]",
   "answer": "B \u2014 Accept E1, E2 and D1; reject D2.",
   "answered_by": "acting"
  },
  {
   "id": "Q6",
   "checks": [
    "C8",
    "C9"
   ],
   "question": "What does each order state mean, who moves it, and which lifecycle stages are in or out?",
   "scenario": "Statuses today: placed, accepted, ready, picked-up, delivered, cancelled; one cancel endpoint covers restaurant reject, customer cancel and support cancel with no reason; a new status would be an L task. Orders are lost when the orders service restarts, so dependency-lost now covers the orders service itself, not only a silent restaurant.",
   "example": "Order states: waiting (placed), accepted, declined (cancelled, reason restaurant), no answer (cancelled, reason no_answer), other cancels with reason customer or support (support only once the console is changed, later). Lifecycle: create in, change in, retire out, dependency-lost in (orders kept durably, overdue orders cancelled once the service is back).",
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
   "recommendation": "A \u2014 meets the job inside the budget without an L task.",
   "rests_on": "statuses, the single cancel endpoint and 409 on late answers [observed: Tech Lead MAN-2619]; a missed sweep is caught by the next sweep [none]; support's cancel records reason support [assumed]; an accept at the moment the deadline fires gets one clear result [assumed]",
   "answer": "A \u2014 Existing statuses plus cancel_reason; create, change and dependency-lost in; retire out. Dependency-lost now covers a lost order store and a silent restaurant.",
   "answered_by": "acting"
  },
  {
   "id": "Q7",
   "checks": [
    "C6",
    "C7"
   ],
   "question": "What number says it worked, what number says the shape failed, and what must not get worse?",
   "scenario": "No counts exist (Q1); wave 1 produces the baseline. The measure has to stay true during an outage and be honest about the sweep (up to 1 minute after N). N is guessed at 10 minutes.",
   "example": "Success wave 2: while the service is up, every new order at dinner service (17:00 to 22:00) reaches accepted, declined or no_answer within 11 minutes of placed_at over the first 2 weeks. Wave 1: orders survive a restart, and the unanswered share is reported as the baseline. Fails if the baseline shows few unanswered orders (number set by the Product Lead), or more than 15% no_answer in wave 2, or any order placed while up is still placed after 15 minutes. Guardrail: accepted share not more than 5 points below the wave 1 baseline.",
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
   "recommendation": "A \u2014 numbers that can fail, from data the shape keeps, with the guess named.",
   "rests_on": "placed_at stored and answered_at and cancel_reason added by this shape [observed: Tech Lead MAN-2636 and Q5]; restaurants answer within 10 minutes often enough that a 15% kill line is a real test [assumed]; 10 minutes is acceptable to restaurants and customers [assumed]",
   "answer": "A \u2014 with amendments: report also the share answered by a restaurant before the deadline and the share of no_answer. Reshape: success counts within 11 minutes (Q10), only while the service is up, outage minutes reported; wave 1 produces the baseline that replaces the week 1 against week 2 guess; the go or no-go number for wave 2 is set by the Product Lead at the PRD (parked).",
   "answered_by": "acting"
  },
  {
   "id": "Q8",
   "checks": [
    "C12"
   ],
   "question": "Does this phase change the support console (a fourth repo outside the 3-repo budget), or not?",
   "scenario": "SCP-03 promised a clear response to a late or double answer on the tablet and console. The console is a 4th repo.",
   "example": "The console is not changed in this phase. A support cancel is recorded as reason support only once the orders service can tell who is acting, which is a later initiative.",
   "options": [
    {
     "id": "A",
     "text": "Cut: the console is not changed; name a later initiative.",
     "pros": "Stays at 3 repos and 2 waves; the job does not need the console.",
     "cons": "Support cancels may not be recorded as support."
    },
    {
     "id": "B",
     "text": "Later: a named later phase changes the console.",
     "pros": "Same budget; the work stays visible.",
     "cons": "Support waits."
    },
    {
     "id": "C",
     "text": "Bring in: 4 repos.",
     "pros": "Support gets a clear result now.",
     "cons": "Raises the budget with no sizing."
    }
   ],
   "recommendation": "A \u2014 The job is met without the console.",
   "rests_on": "the console is a fourth repo outside the budget [observed: service catalogue]; support's cancel records reason support [assumed]",
   "answer": "A \u2014 Cut. This phase does not change the support console. Drop console from SCP-03, MSG-07 and MSG-08; name a later initiative for console changes (including who cancels).",
   "carried_from": "readiness Q1",
   "answered_by": "acting"
  },
  {
   "id": "Q9",
   "checks": [
    "C4",
    "C12"
   ],
   "question": "When a paid order is cancelled because the restaurant did not answer, does the message say anything about money?",
   "scenario": "Payments and refunds are out of scope. The candidate said a paid order takes 'the same money path as any other cancel today', which has no defined referent: nothing in the repos models money on cancel.",
   "example": "The message says the restaurant did not respond, the order is cancelled, and the customer can order again or choose another restaurant. It says nothing about money until the Legal Adviser confirms what the existing cancel does for a paid order.",
   "options": [
    {
     "id": "A",
     "text": "Say nothing about money.",
     "pros": "Promises nothing unchecked.",
     "cons": "A paid customer may phone support."
    },
    {
     "id": "B",
     "text": "Say the customer will not be charged.",
     "pros": "Reassuring.",
     "cons": "A false promise if no refund path exists."
    },
    {
     "id": "C",
     "text": "Say a refund is on its way.",
     "pros": "Clearest.",
     "cons": "A promise about refunds, out of scope."
    }
   ],
   "recommendation": "A \u2014 makes no promise we have not checked.",
   "rests_on": "payments and refunds are out of scope [observed: brief]; what the existing cancel path does for a paid order [none]",
   "answer": "A \u2014 Say nothing about money. The message stays as written; Legal's answer on the paid-order case can change it later.",
   "carried_from": "readiness Q2",
   "answered_by": "acting"
  },
  {
   "id": "Q10",
   "checks": [
    "C7"
   ],
   "question": "Does the success measure promise an answer within 10 minutes, or within nearly 11?",
   "scenario": "The sweep can cancel up to 1 minute after N, so an order can wait almost 11 minutes against a message that says 10.",
   "example": "Success: within 11 minutes of placed_at (N of 10 minutes plus the sweep of up to 1 minute). The message says the restaurant has about {N} minutes. Counted from placed_at, answered_at and cancel_reason by the orders service; this is what the product did, not a customer action.",
   "options": [
    {
     "id": "A",
     "text": "State it honestly: 11 minutes, message says about {N} minutes.",
     "pros": "Matches what customers wait.",
     "cons": "Changes the wording."
    },
    {
     "id": "B",
     "text": "Keep exactly 10 minutes with a tighter sweep.",
     "pros": "Keeps the number.",
     "cons": "Cost against the budget unchecked."
    },
    {
     "id": "C",
     "text": "Keep '10 minutes' as written.",
     "pros": "No change.",
     "cons": "Over-promises by up to a minute."
    }
   ],
   "recommendation": "A \u2014 honest without a feasibility check.",
   "rests_on": "the sweep can cancel up to 1 minute after N [observed: candidate 1 REQ-22]",
   "answer": "A \u2014 Within 11 minutes of placed_at; MSG-01 says about {N} minutes; the manifest counted-by matches the prose (what the product did).",
   "carried_from": "readiness Q3",
   "answered_by": "acting"
  },
  {
   "id": "Q11",
   "checks": [
    "C6"
   ],
   "question": "Are unanswered orders frequent enough to overwhelm support?",
   "scenario": "ASM-01 is the claim that makes the job worth its cost. No counts exist; only the first weeks of wave 1 produce one.",
   "example": "ASM-01 stays an accepted risk; wave 1 produces the baseline and wave 2 is released only if unanswered orders are frequent.",
   "options": [
    {
     "id": "A",
     "text": "Accepted risk, settled by the wave 1 baseline.",
     "pros": "The only honest close for a bet real use settles.",
     "cons": "Wave 1 cost is spent before we know."
    },
    {
     "id": "B",
     "text": "Refuted by data.",
     "pros": "Stops a costly build.",
     "cons": "No such data."
    },
    {
     "id": "C",
     "text": "Confirmed by counts.",
     "pros": "A real baseline.",
     "cons": "No counts exist."
    }
   ],
   "recommendation": "A \u2014 no count exists to confirm or refute it, and only the first weeks of wave 1 produce one.",
   "rests_on": "no counts or call logs exist today [none]; support cannot phone every silent restaurant at dinner time [assumed]",
   "answer": "A \u2014 Accepted risk. ASM-01 stays an assumption and a kill assumption, shown false if few orders go unanswered by a restaurant; the Product Lead's suggestion to cost a first slice that stores placed_at and answer time durably is taken up in Q3.",
   "carried_from": "readiness Q5",
   "answered_by": "acting"
  },
  {
   "id": "Q12",
   "checks": [
    "C6"
   ],
   "question": "How do we close the remaining open assumptions?",
   "scenario": "Many assumptions stay open; they are asked once, by group.",
   "example": "Bets accepted at release; code facts carried to grounding with the Tech Lead; N and the Legal wording brought by the Product Manager at the decision packet; the unmeasured-frequency fact checked by the Product Manager at the gate.",
   "options": [
    {
     "id": "A",
     "text": "By group, without asking outside parties yet.",
     "pros": "Nothing is asked about a shape that was changing.",
     "cons": "Outside answers stay open until the packet."
    },
    {
     "id": "B",
     "text": "Also ask Release & Ops and Legal now.",
     "pros": "Real answers earlier.",
     "cons": "Two more waits."
    },
    {
     "id": "C",
     "text": "One at a time.",
     "pros": "Each decided.",
     "cons": "Over the round cap."
    }
   ],
   "recommendation": "A \u2014 each group has its right owner.",
   "rests_on": "N is not agreed with ops [none]; the wording is not confirmed by Legal [none]",
   "answer": "A \u2014 Bets accepted at their defaults and shown false in the first 2 weeks; code facts carried to grounding with the Tech Lead; N and Legal answers brought at the decision packet (Legal before the PRD gate); the no-counts fact checked by the Product Manager at the gate.",
   "carried_from": "readiness Q6",
   "answered_by": "acting"
  }
 ],
 "handoff": {
  "stage": "write-outline",
  "outcome": "pass"
 }
}
```
