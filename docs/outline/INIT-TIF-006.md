---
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
model: claude-sonnet-5-5
---

# INIT-TIF-006: Every order gets a clear yes or no quickly

## job
A customer who has ordered learns soon whether the restaurant will make the food, at dinner time too. Who hurts: customers (wait with no answer, then phone) and support (phone restaurants, cannot keep up at the peak). Evidence (Q1): the support lead's intake account, assumed, no counts; the workaround (support spots unanswered orders in the console and phones the restaurant) is observed. "Every order gets an answer for the restaurant to give" is one way to do the job; shapes considered: full loop (chosen, Q4), backstop only, support tooling only, no build.

## actors
Customer (waits, is told), restaurant staff (accept or reject on the tablet), support (console: accept or cancel for someone). Left out by the brief and affected: couriers only after an order is ready, so unaffected.

## outcome
A customer knows soon after ordering whether their food is coming. Unanswered orders end as a clear no after the time limit instead of an open wait.

## why-now
No dated trigger (Q1); the standing dinner-time peak. If nothing ships, harm is high: customers keep phoning support and some are never told; support cannot phone every restaurant at the peak.

## non-goals
Payments and refunds; courier choice; menus and prices; ratings; anything after cooking starts (brief). Whether cancel releases the customer's payment is parked, not decided here.

## success-measure
Support phone calls to restaurants about unanswered orders at the dinner peak fall at least 80% from baseline within 4 weeks of wave 2, counted in support's call log and the console. Guardrail: delivered share of dinner-peak orders falls no more than 3 points over any 2 weeks (Q7). Baselines pending.

## kill-assumption
Fails if more than 10% of dinner-peak orders are cancelled for no answer two weeks running after wave 1: the shape then cancels orders restaurants would have accepted a minute later. The main claim (orders go unanswered often enough to hurt) is assumed. Time limit 5 minutes, reviewed against response times logged in wave 1 before wave 2 (Q7).

## states
placed (waiting, restaurant or support moves it, system cancels at the limit), accepted (restaurant moves it), cancelled (reason rejected, no answer, support or customer; Q5). Lifecycle: create in, change in, retire out (after cooking starts), dependency-lost in (Q6).

## budget
5 repos, 2 waves (Q2). Wave 1: tiffin-orders, tiffin-common, tiffin-customer-app. Wave 2: tiffin-restaurants, tiffin-console.

## scope
Intent: a customer knows soon after ordering whether their food is coming, at dinner time too. In: SCP-01 to SCP-04. Out: the five exclusions. Later: none. Fits the budget (Q3).

## assumptions
Listed in the manifest: unknown frequency and support call volume, no-answer outcome fits existing repos, late-answering restaurants rare, outages rare, 5 minutes enough, peak hours, delivered share readable. Payment handling on cancel is parked.

## adjacent
None: there are no live PRDs.

## challenge
| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q4 | one job, shape chosen on the job |
| C2 | asked Q1 | no dated trigger |
| C3 | asked Q4 | three other shapes named |
| C4 | asked Q5 | exposure: customer sees no-answer reason |
| C5 | settled | no live PRDs |
| C6 | asked Q7 | kill number given |
| C7 | asked Q7 | success and guardrail |
| C8 | asked Q5 | states and payment parked |
| C9 | asked Q6 | four stages |
| C10 | asked Q2 | 5 repos, 2 waves |
| C11 | asked Q1 | evidence assumed |
| C12 | asked Q3 | fits |

## questions
Q1 problem evidence, answer B. Q2 budget, answer C. Q3 scope, answer A. Q4 shape, answer A. Q5 no-answer outcome, answer A. Q6 lifecycle, answer A. Q7 numbers, answer A with riders. Each answered by the Product Lead acting for the PM; full text in the manifest.

## manifest
```json
{
 "id": "INIT-TIF-006",
 "status": "complete",
 "read": [
  "brief",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "jobs": [
  {
   "name": "customer-knows-yes-or-no",
   "actor": "customer"
  }
 ],
 "shapes": [
  {
   "name": "full-loop",
   "jobs": [
    "customer-knows-yes-or-no"
   ],
   "repos": [
    "tiffin-orders",
    "tiffin-common",
    "tiffin-customer-app",
    "tiffin-restaurants",
    "tiffin-console"
   ],
   "verdict": "chosen",
   "q": "Q4",
   "scope": [
    "SCP-01",
    "SCP-02",
    "SCP-03",
    "SCP-04"
   ]
  },
  {
   "name": "backstop-only",
   "jobs": [
    "customer-knows-yes-or-no"
   ],
   "repos": [
    "tiffin-orders",
    "tiffin-common",
    "tiffin-customer-app"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "support-tooling-only",
   "jobs": [
    "customer-knows-yes-or-no"
   ],
   "repos": [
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
   "what": "the customer sees that the restaurant did not answer and that the order was cancelled without their action",
   "who": "customer",
   "q": "Q5"
  }
 ],
 "data_flows": [
  {
   "data": "each order's cancel reason, who answered and the restaurant's response time",
   "to": "server-store",
   "who_can_see": "support in the console",
   "q": "Q7"
  }
 ],
 "problem": {
  "frequency": "some restaurants answer late and some never; counts not known",
  "cost": "customers wait without knowing and phone support; support cannot phone every restaurant at the dinner peak",
  "source": "support lead's intake (brief)",
  "evidence": "assumed",
  "workaround": "support spots unanswered orders in the console and phones the restaurant",
  "settled_by": "Q1"
 },
 "why_now": {
  "trigger": "",
  "settled_by": "Q1"
 },
 "budget": {
  "repos": 5,
  "waves": 2,
  "q": "Q2"
 },
 "scope": {
  "intent": "a customer knows soon after ordering whether their food is coming, at dinner time too",
  "fit": "fits",
  "q": "Q3",
  "in": [
   {
    "id": "SCP-01",
    "what": "every new order gets an outcome: accepted, rejected, or cancelled by the system at a time limit with reason no answer",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-02",
    "what": "the customer is told while waiting and as soon as there is an outcome",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-03",
    "what": "the restaurant is reminded on its tablet while an order is unanswered",
    "settled_by": "Q3"
   },
   {
    "id": "SCP-04",
    "what": "support sees unanswered orders and steps in from the console",
    "settled_by": "Q3"
   }
  ],
  "out": [
   {
    "what": "payments and refunds",
    "why": "brief excludes it; payment handling on cancel is parked",
    "settled_by": "brief"
   },
   {
    "what": "choosing or assigning a courier",
    "why": "brief excludes it",
    "settled_by": "brief"
   },
   {
    "what": "menus and prices",
    "why": "brief excludes it",
    "settled_by": "brief"
   },
   {
    "what": "ratings",
    "why": "brief excludes it",
    "settled_by": "brief"
   },
   {
    "what": "anything after the restaurant starts cooking",
    "why": "brief excludes it",
    "settled_by": "brief"
   }
  ],
  "later": []
 },
 "states": [
  {
   "name": "placed",
   "meaning": "sent to the restaurant, no answer yet",
   "mover": "restaurant or support answers; system cancels at the limit",
   "settled_by": "Q5",
   "scope": [
    "SCP-01",
    "SCP-02"
   ]
  },
  {
   "name": "accepted",
   "meaning": "restaurant will make the food",
   "mover": "restaurant, or support for the restaurant",
   "settled_by": "Q5",
   "scope": [
    "SCP-01",
    "SCP-04"
   ]
  },
  {
   "name": "cancelled",
   "meaning": "the food will not be made; reason is rejected, no answer, or cancelled by support or customer",
   "mover": "restaurant, support, customer, or the system at the limit",
   "settled_by": "Q5",
   "scope": [
    "SCP-01",
    "SCP-02",
    "SCP-04"
   ]
  }
 ],
 "lifecycle": {
  "entity": "order's answer before cooking starts",
  "stages": {
   "create": {
    "scope": "in",
    "q": "Q6",
    "scp": [
     "SCP-01",
     "SCP-02"
    ]
   },
   "change": {
    "scope": "in",
    "q": "Q6",
    "scp": [
     "SCP-03",
     "SCP-04"
    ]
   },
   "retire": {
    "scope": "out",
    "why": "anything after cooking starts is out of scope per the brief",
    "q": "Q6"
   },
   "dependency-lost": {
    "scope": "in",
    "q": "Q6",
    "scp": [
     "SCP-01"
    ]
   }
  }
 },
 "thresholds": [
  {
   "for": "success",
   "value": "support phone calls to restaurants about unanswered orders at the dinner peak fall at least 80% from baseline within 4 weeks of wave 2; counted in support's call log and the console (baseline pending)",
   "q": "Q7"
  },
  {
   "for": "kill",
   "value": "more than 10% of dinner-peak orders cancelled for no answer, two weeks running after wave 1",
   "behaviour": "cancels orders restaurants would have accepted a minute later, sending hungry customers away",
   "q": "Q7"
  },
  {
   "for": "guardrail",
   "value": "delivered share of dinner-peak orders falls no more than 3 points from baseline over any 2 weeks",
   "q": "Q7"
  }
 ],
 "assumptions": [
  {
   "fact": "how often orders go unanswered",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "support call volume at dinner time",
   "evidence": "none",
   "of": "problem"
  },
  {
   "fact": "order service can carry a no-answer outcome without a new repo",
   "evidence": "assumed"
  },
  {
   "fact": "customer app can show a no-answer outcome",
   "evidence": "assumed"
  },
  {
   "fact": "staff cost at the peak",
   "evidence": "assumed"
  },
  {
   "fact": "restaurants answering just after the limit are rare",
   "evidence": "assumed"
  },
  {
   "fact": "outages are rare enough to treat as no answer",
   "evidence": "assumed"
  },
  {
   "fact": "normal restaurant response time and that 5 minutes is long enough",
   "evidence": "assumed"
  },
  {
   "fact": "dinner peak hours",
   "evidence": "assumed"
  },
  {
   "fact": "delivered share is readable from the order record",
   "evidence": "assumed"
  },
  {
   "fact": "cancel and payment handling in production",
   "evidence": "none"
  }
 ],
 "parked": [
  {
   "check": "C8",
   "fact": "whether cancel releases the customer's payment",
   "who": "payments owner",
   "by": "prd gate",
   "if_no": "the item returns to the PM; cancelling at the limit is unacceptable as written"
  }
 ],
 "challenge": {
  "C1": {
   "verdict": "asked",
   "q": "Q4"
  },
  "C2": {
   "verdict": "asked",
   "q": "Q1"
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
   "q": "Q5"
  },
  "C9": {
   "verdict": "asked",
   "q": "Q6"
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
   "q": "Q3"
  }
 },
 "questions": [
  {
   "id": "Q1",
   "checks": [
    "C11",
    "C2"
   ],
   "question": "What do we write as the problem's evidence and why now?",
   "scenario": "The brief gives no counts and no date; harm and trigger are the PM's choice.",
   "example": "Evidence: the support lead's intake account, assumed (no counts); workaround observed. No dated trigger; the standing dinner-time peak is why now. If nothing ships customers keep phoning support and some are never told.",
   "options": [
    {
     "id": "A",
     "text": "Record the account as assumed evidence; no dated trigger; harm high.",
     "pros": "Moves on now.",
     "cons": "PRD numbers start from a guess."
    },
    {
     "id": "B",
     "text": "As A, plus support pulls real counts before the PRD gate (parked).",
     "pros": "Measured baseline for the PRD thresholds.",
     "cons": "Adds a wait."
    },
    {
     "id": "C",
     "text": "PM supplies numbers and a dated trigger.",
     "pros": "Strongest evidence.",
     "cons": "Needs facts the asker lacks."
    }
   ],
   "recommendation": "B \u2014 a success number that can fail needs a baseline and support holds the counts.",
   "rests_on": "Support phones restaurants today [observed: brief]; how often orders go unanswered [assumed]; support call volume at dinner time [none]",
   "answer": "B \u2014 record the support lead's account as assumed evidence, workaround observed, no dated trigger (the standing dinner-time peak), harm high to customers and support; support pulls two counts (unanswered orders per dinner peak, support calls per week) before the PRD gate; if they differ a lot, scope reopens.",
   "answered_by": "acting"
  },
  {
   "id": "Q2",
   "checks": [
    "C10"
   ],
   "question": "How many repos and waves may this item take?",
   "scenario": "Six repos in the catalogue; shapes priced at 0, 2, 3 and 5 repos.",
   "example": "Budget: up to 5 repos across 2 waves. Wave 1 stands alone; wave 2 adds the restaurant reminder and the support action.",
   "options": [
    {
     "id": "A",
     "text": "2 repos, 1 wave.",
     "pros": "Cheapest.",
     "cons": "Customer still not told."
    },
    {
     "id": "B",
     "text": "3 repos, 1 wave.",
     "pros": "Customer told and every order decided.",
     "cons": "Support still phones."
    },
    {
     "id": "C",
     "text": "5 repos, 2 waves.",
     "pros": "Does the whole job in phases.",
     "cons": "Largest spend."
    }
   ],
   "recommendation": "C \u2014 the smallest budget that does the whole job the brief puts in scope; wave 1 is useful alone.",
   "rests_on": "Four in-scope areas [observed: brief]; shape repo lists [observed: config/service-catalog-drivestream-lab.yaml]; order service can carry a no-answer outcome without a new repo [assumed]; customer app can show a no-answer outcome [assumed]",
   "answer": "C \u2014 up to 5 repos across 2 waves. Wave 1: tiffin-orders, tiffin-common, tiffin-customer-app. Wave 2: tiffin-restaurants, tiffin-console. If the order service needs a sixth repo it is raised, not absorbed.",
   "answered_by": "acting"
  },
  {
   "id": "Q3",
   "checks": [
    "C12"
   ],
   "question": "What is in, out and later, and does it fit the budget?",
   "scenario": "The brief names four in-scope areas and five exclusions; item split and waves are the PM's call.",
   "example": "In: SCP-01 outcome for every order; SCP-02 customer told; SCP-03 restaurant reminded; SCP-04 support steps in. Out: payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts. Fits 5 repos, 2 waves.",
   "options": [
    {
     "id": "A",
     "text": "All four items in, fits; five exclusions out; nothing later.",
     "pros": "Matches the brief; wave 1 ships alone.",
     "cons": "Largest scope."
    },
    {
     "id": "B",
     "text": "Phased: SCP-01 and SCP-02 in; SCP-03 and SCP-04 later.",
     "pros": "Smallest first release.",
     "cons": "Support still phones."
    },
    {
     "id": "C",
     "text": "PM's own list.",
     "pros": "Exact.",
     "cons": "Needs facts the asker lacks."
    }
   ],
   "recommendation": "A \u2014 the brief names all four areas and Q2 holds them; dropping the console leaves the daily pain.",
   "rests_on": "Four in-scope areas and five exclusions [observed: brief]; each item maps to one repo [observed: service catalogue]; order service can carry a no-answer outcome without a new repo [assumed]",
   "answer": "A \u2014 all four items (SCP-01 to SCP-04) in scope across 5 repos and 2 waves; the five exclusions out; nothing deferred. Refund question carried to states; if it needs payment changes it comes back, not quietly widening scope.",
   "answered_by": "acting"
  },
  {
   "id": "Q4",
   "checks": [
    "C1",
    "C3"
   ],
   "question": "Which shape does the job?",
   "scenario": "One job: a customer who ordered learns soon whether the restaurant will make the food; four shapes priced in repos.",
   "example": "Shape chosen: full loop. Not chosen: backstop only, support tooling only, no build.",
   "options": [
    {
     "id": "A",
     "text": "Full loop: timeout decides, customer told, restaurant reminded, support acts (5 repos).",
     "pros": "Meets the intent and every in-scope item; wave 1 alone is the backstop.",
     "cons": "Largest; needs a states decision."
    },
    {
     "id": "B",
     "text": "Backstop only: timeout decides and customer told (3 repos).",
     "pros": "Smallest that informs the customer.",
     "cons": "Restaurants unprompted; support unchanged."
    },
    {
     "id": "C",
     "text": "Support tooling only (2 repos).",
     "pros": "Cheapest.",
     "cons": "Customer still not told."
    },
    {
     "id": "D",
     "text": "No build: more support staff.",
     "pros": "No engineering.",
     "cons": "Cost scales with volume; fails at the peak."
    }
   ],
   "recommendation": "A \u2014 only A and B inform the customer without a phone call and A covers Q3's items with B as wave 1.",
   "rests_on": "One job, four in-scope items [observed: brief, Q3]; repo lists [observed: service catalogue]; order service can carry a no-answer outcome without a new repo [assumed]; staff cost at the peak [assumed]",
   "answer": "A \u2014 full loop. Not chosen: backstop only (leaves restaurants unprompted and support without a quicker action), support tooling only (customer still not told), no build (does not scale at dinner time).",
   "answered_by": "acting"
  },
  {
   "id": "Q5",
   "checks": [
    "C8",
    "C4"
   ],
   "question": "What happens to an order the restaurant never answers?",
   "scenario": "The brief is silent on the no-answer outcome and touches the money side; the customer sees a reason they did not enter.",
   "example": "placed (waiting), accepted, cancelled with reason (rejected, no answer, by support or customer). After the limit the system moves placed to cancelled with reason no answer and tells the customer plainly.",
   "options": [
    {
     "id": "A",
     "text": "System cancels at the limit with reason no answer and tells the customer; payment as cancel does today, parked.",
     "pros": "Every order gets a clear answer; reuses cancelled.",
     "cons": "A slightly late restaurant loses the order; payment handling unknown."
    },
    {
     "id": "B",
     "text": "System never decides; flags to support and says still waiting.",
     "pros": "No order lost to a slow restaurant.",
     "cons": "Not a clear yes or no; support remains the bottleneck."
    },
    {
     "id": "C",
     "text": "System accepts at the limit.",
     "pros": "Customer hears yes.",
     "cons": "Promises food nobody agreed to make."
    }
   ],
   "recommendation": "A \u2014 the only option giving every order a clear answer without waiting on support.",
   "rests_on": "Statuses, no timer, no customer message on cancel [observed: Tech Lead MAN-2432]; cancel and payment handling in production [none]; restaurants answering just after the limit are rare [assumed]",
   "answer": "A \u2014 placed becomes cancelled with reason no answer at the limit, made by the system; customer told plainly; exposure accepted (customer sees a reason they did not enter and a status change without acting). Support may accept or cancel before the limit; a late restaurant accept is refused as today. Payment parked with the payments owner by the PRD gate; if cancel does not release it the item returns to the PM. PRD must add a no-answer customer message.",
   "answered_by": "acting"
  },
  {
   "id": "Q6",
   "checks": [
    "C9"
   ],
   "question": "Which lifecycle stages of the order's answer are in scope?",
   "scenario": "The brief covers the start and the answer and excludes after cooking starts; silent on a late answer and an unreachable restaurant.",
   "example": "create in; change in (answer before the limit, cancel stands after); retire out; dependency-lost in (unreachable restaurant is unanswered).",
   "options": [
    {
     "id": "A",
     "text": "Four stages as proposed.",
     "pros": "One rule covers silent restaurants and outages.",
     "cons": "A restaurant answering just after the limit loses the order."
    },
    {
     "id": "B",
     "text": "As A, support may revive a system-cancelled order in a grace period.",
     "pros": "Recovers late answers.",
     "cons": "New transition out of cancelled; touches the parked payment point."
    },
    {
     "id": "C",
     "text": "As A but dependency-lost out.",
     "pros": "Does not cancel on outages.",
     "cons": "Brings back the unbounded wait."
    }
   ],
   "recommendation": "A \u2014 one rule, no new transition out of cancelled.",
   "rests_on": "Brief in and out lists [observed: brief]; accept after cancel refused today [observed: Tech Lead MAN-2432]; outages are rare enough to treat as no answer [assumed]",
   "answer": "A \u2014 create in (SCP-01, SCP-02); change in (SCP-03, SCP-04; cancel stands after the limit, never revived); retire out (after cooking starts is out per the brief); dependency-lost in (SCP-01; unreachable restaurant treated as unanswered).",
   "answered_by": "acting"
  },
  {
   "id": "Q7",
   "checks": [
    "C6",
    "C7",
    "C4"
   ],
   "question": "What are the success, kill and guardrail numbers, and the time limit?",
   "scenario": "The brief gives no numbers; a timer-based success would be true by construction.",
   "example": "Success: support phone calls to restaurants about unanswered orders at the dinner peak fall at least 80% from baseline within 4 weeks of wave 2. Kill: more than 10% of dinner-peak orders cancelled for no answer two weeks running after wave 1. Guardrail: delivered share does not fall more than 3 points. Limit 5 minutes.",
   "options": [
    {
     "id": "A",
     "text": "5 min limit; 80% fewer calls in 4 weeks of wave 2; kill above 10% no-answer cancels two weeks running; guardrail 3 points.",
     "pros": "Can fail; measured outside the timer; kill and guardrail watch the harm.",
     "cons": "Numbers are proposals, baseline pending."
    },
    {
     "id": "B",
     "text": "3 min limit; 90% fewer calls; kill 5%; guardrail 2 points.",
     "pros": "Faster, stricter.",
     "cons": "Cancels slow but willing restaurants; trips the kill."
    },
    {
     "id": "C",
     "text": "PM's own numbers or use your number.",
     "pros": "Settles with authority.",
     "cons": "Needs the PM's numbers."
    }
   ],
   "recommendation": "A \u2014 smallest set of numbers that can fail and does not depend on the timer.",
   "rests_on": "support call volume at dinner time [none]; how often orders go unanswered [assumed]; normal restaurant response time and that 5 minutes is long enough [assumed]; dinner peak hours [assumed]; delivered share is readable from the order record [assumed]",
   "answer": "A \u2014 with two riders: wave 1 logs restaurant response times and the 5-minute limit is reviewed against them before wave 2 (moves if most accepts land between 5 and 8 minutes); every number reads baseline pending until support delivers the Q1 counts, and the PRD sets dinner-peak hours and confirms delivered share is readable from the order record. Data kept: each order's cancel reason and who answered, readable by support.",
   "answered_by": "acting"
  }
 ],
 "handoff": {
  "stage": "write-outline",
  "outcome": "pass"
 }
}
```
