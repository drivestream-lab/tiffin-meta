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

**Problem evidence (C11).** The owner has declared figures from the support lead's 1 to 10 Dec 2026 window: about 20% of dinner-time orders unanswered, about 30% after 10 minutes, about INR 120 per contact. The support lead's data file is not yet in a repo, so the status stays `assumed`. Support cost per call and calls per night are not measured. Today support spots unanswered orders in the console and phones the restaurant; "At dinner time we can't keep up." (Q1).

**Shapes considered (C3).** cancel-on-silence (chosen, Q4; 1 repo, tiffin-orders); auto-reject with new words in the app (3 repos, reversible later); console-first (1 repo, still a person per order at dinner time); full (5 repos, over budget); no-build (more support staff; cost every night, does not scale).

## actors

The customer (learns the outcome); restaurant staff (answer, or the order is cancelled on silence and leaves their tablet); support staff (can still accept or cancel from the console as today; reopening a silence-cancelled order is Later). Left out by the brief and named here: restaurant staff see the order leave the tablet (E2, Q6).

## outcome

The customer sees waiting, then a clear yes (accepted) or no (cancelled) soon after ordering. Every new order reaches accepted or cancelled within the response deadline (5 minutes, a setting). The customer is told only what today's app tells them (Q3).

## why-now

The PM names the trigger (Q2): the support lead's count for 1 to 10 Dec 2026, about 20% of dinner-time orders unanswered (about 30% after 10 minutes), which support cannot phone through at dinner time. No ship-by date exists (owner, packet Q11.2). If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support. The Product Lead confirms the trigger at the PRD gate.

## non-goals

Payments and refunds, including any customer text that promises money safety or a 7-day refund (no such text until a payment owner is named and the Legal Adviser writes the wording, Q5); a customer cancel (none exists in the app, Q6); choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking. This item does not relieve support's dinner-time console load and does not meet the brief's "support stepping in from the console": reopen, restaurant reminders and the console queue are Later (Q3, Q5).

## adjacent

None. No live PRD exists in docs/prd, so no line is touched (C5).

## kill-assumption

Fails if silence-cancels rise more than 10 points above the measured dinner-time baseline for 2 weeks (placeholder, proposed, untested; Q7). Wrong behaviour of the shape: it cancels orders restaurants would have made, so customers lose food they wanted. The main claim of the brief, that restaurants often stay silent, is `assumed` (Q1). A second bet, that a bare "cancelled" is enough, fails if more than 30% of silence-cancelled orders are followed by a customer contact in 4 weeks (Q9).

## success-measure

Customer contacts asking whether their order will be made, per 100 dinner-time orders, fall against baseline (50% proposed, untested; the support lead sets the target at the PRD gate), within 4 weeks of the switch being on, counted in support's contact log. Fallback if there is no reason tag: support tags contacts by hand for a sample period, or total dinner-time contacts per 100 orders. Guardrail: restaurant acceptance share no more than 5 points below baseline; no more than 10% of silence-cancelled orders answered within 10 minutes after the deadline (weak, likely near zero; placeholders until the baseline arrives). Success does not see orders with no support contact. If the baseline is late the PM does not sign on placeholders alone.

## states

awaiting-answer, accepted, cancelled; silence is the cancelled status with the reason, time and any late answer kept on the order (Q4). Support reopen is Later. Stages: create in, change in, retire n/a (the order ends at cooking), dependency-lost in (an offline tablet is treated as silence).

## budget

1 repo (tiffin-orders), 1 wave (Q3). The durable storage, scheduler and atomic claim are new work inside tiffin-orders; if they do not fit one wave, or a second repo is needed, it returns to the Product Lead as a scope change.

## scope

Intent: a customer learns quickly whether the restaurant will make their order. In: SCP-01, SCP-02. Out: the brief's out-of-scope list, plus a customer cancel (Q6) and any money words (Q5). Later: wait-time and next-step words, support reopen, restaurant reminders, console queue. Fit: phased (Q3); the first phase ships on its own and gives every order an answer.

## assumptions

Carried into the PRD: the support lead's figure is declared, not on file; trigger accepted by the Product Lead; the new work fits one wave and the instance count of tiffin-orders is unknown; ASM-35 and ASM-36 (a bare "cancelled" is enough); the Legal Adviser's check that the cancelled line promises no refund (ASM-25); no payment owner named (ASM-30); offline-tablet reporting; support log reason tag; the baseline at 5 minutes; D1 holds no personal data beyond the order. Parked for the Product Lead before the PRD signs: the switch has no payment gate (Q5), which touches a customer's money.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q3 | one job, one actor; shape chosen on the job |
| C2 | asked Q2 | PM names the support lead's 1 to 10 Dec 2026 count as trigger |
| C3 | asked Q3 | cancel-on-silence, auto-reject with words, console-first, full, no-build |
| C4 | asked Q4 | E1, E2, D1; money: no gate, no money words (Q5) |
| C5 | asked Q6 | no live PRD; a customer cancel does not exist in the app |
| C6 | asked Q7 | kill: 10 points above the measured baseline for 2 weeks |
| C7 | asked Q8 | contacts per 100 orders; guardrails |
| C8 | asked Q4 | silence cancels; late answer changes nothing |
| C9 | asked Q4 | stages in, in, n/a, in |
| C10 | asked Q3 | 1 repo, 1 wave |
| C11 | asked Q1 | assumed, owner's figure, data file due |
| C12 | asked Q3 | phased; words Later (Q3) |

## questions

Q1 to Q9 are recorded in the manifest with options, recommendation and the answer. Q1, Q2, Q4, Q8 and Q9 are the Product Lead's, acting for the PM (the decision packet puts them to the owner). Q2 is the PM's naming of the trigger the owner asked for (packet Q24 B), put back to the owner. Q3, Q5, Q6 and Q7 are the owner's answers on the round 7 send-back cards (MAN-2513): shape A, payment C, no customer cancel A, kill threshold A. Q3, Q4, Q6 and Q9 carry readiness answers with `carried_from`. The earlier 3-repo budget, the 20% kill line, new words in the app, Q2 B's payment dependency and the customer cancel are replaced. Q2's trigger is named by the PM in `why-now`.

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
      "name": "cancel-on-silence",
      "jobs": [
        "customer-learns-yes-or-no"
      ],
      "repos": [
        "tiffin-orders"
      ],
      "verdict": "chosen",
      "q": "Q3",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "auto-reject-with-app-words",
      "jobs": [
        "customer-learns-yes-or-no"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-common",
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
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
      "what": "customer sees today's waiting, accepted and cancelled lines, told nothing new (E1)",
      "who": "customer",
      "q": "Q4"
    },
    {
      "what": "restaurant staff see the order leave the tablet when it is cancelled (E2)",
      "who": "restaurant staff",
      "q": "Q4"
    }
  ],
  "data_flows": [
    {
      "data": "silence reason, time and any late answer kept on the order (D1)",
      "to": "server-store",
      "who_can_see": "orders service",
      "q": "Q4"
    }
  ],
  "problem": {
    "frequency": "about 20% of dinner-time orders unanswered today and about 30% after 10 minutes, 1 to 10 Dec 2026 (owner's declared figures from the support lead; data file not in a repo)",
    "cost": "customer waits without knowing and phones support; support phones the restaurant and cannot keep up at dinner time",
    "source": "support lead's brief and the owner's declared figure; no data file on record",
    "evidence": "assumed",
    "workaround": "support spots unanswered orders in the console and phones the restaurant",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "the support lead's count for 1 to 10 Dec 2026: about 20% of dinner-time orders unanswered (about 30% after 10 minutes), at a volume support cannot phone through (owner's declared figures; no ship-by date)",
    "settled_by": "Q2"
  },
  "budget": {
    "repos": 1,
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
        "what": "every new order gets a 5-minute response deadline and, if nobody answers, is cancelled with the silence reason, time and any late answer kept on the order, behind a switch",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-02",
        "what": "the customer sees today's three lines: waiting, accepted, cancelled; no app change",
        "settled_by": "Q3"
      }
    ],
    "out": [
      {
        "what": "payments and refunds, including any customer text promising money safety or a 7-day refund",
        "why": "out of scope in the brief; no payment gate on the switch (Q5); no money words until a payment owner is named and Legal writes them",
        "settled_by": "Q5"
      },
      {
        "what": "a customer cancel",
        "why": "none exists in the app; new work in another repo (Q6)",
        "settled_by": "Q6"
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
        "what": "wait-time and next-step words for the customer (ASM-35, ASM-36)",
        "why": "needs the customer app, a second repo; brought in if the Q9 signal fires",
        "settled_by": "Q3"
      },
      {
        "what": "support reopen from the console",
        "why": "needs tiffin-console, a second repo; the console list shows only placed orders",
        "settled_by": "Q4"
      },
      {
        "what": "restaurant tablet reminders (tiffin-restaurants)",
        "why": "needs a second repo",
        "settled_by": "Q3"
      },
      {
        "what": "console queue and timer for support (tiffin-console)",
        "why": "needs a second repo",
        "settled_by": "Q3"
      }
    ]
  },
  "states": [
    {
      "name": "awaiting-answer",
      "meaning": "the restaurant has not said yes or no and the deadline has not passed",
      "mover": "restaurant staff or the deadline passing",
      "settled_by": "Q4",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant said yes",
      "mover": "restaurant staff",
      "settled_by": "brief",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "cancelled",
      "meaning": "the restaurant said no, or the deadline passed with no answer (reason 'no answer' kept on the order); a late answer changes nothing",
      "mover": "restaurant staff, or tiffin-orders at the deadline",
      "settled_by": "Q4",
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
        "q": "Q4",
        "scp": [
          "SCP-01"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q4",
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
      "value": "customer contacts asking whether their order will be made fall by at least 50% (proposed, untested) per 100 dinner-time orders, within 4 weeks of the switch being on, against baseline; target set by the support lead at the PRD gate; counted in support's contact log",
      "q": "Q8"
    },
    {
      "for": "kill",
      "value": "silence-cancels more than 10 points above the measured dinner-time baseline for 2 weeks (placeholder, proposed, untested)",
      "behaviour": "the shape cancels orders restaurants would have made, so customers lose food they wanted and restaurants lose sales",
      "q": "Q7"
    },
    {
      "for": "guardrail",
      "value": "restaurant acceptance share no more than 5 points below baseline, and no more than 10% of silence-cancelled orders answered by the restaurant within 10 minutes after the deadline (weak, likely near zero; placeholders until the baseline arrives)",
      "q": "Q8"
    }
  ],
  "assumptions": [
    {
      "fact": "restaurants often fail to answer at dinner time (support lead's account and the owner's declared figure; no data file)",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "a trigger of the support lead's 1 to 10 Dec 2026 count is accepted; no dated event exists",
      "evidence": "assumed"
    },
    {
      "fact": "the durable storage, scheduler and atomic claim fit one wave inside tiffin-orders",
      "evidence": "assumed"
    },
    {
      "fact": "how many instances of tiffin-orders run",
      "evidence": "none"
    },
    {
      "fact": "customers do not need 'didn't respond' told apart from 'cancelled' (ASM-35)",
      "evidence": "assumed"
    },
    {
      "fact": "a bare 'cancelled' is tolerable at dinner time (ASM-36)",
      "evidence": "assumed"
    },
    {
      "fact": "the Legal Adviser's check that the cancelled line on a silence cancel promises or implies no refund (ASM-25)",
      "evidence": "none"
    },
    {
      "fact": "where the customer's money is handled and who owns it (no payment owner named; ASM-30)",
      "evidence": "none"
    },
    {
      "fact": "how an offline tablet reports itself",
      "evidence": "none"
    },
    {
      "fact": "the support contact log has a reason tag for 'will my order be made'",
      "evidence": "none"
    },
    {
      "fact": "baseline of unanswered orders at 5 minutes and of support contact volume",
      "evidence": "none"
    },
    {
      "fact": "Restaurants often fail to answer at dinner time",
      "evidence": "assumed"
    },
    {
      "fact": "the baseline at 5 minutes and support contact volume are not measured",
      "evidence": "none"
    },
    {
      "fact": "about 30% of orders unanswered after 10 minutes, 1 to 10 Dec 2026",
      "evidence": "assumed"
    },
    {
      "fact": "the new work fits one wave",
      "evidence": "assumed"
    },
    {
      "fact": "customers do not need 'didn't respond' told apart from 'cancelled'",
      "evidence": "assumed"
    },
    {
      "fact": "restaurants often never answer",
      "evidence": "assumed"
    },
    {
      "fact": "a measured dinner-time baseline of unanswered orders at 5 minutes",
      "evidence": "none"
    },
    {
      "fact": "a reason tag exists in support's contact log",
      "evidence": "none"
    },
    {
      "fact": "where the customer's money is handled and who owns it",
      "evidence": "none"
    },
    {
      "fact": "Legal's wording on money",
      "evidence": "none"
    },
    {
      "fact": "a bare 'cancelled' is tolerable at dinner time",
      "evidence": "assumed"
    },
    {
      "fact": "customers do not need 'didn't respond' apart from 'cancelled'",
      "evidence": "assumed"
    },
    {
      "fact": "Support contact log has a reason tag for this",
      "evidence": "none"
    },
    {
      "fact": "the abandonment rate on silence-cancelled orders is a second reading with no threshold",
      "evidence": "none"
    },
    {
      "fact": "D1 holds no personal data beyond the order",
      "evidence": "assumed"
    },
    {
      "fact": "the durable storage, scheduler and atomic claim fit one wave",
      "evidence": "assumed"
    },
    {
      "fact": "who owns the customer's money",
      "evidence": "none"
    },
    {
      "fact": "about 20% of dinner-time orders unanswered today",
      "evidence": "assumed"
    },
    {
      "fact": "a measured dinner-time baseline",
      "evidence": "none"
    },
    {
      "fact": "the support contact log has a reason tag for this",
      "evidence": "none"
    },
    {
      "fact": "a measured baseline of unanswered orders and contact volume",
      "evidence": "none"
    },
    {
      "fact": "5 minutes is a fair wait",
      "evidence": "assumed"
    },
    {
      "fact": "about 20% of dinner-time orders unanswered, 1 to 10 Dec 2026",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C4",
      "fact": "the Product Lead accepts that the silence switch has no payment gate and no customer text about money until a payment owner is named and Legal writes the wording",
      "who": "Product Lead",
      "by": "prd gate",
      "if_no": "the switch stays off until a payment owner is named and confirms how payment is released, and the shape returns to the Product Lead"
    }
  ],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q3"
    },
    "C2": {
      "verdict": "asked",
      "q": "Q2"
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
      "q": "Q6"
    },
    "C6": {
      "verdict": "asked",
      "q": "Q7"
    },
    "C7": {
      "verdict": "asked",
      "q": "Q8"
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
      "rests_on": "Restaurants often fail to answer at dinner time [assumed: support lead's brief and the owner's declared figure, no data file on record]; support phones restaurants from the console today [observed: brief and service catalogue]; the baseline at 5 minutes and support contact volume are not measured [none]",
      "answer": "A, with an addition: record the problem as assumed and make the baseline (share of dinner-time orders with no answer in N minutes, support calls per night, minutes per call) a named open item the support lead brings before the PRD gate. Job wording confirmed, extended to the customer who waits and never hears back; support console and phone workflow stays in scope; 'quickly' stays a word until N is set from the baseline. (Product Lead, MAN-2463) Reshape update: the owner has since declared a figure, about 30% of orders unanswered after 10 minutes (support lead, 1 to 10 Dec 2026); the support lead's data file is not yet in a repo, so the problem stays `assumed` until it is (decisions.md Q9, Q11). Reshape update: the owner has since declared a figure, about 30% of orders unanswered after 10 minutes (support lead, 1 to 10 Dec 2026); the support lead's data file is not yet in a repo, so the problem stays `assumed` until it is (decisions.md Q9, Q11).",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "What makes this the time to do it, and what happens if nothing ships?",
      "scenario": "The brief says support can't keep up at dinner time but names no date or trigger. A decision to do it is not a trigger. The owner chose that the PM names a trigger (decision packet Q24 B) and confirmed no ship-by date exists; the support lead's baseline window of 1 to 10 Dec 2026 gave figures of about 20% of orders unanswered and about INR 120 per contact.",
      "example": "Trigger: the support lead's count for 1 to 10 Dec 2026, about 20% of dinner-time orders unanswered (about 30% after 10 minutes), at a volume support cannot phone through. No ship-by date exists. If nothing ships, customers keep waiting without a yes or no and learn only by calling; harm: high for customers, medium for support.",
      "options": [
        {
          "id": "A",
          "text": "The PM names the support lead's 1 to 10 Dec 2026 count as the trigger; no ship-by date",
          "pros": "A real, checkable trigger and no invented date",
          "cons": "The figures are the owner's declared ones; the data file is not in a repo"
        },
        {
          "id": "B",
          "text": "No trigger; go on because dinner-time support load is already beyond capacity",
          "pros": "Honest, no invented date",
          "cons": "Nothing to be late against"
        },
        {
          "id": "C",
          "text": "No trigger and harm low: queue behind other work",
          "pros": "Frees capacity",
          "cons": "Contradicts the brief"
        }
      ],
      "recommendation": "A — it uses only figures the owner declared and invents no date; the owner confirms the trigger in the decision packet.",
      "rests_on": "support cannot keep up at dinner time [observed: brief]; about 20% of dinner-time orders unanswered, 1 to 10 Dec 2026 [assumed: owner's declared figure, data file not in a repo]; no ship-by date exists [observed: owner, decisions packet Q11.2]",
      "answer": "A — the trigger is the support lead's 1 to 10 Dec 2026 count (about 20% unanswered, about 30% after 10 minutes); no ship-by date. Named by the PM after the owner chose 'PM names a trigger' (packet Q24 B) without giving one. (Product Lead acting for the PM; the decision packet puts it to the owner)",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C1",
        "C3",
        "C10",
        "C12"
      ],
      "question": "Which shape does this phase take: cancel on silence (candidate 2) or auto-timeout with new status and new words (candidate 1)?",
      "scenario": "Code facts: tiffin-orders alone can cancel on a timer using today's cancelled status (Tech Lead, MAN-2493). The customer app shows only three lines today: \"We've sent your order to the restaurant.\", \"The restaurant is making your food.\", \"Your order was cancelled.\" and has no cancel button (Tech Lead, MAN-2485). Candidate 1 needs tiffin-orders, tiffin-common (new shared status value) and tiffin-customer-app (new words).",
      "example": "Shape: cancel on silence. 1 repo (tiffin-orders), 1 wave, today's three lines, no app change. Wait-time and next-step words are Later (ASM-35, ASM-36).",
      "options": [
        {
          "id": "A",
          "text": "Cancel on silence: 1 repo, 1 wave, today's three lines, no app change",
          "pros": "smallest budget, no new shared status, no new words for Legal",
          "cons": "customer is told nothing new. Edit: Q12 C, Q16 A and Q20 B fall away; Q5 becomes 1 repo 1 wave."
        },
        {
          "id": "B",
          "text": "Candidate 1: 3 repos, new status and new words",
          "pros": "customer is told the restaurant didn't respond and what to do next",
          "cons": "3 repos, a shared status value, new words that need the Legal Adviser, a customer cancel that has no code today. Edit: Q4 A, Q21 A and Q22 A fall away; the outline is reshaped back to candidate 1."
        }
      ],
      "recommendation": "A — You chose it in Q21; it keeps the 1-repo budget and does not rest on a customer cancel nobody has found in code. Wait-time and next-step words go to Later (ASM-35, ASM-36). What A leaves out: customers learn less at dinner time, and they pay for that if the bet in ASM-35 fails.",
      "rests_on": "tiffin-orders alone can cancel on a timer using today's cancelled status [observed: Tech Lead MAN-2493]; the customer app shows three lines and has no cancel button [observed: Tech Lead MAN-2485]; the durable storage, scheduler and atomic claim fit one wave [assumed]; customers do not need 'didn't respond' told apart from 'cancelled' [assumed]",
      "answer": "A — Cancel on silence: 1 repo, 1 wave, today's three lines, no app change",
      "answered_by": "owner",
      "carried_from": "readiness Q15"
    },
    {
      "id": "Q4",
      "checks": [
        "C4",
        "C8",
        "C9",
        "C12"
      ],
      "question": "When the deadline passes with no answer, what does the order become, which states and exposures follow, and what is Later?",
      "scenario": "Cancel on silence (Q3) uses today's cancelled status. Support reopen needs a tiffin-console change, a second repo. No live PRD exists, so no adjacent line is touched. The restaurant tablet clears an order on any non-placed event, so the order leaves the tablet at the cancel.",
      "example": "Three states: awaiting-answer, accepted, cancelled; silence is the cancelled status with the reason, time and any late answer kept on the order, which a late answer does not change. Exposures: the customer sees today's lines and is told nothing new (E1); the order leaves the restaurant's tablet at the cancel (E2); data kept: reason, time and late answer on the order (D1). Later: wait time, 'didn't respond' with a next step, refresh-failure words, support reopen from the console. Stages: create in, change in, retire n/a, dependency-lost in.",
      "options": [
        {
          "id": "A",
          "text": "Accept the three states, E1, E2, D1 and the four Later items as written",
          "pros": "One meaning and one mover per state; no new status value; one repo",
          "cons": "The brief's support step-in from the console is deferred; an unreachable restaurant is treated as silent"
        },
        {
          "id": "B",
          "text": "Add a distinct auto-rejected state and words in the app",
          "pros": "Silence told apart from a reject",
          "cons": "Three repos; breaks the budget"
        },
        {
          "id": "C",
          "text": "Add support reopen from the console now",
          "pros": "Support can correct a wrong cancel",
          "cons": "A second repo; breaks the budget"
        }
      ],
      "recommendation": "A — it follows the shape the owner chose and adds no repo.",
      "rests_on": "A restaurant reject and a customer or support cancel all end as cancelled today [observed: Tech Lead MAN-2473]; the tablet clears an order on any non-placed event [observed: Tech Lead MAN-2493]; how an offline tablet reports itself [none]; D1 holds no personal data beyond the order [assumed]",
      "answer": "A — all three accepted as written: three states (awaiting-answer, accepted, cancelled); the customer sees today's lines and is told nothing new; four Later items (wait time, 'didn't respond' with a next step, refresh-failure words, support reopen from the console). Follows the owner's shape answer (Q3). The PM checks that D1 holds no personal data beyond the order, else asks the Legal Adviser. (Product Lead acting for the PM; the decision packet puts it to the owner)",
      "answered_by": "acting",
      "carried_from": "readiness Q18"
    },
    {
      "id": "Q5",
      "checks": [
        "C4",
        "C12"
      ],
      "question": "Who is the payment owner that confirms how a charged customer gets their money back when an order is cancelled on silence? If nobody can be named, do we drop Q2 B's dependency on one?",
      "scenario": "Code fact (Tech Lead, MAN-2473): cancelling an order makes no payment call and no tiffin repo has payment code; the service catalogue lists no payments service (ASM-30 is refuted). The brief puts payments and refunds out of scope.",
      "example": "No payment gate on the switch. No customer text promises money safety or a 7-day refund until a payment owner is named and the Legal Adviser writes the wording.",
      "options": [
        {
          "id": "A",
          "text": "Keep the switch dark until a payment owner is named by you or the Product Lead",
          "pros": "never tells a charged customer no through this change; no scope growth",
          "cons": "no customer benefit until someone is named. Edit: ASM-30 stays open with the owner blank; PRD names the question for them; MSG-04 and every cancelled line say nothing about money."
        },
        {
          "id": "B",
          "text": "Name the payment owner now (type their name or team)",
          "pros": "the dependency has a person and the switch can be planned",
          "cons": "they must confirm how payment is released before the switch is on. Edit: ASM-30 gets that owner as confirm-by."
        },
        {
          "id": "C",
          "text": "Drop the dependency: ship on with no payment gate",
          "pros": "no waiting",
          "cons": "a customer may be cancelled while still charged and nobody is accountable. Edit: Q2 B reversed to A of Q2 (cut and state plainly); the Product Lead is told, as this changes what happens to a customer's money."
        }
      ],
      "recommendation": "A — It keeps the brief's scope and gives the switch a real gate. Either way, no customer text promises money safety or a 7-day refund until a payment owner is named and the Legal Adviser writes the wording. What A leaves out: the silence outcome stays off in production until a person answers, so customers wait as they do today.",
      "rests_on": "cancelling an order makes no payment call and no tiffin repo has payment code [observed: Tech Lead MAN-2473]; who owns the customer's money [none]; Legal's wording on money [none]",
      "answer": "C — Drop the dependency: ship on with no payment gate",
      "answered_by": "owner"
    },
    {
      "id": "Q6",
      "checks": [
        "C5",
        "C12"
      ],
      "question": "Where (file and line) does the customer app offer cancel on a waiting order today? If you cannot name it, do we drop assumption ASM-32 and requirement REQ-17?",
      "scenario": "Code fact (Tech Lead, MAN-2485): tiffin-customer-app/app/orders/[id]/page.tsx:6-23 shows one line of text and polls every 10 seconds, with no button or handler; lib/orders.ts has only getOrder. Only the orders service has a cancel route (tiffin-orders/app/routes.py:52-55); no caller in the customer app was found.",
      "example": "Out: a customer cancel. Dropped: assumption ASM-32, requirement REQ-17 and step 3 of journey JRN-06.",
      "options": [
        {
          "id": "A",
          "text": "No customer cancel exists: drop ASM-32 and REQ-17",
          "pros": "paper matches the code; nothing rests on a belief",
          "cons": "none known beyond the gap above. Edit: remove ASM-32, REQ-17 and JRN-06 step 3; Q16 recorded as refuted."
        },
        {
          "id": "B",
          "text": "It exists: I will give the file and line in my own words",
          "pros": "REQ-17 stands",
          "cons": "the Tech Lead must re-read that spot; if it is not found, this comes back to you. Edit: ASM-32 stays, evidence set to your file and line, sent to the Tech Lead to confirm."
        },
        {
          "id": "C",
          "text": "Build a Cancel button as new work",
          "pros": "gives customers control while waiting",
          "cons": "adds tiffin-customer-app as a second repo, so it reopens item 1 (the shape you just chose). Edit: back into the cycle."
        }
      ],
      "recommendation": "A — Your Q16 answer named no file or line, and the shape you just chose adds no app change, so REQ-17 would guard something that does not exist. What A leaves out: a customer who somehow cancels by another route gets no special words; support learns of it through the cancel reason on the order.",
      "rests_on": "the customer app has no cancel button or handler [observed: Tech Lead MAN-2485, tiffin-customer-app/app/orders/[id]/page.tsx:6-23]",
      "answer": "A — No customer cancel exists: drop ASM-32 and REQ-17",
      "answered_by": "owner",
      "carried_from": "readiness Q11"
    },
    {
      "id": "Q7",
      "checks": [
        "C6"
      ],
      "question": "How do we state the kill threshold so it can fail against today's baseline, and which of 20% or 30% after 10 minutes stands?",
      "scenario": "Fact: you said about 20% of dinner-time orders go unanswered today (your figure; no measured baseline exists yet). A kill line of 'silence-cancels above 20% for 2 weeks' sits at that figure, so it fires with no change in behaviour.",
      "example": "Kill: silence-cancels more than 10 points above the measured dinner-time baseline for 2 weeks (placeholder, proposed, untested). The 20% and the 30%-after-10-minutes lines are dropped.",
      "options": [
        {
          "id": "A",
          "text": "Change from baseline: kill if silence-cancels rise more than 10 points above the measured dinner-time baseline for 2 weeks; drop the 30% line",
          "pros": "can fail; independent of the 20% guess",
          "cons": "needs the baseline first; 10 points is a placeholder, proposed and untested. Edit: Q28 kill line rewritten; the 20% and 30% figures removed."
        },
        {
          "id": "B",
          "text": "Clearly above: kill if silence-cancels exceed 40% of dinner-time orders for 2 weeks; drop the 30% line",
          "pros": "a fixed number, no baseline needed to read it",
          "cons": "40% is a guess, and a rise from 20% to 39% would go unnoticed. Edit: Q28 kill line set to 40%; 30% removed."
        },
        {
          "id": "C",
          "text": "Keep both lines: 20% kill and 30% after 10 minutes, restated against the baseline when it arrives",
          "pros": "no change to your numbers",
          "cons": "20% equals today's figure so it may trip on day one; two lines to reconcile. Edit: adds a note that both are placeholders until the baseline."
        }
      ],
      "recommendation": "A — Measuring change from the baseline can fail either way and does not depend on a guess; the single 30%-after-10-minutes line is dropped so the paper has one number per question. What A leaves out: the kill line cannot be fixed until the support lead's baseline arrives, and the PM will not sign on placeholders alone.",
      "rests_on": "about 20% of dinner-time orders unanswered today [assumed: owner's figure, no measured baseline]; a measured dinner-time baseline [none]",
      "answer": "A — Change from baseline: kill if silence-cancels rise more than 10 points above the measured dinner-time baseline for 2 weeks; drop the 30% line",
      "answered_by": "owner"
    },
    {
      "id": "Q8",
      "checks": [
        "C7"
      ],
      "question": "What success number and guardrail do we write?",
      "scenario": "A success number the design makes true by itself is useless, so success is measured on what the customer and support experience, against a baseline that is still assumed.",
      "example": "Success: customer contacts about whether their order will be made, per 100 dinner-time orders, fall against baseline (50% proposed, untested; the support lead sets the target at the PRD gate) within 4 weeks of the switch being on, counted in support's contact log. Guardrail: restaurant acceptance share no more than 5 points below baseline; no more than 10% of silence-cancelled orders answered within 10 minutes after the deadline (weak, likely near zero).",
      "options": [
        {
          "id": "A",
          "text": "Use these measures; the support lead sets the targets from the baseline by the PRD gate; 50%, 5 points and 10% stay as placeholders",
          "pros": "Numbers grounded in data",
          "cons": "Parked thresholds; the gate waits if the baseline is late"
        },
        {
          "id": "B",
          "text": "Use the numbers as given with no later change",
          "pros": "Ready now",
          "cons": "Untested against a baseline"
        },
        {
          "id": "C",
          "text": "The PM gives own numbers or measures",
          "pros": "PM judgement",
          "cons": "Needs input now"
        }
      ],
      "recommendation": "A — no baseline exists, so thresholds chosen now may be too easy or impossible.",
      "rests_on": "support cannot keep up at dinner time [observed: brief]; the support contact log has a reason tag for this [none]; a measured baseline of unanswered orders and contact volume [none]; 5 minutes is a fair wait [assumed]",
      "answer": "A — the deadline is 5 minutes, a setting. Success measure against baseline within 4 weeks of the switch being on; the support lead sets the target at the PRD gate, 50% a placeholder 'proposed, untested'. Fallback if there is no reason tag: support tags contacts by hand for a sample period, or total dinner-time contacts per 100 orders. Guardrail: restaurant acceptance share against baseline, 5 points a placeholder; share of silence-cancelled orders answered within 10 minutes after the deadline, 10% a placeholder, weak. If the support lead's numbers are not in by the gate the PM will not sign on placeholders alone. (Product Lead acting for the PM; the decision packet puts it to the owner)",
      "answered_by": "acting"
    },
    {
      "id": "Q9",
      "checks": [
        "C6"
      ],
      "question": "Is 'a bare cancelled is tolerable and customers do not need didn't respond' an accepted bet?",
      "scenario": "Cancel on silence tells the customer only 'Your order was cancelled.' Whether that is enough at dinner time is not known (ASM-35, ASM-36).",
      "example": "Accepted-risk: shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log by the support lead and reviewed by the Product Lead; then the Later customer-words item is brought in.",
      "options": [
        {
          "id": "A",
          "text": "Accept the risk with a signal that can fail: more than 30% contact within 4 weeks (placeholder)",
          "pros": "Explicit, can fail, names who reads it",
          "cons": "The 30% is a placeholder; needs a contact reason tag or a manual tally"
        },
        {
          "id": "B",
          "text": "Refuse the risk: build the words now",
          "pros": "No bet",
          "cons": "Three repos"
        },
        {
          "id": "C",
          "text": "Accept without a signal",
          "pros": "Nothing to measure",
          "cons": "The bet can never be shown false"
        }
      ],
      "recommendation": "A — the only honest close for a bet that real use settles.",
      "rests_on": "the support contact log has a reason tag for this [none]; the abandonment rate on silence-cancelled orders is a second reading with no threshold [none]; a bare 'cancelled' is tolerable at dinner time [assumed]",
      "answer": "A — Accepted-risk, confirm-by the Product Lead at release; shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested). (Product Lead acting for the PM; the owner accepted this in decisions.md Q22 A)",
      "answered_by": "acting",
      "carried_from": "readiness Q19"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
