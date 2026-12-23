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

# Readiness report — INIT-TIF-005, candidate 1, round 2

## impact

Candidate 1 now folds all 14 round-1 answers and its lint is clean. Of round 1's 11 failing rows, 9 now pass. Round 2 finds one material FAIL (R8) and one critical (V4), and is paused on three blocking questions: Q15 and Q16 ask a teammate for a fact, and Q17 is the Product Manager's own. Handover is **no**.

## grounding

Catalogue seams only: customers, restaurant staff, support, operations and the partner team are named; no repository is named in the product lane and no as-built code is read.

## questions

Open, blocking, in `questions.md`:
- Q15 (ASM-12): is a receipt time recorded today? Asked of the Tech Lead, a yes or no citing the file.
- Q16 (ASM-13): may the restaurant be shown Tiffin's own 9-minute limit? Asked of the Legal Adviser.
- Q17 (R4, V4): what an order does when the automatic cancel is off. The Product Manager's own decision.

ASM-11 stays open and waits in the decision packet (the partner team lead brings it).

## eval

| Row | Verdict | Evidence |
|---|---|---|
| R1–R7, R7a, R7b, R9–R18 | PASS | see manifest; R7b, R9, R12, R16, R17, R18 passed after the revise |
| R8 | FAIL | ASM-12 and ASM-13 open, asked this round |
| V1, V2, V3 | PASS | see manifest |
| V4 | FAIL critical | REQ-10 and OBJ-01 vs REQ-06 and REQ-24 (Q17); Q1 says "cancelled", REQ-23 says declined |
| V5 | FAIL should-fix | the prose cites "outline decision" and "the outline's actors" |
| H1 | PASS | exposure, state, data and input items hold |

Material FAILs: 1 (R8). Critical: 1 (V4). Handover: **no**.

**Recommendation: answer-questions.**
1. Q15, Q16 and Q17 are blocking and unanswered.
2. V4: the waiting path and the 10-minute line vs the automatic cancel's absence.
3. R8: ASM-12 and ASM-13 are open facts the clock decision rests on.

After the answers: a fresh round re-scores R8 and V4, and the revise folds each answer and fixes V5 (drop "outline" from the prose and align Q1's "cancelled" with REQ-23's declined).

## manifest

```json
{
  "id": "INIT-TIF-005",
  "stage": "candidate-1",
  "round": 2,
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
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A customer who orders gets, soon after, a clear answer\"; constraints: \"Budget: 4 weeks, by 31 March 2027\"; objective carried word for word in the manifest"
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
          "quote": "negative_paths CAP-01 waiting: {\"req\":\"REQ-01\",\"bound\":\"9 minutes after placement\"}; CAP-02 bound \"30 seconds after the deadline\""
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
          "verdict": "FAIL",
          "material": true,
          "quote": "ASM-12 \"The time the restaurant received an order is recorded today\" evidence none, status open; ASM-13 \"Showing the restaurant Tiffin's own earlier time limit ... \" evidence none, status open: both raised by Q9's answer, asked this round (Q15, Q16); ASM-11 open and waiting in the decision packet"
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
          "quote": "non-goals: \"Discovered, cut: a customer's own cancel of a waiting order ... one of the answers under the one-winner rule (REQ-08, PDC-18)\""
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
          "quote": "REQ-20 \"(MSG-12)\", REQ-06 refusal \"(MSG-14)\", REQ-14 refusal \"(MSG-15)\", REQ-21 \"needs an answer now\" (MSG-13): each has a message saying what happened and what to do"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-04 \"Nobody gave a final answer by the order's deadline and Tiffin or support cancelled it\"; REQ-14 support rejects or accepts before the deadline and cancels only at or after it (PDC-17)"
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
          "verdict": "PASS",
          "severity": "none",
          "quote": "nfr Migration: \"any already past its deadline is cancelled within 30 seconds of the start, the same rule as a restart (REQ-04)\"; REQ-04 \"within 30 seconds\"; REQ-05's four reasons are an enumerated list, not an either/or result"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "negative-path REQ-10 \"Status true; ends at the final answer, never later than 10 minutes\" and OBJ-01 \"Every order has a final answer ... by 10 minutes\" vs REQ-06 \"waiting orders then stay waiting\" and REQ-24 \"a restaurant not reached by then starts with the automatic cancel switched off\" (Q17); should-fix: Q1's recorded answer says \"as cancelled\", REQ-23 and STA-03 say declined"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "prose cites a walk-time paper: summary \"(outline decision PDC-03)\", job \"outline decision PDC-03\", actors \"(the outline's actors)\", constraints \"(outline decision PDC-01, ...)\""
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "state STA-04 mover \"Tiffin's clock, or support at or after the deadline\" = REQ-14; exposure 3 \"no customer name\" = REQ-13 \"(no customer name)\"; data_flows six entries each have a prose id"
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
    "action": "answer-questions",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "Q15, Q16 and Q17 are blocking and have an empty answer: ASM-12 and ASM-13 are checkable facts nobody has closed, and the paper holds the 10-minute line and the automatic cancel's absence together",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "V4: the waiting path says the customer's wait never passes 10 minutes while a stopped or unreached restaurant's orders stay waiting (Q17)",
        "rows": [
          "V4"
        ]
      },
      {
        "id": "3",
        "text": "R8: ASM-12 (a receipt time is recorded) and ASM-13 (Tiffin's own limit may be shown to the restaurant) are open code and legal facts the clock decision rests on",
        "rows": [
          "R8"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "needs-input"
  },
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-005/1.md",
      "commit": "3f73dc4d2624f17b466aa803394de3948518ee42",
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
