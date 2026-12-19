---
id: INIT-TIF-013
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

# INIT-TIF-013 — Every order gets a clear yes or no quickly

## job

**The job:** a customer who has placed an order learns soon after ordering whether the restaurant will make their food, including at dinner time, without anyone phoning the restaurant for them. The brief's own solution words ("auto-decline", "console") are *one* way to do it; the shapes considered are in the manifest (`shapes`): auto-decline in orders (chosen), a decline checked only when someone reads the order, an overdue queue in the support console, and no-build.

**Who hurts:** the customer (waits without knowing whether food is coming, finds out only by calling) and the support team (phones restaurants one by one and cannot keep up at dinner time).

**Evidence (C11):** how often unanswered orders happen is **not known**; the brief says the support tally, kept from two weeks before release, gives the baseline. What it costs: customer waiting and lost trust, not lost money (nothing is charged before the restaurant accepts); support time at peak. Source: the support lead's intake (brief, MAN-2716), status `assumed`. What people do today: the order shows on the restaurant tablet, and when nobody answers support spots it in the console and phones the restaurant. Settled by Q2.

## actors

- **Customer** — places an order, sees "waiting", then the result with its reason. Can no longer be told "no" and then "yes".
- **Restaurant staff** — accept or reject on the tablet. A late accept (after 10 minutes) is refused; an unanswered order leaves the tablet without their action.
- **Support** — keeps today's console (see, accept, cancel). Cannot accept an order the system has declined (Q6).
- **Engineering** — switches the automatic decline on or off, by a release; no operations pause control.
- **The system** — declines an unanswered order at its deadline.
- Left out by this brief and affected: the courier service (receives an `order.declined` event; handling checked in grounding), and customers who close the status page (they learn the result only when they look; no push, SMS or email, Q3).

## outcome

A customer knows soon after ordering whether their food is coming: every new order, placed after switch-on, ends as accepted by the restaurant or declined at 10 minutes, shown as "waiting" until then and then with its reason. We promise no time. Support no longer has to phone restaurants for unanswered orders.

## non-goals

Out of scope (Q3): payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the restaurant starts cooking; changes to the support console; customer push, SMS or email. Later: see `scope`.

## success-measure

Support contacts about unanswered orders, per 100 orders, fall to half of the two-week pre-release baseline or lower, over the 4 weeks after switch-on. Counted in support's own tally (no new data flow). **Guardrail:** orders accepted by restaurants per 100 placed do not fall more than 5 points below the pre-release level over the same 4 weeks. The 4 weeks, the 5 points and the kill threshold are proposed numbers, answered by the Product Lead as acting (Q7); the baseline is unknown until the tally has run.

## why-now

No dated trigger (Q2, option A). The reason is the standing dinner-time overload of support. If nothing ships: customers keep waiting without an answer until they call, and unanswered orders stay open until support notices them. Harm rated medium-high (not a confirmed high): wasted waiting and lost trust to customers, overload to support; no money is lost. Rests on the support lead's word; frequency is assumed.

## kill-assumption

**Fails if** more than 10% of placed orders are auto-declined in any week after switch-on, or any order is declined before its 10 minutes are up (Q7). **What the shape does wrong then:** it cancels food customers would have received from slow restaurants, or declines orders wrongly after a restart (orders are held in memory, one copy assumed). Evidence status of the brief's main claim (support cannot keep up at dinner time): `assumed` (the support lead's word). The kill signal for the restart risk: an order past 10 minutes still waiting. Checkable facts that could kill the shape (one running copy, switch-off without restart) are parked with Release & Ops, due at the PRD gate / grounding.

## states

Primary entity: the order (Q6, answered by the Product Lead as acting).

- **placed** (customer sees "waiting") — the restaurant has not answered; moved by the restaurant (accept or reject) or by the system at the deadline (decline).
- **declined** (new) — the restaurant did not answer in 10 minutes; set only by the system; final; a late accept and a support accept are refused.
- **accepted** — the restaurant said yes; everything after it is out of scope.
- **cancelled** — as today (customer, support or a restaurant reject); a restaurant reject stays "cancelled" this wave.

Lifecycle: create **in** (deadline stamped at placement, only while the setting is on, so earlier orders never expire); change **out** (a declined order never changes); retire **out** (after cooking starts); dependency lost **in** (the restaurant never answers: the point of the initiative). Switching the setting off stops all auto-declines, including for orders already stamped.

## budget

4 repos, 1 wave (Q3): tiffin-common (a `declined` status), tiffin-orders (setting, deadline, decline reason, deadline check, background check), tiffin-customer-app (waiting and declined wording), tiffin-restaurants (a late accept's refusal handled cleanly). About 4–4.5 M by the Tech Lead from the code graph (MAN-2718); a wave holds about 6 M, a stated guess not yet measured. If grounding finds the build above about 5 M the budget is reopened, not stretched. Release order: customer app and restaurants first, then common, then orders; keep the setting off until all are live.

## scope

Intent: a customer knows soon after ordering whether their food is coming, at dinner time too. Fit: **fits** (Q3).

- In: SCP-01 every new order gets an answer — an unanswered order is auto-declined after 10 minutes, only for orders placed after switch-on. SCP-02 a late accept is refused and the order stays declined. SCP-03 the customer sees "waiting", then the result with its reason (declined wording: the restaurant did not answer in time, nothing about money; Legal's conditions below). SCP-04 the automatic decline is an on/off engineering setting changed by a release.
- Out: payments and refunds; courier; menus and prices; ratings; anything after cooking starts; console changes (support keeps today's console); customer push, SMS or email.
- Later, in order: customer push/SMS/email; tablet countdown or reminders to restaurants; overdue queue in the console; per-restaurant limit; a reason on a restaurant reject.

**Legal (MAN-2724, Legal Adviser's own judgement; no customer terms were on the desk):** the "did not answer in time" wording is acceptable only for the 10-minute auto-decline, never for an active reject; silence about money is fine only if no charge or card hold happens before acceptance (a pre-authorisation requires another review); "waiting" must carry no estimate, countdown or "shortly", must not imply confirmation, and must not mention the 10-minute limit; no channel may ever contradict the final result; orders placed before switch-on get no new messaging; if SMS is ever added, confirm consent.

## assumptions

- The frequency of unanswered orders and the harm to customers rest on the support lead's word (assumed); the pre-release tally gives the baseline.
- A wave holds about 6 M tasks (stated guess, not measured).
- Orders run as one in-memory copy (assumed; Release & Ops confirms in grounding). If production has a database or several copies, the store work becomes an L.
- No push, SMS or email exists: only orders, couriers and meta were searched (the Tech Lead widens before the PRD).
- The 4-week window, the 10% kill threshold and the 5-point guardrail are proposals answered as acting, not measured.
- The weekly auto-decline share and the accept rate are countable from order statuses (the Tech Lead confirms).
- The baseline may be very low; halving it would then prove little.

## adjacent

None. There are no live PRDs in `docs/prd/`, so no line is touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked (Q4) | Job stated without solution words; shape chosen in Q4 |
| C2 | asked (Q2) | No trigger; the PM goes on with the standing overload |
| C3 | asked (Q4) | Four shapes incl. no-build; auto-decline chosen |
| C4 | asked (Q5) | Customer, restaurant and console exposures; stored deadline and reason; event to other repos |
| C5 | settled | No live PRDs in docs/prd |
| C6 | asked (Q7) | Fails if >10% auto-declined in a week or declined early |
| C7 | asked (Q7) | Half of baseline in 4 weeks; guardrail 5 points |
| C8 | asked (Q6) | placed, declined, accepted, cancelled |
| C9 | asked (Q6) | create in, change out, retire out, dependency-lost in |
| C10 | asked (Q3) | 4 repos, 1 wave |
| C11 | asked (Q2) | Frequency unknown; workaround is phoning |
| C12 | asked (Q3) | Fits; SCP-01..04 |

## questions

All answered by the Product Lead as acting (`answered_by: acting`); the decision packet puts each to the owner before the gate. Full text of each option is in the manifest.

- **Q2** why now (C2, C11): A — no dated trigger; the standing dinner-time overload.
- **Q3** budget and scope (C10, C12): A — 4 repos, 1 wave; SCP-01..04; console and push/SMS out.
- **Q4** shape (C1, C3): A — auto-decline in orders with a deadline and a background check.
- **Q5** exposures and data flows (C4): A — accept E1, E2, E3, D1, D2; Legal and console checks carried forward.
- **Q6** states and lifecycle (C8, C9): A — declined is final; switch-off stops all auto-declines; a restaurant reject stays cancelled.
- **Q7** numbers (C6, C7): A — half of baseline over 4 weeks; kill at >10% weekly auto-declined or an early decline; guardrail 5 points.

## manifest

```json
{
  "id": "INIT-TIF-013",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "know-if-food-is-coming", "actor": "customer"}
  ],
  "shapes": [
    {"name": "auto-decline-in-orders", "jobs": ["know-if-food-is-coming"], "repos": ["tiffin-common", "tiffin-orders", "tiffin-customer-app", "tiffin-restaurants"], "verdict": "chosen", "q": "Q4", "scope": ["SCP-01", "SCP-02", "SCP-03", "SCP-04"]},
    {"name": "deadline-checked-only-on-read", "jobs": ["know-if-food-is-coming"], "repos": ["tiffin-common", "tiffin-orders", "tiffin-customer-app", "tiffin-restaurants"], "verdict": "not-chosen"},
    {"name": "console-overdue-queue", "jobs": ["know-if-food-is-coming"], "repos": ["tiffin-console", "tiffin-orders"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "repos": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the customer sees a declined message saying the restaurant did not answer in time, with nothing about money", "who": "customer", "q": "Q5"},
    {"what": "an unanswered order leaves the restaurant tablet without staff action, and a late accept is refused", "who": "restaurant staff", "q": "Q5"},
    {"what": "support's console lists a declined order, a status it has not shown before", "who": "support staff", "q": "Q5"}
  ],
  "data_flows": [
    {"data": "a deadline and a decline reason kept on each order", "to": "server-store", "who_can_see": "orders service, customer, support", "q": "Q5"},
    {"data": "an order.declined event", "to": "other-repo", "who_can_see": "restaurants and couriers services", "q": "Q5"}
  ],
  "problem": {"frequency": "unknown; the pre-release support tally gives the baseline", "cost": "customers wait without an answer and lose trust; support cannot keep up at dinner time; no money is lost", "source": "support lead's intake on MAN-2716", "evidence": "assumed", "workaround": "support spots the unanswered order in the console and phones the restaurant", "settled_by": "Q2"},
  "why_now": {"trigger": "", "settled_by": "Q2"},
  "budget": {"repos": 4, "waves": 1, "q": "Q3"},
  "scope": {"intent": "a customer knows soon after ordering whether their food is coming, at dinner time too", "fit": "fits", "q": "Q3",
    "in": [
      {"id": "SCP-01", "what": "every new order gets an answer: an unanswered order is auto-declined after 10 minutes, only for orders placed after switch-on", "settled_by": "Q3"},
      {"id": "SCP-02", "what": "a late accept is refused and the order stays declined", "settled_by": "Q3"},
      {"id": "SCP-03", "what": "the customer sees waiting, then the result with its reason, in the agreed wording", "settled_by": "Q3"},
      {"id": "SCP-04", "what": "the automatic decline is an on/off engineering setting changed by a release", "settled_by": "Q3"}
    ],
    "out": [
      {"what": "payments and refunds", "why": "nothing is charged before the restaurant accepts, so nothing to refund", "settled_by": "Q3"},
      {"what": "choosing or assigning a courier", "why": "starts after the restaurant accepts", "settled_by": "Q3"},
      {"what": "menus and prices; ratings", "why": "not needed for the job", "settled_by": "Q3"},
      {"what": "anything after the restaurant starts cooking", "why": "the answer is already given", "settled_by": "Q3"},
      {"what": "changes to the support console", "why": "support keeps today's console; the overdue queue is later", "settled_by": "Q3"},
      {"what": "customer push, SMS or email", "why": "a new channel is an L task and doubles the appetite", "settled_by": "Q3"}
    ],
    "later": [
      {"what": "customer push, SMS or email", "why": "needs a new notification channel", "settled_by": "Q3"},
      {"what": "tablet countdown or reminders to restaurants", "why": "fills the wave and the tablet UI size is unknown", "settled_by": "Q3"},
      {"what": "overdue queue in the console", "why": "little stays overdue once auto-decline is on", "settled_by": "Q3"},
      {"what": "limit per restaurant", "why": "the brief puts it later", "settled_by": "Q3"},
      {"what": "a reason on a restaurant reject", "why": "a reject stays cancelled this wave", "settled_by": "Q3"}
    ]},
  "states": [
    {"name": "placed", "meaning": "the restaurant has not answered; the customer sees waiting", "mover": "the restaurant (accept or reject) or the system at the deadline", "settled_by": "Q6", "scope": ["SCP-01", "SCP-03"]},
    {"name": "declined", "meaning": "the restaurant did not answer in 10 minutes; final", "mover": "the system only", "settled_by": "Q6", "scope": ["SCP-01", "SCP-02", "SCP-03"]},
    {"name": "accepted", "meaning": "the restaurant said yes in time", "mover": "the restaurant (or support, as today)", "settled_by": "Q6", "scope": ["SCP-02"]},
    {"name": "cancelled", "meaning": "cancelled by the customer, support or a restaurant reject, as today", "mover": "customer, support or restaurant", "settled_by": "Q6", "scope": ["SCP-03"]}
  ],
  "lifecycle": {"entity": "order", "stages": {
    "create": {"scope": "in", "q": "Q6", "scp": ["SCP-01", "SCP-04"]},
    "change": {"scope": "out", "why": "a declined order never changes: the customer's answer never changes", "q": "Q6"},
    "retire": {"scope": "out", "why": "what happens after cooking starts is out of scope", "q": "Q6"},
    "dependency-lost": {"scope": "in", "q": "Q6", "scp": ["SCP-01"]}}},
  "thresholds": [
    {"for": "success", "value": "support contacts about unanswered orders per 100 orders fall to half of the two-week pre-release baseline or lower, over the 4 weeks after switch-on, counted in support's tally", "q": "Q7"},
    {"for": "kill", "value": "more than 10% of placed orders auto-declined in any week, or any order declined before its 10 minutes", "behaviour": "cancels food customers would have received from slow restaurants, or declines orders wrongly after a restart", "q": "Q7"},
    {"for": "guardrail", "value": "orders accepted by restaurants per 100 placed do not fall more than 5 points below the pre-release level over the same 4 weeks", "q": "Q7"}
  ],
  "assumptions": [
    {"fact": "how often orders go unanswered, and the harm to customers, rest on the support lead's word", "evidence": "assumed", "of": "problem"},
    {"fact": "the frequency of unanswered orders", "evidence": "assumed"},
    {"fact": "the harm to customers is high", "evidence": "assumed"},
    {"fact": "a wave holds about 6 M", "evidence": "assumed"},
    {"fact": "orders run as one in-memory copy", "evidence": "assumed"},
    {"fact": "no push, SMS or email exists", "evidence": "none"},
    {"fact": "the current frequency of unanswered orders", "evidence": "assumed"},
    {"fact": "the 4-week window, 10% and 5-point thresholds", "evidence": "assumed"},
    {"fact": "the weekly auto-decline share and accept rate are countable from order statuses", "evidence": "none"},
    {"fact": "the pre-release baseline may be too low for halving to prove much", "evidence": "assumed"},
    {"fact": "how the console and courier service handle a declined status", "evidence": "none"},
    {"fact": "how the console handles a refused accept on a declined order", "evidence": "none"},
    {"fact": "switching off takes effect without a restart", "evidence": "none"}
  ],
  "parked": [
    {"check": "C6", "fact": "orders run as one in-memory copy, and switching the setting off takes effect without a restart", "who": "Release & Ops Lead", "by": "prd gate", "if_no": "a store beyond memory or several copies makes the store work an L and reopens the budget"},
    {"check": "C8", "fact": "how the console and courier service handle a declined status and a refused accept", "who": "Tech Lead", "by": "prd gate", "if_no": "the console change is raised as a later initiative or scope is reconsidered"}
  ],
  "challenge": {
    "C1": {"verdict": "asked", "q": "Q4"}, "C2": {"verdict": "asked", "q": "Q2"},
    "C3": {"verdict": "asked", "q": "Q4"}, "C4": {"verdict": "asked", "q": "Q5"},
    "C5": {"verdict": "settled"}, "C6": {"verdict": "asked", "q": "Q7"},
    "C7": {"verdict": "asked", "q": "Q7"}, "C8": {"verdict": "asked", "q": "Q6"},
    "C9": {"verdict": "asked", "q": "Q6"}, "C10": {"verdict": "asked", "q": "Q3"},
    "C11": {"verdict": "asked", "q": "Q2"}, "C12": {"verdict": "asked", "q": "Q3"}
  },
  "questions": [
    {"id": "Q2", "checks": ["C2", "C11"], "question": "Is there a date or event that makes this the time, and what happens if we ship nothing?",
     "scenario": "The brief says support cannot keep up at dinner time but names no date, and says how often it happens is unknown.",
     "example": "Now because dinner-time volume outruns support's manual phoning. If nothing ships, customers keep waiting without an answer until they call us. No dated trigger; the frequency is unmeasured.",
     "options": [
       {"id": "A", "text": "No dated trigger; the standing dinner-time overload of support. Harm if nothing ships: high for waiting customers, medium for support.", "pros": "honest to the brief; keeps the appetite small", "cons": "no deadline; frequency unmeasured"},
       {"id": "B", "text": "Name a trigger you know of (a date, campaign or incident).", "pros": "gives the wave a date", "cons": "needs a fact only the owner has"},
       {"id": "C", "text": "No trigger and harm low.", "pros": "frees the wave", "cons": "contradicts the support lead"}],
     "recommendation": "A — states what the brief says without inventing a date and records the frequency as unmeasured",
     "rests_on": "support cannot keep up at dinner time [observed: brief MAN-2716]; the frequency of unanswered orders [assumed]; the harm to customers is high [assumed]",
     "answer": "A — no dated trigger; the standing dinner-time overload of support. Harm rated medium-high, not a confirmed high; frequency unmeasured and assumed (MAN-2719).", "answered_by": "acting"},
    {"id": "Q3", "checks": ["C10", "C12"], "question": "How big may this get (repos and waves), and what is in, out and later?",
     "scenario": "Appetite is small, one wave; the Tech Lead priced the shapes from the code (MAN-2718).",
     "example": "Budget: 4 repos, 1 wave. In: SCP-01 to SCP-04. Out: payments, courier, menus, ratings, post-cooking, console changes, push/SMS/email. Later: tablet countdown, overdue queue, per-restaurant limit, restaurant reminders, customer notifications, a reason on a reject.",
     "options": [
       {"id": "A", "text": "4 repos, 1 wave; SCP-01..04 in; console and push/SMS/email out; the brief's later list kept later. Fit: fits.", "pros": "smallest build that does the job inside the appetite", "cons": "little slack; restaurants get no new warning"},
       {"id": "B", "text": "5 repos, 1 wave: A plus a tablet countdown.", "pros": "restaurants can answer before decline", "cons": "wave full; tablet UI size unknown"},
       {"id": "C", "text": "2 waves: A plus customer push/SMS/email (budget-raised).", "pros": "customer told with the page closed", "cons": "a new channel is an L; double the appetite"}],
     "recommendation": "A — the smallest budget that does the whole job in the brief",
     "rests_on": "shape 1 is about 4-4.5 M in 4 repos [observed: MAN-2718]; a wave holds about 6 M [assumed]; no push, SMS or email exists [none]; orders run as one in-memory copy [assumed]",
     "answer": "A — 4 repos, 1 wave; SCP-01..04 in; later items ordered: customer push/SMS/email, tablet countdown or reminders, console overdue queue, per-restaurant limit, a reason on a reject (MAN-2720).", "answered_by": "acting"},
    {"id": "Q4", "checks": ["C1", "C3"], "question": "Which shape does the job?",
     "scenario": "Four ways to do the job were sized from the code (MAN-2718); today a reject is just a cancel, there is no timer, and orders are in memory.",
     "example": "Shape chosen: auto-decline in orders with a deadline stamped at placement and a background check, rejecting a late accept. Not chosen: deadline on read only, a console overdue queue, and no-build.",
     "options": [
       {"id": "A", "text": "Auto-decline in orders: deadline at placement, a background check, late accept refused (4 repos).", "pros": "answers every order without a person acting", "cons": "first timer-like behaviour; customer app must ship first; declines cannot be undone"},
       {"id": "B", "text": "Deadline checked only when someone reads or accepts the order.", "pros": "simpler", "cons": "an unwatched order never fires its event"},
       {"id": "C", "text": "An overdue queue in the console so support phones faster.", "pros": "support sees the problem in one place", "cons": "still manual; the brief puts it later"},
       {"id": "D", "text": "No-build; the tally gives the baseline.", "pros": "zero cost", "cons": "the dinner-time problem stays"}],
     "recommendation": "A — the only shape that answers every order without a person acting, and it fits the budget",
     "rests_on": "auto-decline in 4 repos is about 4-4.5 M [observed: MAN-2718]; a second copy of the background check is safe because it gets a 409 [observed: MAN-2718]; orders run as one in-memory copy [assumed]",
     "answer": "A — auto-decline in orders with a deadline and a background check (MAN-2721).", "answered_by": "acting"},
    {"id": "Q5", "checks": ["C4"], "question": "Who sees or receives something they did not enter, and what data is kept or sent?",
     "scenario": "Auto-decline changes what the customer, restaurant staff and support see; a deadline and reason are stored; an event goes to other repos.",
     "example": "Exposures: the customer sees a declined message (restaurant did not answer in time, nothing about money); staff see an unanswered order leave the tablet and a late accept refused; support sees a declined order. Data: a deadline and a decline reason in orders; an order.declined event to restaurants and couriers.",
     "options": [
       {"id": "A", "text": "Accept E1, E2, E3, D1, D2 as listed; Legal reviews the wording; the console and courier handling of declined is checked in grounding.", "pros": "matches the brief; each item owned", "cons": "console behaviour unchecked until grounding"},
       {"id": "B", "text": "Accept E1, E2, D1, D2; pull a console change into scope for E3 (fifth repo).", "pros": "support sees auto-declines clearly", "cons": "breaks console unchanged and the budget"},
       {"id": "C", "text": "Accept all but the reason: customers see only declined and no reason is stored.", "pros": "smallest data and wording risk", "cons": "contradicts the result with its reason"}],
     "recommendation": "A — the brief decided each item; the one open fact is checkable in grounding",
     "rests_on": "console unchanged [observed: brief MAN-2716]; deadline and reason stored and an event fires [observed: MAN-2718]; how the console and courier service handle a declined status [none]; Legal's view of the wording [observed: MAN-2724, acceptable with conditions]",
     "answer": "A — accept E1, E2, E3, D1, D2; Legal reviews the wording; console and courier handling checked in grounding (MAN-2722).", "answered_by": "acting"},
    {"id": "Q6", "checks": ["C8", "C9"], "question": "What does each order state mean, who moves it, and which lifecycle stages are in scope?",
     "scenario": "Six states exist today and a reject is a cancel; the brief says the customer's answer never changes but is silent on a support accept of a declined order and on switch-off.",
     "example": "States: placed (waiting), declined (new, final, system only), accepted, cancelled. Lifecycle: create in, change out, retire out, dependency lost in. Switching the setting off stops all auto-declines.",
     "options": [
       {"id": "A", "text": "States as proposed; declined is final and support's accept is refused; switch-off stops all auto-declines; a restaurant reject stays cancelled.", "pros": "matches the customer's answer never changing; a clean safety stop", "cons": "support cannot rescue a wrongly declined order"},
       {"id": "B", "text": "As A, but support's accept on a declined order works.", "pros": "support can fix a late phone answer", "cons": "tells the customer no and then yes"},
       {"id": "C", "text": "As A, but already-stamped orders still decline after switch-off.", "pros": "orders already promised a decline resolve", "cons": "a bad release keeps declining after switch-off"}],
     "recommendation": "A — the brief says the customer's answer never changes; a full stop is the only safe switch",
     "rests_on": "six states exist and a reject is a cancel [observed: MAN-2718]; the customer's answer never changes [observed: brief MAN-2716]; how the console handles a refused accept on a declined order [none]; switching off takes effect without a restart [none]",
     "answer": "A — declined is final and support's accept is refused; switch-off stops all auto-declines; a restaurant reject stays cancelled (MAN-2723).", "answered_by": "acting"},
    {"id": "Q7", "checks": ["C6", "C7"], "question": "What number says this worked, what number says the shape is wrong, and what must not get worse?",
     "scenario": "The brief gives success (support contacts per 100 orders halve, tally from two weeks before release) but no window, kill threshold or guardrail.",
     "example": "Success: support contacts per 100 orders fall to half of the pre-release baseline over 4 weeks. Kill: more than 10% of orders auto-declined in a week, or a decline before 10 minutes. Guardrail: accepted orders per 100 placed do not fall more than 5 points.",
     "options": [
       {"id": "A", "text": "Success half of baseline over 4 weeks; kill at more than 10% weekly auto-declined or an early decline; guardrail 5 points.", "pros": "testable numbers; the kill names the wrong behaviour", "cons": "the 4 weeks, 10% and 5 points are proposals"},
       {"id": "B", "text": "As A with the owner's own numbers.", "pros": "numbers are the owner's", "cons": "needs facts only the owner has"},
       {"id": "C", "text": "Success as the brief states; window, kill and guardrail parked until the baseline exists.", "pros": "no guessed numbers", "cons": "the gate refuses a missing guardrail"}],
     "recommendation": "A — turns the brief's half into a window and gives the kill and guardrail the gate requires",
     "rests_on": "success is a halving of support contacts per 100 orders [observed: brief MAN-2716]; the current frequency of unanswered orders [assumed]; the 4-week window, 10% and 5-point thresholds [assumed]; orders run as one in-memory copy [assumed]",
     "answer": "A — success half of baseline over 4 weeks; kill at more than 10% weekly auto-declined or an early decline; guardrail 5 points (MAN-2725).", "answered_by": "acting"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass"}
}
```
