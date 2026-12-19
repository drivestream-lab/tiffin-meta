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

# INIT-TIF-014 - Readiness report, round 2

## impact

Candidate 1 touches tiffin-orders (the sweeper, the stamp and reason, the refused late accept, the switch), tiffin-customer-app (waiting text and result) and tiffin-restaurants (the refused-accept message): 3 repos, 1 wave, inside the budget. Restaurants, a third party, gain a new obligation; support and operations keep today's tools. No other live PRD exists.

## grounding

Catalogue seams only (config/service-catalog-drivestream-lab.yaml): tiffin-orders owns an order's life; tiffin-customer-app shows its state; tiffin-restaurants shows the tablet; tiffin-console and tiffin-common are untouched (ASM-17, carried to grounding with the Tech Lead). As-built code is mapped by /ground-prd after the gate, not here.

## questions

Round 2 asked one question, Q6: is nothing charged before the restaurant accepts (ASM-18)? The Release & Ops Lead (MAN-2765) could not confirm or refute it and will have payments check the provider's records before signing, so it is recorded as open and waits for the PRD gate. The lint finding is not a product question: the Product Lead (MAN-2764) answered A, a lint limitation, set aside. Round 1's five answers (Q1 to Q5 in docs/readiness/INIT-TIF-014/questions.md) are all folded into candidate 1 at 622a0391758d: Q1 as PDC-11 and REQ-06, Q2 as ASM-02 accepted-risk, Q3 as 10 to 11 minutes in REQ-01, REQ-17 and nfr Performance, Q4 as PDC-12, Q5 as ASM-01, 03, 04, 05, 07, 08, 10, 11, 12, 13 accepted-risk with ASM-09 merged into ASM-03. The Release & Ops Lead said "not checked" on ASM-14 and ASM-15 (MAN-2748); both and ASM-16 and ASM-18 stay open for the PRD gate, each with its owner. Do not sign the PRD while the wording is in review.

## eval

### Candidate 1

Handover **no**: one material FAIL, R8, and no Critical. The only evidence is prd_lint's `outline-assumption-lost`; all other rows pass, and R3, R12, R16, R18, V3 and V4 now pass with the round 1 answers folded. R8's prose is sound (ASM-03 carries both outline wordings and the Q5 merge is written in its status note), but the lint reads only `from_outline` and a lint finding fails its row (checks rule 9). The Product Lead judged the finding a lint limitation (MAN-2764, answered A) and it is recorded as a callout; the paper was not bent to pass it. Revise cannot clear it without splitting one fact across two ids; the pin owner needs a field for a merged outline assumption.

## manifest

```json
{
  "id": "INIT-TIF-014",
  "round": 2,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R3",
        "R8",
        "R12",
        "R16",
        "R18",
        "V3",
        "V4"
      ]
    }
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-014/1.md",
    "docs/outline/INIT-TIF-014.md",
    "docs/readiness/INIT-TIF-014/questions.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A customer who has placed an order learns, soon after, whether the restaurant will make it, even when the restaurant does not answer\"; \"Budget: 3 repos (tiffin-orders, tiffin-customer-app, tiffin-restaurants), 1 wave (PDC-03, Q3)\" (constraints)"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01 \u2192 REQ-01 to REQ-08; CAP-02 \u2192 REQ-09 to REQ-11; CAP-03 \u2192 REQ-12 to REQ-15; CAP-04 \u2192 REQ-16; CAP-05 \u2192 REQ-17 to REQ-20"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"between 10 and 11 minutes after it was placed\"; REQ-17: \"At the next sweep (at most a minute later) no further automatic declines happen\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-01 waiting: {\"req\": \"REQ-01\", \"bound\": \"10 minutes\"}; REQ-05 error; REQ-06 unavailable; REQ-07 repeat; REQ-08 partial"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff (third party), Support agent, Operations staff; JRN-04 support, JRN-05 operations"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 provider tiffin-orders consumer tiffin-customer-app; CTR-02 provider tiffin-orders consumer tiffin-restaurants, \"The refusal carries a message, never an unexplained error (MSG-05)\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr areas: security, reliability, performance, observability, privacy, migration, rollback, operations all \"specified\"",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "untrusted_input: [] and nfr Security: \"Untrusted input: none is rendered, stored or forwarded as new\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows: \"a decline stamp and a cancel reason (a fixed code, never free text) on each order\" to server-store with who_can_see, retention, basis (PDC-07); nfr Privacy names the stamp and reason"
        },
        "R8": {
          "verdict": "FAIL",
          "quote": "prd_lint: \"outline-assumption-lost: the outline's assumption 'a manual support tally exists from two weeks before release' is not an ASM (from_outline)\"; ASM-03 carries both wordings (\"one fact, which the outline stated twice\") as from_outline + also_from_outline, which prd_lint does not read. Every other ASM has evidence, dependent REQs, default if false, confirm-by and status (ASM-02 accepted-risk with shown_false_by; ASM-14, ASM-15, ASM-16, ASM-18 open to prd-gate; ASM-06, ASM-17 open to grounding). Product Lead (MAN-2764): the finding is a lint limitation, set aside; readiness cannot pass a row the lint fails (rule 9)."
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: \"None. The fallback rule (PDC-11) is an owner-pending decision (readiness Q1, answered by the Product Lead acting)\"; ids.open_questions: []"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"Adjacent live PRD lines: none; `docs/prd/` holds no live PRD\"; Won't and Later each carry a why"
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01 to REQ-20 state conditions and observable results with no control, store or route named"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "constraints: \"Release condition (no build task, PDC-12): the automatic decline is not switched on until restaurants have had written notice that an order unanswered for 10 minutes is declined\"; REQ-06 outage; REQ-15 old records; REQ-18 orders in flight at switch-on"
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
          "quote": "success_measure: \"Counted by the support agent, in support's manual tally: contacts about unanswered orders per 100 orders\"; Guardrail \"falls by no more than 5 percentage points\"; Kill \"fewer than 2 such contacts per 100 orders in the pre-release tally, read at the release gate\""
        },
        "R16": {
          "verdict": "PASS",
          "quote": "MSG-05: \"the customer will be told and can reorder\" agrees with REQ-13: \"The next time the customer opens or refreshes the order they see the result\"; JRN-03 step 3 \"the customer will be told\"; MSG-09 covers the outage wait"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 waiting, STA-02 accepted, STA-03 declined-by-restaurant, STA-04 declined-automatically, STA-05 cancelled, each with meaning and mover; lifecycle \"create in; change in; retire n/a; dependency lost in\" (PDC-08, PDC-09)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "scope.in SCP-01 to SCP-05 carried; discovered: \"written notice to restaurants before switch-on\" cost 0 repos 0 waves, choice bring-in, decision PDC-12 (readiness Q4)"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ-01 to REQ-20 and MSG-01 to MSG-10 state results and wording rules, no component, colour or layout",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "\"Adjacent live PRD lines: none; `docs/prd/` holds no live PRD\" (non-goals); adjacent: []",
          "severity": "none"
        },
        "V3": {
          "verdict": "PASS",
          "quote": "REQ-01 \"between 10 and 11 minutes\"; REQ-17 \"at most a minute later\"; CAP-05 \"stops the automatic decline at the next sweep\" (no \"quickly\" left in a REQ, CAP or nfr cell)",
          "severity": "none"
        },
        "V4": {
          "verdict": "PASS",
          "quote": "MSG-05 \"will be told\", JRN-03 step 3 \"will be told\" and REQ-13 \"next time the customer opens or refreshes the order\" agree; nfr Performance \"between 10 and 11 minutes\" agrees with REQ-01",
          "severity": "none"
        },
        "V5": {
          "verdict": "PASS",
          "quote": "every cited id exists in the candidate (PDC-01 to PDC-12, ASM-01 to ASM-18, MSG-01 to MSG-10, REQ-01 to REQ-20)",
          "severity": "none"
        },
        "V6": {
          "verdict": "PASS",
          "quote": "red_team: null; no rival exists to judge",
          "severity": "none"
        },
        "H1": {
          "verdict": "PASS",
          "quote": "success.counted_by \"actor\" = success_measure \"Counted by the support agent\"; exposures E1 to E3 match MSG-04, MSG-05, MSG-10; data_flows D1 matches REQ-03; STA-04 meaning agrees with REQ-01 and REQ-13; ASM-02 kills_shape true matches the shape's kill rule",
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
          "data": "a decline stamp and a cancel reason (a fixed code, never free text) on each order",
          "to": "server-store",
          "holds": true,
          "prose_id": "REQ-03",
          "quote": "REQ-03: The order carries a decline stamp and a cancel reason that tell an automatic decline apart from a rejection, a customer cancel and a support cancel; nfr Privacy: \"The decline reason is a fixed code, never free text\""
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
        "text": "candidate 1 fails R8 on one lint finding only: prd_lint reports outline-assumption-lost for 'a manual support tally exists from two weeks before release'; ASM-03 carries it as also_from_outline, which the lint does not read, and a lint finding fails its row whatever the prose says (checks rule 9). Every other row passes.",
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
      "commit": "622a0391758d643f14d9b65b8e1e3aab8885cfc7",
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
      "what": "outline-assumption-lost (prd_lint) for 'a manual support tally exists from two weeks before release': one fact the outline stated twice, merged into ASM-03 as readiness Q5 decided; the lint reads only from_outline and the pin has no field for a merged outline assumption",
      "effect": "the Product Lead (MAN-2764) judged it a lint limitation and set it aside; the paper is unchanged and R8 still FAILs because the lint fails it"
    },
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
