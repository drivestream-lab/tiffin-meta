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

# Readiness report — INIT-TIF-002

## impact
One job for one person: a customer learns soon after ordering whether their restaurant will make the food. Candidate 1 (remind-and-inform, 3 repos, 2 waves) is the only candidate. It is handover **no**: one Critical consistency finding and two should-fix findings. All three are editorial; none needs a new product decision.

## grounding
Catalogue seams only (no as-built code read): tiffin-orders, tiffin-restaurants and tiffin-customer-app are in `config/service-catalog-drivestream-lab.yaml`; tiffin-console is named as unchanged, tiffin-common as untouched. Who might care: restaurant staff (reminder), customers (waiting state), support staff (fallback at 13 minutes, console unchanged), the product team (timing record).

## questions
Round 1, five questions, all answered (`answered-by: acting`, the Product Lead); the log is `docs/readiness/INIT-TIF-002/questions.md`.
- Q1 (ASM-07, kill assumption): A, accepted risk, shown false by the kill number (more than 5% of dinner-peak orders unanswered 13 minutes after placement, at 4 weeks).
- Q2 (ASM-12, Legal Adviser's conditional view): A, open; the PM brings cleared advice to the decision packet. Retention end, privacy-notice check and no-promised-time wording stay launch conditions.
- Q3 (ASM-01, ASM-02, ASM-10, the support lead's counts): A, open; the PM brings the counts to the decision packet; the problem stays assumed and the figures provisional until then.
- Q4 (ASM-05, ASM-06, ASM-08, ASM-09, ASM-11, code facts): A, carried to grounding, checked by the Tech Lead; if false the budget, shared order status or timing data change.
- Q5 (ASM-03, ASM-04): A, accepted risk, shown false by a dated trigger or by the support lead's counts or release data.
None is a root answer, so none reshapes the candidate; revise folds all three. The three non-blocking open questions OPQ-01, OPQ-02 and OPQ-03 and the remaining low-stakes assumptions are put to the PM at the promote question.

## eval
### Candidate 1
**R1 to R18 and R7a, R7b**
| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "within a short, stated time after ordering, a customer is told whether the restaurant will make their food, dinner peak included"; why-now "No dated trigger (outline Q2). Support already cannot keep up at dinner time"; budget "3 repos, 2 waves" |
| R2 | PASS | capabilities: CAP-01..CAP-03 each carry REQs; REQ-01 to REQ-12 each cite a CAP |
| R3 | PASS | REQ-05: "the customer sees the yes ... within 30 seconds of the answer" / live |
| R4 | PASS | REQ-08 "an order is still unanswered 13 minutes after placement"; negative-paths REQ-08 waiting "13 minutes with no answer" |
| R5 | PASS | actors: Customer, Restaurant staff, Support staff, Product team, Couriers "not affected" |
| R6 | PASS | CTR-01 tiffin-orders -> tiffin-restaurants; CTR-02 tiffin-orders -> tiffin-customer-app, each with errors |
| R7 | PASS | nfr lists Security, Reliability, Performance, Observability, Privacy, Migration "n/a", Rollback, Operations, Untrusted input |
| R7a | PASS | nfr Untrusted input: "none — phase 1 adds no free text that users or other systems supply" |
| R7b | PASS | nfr Privacy: "the order timing is data kept beyond the request ... Kept for the 4-week measurement plus a reporting window"; data_flows PDC-08 |
| R8 | PASS | assumptions ASM-01 to ASM-12 each with evidence, dependent REQs, default if false, confirm-by, status; ASM-07 "kill assumption"; Q1, Q2, Q3 settle how each closes |
| R9 | PASS | open-questions OPQ-01, OPQ-02, OPQ-03 each with owner, blocking, required by, default |
| R10 | PASS | non-goals "Adjacent live PRDs: none. Discovered surface: none." |
| R11 | PASS | REQ-02 "the restaurant's tablet shows one reminder for that order" states an outcome, no layout or route |
| R12 | PASS | actors: "Support staff — can already accept or cancel an order ... unchanged in phase 1"; non-goals Later "support queue of unanswered orders in the console" |
| R13 | PASS | seams: tiffin-customer-app, tiffin-restaurants, tiffin-orders, tiffin-console all in the catalogue |
| R14 | PASS | JRN-03 steps 1 to 5 from "The customer places an order (STA-01)" to "the customer sees the answer (MSG-02 or MSG-03)" |
| R15 | PASS | success-measure "at least 90% of dinner-peak (18:00 to 21:00) orders receive a yes or no within 5 minutes ... over the 4 weeks"; Kill "more than 5% ... still unanswered 10 minutes after the reminder"; Guardrail (a) and (b) |
| R16 | PASS | MSG-01 to MSG-08 each say what happened and what to do next, e.g. MSG-05 "Please contact support and we'll help." |
| R17 | PASS | states STA-01 to STA-05 with mover; lifecycle "create in; change out; retire out; dependency lost out" |
| R18 | PASS | constraints "3 repos, 2 waves"; SCP-01 and SCP-02 served by CAP-01 to CAP-03; Later items carried word for word |

**V1 to V6, H1**

| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ-01 to REQ-12 state outcomes; MSG-01 to MSG-08 give wording, no component or layout |
| V2 | PASS | summary "Adjacent PRDs: none." docs/prd holds no live PRD |
| V3 | FAIL (should-fix) | REQ-03 observable result "no reminder is shown (or no second reminder)" — an either/or in the result cell |
| V4 | FAIL (critical) | nfr Operations "support staff are told reminders exist so they can read the late marker" vs constraints "tiffin-console is not changed" and CTR-02 (the marker goes to tiffin-customer-app only) |
| V5 | FAIL (should-fix) | job "Shapes considered (outline, Q5)" and "Problem evidence (outline Q1)" cite a walk-time paper in prose |
| V6 | N/A | red_team: null — no rival drafted yet |
| H1 | PASS | manifest data_flows "order timing ... legitimate-interest" = prose PDC-08 and nfr Privacy; success.counted_by "actor" = restaurant staff or support giving the yes or no; states STA-01 to STA-05 as defined |

Material FAILs: 0. Critical: 1 (V4). Lint: `prd_lint.py` PASS. Handover: **no**.

Comparison: one candidate only, nothing to compare.

Recommendation: **revise** candidate 1.
1. Candidate 1 is handover no: V4 FAIL (critical). Remove the claim in nfr Operations that support can read the late marker, or say how support learns of it without changing tiffin-console (which would be discovered surface, to be cut, later or brought in by the PM).
2. Candidate 1 V3 and V5 should-fixes: rewrite the REQ-03 result as one outcome, and drop "outline, Q5" style citations from prose.
After the revise, readiness runs again on the revised candidate; the red team follows only when it is handover yes.

## manifest
```json
{
  "id": "INIT-TIF-002",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-002/1.md",
    "docs/outline/INIT-TIF-002.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-002/1.md",
      "commit": "27eb6e273f53",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-002.md",
      "commit": "54b72ea11ddae6fbb4f5eef79d26877291b4d31a",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "outline",
      "what": "the outline is not signed or on the integration branch yet",
      "effect": "the carried decisions may change if the outline does; readiness would need re-running"
    },
    {
      "source": "prd-candidate",
      "what": "candidate 1 is not signed yet and is handover no",
      "effect": "a revise changes it before promote"
    },
    {
      "source": "assumption",
      "ref": "ASM-07",
      "what": "accepted risk: for up to 4 weeks dinner-peak customers may wait unanswered and support load may not fall",
      "effect": "shown false by the kill number"
    }
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"within a short, stated time after ordering, a customer is told whether the restaurant will make their food, dinner peak included\"; why-now \"No dated trigger (outline Q2). Support already cannot keep up at dinner time\"; budget \"3 repos, 2 waves\"",
          "material": true
        },
        "R2": {
          "verdict": "PASS",
          "quote": "capabilities: CAP-01..CAP-03 each carry REQs; REQ-01 to REQ-12 each cite a CAP",
          "material": true
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-05: \"the customer sees the yes ... within 30 seconds of the answer\" | live",
          "material": true
        },
        "R4": {
          "verdict": "PASS",
          "quote": "REQ-08 \"an order is still unanswered 13 minutes after placement\"; negative-paths REQ-08 waiting \"13 minutes with no answer\"",
          "material": true
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support staff, Product team, Couriers \"not affected\"",
          "material": true
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders -> tiffin-restaurants; CTR-02 tiffin-orders -> tiffin-customer-app, each with errors",
          "material": true
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr lists Security, Reliability, Performance, Observability, Privacy, Migration \"n/a\", Rollback, Operations, Untrusted input",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Untrusted input: \"none \u2014 phase 1 adds no free text that users or other systems supply\"",
          "material": true
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "nfr Privacy: \"the order timing is data kept beyond the request ... Kept for the 4-week measurement plus a reporting window\"; data_flows PDC-08",
          "material": true
        },
        "R8": {
          "verdict": "PASS",
          "quote": "assumptions ASM-01 to ASM-12 each with evidence, dependent REQs, default if false, confirm-by, status; ASM-07 \"kill assumption\"; Q1, Q2, Q3 settle how each closes",
          "material": true
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions OPQ-01, OPQ-02, OPQ-03 each with owner, blocking, required by, default",
          "material": true
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals \"Adjacent live PRDs: none. Discovered surface: none.\"",
          "material": true
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-02 \"the restaurant's tablet shows one reminder for that order\" states an outcome, no layout or route",
          "material": true
        },
        "R12": {
          "verdict": "PASS",
          "quote": "actors: \"Support staff \u2014 can already accept or cancel an order ... unchanged in phase 1\"; non-goals Later \"support queue of unanswered orders in the console\"",
          "material": true
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-customer-app, tiffin-restaurants, tiffin-orders, tiffin-console all in the catalogue"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-03 steps 1 to 5 from \"The customer places an order (STA-01)\" to \"the customer sees the answer (MSG-02 or MSG-03)\"",
          "material": true
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure \"at least 90% of dinner-peak (18:00 to 21:00) orders receive a yes or no within 5 minutes ... over the 4 weeks\"; Kill \"more than 5% ... still unanswered 10 minutes after the reminder\"; Guardrail (a) and (b)",
          "material": true
        },
        "R16": {
          "verdict": "PASS",
          "quote": "MSG-01 to MSG-08 each say what happened and what to do next, e.g. MSG-05 \"Please contact support and we'll help.\"",
          "material": true
        },
        "R17": {
          "verdict": "PASS",
          "quote": "states STA-01 to STA-05 with mover; lifecycle \"create in; change out; retire out; dependency lost out\"",
          "material": true
        },
        "R18": {
          "verdict": "PASS",
          "quote": "constraints \"3 repos, 2 waves\"; SCP-01 and SCP-02 served by CAP-01 to CAP-03; Later items carried word for word",
          "material": true
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ-01 to REQ-12 state outcomes; MSG-01 to MSG-08 give wording, no component or layout",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "summary \"Adjacent PRDs: none.\" docs/prd holds no live PRD",
          "severity": "none"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "REQ-03 observable result \"no reminder is shown (or no second reminder)\" \u2014 an either/or in the result cell"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "nfr Operations \"support staff are told reminders exist so they can read the late marker\" vs constraints \"tiffin-console is not changed\" and CTR-02 (the marker goes to tiffin-customer-app only)"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "job \"Shapes considered (outline, Q5)\" and \"Problem evidence (outline Q1)\" cite a walk-time paper in prose"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "red_team: null \u2014 no rival drafted yet"
        },
        "H1": {
          "verdict": "PASS",
          "quote": "manifest data_flows \"order timing ... legitimate-interest\" = prose PDC-08 and nfr Privacy; success.counted_by \"actor\" = restaurant staff or support giving the yes or no; states STA-01 to STA-05 as defined",
          "severity": "none"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [],
      "data_checks": [
        {
          "data": "order timing: placed, reminder sent, answered, and who answered (restaurant or support)",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-08",
          "quote": "nfr Privacy: \"Who can see it: support staff and the product team ... Basis: legitimate interest\""
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "STA-01 placed: \"the customer ordered; no yes or no yet\" used in JRN-01"
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "STA-02 accepted: \"the yes\" used in REQ-05"
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "STA-03 rejected: \"the no\" used in REQ-06"
        },
        {
          "id": "STA-04",
          "holds": true,
          "prose_id": "STA-04",
          "quote": "STA-04 cancelled-by-support used in REQ-06 and JRN-03"
        },
        {
          "id": "STA-05",
          "holds": true,
          "prose_id": "STA-05",
          "quote": "STA-05 unanswered-late: \"a time marker ... not a new order status\" used in REQ-07"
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
        "text": "candidate 1 is handover no: V4 FAIL (critical), nfr Operations says support reads the late marker while constraints leave tiffin-console unchanged and CTR-02 sends the marker only to tiffin-customer-app",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "candidate 1 V3 FAIL: REQ-03 result \"no reminder is shown (or no second reminder)\" is an either/or; V5 FAIL: prose cites \"outline, Q5\"",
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
