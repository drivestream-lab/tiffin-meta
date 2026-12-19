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

# Decisions — INIT-TIF-016

- status: resolved
- cycle: 2
- checked-at: 2026-12-19T10:26:38Z

## Q1 — Telling restaurants before the rule changes · round 1, 1 of 12

- question: Restaurants that could answer late will now have an unanswered order declined after 10 minutes. Do we tell them first, and is that part of this item?
- scenario: Legal (the Legal Adviser's answer on MAN-2795) asked us to confirm that the partner agreement allows an automatic decline and that restaurants are told. PRD candidate 1 covers restaurant staff only when they tap a late accept (message MSG-07) and says nothing about a notice before launch. This is discovered surface, decided here as cut, later or bring-in. A notice is not build work in the three repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app).
- example: "Before switch-on, restaurants are told that an order nobody answers within 10 minutes is declined, and the Legal Adviser confirms the partner agreement allows it (release condition, no build cost)."
- recommendation: A — A — it costs no build, answers Legal's request, and a surprise decline of a restaurant's order is the likeliest complaint at launch.
- rests-on: Legal asked for it [declared: Legal Adviser, MAN-2795]; the partner agreement allows an automatic decline [none]; a notice needs no work in the three repos [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in, outside the build: a release condition: restaurants are told, and the Legal Adviser confirms the partner agreement allows it, before switch-on. | Restaurants are not surprised; answers Legal; keeps the budget of 3 repos and 1 wave. | Release waits for the notice and the agreement check; someone must send it. |
| **B** | Later: ship without a notice. | Nothing waits. | Restaurants learn of the rule from a refused late accept; possible agreement breach. |
| **C** | Cut: not this item. | Smallest paper. | Same risk as B with no record that it is wanted. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Bring in, outside the build: a release condition: restaurants are told, and the Legal Adviser confirms the partner agreement allows it, before switch-on.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q2
- provisional: A — bring in outside the build, as a release condition: restaurants are told before switch-on and the Legal Adviser confirms the partner agreement allows it; if it does not, the automatic decline waits (a hold, not a rescope). Default sender: the Release & Ops Lead. No tablet banner or in-app notice (that would be build).
- actor: claude-code
- actor-type: agent

## Q2 — The console shows nothing when support tries to change an already-decl · round 1, 2 of 12

- question: Do we change the console so support is told when an order is already declined, or leave it as it is today?
- scenario: PRD candidate 1 says support is told "already declined" (message MSG-08, requirement REQ-05) and also says the console is not changed (constraints, decision PDC-02). Assumption ASM-15 said the console already shows a refusal. The Tech Lead read the code (MAN-2797) and found it does not: tiffin-console throws on a failed answer, the buttons do not catch it, so support sees no message and the row stays until reload. The order itself cannot change, so the customer's answer is safe. ASM-15 is refuted, so the PRD contradicts itself. The surface is beyond the outline's scope: cut, later or bring-in. The console fix is S, one file, in a fourth repo (tiffin-console); the wave is about 6 to 6.5 M against a stated guess of 6 M.
- example: "The console is not changed (PDC-02). When support taps accept or cancel on an order that is already declined, the order does not change and the console shows no message, as today (ASM-15 refuted, MAN-2797). A console message for this is Later."
- recommendation: A — A — The order cannot change either way, the console behaves after this change as it does today, and the wave has almost no room, so a fourth repo is the wrong place to spend it. The Later entry keeps it wanted.
- rests-on: the console shows nothing on a refused change today [observed: Tech Lead, MAN-2797]; the console fix is S, one file [observed: Tech Lead, MAN-2797]; the wave is about 6 to 6.5 M against a guess of 6 M [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Later: the console is not changed. Support gets no message on a refused change (as today); requirement REQ-05, requirement REQ-14, journey JRN-04 and MSG-08 drop the promise to tell support, and the console fix goes in the Later list. | Keeps 3 repos and 1 wave; nothing new for support to learn; the answer still never changes. | Support sees no explanation on a declined order; they may repeat the tap or phone. |
| **B** | Bring in: a small console change shows MSG-08. The budget is raised to 4 repos, 1 wave, knowingly. | Support is told, as the PRD already promises. | A fourth repo in a wave with almost no room; second thing cut if the wave runs over. |
| **C** | Cut: not this item, with no Later entry. | Smallest paper. | Same effect as A, and nothing records that it is wanted. |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Later: the console is not changed. Support gets no message on a refused change (as today); requirement REQ-05, requirement REQ-14, journey JRN-04 and MSG-08 drop the promise to tell support, and the console fix goes in the Later list.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q5
- provisional: A — Later. The console is not changed; support gets no message on a refused change, as today. Remove the promise to tell support from REQ-05, REQ-14, JRN-04 step 3 and the CAP-05 error row; drop MSG-08; mark ASM-15 refuted; add the console message to Later. New bet: support may repeat taps or phone about declined orders; shown false by support's tally of those after switch-on; if a visible share of contacts, bring the console fix in first.
- actor: claude-code
- actor-type: agent

## Q3 — How many repos and waves, and what is in, out and later · round 1, 3 of 12

- question: How many repos and waves, and what is in, out and later?
- scenario: Brief: appetite small, one wave. Tech Lead sized auto-decline at about 5 to 5.5 M across three repos (MAN-2787).
- example: Budget: 3 repos, 1 wave. In: scope item SCP-01 to scope item SCP-05. Out: payments, courier, menus, ratings, after cooking. Later: console overdue queue, reminders, per-restaurant limit, push/SMS/email.
- recommendation: A — A — smallest budget that does the whole job
- rests-on: Auto-decline is about 5 to 5.5 M [observed: MAN-2787]; a wave holds about 6 M [assumed]; tablet client not seen, its size unchecked [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 3 repos, 1 wave, console untouched | Fits the brief's appetite and lists | About 5 to 5.5 M of a 6 M guess: thin room |
| **B** | A plus a console tweak (4 repos) | Support sees the auto-decline reason | Unrequested; eats the last room |
| **C** | 2 repos, tablet mapping later | Most room | Tablet shows an unexplained failure |

- raiser: product-manager
- blocks: true
- kind: budget
- answer: A — 3 repos, 1 wave, console untouched
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q2
- provisional: A — 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (MAN-2788)
- actor: claude-code
- actor-type: agent

## Q4 — Which shape does the job inside the budget · round 1, 4 of 12

- question: Which shape does the job inside the budget?
- scenario: Brief names auto-decline; reminders, a console queue and no-build were priced (MAN-2787).
- example: Shape chosen: auto-decline after 10 minutes, the only priced shape that gives every order an answer without a person phoning the restaurant.
- recommendation: A — A — only shape that meets the job for every order
- rests-on: Auto-decline fits 1 wave [observed: MAN-2787]; reminders never guarantee an answer [observed: MAN-2787]; the order page counts as told [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Auto-decline after 10 minutes | Guarantees an answer; fits 1 wave | Race at minute 10; customer only told on the order page |
| **B** | Reminders only | Cheaper | No guaranteed answer |
| **C** | Console overdue queue | Cheapest | Support still phones each restaurant |
| **D** | No-build | No cost | Problem stays |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: A — Auto-decline after 10 minutes
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q3
- provisional: A — auto-decline after 10 minutes (MAN-2789)
- actor: claude-code
- actor-type: agent

## Q5 — How do we record the problem's evidence and the reason for now · round 1, 5 of 12

- question: How do we record the problem's evidence and the reason for now?
- scenario: Brief: frequency unknown, tally gives the baseline; no trigger date.
- example: Some restaurants answer late or never; customers find out only by calling support, and at dinner time support cannot keep up. Frequency and cost per case are not yet measured (assumed, reported by the support lead); support's two-week tally gives the baseline. No dated trigger.
- recommendation: A — A — follows the brief's own plan; the tally gives the number anyway
- rests-on: Support phones restaurants today [observed: brief]; frequency unknown [observed: brief]; orders data could give a past count [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Record as assumed; tally is the baseline; no dated trigger | No delay; follows the brief | Size of problem is a guess until the tally |
| **B** | As A, but pull a past count from orders data before the PRD gate | A real baseline sooner | Delays the PRD; data may not be kept |
| **C** | Owner names a trigger | Dated reason | Needs facts only the owner has |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: A — Record as assumed; tally is the baseline; no dated trigger
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q1
- provisional: A — record the problem as assumed, support's two-week tally as baseline, no dated trigger (MAN-2786)
- actor: claude-code
- actor-type: agent

## Q6 — Do we accept what the customer, tablet and support see, and the stored · round 1, 6 of 12

- question: Do we accept what the customer, tablet and support see, and the stored reason?
- scenario: Auto-decline shows people results they did not enter; customer is only told on the order page (no push, SMS, email).
- example: Exposures accepted: customer sees waiting then the result with its reason (no mention of money); tablet shows a refused late accept; support sees the reason. The reason is stored with the order. Told means the order page. No live PRD is touched.
- recommendation: A — A — fits the budget; the brief names no channel
- rests-on: Customer app shows status on the order page only [observed: MAN-2787]; no push, SMS or email exists [observed: MAN-2787]; customers revisit the order page while waiting [assumed]; no live PRD in docs/prd [observed: desk]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept all; order page counts as told; push/SMS/email later | Fits budget and the brief | A customer who never reopens the page is not told |
| **B** | Accept all; release waits for a push/SMS initiative | Customer truly told | Release waits on work beyond the budget |
| **C** | Tablet silently ignores a late accept | Less to build | Staff cook a declined order |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — Accept all; order page counts as told; push/SMS/email later
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q4
- provisional: A — accept all three exposures and the stored reason; the order page counts as told (MAN-2790)
- actor: claude-code
- actor-type: agent

## Q7 — What are the order's states, and may support accept an auto-declined o · round 1, 7 of 12

- question: What are the order's states, and may support accept an auto-declined order?
- scenario: Brief: support steps in on any order, but the customer's answer never changes.
- example: States: waiting (placed), accepted, declined (cancelled plus a reason). A declined order stays declined; support may accept or cancel while waiting. Lifecycle: create in, change in, retire n/a, dependency lost in.
- recommendation: A — A — keeps the brief's one hard rule
- rests-on: Console has Accept and Cancel for placed orders [observed: MAN-2787]; a reject today becomes cancelled with no reason [observed: MAN-2787]; accept only works from placed [observed: MAN-2787]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Support acts while waiting; declined is final | Keeps the answer unchanged; no console change | Support cannot rescue an auto-declined order |
| **B** | Support may accept an auto-declined order | Rescue at dinner time | Breaks the brief's rule; new transition |
| **C** | Accept the three states, but support may only cancel while waiting (no accept) | Smaller support change | Support cannot accept for a restaurant whose tablet is off |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Support acts while waiting; declined is final
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q5
- provisional: A — support accepts or cancels while waiting; a declined order stays declined (MAN-2791)
- actor: claude-code
- actor-type: agent

## Q8 — What number says it worked, what says it failed, and what must not get · round 1, 8 of 12

- question: What number says it worked, what says it failed, and what must not get worse?
- scenario: Brief: contacts per 100 orders fall by half; no window, kill or guardrail given.
- example: Success: contacts about unanswered orders per 100 orders fall by at least half against the two-week tally, over 4 weeks after switch-on. Kill: under a quarter at 4 weeks, or no tally kept. Guardrail: delivered per 100 placed falls by no more than 3 points.
- recommendation: A — A — brief's number plus the required kill and guardrail
- rests-on: Success is a halving of contacts per 100 orders [observed: brief]; baseline unknown until the tally [observed: brief]; the tally runs two weeks before release [assumed]; orders data can give delivered per 100 placed [assumed]; 4 weeks, a quarter and 3 points are proposals [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Halving over 4 weeks; kill under a quarter; guardrail 3 points | Uses the brief's number; meets the check | Window, quarter and 3 points are proposals |
| **B** | Owner gives own numbers | Owner's numbers | Needs numbers |
| **C** | Success only | Simplest | No kill or guardrail; fails the check |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Halving over 4 weeks; kill under a quarter; guardrail 3 points
- answered-by: owner
- round: 1
- applies-to: 2
- from: outline Q6
- provisional: A — halving over 4 weeks; kill under a quarter or no tally; guardrail 3 points; a guardrail breach is also a kill signal (MAN-2792)
- actor: claude-code
- actor-type: agent

## Q9 — The kill assumption: support contacts are driven by unanswered orders · round 1, 9 of 12

- question: Do we go ahead on the bet that most of support's contacts are about orders nobody answered (assumption ASM-10), so that declining them automatically will halve the contacts?
- scenario: PRD candidate 1 rests on assumption ASM-10 (requirement REQ-01), the kill assumption. Nobody has counted it; the frequency itself is assumed (assumption ASM-01). Only real use settles it: support's tally from two weeks before release and the 4 weeks after switch-on (kill threshold in product decision PDC-07).
- example: "ASM-10 (kill assumption, evidence assumed): support contacts are driven by unanswered orders. Closed as accepted-risk; shown false by support's tally if contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks of the automatic decline (PDC-07)."
- recommendation: A — A — only real use settles it, the kill rule already stops us after 4 weeks, and no past count exists to check.
- rests-on: no past count of unanswered orders exists [observed: brief, "How often it happens now: we don't know"]; the kill threshold is a quarter over 4 weeks [observed: PRD success-measure, PDC-07]; contacts about unanswered orders drive support's load [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: go on; settled at release by the tally; shown false if contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks. | No delay; the kill rule and tally already measure it. | If false, a wave of about 5 to 5.5 M is spent on a shape that does not move the number. | accepted-risk |
| **B** | Refuted: send it back to the outline for a smaller shape. | Avoids spending a wave on an unproven claim. | Delays the item; any other shape has no count either. | refuted |
| **C** | Check first: ask support for a past count before signing. | Turns a bet into a fact. | The brief says no count exists; delays signing. | confirmed |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted risk: go on; settled at release by the tally; shown false if contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks.
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: assumed
- asm: ASM-10
- shown_false_by: contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks
- from: question-log Q1
- provisional: A — accepted risk. Go on; the 4-week kill rule tests it. Added check: the two pre-release weeks of the tally give a free read; if contacts about unanswered orders are a small share of all contacts, reshape before switch-on. Owner to confirm support commits to keeping the tally.
- actor: claude-code
- actor-type: agent

## Q10 — The low-stakes release bets, together · round 1, 10 of 12

- question: Eight assumptions in PRD candidate 1 can only be settled by real use or by data that exists after release. Do we accept them together, each with its default if false?
- scenario: All eight carry over from the outline (assumption ASM-01, assumption ASM-02, assumption ASM-03, assumption ASM-06, assumption ASM-09, assumption ASM-11, assumption ASM-12, assumption ASM-13). None changes what we build; each has a written default if false and is cheap to reverse. ASM-02 (orders data could give a past count) and ASM-13 (orders data can give delivered per 100 placed) are facts the orders data may answer today.
- example: "ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12 (evidence assumed): accepted-risk, settled at release by support's tally, the wave outcome and order-page visits; ASM-02 and ASM-13 carried to grounding (Tech Lead); each default if false as written."
- recommendation: B — B — six are bets only use settles, but ASM-02 and ASM-13 are facts the orders data can answer now.
- rests-on: none of the eight changes what we build [observed: PRD assumptions table, defaults column]; the tally runs two weeks before release [assumed]; orders data can give a past count and delivered per 100 placed [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept all eight as accepted-risk at release, each shown false by its own measure. | No delay; every default is already written. | Two checkable facts stay guesses; if several fail together there is no baseline or guardrail. | accepted-risk |
| **B** | Accept six (ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12) as accepted-risk; carry ASM-02 and ASM-13 to the Tech Lead's grounding. | Turns two guesses into facts; signing does not wait. | Costs a check by the Tech Lead. | accepted-risk |
| **C** | Go through them one by one. | Full control. | Eight more questions for no change in what we build. | confirmed |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B — Accept six (ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12) as accepted-risk; carry ASM-02 and ASM-13 to the Tech Lead's grounding.
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: assumed
- from: question-log Q3
- provisional: B — accepted-risk for ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12 (each shown false by its own measure; if the tally does not run two weeks before release, there is no baseline and the kill rule applies). ASM-02 and ASM-13 are not bets: carried to the Tech Lead's grounding (can the orders data give a past count of unanswered orders, and delivered per 100 placed); signing does not wait; written defaults apply if the data cannot.
- actor: claude-code
- actor-type: agent

## Q11 — The four checkable facts · round 1, 11 of 12

- question: Four assumptions in PRD candidate 1 are facts a teammate can check, not bets. How do we close them?
- scenario: Two have answers already: assumption ASM-04 (Legal confirms the decline wording) was answered by the Legal Adviser, yes with two conditions (MAN-2795); assumption ASM-07 (an environment-setting switch takes effect within 5 minutes) by the Release & Ops Lead, yes with conditions (MAN-2796). Assumption ASM-05 (tablet client size, and what the console shows on a refused change) and assumption ASM-08 (decline recorded within 1 minute of the 10th minute) wait on the Tech Lead (MAN-2797); only the code settles them, and grounding reads the code. This question was added when the round was checked, so the round has 4 questions.
- example: "ASM-04 confirmed with conditions (Legal Adviser, MAN-2795): message MSG-03 only for reason no-answer-in-time, else message MSG-06; no authorisation hold. ASM-07 confirmed with conditions (Release & Ops Lead, MAN-2796): setting change only, at least 2 instances, timers survive a restart, the decline checks the switch when it fires, rehearsal over 4 minutes makes it a runtime setting. ASM-05 and ASM-08 carried to grounding (Tech Lead): if false, cut customer-app wording first, or widen the 1-minute bound."
- recommendation: A — A — the owners of both answered facts settled them and the conditions go into the paper now; the two code facts are checked from the code at grounding, and the defaults already say what to cut.
- rests-on: Legal and Release & Ops answered yes with conditions [declared: MAN-2795, MAN-2796]; the tablet size and the 1-minute bound are checkable from the code [none]; the wave fits at about 5 to 5.5 M [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirm ASM-04 and ASM-07 with their conditions, written into the PRD at revise; carry ASM-05 and ASM-08 to the Tech Lead at grounding. | Closes what is answered; conditions get written down; no wait. | The Tech Lead's answer may break the thin budget (about 5 to 5.5 M against 6 M, a guess) after signing. | confirmed |
| **B** | As A, but wait for MAN-2797 and close ASM-05 and ASM-08 now. | Budget risk known before the gate. | Holds the round. | confirmed |
| **C** | Refuted: send the PRD back for a different switch or wording. | Avoids both conditions. | Neither teammate said no; costs a round for no gain. | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirm ASM-04 and ASM-07 with their conditions, written into the PRD at revise; carry ASM-05 and ASM-08 to the Tech Lead at grounding.
- answered-by: owner
- round: 1
- applies-to: 2
- evidence: none
- asked-to: tech-lead
- checked-by: Legal Adviser (MAN-2795), Release & Ops Lead (MAN-2796)
- from: question-log Q4
- provisional: A — ASM-04 and ASM-07 confirmed with their conditions (written into REQ-08, REQ-09, REQ-11 and the operations line at revise); ASM-05 and ASM-08 carried to the Tech Lead at grounding (if ASM-05 is false cut extra customer-app wording first; if ASM-08 is false widen the 1-minute bound and soften the 10-minute wording).
- actor: claude-code
- actor-type: agent

## Q12 — What counts as a "small share" in the early read · round 1, 12 of 12

- question: When the two pre-release tally weeks show contacts about unanswered orders are a small share of all support contacts, we reshape before switch-on. How small is small?
- scenario: PRD candidate 1 writes this rule in the success measure and in assumptions ASM-01 and ASM-10 (the kill assumption) with no number, so the spec and the support lead would each guess where it trips. Support's tally starts two weeks before release (assumption ASM-12), so the number is read before any build is wasted. Success is halving contacts about unanswered orders per 100 orders (decision PDC-07); if these contacts are a small part of the load, halving them cannot move support's load much. No past count exists, so any threshold is a proposal (like assumption ASM-09).
- example: "Early read (ASM-10): if, in the two pre-release tally weeks, contacts about unanswered orders are under 1 in 5 of all support contacts, we reshape before switch-on. The 1 in 5 is a proposal (ASM-09)."
- recommendation: A — A — It is the only option that can stop a wave before it is spent, and at 1 in 5 the halving still means at least a tenth of support's load. The number is a proposal the tally can correct.
- rests-on: no past count exists [observed: brief, "How often it happens now: we don't know"]; the tally runs two weeks before release [assumed]; 1 in 5 is a fair line for "small" [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Reshape if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release weeks. | Halving them moves at least 10% of support's load; simple to read from the tally. | A guess; a share just above 20% still ships a modest win. |
| **B** | Reshape if under 1 in 10 (10%). | Rarely stops the item; keeps the brief's intent. | Allows an item that halves only 5% of the load. |
| **C** | No early-read rule: only the 4-week kill rule applies. | Simplest; no guess. | We learn the problem was small only after a wave is spent. |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Reshape if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release weeks.
- answered-by: owner
- round: 1
- applies-to: 2
- from: question-log Q6
- provisional: A — reshape before switch-on if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks; 1 in 5 is a proposal (ASM-09). The owner may lower the line at the decision packet.
- actor: claude-code
- actor-type: agent

## Q13 — Staff may cook a declined order until they tap accept · round 2, 1 of 2

- question: Do we accept, as a cost of the promoted shape, that restaurant staff may cook an order the customer was told is declined until they tap accept?
- scenario: Candidate 2 (promoted, product decision PDC-17) leaves a declined order on the restaurant's tablet; staff learn of the decline only when they tap accept and read "This order was declined and cannot be made." (message MSG-07). A restaurant that is slow to tap may start the food first. Nothing is charged either way and the customer's answer never changes, but the restaurant loses the food. The PRD carries this as assumption ASM-18 (accepted risk, shown false if staff still make food for declined orders after switch-on). The review asks you to confirm that this cost is yours to accept, and what happens if it shows up.
- example: "The owner accepts that restaurant staff may cook a declined order until they tap accept (ASM-18, accepted risk). Taking the declined order off the tablet is Later; bring it in first if staff still make food for declined orders after switch-on."
- recommendation: A — The cost falls on the restaurant, not the customer or the charge, and it is told about the rule before switch-on; bringing it in breaks the one-wave appetite you set. The signal that would bring it in is already written.
- rests-on: candidate 2 is about 5.5 to 6 M and candidate 1 about 6 to 6.5 M [observed: Tech Lead, MAN-2817]; nothing is charged before the restaurant accepts [observed: brief]; staff do not make food for declined orders once refused at tap time [assumed]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Accept the cost; ASM-18 stays an accepted risk; taking the order off the tablet stays Later | Fits one wave (about 5.5 to 6 M against 6 M); no tablet feed. | A restaurant may waste food on a declined order until the notice before switch-on (product decision PDC-09) sinks in. | none; the PRD already says this (ASM-18, PDC-12, the Later list). The review records you as the owner of the con. |
| **B** | Bring in taking the declined order off the tablet now (candidate 1's shape) | Staff see the decline at once. | A tablet feed; about 6 to 6.5 M against 6 M, so the wave is exceeded. | back into the cycle (a root: PDC-17, PDC-12) |

- raiser: resolve-decisions
- blocks: true
- kind: scope-change
- answer: A — Accept the cost; ASM-18 stays an accepted risk; taking the order off the tablet stays Later
- answered-by: owner
- round: 2
- applies-to: 2
- from: review unowned-con Q8-B

## Q14 — Does the guardrail catch the harm this shape can cause · round 2, 2 of 2

- question: Is "delivered orders per 100 placed fall by no more than 3 points" the right guardrail for the harm of an automatic decline, or do we add a second measure?
- scenario: The shape can harm in two ways. (1) A restaurant that would have accepted at minute 11 loses the order, so fewer orders are delivered: the guardrail catches that. (2) Staff cook an order already declined, which wastes food and tells us the tablet change is not enough (assumption ASM-18): the guardrail does not catch it, because the customer's order was declined either way. The only signal for (2) today is staff still making food for declined orders, which nobody counts. The late accepts refused after the decline (message MSG-07) are the nearest countable proxy, but nothing says the data can give it (assumption ASM-13 is already carried, not yet checked).
- example: "Guardrail: delivered orders per 100 placed fall by no more than 3 points over the same 4 weeks. Also reported, no threshold: late accepts refused per 100 automatic declines."
- recommendation: A — Loss of orders is the harm that would kill this item, and the guardrail already catches it. The wasted-food harm costs a restaurant food, not a customer an answer, has its own signal in ASM-18, and a second measure needs data nobody has checked.
- rests-on: restaurants may lose orders they would have accepted at minute 11 [assumed]; orders data can give delivered per 100 placed [assumed]; a late-accept refusal count can be read [none]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep the guardrail as it is: delivered per 100 placed, 3 points, same 4 weeks; (2) stays covered by ASM-18's signal. | No new count; nothing new to build or tally. | Wasted food is seen only if staff or restaurants say so. | none |
| **B** | Add a reported-only second measure: late accepts refused per 100 automatic declines, in the same 4 weeks. No threshold, no kill. | Gives a number for (2); read next to the first. | Needs the data to exist (ASM-13 and the refusal count, carried to grounding); no line for what is too high. | success.guardrail gets a second counted thing; ASM-18's "shown false by" cites it; ASM-13 widens to this count |
| **C** | Replace the guardrail with the refused-accept count and a threshold. | Aims at the shape's own harm. | Needs a threshold nobody has; drops the check on lost orders. | success.guardrail changed; threshold the owner names |

- raiser: resolve-decisions
- blocks: true
- kind: success
- answer: A — Keep the guardrail as it is: delivered per 100 placed, 3 points, same 4 weeks; (2) stays covered by ASM-18's signal.
- answered-by: owner
- round: 2
- applies-to: 2
- from: review guardrail-fit success
