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

# Readiness report — INIT-TIF-012

## impact

Candidate 1 changes order status handling in tiffin-orders, shared reason vocabulary in tiffin-common, order lists in tiffin-restaurants and the order view in tiffin-customer-app. No live PRD is adjacent. Catalogue seams only; as-built mapping is grounding's.

## grounding

Catalogue: tiffin-orders (limit, auto-decline, audit, times), tiffin-restaurants (staff view, refused accept), tiffin-common (fixed reasons), tiffin-customer-app (waiting, result, charge status). Store, broker and timestamp are carried to the Tech Lead at grounding (assumptions ASM-04, ASM-06, ASM-11).

## questions

Six asked in round 1, all answered by the Product Lead on the owner's behalf (`answered-by: acting`): Q1 limit 8 minutes; Q2 captured orders keep waiting, excluded from the 95% measure, counted separately (scope-change); Q3 ASM-01 accepted risk, shown false by fewer than 3% unanswered; Q4 slow restaurant loses the order; Q5 customer-side success number added; Q6 other assumptions grouped (release, grounding, Release & Ops). The owner confirms all in the decision packet after the revise. Release & Ops already committed to the baseline and prepaid facts on MAN-2682.

## eval

### Candidate 1

Material FAILs: R8, R15, R16. Critical: V4, H1. Handover: no. Lint: prd_lint PASS.

- R15 / H1: the measure counts what the system itself does (success-is-output); Q5 adds a customer-side number.
- R8: ASM-01's signal points the wrong way; Q3 corrects it.
- R16: no message for the paused state or capture unknown.
- V4: captured orders never answered by the system make the 95% unreachable; Q2 resolves.

Revise folds Q1 to Q6, and fixes R16 (message for the paused state and for charge unknown) without a decision.

Recommendation (revise candidate 1):
1. Candidate 1 is handover no: R15, R16, R8 FAIL and V4, H1 critical.
2. Q2 is answered (root, scope-change) and not yet a decision in candidate 1.
3. V4: REQ-02 and the 95% measure contradict; Q2 and Q5 resolve it.

## manifest

```json
{
  "id": "INIT-TIF-012",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-012/1.md",
    "docs/outline/INIT-TIF-012.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-TIF-012/questions.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A customer who has ordered learns soon, even when the restaurant is silent, whether their food is coming.\"; budget: \"4 repos ... 1 wave, small appetite (PDC-02)\""
        },
        "R2": {
          "verdict": "PASS",
          "quote": "every CAP-01..CAP-05 has REQs; REQ-13 cites CAP-05"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"The order becomes cancelled with reason 'no answer in time', moved by system\" evidence live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-01 waiting: \"the limit (OPQ-01, default 8 minutes)\", a duration; REQ-02 partial"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support staff, The system, Operations (CAP-05)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01, CTR-02, CTR-03 between services tiffin-orders, tiffin-customer-app, tiffin-restaurants, tiffin-common"
        },
        "R7": {
          "verdict": "PASS",
          "material": true,
          "quote": "nfr areas security, reliability, performance, observability, privacy, migration, rollback, operations all specified"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "\"Untrusted input: none rendered, stored or forwarded; the reason is chosen from a fixed list\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "DF-1, DF-2, DF-3 declare data, who sees it, retention and basis"
        },
        "R8": {
          "verdict": "FAIL",
          "material": true,
          "quote": "ASM-01 confirm_by: \"shown false by more than 20% of orders auto-declined in any 2 weeks\" points the wrong way (Q3 answered: fewer than 3% unanswered); ASM-12 has no from_outline"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01..OPQ-04 each with owner, blocking, required-by, default"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't and Later with why; \"Adjacent live PRDs: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-13 state conditions and observable results, no storage or route"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "actors cover restaurant staff, support and operations; REQ-04 restart; Migration: \"orders already placed at release are not auto-declined\""
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-restaurants, tiffin-common, tiffin-customer-app all in the service catalogue"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 each numbered, ending in what the actor sees; CAP-01..CAP-05 cite journeys"
        },
        "R15": {
          "verdict": "FAIL",
          "material": true,
          "quote": "success-measure: \"new orders whose customer receives a yes or no (from restaurant staff, support or the system) within 10 minutes\"; OPQ-04 admits \"close to true by design\"; Q5 answered B adds a customer-side number"
        },
        "R16": {
          "verdict": "FAIL",
          "material": true,
          "quote": "JRN-05 step 2 \"Placed orders stay placed past the limit, as today\" while paused: no MSG tells the customer or operations (MSG-06 is only \"Order charged, unanswered past the limit\"); MSG-01/MSG-02 say \"whether they were charged\" with no wording for capture unknown"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 placed, STA-02 accepted, STA-03 cancelled carried with PDC-08; lifecycle create/change/retire/dependency-lost covered by REQ-04, REQ-05"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "scope in SCP-01, SCP-02; later: \"support-console queue and refresh\", \"per-restaurant answer limit\"; 4 repos match budget"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ text states conditions and results; MSG-01..MSG-09 state words, no component or layout",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "adjacent: none; no live PRD in docs/prd",
          "severity": "none"
        },
        "V3": {
          "verdict": "PASS",
          "quote": "REQ cells bounded by the limit and counts; 'some' only in carried problem evidence (Q1) and 'soon' in the job statement",
          "severity": "none"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "REQ-02 \"stays placed\" past the limit for captured orders vs success-measure \"at least 95%\" of all new orders in 10 minutes: unreachable if the prepaid share exceeds 5% (Q2 answered B: exclude and count separately)"
        },
        "V5": {
          "verdict": "PASS",
          "quote": "every cited id exists; prd_lint PASS",
          "severity": "none"
        },
        "V6": {
          "verdict": "N/A",
          "quote": "no red-team rival: red_team is null, the next step is revise",
          "severity": "none"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "success.counted_by \"actor\" vs success-measure counting orders answered, including \"the system\"; ASM-01 confirm_by direction (see R8)"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the reason an order was declined automatically and whether the customer was charged",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Exposures: the customer sees the reason, they did not enter it"
        },
        {
          "what": "orders cancelled automatically with the reason no answer in time, mover system",
          "holds": true,
          "prose_id": "MSG-08",
          "quote": "MSG-08 shows the mover as system and the reason"
        }
      ],
      "data_checks": [
        {
          "data": "placed and answered times on the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-07",
          "quote": "DF-1 Placed and answered times on the order ... server-store"
        },
        {
          "data": "fixed cancel reason and audit record (time, reason)",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-2 Fixed cancel reason and audit record (time, reason)"
        },
        {
          "data": "the order's result, reason and whether charged",
          "to": "message",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-3 The order's result, reason and whether charged ... message to the customer"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "JRN-01 \"STA-01 placed\"; REQ-02 captured order \"stays placed\""
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-02 \"STA-02 accepted\""
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-01 \"STA-03 cancelled, reason 'no answer in time'\""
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
        "text": "candidate 1 is handover no: R15, R16, R8 FAIL (material) and V4, H1 critical",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "Q2 (scope-change, OPQ-02) is answered and not yet a decision in candidate 1: it reshapes REQ-02 and the success measure",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "V4: REQ-02 vs the 95% success measure cannot both hold; Q2 and Q5 resolve it in the revise",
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
      "path": "docs/prd/INIT-TIF-012/1.md",
      "commit": "d5d57e4eef05a4210635856a6678337d525009e4",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-012.md",
      "commit": "e6d09d4ce0bbfc8aeef36855cd86989b6065762e",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "candidate 1 not signed; revise will fold Q1 to Q6",
      "effect": "numbers and messages change"
    },
    {
      "source": "release-ops",
      "what": "baseline, prepaid share and refund path still open (MAN-2682)",
      "effect": "success numbers stay guesses"
    },
    {
      "source": "outline",
      "what": "the outline is not signed yet",
      "effect": "the report may change if the outline does"
    }
  ]
}
```
