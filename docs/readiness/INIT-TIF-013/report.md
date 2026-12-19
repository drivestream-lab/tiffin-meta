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


# Readiness report — INIT-TIF-013, round 2

## impact

Candidate 1 (revised after round 1) builds auto-decline in tiffin-orders with a `declined` status in tiffin-common, the wording in tiffin-customer-app, the tablet refusal in tiffin-restaurants and the refusal message for support in tiffin-console: 5 repos, about 5 M, one wave (PDC-15). The courier service ignores `order.declined` and is no change (CTR-03). The console change goes against the brief's "console as it is"; it is an acting answer (PDC-11) the owner must look at first.

## grounding

Catalogue seams only: tiffin-orders provides orders-api and order-events; tiffin-restaurants, tiffin-couriers and tiffin-console consume them (service catalogue). Candidate 1's CTR-01..CTR-04 now name common, customer app, restaurants and console; couriers appear as a receiver that ignores the event (R6 holds).

## questions

No new question this round (cap 15): round 1's eleven answers are folded and every blocking question is answered. The one open kill assumption, ASM-02, was asked in round 1 (Q5, closed `open`: Release & Ops brings the check before signing the release) and is not asked again; ASM-04 is carried to grounding (Q10). The finding below needs no PM decision: it is a wording fix inside the same job.

**The judgment asked for in the task (ASM-11/12/13/14).** R8 does not fail because of them. Each is a complete row (evidence, dependent REQ, default if false, confirm-by, status) that points to the merged fact: ASM-11/12/13 to ASM-01 (accepted-risk, shown false by the stated threshold) and ASM-14 to ASM-10 (refuted). The merge is explicit, so one fact has one decision (readiness Q11, PDC-14) and nothing is asked twice. The outline-assumption-lost check forces the thin rows; that is a tension between the lint and the "one fact, one assumption" rule, to be reported to the Product Lead, not worked around by the paper. Rule 8 is met: the outline's assumptions are carried as ASMs.

**Non-blocking note for the revise.** D1 says support sees the stored fields "in the console", but the console changes by one message only (MSG-04, which carries the decline reason). The statement overstates the audience; it is harmless and can be narrowed to "support sees the decline reason".

**Pre-mortem (the release failed; why).** (1) Restarts at dinner time lose waiting orders: stated in REQ-12 and nfr reliability, durable orders first in Later, Release & Ops counts restarts for a month, ASM-02 open with the Release & Ops Lead. (2) The console change is refused by the owner: PDC-11 is first in the owner's packet; the build can drop CTR-04 and fall back to a silent failed click. (3) A wrong early decline: REQ-12 and the kill number. (4) The switch-off cannot be proven: the V4 finding below. (5) The kill assumption ASM-03 was reclassified as not killing the shape: the H1 finding below.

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
| R8 | PASS | ASM-02 kill, evidence none, asked of the Release & Ops Lead (readiness Q5), status open until they check production; ASM-03 "refuted" by MAN-2728; ASM-11/12/13 "merged there" into ASM-01 and ASM-14 into ASM-10, each row complete (evidence, REQs, default, confirm-by, status) |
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
| V4 | FAIL (critical) | REQ-15 "The setting is OFF and an order placed earlier waits longer than 10 minutes" and REQ-04 "including orders that carried a deadline" vs REQ-12 "An order that is waiting at a restart is lost from memory" and JRN-04 "the service restarts": after the restart that turns the setting off no earlier order is left waiting, so the proof step cannot be run as written; nfr reliability "the check reads the setting on every pass" assumes a setting that changes without a restart (refuted, ASM-03) |
| V5 | PASS | every cited id (CAP, REQ, JRN, CTR, ASM, PDC, STA, MSG) is defined in the candidate; no bare Q{n} left in the REQs |
| V6 | N/A | no rival drafted; a lone candidate that is handover no |
| H1 | FAIL (critical) | assumptions table "ASM-03 | Switching the setting off takes effect without a restart (kill assumption)" vs manifest ASM-03 "kills_shape": false; the outline carried it as a kill assumption and the Q1 log row "replaces ASM-03" needs a refuted kill assumption (bad-replaces). Other items hold: exposures E1-E3, D1/D2, STA-01..04, success.counted_by actor |

Material FAILs: 0. Critical: 2 (V4, H1). Lint: prd_lint PASS. Handover: **no**.

Revise list for candidate 1 (no new question): (1) REQ-15 and JRN-04: the proof step starts the service with the setting OFF, places an order, and checks that it is not declined after 10 minutes (no deadline is stamped); (2) REQ-04: drop "including orders that carried a deadline" (a restart loses them, REQ-12); (3) nfr reliability and rollback: drop "reads the setting on every pass"; the setting is read at start; (4) ASM-03: keep `kills_shape: true` as the outline carried it, status refuted, so that readiness Q1 (replaces ASM-03, PDC-10) closes it as a replaced kill assumption; (5) narrow D1's audience for the console to the decline reason.

### Comparison

One candidate scored; no comparison.

### Recommendation

Revise candidate 1. Reasons: (1) candidate 1 fails V4 and H1 (critical): REQ-15 / REQ-04 against REQ-12 and ASM-02, and ASM-03 "kill assumption" in the table against kills_shape false in the manifest; (2) the fix stays inside the job and needs no new question. After the revise: the facts are one handover-yes candidate on a large item (5 repos, scope brought in after the outline), so the next round runs the red team with a rival within a smaller budget (at most 4 repos, 1 wave, for example the brief's literal "console as it is"), which cannot be skipped.

## manifest

```json
{
 "id": "INIT-TIF-013",
 "round": 2,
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
     "verdict": "PASS",
     "quote": "ASM-02 kill, evidence none, asked of the Release & Ops Lead (readiness Q5), status open until they check production; ASM-03 \"refuted\" by MAN-2728; ASM-11/12/13 \"merged there\" into ASM-01 and ASM-14 into ASM-10, each row complete (evidence, REQs, default, confirm-by, status)"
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
     "verdict": "FAIL",
     "quote": "REQ-15 \"The setting is OFF and an order placed earlier waits longer than 10 minutes\" and REQ-04 \"including orders that carried a deadline\" vs REQ-12 \"An order that is waiting at a restart is lost from memory\" and JRN-04 \"the service restarts\": after the restart that turns the setting off no earlier order is left waiting, so the proof step cannot be run as written; nfr reliability \"the check reads the setting on every pass\" assumes a setting that changes without a restart (refuted, ASM-03)",
     "severity": "critical"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "every cited id (CAP, REQ, JRN, CTR, ASM, PDC, STA, MSG) is defined in the candidate; no bare Q{n} left in the REQs",
     "severity": "none"
    },
    "V6": {
     "verdict": "N/A",
     "quote": "no rival drafted; a lone candidate that is handover no",
     "severity": "none"
    },
    "H1": {
     "verdict": "FAIL",
     "quote": "assumptions table \"ASM-03 | Switching the setting off takes effect without a restart (kill assumption)\" vs manifest ASM-03 \"kills_shape\": false; the outline carried it as a kill assumption and the Q1 log row \"replaces ASM-03\" needs a refuted kill assumption (bad-replaces). Other items hold: exposures E1-E3, D1/D2, STA-01..04, success.counted_by actor",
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
     "what": "support's console shows the refusal when support tries to accept a declined order",
     "holds": true,
     "prose_id": "REQ-06",
     "quote": "REQ-06: \"The console shows support MSG-04 (the order was declined automatically and cannot be accepted)\""
    }
   ],
   "data_checks": [
    {
     "data": "a deadline, a decline reason, a declined time and an answered time kept on each order",
     "to": "server-store",
     "holds": true,
     "prose_id": "REQ-14",
     "quote": "REQ-14: \"The order records when it was answered and, for a decline, when it was declined\""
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
    "text": "candidate 1 fails V4 and H1 (critical): ASM-03 is a kill assumption in the table but kills_shape false in the manifest (readiness Q1 replaces ASM-03, so it must stay a refuted kill assumption), and REQ-15 and REQ-04 need an order stamped before the switch-off to still be waiting after the restart, while REQ-12 and ASM-02 say a restart loses every waiting order, so the proof step cannot be run as written",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "the fix stays inside the job and needs no new question: REQ-15 and JRN-04 test the switch-off with the service started with the setting OFF, ASM-03 stays a refuted kill assumption (a placed order older than 10 minutes is not declined), REQ-04 drops \"including orders that carried a deadline\", and nfr reliability drops \"reads the setting on every pass\"",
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
   "commit": "3a4c321ed433bc96bff5010eaa6b794a8936b003",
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
