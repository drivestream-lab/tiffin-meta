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

# Readiness — INIT-TIF-007, round 5

## impact

Candidate 2 builds in tiffin-orders only (deadline, cancel at it, reason, time and late answer on the order, a switch). tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console and tiffin-couriers are not changed. Candidate 1 changes tiffin-orders, tiffin-common and tiffin-customer-app.

## grounding

Catalogue seams only: tiffin-couriers and tiffin-restaurants read order-events; no payments service is in the catalogue (ASM-30). Nothing is mapped as-built here; ASM-13, ASM-14, ASM-07, ASM-29 and ASM-37 are carried to grounding for the Tech Lead.

## questions

Round 5 is the loop's cap (max-rounds 5), so its two questions were escalations and were put to the owner in person (docs/readiness/INIT-TIF-007/questions.md). Q20 (assumptions ASM-36 and ASM-37): the owner chose A, so ASM-36 is accepted-risk with the 30% signal of ASM-35 and ASM-37 is carried to grounding; the fold is in the manifest. Q21 (promote): the owner chose candidate 2, as recommended, and gave no reason of their own.

In plain words, for the owner: the person is a customer who has ordered and is waiting. The phase builds, in the orders service only, a 5-minute deadline: if the restaurant says nothing, the order is cancelled and the customer sees the app's own "Your order was cancelled." It ships switched off in production until the payment owner says how a customer's money is released. Still assumed: that silence at dinner time is common (no figures yet), that customers tolerate a bare cancelled line (a 30% contact signal would show otherwise), and that the orders service returns exactly "accepted". Set aside: telling the customer how long to wait or why (Later, candidate 1 does it at the cost of three repos), support seeing and reopening a cancelled order (Later), and anything about payment (out of scope).

## eval

### Candidate 1

Unchanged since the last round (commit c547fc5, file at afa247c): R1 to R18, V1 to V5 and H1 all PASS, `prd_lint` PASS. Material FAILs 0. Critical 0. Handover: yes.

### Candidate 2

`prd_lint` PASS. Material FAILs: 0. Critical: 0. Handover: yes. The round 4 Critical findings are fixed: V4 (ASM-13 now says cancelled; the size note is 12 requirements over 5 capabilities) and H1 (ASM-29 no longer cites a new value or CTR-02). V3 is fixed (REQ-07 picks environment variables and a restart; the failed refresh is stated as unchanged). R16 passes on the accepted exception of PDC-27 with its signal (ASM-35, ASM-36); the Legal Adviser's check of the cancelled line on a silence cancel is still open (ASM-25) and must neither promise nor imply a refund.

A lint finding stays open: `re-asked` — Q12 asks assumption ASM-05 again for candidate 2 although Q4 settled it for candidate 1, because candidate 2's `reopens` no longer lists ASM-05 and ASM-06 (its shape changes the repo count from three to one, so the question was a different fact). I scored R8 PASS because Q12 is answered with the Tech Lead's source (MAN-2493) and ASM-05 is confirmed with it; the fix is two lines in candidate 2's `reopens` (ASM-05 and ASM-06, why: this shape needs one repo, not three) with no change to any requirement. The Product Lead decides whether that goes in before promote or the finding is accepted.

One should-fix remains (V5): the prose still names candidate 1 in places, and PDC-18 and PDC-19 still say "auto-rejected" for a state this candidate has no STA for and are not marked replaced. Promote cleans the wording; no requirement changes.

### Comparison

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Shape | auto-timeout, new auto-rejected status and new words | cancel on silence, today's cancelled status |
| Budget | 3 repos, 1 wave | 1 repo, 1 wave |
| What the customer is told | how long to wait, "didn't respond", what to do next | today's three lines; wait time and next step Later |
| Handover | yes | yes (V5 should-fix) |

### red-team

Kept from round 3 (the rival is candidate 2, drafted). The rival does the same job, removes the new shared status value, the app change and its new words, and fits 1 repo and 1 wave. What it gives up is told in ASM-35 and ASM-36.

### Recommendation

Both candidates are handover yes and the owner chose candidate 2 (Q21). Q12 to Q19 and the earlier questions were answered acting and have no owner's answer yet, so the next step is the owner resolving the decision packet (docs/readiness/INIT-TIF-007/decisions.md) before the gate.

1. candidates 1 and 2 are both handover yes, so the promote question was asked and answered (Q21, candidate 2).
2. the questions answered acting for the owner (Q1 to Q19) have no owner's answer in the packet yet.

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 5,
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
  }
 ],
 "escalation": null,
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/1.md",
   "commit": "afa247cdb8a9f97556622e72b69b62316701b592",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/2.md",
   "commit": "20836cf45f970c1b6fbcabc3bf622300b9ca575d",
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
   "effect": "the live PRD is promoted from candidate 2 only after the owner resolves the decision packet"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch yet",
   "effect": "if the outline changes, this PRD changes with it"
  },
  {
   "source": "prd-candidate",
   "what": "candidate 2 has a V5 should-fix: prose names candidate 1 and PDC-18, PDC-19 name auto-rejected",
   "effect": "promote cleans the wording; no requirement changes"
  },
  {
   "source": "prd-candidate",
   "what": "readiness_lint re-asked: Q12 asks ASM-05 again; candidate 2's reopens dropped ASM-05 and ASM-06",
   "effect": "two lines in candidate 2's reopens (this shape needs one repo, not three) clear it; no requirement changes"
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
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01)\"; budget \"1 repo (tiffin-orders), 1 wave (PDC-24; below candidate 1's 3 repos and 1 wave)\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01, CAP-02, CAP-03, CAP-04 and CAP-06 each list REQs in the capabilities table; every REQ-01 to REQ-18 row cites a CAP"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-03: \"the order becomes cancelled (today's status, no new value), and its outcome, reason (no response) and time are recorded on the order (D1)\"; evidence live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative-paths CAP-01 waiting: \"Silence ends in cancelled at the 5-minute bound (a setting), once the outcome is on\"; CAP-04 error: \"Unchanged and out of scope: this phase does not change what the app shows when a refresh fails\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: customer, restaurant staff (\"cannot reopen it\"), support staff (\"does not see a silence-cancelled order\"), the orders service, the payment owner",
     "material": true
    },
    "R6": {
     "verdict": "PASS",
     "quote": "contracts: \"N/A: no contract is added or changed ... a silence cancel is today's cancelled status\""
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations all \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "Untrusted input. \"None beyond what the order already carries: the restaurant's answer ... is only accepted while the order is awaiting-answer (REQ-04)\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flow D1: kept on the order in the orders service; who can see it (\"neither the console nor the restaurant tablet\"), retention, basis contract"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-05 and ASM-06 \"confirmed\" with the Tech Lead's source (app/routes.py:34-52, MAN-2493); ASM-33 and ASM-34 confirmed with sources; ASM-35 \"accepted-risk\" with shown_false_by; ASM-37 \"carried to grounding\" with if_false; every outline assumption is an ASM",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None.\"; MSG words settled in the owner's Q13 answer and PDC-27"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: five Won't items from the brief; Later names reminders, console queue, Cancel button, wait-time words, refresh words and support reopen; \"Adjacent live PRD lines: none\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"the order is awaiting-answer (today's placed status) and ... carries a response deadline\"; REQ-07 names settings as environment variables and a restart, as a requirement on how a change is applied, not a design"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "REQ-16 orders in flight at the switch; actors \"A silence-cancelled order drops off their tablet\"; REQ-18 switch-on checklist; ASM-34 other readers confirmed",
     "material": true
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-orders, tiffin-customer-app, tiffin-common, tiffin-restaurants, tiffin-console map to catalogue services"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has five numbered steps from the customer placing an order to MSG-03; CAP-06 cites JRN-02 and JRN-05"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success: \"customer contacts about the outcome of a dinner-time order, per 100 dinner-time orders, fall against the baseline by at least 50% ... within 4 weeks of the silence outcome being switched on\"; guardrail \"acceptance share no more than 5 points below baseline\"; kill \"cancellations for silence ... exceed 20% of dinner-time orders for 2 consecutive weeks\" (PDC-10, PDC-18)",
     "material": true
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-03: \"Your order was cancelled.\" offers no next step; PDC-27 records the accepted exception to the next-step bar, with its signal in ASM-35 and ASM-36; MSG-02 \"The restaurant is making your food.\"",
     "material": true
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 mover \"restaurant staff (accept or reject), the deadline passing\"; STA-03: \"the restaurant said no, support cancelled, or the deadline passed with no answer\"; three states accepted in PDC-25",
     "material": true
    },
    "R18": {
     "verdict": "PASS",
     "quote": "SCP-01 and SCP-02 in; Later names reminders and the console queue word for word; repo tiffin-orders fits the budget of PDC-24"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "MSG-01 to MSG-03 give the app's words, no component or layout; REQ-07 says what applies a change, not how it is built",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "Adjacent live PRD lines: none. No live PRD exists in docs/prd",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-07: \"they are environment variables of the orders service, and a change takes effect when the service restarts\"; CAP-04 error: \"Unchanged and out of scope\"; REQ-04 \"where exactly is a spec choice\" is bounded by \"in the place where today an answer to an order that is no longer waiting is refused\"",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "ASM-13 if_false \"the order is cancelled at the deadline, as REQ-05 says\" agrees with STA-03; size note \"12 requirements over 5 capabilities\" matches REQ-01 to REQ-09, REQ-15, REQ-16, REQ-18 and CAP-01 to CAP-04, CAP-06",
     "severity": "none"
    },
    "V5": {
     "verdict": "FAIL",
     "quote": "candidate 1 is cited by name in the summary, success-measure, Later, ASM-35, ASM-36 (\"as candidate 1 shows\"), PDC rows and seams; PDC-18 \"given that an auto-rejected order disappears from the tablet\" and PDC-19 \"no order is auto-rejected\" name a state this candidate has no STA for and are not marked replaced",
     "severity": "should-fix"
    },
    "V6": {
     "verdict": "PASS",
     "quote": "red team removes_cost \"the new shared status value, the customer app change and its new words\"; budget 1 repo, 1 wave below candidate 1's 3 and 1; same job",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "manifest ASM-29 if_false \"None for this shape: it adds no new status value and no contract\" agrees with contracts \"N/A\" and STA-03; ASM-13 \"cancelled at the deadline\"; budget {repos 1, waves 1} agrees with PDC-24; success.counted_by actor agrees with the success-measure counting customer contacts",
     "severity": "none"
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
  "n": null,
  "reasons": [
   {
    "id": "1",
    "text": "candidates 1 and 2 are both handover yes (R1 to R18, V1 to V6, H1 as scored; candidate 2 has one V5 should-fix), so the promote question was asked (Q21)",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "Q12 to Q19 and the round 1 and 2 questions on candidate 1 were answered acting for the owner and have no owner's answer in the packet yet (decisions.md)",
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
   "change": "MSG-02 is the app's existing accepted line, \"The restaurant is making your food.\"; assumption ASM-33 is confirmed on that line (tiffin-customer-app/app/orders/[id]/page.tsx:7).",
   "targets": [
    "MSG-02",
    "ASM-33"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q14",
   "option": "A",
   "change": "ASM-34 is confirmed: tiffin-couriers ignores every event except order.ready and tiffin-restaurants clears the order on any event that is not placed, so a cancel no restaurant staff made is handled as any cancel.",
   "targets": [
    "ASM-34"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q19",
   "option": "A",
   "change": "ASM-35 is accepted-risk, confirm-by the Product Lead at release, shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch (proposed, untested), read from support's contact log; the reason tag or manual tally is on the switch-on checklist (REQ-18).",
   "targets": [
    "ASM-35",
    "REQ-18"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q20",
   "option": "A",
   "change": "ASM-36 becomes accepted-risk, confirm-by the Product Lead at release, shown false by more than 30% of silence-cancelled orders followed by a customer contact in the 4 weeks after the switch (the same signal as ASM-35); ASM-37 stays carried to grounding for the Tech Lead, with its if_false kept.",
   "targets": [
    "ASM-36",
    "ASM-37"
   ],
   "closes": [],
   "new": []
  }
 ]
}
```
