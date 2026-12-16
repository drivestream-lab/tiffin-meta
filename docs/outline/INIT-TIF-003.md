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

# Outline — INIT-TIF-003: Every order gets a clear yes or no quickly

## job

A customer who orders food learns soon after ordering whether it is coming, at dinner time too. Today a new order shows on the restaurant's tablet and staff accept or reject it; when nobody does, support spots it in the console and phones the restaurant, and at dinner time they cannot keep up. The brief's own solution words ("clear yes or no") are one way to do the job; shapes considered (Q4): deadline then auto-decline (chosen), deadline then auto-accept, wait status only, restaurant reminders, a support queue, and no-build (support phones more).

**Problem evidence (C11, Q1):** frequency and cost are **assumed**, source is the support lead's brief with no counts. Workaround: support phones restaurants. Grounding counts unanswered and late-answered orders from order events over the last 4 weeks, split by dinner service.

## why-now

No dated trigger (Q2). The standing cause is the dinner-time overload. If nothing ships, customers keep waiting with no answer and phoning support or abandoning the order. Harm: high to customers at peak, medium to support.

## actors

Customer (benefits; sees waiting, then the answer). Restaurant staff (answer on the tablet; see an auto-decline). Support staff (see auto-declined orders in the console). The system sets the deadline outcome. Exposures accepted in Q5.

## outcome

A customer knows within the deadline whether their food is coming, without calling support, and a silent order is never left without an answer.

## non-goals

Out: payments and refunds; courier choice or assignment; menus and prices; ratings; anything after cooking starts. Later: restaurant tablet reminders; support console overdue view (Q3). No live PRD exists in `docs/prd`, so no adjacent line is touched.

## success-measure

At least 99% of new orders have an accepted, rejected or auto-declined outcome within 5 minutes of being placed, counted weekly over dinner service (18:00 to 21:00) from order records the orders service keeps; no new data flow. Guardrail: the share of orders accepted by restaurants falls no more than 5 points below the grounded baseline, and support calls about order status stay at or below baseline (Q7). The figures are proposals until grounding gives the baseline.

## kill-assumption

Fails if auto-declined orders exceed 20% of dinner-service orders for two consecutive weeks; the shape then declines food restaurants would have made. The brief's main claim (orders go unanswered at dinner time) is assumed, not observed. Checkable facts for grounding before the PRD gate: restaurants can see and answer the tablet within 5 minutes; whether a paid order can be declined without a refund step.

## states

Order: **waiting** (placed, no answer; moved out by staff, support or the deadline); **accepted** and **rejected** (restaurant staff on the tablet, or support on their behalf); **auto-declined** (deadline passed, set by the system, final: the tablet and console must not accept it). Lifecycle: create in (SCP-01); change in (SCP-02, SCP-03); retire out (after cooking is out of scope); dependency-lost out (tablet work, later). All settled in Q6.

## budget

3 repos, 1 wave: tiffin-orders, tiffin-common, tiffin-customer-app (Q3).

## scope

Intent: a customer knows soon after ordering whether their food is coming, at dinner time too. In: SCP-01 every new order has an answer deadline; SCP-02 a silent order is auto-declined at the deadline; SCP-03 the customer is told waiting, then the answer. Out and later as in non-goals. Fit: phased (Q3).

## assumptions

Problem frequency and cost; order events show answer times; no launch date is tied to this item; a silent order needs a new or changed status so tiffin-common is touched; a paid order can be declined without a refund step; the tablet shows a changed status to staff; status names and where cooking starts; console accept-for-someone on an auto-declined order (unchecked, and it must not be allowed); the orders service records placed and answered times; today's rates are unknown; restaurants can answer within 5 minutes at dinner time (unchecked).

## adjacent

None. `docs/prd` holds no live PRD.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job, one actor; no bundle; shapes rejected on the job (Q4) |
| C2 | asked Q2 | no trigger |
| C3 | asked Q4 | six shapes |
| C4 | asked Q5 | three exposures |
| C5 | settled | no live PRD |
| C6 | asked Q7 | kill line |
| C7 | asked Q7 | success and guardrail |
| C8 | asked Q6 | four states |
| C9 | asked Q6 | lifecycle |
| C10 | asked Q3 | budget |
| C11 | asked Q1 | assumed |
| C12 | asked Q3 | phased |

## questions

### Q1 — How often does a new order go unanswered, what does it cost, and what is the source of that number? (checks: C11)

The brief says some restaurants answer late and some never answer, and support cannot keep up at dinner time, but gives no counts.

- **A** Record the problem as assumed; check the unanswered-order count from order events over the last 4 weeks at grounding — pros: Moves on now; honest; cons: Scope and success threshold rest on a guess until grounding
- **B** Supply observed figures now — pros: Strongest base; cons: Needs the support lead's data first; delays the outline
- **C** Park it: the support lead confirms figures by the PRD gate — pros: Keeps going and names who checks; cons: Later rework if figures disappoint

**Recommendation:** A — the brief gives only the support lead's account, so assumed with a named check keeps the outline honest without stalling
**Rests on:** Support lead reports orders going unanswered at dinner time, with no counts [assumed]; Order events can show answer times [assumed]
**Answer (acting):** A — problem recorded as assumed, no invented counts; grounding counts unanswered and late-answered orders from order events over the last 4 weeks, split by dinner service. The PRD gate does not accept figures treated as observed.

### Q2 — Is there a date or event that makes this the time to ship, and what happens to customers if nothing ships? (checks: C2)

The brief names no date or trigger, only the dinner-time overload.

- **A** No dated trigger; harm high for customers at peak, medium for support — pros: Honest; no invented deadline; cons: Nothing forces a date
- **B** Name the dinner peak or a dated event as the trigger — pros: Gives the PRD a date; cons: I cannot supply the date
- **C** Rate harm low and go on with no trigger — pros: Cheap and unhurried; cons: Contradicts the brief

**Recommendation:** A — the brief gives a standing cause but no date
**Rests on:** Customers cannot tell whether food is coming until they phone support [observed: brief]; No launch date or event is tied to this item [assumed]
**Answer (acting):** A — no dated trigger; harm high to customers at peak, medium to support.

### Q3 — How many repos and waves may this item take, and what is in, out and later? (checks: C10, C12)

The brief lists four in-scope items; the catalogue has six code repos; three shapes were priced.

- **A** 3 repos, 1 wave, phased: orders, common, customer-app; in SCP-01 to SCP-03; later tablet reminders and console view — pros: Ships alone; smallest budget that does the job; cons: Support uses today's console; restaurants get no nudge until phase 2
- **B** 5 repos, 2 waves, budget raised: the whole brief — pros: Covers every in-scope line; cons: Largest cost; first benefit later
- **C** 2 repos, 1 wave: orders and customer-app; no new status — pros: Cheapest; cons: Silent order gets no defined outcome

**Recommendation:** A — the smallest budget that gives every order a yes or no, standing alone as a first phase
**Rests on:** The catalogue lists six code repos and tiffin-common holds OrderStatus [observed: config/service-catalog-drivestream-lab.yaml]; A defined outcome for a silent order needs a new or changed order status, so tiffin-common is touched [assumed]
**Answer (acting):** A — 3 repos, 1 wave, phased.

### Q4 — Which shape gives a silent order its answer, inside the 3-repo, 1-wave budget? (checks: C1, C3)

One job and one actor, so no bundle. What a silent order becomes at the deadline changes what the customer is told.

- **A** Deadline, then auto-decline (orders, common, customer-app) — pros: Every order gets a firm yes or no; fits budget; cons: Some orders lost at peak
- **B** Deadline, then auto-accept — pros: Fewer no's; cons: Promises food nobody agreed to make
- **C** Wait status only (orders, customer-app) — pros: Cheapest; cons: A silent order stays silent

**Recommendation:** A — the only option inside the budget that gives a firm answer without promising food nobody agreed to make
**Rests on:** Restaurants answer orders on the tablet by accepting or rejecting [observed: catalogue and brief]; A declined order can be ended without touching payments, refunds being out of scope [assumed]
**Answer (acting):** A — deadline, then auto-decline. Grounding must check whether a paid order can be declined without a refund step; if not, bring the minimum refund step into scope or hold the decline until payment state is known.

### Q5 — Which of the three views of an auto-decline do we accept, and in what wording? (checks: C4)

The customer, restaurant staff and support each see a decision nobody at the restaurant entered.

- **A** Accept all three, neutral wording — pros: Honest and plain; same words everywhere; cons: Customer may blame the restaurant
- **B** Customer and support only; tablet untouched — pros: Inside budget; cons: Restaurant mid-preparation gets no signal
- **C** Customer view with no reason — pros: Does not single out the restaurant; cons: Customer left guessing

**Recommendation:** A — the reason lets a customer stop waiting and reorder without phoning
**Rests on:** The tablet and console read order status from the orders service [observed: catalogue]; The tablet already surfaces a changed order status to staff [assumed]
**Answer (acting):** A — accept all three views with neutral wording, identical on every surface. Where the tablet shows nothing, the PRD names it a known gap with the risk of food prepared for a declined order. The customer message must not imply a refund that does not happen.

### Q6 — After an auto-decline, can the restaurant or support turn it into a yes? (checks: C8, C9)

The brief is silent on what declined means afterwards and who moves it.

- **A** Final: nobody can accept it afterwards — pros: The no can be trusted; simplest; cons: A restaurant a minute late loses the order
- **B** Short grace window for the restaurant — pros: Fewer lost orders; cons: Customer told no, then yes
- **C** Final for the restaurant, support can reinstate — pros: A rescue path; cons: Still flips the answer; console behaviour unchecked

**Recommendation:** A — a no that can flip back is not a clear answer
**Rests on:** Staff accept or reject on the tablet and support accepts or cancels in the console [observed: catalogue and brief]; The order's status names and where cooking started falls in them [assumed]; The console's accept-for-someone would work on an auto-declined order [none]
**Answer (acting):** A — auto-declined is final for this phase. The tablet and console must not accept an auto-declined order (a requirement, not an assumption).

### Q7 — What deadline do we set, and what numbers say this worked, failed, or did harm? (checks: C6, C7)

Success must be a number that could fail; the brief says only quickly.

- **A** 5-minute deadline; 99% within 5 minutes; kill above 20% auto-declined; guardrail as above — pros: Balanced, checkable; cons: Figures are proposals until grounding
- **B** 3-minute deadline; 99% within 3; kill above 30% — pros: Fastest answer; cons: More auto-declines at peak
- **C** 10-minute deadline; 95% within 10; kill above 10% — pros: Fewest lost orders; cons: Customer waits twice as long

**Recommendation:** A — the speed the brief asks for without making restaurants rush, and a named loss line
**Rests on:** The orders service records when an order is placed and when it is answered [assumed]; Today's unanswered and late-answered rates are not known [assumed]; Restaurants can see and answer the tablet within 5 minutes at dinner time [none]
**Answer (acting):** A — use the numbers as written; they are proposals, to be re-checked against the grounded baseline. The guardrail is not live until grounding produces the baseline.

## manifest

```json
{
  "id": "INIT-TIF-003",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "customer-knows-outcome",
      "actor": "customer"
    }
  ],
  "shapes": [
    {
      "name": "deadline-auto-decline",
      "jobs": [
        "customer-knows-outcome"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-common",
        "tiffin-customer-app"
      ],
      "verdict": "chosen",
      "q": "Q4",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03"
      ]
    },
    {
      "name": "deadline-auto-accept",
      "jobs": [
        "customer-knows-outcome"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-common",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "wait-status-only",
      "jobs": [
        "customer-knows-outcome"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "restaurant-reminders",
      "jobs": [
        "customer-knows-outcome"
      ],
      "repos": [
        "tiffin-restaurants",
        "tiffin-orders"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "support-queue",
      "jobs": [
        "customer-knows-outcome"
      ],
      "repos": [
        "tiffin-orders",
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
      "what": "customer sees an auto-decline and its reason that no restaurant staff entered",
      "who": "customer",
      "q": "Q5"
    },
    {
      "what": "restaurant staff see their order marked auto-declined",
      "who": "restaurant staff",
      "q": "Q5"
    },
    {
      "what": "support sees an auto-declined order and its reason in the console",
      "who": "support staff",
      "q": "Q5"
    }
  ],
  "data_flows": [],
  "problem": {
    "frequency": "orders go unanswered at dinner time; no counts",
    "cost": "customers wait without knowing whether food is coming and phone support; support phones restaurants and cannot keep up at dinner time",
    "source": "support lead's intake brief; no counts",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "",
    "settled_by": "Q2"
  },
  "budget": {
    "repos": 3,
    "waves": 1,
    "q": "Q3"
  },
  "scope": {
    "intent": "A customer knows soon after ordering whether their food is coming, at dinner time too.",
    "fit": "phased",
    "q": "Q3",
    "in": [
      {
        "id": "SCP-01",
        "what": "Every new order has an answer deadline",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-02",
        "what": "A silent order gets a defined outcome (auto-declined) at the deadline",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-03",
        "what": "The customer is told waiting, then the answer",
        "settled_by": "Q3"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "the brief puts them out",
        "settled_by": "brief"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "the brief puts it out",
        "settled_by": "brief"
      },
      {
        "what": "menus and prices",
        "why": "the brief puts them out",
        "settled_by": "brief"
      },
      {
        "what": "ratings",
        "why": "the brief puts them out",
        "settled_by": "brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "the brief puts it out",
        "settled_by": "brief"
      }
    ],
    "later": [
      {
        "what": "restaurant tablet reminders",
        "why": "needs tiffin-restaurants, over the 3-repo budget",
        "settled_by": "Q3"
      },
      {
        "what": "support console view of overdue orders",
        "why": "needs tiffin-console, over the 3-repo budget",
        "settled_by": "Q3"
      }
    ]
  },
  "states": [
    {
      "name": "waiting",
      "meaning": "the customer has placed the order and no answer has been given",
      "mover": "customer places it; restaurant staff, support or the deadline move it out",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-03"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant will make the order",
      "mover": "restaurant staff on the tablet, or support in the console on their behalf",
      "settled_by": "Q6",
      "scope": [
        "SCP-03"
      ]
    },
    {
      "name": "rejected",
      "meaning": "the restaurant will not make the order",
      "mover": "restaurant staff on the tablet, or support in the console on their behalf",
      "settled_by": "Q6",
      "scope": [
        "SCP-03"
      ]
    },
    {
      "name": "auto-declined",
      "meaning": "the deadline passed with no answer; the order is cancelled and final",
      "mover": "the system, at the deadline; nobody moves it out",
      "settled_by": "Q6",
      "scope": [
        "SCP-02",
        "SCP-03"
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
          "SCP-02",
          "SCP-03"
        ]
      },
      "retire": {
        "scope": "out",
        "why": "the brief puts everything after cooking starts out",
        "q": "Q6"
      },
      "dependency-lost": {
        "scope": "out",
        "why": "a tablet that cannot show the order is tablet work, later",
        "q": "Q6"
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "at least 99% of new orders have an accepted, rejected or auto-declined outcome within 5 minutes of being placed, counted weekly over dinner service (18:00 to 21:00) from order records",
      "q": "Q7"
    },
    {
      "for": "kill",
      "value": "auto-declined orders exceed 20% of dinner-service orders for two consecutive weeks",
      "behaviour": "customers lose food that restaurants would have made",
      "q": "Q7"
    },
    {
      "for": "guardrail",
      "value": "share of orders accepted by restaurants falls no more than 5 points below the grounded baseline, and support calls about order status stay at or below baseline",
      "q": "Q7"
    }
  ],
  "assumptions": [
    {
      "fact": "Support lead reports orders going unanswered at dinner time, with no counts",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "Order events can show answer times",
      "evidence": "assumed"
    },
    {
      "fact": "No launch date or event is tied to this item",
      "evidence": "assumed"
    },
    {
      "fact": "A defined outcome for a silent order needs a new or changed order status, so tiffin-common is touched",
      "evidence": "assumed"
    },
    {
      "fact": "A declined order can be ended without touching payments, refunds being out of scope",
      "evidence": "assumed"
    },
    {
      "fact": "The tablet already surfaces a changed order status to staff",
      "evidence": "assumed"
    },
    {
      "fact": "The order's status names and where cooking started falls in them",
      "evidence": "assumed"
    },
    {
      "fact": "The console's accept-for-someone would work on an auto-declined order",
      "evidence": "none"
    },
    {
      "fact": "The orders service records when an order is placed and when it is answered",
      "evidence": "assumed"
    },
    {
      "fact": "Today's unanswered and late-answered rates are not known",
      "evidence": "assumed"
    },
    {
      "fact": "Restaurants can see and answer the tablet within 5 minutes at dinner time",
      "evidence": "none"
    }
  ],
  "parked": [],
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
      "question": "How often does a new order go unanswered, what does it cost, and what is the source of that number?",
      "scenario": "The brief says some restaurants answer late and some never answer, and support cannot keep up at dinner time, but gives no counts.",
      "example": "Orders placed and left unanswered by the restaurant force support to phone restaurants by hand; at dinner time the team cannot keep up. Frequency and cost are assumed. Today support watches the console and phones the restaurant.",
      "options": [
        {
          "id": "A",
          "text": "Record the problem as assumed; check the unanswered-order count from order events over the last 4 weeks at grounding",
          "pros": "Moves on now; honest",
          "cons": "Scope and success threshold rest on a guess until grounding"
        },
        {
          "id": "B",
          "text": "Supply observed figures now",
          "pros": "Strongest base",
          "cons": "Needs the support lead's data first; delays the outline"
        },
        {
          "id": "C",
          "text": "Park it: the support lead confirms figures by the PRD gate",
          "pros": "Keeps going and names who checks",
          "cons": "Later rework if figures disappoint"
        }
      ],
      "recommendation": "A \u2014 the brief gives only the support lead's account, so assumed with a named check keeps the outline honest without stalling",
      "rests_on": "Support lead reports orders going unanswered at dinner time, with no counts [assumed]; Order events can show answer times [assumed]",
      "answer": "A \u2014 problem recorded as assumed, no invented counts; grounding counts unanswered and late-answered orders from order events over the last 4 weeks, split by dinner service. The PRD gate does not accept figures treated as observed.",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "Is there a date or event that makes this the time to ship, and what happens to customers if nothing ships?",
      "scenario": "The brief names no date or trigger, only the dinner-time overload.",
      "example": "No dated trigger. Why now: at dinner time support cannot phone every silent restaurant, so customers wait with no answer. If nothing ships, those customers keep calling support or abandon the order, and support stays overloaded at peak. Harm: high to customers at peak.",
      "options": [
        {
          "id": "A",
          "text": "No dated trigger; harm high for customers at peak, medium for support",
          "pros": "Honest; no invented deadline",
          "cons": "Nothing forces a date"
        },
        {
          "id": "B",
          "text": "Name the dinner peak or a dated event as the trigger",
          "pros": "Gives the PRD a date",
          "cons": "I cannot supply the date"
        },
        {
          "id": "C",
          "text": "Rate harm low and go on with no trigger",
          "pros": "Cheap and unhurried",
          "cons": "Contradicts the brief"
        }
      ],
      "recommendation": "A \u2014 the brief gives a standing cause but no date",
      "rests_on": "Customers cannot tell whether food is coming until they phone support [observed: brief]; No launch date or event is tied to this item [assumed]",
      "answer": "A \u2014 no dated trigger; harm high to customers at peak, medium to support.",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C10",
        "C12"
      ],
      "question": "How many repos and waves may this item take, and what is in, out and later?",
      "scenario": "The brief lists four in-scope items; the catalogue has six code repos; three shapes were priced.",
      "example": "Budget: 3 repos, 1 wave (tiffin-orders, tiffin-common, tiffin-customer-app). In: SCP-01, SCP-02, SCP-03. Out: payments and refunds; courier choice; menus and prices; ratings; anything after cooking starts. Later: restaurant tablet reminders; console overdue view. Fit: phased.",
      "options": [
        {
          "id": "A",
          "text": "3 repos, 1 wave, phased: orders, common, customer-app; in SCP-01 to SCP-03; later tablet reminders and console view",
          "pros": "Ships alone; smallest budget that does the job",
          "cons": "Support uses today's console; restaurants get no nudge until phase 2"
        },
        {
          "id": "B",
          "text": "5 repos, 2 waves, budget raised: the whole brief",
          "pros": "Covers every in-scope line",
          "cons": "Largest cost; first benefit later"
        },
        {
          "id": "C",
          "text": "2 repos, 1 wave: orders and customer-app; no new status",
          "pros": "Cheapest",
          "cons": "Silent order gets no defined outcome"
        }
      ],
      "recommendation": "A \u2014 the smallest budget that gives every order a yes or no, standing alone as a first phase",
      "rests_on": "The catalogue lists six code repos and tiffin-common holds OrderStatus [observed: config/service-catalog-drivestream-lab.yaml]; A defined outcome for a silent order needs a new or changed order status, so tiffin-common is touched [assumed]",
      "answer": "A \u2014 3 repos, 1 wave, phased.",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which shape gives a silent order its answer, inside the 3-repo, 1-wave budget?",
      "scenario": "One job and one actor, so no bundle. What a silent order becomes at the deadline changes what the customer is told.",
      "example": "Shape: every new order has an answer deadline. If the restaurant has not accepted or rejected by then, the order is declined and the customer is told no and why.",
      "options": [
        {
          "id": "A",
          "text": "Deadline, then auto-decline (orders, common, customer-app)",
          "pros": "Every order gets a firm yes or no; fits budget",
          "cons": "Some orders lost at peak"
        },
        {
          "id": "B",
          "text": "Deadline, then auto-accept",
          "pros": "Fewer no's",
          "cons": "Promises food nobody agreed to make"
        },
        {
          "id": "C",
          "text": "Wait status only (orders, customer-app)",
          "pros": "Cheapest",
          "cons": "A silent order stays silent"
        }
      ],
      "recommendation": "A \u2014 the only option inside the budget that gives a firm answer without promising food nobody agreed to make",
      "rests_on": "Restaurants answer orders on the tablet by accepting or rejecting [observed: catalogue and brief]; A declined order can be ended without touching payments, refunds being out of scope [assumed]",
      "answer": "A \u2014 deadline, then auto-decline. Grounding must check whether a paid order can be declined without a refund step; if not, bring the minimum refund step into scope or hold the decline until payment state is known.",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C4"
      ],
      "question": "Which of the three views of an auto-decline do we accept, and in what wording?",
      "scenario": "The customer, restaurant staff and support each see a decision nobody at the restaurant entered.",
      "example": "Exposure: the customer is told, in the app, that the restaurant could not confirm their order in time and the order is cancelled; support sees the order as auto-declined with the reason; restaurant staff see it only where the tablet already shows a status change. No new personal data is kept or sent.",
      "options": [
        {
          "id": "A",
          "text": "Accept all three, neutral wording",
          "pros": "Honest and plain; same words everywhere",
          "cons": "Customer may blame the restaurant"
        },
        {
          "id": "B",
          "text": "Customer and support only; tablet untouched",
          "pros": "Inside budget",
          "cons": "Restaurant mid-preparation gets no signal"
        },
        {
          "id": "C",
          "text": "Customer view with no reason",
          "pros": "Does not single out the restaurant",
          "cons": "Customer left guessing"
        }
      ],
      "recommendation": "A \u2014 the reason lets a customer stop waiting and reorder without phoning",
      "rests_on": "The tablet and console read order status from the orders service [observed: catalogue]; The tablet already surfaces a changed order status to staff [assumed]",
      "answer": "A \u2014 accept all three views with neutral wording, identical on every surface. Where the tablet shows nothing, the PRD names it a known gap with the risk of food prepared for a declined order. The customer message must not imply a refund that does not happen.",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "After an auto-decline, can the restaurant or support turn it into a yes?",
      "scenario": "The brief is silent on what declined means afterwards and who moves it.",
      "example": "States of the order: waiting for an answer; accepted and rejected (set by restaurant staff, or by support on their behalf); auto-declined (set by the system when the deadline passes). Auto-declined is final: the customer's no stands.",
      "options": [
        {
          "id": "A",
          "text": "Final: nobody can accept it afterwards",
          "pros": "The no can be trusted; simplest",
          "cons": "A restaurant a minute late loses the order"
        },
        {
          "id": "B",
          "text": "Short grace window for the restaurant",
          "pros": "Fewer lost orders",
          "cons": "Customer told no, then yes"
        },
        {
          "id": "C",
          "text": "Final for the restaurant, support can reinstate",
          "pros": "A rescue path",
          "cons": "Still flips the answer; console behaviour unchecked"
        }
      ],
      "recommendation": "A \u2014 a no that can flip back is not a clear answer",
      "rests_on": "Staff accept or reject on the tablet and support accepts or cancels in the console [observed: catalogue and brief]; The order's status names and where cooking started falls in them [assumed]; The console's accept-for-someone would work on an auto-declined order [none]",
      "answer": "A \u2014 auto-declined is final for this phase. The tablet and console must not accept an auto-declined order (a requirement, not an assumption).",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C6",
        "C7"
      ],
      "question": "What deadline do we set, and what numbers say this worked, failed, or did harm?",
      "scenario": "Success must be a number that could fail; the brief says only quickly.",
      "example": "Success: at least 99% of new orders have an accepted, rejected or auto-declined outcome within 5 minutes of being placed, counted weekly over dinner service (18:00 to 21:00) from the order records the orders service keeps. Kill: fails if auto-declined orders exceed 20% of dinner-service orders for two consecutive weeks. Guardrail: the share accepted by restaurants does not fall more than 5 points below baseline, and support calls about order status do not rise above baseline.",
      "options": [
        {
          "id": "A",
          "text": "5-minute deadline; 99% within 5 minutes; kill above 20% auto-declined; guardrail as above",
          "pros": "Balanced, checkable",
          "cons": "Figures are proposals until grounding"
        },
        {
          "id": "B",
          "text": "3-minute deadline; 99% within 3; kill above 30%",
          "pros": "Fastest answer",
          "cons": "More auto-declines at peak"
        },
        {
          "id": "C",
          "text": "10-minute deadline; 95% within 10; kill above 10%",
          "pros": "Fewest lost orders",
          "cons": "Customer waits twice as long"
        }
      ],
      "recommendation": "A \u2014 the speed the brief asks for without making restaurants rush, and a named loss line",
      "rests_on": "The orders service records when an order is placed and when it is answered [assumed]; Today's unanswered and late-answered rates are not known [assumed]; Restaurants can see and answer the tablet within 5 minutes at dinner time [none]",
      "answer": "A \u2014 use the numbers as written; they are proposals, to be re-checked against the grounded baseline. The guardrail is not live until grounding produces the baseline.",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
