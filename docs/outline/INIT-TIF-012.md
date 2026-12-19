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
contributors: []
model: claude-sonnet-5-5
---

# INIT-TIF-012: Every order gets a clear yes or no quickly

## job

A customer who has ordered learns soon, even when the restaurant is silent, whether their food is coming. Today a new order shows on the restaurant tablet; when nobody answers, support spots it in the console and phones the restaurant, and at dinner time they cannot keep up. Evidence: the support lead's account only; no counts exist (assumed, Q1). Workaround: support phones the restaurant. Other shapes weighed for the same job: reminder-then-support-queue, a customer-side waiting view, and no-build (a better rota); see Q3.

## actors

Customer (waits for the answer), restaurant staff (answer on the tablet), support staff (chase from the console), the system (resolves after the limit). Restaurant staff and support also see automatic cancels (Q3).

## outcome

The customer learns, within the time limit, whether their food is coming, with the reason when it is no. Restaurants and support see the same answer.

## why-now

No dated trigger; the pain recurs every dinner service (Q1). If nothing ships, customers keep calling support and support keeps falling behind at dinner time.

## kill-assumption

Fails if more than 20% of orders are auto-declined in any 2 weeks, or more than 10% of auto-declined orders are ones the restaurant then tries to accept (Q5): the shape would then wrongly decline willing restaurants. Evidence for the main claim, that restaurants answer late or never: assumed.

## states

placed, accepted and cancelled, with their meaning and mover as declared in the manifest (Q4). There is no rejected status: a reject, a customer cancel and a support cancel are all cancelled, now with a reason. Lifecycle: create in (SCP-01), change out (a late accept after an automatic decline is not honoured), retire n/a, dependency-lost in (SCP-01).

## budget

4 repos (tiffin-orders, tiffin-restaurants, tiffin-common, tiffin-customer-app), 1 wave, small appetite (Q2). The sizing rests on a guess of about 6 M per wave.

## scope

Intent: every new order gets a yes or no within a set time. In: SCP-01 and SCP-02. Out: payments and refunds, courier, menus and prices, ratings, anything after cooking starts. Later: support-console queue and refresh, per-restaurant limit. Fit: phased (Q2). Legal's conditions (MAN-2683, the Legal Adviser's own view, customer terms and privacy notice unseen): a customer is never left charged with no way back to their money; until a refund path exists auto-decline covers only orders where nothing was captured; the message says whether they were charged; the reason is a fixed code with no free text; each auto-decline is recorded with time and reason.

## non-goals

Payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking. Nothing in a live PRD is changed.

## success-measure

At least 95% of new orders get a yes or no within 10 minutes of being placed, over the first 4 weeks after release; counted from placed and answered times on the order in tiffin-orders (a new server-store flow, a seam for the PRD). Guardrail: support contacts about unanswered orders do not rise, and the accepted share does not fall more than 5 points against the week before release (Q5). All numbers are guesses without a baseline.

## assumptions

Restaurants answer late or never; support cannot keep up at dinner time; a production count of unanswered orders is obtainable (Release & Ops baseline due before the PRD gate); about 6 M per wave; paid-order handling belongs to a later payments initiative; the real store and broker behind the in-memory stand-ins are unchecked; a late accept after an auto-decline is rare; the threshold numbers; support contacts can be counted; a timestamp can be added to the order. Parked: charging, prepaid share and refund path, with the Release & Ops Lead by the PRD gate.

## adjacent

None. No live PRD exists in docs/prd.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q3 | one job, customer knows the answer soon |
| C2 | asked Q1 | no dated trigger |
| C3 | asked Q3 | four shapes, A chosen |
| C4 | asked Q3 | exposures to customer, restaurant staff, support |
| C5 | settled | no live PRD |
| C6 | asked Q5 | kill at 20% auto-declined or 10% tried-accept |
| C7 | asked Q5 | 95% within 10 minutes; guardrail |
| C8 | asked Q4 | placed, accepted, cancelled |
| C9 | asked Q4 | create and dependency-lost in |
| C10 | asked Q2 | 4 repos, 1 wave |
| C11 | asked Q1 | assumed, baseline owned by Release & Ops |
| C12 | asked Q2 | phased |

## questions

### Q1 — How do we record the size of the problem and the reason for now?

Options: A Assumed, no trigger, no baseline owner; B Assumed, no trigger, baseline owned by the Release & Ops Lead before the PRD gate; C Owner supplies the numbers and a trigger date now.

Recommendation: B — the shape does not hinge on the numbers, but the success measure needs a baseline and an owner costs little.

Answer (answered by acting): B — problem assumed, no dated trigger, baseline (orders still placed after N minutes, median time to answer) owned by the Release & Ops Lead before the PRD gate (Product Lead, MAN-2678)

### Q2 — How big may this item get, and what is in, out and later?

Options: A 4 repos, 1 wave, SCP-01 and SCP-02 in, console queue later, phased; B 5 repos, 1 wave, reminders plus support queue; C 5 repos, 2 waves, A plus console work, budget raised.

Recommendation: A — the only priced shape that guarantees every order an answer inside the small appetite; the console work is a separable later phase.

Answer (answered by acting): A — 4 repos, 1 wave, small appetite; phased (Product Lead, MAN-2679)

### Q3 — Which shape does the job inside the budget, and who else sees or is affected by it?

Options: A Auto-resolve after a limit, accept the exposures; paid orders only per Legal's conditions; B Reminder then support queue; C Customer-side waiting view only; D No-build rota.

Recommendation: A — it gives every order an answer inside the small appetite; B and C leave the customer or support as the bottleneck.

Answer (answered by acting): A — shape A chosen; exposures accepted (customer sees the reason; restaurant and support see automatic cancels as system; a slow restaurant loses the order); auto-resolution covers only orders where no money has been taken until Legal and Release & Ops answer (Product Lead, MAN-2680)

### Q4 — What does each order state mean, who moves it, and which lifecycle stages are in scope?

Options: A States as proposed, reason on cancelled, no new status; create in, change out, retire n/a, dependency-lost in; B As A but change in: a late accept reverses an auto-decline; C Add a rejected or expired status.

Recommendation: A — one final answer per order without a new status.

Answer (answered by acting): A — states and lifecycle as proposed; the mover shows as system, never blank (Product Lead, MAN-2681)

### Q5 — What number says shape A worked, what says it failed, and what must not get worse?

Options: A 95% within 10 minutes; kill at 20% auto-declined or 10% tried-accept; guardrail no rise in support contacts and accepted share not down more than 5 points; B Set kill and guardrail after the 14-day extract; C The owner supplies the numbers.

Recommendation: A — numbers that can fail at the gate; replaced as assumptions if the baseline differs.

Answer (answered by acting): A — 95% within 10 minutes over 4 weeks; kill at 20% auto-declined in any 2 weeks or 10% tried-accept; guardrail support contacts do not rise and accepted share not down more than 5 points (Product Lead, MAN-2684)

## manifest

```json
{
  "id": "INIT-TIF-012",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "know-the-answer-soon",
      "actor": "customer"
    }
  ],
  "shapes": [
    {
      "name": "auto-resolve-after-limit",
      "jobs": [
        "know-the-answer-soon"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-restaurants",
        "tiffin-common",
        "tiffin-customer-app"
      ],
      "verdict": "chosen",
      "q": "Q3",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "reminder-then-support-queue",
      "jobs": [
        "know-the-answer-soon"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-restaurants",
        "tiffin-console",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "customer-side-waiting-view",
      "jobs": [
        "know-the-answer-soon"
      ],
      "repos": [
        "tiffin-customer-app"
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
      "what": "the reason an order was declined automatically",
      "who": "the customer, who did not enter it",
      "q": "Q3"
    },
    {
      "what": "orders cancelled automatically with the reason no answer in time, actor system",
      "who": "restaurant staff and support, who did not cancel",
      "q": "Q3"
    }
  ],
  "data_flows": [
    {
      "data": "fixed cancel reason code on the order",
      "to": "server-store",
      "who_can_see": "customer, restaurant staff, support",
      "q": "Q3"
    },
    {
      "data": "placed and answered times on the order",
      "to": "server-store",
      "who_can_see": "programme staff counting the success measure",
      "q": "Q5"
    }
  ],
  "problem": {
    "frequency": "some orders each dinner service, count unknown",
    "cost": "customers wait without an answer and phone support; support cannot keep up at dinner time",
    "source": "support lead's brief on MAN-2675; no production numbers (Release & Ops, MAN-2682)",
    "evidence": "assumed",
    "workaround": "support spots placed orders in the console and phones the restaurant",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "",
    "settled_by": "Q1"
  },
  "budget": {
    "repos": 4,
    "waves": 1,
    "q": "Q2"
  },
  "scope": {
    "intent": "Every new order gets a yes or no within a set time, even when the restaurant never answers.",
    "fit": "phased",
    "q": "Q2",
    "in": [
      {
        "id": "SCP-01",
        "what": "an unanswered order is resolved automatically after a limit, with the reason recorded",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-02",
        "what": "the customer sees waiting, then the result with its reason",
        "settled_by": "Q2"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "the brief rules them out; paid orders are limited by Legal's conditions",
        "settled_by": "brief"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "the brief rules it out",
        "settled_by": "brief"
      },
      {
        "what": "menus and prices",
        "why": "the brief rules it out",
        "settled_by": "brief"
      },
      {
        "what": "ratings",
        "why": "the brief rules it out",
        "settled_by": "brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "the brief rules it out",
        "settled_by": "brief"
      }
    ],
    "later": [
      {
        "what": "support-console queue and refresh for unanswered orders",
        "why": "separable and optional S-sized work; support can already accept and cancel in the console",
        "settled_by": "Q2"
      },
      {
        "what": "per-restaurant answer limit",
        "why": "needs real answer times first",
        "settled_by": "Q2"
      }
    ]
  },
  "states": [
    {
      "name": "placed",
      "meaning": "the customer ordered and the restaurant has not answered",
      "mover": "restaurant staff, support, or the system when the limit passes",
      "settled_by": "Q4",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant said yes",
      "mover": "restaurant staff or support",
      "settled_by": "Q4",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "cancelled",
      "meaning": "a no, always with a reason: declined by restaurant, cancelled by customer, cancelled by support, or no answer in time",
      "mover": "restaurant staff, customer, support or the system",
      "settled_by": "Q4",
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
        "q": "Q4",
        "scp": [
          "SCP-01"
        ]
      },
      "change": {
        "scope": "out",
        "why": "a late accept after an automatic decline is not honoured",
        "q": "Q4"
      },
      "retire": {
        "scope": "n/a",
        "why": "anything after cooking starts is out of scope"
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q4",
        "scp": [
          "SCP-01"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "at least 95% of new orders get a yes or no within 10 minutes of being placed, over the first 4 weeks after release, counted from placed and answered times on the order in tiffin-orders",
      "q": "Q5"
    },
    {
      "for": "kill",
      "value": "more than 20% of orders auto-declined in any 2 weeks, or more than 10% of auto-declined orders the restaurant then tries to accept",
      "behaviour": "the shape wrongly declines orders restaurants would have accepted",
      "q": "Q5"
    },
    {
      "for": "guardrail",
      "value": "support contacts about unanswered orders do not rise, and the accepted share of orders does not fall more than 5 points against the week before release",
      "q": "Q5"
    }
  ],
  "assumptions": [
    {
      "fact": "restaurants answer late or never",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "support cannot keep up at dinner time",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "a production count of unanswered orders is obtainable",
      "evidence": "none"
    },
    {
      "fact": "sizing guess of about 6 M per wave",
      "evidence": "assumed"
    },
    {
      "fact": "auto-cancel of an already-paid order is handled by a later payments initiative",
      "evidence": "assumed"
    },
    {
      "fact": "real store and broker behind the in-memory stand-ins",
      "evidence": "none"
    },
    {
      "fact": "paid orders may exist and auto-cancel may leave them paid",
      "evidence": "assumed"
    },
    {
      "fact": "a late accept after an auto-decline is rare enough to refuse",
      "evidence": "assumed"
    },
    {
      "fact": "10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour",
      "evidence": "assumed"
    },
    {
      "fact": "support contacts about unanswered orders can be counted",
      "evidence": "none"
    },
    {
      "fact": "a stored placed and answered timestamp can be added to the order",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C6",
      "fact": "charging, prepaid share and refund path (whether customers are charged before the restaurant answers)",
      "who": "Release & Ops Lead",
      "by": "prd gate",
      "if_no": "auto-resolution covers only orders where nothing was captured, per Legal's condition B, and the PRD says prepaid customers still wait"
    }
  ],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q3"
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
      "q": "Q3"
    },
    "C5": {
      "verdict": "settled"
    },
    "C6": {
      "verdict": "asked",
      "q": "Q5"
    },
    "C7": {
      "verdict": "asked",
      "q": "Q5"
    },
    "C8": {
      "verdict": "asked",
      "q": "Q4"
    },
    "C9": {
      "verdict": "asked",
      "q": "Q4"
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
      "question": "How do we record the size of the problem and the reason for now?",
      "scenario": "The brief gives no counts and no trigger date; support phones restaurants and cannot keep up at dinner time.",
      "example": "Restaurants leave some new orders unanswered, mostly at dinner time; support finds them in the console and phones. Evidence: the support lead's account (assumed); a baseline of unanswered orders is pulled before the PRD gate. No dated trigger; the pain recurs every dinner service.",
      "options": [
        {
          "id": "A",
          "text": "Assumed, no trigger, no baseline owner",
          "pros": "No delay",
          "cons": "PRD success number has no baseline"
        },
        {
          "id": "B",
          "text": "Assumed, no trigger, baseline owned by the Release & Ops Lead before the PRD gate",
          "pros": "A real baseline for the success measure",
          "cons": "May delay the gate if production data is hard to pull"
        },
        {
          "id": "C",
          "text": "Owner supplies the numbers and a trigger date now",
          "pros": "Strongest evidence",
          "cons": "Blocks until supplied"
        }
      ],
      "recommendation": "B \u2014 the shape does not hinge on the numbers, but the success measure needs a baseline and an owner costs little",
      "rests_on": "restaurants answer late or never [assumed]; support cannot keep up at dinner time [assumed: support lead's brief]; a production count of unanswered orders is obtainable [none]",
      "answer": "B \u2014 problem assumed, no dated trigger, baseline (orders still placed after N minutes, median time to answer) owned by the Release & Ops Lead before the PRD gate (Product Lead, MAN-2678)",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C10",
        "C12"
      ],
      "question": "How big may this item get, and what is in, out and later?",
      "scenario": "Four shapes were priced by the Tech Lead (MAN-2677); appetite defaults to small, about 1 wave.",
      "example": "Budget: 4 repos (orders, restaurants, common, customer-app), 1 wave. In: SCP-01 unanswered orders are resolved automatically after a limit; SCP-02 the customer sees waiting, then the result and its reason. Out: payments and refunds, courier, menus and prices, ratings, anything after cooking starts. Later: support-console queue and refresh, per-restaurant limit. Fit: phased.",
      "options": [
        {
          "id": "A",
          "text": "4 repos, 1 wave, SCP-01 and SCP-02 in, console queue later, phased",
          "pros": "Guarantees every order an answer in one wave",
          "cons": "Support console improvements wait; a slow restaurant loses the order"
        },
        {
          "id": "B",
          "text": "5 repos, 1 wave, reminders plus support queue",
          "pros": "Covers support stepping in",
          "cons": "No guaranteed answer; tablet client outside our repos and unsized"
        },
        {
          "id": "C",
          "text": "5 repos, 2 waves, A plus console work, budget raised",
          "pros": "Whole brief in one item",
          "cons": "Doubles the appetite for an optional S-sized piece"
        }
      ],
      "recommendation": "A \u2014 the only priced shape that guarantees every order an answer inside the small appetite; the console work is a separable later phase",
      "rests_on": "status placed means awaiting the restaurant and tiffin-orders has no timer [observed: Tech Lead, MAN-2677]; sizing guess of about 6 M per wave [assumed]; auto-cancel of an already-paid order is handled by a later payments initiative [assumed]; real store and broker behind the in-memory stand-ins [none]",
      "answer": "A \u2014 4 repos, 1 wave, small appetite; phased (Product Lead, MAN-2679)",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C1",
        "C3",
        "C4",
        "C5"
      ],
      "question": "Which shape does the job inside the budget, and who else sees or is affected by it?",
      "scenario": "Job: a customer who ordered learns soon, even when the restaurant is silent, whether their food is coming. No live PRD exists, so no adjacent line is touched.",
      "example": "Chosen shape: an order the restaurant leaves unanswered is resolved automatically after a limit, and the customer is told the result and why. Exposures accepted: the customer sees the reason; restaurant staff and support see automatic cancels shown as system.",
      "options": [
        {
          "id": "A",
          "text": "Auto-resolve after a limit, accept the exposures; paid orders only per Legal's conditions",
          "pros": "Only priced shape that gives every order a yes or no; reversible by turning the limit off",
          "cons": "A willing but slow restaurant loses the order; prepaid case open"
        },
        {
          "id": "B",
          "text": "Reminder then support queue",
          "pros": "Gives support visibility",
          "cons": "Guarantees no answer; tablet client unsized"
        },
        {
          "id": "C",
          "text": "Customer-side waiting view only",
          "pros": "Cheapest, one repo",
          "cons": "Customer still gets no yes or no; adds cancels with no caller check"
        },
        {
          "id": "D",
          "text": "No-build rota",
          "pros": "Zero cost",
          "cons": "Support already cannot keep up"
        }
      ],
      "recommendation": "A \u2014 it gives every order an answer inside the small appetite; B and C leave the customer or support as the bottleneck",
      "rests_on": "status placed means awaiting the restaurant and tiffin-orders has no timer [observed: Tech Lead, MAN-2677]; no live PRDs in docs/prd [observed: desk listing]; paid orders may exist and auto-cancel may leave them paid [assumed]; real store and broker behind the in-memory stand-ins [none]",
      "answer": "A \u2014 shape A chosen; exposures accepted (customer sees the reason; restaurant and support see automatic cancels as system; a slow restaurant loses the order); auto-resolution covers only orders where no money has been taken until Legal and Release & Ops answer (Product Lead, MAN-2680)",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "What does each order state mean, who moves it, and which lifecycle stages are in scope?",
      "scenario": "The brief says accepts or rejects; the code has only placed, accepted and cancelled, with no reason on cancelled.",
      "example": "States: placed (awaiting the restaurant), accepted (the restaurant said yes), cancelled (a no, always with a reason). Lifecycle: create in, change out, retire n/a, dependency-lost in.",
      "options": [
        {
          "id": "A",
          "text": "States as proposed, reason on cancelled, no new status; create in, change out, retire n/a, dependency-lost in",
          "pros": "Smallest change; one final answer per order",
          "cons": "A willing but slow restaurant cannot recover the order"
        },
        {
          "id": "B",
          "text": "As A but change in: a late accept reverses an auto-decline",
          "pros": "Fewer lost orders",
          "cons": "A reversal state is a new status, outside the budget"
        },
        {
          "id": "C",
          "text": "Add a rejected or expired status",
          "pros": "Separable reporting",
          "cons": "A status every repo must take; over budget"
        }
      ],
      "recommendation": "A \u2014 one final answer per order without a new status",
      "rests_on": "current statuses are placed, accepted and cancelled with no reason [observed: Tech Lead, MAN-2677]; a late accept after an auto-decline is rare enough to refuse [assumed]",
      "answer": "A \u2014 states and lifecycle as proposed; the mover shows as system, never blank (Product Lead, MAN-2681)",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C6",
        "C7",
        "C4"
      ],
      "question": "What number says shape A worked, what says it failed, and what must not get worse?",
      "scenario": "No baseline exists and order events carry no timestamp (Release & Ops, MAN-2682); the numbers are proposals.",
      "example": "Success: at least 95% of new orders get a yes or no within 10 minutes of being placed, over the first 4 weeks after release. Kill: more than 20% of orders auto-declined in any 2 weeks, or more than 10% of auto-declined orders the restaurant then tries to accept. Guardrail: support contacts about unanswered orders do not rise and the accepted share does not fall more than 5 points.",
      "options": [
        {
          "id": "A",
          "text": "95% within 10 minutes; kill at 20% auto-declined or 10% tried-accept; guardrail no rise in support contacts and accepted share not down more than 5 points",
          "pros": "Numbers that can fail and are countable",
          "cons": "All numbers are guesses without a baseline"
        },
        {
          "id": "B",
          "text": "Set kill and guardrail after the 14-day extract",
          "pros": "Numbers rest on data",
          "cons": "The gate refuses a missing threshold"
        },
        {
          "id": "C",
          "text": "The owner supplies the numbers",
          "pros": "Owner's judgment",
          "cons": "Blocks until supplied"
        }
      ],
      "recommendation": "A \u2014 numbers that can fail at the gate; replaced as assumptions if the baseline differs",
      "rests_on": "no baseline exists and no timestamp on order events [observed: Release & Ops, MAN-2682]; 10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour [assumed]; support contacts about unanswered orders can be counted [none]; a stored placed and answered timestamp can be added to the order [assumed]",
      "answer": "A \u2014 95% within 10 minutes over 4 weeks; kill at 20% auto-declined in any 2 weeks or 10% tried-accept; guardrail support contacts do not rise and accepted share not down more than 5 points (Product Lead, MAN-2684)",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
