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

# Readiness report: INIT-TIF-010

## impact

Candidate 1 gives every order a yes or no by cancelling an unanswered order after N minutes. Round 1 found that the shape cannot keep that promise on today's orders service: Tech Lead checked tiffin-orders and found orders and `placed_at` live only in process memory (Q4). The candidate goes back to the outline (`reshape`), where the owner confirms a new budget and appetite once.

## grounding

Catalogue seams only, as the candidate names them: the customer app, the restaurants service (tablet) and the orders service; the support console is cut from this phase (Q1). No as-built mapping is done here; that is grounding after the PRD gate.

## questions

Six questions, all recorded in `questions.md` (answered by the Product Lead acting for the owner, so each owner decision is provisional until the decision packet):

- Q1 (scope-change): cut the support console. A root answer; it folds into SCP-03, MSG-07, MSG-08 and closes OPQ-03.
- Q2 (user-visible): MSG-04 says nothing about money (closes OPQ-01).
- Q3 (success): the measure is stated as within 11 minutes (N plus the 1-minute sweep) and MSG-01 says "about {N} minutes"; `success.counted_by` must match the prose.
- Q4 (assumption, checked by the Tech Lead): ASM-13, ASM-18 and ASM-19 are refuted. This is why the next step is `reshape`.
- Q5 (assumption): ASM-01 accepted as a risk, shown false by the first 2 weeks after release.
- Q6 (assumption, grouped): twenty open assumptions grouped by who settles them; groups 3 (Release & Ops, Legal) wait for the Product Manager to bring them.

OPQ-02 (a customer-side success count) is not blocking; it is asked at the promote step of the reshaped candidate.

## eval

Candidate 1, scored blind. Material FAILs: R1, R4, R8, R12, R15, R17 (6). Critical: V3, V4, H1 (3). Lint: `prd_lint.py` passes. Handover: **no**.

| Row | Verdict | Quote |
|---|---|---|
| R1 | FAIL | Budget (PDC-03): 3 repos ... about 6.5 M ... the shape needs a durable store (Q4), an L task |
| R4 | FAIL | REQ-18: "no order is left waiting after 15 minutes" cannot hold while the service is down |
| R8 | FAIL | ASM-13, ASM-18, ASM-19 open; Q4 refutes them |
| R12 | FAIL | orders already `placed` when the release lands are not considered (REQ-03 covers only old cancelled orders) |
| R15 | FAIL | counted from what the orders service recorded, not an action of the customer; "counted in whole minutes" |
| R17 | FAIL | dependency-lost covers a silent restaurant, not the orders service losing its orders on restart |
| V3 | FAIL critical | "the same money path as any other cancel today" has no defined referent; MSG-01 says within {N} minutes while up to N+1 can pass |
| V4 | FAIL critical | REQ-18 vs a restart; MSG-07 and MSG-08 say "console" while the console is cut |
| H1 | FAIL critical | `success.counted_by` is "actor", the prose says it counts what the product did |
| all other rows | PASS or N/A | see the manifest |

Does "within 10 minutes counted in whole minutes" read honestly? No. An order cancelled at 10 minutes 59 seconds counted as within 10 minutes, and MSG-01 told the customer N minutes. Q3 settles it as within 11 minutes with "about {N} minutes".

Recommendation (numbered reasons in the manifest): `reshape`. 1. Q4 refuted the kill assumptions ASM-13, ASM-18 and ASM-19. 2. A durable order store is an L task and breaks the budget, and a budget change goes back to the outline (R1). 3. The reshaped candidate must also fix R4, R8, R12, R15, R17, V3, V4 and H1. The Product Lead suggests costing a small first slice that stores `placed_at` and the answer time durably, and proposing a medium appetite for the owner to confirm once.

## manifest

```json
{
 "id": "INIT-TIF-010",
 "round": 1,
 "history": [],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-010/1.md",
  "docs/outline/INIT-TIF-010.md",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "FAIL",
     "quote": "Budget (PDC-03): 3 repos ... about 6.5 M by the Tech Lead's sizing, a wave being about 6 M (a stated guess).",
     "material": true
    },
    "R2": {
     "verdict": "PASS",
     "quote": "REQ-25 | CAP-01 | Any consumer of orders reads only the status"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-08 | The customer sees it is accepted (MSG-02) within 30 seconds of the change whenever the app is open"
    },
    "R4": {
     "verdict": "FAIL",
     "quote": "REQ-18 | The orders service was down or restarted when an order passed N | ... and no order is left waiting after 15 minutes",
     "material": true
    },
    "R5": {
     "verdict": "PASS",
     "quote": "Customer: places the order, waits ... Restaurant staff ... Support: can still accept or cancel from the console"
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-01 | tiffin-orders | tiffin-customer-app | Read an order"
    },
    "R7": {
     "verdict": "PASS",
     "material": false,
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each specified"
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input: none. The cancel reason takes one of four fixed values set by the service"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flow D1 (PDC-07): cancel_reason and answered_at on the order ... Retention: as long as the order record is kept"
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "ASM-13 | the production store keeps timer state across restarts | none ... open; ASM-18; ASM-19 | kill assumption | open",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01, OPQ-02 and OPQ-03 each have owner, blocking, required-by and default"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "Won't: Auto-accepting an unanswered order: commits a restaurant that never agreed."
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-14 | Exactly one outcome is recorded ... The order is never both"
    },
    "R12": {
     "verdict": "FAIL",
     "quote": "REQ-03 | An order cancelled before this release (no reason) is read | It reads as cancelled with reason unknown (no requirement for orders still placed when the release lands)",
     "material": true
    },
    "R13": {
     "verdict": "PASS",
     "quote": "Seams: Customer -> tiffin-customer-app ... The deadline ... -> tiffin-orders"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-03 | Nobody answers | 1. Customer places the order and sees waiting ... 4. Customer sees the restaurant did not respond"
    },
    "R15": {
     "verdict": "FAIL",
     "quote": "Note on what is counted: this measure is counted from what the orders service recorded, which is what the product did, not an action by the customer; and \"counted in whole minutes\"",
     "material": true
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-06 | Customer, the state cannot be checked | We cannot check your order right now. Your order is not lost; try again in a moment."
    },
    "R17": {
     "verdict": "FAIL",
     "quote": "Lifecycle: dependency-lost is in (a silent restaurant is still cancelled at the deadline); the orders service losing its own orders on a restart is not covered",
     "material": true
    },
    "R18": {
     "verdict": "PASS",
     "quote": "Discovered: the support console ... OPQ-03 asks the PM to cut, defer or bring it in (settled as cut by Q1)"
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "MSG-09 | Wording rule: names the reason ... and the time, and says nothing more is needed"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "Adjacent live PRDs: none. docs/prd holds no live PRD."
    },
    "V3": {
     "verdict": "FAIL",
     "quote": "nfr Money: A paid order cancelled as no_answer takes the same money path as any other cancel today (ASM-21) - the referent is not defined; MSG-01 says within {N} minutes while REQ-22 allows 1 minute more",
     "severity": "critical"
    },
    "V4": {
     "verdict": "FAIL",
     "quote": "REQ-18 (no order left waiting after 15 minutes) vs nfr Reliability (restart) vs Q4; MSG-07 and MSG-08 say Tablet and console while ASM-23 and OPQ-03 default to no console change",
     "severity": "critical"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "every cited REQ, MSG, JRN, CTR, STA, ASM and OPQ id is defined in the candidate"
    },
    "V6": {
     "verdict": "N/A",
     "severity": "none",
     "quote": "no red-team rival is judged; the refuted kill assumption sends the candidate back to the outline"
    },
    "H1": {
     "verdict": "FAIL",
     "quote": "success.counted_by is actor, but the success-measure note (PDC-09, OPQ-02) says counted from what the orders service recorded, which is what the product did, not an action by the customer",
     "severity": "critical"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "the customer sees declined, or the restaurant didn't respond",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "The customer sees it is declined by the restaurant (MSG-03) within 30 seconds, and can tell it from silence (MSG-04)"
    },
    {
     "what": "a restaurant that never answers loses the order after N minutes and sees it leave the tablet",
     "holds": true,
     "prose_id": "REQ-15",
     "quote": "The tablet shows why: the customer cancelled, support cancelled, or no answer came in time, with the time (MSG-09)"
    }
   ],
   "data_checks": [
    {
     "data": "cancel_reason and answered_at on the order",
     "to": "server-store",
     "holds": true,
     "prose_id": "REQ-25",
     "quote": "the orders API shows reason and time to the customer app and the restaurants service (CTR-01, CTR-02); events carry no reason"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "REQ-07",
     "quote": "REQ-07 | The order is waiting | The customer sees that the restaurant has not answered yet"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "REQ-08",
     "quote": "The restaurant or support accepts the order"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "The restaurant declines the order"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "REQ-17",
     "quote": "It is cancelled with reason no_answer and answered_at set"
    },
    {
     "id": "STA-05",
     "holds": true,
     "prose_id": "REQ-10",
     "quote": "The customer or support cancels the order"
    }
   ],
   "pending_decisions": []
  }
 ],
 "red_team": null,
 "recommend": {
  "action": "reshape",
  "n": null,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 rests on kill assumptions ASM-13, ASM-18 and ASM-19, which Q4 refuted: tiffin-orders keeps orders only in process memory, so REQ-18 and REQ-20 cannot be met without a durable order store",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 R1 fails: a durable order store is an L task, so the budget of 3 repos and 2 waves (PDC-03) no longer fits and a budget change goes back to the outline",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "candidate 1 has material FAILs R4, R8, R12, R15, R17 and critical V3, V4, H1, which the reshaped candidate must also fix",
    "candidate": 1
   }
  ]
 },
 "promote_decision": null,
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "reshape"
 },
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-010/1.md",
   "commit": "0fb4ef6bdf1097556af5f155afaedf3c178b7f92",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-010.md",
   "commit": "003448dab0e141adface0e20977c6e8a81b98551",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the candidate is committed on the initiative branch and not signed",
   "effect": "the candidate is sent back to the outline, so it will be replaced"
  },
  {
   "source": "outline",
   "what": "the outline is committed on the initiative branch and not signed",
   "effect": "the outline is reopened by this reshape, so its answers are carried again"
  }
 ]
}
```
