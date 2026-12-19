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

# Questions — INIT-TIF-016

## Q1 — The kill assumption: support contacts are driven by unanswered orders · round 1, 1 of 3

- question: Do we go ahead on the bet that most of support's contacts are about orders nobody answered (assumption ASM-10), so that declining them automatically will halve the contacts?
- scenario: PRD candidate 1 rests on assumption ASM-10 (requirement REQ-01), the kill assumption. Nobody has counted it; the frequency itself is assumed (assumption ASM-01). Only real use settles it: support's tally from two weeks before release and the 4 weeks after switch-on (kill threshold in product decision PDC-07).
- example: "ASM-10 (kill assumption, evidence assumed): support contacts are driven by unanswered orders. Closed as accepted-risk; shown false by support's tally if contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks of the automatic decline (PDC-07)."
- recommendation: A — only real use settles it, the kill rule already stops us after 4 weeks, and no past count exists to check.
- rests-on: no past count of unanswered orders exists [observed: brief, "How often it happens now: we don't know"]; the kill threshold is a quarter over 4 weeks [observed: PRD success-measure, PDC-07]; contacts about unanswered orders drive support's load [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: go on; settled at release by the tally; shown false if contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks. | No delay; the kill rule and tally already measure it. | If false, a wave of about 5 to 5.5 M is spent on a shape that does not move the number. | accepted-risk |
| **B** | Refuted: send it back to the outline for a smaller shape. | Avoids spending a wave on an unproven claim. | Delays the item; any other shape has no count either. | refuted |
| **C** | Check first: ask support for a past count before signing. | Turns a bet into a fact. | The brief says no count exists; delays signing. | confirmed |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — accepted risk. Go on; the 4-week kill rule tests it. Added check: the two pre-release weeks of the tally give a free read; if contacts about unanswered orders are a small share of all contacts, reshape before switch-on. Owner to confirm support commits to keeping the tally.
- answered-by: acting
- round: 1
- applies-to: 1
- actor: claude-code
- actor-type: agent
- evidence: assumed
- asm: ASM-10
- shown_false_by: contacts about unanswered orders per 100 orders fall by less than a quarter after 4 weeks

## Q2 — Telling restaurants before the rule changes · round 1, 2 of 3

- question: Restaurants that could answer late will now have an unanswered order declined after 10 minutes. Do we tell them first, and is that part of this item?
- scenario: Legal (the Legal Adviser's answer on MAN-2795) asked us to confirm that the partner agreement allows an automatic decline and that restaurants are told. PRD candidate 1 covers restaurant staff only when they tap a late accept (message MSG-07) and says nothing about a notice before launch. This is discovered surface, decided here as cut, later or bring-in. A notice is not build work in the three repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app).
- example: "Before switch-on, restaurants are told that an order nobody answers within 10 minutes is declined, and the Legal Adviser confirms the partner agreement allows it (release condition, no build cost)."
- recommendation: A — it costs no build, answers Legal's request, and a surprise decline of a restaurant's order is the likeliest complaint at launch.
- rests-on: Legal asked for it [declared: Legal Adviser, MAN-2795]; the partner agreement allows an automatic decline [none]; a notice needs no work in the three repos [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in, outside the build: a release condition: restaurants are told, and the Legal Adviser confirms the partner agreement allows it, before switch-on. | Restaurants are not surprised; answers Legal; keeps the budget of 3 repos and 1 wave. | Release waits for the notice and the agreement check; someone must send it. |
| **B** | Later: ship without a notice. | Nothing waits. | Restaurants learn of the rule from a refused late accept; possible agreement breach. |
| **C** | Cut: not this item. | Smallest paper. | Same risk as B with no record that it is wanted. |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: A — bring in outside the build, as a release condition: restaurants are told before switch-on and the Legal Adviser confirms the partner agreement allows it; if it does not, the automatic decline waits (a hold, not a rescope). Default sender: the Release & Ops Lead. No tablet banner or in-app notice (that would be build).
- answered-by: acting
- round: 1
- applies-to: 1

## Q3 — The low-stakes release bets, together · round 1, 3 of 3

- question: Eight assumptions in PRD candidate 1 can only be settled by real use or by data that exists after release. Do we accept them together, each with its default if false?
- scenario: All eight carry over from the outline (assumption ASM-01, assumption ASM-02, assumption ASM-03, assumption ASM-06, assumption ASM-09, assumption ASM-11, assumption ASM-12, assumption ASM-13). None changes what we build; each has a written default if false and is cheap to reverse. ASM-02 (orders data could give a past count) and ASM-13 (orders data can give delivered per 100 placed) are facts the orders data may answer today.
- example: "ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12 (evidence assumed): accepted-risk, settled at release by support's tally, the wave outcome and order-page visits; ASM-02 and ASM-13 carried to grounding (Tech Lead); each default if false as written."
- recommendation: B — six are bets only use settles, but ASM-02 and ASM-13 are facts the orders data can answer now.
- rests-on: none of the eight changes what we build [observed: PRD assumptions table, defaults column]; the tally runs two weeks before release [assumed]; orders data can give a past count and delivered per 100 placed [none]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accept all eight as accepted-risk at release, each shown false by its own measure. | No delay; every default is already written. | Two checkable facts stay guesses; if several fail together there is no baseline or guardrail. | accepted-risk |
| **B** | Accept six (ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12) as accepted-risk; carry ASM-02 and ASM-13 to the Tech Lead's grounding. | Turns two guesses into facts; signing does not wait. | Costs a check by the Tech Lead. | accepted-risk |
| **C** | Go through them one by one. | Full control. | Eight more questions for no change in what we build. | confirmed |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: B — accepted-risk for ASM-01, ASM-03, ASM-06, ASM-09, ASM-11, ASM-12 (each shown false by its own measure; if the tally does not run two weeks before release, there is no baseline and the kill rule applies). ASM-02 and ASM-13 are not bets: carried to the Tech Lead's grounding (can the orders data give a past count of unanswered orders, and delivered per 100 placed); signing does not wait; written defaults apply if the data cannot.
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed

## Q4 — The four checkable facts · round 1, 4 of 4

- question: Four assumptions in PRD candidate 1 are facts a teammate can check, not bets. How do we close them?
- scenario: Two have answers already: assumption ASM-04 (Legal confirms the decline wording) was answered by the Legal Adviser, yes with two conditions (MAN-2795); assumption ASM-07 (an environment-setting switch takes effect within 5 minutes) by the Release & Ops Lead, yes with conditions (MAN-2796). Assumption ASM-05 (tablet client size, and what the console shows on a refused change) and assumption ASM-08 (decline recorded within 1 minute of the 10th minute) wait on the Tech Lead (MAN-2797); only the code settles them, and grounding reads the code. This question was added when the round was checked, so the round has 4 questions.
- example: "ASM-04 confirmed with conditions (Legal Adviser, MAN-2795): message MSG-03 only for reason no-answer-in-time, else message MSG-06; no authorisation hold. ASM-07 confirmed with conditions (Release & Ops Lead, MAN-2796): setting change only, at least 2 instances, timers survive a restart, the decline checks the switch when it fires, rehearsal over 4 minutes makes it a runtime setting. ASM-05 and ASM-08 carried to grounding (Tech Lead): if false, cut customer-app wording first, or widen the 1-minute bound."
- recommendation: A — the owners of both answered facts settled them and the conditions go into the paper now; the two code facts are checked from the code at grounding, and the defaults already say what to cut.
- rests-on: Legal and Release & Ops answered yes with conditions [declared: MAN-2795, MAN-2796]; the tablet size and the 1-minute bound are checkable from the code [none]; the wave fits at about 5 to 5.5 M [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirm ASM-04 and ASM-07 with their conditions, written into the PRD at revise; carry ASM-05 and ASM-08 to the Tech Lead at grounding. | Closes what is answered; conditions get written down; no wait. | The Tech Lead's answer may break the thin budget (about 5 to 5.5 M against 6 M, a guess) after signing. | confirmed |
| **B** | As A, but wait for MAN-2797 and close ASM-05 and ASM-08 now. | Budget risk known before the gate. | Holds the round. | confirmed |
| **C** | Refuted: send the PRD back for a different switch or wording. | Avoids both conditions. | Neither teammate said no; costs a round for no gain. | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — ASM-04 and ASM-07 confirmed with their conditions (written into REQ-08, REQ-09, REQ-11 and the operations line at revise); ASM-05 and ASM-08 carried to the Tech Lead at grounding (if ASM-05 is false cut extra customer-app wording first; if ASM-08 is false widen the 1-minute bound and soften the 10-minute wording).
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: none
- asked-to: legal-adviser, release-ops-lead, tech-lead
- checked-by: Legal Adviser (MAN-2795), Release & Ops Lead (MAN-2796)
- declared_by: legal-adviser, release-ops-lead

## Q5 — The console shows nothing when support tries to change an already-declined order · round 2, 1 of 2

- question: Do we change the console so support is told when an order is already declined, or leave it as it is today?
- scenario: PRD candidate 1 says support is told "already declined" (message MSG-08, requirement REQ-05) and also says the console is not changed (constraints, decision PDC-02). Assumption ASM-15 said the console already shows a refusal. The Tech Lead read the code (MAN-2797) and found it does not: tiffin-console throws on a failed answer, the buttons do not catch it, so support sees no message and the row stays until reload. The order itself cannot change, so the customer's answer is safe. ASM-15 is refuted, so the PRD contradicts itself. The surface is beyond the outline's scope: cut, later or bring-in. The console fix is S, one file, in a fourth repo (tiffin-console); the wave is about 6 to 6.5 M against a stated guess of 6 M.
- example: "The console is not changed (PDC-02). When support taps accept or cancel on an order that is already declined, the order does not change and the console shows no message, as today (ASM-15 refuted, MAN-2797). A console message for this is Later."
- recommendation: A — The order cannot change either way, the console behaves after this change as it does today, and the wave has almost no room, so a fourth repo is the wrong place to spend it. The Later entry keeps it wanted.
- rests-on: the console shows nothing on a refused change today [observed: Tech Lead, MAN-2797]; the console fix is S, one file [observed: Tech Lead, MAN-2797]; the wave is about 6 to 6.5 M against a guess of 6 M [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Later: the console is not changed. Support gets no message on a refused change (as today); requirement REQ-05, requirement REQ-14, journey JRN-04 and MSG-08 drop the promise to tell support, and the console fix goes in the Later list. | Keeps 3 repos and 1 wave; nothing new for support to learn; the answer still never changes. | Support sees no explanation on a declined order; they may repeat the tap or phone. |
| **B** | Bring in: a small console change shows MSG-08. The budget is raised to 4 repos, 1 wave, knowingly. | Support is told, as the PRD already promises. | A fourth repo in a wave with almost no room; second thing cut if the wave runs over. |
| **C** | Cut: not this item, with no Later entry. | Smallest paper. | Same effect as A, and nothing records that it is wanted. |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: A — Later. The console is not changed; support gets no message on a refused change, as today. Remove the promise to tell support from REQ-05, REQ-14, JRN-04 step 3 and the CAP-05 error row; drop MSG-08; mark ASM-15 refuted; add the console message to Later. New bet: support may repeat taps or phone about declined orders; shown false by support's tally of those after switch-on; if a visible share of contacts, bring the console fix in first.
- answered-by: acting
- round: 2
- applies-to: 1

## Q6 — What counts as a "small share" in the early read? · round 2, 2 of 2

- question: When the two pre-release tally weeks show contacts about unanswered orders are a small share of all support contacts, we reshape before switch-on. How small is small?
- scenario: PRD candidate 1 writes this rule in the success measure and in assumptions ASM-01 and ASM-10 (the kill assumption) with no number, so the spec and the support lead would each guess where it trips. Support's tally starts two weeks before release (assumption ASM-12), so the number is read before any build is wasted. Success is halving contacts about unanswered orders per 100 orders (decision PDC-07); if these contacts are a small part of the load, halving them cannot move support's load much. No past count exists, so any threshold is a proposal (like assumption ASM-09).
- example: "Early read (ASM-10): if, in the two pre-release tally weeks, contacts about unanswered orders are under 1 in 5 of all support contacts, we reshape before switch-on. The 1 in 5 is a proposal (ASM-09)."
- recommendation: A — It is the only option that can stop a wave before it is spent, and at 1 in 5 the halving still means at least a tenth of support's load. The number is a proposal the tally can correct.
- rests-on: no past count exists [observed: brief, "How often it happens now: we don't know"]; the tally runs two weeks before release [assumed]; 1 in 5 is a fair line for "small" [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Reshape if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release weeks. | Halving them moves at least 10% of support's load; simple to read from the tally. | A guess; a share just above 20% still ships a modest win. |
| **B** | Reshape if under 1 in 10 (10%). | Rarely stops the item; keeps the brief's intent. | Allows an item that halves only 5% of the load. |
| **C** | No early-read rule: only the 4-week kill rule applies. | Simplest; no guess. | We learn the problem was small only after a wave is spent. |

- raiser: product-manager
- blocks: false
- kind: success
- answer: A — reshape before switch-on if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks; 1 in 5 is a proposal (ASM-09). The owner may lower the line at the decision packet.
- answered-by: acting
- round: 2
- applies-to: 1

## Q7 — Readiness has reached its round cap · round 5, 1 of 1

- question: How do we get out of the readiness loop?
- scenario: Candidate 1 passed readiness in round 4 (handover yes) and the red team named candidate 2 as its rival (2 repos instead of 3, same job). Candidate 2 is judged for the first time in round 5. It lints clean but is handover no: three owner decisions are unmade (budget, product decision PDC-11; staff learn of a decline only when they tap accept, product decision PDC-12; stored reason seen by the customer only, product decision PDC-13); the wording staff see when a late accept is refused (message MSG-07) points at words nobody has checked; assumptions ASM-03, ASM-05 and ASM-16 are open; should-fix prose in V5 and V4. Candidate 1 is still handover yes.
- example: "Escalation (round 5, readiness cap): extended once, with one extra round to fold the answers into candidate 2."
- recommendation: B — the findings are owner decisions and one wording rule, not a new design, and the loop is converging. Accept would take an unsettled staff message into the gate.
- rests-on: candidate 1 is handover yes at round 4 [observed: docs/readiness/INIT-TIF-016/report.md]; candidate 2 lints clean but has unmade owner decisions [observed: docs/prd/INIT-TIF-016/2.md]; one more round settles them [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Stop looping. Promote candidate 1 (3 repos, a wave with no room), or take candidate 2 with its failing rows recorded as accepted risks. | No more rounds | Candidate 2 would carry an unsettled staff message and an unchecked size; candidate 1 is a wave with no room |
| **B** | One more round to fold the answers into candidate 2 (budget, staff cost with the late-accept wording, stored reason, assumptions carried to grounding), then judge again and ask which candidate to promote. If it still fails, promote candidate 1 or stop. | Settles the rival's findings properly; they are decisions, not rework; bounded | One more round before the pull request |
| **C** | Reshape the outline. Nothing points to it; the outline's answers hold for both candidates. | Restarts with another budget or shape | Nothing points to the outline |
| **D** | Stop with a reason and split the item. | Ends the loop | Throws away two candidates that differ by decisions only |

- raiser: product-manager
- blocks: false
- kind: prd-escalation
- answer: B
- answered-by: owner
- round: 5
- applies-to: 2
- actor: claude-code
- actor-type: agent

## Q8 — Which candidate do you promote? · round 8, 1 of 1

- question: Which candidate do you promote?
- scenario: Candidate 2 tells staff of a decline with message MSG-07 when they tap accept. Both candidates are handover yes after round 8 and the owner's packet answers hold for both; the choice between them is the product manager's decision.
- example: "Candidate 2 is promoted: 3 repos, 1 wave; staff learn of a decline when they tap accept (message MSG-07); assumption ASM-18 is accepted as a risk."
- recommendation: B — Candidate 2 fits the one-wave appetite and removes the tablet feed; its one cost is a bet with a measure that would show it false.
- rests-on: sizes from the Tech Lead's code reading [observed: MAN-2817]; staff behaviour at tap time [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1: a declined order leaves the restaurant's tablet | Staff see the decline at once | A tablet feed, about 6 to 6.5 M against a 6 M guess |
| **B** | Promote candidate 2: the declined order stays on the tablet; staff are told when they tap accept (MSG-07) | Fits one wave at about 5.5 to 6 M; no tablet feed | Staff may cook a declined order until they tap (assumption ASM-18, accepted risk) |
| **C** | Neither: revise | Fixes a missed gap | Another round with nothing pointing to it |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B — Promote candidate 2: the declined order stays on the tablet; staff are told when they tap accept (MSG-07)
- answered-by: owner
- round: 8
- applies-to: 1, 2

## Q9 — After an outage, are overdue orders declined at once? · round 8, 2 of 2

- question: After an outage, are orders past their 10th minute declined at once, or left for support?
- scenario: For open question OPQ-01, candidate 2's requirement REQ-15 covers the service that declines orders coming back from an outage with orders past their 10th minute still waiting. A product owner must say whether those orders are declined at once or left for support.
- example: "OPQ-01: after an outage, orders past their 10th minute are declined within 1 minute of recovery (REQ-15), and the customer is told with message MSG-03."
- recommendation: A — It is the default already in REQ-15, keeps the single 10-minute rule and needs no console queue; it is a two-way door.
- rests-on: the console has no overdue queue [observed: brief, Later list]; declining at recovery is a setting-level change to reverse [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Declined within 1 minute of recovery (REQ-15) | One rule for everyone; no overdue pile for support | A restaurant about to answer during the outage loses the order |
| **B** | Left waiting for support to act | Support can phone a restaurant first | Brings back the manual dinner-time chase; needs the console queue that is Later |
| **C** | Declined only if over 20 minutes old; the rest get a fresh 10 minutes | Fair window for restaurants after an outage | A second rule and a new timer; the customer waits longer |

- raiser: product-manager
- blocks: false
- kind: prd-escalation
- answer: A — Declined within 1 minute of recovery (REQ-15)
- answered-by: owner
- round: 8
- applies-to: 2
