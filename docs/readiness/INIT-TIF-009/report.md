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
contributors: [mandate-test-2[bot]]
---

# Readiness report: INIT-TIF-009 (round 2)

## impact

Candidate 1 touches tiffin-orders, tiffin-console and tiffin-customer-app. The restaurant tablet (tiffin-restaurants) is affected but not changed; its accept and reject calls turn the orders service's refusal into a bare 500 (Q7).

## grounding

Catalogue seams only: the customer, support and order-record owners map to the three repos in the budget. No as-built mapping here; that is `/ground-prd` after the gate.

## questions

Five questions this round, all answered (docs/readiness/INIT-TIF-009/questions.md). Q8 was added mid-round when Q7 found a gap, so the round has 5 questions, not 4.
- Q7 (ASM-14, Tech Lead, checked from code): A, confirmed with two corrections. tiffin-restaurants turns the orders service's 409 into a bare HTTP 500 with the reason dropped (app/routes.py:24, :30); how the tablet shows a 500 is not in the code. The orders service does not always keep the first answer: cancel is allowed from placed or accepted (tiffin-orders app/routes.py:55), so a restaurant reject after a support accept succeeds.
- Q8 (scope-change, root): A, one answer per order. Once an order is accepted or cancelled, any later accept, reject or cancel is refused and the first stands; the restaurant sees the same unexplained error; a tablet message is first among the Later tablet items. Answered for the owner (acting). Revise adds an orders-service task.
- Q9 (ASM-09): A, accepted risk at the PRD's figures; the PM may re-set them once after 2 weeks of data.
- Q10 (ASM-06): A, accepted risk; shown false if many orders are answered after 15 minutes and customers still phone support in the first 4 weeks; push or SMS then moves up.
- Q11 (ASM-01): A, accepted risk; the first 2 weeks of recorded answer times confirm it or show it false.

OPQ-01 is non-blocking (default A) and is asked at promote.

## eval

### Candidate 1

Handover **no**. Material FAILs: R6. Critical: none. Round 1's R7b, R16, V3, V4 and H1 now PASS.

- R6 FAIL: CTR-01 and REQ-04 say the first answer stands, but tiffin-orders allows cancel from accepted (Q7), so a restaurant reject after a support accept succeeds and the customer sees yes, then no. Q8 (A) decides the rule; the contract must say a cancel or reject after any answer is refused.
- The revised data flow ("answer time and whether the restaurant or support answered") is judged in data_checks: it holds (PDC-14, PDC-07; no staff id, no retention rule claimed).
- All other rows PASS (see manifest quotes). Only one candidate; no comparison.

Recommendation: **revise** candidate 1, folding Q7 to Q11:
1. candidate 1 is handover no (R6): CTR-01 and REQ-04 contradict tiffin-orders (Q7).
2. Q8 is an answered root decision not yet in the candidate.

Fold notes for the revise: ASM-14 closes confirmed (the tablet gets a bare 500; the PRD says "the service returns a generic 500 with no reason", and the tablet display is unknown); REQ-04, CTR-01 and the Later tablet item say one answer per order, including a cancel or reject after an accept, and add the orders-service task (one rule, small, inside tiffin-orders; the Tech Lead sizes it); the actors paragraph says a restaurant cannot withdraw a support-accepted order through the tablet and must phone support; ASM-09, ASM-06 and ASM-01 close accepted-risk with `shown_false_by` as answered; the owner should know at the merge that restaurants have no tablet way to withdraw an accepted order until the Later item ships.

No red team this round (handover no; revise first). No decision packet yet: Q1, Q4, Q5, Q8, and the accepted risks of Q6 and Q9 to Q11 were answered for the owner and will go to it after the revise.

## manifest

```json
{
 "id": "INIT-TIF-009",
 "round": 2,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R7b",
    "R16",
    "V3",
    "V4",
    "H1"
   ]
  }
 ],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-009/1.md",
  "docs/outline/INIT-TIF-009.md",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-009/1.md",
   "commit": "e92936acb43a",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the PRD candidate is not signed; it was committed by Mandate at e92936acb43a",
   "effect": "answers on it were given by the Product Lead acting for the owner and go to the decision packet"
  }
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who places an order learns soon, without calling us, whether the restaurant will make it\"; evidence \"assumed\"; budget \"3 repos, 1 wave\" (PDC-03)"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..CAP-04 each map to REQ-01..REQ-18 (\"REQ-05 | CAP-02\")"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-05: \"Every waiting order is listed, longest wait first, each with order number, restaurant, the order's items and elapsed wait\""
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-06 and REQ-14: \"waited 10 minutes without an answer\"; bound \"10 minutes\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Restaurant staff: answer on the tablet today ... affected when support decides for them\"; REQ-12 covers non-support"
    },
    "R6": {
     "verdict": "FAIL",
     "material": true,
     "quote": "CTR-01: \"A second answer is refused and the first stands\" and REQ-04 \"The first answer and its time stand\"; Q7 (tiffin-orders app/routes.py:55) shows cancel is allowed from accepted, so a restaurant reject after a support accept succeeds; Q8 A decides one answer per order and the contract does not yet say a cancel or reject after any answer is refused"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: security, reliability, performance, observability, privacy, migration, rollback, operations all specified",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "untrusted_input: \"the cancel reason support chooses\" handling \"validated\" (PDC-11)"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "nfr Privacy: \"The orders service has no retention rule for order records today ... this PRD adds none and builds no delete, and does not claim one exists\" (Q3, Q4 A)"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-01..ASM-13 each with evidence, dependent REQs, default if false, confirm-by and status; outline assumptions carried word for word"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01 | Owner PM | Blocking no | Required by prd-gate | Default A"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: \"Adjacent live-PRD lines: none; docs/prd holds no live PRD\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-05..REQ-10 state results, not controls or storage"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors: \"Restaurant staff: ... affected when support decides for them (PDC-06, ASM-10)\"; the second-answer case for restaurant staff is answered by Q1 (B, Later)"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: Customer to tiffin-customer-app, Support staff to tiffin-console, order record to tiffin-orders"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has 5 numbered steps from \"Customer places an order\" to \"Customer sees no with the reason (MSG-11)\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"Counted by: restaurant staff or support answering orders ... Threshold: at least 95%. Window: weekly, over the 4 weeks after release\"; guardrail 15%"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "REQ-04: \"restaurant staff who answer second may see an unexplained error and may cook an order support already cancelled (PDC-13)\"; Q7 A confirms a generic 500 with no reason"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 \"placed-waiting\", STA-02 \"accepted\", STA-03 \"cancelled\"; lifecycle create/change in, retire out, dependency-lost in"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "scope SCP-01..SCP-04; later \"automatic decline on a deadline; push or SMS; tablet reminders\"; budget 3 repos"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-05..REQ-18 state requirements; no component or layout named",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "adjacent: [] and \"docs/prd holds no live PRD\"",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-06: \"the longer an order has waited, the higher it sits, and orders with the same wait are ordered by earliest placed time\"",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "nfr Privacy and REQ-10 now agree with Q2 and Q3: \"Support cannot cancel an order that has waited less than 15 minutes (MSG-12)\"",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id (CAP, REQ, JRN, CTR, OPQ, ASM, PDC, MSG, STA) exists in the candidate; no walk-time paper cited",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "n/a: no red team run this round (handover no, revise)",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "PDC-14 \"Record support only\"; data_flows \"no staff member recorded\"; no retention rule is claimed (PDC-07)",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "elapsed wait and, on a support cancel, a reason from a fixed list shown to the customer",
     "holds": true,
     "prose_id": "REQ-18",
     "quote": "The customer sees no and the reason from the fixed list when one was recorded"
    },
    {
     "what": "an order accepted or cancelled by support on the restaurant's behalf",
     "holds": true,
     "prose_id": "PDC-06",
     "quote": "support deciding for the restaurant (tablet fact to be checked)"
    }
   ],
   "data_checks": [
    {
     "data": "answer time and whether the restaurant or support answered, kept on each order (no staff member recorded)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-07",
     "quote": "no staff member's name or id is recorded (PDC-14) ... Kept: for as long as the order record is kept ... this PRD adds none and builds no delete, and does not claim one exists"
    }
   ],
   "input_checks": [
    {
     "input": "the cancel reason support chooses",
     "holds": true,
     "prose_id": "REQ-11",
     "quote": "Nothing is saved and support is told to choose a reason (MSG-05)"
    }
   ],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "waiting means an order in placed with no answer time"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "The restaurant, or support for it, said yes"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "The restaurant rejected the order or support cancelled it, with a reason"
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
    "text": "candidate 1 is handover no: R6 FAILs, CTR-01 and REQ-04 say the first answer stands but tiffin-orders allows cancel from accepted (Q7)",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "Q8 is an answered root question (scope-change, A: one answer per order) not yet a decision in candidate 1 (REQ-04, CTR-01, PDC-13, Later list)",
    "candidate": 1
   }
  ]
 },
 "promote_decision": null,
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "findings"
 }
}
```
