---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
role: product-manager
lane: pm
act: judge
actor: claude-code
actor-type: agent
model: claude-sonnet-5-5
on-behalf-of: mandate
---

# Readiness report — INIT-TIF-005, candidate 1, round 1

## impact

Candidate 1 (answer clock) meets the objective's shape and carries the outline word for word, but is handover **no**: 15 rows fail or are open. All 14 questions (Q1 to Q14) are answered. Candidate 1 goes back to its author for a revise that folds them, then readiness runs again as round 2.

## grounding

Catalogue seams only: customers, restaurant staff, support, operations and the partner team are named; no repository is named in the product lane, and no as-built code is read.

## questions

Open questions in `questions.md`: Q1 closed-restaurant orders (OPQ-01), Q2 notice start date (OPQ-02), Q3 what a support cancel makes of the order (STA-04), Q4 a customer's own cancel (discovered), Q5 ASM-01 (kill, Tech Lead), Q6 ASM-03 (Tech Lead), Q7 to Q10 ASM-07 to ASM-10 (Legal Adviser), Q11 ASM-11 (Business Owner), Q12 ASM-02/04/05 (carry), Q13 ASM-06 (bet), Q14 OPQ-03.

## eval

| Row | Verdict | Evidence |
|---|---|---|
| R1–R6, R7, R7a, R10, R11, R13–R15 | PASS | see manifest |
| R7b | FAIL | notice log and per-restaurant cancel record not declared as data flows |
| R8 | FAIL | ASM-01 to ASM-11 all open; asked this round |
| R9 | FAIL | OPQ-01, OPQ-02, OPQ-03 asked this round |
| R12 | FAIL | a customer's own cancel of a waiting order is silent (Q4) |
| R16 | FAIL | REQ-20, REQ-21 and the refusals of REQ-06 and REQ-14 have no message |
| R17 | FAIL | STA-04 read two ways (Q3) |
| R18 | FAIL | OPQ-01 discovered surface undecided |
| V3 | FAIL critical | either/or migration result; REQ-04 "at once" |
| V4 | FAIL critical | first-name-only vs REQ-13; MSG-01 untrue when the cancel is switched off |
| V5 | FAIL should-fix | "outline Q3" cited in the prose; bare P4, C3 |
| H1 | FAIL critical | STA-04 and exposure 3 disagree with the prose |

Material FAILs: 7 (R7b, R8, R9, R12, R16, R17, R18). Critical: 3 (V3, V4, H1). Handover: **no**.

**Recommendation: revise.**
1. Candidate 1: answered root questions Q1 (bring in) and Q4 (cut) are not yet in the paper.
2. R17, H1, V4: Q3 and Q8 change support's cancel and the waiting wording.
3. R7b, R16, V3, V5: fixed by the revise.
4. R8: Q9 refuted ASM-09 (the 8 minutes run from receipt); Q5, Q6 and Q10 changed ASM-01, ASM-03 and REQ-18. Round 2 asks whether a receipt time is recorded and what the clock starts from.

After the answers: revise folds them and fixes R7b, R16, V3, V4, V5 (declare the notice log and per-restaurant cancel record as data flows; add messages for REQ-20, REQ-21 and the two refusals; one migration rule; resolve first name vs REQ-13 and MSG-01 when the cancel is off; drop "outline Qn" from prose).

## manifest

```json
{
  "id": "INIT-TIF-005",
  "stage": "candidate-1",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-005/1.md",
    "docs/outline/INIT-TIF-005.md",
    ".prayog/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A customer who orders gets, soon after, a clear answer\"; Budget: 4 weeks, by 31 March 2027; objective carried word for word in the manifest"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01 to CAP-07 each have REQs; REQ-01 cites CAP-01 \u2026 REQ-19 cites CAP-07"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-05: \"Within 30 seconds Tiffin cancels the order\"; Evidence: \"Test with a clock; record inspected\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-01 waiting: {\"req\":\"REQ-01\",\"bound\":\"8 minutes\"}; CAP-02 bound \"30 seconds after the deadline\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customers, Restaurant staff, Support, Partner team, Operations (may switch the automatic cancel off)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "contracts: \"No new boundary is written in the product lane \u2026 for the impact map and the contract lane\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr areas: security, reliability, performance, observability, privacy, migration, rollback, operations all specified",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "untrusted_input: support's free note, \"plain text only, never markup, limited to 200 characters\" (PDC-10); opening-hours text (PDC-11)",
          "material": true
        },
        "R7b": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-18 keeps a \"Notice log\" and sends an email to restaurants, and REQ-07 \"keeps each cancel against the restaurant\", but data_flows lists only status record, placed/answer times and the customer message: no where, who sees, how long or basis for the notice log or the per-restaurant cancel record"
        },
        "R8": {
          "verdict": "FAIL",
          "material": true,
          "quote": "assumptions ASM-01 to ASM-11 all \"open\"; ASM-01 is a kill assumption with evidence none; ASM-03 and ASM-07 to ASM-11 are checkable facts nobody has closed; none was asked before this round"
        },
        "R9": {
          "verdict": "FAIL",
          "material": true,
          "quote": "OPQ-01 and OPQ-02 are blocking and PM-owned, required-by readiness; OPQ-03 is open: all three are put to the PM this round (Q1, Q2, Q14)"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't \"Payments and refunds: nothing is charged before acceptance\"; Adjacent live-PRD lines: none"
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-08: \"Exactly one wins; the other is refused\" states the behaviour, not a mechanism"
        },
        "R12": {
          "verdict": "FAIL",
          "material": true,
          "quote": "a customer cancelling their own waiting order is silent: not covered, out or discovered, while REQ-08 and JRN-07 make several answerers of one order (Q4)"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: \"Tiffin's clock: owns the cancel \u2026 No repository is named in the product lane\""
        },
        "R14": {
          "verdict": "PASS",
          "quote": "CAP-03 \u2192 JRN-07: \"The restaurant taps accept at 8:00 as the clock cancels. 2. One wins. 3. The other sender sees a refusal\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success: \"Under 0.5% unanswered and under 1 contact per 100 orders, by 31 March 2027\"; Guardrail: \"contribution at Rs 25 or more per order, and the restaurant accept rate not below 94%, every month\"; Kill line carried"
        },
        "R16": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-20 \"operations is told which restaurant's hours are unreadable\", REQ-06 and REQ-14 refusals for a person who is not operations or not on shift, and REQ-21 \"needs an answer now\" have no MSG that says what happened and what to do next"
        },
        "R17": {
          "verdict": "FAIL",
          "material": true,
          "quote": "REQ-14 lets support cancel \"restaurant told us by phone\" or \"restaurant closed\" before the deadline, JRN-03 step 4 moves it to STA-04 (\"The restaurant did not answer in time\"), and MSG-04 says \"did not answer in time\": one state read two ways (Q3)"
        },
        "R18": {
          "verdict": "FAIL",
          "material": true,
          "quote": "OPQ-01 discovered \"Refusing or answering an order placed while the restaurant is closed\" is undecided: no cut, later or bring-in yet (Q1); a customer's own cancel is undecided too (Q4)"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ text states results: REQ-12 \"At most one message per answer; a failed send is retried for 5 minutes\"",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "adjacent: [] and docs/prd holds no other live PRD or in-flight candidate that supersedes anything",
          "severity": "none"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "nfr Migration/compatibility: \"one already past 10 minutes is cancelled by Tiffin on start or shows at the top of support's list\" is an either/or result; REQ-04 \"cancelled at once\" has no bound"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "nfr Privacy: \"Support's list shows the order, restaurant and customer's first name only (decision PDC-04, exposure)\" vs REQ-13 (no customer shown) and exposure \"with their customers and restaurants\"; MSG-01 \"If they do not answer, we cancel the order\" is untrue while REQ-06 has the cancel switched off"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "prose cites walk-time papers: summary \"(outline Q3)\", job \"outline Q3\", constraints \"(outline Q1 \u2026)\"; bare external ids \"P4\" and \"C3\" in negative-paths and PDC-07"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "state_checks STA-04: manifest meaning \"The restaurant did not answer in time and Tiffin cancelled\" vs REQ-14 support cancel for \"restaurant told us by phone\"; exposure 3 \"customers and restaurants\" vs nfr \"customer's first name only\""
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "A message to the customer that their order was answered or cancelled",
          "holds": true,
          "prose_id": "REQ-11",
          "quote": "REQ-11: \"told by a service message, not marketing\""
        },
        {
          "what": "A notice to the restaurant that Tiffin cancelled its unanswered order",
          "holds": true,
          "prose_id": "REQ-17",
          "quote": "REQ-17: \"The restaurant sees on its tablet which order, who answered and why (MSG-06)\""
        },
        {
          "what": "The list of orders running out of time, with their customers and restaurants",
          "holds": false,
          "prose_id": "REQ-13",
          "quote": "REQ-13 lists \"age, restaurant and time left\" and no customer, while nfr Privacy says \"customer's first name only\""
        }
      ],
      "data_checks": [
        {
          "data": "Who changed an order's status and why",
          "to": "the order record, in the store we run, kept 3 years",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "REQ-14: \"the record keeps who and why\""
        },
        {
          "data": "Each order's placed time and final-answer time",
          "to": "the weekly count of unanswered orders",
          "holds": true,
          "prose_id": "REQ-02",
          "quote": "REQ-02: \"keeps the placed time, the final-answer time and who gave it\""
        },
        {
          "data": "The customer's answer message",
          "to": "the customer, in the app status and, if OPQ-03 brings one in, a message channel",
          "holds": true,
          "prose_id": "REQ-12",
          "quote": "REQ-12: \"At most one message per answer \u2026 logged\""
        }
      ],
      "input_checks": [
        {
          "input": "Support's free note on a reason",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "REQ-14: \"an optional note\"; nfr: \"plain text, never as markup, limited to 200 characters\""
        },
        {
          "input": "A restaurant's opening and closing hours text",
          "holds": true,
          "prose_id": "REQ-20",
          "quote": "REQ-20: \"The order gets the standard 8-minute deadline\""
        }
      ],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "JRN-01 step 1: \"sees 'waiting' (STA-01, MSG-01)\""
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-01 step 3: \"The order becomes accepted (STA-02); the customer is charged\""
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-04: \"The order becomes declined (STA-03); nothing is charged\""
        },
        {
          "id": "STA-04",
          "holds": false,
          "prose_id": "REQ-14",
          "quote": "REQ-14 cancel for \"restaurant told us by phone\" yields STA-04 whose meaning is \"did not answer in time\""
        }
      ],
      "pending_decisions": []
    }
  ],
  "context_gaps": {},
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "Answered root questions Q1 (bring in closed-restaurant orders) and Q4 (cut customer cancel) change scope and are not yet in candidate 1",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "R17, H1, V4: Q3 decides support's cancel before the deadline and Q8 requires different waiting wording when the automatic cancel is off",
        "rows": [
          "R17",
          "H1",
          "V4"
        ]
      },
      {
        "id": "3",
        "text": "R7b, R16, V3, V5: undeclared notice log and cancel record flows, missing messages, the either/or migration rule and walk-paper citations are fixed by the revise",
        "rows": [
          "R7b",
          "R16",
          "V3",
          "V5"
        ]
      },
      {
        "id": "4",
        "text": "R8: Q9 refuted ASM-09 (the restaurant's 8 minutes run from receipt) and Q5 and Q6 changed ASM-01 and ASM-03; the revise records every close and the replacement for the clock start",
        "rows": [
          "R8"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "findings"
  },
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-005/1.md",
      "commit": "cf4a50c7f3eadbcc44fa2503036fb940b0184a60",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-005.md",
      "commit": "776d5582fe0c26ac1a34c273ee8d0b74cfcd9696",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "candidate 1 is this lane's own branch input, not on the integration branch",
      "effect": "none: judged as the lane's input"
    }
  ]
}
```
