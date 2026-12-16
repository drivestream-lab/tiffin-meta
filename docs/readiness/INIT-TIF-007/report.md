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

# Readiness — INIT-TIF-007, round 4

## impact

Candidate 2 builds in tiffin-orders only (deadline, cancel at it, reason, time and late answer on the order). tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console and tiffin-couriers are not changed (Q12 to Q14). Candidate 1 changes tiffin-orders, tiffin-common and tiffin-customer-app.

## grounding

Catalogue seams only: tiffin-couriers and tiffin-restaurants read order-events; no payments service is in the catalogue (ASM-30). The Tech Lead and the Product Lead read the code for Q12 to Q14 (MAN-2493, MAN-2494, MAN-2495); nothing else is mapped as-built here.

## questions

Round 4 asked eight questions (docs/readiness/INIT-TIF-007/questions.md, Q12 to Q19), all answered acting for the owner and going to the decision packet: Q12 ASM-05 confirmed (one repo is enough; the cost is durable storage, a scheduler and an atomic claim inside tiffin-orders); Q13 ASM-33 confirmed (the accepted line reads "The restaurant is making your food."); Q14 ASM-34 confirmed (tiffin-couriers ignores everything except order.ready); Q15 shape A, cancel on silence; Q16 budget A, 1 repo and 1 wave; Q17 words C, today's lines with the wait-time and next-step words Later; Q18 states, exposure and Later items accepted as written; Q19 ASM-35 accepted-risk with a signal that can fail (more than 30% of silence-cancelled orders followed by a customer contact in 4 weeks, proposed, untested).

## eval

### Candidate 1

Unchanged since the last round (commit c547fc5): R1 to R18, V1 to V5 and H1 all PASS, `prd_lint` PASS. Material FAILs 0. Critical 0. Handover: yes. V6 is judged on the rival below.

### Candidate 2

`prd_lint` PASS. Material FAILs: 0. Critical: 2. Handover: no.

- **V4 (Critical).** ASM-13's default says the order "auto-rejects at the deadline"; this shape has only awaiting-answer, accepted and cancelled (STA-03). The size notes disagree with each other and with the 12 requirements.
- **H1 (Critical).** The manifest's ASM-29 default and callout say a new value is mapped to cancelled "in the contract (CTR-02)"; this candidate has no new value and no contract.
- **V3 (should fix).** REQ-07 "without a rebuild" does not say whether the settings are environment variables and a restart or a runtime store (Tech Lead, MAN-2493); CAP-04 "a failed refresh behaves as today" names no referent.
- **V5 (should fix).** CTR-02 is cited but not defined; the prose cites "candidate 1" and bare question numbers.
- **R16.** MSG-03 offers no next step. It scores PASS only because the owner's acting answer to Q17 accepts that as a named exception with a signal (Q19); the revised paper must record it so, and the Legal Adviser's check of the cancelled line on a silence cancel (ASM-25) stays open.

What the revise must fold: Q12 (ASM-05, ASM-06 confirmed; the storage, scheduler and claim cost in the constraints; the deadline job cancels only placed orders; the late answer is recorded in today's 409 branch), Q13 (MSG-02 words), Q14, Q15 to Q18 (PDC-23 to PDC-29 become decisions with source_stage readiness), and Q19 (ASM-35 with its signal, and the success measure may not see contacts of the kind "why was my order cancelled", so the reason-tag need, ASM-17, goes on the switch-on list).

### Comparison

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Shape | auto-timeout, new auto-rejected status and new words | cancel on silence, today's cancelled status |
| Budget | 3 repos, 1 wave | 1 repo, 1 wave (Q16) |
| What the customer is told | how long to wait, "didn't respond", what to do next | today's three lines; wait time and next step Later (Q17) |
| Handover | yes | no (V4, H1) |

### red-team

Kept from round 3 (the rival is candidate 2, drafted). The rival does the same job, removes the new shared status value, the app change and its new words, and fits 1 repo and 1 wave. What it gives up is told in ASM-35 (accepted, Q19).

### Recommendation

Revise candidate 2 (`/write-prd` revise), then run readiness again; promote is asked after both candidates are handover yes.

1. candidate 2 is handover no: V4 and H1 are Critical.
2. the answers to Q15 (shape) and Q16 (budget) are root decisions about candidate 2 that are not yet decisions in it; revise folds them with the other answers.

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 4,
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
  }
 ],
 "escalation": null,
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/1.md",
   "commit": "c547fc5",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/2.md",
   "commit": "1ca4e5612a0d",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-007.md",
   "commit": "48db94660c5868d13fc08dea3f04a76058ab15bd",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidates 1 and 2 are unsigned: both are drafts until the PRD gate",
   "effect": "findings of this round change candidate 2 before it can be promoted"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch yet",
   "effect": "if the outline changes, this PRD changes with it"
  }
 ],
 "read": [
  "docs/prd/INIT-TIF-007/1.md",
  "docs/prd/INIT-TIF-007/2.md",
  "docs/outline/INIT-TIF-007.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-007/report.md",
  "docs/readiness/INIT-TIF-007/questions.md"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01)\"; budget \"3 repos, 1 wave (PDC-03)\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-06 each list REQs (CAP-06: REQ-15, REQ-18); every REQ cites a CAP"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-16: \"gets one counted from the moment of the switch (the full setting, 5 minutes unless changed)\"; evidence type live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-08: \"how long they may wait at most\"; negative-paths CAP-01 waiting \"5 minutes (setting)\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"The customer: learns the outcome. The customer app offers no cancel today, so the customer does not cancel in this phase (ASM-32, refuted).\"",
     "material": true
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-01 tiffin-orders to tiffin-customer-app; CTR-02 tiffin-common to tiffin-orders"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations all \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input. None beyond what the order already carries (REQ-04)"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flow D1: kept on the order in the orders service; who can see it, retention and basis stated"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-32 \"refuted: the customer app order page shows one line of text and polls every 10 seconds, with no cancel button or handler\"; ASM-30 and ASM-31 \"open\" with payment-owner and support-lead owners (Q10, PDC-20)",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None.\""
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: five Won't items from the brief; Later: reminders, console queue, support reopen; \"Adjacent live PRD lines: none\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"the order is awaiting-answer and ... carries a response deadline\"; no control, layout or storage named"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "REQ-07: \"With it off, no order is auto-rejected, including an order that already carries a deadline: it stays awaiting-answer\"; REQ-16: \"Orders that already have a deadline keep it only while the outcome stays on\"",
     "material": true
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-orders, tiffin-common, tiffin-customer-app map to catalogue services"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has five numbered steps from the customer placing an order to the message; CAP-06 cites JRN-02 and JRN-05"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "guardrail: \"Restaurant acceptance share no more than 5 points below baseline... A late restaurant answer is recorded (REQ-04) but is not a measure\" (PDC-18)",
     "material": true
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-03: \"Your order was cancelled and will not be made.\" Does not say who cancelled; REQ-17 and JRN-06 are gone (Q7, Q11)",
     "material": true
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 mover: \"restaurant staff (accept or reject), the deadline passing\"; STA-03: \"the restaurant said no, or support cancelled\"",
     "material": true
    },
    "R18": {
     "verdict": "PASS",
     "quote": "SCP-01 and SCP-02 in; Later names reminders, console queue and support reopen word for word; repos tiffin-orders, tiffin-common, tiffin-customer-app fit PDC-03"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "MSG-01 to MSG-07 give words, no component or layout",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "Adjacent live PRD lines: none. No live PRD exists in docs/prd",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "nfr Performance: \"the customer app polls every 10 seconds... within 5 minutes and 10 seconds at most\"; no REQ points at an undefined message",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "REQ-07 off \"stays awaiting-answer\" agrees with REQ-16 \"keep it only while the outcome stays on\"; actors and STA-01 no longer name a customer cancel",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "D1: \"Decided in PDC-08.\" cites the decision id, not a bare Q number",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "absent: no red team ran, there is no rival",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "manifest ASM-15 kills_shape false, status_note \"The shape was replaced by the owner-level answer Q2 (PDC-13, ship dark), so this PRD no longer rests on ASM-15\"; ASM-32 refuted as in Q11; STA-01 and STA-03 movers match the app; guardrail no longer counts late answers (PDC-18)",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or 'restaurant didn't respond' (E1)",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "REQ-09: auto-rejected says the restaurant didn't respond"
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
     "quote": "movers: restaurant staff (accept or reject), the deadline passing"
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
     "quote": "cancelled: the restaurant said no, or support cancelled"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "STA-04",
     "quote": "auto-rejected: The deadline passed with no answer; a late restaurant answer changes nothing"
    }
   ],
   "pending_decisions": []
  },
  {
   "n": 2,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01)\"; budget 1 repo, 1 wave settled in question Q16"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-06 each list REQs; every REQ cites a CAP"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-03: \"the order becomes cancelled (today's status, no new value), and its outcome, reason (no response) and time are recorded\"; evidence live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative-paths CAP-01 waiting REQ-03 \"5 minutes (setting)\"; waiting shown as MSG-01"
    },
    "R5": {
     "verdict": "PASS",
     "material": true,
     "quote": "actors: customer, restaurant staff, support staff, the orders service, the payment owner; other readers settled in Q14"
    },
    "R6": {
     "verdict": "PASS",
     "quote": "contracts: \"N/A: no contract is added or changed ... a silence cancel is today's cancelled status\""
    },
    "R7": {
     "verdict": "PASS",
     "material": true,
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations all \"specified\""
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input. None beyond what the order already carries (REQ-04)"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flow D1: kept on the order in the orders service; who can see it, retention and basis stated"
    },
    "R8": {
     "verdict": "PASS",
     "material": true,
     "quote": "ASM-05 reopened, kill assumption, confirmed in question Q12 (Tech Lead, MAN-2493); ASM-33 confirmed in Q13; ASM-34 confirmed in Q14; ASM-35 accepted-risk in Q19 with its signal"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None.\"; MSG-02's words settled in Q13"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: five Won't items; Later names reminders, console queue, Cancel button, customer words, refresh words and support reopen; \"Adjacent live PRD lines: none\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"the order is awaiting-answer (today's placed status) and ... carries a response deadline\"; no control, layout or storage named"
    },
    "R12": {
     "verdict": "PASS",
     "material": true,
     "quote": "REQ-16 orders in flight at the switch; actors \"A silence-cancelled order drops off their tablet\"; ASM-34 readers settled in Q14"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-orders, tiffin-customer-app, tiffin-common, tiffin-restaurants, tiffin-console map to catalogue services"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has five numbered steps from the customer placing an order to the message; CAP-06 cites JRN-02 and JRN-05"
    },
    "R15": {
     "verdict": "PASS",
     "material": true,
     "quote": "guardrail: \"Restaurant acceptance share no more than 5 points below baseline\"; kill \"cancellations for silence ... exceed 20% of dinner-time orders for 2 consecutive weeks\" (PDC-10, PDC-18)"
    },
    "R16": {
     "verdict": "PASS",
     "material": true,
     "quote": "MSG-03: \"Your order was cancelled.\" offers no next step; the owner's acting answer to Q17 accepts it as a named exception with a signal (ASM-35, Q19); MSG-02 settled in Q13 as \"The restaurant is making your food.\""
    },
    "R17": {
     "verdict": "PASS",
     "material": true,
     "quote": "STA-01 mover \"restaurant staff (accept or reject), the deadline passing\"; STA-03: \"the restaurant said no, support cancelled, or the deadline passed with no answer\"; three states accepted in Q18"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "SCP-01 and SCP-02 in; Later names reminders, console queue word for word; repo tiffin-orders fits the budget of Q16"
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "MSG-01 to MSG-03 give the app's words, no component or layout"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "Adjacent live PRD lines: none. No live PRD exists in docs/prd"
    },
    "V3": {
     "verdict": "FAIL",
     "severity": "should-fix",
     "quote": "REQ-07 \"can be changed without a rebuild\" does not say settings by environment and restart or by a runtime store (Tech Lead, MAN-2493); CAP-04 \"a failed refresh behaves as today\" names no referent"
    },
    "V4": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "ASM-13 if_false: \"the order auto-rejects at the deadline\" against STA-03: this shape has no auto-rejected state; size note \"11 requirements\" and \"13 requirements\" against 12 REQs"
    },
    "V5": {
     "verdict": "FAIL",
     "severity": "should-fix",
     "quote": "ASM-29 if_false and callout cite \"CTR-02\", which this candidate does not define (contracts: N/A); prose cites \"candidate 1\" and bare Q numbers"
    },
    "V6": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "red team removes_cost \"the new shared status value, the customer app change and its new words\"; budget 1 repo, 1 wave below candidate 1's 3 and 1; same job"
    },
    "H1": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "manifest ASM-29 if_false: \"The new value is mapped to cancelled for those readers, which the Tech Lead states in the contract (CTR-02)\" against prose: no new status value and no contract; ASM-13 \"auto-rejects\""
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or cancelled, in the app's existing words (E1)",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "REQ-09: a cancelled order shows MSG-03 whoever or whatever ended it"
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
     "quote": "movers: restaurant staff (accept or reject), the deadline passing"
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
  "action": "revise",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 2 is handover no: V4 (ASM-13 says the order \"auto-rejects\", a state this shape does not have) and H1 (manifest ASM-29 cites CTR-02 and a new value that this candidate does not have) are Critical.",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "the answers to Q15 (shape) and Q16 (budget) are root decisions about candidate 2 that are not yet decisions in it (source_stage readiness): /write-prd revise folds them, with Q12 to Q14 and Q17 to Q19.",
    "candidate": 2
   }
  ]
 },
 "promote_decision": null,
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "findings"
 },
 "pending_decisions": [
  {
   "n": 2,
   "decision": "PDC-23",
   "q": "Q15"
  },
  {
   "n": 2,
   "decision": "PDC-24",
   "q": "Q16"
  },
  {
   "n": 2,
   "decision": "PDC-25",
   "q": "Q18"
  },
  {
   "n": 2,
   "decision": "PDC-26",
   "q": "Q18"
  },
  {
   "n": 2,
   "decision": "PDC-28",
   "q": "Q18"
  },
  {
   "n": 2,
   "decision": "PDC-29",
   "q": "Q12"
  }
 ]
}
```
