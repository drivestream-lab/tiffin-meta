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

# Readiness report: INIT-TIF-009 (round 5)

## impact

Candidate 1 touches tiffin-orders, tiffin-console and tiffin-customer-app. Candidate 2 (the red team's rival) touches tiffin-orders and tiffin-customer-app and removes the console and the support queue. In both, the restaurant tablet (tiffin-restaurants) is affected but not changed: it turns the orders service's refusal into a bare 500 (ASM-14), so a restaurant cannot withdraw an accepted order except by phoning support (PDC-16). In candidate 2 it also keeps listing a deadline-cancelled order as waiting, so a restaurant may cook it (PDC-21).

## grounding

Catalogue seams only: the customer, restaurant staff and order-record owners map to tiffin-customer-app and tiffin-orders for candidate 2, and to the three repos in the budget for candidate 1. No as-built mapping here; that is `/ground-prd` after the gate. Two code facts are carried to it for candidate 2: ASM-17 (the read-time rule is an M and not an L) and ASM-18 (what other readers of an order do with a deadline-cancelled order).

## questions

No question was asked this round. Q12 to Q16 (round 4) were answered by the Product Lead for the owner (acting) and are folded into candidate 2 at `72523e39f231`: Q12 to Q14 as decisions PDC-17 to PDC-24 and the statuses of ASM-09 and ASM-15; Q15 and Q16 as the statuses of ASM-16, ASM-17 and ASM-18 (no decision id). Candidate 1 is the provisional promote (Q25 in the packet), so those two are not folds of the candidate that is promoted; if the owner promotes candidate 2 instead, `/write-prd` revise applies them.

After the report was written, the promote questions were put to the Product Lead (acting for the owner), one at a time: OPQ-01 = A (MAN-2609), OPQ-02 = B, later (MAN-2611), and the promote question = candidate 1 (MAN-2612). The loop is at its round cap, so `questions.md` refuses them (`bad-escalation-kind`); the Product Lead ruled in MAN-2610 that they be recorded in the decision packet and the manifest only. They are packet entries Q24, Q5 and Q25. The red-team skip is not offered (rival-required, item is large).

Set aside, per the Product Lead's ruling (MAN-2605): `rival-over-budget` on candidate 2. Candidate 2 is itself the rival to candidate 1; the lint calls it large because its kill assumption ASM-16 is a bet, and wants a rival in under 2 repos, which can only be customer status only, a shape that fails the job. `red_team.budget` stays at 2 repos, 1 wave.

**Not set aside, one lint finding:** `re-asked` (Q14 asks ASM-09, settled by Q6, again for candidate 2). The cause is that ASM-09 was removed from candidate 2's `reopens` in this revise, while its own prose says "ASM-09 was reopened for what this shape changes". The finding is right: the figures did change (85% success, 10-minute deadline as the cause, 15% kill and guardrail), so ASM-09 belongs in `reopens` with that reason. It is a one-line manifest fix and changes no requirement; `/write-prd` promote can make it. No row fails on it and nobody is asked again.

For the owner at the merge: restaurants have no tablet way to withdraw an accepted order until the Later tablet item ships (both candidates), and rolling back candidate 2 is not a clean undo, because a deadline answer is not stored. Q1, Q4, Q5, Q8, Q12 to Q16 and the accepted risks of Q6 and Q9 to Q11 were answered by the Product Lead for the owner and wait in the decision packet.

## eval

### Candidate 1

Handover **yes**. The file is unchanged since round 3 (`3baead61e2e8`); `prd_lint.py` PASS; R1-R18, V1-V6 and H1 all PASS (quotes in the manifest). One non-blocking nit carried from round 3: the summary cites "the Q8 figures" by bare id.

### Candidate 2 (the rival)

Handover **yes**. Material FAILs: none. Critical: none. `prd_lint.py` PASS. Every row passes on the prose, scored blind: the earlier gaps are closed (the owner's answers Q12 to Q16 are in it; the 85% success and 15% kill are said to be one line; "a restaurant may cook a cancelled order" and "the restaurants that miss the deadline are the ones who lose orders" are said plainly; answer-time recording is a same-release must-have in REQ-01, REQ-02 and nfr Observability; bare question citations carry titles). Decisions PDC-17 to PDC-24 are now made (Q12 to Q14), so `pending_decisions` is empty. The one finding left is the `re-asked` lint item above; it is not a row failure.

Comparison: candidate 1 does the job with a support queue (3 repos, ASM-03 a bet only release settles); candidate 2 does it with a deadline (2 repos, costs said plainly and accepted as bets, ASM-17 and ASM-18 carried to grounding). Both do the same job. Neither is promoted here.

Recommendation: **owner-decides**: the decision packet is written (`decisions.md`) and the promote question, OPQ-01 and OPQ-02 follow.

1. candidate 1 and candidate 2 are both handover yes, so no revise is needed (n=2, n=1).
2. answers given for the owner (acting) wait in the decision packet for the owner: Q1, Q4, Q5, Q8, Q12 to Q16 and the accepted risks of Q6, Q9 to Q11 (candidate 1, candidate 2).

## red-team

Kept from round 3 (the rival is candidate 2, drafted and scored): the rival does the same job and removes tiffin-console and the exposure of support deciding for the restaurant, and with them ASM-03, within 2 repos and 1 wave. Its costs are now said in the paper and accepted by the owner's acting answers: a restaurant may cook an order the customer was told is cancelled (Q13 A), a customer may be told no when the restaurant would have said yes later (ASM-16, Q15 A), the 10-minute deadline is assumed (ASM-15, Q14 A), and a read-time rule that stays an M is unchecked (ASM-17, Q16).

## manifest

```json
{
 "id": "INIT-TIF-009",
 "round": 5,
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
  },
  {
   "round": 4,
   "action": "revise",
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
   "commit": "72523e39f231",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "both candidates are unsigned; candidate 1 was committed by Mandate at 3baead61e2e8 (unchanged), candidate 2 (the red team's rival) at 72523e39f231",
   "effect": "answers on them were given by the Product Lead acting for the owner and go to the decision packet"
  },
  {
   "source": "readiness",
   "what": "Q16 was asked with options A carry, B check now, C accept as risk; the log records A confirmed, B refuted, C carried and says the Product Lead chose to carry",
   "effect": "the owner sees in the packet that the choice was carry to grounding, not a check now"
  },
  {
   "source": "prd-candidate",
   "what": "readiness_lint says re-asked: Q14 asks ASM-09 (settled by Q6) again for candidate 2, because round 5's candidate 2 no longer lists ASM-09 in reopens (removed at the Product Lead's brief: the Q14 answer closes it). The prose still says ASM-09 'was reopened for what this shape changes' (assumptions note, status text)",
   "effect": "the lint finding is not set aside: the fix is to keep ASM-09 in candidate 2's reopens with why (the figures changed to 85%, 10-minute deadline, 15% kill); it is a one-line manifest change that write-prd promote can make. No row fails on it and no one has to be asked again; the Product Lead is told in the hand-off"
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
   "handover": "yes",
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
     "quote": "actors: \"Said plainly: a restaurant may cook a cancelled order\"; \"The restaurants that miss the deadline are the ones who lose orders (ASM-16)\"; \"Support staff: do not work a queue in this shape\"; \"Customers who closed the app: affected and not served\"",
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
     "quote": "ASM-01..ASM-18 each with evidence, dependent REQs, default if false, confirm-by and status; ASM-09, 15, 16 \"accepted-risk\" with shown_false_by (Q14, Q15); ASM-17, 18 \"carried\" to the Tech Lead at grounding with if_false (Q16); ASM-16 kill assumption: \"shown false if more than 15% of orders answered by the deadline on 3 or more dinner services\""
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
     "quote": "success-measure: \"Counted by: restaurant staff answering orders ... Threshold: at least 85%. Window: weekly, over the 4 weeks after release\"; guardrail 15%; kill ASM-16 names the wrong behaviour; \"the 85% success and the 15% kill are one line, so there is no early warning before the kill fires\" (Q14)"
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
     "quote": "REQ-01, REQ-02, nfr Observability and success-measure all say recording answer times ships in the same release; CTR-01 \"for the deadline it is placed time plus the deadline\" and nfr Privacy \"not stored separately\" agree; rollback \"Not a clean undo\" and REQ-03 agree",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id exists in the candidate; prd_lint PASS; bare readiness citations now carry the question title (ASM-06, ASM-09, ASM-15, ASM-16)",
     "severity": "none"
    },
    "V6": {
     "verdict": "PASS",
     "quote": "this candidate is the rival: same job (every order gets a yes or no) and removes tiffin-console and the support-acts-for-restaurant exposure, within 2 repos and 1 wave",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "exposure \"an order the customer was told is cancelled ... still listed as waiting on the restaurant's tablet\" = actors \"Said plainly: a restaurant may cook a cancelled order\" and PDC-21; data_flows = nfr Privacy and PDC-07; budget 2 repos = PDC-18; success counted_by actor = REQ-01 counts staff answers",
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
   ],
   "pending_decisions": []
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
  "action": "owner-decides",
  "n": null,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 and candidate 2 are both handover yes (R/V/H all PASS, prd_lint PASS), so a revise is not needed (n=1, n=2)",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "Q1, Q4, Q5, Q8 and Q12 to Q16 and the accepted risks of Q6 and Q9 to Q11 were answered for the owner (acting) and wait in the decision packet for the owner (candidate 2, candidate 1)",
    "candidate": 1
   }
  ]
 },
 "promote_decision": {
  "q": "Q25",
  "chosen_n": 1,
  "why": "Both candidates are handover yes, so this is a risk call; candidate 1's costs are known and can be undone, while candidate 2 rests on unchecked code facts (ASM-17, ASM-18), a bet (ASM-16), an assumed deadline (ASM-15) and a rollback that is not a clean undo. (Product Lead, acting for the owner, MAN-2612; provisional until the owner decides it in the decision packet.)",
  "answers": []
 },
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "needs-input"
 },
 "folds": [
  {
   "q": "Q3",
   "option": "B",
   "change": "ASM-11 is refuted: tiffin-orders has no retention rule (orders are an in-process dict with no delete, expiry or purge); the PRD claims none and builds no delete",
   "targets": [
    "ASM-11"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q5",
   "option": "A",
   "change": "ASM-03 is accepted-risk, confirmed at release; shown false if, on 3 or more dinner services in the 4 weeks after release, more than 10% of orders are still unanswered after 15 minutes; automatic decline then moves to the top of the later list",
   "targets": [
    "ASM-03"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q6",
   "option": "A",
   "change": "ASM-02, ASM-04, ASM-05, ASM-07, ASM-08 and ASM-13 are accepted-risk at their PRD defaults, confirmed at release",
   "targets": [
    "ASM-02",
    "ASM-04",
    "ASM-05",
    "ASM-07",
    "ASM-08",
    "ASM-13"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q7",
   "option": "A",
   "change": "ASM-14 is confirmed with two corrections: tiffin-restaurants turns the orders service's 409 into a bare HTTP 500 with the reason dropped; the orders service does not always keep the first answer today (cancel is allowed from placed or accepted), which REQ-04 changes",
   "targets": [
    "ASM-14",
    "REQ-04"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q9",
   "option": "A",
   "change": "ASM-09 is accepted-risk at the PRD's figures, confirmed at release; shown false if the first 2 weeks of recorded answer times show them clearly unreachable or trivially met; the PM then re-sets them once",
   "targets": [
    "ASM-09"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q10",
   "option": "A",
   "change": "ASM-06 is accepted-risk, confirmed at release; shown false if, in the first 4 weeks after release, many orders are answered more than 15 minutes after placement and customers still phone support; push or SMS then moves up the Later list",
   "targets": [
    "ASM-06"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q11",
   "option": "A",
   "change": "ASM-01 is accepted-risk, confirmed at release; the first 2 weeks of recorded answer times confirm it or show it false, and the figures are re-set once (ASM-09)",
   "targets": [
    "ASM-01"
   ],
   "closes": [],
   "new": []
  }
 ]
}
```
