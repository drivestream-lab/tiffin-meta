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

# Readiness report: INIT-TIF-008, round 2

## impact
Candidate 1 touches tiffin-common (two new shared statuses), tiffin-orders (the deadline, the answer record, the caller checks), tiffin-restaurants (tablet listing, answers, the restaurant-owns-order check), tiffin-customer-app (waiting, accepted, could-not-be-accepted wording) and tiffin-console (overdue queue, support actions). Budget 5 repos, 3 waves; no change this round.

## grounding
Catalogue seams only. tiffin-orders provides orders-api and order-events; tiffin-restaurants and tiffin-console consume orders-api; tiffin-common provides the order types. Who might care: the Tech Lead for restart persistence and sizing (ASM-05, ASM-08, ASM-09, carried to grounding), the Security Engineer or Platform for the access layer in front of the console (ASM-12), the Legal Adviser (ASM-10), Support (ASM-07).

## questions
One question was asked in round 2, recorded in `docs/readiness/INIT-TIF-008/questions.md`, answered by whoever was acting for the owner.
- Q10 ASM-12 (the access layer in front of the console) open (C): the Product Manager brings Platform's or Security's written deployment check at /resolve-decisions; the PRD does not sign until then.
Round 1's nine answers (Q1 to Q9) are folded into the candidate (PDC-10 to PDC-18) and each row they touched is re-scored below. ASM-07 and ASM-10 stay open by design for /resolve-decisions. The three findings need no product decision: the author closes them by revising.

## eval
### Candidate 1
Round 1 failing rows re-judged: R5, R6, R7, R8, V4 now PASS (REQ-13 to REQ-15, MSG-09, CTR-02 and CTR-03 refusal errors, ASM-11 refuted, role label only). R4, R12, R16 and H1 still FAIL, on new grounds that the revision exposed. Lint (`prd_lint.py`) passes. Handover: no.

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "a customer who places an order learns soon whether their food is coming"; PDC-01 evidence assumed as the outline had it; PDC-02 budget 5 repos, 3 waves; shapes considered priced in repos |
| R2 | PASS | CAP-05 carries REQ-13, REQ-14, REQ-15; every REQ cites a CAP (REQ-01 CAP-01 ... REQ-15 CAP-05) |
| R3 | PASS | REQ-02 "Within 1 minute of the service being back, each such order becomes no-answer"; REQ-01 N2 = 10 minutes; each REQ has an evidence type |
| R4 | FAIL | negative_paths CAP-04 "unavailable": "REQ-09", but REQ-09 is "The customer page cannot get the order's status" (MSG-04, customer); no REQ covers support's queue being unreachable or failing to load. Unauthorized (REQ-13 to REQ-15) and the waiting bounds (N2 10 minutes; queue 10 s) now pass |
| R5 | PASS | actors: "Staff of another restaurant ... after this they are refused (REQ-13)"; "Anyone else who can reach the orders service or the console ... refused (REQ-14) and cannot read the recorded answers (REQ-15)" |
| R6 | PASS | CTR-02 errors "refused, the order is not this restaurant's: MSG-09"; CTR-03 "refused, not the console or not support or the product team: MSG-09"; providers and consumers are services |
| R7 | PASS | nfr Security "a restaurant answers only its own orders ... (REQ-13); support accept and cancel work only from the console ... (REQ-14, ASM-12); the recorded answers are readable only by support and the product team (REQ-15)"; all eight areas specified |
| R7a | PASS | nfr Privacy "Untrusted input: none is rendered, stored or forwarded; the recorded answer is one of a fixed set, with no free text" |
| R7b | PASS | nfr Privacy "kept in the orders store, visible to support staff and the product team only (REQ-15) ... kept as long as the order itself is kept ... basis legitimate interest"; data_flows declares the role label, not a person (PDC-17) |
| R8 | PASS | ASM-11 refuted (PDC-16) with the access rules as its default; ASM-12 "the company's existing access layer already stands in front of the console": evidence none, confirm-by Security Engineer prd-gate, open and brought by the PM at /resolve-decisions (an outside party's answer, asked in Q8); ASM-08, ASM-09, ASM-05 carried to grounding with if_false; ASM-04 accepted-risk with shown_false_by; ASM-07, ASM-10 open by design |
| R9 | PASS | open-questions "None. The first draft's one open question (a customer cancel button) is closed: later (PDC-11)" |
| R10 | PASS | non-goals Won't: "support login and audit beyond the recorded outcome (the role \"support\" and the time)"; Later lists the support person (PDC-17); Adjacent "none. docs/prd holds no live PRD" |
| R11 | PASS | REQ-13 "the identity of the restaurant comes from something the tablet cannot choose" states a rule, not a mechanism; REQ-07 "they see the waiting message (MSG-01)" |
| R12 | FAIL | nfr Migration "orders placed before release keep their existing status and have no recorded answer" is silent on an order that is waiting, unanswered, at the moment of release: REQ-01 reads "A new order has waited N2" and REQ-10 shows orders that "waited N1", so whether such an order gets the deadline, the queue entry and the customer wording is neither covered, out nor discovered |
| R13 | PASS | seams: tiffin-customer-app, tiffin-restaurants, tiffin-console, tiffin-orders, tiffin-common, all in config/service-catalog-drivestream-lab.yaml |
| R14 | PASS | JRN-05 "1. Staff of one restaurant try to accept or decline an order that belongs to another restaurant. 2. They see MSG-09 and the order is unchanged (REQ-13). ... 4. The restaurant that owns the order still sees it waiting"; CAP-05 cites JRN-05 |
| R15 | PASS | success-measure "customers' calls to support asking where an order is ... fall at least 50% against the release baseline within 4 weeks"; guardrail "orders reaching accepted-or-later as a share of placed orders do not fall more than 2 points"; kill "no-answer cancellations above 10% of dinner-peak orders in 2 consecutive weeks"; customer-cancel guardrail dropped (PDC-11) |
| R16 | FAIL | messages MSG-01 to MSG-09: none for a support agent whose queue cannot be loaded or has gone stale (REQ-10, REQ-12 cover only "updates within 10 seconds" and the empty queue); MSG-04 is the customer's. MSG-09 now tells a refused caller "contact support" and MSG-03 names a next step, so the refusals pass |
| R17 | PASS | STA-06 "none in this item: no customer has a cancel path until the cancel button ships (Later, PDC-11)"; STA-01 to STA-05 each have one meaning and a mover; lifecycle create, change, dependency-lost in, retire out with why |
| R18 | PASS | scope SCP-01 to SCP-04; CAP-05 serves SCP-02 and SCP-04; Later holds the customer cancel button (PDC-11) and the support person (PDC-17); the access rules are inside the 5 repos, 3 waves, sized by ASM-05 |
| V1 | PASS | REQ-14 "the console itself sits behind the company's existing access layer, not a login of its own" is a boundary rule, not a component or layout |
| V2 | PASS | Adjacent: "none. docs/prd holds no live PRD, so no line is touched" |
| V3 | PASS | REQ-02 "within 1 minute"; REQ-07 "within one refresh of the page (10 seconds today)"; REQ-10 "within 10 seconds"; N1 3 minutes, N2 10 minutes. "quickly" and "soon" appear only in the job and title, bounded by N2 |
| V4 | PASS | nfr Privacy "who or what answered as a role or system label ... never a person's name or ID" agrees with REQ-04, REQ-11 "as the role \"support\" ... does not record which person" and data_flows; nfr Security agrees with REQ-13 to REQ-15 and the summary |
| V5 | PASS | cited ids CAP-01 to CAP-05, REQ-01 to REQ-15, JRN-01 to JRN-05, CTR-01 to CTR-04, STA-01 to STA-06, MSG-01 to MSG-09, ASM-01 to ASM-12, PDC-01 to PDC-18 are all defined; no OPQ cited |
| V6 | N/A | no rival candidate exists; candidate 1 is handover no, so no red team ran |
| H1 | FAIL | negative_paths CAP-04 "unavailable": "REQ-09" vs REQ-09 "The customer page cannot get the order's status": the cited REQ does not cover that category for support's queue. Every adjacent, exposure, data_flows, untrusted_input and STA-* item holds (below) |

Counts: 3 material FAILs (R4, R12, R16), 1 Critical (H1).

Item checks for H1: adjacent none; both exposures hold (REQ-08, REQ-03); the one data flow holds (REQ-04, REQ-11); no untrusted input; STA-01 to STA-06 hold. The only mismatch is the negative_paths citation.

Comparison: one candidate only; no red team runs while candidate 1 is handover no.

Recommendation: revise candidate 1 (`/write-prd` revise). (1) CAP-04 gets a real unavailable path: a REQ and a MSG for a queue that cannot load or is stale, and negative_paths cites it. (2) State what happens to orders already waiting when the release lands. Q4, Q6 and Q10 wait for /resolve-decisions; ASM-05, ASM-08, ASM-09 wait for grounding.

## manifest
```json
{
 "id": "INIT-TIF-008",
 "round": 2,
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
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"a customer who places an order learns soon whether their food is coming\"; PDC-01 evidence assumed as the outline had it; PDC-02 budget 5 repos, 3 waves; shapes considered priced in repos"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-05 carries REQ-13, REQ-14, REQ-15; every REQ cites a CAP (REQ-01 CAP-01 ... REQ-15 CAP-05)"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-02 \"Within 1 minute of the service being back, each such order becomes no-answer\"; REQ-01 N2 = 10 minutes; each REQ has an evidence type"
    },
    "R4": {
     "verdict": "FAIL",
     "material": true,
     "quote": "negative_paths CAP-04 \"unavailable\": \"REQ-09\", but REQ-09 is \"The customer page cannot get the order's status\" (MSG-04, customer); no REQ covers support's queue being unreachable or failing to load. Unauthorized (REQ-13 to REQ-15) and the waiting bounds (N2 10 minutes; queue 10 s) now pass"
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
     "verdict": "FAIL",
     "material": true,
     "quote": "nfr Migration \"orders placed before release keep their existing status and have no recorded answer\" is silent on an order that is waiting, unanswered, at the moment of release: REQ-01 reads \"A new order has waited N2\" and REQ-10 shows orders that \"waited N1\", so whether such an order gets the deadline, the queue entry and the customer wording is neither covered, out nor discovered"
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
     "verdict": "FAIL",
     "material": true,
     "quote": "messages MSG-01 to MSG-09: none for a support agent whose queue cannot be loaded or has gone stale (REQ-10, REQ-12 cover only \"updates within 10 seconds\" and the empty queue); MSG-04 is the customer's. MSG-09 now tells a refused caller \"contact support\" and MSG-03 names a next step, so the refusals pass"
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
     "quote": "nfr Privacy \"who or what answered as a role or system label ... never a person's name or ID\" agrees with REQ-04, REQ-11 \"as the role \\\"support\\\" ... does not record which person\" and data_flows; nfr Security agrees with REQ-13 to REQ-15 and the summary"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "cited ids CAP-01 to CAP-05, REQ-01 to REQ-15, JRN-01 to JRN-05, CTR-01 to CTR-04, STA-01 to STA-06, MSG-01 to MSG-09, ASM-01 to ASM-12, PDC-01 to PDC-18 are all defined; no OPQ cited"
    },
    "V6": {
     "verdict": "N/A",
     "severity": "none",
     "quote": "no rival candidate exists; candidate 1 is handover no, so no red team ran"
    },
    "H1": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "negative_paths CAP-04 \"unavailable\": \"REQ-09\" vs REQ-09 \"The customer page cannot get the order's status\": the cited REQ does not cover that category for support's queue. Every adjacent, exposure, data_flows, untrusted_input and STA-* item holds (below)"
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
 "red_team": null,
 "recommend": {
  "action": "revise",
  "n": 1,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 R4 and H1 fail: negative_paths CAP-04 unavailable cites REQ-09, which is the customer page, so a support queue that cannot load has no REQ",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 R16 fails: no MSG tells a support agent the queue cannot be loaded or is stale",
    "candidate": 1
   },
   {
    "id": "3",
    "text": "candidate 1 R12 fails: nfr Migration is silent on orders already waiting at release",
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
   "path": "docs/prd/INIT-TIF-008/1.md",
   "commit": "1fa98d94174499e590256ddbb2cf65e2a2ea7de7",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidate 1 is committed on the initiative branch and not signed",
   "effect": "revise folds the three findings into candidate 1"
  }
 ]
}
```
