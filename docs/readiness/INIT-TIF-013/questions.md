---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: judge
actor: claude-code
actor-type: agent
model: claude-sonnet-5-5
on-behalf-of: 0xbeefdead
---

# Questions — INIT-TIF-013

## Q1 — The switch-off needs a restart: what replaces the kill assumption? · round 1, 1 of 11

- question: The PRD assumed the automatic decline can be turned off without a restart (assumption ASM-03, a kill assumption, requirement REQ-04). Release & Ops says a release restarts the service. What do we build instead?
- scenario: Engineering ships a release to switch the setting off. Release & Ops will do it as a normal release with a restart, name a release window, and use redeploying the previous release as the fastest way back. Orders are held in memory, so the restart also drops orders still waiting; those fall back to support, as today. The brief says there is no pause control for operations.
- example: "Switching the setting off is a release, done in a named release window with a restart. After it, no further order is auto-declined, including orders that were waiting. Orders waiting at the restart are not declined and fall back to support. A declined order stays declined."
- recommendation: A — It is the brief's own mechanism, Release & Ops has committed to it with a proof step, and it needs no new scope. B reopens the budget for a control the brief put out.
- rests-on: a release restarts the service [observed: MAN-2728, Release & Ops Lead]; the brief has no ops pause control [observed: brief MAN-2716]; orders are held in memory [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept the restart. Switch-off is a release with a restart in a named window; rollback is redeploying the previous release; the check reads the setting on every pass and declines nothing when it is off. REQ-04, journey JRN-04 and the nfr rollback drop "without a restart". | Matches the brief; no budget change; Release & Ops has committed to it. | A bad release is stopped only after a restart; waiting orders at that moment drop to support. |
| **B** | Require a switch-off without a restart. | A faster, safer stop. | Release & Ops cannot promise it; new scope the brief put out; reopens the budget. |
| **C** | Park the safety stop and rely on redeploy. | Smallest paper. | Hides the risk; the kill threshold has no stated way to be acted on. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Accept the restart. Switch-off is a release with a restart in a named window; rollback is redeploying the previous release; the check reads the setting on every pass and declines nothing when it is off.
- answered-by: acting
- round: 1
- applies-to: 1
- replaces: ASM-03
- actor: claude-code
- actor-type: agent

## Q2 — Does the console change this wave so support sees a refused accept? · round 1, 2 of 11

- question: Support tries to accept an order the system already declined. The PRD requires support to see a refusal message, but its non-goals say the support console is not changed. Which way do we resolve it?
- scenario: The Tech Lead read the console: its accept throws on any refused request and the page has no catch, so support sees nothing and the row stays. At dinner time support clicks accept on an order that was auto-declined a minute ago; the order stays declined either way, the question is whether support is told why. Bringing the console in makes it a fifth repo (size S, about 0.5 M) and the build about 5 M, still one wave, on the PRD's own "reopen the budget" line.
- example: "When support tries to accept an order the system has declined, the console tells them the order was declined automatically after no answer and cannot be accepted, and that the customer can place a new order. The order stays declined."
- recommendation: A — The wave exists to take load off support at dinner time, and a silent failed click does the opposite. The cost is one small repo, one wave still.
- rests-on: the console's accept throws on a non-ok response with no catch [observed: MAN-2729, Tech Lead reading the code]; the build is about 5 M across 5 repos with the console in [observed: MAN-2729]; a wave holds about 6 M [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in: the console shows the refusal message to support, nothing else changes there. Budget becomes 5 repos, 1 wave, about 5 M. | Support is told why; requirement REQ-06 and message MSG-04 hold as written. | Raises the repo count and sits on the budget line; goes against "console as it is" for one small change. |
| **B** | Later: the console is unchanged; support sees no message. requirement REQ-06 and message MSG-04 move to Later. | Keeps 4 repos and about 4.5 M. | Support's click looks broken at the peak, the group the job is meant to relieve. |
| **C** | Cut: block support's accept on a declined order another way. | None found. | Needs a design the brief did not make. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Bring in: the console shows the refusal message to support, nothing else changes there. Budget becomes 5 repos, 1 wave, about 5 M.
- answered-by: acting
- round: 1
- applies-to: 1

## Q3 — What must hold for an order that is waiting when the service restarts? · round 1, 3 of 11

- question: The PRD says an order still waiting past its deadline after a restart is declined at the next check and never before its 10 minutes (requirement REQ-12). Orders are held in memory and a restart loses waiting orders and their timers, so REQ-12 cannot hold as written. What do we promise instead?
- scenario: The service restarts at dinner time (a release, a crash, or the switch-off from Q1). An order placed 6 minutes earlier is in memory and is gone after the restart; the customer still looking at "waiting" gets no answer from this feature. Today the same restart loses the order too. Release & Ops committed to one instance but has not checked production.
- example: "An order is never declined before its 10 minutes. If the service restarts while an order is waiting, this feature does not decline it and it falls back to support, as today; releases that restart the service are done in a named window outside dinner hours."
- recommendation: C — It states the limit plainly and keeps the budget, and it records the durable-orders gap as the ranked next initiative. B alone breaks the one-wave appetite for something the brief did not ask for.
- rests-on: orders are held in memory and a restart loses them [declared: Release & Ops Lead, MAN-2728]; Release & Ops has not checked production [observed: MAN-2728]; a durable store is an L task [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | State what is true: orders waiting at a restart are not declined by the system and fall back to support, as today. REQ-12 becomes "an order is never declined before its 10 minutes". | No new store; about 5 M in one wave; honest about the limit. | Every dinner-time restart can leave a few customers with no answer. |
| **B** | Keep orders and deadlines across a restart (a durable store). | Every order gets an answer even across restarts. | A new store is an L task (about +1.5 M), over the one-wave budget. |
| **C** | A now, and durable orders named first in the Later list as the next initiative; the release waits for it only if Release & Ops counts frequent dinner-hour restarts. | Same cost as A; the gap is ranked and measured. | One more later item; the release may have to wait. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: C — State what is true (waiting orders at a restart are not declined and fall back to support); durable orders named first in the Later list; the release waits only if Release & Ops counts frequent dinner-hour restarts.
- answered-by: acting
- round: 1
- applies-to: 1

## Q4 — Can the switch-off happen without a restart? · round 1, 4 of 11

- question: Can the automatic decline be switched off by a release without restarting the service (assumption ASM-03, a kill assumption behind requirement REQ-04)?
- scenario: Engineering ships a release to stop the automatic decline after a bad release. The PRD said no restart is needed; it is a checkable fact, so it was asked of the Release & Ops Lead (MAN-2728).
- example: "Switching the setting off is a release with a restart, in a named window."
- recommendation: B — The Release & Ops Lead answered that a release restarts the service and cannot promise otherwise; Q1 settles what replaces it.
- rests-on: a release restarts the service [declared: Release & Ops Lead, MAN-2728]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: a release changes the setting without a restart. | Requirement REQ-04 stays as written. | Contradicts what Release & Ops said. | confirmed |
| **B** | Refuted: a release restarts the service; switch-off needs a restart. | Matches Release & Ops; the PRD states the real stop. | REQ-04, journey JRN-04 and the nfr rollback are reworded (replaced by Q1). | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: B — Refuted: a release restarts the service; switch-off needs a restart.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: Release & Ops Lead
- evidence: none
- checked-by: Release & Ops Lead, MAN-2728 (a release restarts the service)

## Q5 — Does production run orders as one copy in memory? · round 1, 5 of 11

- question: Does production run the orders service as one copy with orders held in memory (assumption ASM-02, a kill assumption behind requirements REQ-02 and REQ-12)?
- scenario: The deadline check runs inside orders; a second copy or a database changes the store work to an L task and reopens the budget. It is a checkable fact, so it was asked of the Release & Ops Lead (MAN-2728). They answered without inspecting production: they commit to one instance for this release and will confirm the deployment before they sign it.
- example: "Orders run as one in-memory copy for this release (Release & Ops commitment); the Release & Ops Lead confirms the deployment before signing the release."
- recommendation: C — The Release & Ops Lead has not seen production, so confirmed would be unchecked; refuted has no evidence either. The commitment and the proof step are on record.
- rests-on: one instance is committed for this release [declared: Release & Ops Lead, MAN-2728]; production was not inspected [observed: MAN-2728]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: one copy, orders in memory, seen in production. | The budget and requirement REQ-12 hold. | Nobody has seen it yet. | confirmed |
| **B** | Refuted: a database or several copies exist. | The truth is known early. | Store work becomes an L task; the budget is reopened. | refuted |
| **C** | Open: the Release & Ops Lead brings the check before they sign the release; until then it waits in the owner's decision packet. | Matches what was declared; no invented evidence. | The shape rests on it until checked. | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — Open: the Release & Ops Lead brings the check before they sign the release; until then it waits in the owner's decision packet.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: Release & Ops Lead
- evidence: none

## Q6 — Is there any push, SMS or email channel? · round 1, 6 of 11

- question: Does any customer push, SMS or email channel exist in any repo (assumption ASM-05)?
- scenario: It decides whether telling a customer who closed the status page is cheap. It was asked of the Tech Lead, who searched beyond orders, couriers and meta (MAN-2729).
- example: Customers who close the page learn the result only when they look; no push, SMS or email is sent.
- recommendation: A — The Tech Lead read the service repos and found none.
- rests-on: no channel exists in any service repo [observed: MAN-2729, Tech Lead reading the repos]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: none exists in any service repo. | The non-goal and Later list stand. | The status page is the only channel. | confirmed |
| **B** | Refuted: a channel exists. | Customer notification gets cheaper. | The non-goals and Later list change. | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Confirmed: none exists in any service repo.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: Tech Lead, MAN-2729 (searched the service repos)

## Q7 — Can the weekly counts be read from order statuses? · round 1, 7 of 11

- question: Can the weekly count of auto-declined, placed and accepted orders be read from order statuses (assumption ASM-09)?
- scenario: The kill number (more than 10% auto-declined) and the guardrail (accept rate) need these counts. It was asked of the Tech Lead (MAN-2729).
- example: Each order carries when it was answered, so accepted and declined are countable per week.
- recommendation: B — The Tech Lead read the code and found the counts are not cleanly readable.
- rests-on: orders hold only a placement time and cannot tell a reject from a cancel [observed: MAN-2729, Tech Lead reading the code]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the statuses give the counts. | No added build. | Contradicts the Tech Lead. | confirmed |
| **B** | Refuted: an accepted order moves on to ready, picked-up or delivered, and a reject and a cancel after accept both end as cancelled; orders hold only a placement time. The build adds a deadline, a declined time and an answered time. | The kill and guardrail numbers become readable. | Small added build in the orders task. | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: B — Refuted: the statuses alone do not give the counts; the build adds a deadline, a declined time and an answered time.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: Tech Lead, MAN-2729 (read the orders code)

## Q8 — Do couriers handle a declined status? · round 1, 8 of 11

- question: Does the courier service handle a declined status and an order.declined event without breaking (assumption ASM-10)?
- scenario: It decides whether the courier service needs a change (open question OPQ-02). It was asked of the Tech Lead (MAN-2729).
- example: The courier service takes no action on a declined order, as today.
- recommendation: A — The Tech Lead found the courier subscriber returns unless the event is order.ready.
- rests-on: the courier subscriber returns unless the event is order.ready [observed: MAN-2729, Tech Lead reading the code]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: couriers ignore both; no change. | Couriers stay out of the budget. | None found. | confirmed |
| **B** | Refuted: couriers act on the event. | The risk is known early. | The courier service is brought in. | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Confirmed: couriers ignore both; no change.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: Tech Lead, MAN-2729 (read the courier subscriber)

## Q9 — Does the console handle a refused accept? · round 1, 9 of 11

- question: Does the console handle a refused accept on a declined order without breaking (assumption ASM-14)?
- scenario: It decides whether support sees the refusal message (requirement REQ-06). It was asked of the Tech Lead (MAN-2729).
- example: Support sees the refusal message instead of a silent failure.
- recommendation: B — The Tech Lead read the console code and found no catch on the accept.
- rests-on: the console's accept throws on any non-ok response with no catch [observed: MAN-2729, Tech Lead reading the code]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the console handles it. | No console change. | Contradicts the Tech Lead. | confirmed |
| **B** | Refuted: the accept throws on a refusal, the page has no catch, support sees nothing and the row stays. | Known before the build. | The console becomes a fifth repo (Q2). | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: B — Refuted: the accept throws and support sees nothing; the console is brought in under Q2.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: none
- checked-by: Tech Lead, MAN-2729 (read the console code)

## Q10 — Does the build fit one wave? · round 1, 10 of 11

- question: Does a wave hold about 6 M, so the build of about 5 M fits one wave (assumption ASM-04)?
- scenario: A wave size is a stated guess until waves are built. The Tech Lead (MAN-2729) sized the build at about 5 M in 5 repos, one wave.
- example: A wave holds about 6 M; the build is about 5 M in 5 repos; grounding confirms it.
- recommendation: A — Only reading the repos at grounding settles the size; no code was built.
- rests-on: the build is about 5 M in 5 repos [observed: MAN-2729]; a wave holds about 6 M [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Carried to grounding: the Tech Lead settles it against the repos; if the build is above about 5 M the budget is reopened. | The check is made where the code is read. | The shape rests on a guess until then. | carried |
| **B** | Refuted: a wave is smaller than 6 M. | Known early. | The build is split or the budget reopened. | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Carried to grounding: the Tech Lead settles it against the repos; if the build is above about 5 M the budget is reopened.
- answered-by: acting
- round: 1
- applies-to: 1
- asked-to: tech-lead
- evidence: assumed

## Q11 — The bets that only real use settles · round 1, 11 of 11

- question: How often orders go unanswered, how bad it is for customers, whether the thresholds are right and whether the baseline is too low (assumptions ASM-01, ASM-06, ASM-08, ASM-11, assumption ASM-12 and assumption ASM-13): accept them together as bets, settled by the support tally after release?
- scenario: The brief says frequency is unknown; support's tally from two weeks before release gives the baseline. Nobody can check these now. Assumptions ASM-01, ASM-11 and ASM-13 state the same fact (the frequency) and ASM-12 its harm; the revise merges them into one frequency-and-harm bet, keeping ASM-06 (thresholds) and ASM-08 (baseline too low).
- example: "How often orders go unanswered is a bet settled by support's tally from two weeks before release; it is shown false if the baseline is under 2 contacts per 100 orders or contacts do not halve in the 4 weeks after switch-on."
- recommendation: A — Only the tally can settle these, the facts overlap, and the thresholds are the owner's to reset at review.
- rests-on: frequency is unknown [observed: brief MAN-2716]; support keeps a tally from two weeks before release [observed: brief MAN-2716]; the thresholds are proposals [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept as bets (accepted-risk): ASM-01, ASM-11, ASM-12 and ASM-13 merge into one; ASM-06 and ASM-08 stay; each settled at release by the tally. They would be shown false if the baseline is under 2 contacts per 100 orders, if contacts do not halve over the 4 weeks, or if more than 10% of orders are auto-declined in any week. | One bet per fact; no wait before the gate; the numbers will show it. | If frequency is tiny the success number proves little. | accepted-risk |
| **B** | Go through them one by one. | Each gets its own answer. | Four rows state one fact; nothing more is learned now. | confirmed |
| **C** | Refute: frequency is known. | None found. | No evidence of a known frequency exists. | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accept as bets (accepted-risk), merged into one frequency-and-harm bet plus the thresholds and baseline bets, settled at release by the support tally.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- confirm_by: release
- shown_false_by: a baseline under 2 contacts per 100 orders, contacts not halving over the 4 weeks, or more than 10% of orders auto-declined in any week
