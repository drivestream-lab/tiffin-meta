---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: mandate
contributors: none
model: claude-sonnet-5-5
---

# Outline — INIT-TIF-005: Every new order gets a clear yes or no quickly

## job

A customer who orders gets, soon after, a clear answer on whether their food is coming, also at dinner time. Today some restaurants answer late and some never do; the customer finds out only by calling us. The console is one way to do the job (support phones the restaurant); it is not the job.

Evidence: about 2% of orders (about 80 a day, mostly at dinner) are unanswered 10 minutes after placement; 2.5 per 100 orders bring a support contact about an unanswered order, 28% of all support contacts (source: the intake's context, 03-goals-and-numbers.md; observed). Today support spots the order in the console and phones the restaurant, and cannot keep up at dinner.

Shapes considered: answer-clock (chosen, Q3), support-led, restaurant-alerts-only, no-build.

## actors

Customers (waiting, then told); restaurant staff on the tablet (answer, often while cooking); support (8 on shift at dinner, step in from the console); the partner team (tells restaurants of the change, phones the 40 largest); operations (changes a setting in production). Couriers are only affected through the answer and are out of scope.

## outcome

A customer knows soon after ordering whether their food is coming: every order has a final answer within 10 minutes of being placed. Serves: Tiffin's goal this year is reliability: every order gets an answer and arrives as promised, while contribution stays at Rs 25 or more per order. Must hold OBJ-01 to OBJ-06 (see manifest). First release must cover SCP-01 to SCP-04 and SCP-06; SCP-05 may flex.

## why-now

The year-end target (31 March 2027) is under 0.5% unanswered and under 1 contact per 100 orders. Dinner carries 55% of orders and support already cannot keep up. If nothing ships, about 80 customers a day wait with no answer and the contacts continue (harm: high, to customers and to restaurants who fear blame).

## kill-assumption

Fails if any charged order shows as cancelled, or more than 1% of orders are still unanswered at 10 minutes after four full weeks live. Wrong behaviour: Tiffin cancels an order the restaurant had accepted, so a customer is charged for a cancelled order, or cancels orders restaurants would have answered. The main claim (2% unanswered) is observed. The Tech Lead found that accept and cancel can both succeed at once and a cancel is allowed after accept (MAN-3360); the PRD must close this, and it is carried to readiness by name.

## states

States of the order: waiting, accepted, declined (the brief, customer terms C3) and cancelled-no-answer (Q5). Lifecycle: create, change and dependency-lost in; retire out (Q5). Tech Lead facts that bear on them: no declined status exists in the code today, and a reject and a Tiffin cancel both show as cancelled.

## budget

4 weeks, as the intake states it (Q1); by 31 March 2027 for the targets. If it needs more, cut scope (SCP-05 first), never the goal.

## scope

Intent: a customer knows soon after ordering whether their food is coming, at dinner time too. In: SCP-01 to SCP-06. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking starts. Later: a review of repeat non-answering restaurants, a promised delivery time, sending an order to another restaurant. Settled in Q2.

## non-goals

The out and later items above. The first release is a standalone phase: it ships and is useful without any later item.

## success-measure

Under 0.5% of orders unanswered 10 minutes after placement, and under 1 support contact per 100 orders about an unanswered order, both by 31 March 2027, counted weekly from the order record and support's tally (a data flow to the weekly count). Guardrail: contribution at Rs 25 or more per order and accept rate not below 94%. Settled in Q6.

## assumptions

Carried by name to the PRD and its impact map (Tech Lead facts, MAN-3360), each with what changes if false:
- Where the charge fires: if a cancel can follow a charge, OBJ-02 needs the order store to guard it.
- Who owns the tablet app: if it cannot be changed, SCP-05 drops out.
- Whether a lost new-order event explains the never-answered orders: if so, a clock alone will not fix those.
- The format and time zone of opening hours: if unreadable, the clock cannot be stopped at closing.
- A customer message channel: if none, the app status is the minimum.
- A nudge makes a restaurant answer sooner (assumed, a bet real use settles).

## adjacent

None. No live PRD in docs/prd touches this initiative.

## challenge

| check | verdict | evidence |
|---|---|---|
| C1 | asked Q3 | job stated without the console; shapes weighed |
| C2 | settled | brief: year-end target and dinner volume |
| C3 | asked Q3 | four shapes incl. no-build |
| C4 | asked Q4 | exposures and data flows asked |
| C5 | settled | no live PRDs; none touched |
| C6 | asked Q6 | kill line asked |
| C7 | asked Q6 | success, guardrail asked |
| C8 | asked Q5 | states asked |
| C9 | asked Q5 | lifecycle asked |
| C10 | asked Q1 | appetite asked |
| C11 | settled | brief: frequency, cost, workaround |
| C12 | asked Q2 | scope asked |

## questions

### Q1 — How many weeks is getting every new order a final answer worth?

(targets: C10)

**When:** The intake states the appetite; the outline records it as the PM's own statement of worth before a shape is chosen. Nothing here is compared with any estimate.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | 4 weeks, as the intake states it | Matches the intake; forces a cut of what may flex rather than the goal | Leaves little room if the order store must be made durable first |
| **B** | 6 weeks | Room for the durable store and the race fix | Over the support lead's stated worth; delays other reliability work |

**Example to paste:** Appetite: 4 weeks. If the shape needs more, scope is cut, never the goal.

**Recommendation:** A — the support lead states 4 weeks and cutting scope, never the goal, is already the rule

**Rests on:** the intake states an appetite of 4 weeks [observed: intake § intake]; reliability gets most of engineering's capacity [observed: intake § Context, Reliability gets most of engineering's capacity this year.]

**Answer (owner):** A — 4 weeks, as the intake states it. If the work needs more, scope is cut (SCP-05 first), never the goal.

### Q2 — What does this item take on, what is out, and what waits?

(targets: C12)

**When:** The intake names in and out lists. It does not say what waits, and the tech risks show the first release may not fit every wish in 4 weeks.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Take the intake's four in-scope lines plus the 14-day notice to restaurants; nudging the restaurant while it waits may flex; the rest later | Meets every line of the goal; names what flexes | A restaurant nudge is not guaranteed in the first release |
| **B** | Take only Tiffin's cancel and the customer's status; leave support's console and the notice for later | Smallest first release | Support still cannot step in at dinner; breaks the 14-day notice promise (P4) |

**Example to paste:** In: a final answer for every order, Tiffin's cancel when the restaurant does not answer, a true status and message for the customer, support stepping in, restaurants told in advance. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking starts. Later: a review of repeat non-answering restaurants, a promised delivery time, sending the order to another restaurant.

**Recommendation:** A — every in-scope line serves the answer-in-10-minutes goal; only the nudge may flex

**Rests on:** Tiffin gives restaurants 14 days' notice [observed: intake § Context, Tiffin gives the partner 14 days' written notice before changing how orders reach the partner]; Who owns the tablet app and whether it can be changed, which decides the restaurant nudge (SCP-05) [assumed]

**Answer (owner):** A — as recommended: SCP-01 to SCP-06 in; SCP-05 (the nudge) may flex; out and later as listed.

### Q3 — Which shape gets every new order a final answer?

(targets: C1, C3)

**When:** The job is a final answer for every order by 10 minutes; the intake's wording suggests the console, but the job can be done several ways. The Tech Lead found the answer clock feasible only once a race between accept and cancel, the missing who-and-why record, the hours check and a durable store are dealt with (MAN-3360).

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Answer clock: deadline on every order, Tiffin cancels at 8 minutes, customer told, support sees and can answer | Meets the 10-minute line by itself, also at dinner; support effort falls | Needs the race, record, hours and durable-store risks closed; a wrong cancel hurts a restaurant |
| **B** | Support-led: no automatic cancel, console lists aging orders, support phones | Smallest change | Depends on 8 people at the busiest hour; does not meet 0.5% |
| **C** | Restaurant-side only: louder repeated alerts on the tablet | Fixes the cause for restaurants who miss alerts | Never answers for a restaurant that is away; may not be changeable by us |
| **D** | No build | No cost | The 2% and 2.5 per 100 stay; the dinner problem grows |

**Example to paste:** Shape: every new order carries an answer deadline; at the restaurant's 8 minutes with no answer Tiffin cancels it and tells the customer; support sees orders running out of time and can answer for the restaurant.

**Recommendation:** A — only A guarantees a final answer by 10 minutes without a person

**Rests on:** the restaurant has 8 minutes and Tiffin may cancel an unanswered order [observed: intake § Context, Tiffin may cancel an order the partner has not answered within a reasonable time]; accept and cancel can both succeed and a cancel is allowed after accept [observed: MAN-3360, tiffin-orders app/routes.py]; the order store is in memory [observed: MAN-3360]

**Answer (owner):** A — answer clock. B, C and D do not meet OBJ-01 alone; the risks from MAN-3360 are in scope of the PRD, not reasons to shrink the goal.

### Q4 — What may people see or receive that they did not enter, and what is kept?

(targets: C4)

**When:** The shape tells customers and restaurants about a cancel, shows support the orders, and keeps who changed an order and why. Each is a choice, so each can be accepted on its own.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept all four: the customer message, the restaurant's notice of a cancel, support's list, and the who-and-why record | Each is needed for OBJ-01 to OBJ-05 | Needs a customer contact channel that may not exist today |
| **B** | Accept the customer status and the who-and-why record; leave the message by phone or app push to later | Smaller change | Customer must open the app to learn the answer |
| **C** | Accept only the record and the support list | Smallest | Customer still not told; breaks the intent |

**Example to paste:** Accepted: the customer gets a service message (not marketing) when answered or cancelled; the restaurant sees that Tiffin cancelled its order; the order record keeps who changed the status and why, for 3 years.

**Recommendation:** A — customers must be told when there is an answer; a service message is not marketing

**Rests on:** a message about an order's answer is a service message [observed: intake § Context, A message telling the customer about their order's answer is a service message, not marketing.]; no code sends a customer message today [observed: MAN-3360]; order records keep status and reasons for 3 years [observed: intake § Context, order records are kept 3 years]

**Answer (owner):** A — accept all four; if no contact channel exists the app status is the minimum and the PRD decides the channel.

### Q5 — What are the order's states, who moves each, and which stages are in scope?

(targets: C8, C9)

**When:** The customer terms list waiting, accepted and declined. Tiffin cancelling an unanswered order is a final answer the brief names but gives no status. Today a restaurant reject and a Tiffin cancel both show as cancelled (MAN-3360).

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Add a fourth status, cancelled because the restaurant did not answer, shown to the customer apart from declined; stages create, change and dependency-lost in, retire out | Each status true when shown (C3); reasons recorded | A new status to build and tell restaurants about |
| **B** | Add the fourth status but keep dependency-lost (a tablet that is off) for a later phase | Smaller first release | A restaurant whose tablet is off still gets no clock |
| **C** | Show Tiffin's cancel as declined | No new status | Untrue to the customer; hides who answered |

**Example to paste:** States: waiting, accepted, declined, cancelled because the restaurant did not answer. Create, change and dependency lost are in; retire (after cooking starts) is out.

**Recommendation:** A — customer terms C3: each status true when shown

**Rests on:** each status is true when we show it [observed: intake § Context, each status is true when we show it]; there is no declined status in the code today [observed: MAN-3360]

**Answer (owner):** A — four states; create, change and dependency-lost in; retire out because anything after cooking starts is out of scope.

### Q6 — What counts as success, what must not get worse, and what would show the shape wrong?

(targets: C4, C6, C7)

**When:** The intake gives the goal and one number to protect. The outline needs a count, window and where it lands, a guardrail and a kill line with the wrong behaviour.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Those numbers | Straight from the intake plus two protections | The kill line is my number, to be tested at readiness |
| **B** | Success only; no kill line | Simple | No stop signal for a wrong cancel |

**Example to paste:** Success: under 0.5% of orders unanswered 10 minutes after placement and under 1 per 100 orders with a support contact about an unanswered order, by 31 March 2027, counted weekly from the order record. Guardrail: contribution at Rs 25 or more per order and accept rate not below 94%. Kill: any charged order shown as cancelled, or more than 1% unanswered at 10 minutes after four full weeks live.

**Recommendation:** A — a wrong cancel hurts customers and restaurants quietly, so it needs a stop line

**Rests on:** 2% unanswered today [observed: intake § Context, About 2% of orders are still unanswered 10 minutes after they were placed]; accept rate 94% [observed: intake § Context, The restaurant accept rate is 94%]; contribution Rs 25 floor [observed: intake § Context, contribution stays at Rs 25 or more per order]

**Answer (owner):** A — as recommended; the kill number (1% after four full weeks) is the owner's.

## manifest

```json
{
  "id": "INIT-TIF-005",
  "status": "complete",
  "read": [
    "brief",
    ".prayog/programme.json"
  ],
  "jobs": [
    {
      "name": "get-a-final-answer",
      "actor": "customer"
    }
  ],
  "objective": {
    "outcome": "A customer knows soon after ordering whether their food is coming, also at dinner time: every order has a final answer within 10 minutes of being placed.",
    "measure": "Share of orders still unanswered 10 minutes after placement, under 0.5% by 31 March 2027 (2% today), and support contacts about an unanswered order under 1 per 100 orders (2.5 today)",
    "must_hold": [
      {
        "id": "OBJ-01",
        "line": "Every order has a final answer (restaurant accept, restaurant reject, or Tiffin cancel) by 10 minutes after it was placed, given by the restaurant, by support or by Tiffin"
      },
      {
        "id": "OBJ-02",
        "line": "A customer is charged only for an order the restaurant accepted: a charged order never shows as cancelled and a cancelled order is never charged"
      },
      {
        "id": "OBJ-03",
        "line": "Every status shown to the customer is true when shown, and no delivery time is promised that cannot be kept"
      },
      {
        "id": "OBJ-04",
        "line": "Restaurants get 14 days' written notice before the handling changes, and a first unanswered order in a calendar week carries no penalty"
      },
      {
        "id": "OBJ-05",
        "line": "Every change of an order's status keeps who made it and why"
      },
      {
        "id": "OBJ-06",
        "line": "Contribution stays at Rs 25 or more per order"
      }
    ],
    "first_release_must": [
      "SCP-01",
      "SCP-02",
      "SCP-03",
      "SCP-04",
      "SCP-06"
    ],
    "may_flex": [
      "SCP-05"
    ],
    "serves": {
      "programme": "Tiffin's goal this year is reliability: every order gets an answer and arrives as promised, while contribution stays at Rs 25 or more per order.",
      "jobs": [
        "get-a-final-answer"
      ]
    }
  },
  "shapes": [
    {
      "name": "answer-clock",
      "jobs": [
        "get-a-final-answer"
      ],
      "verdict": "chosen",
      "q": "Q3",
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
      "name": "support-led",
      "jobs": [
        "get-a-final-answer"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "restaurant-alerts-only",
      "jobs": [
        "get-a-final-answer"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "no-build",
      "jobs": [],
      "verdict": "not-chosen"
    }
  ],
  "adjacent": [],
  "exposures": [
    {
      "what": "A message to the customer that their order was answered or cancelled",
      "who": "the customer, who did not ask for a message",
      "q": "Q4"
    },
    {
      "what": "A notice to the restaurant that Tiffin cancelled its unanswered order",
      "who": "restaurant staff",
      "q": "Q4"
    },
    {
      "what": "The list of orders running out of time, with their customers and restaurants",
      "who": "support staff on shift",
      "q": "Q4"
    }
  ],
  "data_flows": [
    {
      "data": "Who changed an order's status and why",
      "to": "the order record, in the store we run, kept 3 years",
      "who_can_see": "support and operations",
      "q": "Q4"
    },
    {
      "data": "Each order's placed time and final answer time",
      "to": "the weekly count of unanswered orders",
      "who_can_see": "product, support and operations",
      "q": "Q6"
    }
  ],
  "problem": {
    "frequency": "About 2% of orders (about 80 a day, mostly at dinner) are unanswered after 10 minutes; 2.5 per 100 orders bring a support contact about an unanswered order",
    "cost": "Customers wait without knowing and call; those contacts are 28% of all support contacts at about Rs 6 each per order; restaurants fear blame",
    "source": "03-goals-and-numbers.md and support's tally, last quarter, as the intake's context states",
    "evidence": "observed",
    "workaround": "Support spots the order in the console and phones the restaurant; at dinner they cannot keep up",
    "settled_by": "brief"
  },
  "why_now": {
    "trigger": "Year-end target of 31 March 2027 for under 0.5% unanswered and under 1 per 100 contacts; dinner volume (55% of orders) already outruns support's phoning",
    "settled_by": "brief"
  },
  "budget": {
    "weeks": 4,
    "by": "31 March 2027, the targets' year end",
    "q": "Q1"
  },
  "scope": {
    "intent": "A customer knows soon after ordering whether their food is coming, at dinner time too.",
    "q": "Q2",
    "in": [
      {
        "id": "SCP-01",
        "what": "Every new order has an answer deadline and ends with one final answer (accept, reject or Tiffin cancel) by 10 minutes after it was placed",
        "settled_by": "brief"
      },
      {
        "id": "SCP-02",
        "what": "When the restaurant has not answered in its 8 minutes, Tiffin cancels the order and records who did it and why",
        "settled_by": "brief"
      },
      {
        "id": "SCP-03",
        "what": "The customer sees a true status while waiting and is told when there is an answer, including a Tiffin cancel",
        "settled_by": "brief"
      },
      {
        "id": "SCP-04",
        "what": "Support sees orders running out of time, most urgent first, and can accept, reject or cancel for the restaurant",
        "settled_by": "brief"
      },
      {
        "id": "SCP-05",
        "what": "The restaurant is nudged while an order waits, before its 8 minutes run out",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-06",
        "what": "Restaurants are told 14 days before the new handling starts",
        "settled_by": "Q2"
      }
    ],
    "out": [
      {
        "what": "Payments and refunds",
        "why": "Nothing is charged before acceptance, so no money moves for an unanswered order",
        "settled_by": "brief"
      },
      {
        "what": "Choosing or assigning a courier",
        "why": "Not needed for an answer; the answer only decides whether a pickup happens",
        "settled_by": "brief"
      },
      {
        "what": "Menus and prices",
        "why": "Not part of getting an answer",
        "settled_by": "brief"
      },
      {
        "what": "Ratings",
        "why": "Not part of getting an answer",
        "settled_by": "brief"
      },
      {
        "what": "Anything after the restaurant starts cooking",
        "why": "The answer is final by then",
        "settled_by": "brief"
      }
    ],
    "later": [
      {
        "what": "A review of the listing of restaurants with repeated unanswered orders",
        "why": "A separate rule with the partner team; this item only keeps the record",
        "settled_by": "Q2"
      },
      {
        "what": "A promised delivery time shown to the customer",
        "why": "We do not promise a time we cannot keep",
        "settled_by": "Q2"
      },
      {
        "what": "Sending an unanswered order to another restaurant",
        "why": "A different job with its own customer promise",
        "settled_by": "Q2"
      }
    ]
  },
  "states": [
    {
      "name": "waiting",
      "meaning": "The restaurant has not answered yet; nothing is charged",
      "mover": "Entered when the order is placed; left by the restaurant, support or Tiffin's clock",
      "settled_by": "brief",
      "scope": [
        "SCP-01",
        "SCP-03"
      ]
    },
    {
      "name": "accepted",
      "meaning": "The restaurant said yes; the customer is charged",
      "mover": "The restaurant, or support for the restaurant",
      "settled_by": "brief",
      "scope": [
        "SCP-01",
        "SCP-04"
      ]
    },
    {
      "name": "declined",
      "meaning": "The restaurant said no; nothing is charged",
      "mover": "The restaurant, or support for the restaurant",
      "settled_by": "brief",
      "scope": [
        "SCP-01",
        "SCP-04"
      ]
    },
    {
      "name": "cancelled-no-answer",
      "meaning": "The restaurant did not answer in time and Tiffin cancelled; nothing is charged",
      "mover": "Tiffin's clock, or support",
      "settled_by": "Q5",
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
        "q": "Q5",
        "scp": [
          "SCP-01"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q5",
        "scp": [
          "SCP-02",
          "SCP-04"
        ]
      },
      "retire": {
        "scope": "out",
        "why": "What happens after cooking starts is out of scope",
        "q": "Q5"
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q5",
        "scp": [
          "SCP-02"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "Under 0.5% of orders unanswered 10 minutes after placement, counted weekly from the order record, by 31 March 2027",
      "q": "Q6"
    },
    {
      "for": "success",
      "value": "Under 1 support contact per 100 orders about an unanswered order, counted weekly by support's tally, by 31 March 2027",
      "q": "Q6"
    },
    {
      "for": "kill",
      "value": "Any charged order shown as cancelled, or more than 1% of orders unanswered at 10 minutes after four full weeks live",
      "behaviour": "Tiffin cancels an order the restaurant had accepted, so a customer is charged for a cancelled order; or cancels orders restaurants would have answered",
      "q": "Q6"
    },
    {
      "for": "guardrail",
      "value": "Contribution at Rs 25 or more per order, and the restaurant accept rate not below 94%, every month",
      "q": "Q6"
    }
  ],
  "assumptions": [
    {
      "fact": "Where the customer's charge fires, so a cancel can never follow a charge",
      "evidence": "none"
    },
    {
      "fact": "Who owns the tablet app and whether it can be changed, which decides the restaurant nudge (SCP-05)",
      "evidence": "none"
    },
    {
      "fact": "Whether a lost new-order event explains today's never-answered orders",
      "evidence": "none"
    },
    {
      "fact": "The format and time zone of each restaurant's opening and closing time, so no clock starts when the restaurant is closed",
      "evidence": "none"
    },
    {
      "fact": "A way to send the customer a message exists or can be built within the appetite; otherwise the app status is the minimum",
      "evidence": "assumed"
    },
    {
      "fact": "A restaurant that is nudged answers sooner than one that is not",
      "evidence": "assumed"
    }
  ],
  "parked": [],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q3"
    },
    "C2": {
      "verdict": "settled"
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
      "q": "Q1"
    },
    "C11": {
      "verdict": "settled"
    },
    "C12": {
      "verdict": "asked",
      "q": "Q2"
    }
  },
  "questions": [
    {
      "id": "Q1",
      "targets": [
        "C10"
      ],
      "question": "How many weeks is getting every new order a final answer worth?",
      "scenario": "The intake states the appetite; the outline records it as the PM's own statement of worth before a shape is chosen. Nothing here is compared with any estimate.",
      "example": "Appetite: 4 weeks. If the shape needs more, scope is cut, never the goal.",
      "options": [
        {
          "id": "A",
          "text": "4 weeks, as the intake states it",
          "pros": "Matches the intake; forces a cut of what may flex rather than the goal",
          "cons": "Leaves little room if the order store must be made durable first"
        },
        {
          "id": "B",
          "text": "6 weeks",
          "pros": "Room for the durable store and the race fix",
          "cons": "Over the support lead's stated worth; delays other reliability work"
        }
      ],
      "recommendation": "A — the support lead states 4 weeks and cutting scope, never the goal, is already the rule",
      "rests_on": "the intake states an appetite of 4 weeks [observed: intake § intake]; reliability gets most of engineering's capacity [observed: intake § Context, Reliability gets most of engineering's capacity this year.]",
      "answer": "A — 4 weeks, as the intake states it. If the work needs more, scope is cut (SCP-05 first), never the goal.",
      "answered_by": "owner"
    },
    {
      "id": "Q2",
      "targets": [
        "C12"
      ],
      "question": "What does this item take on, what is out, and what waits?",
      "scenario": "The intake names in and out lists. It does not say what waits, and the tech risks show the first release may not fit every wish in 4 weeks.",
      "example": "In: a final answer for every order, Tiffin's cancel when the restaurant does not answer, a true status and message for the customer, support stepping in, restaurants told in advance. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking starts. Later: a review of repeat non-answering restaurants, a promised delivery time, sending the order to another restaurant.",
      "options": [
        {
          "id": "A",
          "text": "Take the intake's four in-scope lines plus the 14-day notice to restaurants; nudging the restaurant while it waits may flex; the rest later",
          "pros": "Meets every line of the goal; names what flexes",
          "cons": "A restaurant nudge is not guaranteed in the first release"
        },
        {
          "id": "B",
          "text": "Take only Tiffin's cancel and the customer's status; leave support's console and the notice for later",
          "pros": "Smallest first release",
          "cons": "Support still cannot step in at dinner; breaks the 14-day notice promise (P4)"
        }
      ],
      "recommendation": "A — every in-scope line serves the answer-in-10-minutes goal; only the nudge may flex",
      "rests_on": "Tiffin gives restaurants 14 days' notice [observed: intake § Context, Tiffin gives the partner 14 days' written notice before changing how orders reach the partner]; Who owns the tablet app and whether it can be changed, which decides the restaurant nudge (SCP-05) [assumed]",
      "answer": "A — as recommended: SCP-01 to SCP-06 in; SCP-05 (the nudge) may flex; out and later as listed.",
      "answered_by": "owner"
    },
    {
      "id": "Q3",
      "targets": [
        "C1",
        "C3"
      ],
      "question": "Which shape gets every new order a final answer?",
      "scenario": "The job is a final answer for every order by 10 minutes; the intake's wording suggests the console, but the job can be done several ways. The Tech Lead found the answer clock feasible only once a race between accept and cancel, the missing who-and-why record, the hours check and a durable store are dealt with (MAN-3360).",
      "example": "Shape: every new order carries an answer deadline; at the restaurant's 8 minutes with no answer Tiffin cancels it and tells the customer; support sees orders running out of time and can answer for the restaurant.",
      "options": [
        {
          "id": "A",
          "text": "Answer clock: deadline on every order, Tiffin cancels at 8 minutes, customer told, support sees and can answer",
          "pros": "Meets the 10-minute line by itself, also at dinner; support effort falls",
          "cons": "Needs the race, record, hours and durable-store risks closed; a wrong cancel hurts a restaurant"
        },
        {
          "id": "B",
          "text": "Support-led: no automatic cancel, console lists aging orders, support phones",
          "pros": "Smallest change",
          "cons": "Depends on 8 people at the busiest hour; does not meet 0.5%"
        },
        {
          "id": "C",
          "text": "Restaurant-side only: louder repeated alerts on the tablet",
          "pros": "Fixes the cause for restaurants who miss alerts",
          "cons": "Never answers for a restaurant that is away; may not be changeable by us"
        },
        {
          "id": "D",
          "text": "No build",
          "pros": "No cost",
          "cons": "The 2% and 2.5 per 100 stay; the dinner problem grows"
        }
      ],
      "recommendation": "A — only A guarantees a final answer by 10 minutes without a person",
      "rests_on": "the restaurant has 8 minutes and Tiffin may cancel an unanswered order [observed: intake § Context, Tiffin may cancel an order the partner has not answered within a reasonable time]; accept and cancel can both succeed and a cancel is allowed after accept [observed: MAN-3360, tiffin-orders app/routes.py]; the order store is in memory [observed: MAN-3360]",
      "answer": "A — answer clock. B, C and D do not meet OBJ-01 alone; the risks from MAN-3360 are in scope of the PRD, not reasons to shrink the goal.",
      "answered_by": "owner"
    },
    {
      "id": "Q4",
      "targets": [
        "C4"
      ],
      "question": "What may people see or receive that they did not enter, and what is kept?",
      "scenario": "The shape tells customers and restaurants about a cancel, shows support the orders, and keeps who changed an order and why. Each is a choice, so each can be accepted on its own.",
      "example": "Accepted: the customer gets a service message (not marketing) when answered or cancelled; the restaurant sees that Tiffin cancelled its order; the order record keeps who changed the status and why, for 3 years.",
      "options": [
        {
          "id": "A",
          "text": "Accept all four: the customer message, the restaurant's notice of a cancel, support's list, and the who-and-why record",
          "pros": "Each is needed for OBJ-01 to OBJ-05",
          "cons": "Needs a customer contact channel that may not exist today"
        },
        {
          "id": "B",
          "text": "Accept the customer status and the who-and-why record; leave the message by phone or app push to later",
          "pros": "Smaller change",
          "cons": "Customer must open the app to learn the answer"
        },
        {
          "id": "C",
          "text": "Accept only the record and the support list",
          "pros": "Smallest",
          "cons": "Customer still not told; breaks the intent"
        }
      ],
      "recommendation": "A — customers must be told when there is an answer; a service message is not marketing",
      "rests_on": "a message about an order's answer is a service message [observed: intake § Context, A message telling the customer about their order's answer is a service message, not marketing.]; no code sends a customer message today [observed: MAN-3360]; order records keep status and reasons for 3 years [observed: intake § Context, order records are kept 3 years]",
      "answer": "A — accept all four; if no contact channel exists the app status is the minimum and the PRD decides the channel.",
      "answered_by": "owner"
    },
    {
      "id": "Q5",
      "targets": [
        "C8",
        "C9"
      ],
      "question": "What are the order's states, who moves each, and which stages are in scope?",
      "scenario": "The customer terms list waiting, accepted and declined. Tiffin cancelling an unanswered order is a final answer the brief names but gives no status. Today a restaurant reject and a Tiffin cancel both show as cancelled (MAN-3360).",
      "example": "States: waiting, accepted, declined, cancelled because the restaurant did not answer. Create, change and dependency lost are in; retire (after cooking starts) is out.",
      "options": [
        {
          "id": "A",
          "text": "Add a fourth status, cancelled because the restaurant did not answer, shown to the customer apart from declined; stages create, change and dependency-lost in, retire out",
          "pros": "Each status true when shown (C3); reasons recorded",
          "cons": "A new status to build and tell restaurants about"
        },
        {
          "id": "B",
          "text": "Add the fourth status but keep dependency-lost (a tablet that is off) for a later phase",
          "pros": "Smaller first release",
          "cons": "A restaurant whose tablet is off still gets no clock"
        },
        {
          "id": "C",
          "text": "Show Tiffin's cancel as declined",
          "pros": "No new status",
          "cons": "Untrue to the customer; hides who answered"
        }
      ],
      "recommendation": "A — customer terms C3: each status true when shown",
      "rests_on": "each status is true when we show it [observed: intake § Context, each status is true when we show it]; there is no declined status in the code today [observed: MAN-3360]",
      "answer": "A — four states; create, change and dependency-lost in; retire out because anything after cooking starts is out of scope.",
      "answered_by": "owner"
    },
    {
      "id": "Q6",
      "targets": [
        "C4",
        "C6",
        "C7"
      ],
      "question": "What counts as success, what must not get worse, and what would show the shape wrong?",
      "scenario": "The intake gives the goal and one number to protect. The outline needs a count, window and where it lands, a guardrail and a kill line with the wrong behaviour.",
      "example": "Success: under 0.5% of orders unanswered 10 minutes after placement and under 1 per 100 orders with a support contact about an unanswered order, by 31 March 2027, counted weekly from the order record. Guardrail: contribution at Rs 25 or more per order and accept rate not below 94%. Kill: any charged order shown as cancelled, or more than 1% unanswered at 10 minutes after four full weeks live.",
      "options": [
        {
          "id": "A",
          "text": "Those numbers",
          "pros": "Straight from the intake plus two protections",
          "cons": "The kill line is my number, to be tested at readiness"
        },
        {
          "id": "B",
          "text": "Success only; no kill line",
          "pros": "Simple",
          "cons": "No stop signal for a wrong cancel"
        }
      ],
      "recommendation": "A — a wrong cancel hurts customers and restaurants quietly, so it needs a stop line",
      "rests_on": "2% unanswered today [observed: intake § Context, About 2% of orders are still unanswered 10 minutes after they were placed]; accept rate 94% [observed: intake § Context, The restaurant accept rate is 94%]; contribution Rs 25 floor [observed: intake § Context, contribution stays at Rs 25 or more per order]",
      "answer": "A — as recommended; the kill number (1% after four full weeks) is the owner's.",
      "answered_by": "owner"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
