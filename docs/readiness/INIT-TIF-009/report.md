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

# Readiness report: INIT-TIF-009 (round 1)

## impact

Candidate 1 touches tiffin-orders, tiffin-console and tiffin-customer-app. The restaurant tablet (tiffin-restaurants) is affected but not changed.

## grounding

Catalogue seams only: the customer, support and order-record owners map to the three repos in the budget. No as-built mapping here; that is `/ground-prd` after the gate.

## questions

Six questions this round, all answered (docs/readiness/INIT-TIF-009/questions.md):
- Q1 (scope-change, root): restaurant staff meet an order support already answered. Answered B: Later; the orders service refuses the second answer distinguishably; the PRD says plainly a restaurant may cook a cancelled order. Answered for the owner (acting).
- Q2 (ASM-10): refuted by the Tech Lead from code. The tablet drops a support-cancelled order from its waiting list and shows no cancelled state; the 15-minute limit on support's cancel applies.
- Q3 (ASM-11): refuted by the Tech Lead. tiffin-orders has no retention rule.
- Q4 (data-flow): A, acting. Record "support" only; drop the staff id; ASM-12 closes as not needed.
- Q5 (kill assumption ASM-03): A, acting. Accepted risk, release stage, shown false by more than 10% unanswered after 15 minutes on 3 or more dinner services.

- Q6 (assumptions): A, acting. ASM-02, ASM-04, ASM-05, ASM-07, ASM-08, ASM-13 accepted as risk at their defaults; ASM-01, ASM-06, ASM-09 are decided one by one next round.

OPQ-01 is non-blocking (default A) and is asked at promote.

## eval

### Candidate 1

Handover **no**. Material FAILs: R7b, R16. Critical: V4, H1. Should-fix: V3.

- R16 FAIL: REQ-04 / MSG-02 leave restaurant staff with no message when their answer is refused.
- R7b FAIL and H1 critical: retention "under the existing rule" (PDC-07) is false (Q3); and Q4 removes the staff id, so the data flow and ASM-12 change.
- V4 critical: nfr Privacy and REQ-10 disagree with Q2 and Q3 until revised.
- V3 should-fix: REQ-06 "stays first among equals by wait" has no meaning.

All other rows PASS (see manifest quotes). Only one candidate; no comparison.

Recommendation: **revise** candidate 1, folding Q1 to Q5:
1. candidate 1 is handover no (R16, R7b).
2. Q1 is an answered root decision not yet in the candidate.
3. H1 is critical until data_flows and ASM-11 / ASM-12 are corrected.

Fold notes for the revise: ASM-10 refuted (default applies: support cancels only orders waiting 15 minutes or more; PRD says the tablet drops the order without a reason, and live-or-reload is unknown); ASM-11 refuted and the PRD no longer claims an existing rule; ASM-12 not needed; ASM-03 accepted-risk with `shown_false_by`; Later gains "tablet told when support already answered" (first tablet item) and "per-staff accountability (staff id with a retention delete and Legal)".

No red team this round (handover no; revise first). No decision packet yet: Q1, Q4 and Q5 were answered for the owner and will go to it after the revise.

## manifest

```json
{
 "id": "INIT-TIF-009",
 "round": 1,
 "history": [],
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
   "commit": "9ae3131c496f",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the PRD candidate is not signed; it was committed by Mandate at 9ae3131c496f",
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
     "verdict": "PASS",
     "quote": "CTR-01 tiffin-orders to tiffin-console; CTR-02 tiffin-orders to tiffin-customer-app, with errors"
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
     "verdict": "FAIL",
     "quote": "nfr Privacy: \"Kept: for as long as the order record is kept, under the orders service's existing rule for order records\" (ASM-11); Q3 observed no such rule in tiffin-orders",
     "material": true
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
     "verdict": "FAIL",
     "quote": "REQ-04: \"the second person is told who answered and when (MSG-02)\"; MSG-02 \"Support answers an order already answered\" tells only support; restaurant staff who answer second meet a refusal with no message (Q1 answered B: the PRD must say so plainly)",
     "material": true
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
     "verdict": "FAIL",
     "quote": "REQ-06: \"stays first among equals by wait\" has no defined meaning; nfr Performance \"within 30 seconds (starting figure, ASM-13)\" is bounded",
     "severity": "should-fix"
    },
    "V4": {
     "verdict": "FAIL",
     "quote": "nfr Privacy \"existing rule for order records\" vs Q3 (observed: no rule); nfr Observability and REQ-10 vs ASM-10 refuted (the tablet shows no cancelled state), so REQ-10 needs the 15-minute limit",
     "severity": "critical"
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
     "verdict": "FAIL",
     "quote": "data_flows: \"answer time and who answered ... retention: as long as the order record is kept, under the orders service's existing rule\" holds false (Q3: no rule; PDC-07); the staff id basis (ASM-12) is now moot (Q4 A)",
     "severity": "critical"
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
     "data": "answer time and who answered (restaurant, or a support staff member), kept on each order",
     "to": "server-store",
     "holds": false,
     "prose_id": "PDC-07",
     "quote": "under the orders service's existing rule for order records; no separate copy, log or export"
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
    "text": "candidate 1 is handover no: R16 FAILs (restaurant staff meet a refusal with no message, REQ-04 / MSG-02) and R7b FAILs (retention under an existing rule that Q3 found does not exist)",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "Q1 is an answered root question (scope-change) not yet a decision in candidate 1 (REQ-04, Later list), so the PRD is revised, not promoted",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "H1 is a critical FAIL: data_flows retention (PDC-07) is false, and Q4 (A) drops the staff id from REQ-02, MSG-02 and JRN-04",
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
