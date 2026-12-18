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

# Outline: INIT-TIF-009 Every order gets a clear yes or no quickly

## job

A customer who places an order learns soon, without calling us, whether the restaurant will make it, and still gets a clear outcome when the restaurant says nothing (Q1). Support-led phoning and a customer-app status are two ways to do that job, not the job.

Problem evidence (assumed, Q1): some restaurants answer late or never, worst at dinner time; frequency and cost per order are not measured. Source: the support lead's account (MAN-2570). Today support spots unanswered orders in the console and phones the restaurant, and cannot keep up. Shapes considered (Q5): support-first queue plus customer status (chosen, 3 repos); customer status only (does not make anyone answer, so a silent restaurant leaves the customer waiting); deadline with automatic decline (4 repos, 2 waves, a scheduler and the tablet client; outside the budget); no-build (support already cannot keep up).

## actors

Customer (placing an order and waiting); support staff (console queue, accept or cancel); restaurant staff (answer on the tablet; left out of the brief, and affected when support decides for them, Q6). Customers who closed the app are affected and unserved in this phase (later item).

## outcome

A customer sees waiting, then a yes or no, and for a silent restaurant support sees the order in a queue and answers it, so the customer is told. Support stops phoning blind.

## non-goals

Payments and refunds; courier assignment; menus and prices; ratings; anything after cooking starts (brief); reopening a cancelled order (Q4).

## success-measure

Q8: at least 95% of dinner-time orders (18:00-21:00) get a yes or no within 10 minutes, counted weekly from the answer time in the orders service, over the 4 weeks after release. Guardrail: cancelled orders at or below 15% of dinner-time orders in any week. The figures are assumed; after 2 weeks of recorded data the PM may re-set them once, recording old figure, new figure and the data.

## why-now

No dated trigger; the pain recurs at every dinner peak (Q2). If nothing ships, customers who order at dinner time still cannot tell whether the restaurant will make their food and call support; support keeps phoning restaurants and cannot keep up. Harm: high for customers, medium for support.

## kill-assumption

Fails if, on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes (Q8). Wrong behaviour: the support queue does not clear, so customers still wait with no answer. Automatic decline then moves to the top of the later list. Evidence status of the main claim (support can work a queue faster than phoning blind): assumed. A checkable fact, whether the restaurant tablet shows an order cancelled by support, is parked with the Tech Lead for the PRD gate.

## states

Order states (Q7): placed-waiting (no answer time recorded; moved by restaurant staff or support); accepted; cancelled (fixed reason, terminal here). Waiting is derived, not a stored status. Lifecycle: create in, change in, retire out (reopening), dependency-lost in (a restaurant that never answers reaches the queue). Scope ids in the manifest.

## budget

3 repos (tiffin-orders, tiffin-console, tiffin-customer-app), 1 wave, within the small appetite (Q3). Sizes by the Tech Lead (MAN-2572): this shape about 3 M; a wave is about 6 M (a stated guess).

## scope

Intent and items are in the manifest (Q4): SCP-01 record answer time and who answered; SCP-02 console queue; SCP-03 support accept or cancel with a fixed reason; SCP-04 customer sees waiting, yes or no. Fit: phased. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking, reopening a cancelled order. Later, in order: automatic decline on a deadline; push or SMS for customers who closed the app; tablet reminders. Condition: SCP-01 data must show how many orders are answered or cancelled after the customer has left the app.

## assumptions

Carried into the PRD: problem frequency and cost not measured; a wave is about 6 M; support can work a queue faster than phoning blind; no launch drives this; a notification channel may exist outside these repos; customers return to the app while they wait; support will not need free text; dinner window 18:00-21:00; the Q8 figures; and unchecked (none): whether the restaurant tablet shows an order cancelled by support (parked, Tech Lead, by the PRD gate; if no, the PRD adds a notice or limits support's cancel power). The PRD also names the starting cancel reasons and how long answer-time data is kept.

## adjacent

None. docs/prd holds no live PRD, so no line is touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked Q1 | job rewritten without the solution words; PM confirmed |
| C2 | asked Q2 | no trigger in the brief; PM went on with none |
| C3 | asked Q5 | four shapes, chosen inside the budget |
| C4 | asked Q6 | customer view, answer-time data, restaurant staff left out |
| C5 | settled | no live PRD in docs/prd |
| C6 | asked Q8 | kill threshold and wrong behaviour |
| C7 | asked Q8 | success and guardrail |
| C8 | asked Q7 | states placed-waiting, accepted, cancelled |
| C9 | asked Q7 | create, change, dependency-lost in; retire out |
| C10 | asked Q3 | 3 repos, 1 wave |
| C11 | asked Q1 | evidence assumed; workaround is phoning |
| C12 | asked Q4 | phased |

## questions

### Q1 (checks: C1, C11)

How do we record how often orders go unanswered and what each one costs? The brief gives no numbers.

When: The brief says some restaurants answer late or never and support cannot keep up at dinner, with no count or cost. Only placed_at is stored, so answer time is not recorded anywhere. The job is rewritten from the brief's sentence, so the PM confirms it.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Record the problem as assumed, evidence = the support lead's account in the brief. | No delay; honest about what we know | The size of the pain is a guess |
| **B** | Park it: the support lead confirms counts before the PRD gate. | Budget rests on real numbers | Adds a wait; nobody records the data |
| **C** | Record as assumed now and build answer-time recording first. | No wait, and fixes the measurement gap | Does not size the pain before we spend |

Example to paste: Problem: customers who place an order do not learn whether the restaurant will make it; some restaurants answer late or never, and the customer calls support. Frequency and cost per order: not measured (assumed, from the support lead's account). Today support finds unanswered orders in the console and phones the restaurant, and cannot keep up at dinner time.

Recommendation: C - the pain is credible but unmeasured; measuring is cheap and needed for the success measure anyway.

Rests on: Support cannot keep up at dinner time [observed: brief, MAN-2570]; only placed_at is stored [observed: Tech Lead, MAN-2572]; how many orders go unanswered per night [assumed]

Answer: C - record as assumed and build answer-time recording first. Appetite held at small, about 1 wave. Job rewrite confirmed, with the added line that the customer still gets a clear outcome when the restaurant says nothing. (Product Lead, answered by: acting, MAN-2573)

Answered by: acting

### Q2 (checks: C2)

Is there a date or event that makes this the time to fix it, and what happens if nothing ships?

When: The brief names no date or trigger; it only says support cannot keep up at dinner time. If nothing ships, customers who order and hear nothing keep calling support or giving up, and support keeps phoning restaurants.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Go on with no dated trigger; the standing trigger is the nightly dinner peak. Harm: high for customers, medium for support. | Honest; no invented date | No urgency premium |
| **B** | Name a trigger: a date or event the owner gives. | Gives a deadline | Needs a real date |
| **C** | Go on with no trigger and mark harm low. | Fits a small appetite | Understates harm to customers |

Example to paste: Why now: no dated trigger; the pain recurs at every dinner peak. If nothing ships, customers who order at dinner time still cannot tell whether the restaurant will make their food and call support; support keeps phoning restaurants and cannot keep up.

Recommendation: A - the brief has no date and one should not be invented; harm to a customer with no answer is high.

Rests on: Support cannot keep up at dinner time [observed: brief, MAN-2570]; no launch or date drives this [assumed]

Answer: A - no dated trigger; the standing trigger is the nightly dinner peak. Harm if nothing ships: high for customers, medium for support. (Product Lead, answered by: acting, MAN-2574)

Answered by: acting

### Q3 (checks: C10)

How big may this item get, in repos and waves, before a shape is chosen?

When: Appetite held at small, about 1 wave (Q1). The Tech Lead sized shapes: deadline with automatic decline 4 repos about 5.5 M; support-first queue plus customer status 3 repos about 3 M; customer status only 1 repo about 1 M (MAN-2572; a wave is about 6 M, a stated guess).

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | 1 repo, 1 wave (fits only customer status only). | Smallest, fastest | Silence stays unsolved |
| **B** | 3 repos, 1 wave (fits the support-first queue and customer status). | Fits the small appetite; covers the whole job | Silence is handled by support, not automatically |
| **C** | 4 repos, 2 waves (fits the deadline shape; raises appetite to medium). | Silent restaurants get an automatic outcome | Doubles the budget on an unmeasured problem |

Example to paste: Budget: 3 repos (orders, console, customer-app), 1 wave, within the small appetite. Shapes needing a scheduler or the restaurant tablet are later.

Recommendation: B - the smallest budget that does the whole job and fits the small appetite.

Rests on: Sizes come from reading the code, no tests exist [observed: Tech Lead, MAN-2572]; a wave is about 6 M [assumed]; appetite small [observed: Q1]

Answer: B - 3 repos (orders, console, customer-app), 1 wave, within the small appetite. Automatic decline and tablet or scheduler work wait for a later initiative. (Product Lead, answered by: acting, MAN-2575)

Answered by: acting

### Q4 (checks: C12)

Which items are in, out and later, so the initiative fits 3 repos and 1 wave?

When: The brief lists its scope in prose, not as items. Items proposed: SCP-01 record answer time and who answered; SCP-02 console queue of unanswered orders; SCP-03 support accepts or cancels from the queue with a reason; SCP-04 customer sees waiting, yes or no.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept the list as proposed, fit phased. | Fits 1 wave; each item useful alone | A customer who closes the app learns nothing until push or SMS ships |
| **B** | Accept A and pull push or SMS into scope. | Closes the biggest customer gap | Adds an L and raises the budget to 2 waves |
| **C** | Only SCP-01..03 (support side). | Smallest | Customer still not told, against the brief's intent |

Example to paste: Scope: SCP-01..SCP-04 now. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking, reopening a cancelled order. Later: automatic decline on a deadline, push or SMS for customers who closed the app, tablet reminders. Fit: phased.

Recommendation: A - stays in 1 wave and every item is useful alone.

Rests on: No push or SMS code in the six repos [observed: Tech Lead, MAN-2572]; a notification channel exists outside these repos [assumed]; customers return to the app while they wait [assumed]

Answer: A - accepted as proposed, fit phased. Later, in order: automatic decline on a deadline; push or SMS; tablet reminders. Condition: SCP-01 data must show how many orders are answered or cancelled after the customer has left the app, which decides whether push or SMS moves up. (Product Lead, answered by: acting, MAN-2576)

Answered by: acting

### Q5 (checks: C1, C3)

Which way of doing the job do we build, inside 3 repos and 1 wave?

When: One job, so no bundle. Shapes: support-first queue plus customer status (3 repos, about 3 M); customer status only (1 repo, about 1 M); no-build; deadline with automatic decline (4 repos, 2 waves, not inside this budget).

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Support-first queue plus customer status. | Covers the whole job inside the budget; builds the answer-time data | Silence is resolved by people; a queue can grow at a busy dinner |
| **B** | Customer status only. | Smallest | A silent restaurant leaves the customer waiting forever |
| **C** | No-build. | Costs nothing | Support already cannot keep up |

Example to paste: Shape chosen: support-first queue plus customer status (orders, console, customer-app, 1 wave). Not chosen: customer status only (leaves a silent restaurant unsolved); no-build (support cannot keep up); automatic decline on a deadline (4 repos and 2 waves, a scheduler and the tablet client; first in the later list).

Recommendation: A - the only shape inside the budget that does the whole job.

Rests on: Sizes from reading the code, no tests [observed: Tech Lead, MAN-2572]; support can work a queue faster than phoning blind [assumed]; a wave is about 6 M [assumed]

Answer: A - support-first queue plus customer status (orders, console, customer-app, 1 wave). (Product Lead, answered by: acting, MAN-2577)

Answered by: acting

### Q6 (checks: C4, C5)

Which of the things this shape keeps or shows to people who did not enter them do we accept?

When: The shape keeps answer time and who answered on each order (seen by support); shows the customer elapsed wait and, on a support cancel, a reason; and lets support decide for the restaurant, whose staff the brief leaves out. docs/prd has no live PRD, so no adjacent line changes.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept the data and the customer view with a fixed list of cancel reasons (no free text); accept support deciding for the restaurant with the tablet check parked for the Tech Lead. | Safe reason for the customer; restaurant risk checked, not guessed | Fixed list may not fit every case; one more fact to check |
| **B** | Accept the data only; customer sees status and wait but no reason. | Smallest exposure | Customer told no without a why; calls return |
| **C** | Accept the data and a free-text reason shown to the customer. | Most flexible | Unreviewed staff text reaches customers |

Example to paste: Kept: answer time and who answered, on the order, in the orders service; seen by support and used only to count waits. Shown to the customer: waiting time and, on a support cancel, a reason from a fixed list. Actors left out: restaurant staff. Adjacent PRDs: none.

Recommendation: A - answers the customer's why without staff text; the tablet fact can be checked from code.

Rests on: docs/prd has no live PRD [observed: read this run]; only placed_at is stored [observed: Tech Lead, MAN-2572]; whether the tablet shows an order cancelled by support [none: unchecked]; support will not need free text [assumed]

Answer: A - fixed list of cancel reasons, no free text. Support deciding for the restaurant accepted on one condition: the Tech Lead checks before the PRD gate whether the restaurant tablet shows an order cancelled by support; if not, the PRD adds a notice or limits support's cancel power. The PRD also names the starting reasons list and how long the data is kept. (Product Lead, answered by: acting, MAN-2578)

Answered by: acting

### Q7 (checks: C8, C9)

Which states of an order does this shape touch, who moves them, and which lifecycle stages are in or out?

When: The brief says a restaurant accepts or rejects a new order and support can accept or cancel it, but does not define unanswered. The Tech Lead found a placed order can move to cancelled with a cancel_reason and no new status is needed.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Waiting is derived (placed with no answer time), no new status; reopen out. | No new status, no tiffin-common bump | The waiting rule must be applied the same everywhere |
| **B** | Make waiting a stored status. | One value to read | An L: tiffin-common bump, three services re-pinned, customer app breaks first; breaks the budget |
| **C** | As A, and put reopening in scope. | Support can correct a mistaken cancel | A second message to a customer already told no |

Example to paste: Order states touched: placed (waiting means no answer time recorded; moved by restaurant staff on the tablet or by support), accepted, cancelled (fixed reason; terminal here). Lifecycle: create in, change in, retire out, dependency-lost in.

Recommendation: A - no new status is needed and a stored status would break the budget.

Rests on: A declined order can move from placed to cancelled with cancel_reason [observed: Tech Lead, MAN-2572]; the customer app shows a blank page for an unknown status [observed: Tech Lead, MAN-2572]; cooking and later are out of scope [observed: brief, MAN-2570]

Answer: A - waiting is not a stored status; it means an order in placed with no answer time recorded. States touched: placed, accepted, cancelled (fixed reason, terminal here). Lifecycle: create, change and dependency-lost in; retire (reopening) out. (Product Lead, answered by: acting, MAN-2579)

Answered by: acting

### Q8 (checks: C6, C7)

What number says this worked, what number says the shape is wrong, and what must not get worse?

When: The brief gives no number and nothing records wait times today, so there is no baseline. Counting uses only the answer time SCP-01 records in the orders service (no new data flow).

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | The numbers above (success, kill, guardrail). | Can fail; uses data SCP-01 records; guardrail stops cancelling to hit the target | Figures are guesses until a baseline exists |
| **B** | Set the numbers after two weeks of recorded answer times. | Rests on real data | PRD signs with no number |
| **C** | Count only a fall in support calls to restaurants. | Matches the brief's pain | Calls are not recorded; no guardrail |

Example to paste: Success: at least 95% of dinner-time orders (18:00-21:00) get a yes or no within 10 minutes of being placed, counted weekly from the answer time in the orders service, over the 4 weeks after release. Kill: on 3 or more dinner services in those 4 weeks, more than 10% of orders are still unanswered after 15 minutes. Guardrail: cancelled orders stay at or below 15% of dinner-time orders in any week.

Recommendation: A - the only option with numbers that can fail and a guardrail, on data we record anyway.

Rests on: Only placed_at is stored, no baseline [observed: Tech Lead, MAN-2572]; dinner window 18:00-21:00 [assumed]; the 95%, 10-minute, 10%, 15-minute and 15% figures [assumed]; support can work a queue faster than phoning blind [assumed]

Answer: A - success at least 95% of dinner-time orders answered within 10 minutes (4 weeks, weekly); kill: 3 or more dinner services with more than 10% unanswered after 15 minutes, then automatic decline moves to the top of the later list; guardrail: cancelled orders at or below 15% of dinner-time orders in any week. After the first 2 weeks of recorded data the PM may re-set the figures once, recording old figure, new figure and the data. (Product Lead, answered by: acting, MAN-2580)

Answered by: acting

## manifest

```json
{
  "id": "INIT-TIF-009",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "learn-whether-order-is-coming",
      "actor": "customer"
    }
  ],
  "shapes": [
    {
      "name": "support-first-queue-plus-customer-status",
      "jobs": [
        "learn-whether-order-is-coming"
      ],
      "repos": [
        "tiffin-orders",
        "tiffin-console",
        "tiffin-customer-app"
      ],
      "verdict": "chosen",
      "q": "Q5",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04"
      ]
    },
    {
      "name": "customer-status-only",
      "jobs": [
        "learn-whether-order-is-coming"
      ],
      "repos": [
        "tiffin-customer-app"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "deadline-with-automatic-decline",
      "jobs": [
        "learn-whether-order-is-coming"
      ],
      "repos": [
        "tiffin-orders",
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
      "what": "elapsed wait and, on a support cancel, a reason from a fixed list shown to the customer",
      "who": "customer, who did not enter them",
      "q": "Q6"
    },
    {
      "what": "an order accepted or cancelled by support on the restaurant's behalf",
      "who": "restaurant staff, who did not decide it",
      "q": "Q6"
    }
  ],
  "data_flows": [
    {
      "data": "answer time and who answered, kept on each order",
      "to": "server-store",
      "who_can_see": "support staff in the console",
      "q": "Q6"
    }
  ],
  "problem": {
    "frequency": "not measured; some restaurants answer late or never, worst at dinner time",
    "cost": "customers wait without knowing and call support; support phones restaurants and cannot keep up at dinner",
    "source": "the support lead's account in the brief (MAN-2570)",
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
    "intent": "A customer who orders learns soon, without calling us, whether the restaurant will make the order; when the restaurant says nothing, support sees it and the customer still gets a clear outcome.",
    "fit": "phased",
    "q": "Q4",
    "in": [
      {
        "id": "SCP-01",
        "what": "record when the restaurant answered and who answered",
        "settled_by": "Q4"
      },
      {
        "id": "SCP-02",
        "what": "console queue of unanswered orders, longest wait first",
        "settled_by": "Q4"
      },
      {
        "id": "SCP-03",
        "what": "support accepts or cancels an unanswered order from the queue, with a reason from a fixed list",
        "settled_by": "Q4"
      },
      {
        "id": "SCP-04",
        "what": "customer app shows waiting, yes or no, with elapsed wait",
        "settled_by": "Q4"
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
      },
      {
        "what": "reopening a cancelled order",
        "why": "the customer was already told no; a second message",
        "settled_by": "Q4"
      }
    ],
    "later": [
      {
        "what": "automatic decline on a deadline",
        "why": "needs a scheduler (an L) and 4 repos, 2 waves; first in the later list",
        "settled_by": "Q4"
      },
      {
        "what": "push or SMS for a customer who closed the app",
        "why": "needs a new notification channel (an L); none exists in these repos",
        "settled_by": "Q4"
      },
      {
        "what": "restaurant tablet reminders",
        "why": "the tablet client is not in these repos",
        "settled_by": "Q4"
      }
    ]
  },
  "states": [
    {
      "name": "placed-waiting",
      "meaning": "the order exists and has no answer time recorded: nobody at the restaurant or in support has accepted or cancelled it",
      "mover": "restaurant staff on the tablet, or support in the console",
      "settled_by": "Q7",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-04"
      ]
    },
    {
      "name": "accepted",
      "meaning": "the restaurant, or support for it, said yes; answer time and who answered are recorded",
      "mover": "restaurant staff or support",
      "settled_by": "Q7",
      "scope": [
        "SCP-01",
        "SCP-03",
        "SCP-04"
      ]
    },
    {
      "name": "cancelled",
      "meaning": "the restaurant rejected the order or support cancelled it, with a reason from a fixed list; terminal here",
      "mover": "restaurant staff or support",
      "settled_by": "Q7",
      "scope": [
        "SCP-01",
        "SCP-03",
        "SCP-04"
      ]
    }
  ],
  "lifecycle": {
    "entity": "order",
    "stages": {
      "create": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01",
          "SCP-04"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01",
          "SCP-02",
          "SCP-03"
        ]
      },
      "retire": {
        "scope": "out",
        "why": "reopening a cancelled order is out: the customer was already told no",
        "q": "Q7"
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-02",
          "SCP-03"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "at least 95% of dinner-time orders (18:00-21:00) get a yes or no within 10 minutes of being placed, counted weekly from the answer time in the orders service, over the 4 weeks after release",
      "q": "Q8"
    },
    {
      "for": "kill",
      "value": "on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes",
      "behaviour": "the support queue does not clear, so customers still wait with no answer while orders sit in a full queue",
      "q": "Q8"
    },
    {
      "for": "guardrail",
      "value": "cancelled orders (any reason) stay at or below 15% of dinner-time orders in any week",
      "q": "Q8"
    }
  ],
  "assumptions": [
    {
      "fact": "how many orders go unanswered per night",
      "evidence": "assumed",
      "of": "problem"
    },
    {
      "fact": "a wave is about 6 M",
      "evidence": "assumed"
    },
    {
      "fact": "support can work a queue faster than phoning blind",
      "evidence": "assumed"
    },
    {
      "fact": "no launch or date drives this",
      "evidence": "assumed"
    },
    {
      "fact": "a notification channel exists outside these repos",
      "evidence": "assumed"
    },
    {
      "fact": "customers return to the app while they wait",
      "evidence": "assumed"
    },
    {
      "fact": "support will not need free text",
      "evidence": "assumed"
    },
    {
      "fact": "dinner window 18:00-21:00",
      "evidence": "assumed"
    },
    {
      "fact": "the 95%, 10-minute, 10%, 15-minute and 15% figures",
      "evidence": "assumed"
    },
    {
      "fact": "whether the tablet shows an order cancelled by support",
      "evidence": "none"
    }
  ],
  "parked": [
    {
      "check": "C4",
      "fact": "whether the restaurant tablet shows an order cancelled by support",
      "who": "Tech Lead",
      "by": "prd gate",
      "if_no": "the PRD adds a notice to the restaurant or limits support's power to cancel"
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
      "q": "Q5"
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
      "q": "Q4"
    }
  },
  "questions": [
    {
      "id": "Q1",
      "checks": [
        "C1",
        "C11"
      ],
      "question": "How do we record how often orders go unanswered and what each one costs? The brief gives no numbers.",
      "scenario": "The brief says some restaurants answer late or never and support cannot keep up at dinner, with no count or cost. Only placed_at is stored, so answer time is not recorded anywhere. The job is rewritten from the brief's sentence, so the PM confirms it.",
      "example": "Problem: customers who place an order do not learn whether the restaurant will make it; some restaurants answer late or never, and the customer calls support. Frequency and cost per order: not measured (assumed, from the support lead's account). Today support finds unanswered orders in the console and phones the restaurant, and cannot keep up at dinner time.",
      "options": [
        {
          "id": "A",
          "text": "Record the problem as assumed, evidence = the support lead's account in the brief.",
          "pros": "No delay; honest about what we know",
          "cons": "The size of the pain is a guess"
        },
        {
          "id": "B",
          "text": "Park it: the support lead confirms counts before the PRD gate.",
          "pros": "Budget rests on real numbers",
          "cons": "Adds a wait; nobody records the data"
        },
        {
          "id": "C",
          "text": "Record as assumed now and build answer-time recording first.",
          "pros": "No wait, and fixes the measurement gap",
          "cons": "Does not size the pain before we spend"
        }
      ],
      "recommendation": "C - the pain is credible but unmeasured; measuring is cheap and needed for the success measure anyway.",
      "rests_on": "Support cannot keep up at dinner time [observed: brief, MAN-2570]; only placed_at is stored [observed: Tech Lead, MAN-2572]; how many orders go unanswered per night [assumed]",
      "answer": "C - record as assumed and build answer-time recording first. Appetite held at small, about 1 wave. Job rewrite confirmed, with the added line that the customer still gets a clear outcome when the restaurant says nothing. (Product Lead, answered by: acting, MAN-2573)",
      "answered_by": "acting"
    },
    {
      "id": "Q2",
      "checks": [
        "C2"
      ],
      "question": "Is there a date or event that makes this the time to fix it, and what happens if nothing ships?",
      "scenario": "The brief names no date or trigger; it only says support cannot keep up at dinner time. If nothing ships, customers who order and hear nothing keep calling support or giving up, and support keeps phoning restaurants.",
      "example": "Why now: no dated trigger; the pain recurs at every dinner peak. If nothing ships, customers who order at dinner time still cannot tell whether the restaurant will make their food and call support; support keeps phoning restaurants and cannot keep up.",
      "options": [
        {
          "id": "A",
          "text": "Go on with no dated trigger; the standing trigger is the nightly dinner peak. Harm: high for customers, medium for support.",
          "pros": "Honest; no invented date",
          "cons": "No urgency premium"
        },
        {
          "id": "B",
          "text": "Name a trigger: a date or event the owner gives.",
          "pros": "Gives a deadline",
          "cons": "Needs a real date"
        },
        {
          "id": "C",
          "text": "Go on with no trigger and mark harm low.",
          "pros": "Fits a small appetite",
          "cons": "Understates harm to customers"
        }
      ],
      "recommendation": "A - the brief has no date and one should not be invented; harm to a customer with no answer is high.",
      "rests_on": "Support cannot keep up at dinner time [observed: brief, MAN-2570]; no launch or date drives this [assumed]",
      "answer": "A - no dated trigger; the standing trigger is the nightly dinner peak. Harm if nothing ships: high for customers, medium for support. (Product Lead, answered by: acting, MAN-2574)",
      "answered_by": "acting"
    },
    {
      "id": "Q3",
      "checks": [
        "C10"
      ],
      "question": "How big may this item get, in repos and waves, before a shape is chosen?",
      "scenario": "Appetite held at small, about 1 wave (Q1). The Tech Lead sized shapes: deadline with automatic decline 4 repos about 5.5 M; support-first queue plus customer status 3 repos about 3 M; customer status only 1 repo about 1 M (MAN-2572; a wave is about 6 M, a stated guess).",
      "example": "Budget: 3 repos (orders, console, customer-app), 1 wave, within the small appetite. Shapes needing a scheduler or the restaurant tablet are later.",
      "options": [
        {
          "id": "A",
          "text": "1 repo, 1 wave (fits only customer status only).",
          "pros": "Smallest, fastest",
          "cons": "Silence stays unsolved"
        },
        {
          "id": "B",
          "text": "3 repos, 1 wave (fits the support-first queue and customer status).",
          "pros": "Fits the small appetite; covers the whole job",
          "cons": "Silence is handled by support, not automatically"
        },
        {
          "id": "C",
          "text": "4 repos, 2 waves (fits the deadline shape; raises appetite to medium).",
          "pros": "Silent restaurants get an automatic outcome",
          "cons": "Doubles the budget on an unmeasured problem"
        }
      ],
      "recommendation": "B - the smallest budget that does the whole job and fits the small appetite.",
      "rests_on": "Sizes come from reading the code, no tests exist [observed: Tech Lead, MAN-2572]; a wave is about 6 M [assumed]; appetite small [observed: Q1]",
      "answer": "B - 3 repos (orders, console, customer-app), 1 wave, within the small appetite. Automatic decline and tablet or scheduler work wait for a later initiative. (Product Lead, answered by: acting, MAN-2575)",
      "answered_by": "acting"
    },
    {
      "id": "Q4",
      "checks": [
        "C12"
      ],
      "question": "Which items are in, out and later, so the initiative fits 3 repos and 1 wave?",
      "scenario": "The brief lists its scope in prose, not as items. Items proposed: SCP-01 record answer time and who answered; SCP-02 console queue of unanswered orders; SCP-03 support accepts or cancels from the queue with a reason; SCP-04 customer sees waiting, yes or no.",
      "example": "Scope: SCP-01..SCP-04 now. Out: payments and refunds, couriers, menus and prices, ratings, anything after cooking, reopening a cancelled order. Later: automatic decline on a deadline, push or SMS for customers who closed the app, tablet reminders. Fit: phased.",
      "options": [
        {
          "id": "A",
          "text": "Accept the list as proposed, fit phased.",
          "pros": "Fits 1 wave; each item useful alone",
          "cons": "A customer who closes the app learns nothing until push or SMS ships"
        },
        {
          "id": "B",
          "text": "Accept A and pull push or SMS into scope.",
          "pros": "Closes the biggest customer gap",
          "cons": "Adds an L and raises the budget to 2 waves"
        },
        {
          "id": "C",
          "text": "Only SCP-01..03 (support side).",
          "pros": "Smallest",
          "cons": "Customer still not told, against the brief's intent"
        }
      ],
      "recommendation": "A - stays in 1 wave and every item is useful alone.",
      "rests_on": "No push or SMS code in the six repos [observed: Tech Lead, MAN-2572]; a notification channel exists outside these repos [assumed]; customers return to the app while they wait [assumed]",
      "answer": "A - accepted as proposed, fit phased. Later, in order: automatic decline on a deadline; push or SMS; tablet reminders. Condition: SCP-01 data must show how many orders are answered or cancelled after the customer has left the app, which decides whether push or SMS moves up. (Product Lead, answered by: acting, MAN-2576)",
      "answered_by": "acting"
    },
    {
      "id": "Q5",
      "checks": [
        "C1",
        "C3"
      ],
      "question": "Which way of doing the job do we build, inside 3 repos and 1 wave?",
      "scenario": "One job, so no bundle. Shapes: support-first queue plus customer status (3 repos, about 3 M); customer status only (1 repo, about 1 M); no-build; deadline with automatic decline (4 repos, 2 waves, not inside this budget).",
      "example": "Shape chosen: support-first queue plus customer status (orders, console, customer-app, 1 wave). Not chosen: customer status only (leaves a silent restaurant unsolved); no-build (support cannot keep up); automatic decline on a deadline (4 repos and 2 waves, a scheduler and the tablet client; first in the later list).",
      "options": [
        {
          "id": "A",
          "text": "Support-first queue plus customer status.",
          "pros": "Covers the whole job inside the budget; builds the answer-time data",
          "cons": "Silence is resolved by people; a queue can grow at a busy dinner"
        },
        {
          "id": "B",
          "text": "Customer status only.",
          "pros": "Smallest",
          "cons": "A silent restaurant leaves the customer waiting forever"
        },
        {
          "id": "C",
          "text": "No-build.",
          "pros": "Costs nothing",
          "cons": "Support already cannot keep up"
        }
      ],
      "recommendation": "A - the only shape inside the budget that does the whole job.",
      "rests_on": "Sizes from reading the code, no tests [observed: Tech Lead, MAN-2572]; support can work a queue faster than phoning blind [assumed]; a wave is about 6 M [assumed]",
      "answer": "A - support-first queue plus customer status (orders, console, customer-app, 1 wave). (Product Lead, answered by: acting, MAN-2577)",
      "answered_by": "acting"
    },
    {
      "id": "Q6",
      "checks": [
        "C4",
        "C5"
      ],
      "question": "Which of the things this shape keeps or shows to people who did not enter them do we accept?",
      "scenario": "The shape keeps answer time and who answered on each order (seen by support); shows the customer elapsed wait and, on a support cancel, a reason; and lets support decide for the restaurant, whose staff the brief leaves out. docs/prd has no live PRD, so no adjacent line changes.",
      "example": "Kept: answer time and who answered, on the order, in the orders service; seen by support and used only to count waits. Shown to the customer: waiting time and, on a support cancel, a reason from a fixed list. Actors left out: restaurant staff. Adjacent PRDs: none.",
      "options": [
        {
          "id": "A",
          "text": "Accept the data and the customer view with a fixed list of cancel reasons (no free text); accept support deciding for the restaurant with the tablet check parked for the Tech Lead.",
          "pros": "Safe reason for the customer; restaurant risk checked, not guessed",
          "cons": "Fixed list may not fit every case; one more fact to check"
        },
        {
          "id": "B",
          "text": "Accept the data only; customer sees status and wait but no reason.",
          "pros": "Smallest exposure",
          "cons": "Customer told no without a why; calls return"
        },
        {
          "id": "C",
          "text": "Accept the data and a free-text reason shown to the customer.",
          "pros": "Most flexible",
          "cons": "Unreviewed staff text reaches customers"
        }
      ],
      "recommendation": "A - answers the customer's why without staff text; the tablet fact can be checked from code.",
      "rests_on": "docs/prd has no live PRD [observed: read this run]; only placed_at is stored [observed: Tech Lead, MAN-2572]; whether the tablet shows an order cancelled by support [none: unchecked]; support will not need free text [assumed]",
      "answer": "A - fixed list of cancel reasons, no free text. Support deciding for the restaurant accepted on one condition: the Tech Lead checks before the PRD gate whether the restaurant tablet shows an order cancelled by support; if not, the PRD adds a notice or limits support's cancel power. The PRD also names the starting reasons list and how long the data is kept. (Product Lead, answered by: acting, MAN-2578)",
      "answered_by": "acting"
    },
    {
      "id": "Q7",
      "checks": [
        "C8",
        "C9"
      ],
      "question": "Which states of an order does this shape touch, who moves them, and which lifecycle stages are in or out?",
      "scenario": "The brief says a restaurant accepts or rejects a new order and support can accept or cancel it, but does not define unanswered. The Tech Lead found a placed order can move to cancelled with a cancel_reason and no new status is needed.",
      "example": "Order states touched: placed (waiting means no answer time recorded; moved by restaurant staff on the tablet or by support), accepted, cancelled (fixed reason; terminal here). Lifecycle: create in, change in, retire out, dependency-lost in.",
      "options": [
        {
          "id": "A",
          "text": "Waiting is derived (placed with no answer time), no new status; reopen out.",
          "pros": "No new status, no tiffin-common bump",
          "cons": "The waiting rule must be applied the same everywhere"
        },
        {
          "id": "B",
          "text": "Make waiting a stored status.",
          "pros": "One value to read",
          "cons": "An L: tiffin-common bump, three services re-pinned, customer app breaks first; breaks the budget"
        },
        {
          "id": "C",
          "text": "As A, and put reopening in scope.",
          "pros": "Support can correct a mistaken cancel",
          "cons": "A second message to a customer already told no"
        }
      ],
      "recommendation": "A - no new status is needed and a stored status would break the budget.",
      "rests_on": "A declined order can move from placed to cancelled with cancel_reason [observed: Tech Lead, MAN-2572]; the customer app shows a blank page for an unknown status [observed: Tech Lead, MAN-2572]; cooking and later are out of scope [observed: brief, MAN-2570]",
      "answer": "A - waiting is not a stored status; it means an order in placed with no answer time recorded. States touched: placed, accepted, cancelled (fixed reason, terminal here). Lifecycle: create, change and dependency-lost in; retire (reopening) out. (Product Lead, answered by: acting, MAN-2579)",
      "answered_by": "acting"
    },
    {
      "id": "Q8",
      "checks": [
        "C6",
        "C7"
      ],
      "question": "What number says this worked, what number says the shape is wrong, and what must not get worse?",
      "scenario": "The brief gives no number and nothing records wait times today, so there is no baseline. Counting uses only the answer time SCP-01 records in the orders service (no new data flow).",
      "example": "Success: at least 95% of dinner-time orders (18:00-21:00) get a yes or no within 10 minutes of being placed, counted weekly from the answer time in the orders service, over the 4 weeks after release. Kill: on 3 or more dinner services in those 4 weeks, more than 10% of orders are still unanswered after 15 minutes. Guardrail: cancelled orders stay at or below 15% of dinner-time orders in any week.",
      "options": [
        {
          "id": "A",
          "text": "The numbers above (success, kill, guardrail).",
          "pros": "Can fail; uses data SCP-01 records; guardrail stops cancelling to hit the target",
          "cons": "Figures are guesses until a baseline exists"
        },
        {
          "id": "B",
          "text": "Set the numbers after two weeks of recorded answer times.",
          "pros": "Rests on real data",
          "cons": "PRD signs with no number"
        },
        {
          "id": "C",
          "text": "Count only a fall in support calls to restaurants.",
          "pros": "Matches the brief's pain",
          "cons": "Calls are not recorded; no guardrail"
        }
      ],
      "recommendation": "A - the only option with numbers that can fail and a guardrail, on data we record anyway.",
      "rests_on": "Only placed_at is stored, no baseline [observed: Tech Lead, MAN-2572]; dinner window 18:00-21:00 [assumed]; the 95%, 10-minute, 10%, 15-minute and 15% figures [assumed]; support can work a queue faster than phoning blind [assumed]",
      "answer": "A - success at least 95% of dinner-time orders answered within 10 minutes (4 weeks, weekly); kill: 3 or more dinner services with more than 10% unanswered after 15 minutes, then automatic decline moves to the top of the later list; guardrail: cancelled orders at or below 15% of dinner-time orders in any week. After the first 2 weeks of recorded data the PM may re-set the figures once, recording old figure, new figure and the data. (Product Lead, answered by: acting, MAN-2580)",
      "answered_by": "acting"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
