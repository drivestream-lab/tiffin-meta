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

# INIT-TIF-014 - Readiness report, round 1

## impact

Candidate 1 touches tiffin-orders (the sweeper, the stamp and reason, the refused late accept, the switch), tiffin-customer-app (waiting text and result) and tiffin-restaurants (the refused-accept message): 3 repos, 1 wave, inside the budget. Restaurants, a third party, gain a new obligation; support and operations keep today's tools. No other live PRD exists.

## grounding

Catalogue seams only (config/service-catalog-drivestream-lab.yaml): tiffin-orders owns an order's life; tiffin-customer-app shows its state; tiffin-restaurants shows the tablet; tiffin-console and tiffin-common are untouched (ASM-17, carried to grounding with the Tech Lead). As-built code is mapped by /ground-prd after the gate, not here.

## questions

Round 1 asked five questions of the Product Lead, acting for the owner (docs/readiness/INIT-TIF-014/questions.md):
- Q1 fallback for a downed sweeper or orders service (PDC-11): A, fresh 10 minutes on recovery. Plain answer.
- Q2 kill assumption ASM-02: accepted-risk, read from the pre-release tally at the release gate (fewer than 2 contacts per 100 orders).
- Q3 how late a decline may land: between 10 and 11 minutes. Plain answer.
- Q4 written notice to restaurants before switch-on (the Legal Adviser's condition, MAN-2756): brought in as a release condition, no build. A scope-change, so a root answer.
- Q5 ten release-time assumptions: accepted at their defaults, ASM-09 merged into ASM-03.
The Legal Adviser answered yes with conditions (MAN-2756): "nothing charged" confirmed with payments, MSG-05 reworded to "will be told", a fixed-code reason, no fee or penalty, and written notice to restaurants. The Release & Ops Lead said "not checked" on ASM-14 and ASM-15 (MAN-2748); both stay parked for the PRD gate, asked of the Release & Ops Lead. Support should start the manual tally now.

## eval

### Candidate 1

Handover **no**: material FAILs R3, R8, R12, R16, R18; Critical V3, V4. prd_lint is clean. Each FAIL is evidence-quoted in the manifest. All five FAILs resolve by folding the answered questions, so the next step is revise, not a rival.

## manifest

```json
{
  "id": "INIT-TIF-014",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-014/1.md",
    "docs/outline/INIT-TIF-014.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A customer who has placed an order learns, soon after, whether the restaurant will make it, even when the restaurant does not answer\" (job); \"Budget: 3 repos ... 1 wave (PDC-03, Q3)\" (constraints)"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01 \u2192 REQ-01 to REQ-08; CAP-02 \u2192 REQ-09 to REQ-11; CAP-03 \u2192 REQ-12 to REQ-15; CAP-04 \u2192 REQ-16; CAP-05 \u2192 REQ-17 to REQ-20"
        },
        "R3": {
          "verdict": "FAIL",
          "quote": "REQ-01: \"The order becomes declined-automatically (STA-04)\" has no bound on how late after 10 minutes; REQ-17: \"At the next sweep no further automatic declines happen\" names no rhythm (answered by Q3, to fold)"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-01: \"waiting\": {\"req\": \"REQ-01\", \"bound\": \"10 minutes\"}; REQ-06 covers unavailable; REQ-05 error; REQ-07 repeat; REQ-08 partial"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff (third party), Support agent, Operations staff; JRN-04 covers support, JRN-05 operations"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 provider tiffin-orders consumer tiffin-customer-app; CTR-02 provider tiffin-orders consumer tiffin-restaurants, \"The refusal carries a message, never an unexplained error (MSG-05)\""
        },
        "R7": {
          "verdict": "PASS",
          "material": true,
          "quote": "nfr areas: security, reliability, performance, observability, privacy, migration, rollback, operations all \"specified\""
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "untrusted_input: [] and nfr Security: \"Untrusted input: none is rendered, stored or forwarded as new\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows: \"a decline stamp and a cancel reason on each order\" to server-store, who_can_see, retention, basis (PDC-07); nfr Privacy names the stamp and reason"
        },
        "R8": {
          "verdict": "FAIL",
          "quote": "ASM-09: \"a manual support tally exists from two weeks before release ... same as ASM-03 (one fact stated twice in the outline; they close together)\"; ASM-02 kill assumption and ASM-14 to ASM-17 await closes (Q2, Q5 answered, to fold)"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: \"None. The fallback rule (PDC-11) is recorded as a decision for the owner to confirm in the decision packet\""
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"Adjacent live PRD lines: none; docs/prd/ holds no live PRD\"; Won't and Later each carry a why"
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01 to REQ-20 state conditions and observable results with no control, store or route named"
        },
        "R12": {
          "verdict": "FAIL",
          "quote": "actors: \"Restaurant staff (third party) ... they gain a new obligation to answer within 10 minutes\" (ASM-12) but nothing covers telling restaurants before switch-on; the Legal Adviser's condition is silent in the PRD (answered by Q4, to fold)"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: \"System (sweeper), support, operations | tiffin-orders\"; each CAP maps to tiffin-orders, tiffin-customer-app or tiffin-restaurants"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-02: \"1. The customer places an order and sees MSG-01 (STA-01). 2. Nobody at the restaurant answers for 10 minutes. 3. The sweeper declines the order ... 4. The customer opens the order and sees MSG-04\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success_measure: \"Counted by the support agent, in support's manual tally: contacts about unanswered orders per 100 orders\"; Guardrail \"falls by no more than 5 percentage points\"; Kill \"fewer than 2 such contacts per 100 orders in the pre-release tally\""
        },
        "R16": {
          "verdict": "FAIL",
          "quote": "MSG-05: \"and that the customer was told and can reorder\" and JRN-03 step 3 say the customer was told, but REQ-13: \"The next time the customer opens or refreshes the order they see the result\"; the Legal Adviser asked for \"will be told\" (MAN-2756)"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "states: STA-01 waiting, STA-02 accepted, STA-03 declined-by-restaurant, STA-04 declined-automatically, STA-05 cancelled, each with meaning and mover; lifecycle \"create in; change in; retire n/a; dependency lost in\" (PDC-08, PDC-09)"
        },
        "R18": {
          "verdict": "FAIL",
          "quote": "scope in SCP-01 to SCP-05 carried; the answered Q4 (written notice to restaurants before switch-on, brought in as a release condition with no build) is not in the PRD (\"Discovered: none\")"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ-01 to REQ-20 and MSG-01 to MSG-10 state results and wording rules, no component, colour or layout",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "\"Adjacent live PRD lines: none; docs/prd/ holds no live PRD\" (non-goals); adjacent: []",
          "severity": "none"
        },
        "V3": {
          "verdict": "FAIL",
          "quote": "REQ-17: \"At the next sweep no further automatic declines happen\" (no rhythm; Q3 answered to fold); REQ-13: \"The next time the customer opens or refreshes the order\"; capabilities CAP-05: \"stops the automatic decline quickly\" (\"quickly\" unbounded)",
          "severity": "critical"
        },
        "V4": {
          "verdict": "FAIL",
          "quote": "MSG-05 and JRN-03 step 3 (\"the customer was told\") disagree with REQ-13 (\"The next time the customer opens or refreshes the order they see the result\")",
          "severity": "critical"
        },
        "V5": {
          "verdict": "PASS",
          "quote": "every cited id exists in the candidate; \"outline Q1 to Q7\" sources are decisions' Source column, not requirement text",
          "severity": "none"
        },
        "V6": {
          "verdict": "PASS",
          "quote": "red_team: null; no rival exists to judge",
          "severity": "none"
        },
        "H1": {
          "verdict": "PASS",
          "quote": "success.counted_by \"actor\" = success_measure \"Counted by the support agent\"; exposures E1 to E3 match MSG-04, MSG-05, MSG-10; STA-04 meaning agrees with REQ-01 and REQ-13",
          "severity": "none"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the customer sees that the restaurant did not answer in time",
          "holds": true,
          "prose_id": "MSG-04",
          "quote": "MSG-04: says the restaurant did not answer in time, that nothing was charged; audience external, basis not-personal"
        },
        {
          "what": "restaurant staff see a refused late accept on the tablet",
          "holds": true,
          "prose_id": "MSG-05",
          "quote": "MSG-05: The tablet's accept was refused; audience same, basis not-personal"
        },
        {
          "what": "support sees auto-declined orders as cancelled with their reason",
          "holds": true,
          "prose_id": "MSG-10",
          "quote": "MSG-10: The order appears as cancelled with the reason that the restaurant did not answer in time"
        }
      ],
      "data_checks": [
        {
          "data": "a decline stamp and a cancel reason on each order",
          "to": "server-store",
          "holds": true,
          "prose_id": "REQ-03",
          "quote": "REQ-03: The order carries a decline stamp and a cancel reason that tell an automatic decline apart from a rejection, a customer cancel and a support cancel"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "REQ-12",
          "quote": "REQ-12: An order is waiting; the customer sees that the restaurant has not answered yet (MSG-01)"
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "JRN-01",
          "quote": "JRN-01: The restaurant staff accept on the tablet within 10 minutes; the order becomes accepted (STA-02)"
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "REQ-02",
          "quote": "REQ-02: The order becomes accepted (STA-02) or declined-by-restaurant (STA-03)"
        },
        {
          "id": "STA-04",
          "holds": true,
          "prose_id": "REQ-01",
          "quote": "REQ-01: The order becomes declined-automatically (STA-04), with the reason that the restaurant did not answer in time"
        },
        {
          "id": "STA-05",
          "holds": true,
          "prose_id": "JRN-04",
          "quote": "JRN-04: accepts or cancels it for them while it is waiting (STA-02 or STA-05)"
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
        "text": "candidate 1 fails R3 and V3: REQ-01 and REQ-17 name no bound on how late a decline lands; Q3 (between 10 and 11 minutes) settles it",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "candidate 1 fails R16 and V4: MSG-05 and JRN-03 say the customer was told while REQ-13 shows the result only on the next open or refresh",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "candidate 1 fails R8: ASM-09 repeats ASM-03 and must merge; ASM-02 and the other release-time assumptions take their closes from Q2 and Q5",
        "candidate": 1
      },
      {
        "id": "4",
        "text": "candidate 1 fails R12 and R18: Q4 is an answered root (scope-change) that brings written notice to restaurants in as a release condition, not yet in the PRD",
        "candidate": 1
      },
      {
        "id": "5",
        "text": "candidate 1 lacks the fallback decision PDC-11 as an owner-confirmed decision; Q1 answered A and revise records it as a decision (source_stage readiness, q Q1)",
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
      "path": "docs/prd/INIT-TIF-014/1.md",
      "commit": "5ae38eb7b9d43adb16e2415c4bd551a93a61bf1b",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-014.md",
      "commit": "d29c880a8e974f2d08b158e1694b8c1e06c119a2",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "the candidate is a working paper not yet on the integration branch",
      "effect": "none for this report; it is revised before promote"
    },
    {
      "source": "outline",
      "what": "the outline is a working paper not yet on the integration branch",
      "effect": "none; it drops at promote"
    }
  ]
}
```
