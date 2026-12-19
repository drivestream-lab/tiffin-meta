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


# Readiness report — INIT-TIF-013, round 1

## impact

Candidate 1 builds auto-decline in tiffin-orders with a `declined` status in tiffin-common, the wording in tiffin-customer-app and the tablet refusal in tiffin-restaurants. The answers Q2 and the Tech Lead (MAN-2729) add tiffin-console (refusal message for support), so the build is 5 repos, about 5 M, one wave. tiffin-couriers ignores `order.declined` (Tech Lead) and is no change.

## grounding

Catalogue seams only: tiffin-orders provides orders-api and order-events; tiffin-restaurants, tiffin-couriers and tiffin-console consume them (service catalogue). Candidate 1's contracts name restaurants and the customer app but not the console or couriers (R6).

## questions

Eleven questions this round (cap 15), the scope-change and assumption answers given `acting` and going to the owner's packet when the facts reach promote: Q1 switch-off needs a restart (scope-change, replaces ASM-03: A); Q2 console brought in (scope-change: A); Q3 waiting orders at a restart (scope-change: C); Q4 ASM-03 refuted (Release & Ops, MAN-2728); Q5 ASM-02 stays open, a Release & Ops commitment not yet checked in production; Q6 to Q10 the Tech Lead's answers (MAN-2729) on ASM-05, ASM-09, ASM-10, ASM-14 and ASM-04; Q11 the bets ASM-01, 06, 08, 11, 12, 13 accepted as release bets.

## eval

### Candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "a customer who has placed an order learns soon after ordering whether the restaurant will make their food"; budget "4 repos, 1 wave (Q3)" |
| R2 | PASS | CAP-01..CAP-04 each carry REQ-01..REQ-13 (REQ-04 -> CAP-04) |
| R3 | PASS | REQ-02: "The order becomes declined with the reason 'the restaurant did not answer in time'" evidence live |
| R4 | PASS | negative_paths CAP-01 waiting: REQ-02 bound "10 minutes" |
| R5 | PASS | actors: Customer, Restaurant staff, Support, Engineering, The system; REQ-05 staff, REQ-06 support |
| R6 | FAIL | CTR-03: provider tiffin-orders, consumer tiffin-restaurants only; data flow D2 sends order.declined to "restaurants and couriers services" and REQ-06/MSG-04 reach support in tiffin-console; no CTR names couriers or the console |
| R7 | PASS | nfr areas security..operations all "specified" |
| R7a | PASS | nfr: "Untrusted input: none rendered, stored or forwarded. The decline reason is set by the system" |
| R7b | PASS | Data flows D1 deadline and reason (server-store), D2 order.declined event (other-repo), basis not personal data |
| R8 | FAIL | ASM-03 "Switching the setting off takes effect without a restart" is status open, but Q1 and Q4 (Release & Ops, MAN-2728) show a release restarts the service; ASM-01, ASM-11, ASM-13 state one fact |
| R9 | PASS | OPQ-01 and OPQ-02: owner PM, blocking no, required by grounding, default later |
| R10 | PASS | non-goals Won't / Later / Discovered; "Adjacent: none. There are no live PRDs" |
| R11 | PASS | REQ-02 and REQ-05 state results, no storage or route |
| R12 | PASS | Discovered: "The support console shows a declined order readably" (OPQ-01); "The courier service ignores order.declined safely" (OPQ-02) |
| R13 | PASS | seams: tiffin-customer-app, tiffin-restaurants, tiffin-orders, tiffin-common, tiffin-console, all in the catalogue |
| R14 | PASS | JRN-02 numbered steps 1-4 from the customer's order to "sees that the order is declined and why (MSG-02)" |
| R15 | PASS | success-measure: "support contacts about unanswered orders, per 100 orders"; guardrail "accepted by restaurants per 100 placed"; kill ">10% auto-declined in any week" |
| R16 | PASS | MSG-01..MSG-04 each say what happened and what the person can do next (MSG-02: "can order again or pick another restaurant") |
| R17 | FAIL | REQ-12: "The service restarts while an order is waiting past its deadline: The order is declined at the next check" while ASM-02 holds orders in one in-memory copy; Q3 and MAN-2728 say a restart drops waiting orders |
| R18 | PASS | SCP-01..SCP-04 carried; discovered surface named with cost: console "up to 1 repo", couriers "up to 1 repo" |

| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ-02..REQ-13 state conditions and results, MSG-01..MSG-04 state wording rules |
| V2 | PASS | adjacent: [] and "There are no live PRDs in docs/prd/" |
| V3 | FAIL (should-fix) | REQ-12 "declined at the next check" (no bound; nfr performance says within one minute); REQ-10 "as today" |
| V4 | FAIL (critical) | REQ-04 "this takes effect without a restart" vs ASM-03 refuted; REQ-12 vs ASM-02 in-memory; seams "tiffin-console (not changed)" vs REQ-06 / MSG-04 shown to support |
| V5 | PASS | every cited id (CAP, REQ, JRN, CTR, OPQ, ASM, PDC, STA, MSG) is defined in the candidate |
| V6 | N/A | no rival drafted; a lone candidate that is handover no |
| H1 | FAIL (critical) | data_flows D2 "to other-repo ... restaurants and couriers services" vs CTR-03 consumer tiffin-restaurants only; seams (console not changed) vs exposure E3 and MSG-04 |

Material FAILs: 3 (R6, R8, R17). Critical: 2 (V4, H1). Lint: prd_lint PASS. Handover: **no**.

Revise list for candidate 1 (folds all answers, nothing new is asked): (1) Q1: REQ-04, JRN-04, nfr rollback and ASM-03 reworded, ASM-03 refuted by MAN-2728; (2) Q2: tiffin-console in scope, budget 5 repos / 1 wave / about 5 M, console removed from Won't, OPQ-01 closed, CTR for the console refusal, release order adds the console; (3) Q3: REQ-12 reworded, durable orders first in Later, Release & Ops counts dinner-hour restarts for a month; (4) CTR-03 consumers gain couriers, or D2 narrows to restaurants (couriers ignore the event, MAN-2729), then H1 holds; (5) merge ASM-01/11/13 and ASM-10/14; ASM-10 narrows to the console, ASM-09 and ASM-05 take the Tech Lead's answers (statuses seven with `declined`; deadline, `declined_at` and `answered_at` added; no push, SMS or email exists); (6) REQ-12 and REQ-10 wording bounded (check every 30 seconds proposed by the Tech Lead; "as today" defined).

### Comparison

One candidate scored; no comparison.

### Recommendation

Revise candidate 1. Reasons: (1) candidate 1 fails R6, R8, R17, V4 and H1; (2) answers Q1, Q2 and Q3 reshape REQ-04, REQ-06 and REQ-12 within the same job.

## manifest

```json
{
 "id": "INIT-TIF-013",
 "round": 1,
 "history": [],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-013/1.md",
  "docs/outline/INIT-TIF-013.md",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"a customer who has placed an order learns soon after ordering whether the restaurant will make their food\"; budget \"4 repos, 1 wave (Q3)\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..CAP-04 each carry REQ-01..REQ-13 (REQ-04 -> CAP-04)"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-02: \"The order becomes declined with the reason 'the restaurant did not answer in time'\" evidence live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative_paths CAP-01 waiting: REQ-02 bound \"10 minutes\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: Customer, Restaurant staff, Support, Engineering, The system; REQ-05 staff, REQ-06 support"
    },
    "R6": {
     "verdict": "FAIL",
     "quote": "CTR-03: provider tiffin-orders, consumer tiffin-restaurants only; data flow D2 sends order.declined to \"restaurants and couriers services\" and REQ-06/MSG-04 reach support in tiffin-console; no CTR names couriers or the console"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr areas security..operations all \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr: \"Untrusted input: none rendered, stored or forwarded. The decline reason is set by the system\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "Data flows D1 deadline and reason (server-store), D2 order.declined event (other-repo), basis not personal data"
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "ASM-03 \"Switching the setting off takes effect without a restart\" is status open, but Q1 and Q4 (Release & Ops, MAN-2728) show a release restarts the service; ASM-01, ASM-11, ASM-13 state one fact"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01 and OPQ-02: owner PM, blocking no, required by grounding, default later"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals Won't / Later / Discovered; \"Adjacent: none. There are no live PRDs\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-02 and REQ-05 state results, no storage or route"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "Discovered: \"The support console shows a declined order readably\" (OPQ-01); \"The courier service ignores order.declined safely\" (OPQ-02)"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-customer-app, tiffin-restaurants, tiffin-orders, tiffin-common, tiffin-console, all in the catalogue"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-02 numbered steps 1-4 from the customer's order to \"sees that the order is declined and why (MSG-02)\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"support contacts about unanswered orders, per 100 orders\"; guardrail \"accepted by restaurants per 100 placed\"; kill \">10% auto-declined in any week\""
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-01..MSG-04 each say what happened and what the person can do next (MSG-02: \"can order again or pick another restaurant\")"
    },
    "R17": {
     "verdict": "FAIL",
     "quote": "REQ-12: \"The service restarts while an order is waiting past its deadline: The order is declined at the next check\" while ASM-02 holds orders in one in-memory copy; Q3 and MAN-2728 say a restart drops waiting orders"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "SCP-01..SCP-04 carried; discovered surface named with cost: console \"up to 1 repo\", couriers \"up to 1 repo\""
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-02..REQ-13 state conditions and results, MSG-01..MSG-04 state wording rules",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "adjacent: [] and \"There are no live PRDs in docs/prd/\"",
     "severity": "none"
    },
    "V3": {
     "verdict": "FAIL",
     "quote": "REQ-12 \"declined at the next check\" (no bound; nfr performance says within one minute); REQ-10 \"as today\"",
     "severity": "should-fix"
    },
    "V4": {
     "verdict": "FAIL",
     "quote": "REQ-04 \"this takes effect without a restart\" vs ASM-03 refuted; REQ-12 vs ASM-02 in-memory; seams \"tiffin-console (not changed)\" vs REQ-06 / MSG-04 shown to support",
     "severity": "critical"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id (CAP, REQ, JRN, CTR, OPQ, ASM, PDC, STA, MSG) is defined in the candidate",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "no rival drafted; a lone candidate that is handover no",
     "severity": "none"
    },
    "H1": {
     "verdict": "FAIL",
     "quote": "data_flows D2 \"to other-repo ... restaurants and couriers services\" vs CTR-03 consumer tiffin-restaurants only; seams (console not changed) vs exposure E3 and MSG-04",
     "severity": "critical"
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
     "what": "support's console lists a declined order, a status it has not shown before",
     "holds": true,
     "prose_id": "REQ-06",
     "quote": "REQ-06: support's accept on a declined order is refused; the Tech Lead reports the console lists only placed orders, so the declined order drops off the list rather than appearing"
    }
   ],
   "data_checks": [
    {
     "data": "a deadline and a decline reason kept on each order",
     "to": "server-store",
     "holds": true,
     "prose_id": "REQ-01",
     "quote": "REQ-01: \"The order is stamped with an answer deadline 10 minutes after placement\""
    },
    {
     "data": "an order.declined event",
     "to": "other-repo",
     "holds": false,
     "prose_id": "CTR-03",
     "quote": "CTR-03 names tiffin-restaurants as the only consumer while the data flow sends the event to \"restaurants and couriers services\""
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "REQ-08",
     "quote": "REQ-08: \"The customer sees 'waiting'\" for a placed order"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "REQ-02",
     "quote": "REQ-02: \"The order becomes declined\""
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
    "text": "candidate 1 has material FAILs R6, R8 and R17 and Critical V4 and H1 (REQ-12 and REQ-04 against the answers on ASM-02 and ASM-03; CTR-03 omits couriers and the console)",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "the answers Q1 (switch-off needs a restart), Q2 (console brought in, 5 repos, about 5 M) and Q3 (waiting orders fall back to support at a restart) change candidate 1's REQ-04, REQ-06, REQ-12, constraints and non-goals, so candidate 1 is revised, not a rival drafted",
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
   "commit": "80d2ea3baf917aac0e012a7a9127ebe92aa53983",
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
  }
 ]
}
```
