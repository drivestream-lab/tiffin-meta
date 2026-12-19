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
on-behalf-of: unknown
contributors: []
model: claude-sonnet-5-5
---

# INIT-TIF-016 — Every order gets a clear yes or no quickly

## job
A customer who has placed an order knows soon whether the food is coming, at dinner time too, without calling support. The brief's own solution (decline automatically after 10 minutes) is one way to do this job; reminders, a console overdue queue and no-build were priced against it (Q3).

## problem
Some restaurants answer late or never; customers find out only when they call support. Today support spots unanswered orders in the console and phones the restaurant, and at dinner time cannot keep up. How often this happens and what each case costs are unknown (assumed, reported by the support lead); support's two-week tally before release gives the baseline (Q1).

## why-now
No dated trigger (Q1). The reason is the standing dinner-time overload. If nothing ships: harm high to customers who wait without an answer, medium to support, who still phone restaurants.

## actors
- Customer: waits, sees the result and its reason (Q4).
- Restaurant staff: answer on the tablet; a late accept is refused (Q4).
- Support: steps in through the console as today, only while an order is waiting (Q5).
- Courier: not affected; a declined order never reaches one.

## outcome
The customer sees waiting, then an answer with its reason; the answer never changes. Unanswered orders are declined after 10 minutes and cost the customer nothing.

## budget
3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (Q2). About 5 to 5.5 M against a stated guess of 6 M per wave (MAN-2787).

## scope
Intent: every new order gets a yes or no within about 10 minutes, and the customer sees it. In: SCP-01 to SCP-05. Out: payments, courier, menus and prices, ratings, anything after cooking, a new status in every repo. Later: console overdue queue, reminders, per-restaurant limit, push/SMS/email. Fit: fits (Q2).

## states
waiting (stored placed), accepted, declined (stored cancelled plus a reason); a declined order is final. Lifecycle: create in, change in, retire n/a, dependency lost in (Q5).

## non-goals
Payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts, a new order status in every repo, and support overriding a declined order.

## kill-assumption
Fails if, 4 weeks after switch-on, contacts about unanswered orders per 100 orders fall by less than a quarter, or the tally baseline was never kept. The main claim (support contacts are driven by unanswered orders) is assumed, not observed (Q6).

## success-measure
Support contacts about unanswered orders per 100 orders fall by at least half against the two-week tally, over 4 weeks after switch-on, counted in support's tally (no new data flow). Guardrail: delivered orders per 100 placed falls by no more than 3 points (Q6).

## assumptions
See the manifest: unmeasured frequency, wave size, the order page as "told", the tally, delivered-per-100 data, the proposed numbers, and the unchecked tablet client.

## adjacent
None. No live PRD exists in docs/prd/.

## challenge
| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | job written without the brief's solution words |
| C2 | asked Q1 | no dated trigger |
| C3 | asked Q3 | four shapes priced |
| C4 | asked Q4 | three exposures, one stored reason |
| C5 | asked Q4 | no live PRD touched |
| C6 | asked Q6 | kill threshold and wrong behaviour |
| C7 | asked Q6 | success and guardrail |
| C8 | asked Q5 | states and who moves them |
| C9 | asked Q5 | lifecycle stages |
| C10 | asked Q2 | 3 repos, 1 wave |
| C11 | asked Q1 | assumed evidence |
| C12 | asked Q2 | fits |

## questions
- **Q1** (C11, C2): How do we record the problem's evidence and the reason for now? Recommendation: A — follows the brief's own plan; the tally gives the number anyway. Answer (acting): A — record the problem as assumed, support's two-week tally as baseline, no dated trigger (MAN-2786)
- **Q2** (C10, C12): How many repos and waves, and what is in, out and later? Recommendation: A — smallest budget that does the whole job. Answer (acting): A — 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (MAN-2788)
- **Q3** (C1, C3): Which shape does the job inside the budget? Recommendation: A — only shape that meets the job for every order. Answer (acting): A — auto-decline after 10 minutes (MAN-2789)
- **Q4** (C4, C5): Do we accept what the customer, tablet and support see, and the stored reason? Recommendation: A — fits the budget; the brief names no channel. Answer (acting): A — accept all three exposures and the stored reason; the order page counts as told (MAN-2790)
- **Q5** (C8, C9): What are the order's states, and may support accept an auto-declined order? Recommendation: A — keeps the brief's one hard rule. Answer (acting): A — support accepts or cancels while waiting; a declined order stays declined (MAN-2791)
- **Q6** (C6, C7): What number says it worked, what says it failed, and what must not get worse? Recommendation: A — brief's number plus the required kill and guardrail. Answer (acting): A — halving over 4 weeks; kill under a quarter or no tally; guardrail 3 points; a guardrail breach is also a kill signal (MAN-2792)

## manifest

```json
{
  "id": "INIT-TIF-016",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "customer-gets-answer",
      "actor": "customer"
    }
  ],
  "shapes": [
    {
      "name": "auto-decline-after-10-min",
      "jobs": [
        "customer-gets-answer"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-restaurants",
        "tiffin-customer-app"
      ],
      "verdict": "chosen",
      "q": "Q3",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04",
        "SCP-05"
      ]
    },
    {
      "name": "reminders-only",
      "jobs": [
        "customer-gets-answer"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-restaurants"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "console-overdue-queue",
      "jobs": [
        "customer-gets-answer"
      ],
      "repos": [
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
      "what": "declined result with its reason on the order page",
      "who": "customer",
      "q": "Q4"
    },
    {
      "what": "refused late accept on the tablet",
      "who": "restaurant staff",
      "q": "Q4"
    },
    {
      "what": "auto-decline reason on the order",
      "who": "support",
      "q": "Q4"
    }
  ],
  "data_flows": [
    {
      "data": "decline reason stored with the order",
      "to": "server-store",
      "who_can_see": "customer, restaurant staff, support",
      "q": "Q4"
    }
  ],
  "problem": {
    "frequency": "unknown; the support tally gives the baseline",
    "cost": "customers wait without an answer; support phones restaurants and cannot keep up at dinner time",
    "source": "support lead's brief; no count",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "",
    "settled_by": "Q1"
  },
  "budget": {
    "repos": 3,
    "waves": 1,
    "q": "Q2"
  },
  "scope": {
    "intent": "Every new order gets a yes or no within about 10 minutes, and the customer sees it.",
    "fit": "fits",
    "q": "Q2",
    "in": [
      {
        "id": "SCP-01",
        "what": "decline an unanswered new order after 10 minutes",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-02",
        "what": "refuse a late accept; the order stays declined",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-03",
        "what": "customer sees waiting, then the result with its reason",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-04",
        "what": "a quick way to stop the auto-decline",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-05",
        "what": "applies only to orders placed after switch-on; support steps in through the console as today",
        "settled_by": "Q2"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "nothing is charged before accept",
        "settled_by": "Q2"
      },
      {
        "what": "courier choice or assignment",
        "why": "not part of the answer",
        "settled_by": "Q2"
      },
      {
        "what": "menus, prices and ratings",
        "why": "not part of the answer",
        "settled_by": "Q2"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "the answer is already given",
        "settled_by": "Q2"
      },
      {
        "what": "a new order status in every repo",
        "why": "an L task beyond the budget; a reason on cancelled does the job",
        "settled_by": "Q2"
      }
    ],
    "later": [
      {
        "what": "console overdue queue",
        "why": "brief lists it as later",
        "settled_by": "Q2"
      },
      {
        "what": "reminders to restaurants",
        "why": "brief lists it as later",
        "settled_by": "Q2"
      },
      {
        "what": "limit per restaurant",
        "why": "brief lists it as later",
        "settled_by": "Q2"
      },
      {
        "what": "push, SMS or email to the customer",
        "why": "outside the budget; revisit if the success number is missed",
        "settled_by": "Q2"
      }
    ]
  },
  "states": [
    {
      "name": "waiting",
      "meaning": "stored as placed; the restaurant has not answered; customer sees waiting",
      "mover": "restaurant accepts or rejects; the 10-minute auto-decline; support accepts or cancels",
      "settled_by": "Q5",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04",
        "SCP-05"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant will make the order",
      "mover": "restaurant or support, only while waiting",
      "settled_by": "Q5",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04",
        "SCP-05"
      ]
    },
    {
      "name": "declined",
      "meaning": "stored as cancelled plus a reason; the answer is final",
      "mover": "restaurant reject, the auto-decline, or support cancel",
      "settled_by": "Q5",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04",
        "SCP-05"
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
          "SCP-05"
        ]
      },
      "retire": {
        "scope": "n/a",
        "why": "orders end as delivered or cancelled outside this initiative"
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
      "value": "support contacts about unanswered orders per 100 orders fall by at least half against the two-week tally, over 4 weeks after switch-on",
      "q": "Q6"
    },
    {
      "for": "kill",
      "value": "fall under a quarter after 4 weeks, or the tally baseline was never kept; a guardrail breach also counts",
      "behaviour": "customers still wait on orders neither answered nor declined, or orders restaurants would have accepted soon after are declined",
      "q": "Q6"
    },
    {
      "for": "guardrail",
      "value": "delivered orders per 100 placed falls by no more than 3 points against the same weeks before switch-on",
      "q": "Q6"
    }
  ],
  "assumptions": [
    {
      "fact": "how often orders go unanswered today and what each costs (reported, not counted)",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "orders data could give a past count",
      "evidence": "assumed"
    },
    {
      "fact": "a wave holds about 6 M",
      "evidence": "assumed"
    },
    {
      "fact": "tablet client not seen, its size unchecked",
      "evidence": "none"
    },
    {
      "fact": "the order page counts as told",
      "evidence": "assumed"
    },
    {
      "fact": "customers revisit the order page while waiting",
      "evidence": "assumed"
    },
    {
      "fact": "the tally runs two weeks before release",
      "evidence": "assumed"
    },
    {
      "fact": "orders data can give delivered per 100 placed",
      "evidence": "assumed"
    },
    {
      "fact": "4 weeks, a quarter and 3 points are proposals",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C10",
      "fact": "size of the tablet client change for a refused late accept",
      "who": "Tech Lead",
      "by": "prd gate",
      "if_no": "cut extra customer-app wording first, not the off switch or the late-accept mapping"
    },
    {
      "check": "C6",
      "fact": "switching off by an environment setting needs a restart of tiffin-orders and is quick enough",
      "who": "Release & Ops Lead",
      "by": "prd gate",
      "if_no": "the off switch becomes a runtime setting, or the PRD says so before signing"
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
      "verdict": "asked",
      "q": "Q4"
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
      "question": "How do we record the problem's evidence and the reason for now?",
      "scenario": "Brief: frequency unknown, tally gives the baseline; no trigger date.",
      "example": "Some restaurants answer late or never; customers find out only by calling support, and at dinner time support cannot keep up. Frequency and cost per case are not yet measured (assumed, reported by the support lead); support's two-week tally gives the baseline. No dated trigger.",
      "options": [
        {
          "id": "A",
          "text": "Record as assumed; tally is the baseline; no dated trigger",
          "pros": "No delay; follows the brief",
          "cons": "Size of problem is a guess until the tally"
        },
        {
          "id": "B",
          "text": "As A, but pull a past count from orders data before the PRD gate",
          "pros": "A real baseline sooner",
          "cons": "Delays the PRD; data may not be kept"
        },
        {
          "id": "C",
          "text": "Owner names a trigger",
          "pros": "Dated reason",
          "cons": "Needs facts only the owner has"
        }
      ],
      "recommendation": "A \u2014 follows the brief's own plan; the tally gives the number anyway",
      "rests_on": "Support phones restaurants today [observed: brief]; frequency unknown [observed: brief]; orders data could give a past count [assumed]",
      "answer": "A \u2014 record the problem as assumed, support's two-week tally as baseline, no dated trigger (MAN-2786)",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C10",
        "C12"
      ],
      "question": "How many repos and waves, and what is in, out and later?",
      "scenario": "Brief: appetite small, one wave. Tech Lead sized auto-decline at about 5 to 5.5 M across three repos (MAN-2787).",
      "example": "Budget: 3 repos, 1 wave. In: SCP-01 to SCP-05. Out: payments, courier, menus, ratings, after cooking. Later: console overdue queue, reminders, per-restaurant limit, push/SMS/email.",
      "options": [
        {
          "id": "A",
          "text": "3 repos, 1 wave, console untouched",
          "pros": "Fits the brief's appetite and lists",
          "cons": "About 5 to 5.5 M of a 6 M guess: thin room"
        },
        {
          "id": "B",
          "text": "A plus a console tweak (4 repos)",
          "pros": "Support sees the auto-decline reason",
          "cons": "Unrequested; eats the last room"
        },
        {
          "id": "C",
          "text": "2 repos, tablet mapping later",
          "pros": "Most room",
          "cons": "Tablet shows an unexplained failure"
        }
      ],
      "recommendation": "A \u2014 smallest budget that does the whole job",
      "rests_on": "Auto-decline is about 5 to 5.5 M [observed: MAN-2787]; a wave holds about 6 M [assumed]; tablet client not seen, its size unchecked [none]",
      "answer": "A \u2014 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (MAN-2788)",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which shape does the job inside the budget?",
      "scenario": "Brief names auto-decline; reminders, a console queue and no-build were priced (MAN-2787).",
      "example": "Shape chosen: auto-decline after 10 minutes, the only priced shape that gives every order an answer without a person phoning the restaurant.",
      "options": [
        {
          "id": "A",
          "text": "Auto-decline after 10 minutes",
          "pros": "Guarantees an answer; fits 1 wave",
          "cons": "Race at minute 10; customer only told on the order page"
        },
        {
          "id": "B",
          "text": "Reminders only",
          "pros": "Cheaper",
          "cons": "No guaranteed answer"
        },
        {
          "id": "C",
          "text": "Console overdue queue",
          "pros": "Cheapest",
          "cons": "Support still phones each restaurant"
        },
        {
          "id": "D",
          "text": "No-build",
          "pros": "No cost",
          "cons": "Problem stays"
        }
      ],
      "recommendation": "A \u2014 only shape that meets the job for every order",
      "rests_on": "Auto-decline fits 1 wave [observed: MAN-2787]; reminders never guarantee an answer [observed: MAN-2787]; the order page counts as told [assumed]",
      "answer": "A \u2014 auto-decline after 10 minutes (MAN-2789)",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C4",
        "C5"
      ],
      "question": "Do we accept what the customer, tablet and support see, and the stored reason?",
      "scenario": "Auto-decline shows people results they did not enter; customer is only told on the order page (no push, SMS, email).",
      "example": "Exposures accepted: customer sees waiting then the result with its reason (no mention of money); tablet shows a refused late accept; support sees the reason. The reason is stored with the order. Told means the order page. No live PRD is touched.",
      "options": [
        {
          "id": "A",
          "text": "Accept all; order page counts as told; push/SMS/email later",
          "pros": "Fits budget and the brief",
          "cons": "A customer who never reopens the page is not told"
        },
        {
          "id": "B",
          "text": "Accept all; release waits for a push/SMS initiative",
          "pros": "Customer truly told",
          "cons": "Release waits on work beyond the budget"
        },
        {
          "id": "C",
          "text": "Tablet silently ignores a late accept",
          "pros": "Less to build",
          "cons": "Staff cook a declined order"
        }
      ],
      "recommendation": "A \u2014 fits the budget; the brief names no channel",
      "rests_on": "Customer app shows status on the order page only [observed: MAN-2787]; no push, SMS or email exists [observed: MAN-2787]; customers revisit the order page while waiting [assumed]; no live PRD in docs/prd [observed: desk]",
      "answer": "A \u2014 accept all three exposures and the stored reason; the order page counts as told (MAN-2790)",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "What are the order's states, and may support accept an auto-declined order?",
      "scenario": "Brief: support steps in on any order, but the customer's answer never changes.",
      "example": "States: waiting (placed), accepted, declined (cancelled plus a reason). A declined order stays declined; support may accept or cancel while waiting. Lifecycle: create in, change in, retire n/a, dependency lost in.",
      "options": [
        {
          "id": "A",
          "text": "Support acts while waiting; declined is final",
          "pros": "Keeps the answer unchanged; no console change",
          "cons": "Support cannot rescue an auto-declined order"
        },
        {
          "id": "B",
          "text": "Support may accept an auto-declined order",
          "pros": "Rescue at dinner time",
          "cons": "Breaks the brief's rule; new transition"
        },
        {
          "id": "C",
          "text": "Accept the three states, but support may only cancel while waiting (no accept)",
          "pros": "Smaller support change",
          "cons": "Support cannot accept for a restaurant whose tablet is off"
        }
      ],
      "recommendation": "A \u2014 keeps the brief's one hard rule",
      "rests_on": "Console has Accept and Cancel for placed orders [observed: MAN-2787]; a reject today becomes cancelled with no reason [observed: MAN-2787]; accept only works from placed [observed: MAN-2787]",
      "answer": "A \u2014 support accepts or cancels while waiting; a declined order stays declined (MAN-2791)",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C6",
        "C7"
      ],
      "question": "What number says it worked, what says it failed, and what must not get worse?",
      "scenario": "Brief: contacts per 100 orders fall by half; no window, kill or guardrail given.",
      "example": "Success: contacts about unanswered orders per 100 orders fall by at least half against the two-week tally, over 4 weeks after switch-on. Kill: under a quarter at 4 weeks, or no tally kept. Guardrail: delivered per 100 placed falls by no more than 3 points.",
      "options": [
        {
          "id": "A",
          "text": "Halving over 4 weeks; kill under a quarter; guardrail 3 points",
          "pros": "Uses the brief's number; meets the check",
          "cons": "Window, quarter and 3 points are proposals"
        },
        {
          "id": "B",
          "text": "Owner gives own numbers",
          "pros": "Owner's numbers",
          "cons": "Needs numbers"
        },
        {
          "id": "C",
          "text": "Success only",
          "pros": "Simplest",
          "cons": "No kill or guardrail; fails the check"
        }
      ],
      "recommendation": "A \u2014 brief's number plus the required kill and guardrail",
      "rests_on": "Success is a halving of contacts per 100 orders [observed: brief]; baseline unknown until the tally [observed: brief]; the tally runs two weeks before release [assumed]; orders data can give delivered per 100 placed [assumed]; 4 weeks, a quarter and 3 points are proposals [assumed]",
      "answer": "A \u2014 halving over 4 weeks; kill under a quarter or no tally; guardrail 3 points; a guardrail breach is also a kill signal (MAN-2792)",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
