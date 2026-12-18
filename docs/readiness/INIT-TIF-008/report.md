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

# Readiness report: INIT-TIF-008, round 1

## impact
Candidate 1 touches tiffin-common (two new shared statuses), tiffin-orders (the deadline, the answer record, the caller check), tiffin-restaurants (tablet listing and answers), tiffin-customer-app (waiting, accepted and could-not-be-accepted wording) and tiffin-console (the overdue queue and support actions). Q7 adds work to tiffin-restaurants and tiffin-orders: a restaurant answers only its own orders, and support accept and cancel work only from the console.

## grounding
Catalogue seams only. tiffin-orders provides orders-api and order-events; tiffin-restaurants and tiffin-console consume orders-api; tiffin-common provides the order types. Who might care: the Tech Lead for restart persistence (ASM-08 and ASM-09, carried to grounding by Q3), the sizing including access rules (ASM-05, carried by Q9), the Security Engineer for the access layer behind the console (Q8), the Legal Adviser for ASM-10 (Q6, open).

## questions
Nine questions were asked in round 1 and recorded in `docs/readiness/INIT-TIF-008/questions.md`, all answered by whoever was acting for the owner.
- Q1 N1 = 3 minutes, N2 = 10 minutes, restart catch-up within 1 minute (A).
- Q2 customer cancel button later (A); closes OPQ-01.
- Q3 restart persistence (ASM-08, ASM-09) carried to grounding (C).
- Q4 Support tally (ASM-07) open: the Product Manager brings Support's answer at /resolve-decisions (C).
- Q5 late accepts (ASM-04) accepted risk (A).
- Q6 Legal (ASM-10) open (C): needs the terms and privacy notice, a role label, nothing charged.
- Q7 Security (ASM-11) refuted (B): critical access gaps in tiffin-restaurants/app/routes.py and tiffin-orders/app/routes.py.
- Q8 role only, not which support person; the person goes on Later (A).
- Q9 ASM-01, ASM-02, ASM-03, ASM-06 accepted risks; ASM-05 carried to grounding (B).

## eval
### Candidate 1
Failing rows: R4, R5, R6, R7, R8, R12, R16 (material), V4 and H1 (critical). Handover: no. Lint (`prd_lint.py`) passes.

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "a customer who places an order learns soon whether their food is coming"; shapes considered, priced in repos; PDC-01 evidence assumed, as the outline had it; PDC-02 budget 5 repos, 3 waves |
| R2 | PASS | CAP-01 to CAP-04 each carry REQ-01 to REQ-12 (REQ-01 CAP-01 ... REQ-12 CAP-04) |
| R3 | PASS | REQ-01 "A new order has waited N2 with no answer ... The order becomes no-answer (STA-04)"; N2 = 10 minutes and restart catch-up 1 minute per Q1 |
| R4 | FAIL | negative_paths CAP-02 "unauthorized": "n/a: no login exists; access to the record is parked with the Security Engineer (ASM-11)" and CAP-04 "n/a: the console has no login"; Q7 (refuted ASM-11) shows a restaurant can answer another restaurant's order and anyone can reach accept and cancel, so unauthorized is not N/A. The waiting bound itself passes: N2 = 10 minutes (Q1) |
| R5 | FAIL | actors lists Customer, Restaurant staff, Support agent, The deadline; Q7: any restaurant can accept or reject any order, so another restaurant's staff, and anyone who can reach the console or the orders service, are omitted actors |
| R6 | FAIL | CTR-02 errors "Conflict: MSG-05 or MSG-06; not saved: MSG-07" and CTR-03 "Conflict: MSG-06; not saved: MSG-07; empty: MSG-08": no error for a caller who may not answer this order (Q7) |
| R7 | FAIL | nfr Security: "no login exists today and none is added (Q2). ... Whether this needs a security change is parked with the Security Engineer (ASM-11)"; Q7 answered it: a change is needed (restaurant answers only its own orders; support actions only from the console) |
| R7a | PASS | nfr Privacy "Untrusted input: none is rendered, stored or forwarded; the recorded answer is one of a fixed set, with no free text" |
| R7b | PASS | data_flows: answer, who or what answered, when -> server-store; who_can_see "support staff and the product team"; retention and basis named (PDC-06). The support person named in REQ-11 is judged under H1 |
| R8 | FAIL | ASM-11 "access to the new answer record, and any support login, needs no security change" status open; Q7 shows it false (refuted, checked by the Security Engineer in tiffin-restaurants/app/routes.py and tiffin-orders/app/routes.py) so it must be refuted with a changed default |
| R9 | PASS | OPQ-01 owner PM, blocking no, default later; Q2 answered A (later) settles it |
| R10 | PASS | non-goals Won't: payments and refunds ... support login and audit beyond the logged outcome record; Adjacent: none, docs/prd holds no live PRD |
| R11 | PASS | REQ-07 "they see the waiting message (MSG-01)" states results, no control or layout |
| R12 | FAIL | actors and seams cover customer, restaurant staff, support and the deadline; the surface where one restaurant answers another's order, and an unprotected console, is met by the shape and silent (Q7) |
| R13 | PASS | seams: tiffin-customer-app, tiffin-restaurants, tiffin-console, tiffin-orders, tiffin-common; all in config/service-catalog-drivestream-lab.yaml |
| R14 | PASS | JRN-03 "1. A support agent opens the queue ... 5. The customer sees the new state (MSG-02 or MSG-03)." every CAP lists a journey; REQ-04 CAP-02 cites JRN-01, JRN-04 |
| R15 | PASS | success-measure "calls to support ... fall at least 50% against the release baseline within 4 weeks"; kill 10% for 2 consecutive weeks; PDC-09; the customer-cancel guardrail is reworked per Q2 |
| R16 | FAIL | messages MSG-01 to MSG-08: none for a caller refused because the order is another restaurant's or the action is not allowed there (Q7); REQ-11 "records which support person" cannot be met with no login (Q7, Q8 answered role only) |
| R17 | PASS | states STA-01 to STA-06 each with meaning and mover; lifecycle create, change, dependency-lost in, retire out with why; STA-06 has no customer mover until the cancel button ships (Q2) |
| R18 | PASS | scope SCP-01 to SCP-04 all in; Later: telling a customer who has left the page; Discovered OPQ-01 decided later (Q2); Q8 puts the support person on Later |
| V1 | PASS | REQ-10 "Support sees it in a queue ... oldest first": a result, no component or layout |
| V2 | PASS | adjacent: [] and "docs/prd holds no live PRD, so no line is touched" |
| V3 | PASS | REQ-02 "promptly" is settled by Q1: within 1 minute of the service being back; N1 3 minutes, N2 10 minutes |
| V4 | FAIL | nfr Privacy "who or what answered" vs REQ-11 "the action records which support person and when" and nfr Security "The recorded answer is visible to support staff and the product team only" with no access check (Q7, Q8) |
| V5 | PASS | cited ids CAP-01 to CAP-04, REQ-01 to REQ-12, JRN-01 to JRN-04, CTR-01 to CTR-04, STA-01 to STA-06, MSG-01 to MSG-08 are all defined |
| V6 | N/A | no rival candidate exists; candidate 1 is handover no, so no red team ran |
| H1 | FAIL | data_flows "who or what answered" vs REQ-11 "which support person": a named person is stored but the data flow declares no person (REQ-11) |

Counts: 7 material FAILs (R4, R5, R6, R7, R8, R12, R16), 2 Critical (V4, H1).

Comparison: one candidate only; a red team is not run because candidate 1 is handover no.

Recommendation: revise candidate 1 (`/write-prd` revise), folding Q1 to Q9: the durations, the Later items (cancel button, which support person), the access rules (restaurant answers only its own orders; support actions only from the console), the refusal message and contract errors, the corrected data flow, and assumptions closed as answered. Q4 and Q6 wait for /resolve-decisions; Q3 and ASM-05 wait for grounding.

## manifest
```json
{
 "id": "INIT-TIF-008",
 "round": 1,
 "history": [],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-008/1.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-008/questions.md"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"a customer who places an order learns soon whether their food is coming\"; shapes considered, priced in repos; PDC-01 evidence assumed, as the outline had it; PDC-02 budget 5 repos, 3 waves"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-04 each carry REQ-01 to REQ-12 (REQ-01 CAP-01 ... REQ-12 CAP-04)"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-01 \"A new order has waited N2 with no answer ... The order becomes no-answer (STA-04)\"; N2 = 10 minutes and restart catch-up 1 minute per Q1"
    },
    "R4": {
     "verdict": "FAIL",
     "quote": "negative_paths CAP-02 \"unauthorized\": \"n/a: no login exists; access to the record is parked with the Security Engineer (ASM-11)\" and CAP-04 \"n/a: the console has no login\"; Q7 (refuted ASM-11) shows a restaurant can answer another restaurant's order and anyone can reach accept and cancel, so unauthorized is not N/A. The waiting bound itself passes: N2 = 10 minutes (Q1)",
     "material": true
    },
    "R5": {
     "verdict": "FAIL",
     "quote": "actors lists Customer, Restaurant staff, Support agent, The deadline; Q7: any restaurant can accept or reject any order, so another restaurant's staff, and anyone who can reach the console or the orders service, are omitted actors",
     "material": true
    },
    "R6": {
     "verdict": "FAIL",
     "quote": "CTR-02 errors \"Conflict: MSG-05 or MSG-06; not saved: MSG-07\" and CTR-03 \"Conflict: MSG-06; not saved: MSG-07; empty: MSG-08\": no error for a caller who may not answer this order (Q7)",
     "material": true
    },
    "R7": {
     "verdict": "FAIL",
     "quote": "nfr Security: \"no login exists today and none is added (Q2). ... Whether this needs a security change is parked with the Security Engineer (ASM-11)\"; Q7 answered it: a change is needed (restaurant answers only its own orders; support actions only from the console)",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Privacy \"Untrusted input: none is rendered, stored or forwarded; the recorded answer is one of a fixed set, with no free text\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "data_flows: answer, who or what answered, when -> server-store; who_can_see \"support staff and the product team\"; retention and basis named (PDC-06). The support person named in REQ-11 is judged under H1"
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "ASM-11 \"access to the new answer record, and any support login, needs no security change\" status open; Q7 shows it false (refuted, checked by the Security Engineer in tiffin-restaurants/app/routes.py and tiffin-orders/app/routes.py) so it must be refuted with a changed default",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01 owner PM, blocking no, default later; Q2 answered A (later) settles it"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals Won't: payments and refunds ... support login and audit beyond the logged outcome record; Adjacent: none, docs/prd holds no live PRD"
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-07 \"they see the waiting message (MSG-01)\" states results, no control or layout"
    },
    "R12": {
     "verdict": "FAIL",
     "quote": "actors and seams cover customer, restaurant staff, support and the deadline; the surface where one restaurant answers another's order, and an unprotected console, is met by the shape and silent (Q7)",
     "material": true
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-customer-app, tiffin-restaurants, tiffin-console, tiffin-orders, tiffin-common; all in config/service-catalog-drivestream-lab.yaml"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-03 \"1. A support agent opens the queue ... 5. The customer sees the new state (MSG-02 or MSG-03).\" every CAP lists a journey; REQ-04 CAP-02 cites JRN-01, JRN-04"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure \"calls to support ... fall at least 50% against the release baseline within 4 weeks\"; kill 10% for 2 consecutive weeks; PDC-09; the customer-cancel guardrail is reworked per Q2"
    },
    "R16": {
     "verdict": "FAIL",
     "quote": "messages MSG-01 to MSG-08: none for a caller refused because the order is another restaurant's or the action is not allowed there (Q7); REQ-11 \"records which support person\" cannot be met with no login (Q7, Q8 answered role only)",
     "material": true
    },
    "R17": {
     "verdict": "PASS",
     "quote": "states STA-01 to STA-06 each with meaning and mover; lifecycle create, change, dependency-lost in, retire out with why; STA-06 has no customer mover until the cancel button ships (Q2)"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "scope SCP-01 to SCP-04 all in; Later: telling a customer who has left the page; Discovered OPQ-01 decided later (Q2); Q8 puts the support person on Later"
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-10 \"Support sees it in a queue ... oldest first\": a result, no component or layout"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "adjacent: [] and \"docs/prd holds no live PRD, so no line is touched\""
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-02 \"promptly\" is settled by Q1: within 1 minute of the service being back; N1 3 minutes, N2 10 minutes"
    },
    "V4": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "nfr Privacy \"who or what answered\" vs REQ-11 \"the action records which support person and when\" and nfr Security \"The recorded answer is visible to support staff and the product team only\" with no access check (Q7, Q8)"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "cited ids CAP-01 to CAP-04, REQ-01 to REQ-12, JRN-01 to JRN-04, CTR-01 to CTR-04, STA-01 to STA-06, MSG-01 to MSG-08 are all defined"
    },
    "V6": {
     "verdict": "N/A",
     "severity": "none",
     "quote": "no rival candidate exists; candidate 1 is handover no, so no red team ran"
    },
    "H1": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "data_flows \"who or what answered\" vs REQ-11 \"which support person\": a named person is stored but the data flow declares no person (REQ-11)"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "the customer sees could not be accepted at N2, an outcome they did not trigger",
     "holds": true,
     "prose_id": "REQ-08",
     "quote": "REQ-08 \"The customer sees the same neutral wording for all three (MSG-03): no reason and no blame on the restaurant\""
    },
    {
     "what": "restaurant staff see an unanswered order leave the tablet at N2 and a late accept refused",
     "holds": true,
     "prose_id": "REQ-03",
     "quote": "REQ-03 \"The accept is refused and the order stays no-answer ... the restaurant staff are told (MSG-05)\""
    }
   ],
   "data_checks": [
    {
     "data": "each order's answer (accepted, declined, no answer by deadline, cancelled by support, cancelled by customer), who or what answered, and when",
     "to": "server-store",
     "holds": false,
     "prose_id": "REQ-11",
     "quote": "REQ-11 \"the action records which support person and when\": a named support person is stored, which the data flow does not declare (Legal Q6 asks for a role label; Q8 answered role only)"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "STA-01 waiting: \"past N1 it is overdue (an age shown to support, not a status)\" used the same in REQ-10 and JRN-03"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted: \"the restaurant, or support on its behalf, said yes\" used the same in REQ-04 and JRN-01"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "STA-03 declined: \"the restaurant said no\" used the same in REQ-04 and JRN-04"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "STA-04",
     "quote": "STA-04 no-answer: \"nobody answered by N2 and the order was cancelled\" used the same in REQ-01 and JRN-02"
    },
    {
     "id": "STA-05",
     "holds": true,
     "prose_id": "STA-05",
     "quote": "STA-05 cancelled-by-support used the same in REQ-11 and JRN-03"
    },
    {
     "id": "STA-06",
     "holds": true,
     "prose_id": "STA-06",
     "quote": "STA-06 cancelled-by-customer: mover \"the customer, through the orders service (the app has no cancel button today)\" read the same in REQ-04; no customer mover until the button ships (Q2)"
    }
   ],
   "pending_decisions": []
  }
 ],
 "red_team": null,
 "recommend": {
  "action": "revise",
  "n": 1,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 R4 and R5 fail: unauthorized is marked n/a and another restaurant's staff are missing as actors, which Q7 refuted",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 R7, R8 and R6: nfr Security parks ASM-11, which Q7 refuted, and CTR-02 and CTR-03 have no refusal error",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "candidate 1 H1 and V4 fail: REQ-11 stores which support person but the data flow declares a role; Q8 answered role only",
    "candidate": 1
   },
   {
    "id": "4",
    "text": "candidate 1 R16 fails: no message for a refused caller (Q7)",
    "candidate": 1
   }
  ]
 },
 "promote_decision": null,
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "findings"
 },
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-008/1.md",
   "commit": "cd4bf9b6337863f46a9a2146aed00842baede6f9",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidate 1 is committed on the initiative branch and not signed",
   "effect": "revise folds the nine answers of round 1 into candidate 1"
  }
 ]
}
```
