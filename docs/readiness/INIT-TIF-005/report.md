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
contributors: ["mandate-test-2[bot]"]
model: claude-sonnet-5-5
on-behalf-of: mandate
---

# Readiness report — INIT-TIF-005, candidate 1, round 3

## impact

Candidate 1 folds Q15 to Q18. Round 2's critical V4 and its V5 (outline cited in the prose) are closed, lint is clean, and no row that passed last round fails now. The two findings left are should-fix (V3, V5) and do not hold the handover. Handover is **yes**. The one thing a reader of the pull request must see: while operations' emergency stop holds the automatic cancel off for a restaurant, its orders can wait past 10 minutes with only support to answer them (PDC-34), a gap the owner accepted in Q17 and the paper states.

## grounding

Catalogue seams only: customers, restaurant staff, support, operations and the partner team are named; no repository is named in the product lane and no as-built code is read.

## questions

No new question this round: every blocking question is answered in `questions.md` (Q1 to Q18) and no assumption is open that a role can check now. ASM-11 (the partner team's capacity) stays in the decision packet for the partner team lead to bring.

## eval

| Row | Verdict | Evidence |
|---|---|---|
| R1–R18, R7a, R7b | PASS | see manifest; R1 carries the objective word for word, with PDC-34's accepted gap |
| V1, V2, V4 | PASS | V4: REQ-10, REQ-06, REQ-24 and PDC-34 now agree |
| V3 | FAIL should-fix | REQ-24 "tells me" |
| V5 | FAIL should-fix | bare Q15 and Q16 in ASM-12 and ASM-13; PDC-34's removal of the unreached-restaurant start is beyond Q17's answer A |
| H1 | PASS | exposure, state, data and input items hold |

Material FAILs: 0. Critical: 0. Handover: **yes**.

**Recommendation: handover.**
1. Round 2's critical V4 is closed and the paper agrees with itself on the stopped restaurant.
2. Q15 to Q18 are folded (PDC-32 to PDC-35), lint is clean.
3. The two should-fix findings go to the fold of the promoted PRD.

## manifest

```json
{
  "id": "INIT-TIF-005",
  "stage": "candidate-1",
  "round": 3,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "candidate": 1,
      "failed": [
        "R7b",
        "R8",
        "R9",
        "R12",
        "R16",
        "R17",
        "R18",
        "V3",
        "V4",
        "V5",
        "H1"
      ]
    },
    {
      "round": 2,
      "action": "revise",
      "candidate": 1,
      "failed": [
        "V4",
        "V5"
      ]
    }
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-005/1.md",
    "docs/outline/INIT-TIF-005.md",
    "docs/readiness/INIT-TIF-005/questions.md",
    "docs/readiness/INIT-TIF-005/decisions.md",
    ".prayog/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "objective carried word for word in the manifest (OBJ-01 to OBJ-06); constraints: \"Budget: 4 weeks, by 31 March 2027\"; PDC-34: \"the 10-minute line is not guaranteed for those restaurants while it lasts\", the owner's decision on an emergency stop only (support still answers from its list)"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01 to CAP-07 each have REQs; REQ-23 cites CAP-01, REQ-24 cites CAP-07"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-05: \"Within 30 seconds Tiffin cancels the order\"; Evidence: \"Test with a clock; record inspected for each reason\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-04 waiting: {\"req\":\"REQ-10\",\"bound\":\"10 minutes while the automatic cancel is on\"}; REQ-10 \"the waiting ends at the final answer, or stays while the automatic cancel is off for the restaurant (PDC-34)\"; CAP-01 bound \"9 minutes after placement\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: \"Operations (4, one on call): may switch the automatic cancel off\"; REQ-14 \"Support on shift (anyone else is refused, MSG-15)\""
        },
        "R6": {
          "verdict": "PASS",
          "quote": "contracts: \"No new boundary is written in the product lane\""
        },
        "R7": {
          "verdict": "PASS",
          "material": true,
          "quote": "nfr areas: security, reliability, performance, observability, privacy, migration, rollback, operations all \"specified\""
        },
        "R7a": {
          "verdict": "PASS",
          "material": true,
          "quote": "untrusted_input: support's free note \"plain text only, never markup, limited to 200 characters\" (PDC-10); the name of the restaurant person who phoned (PDC-10); opening-hours text (PDC-11)"
        },
        "R7b": {
          "verdict": "PASS",
          "material": true,
          "quote": "data_flows now lists \"The email notice to each restaurant ... the notice log ... the partner team and legal ... 3 years\" (PDC-29) and \"Each Tiffin cancel kept against its restaurant\" (PDC-30), matching REQ-18 and REQ-07"
        },
        "R8": {
          "verdict": "PASS",
          "material": true,
          "quote": "ASM-12 \"refuted ... this item adds the receipt time\" (PDC-35); ASM-13 \"confirmed with the Legal Adviser's conditions\"; ASM-11 \"open: waiting in the decision packet\", brought-by the partner team lead; ASM-01 kill assumption carried with its default"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: \"None. The three questions of the first round are settled\"; no OPQ-* is open"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't \"Payments and refunds: nothing is charged before acceptance\"; \"Adjacent live-PRD lines: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-08: \"Exactly one wins; the other is refused\" states the behaviour, not a mechanism"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "non-goals: \"Discovered, brought in: the record of when the restaurant first received an order, set once (REQ-02, PDC-35)\"; REQ-06 \"stay in support's list, marked \\\"needs an answer now\\\" (MSG-13)\""
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: \"Tiffin's clock: owns the cancel ... No repository is named in the product lane\""
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-07: \"1. The restaurant taps accept at the deadline as the clock cancels. 2. One wins. 3. The other sender sees a refusal (MSG-07 or MSG-08)\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success: \"Under 0.5% unanswered and under 1 contact per 100 orders, by 31 March 2027\"; guardrail \"Contribution at Rs 25 or more per order and accept rate not below 94%\"; kill line carried"
        },
        "R16": {
          "verdict": "PASS",
          "quote": "REQ-06 \"marked \\\"needs an answer now\\\" (MSG-13)\"; MSG-13 \"Phone <restaurant>, or cancel it at or after <time>\"; MSG-06 \"an order cancelled at Tiffin's limit is not counted against you\""
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-04 \"Tiffin's clock, or support at or after the deadline\"; REQ-06 and REQ-10 use waiting (STA-01) the same way while the cancel is off"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "scope.discovered: closed-restaurant orders \"bring-in\" (PDC-15); customer's own cancel \"cut\" (PDC-18)"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-12: \"At most one message per answer; a failed send is retried for 5 minutes and logged\""
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: []; docs/prd holds no other live PRD or in-flight candidate that supersedes anything"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "REQ-24: \"the partner team lead tells me the date it moves to\" (\"me\" names no one); the other new text is bounded (\"within 30 seconds\", \"3 and 6 minutes after the restaurant received it\")"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-10 \"stays while the automatic cancel is off for the restaurant (PDC-34)\" now agrees with negative-path REQ-10, REQ-06 and nfr Rollback \"count in the measure (PDC-34)\"; REQ-24 \"go-live waits\" agrees with PDC-34 and PDC-16"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "ASM-12 default-if-false: \"refuted by the Tech Lead (Q15)\" and ASM-13: \"(Q16)\" cite a walk-time question by bare number in the prose; PDC-34 cites Q17 for \"the third option, on the Product Lead's advice\", which Q17's recorded answer (A) does not carry"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "state STA-04 mover \"Tiffin's clock, or support at or after the deadline\" = REQ-14; exposure 3 \"no customer name\" = REQ-13; data_flows receipt time = REQ-02, PDC-35; scope.discovered PDC-35 = REQ-02"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "A message to the customer that their order was answered or cancelled",
          "holds": true,
          "prose_id": "REQ-11",
          "quote": "REQ-11: \"told by a service message, not marketing (MSG-02, MSG-03, MSG-04)\""
        },
        {
          "what": "A notice to the restaurant that Tiffin cancelled its unanswered order",
          "holds": true,
          "prose_id": "REQ-17",
          "quote": "REQ-17: \"The restaurant sees on its tablet which order, who answered and why (MSG-06)\""
        },
        {
          "what": "The list of orders running out of time, with their restaurants and no customer name",
          "holds": true,
          "prose_id": "REQ-13",
          "quote": "REQ-13: \"each with its age, restaurant and time left (no customer name)\""
        }
      ],
      "data_checks": [
        {
          "data": "Who changed an order's status and why",
          "to": "the order record, in the store we run, kept 3 years",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "REQ-14: \"the record keeps who at the restaurant said it, when, by phone, and that support entered it\"; nfr Privacy \"The record keeps who and why for 3 years\""
        },
        {
          "data": "Each order's placed time, receipt time and final-answer time",
          "to": "the weekly count of unanswered orders",
          "holds": true,
          "prose_id": "REQ-02",
          "quote": "REQ-02: \"keeps the placed time, the time the restaurant received it, the final-answer time and who gave it\""
        },
        {
          "data": "The customer's answer message",
          "to": "the customer, in the app status and, only if one exists today, a message channel",
          "holds": true,
          "prose_id": "REQ-12",
          "quote": "REQ-12: \"At most one message per answer; a failed send is retried for 5 minutes and logged\""
        },
        {
          "data": "The email notice to each restaurant, its address, send time and delivery or bounce",
          "to": "the notice log, in the store we run",
          "holds": true,
          "prose_id": "REQ-18",
          "quote": "REQ-18: \"the email is logged for every restaurant and a bounce is chased by the partner team until delivered\""
        },
        {
          "data": "Each Tiffin cancel kept against its restaurant, with its reason",
          "to": "the order record, in the store we run",
          "holds": true,
          "prose_id": "REQ-07",
          "quote": "REQ-07: \"the other three reasons are kept against the restaurant apart, never counted against it\""
        },
        {
          "data": "The name of the restaurant person who phoned an answer, the time, and that support entered it",
          "to": "the order record, in the store we run",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "REQ-14: \"the record keeps who at the restaurant said it, when, by phone, and that support entered it\""
        }
      ],
      "input_checks": [
        {
          "input": "Support's free note on a reason",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "REQ-14: \"with an optional note\"; nfr: \"never as markup, and limited to 200 characters; PDC-10\""
        },
        {
          "input": "The name of the restaurant person who phoned an answer, typed by support",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "nfr Untrusted inputs: \"the name of the restaurant person who phoned (same handling)\""
        },
        {
          "input": "A restaurant's opening and closing hours text",
          "holds": true,
          "prose_id": "REQ-20",
          "quote": "REQ-20: \"The order gets the standard deadline ... operations is told which restaurant's hours are unreadable (MSG-12)\""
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
          "prose_id": "REQ-23",
          "quote": "REQ-23: \"answered at once as declined (STA-03) with the reason 'restaurant closed'\"; JRN-04 \"declined (STA-03); nothing is charged\""
        },
        {
          "id": "STA-04",
          "holds": true,
          "prose_id": "REQ-14",
          "quote": "REQ-14: \"Support cancels only at or after the deadline\"; JRN-03 step 4 \"support cancels (STA-04)\""
        }
      ],
      "pending_decisions": []
    }
  ],
  "context_gaps": {},
  "recommend": {
    "action": "handover",
    "reasons": [
      {
        "id": "1",
        "text": "Round 2's critical V4 is closed: REQ-10, its waiting-path row, REQ-06 and PDC-34 say the same thing about an order whose restaurant has the automatic cancel off",
        "rows": [
          "V4"
        ]
      },
      {
        "id": "2",
        "text": "Q15 to Q18 are all folded (PDC-32 to PDC-35); lint is clean; zero material FAILs, zero Critical",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "Two should-fix findings remain for the promoted PRD's fold: V3 (REQ-24 \"tells me\") and V5 (bare Q15 and Q16 in ASM-12 and ASM-13; the removal of the unreached-restaurant start recorded in PDC-34 beyond Q17's answer A)",
        "rows": [
          "V3",
          "V5"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "pass"
  },
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-005/1.md",
      "commit": "3304e3c0cdd04949990854802b72ec8b254a3268",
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
    },
    {
      "source": "run-readiness",
      "ref": "OBJ-01",
      "what": "While operations' emergency stop holds the automatic cancel off for a restaurant, its orders may wait past 10 minutes with only support to answer them (Q17, A; PDC-34)",
      "effect": "the 0.5% target counts those orders; the approver of the pull request sees the gap"
    },
    {
      "source": "run-readiness",
      "ref": "Q1",
      "what": "Q1's recorded answer in the question log says the closed-restaurant order is \"cancelled\"; the PRD says declined (STA-03, REQ-23)",
      "effect": "none: the PRD's word stands; the log keeps the answer as given"
    }
  ]
}
```
