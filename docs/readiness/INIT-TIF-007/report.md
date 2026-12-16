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

R1 to R18, V1 to V6 and H1: all PASS (V6 N/A). Material FAILs: 0. Critical: 0. Lint: `prd_lint` FAIL, one finding, `refuted-kill-assumption: ASM-15`. Handover: no, on that finding alone.

The five round 2 findings are fixed: the customer cancel is gone (REQ-17, JRN-06, STA-01 and STA-03 movers; ASM-32 refuted), the late-answer guardrail is dropped (PDC-18), off means off (REQ-07, REQ-16), ASM-30 and ASM-31 are open with owners, D1 cites PDC-08 and Performance states the 10-second poll.

**The two checks disagree on ASM-15, and `prd_lint` is the one that is wrong for this case.** ASM-15 was a kill assumption in the outline and is refuted (Tech Lead, MAN-2473). The Product Lead decided its replacement inside the same job (Q2, `replaces: ASM-15`, ship dark), which the run-readiness skill allows: the candidate is revised, not reshaped. `readiness_lint` honours that and requires the assumption to stay a refuted kill assumption (`bad-replaces` otherwise). `prd_lint` refuses any refuted assumption with `kills_shape: true` and never reads `questions.md`, so it cannot see the replacement. Setting `kills_shape: false` to pass `prd_lint` would make the paper say ASM-15 never killed the shape, so the paper stays true and this is escalated to the Product Lead. The same finding will come back at the PRD gate and at promote.

### Recommendation

Revise is what the facts derive (a lint finding makes handover no), but there is nothing in the paper to revise.

1. candidate 1 passes every row; its handover is no only because of `refuted-kill-assumption: ASM-15`, which `readiness_lint` and `prd_lint` judge in opposite ways. The Product Lead decides: change `prd_lint` to accept a refuted kill assumption an answered scope-change or shape question replaces, or change the rule for what Q2 may replace. No rival is drafted before the candidate is handover yes.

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
   "commit": "8a3bc1b4b31fa61422f0030157e09bff2fdfe564",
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
   "handover": "no",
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
     "quote": "ASM-32 refuted in the manifest as in Q11; STA-01 and STA-03 movers match the app; guardrail no longer counts late answers (PDC-18); ASM-15 kills_shape true, refuted, replaced by Q2 (PDC-13)",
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
 "red_team": null,
 "recommend": {
  "action": "revise",
  "n": 1,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 passes every R, V and H1 row this round (the five round 2 findings are fixed); its handover is no only because prd_lint reports refuted-kill-assumption: ASM-15, which maps to no row. ASM-15 must stay kills_shape true: Q2 replaces it (bad-replaces otherwise, run-readiness skill step 4), and readiness_lint reads the refused assumption from the manifest. The two checks cannot both pass on this paper; the Product Lead decides which is wrong (issue opened this round). Revise is the derived step, but write-prd has nothing to change until that is decided.",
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
