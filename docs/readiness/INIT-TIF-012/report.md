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

# Readiness report — INIT-TIF-012

## impact

Candidate 1 changes order status handling in tiffin-orders, the shared reason vocabulary in tiffin-common, the order list in tiffin-restaurants and the order view in tiffin-customer-app. The catalogue also lists tiffin-console (support accept and view), and the pause control has no home yet (ASM-13, carried to the Tech Lead). A trusted caller identity does not exist in tiffin-orders (ASM-15, carried with ASM-13). No live PRD is adjacent. Catalogue seams only; as-built mapping is grounding's.

## grounding

Catalogue: tiffin-orders (limit, auto-decline, audit, times, caller identity), tiffin-restaurants (staff view, refused accept), tiffin-common (fixed reasons), tiffin-customer-app (waiting, result, charge status), tiffin-console (support view and accept; not in the budget). Carried to the Tech Lead at grounding: store, broker and timestamp (ASM-04, ASM-06, ASM-11) and, in one reading, the console and pause control (ASM-13) and caller identity (ASM-15).

## questions

Round 4 asked none (cap 15). Both findings are author fixes that need no PM decision. Q1 to Q9 stay answered; Q1 to Q9 were answered for the owner (`acting`) and the owner confirms them in the decision packet. Q9 is a scope-change root, already folded as PDC-20.

## eval

### Candidate 1

Material FAILs: R16. Critical: none. Should-fix: V4. Handover: no. Lint: prd_lint PASS.

Round 3 re-check: R7, R12 and V5 now PASS (ASM-15 with PDC-20; REQ-13, REQ-17 and nfr carry the Security Engineer's conditions; JRN-05 in the CAP-03 row). R8, R13, V3, H1 still hold.

Findings:
- R16: the 30-minute paused alert (REQ-13, nfr Observability and Operations) has no message or wording rule telling Operations what happened and what to do.
- V4 (should-fix): REQ-07 shows "placed time plus 8 minutes" as the time they will know by, while the decline may run up to 1 minute later (REQ-04, nfr Performance), so a customer can see a passed time.

Recommendation (revise candidate 1):
1. Candidate 1 is handover no: R16 FAIL (material), V4 should-fix; the round 3 findings are closed.
2. R16: give the alert a message (or say it carries MSG-11's words) naming who gets it, that the decline has been paused 30 minutes, how many orders are past the limit, and how to resume.
3. V4: make the promised time and the check interval agree (promise the limit plus the check interval, or MSG-01 says "about"), so no passed time is shown.

## manifest

```json
{
  "id": "INIT-TIF-012",
  "round": 4,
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
    },
    {
      "round": 2,
      "action": "revise",
      "failed": [
        "R7",
        "R8",
        "R12",
        "R13",
        "R16",
        "V3",
        "V4",
        "H1"
      ]
    },
    {
      "round": 3,
      "action": "revise",
      "failed": [
        "R7",
        "R12",
        "V5"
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
          "verdict": "PASS",
          "quote": "nfr Security: \"a trusted caller identity and role ... refused by default when missing or forged ... carried to grounding as ASM-15\"; REQ-13 \"every pause and resume is recorded with who, when and the previous state; an alert is raised when the decline has stayed paused for 30 minutes\"; REQ-17 \"no second approver is needed\"",
          "material": true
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
          "verdict": "PASS",
          "quote": "ASM-09 prose \"10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour\" matches the outline's; ASM-10 dependent REQ-07 in table and manifest; kills_shape true on ASM-04, 06, 11, 13 with default_if_false reshape or budget reopened; ASM-13 asked as Q7 and carried; ASM-14 asked as Q8"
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
          "verdict": "PASS",
          "quote": "ASM-15 \"a trusted caller identity and role ... can be added within the 4 repos and 1 wave\", kills_shape true, carried to the Tech Lead with ASM-13; PDC-20; seams \"Caller identity ... must exist before release\"",
          "material": true
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: Support tiffin-console \"assumed to need no change beyond the 4 repos (ASM-13)\"; Operations \"its home is not yet known\" (ASM-13)"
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
          "quote": "REQ-13 \"an alert is raised when the decline has stayed paused for 30 minutes\" and nfr Operations \"an alert tells them\": the alert is something Operations meet, but no MSG-* or wording rule says what it tells them or what to do next (MSG-11 is the paused view, not the alert)"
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
          "verdict": "PASS",
          "quote": "REQ-04 \"the next check, which runs at least once a minute (a guess, ASM-09)\"; success-measure \"unrepresentative when fewer than 200 orders ... or an outage of more than 1 hour\"; \"20 in 100 orders placed in a week (a fifth, a guess)\"; \"if needed\" appears only inside MSG wording rules, not in an observable-result bound",
          "severity": "none"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "REQ-07 shows \"the time they will know by (placed time plus 8 minutes)\" while nfr Performance applies the decline \"within 1 minute of the limit passing\" and REQ-04 checks \"at least once a minute\": for up to a minute the customer sees a promised time that has passed, the case REQ-14 forbids when paused"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "capabilities CAP-03 row lists \"JRN-01, JRN-02, JRN-03, JRN-05\", matching JRN-05 and the manifest; every cited id exists (prd_lint PASS)"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival: red_team is null, the next step is revise"
        },
        "H1": {
          "verdict": "PASS",
          "quote": "assumptions ASM-04, 06, 11, 13 kills_shape true agree with default_if_false \"reshape\" or \"budget is reopened\"; counted_by actor = support contacts about an unanswered order; exposures and data_flows hold (PDC-05, PDC-06)",
          "severity": "none"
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
        "text": "candidate 1 is handover no: R16 FAILs (material); V4 should-fix; R7, R12, V5 now pass and R8, R13, V3, H1 hold",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "R16: the 30-minute paused alert (REQ-13, nfr Operations) has no message or wording rule; add an MSG for Operations that says the decline has been paused 30 minutes, how many orders are past the limit, and that they can resume it",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "V4: REQ-07 promises placed time plus 8 minutes but REQ-04 and nfr Performance allow the decline up to 1 minute later; word the promised time or MSG-01 so the customer is not shown a passed time (as REQ-14 already forbids when paused)",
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
      "commit": "14816c4d33eee818442348965ddc07e8e8d24ece",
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
      "what": "candidate 1 not signed; round 5 is the last before the cap",
      "effect": "if R16 or V4 remain, the escalation question is asked"
    },
    {
      "source": "release-ops",
      "what": "baseline, prepaid share and refund path still open (MAN-2682)",
      "effect": "success numbers stay guesses"
    },
    {
      "source": "security",
      "what": "Security Engineer answered ASM-14 with conditions (MAN-2696); no written security rules exist in tiffin-meta",
      "effect": "identity is critical for release; REQ-12 and REQ-17 are untestable until built"
    },
    {
      "source": "outline",
      "what": "the outline is not signed yet",
      "effect": "the report may change if the outline does"
    }
  ]
}
```
