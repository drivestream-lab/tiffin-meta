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

# Questions — INIT-TIF-014

## Q1 — Fallback when the sweeper or the orders service is down · round 1, 1 of 5

- question: What happens to waiting orders when the process that declines them, or the orders service itself, is down and then recovers?
- scenario: The brief says an unanswered order is declined after 10 minutes. It says nothing about an outage. During an outage nobody can decline, and the restaurant may be unable to answer either, because the tablet talks to the orders service. On recovery, many orders will be older than 10 minutes. The PRD must say what those customers see and what happens to those orders. write-prd chose option A (product decision PDC-11) and flagged it as not yet put to the owner. The orders service holds orders in memory, so how many orders survive an outage is open (assumption ASM-14).
- example: If the sweeper or the orders service is down, nothing is declined and waiting customers see that we are still waiting for the restaurant. When it recovers, each eligible waiting order gets a fresh 10 minutes counted from the first sweep after recovery. No order is declined for silence the outage caused.
- recommendation: A — The worst case of B is real customers losing an order the restaurant would have accepted. A short extra wait is cheaper, and C gives the dinner-peak pain back.
- rests-on: the orders service holds orders in memory and runs no timer today [observed: MAN-2747, the Tech Lead's reading of the code]; the restaurant tablet needs the orders service to answer [assumed]; production keeps waiting orders through a restart [none: assumption ASM-14, Release & Ops Lead, not checked]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | While down nothing is declined; the customer sees "we are still waiting for the restaurant" (message MSG-09); on recovery every eligible waiting order gets a fresh 10 minutes counted from the first sweep after recovery | No order is declined for silence the outage caused; support works as today meanwhile | A customer can wait the outage length plus up to 10 more minutes |
| **B** | On recovery, every eligible order already older than 10 minutes is declined at the first sweep | Keeps the 10-minute rule literal | Declines orders the restaurant could not have answered during the outage |
| **C** | No automatic recovery: support handles every order still waiting, by hand as today | Nothing new to build | Brings the pain back at the worst moment; orders can stay waiting indefinitely |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — While down nothing is declined; the customer sees we are still waiting (MSG-09); on recovery every eligible waiting order gets a fresh 10 minutes from the first sweep after recovery. Conditions: the customer is never promised 10 minutes and MSG-09 does not mention it; a restaurant accept in the fresh window works normally; support can step in during and after an outage; the decline can be paused without a deploy. Signal A is wrong: tally shows waits over 30 minutes in outages.
- answered-by: acting
- round: 1
- applies-to: 1

## Q2 — Are silent orders frequent enough to be worth a wave? · round 1, 2 of 5

- question: Assumption ASM-02 is the one the shape rests on. How do we close it now: confirmed, refuted, or accepted as a bet that release settles?
- scenario: The whole item (3 repos, 1 wave) rests on assumption ASM-02: silent orders are frequent enough to be worth a wave. Nobody has counted them. The brief says "how often it happens now: we don't know"; the support tally starts two weeks before release and gives the first number. The kill rule (carried from the outline's Q7 answer) reads that tally at the release gate: fewer than 2 contacts about unanswered orders per 100 orders means silent orders are too rare and we shrink or stop. Requirements REQ-01 to REQ-09 depend on it. Only real tally data can settle it. If it is false, the worst case is a wave spent on a rare event; customers lose nothing they have today.
- example: Assumption ASM-02 (silent orders are frequent enough to be worth a wave) is accepted as a risk. It is shown false if the pre-release tally, read at the release gate, shows fewer than 2 contacts about unanswered orders per 100 orders. If so, we shrink or stop.
- recommendation: C — Only real use can settle it, and the shrink-or-stop number and the moment it is read are already written. A and B would present a guess as a fact.
- rests-on: support says it cannot keep up at dinner [observed: the brief]; how often silent orders happen [assumed]; the tally starts two weeks before release [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: support's own account is evidence enough that silent orders are frequent | No wait | The account is anecdote, not a count; this closes a bet as a fact | confirmed |
| **B** | Refuted: silent orders are rare, so reshape or stop | Saves the wave | No evidence says so either | refuted |
| **C** | Accepted risk: go on; the pre-release tally is read at the release gate; fewer than 2 contacts per 100 orders shows it false and we shrink or stop | Keeps the plan; the kill number and the moment it is read are already written | If false, a wave is spent before we know; named in the callouts | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Accepted risk. ASM-02 is read from the pre-release tally at the release gate; fewer than 2 contacts per 100 orders shows it false and we shrink or stop. Nobody has counted silent orders, so A and B would present a guess as a fact.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- shown_false_by: fewer than 2 contacts about unanswered orders per 100 orders in the pre-release tally, read at the release gate

## Q3 — How late after 10 minutes may an automatic decline land? · round 1, 3 of 5

- question: Requirement REQ-01 declines an order "after 10 minutes" but names no limit on how late the decline may land. What is the latest a customer waits before the answer?
- scenario: The brief says an unanswered order is declined after 10 minutes. The PRD's requirements say "an order is answered at 10 minutes" and "at the next sweep" (requirement REQ-17), but the sweep's rhythm is nowhere stated. A timer that runs every few minutes would decline an order at 10, 12 or 15 minutes. The customer, the restaurant staff and support all feel that wait. How late is a product choice; how often the sweep runs is the design's job once the bound is set. The orders service has no timer today, so this is a new behaviour.
- example: An order nobody has answered is declined automatically between 10 and 11 minutes after it was placed. A restaurant accept that reaches the order before the decline is recorded still wins.
- recommendation: A — The brief's number is 10 minutes, and one extra minute keeps the promise testable. B and C leave the customer's wait unclear or untestable.
- rests-on: the orders service has no timer today [observed: the Tech Lead's sizing MAN-2747]; a sweep every minute is within the wave's size [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | An unanswered order is declined between 10 and 11 minutes after it was placed | Close to the brief's 10 minutes; testable at a minute | Needs a sweep at least once a minute |
| **B** | Between 10 and 15 minutes | A slower sweep is cheaper to run | The customer may wait up to 5 minutes longer than the brief says |
| **C** | No bound; the sweep's rhythm is left to the design | Nothing to decide now | The spec guesses a user-visible wait; no test can fail it |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — An unanswered order is declined between 10 and 11 minutes after it was placed; a restaurant accept that reaches the order before the decline is recorded still wins. If a sweep every minute does not fit the wave, the fallback is 10 to 12 minutes and it goes back to the owner.
- answered-by: acting
- round: 1
- applies-to: 1

## Q4 — Written notice to restaurants before switch-on · round 1, 4 of 5

- question: The Legal Adviser's answer asks for written notice to restaurants before the automatic decline is switched on. The PRD has nothing for it. Do we cut it, leave it for later, or bring it in?
- scenario: Restaurants gain a new obligation: answer within 10 minutes or lose the order (assumption ASM-12). The Legal Adviser answered yes with conditions on the decline wording and said the PRD can be signed once its owner confirms a restaurant notice plan exists, the wording fix for message MSG-05, and that nothing is charged before accept. The notice is a communication step by people, not a change to the tablet or the orders service, so it adds no repo and no build task. It is discovered surface: neither the brief nor the outline names it. They also asked that the partner agreement cover the rule, that no fee or penalty be added without a further review, and that the decline reason be a fixed code, never free text, kept out of any restaurant scoring.
- example: The automatic decline is not switched on until restaurants have been given written notice that an order unanswered for 10 minutes is declined, and the partner agreement has been checked to cover the rule. No fee or penalty is added. This adds no repo and no build task.
- recommendation: C — It is the Legal Adviser's condition and the cheapest way to protect restaurants and the accept-share guardrail; it adds no build cost. A and B leave the signing blocked.
- rests-on: the Legal Adviser answered yes with conditions [observed: MAN-2756]; the notice needs no build task [assumed]; the partner agreement covers a 10-minute rule [none: nobody has checked]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: the notice is not part of this item | PRD stays as written | The Legal Adviser's condition for signing is not met; restaurants learn of the rule by losing an order |
| **B** | Later: a notice is a later initiative, named in the PRD's Later list | Keeps this wave unchanged | Same signing problem; the switch could go on before restaurants know |
| **C** | Bring in as a release condition, no build: the switch is not turned on until restaurants have written notice and the partner agreement is checked; the PRD names it in constraints | Meets Legal's condition; protects the accept-share guardrail; costs no repo or wave | Switch-on waits for people outside the build, and someone must own the notice |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: C — Bring in as a release condition with no build task. The automatic decline is not switched on until restaurants have had written notice and the partner agreement is checked to cover the 10-minute rule. No fee or penalty is added without a further review; the decline reason is a fixed code, never free text, kept out of any restaurant scoring. The Product Manager owns the notice plan and the agreement check; the Legal Adviser confirms the agreement covers the rule.
- answered-by: acting
- round: 1
- applies-to: 1

## Q5 — Ten low-stakes assumptions that only release can settle · round 1, 5 of 5

- question: The PRD carries ten small assumptions that nothing before release can check. Do we accept them together, at the defaults written beside each?
- scenario: None of these changes what we build, and each is cheap to reverse. They are all about the world after release, so only real use can show them false. A live PRD may carry no open assumption, so each needs a close. Two of them state one fact: assumption ASM-09 repeats assumption ASM-03 (a support tally starts two weeks before release); I merge them into ASM-03 in the revise. The list, each with what happens if it is false: assumption ASM-01 how often orders go unanswered is unknown (the tally at release shows the size); ASM-03 with ASM-09 the tally starts two weeks before release (the baseline is late and the release waits); assumption ASM-04 no launch date forces this (the priority changes); assumption ASM-05 the size of the harm is unmeasured (the case is weaker or stronger); assumption ASM-07 the tally stays manual (a data flow is added and asked); assumption ASM-08 support rarely needs to rescue a slow restaurant (re-accept once becomes a later initiative); assumption ASM-10 fewer than 2 contacts per 100 orders is too rare to justify a wave (the kill line moves); assumption ASM-11 a 5-point fall in accept share shows harm (the guardrail moves); assumption ASM-12 restaurants accept the new rule (restaurants push back; the notice and the Legal Adviser's conditions apply); assumption ASM-13 the tally's first volumes are large enough to set a minimum order count (success cannot be read in 4 weeks). Not in this question: assumption ASM-06 and ASM-17 (the Tech Lead, at grounding), assumption ASM-14 and ASM-15 (the Release & Ops Lead, the PRD gate), ASM-16 (the Legal Adviser, answered yes with conditions).
- example: Assumptions ASM-01, ASM-03 (merged with ASM-09), ASM-04, ASM-05, ASM-07, ASM-08, ASM-10, ASM-11, ASM-12 and ASM-13 are accepted as risks at their stated defaults. Real use after release shows each false; the tally is read at the release gate and four weeks after switch-on.
- recommendation: A — None changes what we build, each is cheap to reverse, and only real use can settle them. Going through them one by one costs a round and settles nothing.
- rests-on: none changes the shape [observed: the PRD's dependent-requirements column]; a support tally can be kept by hand [assumed]; restaurants will accept the rule [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk, all ten, at the defaults written beside each; each is shown false by real use after release | One decision; none changes what we build | Several guesses go on unchecked; worst case the success number cannot be read or restaurants push back | accepted-risk |
| **B** | Overridden: the owner changes the default of one or more in their own words, the rest stay accepted | Lets the owner correct any one | Slower; a changed default may change a number or a message | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accepted risk, all ten (ASM-01, 03, 04, 05, 07, 08, 10, 11, 12, 13) at their stated defaults, with ASM-09 merged into ASM-03. ASM-12 is gated by the Q4 constraint: written notice to restaurants first, the Legal Adviser confirms the partner agreement covers the rule, and a fall of 5 points or more in the accept share triggers switch-off.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- shown_false_by: the tally read at the release gate and four weeks after switch-on; for ASM-12 a fall of 5 points or more in the accept share, which triggers switch-off

## Q6 — Is nothing charged to the customer before the restaurant accepts? · round 2, 1 of 1

- question: Assumption ASM-18 says nothing is charged, held or authorised before the restaurant accepts. Is it true in production?
- scenario: Message MSG-04 tells a customer whose order was declined automatically that nothing was charged, and the Legal Adviser's yes with conditions (MAN-2756) relies on it. The business brief states it, but nobody has checked it against production. requirement REQ-13 depends on it. If it is false, MSG-04 cannot say it, the wording is reworked, Legal is asked again, and payments may come into an item that today keeps them out of scope. The Release & Ops Lead is the person who can check it (or name who can); they searched tiffin-orders, tiffin-common and tiffin-customer-app and found no charge code, but cannot see production or a payment provider.
- example: Nothing is charged before accept (ASM-18) is checked against the payment provider's records for a few real declined or unanswered orders by the Release & Ops Lead, via whoever runs payments, before the PRD is signed. Until then MSG-04's statement about money is unverified.
- recommendation: C — The Release & Ops Lead says it is not confirmed and not refuted, and only the provider's records can settle it. Accepting it as a risk is not offered for a fact someone can check.
- rests-on: nothing is charged before accept [none: the brief's claim, no production check]; no charge code in tiffin-orders, tiffin-common, tiffin-customer-app [observed: Release & Ops Lead's search, MAN-2765]; the Legal Adviser relies on it [observed: MAN-2756]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: a check against the payment provider's records shows no charge, hold or authorisation for declined or unanswered orders | MSG-04 stays as written | Needs someone who can see the provider | confirmed |
| **B** | Refuted: something is charged or held before accept | Finds the problem before release | MSG-04 and REQ-13 change; payments may come in; Legal is asked again | refuted |
| **C** | Open: the Release & Ops Lead brings the answer at the PRD gate; until then MSG-04's money statement is treated as unverified | Nothing is guessed; the rest of the PRD goes on | The PRD cannot be signed until it is brought | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: C — Not confirmed, not refuted. The Release & Ops Lead (MAN-2765) searched tiffin-orders, tiffin-common and tiffin-customer-app and found no charge code, cannot see production, and will ask the Chief of Staff to get whoever runs the payment provider to confirm that declined or unanswered orders have no charge, hold, authorisation or later refund step, from the provider's records for a few real orders, before the PRD is signed. Until then MSG-04's money statement is unverified; the rest of the PRD can go on.
- answered-by: acting
- round: 2
- applies-to: 1
- evidence: none
- asked-to: Release & Ops Lead
