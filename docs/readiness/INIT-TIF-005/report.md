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

# Readiness report — INIT-TIF-005

## impact

Candidate 1 touches tiffin-orders (deadline, refusal, decision record), tiffin-customer-app (status, overdue message) and tiffin-console (waiting-orders view, wave 2). The restaurant tablet is not touched. The budget stays 3 repos, 2 waves.

## grounding

Catalogue seams only: orders (owns state, deadline, refusal), customer app, console, restaurants (the tablet, untouched). Carried to `/ground-prd`: the timer, retry and durable storage (ASM-17), the console count (ASM-01), whether payment is taken at placement (ASM-07), the tablet's refusal text (ASM-14).

## questions

Round 2 asks nothing new. Every finding below corrects the PRD to its own settled decisions (Q3 put restaurant sight in Later; Q2 settled who sees the refused accept), so it is a revise, not a question. Round 1's Q1 to Q11 stand, all answered by the Product Lead acting (`docs/readiness/INIT-TIF-005/questions.md`); they go to the owner's decision packet after promote. OPQ-06 stays, non-blocking, default A, put at the promote step. ASM-05 is refuted and replaced by PDC-15 and ASM-17 (Q6); the kill assumptions in the manifest are ASM-02, ASM-11, ASM-15, and the summary agrees. ASM-17 (timer, retry, durable records inside one repo) is not a kill assumption in the manifest; if it fails the answer is a budget change, which grounding must settle before any wave starts.

## eval

### Candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "every new order reaches a clear accepted-or-declined answer within 5 minutes"; constraints: "3 repos, 2 waves"; problem evidence "assumed" as the outline had it |
| R2 | PASS | CAP-01..CAP-05 each list REQs; REQ-01..REQ-14 each cite a CAP |
| R3 | PASS | REQ-01: "the order becomes declined (the existing cancelled outcome) with source \"deadline\" and the time recorded", evidence live |
| R4 | PASS | negative-paths CAP-01 waiting: "waiting is shown as such and ends at 5 minutes"; CAP-04 overdue decision REQ-14 |
| R5 | PASS | actors: customer, restaurant staff, support staff, orders service; REQ-05 refuses a late accept whoever sends it; REQ-11 support acts |
| R6 | PASS | CTR-01 tiffin-orders to tiffin-customer-app; CTR-02 tiffin-orders to tiffin-console; "no new boundary with tiffin-restaurants is drawn" |
| R7 | PASS | nfr: Security, Reliability, Performance, Observability, Privacy, Migration (OPQ-06), Rollback, Operations all specified |
| R7a | PASS | nfr Untrusted input: "none new is rendered, stored or forwarded" |
| R7b | PASS | nfr Data flows: "D1, who decided and when ... D2, a refused accept on a declined order and its time (REQ-06)" |
| R8 | PASS | ASM-05 "the order service can record a timed outcome without touching the tablet" carried word for word, status refuted, replaced by PDC-15 and ASM-17; ASM-02, ASM-11, ASM-15 are the kill assumptions |
| R9 | PASS | OPQ-06 carries owner PM, blocking no, required-by spec, default A |
| R10 | PASS | non-goals: "changes to the restaurant tablet: outside the 3-repo budget"; "Adjacent live PRD lines: none" |
| R11 | PASS | REQ text states conditions and observable results; no control, route or storage |
| R12 | PASS | nfr Migration: "Orders already waiting at that moment: OPQ-06 (default: each gets a fresh 5-minute deadline counted from switch-on, none is declined at once)" |
| R13 | PASS | seams: tiffin-orders, tiffin-customer-app, tiffin-console, tiffin-restaurants (untouched) as catalogue services |
| R14 | PASS | JRN-01..JRN-05 numbered steps ending in what the actor sees (MSG-02, MSG-03, MSG-05, MSG-09) |
| R15 | PASS | success-measure: "Both must hold: (a) alone is true by construction ... (b) is the part that can fail"; counted_by actor; guardrail 5 points |
| R16 | PASS | REQ-14: "the customer sees MSG-09 (still working on it, you will hear shortly)"; MSG-01..MSG-09 each say what happened and what to do next |
| R17 | PASS | STA-03 declined: "the existing cancelled outcome, called \"declined\""; REQ-05 "an accept is attempted on a declined order"; JRN-05 uses STA-01 for an overdue order |
| R18 | PASS | CAP-01..CAP-05 serve SCP-01..SCP-03; discovered surface decided through PDC-13, PDC-14 and OPQ-06; Later items worded |

| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ text is behaviour; MSG rows give wording rules, no component or layout |
| V2 | PASS | adjacent: [] and docs/prd/ holds no live PRD |
| V3 | FAIL (should-fix) | REQ-14 result: "you will hear shortly" and MSG-09 "will hear shortly" promise an answer with no duration, while REQ-03 retries "until it is applied" |
| V4 | FAIL (critical) | nfr Data flows D1: "visible to support and the restaurant" vs non-goals Later: restaurant sight of "declined at deadline" needs a 4th repo (PDC-13), and the tablet is untouched |
| V5 | PASS | every cited CAP, REQ, CTR, OPQ, ASM, PDC, STA, MSG and JRN id exists in the candidate; OPQ-01..05 are not cited |
| V6 | N/A | no red-team rival in this round |
| H1 | FAIL (critical) | manifest data_flows[0] who_can_see "support and the restaurant" vs PDC-13 and Later (restaurant sight of the decision source is not built); manifest ids.states STA-03 mover "the restaurant, the deadline, support or the customer" vs prose STA-03 mover "the restaurant, the deadline or support" |

Material FAILs: 0. Critical: 2 (V4, H1). Should-fix: 1 (V3). Lint: `prd_lint.py` PASS. Handover: **no**.

Fixed since round 1: R12 (OPQ-06 and its default), R16 (REQ-14, MSG-09, JRN-05), R17 (STA-03 is the cancelled outcome with a source), summary and manifest agree on the kill assumptions, the support-not-told flow reads "counted only".

Recommendation: revise candidate 1 (`/write-prd` revise); no question needed:
1. candidate 1 H1 and V4 FAIL: data_flows D1 says the restaurant can see who decided, but PDC-13 and the Later list leave restaurant sight unbuilt. Change D1 and the PDC-06 prose to who_can_see support (console, wave 2); the restaurant's only sight is the MSG-05 refusal.
2. candidate 1 H1 FAIL: the STA-03 mover differs between manifest and prose; make both the same.
3. candidate 1 V3 should-fix: put a duration in REQ-14 and MSG-09 in place of "shortly" (or an OPQ with a default), and say what happens when the REQ-03 retry has not applied the decision by then.

## manifest

```json
{
  "id": "INIT-TIF-005",
  "round": 2,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R12",
        "R16",
        "R17",
        "V4",
        "H1"
      ]
    }
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-005/1.md",
    "docs/outline/INIT-TIF-005.md",
    "docs/readiness/INIT-TIF-005/questions.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"every new order reaches a clear accepted-or-declined answer within 5 minutes\"; constraints: \"3 repos, 2 waves\"; problem evidence \"assumed\" as the outline had it"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each list REQs; REQ-01..REQ-14 each cite a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"the order becomes declined (the existing cancelled outcome) with source \\\"deadline\\\" and the time recorded\", evidence live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative-paths CAP-01 waiting: \"waiting is shown as such and ends at 5 minutes\"; CAP-04 overdue decision REQ-14"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: customer, restaurant staff, support staff, orders service; REQ-05 refuses a late accept whoever sends it; REQ-11 support acts"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders to tiffin-customer-app; CTR-02 tiffin-orders to tiffin-console; \"no new boundary with tiffin-restaurants is drawn\""
        },
        "R7": {
          "verdict": "PASS",
          "material": true,
          "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration (OPQ-06), Rollback, Operations all specified"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Untrusted input: \"none new is rendered, stored or forwarded\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "nfr Data flows: \"D1, who decided and when ... D2, a refused accept on a declined order and its time (REQ-06)\""
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-05 \"the order service can record a timed outcome without touching the tablet\" carried word for word, status refuted, replaced by PDC-15 and ASM-17; ASM-02, ASM-11, ASM-15 are the kill assumptions"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-06 carries owner PM, blocking no, required-by spec, default A"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"changes to the restaurant tablet: outside the 3-repo budget\"; \"Adjacent live PRD lines: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ text states conditions and observable results; no control, route or storage"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "nfr Migration: \"Orders already waiting at that moment: OPQ-06 (default: each gets a fresh 5-minute deadline counted from switch-on, none is declined at once)\""
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-customer-app, tiffin-console, tiffin-restaurants (untouched) as catalogue services"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 numbered steps ending in what the actor sees (MSG-02, MSG-03, MSG-05, MSG-09)"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: \"Both must hold: (a) alone is true by construction ... (b) is the part that can fail\"; counted_by actor; guardrail 5 points"
        },
        "R16": {
          "verdict": "PASS",
          "quote": "REQ-14: \"the customer sees MSG-09 (still working on it, you will hear shortly)\"; MSG-01..MSG-09 each say what happened and what to do next"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-03 declined: \"the existing cancelled outcome, called \\\"declined\\\"\"; REQ-05 \"an accept is attempted on a declined order\"; JRN-05 uses STA-01 for an overdue order"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 serve SCP-01..SCP-03; discovered surface decided through PDC-13, PDC-14 and OPQ-06; Later items worded"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ text is behaviour; MSG rows give wording rules, no component or layout"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: [] and docs/prd/ holds no live PRD"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "REQ-14 result: \"you will hear shortly\" and MSG-09 \"will hear shortly\" promise an answer with no duration, while REQ-03 retries \"until it is applied\""
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "nfr Data flows D1: \"visible to support and the restaurant\" vs non-goals Later: restaurant sight of \"declined at deadline\" needs a 4th repo (PDC-13), and the tablet is untouched"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "every cited CAP, REQ, CTR, OPQ, ASM, PDC, STA, MSG and JRN id exists in the candidate; OPQ-01..05 are not cited"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival in this round"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "manifest data_flows[0] who_can_see \"support and the restaurant\" vs PDC-13 and Later (restaurant sight of the decision source is not built); manifest ids.states STA-03 mover \"the restaurant, the deadline, support or the customer\" vs prose STA-03 mover \"the restaurant, the deadline or support\""
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the customer sees a decline the restaurant never entered (neutral wording, no cause)",
          "holds": true,
          "prose_id": "MSG-03",
          "quote": "MSG-03: \"This order could not be accepted.\" No cause."
        },
        {
          "what": "restaurant staff find an order decided without them",
          "holds": true,
          "prose_id": "JRN-03",
          "quote": "JRN-03: Restaurant staff see an order on the tablet that was declined at the deadline ... MSG-05"
        }
      ],
      "data_checks": [
        {
          "data": "who decided the order (restaurant, deadline, support) and when",
          "to": "server-store",
          "holds": false,
          "prose_id": "PDC-13",
          "quote": "PDC-13: restaurant sight of \"declined at deadline\" is Later; D1 says visible to support and the restaurant, but nothing in the shape shows it to the restaurant"
        },
        {
          "data": "a refused accept on a declined order and its time",
          "to": "server-store",
          "holds": true,
          "prose_id": "REQ-06",
          "quote": "REQ-06: recorded against the order, naming no person; support does not see it and the restaurant is not shown it"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "STA-01 waiting: the order was placed and nobody has answered; JRN-01, JRN-05 and REQ-07 use it so"
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "STA-02 accepted: the restaurant, or support, said yes; REQ-02 and REQ-11 use it so"
        },
        {
          "id": "STA-03",
          "holds": false,
          "prose_id": "STA-03",
          "quote": "prose mover \"the restaurant, the deadline or support\" while the manifest mover adds \"the customer\"; the meaning already lists a customer source"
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
        "text": "candidate 1 H1 and V4 FAIL: data_flows D1 says the restaurant can see who decided, but PDC-13 and the Later list leave restaurant sight unbuilt",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "candidate 1 H1 FAIL: STA-03 mover in the manifest includes the customer, the prose table does not",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "candidate 1 V3 should-fix: REQ-14 and MSG-09 say \"shortly\" with no duration while REQ-03 retries with no bound",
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
      "path": "docs/prd/INIT-TIF-005/1.md",
      "commit": "6ce2d92182546326da7495e212ca2d4e122712e7",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-005.md",
      "commit": "921e958aa3cbdb05b7429f7003a242f4f3299b50",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "outline",
      "what": "the outline is unsigned (it passed its check but is not on the integration branch)",
      "effect": "this readiness may change if the outline does"
    },
    {
      "source": "prd-candidate",
      "what": "candidate 1 passed its check but is not signed",
      "effect": "answers fold at revise"
    }
  ]
}
```
