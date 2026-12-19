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

Candidate 2 folds the round 2 answers (success number, MSG-16 and MSG-17, bounded phrases, OPQ-01 closed, ASM-25 and the outside assumptions open for the packet). Round 3 judged it blind and found three gaps: nothing says what happens to orders still waiting when wave 2 switches on (R12), the wave 2 success number is partly true by design (R15), and the tablet's copy of the order list is not declared as a data flow (R7b). Q11 and Q12 settled the first two; the third is a plain declaration. Handover is no; the next step is `revise` of candidate 2. ASM-25 stays a kill assumption open for the Product Lead to bring (PDC-18).

## grounding

Catalogue seams only: the customer app, the restaurants service (tablet) and the orders service; the support console is not changed (PDC-11). No as-built mapping is done here; that is grounding after the PRD gate. Assumptions ASM-04, 07, 08, 09, 15, 16, 22, 23, 24, 26 and 33 are carried to grounding with the Tech Lead.

## questions

Two questions in round 3, answered by the Product Lead acting for the owner (provisional until the decision packet):

- Q11 (user-visible): orders still waiting when wave 2 switches on are cleared once as no_answer, outside 17:00 to 22:00, reported as legacy backlog and left out of the no_answer share, the success number, the 15% kill line and the 15-minute guardrail; the switch-on is a Release & Ops release step with the backlog count recorded first; a new assumption that the cancel path works on week-old orders goes to the Tech Lead at grounding; a late answer on a cleared order gets the refusal of message MSG-07.
- Q12 (success): the wave 2 success number counts only customer cancels within 10 minutes of placed_at, in the baseline and in wave 2; the window is at most N; the wave 1 report gives both counts; OPQ-02 fallback and the two guardrail conditions stay.

Q9 (ASM-25) and Q10 are not asked again (PDC-18, PDC-19). OPQ-02 is not blocking and is asked at the promote step. The Product Lead is also told the success number now measures only early cancels.

## eval

Candidate 2, scored blind. Material FAILs: R7b, R12, R15 (3). Critical: 0. Should-fix: 0. Lint: `prd_lint.py` passes. Handover: **no**. Round 2 findings R16, V3 and H1 now PASS. Candidate 1 is unchanged since round 2 and keeps its handover no (R18 is rival-only and not fixed here).

| Row | Verdict | Quote |
|---|---|---|
| R7b | FAIL | REQ-11: it keeps showing the last list it has (a copy of waiting orders on the tablet, undeclared) |
| R12 | FAIL | REQ-25: no requirement for orders still waiting from wave 1 when the deadline is switched on |
| R15 | FAIL | PDC-20: "part of any drop is mechanical" |
| R16, V3, H1 | PASS | MSG-16, REQ-31, success.counted_by actor |
| all other rows | PASS or N/A | see the manifest |

Recommendation: `revise` of candidate 2; reasons are numbered in the manifest.

## manifest

```json
{
 "id": "INIT-TIF-010",
 "round": 3,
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
  }
 ],
 "escalation": null,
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
   "handover": "no",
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
     "verdict": "FAIL",
     "material": true,
     "quote": "REQ-11 | ... if the tablet cannot read the orders API, it keeps showing the last list it has, marked as possibly out of date (a copy of waiting orders held on the tablet; no data flow, viewers or retention declared)"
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
     "verdict": "FAIL",
     "material": true,
     "quote": "REQ-25 | An order has waited N minutes (10) from placed_at with no answer while the service is up | It is cancelled with reason no_answer (no requirement says what happens to the orders still waiting from wave 1 when the deadline is switched on)"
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
     "verdict": "FAIL",
     "material": true,
     "quote": "Wave 2 success (PDC-20): the share of dinner-service orders the customer cancels while still waiting is at least one third lower than the wave 1 baseline ... part of any drop is mechanical"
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
     "quote": "REQ-31 | There is one agreed value of N (10 minutes unless Release & Ops set another before the gate, ASM-14, ASM-17)"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "The support console is an existing consumer of the orders API and is not changed (PDC-11).",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "Wave 1 requirements are REQ-01 to REQ-17 and REQ-35 to REQ-38; wave 2 requirements are REQ-18 to REQ-34.",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "Adjacent PRDs: none. Supersedes: none.",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "success.counted_by actor = success-measure: counted from what the customers did to them (customer cancels while waiting, PDC-20)"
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
  "action": "revise",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 2 R12 fails: REQ-25 and REQ-23 say nothing about the orders still waiting from wave 1 when the deadline is switched on; Q11 chose B (clear them once as no_answer outside dinner service, report them as legacy backlog, leave them out of the no_answer share, success number, kill lines and guardrails)",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "candidate 2 R15 fails: the wave 2 success number counts any customer cancel while waiting, so the deadline lowers it by design; Q12 chose A (count only customer cancels within 10 minutes of placed_at in both periods, REQ-09 reports both counts)",
    "candidate": 2
   },
   {
    "id": "3",
    "text": "candidate 2 R7b fails: REQ-11 has the tablet keep the last list of orders it read, which is a data flow not declared in nfr Privacy or data_flows; declare it with its viewers (that restaurant's staff) and retention (until the next successful read)",
    "candidate": 2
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
   "path": "docs/prd/INIT-TIF-010/1.md",
   "commit": "0fb4ef6bdf1097556af5f155afaedf3c178b7f92",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-010/2.md",
   "commit": "3734d736d0ba3f955590ecd2b8c6d1a78ee18d15",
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
 ]
}
```
