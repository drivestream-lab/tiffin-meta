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

# Readiness report: INIT-TIF-009 (round 4)

## impact

Candidate 1 touches tiffin-orders, tiffin-console and tiffin-customer-app. Candidate 2 (the red team's rival) touches tiffin-orders and tiffin-customer-app and removes the console and the support queue. In both, the restaurant tablet (tiffin-restaurants) is affected but not changed: it turns the orders service's refusal into a bare 500 (ASM-14), so a restaurant cannot withdraw an accepted order except by phoning support (PDC-16). In candidate 2 it also keeps listing a deadline-cancelled order as waiting, so a restaurant may cook it (PDC-21).

## grounding

Catalogue seams only: the customer, restaurant staff and order-record owners map to tiffin-customer-app and tiffin-orders for candidate 2, and to the three repos in the budget for candidate 1. No as-built mapping here; that is `/ground-prd` after the gate. Two code facts are carried to it for candidate 2: ASM-17 (the read-time rule is an M and not an L) and ASM-18 (what other readers of an order do with a deadline-cancelled order).

## questions

Round 4 asked Q12 to Q16 of the Product Lead, acting for the owner; all five are answered and recorded in `questions.md`.

- **Q12 (A, shape, root):** candidate 2's shape, budget, states and scope (PDC-17, PDC-18, PDC-19, PDC-24). The brief's "support stepping in from the console" is dropped; the deadline serves the same need.
- **Q13 (A, exposure):** the tablet stays unchanged; the PRD says plainly that staff may cook a cancelled order (PDC-21, PDC-22, PDC-23).
- **Q14 (A, assumption):** PDC-20 as written; ASM-09 and ASM-15 accepted-risk, one re-set after 2 weeks of data. The 85% success and the 15% kill are one line, so there is no early warning before the kill fires.
- **Q15 (A, assumption):** ASM-16 accepted-risk. Conditions: recording answer times ships in the same release (a must-have, the kill line cannot be read without it), and the PRD says plainly that the restaurants that miss the deadline are the ones who lose orders.
- **Q16 (carried, assumption):** ASM-17 and ASM-18 carried to the Tech Lead at grounding, with a stated fallback if either is false. Q16 was asked with the options in a different order (carry, check ASM-17 now, accept as risk); the log needs the check options first, so it records confirmed, refuted, carried and notes that the Product Lead chose to carry.

Not asked this round, as the table allows: OPQ-01 (default A) and OPQ-02 (default later) are non-blocking and are asked at promote, after the revise. The red-team skip is not offered (rival-required, item is large).

Set aside: `rival-over-budget` on candidate 2. Candidate 2 is itself the rival to candidate 1; the lint calls it large because its kill assumption ASM-16 is a bet (not observed) and wants a rival in under 2 repos, which can only be customer status only, a shape that fails the job. The Product Lead ruled it lint-only (MAN-2605); `red_team.budget` stays at 2 repos, 1 wave.

For the owner at the merge: restaurants have no tablet way to withdraw an accepted order until the Later tablet item ships (both candidates), and rolling back candidate 2 is not a clean undo, because a deadline answer is not stored. Q12 to Q16 were answered by the Product Lead for the owner and go to the decision packet after the promote question, with Q1, Q4, Q5, Q8 and the accepted risks of Q6, Q9 to Q11.

## eval

### Candidate 1

Handover **yes**. The file is unchanged since round 3; `prd_lint.py` PASS; R1-R18, V1-V6 and H1 all PASS (quotes in the manifest). One non-blocking nit carried from round 3: the summary cites "the Q8 figures" by bare id.

### Candidate 2 (the rival)

Handover **no**. Material FAILs: none. Critical: none. Lint: `prd_lint.py` PASS. Every row passes on the prose with the answers treated as settled. Handover is no because eight of its decisions (PDC-17 to PDC-24) were drafted by the red team and are not yet decisions in the paper: the owner's answers to them (Q12, Q13, Q14) are not folded (`pending_decisions`), and ASM-09, 15, 16, 17, 18 still read open in it. Should-fix for the revise: bare "readiness Q6/Q10/Q11" citations, "readiness readiness Q10" and "owner (acting, readiness )" in the ASM-06 text and callout, and the Q15 conditions.

Comparison: candidate 1 does the job with a support queue (3 repos, ASM-03 a bet only release settles); candidate 2 does it with a deadline (2 repos, costs said plainly and accepted as bets). Neither is promoted here.

Recommendation: **revise** candidate 2 (`/write-prd` revise folds Q12 to Q16).

1. candidate 2: the root answer Q12 A applies to it and is not yet a readiness decision in the candidate.
2. candidate 2 is handover no: the answers to PDC-20 to PDC-23 and ASM-09, 15, 16, 17, 18 are not in it (n=2).
3. Q15's two conditions are not in candidate 2 yet (REQ-01, REQ-02, nfr Observability).
4. candidate 1 stays handover yes, so the promote question is asked after the revise.

## red-team

Kept from round 3 (the rival is candidate 2, drafted and now scored): the rival does the same job and removes tiffin-console and the exposure of support deciding for the restaurant, and with them ASM-03, within 2 repos and 1 wave. Its costs are now the owner's to see, not the red team's to assume: a restaurant may cook an order the customer was told is cancelled (Q13 A), a customer may be told no when the restaurant would have said yes later (ASM-16, Q15 A), the 10-minute deadline is assumed (ASM-15, Q14 A), and a read-time rule that stays an M is unchecked (ASM-17, Q16).

## manifest

```json
{
 "id": "INIT-TIF-009",
 "round": 4,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R7b",
    "R16",
    "V3",
    "V4",
    "H1"
   ]
  },
  {
   "round": 2,
   "action": "revise",
   "failed": [
    "R6"
   ]
  },
  {
   "round": 3,
   "action": "draft-rival",
   "failed": []
  }
 ],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-009/1.md",
  "docs/prd/INIT-TIF-009/2.md",
  "docs/outline/INIT-TIF-009.md",
  "docs/readiness/INIT-TIF-009/questions.md",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-009/1.md",
   "commit": "3baead61e2e8",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-009/2.md",
   "commit": "f6b9f07df930",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "both candidates are unsigned; candidate 1 was committed by Mandate at 3baead61e2e8, candidate 2 (the red team's rival) at f6b9f07df930",
   "effect": "answers on them were given by the Product Lead acting for the owner and go to the decision packet"
  },
  {
   "source": "readiness",
   "what": "Q16 was asked with options A carry, B check now, C accept as risk; the log needs the check options first, so it records A confirmed, B refuted, C carried and says the Product Lead chose to carry",
   "effect": "the owner sees in the packet that the choice was carry to grounding, not a check now"
  }
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who places an order learns soon, without calling us, whether the restaurant will make it\"; evidence \"assumed\"; budget \"3 repos, 1 wave\" (PDC-03)"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..CAP-04 each map to REQ-01..REQ-18 (\"REQ-05 | CAP-02\")"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-05: \"Every waiting order is listed, longest wait first, each with order number, restaurant, the order's items and elapsed wait\""
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-06 and REQ-14: \"waited 10 minutes without an answer\"; bound \"10 minutes\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Restaurant staff: answer on the tablet today ... affected when support decides for them\"; REQ-12 covers non-support"
    },
    "R6": {
     "verdict": "PASS",
     "material": true,
     "quote": "CTR-01 invariants: \"One answer per order: once an order is accepted or cancelled, any later accept, reject or cancel, from the console or the restaurant tablet, is refused and the first stands (this changes today's rule that allows cancel from accepted)\"; errors \"already answered, including a cancel or reject after an accept (returns who and when)\""
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: security, reliability, performance, observability, privacy, migration, rollback, operations all specified",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "untrusted_input: \"the cancel reason support chooses\" handling \"validated\" (PDC-11)"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "nfr Privacy: \"The orders service has no retention rule for order records today ... this PRD adds none and builds no delete, and does not claim one exists\" (Q3, Q4 A)"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-01..ASM-14 each with evidence, dependent REQs, default if false, confirm-by and status; ASM-14 \"confirmed (readiness Q7)\"; ASM-01, 06, 09 \"accepted-risk\" with shown_false_by"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01 | Owner PM | Blocking no | Required by prd-gate | Default A"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: \"Adjacent live-PRD lines: none; docs/prd holds no live PRD\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-05..REQ-10 state results, not controls or storage"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors: \"A restaurant that cannot make an order support accepted cannot say so on the tablet and must phone support\"; Later: \"Tablet told when an answer is refused ... a way to withdraw a support-accepted order\""
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: Customer to tiffin-customer-app, Support staff to tiffin-console, order record to tiffin-orders"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has 5 numbered steps from \"Customer places an order\" to \"Customer sees no with the reason (MSG-11)\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"Counted by: restaurant staff or support answering orders ... Threshold: at least 95%. Window: weekly, over the 4 weeks after release\"; guardrail 15%"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "REQ-04: \"Support is shown that as MSG-02\"; the restaurant's refusal is decided as Later (PDC-13, PDC-16) and said plainly in actors: \"the restaurant sees an unexplained error\""
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 \"placed-waiting\", STA-02 \"accepted\", STA-03 \"cancelled\"; lifecycle create/change in, retire out, dependency-lost in"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "constraints: \"plus one small orders-service task for the one-answer rule (PDC-16), assumed to fit 1 wave; the Tech Lead sizes it at spec\"; repos stay tiffin-orders, tiffin-console, tiffin-customer-app (PDC-03)"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-05..REQ-18 state requirements; no component or layout named",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "adjacent: [] and \"docs/prd holds no live PRD\"",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-06: \"the longer an order has waited, the higher it sits, and orders with the same wait are ordered by earliest placed time\"",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "REQ-04, CTR-01, actors and PDC-16 all say one answer per order and the first stands; nfr Reliability: \"The first answer stands (REQ-04)\"",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id (CAP, REQ, JRN, CTR, OPQ, ASM, PDC, MSG, STA) exists in the candidate (PDC-16 now defined); prd_lint PASS",
     "severity": "none"
    },
    "V6": {
     "verdict": "PASS",
     "quote": "red team ran in round 3 and again this round: rival 2 does the same job (every order gets a yes or no) and removes tiffin-console and the support-acts-for-restaurant exposure",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "PDC-14 \"Record support only\"; data_flows \"no staff member recorded\"; no retention rule is claimed (PDC-07)",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "elapsed wait and, on a support cancel, a reason from a fixed list shown to the customer",
     "holds": true,
     "prose_id": "REQ-18",
     "quote": "The customer sees no and the reason from the fixed list when one was recorded"
    },
    {
     "what": "an order accepted or cancelled by support on the restaurant's behalf",
     "holds": true,
     "prose_id": "PDC-06",
     "quote": "support deciding for the restaurant (tablet fact to be checked)"
    }
   ],
   "data_checks": [
    {
     "data": "answer time and whether the restaurant or support answered, kept on each order (no staff member recorded)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-07",
     "quote": "no staff member's name or id is recorded (PDC-14) ... Kept: for as long as the order record is kept ... this PRD adds none and builds no delete, and does not claim one exists"
    }
   ],
   "input_checks": [
    {
     "input": "the cancel reason support chooses",
     "holds": true,
     "prose_id": "REQ-11",
     "quote": "Nothing is saved and support is told to choose a reason (MSG-05)"
    }
   ],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "waiting means an order in placed with no answer time"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "The restaurant, or support for it, said yes"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "The restaurant rejected the order or support cancelled it, with a reason"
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
     "quote": "job: \"a customer who places an order learns soon, without calling us, whether the restaurant will make it, and still gets a clear outcome when the restaurant says nothing\"; evidence \"assumed\"; budget \"2 repos, 1 wave\" (PDC-18)"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..CAP-03 each map to REQ-01..REQ-12 (\"REQ-03 | CAP-02\")"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-03: \"The order reads as cancelled with the reason \\\"The restaurant could not be reached in time\\\" (PDC-11) to anyone who asks for its status\""
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-07 and negative_paths: waiting bound \"10 minutes\"; \"Waiting is its own visible state with the minutes so far and the stated deadline\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Restaurant staff ... the actor this shape costs most (PDC-21)\"; \"Support staff: do not work a queue in this shape\"; \"Customers who closed the app: affected and not served\"",
     "material": true
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-01 tiffin-orders to tiffin-customer-app: \"One answer per order (PDC-16) ... the refusal is distinguishable from other errors and names who answered and when\"",
     "material": true
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: security, reliability, performance, observability, privacy, migration, rollback, operations all specified; rollback \"Not a clean undo\"",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Untrusted input: \"none new. The cancel reason for a deadline answer is one wording the orders service itself supplies (PDC-11)\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "nfr Privacy: \"answer time and whether the restaurant or the deadline answered ... No staff member's name or id is recorded (PDC-14) ... this PRD adds none and builds no delete\""
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-01..ASM-18 each with evidence, dependent REQs, default if false, confirm-by and status; ASM-09, 15, 16 closed accepted-risk by Q14 and Q15 and ASM-17, 18 carried to grounding by Q16 (answers settled, folded at revise)"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01 | Owner PM | Blocking no | Required by prd-gate | Default A; OPQ-02 | Blocking no | Default later"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: \"Adjacent live-PRD lines: none; docs/prd holds no live PRD\"; \"Discovered: the console's existing action ... OPQ-02\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01..REQ-12 state results, not controls or storage; \"No new stored order status\" is in constraints"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors: \"A restaurant that accepted an order and then cannot make it cannot say so on the tablet and must phone support\"; Later: \"Tablet told when an answer is refused\"; discovered console action (OPQ-02); orders placed before release excluded (nfr Migration)"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: Customer to tiffin-customer-app, Restaurant staff and the deadline to tiffin-orders; tablet and console \"not in these repos\""
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 has 4 numbered steps from \"Customer places an order and sees waiting\" to \"shows no ... and that they can order again (STA-03, MSG-04)\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"Counted by: restaurant staff answering orders ... Threshold: at least 85%. Window: weekly, over the 4 weeks after release\"; guardrail 15%; kill ASM-16 names the wrong behaviour (customers told no too often). Nit: kill and success are one line (Q14)"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-01..MSG-05 cover every customer wait, refusal, error and the deadline no; the restaurant's unexplained error is said plainly in actors and decided Later (PDC-22, Q13 A)"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 \"placed-waiting\", STA-02 \"accepted\", STA-03 \"cancelled ... or the deadline passed\"; lifecycle create/change in, retire out, dependency-lost in"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "constraints: \"2 repos (tiffin-orders, tiffin-customer-app), 1 wave, below the 3 repos and 1 wave the outline allowed (PDC-03)\"; discovered console action is OPQ-02, not drafted in"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-01..REQ-12 state requirements; no component or layout named",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "adjacent: [] and \"docs/prd holds no live PRD\"",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-04: \"they may cook an order the customer was told is cancelled\" states the stated cost (PDC-21), and \"a clear response that says it was already answered, by the deadline, and when\" names its content; no unexplained hit",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "nfr Privacy (\"deadline answer's time and \\\"deadline\\\" ... are not stored separately\"), CTR-01 (\"for the deadline it is placed time plus the deadline\"), REQ-02 and STA-01 agree; rollback and REQ-03 agree",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id exists in the candidate; prd_lint PASS. Should-fix for the revise: bare \"readiness Q6/Q10/Q11\" citations and \"readiness readiness Q10\" in ASM-06 status_note; the report notes them, they carry no user-visible rule",
     "severity": "none"
    },
    "V6": {
     "verdict": "PASS",
     "quote": "this candidate is the rival: same job (every order gets a yes or no) and removes tiffin-console and the support-acts-for-restaurant exposure, within 2 repos and 1 wave",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "exposure \"an order the customer was told is cancelled ... still listed as waiting on the restaurant's tablet\" = actors and PDC-21; data_flows = nfr Privacy and PDC-07; budget 2 repos = PDC-18; success counted_by actor = REQ-01 counts staff answers",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "elapsed wait and, on a cancel, a reason shown to the customer",
     "holds": true,
     "prose_id": "REQ-10",
     "quote": "The customer sees no, the reason \"The restaurant could not be reached in time\", and that they can order again (MSG-04)"
    },
    {
     "what": "an order the customer was told is cancelled by the deadline, still listed as waiting on the restaurant's tablet",
     "holds": true,
     "prose_id": "PDC-21",
     "quote": "A restaurant may still see and cook an order the customer was told is cancelled; said plainly in actors, summary and non-goals"
    }
   ],
   "data_checks": [
    {
     "data": "answer time and whether the restaurant or the deadline answered, kept on each order (no staff member recorded)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-07",
     "quote": "No staff member's name or id is recorded (PDC-14) ... Kept: for as long as the order record is kept ... this PRD adds none and builds no delete"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "waiting means an order in placed, with no answer and the deadline not yet passed"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "The restaurant said yes; answer time and who answered are recorded"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "The restaurant rejected the order ... or the deadline passed with no answer and the order reads as cancelled"
    }
   ]
  }
 ],
 "red_team": {
  "verdict": "RIVAL",
  "rival_shape": "Silent orders are answered by the orders service itself, with no support queue: an order with no answer after a stated deadline is read as cancelled (reason \"The restaurant could not be reached in time\") when the orders service is asked, with no scheduler; the customer app shows waiting, yes or no; the orders service records answer time and who answered (restaurant, or the deadline). Repos: tiffin-orders and tiffin-customer-app.",
  "same_job": true,
  "assumption": "support can work a queue faster than phoning blind (ASM-03); a deadline answer is clearer to the customer than a slower human one",
  "removes_cost": "the tiffin-console repo and the exposure of support deciding for the restaurant (and with it the kill assumption ASM-03)",
  "budget": {
   "repos": 2,
   "waves": 1
  }
 },
 "recommend": {
  "action": "revise",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 2: the root answer Q12 A (shape, budget, states, scope; PDC-17, PDC-18, PDC-19, PDC-24) applies to it and is not yet a readiness decision in the candidate; revise folds it",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "candidate 2 is handover no: PDC-20 to PDC-23 answered by Q13 and Q14 and ASM-09, ASM-15, ASM-16 (accepted-risk, Q14 and Q15) and ASM-17, ASM-18 (carried to grounding, Q16) are not yet in it (n=2)",
    "candidate": 2
   },
   {
    "id": "3",
    "text": "Q15's two conditions are not in candidate 2 yet: recording answer times ships in the same release, and the PRD says plainly that restaurants that miss the deadline lose orders (REQ-01, REQ-02, nfr Observability)",
    "candidate": 2
   },
   {
    "id": "4",
    "text": "candidate 1 stays handover yes and unchanged, so the promote question is asked after the revise, with the rival re-scored",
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
 "pending_decisions": [
  {
   "n": 2,
   "decision": "PDC-17",
   "q": "Q12"
  },
  {
   "n": 2,
   "decision": "PDC-18",
   "q": "Q12"
  },
  {
   "n": 2,
   "decision": "PDC-19",
   "q": "Q12"
  },
  {
   "n": 2,
   "decision": "PDC-20",
   "q": "Q14"
  },
  {
   "n": 2,
   "decision": "PDC-21",
   "q": "Q13"
  },
  {
   "n": 2,
   "decision": "PDC-22",
   "q": "Q13"
  },
  {
   "n": 2,
   "decision": "PDC-23",
   "q": "Q13"
  },
  {
   "n": 2,
   "decision": "PDC-24",
   "q": "Q12"
  }
 ]
}
```
