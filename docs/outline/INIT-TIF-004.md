---
id: INIT-TIF-004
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

# Outline: INIT-TIF-004 — Every order gets a clear yes or no quickly

## job
A customer who has placed an order learns, within a stated short time, whether the restaurant will make it, even when the restaurant is slow or never answers, and even at dinner time (Q1 confirmed this wording). The brief's own words, a tablet accept or reject and support phoning restaurants, are one way to do the job, not the job. Other shapes for the same job: support does it from the console; restaurant nudges; a customer-only message; no-build (Q4). The chosen shape is auto-decide on silence.

**Problem evidence (assumed, Q1).** How often: at dinner time, count unknown. Cost: customers wait without knowing and call; support phones restaurants by hand. Source: the support lead's brief, no count. Today: support spots unanswered orders in the console and phones the restaurant.

## actors
Customer (waits and is told), restaurant staff (answer on the tablet, see an expired order), support (sees decisions, takes calls; console accept and cancel stay as they are). The brief leaves out restaurant staff as people the shape affects (Q5).

## outcome
The customer knows soon after ordering whether their food is coming, at dinner time too. A silent restaurant no longer leaves an order without an answer.

## why-now
At the dinner peak support can no longer phone restaurants by hand fast enough, so customers wait and then call. No dated event forces this (Q2). If nothing ships, customers at dinner keep waiting without knowing, and support keeps falling behind. Harm: high for customers at peak, medium for support.

## budget
3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave (Q3).

## scope
Intent: every new order gets a clear yes or no quickly, even when the restaurant is silent, and the customer is told. In: SCP-01, SCP-02. Out: payments and refunds, courier, menus and prices, ratings, anything after cooking starts. Later: SCP-03 console step-in, tablet changes. Fit: phased (Q3).

## non-goals
Payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking. Console accept and cancel for support, and restaurant tablet changes, are later (SCP-03).

## adjacent
None. docs/prd/ holds no live PRD, so no line is touched.

## states
awaiting-answer, accepted, rejected, declined-no-answer (final; the customer has been told no) and cancelled; each with its meaning and mover in the manifest (Q6). Lifecycle: create in, change out (a late accept does not reverse a decline), retire n/a, dependency-lost in (a tablet that never shows the order counts as silence).

## kill-assumption
Fails if more than 10% of auto-declined orders see a restaurant try to accept after the deadline, in the first 2 weeks. Wrong behaviour: the shape turns away orders the restaurant would have made. The main claim of the brief is assumed, not observed (Q1). Whether tiffin-orders can see and log a late accept is unchecked; the Tech Lead confirms by the prd gate (parked).

## success-measure
Support's phone chases to restaurants about unanswered orders in the dinner window fall at least 70% against the 2 weeks before release, counted over 4 weeks after release; the count lands in support's tally (a new, manual count). Guardrail: orders ending declined-no-answer stay at or below 10% of dinner-window orders in any week. Starting deadline 5 minutes. All numbers are provisional until the baseline count exists (Q7). Customers' own experience is not counted; chases stand in for it.

## assumptions
See the manifest: the problem's frequency and cost; support cannot keep up; tiffin-orders can decide for a silent restaurant without a tablet change; the order status can carry a no-answer reason; silent restaurants are mostly absent; support needs the reason; an offline tablet shows the order; support can tally chases; late accepts can be logged.

## challenge
| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q1 | job rewritten and confirmed |
| C2 | asked Q2 | no dated trigger; dinner peak |
| C3 | asked Q4 | four shapes plus no-build |
| C4 | asked Q5 | restaurant staff and support; exposures and data accepted |
| C5 | asked Q5 | no live PRD; none touched |
| C6 | asked Q7 | kill threshold; late-accept check parked to Tech Lead |
| C7 | asked Q7 | success, guardrail and a new tally |
| C8 | asked Q6 | five states |
| C9 | asked Q6 | lifecycle stages |
| C10 | asked Q3 | 3 repos, 1 wave |
| C11 | asked Q1 | assumed evidence |
| C12 | asked Q3 | phased |

## questions
Q1 problem evidence: A, recorded as assumed. Q2 why now: A, the dinner peak. Q3 budget and scope: A, 3 repos, 1 wave, phased. Q4 shape: A, auto-decide on silence. Q5 exposures and data: A, all accepted with neutral wording. Q6 states and lifecycle: A, late accept does not reverse a decline. Q7 thresholds: A, 5-minute deadline. Each was answered by the Product Lead acting for the owner (`answered_by: acting`), with the full text in the manifest; readiness puts them to the owner.

## manifest
```json
{
  "id": "INIT-TIF-004",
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
      "name": "auto-decide-on-silence",
      "jobs": [
        "customer-knows-yes-or-no"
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
        "SCP-02"
      ]
    },
    {
      "name": "support-does-it",
      "jobs": [
        "customer-knows-yes-or-no"
      ],
      "repos": [
        "tiffin-console",
        "tiffin-orders",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "restaurant-nudges",
      "jobs": [
        "customer-knows-yes-or-no"
      ],
      "repos": [
        "tiffin-restaurants",
        "tiffin-orders"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "customer-message-only",
      "jobs": [
        "customer-knows-yes-or-no"
      ],
      "repos": [
        "tiffin-customer-app",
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
      "what": "the customer sees that the restaurant could not confirm the order in time",
      "who": "the restaurant, which did not enter it",
      "q": "Q5"
    },
    {
      "what": "restaurant staff see an order expired without a response",
      "who": "restaurant staff, who did not decline it",
      "q": "Q5"
    }
  ],
  "data_flows": [
    {
      "data": "decline reason no-answer and its time on the order",
      "to": "server-store",
      "who_can_see": "support and the restaurant",
      "q": "Q5"
    },
    {
      "data": "the decision message to the customer",
      "to": "message",
      "who_can_see": "the customer",
      "q": "Q5"
    },
    {
      "data": "late accept attempts after the deadline",
      "to": "log",
      "who_can_see": "the product team",
      "q": "Q7"
    }
  ],
  "problem": {
    "frequency": "at dinner time; count unknown",
    "cost": "customers wait without knowing and call support; support phones restaurants by hand",
    "source": "support lead's brief, no count",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "the standing dinner-time peak outgrows support's manual phoning; no dated event",
    "settled_by": "Q2"
  },
  "budget": {
    "repos": 3,
    "waves": 1,
    "q": "Q3"
  },
  "scope": {
    "intent": "Every new order gets a clear yes or no quickly, even when the restaurant is silent, and the customer is told.",
    "fit": "phased",
    "q": "Q3",
    "in": [
      {
        "id": "SCP-01",
        "what": "every new order gets a yes or no within a stated time, including an automatic declined-no-answer decision when the restaurant is silent",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-02",
        "what": "the customer is told while waiting and when the answer arrives",
        "settled_by": "Q3"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "the brief excludes them",
        "settled_by": "brief"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "the brief excludes it",
        "settled_by": "brief"
      },
      {
        "what": "menus and prices",
        "why": "the brief excludes them",
        "settled_by": "brief"
      },
      {
        "what": "ratings",
        "why": "the brief excludes them",
        "settled_by": "brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "the brief excludes it",
        "settled_by": "brief"
      }
    ],
    "later": [
      {
        "what": "SCP-03 support accepts or cancels from the console as part of this flow",
        "why": "needs console work beyond the 3-repo budget; phase 2",
        "settled_by": "Q3"
      },
      {
        "what": "restaurant tablet changes such as a warning before decline",
        "why": "needs tiffin-restaurants, beyond the budget; phase 2",
        "settled_by": "Q3"
      }
    ]
  },
  "states": [
    {
      "name": "awaiting-answer",
      "meaning": "placed, the restaurant has not accepted or rejected",
      "mover": "restaurant staff, support, or the deadline",
      "settled_by": "Q6",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant will make it",
      "mover": "restaurant staff or support",
      "settled_by": "Q6",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "rejected",
      "meaning": "the restaurant said no",
      "mover": "restaurant staff",
      "settled_by": "Q6",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "declined-no-answer",
      "meaning": "nobody answered by the deadline and the customer has been told no; final",
      "mover": "the system at the deadline",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "cancelled",
      "meaning": "support cancelled the order",
      "mover": "support",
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
        "scope": "out",
        "why": "a late accept does not reverse a decline; the customer was already told no",
        "q": "Q6"
      },
      "retire": {
        "scope": "n/a",
        "why": "answered orders leave this item's scope when cooking starts, which the brief excludes"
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
      "value": "support's phone chases to restaurants about unanswered orders in the dinner window fall at least 70% against the 2 weeks before release, counted over 4 weeks after release; the count lands in support's tally",
      "q": "Q7"
    },
    {
      "for": "kill",
      "value": "more than 10% of auto-declined orders see a restaurant try to accept after the deadline, in the first 2 weeks",
      "behaviour": "the shape turns away orders the restaurant would have made",
      "q": "Q7"
    },
    {
      "for": "guardrail",
      "value": "orders ending declined-no-answer stay at or below 10% of dinner-window orders in any week",
      "q": "Q7"
    }
  ],
  "assumptions": [
    {
      "fact": "Customers wait then call support",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "nobody has counted unanswered orders",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "Support cannot keep up at dinner",
      "evidence": "assumed"
    },
    {
      "fact": "tiffin-orders can decide for a silent restaurant without a tablet change",
      "evidence": "none"
    },
    {
      "fact": "tiffin-common status can carry a no-answer reason",
      "evidence": "none"
    },
    {
      "fact": "Orders can be decided for a silent restaurant without changing the tablet",
      "evidence": "none"
    },
    {
      "fact": "the status can carry a no-answer reason",
      "evidence": "none"
    },
    {
      "fact": "silent restaurants are mostly absent, not slow",
      "evidence": "assumed"
    },
    {
      "fact": "support needs the reason",
      "evidence": "assumed"
    },
    {
      "fact": "real OrderStatus values",
      "evidence": "none"
    },
    {
      "fact": "offline tablet shows the order",
      "evidence": "assumed"
    },
    {
      "fact": "Support can tally chase calls",
      "evidence": "assumed"
    },
    {
      "fact": "tiffin-orders can see and log a late accept attempt",
      "evidence": "none"
    },
    {
      "fact": "silent restaurants are mostly absent",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C6",
      "fact": "tiffin-orders can see and log a late accept attempt, which the kill threshold counts",
      "who": "Tech Lead",
      "by": "prd gate",
      "if_no": "the kill cannot be measured and the Product Manager chooses another kill signal"
    }
  ],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q1"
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
      "verdict": "asked",
      "q": "Q5"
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
        "C11",
        "C1"
      ],
      "question": "How do we record the problem's evidence, and is my rewrite of the job right?",
      "scenario": "The brief gives no count of unanswered or late orders; support phones restaurants by hand today.",
      "example": "Problem: customers who place an order wait without knowing whether the restaurant will make it; evidence assumed from the support lead's account; count to be confirmed before the PRD gate.",
      "options": [
        {
          "id": "A",
          "text": "Record as assumed, carry the count to the PRD gate, confirm the job rewrite",
          "pros": "Moves on; unknown stays visible",
          "cons": "Budget and success rest on an unmeasured problem until counted"
        },
        {
          "id": "B",
          "text": "Pause for a count from tiffin-orders",
          "pros": "Numbers are real",
          "cons": "Delays the initiative"
        },
        {
          "id": "C",
          "text": "Record as observed",
          "pros": "Fastest",
          "cons": "An anecdote recorded as measured"
        },
        {
          "id": "D",
          "text": "Change the job wording",
          "pros": "Exact wording",
          "cons": "Another round trip"
        }
      ],
      "recommendation": "A \u2014 plausible and specific but no number; assumed keeps it visible and checked before signing",
      "rests_on": "Customers wait then call support [assumed: brief, no count]; nobody has counted unanswered orders [assumed]",
      "answer": "A \u2014 Product Lead (acting): record the problem as assumed, confirm the job rewrite, carry a count of unanswered and late orders to confirm before the PRD gate.",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "Why now, and what happens if we do nothing?",
      "scenario": "The brief names no date or event; it hints at the dinner-time peak.",
      "example": "Why now: at the dinner peak support can no longer phone restaurants fast enough; no dated event; harm high for customers at peak, medium for support.",
      "options": [
        {
          "id": "A",
          "text": "Trigger: the standing dinner-time peak outgrowing manual phoning",
          "pros": "Matches the brief; names who is hurt",
          "cons": "No date"
        },
        {
          "id": "B",
          "text": "No trigger",
          "pros": "Honest if no event exists",
          "cons": "Easy to deprioritise"
        },
        {
          "id": "C",
          "text": "Name a dated trigger",
          "pros": "A real deadline",
          "cons": "Needs a fact nobody has given"
        }
      ],
      "recommendation": "A \u2014 the only occasion the brief names",
      "rests_on": "Support cannot keep up at dinner [assumed: brief, no count]",
      "answer": "A \u2014 Product Lead (acting): the trigger is the standing dinner-time peak outgrowing support's manual phoning, no date; harm high for customers at peak, medium for support.",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C10",
        "C12"
      ],
      "question": "How big may this item get, and what is in, out and later?",
      "scenario": "Four shapes priced by repos; the brief's scope has four parts and a clear out-of-scope list.",
      "example": "Budget 3 repos, 1 wave; in SCP-01 and SCP-02; later SCP-03 and tablet changes; fit phased.",
      "options": [
        {
          "id": "A",
          "text": "3 repos, 1 wave, phased: SCP-01 and SCP-02 in; console step-in and tablet later",
          "pros": "Smallest budget that answers a silent order",
          "cons": "Support cannot step in during phase 1"
        },
        {
          "id": "B",
          "text": "5 repos, 2 waves, budget raised",
          "pros": "Covers the whole brief",
          "cons": "Largest budget"
        },
        {
          "id": "C",
          "text": "2 repos, 1 wave: customer messages only",
          "pros": "Cheapest",
          "cons": "No yes or no for a silent order"
        }
      ],
      "recommendation": "A \u2014 smallest budget that does the job for the case nobody answers",
      "rests_on": "Support cannot keep up at dinner [assumed: brief]; tiffin-orders can decide for a silent restaurant without a tablet change [none: unchecked]; tiffin-common status can carry a no-answer reason [none: unchecked]",
      "answer": "A \u2014 Product Lead (acting): 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave, phased. In SCP-01, SCP-02; out payments and refunds, courier, menus and prices, ratings, after cooking starts; later SCP-03 and tablet changes.",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C3",
        "C1"
      ],
      "question": "Which shape does the job within 3 repos and 1 wave?",
      "scenario": "Four shapes plus no-build for the same job; the brief's own solution is faster phoning.",
      "example": "Shape chosen: auto-decide on silence with customer messages.",
      "options": [
        {
          "id": "A",
          "text": "Auto-decide on silence, tell the customer",
          "pros": "Answers a silent order with nobody acting",
          "cons": "May turn away an order the restaurant would have made"
        },
        {
          "id": "B",
          "text": "Support does it from the console",
          "pros": "A person decides",
          "cons": "Fails when support cannot keep up; SCP-03 is later"
        },
        {
          "id": "C",
          "text": "Restaurant nudges plus messages",
          "pros": "No auto-decline",
          "cons": "Does nothing when nobody is there"
        },
        {
          "id": "D",
          "text": "No-build",
          "pros": "No cost",
          "cons": "Problem stays"
        }
      ],
      "recommendation": "A \u2014 the only shape in budget that answers a silent order without anyone acting",
      "rests_on": "Orders can be decided for a silent restaurant without changing the tablet [none: unchecked]; the status can carry a no-answer reason [none: unchecked]; silent restaurants are mostly absent, not slow [assumed: no count]",
      "answer": "A \u2014 Product Lead (acting): auto-decide on silence; each order gets an answer deadline, a silent order is declined as no answer and the customer is told.",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C4",
        "C5"
      ],
      "question": "Do you accept what the shape shows to people who did not enter it and the data it keeps?",
      "scenario": "Restaurant staff and support are left out of the brief; customer and staff see decisions they did not make.",
      "example": "Exposures accepted with neutral wording; reason and time stored on the order.",
      "options": [
        {
          "id": "A",
          "text": "Accept all four items with neutral wording",
          "pros": "One decision; protects busy restaurants",
          "cons": "Staff still see a decline they did not make"
        },
        {
          "id": "B",
          "text": "Warn the restaurant before declining",
          "pros": "Fewer wrong declines",
          "cons": "Tablet change, probably over budget"
        },
        {
          "id": "C",
          "text": "Tell the customer only declined, no reason",
          "pros": "Nobody named unfairly",
          "cons": "Support cannot tell silence from rejection"
        },
        {
          "id": "D",
          "text": "Reject and return to the shape",
          "pros": "Safest",
          "cons": "Reopens Q4"
        }
      ],
      "recommendation": "A \u2014 inside budget; neutral wording protects restaurants",
      "rests_on": "No live PRD constrains this [observed: docs/prd/ is empty]; support needs the reason [assumed: brief]",
      "answer": "A \u2014 Product Lead (acting): accept E1, E2, D1 and D2; the customer message says the restaurant could not confirm in time, the restaurant label says the order expired without a response.",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "What does each order state mean, who moves it, and which lifecycle stages are in scope?",
      "scenario": "The brief names accept, reject and support cancel only; the shape adds an outcome and a late-accept question.",
      "example": "Five states; declined-no-answer is final; create and dependency-lost in, change out, retire n/a.",
      "options": [
        {
          "id": "A",
          "text": "A late accept does not reverse the decline",
          "pros": "Customer's no is never taken back",
          "cons": "A restaurant about to accept loses the order"
        },
        {
          "id": "B",
          "text": "A late accept reverses within a grace window",
          "pros": "Fewer lost orders",
          "cons": "Customer hears no then yes; may exceed budget"
        },
        {
          "id": "C",
          "text": "Support alone may reopen",
          "pros": "A person decides",
          "cons": "Console work, later phase"
        }
      ],
      "recommendation": "A \u2014 a no that can be taken back is not clear",
      "rests_on": "Brief's account of accept, reject and cancel [observed: brief]; real OrderStatus values [none: unread]; offline tablet shows the order [assumed]",
      "answer": "A \u2014 Product Lead (acting): late accept does not reverse the decline; states and lifecycle as proposed.",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C6",
        "C7",
        "C4"
      ],
      "question": "What do we count for success, failure and harm, and what deadline do we start with?",
      "scenario": "Decision at a deadline is true by itself, so success is the drop in support chases; no baseline exists.",
      "example": "Deadline 5 minutes; success 70% fewer chases; kill 10% late-accept attempts; guardrail 10% declined-no-answer.",
      "options": [
        {
          "id": "A",
          "text": "5-minute deadline with the numbers above",
          "pros": "Can fail; kill measures the shape's own harm",
          "cons": "Needs a baseline and a late-accept log"
        },
        {
          "id": "B",
          "text": "10-minute deadline",
          "pros": "Fewer wrong declines",
          "cons": "Customer waits twice as long"
        },
        {
          "id": "C",
          "text": "Your own numbers",
          "pros": "Exactly yours",
          "cons": "Round trip"
        }
      ],
      "recommendation": "A \u2014 shortest fair wait, success that can fail",
      "rests_on": "Support can tally chase calls [assumed]; tiffin-orders can see and log a late accept attempt [none: unchecked]; silent restaurants are mostly absent [assumed]",
      "answer": "A \u2014 Product Lead (acting): deadline 5 minutes; success chases fall at least 70% over 4 weeks against the 2 weeks before release; kill more than 10% of auto-declined orders see a late accept attempt in the first 2 weeks; guardrail declined-no-answer at or below 10% of dinner-window orders in any week.",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
