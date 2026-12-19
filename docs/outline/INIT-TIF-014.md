---
id: INIT-TIF-014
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

# INIT-TIF-014 - Every order gets a clear yes or no quickly

## job

A customer who has placed an order learns, soon after, whether the restaurant will make it, even when the restaurant does not answer, and at dinner time too (confirmed in Q1). Auto-decline at 10 minutes is one way to do this job. The shapes considered are the automatic decline in the orders service (chosen, Q4), a support-assisted console flag, and no-build.

**Problem evidence (C11, Q1).** Frequency is unknown and assumed, from the support lead's account. Cost: customers wait blind and find out by calling; support phones restaurants by hand. Today support spots unanswered orders in the console and phones the restaurant. The baseline is a support tally kept from two weeks before release.

## actors

- **Customer**: places the order and waits for an answer.
- **Support agent**: spots silent orders, phones restaurants, can accept or cancel while an order is waiting.
- **Restaurant staff (third party)**: answer on the tablet; they gain a new obligation to answer within 10 minutes, and a late accept is refused (Q1 condition 3, Q5).

## outcome

Every new order gets a yes or no. The customer sees waiting, then the result with its reason. No time is promised. Support no longer phones silent restaurants for the common case.

## non-goals

Payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after cooking starts; support re-accepting an auto-declined order (Q6). Later: a limit per restaurant, an overdue queue in the console, reminders to restaurants.

## success-measure

Support contacts about unanswered orders per 100 orders fall by 50% or more against the pre-release tally, over the first 4 weeks after switch-on, read only above a minimum order count the PM sets from the tally's first volumes (Q7). The count lands in support's manual tally, so no new data flow. Guardrail: the share of placed orders that restaurants accept falls by no more than 5 percentage points against the same 4 weeks before switch-on.

## why-now

At the dinner-time peak support cannot phone every silent restaurant. No dated trigger exists (assumed). If nothing ships, customers keep waiting blind at dinner (harm medium to high, nothing is charged so it is lost trust and time, not money) and support stays manual (medium). Neither is measured (Q2).

## kill-assumption

Fails if the pre-release tally shows fewer than 2 contacts per 100 orders about unanswered orders, read at the release gate: silent orders are too rare to justify the wave, so we shrink or stop. If the shape fails it declines orders a restaurant would have answered a little late, so real customers lose a yes. The main claim (silent orders are frequent) is `assumed`. The checkable production facts are parked with the Release & Ops Lead for the PRD gate (Q7, Q3).

## states

Order states (Q6): waiting; accepted; declined-by-restaurant; declined-automatically (final, a late accept is refused); cancelled by the customer or support. Support accepts or cancels only while an order is waiting. Lifecycle: create in (SCP-01, SCP-05), change in within 10 minutes (SCP-01, SCP-02), retire n/a (anything after cooking is out of scope), dependency lost in (SCP-01, SCP-02): a silent restaurant is declined at 10 minutes; if the sweeper or the orders service is down the PRD must name a fallback.

## budget

3 repos (tiffin-orders, tiffin-customer-app, tiffin-restaurants), 1 wave (Q3). The Tech Lead sized the chosen shape at about 4.5 M of a wave of about 6 M (wave size is a stated guess).

## scope

Intent: every new order gets a clear yes or no soon after it is placed. In: SCP-01 every new order gets an answer; SCP-02 a late accept is refused; SCP-03 waiting, then the result with its reason; SCP-04 a clear tablet message on a refused accept (cut first if the margin goes); SCP-05 a quick switch that applies only to orders placed after switch-on. Fit: fits (Q3). Out and later are in the manifest.

## assumptions

The frequency of silent orders; the support tally starting on time and counting exactly what success uses; no dated trigger; the 2-per-100 and 5-point thresholds; support rarely needing to rescue a slow restaurant; the restaurant's new obligation. Parked: production durability and the switch without a redeploy (Release & Ops Lead), and the decline wording (Legal Adviser), both by the PRD gate.

## adjacent

None. No live PRD exists in `docs/prd/`.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q4 | job rewritten without the solution; shapes judged on the job |
| C2 | asked Q2 | no dated trigger; dinner peak recorded |
| C3 | asked Q4 | three shapes, one chosen |
| C4 | asked Q5 | three exposures and one data flow accepted |
| C5 | settled | no live PRD |
| C6 | asked Q7 | kill below 2 contacts per 100 orders, read at the release gate |
| C7 | asked Q7 | 50% fall over 4 weeks; accept-share guardrail |
| C8 | asked Q6 | five states and their movers |
| C9 | asked Q6 | create, change, dependency lost in; retire n/a |
| C10 | asked Q3 | 3 repos, 1 wave |
| C11 | asked Q1 | frequency unknown, assumed |
| C12 | asked Q3 | fits; SCP-01 to SCP-05 |

## questions

**Q1** (checks C11): How should the outline state the problem's evidence and the job, given the brief says how often it happens now is unknown?

- A: Accept the rewrite. Frequency unknown, evidence assumed, workaround as in the brief, baseline is the support tally from two weeks before release. Pros: Honest; matches the brief; no wait for numbers. Cons: Size of the problem unproven until the tally exists.
- B: Accept the rewrite, but first ask support for a count from the last 2-4 weeks and record it as observed. Pros: A real number before scope and budget. Cons: Support is overloaded; the count may not exist; delays the outline.
- C: Change the rewrite in the PM's own words. Pros: Keeps the PM's intent exact. Cons: Another round.

Recommendation: A - the brief already fixes the baseline and the appetite is one small wave; a count now would not change what we build.

Answer (acting): A - the Product Lead (acting) took the rewrite as written. Frequency unknown and assumed; the workaround is observed because the brief states it; the baseline is the support tally from two weeks before release and stays assumed until it exists. Conditions: (1) the success number must be one that can fail against the tally, counted exactly by it; (2) add the bet 'silent orders are frequent enough to be worth a wave' with the signal and the rate below which we shrink or stop; (3) name the restaurant as a third party alongside the customer and support agent.

**Q2** (checks C2): Which trigger, if any, does the outline record for why now, and what is the harm if nothing ships?

- A: Trigger: the recurring dinner-time peak. Harm if nothing ships: high for customers, medium for support. Pros: Grounded in the brief; gives the release lane a window to watch. Cons: A recurring pressure, not a date.
- B: No trigger; go on and say why (small appetite, steady pain). Harm low to medium. Pros: Avoids an invented urgency. Cons: Weakens the case against competing work.
- C: The PM names a different trigger or date. Pros: Exact. Cons: Needs a fact only the PM has.

Recommendation: A - the dinner peak is the only occasion the brief hints at.

Answer (acting): A, with the harm wording softened - the Product Lead (acting): 'Why now: at the dinner-time peak, support cannot phone every silent restaurant, so customers wait without an answer until they call us. No dated trigger exists (assumed; the brief names no launch, campaign or contract). If nothing ships: customers keep waiting blind at dinner, and nothing is charged meanwhile, so the harm is lost trust and wasted time, not money. Support stays on manual phone calls at the peak. Harm to customers is medium to high and to support medium. Neither is measured.'

**Q3** (checks C10, C12): How many repos and waves does this item get, and which items are in scope, out, and later?

- A: Budget 3 repos, 1 wave. SCP-01 to SCP-05 in scope; fit = fits. Pros: Meets the job inside the appetite; console and common untouched. Cons: Thin margin (about 4.5 of 6 M); a no on the ops facts needs more budget or a cut.
- B: 3 repos, 1 wave, phased: SCP-04 (tablet message) moves to later. Pros: More margin; ships on its own. Cons: Tablet shows a 500 on a refused late accept.
- C: Budget raised to 3 repos, 2 waves, knowingly; durable storage and replica safety in wave 2. Pros: Safe against the unchecked production facts. Cons: Exceeds the stated appetite; may be unneeded.

Recommendation: A - meets the job inside the appetite; if the ops facts come back no, the question reopens with a number.

Answer (acting): A - the Product Lead (acting): budget of 3 repos (tiffin-orders, tiffin-customer-app, tiffin-restaurants) and 1 wave, SCP-01 to SCP-05 in scope. If the margin goes, SCP-04 goes first, leaving the tablet showing a 500 on a refused late accept as a stated trade-off. The budget was not widened on a guess: if either ops fact comes back no, the question reopens with the extra cost (about 0.5 M to 1 L) as a number.

**Q4** (checks C1, C3): Which shape does the outline choose, inside the budget of 3 repos and 1 wave?

- A: Automatic decline in the orders service at 10 minutes, with reason, refused late accept, waiting then result for the customer, a clear tablet message and a switch. Pros: Every order gets an answer with nobody acting, so it works at the peak. Cons: First timer in these repos, the riskiest part; depends on unchecked production facts.
- B: Support-assisted flag: the console flags orders unanswered after 10 minutes and support declines in one click. Pros: Cheaper; a person judges each decline. Cons: Relies on support at the peak, which is the pain.
- C: No-build: support adds staff or phones faster. Pros: No cost or risk. Cons: No waiting text or reason for the customer; does not scale with the peak.

Recommendation: A - the only shape that gives every order an answer without a person acting.

Answer (acting): A - the Product Lead (acting): automatic decline in the orders service at 10 minutes. The customer sees waiting, then the result with its reason; a late accept is refused; the tablet shows a clear message; one switch (default off, read on every sweep) stops it. Risk and undo: the sweeper is the first timer in these repos and a bad decline wrongly turns away real customers until the switch is thrown; it applies only to orders placed after switch-on, so the switch undoes it.

**Q5** (checks C4, C5): Which exposures and stored data does the outline accept? No live PRD exists, so no adjacent line is touched.

- A: Accept E1, E2, E3, D1, D2 as listed, wording subject to Legal's review. Pros: Matches the brief. Cons: Names the restaurant as not answering; wording not yet cleared.
- B: Accept E2, E3, D1, D2; for E1 show a neutral 'not accepted in time'. Pros: Less exposure for restaurants. Cons: Departs from the brief; less clear.
- C: Accept E1, E2, E3, D1 only; reject D2. Pros: No data flow beyond the order. Cons: Success number rests on a tally nobody started.

Recommendation: A - carries out the brief and Legal is already reviewing the wording.

Answer (acting): A - the Product Lead (acting): accept E1, E2, E3, D1 and D2 as listed, with the E1 wording subject to Legal's review. Option B would reverse a settled business decision; D2 stays a manual tally outside our systems, so it adds no flow. The PRD should not be signed while the wording is in review; the support tally should be started now because the baseline needs two weeks before release.

**Q6** (checks C8, C9, C12): What does each order state mean here and who moves it, and how does 'the customer's answer never changes' fit with 'support must still be able to step in on any order'?

- A: A declined order is final, for support too. Support accepts or cancels only while waiting. Pros: Keeps the brief's promise; simple to build. Cons: Support cannot rescue a slow restaurant.
- B: Support may accept an auto-declined order once, as an exception. Pros: Full support power. Cons: Breaks the promise; needs a new message and state.
- C: Support can cancel any order but accept only a waiting one. Pros: Keeps the promise and existing cancel. Cons: Little difference from A.

Recommendation: A - keeps the brief's own promise and costs least.

Answer (acting): A - the Product Lead (acting): a declined order is final, for support as well. Support can accept or cancel only while the order is waiting; after an automatic decline support can only tell the customer to reorder, which is out of scope. Lifecycle: create, change (within 10 minutes) and a silent restaurant are in; retire is n/a; if the sweeper or the orders service is down, the PRD must name a fallback. If rescue requests on auto-declined orders prove frequent, B is a later initiative.

**Q7** (checks C6, C7): What numbers does the outline set for success, kill and guardrail?

- A: Success 50% fall over 4 weeks after switch-on; kill below 2 contacts per 100 orders in the pre-release tally; guardrail accept share down by no more than 5 points. Pros: Uses the brief's target and the Q1 conditions; can fail. Cons: The 2 per 100 and 5 points are guesses; the tally is manual and not started.
- B: As A but a 60% fall and a 3-point guardrail. Pros: Tougher bar. Cons: Tightens the brief's target without evidence; noise at low volume.
- C: The PM gives the numbers. Pros: Exact. Cons: Needs numbers only the PM has.

Recommendation: A - uses the brief's own target and gives a stop signal; guesses are carried as assumptions.

Answer (acting): A, with two changes - the Product Lead (acting). Numbers stay as proposed and are guesses until the tally exists. Change 1: the kill reads at the release gate, not before the PRD is signed, because the tally starts only two weeks before release. Change 2: at about 2 per 100 a halving is about 1 per 100, which small volumes cannot tell from noise, so the outline states the order count per 4-week window and success is read only above a minimum count the PM sets from the tally's first volumes. B rejected: it tightens the target without evidence. C rejected: the owner has no data either.

## manifest

```json
{
  "id": "INIT-TIF-014",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "customer-learns-order-outcome",
      "actor": "customer"
    }
  ],
  "shapes": [
    {
      "name": "auto-decline-in-orders",
      "jobs": [
        "customer-learns-order-outcome"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-customer-app",
        "tiffin-restaurants"
      ],
      "verdict": "chosen",
      "q": "Q4",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04",
        "SCP-05"
      ]
    },
    {
      "name": "support-assisted-console-flag",
      "jobs": [
        "customer-learns-order-outcome"
      ],
      "repos": [
        "tiffin-console",
        "tiffin-orders",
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
      "what": "the customer sees that the restaurant did not answer in time",
      "who": "customer, who did not enter the restaurant's silence",
      "q": "Q5"
    },
    {
      "what": "restaurant staff see a refused late accept on the tablet",
      "who": "restaurant staff, who did not choose the decline",
      "q": "Q5"
    },
    {
      "what": "support sees auto-declined orders as cancelled with their reason",
      "who": "support agent, who did not enter the decline",
      "q": "Q5"
    }
  ],
  "data_flows": [
    {
      "data": "a decline stamp and a cancel reason on each order",
      "to": "server-store",
      "who_can_see": "the customer app, the restaurant tablet and the support console",
      "q": "Q5"
    }
  ],
  "problem": {
    "frequency": "unknown; not yet counted (the support lead's account is that it is common enough at dinner time that support cannot keep up)",
    "cost": "customers wait without an answer and find out by calling; support phones restaurants by hand",
    "source": "the support lead's brief; a support tally from two weeks before release will give the baseline",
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
    "intent": "every new order gets a clear yes or no soon after it is placed, by the restaurant or by an automatic decline at 10 minutes",
    "fit": "fits",
    "q": "Q3",
    "in": [
      {
        "id": "SCP-01",
        "what": "every new order gets an answer: the restaurant's accept or reject, or an automatic decline at 10 minutes",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-02",
        "what": "a late accept after the 10 minutes is refused and the order stays declined",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-03",
        "what": "the customer sees waiting, then the result with its reason (wording reviewed by Legal)",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-04",
        "what": "the restaurant tablet shows a clear message when its accept is refused",
        "settled_by": "Q3"
      },
      {
        "id": "SCP-05",
        "what": "a switch that stops the automatic decline quickly and applies only to orders placed after switch-on",
        "settled_by": "Q3"
      }
    ],
    "out": [
      {
        "what": "payments and refunds",
        "why": "nothing is charged before the restaurant accepts",
        "settled_by": "brief"
      },
      {
        "what": "choosing or assigning a courier",
        "why": "starts after the restaurant accepts",
        "settled_by": "brief"
      },
      {
        "what": "menus and prices",
        "why": "not needed for the answer",
        "settled_by": "brief"
      },
      {
        "what": "ratings",
        "why": "not needed for the answer",
        "settled_by": "brief"
      },
      {
        "what": "anything after the restaurant starts cooking",
        "why": "the answer is already given",
        "settled_by": "brief"
      },
      {
        "what": "support re-accepting an auto-declined order",
        "why": "the customer's answer never changes",
        "settled_by": "Q6"
      }
    ],
    "later": [
      {
        "what": "a limit per restaurant",
        "why": "not needed for the first answer; waits for the tally",
        "settled_by": "brief"
      },
      {
        "what": "an overdue queue in the console",
        "why": "support steps in as today; a queue is a later phase",
        "settled_by": "brief"
      },
      {
        "what": "reminders to restaurants",
        "why": "the decline comes first",
        "settled_by": "brief"
      }
    ]
  },
  "states": [
    {
      "name": "waiting",
      "meaning": "the restaurant has not answered; the customer sees waiting",
      "mover": "placement creates it; the restaurant, support or the 10-minute sweep ends it",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-03"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant will make the food; nothing is charged before this",
      "mover": "the restaurant, or support on their behalf, while waiting",
      "settled_by": "Q6",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "declined-by-restaurant",
      "meaning": "the restaurant rejected the order within 10 minutes",
      "mover": "the restaurant",
      "settled_by": "Q6",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "declined-automatically",
      "meaning": "nobody answered within 10 minutes; final, a late accept is refused; the customer is told the restaurant did not answer in time",
      "mover": "the sweeper",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04"
      ]
    },
    {
      "name": "cancelled",
      "meaning": "the customer or support cancelled the order",
      "mover": "the customer or support",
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
          "SCP-01",
          "SCP-05"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q6",
        "scp": [
          "SCP-01",
          "SCP-02"
        ]
      },
      "retire": {
        "scope": "n/a",
        "why": "anything after the restaurant starts cooking is out of scope"
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q6",
        "scp": [
          "SCP-01",
          "SCP-02"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "support contacts about unanswered orders per 100 orders fall by 50% or more against the pre-release support tally, over the first 4 weeks after switch-on; read only above a minimum order count per window that the PM sets from the tally's first volumes; the count lands in support's manual tally",
      "q": "Q7"
    },
    {
      "for": "kill",
      "value": "fewer than 2 such contacts per 100 orders in the pre-release tally, read at the release gate",
      "behaviour": "the shape declines orders a restaurant would have answered a little late, so real customers lose a yes",
      "q": "Q7"
    },
    {
      "for": "guardrail",
      "value": "the share of placed orders that restaurants accept falls by no more than 5 percentage points against the same 4 weeks before switch-on",
      "q": "Q7"
    }
  ],
  "assumptions": [
    {
      "fact": "frequency of unanswered orders is unknown",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "silent orders are frequent enough to be worth a wave (false if the pre-release tally shows fewer than 2 contacts per 100 orders)",
      "evidence": "assumed"
    },
    {
      "fact": "a support tally will start two weeks before release",
      "evidence": "assumed"
    },
    {
      "fact": "no launch date or contract forces this",
      "evidence": "assumed"
    },
    {
      "fact": "the size of the harm is unmeasured",
      "evidence": "assumed"
    },
    {
      "fact": "shape A is about 4.5 M of a wave of about 6 M",
      "evidence": "assumed"
    },
    {
      "fact": "the tally stays manual",
      "evidence": "assumed"
    },
    {
      "fact": "support rarely needs to rescue a slow restaurant",
      "evidence": "assumed"
    },
    {
      "fact": "a manual support tally exists from two weeks before release",
      "evidence": "assumed"
    },
    {
      "fact": "fewer than 2 contacts per 100 orders is too rare to justify a wave",
      "evidence": "assumed"
    },
    {
      "fact": "a 5-point fall in accept share would show harm to restaurants",
      "evidence": "assumed"
    },
    {
      "fact": "the restaurant is a third party that gains a new obligation, to answer within 10 minutes or lose the order, and accepts it",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C10",
      "fact": "production orders runs as one durable process",
      "who": "Release & Ops Lead",
      "by": "prd gate",
      "if_no": "durable storage comes first and the work becomes two waves; the budget question reopens with the number"
    },
    {
      "check": "C10",
      "fact": "ops can change a setting without a redeploy",
      "who": "Release & Ops Lead",
      "by": "prd gate",
      "if_no": "the switch needs another 0.5 M, or rollback is the only stop; the budget question reopens with the number"
    },
    {
      "check": "C4",
      "fact": "decline wording passes Legal",
      "who": "Legal Adviser",
      "by": "prd gate",
      "if_no": "the customer message is reworded and the PRD is not signed until it is cleared"
    }
  ],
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
      "question": "How should the outline state the problem's evidence and the job, given the brief says how often it happens now is unknown?",
      "scenario": "The support lead's brief says customers wait on a new order without knowing whether the restaurant will make it; support spots silent orders in the console and phones the restaurants; at dinner time they cannot keep up. Frequency and cost per case are unknown; the support tally gives a baseline before release. My rewrite of the job: a customer who has placed an order learns, soon after, whether the restaurant will make it, even when the restaurant does not answer, at dinner time too.",
      "example": "Problem: a customer who orders cannot tell whether the restaurant will make their food. Some restaurants answer late or never, and the customer finds out by calling support, who phone the restaurant by hand. Frequency: not yet known (assumed from the support lead's account). A support tally from two weeks before release gives the baseline. Workaround today: support spots unanswered orders in the console and phones the restaurant.",
      "options": [
        {
          "id": "A",
          "text": "Accept the rewrite. Frequency unknown, evidence assumed, workaround as in the brief, baseline is the support tally from two weeks before release.",
          "pros": "Honest; matches the brief; no wait for numbers.",
          "cons": "Size of the problem unproven until the tally exists."
        },
        {
          "id": "B",
          "text": "Accept the rewrite, but first ask support for a count from the last 2-4 weeks and record it as observed.",
          "pros": "A real number before scope and budget.",
          "cons": "Support is overloaded; the count may not exist; delays the outline."
        },
        {
          "id": "C",
          "text": "Change the rewrite in the PM's own words.",
          "pros": "Keeps the PM's intent exact.",
          "cons": "Another round."
        }
      ],
      "recommendation": "A - the brief already fixes the baseline and the appetite is one small wave; a count now would not change what we build.",
      "rests_on": "support spots unanswered orders in the console and phones restaurants [observed: brief]; frequency of unanswered orders is unknown [assumed]; a support tally will start two weeks before release [assumed]",
      "answer": "A - the Product Lead (acting) took the rewrite as written. Frequency unknown and assumed; the workaround is observed because the brief states it; the baseline is the support tally from two weeks before release and stays assumed until it exists. Conditions: (1) the success number must be one that can fail against the tally, counted exactly by it; (2) add the bet 'silent orders are frequent enough to be worth a wave' with the signal and the rate below which we shrink or stop; (3) name the restaurant as a third party alongside the customer and support agent.",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "Which trigger, if any, does the outline record for why now, and what is the harm if nothing ships?",
      "scenario": "The brief says 'At dinner time we can't keep up' and gives no launch date, campaign or contract. Choosing no trigger or low harm is the PM's call.",
      "example": "Why now: at the dinner-time peak, support cannot phone every silent restaurant, so customers wait without an answer until they call. No dated trigger exists. If nothing ships: customers keep waiting blind at dinner, and support stays on manual phone calls.",
      "options": [
        {
          "id": "A",
          "text": "Trigger: the recurring dinner-time peak. Harm if nothing ships: high for customers, medium for support.",
          "pros": "Grounded in the brief; gives the release lane a window to watch.",
          "cons": "A recurring pressure, not a date."
        },
        {
          "id": "B",
          "text": "No trigger; go on and say why (small appetite, steady pain). Harm low to medium.",
          "pros": "Avoids an invented urgency.",
          "cons": "Weakens the case against competing work."
        },
        {
          "id": "C",
          "text": "The PM names a different trigger or date.",
          "pros": "Exact.",
          "cons": "Needs a fact only the PM has."
        }
      ],
      "recommendation": "A - the dinner peak is the only occasion the brief hints at.",
      "rests_on": "support cannot keep up at dinner time [observed: brief]; no launch date or contract forces this [assumed]; the size of the harm is unmeasured [assumed]",
      "answer": "A, with the harm wording softened - the Product Lead (acting): 'Why now: at the dinner-time peak, support cannot phone every silent restaurant, so customers wait without an answer until they call us. No dated trigger exists (assumed; the brief names no launch, campaign or contract). If nothing ships: customers keep waiting blind at dinner, and nothing is charged meanwhile, so the harm is lost trust and wasted time, not money. Support stays on manual phone calls at the peak. Harm to customers is medium to high and to support medium. Neither is measured.'",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C10",
        "C12"
      ],
      "question": "How many repos and waves does this item get, and which items are in scope, out, and later?",
      "scenario": "Catalogue lists six service repos. Appetite in the brief is small, one wave. The Tech Lead sized three shapes from the code (MAN-2747): auto-decline in orders about 4.5 M in 3 repos; support-assisted flag about 3 M; no-build. Two production facts are unchecked (MAN-2748).",
      "example": "Budget: 3 repos (tiffin-orders, tiffin-customer-app, tiffin-restaurants), 1 wave. Intent: every new order gets a clear yes or no, by the restaurant or an automatic decline at 10 minutes. In: SCP-01 to SCP-05. Out: payments and refunds, courier assignment, menus and prices, ratings, anything after cooking starts. Later: a limit per restaurant, an overdue queue in the console, reminders to restaurants. Fit: fits.",
      "options": [
        {
          "id": "A",
          "text": "Budget 3 repos, 1 wave. SCP-01 to SCP-05 in scope; fit = fits.",
          "pros": "Meets the job inside the appetite; console and common untouched.",
          "cons": "Thin margin (about 4.5 of 6 M); a no on the ops facts needs more budget or a cut."
        },
        {
          "id": "B",
          "text": "3 repos, 1 wave, phased: SCP-04 (tablet message) moves to later.",
          "pros": "More margin; ships on its own.",
          "cons": "Tablet shows a 500 on a refused late accept."
        },
        {
          "id": "C",
          "text": "Budget raised to 3 repos, 2 waves, knowingly; durable storage and replica safety in wave 2.",
          "pros": "Safe against the unchecked production facts.",
          "cons": "Exceeds the stated appetite; may be unneeded."
        }
      ],
      "recommendation": "A - meets the job inside the appetite; if the ops facts come back no, the question reopens with a number.",
      "rests_on": "an unanswered order stays placed and nothing runs on a timer [observed: MAN-2747]; shape A is about 4.5 M of a wave of about 6 M [assumed]; production orders runs as one durable process [none]; ops can change a setting without a redeploy [none]",
      "answer": "A - the Product Lead (acting): budget of 3 repos (tiffin-orders, tiffin-customer-app, tiffin-restaurants) and 1 wave, SCP-01 to SCP-05 in scope. If the margin goes, SCP-04 goes first, leaving the tablet showing a 500 on a refused late accept as a stated trade-off. The budget was not widened on a guess: if either ops fact comes back no, the question reopens with the extra cost (about 0.5 M to 1 L) as a number.",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which shape does the outline choose, inside the budget of 3 repos and 1 wave?",
      "scenario": "The job has one part. The Tech Lead sized three shapes (MAN-2747). Reasons are about the job, not the brief's wording.",
      "example": "Chosen shape: automatic decline in the orders service at 10 minutes, reason shown to the customer, late accept refused, one switch to stop it. Not chosen: a support-assisted console flag (still relies on support at the dinner peak); no-build (changes nothing the customer sees or how support spends the peak).",
      "options": [
        {
          "id": "A",
          "text": "Automatic decline in the orders service at 10 minutes, with reason, refused late accept, waiting then result for the customer, a clear tablet message and a switch.",
          "pros": "Every order gets an answer with nobody acting, so it works at the peak.",
          "cons": "First timer in these repos, the riskiest part; depends on unchecked production facts."
        },
        {
          "id": "B",
          "text": "Support-assisted flag: the console flags orders unanswered after 10 minutes and support declines in one click.",
          "pros": "Cheaper; a person judges each decline.",
          "cons": "Relies on support at the peak, which is the pain."
        },
        {
          "id": "C",
          "text": "No-build: support adds staff or phones faster.",
          "pros": "No cost or risk.",
          "cons": "No waiting text or reason for the customer; does not scale with the peak."
        }
      ],
      "recommendation": "A - the only shape that gives every order an answer without a person acting.",
      "rests_on": "nothing runs on a timer today and an unanswered order stays placed [observed: MAN-2747]; production orders runs as one durable process [none]; ops can change a setting without a redeploy [none]; decline wording passes Legal [none]",
      "answer": "A - the Product Lead (acting): automatic decline in the orders service at 10 minutes. The customer sees waiting, then the result with its reason; a late accept is refused; the tablet shows a clear message; one switch (default off, read on every sweep) stops it. Risk and undo: the sweeper is the first timer in these repos and a bad decline wrongly turns away real customers until the switch is thrown; it applies only to orders placed after switch-on, so the switch undoes it.",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C4",
        "C5"
      ],
      "question": "Which exposures and stored data does the outline accept? No live PRD exists, so no adjacent line is touched.",
      "scenario": "E1 customer sees a reason that the restaurant did not answer in time; E2 restaurant staff see a refused late accept on the tablet; E3 support sees auto-declined orders as cancelled with the reason; D1 a decline stamp and cancel reason stored on each order; D2 the support tally, manual and outside our systems.",
      "example": "Exposures accepted: the customer sees that the restaurant did not answer in time (wording reviewed by Legal); the restaurant's staff see a refused late accept on the tablet; support sees auto-declined orders with their reason. Data kept: a decline stamp and a cancel reason on each order. The support tally stays manual. Adjacent PRDs: none.",
      "options": [
        {
          "id": "A",
          "text": "Accept E1, E2, E3, D1, D2 as listed, wording subject to Legal's review.",
          "pros": "Matches the brief.",
          "cons": "Names the restaurant as not answering; wording not yet cleared."
        },
        {
          "id": "B",
          "text": "Accept E2, E3, D1, D2; for E1 show a neutral 'not accepted in time'.",
          "pros": "Less exposure for restaurants.",
          "cons": "Departs from the brief; less clear."
        },
        {
          "id": "C",
          "text": "Accept E1, E2, E3, D1 only; reject D2.",
          "pros": "No data flow beyond the order.",
          "cons": "Success number rests on a tally nobody started."
        }
      ],
      "recommendation": "A - carries out the brief and Legal is already reviewing the wording.",
      "rests_on": "no live PRD exists [observed: docs/prd is empty]; cancelled covers rejected, customer-cancelled and support-cancelled today, so a reason is needed [observed: MAN-2747]; decline wording passes Legal [none]; the tally stays manual [assumed]",
      "answer": "A - the Product Lead (acting): accept E1, E2, E3, D1 and D2 as listed, with the E1 wording subject to Legal's review. Option B would reverse a settled business decision; D2 stays a manual tally outside our systems, so it adds no flow. The PRD should not be signed while the wording is in review; the support tally should be started now because the baseline needs two weeks before release.",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C8",
        "C9",
        "C12"
      ],
      "question": "What does each order state mean here and who moves it, and how does 'the customer's answer never changes' fit with 'support must still be able to step in on any order'?",
      "scenario": "The brief names waiting, accepted, declined, and says a late accept is refused and the customer's answer never changes, but also that support steps in on any order. If support can accept an auto-declined order the answer changes, so the brief cannot mean both.",
      "example": "States: waiting; accepted; declined by the restaurant; declined automatically after 10 minutes with the reason that the restaurant did not answer in time (final); cancelled by the customer or by support. Support can accept or cancel only while the order is waiting. Lifecycle: create in, change in (within 10 minutes), retire n/a, dependency lost in.",
      "options": [
        {
          "id": "A",
          "text": "A declined order is final, for support too. Support accepts or cancels only while waiting.",
          "pros": "Keeps the brief's promise; simple to build.",
          "cons": "Support cannot rescue a slow restaurant."
        },
        {
          "id": "B",
          "text": "Support may accept an auto-declined order once, as an exception.",
          "pros": "Full support power.",
          "cons": "Breaks the promise; needs a new message and state."
        },
        {
          "id": "C",
          "text": "Support can cancel any order but accept only a waiting one.",
          "pros": "Keeps the promise and existing cancel.",
          "cons": "Little difference from A."
        }
      ],
      "recommendation": "A - keeps the brief's own promise and costs least.",
      "rests_on": "an unanswered order stays placed and a late accept is refused once cancelled [observed: MAN-2747]; the customer's answer never changes [observed: brief]; support can accept or cancel from the console today [observed: service catalogue]; support rarely needs to rescue a slow restaurant [assumed]",
      "answer": "A - the Product Lead (acting): a declined order is final, for support as well. Support can accept or cancel only while the order is waiting; after an automatic decline support can only tell the customer to reorder, which is out of scope. Lifecycle: create, change (within 10 minutes) and a silent restaurant are in; retire is n/a; if the sweeper or the orders service is down, the PRD must name a fallback. If rescue requests on auto-declined orders prove frequent, B is a later initiative.",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C6",
        "C7"
      ],
      "question": "What numbers does the outline set for success, kill and guardrail?",
      "scenario": "The brief's success line is a halving of support contacts about unanswered orders per 100 orders, counted by a support tally from two weeks before release. It gives no window, guardrail or bet threshold.",
      "example": "Success: support contacts about unanswered orders per 100 orders fall by 50% or more against the support tally, over the first 4 weeks after switch-on. Kill: fewer than 2 such contacts per 100 orders in the pre-release tally. Guardrail: the share of placed orders that restaurants accept falls by no more than 5 percentage points against the 4 weeks before switch-on.",
      "options": [
        {
          "id": "A",
          "text": "Success 50% fall over 4 weeks after switch-on; kill below 2 contacts per 100 orders in the pre-release tally; guardrail accept share down by no more than 5 points.",
          "pros": "Uses the brief's target and the Q1 conditions; can fail.",
          "cons": "The 2 per 100 and 5 points are guesses; the tally is manual and not started."
        },
        {
          "id": "B",
          "text": "As A but a 60% fall and a 3-point guardrail.",
          "pros": "Tougher bar.",
          "cons": "Tightens the brief's target without evidence; noise at low volume."
        },
        {
          "id": "C",
          "text": "The PM gives the numbers.",
          "pros": "Exact.",
          "cons": "Needs numbers only the PM has."
        }
      ],
      "recommendation": "A - uses the brief's own target and gives a stop signal; guesses are carried as assumptions.",
      "rests_on": "success target is a 50% fall in contacts per 100 orders [observed: brief]; a manual support tally exists from two weeks before release [assumed]; fewer than 2 contacts per 100 orders is too rare to justify a wave [assumed]; a 5-point fall in accept share would show harm to restaurants [assumed]",
      "answer": "A, with two changes - the Product Lead (acting). Numbers stay as proposed and are guesses until the tally exists. Change 1: the kill reads at the release gate, not before the PRD is signed, because the tally starts only two weeks before release. Change 2: at about 2 per 100 a halving is about 1 per 100, which small volumes cannot tell from noise, so the outline states the order count per 4-week window and success is read only above a minimum count the PM sets from the tally's first volumes. B rejected: it tightens the target without evidence. C rejected: the owner has no data either.",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
