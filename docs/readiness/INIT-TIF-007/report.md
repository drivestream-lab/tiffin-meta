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

# Readiness — INIT-TIF-007, round 3

## impact

tiffin-orders (deadline, status, timer), tiffin-common (shared status type), tiffin-customer-app (waiting, yes or no; its words change from today's two lines). tiffin-restaurants and tiffin-console are not changed.

## grounding

Catalogue seams only: no payments service is in the catalogue, so the payment owner sits outside these repos (ASM-30). The Tech Lead read the customer app for Q11 (MAN-2485); nothing is mapped as-built here.

## questions

No question asked this round: every row scored, no blocking open question, and every open assumption already has an owner or was closed in rounds 1 and 2 (docs/readiness/INIT-TIF-007/questions.md, Q1 to Q11). Still open for others: ASM-01 to ASM-03 and ASM-17 to ASM-24 (support lead's baseline), ASM-11, ASM-12 and ASM-25 to ASM-27 (Legal Adviser), ASM-30 (payment owner, unnamed), ASM-31 (support lead). All answers given for the owner go to the decision packet before the gate.

## eval

### Candidate 1

R1 to R18, V1 to V6 and H1: all PASS (V6 N/A until a rival exists). Material FAILs: 0. Critical: 0. Lint: `prd_lint` PASS. Handover: yes.

The Product Lead decided the ASM-15 conflict in favour of `prd_lint` (MAN-2486): ASM-15 is `kills_shape: false`, refuted, its status_note citing Q2 and PDC-13, and `replaces: ASM-15` is dropped from Q2 (kind and answer unchanged). H1 does not depend on ASM-15 being a kill: the shape now rests on ASM-01 and ASM-05, not on a refund. The `readiness_lint` `replaces` rule and the `prd_lint` refuted-kill rule still cannot both hold for a replacement the PM decides in-round; the pin needs a fix and nobody edits it here (Chief of Staff issue).

### red-team

1. **Why.** Without this job the support lead's team keeps phoning restaurants at dinner time. Assumed: no baseline figures (ASM-01, ASM-19).
2. **Simplicity.** A dinner-time support rota is the no-build option; the brief says the team cannot keep up.
3. **Tradeoff.** A new shared status value other readers must tolerate (ASM-29), a changed customer app with new words (ASM-25), three repos, and a switch held off until the payment owner answers (ASM-30).
4. **Assumption.** Assumption: customers need "the restaurant didn't respond" told apart from "cancelled". Evidence: None.
5. **Failure.** Easy to un-build: the outcome is a setting (REQ-07).
6. **Alternative path (n=2, cancel on silence).** tiffin-orders alone cancels an order whose deadline passes with no answer, using today's cancelled status; reason, time and late answer are kept on the order (D1); the customer app shows its existing cancelled line. It removes the new shared status value, the app change and its new words. Budget 1 repo, 1 wave, below the candidate's 3 and 1. What holds in candidate 1: the setting, ship-dark and the payment dependency carry over unchanged.

### Recommendation

Draft the rival (`/write-prd` n=2). This item is large, so the rival is required and cannot be skipped.

1. candidate 1 is handover yes and no rival exists: the red team named one that does the same job in 1 repo and 1 wave.

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 3,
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
   "what": "candidate 1 is unsigned: it is a draft until the PRD gate",
   "effect": "findings of this round change it before it can be promoted"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch yet",
   "effect": "if the outline changes, this PRD changes with it"
  }
 ],
 "read": [
  "docs/prd/INIT-TIF-007/1.md",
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
  "action": "draft-rival",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 is handover yes (every row passes, prd_lint passes), so the red team ran; this item is large (3 repos), so the rival is required and cannot be skipped (rival-required).",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "the rival keeps the job and removes a cost named in the tradeoff: no new shared status value and no customer app change, within a smaller budget of 1 repo and 1 wave (tiffin-orders).",
    "candidate": 1
   }
  ]
 },
 "promote_decision": null,
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "pass"
 }
}
```
