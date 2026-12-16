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

# Readiness — INIT-TIF-007, round 1

## impact

tiffin-orders (deadline, status, timer), tiffin-common (shared status type), tiffin-customer-app (waiting, yes or no). tiffin-restaurants and tiffin-console are not changed; the Tech Lead found the tablet and the console ignore the new status (MAN-2476).

## grounding

Catalogue seams only: the catalogue lists no payments service, so the customer's payment sits outside these repos (Q2). The Tech Lead read the code for Q1 and Q4; nothing is mapped as-built here.

## questions

Six questions this round, all answered (docs/readiness/INIT-TIF-007/questions.md). Q1: rejection does not refund (refuted, ASM-15). Q2: later, ship dark, replaces ASM-15. Q3: ASM-01 stays open, the support lead brings the baseline. Q4: three repos are enough, except for support reopen. Q5: support reopen is later. Q6 closes the remaining assumptions by group. OPQ-01 is settled by Q5. Open for the owner: ASM-01 and its baseline pair ASM-19 to ASM-24; Legal's view (ASM-25).

## eval

### Candidate 1

R1-R18: FAIL R5, R8, R12, R17 (all material). V3 should-fix, V4 critical, V5 should-fix. H1 critical. Material FAILs: 4. Critical: 2. Handover: no.

Findings that need the PRD revised (revise folds every answer):
1. R8: ASM-15 is refuted; REQ-15, MSG-04 and REQ-07 take the Q2 answer (no payment action, no money sentence, silence outcome off in production until the payment owner confirms; success counted only once it is on).
2. R5, R17, V3, V4, H1: Q5 moves CAP-05 and REQ-11 to REQ-14 to Later; JRN-04, E2, E3 and the STA-01 and STA-04 movers change; ASM-08 and ASM-28 restated.
3. R12: orders awaiting an answer at release; a customer who cancels while waiting.
4. V5: assumption ids cited in the summary, success-measure, MSG-04 and privacy.
5. New: restaurant rejection, customer cancel and support cancel all end as cancelled today, so the new auto-rejected value needs its place in the shared status type (CTR-02).

### Recommendation

Revise candidate 1 (`/write-prd` revise). No rival is drafted before the candidate is handover yes.

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 1,
 "history": [],
 "escalation": null,
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/1.md",
   "commit": "223a506cc07b4c2a0033ee8280032ff33f75e8a9",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-007.md",
   "commit": "48db94660c5868d13fc08dea3f04a76058ab15bd",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidate 1 is unsigned: it is a draft until the PRD gate",
   "effect": "findings of this round change it before it can be promoted"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch yet",
   "effect": "if the outline changes, this PRD changes with it"
  }
 ],
 "read": [
  "docs/prd/INIT-TIF-007/1.md",
  "docs/outline/INIT-TIF-007.md",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01)\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..CAP-06 each list REQs; REQ-01 to REQ-15 each cite a CAP"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-03: \"the order becomes auto-rejected, and its outcome, reason (no response) and time are recorded on the order (D1)\"; evidence type live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-08: \"how long they may wait at most\"; REQ-03 bound \"5 minutes (setting)\""
    },
    "R5": {
     "verdict": "FAIL",
     "quote": "actors: \"Support staff: can accept, cancel or reopen from the console, and see the auto-rejection\"; Q4 (Tech Lead, MAN-2476): the console list is filtered to placed and orders accept allows only placed, so this pair is not possible; also absent: the customer cancelling while the order is awaiting-answer",
     "material": true
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-01 tiffin-orders -> tiffin-customer-app; CTR-02 tiffin-common -> tiffin-orders"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations all \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input. None beyond what the order already carries (REQ-04)"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flow D1: outcome, reason and time kept on the order; who can see it, retention and basis stated"
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "ASM-15: \"Whether rejecting an order already refunds or releases the customer's payment is not known\" still status open; Q1 answered refuted (Tech Lead, MAN-2473) and Q2 replaces it",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01: owner PM, blocking no, required-by prd-gate, default Later"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: Won't five brief items; Later reminders and console queue; \"Adjacent live PRD lines: none\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"the order is awaiting-answer and carries a response deadline\"; no control, layout or storage named"
    },
    "R12": {
     "verdict": "FAIL",
     "quote": "requirements and negative-paths: absent for orders already awaiting an answer when the change goes live (no deadline, no state); absent for the customer cancelling while awaiting-answer",
     "material": true
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-orders, tiffin-common, tiffin-customer-app map to catalogue services"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has five numbered steps from the customer placing an order to payment handling; CAP-01 cites JRN-01, JRN-02"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"fall against the baseline by at least 50% (proposed, untested; the support lead sets the target at the PRD gate)\" carried from PDC-10"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-04: \"The restaurant didn't respond, so your order will not be made.\" Then order again or choose another restaurant"
    },
    "R17": {
     "verdict": "FAIL",
     "quote": "STA-04 mover: \"the orders service at the deadline; support may reopen\"; STA-01 mover \"restaurant staff (accept or reject), the deadline passing, or support\"; Q5 moves support reopen to Later",
     "material": true
    },
    "R18": {
     "verdict": "PASS",
     "quote": "SCP-01 and SCP-02 in; \"Later: restaurant tablet reminders; console queue and timer for support\"; budget 3 repos, 1 wave (PDC-03)"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-07: \"settings that can be changed without a rebuild\"; MSG-01 to MSG-08 give words, no component or layout",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "Adjacent live PRD lines: none. No live PRD exists in docs/prd",
     "severity": "none"
    },
    "V3": {
     "verdict": "FAIL",
     "quote": "REQ-12 and REQ-11 \"support accepts an auto-rejected order from the console\" while OPQ-01 default: \"reopen to awaiting-answer (REQ-12) is then reached only if the console can already do it\": an either/or the build would guess",
     "severity": "should-fix"
    },
    "V4": {
     "verdict": "FAIL",
     "quote": "constraints: \"Nothing is built in tiffin-restaurants or tiffin-console\" vs JRN-04 step 1 \"Support sees an order marked auto-rejected in the console\" and REQ-11 to REQ-14; the Tech Lead found the console never lists a non-placed order (MAN-2476)",
     "severity": "critical"
    },
    "V5": {
     "verdict": "FAIL",
     "quote": "summary: \"the Tech Lead confirms whether rejection already refunds (ASM-08, kill assumption)\" but ASM-08 is the tablet and console assumption and the refund one is ASM-15; success-measure cites ASM-09 and ASM-10 for the baseline, which are ASM-17 and ASM-19; MSG-04 and privacy cite ASM-11 and ASM-12 for wording and D1, which are ASM-25 and ASM-27",
     "severity": "should-fix"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "absent: no red team ran, there is no rival",
     "severity": "none"
    },
    "H1": {
     "verdict": "FAIL",
     "quote": "manifest exposures E3 \"support sees the order marked auto-rejected\" (audience internal) vs prose JRN-04 and the console listing only placed orders (MAN-2476); E2 \"restaurant staff see the order auto-rejected\" vs tablet drops any non-placed order; STA-04 manifest mover \"support may reopen\"; ASM-15 manifest status open vs Q1 refuted",
     "severity": "critical"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or 'restaurant didn't respond' (E1)",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "REQ-09: auto-rejected says the restaurant didn't respond"
    },
    {
     "what": "restaurant staff see the order auto-rejected for no response (E2)",
     "holds": false,
     "prose_id": "ASM-08",
     "quote": "ASM-08: the tablet can show an auto-rejected status without a code change; Tech Lead (MAN-2476): the tablet removes any order not placed, so staff see nothing"
    },
    {
     "what": "support sees the order marked auto-rejected (E3)",
     "holds": false,
     "prose_id": "JRN-04",
     "quote": "JRN-04 step 1: Support sees an order marked auto-rejected in the console; the console list is filtered to placed (MAN-2476)"
    }
   ],
   "data_checks": [
    {
     "data": "order outcome, reason and time, reopen and late answer (D1)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-08",
     "quote": "Data flow D1: kept on the order in the orders service, retention with the order record, basis contract"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": false,
     "prose_id": "STA-01",
     "quote": "mover: restaurant staff, the deadline passing, or support; support cannot move an order in this phase (Q5)"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted: the restaurant said yes; REQ-02 uses it so"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "STA-03 rejected: the restaurant said no; MSG-03 uses it so"
    },
    {
     "id": "STA-04",
     "holds": false,
     "prose_id": "STA-04",
     "quote": "mover: the orders service at the deadline; support may reopen; Q5 defers reopen"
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
    "text": "candidate 1 FAIL R8 and R17: kill assumption ASM-15 is refuted (Q1) and its replacement is decided (Q2: later, ship dark); REQ-15, MSG-04, REQ-07 and ASM-15 must carry it",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 FAIL R5, R17, V4 and H1: Q5 moves support reopen to Later, so JRN-04, CAP-05, REQ-11 to REQ-14, exposures E2 and E3 and the STA-04 mover change",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "candidate 1 FAIL R12: orders already awaiting an answer at release, and a customer who cancels while waiting, have no stated behaviour",
    "candidate": 1
   },
   {
    "id": "4",
    "text": "candidate 1 FAIL V5: the prose cites the wrong assumption ids (refund ASM-08 should be ASM-15; baseline ASM-09 and ASM-10; wording ASM-11 and ASM-12)",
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
