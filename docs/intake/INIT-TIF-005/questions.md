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

# Questions — INIT-TIF-005

## Q1 — Kind, attributes and id for the order-answer intake · round 1, 1 of 1

- question: What kind is this item, which attributes does it carry, and which id does it take?
- scenario: The support lead asks that every new order gets a clear yes or no quickly, including what happens when a restaurant does not answer, what the customer is told, and support stepping in from the console. The intake brings a programme objective, a business goal with figures and an appetite, so the kind decides which path the item walks; nobody is in the chat, so the run takes the recommendation and records it as acting.
- example: Triaged as initiative, no attributes, INIT-TIF-005: every new order gets a final answer within 10 minutes of being placed, and the customer is told while waiting and once answered.
- recommendation: A — The ask spans restaurants, customers and support, with a stated goal, appetite and full context, which is what an initiative is for. No attribute names a real concern of the ask: security, infrastructure and docs are not at issue, and performance would misread a business-time goal.
- rests-on: the intake gives the objective, actors, facts, policies and glossary [observed: intake § Context]; the next free initiative number programme-wide is 005 [observed: prayog ids propose, INIT-TIF-001 to 004 in use]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | initiative, no attributes, id INIT-TIF-005 | Fits a new multi-journey outcome with a goal and context; gets outline, PRD and readiness | The heaviest path for the team |
| **B** | enhancement, no attributes, id ENH-TIF-001 | Lighter path | The ask changes several journeys and promises (customer, restaurant, support); too big for an enhancement |
| **C** | initiative with attribute performance, id INIT-TIF-005 | Flags the 10-minute speed goal | Speed here is about how soon an answer arrives, not system load; the attribute would mislead |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: A. initiative, no attributes, id INIT-TIF-005
- answered-by: acting
- round: 1
- applies-to: 1
- targets: triage
