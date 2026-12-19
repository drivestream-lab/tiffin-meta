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


# Readiness report — INIT-TIF-013, round 4

## impact

Candidate 1 builds auto-decline in tiffin-orders with a `declined` status in tiffin-common, the wording in tiffin-customer-app, the tablet refusal in tiffin-restaurants and the refusal message for support in tiffin-console: 5 repos, about 5 M, one wave (PDC-15). The courier service ignores `order.declined` (CTR-03). The console change goes against the brief's "console as it is"; it is an acting answer (PDC-11) the owner looks at first. The PRD is unchanged since round 3 (d581694).

## grounding

Catalogue seams only: tiffin-orders provides orders-api and order-events; tiffin-restaurants, tiffin-couriers and tiffin-console consume them (service catalogue). Candidate 1's CTR-01..CTR-04 name common, customer app, restaurants and console; couriers appear as a receiver that ignores the event.

## questions

No new question this round. Every blocking question is answered. ASM-02 (open kill) was asked as Q5; ASM-03 (refuted) was asked as Q4 and replaced by Q1; ASM-04 is carried to grounding (Q10); no `OPQ` is open. Nothing asked here would change what we build.

**Lint finding set aside, and why.** Round 3 scored handover no on one finding: `prd_lint` prints `refuted-kill-assumption: ASM-03`. The Product Lead decided (MAN-2737) to set it aside and go to the red team, not to reshape. Reason: readiness Q1 (`replaces: ASM-03`, answered A, applies-to 1; PDC-10) is the answered replacement, which the skill treats as a revise, not a reshape; `prd_lint` reads only the PRD and cannot see Q1. `kills_shape` is not flipped to pass the check. On the paper, R8 holds and every row passes. **But `readiness_lint` refused a handover yes on this finding again** (`lint-overruled`, checked this round), so this report scores R8 FAIL and handover no, as the facts require. I did not bend the paper.

**What the lint blocks (for the Product Lead).** Candidate 1 cannot reach handover yes, so the loop cannot reach `draft-rival`, `promote` or the prd gate while `prd_lint` prints this finding. The fault is in prayog-skills, not the PRD: the lint should accept a refuted kill assumption that an answered `replaces` question of the log covers (as readiness_lint's own next-step table already does). Suggested fix there; until then the Product Lead needs to clear the finding by a route the pin allows.

**For the owner's packet.** The recorded text of Q1 option A says "the check reads the setting on every pass"; the PRD says the setting is read at start (a restart is needed, ASM-03). The PRD binds; read the packet entry for Q1 with that correction (the restart, the named window and redeploy as the way back are unchanged).

**Pre-mortem (the release failed; why).** (1) Restarts at dinner time lose waiting orders: REQ-12, nfr reliability, durable orders first in Later, Release & Ops counts restarts for a month, ASM-02 open with them. (2) The owner refuses the console change: PDC-11 is first in the owner's packet; the rival below is the fallback. (3) A wrong early decline: REQ-12 and the kill number. (4) The switch-off cannot be proven: REQ-15. (5) Nobody can read the weekly counts: REQ-14.

## eval

### Candidate 1

Scored on the paper; rows as in round 3 (the PRD did not change), with R8 checked against Q1.

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "a customer who has placed an order learns soon after ordering whether the restaurant will make their food"; budget "5 repos, 1 wave" (PDC-15) |
| R2 | PASS | CAP-01..CAP-04 each carry REQ-01..REQ-15 |
| R3 | PASS | REQ-02: "The order becomes declined with the reason" |
| R4 | PASS | REQ-08 bound "10 minutes"; REQ-12 "declined within 30 seconds" |
| R5 | PASS | actors: Customer, Restaurant staff, Support, Engineering, The system |
| R6 | PASS | CTR-03 courier ignores the event; CTR-04 refusal to the console |
| R7 | PASS | nfr areas security..operations all "specified" |
| R7a | PASS | "Untrusted input: none rendered, stored or forwarded" |
| R7b | PASS | D1, D2; "basis: not personal data (PDC-06)" |
| R8 | FAIL | ASM-03 replaced by Q1 (replaces ASM-03, answered A, PDC-10, MAN-2737) — holds on the paper — but prd_lint: "refuted-kill-assumption: ASM-03", and rule 9 fails the row |
| R9 | PASS | open-questions: "None" |
| R10 | PASS | non-goals Won't / Later / Discovered; "Adjacent: none" |
| R11 | PASS | REQ-02, REQ-05 state results; REQ-12 is a bound |
| R12 | PASS | REQ-06, REQ-12, REQ-03 |
| R13 | PASS | seams all in the catalogue |
| R14 | PASS | JRN-04 steps 1-2; JRN-03 steps 1-3 |
| R15 | PASS | "support contacts about unanswered orders, per 100 orders", half of baseline, 4 weeks |
| R16 | PASS | MSG-01..MSG-04 |
| R17 | PASS | STA-01..STA-04 one meaning and mover each |
| R18 | PASS | SCP-01..SCP-04 carried; console "bring-in", PDC-11 and PDC-15 |
| V1..V5 | PASS | as round 3 (V4: REQ-15 starts with the setting OFF) |
| V6 | N/A | no rival drafted yet |
| H1 | PASS | ASM-03 kill in table and manifest agree, status refuted; exposures, D1/D2, STA-01..04 hold |

Material FAILs: 1 (R8, lint only). Critical: 0. Handover: **no** (`lint-overruled` if declared yes). Judged on the paper alone, handover would be yes.

### Comparison

One candidate scored; no comparison.

### Recommendation

Revise candidate 1 once the Product Lead has cleared the lint finding (reasons in the manifest). When cleared, candidate 1 is handover yes alone and the next step is `draft-rival` for the rival below.

## red-team

Run on the paper (a large item: 5 repos, no skip).

1. **Why.** Without the job, unanswered orders go on reaching support by phone at dinner time. Observed (the brief); the rate is unknown until the tally (ASM-01).
2. **Simplicity.** The no-build option is to staff the console more; it fails at dinner time (the brief). The smaller build is the rival below.
3. **Tradeoff.** A new `declined` status every repo must take (tiffin-common, an L), a console change against "console as it is" (PDC-11), 5 repos, a restart to switch off (ASM-03).
4. **Assumption.** Assumption: a cancelled order with a reason is clear enough to the customer, to support and to the weekly counts. Evidence: Weak.
5. **Failure.** Candidate 1: Hard to un-build (a status in the shared contract). Rival: Easy.
6. **Alternative path.** Record the auto-decline as a cancelled order with the reason "the restaurant did not answer in time": no new status in tiffin-common, no console change; about 3 repos (orders, customer app, restaurants), 1 wave. Same job; removes the new status and the console change. It is also the fallback if the owner refuses PDC-11. What holds: the 10-minute rule, the customer answer and the switch carry over unchanged.

## manifest

```json
{
 "id": "INIT-TIF-013",
 "round": 4,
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
  },
  {
   "round": 3,
   "action": "revise",
   "failed": [
    "R8"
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
     "quote": "ASM-02 kill, evidence none, asked of the Release & Ops Lead (readiness Q5), status open; ASM-03 kills_shape true, status refuted, replaced by readiness Q1 (kind scope-change, replaces ASM-03, answered A, applies-to 1; PDC-10; Product Lead MAN-2737 says set the lint finding aside), but prd_lint still prints \"refuted-kill-assumption: ASM-03 kills the shape and the evidence refutes it\" (rule 9: a lint finding fails its row); ASM-11/12/13 merged into ASM-01 and ASM-14 into ASM-10, each row complete"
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
 "red_team": {
  "verdict": "RIVAL",
  "same_job": true,
  "rival_shape": "Record the automatic decline as a cancelled order with the reason 'the restaurant did not answer in time': no new status in tiffin-common, no console change; same 10-minute rule, switch and customer answer.",
  "assumption": "Assumption: a cancelled order with a reason is clear enough for the customer, support and the weekly counts. Evidence: Weak.",
  "removes_cost": "the new declined status every repo must take in tiffin-common and the console change against 'console as it is' (PDC-11)",
  "budget": {
   "repos": 3,
   "waves": 1
  }
 },
 "recommend": {
  "action": "revise",
  "n": 1,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 fails R8 only on prd_lint's refuted-kill-assumption: ASM-03; readiness_lint refused handover yes again (lint-overruled) although readiness Q1 (replaces ASM-03, PDC-10) replaces it; every other row, V4 and H1 PASS",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "a revise cannot clear it without bending the paper (kills_shape stays true, MAN-2737); the fault is in prayog-skills: the lint should accept a refuted kill assumption that an answered replaces question covers, so the Product Lead decides how the finding is cleared",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "the red team ran on the paper (large item, 5 repos): its rival fits 3 repos and 1 wave and is the fallback if the owner refuses PDC-11; when the lint is cleared, candidate 1 is handover yes and the next step is draft-rival n=2",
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
  },
  {
   "source": "prd-candidate",
   "what": "round 4 sets prd_lint refuted-kill-assumption: ASM-03 aside on the Product Lead's decision (MAN-2737)",
   "effect": "readiness Q1 is the answered replaces question; kills_shape is not flipped"
  }
 ]
}
```
