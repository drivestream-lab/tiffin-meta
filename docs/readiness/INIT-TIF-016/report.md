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

# Readiness — INIT-TIF-016

## impact
tiffin-orders (the 10-minute decline, the one-answer rule, the stored reason, the switch), tiffin-restaurants (late-accept refusal on the tablet), tiffin-customer-app (waiting and result wording). The console (tiffin-console) is not changed.

## grounding
Not done from meta. Catalogue seams only: operations, restaurant staff, support and customers meet tiffin-orders; the tablet size and what the console shows on a refused change are carried to the Tech Lead's grounding (ASM-05, ASM-08, MAN-2797).

## questions
Round 1 asked 3 (see questions.md): Q1 kill assumption ASM-10, accepted-risk (acting, to the decision packet); Q2 restaurants told before switch-on, bring in as a release condition (scope-change, root); Q3 six release bets accepted, ASM-02 and ASM-13 carried to grounding. Facts brought to teammates: Legal (yes, with two conditions), Release & Ops (yes, with conditions), Tech Lead (pending, MAN-2797). OPQ-01 is non-blocking and is asked at promote.

## eval
### Candidate 1 — pass 1 (R1-R18)
| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "the customer who has placed an order knows soon whether the food is coming"; PDC-01 problem evidence "assumed", budget 3 repos, 1 wave (PDC-02) |
| R2 | PASS | CAP-01..CAP-05 each list REQs; REQ-01 cites CAP-01 ... REQ-16 cites CAP-01 |
| R3 | PASS | REQ-01: "declined with the reason \"no answer in time\", no later than 1 minute after the 10th minute" |
| R4 | FAIL | negative-paths CAP-04 unavailable cites REQ-11: "If the change is not seen within 5 minutes, operations are told by the same means they used" - REQ-11 says nothing about telling operations |
| R5 | PASS | actors: Customer, Restaurant staff, Support, Operations, Courier (not affected) |
| R6 | PASS | CTR-01 tiffin-orders -> tiffin-customer-app; CTR-02 tiffin-orders -> tiffin-restaurants |
| R7 | PASS | nfr: Security, Reliability, Performance, Observability, Privacy, Migration/compatibility, Rollback, Operations all specified |
| R7a | PASS | nfr Security: "The decline reason comes from a fixed list; no free text is rendered or stored"; untrusted_input [] |
| R7b | PASS | data_flows: "decline reason stored with the order" to server-store, seen by customer, restaurant staff, support, basis contract (PDC-05) |
| R8 | FAIL | ASM-05 prose "tablet client not seen, its size unchecked; and the console already shows a refusal when it tries to change a declined order" is not the outline's words ("tablet client not seen, its size unchecked"); ASM-10 is the outline's kill assumption but has no from_outline in the manifest |
| R9 | PASS | OPQ-01 owner PM, blocking no, required-by spec, default "Declined within 1 minute of recovery (REQ-15)" |
| R10 | PASS | non-goals: Won't and Later lists; "Adjacent lines: none; no live PRD exists." |
| R11 | PASS | REQ-01..REQ-16 name conditions and observable results with no control, store or route |
| R12 | FAIL | actors lists Restaurant staff but nothing says restaurants are told before the rule starts: Legal (MAN-2795) asks for it; Q2 decided bring-in (release condition), absent from candidate 1 (scope.discovered: []) |
| R13 | PASS | seams: tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console (unchanged) - the services the catalogue names for the three CAP surfaces |
| R14 | PASS | JRN-01..JRN-05 each numbered steps from the actor's trigger to what they see, e.g. JRN-03 "A staff member taps accept late and sees ... (MSG-07)" |
| R15 | PASS | success-measure: counted "contacts from customers to support about unanswered orders, per 100 orders placed"; kill and guardrail carried from PDC-07 |
| R16 | FAIL | Operations meet "the change is not seen within 5 minutes" (negative-paths CAP-04 unavailable) and have no MSG; restaurant staff whose order vanishes from the tablet (REQ-16) are told nothing; MSG-03 has no rule that it shows only for reason "no answer in time" (Legal condition 2) |
| R17 | PASS | STA-01 waiting, STA-02 accepted, STA-03 declined carried from PDC-06; lifecycle create/change in, retire n/a, dependency lost in (REQ-15) |
| R18 | PASS | SCP-01..SCP-05 each served by CAP-01..CAP-05; Later lists the outline's three items; 3 repos within budget |

### Candidate 1 — pass 2 (V1-V6) and H1
| ID | Verdict | Quote |
|---|---|---|
| V1 | FAIL (should-fix) | STA-03 "Stored as cancelled plus a reason" and constraints "a declined order is stored as cancelled plus a reason" state a storage design |
| V2 | PASS | adjacent: [] - no live PRD in docs/prd/ |
| V3 | FAIL (should-fix) | CAP-04 "stop the automatic decline quickly"; REQ-04 "at about minute 10"; REQ-14 "with the console as it is today"; job "knows soon" |
| V4 | FAIL (critical) | negative-paths CAP-03 waiting cites REQ-01 but manifest negative_paths CAP-03 waiting cites REQ-06; CAP-04 unavailable cites REQ-11, which has no such behaviour |
| V5 | PASS | every cited CAP, REQ, JRN, CTR, OPQ and ASM id exists in the candidate |
| V6 | N/A | no rival yet: red_team null |
| H1 | FAIL (critical) | exposures "declined result with its reason on the order page" basis not-personal vs nfr Privacy "the stored decline reason is attached to a customer's order" (data_flows basis contract) - the reason is personal data (Legal, MAN-2795); negative_paths CAP-04 unavailable REQ-11 does not cover it |

Material FAILs: 4 (R4, R8, R12, R16). Critical: 2 (V4, H1). Lint: prd_lint PASS. Handover: no.

### Comparison
One candidate scored; no comparison.

### Recommendation
revise candidate 1 (`/write-prd` revise):
1. candidate 1 is handover no: R4, R8, R12 and R16 FAIL, V4 and H1 are critical.
2. Q2 (scope-change, restaurants told before switch-on) reshapes candidate 1: R12 and scope.discovered.
3. Legal and Release & Ops answers, and the Q1 and Q3 answers, fold in at revise: ASM-04, ASM-07, ASM-10, REQ-08, REQ-09, REQ-11.

To fix at revise: operations message and REQ for a switch not seen in 5 minutes (R4, R16, V4); ASM-05 back to the outline's words (R8); restaurant notice as a release condition (R12); MSG-03 only for reason "no answer in time", otherwise MSG-06 (Legal condition 2); exposure basis personal for the reason (H1); CAP-03 waiting REQ in table and manifest (V4); tablet message when an order leaves the tablet (R16); wording of "quickly", "about minute 10", "as today", storage words in STA-01/STA-03 and constraints (V1, V3); Release & Ops conditions (2 instances, timers survive restart, the decline checks the switch when it fires, rehearsal) and Legal's no-authorisation-hold check recorded under ASM-07 and ASM-04.

## manifest

```json
{
  "id": "INIT-TIF-016",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-016/1.md",
    "docs/outline/INIT-TIF-016.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-016/1.md",
      "commit": "90e079328474",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "candidate 1 is on the initiative branch, not on the integration branch",
      "effect": "the report may change if the candidate does"
    }
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"the customer who has placed an order knows soon whether the food is coming\"; PDC-01 problem evidence \"assumed\", budget 3 repos, 1 wave (PDC-02)"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each list REQs; REQ-01 cites CAP-01 ... REQ-16 cites CAP-01"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"declined with the reason \\\"no answer in time\\\", no later than 1 minute after the 10th minute\""
        },
        "R4": {
          "verdict": "FAIL",
          "quote": "negative-paths CAP-04 unavailable cites REQ-11: \"If the change is not seen within 5 minutes, operations are told by the same means they used\" - REQ-11 says nothing about telling operations"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support, Operations, Courier (not affected)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders -> tiffin-customer-app; CTR-02 tiffin-orders -> tiffin-restaurants"
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration/compatibility, Rollback, Operations all specified"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Security: \"The decline reason comes from a fixed list; no free text is rendered or stored\"; untrusted_input []"
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows: \"decline reason stored with the order\" to server-store, seen by customer, restaurant staff, support, basis contract (PDC-05)"
        },
        "R8": {
          "verdict": "FAIL",
          "quote": "ASM-05 prose \"tablet client not seen, its size unchecked; and the console already shows a refusal when it tries to change a declined order\" is not the outline's words (\"tablet client not seen, its size unchecked\"); ASM-10 is the outline's kill assumption but has no from_outline in the manifest"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01 owner PM, blocking no, required-by spec, default \"Declined within 1 minute of recovery (REQ-15)\""
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't and Later lists; \"Adjacent lines: none; no live PRD exists.\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-16 name conditions and observable results with no control, store or route"
        },
        "R12": {
          "verdict": "FAIL",
          "quote": "actors lists Restaurant staff but nothing says restaurants are told before the rule starts: Legal (MAN-2795) asks for it; Q2 decided bring-in (release condition), absent from candidate 1 (scope.discovered: [])"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console (unchanged) - the services the catalogue names for the three CAP surfaces"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 each numbered steps from the actor's trigger to what they see, e.g. JRN-03 \"A staff member taps accept late and sees ... (MSG-07)\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: counted \"contacts from customers to support about unanswered orders, per 100 orders placed\"; kill and guardrail carried from PDC-07"
        },
        "R16": {
          "verdict": "FAIL",
          "quote": "Operations meet \"the change is not seen within 5 minutes\" (negative-paths CAP-04 unavailable) and have no MSG; restaurant staff whose order vanishes from the tablet (REQ-16) are told nothing; MSG-03 has no rule that it shows only for reason \"no answer in time\" (Legal condition 2)"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 waiting, STA-02 accepted, STA-03 declined carried from PDC-06; lifecycle create/change in, retire n/a, dependency lost in (REQ-15)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "SCP-01..SCP-05 each served by CAP-01..CAP-05; Later lists the outline's three items; 3 repos within budget"
        },
        "V1": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "STA-03 \"Stored as cancelled plus a reason\" and constraints \"a declined order is stored as cancelled plus a reason\" state a storage design"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: [] - no live PRD in docs/prd/"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "CAP-04 \"stop the automatic decline quickly\"; REQ-04 \"at about minute 10\"; REQ-14 \"with the console as it is today\"; job \"knows soon\""
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "negative-paths CAP-03 waiting cites REQ-01 but manifest negative_paths CAP-03 waiting cites REQ-06; CAP-04 unavailable cites REQ-11, which has no such behaviour"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "every cited CAP, REQ, JRN, CTR, OPQ and ASM id exists in the candidate"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no rival yet: red_team null"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "exposures \"declined result with its reason on the order page\" basis not-personal vs nfr Privacy \"the stored decline reason is attached to a customer's order\" (data_flows basis contract) - the reason is personal data (Legal, MAN-2795); negative_paths CAP-04 unavailable REQ-11 does not cover it"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "declined result with its reason on the order page",
          "holds": false,
          "prose_id": "PDC-05",
          "quote": "basis not-personal, but nfr Privacy: \"the stored decline reason is attached to a customer's order\""
        },
        {
          "what": "refused late accept on the tablet",
          "holds": true,
          "prose_id": "MSG-07",
          "quote": "Wording rule: says the order was declined and why ... they should not make it"
        },
        {
          "what": "auto-decline reason on the order",
          "holds": false,
          "prose_id": "PDC-05",
          "quote": "basis not-personal, but nfr Privacy: reason \"Seen by the customer, restaurant staff and support\" on a customer's order"
        }
      ],
      "data_checks": [
        {
          "data": "decline reason stored with the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Seen by the customer, restaurant staff and support; kept as long as the order record is kept; basis: contract"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "JRN-01 step 1 sees waiting (STA-01, MSG-01)"
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-01 step 3 sees accepted (STA-02, MSG-02)"
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-04 step 2 cancels it (STA-03; the customer sees MSG-05)"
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
        "text": "candidate 1 is handover no: R4, R8, R12 and R16 FAIL, V4 and H1 are critical",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "Q2 (scope-change, restaurants told before switch-on) reshapes candidate 1: R12 and scope.discovered",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "Legal and Release & Ops answers, Q1 and Q3 answers fold in at revise: ASM-04, ASM-07, ASM-10, REQ-08, REQ-09, REQ-11",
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
