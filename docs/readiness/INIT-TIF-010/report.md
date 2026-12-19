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

# Readiness report: INIT-TIF-010

## impact

Round 6 judged candidate 2 as revised for Q15. The time-left contradiction is fixed: REQ-24, REQ-25, MSG-01, JRN-05, JRN-09 and the CAP-02 and CAP-04 bound agree (N, or N minus W for an order that had waited W minutes at switch-on). The D3 retention reads "24 hours or until the end of the service day, whichever comes first" everywhere. One should-fix remains: V5, the notes of ASM-13, ASM-18 and ASM-19 and two prose cells still cite "readiness (Q4, Tech Lead)". Round 6 was the one extension, so Q16 (escalation) was asked; the owner answered accept. ASM-25 stays a kill assumption open for the Product Lead (PDC-18).

## grounding

Catalogue seams only: the customer app, the restaurants service (tablet) and the orders service; the support console is not changed (PDC-11). No as-built mapping is done here. ASM-35 is carried to grounding with the Tech Lead.

## questions

One question in round 6, answered by the owner in person:

- Q16 (prd-escalation): accept. Candidate 2 is promoted with V5 (should-fix) recorded as an accepted risk; promote rewords the three notes and two cells to cite the code path or PDC-05.

## eval

Candidate 2, scored blind. Material FAILs: 0. Critical: 0. Should-fix: 1 (V5). Lint: `prd_lint.py` passes. Handover: **yes** (V5 is should-fix, not material; the owner accepted it as a known risk at Q16). V3, V4, R7b, R12, R15 and H1 PASS.

| Row | Verdict | Quote |
|---|---|---|
| V3 | PASS | REQ-24 "about N minus W minutes for an order that had already waited W minutes" |
| V4 | PASS | REQ-25 "whenever it was placed (before or after the switch-on)" agrees with PDC-24 |
| V5 | FAIL (should-fix, accepted at Q16) | ASM-13 "refuted at readiness"; status_note "(Q4, Tech Lead...)" |
| H1, R7b | PASS | PDC-23 / D3 retention "whichever comes first" |
| all other rows | PASS or N/A | see the manifest |

Candidate 1 is unchanged and keeps its handover no. Recommendation: `promote` candidate 2; reasons are numbered in the manifest. Before the promote question, the open OPQ and assumptions are put to the PM (Promote question, step 0).

## manifest

```json
{
 "id": "INIT-TIF-010",
 "round": 6,
 "history": [
  {
   "round": 1,
   "action": "reshape",
   "failed": [
    "R1",
    "R4",
    "R8",
    "R12",
    "R15",
    "R17",
    "V3",
    "V4",
    "H1"
   ]
  },
  {
   "round": 2,
   "action": "revise",
   "failed": [
    "R15",
    "R16",
    "V3",
    "H1"
   ]
  },
  {
   "round": 3,
   "action": "revise",
   "failed": [
    "R7b",
    "R12",
    "R15"
   ]
  },
  {
   "round": 4,
   "action": "revise",
   "failed": [
    "V3",
    "V4",
    "H1"
   ]
  },
  {
   "round": 5,
   "action": "revise",
   "failed": [
    "V3",
    "V4",
    "V5"
   ],
   "choice": "extend",
   "extra_rounds": 1
  }
 ],
 "escalation": {
  "q": "Q16",
  "choice": "accept",
  "why": "Owner accepted: promote candidate 2 with V5 recorded as an accepted risk; only a should-fix is left and the count fell every round. V5 is should-fix, not material, so handover is yes; the owner's answer records it as a known risk.",
  "accepted": [
   {
    "row": "V5",
    "risk": "The notes of ASM-13, ASM-18 and ASM-19 and the prose cells of ASM-13 and ASM-18 cite 'readiness (Q4, Tech Lead)', a paper deleted at the PRD gate; no requirement, message or number is affected; promote rewords them as 'Refuted by the Tech Lead from tiffin-orders/app/store.py (PDC-05)'."
   }
  ]
 },
 "read": [
  "docs/prd/INIT-TIF-010/1.md",
  "docs/prd/INIT-TIF-010/2.md",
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
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each specified",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input: none. The cancel reason takes one of four fixed values set by the service",
     "material": false
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flow D1 (PDC-07): cancel_reason and answered_at on the order ... Retention: as long as the order record is kept",
     "material": false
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
     "verdict": "FAIL",
     "quote": "Discovered: the support console ... OPQ-03 asks the PM to cut, defer or bring it in (settled as cut by Q1)",
     "material": true
    },
    "V1": {
     "verdict": "PASS",
     "quote": "MSG-09 | Wording rule: names the reason ... and the time, and says nothing more is needed",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "Adjacent live PRDs: none. docs/prd holds no live PRD.",
     "severity": "none"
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
     "quote": "every cited REQ, MSG, JRN, CTR, STA, ASM and OPQ id is defined in the candidate",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "no red-team rival is judged; the refuted kill assumption sent the candidate back to the outline",
     "severity": "none"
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
  },
  {
   "n": 2,
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "Budget (PDC-03): medium appetite, 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 2 waves; about 9.5 M by the Tech Lead's sizing"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "| REQ-26 | CAP-04 | The orders service was down or restarted while orders passed N"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "The customer sees it is accepted (MSG-02) within 30 seconds whenever the app is open"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "| CAP-04 | unavailable | REQ-26 | The service was down or restarted | Overdue orders cancelled within 1 minute of return; outage time excluded from the 15-minute line and reported"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "No other actor can see or change the answer."
    },
    "R6": {
     "verdict": "PASS",
     "quote": "| CTR-01 | tiffin-orders | tiffin-customer-app | Read an order"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "- Rollback: if the deadline is switched off, orders stay waiting as in wave 1",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input: none new. The cancel reason takes one of four fixed values set by the service",
     "material": false
    },
    "R7b": {
     "verdict": "PASS",
     "material": true,
     "quote": "Data flow D3 (PDC-23): ... kept for 24 hours or until the end of the service day, whichever comes first; cleared on logout and when the tablet is deregistered or reset ... Basis: contract"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "| ASM-25 | a persistent disk or database exists for orders | none | REQ-01, REQ-02 |"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "| OPQ-01 | What share of dinner-service orders unanswered by a restaurant"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "- Auto-accepting an unanswered order: commits a restaurant that never agreed."
    },
    "R11": {
     "verdict": "PASS",
     "quote": "Exactly one outcome is recorded: if the accept is recorded first the order is accepted and the deadline does nothing"
    },
    "R12": {
     "verdict": "PASS",
     "material": true,
     "quote": "REQ-39 | ... every order still placed that has waited N minutes (10) or more from placed_at is cancelled once with reason no_answer"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "- Orders, their times and reason, and in wave 2 the deadline \u2192 tiffin-orders: owns the order, its answer, the reason, the store and the deadline."
    },
    "R14": {
     "verdict": "PASS",
     "quote": "| JRN-05 | Nobody answers (wave 2) | 1. Customer places the order and sees waiting with about N minutes (STA-01, MSG-01)."
    },
    "R15": {
     "verdict": "PASS",
     "material": true,
     "quote": "PDC-22: Wave 2 success counts only customer cancels within 10 minutes of placed_at while the order is still waiting"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "| MSG-16 | Staff on the tablet or the customer in the app, an answer or a cancel could not be saved | \"We could not save that. Nothing has changed; please try again in a moment.\""
    },
    "R17": {
     "verdict": "PASS",
     "quote": "| STA-04 | no-answer | status cancelled with reason no_answer; the restaurant did not answer within N minutes (wave 2) | The deadline | PDC-08 |"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "- Changes to the support console (a fourth repo), including recording a support cancel with reason support"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "| REQ-31 | CAP-04 | N is changed | There is one agreed value of N (about 10 minutes) for every restaurant",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "**Adjacent live PRDs:** none. `docs/prd` holds no live PRD.",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-24: \"about N minutes for an order placed after the switch-on, about N minus W minutes for an order that had already waited W minutes (W under N)\"; MSG-01 {time left} is N or N minus W"
    },
    "V4": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-25: \"An order, whenever it was placed (before or after the switch-on), has waited N minutes (10) from placed_at\" agrees with PDC-24, REQ-39 and JRN-05 step 1"
    },
    "V5": {
     "verdict": "FAIL",
     "severity": "should-fix",
     "quote": "ASM-13 \"Closed: refuted at readiness\"; manifest status_note \"Refuted at readiness (Q4, Tech Lead, tiffin-orders/app/store.py...)\" (ASM-13, ASM-18, ASM-19) - readiness papers are deleted at the PRD gate"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "Adjacent PRDs: none. Supersedes: none.",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "data_flows entry 2 decision PDC-23: \"Data flow D3 (PDC-23)\" retention \"24 hours or until the end of the service day, whichever comes first\" agrees with REQ-11 and nfr Privacy"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "the customer sees declined, or the restaurant didn't respond",
     "holds": true,
     "prose_id": "REQ-14",
     "quote": "The customer sees it is declined by the restaurant (MSG-03) within 30 seconds, and can tell it from silence (MSG-04)"
    },
    {
     "what": "a restaurant that never answers loses the order after N minutes (wave 2) and sees it leave the tablet",
     "holds": true,
     "prose_id": "REQ-21",
     "quote": "The tablet shows why: the customer cancelled or no answer came in time, with the time (MSG-09)"
    }
   ],
   "data_checks": [
    {
     "data": "every order with placed_at, answered_at and cancel_reason, kept durably",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-07",
     "quote": "visible to the orders service and, through the orders API, to the customer app and the restaurants service"
    },
    {
     "data": "the last list of waiting orders the tablet read from the orders service, kept so it can still show a list when a read fails (REQ-11)",
     "to": "client-storage",
     "holds": true,
     "prose_id": "PDC-23",
     "quote": "PDC-23: kept for 24 hours or until the end of the service day, whichever comes first"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "REQ-12",
     "quote": "The customer sees that the restaurant has not answered yet (MSG-11)"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "REQ-13",
     "quote": "The restaurant accepts the order"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "REQ-14",
     "quote": "The restaurant declines the order"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "REQ-25",
     "quote": "It is cancelled with reason no_answer and answered_at set"
    },
    {
     "id": "STA-05",
     "holds": true,
     "prose_id": "REQ-15",
     "quote": "The order is cancelled by the customer or by someone the service cannot identify as the restaurant"
    }
   ],
   "pending_decisions": []
  }
 ],
 "red_team": {
  "verdict": "RIVAL",
  "rival_shape": "wave 1 only, with the customer in charge: the durable order store and customer visibility, plus a bounded wait the customer is told about; after about N minutes the app offers the customer to cancel and order again, and nothing is cancelled for them",
  "same_job": true,
  "assumption": "Assumption: customers return to the app after N minutes and act on the offer. Evidence: None.",
  "removes_cost": "the exposure that a restaurant that never answers loses the order after N minutes (the deadline cancel, wave 2)",
  "budget": {
   "repos": 3,
   "waves": 1
  }
 },
 "recommend": {
  "action": "promote",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 2 is the only candidate with a fixed V3 and V4 (REQ-24, REQ-25, MSG-01, JRN-05); candidate 1 fails R1, R4, R8, R12, R15, R17, R18",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "candidate 2 has one should-fix left, V5 (ASM-13, ASM-18, ASM-19 notes), accepted by the owner at Q16 and cleared by rewording at promote",
    "candidate": 2
   }
  ]
 },
 "promote_decision": {
  "q": "Q18",
  "chosen_n": 2,
  "why": "i look at it and i like that candidate",
  "answers": []
 },
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "pass"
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
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-010/2.md",
   "commit": "ba4f4464cc110bcf2295ade4125f705ba81a7ca0",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-010.md",
   "commit": "0ebdd050b868afe98c706e638bf97ddad1dd295f",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the candidate is committed on the initiative branch and not signed",
   "effect": "the candidate will be revised in place"
  },
  {
   "source": "outline",
   "what": "the outline is committed on the initiative branch and not signed",
   "effect": "its answers are carried as they stand"
  }
 ],
 "folds": [
  {
   "q": "Q17",
   "option": "A",
   "change": "Keep the success measure as it is: no call count in this phase; OPQ-02 closes; the success-number fallback no longer points at a call count, the Product Lead sets the 'too small' line and proposes a replacement then",
   "targets": [
    "OPQ-02",
    "PDC-20",
    "PDC-22"
   ],
   "closes": [
    "OPQ-02"
   ],
   "new": []
  }
 ]
}
```
