---
id: INIT-TIF-007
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

# Outline: INIT-TIF-007 — Every order gets a clear yes or no quickly

## job

A customer who has placed an order, and any customer left waiting, learns quickly whether the restaurant will make it, at dinner time too (confirmed in Q1). The brief's words: "Customers place an order and then wait without knowing whether the restaurant will make it. Some restaurants answer late and some never answer, and the customer finds out only when they call us."

**Problem evidence (C11).** Frequency and cost are not measured. Source: the support lead's account, status `assumed`. Today support spots unanswered orders in the console and phones the restaurant; "At dinner time we can't keep up." The support lead brings the baseline (share of dinner-time orders unanswered in N minutes, support calls per night, minutes per call) before the PRD gate (Q1).

**Shapes considered (C3).** auto-timeout (chosen, Q4; 3 repos); console-first (1 repo: console flags unanswered orders; still needs a person per order at dinner time); full (5 repos, over budget); no-build (more support staff; cost every night, does not scale).

## actors

The customer (learns the outcome); restaurant staff (answer, or are auto-rejected on silence); support staff (can accept, cancel or reopen from the console). Left out by the brief and named here: restaurant staff and support see the auto-rejection too (E2, E3, Q6).

## outcome

The customer sees waiting, then a clear yes or "restaurant didn't respond" (a no) soon after ordering. Every new order reaches one of accepted, rejected or auto-rejected within the response deadline (5 minutes assumed, a setting).

## why-now

No dated trigger (Q2). Support cannot cover unanswered orders at dinner time today. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support.

## non-goals

Payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking (all from the brief). This item does not relieve support's dinner-time console load: restaurant reminders and the console queue are later (Q3).

## adjacent

None. No live PRD exists in docs/prd, so no line is touched (C5).

## kill-assumption

Fails if auto-rejections exceed 20% of dinner-time orders for 2 consecutive weeks (provisional, Q8). Wrong behaviour of the shape: it cancels orders restaurants would have made, so customers lose food they wanted. The main claim of the brief, that restaurants often stay silent, is `assumed`.

## success-measure

Customer contacts asking whether their order will be made, per 100 dinner-time orders, fall against baseline (50% proposed, untested; the support lead sets the target at the PRD gate), within 4 weeks of release, counted in support's contact log. Fallback if there is no reason tag: support tags contacts by hand for a sample period, or total dinner-time contacts per 100 orders. Guardrail: restaurant acceptance share no more than 5 points below baseline; no more than 10% of auto-rejected orders answered within 10 minutes after the deadline (D1 in the orders service; placeholders until the baseline arrives). Success does not see orders with no support contact; the guardrail covers slow-but-open restaurants. If the baseline is late the PM does not sign on placeholders alone.

## states

awaiting-answer, accepted, rejected, auto-rejected, with meanings and movers in the manifest (Q5, Q7; accepted and rejected from the brief's "accepts or rejects it"). Reopened by support is an action on the order, not a state. Stages: create in, change in, retire n/a (the order ends at cooking), dependency-lost in (an offline tablet is treated as silence).

## budget

3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave (Q3). A fourth repo is a scope change that returns to the Product Lead.

## scope

Intent: a customer learns quickly whether the restaurant will make their order. In: SCP-01, SCP-02. Out: the brief's out-of-scope list. Later: restaurant tablet reminders, console queue. Fit: phased (Q3); the first phase ships on its own and gives every order an answer.

## assumptions

Carried into the PRD: unmeasured baseline; no dated trigger; 3 repos enough; tablet and console can show auto-rejected without change; 5-minute deadline; offline-tablet reporting; refund behaviour on rejection (Tech Lead); support log reason tag; Legal Adviser's view on the deadline and the customer wording; D1 holds no personal data beyond the order (PM checks, else Legal). PRD gate checks: payment on auto-reject and reopen is stated; a reopen after the customer was told no cannot leave a wrong or double message.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q4 | one job, one actor; shape chosen on the job |
| C2 | asked Q2 | no trigger; PM went on with none |
| C3 | asked Q4 | auto-timeout, console-first, full, no-build |
| C4 | asked Q6 | E1-E3 and D1 accepted as stated |
| C5 | settled | no live PRD |
| C6 | asked Q8 | kill 20% for 2 weeks, provisional |
| C7 | asked Q8 | contacts per 100 orders; guardrails |
| C8 | asked Q7 | states and movers; silence Q5 |
| C9 | asked Q7 | stages in, in, n/a, in |
| C10 | asked Q3 | 3 repos, 1 wave |
| C11 | asked Q1 | assumed, baseline due |
| C12 | asked Q3 | phased |

## questions

Q1 to Q8 are recorded in the manifest with options, recommendation and the PM's answer (given by the Product Lead acting for the PM; the decision packet puts them to the owner). Q1 MAN-2463, Q2 MAN-2464, Q3 MAN-2465, Q4 MAN-2466, Q5 MAN-2467, Q6 MAN-2468, Q7 MAN-2469, Q8 MAN-2470.

## manifest

```json
{
  "id": "INIT-TIF-007",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "customer-learns-yes-or-no",
      "actor": "customer"
    }
  ],
  "shapes": [
    {
      "name": "auto-timeout",
      "jobs": [
        "customer-learns-yes-or-no"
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
      "name": "console-first",
      "jobs": [
        "customer-learns-yes-or-no"
      ],
      "repos": [
        "tiffin-console"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "full",
      "jobs": [
        "customer-learns-yes-or-no"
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
  "exposures": [
    {
      "what": "customer sees waiting, then yes or 'restaurant didn't respond' (E1)",
      "who": "customer",
      "q": "Q6"
    },
    {
      "what": "restaurant staff see the order auto-rejected for no response (E2)",
      "who": "restaurant staff",
      "q": "Q6"
    },
    {
      "what": "support sees the order marked auto-rejected (E3)",
      "who": "support staff",
      "q": "Q6"
    }
  ],
  "data_flows": [
    {
      "data": "order outcome, reason and time (D1)",
      "to": "server-store",
      "who_can_see": "orders service, support console, restaurant tablet if existing display allows",
      "q": "Q6"
    }
  ],
  "problem": {
    "frequency": "unknown: some restaurants answer late and some never answer, mostly at dinner time",
    "cost": "customer waits without knowing and phones support; support phones the restaurant and cannot keep up at dinner time",
    "source": "support lead's brief; no figures",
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
    "intent": "A customer who has placed an order learns quickly, at dinner time too, whether the restaurant will make it.",
    "fit": "phased",
    "q": "Q3",
    "in": [
      {
        "id": "SCP-01",
        "what": "every new order gets a response deadline and a yes or no outcome, even when the restaurant is silent",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-02",
        "what": "the customer sees waiting, then yes or no",
        "settled_by": "Q3"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "out of scope in the brief; dependency noted for the Tech Lead",
        "settled_by": "brief"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "out of scope in the brief",
        "settled_by": "brief"
      },
      {
        "what": "menus and prices",
        "why": "out of scope in the brief",
        "settled_by": "brief"
      },
      {
        "what": "ratings",
        "why": "out of scope in the brief",
        "settled_by": "brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "out of scope in the brief",
        "settled_by": "brief"
      }
    ],
    "later": [
      {
        "what": "restaurant tablet reminders (tiffin-restaurants)",
        "why": "needs a second repo and wave; wave 1 already gives every order an answer",
        "settled_by": "Q3"
      },
      {
        "what": "console queue and timer for support (tiffin-console)",
        "why": "needs a second repo and wave; support can still accept or cancel manually meanwhile",
        "settled_by": "Q3"
      }
    ]
  },
  "states": [
    {
      "name": "awaiting-answer",
      "meaning": "the restaurant has not said yes or no and the deadline has not passed",
      "mover": "restaurant staff, the deadline passing, or support",
      "settled_by": "Q7",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant said yes",
      "mover": "restaurant staff, or support from the console",
      "settled_by": "brief",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "rejected",
      "meaning": "the restaurant said no",
      "mover": "restaurant staff, or support from the console",
      "settled_by": "brief",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "auto-rejected",
      "meaning": "the deadline passed with no answer; the customer was told no; a late restaurant answer changes nothing",
      "mover": "the orders service at the deadline; support may reopen",
      "settled_by": "Q5",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    }
  ],
  "lifecycle": {
    "entity": "order (before cooking starts)",
    "stages": {
      "create": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01",
          "SCP-02"
        ]
      },
      "retire": {
        "scope": "n/a",
        "why": "the order's life after cooking starts is out of scope in the brief"
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "customer contacts asking whether their order will be made fall by at least 50% (proposed, untested) per 100 dinner-time orders, within 4 weeks of release, against baseline; target set by the support lead at the PRD gate; counted in support's contact log",
      "q": "Q8"
    },
    {
      "for": "kill",
      "value": "auto-rejections above 20% of dinner-time orders for 2 consecutive weeks (provisional)",
      "behaviour": "the shape cancels orders restaurants would have made, so customers lose food they wanted and restaurants lose sales",
      "q": "Q8"
    },
    {
      "for": "guardrail",
      "value": "restaurant acceptance share no more than 5 points below baseline, and no more than 10% of auto-rejected orders answered by the restaurant within 10 minutes after the deadline (placeholders until the baseline arrives)",
      "q": "Q8"
    }
  ],
  "assumptions": [
    {
      "fact": "restaurants often fail to answer at dinner time (support lead's account, no figures)",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "no dated trigger exists",
      "evidence": "assumed"
    },
    {
      "fact": "3 repos is enough for the chosen shape",
      "evidence": "assumed"
    },
    {
      "fact": "the restaurant tablet and console can show an auto-rejected status without code change",
      "evidence": "assumed"
    },
    {
      "fact": "5 minutes is a fair response deadline",
      "evidence": "assumed"
    },
    {
      "fact": "how an offline tablet reports itself",
      "evidence": "none"
    },
    {
      "fact": "whether rejecting an order already triggers a refund",
      "evidence": "none"
    },
    {
      "fact": "the support contact log has a reason tag for 'will my order be made'",
      "evidence": "none"
    },
    {
      "fact": "baseline frequency of unanswered orders and support contact volume",
      "evidence": "none"
    },
    {
      "fact": "Legal Adviser's view on the deadline and the customer wording",
      "evidence": "none"
    },
    {
      "fact": "Restaurants often fail to answer at dinner time",
      "evidence": "assumed"
    },
    {
      "fact": "no frequency or cost data exists",
      "evidence": "none"
    },
    {
      "fact": "how many customers are affected",
      "evidence": "none"
    },
    {
      "fact": "repo counts per shape are estimates",
      "evidence": "assumed"
    },
    {
      "fact": "how often orders go unanswered",
      "evidence": "none"
    },
    {
      "fact": "3 repos is enough",
      "evidence": "assumed"
    },
    {
      "fact": "how often silence happens",
      "evidence": "none"
    },
    {
      "fact": "restaurants often never answer",
      "evidence": "assumed"
    },
    {
      "fact": "refund behaviour on rejection is unknown",
      "evidence": "none"
    },
    {
      "fact": "whether they show a new status without change",
      "evidence": "none"
    },
    {
      "fact": "Legal's view on the wording",
      "evidence": "none"
    },
    {
      "fact": "the tablet or console can show auto-rejected without change",
      "evidence": "assumed"
    },
    {
      "fact": "how an offline tablet is reported",
      "evidence": "none"
    },
    {
      "fact": "frequency of silence and contact volume",
      "evidence": "none"
    },
    {
      "fact": "a reason tag exists in support's contact log",
      "evidence": "none"
    },
    {
      "fact": "5 minutes is a fair wait",
      "evidence": "assumed"
    }
  ],
  "parked": [],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q4"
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
      "q": "Q6"
    },
    "C5": {
      "verdict": "settled"
    },
    "C6": {
      "verdict": "asked",
      "q": "Q8"
    },
    "C7": {
      "verdict": "asked",
      "q": "Q8"
    },
    "C8": {
      "verdict": "asked",
      "q": "Q7"
    },
    "C9": {
      "verdict": "asked",
      "q": "Q7"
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
      "question": "How often does an order go unanswered, what does each cost, and how much do we trust those numbers?",
      "scenario": "The brief says restaurants answer late or never and support phones them, but gives no count, cost or source. The job wording is mine and needs the PM's confirmation.",
      "example": "Restaurants leave some new orders unanswered, mostly at dinner time. Support finds them in the console and phones the restaurant; the customer waits without knowing. Frequency and cost per call are not yet measured [assumed: support lead's account].",
      "options": [
        {
          "id": "A",
          "text": "Record the problem as assumed from the support lead's account, no numbers; baseline confirmed before the PRD gate",
          "pros": "Fastest and honest",
          "cons": "Success numbers rest on a guessed baseline"
        },
        {
          "id": "B",
          "text": "PM gives the numbers now and they are recorded as observed",
          "pros": "Real baseline",
          "cons": "Delays the outline"
        },
        {
          "id": "C",
          "text": "Park it: the support lead confirms the figures by the PRD gate",
          "pros": "Outline proceeds with a named owner",
          "cons": "Scope may be planned on a smaller problem than believed"
        }
      ],
      "recommendation": "A — takes the brief at its word without inventing figures and carries the gap as a visible assumption.",
      "rests_on": "Restaurants often fail to answer at dinner time [assumed: support lead's brief]; support phones restaurants from the console today [observed: brief and service catalogue]; no frequency or cost data exists [none]",
      "answer": "A, with an addition: record the problem as assumed and make the baseline (share of dinner-time orders with no answer in N minutes, support calls per night, minutes per call) a named open item the support lead brings before the PRD gate. Job wording confirmed, extended to the customer who waits and never hears back; support console and phone workflow stays in scope; 'quickly' stays a word until N is set from the baseline. (Product Lead, MAN-2463)",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "What makes this the time to do it, and what happens if nothing ships?",
      "scenario": "The brief says support can't keep up at dinner time but names no date or trigger. A decision to do it is not a trigger.",
      "example": "No dated trigger. Support cannot cover unanswered orders at dinner time today. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support.",
      "options": [
        {
          "id": "A",
          "text": "No dated trigger; go on because dinner-time support load is already beyond capacity; harm high for customers, medium for support",
          "pros": "Honest, no invented date",
          "cons": "Nothing to be late against"
        },
        {
          "id": "B",
          "text": "PM names a trigger (date, campaign, growth target)",
          "pros": "Gives a deadline",
          "cons": "Needs a fact not given"
        },
        {
          "id": "C",
          "text": "No trigger and harm low: queue behind other work",
          "pros": "Frees capacity",
          "cons": "Contradicts the brief"
        }
      ],
      "recommendation": "A — follows the brief's own words and invents no date.",
      "rests_on": "Support cannot keep up at dinner time [observed: brief]; no dated trigger exists [assumed]; how many customers are affected [none]",
      "answer": "A. No dated trigger. Support cannot cover unanswered orders at dinner time today. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support. (Product Lead, MAN-2464)",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C10",
        "C12"
      ],
      "question": "How many repos and waves may this item take, and which in-scope items ship first?",
      "scenario": "The brief lists four in-scope areas but no size. Candidate shapes priced from the service catalogue: no-build 0 repos; console-first 1 (tiffin-console); auto-timeout 3 (tiffin-orders, tiffin-common, tiffin-customer-app); full 5.",
      "example": "Budget: 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave. In scope: SCP-01 every new order gets a response deadline and a clear outcome; SCP-02 the customer sees waiting, then yes or no. Later: restaurant reminders and the console queue. Out: payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts.",
      "options": [
        {
          "id": "A",
          "text": "Budget 3 repos, 1 wave; phased: SCP-01 and SCP-02 now, reminders and console queue later",
          "pros": "Standalone first phase; every order gets an answer",
          "cons": "Support's console load not relieved until later"
        },
        {
          "id": "B",
          "text": "Budget 5 repos, 2 waves; full scope",
          "pros": "Covers the whole brief",
          "cons": "Largest cost; wave 2 rests on lessons not yet had"
        },
        {
          "id": "C",
          "text": "Budget 1 repo, 1 wave; console-first only",
          "pros": "Cheapest",
          "cons": "Customer hears nothing until support acts"
        }
      ],
      "recommendation": "A — the smallest budget that gives the customer an answer, which is the intent.",
      "rests_on": "Customer app consumes orders-api [observed: service catalogue]; order status type lives in tiffin-common [observed: service catalogue]; repo counts per shape are estimates [assumed]; how often orders go unanswered [none]",
      "answer": "A. Budget 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave; SCP-01 and SCP-02 in; restaurant reminders and console queue later; payments and refunds, courier choice, menus and prices, ratings, anything after cooking out. Support's dinner-time console load is not relieved by this item. A fourth repo is a scope change that returns to the Product Lead. (Product Lead, MAN-2465)",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which shape do we build for this job, inside the 3-repo, 1-wave budget?",
      "scenario": "Shapes were priced in round 1; 'full' (5 repos) is over budget. One job, one actor (the customer).",
      "example": "Shape: auto-timeout. Orders service gives each new order a response deadline; if the restaurant has not accepted or rejected by then, the order reaches a clear outcome; the customer app shows waiting, then yes or no. Not chosen: console-first (does not remove the per-order human step at dinner time); no-build (staffing cost grows with orders).",
      "options": [
        {
          "id": "A",
          "text": "auto-timeout across tiffin-orders, tiffin-common, tiffin-customer-app",
          "pros": "Every order gets an answer with no human",
          "cons": "Changes an order's fate without the restaurant's say; silence must be defined"
        },
        {
          "id": "B",
          "text": "console-first in tiffin-console",
          "pros": "Smallest; builds on today",
          "cons": "Still one person per order at dinner time"
        },
        {
          "id": "C",
          "text": "no-build: more support staff",
          "pros": "No engineering",
          "cons": "Cost every night; does not scale"
        }
      ],
      "recommendation": "A — the only shape within budget where every order gets an answer without a person.",
      "rests_on": "Support cannot keep up at dinner time [observed: brief]; orders service owns an order's life and customer app consumes it [observed: service catalogue]; 3 repos is enough [assumed]; how often silence happens [none]",
      "answer": "A, auto-timeout. B still needs a person per order at dinner time; C costs money every night and leaves the customer waiting. The deadline can be a setting so the shape rolls back without a rebuild. (Product Lead, MAN-2466)",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "When the deadline passes with no answer, what outcome does the order reach, and who can still change it?",
      "scenario": "The brief wants a clear yes or no but does not say which one silence gives or what a late answer does. Support can accept or cancel orders in the console today.",
      "example": "When a restaurant has not accepted or rejected within the response deadline, the order is automatically rejected as unanswered and the customer is told no. A late answer does not change it; support can still reopen it from the console. Money outcomes are out of scope.",
      "options": [
        {
          "id": "A",
          "text": "Silence = no: auto-rejected as unanswered; late answer changes nothing; support may reopen",
          "pros": "Never commits a restaurant to an unseen order; clear no",
          "cons": "Restaurants about to accept lose the order"
        },
        {
          "id": "B",
          "text": "Silence = yes: auto-accepted",
          "pros": "Fewer lost orders",
          "cons": "Promises food nobody agreed to make"
        },
        {
          "id": "C",
          "text": "Silence = hand to support, 'needs support'",
          "pros": "Humans decide hard cases",
          "cons": "Support cannot keep up; console queue is later"
        }
      ],
      "recommendation": "A — a clear no never makes a promise the restaurant did not make.",
      "rests_on": "Support can accept or cancel orders in the console today [observed: service catalogue]; restaurants often never answer [assumed: support lead's account]; refund behaviour on rejection is unknown [none]",
      "answer": "A. Silence means no: the order is auto-rejected as unanswered and the customer told no; a late answer changes nothing; support can reopen from the console and the reopen must tell the customer again. Customer text says 'restaurant didn't respond'. Whether rejection already triggers a refund is a dependency for the Tech Lead. Deadline and outcome are settings. (Product Lead, MAN-2467)",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C4",
        "C5"
      ],
      "question": "Which exposures and kept data do you accept?",
      "scenario": "E1 customer sees waiting, then yes or 'restaurant didn't respond'; E2 restaurant staff see the order auto-rejected; E3 support sees it marked auto-rejected; D1 outcome, reason and time stored on the order. No live PRD exists, so no adjacent line is touched.",
      "example": "Exposures: the customer sees waiting, then yes or 'restaurant didn't respond' (E1). Restaurant staff and support may see the order as auto-rejected for no response (E2, E3), if existing status display allows; Tech Lead to confirm. Data kept: outcome, reason and time on the order in the orders service, to count the success measure (D1).",
      "options": [
        {
          "id": "A",
          "text": "Accept E1 and D1; E2 and E3 as assumptions for the Tech Lead; any restaurants/console change is a scope change",
          "pros": "Customer and measurement covered in budget",
          "cons": "Tablet or console may not show the status"
        },
        {
          "id": "B",
          "text": "Accept E1 and D1 only; E2 and E3 out",
          "pros": "Cleanest budget",
          "cons": "Restaurants see orders vanish unexplained"
        },
        {
          "id": "C",
          "text": "Accept all four including tablet and console changes",
          "pros": "Everyone sees the same truth",
          "cons": "Breaks the 3-repo budget"
        }
      ],
      "recommendation": "A — covers the customer and the measurement and records the rest as an assumption rather than widening scope.",
      "rests_on": "Orders service owns an order's life [observed: service catalogue]; restaurants shows the new order on the tablet and console shows open orders [observed: service catalogue]; whether they show a new status without change [none]; Legal's view on the wording [none]",
      "answer": "A, item by item. E1 accepted, Legal Adviser checks the wording. E2 and E3 accepted only as assumptions; a change in tiffin-restaurants or tiffin-console is a scope change back to the Product Lead. D1 accepted; PM checks it holds no personal data beyond the order, else ask Legal. (Product Lead, MAN-2468)",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "Do you accept these order states and lifecycle stages?",
      "scenario": "The primary entity is the order up to the moment cooking starts. States: awaiting-answer, accepted, rejected, auto-rejected. Stages: create in, change in, retire n/a, dependency-lost in (an offline tablet is treated as silence).",
      "example": "Order states before cooking: awaiting-answer, accepted, rejected, auto-rejected (no response). Moves: restaurant staff accept or reject; the orders service auto-rejects at the deadline; support may accept, cancel or reopen from the console (reopen is an action, recorded on the order). A late restaurant answer does not change an auto-rejected order. Stages: create in, change in, retire n/a, dependency-lost in (treated as silence).",
      "options": [
        {
          "id": "A",
          "text": "Accept the states and stage calls as written",
          "pros": "One meaning and one mover per state; late answer and reopen defined",
          "cons": "Restaurant-down is treated as silence"
        },
        {
          "id": "B",
          "text": "Drop support reopen",
          "pros": "Smaller",
          "cons": "Support cannot correct a wrong auto-reject; conflicts with Q5"
        },
        {
          "id": "C",
          "text": "Mark dependency-lost out",
          "pros": "Fairer to restaurants that are down",
          "cons": "Unreachable restaurant still leaves the customer waiting"
        }
      ],
      "recommendation": "A — follows the brief's accept/reject words and Q5; every state has one owner.",
      "rests_on": "Staff accept or reject on the tablet and support can accept or cancel in the console [observed: brief and service catalogue]; the tablet or console can show auto-rejected without change [assumed]; how an offline tablet is reported [none]",
      "answer": "A. Reopened by support is an action that leaves the order awaiting-answer or accepted, recorded on the order (D1); it is not a sixth state. At the PRD gate the Product Lead checks that a reopen after the customer was told no cannot leave a wrong or double message, and that the paper says what happens to the customer's payment on auto-reject and reopen. (Product Lead, MAN-2469)",
      "answered_by": "acting"
    },
    {
      "id": "Q8",
      "checks": [
        "C6",
        "C7"
      ],
      "question": "What deadline, success number, guardrail and kill threshold do we write?",
      "scenario": "A success number the design makes true by itself is useless, so success is measured on what the customer and support experience, against the Q1 baseline, which is still assumed.",
      "example": "Success: customer contacts asking whether their order will be made fall by at least 50% (proposed, untested) per 100 dinner-time orders within 4 weeks of release, counted from the support contact log. Guardrail: restaurant acceptance share no more than 5 points below baseline; no more than 10% of auto-rejected orders answered within 10 minutes after the deadline. Kill: auto-rejections over 20% of dinner-time orders for 2 consecutive weeks; the shape then cancels orders restaurants would have made.",
      "options": [
        {
          "id": "A",
          "text": "Use the proposed numbers as given",
          "pros": "Ready now",
          "cons": "Numbers untested against a baseline"
        },
        {
          "id": "B",
          "text": "Same measures; the support lead sets the targets from the baseline by the PRD gate; 50%, 5 points and 10% stay as placeholders; kill 20% provisional default",
          "pros": "Numbers grounded in data",
          "cons": "Parked thresholds; gate waits if baseline is late"
        },
        {
          "id": "C",
          "text": "PM gives own numbers or measures",
          "pros": "PM judgement",
          "cons": "Needs input now"
        }
      ],
      "recommendation": "B — no baseline exists, so thresholds chosen now may be too easy or impossible.",
      "rests_on": "Support cannot keep up at dinner time [observed: brief]; frequency of silence and contact volume [none]; a reason tag exists in support's contact log [none]; 5 minutes is a fair wait [assumed]",
      "answer": "B, with changes. Deadline 5 minutes, a setting, assumed. Success measure: customer contacts about whether the order will be made per 100 dinner-time orders against baseline within 4 weeks; support lead sets the target at the PRD gate, 50% placeholder 'proposed, untested'. Fallback if there is no reason tag: support tags contacts by hand for a sample period, or total dinner-time contacts per 100 orders. Guardrails from D1: restaurant acceptance share against baseline; share of auto-rejected orders answered within 10 minutes after the deadline; 5 points and 10% placeholders. Kill: auto-rejections above 20% of dinner-time orders for 2 consecutive weeks, provisional, applies if the baseline is late. If the support lead's numbers are not in by the gate the PM will not sign on placeholders alone. Success does not see orders with no support contact; the guardrail covers slow-but-open restaurants. (Product Lead, MAN-2470)",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
