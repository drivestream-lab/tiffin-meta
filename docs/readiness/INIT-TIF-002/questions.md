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

# Questions — INIT-TIF-002

## Q1 — Restaurant staff act on a tablet reminder (kill assumption ASM-07) · round 1, 1 of 3

- question: How should the PRD close the kill assumption ASM-07, "restaurant staff act on a reminder on the tablet"?
- scenario: The PRD reminds a restaurant once, 3 minutes after an order is placed with no answer (requirement REQ-02, message MSG-07). If staff ignore tablet reminders, orders stay unanswered and customers watch a waiting screen until the 13-minute "contact support" message (requirement REQ-08). Nothing in the papers can check this: no data on how staff react to the tablet exists, so it is a behaviour bet only real use settles (assumed, from the outline). The PRD's kill number already tests it: more than 5% of dinner-peak orders still unanswered at 13 minutes after 4 weeks pulls automatic yes or no into phase 2 (outline Q7).
- example: "ASM-07 (restaurant staff act on a tablet reminder) is accepted as a risk. It is shown false if, 4 weeks after release, more than 5% of dinner-peak orders are still unanswered 13 minutes after placement; then automatic yes or no is pulled into phase 2."
- recommendation: A — It is a behaviour bet; only the live number can settle it, and the kill threshold with its fallback is already in the PRD. Checking first would delay a cheap phase 1 for evidence nobody holds.
- rests-on: restaurant staff act on a reminder on the tablet [assumed]; kill threshold and fallback carried from the outline [observed: outline Q7]; no data on staff behaviour exists [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Accepted risk:** build phase 1 as written; ASM-07 stays open until release, shown false by the kill number (over 5% of dinner-peak orders unanswered at 13 minutes, at 4 weeks) | No delay; the kill number is the test and already carries the fallback; requirement REQ-01 to requirement REQ-12 unchanged | If staff ignore reminders, 4 weeks of dinner-peak customers wait with no answer and support load does not fall; named in the PRD callouts | accepted-risk |
| **B** | **Refuted:** staff are known not to act on tablet reminders, so the reminder shape cannot work | Avoids building a reminder nobody reads | Reshapes the item: back to the outline, automatic yes or no (5 repos, shared order status) is over the 3-repo budget; needs someone who checked, with the source | refuted |
| **C** | **Open, you will bring the answer:** you bring evidence from restaurant staff or support before the gate; it waits in the decision packet and promote waits | The decision rests on real evidence from the restaurant side | Delays the gate; no one is named who can check staff behaviour today | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Accepted risk: build phase 1 as written; ASM-07 stays open until release, shown false by the kill number (over 5% of dinner-peak orders unanswered at 13 minutes, at 4 weeks). Conditions: exposure named in callouts; kill number kept word for word; ASM-07 not closed until the 4-week reading.
- answered-by: acting
- round: 1
- applies-to: 1
- actor: claude-code
- actor-type: agent
- assumption: ASM-07
- evidence: assumed
- shown_false_by: more than 5% of dinner-peak orders still unanswered 13 minutes after placement, at 4 weeks

## Q2 — Legal Adviser's conditional view on the order-timing record (assumption ASM-12) · round 1, 2 of 3

- question: How should the PRD close assumption ASM-12: "the order-timing record, its retention and the waiting and reminder wording are acceptable to the Legal Adviser"?
- scenario: Phase 1 stores, per order, the placed, reminder-sent and answered times and who answered (restaurant or support), tied to the order id, so it links to the customer (product decision PDC-08, requirement REQ-01). The Legal Adviser's view (MAN-2306) is option A with conditions, given as their own view and **not cleared advice**, because no customer terms, restaurant agreement or privacy notice are on file. Conditions: a stated retention end (open question OPQ-03); check the privacy notice covers operational timing and tell restaurants response times are recorded, before launch; the waiting message (MSG-01) and reminder (MSG-07) promise no answer time. This is an outside party's answer, so only the Legal Adviser can confirm it; it cannot be closed as accepted risk. Cleared advice does not exist today.
- example: "ASM-12 stays open: the Legal Adviser's view (MAN-2306) is conditional and not cleared advice. The product manager brings cleared advice at the decision packet; until then the retention end, the privacy-notice check and the no-promised-time wording are launch conditions."
- recommendation: A — C would close a legal assumption on a view that says it is not cleared; the cost of waiting is small because the owner resolves the packet before the gate anyway. B has no refusal to rest on.
- rests-on: the Legal Adviser's view is conditional and not cleared advice [observed: PRD nfr Privacy, MAN-2306]; no customer terms, restaurant agreement or privacy notice are on file [assumed]; order timing links to the customer through the order id [observed: PRD data_flows]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Open, you will bring the answer:** you bring cleared advice (or the missing terms and notice) before the gate; ASM-12 waits in the decision packet and promote waits | No unchecked promise in the PRD; the owner decides with real advice at resolve-decisions | Delays the gate until the advice arrives | open |
| **B** | **Refuted:** the Legal Adviser says the record, its retention or the wording is not acceptable | Stops a flow the lawyer rejects | Reshapes product decision PDC-08, requirement REQ-04 and the success count that reads the record; needs the Legal Adviser's written answer as source | refuted |
| **C** | **Confirmed on the Legal Adviser's behalf:** their conditional view in MAN-2306 stands as their answer, its conditions carried as launch conditions in the PRD | No delay; conditions already named | Their view is conditional and not cleared advice; a legal assumption would be closed on an unreviewed view, and a launch could outrun the privacy-notice check | confirmed |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Open, you will bring the answer: cleared advice (or the missing terms and notice) brought before the gate; ASM-12 waits in the decision packet. Retention end, privacy-notice check and no-promised-time wording are launch conditions meanwhile.
- answered-by: acting
- round: 1
- applies-to: 1
- assumption: ASM-12
- evidence: none
- asked-to: legal-adviser

## Q3 — Support lead's counts behind the problem and the success figures (assumption ASM-01, assumption ASM-02, assumption ASM-10) · round 1, 3 of 3

- question: How should the PRD close the three assumptions that rest on the support lead's counts: assumption ASM-01 "orders go unanswered at dinner time (frequency and cost)", assumption ASM-02 "no counts of unanswered orders exist", assumption ASM-10 "baseline counts will come from the support lead"?
- scenario: The problem evidence is only the support lead's account; no counts exist in the papers (outline Q1 parked them with the support lead by the prd gate). The 90% success figure, the 5% kill figure and the support-calls guardrail stay provisional until the counts arrive: unanswered orders per dinner service, minutes to answer, support calls per night. This is a checkable fact, and only the support lead can check it, so it is not closed as accepted risk. If the counts do not arrive by the prd gate, the PRD already says the figures stay provisional, the problem stays assumed, and the guardrail baseline is measured over the first 2 weeks of release.
- example: "ASM-01, ASM-02 and ASM-10 stay open: the support lead brings the counts (unanswered orders per dinner service, minutes to answer, support calls per night) to the decision packet. Until then the success, kill and guardrail figures are provisional."
- recommendation: A — It is a checkable fact that only the support lead holds, and the outline already parked it with them; the PRD's fallback keeps the item moving if the counts are late. B and C need a source nobody can name today.
- rests-on: no counts exist in the papers [observed: outline Q1, PRD problem evidence]; the support lead can produce the counts cheaply [assumed]; the figures are provisional until then [observed: PRD success-measure]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Open, you will bring the answer:** you bring the support lead's counts before the gate; ASM-01, ASM-02 and ASM-10 wait together in the decision packet and promote waits | The figures and the problem rest on real counts; cheap for the support lead (outline Q1) | Delays the gate until they arrive; if they never do the fallback in the PRD applies | open |
| **B** | **Confirmed:** the support lead has checked and given the counts (name and source) that confirm unanswered orders at dinner time | Problem becomes observed; figures can be re-based | None exist in the papers today, so nobody can name the source now | confirmed |
| **C** | **Refuted:** the counts show unanswered orders are rare at dinner time (name and source) | Stops the item or shrinks it before build | Reshapes or ends the item; no source exists today | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Open, you will bring the answer: the support lead's counts (unanswered orders per dinner service, minutes to answer, support calls per night) are brought before the gate; ASM-01, ASM-02 and ASM-10 wait together in the decision packet. Figures stay provisional; the sign-off says plainly the problem is assumed, not observed.
- answered-by: acting
- round: 1
- applies-to: 1
- assumption: ASM-01, ASM-02, ASM-10
- evidence: assumed
- asked-to: support-lead

## Q4 — Code facts the shape rests on (assumption ASM-05, assumption ASM-06, assumption ASM-08, assumption ASM-09, assumption ASM-11) · round 1, 4 of 5

- question: How should the PRD close the five assumptions that only the service code settles: assumption ASM-05 "repos touched per shape, from catalogue descriptions", assumption ASM-06 "effort per repo", assumption ASM-08 "unanswered-late is not an order status today", assumption ASM-09 "a tablet's online state is not known to the system", assumption ASM-11 "tiffin-orders can record placement, reminder and answer times"?
- scenario: The shape (3 repos, 2 waves) and requirements REQ-01, REQ-07 and REQ-09 rest on how the system behaves today. The product lane cannot read service code, so none of the five can be confirmed or refuted here; each is a checkable fact with evidence `none`. They are already named in the PRD as confirm-by the Tech Lead at grounding, where the PRD is mapped onto the real repos after the prd gate. If one is false, the budget changes: ASM-05 and ASM-06 raise the repos or waves; ASM-08 (the marker is already a status) changes the shared order status and the budget; ASM-09 lets offline tablets be handled; ASM-11 needs a data change in tiffin-orders or a change to how the count is measured.
- example: "ASM-05, ASM-06, ASM-08, ASM-09 and ASM-11 are carried to grounding: the Tech Lead checks them against the repos. If false, the budget, the shared order status or the timing data change, and the item comes back to the product manager."
- recommendation: A — Only the Tech Lead at grounding can read the code, and the PRD already names each fact with what changes if it is false. Asking for B or C now would need a source nobody has.
- rests-on: the product lane cannot read service code [observed: run-readiness skill]; each of the five has evidence none and a Tech Lead confirm-by at grounding [observed: PRD assumptions table]; repo counts per shape come from catalogue descriptions [observed: outline budget]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Carried to grounding:** the Tech Lead checks all five against the repos at grounding; each states what changes if false (budget raised or rephased, shared status touched, offline tablets handled, data change in tiffin-orders) | The check is made by the role that can read the code; nothing is guessed here; no delay to the prd gate | If a fact is false the budget or shape changes after the prd gate is signed, so some product work may be redone | carried |
| **B** | **Confirmed:** someone has checked the code and the five hold (name and source) | Budget and shape are settled before the gate | Nobody in the product lane can read the code; no source exists today | confirmed |
| **C** | **Refuted:** someone has checked the code and at least one is false (name which, and the source) | Reshapes now, before the gate, at the cost of work not yet done | Same: no source exists today; the budget decision goes back to the outline | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Carried to grounding: the Tech Lead checks all five against the repos at grounding; each states what changes if false.
- answered-by: acting
- round: 1
- applies-to: 1
- assumption: ASM-05, ASM-06, ASM-08, ASM-09, ASM-11
- evidence: none
- asked-to: tech-lead
- carry_stage: grounding
- carried_to: tech-lead
- if_false: budget raised or rephased, shared order status touched, offline tablets handled, or a data change in tiffin-orders

## Q5 — No dated trigger and the harm levels (assumption ASM-03, assumption ASM-04) · round 1, 5 of 5

- question: How should the PRD close the two low-stakes product assumptions: assumption ASM-03 "no dated trigger exists" and assumption ASM-04 "harm level for customers and support" (high for customers, medium for support)?
- scenario: The why-now section records no dated trigger (outline Q2) and rates harm high for customers and medium for support, both on the support lead's account only. Neither changes what is built; they only change priority and whether a date is added to why-now. Both are cheap to reverse: a named date would be added to why-now, and a different harm level would change the item's priority. Both are the PM's own judgments, assumed, with no data behind them; the support lead's counts (Q3) may later inform ASM-04.
- example: "ASM-03 (no dated trigger) and ASM-04 (harm: high for customers, medium for support) are accepted as risks. ASM-03 is shown false if a dated trigger appears; ASM-04 if the support lead's counts or release data show another harm level."
- recommendation: A — Both are cheap to reverse and change only priority and wording, not what is built; the support lead's counts already offer a later check on ASM-04. Checking first would delay the gate for little change.
- rests-on: no dated trigger was recorded [observed: outline Q2]; harm levels come from the support lead's account only [assumed]; neither assumption changes any requirement [observed: PRD assumptions table, dependent REQs "—"]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | **Accepted risk, both together:** keep both as written; ASM-03 is shown false if a dated trigger appears (a date is then added to why-now); ASM-04 is shown false if the support lead's counts or release data show a different harm level (priority then changes) | No delay; both are cheap to reverse and nothing built depends on them | If harm is lower than rated, the item may be prioritised too high; named in the PRD callouts | accepted-risk |
| **B** | **Confirmed, both:** someone has checked that no dated trigger exists and the harm levels hold (name and source) | Priority rests on checked facts | No source exists today; delays the gate for little change | confirmed |
| **C** | **Refuted, one or both:** a dated trigger exists, or the harm is different (name which and the source) | Priority and why-now become correct before the gate | No source exists today; the why-now text changes | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accepted risk, both together: ASM-03 shown false if a dated trigger appears; ASM-04 shown false if the support lead's counts or release data show a different harm level. Both named as accepted risks in the PRD callouts.
- answered-by: acting
- round: 1
- applies-to: 1
- assumption: ASM-03, ASM-04
- evidence: assumed
- shown_false_by: a dated trigger appears (ASM-03); the support lead's counts or release data show a different harm level (ASM-04)
