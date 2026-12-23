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

- status: awaiting-owner
- cycle: 1
- checked-at: 2026-12-23T14:36:25Z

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

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- targets: ASM-11, R8
- asked-to: business-owner
- evidence: none
- from: question-log Q11
- provisional: The partner team lead brings the answer on whether the partner team can notify every restaurant, phone the 40 largest and log it in a week; the Business Owner's view is that a week is probably enough.
- brought-by: partner team lead, by the PRD gate
