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

Candidate 2 keeps every order durably (wave 1) and then cancels an unanswered order after N minutes (wave 2). Round 2 judged it blind. It does not yet read honestly on three points: the wave 2 success number counts what the product did (R15, H1), two messages are missing (R16), and a few phrases are vague (V3). The owner's stand-in answered all four round 2 questions; the candidate is revised to fold them. One kill assumption, ASM-25 (a persistent disk or database for orders), cannot be checked by anyone in the team, so wave 1 stays not cleared to start until the Product Lead brings the hosting owner's answer.

## grounding

Catalogue seams only: the customer app, the restaurants service (tablet) and the orders service; the support console is not changed (PDC-11). No as-built mapping is done here; that is grounding after the PRD gate. Assumptions ASM-04, 07, 08, 09, 15, 16, 22, 23, 24, 26 and 33 are carried to grounding with the Tech Lead.

## questions

Four questions in round 2, all recorded in `questions.md` (answered by the Product Lead acting for the owner, so each owner decision is provisional until the decision packet):

- Q7 (success): the 11-minute promise stays a guardrail; the wave 2 success number is the share of dinner-service orders the customer cancels while still waiting, at least one third below the wave 1 baseline, with two conditions (a near-zero baseline falls back to OPQ-02; a drop counts only while no_answer stays under the 15% kill line and the accepted share stays in its guardrail).
- Q8 (success): OPQ-01 closes at 10% or more of dinner-service orders unanswered 10 minutes after placed, over the 2-week baseline; if the baseline is above 15%, ASM-10 or N is revisited before release.
- Q9 (assumption, ASM-25): open. The Tech Lead, the Release & Ops Lead (MAN-2643) and the Platform Engineer (MAN-2644) found only an in-process dictionary and have no production hosting access. The Product Lead brings the hosting owner's answer before the gate; wave 1 does not start until then. If the answer is none, the candidate is reshaped or a store initiative opens.
- Q10 (assumption): ASM-11, 12, 14, 17, 20, 21, 27, 28, 30, 32 and 34 stay open; the Product Lead brings the Release & Ops and Legal answers to the decision packet and the Product Manager checks ASM-12 at the gate.

OPQ-02 (a customer-side call count) is not blocking and is asked at the promote step.

## eval

Candidate 2, scored blind. Material FAILs: R15, R16 (2). Critical: H1 (1). Should-fix: V3. Lint: `prd_lint.py` passes. Handover: **no**.

Your four checks: (1) success measure: no, it does not read honestly (R15, H1). The wave 2 threshold is what the deadline guarantees by design, so it counts what the product did while `counted_by` says actor; Q7 settles it. (2) The 15-minute kill line excludes outage time and REQ-26 cancels overdue orders within 1 minute of the service being back: holds. (3) SCP-06 is CAP-06 (REQ-35 to REQ-38) and the console stays in Later: holds. (4) 38 requirements over 6 capabilities: acceptable, justified in PDC-16.

| Row | Verdict | Quote |
|---|---|---|
| R15 | FAIL | An honest limit: the 11-minute guarantee is what the product does once the deadline exists; the people-side outcome is what restaurant staff and custo |
| R16 | FAIL | | REQ-05 | CAP-01 | An answer is being saved and the save fails part way | The status, reason and time are saved together or not at all; the caller is |
| V3 | FAIL should-fix | support answers any question about money as it does today for a cancelled order |
| V6 | N/A | Adjacent PRDs: none. Supersedes: none. |
| H1 | FAIL critical | Wave 2 threshold: while the orders service is up, every new order reaches accepted, declined or no_answer within 11 minutes of placed_at (N of about 1 |
| all other rows | PASS or N/A | see the manifest |

Open assumption ASM-25 is a kill assumption that was asked (Q9) and closed as open for the decision packet; the same holds for the ten others (Q10). R8 passes on that.

Recommendation: `revise` of candidate 2. Reasons are numbered in the manifest.

## manifest

```json
{
 "id": "INIT-TIF-010",
 "round": 2,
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
     "quote": "Retention: as long as the orders service keeps order records; this phase adds no deletion rule.",
     "material": false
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
     "quote": "| REQ-35 | CAP-06 | The wave 1 release is scheduled | It lands outside dinner service (17:00 to 22:00); orders held in memory when it lands are lost"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "- Orders, their times and reason, and in wave 2 the deadline → tiffin-orders: owns the order, its answer, the reason, the store and the deadline."
    },
    "R14": {
     "verdict": "PASS",
     "quote": "| JRN-05 | Nobody answers (wave 2) | 1. Customer places the order and sees waiting with about N minutes (STA-01, MSG-01)."
    },
    "R15": {
     "verdict": "FAIL",
     "quote": "An honest limit: the 11-minute guarantee is what the product does once the deadline exists; the people-side outcome is what restaurant staff and customers do under it.",
     "material": true
    },
    "R16": {
     "verdict": "FAIL",
     "quote": "| REQ-05 | CAP-01 | An answer is being saved and the save fails part way | The status, reason and time are saved together or not at all; the caller is told to try again and the order stays as it was",
     "material": true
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
     "quote": "support answers any question about money as it does today for a cancelled order",
     "severity": "should-fix"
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
     "verdict": "FAIL",
     "quote": "Wave 2 threshold: while the orders service is up, every new order reaches accepted, declined or no_answer within 11 minutes of placed_at (N of about 10 minutes plus the sweep of up to 1 minute, PDC-13)",
     "severity": "critical"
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
    "text": "candidate 2 R15 and H1 fail: the success measure counts what the product did (REQ-25, the 11-minute guarantee) while the manifest says counted_by actor; Q7 chose a customer action as the wave 2 success number with the 11 minutes kept as a guardrail",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "candidate 2 R16 fails: REQ-05 (\"the caller is told to try again\") and the tablet's new read of the orders API (REQ-11) have no message for staff or customers",
    "candidate": 2
   },
   {
    "id": "3",
    "text": "candidate 2 V3 should-fix: REQ-34 says \"as it does today\", REQ-30 says \"Many orders\" and N is \"about 10\" while ASM-11, ASM-14 and ASM-17 are open",
    "candidate": 2
   },
   {
    "id": "4",
    "text": "the revise folds Q7 (success number), Q8 (OPQ-01 closes at 10% or more, ASM-10 note), Q9 (ASM-25 open, wave 1 not cleared to start) and Q10 (eleven assumptions open for the decision packet)",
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
   "commit": "63aadf975f2c7dd6c88aef458a242524223ceb89",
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
