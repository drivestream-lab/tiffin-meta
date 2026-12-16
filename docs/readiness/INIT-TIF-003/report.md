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

# Readiness report — INIT-TIF-003

## impact

PRD candidate 1 (committed at ed879d770c82) gives every new order a 5-minute answer deadline and auto-declines a silent order, final, with neutral words to the customer. It touches tiffin-orders, tiffin-common and tiffin-customer-app (3 repos, 1 wave). Who feels it: customers (benefit), restaurant staff (see an order declined), support (reads the order and reason).

## grounding

Catalogue seams only (config/service-catalog-drivestream-lab.yaml): tiffin-orders owns an order's life; tiffin-common owns the shared status type (order-types); tiffin-customer-app consumes orders-api. tiffin-restaurants (the tablet) and tiffin-console consume orders-api and order-events and are unchanged by this PRD. Code facts are carried to /ground-prd, not read here.

## questions

Eight questions in round 1, all answered (docs/readiness/INIT-TIF-003/questions.md). Answered for the owner (acting): Q1, Q2, Q3, Q4, Q5, Q6, Q7, Q8.
- Q1 (scope-change): open question OPQ-01 closes as cut: an order with payment taken stays waiting; only unpaid orders are auto-declined. A root answer: candidate 1 is revised.
- Q2: assumption ASM-01 carried to grounding (Tech Lead counts dinner orders unanswered or late over 4 weeks; fewer than 1 in 20 unanswered reopens the shape).
- Q3: ASM-11 (restaurants answer in 5 minutes) stays open; the PM brings restaurant operations' answer (who, source, 80% figure) before the gate.
- Q4: ASM-12 (wording) stays open; Legal Adviser could not confirm without Legal sources; notes: soften MSG-06 "the customer has been told", the exposure basis wording, partner agreement terms.
- Q5: ASM-13 confirmed by Security from the code (tiffin-orders/app/routes.py): no permission change; conditions: auto-declined is its own status, auto-decline atomic against a staff answer; audit trail (actor system, time, reason).
- Q6 (scope-change): the refusal wording on the tablet and console is Later; MSG-06 leaves REQ-03; the tablet's error is a known gap. A root answer.
- Q7: ASM-02, ASM-04, ASM-06, ASM-07, ASM-08, ASM-09, ASM-10 carried to grounding (Tech Lead); ASM-03 stays with the PM at the gate.
- Q8: ASM-05 carried to grounding (payment state readable on the order; unpaid order endable with no payment step); if false, OPQ-01 reopens.
All eight answers were given for the owner and wait in the decision packet when the facts reach promote.

## eval

### Candidate 1

Pass 1 (R1 to R18), pass 2 (V1 to V6) and H1 are in the manifest with id and quote. prd_lint: PASS (clean).

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | job: "A customer who orders food learns soon after ordering whether it is coming, at dinner time too."; constraints Budget (Q3): 3 repos, 1 wave; Problem evidence (Q1): **assumed** |
| R2 | PASS | capabilities: CAP-01 REQ-01; CAP-02 REQ-02, REQ-03, REQ-04, REQ-09, REQ-10, REQ-11; CAP-03 REQ-05..REQ-08 |
| R3 | PASS | REQ-02: "The order becomes auto-declined, with the reason 'no restaurant answer by the deadline', and nobody entered it" | live |
| R4 | PASS | negative-paths: REQ-05 "Waiting: ... bound 5 minutes, then it becomes auto-declined (REQ-02)"; REQ-09 unavailable; REQ-10 repeat; REQ-11 partial |
| R5 | PASS | actors: Customer, Restaurant staff, Support staff, The system; REQ-03 "Anyone (restaurant staff on the tablet, support in the console)" |
| R6 | PASS | CTR-01 tiffin-orders -> tiffin-customer-app "Read an order's status"; CTR-02 tiffin-common -> tiffin-orders, tiffin-customer-app |
| R7 | PASS | nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each specified |
| R7a | PASS | nfr Security: "Untrusted input: none new; no user-supplied text is rendered, stored or forwarded." |
| R7b | PASS | nfr Privacy: "no new personal data is kept, shown or sent; no new data flow" |
| R8 | PASS | assumptions ASM-01..ASM-13 each with evidence, dependent REQs, default if false, confirm by, status; from_outline words carried |
| R9 | PASS | open-questions: OPQ-01 PM, blocking yes, required by prd-gate, default "cut: auto-decline only orders with no payment taken"; OPQ-02 |
| R10 | PASS | non-goals: Won't (payments and refunds ... ) and Later; "Adjacent live PRDs: none" |
| R11 | PASS | REQ-01: "The order is waiting and has an answer deadline 5 minutes after it was placed" (no route, store or control named) |
| R12 | PASS | non-goals Discovered: "a paid order may need a refund step when it is auto-declined ... Settled by OPQ-01"; nfr Migration: "orders already waiting at release: OPQ-02" |
| R13 | PASS | seams: tiffin-orders, tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console all in config/service-catalog-drivestream-lab.yaml |
| R14 | PASS | JRN-02: "1. The customer places an order and sees it waiting (MSG-01, STA-01). 2. Nobody answers for 5 minutes. 3. ... STA-04. 4. The customer sees MSG-04" |
| R15 | PASS | success-measure: "This figure alone is not success." guardrails: accepted share within 5 points, kill line 20%, support calls at or below baseline (carried, PDC-08) |
| R16 | FAIL | REQ-03: "The accept is refused with MSG-06" for restaurant staff on the tablet and support in the console, while constraints say "The tablet (tiffin-restaurants) and console (tiffin-console) are not changed"; MSG-06 tells staff nothing they can do next |
| R17 | PASS | states: STA-01 waiting, STA-02 accepted, STA-03 rejected, STA-04 auto-declined each with meaning and mover; "Lifecycle of the order: create in ... change in ... retire out ... dependency lost out" |
| R18 | PASS | constraints: "Budget (Q3): 3 repos, 1 wave: tiffin-orders, tiffin-common, tiffin-customer-app"; non-goals Later: tablet reminders, console view; Discovered decided by OPQ-01 |
| V1 | PASS | REQ-07: "The same reason wording shows on every surface that shows the order" is a requirement, not a design |
| V2 | N/A | adjacent: "none; docs/prd holds no live PRD" |
| V3 | PASS | REQ-09: "The order is auto-declined as soon as the system can act on it" is bounded by its own condition (the deadline passed while the system could not act); no unexplained weak modal or either/or in a result cell |
| V4 | FAIL (critical) | REQ-03 and JRN-03 step 3 "They see MSG-06" for tablet and console users vs constraints "The tablet ... and console ... are not changed"; REQ-07 shows the reason on the tablet vs ASM-06 assumed |
| V5 | FAIL (should-fix) | job: "Shapes considered (Q4, outline)"; success-measure: "proposals (Q7)"; bare Q-numbers and "outline" cited in the prose |
| V6 | N/A | no red team yet: one candidate and handover is no, so no rival is named |
| H1 | PASS | exposures PDC-06 (customer, restaurant staff, support) hold; states STA-01..STA-04 hold; negative_paths cite REQ-09, REQ-10, REQ-03, REQ-11; success.counted_by actor: REQ-06 counts what the customer sees |

Material FAIL rows: 1 (R16). Critical: 1 (V4). Handover: **no**.

What fails and why:
- **V4 / R16.** REQ-03, JRN-03 and MSG-06 promise restaurant staff and support a message on the tablet and console, and the PRD says neither is changed. Q6 settled this as Later; the revise drops MSG-06 from REQ-03.
- **V5 (should fix).** The prose cites bare question numbers (Q1, Q4, Q6, Q7) and the outline.
- **Not scored as FAIL, noted:** the success figure counts what the product itself shows (an outcome within 5 minutes), which the PRD admits is nearly true by construction; it is the outline's decision (PDC-08) and is carried with guardrails, so it passes R15 here. If the grounded baseline shows the guardrails cannot fail either, it is a reshape reason.

### Comparison

One candidate; nothing to compare.

### Recommendation

Revise candidate 1 with /write-prd revise (round 1 of 5). Reasons:
1. REQ-03, JRN-03 and MSG-06 contradict the unchanged tablet and console (V4, R16); Q6 settled it.
2. The root answer Q1 (paid orders stay waiting; OPQ-01 closed as cut) is not in the candidate.
3. The answers to Q2 to Q5, Q7 and Q8 fold in with the open assumptions ASM-11 and ASM-12 kept open for the PM to bring.
4. The prose cites bare Q-numbers and the outline (V5).
After the revise, run readiness again (round 2). No red team yet: it runs only on a handover-yes lone candidate.

## manifest

```json
{
 "id": "INIT-TIF-003",
 "round": 1,
 "history": [],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-003/1.md",
  "docs/outline/INIT-TIF-003.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-003/questions.md",
  "prayog-skills/skills/run-readiness/SKILL.md",
  "prayog-skills/skills/run-readiness/references/checks.md",
  "prayog-skills/references/question-message.md"
 ],
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-003/1.md",
   "commit": "ed879d770c82ed209c5cf44d40ba1123ec921026",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-003.md",
   "commit": "6508845256b60a907d7f328f905eac97a03bfb58",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the candidate is unsigned and on the initiative branch",
   "effect": "this report scores it as committed; answers are folded by /write-prd revise before it is signed"
  },
  {
   "source": "outline",
   "what": "the outline is on the initiative branch, not signed on the integration branch",
   "effect": "carried as committed; it may change if the outline does"
  }
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who orders food learns soon after ordering whether it is coming, at dinner time too.\"; constraints Budget (Q3): 3 repos, 1 wave; Problem evidence (Q1): **assumed**"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "capabilities: CAP-01 REQ-01; CAP-02 REQ-02, REQ-03, REQ-04, REQ-09, REQ-10, REQ-11; CAP-03 REQ-05..REQ-08"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-02: \"The order becomes auto-declined, with the reason 'no restaurant answer by the deadline', and nobody entered it\" | live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative-paths: REQ-05 \"Waiting: ... bound 5 minutes, then it becomes auto-declined (REQ-02)\"; REQ-09 unavailable; REQ-10 repeat; REQ-11 partial"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: Customer, Restaurant staff, Support staff, The system; REQ-03 \"Anyone (restaurant staff on the tablet, support in the console)\""
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-01 tiffin-orders -> tiffin-customer-app \"Read an order's status\"; CTR-02 tiffin-common -> tiffin-orders, tiffin-customer-app"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each specified",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Security: \"Untrusted input: none new; no user-supplied text is rendered, stored or forwarded.\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "nfr Privacy: \"no new personal data is kept, shown or sent; no new data flow\""
    },
    "R8": {
     "verdict": "PASS",
     "quote": "assumptions ASM-01..ASM-13 each with evidence, dependent REQs, default if false, confirm by, status; from_outline words carried"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: OPQ-01 PM, blocking yes, required by prd-gate, default \"cut: auto-decline only orders with no payment taken\"; OPQ-02"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: Won't (payments and refunds ... ) and Later; \"Adjacent live PRDs: none\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"The order is waiting and has an answer deadline 5 minutes after it was placed\" (no route, store or control named)"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "non-goals Discovered: \"a paid order may need a refund step when it is auto-declined ... Settled by OPQ-01\"; nfr Migration: \"orders already waiting at release: OPQ-02\""
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-orders, tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console all in config/service-catalog-drivestream-lab.yaml"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02: \"1. The customer places an order and sees it waiting (MSG-01, STA-01). 2. Nobody answers for 5 minutes. 3. ... STA-04. 4. The customer sees MSG-04\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"This figure alone is not success.\" guardrails: accepted share within 5 points, kill line 20%, support calls at or below baseline (carried, PDC-08)"
    },
    "R16": {
     "verdict": "FAIL",
     "quote": "REQ-03: \"The accept is refused with MSG-06\" for restaurant staff on the tablet and support in the console, while constraints say \"The tablet (tiffin-restaurants) and console (tiffin-console) are not changed\"; MSG-06 tells staff nothing they can do next"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "states: STA-01 waiting, STA-02 accepted, STA-03 rejected, STA-04 auto-declined each with meaning and mover; \"Lifecycle of the order: create in ... change in ... retire out ... dependency lost out\""
    },
    "R18": {
     "verdict": "PASS",
     "quote": "constraints: \"Budget (Q3): 3 repos, 1 wave: tiffin-orders, tiffin-common, tiffin-customer-app\"; non-goals Later: tablet reminders, console view; Discovered decided by OPQ-01"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-07: \"The same reason wording shows on every surface that shows the order\" is a requirement, not a design",
     "severity": "none"
    },
    "V2": {
     "verdict": "N/A",
     "quote": "adjacent: \"none; docs/prd holds no live PRD\"",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-09: \"The order is auto-declined as soon as the system can act on it\" is bounded by its own condition (the deadline passed while the system could not act); no unexplained weak modal or either/or in a result cell",
     "severity": "none"
    },
    "V4": {
     "verdict": "FAIL",
     "quote": "REQ-03 and JRN-03 step 3 \"They see MSG-06\" for tablet and console users vs constraints \"The tablet ... and console ... are not changed\"; REQ-07 shows the reason on the tablet vs ASM-06 assumed",
     "severity": "critical"
    },
    "V5": {
     "verdict": "FAIL",
     "quote": "job: \"Shapes considered (Q4, outline)\"; success-measure: \"proposals (Q7)\"; bare Q-numbers and \"outline\" cited in the prose",
     "severity": "should-fix"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "no red team yet: one candidate and handover is no, so no rival is named",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "exposures PDC-06 (customer, restaurant staff, support) hold; states STA-01..STA-04 hold; negative_paths cite REQ-09, REQ-10, REQ-03, REQ-11; success.counted_by actor: REQ-06 counts what the customer sees",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees an auto-decline and its reason that no restaurant staff entered",
     "holds": true,
     "prose_id": "PDC-06",
     "quote": "PDC-06: accept all three views of an auto-decline, neutral wording, identical on every surface; MSG-04 names no fault and no money"
    },
    {
     "what": "restaurant staff see their order marked auto-declined",
     "holds": true,
     "prose_id": "REQ-07",
     "quote": "REQ-07: \"restaurant tablet where it shows status changes\"; the exposure is the decline and its reason on an order the restaurant already holds"
    },
    {
     "what": "support sees an auto-declined order and its reason in the console",
     "holds": true,
     "prose_id": "JRN-02",
     "quote": "JRN-02 step 5: \"Support, looking in the console, sees the order as auto-declined with its reason\""
    }
   ],
   "data_checks": [],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "REQ-05",
     "quote": "REQ-05: \"An order is waiting\" = placed, no answer yet"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "REQ-04",
     "quote": "REQ-04: \"Staff accept or reject an order before its deadline\""
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "JRN-01",
     "quote": "JRN-01: \"Staff rejecting instead: the customer sees MSG-03 (STA-03)\""
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "REQ-02",
     "quote": "REQ-02: \"The order becomes auto-declined\"; REQ-03 \"the order stays auto-declined\""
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
    "text": "candidate 1 REQ-03 and JRN-03 promise MSG-06 to tablet and console users while constraints leave both unchanged (V4 critical, R16); Q6 settled it as later, so REQ-03, JRN-03 and MSG-06 change",
    "candidate": 1,
    "rows": [
     "V4",
     "R16"
    ]
   },
   {
    "id": "2",
    "text": "candidate 1 needs the answered root question Q1 (paid orders stay waiting; open question OPQ-01 closes as cut) folded into constraints, REQ-02, STA-01 and MSG-01",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "candidate 1 needs the Q2 to Q5, Q7 and Q8 answers folded in: ASM-01, ASM-05 and ASM-02, ASM-04, ASM-06 to ASM-10 carried to grounding; ASM-13 confirmed with its two conditions; ASM-11 and ASM-12 open until the PM brings Legal's and restaurant operations' answers",
    "candidate": 1
   },
   {
    "id": "4",
    "text": "candidate 1 V5 should-fix: the prose cites bare Q-numbers and the outline",
    "candidate": 1,
    "rows": [
     "V5"
    ]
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
