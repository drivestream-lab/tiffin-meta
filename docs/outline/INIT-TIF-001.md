---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.9
kind: feature
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: 0xbeefdead
model: claude-sonnet-5-5
---

# INIT-TIF-001 — Every order gets a clear yes or no quickly

## job

**The job:** a customer who has placed an order learns soon, without calling us, whether the restaurant will make it (Q1: the job as rewritten was accepted). The brief's own sentence ("every order gets a clear yes or no quickly") names the answer; the job is the customer's knowing.

**Who hurts:** the customer, who waits not knowing if food is coming; support, who spot unanswered orders in the console and phone restaurants, and cannot keep up at dinner time.

**Evidence** (Q1, `assumed`): the support lead's report in the brief. Frequency, cost per occurrence and any count are not known. **Workaround today:** support spots unanswered orders in the console and phones the restaurant.

**Shapes considered** (priced in repos, round 1): (a) a time limit after which an unanswered order ends as declined, plus customer status (tiffin-orders, tiffin-customer-app); (b) the same but silence counts as accepted; (c) customer status only, no time limit; (d) time limit then hand to support, which adds tiffin-console and is over budget; (e) no-build, keep phoning. Chosen: (a), Q3.

## actors

- **Customer** — places the order, sees waiting and then the answer.
- **Restaurant staff** — accept or reject on the tablet. The brief leaves them out as people affected by the shape: under the chosen shape an order they never touched can end as declined (Q4).
- **The orders service** — moves an unanswered order to declined when the time is up.
- **Support** — today phone restaurants from the console. Their new tools are later, not in this phase.

## outcome

A customer who orders sees that the restaurant has not yet answered, and within the set time gets one of three things: accepted, rejected, or "not confirmed by the restaurant". Support is no longer the only way an unanswered order gets resolved.

## why-now

No dated trigger (Q1). The standing occasion is the dinner-time peak, when phoning restaurants fails. If nothing ships: harm is high for customers, who cannot tell if food is coming, and medium for support, who cannot keep up.

## non-goals

Out of this item (see `scope`): payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking; support stepping in with new console tools and restaurant reminders on the tablet, which are later.

## kill-assumption

**Fails if** more than 10% of new orders end declined for no answer in any 2 weeks (Q6). **Wrong behaviour of the shape:** it cancels orders that restaurants would have made, only slower than 5 minutes. **Status of the brief's main claim:** that some restaurants answer late or never is `assumed`; there is no baseline of how many orders go unanswered or how long answers take. The PRD's first task is to count the unanswered share and answer times from the order records before launch, and to re-set the numbers if the count contradicts them.

## success-measure

**Counted:** the share of new orders that get accepted, rejected or declined-for-no-answer within 5 minutes of being placed. **Threshold:** at least 95%, over 4 weeks, dinner peak reported separately (Q6). **Lands in:** the orders service's own order records (placed time and first answer or timeout); no new data flow. **Guardrail:** the share of orders accepted by restaurants does not fall more than 3 points against the 4 weeks before launch. The late-accept rate (a restaurant answering after the time) is also counted, since nobody knows it.

## states

Primary entity: the order. Meanings and movers (Q5; the first three are quoted from the brief: "a new order shows on the restaurant's tablet and someone there accepts or rejects it"):

- **waiting for the restaurant** — placed, no answer yet; moved by the order being placed.
- **accepted** — the restaurant said yes; moved by restaurant staff.
- **rejected** — the restaurant said no; moved by restaurant staff.
- **declined for no answer** — the set time passed with no answer; moved by the system, and **final**: a later accept is refused (Q5, A). Staff are not told why; this is a known limitation.

**Lifecycle** (Q5): create — in (SCP-01); change — out, customer edits or cancels while waiting are not in the brief; retire — out, anything after cooking starts is out of scope in the brief; dependency lost — in, the restaurant never answers (SCP-01).

## budget

2 repos, 1 wave (Q2): tiffin-orders and tiffin-customer-app. tiffin-common counts as a third repo only if OrderStatus needs a new value; if it does, that is a budget change and goes back to the Product Lead.

## scope

**Intent:** every new order gets an answer or a defined no-answer outcome within a set time, and the customer sees it. Fit: **phased** (Q2).

- **SCP-01** — every new order gets an answer, or ends declined for no answer after 5 minutes.
- **SCP-02** — the customer sees waiting, then the answer, with the message "not confirmed by the restaurant" for a no-answer order (Q4).

**Out of scope:** payments and refunds (brief; a refund implied by a declined order needs an owner at the PRD gate); courier choice (brief); menus and prices (brief); ratings (brief); anything after cooking starts (brief).

**Later:** support stepping in from the console on orders past the time limit (needs tiffin-console, over budget); restaurant reminders on the tablet and telling restaurants why an order ended (needs tiffin-restaurants, over budget).

## assumptions

- Restaurants leave some orders unanswered, worst at dinner time — `assumed`, the support lead's report only (problem).
- Today's unanswered share and answer times — `none`, never counted.
- The orders service can record a timeout outcome without changing OrderStatus — `assumed`; if not, tiffin-common is a third repo.
- The orders service can refuse a late accept — `assumed`; if not, the 5-minute number is not final.
- The orders service already records when an answer arrives, so the count needs no new data — `assumed`.
- The console can already accept or cancel an order for a restaurant — `assumed`, catalogue description only; matters for the later phase.
- Whether the restaurant tablet already shows ended orders — `none`; matters for the later phase.
- Whether any customer wording about charges is a promise needing the Legal Adviser's answer — `assumed`; the chosen wording makes no such promise.

## adjacent

None. There are no live PRDs in `docs/prd/`.

## challenge

| Check | Verdict | Question | Evidence |
|---|---|---|---|
| C1 | settled | — | one job, one actor (customer); rewrite confirmed in Q1 |
| C2 | asked | Q1 | no trigger; the PM went on without one, harm high for customers |
| C3 | asked | Q3 | five shapes, (a) chosen |
| C4 | asked | Q4 | customer message and restaurant staff exposures accepted |
| C5 | settled | — | no live PRDs to touch |
| C6 | asked | Q6 | kill: more than 10% declined for no answer in 2 weeks |
| C7 | asked | Q6 | 95% within 5 minutes over 4 weeks, with guardrail |
| C8 | asked | Q5 | late accept not in the brief; timeout final |
| C9 | asked | Q5 | create and dependency lost in, change and retire out |
| C10 | asked | Q2 | 2 repos, 1 wave |
| C11 | asked | Q1 | evidence `assumed`, from the brief only |
| C12 | asked | Q2 | phased, two items in, two later |

## questions

All of Q1–Q6 were answered by the Product Lead for the Product Manager (`answered_by: acting`); the readiness decision packet puts each to the owner. Each option table and the full text were sent on its own issue (MAN-2285, 2286, 2287, 2288, 2289, 2290).

- **Q1 (C1, C2, C11)** — problem evidence, job rewrite, why now. Recommended A. Answer: **A**, accept the rewrite, evidence `assumed`, no dated trigger.
- **Q2 (C10, C12)** — budget and scope. Recommended A. Answer: **A**, 2 repos, 1 wave, phased.
- **Q3 (C3)** — shape. Recommended A. Answer: **A**, an unanswered order ends as declined after a set time.
- **Q4 (C4)** — exposures. Recommended C. Answer: **C**, plain customer wording, no restaurant-facing change.
- **Q5 (C8, C9)** — states and lifecycle. Recommended A. Answer: **A**, the timeout is final.
- **Q6 (C6, C7)** — numbers. Recommended A. Answer: **A**, 5 minutes, 95%, kill at 10%, guardrail 3 points.

## manifest

```json
{
  "id": "INIT-TIF-001",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "customer-knows-outcome", "actor": "customer"}
  ],
  "shapes": [
    {"name": "timeout-declines-unanswered", "jobs": ["customer-knows-outcome"], "repos": ["tiffin-orders", "tiffin-customer-app"], "verdict": "chosen", "q": "Q3", "scope": ["SCP-01", "SCP-02"]},
    {"name": "timeout-accepts-unanswered", "jobs": ["customer-knows-outcome"], "repos": ["tiffin-orders", "tiffin-customer-app"], "verdict": "not-chosen"},
    {"name": "customer-status-only", "jobs": ["customer-knows-outcome"], "repos": ["tiffin-orders", "tiffin-customer-app"], "verdict": "not-chosen"},
    {"name": "timeout-then-support", "jobs": ["customer-knows-outcome"], "repos": ["tiffin-orders", "tiffin-customer-app", "tiffin-console"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "repos": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the customer is told the order was not confirmed by the restaurant", "who": "the customer", "q": "Q4"},
    {"what": "an order the restaurant never touched ends as declined, with no explanation to them", "who": "restaurant staff", "q": "Q4"}
  ],
  "data_flows": [],
  "problem": {"frequency": "not counted", "cost": "customers wait without knowing; support phones restaurants and cannot keep up at dinner time", "source": "the support lead's intake", "evidence": "assumed", "workaround": "support spots unanswered orders in the console and phones the restaurant", "settled_by": "Q1"},
  "why_now": {"trigger": "", "settled_by": "Q1"},
  "budget": {"repos": 2, "waves": 1, "q": "Q2"},
  "scope": {"intent": "every new order gets an answer or a defined no-answer outcome within a set time, and the customer sees it", "fit": "phased", "q": "Q2",
            "in": [
              {"id": "SCP-01", "what": "every new order gets an answer, or ends declined for no answer after 5 minutes", "settled_by": "Q2"},
              {"id": "SCP-02", "what": "the customer sees waiting, then the answer", "settled_by": "Q2"}
            ],
            "out": [
              {"what": "payments and refunds", "why": "the brief puts them out of scope", "settled_by": "brief"},
              {"what": "choosing or assigning a courier", "why": "the brief puts it out of scope", "settled_by": "brief"},
              {"what": "menus and prices", "why": "the brief puts them out of scope", "settled_by": "brief"},
              {"what": "ratings", "why": "the brief puts them out of scope", "settled_by": "brief"},
              {"what": "anything after the restaurant starts cooking", "why": "the brief puts it out of scope", "settled_by": "brief"}
            ],
            "later": [
              {"what": "support stepping in from the console on orders past the time limit", "why": "needs tiffin-console, a third repo over the budget", "settled_by": "Q2"},
              {"what": "restaurant reminders on the tablet and telling restaurants why an order ended", "why": "needs tiffin-restaurants, over the budget", "settled_by": "Q2"}
            ]},
  "states": [
    {"name": "waiting-for-restaurant", "meaning": "placed, no answer yet", "mover": "the order being placed", "settled_by": "brief", "scope": ["SCP-01", "SCP-02"]},
    {"name": "accepted", "meaning": "the restaurant said yes", "mover": "restaurant staff", "settled_by": "brief", "scope": ["SCP-01", "SCP-02"]},
    {"name": "rejected", "meaning": "the restaurant said no", "mover": "restaurant staff", "settled_by": "brief", "scope": ["SCP-01", "SCP-02"]},
    {"name": "declined-for-no-answer", "meaning": "the set time passed with no answer; final, a late accept is refused", "mover": "the orders service when the time is up", "settled_by": "Q5", "scope": ["SCP-01", "SCP-02"]}
  ],
  "lifecycle": {"entity": "order", "stages": {
    "create": {"scope": "in", "q": "Q5", "scp": ["SCP-01"]},
    "change": {"scope": "out", "why": "customer edits or cancels while waiting are not in the brief", "q": "Q5"},
    "retire": {"scope": "out", "why": "anything after cooking starts is out of scope in the brief", "q": "Q5"},
    "dependency-lost": {"scope": "in", "q": "Q5", "scp": ["SCP-01"]}}},
  "thresholds": [
    {"for": "success", "value": "at least 95% of new orders get accepted, rejected or declined-for-no-answer within 5 minutes of being placed, over 4 weeks, dinner peak reported separately", "q": "Q6"},
    {"for": "kill", "value": "more than 10% of orders end declined for no answer in any 2 weeks", "behaviour": "cancels orders restaurants would have made, just slower than 5 minutes", "q": "Q6"},
    {"for": "guardrail", "value": "the share of orders accepted by restaurants does not fall more than 3 points against the 4 weeks before launch", "q": "Q6"}
  ],
  "assumptions": [
    {"fact": "restaurants leave some orders unanswered", "evidence": "assumed", "of": "problem"},
    {"fact": "how often and at what cost", "evidence": "none"},
    {"fact": "the console can already accept or cancel for a restaurant", "evidence": "assumed"},
    {"fact": "whether OrderStatus needs a new value", "evidence": "none"},
    {"fact": "a timeout outcome can be recorded without changing OrderStatus", "evidence": "assumed"},
    {"fact": "refunds handled outside this item", "evidence": "assumed"},
    {"fact": "the time limit is asked in Q6", "evidence": "none"},
    {"fact": "whether the tablet shows ended orders", "evidence": "none"},
    {"fact": "whether charge wording is a promise", "evidence": "assumed"},
    {"fact": "how often a late accept arrives", "evidence": "none"},
    {"fact": "the orders service records when an answer arrives", "evidence": "assumed"},
    {"fact": "the orders service can refuse a late accept", "evidence": "assumed"},
    {"fact": "today's unanswered share and answer times", "evidence": "none"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "settled"}, "C2": {"verdict": "asked", "q": "Q1"},
    "C3": {"verdict": "asked", "q": "Q3"}, "C4": {"verdict": "asked", "q": "Q4"},
    "C5": {"verdict": "settled"}, "C6": {"verdict": "asked", "q": "Q6"},
    "C7": {"verdict": "asked", "q": "Q6"}, "C8": {"verdict": "asked", "q": "Q5"},
    "C9": {"verdict": "asked", "q": "Q5"}, "C10": {"verdict": "asked", "q": "Q2"},
    "C11": {"verdict": "asked", "q": "Q1"}, "C12": {"verdict": "asked", "q": "Q2"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C1", "C2", "C11"], "question": "Is the problem as I state it, with the numbers we have, and is there a reason to do it now?",
     "scenario": "The brief gives no count, cost, source or trigger; I rewrite the job without the brief's solution words.",
     "example": "Customers who order wait without knowing whether the restaurant will make their food. Restaurants sometimes answer late or never; support catches these in the console and phones the restaurant, and cannot keep up at dinner time. Source: the support lead's intake; frequency and cost not yet counted (assumed).",
     "options": [
       {"id": "A", "text": "Accept the job rewrite; evidence assumed; no dated trigger", "pros": "moves on now; honest about what is known", "cons": "no numbers to size the problem"},
       {"id": "B", "text": "Accept the rewrite but hold the outline until support supplies counts", "pros": "evidence observed", "cons": "delays the lane; may stall"},
       {"id": "C", "text": "Keep the brief's own sentence as the job", "pros": "closest to what was asked", "cons": "names a solution as the job"}
     ],
     "recommendation": "A — states the job as the customer's need and keeps unknown numbers visible as an assumption", "rests_on": "restaurants leave some orders unanswered [assumed]; support phones restaurants today [observed: the brief]; how often and at what cost [none]; there is no dated trigger [observed: the brief]",
     "answer": "A — accept the job rewrite; record the problem as the support lead's report with evidence assumed; no dated trigger, the standing occasion is the dinner-time peak; harm high for customers, medium for support", "answered_by": "acting"},
    {"id": "Q2", "checks": ["C10", "C12"], "question": "How big may this item get (repos and waves), and which parts of the brief do we take first?",
     "scenario": "The catalogue has several repos; I priced candidate shapes by the repos they touch.",
     "example": "Budget: 2 repos, 1 wave. First phase: every new order gets an answer or a defined no-answer outcome within a set time, and the customer sees waiting and the answer. Support tools and restaurant reminders come later.",
     "options": [
       {"id": "A", "text": "2 repos, 1 wave: orders and customer-app; SCP-01, SCP-02; rest later; phased", "pros": "smallest that does the customer's job", "cons": "no new support tools, restaurants not nudged"},
       {"id": "B", "text": "3 repos, 2 waves: adds console and SCP-03 support steps in", "pros": "covers support's side", "cons": "one more repo, rests on an unverified catalogue claim"},
       {"id": "C", "text": "4 repos, 2 waves: the whole brief, budget raised", "pros": "whole brief", "cons": "largest; tablet change least certain"}
     ],
     "recommendation": "A — the smallest budget that does the job and ships on its own", "rests_on": "the console can already accept or cancel for a restaurant [assumed]; the tablet is in tiffin-restaurants [observed: service catalogue]; whether OrderStatus needs a new value [none]",
     "answer": "A — budget 2 repos, 1 wave (orders and customer-app); in: SCP-01 and SCP-02; later: support console intervention and restaurant reminders; fit phased", "answered_by": "acting"},
    {"id": "Q3", "checks": ["C3"], "question": "Inside the 2-repo, 1-wave budget, which way of doing the job do we choose?",
     "scenario": "The brief does not say how a no-answer order ends; that changes what customers experience.",
     "example": "Chosen shape: when a restaurant has not accepted or rejected a new order within a set time, the order ends as declined and the customer is told so; while waiting the customer sees that the restaurant has not yet answered.",
     "options": [
       {"id": "A", "text": "After a set time with no answer the order ends as declined", "pros": "every order gets a truthful yes or no", "cons": "a restaurant about to accept loses the order; refund out of scope"},
       {"id": "B", "text": "After a set time with no answer the order counts as accepted", "pros": "quick yes", "cons": "tells the customer yes with no agreement to cook"},
       {"id": "C", "text": "Show waiting and the real answer, no timeout", "pros": "smallest, honest", "cons": "silent orders stay open"},
       {"id": "D", "text": "No-build, keep phoning", "pros": "no cost", "cons": "dinner-time failure continues"}
     ],
     "recommendation": "A — the only shape in budget that guarantees a truthful yes or no", "rests_on": "restaurants sometimes never answer [observed: the brief]; a timeout outcome can be recorded without changing OrderStatus [assumed]; refunds handled outside this item [assumed]; the time limit is asked in Q6 [none]",
     "answer": "A — after a set time with no answer, the order ends as declined; the customer is told yes, no or not confirmed, and sees a waiting state until then", "answered_by": "acting"},
    {"id": "Q4", "checks": ["C4"], "question": "Under the chosen shape, who sees or receives something they did not enter, and do we accept each?",
     "scenario": "The customer is told the restaurant did not respond; restaurant staff find an order ended without them acting.",
     "example": "Exposures: the customer is told, when there is no answer in time, that the order was not confirmed by the restaurant; the restaurant is not told anything new in this phase. No data is kept or sent beyond the order.",
     "options": [
       {"id": "A", "text": "Accept both, with a restaurant-facing change on the tablet", "pros": "both sides get the truth", "cons": "tablet is outside the budget"},
       {"id": "B", "text": "Customer only, neutral wording incl. no charge", "pros": "in budget, no blame", "cons": "a charge statement is a promise needing Legal"},
       {"id": "C", "text": "Customer only, plain wording, no restaurant-facing change", "pros": "in budget, no promise about money", "cons": "reads as blame; staff see nothing"}
     ],
     "recommendation": "C — in budget and makes no promise about payment", "rests_on": "restaurant staff are affected but the brief does not name them [observed: the brief]; the tablet is in tiffin-restaurants [observed: service catalogue]; whether the tablet shows ended orders [none]; whether charge wording is a promise [assumed]",
     "answer": "C — customer told the order was not confirmed by the restaurant; the restaurant is told nothing new in this phase; no data kept or sent beyond the order", "answered_by": "acting"},
    {"id": "Q5", "checks": ["C8", "C9"], "question": "What does each order state mean and who moves it, what happens on a late answer, and which lifecycle stages are in?",
     "scenario": "The brief is silent on a late accept after the order was declined.",
     "example": "Order states: waiting for the restaurant; accepted and rejected (moved by restaurant staff); declined for no answer (moved by the system when the set time passes, final). Lifecycle: create in; change out; retire out; dependency lost in.",
     "options": [
       {"id": "A", "text": "The timeout is final; a late accept is refused", "pros": "a told decision never flips", "cons": "a late restaurant loses the order, staff not told why"},
       {"id": "B", "text": "A late accept revives the order", "pros": "no order lost to a slow answer", "cons": "contradicting messages to the customer"},
       {"id": "C", "text": "A short grace period, then final", "pros": "fewer needless declines", "cons": "longer wait; second time value"}
     ],
     "recommendation": "A — a decision the customer has been told must not flip", "rests_on": "staff accept or reject on the tablet [observed: the brief]; restaurants sometimes answer late [observed: the brief]; how often a late accept arrives [none]; the orders service can refuse a late accept [assumed]",
     "answer": "A — the timeout is final and a later accept is refused; lifecycle create and dependency lost in, change and retire out", "answered_by": "acting"},
    {"id": "Q6", "checks": ["C6", "C7"], "question": "What time limit, success number, kill threshold and guardrail do we hold the shape to?",
     "scenario": "The brief gives no numbers and no baseline; each number is a bet the PRD must be able to see fail.",
     "example": "Success: at least 95% of new orders get a yes or a no within 5 minutes of being placed, over 4 weeks, dinner peak reported separately. Kill: more than 10% declined for no answer in any 2 weeks. Guardrail: accepted share not down more than 3 points.",
     "options": [
       {"id": "A", "text": "5 minutes; 95% over 4 weeks; kill above 10%; guardrail 3 points", "pros": "quick enough, loose enough", "cons": "baseline unknown, numbers are guesses"},
       {"id": "B", "text": "2 minutes; 98%; kill above 20%; guardrail 5 points", "pros": "fastest answer", "cons": "declines orders a busy restaurant would accept"},
       {"id": "C", "text": "10 minutes; 90%; kill above 5%; guardrail 2 points", "pros": "least harm to restaurants", "cons": "soon stretches to 10 minutes"}
     ],
     "recommendation": "A — the middle bet; each number can fail", "rests_on": "restaurants sometimes answer late or never [observed: the brief]; today's unanswered share and answer times [none]; the orders service records when an answer arrives [assumed]; the orders service can refuse a late accept [assumed]",
     "answer": "A — time limit 5 minutes; success 95% within 5 minutes over 4 weeks, dinner peak separate; kill above 10% declined for no answer in any 2 weeks; guardrail accepted share not down more than 3 points", "answered_by": "acting"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass"}
}
```
