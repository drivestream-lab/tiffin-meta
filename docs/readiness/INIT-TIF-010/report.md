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

Round 4 judged candidate 2 as revised for round 3 (Q11, Q12 and the tablet's list). The three round 3 failures (R7b, R12, R15) now pass. Judging the new tablet flow turned up two defects: the flow reuses the id D2 and cites PDC-07, which rejected D2, so no owner decision accepts it; and REQ-39 cancels orders that have not yet waited N minutes. Q13 and Q14 settled both, answered by the Product Lead acting for the owner (provisional until the decision packet). Handover is no; the next step is `revise` of candidate 2. ASM-25 stays a kill assumption open for the Product Lead (PDC-18).

## grounding

Catalogue seams only: the customer app, the restaurants service (tablet) and the orders service; the support console is not changed (PDC-11). No as-built mapping is done here; that is grounding after the PRD gate. ASM-35 gains a check at grounding: the orders service can tell how long an order has waited at switch-on (Tech Lead).

## questions

Two questions in round 4, answered by the Product Lead acting for the owner:

- Q13 (data-flow): the tablet's copy of the last list of waiting orders is accepted as its own new data flow (D3), with its own decision and without citing PDC-07: tablet only, that restaurant's staff only, basis contract, replaced at the next successful read, plus a hard cap of 24 hours or the end of the service day, cleared on logout and on deregistration or reset, a device lock or login before it shows, kept out of backups and logs. Legal gave a conditional view, not a firm answer, so ASM-34 and the tablet copy go to the decision packet as open Legal items; fallback is option B (no list, nothing kept).
- Q14 (user-visible): at switch-on only orders that have already waited N minutes (10) from placed_at are cleared as legacy backlog; an order placed less than N minutes earlier follows REQ-25 from its own placed_at and counts in the normal wave 2 numbers; REQ-40 records the backlog count with the same cut.

## eval

Candidate 2, scored blind. Material FAILs: 0. Critical: 3 (V3, V4, H1). Lint: `prd_lint.py` passes. Handover: **no**. R7b, R12 and R15 now PASS.

| Row | Verdict | Quote |
|---|---|---|
| R7b, R12, R15 | PASS | data flow D2 declares who, retention and basis; REQ-39; PDC-22 |
| V3 | FAIL (critical) | REQ-39 "every order still placed" vs MSG-04 "did not respond in time" |
| V4 | FAIL (critical) | D1 "D2 rejected" vs nfr "Data flow D2" (the tablet list) |
| H1 | FAIL (critical) | data_flows entry 2 cites PDC-07, which rejected D2 |
| all other rows | PASS or N/A | see the manifest |

Candidate 1 is unchanged since round 2 and keeps its handover no. Recommendation: `revise` of candidate 2; reasons are numbered in the manifest.

## manifest

```json
{
 "id": "INIT-TIF-010",
 "round": 4,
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
     "verdict": "PASS",
     "material": true,
     "quote": "Data flow D2 (PDC-07): the last list of waiting orders the tablet read ... Visible to that restaurant's staff only ... Retention: until the next successful read replaces it. Basis: contract"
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
     "quote": "REQ-39 | The deadline is switched on and orders from wave 1 are still waiting ... every order still placed is cancelled once with reason no_answer"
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
     "quote": "PDC-22: Wave 2 success counts only customer cancels within 10 minutes of placed_at while the order is still waiting, in the wave 1 baseline and in wave 2"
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
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "REQ-39: every order still placed is cancelled once with reason no_answer; MSG-04: \"did not respond in time\" - untrue for an order that has waited under N minutes at switch-on"
    },
    "V4": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "Data flow D1: \"Not sent in events (D2 rejected)\" vs nfr \"Data flow D2 (PDC-07): the last list of waiting orders the tablet read\"; PDC-07 chose B, reject D2"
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
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "data_flows entry 2 (client-storage) decision PDC-07, but PDC-07 chose B (reject D2, data stays in the orders service); no owner decision accepts the tablet copy"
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
     "holds": false,
     "prose_id": "PDC-07",
     "quote": "PDC-07: Accept E1, E2 and D1; reject D2 - the flow is labelled D2 and cites PDC-07, so no owner decision accepts it"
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
    "text": "candidate 2 H1 and V4 fail: the tablet's list is labelled D2 (the rejected events flow, PDC-07) and cites PDC-07; Q13 chose A as its own flow D3 with its own decision and Legal's conditions (24-hour or end-of-day cap, cleared on logout or reset, device lock, no backups or logs), ASM-34 and the tablet copy left open for Legal",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "candidate 2 V3 fails: REQ-39 cancels orders that have not yet waited N minutes and MSG-04 says the restaurant did not respond in time; Q14 chose B (clear only orders that have waited N minutes or more; newer ones follow REQ-25 and count in the normal wave 2 numbers; REQ-40 uses the same cut; ASM-35 adds that the service can tell how long an order has waited)",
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
 ]
}
```
