---
id: INIT-TIF-002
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

# Outline: INIT-TIF-002 — Every order gets a clear yes or no quickly

## job
The job: within a short, stated time after ordering, a customer is told whether the restaurant will make their food, dinner peak included (rewrite confirmed in Q1). The brief's own solution words (a tablet, console calls) are one way to do it, not the job. Other shapes for the same job: inform-only, support-queue, auto-resolve, no-build (see `manifest`). Problem evidence (Q1): frequency and cost are not measured and are **assumed** from the support lead's account; today support spots unanswered orders in the console and phones the restaurant, and cannot keep up at dinner time. The counts are parked with the support lead by the prd gate.

## actors
The customer is served. Restaurant staff receive reminders and give the answer. Support staff keep the console, which can already accept or cancel for someone; unchanged in phase 1. Couriers are not affected before the restaurant accepts.

## outcome
A customer who orders sees that the restaurant has not yet answered, and is told promptly when the yes or no comes; an order that sits unanswered prompts the restaurant. Phase 1 does **not** guarantee an answer for every order: that guarantee is the later automatic yes or no.

## why-now
No dated trigger (Q2). Support already cannot keep up at dinner time. If nothing ships, customers at dinner peak keep waiting for an answer until they phone, and support's phone load stays unmanageable. Harm: high for customers, medium for support (assumed).

## kill-assumption
Fails if more than 5% of dinner-peak orders are still unanswered 10 minutes after the reminder, at 4 weeks (Q7). The shape then does the wrong thing: restaurants get reminders they ignore and customers watch a waiting screen with no answer. The main claim, that restaurant staff act on a tablet reminder, is **assumed**; the kill number tests it. If it fires, automatic yes or no is pulled into phase 2.

## states
Order states (Q6): placed, accepted, rejected, cancelled-by-support, and unanswered-late, which is a time marker on a placed order, not a new status, so the shared status type stays unchanged. Lifecycle: create in; change out (no reversal of an answer); retire out (after cooking, per the brief); dependency-lost out (an order whose tablet is offline gets no reminder in phase 1).

## budget
3 repos, 2 waves (Q3). Repo counts per shape come from catalogue descriptions and are assumed.

## scope
Intent: a customer knows soon after ordering whether their food is coming, at dinner time too. In: SCP-01 restaurant reminded of an unanswered order; SCP-02 customer sees a waiting state and is told when the answer comes. Out: the brief's list (payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts). Later: support queue in the console; automatic yes or no after a time limit. Fit: phased (Q4).

## non-goals
Payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking. Not in phase 1: a guaranteed answer for every order, a new shared order status, handling offline tablets.

## success-measure
At least 90% of dinner-peak (18:00 to 21:00) orders get a yes or no within 5 minutes of placement, over 4 weeks after release, counted from order records in tiffin-orders (Q7). All figures are provisional until the support lead's baseline arrives at the prd gate. Guardrail: rejection rate no more than 2 points above baseline, and support calls about unanswered orders not up beyond a tolerance set from the measured baseline. Counting needs tiffin-orders to record placement, reminder and answer times: a data seam for the PRD and the Legal Adviser.

## assumptions
Carried to the PRD as assumptions: frequency and cost of the problem; no counts exist; no dated trigger; harm levels; repos per shape; effort per repo; restaurant staff act on a tablet reminder (the main risk); unanswered-late is not a status today; a tablet's online state is unknown to the system; baseline counts will come from the support lead; tiffin-orders can record the timings.

## adjacent
None. There are no live PRDs in `docs/prd/`.

## challenge
| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | one job, one actor; rewrite confirmed in Q1 |
| C2 | asked Q2 | no trigger; PM chose to record none |
| C3 | asked Q5 | remind-and-inform chosen over inform-only, auto-resolve, no-build |
| C4 | asked Q7 | one data flow (order timing); no exposures |
| C5 | settled | no live PRDs |
| C6 | asked Q7 | kill threshold and behaviour |
| C7 | asked Q7 | success and guardrail |
| C8 | asked Q6 | states and movers |
| C9 | asked Q6 | lifecycle stages |
| C10 | asked Q3 | 3 repos, 2 waves |
| C11 | asked Q1 | numbers parked with the support lead |
| C12 | asked Q4 | phased |

## questions
All seven were put to the Product Lead and answered as `acting` (the decision packet puts them to the owner before the gate).
- Q1 (C11): B — numbers parked with the support lead by the prd gate; frequency and cost assumed until then.
- Q2 (C2): A — no dated trigger; standing dinner-time load.
- Q3 (C10): B — 3 repos, 2 waves.
- Q4 (C12): A — phase 1 = SCP-01 and SCP-02; support queue and automatic yes or no later; fit phased.
- Q5 (C1, C3): A — remind-and-inform.
- Q6 (C8, C9): A — unanswered-late is a time marker; create in, other stages out.
- Q7 (C4, C6, C7): A — 90% within 5 minutes; kill above 5% unanswered at 10 minutes; guardrails on rejection rate and support calls; figures provisional.
The full options, recommendations and answers are in the manifest.

## manifest
```json
{
  "id": "INIT-TIF-002",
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
      "name": "remind-and-inform",
      "jobs": [
        "customer-knows-yes-or-no"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-restaurants",
        "tiffin-customer-app"
      ],
      "verdict": "chosen",
      "q": "Q5",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "inform-only",
      "jobs": [
        "customer-knows-yes-or-no"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "support-queue",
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
      "name": "auto-resolve",
      "jobs": [
        "customer-knows-yes-or-no"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-common",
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
  "exposures": [],
  "data_flows": [
    {
      "data": "order timing: placed, reminder sent, answered",
      "to": "server-store",
      "who_can_see": "support and the product team",
      "q": "Q7"
    }
  ],
  "problem": {
    "frequency": "unknown; dinner-time peaks (assumed)",
    "cost": "customers wait with no answer until they phone; support phones restaurants by hand and cannot keep up (assumed)",
    "source": "support lead's brief; no counts",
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
    "waves": 2,
    "q": "Q3"
  },
  "scope": {
    "intent": "a customer knows soon after ordering whether their food is coming, at dinner time too",
    "fit": "phased",
    "q": "Q4",
    "in": [
      {
        "id": "SCP-01",
        "what": "restaurant is reminded when a new order sits unanswered",
        "settled_by": "Q4"
      },
      {
        "id": "SCP-02",
        "what": "customer sees a waiting state and is told when the yes or no comes",
        "settled_by": "Q4"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "brief puts them out; not needed for the answer",
        "settled_by": "brief"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "brief puts it out; happens after the restaurant accepts",
        "settled_by": "brief"
      },
      {
        "what": "menus and prices",
        "why": "brief puts them out",
        "settled_by": "brief"
      },
      {
        "what": "ratings",
        "why": "brief puts them out",
        "settled_by": "brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "brief puts it out",
        "settled_by": "brief"
      }
    ],
    "later": [
      {
        "what": "support queue of unanswered orders in the console",
        "why": "console already shows orders and phone numbers; over the 3-repo budget with phase 1",
        "settled_by": "Q4"
      },
      {
        "what": "automatic yes or no after a time limit",
        "why": "needs a shared order status change and 5 repos; pulled in only if the kill number fires",
        "settled_by": "Q4"
      }
    ]
  },
  "states": [
    {
      "name": "placed",
      "meaning": "the customer ordered; no yes or no yet",
      "mover": "customer places; restaurant staff or support answers",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the yes: the restaurant will make the food",
      "mover": "restaurant staff, or support from the console",
      "settled_by": "Q6",
      "scope": [
        "SCP-02"
      ]
    },
    {
      "name": "rejected",
      "meaning": "the no: the restaurant will not make the food",
      "mover": "restaurant staff",
      "settled_by": "Q6",
      "scope": [
        "SCP-02"
      ]
    },
    {
      "name": "cancelled-by-support",
      "meaning": "a no given by support from the console",
      "mover": "support staff",
      "settled_by": "Q6",
      "scope": [
        "SCP-02"
      ]
    },
    {
      "name": "unanswered-late",
      "meaning": "a time marker on a placed order past the time limit with no answer; not a new order status",
      "mover": "time passing; cleared when the order is answered",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-02"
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
          "SCP-01",
          "SCP-02"
        ]
      },
      "change": {
        "scope": "out",
        "why": "reversing an answer after it is given is later",
        "q": "Q6"
      },
      "retire": {
        "scope": "out",
        "why": "brief puts everything after cooking out of scope",
        "q": "Q6"
      },
      "dependency-lost": {
        "scope": "out",
        "why": "an offline tablet gets no reminder in phase 1; deferred with the support queue",
        "q": "Q6"
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "at least 90% of dinner-peak (18:00-21:00) orders get a yes or no within 5 minutes of placement, over 4 weeks after release, counted from order records in tiffin-orders (provisional until baseline)",
      "q": "Q7"
    },
    {
      "for": "kill",
      "value": "more than 5% of dinner-peak orders still unanswered 10 minutes after the reminder, at 4 weeks",
      "behaviour": "restaurants get reminders they ignore and customers watch a waiting screen with no answer; automatic yes or no is pulled into phase 2",
      "q": "Q7"
    },
    {
      "for": "guardrail",
      "value": "rejection rate no more than 2 points above baseline, and support calls about unanswered orders not up beyond a tolerance set with the measured baseline, over the same 4 weeks",
      "q": "Q7"
    }
  ],
  "assumptions": [
    {
      "fact": "orders go unanswered at dinner time (frequency and cost)",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "no counts of unanswered orders exist",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "no dated trigger exists",
      "evidence": "assumed"
    },
    {
      "fact": "harm level for customers and support",
      "evidence": "assumed"
    },
    {
      "fact": "repos touched per shape, from catalogue descriptions",
      "evidence": "assumed"
    },
    {
      "fact": "effort per repo",
      "evidence": "assumed"
    },
    {
      "fact": "restaurant staff act on a reminder on the tablet",
      "evidence": "assumed"
    },
    {
      "fact": "unanswered-late is not an order status today",
      "evidence": "assumed"
    },
    {
      "fact": "a tablet's online state is not known to the system",
      "evidence": "assumed"
    },
    {
      "fact": "baseline counts will come from the support lead",
      "evidence": "assumed"
    },
    {
      "fact": "tiffin-orders can record placement, reminder and answer times",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C11",
      "fact": "counts of unanswered orders per dinner service, minutes to answer, support calls per night",
      "who": "support lead",
      "by": "prd gate",
      "if_no": "the PRD carries the problem as assumed and the success figures stay provisional"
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
      "q": "Q5"
    },
    "C4": {
      "verdict": "asked",
      "q": "Q7"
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
      "q": "Q4"
    }
  },
  "questions": [
    {
      "id": "Q1",
      "checks": [
        "C11"
      ],
      "question": "How should the outline record the problem's evidence, given the brief gives no numbers?",
      "scenario": "The brief says some restaurants answer late or never and support phones them, but gives no frequency, wait time or call volume. Frequency and cost are assumed, not observed.",
      "example": "Orders that the restaurant does not accept or reject leave the customer without an answer until they phone support. Frequency and cost are not yet measured (assumed, from the support lead's account); today support spots them in the console and phones the restaurant, and cannot keep up at dinner time.",
      "options": [
        {
          "id": "A",
          "text": "Record the problem as assumed, brief's words, no numbers",
          "pros": "Fastest",
          "cons": "Success threshold rests on a guess"
        },
        {
          "id": "B",
          "text": "Park the numbers with the support lead by the prd gate; if not brought, PRD carries the problem as assumed and the success threshold is provisional",
          "pros": "Real numbers can shape the success number",
          "cons": "Adds a dependency before the PRD gate"
        },
        {
          "id": "C",
          "text": "Reframe the job as support workload (fewer calls)",
          "pros": "Easier to count",
          "cons": "Changes the brief's intent; calls can fall while customers still wait"
        }
      ],
      "recommendation": "B \u2014 the success and kill numbers depend on size, and the support lead can bring the count cheaply.",
      "rests_on": "support phones restaurants today [observed: brief]; console lists open orders with phone and can accept or cancel [observed: config/service-catalog-drivestream-lab.yaml]; orders go unanswered at dinner time (frequency and cost) [assumed]; no counts of unanswered orders exist [assumed]",
      "answer": "B \u2014 Park the numbers with the support lead (unanswered orders per dinner service, minutes to answer, calls per night) due by the prd gate; mark frequency and cost assumed until then; job rewrite confirmed.",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "What is the trigger for doing this now, and the harm if nothing ships?",
      "scenario": "The brief names no date, launch or event; it says support cannot keep up at dinner time.",
      "example": "No dated trigger. Support already cannot keep up with unanswered orders at dinner time; if nothing ships, customers at dinner peak keep waiting for an answer until they phone, and support's phone load stays unmanageable.",
      "options": [
        {
          "id": "A",
          "text": "No external trigger: the standing dinner-time load is the reason; harm high for customers, medium for support",
          "pros": "Honest to the brief",
          "cons": "Nothing forces a date"
        },
        {
          "id": "B",
          "text": "Name a trigger now (a date, promotion or complaint level)",
          "pros": "Gives the PRD a date",
          "cons": "Needs a fact only the owner has"
        },
        {
          "id": "C",
          "text": "No trigger and harm low, so this can wait",
          "pros": "Frees capacity",
          "cons": "Contradicts the brief that support is overwhelmed"
        }
      ],
      "recommendation": "A \u2014 records exactly what the brief shows, with no invented date.",
      "rests_on": "support cannot keep up at dinner time [observed: brief]; no dated trigger exists [assumed]; harm level for customers and support [assumed]",
      "answer": "A \u2014 No dated trigger. Support already cannot keep up with unanswered orders at dinner time. If nothing ships, customers at dinner peak keep waiting for an answer until they phone, and support's phone load stays unmanageable.",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C10"
      ],
      "question": "How big may this item get, in repos and waves?",
      "scenario": "Six repos in the catalogue. Candidate shapes priced: restaurant-nudge (2 repos), customer-wait-visibility (2), support-queue (2), auto-resolve (5), no-build.",
      "example": "Budget: 3 repos, 2 waves, set by the product manager in round 1 before a shape was chosen. A shape needing more is phased, with the rest moved to later, or the budget is raised knowingly.",
      "options": [
        {
          "id": "A",
          "text": "2 repos, 1 wave",
          "pros": "Smallest",
          "cons": "Cannot give every order an answer on its own"
        },
        {
          "id": "B",
          "text": "3 repos, 2 waves",
          "pros": "Fits a combination or a phased start of auto-resolve",
          "cons": "Full auto-resolve does not fit"
        },
        {
          "id": "C",
          "text": "5 repos, 2 waves",
          "pros": "Fits auto-resolve in full",
          "cons": "Biggest; touches the shared order status"
        }
      ],
      "recommendation": "B \u2014 big enough for a standalone first phase without the shared status change.",
      "rests_on": "catalogue has six repos [observed: config/service-catalog-drivestream-lab.yaml]; repos touched per shape, from catalogue descriptions [assumed]; effort per repo [assumed]",
      "answer": "B \u2014 3 repos, 2 waves. Round 2 checks repo counts; if only auto-resolve meets the job, raise the budget knowingly.",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C12"
      ],
      "question": "What is in, out and later, and does it fit the budget?",
      "scenario": "The four in-scope lines of the brief together need more than 3 repos, so they do not fit as one phase.",
      "example": "Intent: a customer knows soon after ordering whether their food is coming. Phase 1: SCP-01 restaurants are reminded of an unanswered order; SCP-02 customers see that they are waiting and are told when the answer comes. Later: support queue in the console; automatic yes or no after a time limit. Fit: phased.",
      "options": [
        {
          "id": "A",
          "text": "Phase 1 = restaurant reminder + customer waiting state (orders, restaurants, customer-app); later = support queue, automatic yes or no",
          "pros": "Attacks the cause and the not-knowing; fits",
          "cons": "Support load drops only if reminders work"
        },
        {
          "id": "B",
          "text": "Phase 1 = support queue + customer waiting state (orders, console, customer-app)",
          "pros": "Directly helps support triage",
          "cons": "Relies on staff phoning restaurants, which fails at peak"
        },
        {
          "id": "C",
          "text": "All four in scope; budget raised to 5 repos, 2 waves",
          "pros": "Guarantees an answer",
          "cons": "Biggest and riskiest"
        }
      ],
      "recommendation": "A \u2014 tackles why orders go unanswered and fits the budget.",
      "rests_on": "brief's in and out lists [observed: brief]; repos touched per shape, from catalogue descriptions [assumed]; restaurant staff act on a reminder on the tablet [assumed]",
      "answer": "A \u2014 Phase 1 is SCP-01 and SCP-02 in tiffin-orders, tiffin-restaurants, tiffin-customer-app; later: support queue and automatic yes or no; out: the brief's list. Phase 1 does not guarantee an answer for every order.",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which shape does the job within the budget?",
      "scenario": "One job, one actor (the customer). Shapes: remind-and-inform, inform-only, auto-resolve, no-build.",
      "example": "Chosen shape: remind-and-inform (SCP-01, SCP-02), within 3 repos and 2 waves. It does not guarantee an answer for every order; that guarantee is the later auto-resolve phase.",
      "options": [
        {
          "id": "A",
          "text": "remind-and-inform within the 3-repo budget",
          "pros": "Acts on the cause; ends the not-knowing; no shared status change",
          "cons": "No guarantee of an answer; depends on staff acting"
        },
        {
          "id": "B",
          "text": "inform-only",
          "pros": "Smallest (2 repos)",
          "cons": "Orders still go unanswered"
        },
        {
          "id": "C",
          "text": "auto-resolve with the budget raised to 5 repos",
          "pros": "Guarantees an answer",
          "cons": "Biggest; a wrong automatic no loses an order"
        }
      ],
      "recommendation": "A \u2014 fits the budget and goes after the cause.",
      "rests_on": "one job, one actor [observed: brief]; repos touched per shape, from catalogue descriptions [assumed]; restaurant staff act on a reminder on the tablet [assumed]; no live PRDs exist [observed: docs/prd is empty]",
      "answer": "A \u2014 remind-and-inform (SCP-01 and SCP-02), within 3 repos and 2 waves. It does not guarantee an answer for every order.",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "What does each order state mean and who moves it, and which lifecycle stages are in scope?",
      "scenario": "The brief names accept or reject on the tablet and excludes anything after cooking; it is silent on whether 'unanswered for too long' is a state.",
      "example": "States: placed, accepted, rejected, cancelled by support; unanswered-late is a time marker on a placed order, not a new status. Lifecycle: create in; change out; retire out; dependency-lost (tablet offline) out, deferred with the support queue.",
      "options": [
        {
          "id": "A",
          "text": "Unanswered-late is a time marker; create in; change, retire, dependency-lost out",
          "pros": "Shared status unchanged; fits budget",
          "cons": "Offline tablet gets no reminder; no reversal of an answer"
        },
        {
          "id": "B",
          "text": "Unanswered-late is a new shared status",
          "pros": "Clear state for all services",
          "cons": "Over budget; touches couriers and restaurants"
        },
        {
          "id": "C",
          "text": "As A, with dependency-lost in scope",
          "pros": "Covers a dead tablet",
          "cons": "Needs tablet online state; may exceed budget"
        }
      ],
      "recommendation": "A \u2014 keeps the shared status untouched and within budget.",
      "rests_on": "brief: accept or reject on the tablet, nothing after cooking [observed: brief]; console can accept or cancel for someone [observed: config/service-catalog-drivestream-lab.yaml]; unanswered-late is not an order status today [assumed]; a tablet's online state is not known to the system [assumed]",
      "answer": "A \u2014 unanswered-late stays a time marker on a placed order; create is in; change, retire and dependency-lost are out. An order whose tablet is offline gets no reminder in phase 1; an answer cannot be reversed.",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C6",
        "C7",
        "C4"
      ],
      "question": "What number says phase 1 worked, what says it failed, and what must not get worse?",
      "scenario": "The brief gives no numbers. Counting needs tiffin-orders to record placement, reminder and answer times, a new stored record there.",
      "example": "Success: at least 90% of dinner-peak orders receive a yes or no within 5 minutes of placement, over 4 weeks, counted from order records in tiffin-orders (provisional until the support lead's baseline). Kill: more than 5% of dinner-peak orders still unanswered 10 minutes after the reminder at 4 weeks, which pulls in automatic yes or no. Guardrail: rejection rate no more than 2 points above baseline; support calls about unanswered orders not up.",
      "options": [
        {
          "id": "A",
          "text": "90% within 5 min at dinner peak over 4 weeks; kill at more than 5% unanswered 10 min after reminder; guardrails on rejection rate and support calls",
          "pros": "Testable; kill doubles as phase-2 trigger",
          "cons": "Provisional until baseline"
        },
        {
          "id": "B",
          "text": "Stricter: 95% within 3 minutes; kill at 2%",
          "pros": "Strong promise",
          "cons": "May kill a helpful shape without a baseline"
        },
        {
          "id": "C",
          "text": "Owner sets figures at the prd gate with the baseline",
          "pros": "Figures rest on data",
          "cons": "No threshold now"
        }
      ],
      "recommendation": "A \u2014 gives the PRD a number that can fail; figures provisional.",
      "rests_on": "brief gives no numbers [observed: brief]; baseline counts will come from the support lead [assumed]; restaurant staff act on a reminder on the tablet [assumed]; tiffin-orders can record placement, reminder and answer times [assumed]",
      "answer": "A \u2014 figures as in the example, all provisional until the support lead's baseline arrives at the prd gate; state the support-calls guardrail with a measured baseline and tolerance; flag order-timing data as a seam for the Legal Adviser.",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
