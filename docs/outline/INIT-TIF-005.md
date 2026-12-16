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

# INIT-TIF-005 — Every order gets a clear yes or no quickly

## job

Job (confirmed at Q1): every new order reaches a clear accepted-or-declined answer within a stated time, so the waiting customer knows whether their food is coming without calling support; an order the restaurant never answers also ends in a clear outcome. The brief's tablet-plus-phoning is today's workaround, one way to do the job. Shapes considered (priced in repos, Q2; chosen at Q4): restaurant nudge, deadline only, support queue only, deadline + customer status + support step-in (chosen), everything incl. tablet, no-build.

Problem evidence (Q1): frequency and cost are not counted; the only source is the support lead's account (assumed). People today: support spots unanswered orders in the console and phones the restaurant, which fails at dinner time. A weekly count is parked to the PRD gate.

## actors

The waiting customer (benefits), the restaurant's staff (acted on: an order is decided without them, Q5), and support (sees waiting orders, accepts or cancels, wave 2). A restaurant answering just after the deadline is left out by the brief; a late accept on a decided order is refused with a message that says so (Q5).

## outcome

A customer knows soon after ordering whether their food is coming, at dinner time too. Wave 1 (orders, customer app): every order is decided by a deadline and the customer is told while waiting and at the outcome. Wave 2 (console): support sees waiting orders and can accept or cancel them.

## why-now

Trigger: the dinner-time peak, when support cannot keep up (Q1). If nothing ships: harm high to waiting customers, who still cannot tell whether food is coming and must phone.

## kill-assumption

Fails if more than 10% of deadline declines are followed by a late accept attempt from the restaurant in 4 weeks (Q7). Wrong behaviour of the shape: it declines food restaurants were about to make. Main claim (silent restaurants are common at dinner) is assumed, not observed. Checkable fact: late accept attempts are visible to the orders service; parked to the PRD gate through the assumptions below.

## states

Order states (Q6): waiting (placed, no answer), accepted, declined (source recorded: restaurant, deadline or support; final in wave 1). The restaurant, the deadline and support move it. Lifecycle: create in, change in (support, wave 2), retire out (a decided answer is final), dependency-lost in (a silent restaurant is decided at the deadline). Entries are in the manifest.

## budget

3 repos (tiffin-orders, tiffin-customer-app, tiffin-console), 2 waves (Q2). The restaurant tablet is not touched.

## scope

Intent: a customer knows soon after ordering whether their food is coming, at dinner time too. In: SCP-01, SCP-02, SCP-03 (manifest). Out: payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts, tablet changes. Later: tablet reminders. Fit: fits (Q3).

## non-goals

Payments and refunds (if the PRD finds refund work is needed, the PM names who handles it), courier choice, menus and prices, ratings, anything after the restaurant starts cooking, and changes to the restaurant tablet.

## success-measure

Outcome for the customer (Q7): at least 95% of new orders reach accepted or declined within 5 minutes of being placed, and no more than 15% of placed orders end in a deadline auto-decline, over the 4 weeks after wave 1 and again for dinner hours alone. Counted from the order record (decision source and time, Q5), so no new data flow beyond the one accepted at Q5. Guardrail: the accepted share of placed orders falls no more than 5 points below baseline in the same window. The numbers are proposals, not evidence.

## assumptions

Every unobserved fact the questions rested on is listed in the manifest `assumptions`, among them: the order service can record a timed outcome without the tablet; late accept attempts are visible to the orders service; the baseline acceptance rate is obtainable; the 5 minutes and the 15%, 10% and 5-point limits are proposals. The parked baseline count (support lead, by the PRD gate) is in `parked`.

## adjacent

None. `docs/prd/` holds no live PRD and no in-flight candidate, so no line is touched (C5 settled).

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q4 | one job; the brief's tablet and phoning is today's workaround |
| C2 | asked Q1 | trigger: dinner-time peak |
| C3 | asked Q4 | six shapes incl. no-build |
| C4 | asked Q5 | E1, E2 and D1 accepted |
| C5 | settled | no live PRD |
| C6 | asked Q7 | kill threshold and behaviour |
| C7 | asked Q7 | success and guardrail |
| C8 | asked Q6 | three states |
| C9 | asked Q6 | stages in, in, out, in |
| C10 | asked Q2 | 3 repos, 2 waves |
| C11 | asked Q1 | assumed; baseline parked |
| C12 | asked Q3 | fits |

## questions

Q1 (C11, C2) answered B, fallback A. Q2 (C10) answered B. Q3 (C12) answered A. Q4 (C1, C3) answered A. Q5 (C4) answered B. Q6 (C8, C9) answered A. Q7 (C6, C7) answered A with a change: success also bounds the deadline-decline share at 15%. Full bodies and the answers, quoted, are in the manifest; all answered by the Product Lead acting for the product manager, so the decision packet puts them to the owner.

## manifest

```json
{
  "id": "INIT-TIF-005",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "clear-answer-for-every-order",
      "actor": "waiting customer"
    }
  ],
  "shapes": [
    {
      "name": "restaurant-nudge",
      "jobs": [
        "clear-answer-for-every-order"
      ],
      "repos": [
        "tiffin-restaurants",
        "tiffin-orders"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "deadline-only",
      "jobs": [
        "clear-answer-for-every-order"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "support-queue-only",
      "jobs": [
        "clear-answer-for-every-order"
      ],
      "repos": [
        "tiffin-console"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "deadline-status-and-support-step-in",
      "jobs": [
        "clear-answer-for-every-order"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-customer-app",
        "tiffin-console"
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
      "name": "everything-incl-tablet",
      "jobs": [
        "clear-answer-for-every-order"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-customer-app",
        "tiffin-console",
        "tiffin-restaurants"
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
      "what": "the customer sees a decline the restaurant never entered (neutral wording, no cause)",
      "who": "the customer",
      "q": "Q5"
    },
    {
      "what": "restaurant staff find an order decided without them",
      "who": "restaurant staff",
      "q": "Q5"
    }
  ],
  "data_flows": [
    {
      "data": "who decided the order (restaurant, deadline, support) and when",
      "to": "server-store",
      "who_can_see": "support and the restaurant",
      "q": "Q5"
    }
  ],
  "problem": {
    "frequency": "not counted; support cannot keep up at dinner",
    "cost": "customers wait and phone support; support phones restaurants one by one",
    "source": "the support lead's account in the brief; weekly count parked to the PRD gate",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "the dinner-time peak, when support cannot keep up",
    "settled_by": "Q1"
  },
  "budget": {
    "repos": 3,
    "waves": 2,
    "q": "Q2"
  },
  "scope": {
    "intent": "A customer knows soon after ordering whether their food is coming, at dinner time too.",
    "fit": "fits",
    "q": "Q3",
    "in": [
      {
        "id": "SCP-01",
        "what": "every new order reaches a decided outcome (accepted or declined) within a stated time, including when the restaurant never answers",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-02",
        "what": "the customer is told while waiting and when the outcome is known",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-03",
        "what": "support sees orders still waiting for an answer and can accept or cancel them from the console",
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
        "what": "courier choice",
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
      },
      {
        "what": "changes to the restaurant tablet",
        "why": "outside the 3-repo budget and not needed for a guaranteed answer",
        "settled_by": "Q3"
      }
    ],
    "later": [
      {
        "what": "tablet reminders so restaurants answer sooner",
        "why": "needs a 4th repo; revisit once the share of deadline declines is measured",
        "settled_by": "Q3"
      }
    ]
  },
  "states": [
    {
      "name": "waiting",
      "meaning": "placed, no answer yet",
      "mover": "the customer placing the order moves it in; the restaurant, the deadline or support moves it out",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant, or support, said yes",
      "mover": "the restaurant or support",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-03"
      ]
    },
    {
      "name": "declined",
      "meaning": "a clear no, with the source recorded (restaurant, deadline or support); final in wave 1",
      "mover": "the restaurant, the deadline (system) or support",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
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
          "SCP-03"
        ]
      },
      "retire": {
        "scope": "out",
        "why": "a decided answer is final; a revive path waits for the measured wrongful-decline rate",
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
      "value": "at least 95% of new orders reach accepted or declined within 5 minutes of being placed, over the 4 weeks after wave 1 and for dinner hours alone",
      "q": "Q7"
    },
    {
      "for": "success",
      "value": "no more than 15% of placed orders end in a deadline auto-decline, same window",
      "q": "Q7"
    },
    {
      "for": "kill",
      "value": "more than 10% of deadline declines followed by a late accept attempt from the restaurant in 4 weeks",
      "behaviour": "declines food restaurants were about to make",
      "q": "Q7"
    },
    {
      "for": "guardrail",
      "value": "accepted share of placed orders falls no more than 5 points below baseline in the same window",
      "q": "Q7"
    }
  ],
  "assumptions": [
    {
      "fact": "the console can count unanswered orders",
      "evidence": "assumed"
    },
    {
      "fact": "unanswered orders are frequent enough to matter",
      "evidence": "assumed"
    },
    {
      "fact": "a restaurant can answer just after the deadline",
      "evidence": "assumed"
    },
    {
      "fact": "the tablet may still show an order after it is declined",
      "evidence": "assumed"
    },
    {
      "fact": "the order service can record a timed outcome without touching the tablet",
      "evidence": "assumed"
    },
    {
      "fact": "declined orders cost fewer sales than waiting orders",
      "evidence": "assumed"
    },
    {
      "fact": "a declined or unanswered order needs no refund work in this item",
      "evidence": "assumed"
    },
    {
      "fact": "wrongful declines are rare enough to live without reversal in wave 1",
      "evidence": "assumed"
    },
    {
      "fact": "5 minutes is quick enough for a customer yet long enough for a busy kitchen",
      "evidence": "assumed"
    },
    {
      "fact": "the baseline acceptance rate is obtainable",
      "evidence": "assumed"
    },
    {
      "fact": "late accept attempts are visible to the orders service",
      "evidence": "assumed"
    },
    {
      "fact": "the 15%, 10% and 5-point limits are proposals, not evidence",
      "evidence": "assumed"
    },
    {
      "fact": "frequency and cost of unanswered or late orders (support lead's account only, no counts)",
      "evidence": "assumed",
      "of": "problem"
    }
  ],
  "parked": [
    {
      "check": "C11",
      "fact": "weekly count of unanswered or late orders and support calls (baseline)",
      "who": "support lead",
      "by": "prd gate",
      "if_no": "fall back to measuring the baseline during grounding; if the count is tiny, re-scope or stop at the gate"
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
      "q": "Q2"
    },
    "C11": {
      "verdict": "asked",
      "q": "Q1"
    },
    "C12": {
      "verdict": "asked",
      "q": "Q3"
    },
    "C5": {
      "verdict": "settled"
    }
  },
  "questions": [
    {
      "id": "Q1",
      "checks": [
        "C11",
        "C2"
      ],
      "question": "How do we record the problem's evidence and the reason to do this now?",
      "scenario": "The brief has no count of unanswered or late orders and no date; the outline needs frequency, cost, source and a trigger.",
      "example": "Customers wait for a restaurant's answer with no way to know if their food is coming; some restaurants answer late or never, and support phones them one by one, which fails at dinner peak. Frequency and cost are not yet counted (assumed, per the support lead); the trigger is the dinner-time peak, and if nothing ships customers keep calling support and some abandon the wait.",
      "options": [
        {
          "id": "A",
          "text": "Record the problem as assumed (support lead's account); trigger = dinner-time peak; harm high; the PRD measures a baseline in grounding",
          "pros": "Moves on today; honest about evidence",
          "cons": "Success threshold rests on a guessed baseline until measured"
        },
        {
          "id": "B",
          "text": "Park the numbers: the support lead gives a weekly count of unanswered or late orders and calls made by the PRD gate; if tiny, re-scope or stop",
          "pros": "Real baseline before the PRD is signed",
          "cons": "Can delay the PRD if support has no count"
        },
        {
          "id": "C",
          "text": "Go on with no trigger and low harm",
          "pros": "Fewest strings",
          "cons": "Understates a dinner-time problem"
        }
      ],
      "recommendation": "B \u2014 a success number that could fail needs a real baseline; A is the fallback if no count exists",
      "rests_on": "support lead sees unanswered orders in the console [observed: brief]; the console can count unanswered orders [assumed]; unanswered orders are frequent enough to matter [assumed]",
      "answer": "B, with A as the fallback. Job rewrite confirmed, plus: an order the restaurant never answers must also end in a clear outcome within the stated time. Frequency and cost stay assumed (only the support lead's account); trigger is the dinner-time peak, harm high. The support lead gives the weekly count of unanswered or late orders and support calls by the PRD gate; if no count exists, fall back to A and measure the baseline during grounding. If the count is tiny, flag for re-scope or stop at the gate. Option C rejected.",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C10"
      ],
      "question": "How big may this item get, in repos and waves, before any shape is chosen?",
      "scenario": "Six service repos in the catalogue; candidate shapes priced from catalogue descriptions: restaurant nudge (orders, restaurants), answer deadline (orders, customer-app), support queue only (console), deadline + customer status + support step-in (orders, customer-app, console), everything (adds restaurants), no-build.",
      "example": "Budget: 3 repos (orders, customer app, console) in 2 waves, set by the product manager before a shape was chosen; the restaurant tablet is not touched.",
      "options": [
        {
          "id": "A",
          "text": "2 repos, 1 wave",
          "pros": "Smallest",
          "cons": "Cannot cover support stepping in from the console"
        },
        {
          "id": "B",
          "text": "3 repos (orders, customer-app, console), 2 waves",
          "pros": "Covers all four in-scope items; wave 1 ships alone",
          "cons": "More than the minimum; tablet left alone"
        },
        {
          "id": "C",
          "text": "4 repos (adds restaurants), 2 waves",
          "pros": "Tablet reminders cut late answers at the source",
          "cons": "Largest; not needed for a guaranteed answer"
        }
      ],
      "recommendation": "B \u2014 the smallest budget that covers all four in-scope items",
      "rests_on": "the brief's four in-scope items [observed: brief]; the repo descriptions [observed: config/service-catalog-drivestream-lab.yaml]; the order service can record a timed outcome without touching the tablet [assumed]",
      "answer": "B \u2014 3 repos (tiffin-orders, tiffin-customer-app, tiffin-console), 2 waves. Wave 1 is the deadline outcome plus customer status; wave 2 is the console view and override. The tablet repo returns as a budget change if the order-service assumption fails.",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C12"
      ],
      "question": "Do these in, out and later items fit the budget of 3 repos and 2 waves?",
      "scenario": "The tablet exclusion follows from Q2; a declined or unanswered paid order touches refunds, which the brief puts out.",
      "example": "Scope: in \u2014 SCP-01 every new order gets a decided outcome within a stated time, including silence; SCP-02 the customer is told while waiting and on the outcome; SCP-03 support sees waiting orders and can accept or cancel. Out \u2014 payments/refunds, courier choice, menus/prices, ratings, anything after cooking starts, tablet changes. Later \u2014 tablet reminders. Fits the 3-repo, 2-wave budget.",
      "options": [
        {
          "id": "A",
          "text": "Fits: all three items in 2 waves (wave 1 SCP-01 + SCP-02; wave 2 SCP-03); tablet reminders later",
          "pros": "Covers every in-scope item; wave 1 stands alone",
          "cons": "Dinner-time support stays manual until wave 2"
        },
        {
          "id": "B",
          "text": "Phased: wave 1 only; SCP-03 later",
          "pros": "Smallest and fastest to the customer",
          "cons": "Drops an item the brief names in scope"
        },
        {
          "id": "C",
          "text": "Budget raised to 4 repos: A plus tablet reminders now",
          "pros": "Cuts late answers at the source",
          "cons": "Raises Q2's budget; tablet not needed"
        }
      ],
      "recommendation": "A \u2014 covers the brief's four in-scope items inside the budget; wave 1 stands alone",
      "rests_on": "the brief's in and out lists [observed: brief]; the budget [observed: Q2]; the order service can record a timed outcome without touching the tablet [assumed]; a declined or unanswered order needs no refund work in this item [assumed]",
      "answer": "A \u2014 in: SCP-01, SCP-02, SCP-03; out: payments and refunds, courier choice, menus and prices, ratings, anything after cooking starts, tablet changes; later: tablet reminders to restaurants (needs a 4th repo). If the PRD finds refund work is needed, the PM names who handles it.",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which shape do we choose, inside the 3-repo, 2-wave budget?",
      "scenario": "One job (the waiting customer's answer) with support as a supporting actor, so no bundle. The open choice is what happens to an order the restaurant never answers.",
      "example": "Chosen shape: an order the restaurant does not answer within a set time is declined automatically, and the customer is told while waiting and when the outcome is known (wave 1); support can then see waiting orders and accept or cancel them from the console (wave 2). Not chosen: support-first window, support queue only, no-build.",
      "options": [
        {
          "id": "A",
          "text": "Deadline auto-decline + customer status (wave 1), then support step-in (wave 2)",
          "pros": "Every order ends with a clear answer even at dinner peak; wave 1 stands alone",
          "cons": "A restaurant about to accept loses the order"
        },
        {
          "id": "B",
          "text": "Silence goes to a support queue for a window first; auto-decline only if support has not acted",
          "pros": "Fewer wrongful declines",
          "cons": "Relies on support at the peak where it cannot keep up; longer wait"
        },
        {
          "id": "C",
          "text": "Support queue only in the console (1 repo)",
          "pros": "Cheapest; no automatic decisions",
          "cons": "Still depends on phoning at dinner peak; customer gets no answer on their own"
        },
        {
          "id": "D",
          "text": "No-build: support keeps phoning",
          "pros": "No cost",
          "cons": "The problem stays"
        }
      ],
      "recommendation": "A \u2014 only a time-bound automatic outcome gives every order an answer when support is saturated",
      "rests_on": "support cannot keep up at dinner [observed: brief]; the order service can record a timed outcome without touching the tablet [assumed]; declined orders cost fewer sales than waiting orders [assumed]",
      "answer": "A \u2014 an order the restaurant does not answer by a deadline is declined automatically and the customer is told while waiting and at the outcome (wave 1); support sees waiting orders and can accept or cancel (wave 2). The deadline length is not yet set (see Q7).",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C4"
      ],
      "question": "Which of the things people see or receive without entering them do we accept (E1, E2, D1)?",
      "scenario": "E1 the customer sees a decline the restaurant never entered; E2 restaurant staff find an order decided without them while the tablet is untouched; D1 the order records who decided it (restaurant, deadline, support) and when. Left out by the brief: the restaurant, and a restaurant answering just after the deadline.",
      "example": "Exposures: the customer sees a decline the restaurant did not enter (neutral wording, no cause); restaurant staff see an order decided without them; the order records who decided it and when (restaurant, deadline, support). Accepted by the product manager.",
      "options": [
        {
          "id": "A",
          "text": "Accept E1, E2, D1; customer told plainly the restaurant did not answer in time",
          "pros": "Honest and clear",
          "cons": "Blames restaurants who may have had a tablet fault"
        },
        {
          "id": "B",
          "text": "Accept E1, E2, D1; customer wording neutral with no cause; source visible to support and the restaurant only",
          "pros": "Fair to restaurants; customer still gets a clear no",
          "cons": "Customer does not learn why; support explains on a call"
        },
        {
          "id": "C",
          "text": "Accept E1 (neutral) and D1; reject E2 (restaurant told nothing; late accept refused)",
          "pros": "Avoids touching the tablet",
          "cons": "Staff may keep working a declined order"
        }
      ],
      "recommendation": "B \u2014 clear no for the customer without blaming restaurants for a silence that may be a tablet fault",
      "rests_on": "the tablet shows orders and stays untouched [observed: Q2, catalogue]; the tablet may still show an order after it is declined [assumed]; a restaurant can answer just after the deadline [assumed]",
      "answer": "B \u2014 E1, E2 and D1 accepted; customer wording neutral (\"this order could not be accepted\"), no cause. Conditions: (1) a late accept on an already-declined or cancelled order must be refused, with a refusal that says so, on the orders-service side; (2) the restaurant can see D1, including \"declined at deadline\"; (3) support's \"why\" comes from D1 only. Unknown, so assumed: how often a late answer arrives and how often silence is a tablet fault; whether support is told of a late accept attempt is not decided.",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "Which states does the order have around the answer, who moves it, and which lifecycle stages are in or out?",
      "scenario": "The brief names accept, reject and cancel but no state names, and is silent on reversing an automatic decline and on customer cancel while waiting.",
      "example": "States: waiting (placed, no answer), accepted, declined (a clear no; source recorded: restaurant, deadline or support). Moved by the restaurant, the deadline, and support. Lifecycle: create in, change in (support accepts or cancels), retire out (a decided answer is final), dependency lost in (a silent restaurant is decided at the deadline).",
      "options": [
        {
          "id": "A",
          "text": "Three states; one declined state with source recorded; support accepts or cancels a waiting order, cannot revive a declined one; no customer cancel while waiting",
          "pros": "Simplest; one clear no; late accept refused",
          "cons": "A wrongful decline cannot be undone; the customer reorders"
        },
        {
          "id": "B",
          "text": "Deadline decline is its own timed-out state; support may revive within a window",
          "pros": "Recovers wrongful declines",
          "cons": "More states and another number; customer sees declined flip"
        },
        {
          "id": "C",
          "text": "As A plus customer cancel while waiting",
          "pros": "Customer not stuck",
          "cons": "Adds an action the brief does not ask for"
        }
      ],
      "recommendation": "A \u2014 one clear answer and a small wave 1; a revive path can be added later",
      "rests_on": "the brief names accept, reject and cancel [observed: brief, catalogue]; support can accept or cancel today [observed: catalogue console description]; the order service can record a timed outcome without touching the tablet [assumed]; wrongful declines are rare enough to live without reversal in wave 1 [assumed]",
      "answer": "A \u2014 states waiting, accepted, declined (source recorded); support can accept or cancel a waiting order but cannot revive a declined one; the customer cannot cancel while waiting. Lifecycle: create in, change in (wave 2), retire out, dependency-lost in. Look at the measured count of deadline declines after wave 1 before deciding on a revive path.",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C6",
        "C7"
      ],
      "question": "What numbers decide whether this worked, whether to stop it, and what must not get worse?",
      "scenario": "The brief gives no numbers and no deadline; Q1 parked the baseline. A success number that holds by construction (auto-decline guarantees an outcome) could not fail, so success also bounds how many orders end in a deadline decline.",
      "example": "Success (both, over the 4 weeks after wave 1 and again for dinner hours alone): at least 95% of new orders reach accepted or declined within 5 minutes of being placed, and no more than 15% of placed orders end in a deadline auto-decline. Kill: more than 10% of deadline declines followed by a late accept attempt from the restaurant. Guardrail: the accepted share of placed orders falls no more than 5 points below baseline.",
      "options": [
        {
          "id": "A",
          "text": "5-minute deadline with success, kill and guardrail as in the example",
          "pros": "Can fail; uses data the order already records",
          "cons": "The 5 minutes and the limits are proposals"
        },
        {
          "id": "B",
          "text": "As A with a 10-minute deadline",
          "pros": "Fewer wrongful declines",
          "cons": "Weaker against quickly"
        },
        {
          "id": "C",
          "text": "Use your number: the owner sets the deadline and limits",
          "pros": "The owner's call",
          "cons": "Delays the outline if left open"
        }
      ],
      "recommendation": "A \u2014 concrete enough to be wrong; kill measures the real harm to restaurants",
      "rests_on": "the shape declines silent orders at a deadline [observed: Q4]; the order record keeps decision source and time [observed: Q5]; 5 minutes is quick enough for a customer yet long enough for a busy kitchen [assumed]; the baseline acceptance rate is obtainable [assumed]; late accept attempts are visible to the orders service [assumed]; the 15%, 10% and 5-point limits are proposals, not evidence [assumed]",
      "answer": "A with one change: success needs both (a) at least 95% of new orders reach accepted or declined within 5 minutes of being placed and (b) no more than 15% of placed orders end in a deadline auto-decline (source on the order record), over the 4 weeks after wave 1 and again for dinner hours alone. Kill: more than 10% of deadline declines followed by a late accept attempt from the restaurant in those 4 weeks; stop or rework. Guardrail: accepted share of placed orders falls no more than 5 points below baseline in the same window. The numbers are proposals; the PRD gate must confirm late accept attempts are visible.",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
