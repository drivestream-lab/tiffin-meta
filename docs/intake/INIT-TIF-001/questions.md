---
contract-version: "3"
skill: triage-item
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: ops
act: triage
actor: claude-code
actor-type: agent
model: claude-sonnet-5-5
on-behalf-of: mandate
---

# Questions — INIT-TIF-001

## Q1 — Kind, attributes and id of this intake · round 1, 1 of 1

- question: Which kind, attributes and id does intake issue 3 of tiffin-meta take?
- scenario: The support lead's ask (every new order gets a clear yes or no quickly) arrives with a full context (objective, actors, facts, policies, glossary), a business goal, an appetite of 4 weeks and a changed rule for restaurants; a governed run has no person to ask, so the proposed id is taken.
- example: Triaged as initiative INIT-TIF-001: a new product capability (an answer for every order) with its own objective and measures.
- recommendation: A — The ask brings an objective, several actors and a new policy for unanswered orders, which is an initiative's shape. No attribute applies.
- rests-on: The intake brings the context for an initiative [observed: intake § Context, objective]; the id INIT-TIF-001 is free and inside the format [observed: prayog ids propose and ids check]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | initiative, no attributes, id INIT-TIF-001 | New behaviour for customers, restaurants and support needs a PRD and the full path | Longest path |
| **B** | enhancement, no attributes, id ENH-TIF-001 | Shorter path | The ask changes promises and the restaurant rules (P4 notice); too wide for an enhancement |
| **C** | initiative with attribute performance, id INIT-TIF-001 | Names speed of answer | The goal is reliability of answers, not system performance |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: A — initiative, no attributes, id INIT-TIF-001
- answered-by: acting
- round: 1
- applies-to: 1
- targets: none
