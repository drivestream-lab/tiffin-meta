---
contract-version: "3"
skill: resolve-decisions
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: decide
actor: claude-code
actor-type: agent
model: claude-sonnet-5-5
on-behalf-of: mandate
---

# Decisions — INIT-TIF-005

- status: resolved
- cycle: 2
- checked-at: 2026-12-23T15:00:33Z

## Q1 — Whether the partner team can notify every restaurant in time · round 1, 1 of 1

- question: Business Owner (partner team): can the partner team notify every active restaurant, phone the 40 largest and log it within the time before go-live?
- scenario: Requirement REQ-18 holds the handling until every active restaurant was notified 14 days earlier. If the team cannot, go-live moves later and the 31 March 2027 target is at risk.
- example: The partner team can notify about 300 active restaurants by announcement and email and phone the 40 largest within a week of sign-off.
- recommendation: A — The Business Owner owns this fact; the PRD is written to it, so a yes closes it now.
- rests-on: the partner team has 6 people and phones the 40 largest [observed: intake § Context, Partner team: 6 people; tells restaurants about changes and phones the 40 largest partners.]; the time needed [none: ASM-11]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: it can, in the first week after sign-off | Requirements stand as written | Depends on the Business Owner's reading | confirmed |
| **B** | Refuted: it cannot in that time; go-live moves later | Found before the build | The requirement changes to the default | refuted |
| **C** | Overridden: the PM decides without the partner team's answer; a no only moves go-live | The PRD is not held for an answer nobody on the team can give | The date may move and 31 March 2027 is at risk | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Overridden. Decided by the PM as owner, with no partner team answer (the Business Owner could not confirm it from the business graph, MAN-3366): the PRD proceeds as written (ASM-11 overridden). If the partner team cannot notify every restaurant in time, go-live waits for the last restaurant's 14 days and never shortens the notice (REQ-24); 31 March 2027 is then at risk. The partner team lead's answer, when it comes, may only move the date.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-11, R8
- asked-to: business-owner
- evidence: none
- from: question-log Q11
- provisional: The partner team lead brings the answer on whether the partner team can notify every restaurant, phone the 40 largest and log it in a week; the Business Owner's view is that a week is probably enough.
- brought-by: partner team lead, by the PRD gate

## Q2 — Does the PRD carry the cost of promoting candidate 1 as it stands · round 2, 1 of 2

- question: Choosing option A of the promote question (Q19) accepts that two should-fix findings (V3: requirement REQ-24 said "tells me"; V5: bare question numbers) wait for the fold; the PRD does not name that cost. Do we accept it and let the fold close them?
- scenario: The promoted PRD is reviewed before it is judged. The fold applies answers after the judgement; the two wording findings are not a gap in what we build.
- example: REQ-24 names who tells operations and support the new go-live date (the partner team lead), and every question number is written with its question.
- recommendation: A — The findings are wording only and requirement REQ-24 already names the partner team lead; the fold is the step that closes them. A callout would add text without changing what is built.
- rests-on: candidate 1 was handed over by readiness in round 3 with no material finding [observed: docs/readiness/INIT-TIF-005/report.md]; REQ-24 reads "the partner team lead tells operations and support" [observed: docs/prd/INIT-TIF-005.md REQ-24]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Accept: the fold closes both wording findings | No new round; nothing about the build changes | The wording stays loose until the fold | none: the PRD stands |
| **B** | Name the two findings in the PRD as open until the fold | The cost is visible to readers | Adds text about wording, not the product | a callout added under the success measure |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — Accept; the fold closes both wording findings. Decided by the PM as owner: wording only, requirement REQ-24 already names the partner team lead.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: E1
- from: review unowned-con Q19-A

## Q3 — Does the guardrail catch the harm this shape can cause · round 2, 2 of 2

- question: The guardrail is contribution at Rs 25 or more per order and a restaurant accept rate not below 94%, every month; the kill line is any charged order shown as cancelled, or more than 1% of orders unanswered at 10 minutes after four full weeks live. Does that catch the harm of cancelling orders automatically?
- scenario: The shape cancels an order at its deadline. The harm it can cause is a wrong cancel: a customer told "cancelled" for food that is coming, or a restaurant that fears blame for a missed answer. The accept rate and contribution move slowly and monthly; the kill line catches a charged cancel.
- example: The guardrail stands: contribution at Rs 25 or more per order and accept rate not below 94% every month, with the kill line on a charged order shown cancelled.
- recommendation: A — The worst harm (a charge after a cancel) has its own kill line and an immediate stop for operations, and support contacts about unanswered orders are already in the measure. A reversed-cancel count is a later initiative, not what the release needs.
- rests-on: the guardrail and kill line as written [observed: docs/prd/INIT-TIF-005.md success-measure]; operations can stop the automatic cancel within 1 minute [observed: docs/prd/INIT-TIF-005.md REQ-06]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Accept as written | The kill line names the worst harm (a charged order shown cancelled); the accept rate shows restaurants being cancelled on; operations can stop the cancel within 1 minute (requirement REQ-06) | A wrong cancel that is not charged shows only through the monthly accept rate and support contacts | none: the PRD stands |
| **B** | Add a weekly count of automatic cancels later reversed by support | Catches wrong cancels within a week | A new measure and a new report line, outside the release's need | a guardrail line added to the success measure |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Accept as written. Decided by the PM as owner: the kill line and the emergency stop cover the worst harm; a reversed-cancel count waits for a later initiative.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: success
- from: review guardrail-fit success
