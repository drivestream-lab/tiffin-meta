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

# Readiness report: INIT-TIF-009 (round 3)

## impact

Candidate 1 touches tiffin-orders, tiffin-console and tiffin-customer-app. The restaurant tablet (tiffin-restaurants) is affected but not changed: it turns the orders service's refusal into a bare 500 (ASM-14), so a restaurant cannot withdraw an order support accepted except by phoning support (PDC-16).

## grounding

Catalogue seams only: the customer, support and order-record owners map to the three repos in the budget. No as-built mapping here; that is `/ground-prd` after the gate.

## questions

None this round. Q7 to Q11 were answered in round 2 and are folded into the candidate (ASM-14 confirmed; PDC-16 one answer per order in REQ-04, CTR-01, actors and Later; ASM-09, 06, 01 accepted-risk with `shown_false_by`). Every assumption is closed or accepted-risk with a way to show it false. The only open question, OPQ-01, is non-blocking (default A) and is asked at promote. The red-team skip is not offered: the item is large (3 repos, `rival-required`).

For the owner at the merge: restaurants have no tablet way to withdraw an accepted order until the Later tablet item ships; they must phone support. The orders-service task for the one-answer rule is assumed to fit 1 wave (ASM-02); the Tech Lead sizes it at spec.

## eval

### Candidate 1

Handover **yes**. Material FAILs: none. Critical: none. Lint: `prd_lint.py` PASS. R6 now PASS (CTR-01 refuses any later accept, reject or cancel and names who and when). All other rows PASS, see manifest quotes. One non-blocking nit: the summary's "the Q8 figures" cites the outline's question by bare id; the success-measure section already names them (ASM-09).

Only one candidate, so there is no comparison. Recommendation: **draft-rival**, a candidate 2 within 2 repos and 1 wave.

1. candidate 1 is handover yes alone: R1-R18, V1-V6 and H1 all PASS, lint clean.
2. the item is large (3 repos), so a rival is required and the skip is not offered; it must fit 2 repos and 1 wave (n=2).

## red-team

1. **Why:** if this job did not exist, customers keep calling support at dinner and support keeps phoning restaurants. Assumed, not measured (the support lead's account, MAN-2570).
2. **Simplicity:** customer status only (1 repo). It shows waiting and "taking longer", but nobody answers a silent order, so the job is not done.
3. **Tradeoff:** a third repo (tiffin-console); support deciding for restaurants (PDC-06) with the tablet unable to show or withdraw it (PDC-16); a queue that needs people at dinner; a kill assumption (ASM-03) that only release can settle.
4. **Assumption:** Assumption: support can work a queue faster than phoning blind (ASM-03). Evidence: Anecdotal.
5. **Failure:** Easy to un-build: no stored status, and recorded answer times stay.
6. **Alternative path:** candidate 2 lets the orders service itself answer a silent order: past a stated deadline the order reads as cancelled with the reason "The restaurant could not be reached in time", worked out when the order is read, so no scheduler. The customer app shows waiting, yes or no; the orders service records answer time and who answered. Two repos (tiffin-orders, tiffin-customer-app), 1 wave. It removes tiffin-console and the support-acts-for-restaurant exposure, and with them ASM-03. It brings its own costs, for the PM to weigh: the restaurant may still see and cook an order the customer was told is cancelled, and a deadline figure that is assumed. The Tech Lead must size the read-time rule; the outline sized automatic decline as an L with a scheduler, so whether a read-time rule avoids that is itself an assumption for the rival to carry.

No decision packet yet: the answers given for the owner (Q1, Q4, Q5, Q8 and the accepted risks of Q6, Q9 to Q11) go to it after the promote question.

## manifest

```json
{
 "id": "INIT-TIF-009",
 "round": 3,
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
  }
 ],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-009/1.md",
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
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the PRD candidate is not signed; it was committed by Mandate at 3baead61e2e8",
   "effect": "answers on it were given by the Product Lead acting for the owner and go to the decision packet"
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
     "quote": "red team ran this round: rival 2 does the same job (every order gets a yes or no) and removes tiffin-console and the support-acts-for-restaurant exposure",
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
  "action": "draft-rival",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 is handover yes alone: R1-R18, V1-V6 and H1 all PASS, prd_lint clean (R6 now PASS after Q8)",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 is a large item (3 repos): a rival is required, within 2 repos and 1 wave, so the red-team skip is not offered (n=2)",
    "candidate": 2
   }
  ]
 },
 "promote_decision": null,
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "pass"
 },
 "folds": [
  {
   "q": "Q3",
   "option": "B",
   "change": "ASM-11 closes refuted: the orders service has no retention rule, so the PRD claims none and builds no delete (nfr Privacy)",
   "targets": [
    "ASM-11"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q5",
   "option": "A",
   "change": "ASM-03 closes accepted-risk, shown false if more than 10% of orders are unanswered after 15 minutes on 3 or more dinner services in the 4 weeks after release",
   "targets": [
    "ASM-03"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q6",
   "option": "A",
   "change": "ASM-02, ASM-04, ASM-05, ASM-07, ASM-08 and ASM-13 close accepted-risk at their defaults",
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
   "change": "ASM-14 closes confirmed: the tablet gets a generic 500 with no reason (REQ-04, actors)",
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
   "change": "ASM-09 closes accepted-risk at the PRD's figures; the PM may re-set them once after 2 weeks of data",
   "targets": [
    "ASM-09"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q10",
   "option": "A",
   "change": "ASM-06 closes accepted-risk, shown false if many orders are answered after 15 minutes and customers still phone support in the first 4 weeks",
   "targets": [
    "ASM-06"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q11",
   "option": "A",
   "change": "ASM-01 closes accepted-risk; the first 2 weeks of recorded answer times confirm it or show it false",
   "targets": [
    "ASM-01"
   ],
   "closes": [],
   "new": []
  }
 ]
}
```
