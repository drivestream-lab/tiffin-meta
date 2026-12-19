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

Candidate 1 changes order status handling in tiffin-orders, the shared reason vocabulary in tiffin-common, the order list in tiffin-restaurants and the order view in tiffin-customer-app. The catalogue also lists tiffin-console, where support accepts and cancels orders, and the pause control has no home yet (ASM-13, carried to the Tech Lead). The Security Engineer found tiffin-orders has no caller identity today, which the customer-only read (REQ-12) and the Operations-only pause (REQ-17) need (ASM-15, new). No live PRD is adjacent. Catalogue seams only; as-built mapping is grounding's.

## grounding

Catalogue: tiffin-orders (limit, auto-decline, audit, times, caller identity), tiffin-restaurants (staff view, refused accept), tiffin-common (fixed reasons), tiffin-customer-app (waiting, result, charge status), tiffin-console (support view and accept; not in the budget). Carried to the Tech Lead at grounding: store, broker and timestamp (ASM-04, ASM-06, ASM-11), whether the console and pause control need change (ASM-13, Q7) and whether a trusted caller identity fits the 4 repos and 1 wave (ASM-15, Q9). ASM-13 and ASM-15 overlap and are checked in one reading of the code.

## questions

Round 3 asked three (cap 15): Q7 (ASM-13, carried to grounding), Q8 (ASM-14, confirmed by the Security Engineer with four conditions) and Q9 (caller identity: carry as ASM-15). All answered by the Product Lead on the owner's behalf (`acting`); Q9 is a scope-change root and is left for the owner in the decision packet. Q1 to Q6 stay answered.

## eval

### Candidate 1

Material FAILs: R7, R12. Critical: none. Should-fix: V5. Handover: no. Lint: prd_lint PASS.

Round 2 re-check: R8, R13, R16, V3, V4, H1 now PASS (MSG-01 for nothing-captured orders only, REQ-16 and MSG-12 for captured or unknown, MSG-11 names resume, kills_shape true on ASM-04, 06, 11, 13, ASM-09 and ASM-10 aligned, check interval and thresholds defined, support-contact count in Observability).

Findings:
- R12: REQ-12 and REQ-17 need a caller identity that does not exist in tiffin-orders (MAN-2696); the PRD has no assumption, requirement or Later line for it.
- R7: conditions 2 to 4 of the Security Engineer's answer (Q8) are not yet in REQ-13, REQ-17 or nfr.
- V5 (should-fix): the CAP-03 row omits JRN-05.

Recommendation (revise candidate 1):
1. Candidate 1 is handover no: R7 and R12 FAIL (material), V5 should-fix.
2. R12: add ASM-15 (Q9) carried to the Tech Lead, kills_shape true, overlapping ASM-13; identity must exist before release.
3. R7: write the Security Engineer's conditions 2 to 4 into REQ-13, REQ-17 and nfr; close ASM-14 as confirmed (Q8).
4. Write Q7's answer into ASM-13 (likely reason it holds, the pause control's home found first, a false answer is a reshape the owner decides) and add JRN-05 to CAP-03.

## manifest

```json
{
  "id": "INIT-TIF-012",
  "round": 3,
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
          "quote": "nfr Security: \"Only Operations may pause and resume the automatic decline ... carried as ASM-14\" and REQ-17 state who, but the Security Engineer's answer (MAN-2696, Q8) adds a named Operations role, an audit record of every pause and resume and an alert after 30 minutes paused, none of which is in REQ-13, REQ-17 or nfr Observability; nfr Security says \"only the customer who placed an order can read its answer (REQ-12)\" with no statement of how the service knows the caller",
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
          "verdict": "FAIL",
          "quote": "REQ-12 \"Nothing about the order is shown\" to anyone but the customer and REQ-17 \"Anyone other than Operations tries to pause\" need the service to know the caller; the Security Engineer (MAN-2696) says tiffin-orders has no caller identity or role check today, and the PRD has no REQ, assumption, Won't or Later for it (discovered surface, decided in Q9)",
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
          "verdict": "PASS",
          "quote": "REQ-07/MSG-01 shown only \"nothing is captured\"; REQ-16/MSG-12 \"gives no time\" for captured or unknown orders; MSG-11 \"they can resume it\"; MSG-13 \"only Operations can pause or resume ... nothing was changed\""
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
          "verdict": "PASS",
          "quote": "REQ-07 shown to nothing-captured orders; REQ-02/REQ-16 captured or unknown orders get MSG-12 and no time; nfr Observability lists \"support contacts about an unanswered order (per 100 orders)\"",
          "severity": "none"
        },
        "V5": {
          "verdict": "FAIL",
          "quote": "capabilities table CAP-03 lists \"JRN-01, JRN-02, JRN-03\" but JRN-05 cites CAP-03 and the manifest CAP-03 lists JRN-05; every cited id exists (prd_lint PASS)",
          "severity": "should-fix"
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
        "text": "candidate 1 is handover no: R7 and R12 FAIL (material) and V5 should-fix; R8, R13, R16, V3, V4 and H1 pass after the round 2 revise",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "R12: REQ-12 and REQ-17 need a caller identity tiffin-orders does not have today (Security Engineer, MAN-2696); Q9 decides it as a kill assumption ASM-15 carried to grounding, which the revise writes with its decision",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "R7: the Security Engineer's conditions 2 to 4 (named Operations role, audit record of every pause and resume, alert after 30 minutes paused, no second approver) answered in Q8 are not yet in REQ-13, REQ-17 or nfr; ASM-14 closes as confirmed",
        "candidate": 1
      },
      {
        "id": "4",
        "text": "ASM-13 answered in Q7 (carried to grounding, a false answer is a reshape the owner decides) is written into the PRD; V5: the CAP-03 row omits JRN-05",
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
      "commit": "828d547346ba0618c6edade8667c7a425c18d01d",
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
      "what": "candidate 1 not signed; the revise folds Q7, Q8 and Q9",
      "effect": "assumptions ASM-13 to ASM-15, REQ-13, REQ-17 and nfr change"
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
