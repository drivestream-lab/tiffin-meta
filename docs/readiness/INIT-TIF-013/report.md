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


# Readiness report — INIT-TIF-013, round 3

## impact

Candidate 1 (revised after round 2) builds auto-decline in tiffin-orders with a `declined` status in tiffin-common, the wording in tiffin-customer-app, the tablet refusal in tiffin-restaurants and the refusal message for support in tiffin-console: 5 repos, about 5 M, one wave (PDC-15). The courier service ignores `order.declined` (CTR-03). The console change goes against the brief's "console as it is"; it is an acting answer (PDC-11) the owner looks at first.

## grounding

Catalogue seams only: tiffin-orders provides orders-api and order-events; tiffin-restaurants, tiffin-couriers and tiffin-console consume them (service catalogue). Candidate 1's CTR-01..CTR-04 name common, customer app, restaurants and console; couriers appear as a receiver that ignores the event.

## questions

No new question this round (cap 15). Round 1's eleven answers are folded and every blocking question is answered. The open kill assumption ASM-02 was asked in round 1 (Q5, closed `open`: Release & Ops brings the check before the release is signed); ASM-03 (refuted) was asked as Q4 and replaced by Q1; ASM-04 is carried to grounding (Q10); no `OPQ` is open. Nothing asked here would change what we build.

**Round 2 findings, checked.** (1) V4 is fixed: REQ-15 and JRN-04 start the service with the setting OFF and check that an order left 10 minutes is not declined; REQ-04 and nfr reliability no longer need an order that survives the restart. (2) H1 is fixed: ASM-03 is a kill assumption in table and manifest, status refuted; readiness Q1 (`replaces: ASM-03`, answered, applies to candidate 1) is the answered `scope-change` that replaces it, so this is a revise, not a reshape. (3) D1: the seams row now says support sees the decline reason (MSG-04); the D1 sentence in nfr still says "support in the console", the wider and safer wording. It is harmless and is not scored as a FAIL.

**Finding to report, not worked around.** `prd_lint` prints `refuted-kill-assumption: ASM-03` for any refuted kill assumption; it does not read the question log, so it cannot see Q1. The author left the flag at `true` rather than flip it to pass the check, which is right. On the paper and the log, R8 and H1 hold (Q1 replaces ASM-03). But rule 9 makes a lint finding fail its row and `readiness_lint` refuses a yes on it, so R8 is FAIL and handover is no. I do not bend the paper; the finding goes to the Product Lead on an issue with what I would do (accept Q1 as the replacement, set the lint finding aside, run the red team next).

**Also noted (non-blocking).** The recorded text of Q1 option A says "the check reads the setting on every pass"; the PRD now says the setting is read at start (a restart is needed, ASM-03). The PRD is the paper that binds; the owner's packet entry for Q1 should be read with that correction (the restart, the named window and redeploy as the way back are unchanged).

**Pre-mortem (the release failed; why).** (1) Restarts at dinner time lose waiting orders: REQ-12, nfr reliability, durable orders first in Later, Release & Ops counts restarts for a month, ASM-02 open with them. (2) The owner refuses the console change: PDC-11 is first in the owner's packet; the rival below is the fallback and shows what the brief's "console as it is" costs. (3) A wrong early decline: REQ-12 and the kill number. (4) The switch-off cannot be proven: REQ-15 now can be run. (5) Nobody can read the weekly counts: REQ-14.

## eval

### Candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "a customer who has placed an order learns soon after ordering whether the restaurant will make their food"; budget "5 repos, 1 wave" raised by PDC-15 (readiness Q2) |
| R2 | PASS | CAP-01..CAP-04 each carry REQ-01..REQ-15 (REQ-04 and REQ-15 -> CAP-04) |
| R3 | PASS | REQ-02: "The order becomes declined with the reason 'the restaurant did not answer in time'" evidence live |
| R4 | PASS | negative_paths CAP-03 waiting: REQ-08 bound "10 minutes"; REQ-12 "declined within 30 seconds" |
| R5 | PASS | actors: Customer, Restaurant staff, Support, Engineering, The system; REQ-05 staff, REQ-06 support; courier service named as left out and affected |
| R6 | PASS | CTR-03 "The courier service also receives the event and ignores it"; CTR-04 tiffin-orders -> tiffin-console "The refusal returned when support's accept arrives for a declined order" |
| R7 | PASS | nfr areas security..operations all "specified" |
| R7a | PASS | "Untrusted input: none rendered, stored or forwarded. The decline reason is set by the system" |
| R7b | PASS | D1 deadline, reason, declined and answered time (server-store); D2 order.declined event (other-repo); "basis: not personal data (PDC-06)" |
| R8 | FAIL | ASM-02 kill, evidence none, asked of the Release & Ops Lead (readiness Q5), status open; ASM-03 kills_shape true, status refuted, closed as a replaced kill assumption by readiness Q1 (replaces ASM-03, answered, applies-to 1; PDC-10), but prd_lint: "refuted-kill-assumption: ASM-03 kills the shape and the evidence refutes it" (rule 9: a lint finding fails its row); ASM-11/12/13 merged into ASM-01 and ASM-14 into ASM-10, each row complete |
| R9 | PASS | open-questions: "None"; OPQ-01 and OPQ-02 closed by readiness Q2 and Q8 and no longer cited |
| R10 | PASS | non-goals Won't / Later / Discovered; "Adjacent: none. There are no live PRDs in docs/prd/" |
| R11 | PASS | REQ-02 and REQ-05 state results, no storage or route; REQ-12 "the check runs every 30 seconds" is a bound, not a design |
| R12 | PASS | REQ-06 console refusal, REQ-12 "An order that is waiting at a restart ... falls back to support", courier service "ignores the event", orders before switch-on REQ-03 |
| R13 | PASS | seams: tiffin-customer-app, tiffin-restaurants, tiffin-orders, tiffin-common, tiffin-console, all in the catalogue |
| R14 | PASS | JRN-04 numbered steps 1-2 from engineering's release to "auto-declines stop"; JRN-03 steps 1-3 end in MSG-03 / MSG-04 |
| R15 | PASS | success-measure: "support contacts about unanswered orders, per 100 orders", half of baseline, 4 weeks; guardrail "accepted by restaurants per 100 placed"; kill "more than 10% of placed orders auto-declined in any week" |
| R16 | PASS | MSG-01..MSG-04 each say what happened and what to do next (MSG-02 "can order again or pick another restaurant"; MSG-04 "the customer can place a new order") |
| R17 | PASS | STA-01..STA-04 one meaning and mover each; lifecycle "dependency lost — in" and REQ-12 "is not declined by this feature and falls back to support" |
| R18 | PASS | SCP-01..SCP-04 carried; discovered console surface: "bring-in", 1 repo, PDC-11 (scope-change) and PDC-15 (budget); Later items kept |

| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ-01..REQ-15 state conditions and results; MSG-01..MSG-04 state wording rules, no component or layout |
| V2 | PASS | adjacent: [] and "There are no live PRDs in docs/prd/" |
| V3 | PASS | REQ-12 "within 30 seconds" and REQ-10 "as before this change: accepted, or cancelled ... nothing in those texts is added or removed" are bounded in their own cells; REQ-07 "Exactly one outcome stands (accepted, or declined)" is bounded by "never shown both" |
| V4 | PASS | REQ-15 "The service is started with the setting OFF and an order is placed and left unanswered for 10 minutes" -> "The order is not declined (it carries no deadline)"; REQ-04 "orders held in memory at the restart are lost from memory and not declined (REQ-12)"; nfr reliability "the setting is read at start"; JRN-04 step 2 agrees; no section needs an order that survives the restart |
| V5 | PASS | every cited id (CAP, REQ, JRN, CTR, ASM, PDC, STA, MSG) is defined in the candidate; no bare Q{n} left in the REQs |
| V6 | N/A | no rival drafted yet; this run names it (red_team) |
| H1 | PASS | assumptions table "ASM-03 ... (kill assumption)" agrees with manifest ASM-03 "kills_shape": true and status refuted (prose: "closed as a replaced kill assumption (readiness Q1)"); exposures E1-E3, D1/D2, STA-01..04 hold; success.counted_by actor = REQ-... support contacts; budget 5 repos, 1 wave = PDC-15 |

Material FAILs: 1 (R8, on the lint finding only). Critical: 0. Lint: prd_lint FAIL `refuted-kill-assumption: ASM-03`. Handover: **no** (rule 9; `lint-overruled`). Judged on the paper alone, R8 holds and handover would be yes.

### Comparison

One candidate scored; no comparison.

### Recommendation

Revise candidate 1 once the Product Lead has said how the lint's finding is cleared (see Finding below). Reasons: (1) R8 fails only on prd_lint's `refuted-kill-assumption: ASM-03`; every other row, V4 and H1 now pass; (2) the paper and Q1 agree that ASM-03 is replaced, and the author rightly did not flip the flag. When it is cleared, candidate 1 is handover yes alone on a large item (5 repos): the red team runs, cannot be skipped, and its rival must fit at most 4 repos and 1 wave. The red team is held until then: it is only run for a handover-yes candidate. A rival I would name (for the next round, not scored here): record the auto-decline as a cancelled order with the reason, with no new status and no console change (about 3 repos, 1 wave).

## manifest

```json
{
 "id": "INIT-TIF-013",
 "round": 3,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R6",
    "R8",
    "R17",
    "V3",
    "V4",
    "H1"
   ]
  },
  {
   "round": 2,
   "action": "revise",
   "failed": [
    "V4",
    "H1"
   ]
  }
 ],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-013/1.md",
  "docs/outline/INIT-TIF-013.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-013/report.md",
  "docs/readiness/INIT-TIF-013/questions.md"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"a customer who has placed an order learns soon after ordering whether the restaurant will make their food\"; budget \"5 repos, 1 wave\" raised by PDC-15 (readiness Q2)"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..CAP-04 each carry REQ-01..REQ-15 (REQ-04 and REQ-15 -> CAP-04)"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-02: \"The order becomes declined with the reason 'the restaurant did not answer in time'\" evidence live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative_paths CAP-03 waiting: REQ-08 bound \"10 minutes\"; REQ-12 \"declined within 30 seconds\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: Customer, Restaurant staff, Support, Engineering, The system; REQ-05 staff, REQ-06 support; courier service named as left out and affected"
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-03 \"The courier service also receives the event and ignores it\"; CTR-04 tiffin-orders -> tiffin-console \"The refusal returned when support's accept arrives for a declined order\""
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr areas security..operations all \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "\"Untrusted input: none rendered, stored or forwarded. The decline reason is set by the system\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "D1 deadline, reason, declined and answered time (server-store); D2 order.declined event (other-repo); \"basis: not personal data (PDC-06)\""
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "ASM-02 kill, evidence none, asked of the Release & Ops Lead (readiness Q5), status open; ASM-03 kills_shape true, status refuted, closed as a replaced kill assumption by readiness Q1 (replaces ASM-03, answered, applies-to 1; PDC-10), but prd_lint: \"refuted-kill-assumption: ASM-03 kills the shape and the evidence refutes it\" (rule 9: a lint finding fails its row); ASM-11/12/13 merged into ASM-01 and ASM-14 into ASM-10, each row complete"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None\"; OPQ-01 and OPQ-02 closed by readiness Q2 and Q8 and no longer cited"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals Won't / Later / Discovered; \"Adjacent: none. There are no live PRDs in docs/prd/\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-02 and REQ-05 state results, no storage or route; REQ-12 \"the check runs every 30 seconds\" is a bound, not a design"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "REQ-06 console refusal, REQ-12 \"An order that is waiting at a restart ... falls back to support\", courier service \"ignores the event\", orders before switch-on REQ-03"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-customer-app, tiffin-restaurants, tiffin-orders, tiffin-common, tiffin-console, all in the catalogue"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-04 numbered steps 1-2 from engineering's release to \"auto-declines stop\"; JRN-03 steps 1-3 end in MSG-03 / MSG-04"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"support contacts about unanswered orders, per 100 orders\", half of baseline, 4 weeks; guardrail \"accepted by restaurants per 100 placed\"; kill \"more than 10% of placed orders auto-declined in any week\""
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-01..MSG-04 each say what happened and what to do next (MSG-02 \"can order again or pick another restaurant\"; MSG-04 \"the customer can place a new order\")"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01..STA-04 one meaning and mover each; lifecycle \"dependency lost \u2014 in\" and REQ-12 \"is not declined by this feature and falls back to support\""
    },
    "R18": {
     "verdict": "PASS",
     "quote": "SCP-01..SCP-04 carried; discovered console surface: \"bring-in\", 1 repo, PDC-11 (scope-change) and PDC-15 (budget); Later items kept"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-01..REQ-15 state conditions and results; MSG-01..MSG-04 state wording rules, no component or layout",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "adjacent: [] and \"There are no live PRDs in docs/prd/\"",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-12 \"within 30 seconds\" and REQ-10 \"as before this change: accepted, or cancelled ... nothing in those texts is added or removed\" are bounded in their own cells; REQ-07 \"Exactly one outcome stands (accepted, or declined)\" is bounded by \"never shown both\"",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-15 \"The service is started with the setting OFF and an order is placed and left unanswered for 10 minutes\" -> \"The order is not declined (it carries no deadline)\"; REQ-04 \"orders held in memory at the restart are lost from memory and not declined (REQ-12)\"; nfr reliability \"the setting is read at start\"; JRN-04 step 2 agrees; no section needs an order that survives the restart"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id (CAP, REQ, JRN, CTR, ASM, PDC, STA, MSG) is defined in the candidate; no bare Q{n} left in the REQs",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "severity": "none",
     "quote": "no rival drafted yet; this run names it (red_team)"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "assumptions table \"ASM-03 ... (kill assumption)\" agrees with manifest ASM-03 \"kills_shape\": true and status refuted (prose: \"closed as a replaced kill assumption (readiness Q1)\"); exposures E1-E3, D1/D2, STA-01..04 hold; success.counted_by actor = REQ-... support contacts; budget 5 repos, 1 wave = PDC-15"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "the customer sees a declined message saying the restaurant did not answer in time, with nothing about money",
     "holds": true,
     "prose_id": "MSG-02",
     "quote": "MSG-02: \"Says the order was declined because the restaurant did not answer in time ... nothing about money\""
    },
    {
     "what": "an unanswered order leaves the restaurant tablet without staff action, and a late accept is refused",
     "holds": true,
     "prose_id": "REQ-05",
     "quote": "REQ-05: \"The accept is refused with a message saying the order was declined and cannot be accepted\""
    },
    {
     "what": "support's console shows the refusal when support tries to accept a declined order",
     "holds": true,
     "prose_id": "REQ-06",
     "quote": "REQ-06: \"The console shows support MSG-04 (the order was declined automatically and cannot be accepted)\"; seams: \"support sees the decline reason (MSG-04) on a refused accept; nothing else changes\""
    }
   ],
   "data_checks": [
    {
     "data": "a deadline, a decline reason, a declined time and an answered time kept on each order",
     "to": "server-store",
     "holds": true,
     "prose_id": "REQ-14",
     "quote": "REQ-14: \"The order records when it was answered and, for a decline, when it was declined\"; D1 in nfr: \"seen by the orders service, the customer (the reason) and support in the console\" (seams narrows support to the decline reason, MSG-04; the wider line is the safe side)"
    },
    {
     "data": "an order.declined event",
     "to": "other-repo",
     "holds": true,
     "prose_id": "CTR-03",
     "quote": "CTR-03: \"The courier service also receives the event and ignores it ... it is not a consumer that changes\""
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "REQ-08",
     "quote": "REQ-08: \"The order is placed and the restaurant has not answered ... The customer sees 'waiting'\""
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "REQ-02",
     "quote": "REQ-02: \"The order becomes declined with the reason\""
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "JRN-01",
     "quote": "JRN-01 step 2: \"accept it within 10 minutes (STA-03 accepted)\""
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "REQ-10",
     "quote": "REQ-10: \"a restaurant reject stays 'cancelled'\""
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
    "text": "candidate 1 fails R8 on the lint: prd_lint prints refuted-kill-assumption for ASM-03 (kills_shape true, status refuted) and readiness_lint refuses handover yes on it (lint-overruled); the paper and the log agree that readiness Q1 (replaces ASM-03, PDC-10) replaces it, so every other row, V4 and H1 PASS and no PM question is open",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "no write-prd revise can clear it without bending the paper (flipping kills_shape to false is the H1 failure of round 2, and reshape discards a shape the Product Lead's acting answer Q1 kept); the Product Lead decides how the lint is cleared, then the red team runs next round: a large item (5 repos) cannot skip it and its rival must fit at most 4 repos and 1 wave",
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
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-013/1.md",
   "commit": "d581694ab9e20e05471e465a2f387c4f0744772f",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-013.md",
   "commit": "7a88db998c1614381092333dc0fd5aa129b3fcd8",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidate 1 is not signed; the prd gate comes after readiness",
   "effect": "it is revised before the gate"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch",
   "effect": "carried decisions Q2 to Q7 are acting answers waiting for the owner"
  },
  {
   "source": "prd-candidate",
   "what": "prd_lint still prints refuted-kill-assumption for ASM-03, which the lint cannot see is replaced by readiness Q1",
   "effect": "expected until the answered replaces question is read; ASM-03 is not flipped to pass the check"
  }
 ]
}
```
