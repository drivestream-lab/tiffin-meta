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

# Readiness — INIT-TIF-016

## impact
tiffin-orders (the 10-minute decline, the one-answer rule, the stored reason, the switch), tiffin-restaurants (late-accept refusal on the tablet), tiffin-customer-app (waiting and result wording). The console (tiffin-console) is not changed; Q5 left it unchanged and put its refusal message in Later.

## grounding
Not done from meta. Catalogue seams only: operations, restaurant staff, support and customers meet tiffin-orders. Carried to the Tech Lead's grounding: ASM-02, ASM-05, ASM-13, ASM-14, and a new fact (one instance with an in-memory store, tablet feed wired in production, replica count), which Release & Ops could not verify (MAN-2804). The Tech Lead's code reading (MAN-2797) is folded into the findings: the tablet change is S to M, the console shows nothing on a refused change, the 1-minute bound is feasible with a 30-second sweep, and the wave is about 6 to 6.5 M.

## questions
Round 2 asked 2 (see questions.md): Q5 console refusal, scope-change, answered Later (acting, for the decision packet); Q6 threshold of the early read, answered 1 in 5 (acting, for the decision packet). Facts brought to teammates: Tech Lead (MAN-2797, answered), Release & Ops (MAN-2804, could not verify; commits to one instance, the tablet feed not assumed wired). OPQ-01 is non-blocking and is asked at promote.

## eval
### Candidate 1 - pass 1 (R1-R18)
| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "knows within 11 minutes whether the food is coming"; budget 3 repos, 1 wave (PDC-02); constraints "Sized at about 5 to 5.5 M" (stale, see V4) |
| R2 | PASS | CAP-01..CAP-05 each list REQs; REQ-01 cites CAP-01 ... REQ-16 cites CAP-01 |
| R3 | PASS | REQ-01: "declined with the reason \"no answer in time\", no later than 1 minute after the 10th minute" |
| R4 | FAIL | REQ-05: "the person is told it is already answered (MSG-07 on the tablet, MSG-08 for support)" vs the console shows nothing on a refused change today (Tech Lead, MAN-2797); CAP-05 error cites REQ-05 |
| R5 | PASS | actors: Customer, Restaurant staff, Support, Operations, Courier (not affected) |
| R6 | PASS | CTR-01 tiffin-orders -> tiffin-customer-app; CTR-02 tiffin-orders -> tiffin-restaurants |
| R7 | PASS | nfr: Security, Reliability, Performance, Observability, Privacy, Migration/compatibility, Rollback, Operations all specified |
| R7a | PASS | nfr Security: "The decline reason comes from a fixed list; no free text is rendered or stored"; untrusted_input [] |
| R7b | PASS | data_flows: "decline reason stored with the order" to server-store, seen by customer, restaurant staff, support, basis contract (PDC-05) |
| R8 | FAIL | ASM-15 "the console already shows a refusal" is refuted by the Tech Lead (MAN-2797) but still status carried; ASM-08 shown feasible (30-second sweep) but still carried; ASM-07 condition "at least 2 instances" contradicted by Release & Ops (MAN-2804: one instance) |
| R9 | PASS | OPQ-01 owner PM, blocking no, required-by spec, default "Declined within 1 minute of recovery (REQ-15)" |
| R10 | PASS | non-goals: Won't and Later lists; "Adjacent lines: none; no live PRD exists." |
| R11 | PASS | REQ-01..REQ-16 name conditions and observable results with no control, store or route |
| R12 | FAIL | actors: "Support: steps in through the console's existing accept and cancel actions" meets a refusal with no message; Q5 decided Later and scope.discovered holds only the restaurant notice (PDC-09) |
| R13 | PASS | seams: tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console (unchanged) - the services the catalogue names for the three CAP surfaces |
| R14 | PASS | JRN-01..JRN-05 each numbered steps from the actor's trigger to what they see, e.g. JRN-03 "A staff member taps accept late and sees ... (MSG-07)" |
| R15 | PASS | success-measure: counted "contacts from customers to support about unanswered orders, per 100 orders placed"; kill and guardrail carried from PDC-07 |
| R16 | FAIL | JRN-04 step 3: "told it is already declined (MSG-08)"; MSG-08 "Support, accept or cancel on a declined order" cannot be shown, the console is unchanged (constraints "No console change") |
| R17 | PASS | STA-01 waiting, STA-02 accepted, STA-03 declined carried from PDC-06; lifecycle create/change in, retire n/a, dependency lost in (REQ-15) |
| R18 | PASS | SCP-01..SCP-05 each served by CAP-01..CAP-05; scope.discovered PDC-09 bring-in at 0 repos, 0 waves; 3 repos within budget |

### Candidate 1 - pass 2 (V1-V6) and H1
| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ-01..REQ-17 name conditions and results; constraints "No new order status that every repo must take" states a budget limit, not a REQ design |
| V2 | PASS | adjacent: [] - no live PRD in docs/prd/ |
| V3 | FAIL (should-fix) | success-measure "a small share of all contacts" (ASM-01, ASM-10) has no number; REQ-04 "within the same minute, around the 10th minute" |
| V4 | FAIL (critical) | REQ-05, REQ-14, JRN-04 promise support a message while constraints say "No console change" and ASM-15 is refuted; constraints "about 5 to 5.5 M" vs Tech Lead 6 to 6.5 M; nfr operations "at least 2 instances" vs one instance (MAN-2804) |
| V5 | FAIL (should-fix) | summary "Release conditions outside the build (Q2)"; assumptions "Closed at readiness round 1: Q1 (ASM-10), Q3, Q4"; PDC-09 source "Readiness Q2": bare Q{n} of a paper dropped at the gate |
| V6 | N/A | no rival yet: red_team null |
| H1 | FAIL (critical) | PDC-05 exposures "auto-decline reason on the order" who support and data_flows who_can_see "customer, restaurant staff, support" vs non-goals "A console change (showing the reason, a queue)": no prose shows support the reason (nfr Privacy "Seen by ... support") |

Material FAILs: 4 (R4, R8, R12, R16). Critical: 2 (V4, H1). Lint: prd_lint PASS. Handover: no.

### Comparison
One candidate scored; no comparison.

### Recommendation
revise candidate 1 (`/write-prd` revise):
1. candidate 1 is handover no: R4, R8, R12 and R16 FAIL, V4 and H1 are critical.
2. Q5 (scope-change, answered Later) reshapes candidate 1: REQ-05, REQ-14, JRN-04, MSG-08, ASM-15 and non-goals.
3. Q6 and the Tech Lead and Release & Ops answers fold in at revise: ASM-01, ASM-10, ASM-08, ASM-07, constraints budget.

To fix at revise: remove the promise to tell support from REQ-05, REQ-14, JRN-04 step 3 and the CAP-05 error row, drop MSG-08, mark ASM-15 refuted, add the console message to Later, add the bet that support repeats taps or phones (shown false by support's tally; if a visible share of contacts, bring the console fix in first) (Q5); say plainly what support sees of the reason, or drop support from the exposure and data flow (H1); the early read becomes "under 1 in 5 of all support contacts in the two pre-release weeks", a proposal under ASM-09, in the success measure, ASM-01 and ASM-10 (Q6); REQ-04 gets a bound instead of "around the 10th minute" (V3); ASM-08 confirmed from the Tech Lead's reading (sweep every 30 seconds, worst case about 10:30) with the 1-minute bound kept; ASM-07 drops "at least 2 instances" (Release & Ops commits to one instance while the store is in memory) and a new assumption, evidence none, carried to the Tech Lead's grounding: one instance, tablet feed wired, replica count; constraints and ASM-03 updated to about 6 to 6.5 M against a guess of 6 M, with the Tech Lead's cut order (extra customer-app wording, then the repeat no-op on the tablet; keep the late-accept refusal and the off switch); no bare Q{n} or "readiness" citations in the PRD (V5).

## manifest

```json
{
  "id": "INIT-TIF-016",
  "round": 2,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R4",
        "R8",
        "R12",
        "R16",
        "V4",
        "H1"
      ]
    }
  ],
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
      "commit": "ba13cfbd70a8",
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
          "quote": "job: \"knows within 11 minutes whether the food is coming\"; budget 3 repos, 1 wave (PDC-02); constraints \"Sized at about 5 to 5.5 M\" (stale, see V4)"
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
          "quote": "REQ-05: \"the person is told it is already answered (MSG-07 on the tablet, MSG-08 for support)\" vs the console shows nothing on a refused change today (Tech Lead, MAN-2797); CAP-05 error cites REQ-05"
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
          "quote": "ASM-15 \"the console already shows a refusal\" is refuted by the Tech Lead (MAN-2797) but still status carried; ASM-08 shown feasible (30-second sweep) but still carried; ASM-07 condition \"at least 2 instances\" contradicted by Release & Ops (MAN-2804: one instance)"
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
          "quote": "actors: \"Support: steps in through the console's existing accept and cancel actions\" meets a refusal with no message; Q5 decided Later and scope.discovered holds only the restaurant notice (PDC-09)"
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
          "quote": "JRN-04 step 3: \"told it is already declined (MSG-08)\"; MSG-08 \"Support, accept or cancel on a declined order\" cannot be shown, the console is unchanged (constraints \"No console change\")"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 waiting, STA-02 accepted, STA-03 declined carried from PDC-06; lifecycle create/change in, retire n/a, dependency lost in (REQ-15)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "SCP-01..SCP-05 each served by CAP-01..CAP-05; scope.discovered PDC-09 bring-in at 0 repos, 0 waves; 3 repos within budget"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-17 name conditions and results; constraints \"No new order status that every repo must take\" states a budget limit, not a REQ design",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: [] - no live PRD in docs/prd/"
        },
        "V3": {
          "verdict": "FAIL",
          "quote": "success-measure \"a small share of all contacts\" (ASM-01, ASM-10) has no number; REQ-04 \"within the same minute, around the 10th minute\"",
          "severity": "should-fix"
        },
        "V4": {
          "verdict": "FAIL",
          "quote": "REQ-05, REQ-14, JRN-04 promise support a message while constraints say \"No console change\" and ASM-15 is refuted; constraints \"about 5 to 5.5 M\" vs Tech Lead 6 to 6.5 M; nfr operations \"at least 2 instances\" vs one instance (MAN-2804)",
          "severity": "critical"
        },
        "V5": {
          "verdict": "FAIL",
          "quote": "summary \"Release conditions outside the build (Q2)\"; assumptions \"Closed at readiness round 1: Q1 (ASM-10), Q3, Q4\"; PDC-09 source \"Readiness Q2\": bare Q{n} of a paper dropped at the gate",
          "severity": "should-fix"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no rival yet: red_team null"
        },
        "H1": {
          "verdict": "FAIL",
          "quote": "PDC-05 exposures \"auto-decline reason on the order\" who support and data_flows who_can_see \"customer, restaurant staff, support\" vs non-goals \"A console change (showing the reason, a queue)\": no prose shows support the reason (nfr Privacy \"Seen by ... support\")",
          "severity": "critical"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "declined result with its reason on the order page",
          "holds": true,
          "prose_id": "REQ-08",
          "quote": "The page shows declined with its reason: MSG-03 only when the stored reason is \"no answer in time\""
        },
        {
          "what": "refused late accept on the tablet",
          "holds": true,
          "prose_id": "MSG-07",
          "quote": "Wording rule: says the order was declined and why"
        },
        {
          "what": "auto-decline reason on the order",
          "holds": false,
          "prose_id": "PDC-05",
          "quote": "Seen by the customer, restaurant staff and support, but non-goals: \"A console change (showing the reason, a queue): outside the budget\""
        }
      ],
      "data_checks": [
        {
          "data": "decline reason stored with the order",
          "to": "server-store",
          "holds": false,
          "prose_id": "PDC-05",
          "quote": "nfr Privacy \"Seen by the customer, restaurant staff and support\" vs non-goals \"A console change (showing the reason ...)\""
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
          "quote": "JRN-02 step 3 the order becomes declined (STA-03)"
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
        "text": "Q5 (scope-change, answered Later) reshapes candidate 1: REQ-05, REQ-14, JRN-04, MSG-08, ASM-15 and non-goals",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "Q6 and the Tech Lead and Release & Ops answers fold in at revise: ASM-01, ASM-10, ASM-08, ASM-07, constraints budget",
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
