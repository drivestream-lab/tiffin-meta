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

# Readiness report: INIT-TIF-008, round 4

## impact
Candidate 1 touches tiffin-common (two new shared statuses), tiffin-orders (the deadline, the answer record, the caller checks), tiffin-restaurants (tablet listing, answers, the restaurant-owns-order check), tiffin-customer-app (waiting, accepted, could-not-be-accepted wording) and tiffin-console (overdue queue, support actions). Budget 5 repos, 3 waves; no change this round.

## grounding
Catalogue seams only. tiffin-orders provides orders-api and order-events; tiffin-restaurants and tiffin-console consume orders-api; tiffin-common provides the order types. Who might care: the Tech Lead for restart persistence and sizing (ASM-05, ASM-08, ASM-09, carried to grounding), the Security Engineer or Platform for the access layer in front of the console (ASM-12), the Legal Adviser (ASM-10), Support (ASM-07).

## questions
No question was asked in round 4. Every assumption has an answer on record: ASM-07 (Q4), ASM-10 (Q6) and ASM-12 (Q10) are open by design and wait for /resolve-decisions; ASM-05, ASM-08 and ASM-09 are carried to grounding; ASM-01 to ASM-04 and ASM-06 are accepted as risks with a signal. No `OPQ-*` is open. The rival is not asked again what candidate 1's answers settled.

## eval
### Candidate 1
Lint (`prd_lint.py`) passes. Round 3's one finding, V4, is fixed: the Size line now says 16 requirements across 5 capabilities (average 3.2), matching REQ-01 to REQ-16. Every other row is unchanged from round 3 and holds. Handover: yes.

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "a customer who places an order learns soon whether their food is coming"; PDC-01 evidence assumed as the outline had it; PDC-02 budget 5 repos, 3 waves; shapes considered priced in repos |
| R2 | PASS | CAP-05 carries REQ-13, REQ-14, REQ-15; every REQ cites a CAP (REQ-01 CAP-01 ... REQ-15 CAP-05) |
| R3 | PASS | REQ-02 "Within 1 minute of the service being back, each such order becomes no-answer"; REQ-01 N2 = 10 minutes; each REQ has an evidence type |
| R4 | PASS | negative_paths CAP-04 "unavailable": "REQ-16", and REQ-16 reads "Support's queue cannot be loaded, or what it shows is older than 30 seconds ... says it cannot be loaded or may be out of date, shows when it was last updated" (MSG-10); waiting bound REQ-10 "within 10 seconds"; N2 10 minutes |
| R5 | PASS | actors: "Staff of another restaurant ... after this they are refused (REQ-13)"; "Anyone else who can reach the orders service or the console ... refused (REQ-14) and cannot read the recorded answers (REQ-15)" |
| R6 | PASS | CTR-02 errors "refused, the order is not this restaurant's: MSG-09"; CTR-03 "refused, not the console or not support or the product team: MSG-09"; providers and consumers are services |
| R7 | PASS | nfr Security "a restaurant answers only its own orders ... (REQ-13); support accept and cancel work only from the console ... (REQ-14, ASM-12); the recorded answers are readable only by support and the product team (REQ-15)"; all eight areas specified |
| R7a | PASS | nfr Privacy "Untrusted input: none is rendered, stored or forwarded; the recorded answer is one of a fixed set, with no free text" |
| R7b | PASS | nfr Privacy "kept in the orders store, visible to support staff and the product team only (REQ-15) ... kept as long as the order itself is kept ... basis legitimate interest"; data_flows declares the role label, not a person (PDC-17) |
| R8 | PASS | ASM-11 refuted (PDC-16) with the access rules as its default; ASM-12 "the company's existing access layer already stands in front of the console": evidence none, confirm-by Security Engineer prd-gate, open and brought by the PM at /resolve-decisions (an outside party's answer, asked in Q8); ASM-08, ASM-09, ASM-05 carried to grounding with if_false; ASM-04 accepted-risk with shown_false_by; ASM-07, ASM-10 open by design |
| R9 | PASS | open-questions "None. The first draft's one open question (a customer cancel button) is closed: later (PDC-11)" |
| R10 | PASS | non-goals Won't: "support login and audit beyond the recorded outcome (the role \"support\" and the time)"; Later lists the support person (PDC-17); Adjacent "none. docs/prd holds no live PRD" |
| R11 | PASS | REQ-13 "the identity of the restaurant comes from something the tablet cannot choose" states a rule, not a mechanism; REQ-07 "they see the waiting message (MSG-01)" |
| R12 | PASS | nfr Migration "An order that is still waiting, unanswered, at the moment of release is in: its deadline counts from when it was placed (REQ-01), so one already past N2 becomes no-answer within 1 minute of release (REQ-02), the others reach the support queue at N1 (REQ-10)" |
| R13 | PASS | seams: tiffin-customer-app, tiffin-restaurants, tiffin-console, tiffin-orders, tiffin-common, all in config/service-catalog-drivestream-lab.yaml |
| R14 | PASS | JRN-05 "1. Staff of one restaurant try to accept or decline an order that belongs to another restaurant. 2. They see MSG-09 and the order is unchanged (REQ-13). ... 4. The restaurant that owns the order still sees it waiting"; CAP-05 cites JRN-05 |
| R15 | PASS | success-measure "customers' calls to support asking where an order is ... fall at least 50% against the release baseline within 4 weeks"; guardrail "orders reaching accepted-or-later as a share of placed orders do not fall more than 2 points"; kill "no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks"; customer-cancel guardrail dropped (PDC-11) |
| R16 | PASS | MSG-10 "The list of waiting orders cannot be loaded, or may be out of date (last updated at [time]). Do not take an empty list to mean nothing is waiting. Reload the page and ... phone the restaurants"; REQ-16 cites MSG-10; JRN-03 step 6 shows it |
| R17 | PASS | STA-06 "none in this item: no customer has a cancel path until the cancel button ships (Later, PDC-11)"; STA-01 to STA-05 each have one meaning and a mover; lifecycle create, change, dependency-lost in, retire out with why |
| R18 | PASS | scope SCP-01 to SCP-04; CAP-05 serves SCP-02 and SCP-04; Later holds the customer cancel button (PDC-11) and the support person (PDC-17); the access rules are inside the 5 repos, 3 waves, sized by ASM-05 |
| V1 | PASS | REQ-14 "the console itself sits behind the company's existing access layer, not a login of its own" is a boundary rule, not a component or layout |
| V2 | PASS | Adjacent: "none. docs/prd holds no live PRD, so no line is touched" |
| V3 | PASS | REQ-02 "within 1 minute"; REQ-07 "within one refresh of the page (10 seconds today)"; REQ-10 "within 10 seconds"; N1 3 minutes, N2 10 minutes. "quickly" and "soon" appear only in the job and title, bounded by N2 |
| V4 | PASS | "Size: 16 requirements across 5 capabilities (an average of 3.2)" and REQ-01 to REQ-16 are defined across CAP-01 to CAP-05 |
| V5 | PASS | cited ids CAP-01 to CAP-05, REQ-01 to REQ-15, JRN-01 to JRN-05, CTR-01 to CTR-04, STA-01 to STA-06, MSG-01 to MSG-09, ASM-01 to ASM-12, PDC-01 to PDC-18 are all defined; no OPQ cited |
| V6 | N/A | no rival candidate exists yet; the red team below names one for candidate 2 |
| H1 | PASS | negative_paths CAP-04 "unavailable": "REQ-16" now covers support's queue (REQ-16 "cannot be loaded ... older than 30 seconds"); every adjacent, exposure, data_flows, untrusted_input and STA-* item holds |

Counts: 0 material FAILs, 0 Critical.

Item checks for H1: adjacent none; both exposures hold (REQ-08, REQ-03); the one data flow holds (REQ-04, REQ-11); no untrusted input; STA-01 to STA-06 hold.

Comparison: one candidate only; the red team below names the rival.

Recommendation: draft the rival (`/write-prd`, candidate 2). (1) Candidate 1 is handover yes alone and is a large item, so the rival cannot be skipped. (2) The rival removes the two new shared statuses and the console queue within 2 repos and 1 wave.

## red-team
1. **Why.** If this job did not exist, customers keep waiting and calling support, which cannot keep up at dinner time. Assumed, not observed: nothing counts the calls or the answer times (PDC-01).
2. **Simplicity.** The smaller job is a deadline in the orders service that cancels an unanswered order and a customer message, with support phoning as today. It is insufficient alone only if support needs a queue to act before N2; that is a bet (ASM-01), not a fact.
3. **Tradeoff.** Candidate 1 pays for two new shared statuses that every consumer must take (CTR-04), a support queue and its stale-queue handling, support accept and cancel, and 5 repos over 3 waves, and it rests on kill assumptions ASM-08 and ASM-09 that nobody has checked.
4. **Assumption.** Assumption: restaurants that do not answer within 10 minutes will not answer later. Evidence: Weak.
5. **Failure.** Moderate to un-build: the new shared statuses are Hard once consumers depend on them; the timer, the queue and the wording are Easy.
6. **Alternative path (candidate 2).** The orders service alone owns the deadline and cancels at N2 using today's cancelled status with a stored reason; the customer app shows waiting, accepted or could not be accepted; the caller checks sit in the orders service; support keeps phoning as today. It does the same job (every order gets an answer by N2). It removes the new shared statuses and the console queue and support actions. Budget 2 repos, 1 wave.

What holds in candidate 1: the deadline, the neutral wording and the access rules answer the brief; the open items are bets or facts with an owner, not gaps in the paper.

## manifest
```json
{
 "id": "INIT-TIF-008",
 "round": 4,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R4",
    "R5",
    "R6",
    "R7",
    "R8",
    "R12",
    "R16",
    "V4",
    "H1"
   ]
  },
  {
   "round": 2,
   "action": "revise",
   "failed": [
    "R4",
    "R12",
    "R16",
    "H1"
   ]
  },
  {
   "round": 3,
   "action": "revise",
   "failed": [
    "V4"
   ]
  }
 ],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-008/1.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-008/questions.md",
  "docs/readiness/INIT-TIF-008/report.md"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"a customer who places an order learns soon whether their food is coming\"; PDC-01 evidence assumed as the outline had it; PDC-02 budget 5 repos, 3 waves; shapes considered priced in repos"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-05 carries REQ-13, REQ-14, REQ-16; every REQ cites a CAP (REQ-01 CAP-01 ... REQ-16 CAP-04)"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-02 \"Within 1 minute of the service being back, each such order becomes no-answer\"; REQ-01 N2 = 10 minutes; each REQ has an evidence type"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative_paths CAP-04 \"unavailable\": \"REQ-16\", and REQ-16 reads \"Support's queue cannot be loaded, or what it shows is older than 30 seconds ... says it cannot be loaded or may be out of date, shows when it was last updated\" (MSG-10); waiting bound REQ-10 \"within 10 seconds\"; N2 10 minutes"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Staff of another restaurant ... after this they are refused (REQ-13)\"; \"Anyone else who can reach the orders service or the console ... refused (REQ-14) and cannot read the recorded answers (REQ-15)\""
    },
    "R6": {
     "verdict": "PASS",
     "quote": "CTR-02 errors \"refused, the order is not this restaurant's: MSG-09\"; CTR-03 \"refused, not the console or not support or the product team: MSG-09\"; providers and consumers are services"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr Security \"a restaurant answers only its own orders ... (REQ-13); support accept and cancel work only from the console ... (REQ-14, ASM-12); the recorded answers are readable only by support and the product team (REQ-15)\"; all eight areas specified"
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Privacy \"Untrusted input: none is rendered, stored or forwarded; the recorded answer is one of a fixed set, with no free text\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "nfr Privacy \"kept in the orders store, visible to support staff and the product team only (REQ-15) ... kept as long as the order itself is kept ... basis legitimate interest\"; data_flows declares the role label, not a person (PDC-17)"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-11 refuted (PDC-16) with the access rules as its default; ASM-12 \"the company's existing access layer already stands in front of the console\": evidence none, confirm-by Security Engineer prd-gate, open and brought by the PM at /resolve-decisions (an outside party's answer, asked in Q8); ASM-08, ASM-09, ASM-05 carried to grounding with if_false; ASM-04 accepted-risk with shown_false_by; ASM-07, ASM-10 open by design"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions \"None. The first draft's one open question (a customer cancel button) is closed: later (PDC-11)\""
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals Won't: \"support login and audit beyond the recorded outcome (the role \\\"support\\\" and the time)\"; Later lists the support person (PDC-17); Adjacent \"none. docs/prd holds no live PRD\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-13 \"the identity of the restaurant comes from something the tablet cannot choose\" states a rule, not a mechanism; REQ-07 \"they see the waiting message (MSG-01)\""
    },
    "R12": {
     "verdict": "PASS",
     "quote": "nfr Migration \"An order that is still waiting, unanswered, at the moment of release is in: its deadline counts from when it was placed (REQ-01), so one already past N2 becomes no-answer within 1 minute of release (REQ-02), the others reach the support queue at N1 (REQ-10)\""
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: tiffin-customer-app, tiffin-restaurants, tiffin-console, tiffin-orders, tiffin-common, all in config/service-catalog-drivestream-lab.yaml"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "JRN-05 \"1. Staff of one restaurant try to accept or decline an order that belongs to another restaurant. 2. They see MSG-09 and the order is unchanged (REQ-13). ... 4. The restaurant that owns the order still sees it waiting\"; CAP-05 cites JRN-05"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure \"customers' calls to support asking where an order is ... fall at least 50% against the release baseline within 4 weeks\"; guardrail \"orders reaching accepted-or-later as a share of placed orders do not fall more than 2 points\"; kill \"no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks\"; customer-cancel guardrail dropped (PDC-11)"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-10 \"The list of waiting orders cannot be loaded, or may be out of date (last updated at [time]). Do not take an empty list to mean nothing is waiting. Reload the page and ... phone the restaurants\"; REQ-16 cites MSG-10; JRN-03 step 6 shows it"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-06 \"none in this item: no customer has a cancel path until the cancel button ships (Later, PDC-11)\"; STA-01 to STA-05 each have one meaning and a mover; lifecycle create, change, dependency-lost in, retire out with why"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "scope SCP-01 to SCP-04; CAP-05 serves SCP-02 and SCP-04; Later holds the customer cancel button (PDC-11) and the support person (PDC-17); the access rules are inside the 5 repos, 3 waves, sized by ASM-05"
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-14 \"the console itself sits behind the company's existing access layer, not a login of its own\" is a boundary rule, not a component or layout"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "Adjacent: \"none. docs/prd holds no live PRD, so no line is touched\""
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-02 \"within 1 minute\"; REQ-07 \"within one refresh of the page (10 seconds today)\"; REQ-10 \"within 10 seconds\"; N1 3 minutes, N2 10 minutes. \"quickly\" and \"soon\" appear only in the job and title, bounded by N2"
    },
    "V4": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "\"Size: 16 requirements across 5 capabilities (an average of 3.2)\" and REQ-01 to REQ-16 are defined across CAP-01 to CAP-05 (3, 3, 3, 4, 3)"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "cited ids CAP-01 to CAP-05, REQ-01 to REQ-16, JRN-01 to JRN-05, CTR-01 to CTR-04, STA-01 to STA-06, MSG-01 to MSG-10, ASM-01 to ASM-12, PDC-01 to PDC-18 are all defined; no OPQ cited"
    },
    "V6": {
     "verdict": "N/A",
     "severity": "none",
     "quote": "no rival candidate exists yet; the red team below names one for candidate 2"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "negative_paths CAP-04 \"unavailable\": \"REQ-16\" now covers support's queue (REQ-16 \"cannot be loaded ... older than 30 seconds\"); every adjacent, exposure, data_flows, untrusted_input and STA-* item holds",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "the customer sees could not be accepted at N2, an outcome they did not trigger",
     "holds": true,
     "prose_id": "REQ-08",
     "quote": "REQ-08 \"The customer sees the same neutral wording for all three (MSG-03): no reason and no blame on the restaurant\""
    },
    {
     "what": "restaurant staff see an unanswered order leave the tablet at N2 and a late accept refused",
     "holds": true,
     "prose_id": "REQ-03",
     "quote": "REQ-03 \"The accept is refused and the order stays no-answer ... the restaurant staff are told (MSG-05)\""
    }
   ],
   "data_checks": [
    {
     "data": "each order's answer (accepted, declined, no answer by deadline, cancelled by support, cancelled by customer), who or what answered as a role or system label (restaurant, support, the deadline; never a person's name or ID), and when, including a late answer refused after N2 and its time; no customer address or phone",
     "to": "server-store",
     "holds": true,
     "prose_id": "REQ-04",
     "quote": "REQ-04 \"who or what answered (the restaurant, support or the deadline: a role or system label, never a person's name or ID) and when, and holds no customer address or phone in that record\"; REQ-11 \"it does not record which person\""
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "STA-01 waiting: \"past N1 it is overdue (an age shown to support, not a status)\" read the same in REQ-10 and JRN-03"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted: \"the restaurant, or support on its behalf\" read the same in REQ-11 and JRN-03"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "STA-03 declined: \"the restaurant said no\" read the same in REQ-04 and JRN-04"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "STA-04",
     "quote": "STA-04 no-answer: \"nobody answered by N2 and the order was cancelled\" read the same in REQ-01 and JRN-02"
    },
    {
     "id": "STA-05",
     "holds": true,
     "prose_id": "STA-05",
     "quote": "STA-05 cancelled-by-support read the same in REQ-11 and JRN-03"
    },
    {
     "id": "STA-06",
     "holds": true,
     "prose_id": "STA-06",
     "quote": "STA-06 cancelled-by-customer: \"none in this item\" read the same in REQ-04 and PDC-11"
    }
   ],
   "pending_decisions": []
  }
 ],
 "red_team": {
  "verdict": "RIVAL",
  "rival_shape": "The orders service alone owns the deadline: at N2 it cancels an unanswered order using the cancelled status that exists today, with a stored reason (no answer), restart-safe from placed_at; the customer app shows waiting, then accepted or could not be accepted; the caller checks (restaurant owns its order, answers readable only by support and the product team) are made in the orders service; support keeps phoning from the console as today, with no new queue and no support accept or cancel built in this item.",
  "same_job": true,
  "assumption": "Assumption: restaurants that do not answer within 10 minutes will not answer later, so an automatic cancel at N2 gives the customer the yes or no without a support step. Evidence: Weak (the brief says some never answer; nothing records answer times, PDC-01).",
  "removes_cost": "two new shared statuses in tiffin-common that force every consumer onto a new shared version (CTR-04), and the new support queue, support accept and cancel path and its stale-queue handling in tiffin-console (REQ-10 to REQ-12, REQ-16)",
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
    "text": "candidate 1 is handover yes alone (every R, V and H row PASS, lint clean), and it is a large item (5 repos, 3 waves, kill assumptions ASM-08 and ASM-09 not observed), so the rival cannot be skipped",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "the rival for n=2 removes the two new shared statuses (CTR-04) and the console queue and support actions, within 2 repos and 1 wave",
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
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-008/1.md",
   "commit": "b91ee82acb45fc937d7f0b9b24a2d9d55cb12a89",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidate 1 is committed on the initiative branch and not signed",
   "effect": "a rival is drafted next (/write-prd, candidate 2); ASM-07, ASM-10 and ASM-12 stay open for /resolve-decisions, ASM-05, ASM-08 and ASM-09 go to grounding"
  }
 ],
 "folds": [
  {
   "q": "Q10",
   "option": "C",
   "change": "Recorded Q10 \u2192 ASM-12: stays open; the PRD does not sign until Platform or Security confirms in writing, from the deployment and not from code, what stands in front of the console; the Product Manager brings it at /resolve-decisions; if refuted it is raised as discovered surface with its cost",
   "targets": [
    "ASM-12",
    "REQ-14"
   ],
   "closes": [],
   "new": []
  }
 ]
}
```
