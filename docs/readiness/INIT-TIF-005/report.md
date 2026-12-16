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

# Readiness report — INIT-TIF-005

## impact

Candidate 1 touches tiffin-orders (deadline, refusal, decision record), tiffin-customer-app (status) and tiffin-console (waiting-orders view, wave 2). Nothing in the restaurant tablet repo changes. The Tech Lead's reading (Q5, Q7) shows tiffin-orders has no declined state, no timer, no source or time on an outcome, no retry and only in-memory storage; the answers keep the budget at 3 repos and 2 waves.

## grounding

Catalogue seams only: orders (owns state, deadline, refusal), customer app, console, restaurants (the tablet, untouched). No as-built mapping here; the carried code facts go to `/ground-prd`: the deadline timer and persistence for REQ-03 (ASM-05's replacement), durable storage for refused-accept records, whether payment is taken at placement (ASM-07), the tablet's refusal text (ASM-14), callers outside the repos.

## questions

Eleven questions, all answered by the Product Lead acting (`answered-by: acting`), so the decision packet puts them to the owner: Q1 OPQ-01 → A record each refused late accept; Q2 OPQ-02 → A counted only; Q3 OPQ-03 → B later; Q4 OPQ-04 → B later; Q5 ASM-05 refuted (tablet repo does not return; no declined state, timer, source or retry); Q6 replaces ASM-05 → A "declined" is the existing cancelled outcome with source and time, 3 repos; Q7 ASM-11 confirmed with conditions (endpoint records attempt, durable storage); Q8 ASM-15 confirmed, count every refused accept whatever the caller; Q9 ASM-07 refund → B support handles by hand, Product Lead opens a refund item before wave 1 ships, Legal Adviser asked on promises about money; Q10 ASM-02 accepted risk, checked at release; Q11 the nine low-stakes assumptions: ASM-01 carried to grounding, ASM-10 carried to the support lead at the gate, ASM-03, 04, 06, 08, 09, 13, 16 accepted as risks checked at release. Full records: `docs/readiness/INIT-TIF-005/questions.md`. ASM-07, ASM-12 and ASM-14 are carried to grounding or the PRD gate.

## eval

### Candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "every new order reaches a clear accepted-or-declined answer within a stated time"; constraints: "3 repos, 2 waves" |
| R2 | PASS | CAP-01..CAP-05 each have REQ-01..REQ-13 citing a CAP |
| R3 | PASS | REQ-01: "the order becomes declined with source \"deadline\" and the time recorded", evidence live |
| R4 | PASS | negative-paths CAP-01 waiting: "waiting is shown as such and ends at 5 minutes" |
| R5 | PASS | actors: customer, restaurant staff, support staff, orders service; REQ-05 refuses restaurant late accept, REQ-11 support acts |
| R6 | PASS | CTR-01 tiffin-orders to tiffin-customer-app; CTR-02 tiffin-orders to tiffin-console; "no new boundary with tiffin-restaurants is drawn" |
| R7 | PASS | nfr areas: security, reliability, performance, observability, privacy, rollback, operations specified; migration n/a |
| R7a | PASS | nfr Untrusted input: "none new is rendered, stored or forwarded" |
| R7b | PASS | nfr Data flows: "D1, who decided and when ... Late accept attempts: OPQ-01" |
| R8 | PASS | ASM-05 "the order service can record a timed outcome without touching the tablet" carried word for word; Q5 refuted it and Q6 (replaces ASM-05) decides the replacement |
| R9 | PASS | OPQ-01..OPQ-04 each carry owner, blocking, required-by and default |
| R10 | PASS | non-goals: "changes to the restaurant tablet: outside the 3-repo budget"; "Adjacent live PRD lines: none" |
| R11 | PASS | REQ text states conditions and observable results, no control, route or storage |
| R12 | FAIL | nfr Migration: "n/a, existing orders have no decision source; the numbers count only orders placed after wave 1" - silent on orders already waiting when wave 1 is switched on |
| R13 | PASS | seams: tiffin-orders, tiffin-customer-app, tiffin-console, tiffin-restaurants as catalogue services |
| R14 | PASS | JRN-01..JRN-04 numbered steps ending in what the actor sees (MSG-02, MSG-03, MSG-05) |
| R15 | PASS | success-measure: "Both must hold: (a) alone is true by construction ... (b) is the part that can fail"; counted_by actor |
| R16 | FAIL | REQ-03: "the order stays visible as overdue (to support, wave 2)" while MSG-01 promises "the time by which they will hear" - the customer gets no message when that time passes with the decision not yet applied |
| R17 | FAIL | REQ-05 "already declined or cancelled" and MSG-05 "declined or cancelled" use a cancelled outcome that no STA-* defines; STA-03 is "declined" |
| R18 | PASS | CAP-01..CAP-05 serve SCP-01..SCP-03; discovered surface decided through OPQ-03 and OPQ-04; later: tablet reminders word for word |

| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ text is behaviour; MSG rows give wording rules, no component or layout |
| V2 | PASS | adjacent: [] and docs/prd/ holds no live PRD |
| V3 | PASS | no weak modal, unbounded speed or escape-hatch word in REQ, negative-path, nfr or success cells; nfr Performance: "No tighter bound is promised" |
| V4 | FAIL (critical) | summary: "The kill assumptions are ASM-05 ... and ASM-11" vs manifest kills_shape true on ASM-02, ASM-05, ASM-11, ASM-15; data_flows[2] who_can_see "support and the restaurant" vs OPQ-02 default "counted only, support not told" |
| V5 | PASS | every cited CAP, REQ, CTR, OPQ, ASM, PDC, STA, MSG and JRN id exists in the candidate |
| V6 | N/A | no red-team rival in this round |
| H1 | FAIL (critical) | manifest data_flows[2] who_can_see "support and the restaurant" vs OPQ-02 (support not told); manifest ids.states STA-03 "declined" vs REQ-05 "declined or cancelled"; summary kill assumptions vs manifest kills_shape |

Material FAILs: 3 (R12, R16, R17). Critical: 2 (V4, H1). Lint: clean. Handover: **no**.

Hardest looks, as the Product Lead asked: OPQ-01 to OPQ-04 all answered (Q1 to Q4); the kill number's ASM-05 is refuted as written and replaced by Q6, ASM-11 is confirmed with two conditions; a paid auto-declined order is handled by support by hand, named in Q9, with a refund item opened before wave 1 ships.

Recommendation: revise candidate 1 (`/write-prd` revise), folding Q1 to Q11:
1. candidate 1 is handover no: R12, R16 and R17 FAIL.
2. candidate 1 H1 and V4 FAIL: summary and manifest disagree on kill assumptions and who sees late attempts.
3. Q3, Q4 and Q6 are answered scope-change decisions not yet folded; Q6 replaces refuted ASM-05.

For the revise: add an overdue message for the customer (an open question of kind user-visible, blocking, per R16), say what happens to orders already waiting at launch (an OPQ with a default), reword REQ-05 and MSG-05 to the one outcome, drop "from the restaurant" in REQ-06 and the kill, correct the summary's kill assumptions to ASM-02, ASM-05, ASM-11, ASM-15 as the manifest has them (ASM-05 and ASM-15 close), name a number for "tiny" in ASM-02's shown_false_by, and carry the refund handler, the Later items and the durable-storage condition.

## manifest

```json
{
  "id": "INIT-TIF-005",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-005/1.md",
    "docs/outline/INIT-TIF-005.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"every new order reaches a clear accepted-or-declined answer within a stated time\"; constraints: \"3 repos, 2 waves\""
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each have REQ-01..REQ-13 citing a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"the order becomes declined with source \\\"deadline\\\" and the time recorded\", evidence live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative-paths CAP-01 waiting: \"waiting is shown as such and ends at 5 minutes\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: customer, restaurant staff, support staff, orders service; REQ-05 refuses restaurant late accept, REQ-11 support acts"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders to tiffin-customer-app; CTR-02 tiffin-orders to tiffin-console; \"no new boundary with tiffin-restaurants is drawn\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr areas: security, reliability, performance, observability, privacy, rollback, operations specified; migration n/a",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Untrusted input: \"none new is rendered, stored or forwarded\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "nfr Data flows: \"D1, who decided and when ... Late accept attempts: OPQ-01\""
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-05 \"the order service can record a timed outcome without touching the tablet\" carried word for word; Q5 refuted it and Q6 (replaces ASM-05) decides the replacement"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01..OPQ-04 each carry owner, blocking, required-by and default"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"changes to the restaurant tablet: outside the 3-repo budget\"; \"Adjacent live PRD lines: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ text states conditions and observable results, no control, route or storage"
        },
        "R12": {
          "verdict": "FAIL",
          "material": true,
          "quote": "nfr Migration: \"n/a, existing orders have no decision source; the numbers count only orders placed after wave 1\" - silent on orders already waiting when wave 1 is switched on"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-customer-app, tiffin-console, tiffin-restaurants as catalogue services"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-04 numbered steps ending in what the actor sees (MSG-02, MSG-03, MSG-05)"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: \"Both must hold: (a) alone is true by construction ... (b) is the part that can fail\"; counted_by actor"
        },
        "R16": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-03: \"the order stays visible as overdue (to support, wave 2)\" while MSG-01 promises \"the time by which they will hear\" - the customer gets no message when that time passes with the decision not yet applied"
        },
        "R17": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-05 \"already declined or cancelled\" and MSG-05 \"declined or cancelled\" use a cancelled outcome that no STA-* defines; STA-03 is \"declined\""
        },
        "R18": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 serve SCP-01..SCP-03; discovered surface decided through OPQ-03 and OPQ-04; later: tablet reminders word for word"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ text is behaviour; MSG rows give wording rules, no component or layout",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "adjacent: [] and docs/prd/ holds no live PRD",
          "severity": "none"
        },
        "V3": {
          "verdict": "PASS",
          "quote": "no weak modal, unbounded speed or escape-hatch word in REQ, negative-path, nfr or success cells; nfr Performance: \"No tighter bound is promised\"",
          "severity": "none"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "summary: \"The kill assumptions are ASM-05 ... and ASM-11\" vs manifest kills_shape true on ASM-02, ASM-05, ASM-11, ASM-15; data_flows[2] who_can_see \"support and the restaurant\" vs OPQ-02 default \"counted only, support not told\""
        },
        "V5": {
          "verdict": "PASS",
          "quote": "every cited CAP, REQ, CTR, OPQ, ASM, PDC, STA, MSG and JRN id exists in the candidate",
          "severity": "none"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival in this round"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "manifest data_flows[2] who_can_see \"support and the restaurant\" vs OPQ-02 (support not told); manifest ids.states STA-03 \"declined\" vs REQ-05 \"declined or cancelled\"; summary kill assumptions vs manifest kills_shape"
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
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "PDC-06: kept with the order, visible to support and the restaurant"
        },
        {
          "data": "a late accept attempt on a decided order and its time",
          "to": "server-store",
          "holds": false,
          "prose_id": "REQ-06",
          "quote": "REQ-06 records the attempt and its time against the order; Q2 settled support is not told, but the manifest says who_can_see support and the restaurant"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "STA-01 waiting: the order was placed and nobody has answered; JRN-01 and REQ-07 use it so"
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
          "prose_id": "REQ-05",
          "quote": "REQ-05 \"already declined or cancelled\" reads the final outcome as two states; STA-03 declined is one"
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
        "text": "candidate 1 is handover no: R12, R16 and R17 FAIL (orders in flight at launch, no message for an overdue decision, 'cancelled' read as a second outcome)",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "candidate 1 H1 and V4 FAIL: the summary names two kill assumptions where the manifest has four (ASM-02, ASM-05, ASM-11, ASM-15), and data_flows[2] who_can_see disagrees with Q2",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "Q3, Q4 and Q6 are answered scope-change decisions applying to candidate 1 that it has not folded; Q6 replaces refuted ASM-05",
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
      "commit": "c68c8adb5326fe9220933045fa5170a79ca171ae",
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
