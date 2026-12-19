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

Candidate 1 changes order status handling in tiffin-orders, the shared reason vocabulary in tiffin-common, the order list in tiffin-restaurants and the order view in tiffin-customer-app. The catalogue also lists tiffin-console, where support accepts and cancels orders; the candidate's behaviour for support and the pause control land there or nowhere. No live PRD is adjacent. Catalogue seams only; as-built mapping is grounding's.

## grounding

Catalogue: tiffin-orders (limit, auto-decline, audit, times), tiffin-restaurants (staff view, refused accept), tiffin-common (fixed reasons), tiffin-customer-app (waiting, result, charge status), tiffin-console (support view and accept; not in the budget). Store, broker and timestamp are carried to the Tech Lead at grounding (ASM-04, ASM-06, ASM-11). Whether the console and the pause view need change is an assumption the revise adds and carries to the Tech Lead.

## questions

None asked in round 2. Round 1's six questions (Q1 to Q6) are answered by the Product Lead on the owner's behalf (`acting`), folded into candidate 1 as PDC-12 to PDC-17 and left for the owner in the decision packet. Every round 2 finding is fixable in the revise without a new product decision.

## eval

### Candidate 1

Material FAILs: R7, R8, R12, R16 (R13 non-material). Critical: V4, H1. Should-fix: V3. Handover: no. Lint: prd_lint PASS.

Round 1 re-check: R15 now PASS (the success number counts support contacts, a customer's behaviour; 95% is a working check). V4's old contradiction is gone (captured orders excluded and counted, REQ-15). R16's paused-state and charge-unknown gaps are fixed (MSG-10, MSG-11, MSG-01 to MSG-04, MSG-06). R8's ASM-01 signal now points the right way. H1's counted_by now agrees.

New findings:
- V4/R16: REQ-07 shows MSG-01 with "the time they will know by (placed time plus 8 minutes)" to every placed order. For an order with money captured or capture unknown, REQ-02 keeps it placed past that time, so the customer is promised an answer the PRD says will not come (JRN-03 step 1 to 3). MSG-11 tells Operations the state but no next action (resume).
- R12/R13: REQ-05 and REQ-11 have support accepting and viewing; the catalogue puts that in tiffin-console, outside the four repos and the budget (PDC-02); REQ-13, REQ-14 and MSG-11 need an operations surface no seam owns. The surface is neither covered, out nor discovered. It can be carried to the Tech Lead as an assumption (if false: console is a fifth repo and the budget decision is reopened).
- R7: who may pause and resume is not stated ("controlled as today" has no referent; no pause exists today). Security's answer on access is owed.
- R8/H1: ASM-09's prose words differ from the outline's; ASM-04, ASM-06 and ASM-11 say reshape or budget reopened when false while kills_shape is false; ASM-10's dependent REQ differs between table and manifest.
- V3 (should-fix): "next check" in REQ-04 has no interval; "unrepresentative" baseline and "about a fifth" have no test.

Recommendation (revise candidate 1):
1. Candidate 1 is handover no: R7, R8, R12, R16 FAIL (material) and V4, H1 critical.
2. V4/R16: REQ-07 and MSG-01 promise a time they will know by to captured or unknown orders that REQ-02 keeps waiting; MSG-11 names no next action.
3. R12/R13/R7: the support console and the pause control have no seam, no budget assumption and no access rule (REQ-05, REQ-11, REQ-13, MSG-11).
4. H1/R8: ASM-04, ASM-06, ASM-11 reshape when false but kills_shape is false; ASM-09 prose differs from the outline's words.

## manifest

```json
{
  "id": "INIT-TIF-012",
  "round": 2,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R8",
        "R15",
        "R16",
        "V4",
        "H1"
      ]
    }
  ],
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
          "quote": "CAP-01..CAP-05 each have REQs; REQ-14 and REQ-15 cite CAP-05 and CAP-04"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"The order becomes cancelled with reason 'no answer in time', moved by system\" evidence live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-01 waiting bound \"the limit (8 minutes, PDC-12)\", a duration; CAP-05 waiting REQ-14"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support staff, The system, Operations (CAP-05)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders to tiffin-customer-app, CTR-02 tiffin-orders to tiffin-restaurants, CTR-03 tiffin-common to tiffin-orders"
        },
        "R7": {
          "verdict": "FAIL",
          "material": true,
          "quote": "nfr Security: \"only the customer who placed an order can read its answer ... the automatic decline is moved by system only\" says nothing on who may pause or resume (REQ-13); negative_paths CAP-05 unauthorized: \"operations access is controlled as today\" while no pause exists today"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "\"Untrusted input: none rendered, stored or forwarded; the reason is chosen from a fixed list, never typed.\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "DF-1, DF-2, DF-3 declare data, from, to, who can see, retention and basis; REQ-15 counts are aggregates of DF-1"
        },
        "R8": {
          "verdict": "FAIL",
          "material": true,
          "quote": "ASM-09 table: \"8 min, 10 min, 95%, half, 3%, 20%, 10% and 5 points suit dinner-time behaviour\" vs the outline's \"10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour\" (manifest from_outline keeps the outline words, the prose changed them, rule 8); ASM-10 table dependent REQ \"success measure\" vs manifest REQ-07"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: \"None\"; open_questions []; PDC-12, PDC-13, PDC-15, PDC-16 record the four answers"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't and Later with why; \"Adjacent live PRDs: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-15 state conditions and observable results, no storage, route or layout"
        },
        "R12": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-05 \"Restaurant staff or support try to accept\" and REQ-11 \"Staff or support view an order auto-declined\" put refusal and mover display in the support console, and REQ-13/REQ-14 put the pause and MSG-11 in an operations view; seams: tiffin-orders, tiffin-restaurants, tiffin-common, tiffin-customer-app, with no console or operations surface and no assumption that the four repos carry them"
        },
        "R13": {
          "verdict": "FAIL",
          "material": false,
          "quote": "CAP-02 (support accepts and views in tiffin-console per the catalogue) and CAP-05 (pause, MSG-11) map to no service in seams"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 numbered, each ends in what the actor sees; every CAP cites a defined JRN"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: \"support contacts about an unanswered order, per 100 orders ... at most half ... first 4 weeks\"; guardrail \"does not fall more than 5 points\"; kill \"more than 20% of orders are auto-declined in any 2 weeks\"; PDC-16"
        },
        "R16": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-07 \"MSG-01: waiting, the time they will know by (placed time plus 8 minutes)\" is shown to every placed order, including captured or unknown ones that REQ-02 keeps waiting past that time (JRN-03 step 1 to 3); MSG-11 \"says the automatic decline is paused, since when, and how many orders are now past the limit\" names no next action for Operations"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 placed, STA-02 accepted, STA-03 cancelled carried with PDC-08; lifecycle create in, change out, retire n/a, dependency-lost in (REQ-04)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "scope in SCP-01, SCP-02; later: \"support-console queue and refresh\", \"per-restaurant answer limit\"; four repos match PDC-02"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ text states conditions and results; MSG-01..MSG-11 state words, no component or layout"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: none; no live PRD in docs/prd"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "REQ-04 \"auto-declined at the next check\" (no interval; NFR Performance bounds only 1 minute after the limit); success-measure \"unrepresentative\" baseline week and \"about a fifth\" have no test; \"operations access is controlled as today\" has no referent"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "REQ-07/MSG-01 promises every placed order a time \"they will know by\" vs REQ-02/JRN-03 captured or unknown orders \"stay placed past the limit\"; nfr Observability lists no support-contact count though the success number is support contacts (ASM-10)"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "every cited id exists; prd_lint PASS; no open OPQ cited"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival: red_team is null, the next step is revise"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "assumptions ASM-06 and ASM-11 kills_shape false vs default_if_false \"reshape\" (ASM-06 \"a durable store is needed: reshape against the budget\", ASM-11 \"the success measure cannot be counted: reshape\"), ASM-04 \"the budget is reopened\"; exposures and data_flows hold (PDC-05, PDC-06)"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the reason an order was declined automatically and whether the customer was charged",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Exposures: the customer sees the reason, they did not enter it; CTR-01 only the customer who placed the order can read it"
        },
        {
          "what": "orders cancelled automatically with the reason no answer in time, mover system",
          "holds": true,
          "prose_id": "MSG-08",
          "quote": "MSG-08 shows the mover as system and the reason; Exposures: restaurant staff (outside the company) and support (internal)"
        }
      ],
      "data_checks": [
        {
          "data": "placed and answered times on the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-07",
          "quote": "DF-1 Placed and answered times on the order ... programme staff counting the success measure"
        },
        {
          "data": "fixed cancel reason and audit record (time, reason)",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-2 Fixed cancel reason and audit record (time, reason) ... customer, restaurant staff, support"
        },
        {
          "data": "the order's result, reason and whether charged",
          "to": "message",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-3 The order's result, reason and whether charged ... the customer who placed it"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "REQ-02 captured order \"stays placed\"; JRN-03 \"stays STA-01 placed\""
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
          "quote": "JRN-01 \"STA-03 cancelled, reason 'no answer in time'\"; JRN-05 step 3"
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
        "text": "candidate 1 is handover no: R7, R8, R12, R16 FAIL (material) and V4, H1 critical",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "V4/R16: REQ-07 and MSG-01 promise a time they will know by to captured or unknown orders that REQ-02 keeps waiting; MSG-11 names no next action",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "R12/R13/R7: the support console and the pause control have no seam, no budget assumption and no access rule (REQ-05, REQ-11, REQ-13, MSG-11)",
        "candidate": 1
      },
      {
        "id": "4",
        "text": "H1/R8: ASM-04, ASM-06, ASM-11 reshape when false but kills_shape is false; ASM-09 prose differs from the outline's words",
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
      "commit": "c1a1980e86168cc6386e6f6ebaa4d8c962247965",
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
      "what": "candidate 1 not signed; the revise fixes round 2 findings",
      "effect": "messages, assumptions and seams change"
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
