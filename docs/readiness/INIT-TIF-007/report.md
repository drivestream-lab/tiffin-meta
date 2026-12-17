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

# Readiness — INIT-TIF-007, round 9

## impact

Candidate 2 builds in tiffin-orders only: a response deadline, the cancel at it, the reason, time and any late answer kept on the order, and a switch that is off at release. tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console and tiffin-couriers are not changed. Candidate 1 (auto-timeout) is stale after the reshape.

## grounding

Catalogue seams only: tiffin-couriers and tiffin-restaurants read order events; no payments service is in the catalogue (ASM-30). Nothing is mapped as-built here. ASM-07, ASM-13, ASM-14, ASM-29, ASM-37, ASM-39 and ASM-40 stay carried to grounding for the Tech Lead.

## questions

No question to the PM this round (the extra round the owner granted at Q22 B). Every plain answer of rounds 4 to 8 is folded in candidate 2 (Q13, Q14, Q19, Q23 B, Q24, Q25 A); the owner's cycle 1 packet answers are decisions PDC-38 to PDC-49 (source_stage owner, each replaced by its outline decision). Decision packet cycle 2 puts the five outline answers given by the Product Lead acting (outline Q1, Q2, Q4, Q8, Q9) to the owner as Q29 to Q33. Q32 records that "the PM does not sign on placeholders alone" no longer holds after Q24.

## eval

### Candidate 1

Stale, unchanged, handover no (R1, R8, R15, R17, R18; V4 critical), as in round 8.

### Candidate 2

`prd_lint` PASS. R15 now PASSES: the success measure counts "customer contacts asking whether their order will be made" in the outline's words and states the count is not widened; contacts about a silence-cancelled order are read separately (ASM-35, REQ-18, "charged" reports) and not put to the owner. ASM-38 closes overridden with the Product Lead as named contact (PDC-34, REQ-18); ASM-19 to ASM-24, ASM-43 to ASM-45 and ASM-48 to ASM-51 close overridden with declared placeholders (PDC-36); ASM-46, ASM-47, ASM-57 and ASM-58 stay open at their defaults (PDC-37). Every other row carries its round 8 verdict. Material FAILs 0. Critical 0. Handover: yes.

Carried and not changed: the second guardrail (no more than 10% late answers) is weak by the paper's own account (PDC-18) and the kill line detects restaurants answering less than baseline, not the harm named; both are the owner's outline words. Flagged for the Product Lead at the gate. The `re-asked` Q12 finding was ruled by the Product Lead in MAN-2507.

### Comparison

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Budget | 3 repos, 1 wave (outline now 1 repo) | 1 repo, 1 wave |
| Material FAILs | 5 | 0 |
| Handover | no | yes |

### red-team

Kept from round 3: the rival is candidate 2, same job as candidate 1, removing the new shared status value, the customer app change and its new words, in 1 repo and 1 wave. The owner promoted candidate 2 (Q21).

### Recommendation

Owner decides: resolve decision packet cycle 2 (Q29 to Q33), then promote candidate 2 (Q21).

1. candidate 2 is handover yes (R15 fixed, every row PASS); candidate 1 is handover no.
2. outline Q1, Q2, Q4, Q8 and Q9 were answered for the owner by the Product Lead acting and are not in the packet's answered entries yet (Q29 to Q33).

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 9,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R5",
    "R8",
    "R12",
    "R17",
    "V3",
    "V4",
    "V5",
    "H1"
   ]
  },
  {
   "round": 2,
   "action": "revise",
   "failed": [
    "R5",
    "R8",
    "R12",
    "R15",
    "R16",
    "R17",
    "V3",
    "V4",
    "V5",
    "H1"
   ]
  },
  {
   "round": 3,
   "action": "draft-rival",
   "failed": []
  },
  {
   "round": 4,
   "action": "revise",
   "failed": [
    "V3",
    "V4",
    "V5",
    "H1"
   ]
  },
  {
   "round": 5,
   "action": "owner-decides",
   "failed": [
    "V5"
   ]
  },
  {
   "round": 6,
   "action": "owner-decides",
   "failed": []
  },
  {
   "round": 7,
   "action": "reshape",
   "failed": [
    "R5",
    "R15",
    "R16"
   ]
  },
  {
   "round": 8,
   "action": "revise",
   "failed": [
    "R15"
   ]
  }
 ],
 "escalation": {
  "q": "Q22",
  "choice": "extend",
  "why": "The owner extends once: the failing rows fell to one (R15) and the fix is one decision about the counted thing; the owner answered B on the lettered card.",
  "extra_rounds": 1
 },
 "sources": [
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-007.md",
   "commit": "f3498bd9d1218b836237ae6e4b3fd9764ea1c8c0",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/2.md",
   "commit": "c197a4aadd6cb7df0d0d015c60c59e5fb6719677",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/1.md",
   "commit": "afa247cdb8a9f97556622e72b69b62316701b592",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidates 1 and 2 are unsigned: both are drafts until the PRD gate",
   "effect": "the live PRD is promoted from candidate 2 only after the owner resolves the decision packet"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch yet",
   "effect": "if the outline changes, this PRD changes with it"
  },
  {
   "source": "prd-candidate",
   "what": "readiness_lint re-asked: Q12 asks ASM-05 again for candidate 2; its reopens do not list ASM-05 and ASM-06",
   "effect": "lint-only: ASM-05 and ASM-06 are confirmed (Q12; Tech Lead MAN-2493), and prd_lint refuses a reopen of an assumption that is not open (bad-reopen); the Product Lead ruled to ship without them (MAN-2507); Q12 is not asked again; no requirement changes"
  }
 ],
 "read": [
  "config/service-catalog-drivestream-lab.yaml",
  "docs/outline/INIT-TIF-007.md",
  "docs/prd/INIT-TIF-007/1.md",
  "docs/prd/INIT-TIF-007/2.md",
  "docs/readiness/INIT-TIF-007/decisions.md",
  "docs/readiness/INIT-TIF-007/questions.md",
  "docs/readiness/INIT-TIF-007/report.md"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R2": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R6": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R11": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R1": {
     "verdict": "FAIL",
     "quote": "constraints: \"Budget: 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave (PDC-03)\"; the outline budget is now \"1 repo (tiffin-orders), 1 wave (Q3)\"",
     "material": true
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "prd_lint outline-assumption-lost: the outline's assumption \"restaurants often fail to answer at dinner time\" is not an ASM (from_outline), and 30 more",
     "material": true
    },
    "R15": {
     "verdict": "FAIL",
     "quote": "\"Kill assumption. Fails if auto-rejections exceed 20% of dinner-time orders for 2 consecutive weeks\"; the outline kill is \"silence-cancels more than 10 points above the measured dinner-time baseline for 2 weeks\"",
     "material": true
    },
    "R17": {
     "verdict": "FAIL",
     "quote": "states \"awaiting-answer, accepted, cancelled, auto-rejected\" (STA-04); the outline carries three states, silence is the cancelled status",
     "material": true
    },
    "R18": {
     "verdict": "FAIL",
     "quote": "prd_lint scope-lost: the outline's scope wait-time and next-step words for the customer (ASM-35, ASM-36), support reopen from the console is not carried",
     "material": true
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V6": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V4": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "candidate 1 constraints \"3 repos\" against the outline's \"1 repo\" and its summary \"silence means no, shown as 'restaurant didn't respond'\" against the outline's today's three lines"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1 manifest agrees with its own prose (PDC-08, REQ-18): success.counted \"customer contacts asking whether their order will be made\" = success-measure; D1 = nfr Privacy"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or 'restaurant didn't respond' (E1)",
     "holds": true,
     "prose_id": "PDC-07",
     "quote": "PDC-07 E1: the customer sees waiting, then yes or 'restaurant didn't respond' (Legal checks wording)"
    }
   ],
   "data_checks": [
    {
     "data": "order outcome, reason and time, and a late answer (D1)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-08",
     "quote": "Data flow D1: kept on the order in the orders service, retention with the order record, basis contract"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "STA-01 awaiting-answer"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "STA-03 cancelled"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "STA-04",
     "quote": "STA-04 auto-rejected"
    }
   ],
   "pending_decisions": []
  },
  {
   "n": 2,
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01)\"; why-now: \"the support lead's count for 1 to 10 Dec 2026 ... about 20% of dinner-time orders unanswered\"; evidence \"Status: assumed (ASM-01, ASM-43, ASM-44)\"; constraints \"Budget: 1 repo (tiffin-orders), 1 wave (PDC-24)\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-04 and CAP-06 each carry a REQ: \"REQ-03 | CAP-01\", \"REQ-09 | CAP-04\", \"REQ-15 | CAP-06\""
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-03: \"when the deadline passes and the restaurant has neither accepted nor rejected, the order becomes cancelled ... outcome, reason (no response) and time are recorded\"; evidence live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative-paths CAP-01 waiting: \"Silence ends in cancelled at the 5-minute bound (a setting), once the outcome is on\"; CAP-04 waiting: \"The wait ends at the deadline (5 minutes, a setting)\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Support staff: not changed in this phase ... the workaround is phoning the restaurant\"; \"Restaurant staff ... they are not shown it and cannot reopen it\""
    },
    "R6": {
     "verdict": "PASS",
     "quote": "contracts: \"N/A: no contract is added or changed ... this shape adds no value to it\""
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "\"Untrusted input. None beyond what the order already carries: the restaurant's answer comes from the existing tablet path and is only accepted while the order is awaiting-answer (REQ-04).\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "\"Data flow D1. Outcome, reason (no response) and time, and a late answer, are kept on the order in the orders service ... Retention: with the order record ... Basis: contract\""
    },
    "R8": {
     "verdict": "PASS",
     "quote": "assumptions ASM-01 to ASM-58 each with evidence, dependent REQs, default, confirm-by and status; outline items carried as from_outline (prd_lint PASS); \"ASM-38 ... open (this touches a customer's money: the Product Lead confirms before the PRD signs)\""
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None.\" and every guess-point is an ASM or PDC (ids.open_questions is empty)"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals Won't: \"payments and refunds: out of scope in the brief\"; \"Adjacent live PRD lines: none. No live PRD exists in docs/prd\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-07: \"they are environment variables of the orders service\" is the one HOW word; it states what \"without a rebuild\" means and was accepted in round 4 (PDC-29)"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors name customer, restaurant staff, support staff, the orders service and the payment owner; JRN-05 covers orders already waiting at the switch (REQ-16); \"Support staff: not changed ... does not see a silence-cancelled order\""
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: \"Orders service \u2192 tiffin-orders: owns the deadline, the cancel at it and D1\""
    },
    "R14": {
     "verdict": "PASS",
     "quote": "every CAP lists journeys: \"CAP-01 | ... | JRN-01, JRN-02, JRN-05\"; JRN-02 has five numbered steps ending \"the customer sees the cancelled line\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"customer contacts asking whether their order will be made, per 100 dinner-time orders ... These are the owner's words (outline Q8 A) and the count is not widened\"; the wider count is named as a separate reading (ASM-35, REQ-18) and not put to the owner"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-01 \"We've sent your order to the restaurant.\", MSG-02 \"The restaurant is making your food.\", MSG-03 \"Your order was cancelled.\"; next-step exception recorded: \"An accepted exception to the next-step bar, recorded in PDC-27\""
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 awaiting-answer, STA-02 accepted, STA-03 cancelled, as the outline: \"awaiting-answer, accepted, cancelled; silence is the cancelled status\"; lifecycle \"create in, change in, retire n/a, dependency-lost in (an offline tablet is silence, REQ-05)\""
    },
    "R18": {
     "verdict": "PASS",
     "quote": "scope.in SCP-01, SCP-02; Won't and Later carried: \"wait-time and next-step words for the customer\", \"support reopen from the console\", \"restaurant tablet reminders\", \"console queue and timer for support\"; budget \"1 repo (tiffin-orders), 1 wave\""
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-07 names environment variables only to define \"without a rebuild\"; MSG rows carry words, no component"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "\"Adjacent live PRD lines: none. No live PRD exists in docs/prd\"; no in-flight candidate supersedes anything"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "\"5 minutes (a setting)\", \"within 4 weeks\", \"more than 10 points ... for 2 weeks\": every speed word is bounded in its cell; the \"may\" in success-measure (\"contacts may fall less than under candidate 1\") is a remark, not a threshold"
    },
    "V4": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "summary \"The customer app, the shared status type, the tablet and the console are not touched\" agrees with constraints \"Nothing is built in tiffin-common, tiffin-customer-app, tiffin-restaurants or tiffin-console\" and with contracts \"N/A\""
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "every cited id (REQ-15, JRN-05, MSG-03, ASM-38, PDC-30) exists; no cite of another candidate's file or a walk-time paper"
    },
    "V6": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "no rival is judged in this round; the red team is kept (see red-team)"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "every manifest item agrees with the prose: success.counted_by \"actor\" = REQ-18 counts customer contacts; exposure E1 = REQ-09; D1 = nfr Privacy; STA-01 to STA-03 = states table; budget {1,1} = constraints; scope.later = non-goals Later"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or cancelled, in the app's existing words (E1)",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "REQ-09: a cancelled order shows MSG-03 whoever or whatever ended it; the customer is not told which"
    }
   ],
   "data_checks": [
    {
     "data": "order outcome, reason and time, and a late answer (D1)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-08",
     "quote": "Data flow D1: kept on the order in the orders service, retention with the order record, basis contract"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "awaiting-answer: The restaurant has not said yes or no and, with the silence outcome on, the deadline has not passed (today's placed status)"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted: The restaurant said yes."
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "cancelled: the restaurant said no, support cancelled, or the deadline passed with no answer"
    }
   ],
   "pending_decisions": []
  }
 ],
 "red_team": {
  "verdict": "RIVAL",
  "why": {
   "text": "Without this job support keeps phoning restaurants and customers keep calling; the support lead's account in the brief says so, but no figures exist (ASM-01, ASM-19)",
   "evidence": "assumed"
  },
  "simplicity": "The no-build version is a support rota at dinner time; the brief says the team cannot keep up, so it does not do the job.",
  "tradeoff": "Costs of candidate 1: a new shared status value other readers must tolerate (ASM-29); a changed customer app with new words that need a Legal check (ASM-25); three repos; a switch held off until the payment owner answers (ASM-30).",
  "assumption": "Customers need 'the restaurant didn't respond' told apart from 'cancelled'. Evidence: None.",
  "failure": "Easy to un-build: the outcome is a setting and turning it off returns to today (REQ-07); the shared status value stays in the type.",
  "alternative": "Rival n=2, cancel on silence: the orders service alone cancels an order whose deadline passes with no answer, using today's cancelled status; the reason (no response), time and any late answer are kept on the order (D1) and the customer app shows its existing cancelled line with no new status, no new words and no change to tiffin-common or the customer app. Same job: every order gets a yes or no within the deadline; the silence outcome stays off in production until the payment owner answers (ASM-30).",
  "removes_cost": "the new shared status value, the customer app change and its new words (two repos and the Legal check on new words)",
  "budget": {
   "repos": 1,
   "waves": 1
  },
  "same_job": true,
  "rival_shape": "cancel on silence: tiffin-orders alone cancels an order whose deadline passes with no answer, using today's cancelled status; no new shared status value, no customer app change"
 },
 "recommend": {
  "action": "owner-decides",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 2 is handover yes (R15 now carries the outline's words; every row PASS, prd_lint PASS), and candidate 1 is handover no (R1, R8, R15, R17, R18)",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "outline Q1, Q2, Q4, Q8 and Q9 were answered for the owner by the Product Lead acting and have no owner answer in the packet yet; they are put in decision packet cycle 2 as Q29 to Q33",
    "candidate": 2
   }
  ]
 },
 "promote_decision": {
  "q": "Q21",
  "chosen_n": 2,
  "why": "The owner chose candidate 2 in person, taking the recommendation, and gave no reason of their own beyond it.",
  "answers": []
 },
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "needs-input"
 },
 "folds": [
  {
   "q": "Q13",
   "option": "A",
   "change": "ASM-33 is confirmed: the order page shows \"The restaurant is making your food.\" for an accepted order (tiffin-customer-app/app/orders/[id]/page.tsx:7); MSG-02 uses those words",
   "targets": [
    "ASM-33",
    "MSG-02"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q14",
   "option": "A",
   "change": "ASM-34 is confirmed: tiffin-couriers ignores every event but order.ready and tiffin-restaurants clears the order on any event that is not placed",
   "targets": [
    "ASM-34",
    "REQ-03"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q19",
   "option": "A",
   "change": "ASM-35 is accepted-risk, confirm-by the Product Lead at release, shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch",
   "targets": [
    "ASM-35"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q23",
   "option": "B",
   "change": "ASM-38 closes overridden by the owner with a named contact: until a payment owner is named the support lead sends every contact from a customer charged for a silence-cancelled order to the Product Lead; the go checklist in REQ-18 records the contact and the routing rule; a real report turns the switch off and returns the question to the owner",
   "targets": [
    "ASM-38",
    "REQ-18"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q24",
   "option": "A",
   "change": "The baseline and declared figures (ASM-19 to ASM-24, ASM-43 to ASM-45, ASM-48 to ASM-51) close overridden by the owner: the figures and every threshold stay declared placeholders, re-set from real use after release; the PRD no longer waits for the support lead's data before the gate",
   "targets": [
    "ASM-19",
    "ASM-43",
    "ASM-44"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q25",
   "option": "A",
   "change": "ASM-46, ASM-47, ASM-57 and ASM-58 stay open at their defaults for after release and block nothing",
   "targets": [
    "ASM-46",
    "ASM-47",
    "ASM-57"
   ],
   "closes": [],
   "new": []
  }
 ]
}
```
