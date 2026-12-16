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

# Readiness — INIT-TIF-007, round 2

## impact

tiffin-orders (deadline, status, timer), tiffin-common (shared status type), tiffin-customer-app (waiting, yes or no; its words change from today's two lines). tiffin-restaurants and tiffin-console are not changed.

## grounding

Catalogue seams only: no payments service is in the catalogue, so the payment owner sits outside these repos (ASM-30). The Tech Lead read the customer app for Q11 (MAN-2485); nothing is mapped as-built here.

## questions

Five questions this round, all answered (docs/readiness/INIT-TIF-007/questions.md); all five came from this round's scoring, none was asked in round 1. Q7: the customer's own cancel shows MSG-03 (moot after Q11). Q8: drop the late-answer guardrail, keep acceptance share and the 20% kill threshold. Q9: off means off, orders already carrying a deadline included. Q10: ASM-30 and ASM-31 stay open with owners, ASM-32 checked now. Q11: ASM-32 refuted, the customer app has no cancel. Every answer was given on the owner's behalf (acting) and goes to the owner in the decision packet before the gate. Open for the owner: ASM-01 to ASM-03 and ASM-17 to ASM-24 (baseline, support lead), ASM-11, ASM-12 and ASM-25 to ASM-27 (Legal Adviser), ASM-30 (payment owner, unnamed), ASM-31 (support lead).

## eval

### Candidate 1

R1 to R18: FAIL R5, R8, R12, R15, R16, R17 (all material). V3 critical, V4 critical, V5 should-fix. H1 critical. Material FAILs: 6. Critical: 3. Handover: no. Lint: `prd_lint` PASS.

The round 1 failures are fixed: the payment ship-dark path, the console reopen move to Later, the status wording and the assumption ids now hold. What is left is new surface that the revision itself added (the customer cancel), a guardrail the design makes true, and an in-flight gap at the switch.

### Recommendation

Revise candidate 1 (`/write-prd` revise). No rival is drafted before the candidate is handover yes.

1. candidate 1 FAIL R5, R8, R16, R17, V3, V4 and H1: Q11 refuted ASM-32, so REQ-17, JRN-06, the customer-cancel row, the actors line, the STA-01 mover and the STA-03 meaning go; Q7's MSG-03 answer then applies to restaurant and support cancels alone.
2. candidate 1 FAIL R15 and H1: Q8 drops the late-answer guardrail; keep acceptance share and the 20% kill threshold, record the late answer in REQ-04 as data only, and restate the reopen trigger on support contacts (ASM-17, ASM-31).
3. candidate 1 FAIL R12 and V4: Q9 sets REQ-07 and REQ-16 so that with the outcome off no order is auto-rejected, including one that already carries a deadline.
4. candidate 1 FAIL R8 and H1: ASM-15 must keep `kills_shape: true` in the manifest (it is the refuted kill assumption Q2 replaces, `bad-replaces`); ASM-32 refuted; ASM-30 and ASM-31 open with owners (Q10).
5. candidate 1 FAIL V5 and V3: D1 cites a bare Q number; nfr Performance lacks a refresh duration (the app polls every 10 seconds); the customer app words change to MSG-01 and MSG-03.

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 2,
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
  }
 ],
 "escalation": null,
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/1.md",
   "commit": "3e704cec186efe838eba5e10447b7ed1daa091ca",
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
     "verdict": "FAIL",
     "quote": "actors: \"The customer: learns the outcome; may cancel while waiting\" and REQ-17; Tech Lead (MAN-2485): the customer app has no cancel button or handler, so this actor and action pair is not possible today",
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
     "verdict": "FAIL",
     "quote": "ASM-32 status \"carried to grounding\" while Q11 answered refuted (Tech Lead, MAN-2485); ASM-30 and ASM-31 have no close put to the owner before this round (now Q10)",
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
     "verdict": "FAIL",
     "quote": "REQ-16: \"Orders that already have a deadline keep it\" vs REQ-07: \"With it off, an unanswered order stays awaiting-answer\" and nfr Rollback \"returns to today's behaviour\": the order in flight at a switch-off has no stated outcome (Q9)",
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
     "verdict": "FAIL",
     "quote": "success.guardrail: \"no more than 10% of auto-rejected orders answered by the restaurant within 10 minutes after the deadline (counted from D1)\" vs actors: auto-rejected order \"drops off their tablet\" (Tech Lead, MAN-2476): the count reads near zero by design (Q8)",
     "material": true
    },
    "R16": {
     "verdict": "FAIL",
     "quote": "REQ-17: \"the customer sees the cancel as they do today\" and JRN-06 step 3: no MSG defines it; today the app shows \"Your order was cancelled.\" (MAN-2485), not MSG-03",
     "material": true
    },
    "R17": {
     "verdict": "FAIL",
     "quote": "STA-03: \"the restaurant said no, the customer cancelled, or support cancelled\" and STA-01 mover \"the customer cancelling\": the customer app has no cancel (MAN-2485), so the meaning and mover are not true today",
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
     "verdict": "FAIL",
     "quote": "REQ-17: \"sees the cancel as they do today\" (a dangling reference, spec would guess a customer-visible message); nfr Performance: \"plus the time to refresh the status\" has no duration",
     "severity": "critical"
    },
    "V4": {
     "verdict": "FAIL",
     "quote": "actors: \"may cancel while waiting\" and STA-01 mover \"the customer cancelling\" vs the customer app with no cancel (MAN-2485); REQ-07 off \"stays awaiting-answer\" vs REQ-16 \"keep it\" (Q9)",
     "severity": "critical"
    },
    "V5": {
     "verdict": "FAIL",
     "quote": "data flow D1: \"Decided in PDC-08 (Q6 of the outline)\" cites a walk-time paper by a bare Q number",
     "severity": "should-fix"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "absent: no red team ran, there is no rival",
     "severity": "none"
    },
    "H1": {
     "verdict": "FAIL",
     "quote": "manifest assumptions ASM-32 status \"carried\" vs Q11 refuted; ids.states STA-01 mover \"the customer cancelling\" and STA-03 \"the customer cancelled\" vs prose of the customer app; manifest assumptions ASM-15 kills_shape false though the outline and candidate round 1 had it true and Q1 called it a kill assumption (Q2 replaces it); success.guardrail late answers vs actors \"drops off their tablet\"",
     "severity": "critical"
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
     "holds": false,
     "prose_id": "STA-01",
     "quote": "mover: restaurant staff, the customer cancelling, the deadline passing; the customer app has no cancel (MAN-2485)"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted: the restaurant said yes; REQ-02 and MSG-02 use it so"
    },
    {
     "id": "STA-03",
     "holds": false,
     "prose_id": "STA-03",
     "quote": "meaning: the restaurant said no, the customer cancelled, or support cancelled; the customer cannot cancel today (MAN-2485)"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "STA-04",
     "quote": "STA-04 auto-rejected: the deadline passed with no answer; REQ-03 and MSG-04 use it so"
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
    "text": "candidate 1 FAIL R5, R8, R16, R17, V3, V4 and H1: Q11 refuted ASM-32 (the customer app has no cancel), so REQ-17, JRN-06, the customer-cancel row of the negative paths, the actors line, the STA-01 mover and the STA-03 meaning go; Q7's MSG-03 answer then applies to the restaurant and support cancel alone",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 FAIL R15 and H1: Q8 drops the late-answer guardrail; keep acceptance share and the 20% kill threshold, record the late answer in REQ-04 as data only, and restate the support-reopen Later trigger on support contacts about auto-rejected orders (ASM-17, ASM-31)",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "candidate 1 FAIL R12 and V4: Q9 sets REQ-07 and REQ-16 so that with the outcome off no order is auto-rejected, including one that already carries a deadline, and a changed deadline value applies only to orders that get a deadline after the change",
    "candidate": 1
   },
   {
    "id": "4",
    "text": "candidate 1 FAIL R8 and H1: ASM-15 must keep kills_shape true in the manifest (the refuted kill assumption Q2 replaces, bad-replaces); ASM-32 is refuted and ASM-30 and ASM-31 are open with owners (Q10); the payment owner is not named and the support baseline is not in, so the PRD stays unsigned on both",
    "candidate": 1
   },
   {
    "id": "5",
    "text": "candidate 1 FAIL V5 and V3: D1 cites the outline by a bare Q number, and nfr Performance has no duration for the refresh (the customer app polls every 10 seconds, MAN-2485); also the customer app words today (\"We've sent your order to the restaurant.\", \"Your order was cancelled.\") change to MSG-01 and MSG-03, which the PRD should say",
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
