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

PRD candidate 1 (revised, committed at 5f7e0fd4e9ca) gives every new order a 5-minute answer deadline and auto-declines a silent order with no payment taken, final, with neutral words to the customer; an order with payment taken stays waiting. It touches tiffin-orders, tiffin-common and tiffin-customer-app (3 repos, 1 wave). Who feels it: customers (benefit), restaurant staff (see an order declined), support (reads the order and reason).

## grounding

Catalogue seams only (config/service-catalog-drivestream-lab.yaml): tiffin-orders owns an order's life; tiffin-common owns the shared status type; tiffin-customer-app consumes orders-api. tiffin-restaurants (the tablet) and tiffin-console are unchanged by this PRD. Code facts are carried to /ground-prd, not read here.

## questions

Round 1: Q1 to Q8, all answered and folded into candidate 1 (PDC-10 to PDC-17). Round 2: Q9 (assumption, answered A, acting for the owner).
- Q9: the paid-order cut rests on most dinner orders having no payment taken at placing; the PRD held that only as prose. Answer A: new kill assumption ASM-14, carried to grounding, owner the Tech Lead; a card hold counts as payment taken; if more than half of dinner orders have payment taken or a hold, PDC-10 reopens before the gate. A plain answer: candidate 1 is scored with it as settled, and the next revise or promote folds it (fold below).
Answered for the owner (acting): Q1 to Q9. They wait in the decision packet when the facts reach promote.

## eval

### Candidate 1

prd_lint: PASS (clean). Rows with id and quote:

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | job: "A customer who orders food learns soon after ordering whether it is coming, at dinner time too."; constraints Budget: "3 repos, 1 wave"; Problem evidence: **assumed** |
| R2 | PASS | capabilities: CAP-01 REQ-01; CAP-02 REQ-02, REQ-03, REQ-04, REQ-09, REQ-10, REQ-11; CAP-03 REQ-05..REQ-08 |
| R3 | PASS | REQ-02: "The order becomes auto-declined, with the reason 'no restaurant answer by the deadline', and nobody entered it" | live |
| R4 | PASS | negative-paths: REQ-05 "Waiting: ... bound 5 minutes, then an order with no payment taken becomes auto-declined (REQ-02)"; REQ-12 "Partial: payment taken, deadline passed ... Stays waiting, MSG-07"; REQ-09, REQ-10, REQ-11 cover unavailable, repeat, partial |
| R5 | PASS | actors: Customer, Restaurant staff, Support staff, The system; REQ-03 "Anyone (restaurant staff on the tablet, support in the console)" |
| R6 | PASS | CTR-01 tiffin-orders -> tiffin-customer-app "Read an order's status"; CTR-02 tiffin-common -> tiffin-orders, tiffin-customer-app |
| R7 | PASS | nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each specified |
| R7a | PASS | nfr Security: "Untrusted input: none new; no user-supplied text is rendered, stored or forwarded." |
| R7b | PASS | nfr Privacy: "no new personal data is kept, shown or sent; no new data flow" |
| R8 | PASS | assumptions ASM-01..ASM-13 each with evidence, dependent REQs, default if false, confirm by, status; ASM-01, ASM-05 and ASM-11 kill the shape; the unrecorded prepaid-share unknown is settled by Q9 (answer A, fold: new ASM-14, carried to grounding, owner the Tech Lead) |
| R9 | PASS | open-questions: OPQ-02 PM, blocking no, required by spec, default "Left as today"; OPQ-01 is closed by PDC-10 and no longer cited |
| R10 | PASS | non-goals: Won't (payments and refunds ...) and Later (tablet reminders, console view, refusal wording, refund step); "Adjacent live PRDs: none" |
| R11 | PASS | REQ-01: "The order is waiting and has an answer deadline 5 minutes after it was placed" (no route, store or control named) |
| R12 | PASS | non-goals Discovered: "(1) a paid order may need a refund step ... Settled as cut by PDC-10 ... (2) Refusal wording on the tablet and console ... Settled as later by PDC-15"; nfr Migration: "orders already waiting at release: OPQ-02" |
| R13 | PASS | seams: tiffin-orders, tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console all in config/service-catalog-drivestream-lab.yaml |
| R14 | PASS | JRN-02: "1. The customer places an order and sees it waiting (MSG-01, STA-01). 2. Nobody answers for 5 minutes. 3. ... STA-04. 4. The customer sees MSG-04" |
| R15 | PASS | success-measure: "This figure alone is not success." guardrails: accepted share within 5 points, kill line 20%, support calls at or below baseline (carried, PDC-08); paid orders left waiting count against the 99% |
| R16 | PASS | REQ-03: "What the tablet and console show on that refusal is not changed in this phase (known gap)"; non-goals Later: clearer refusal wording, "The order was auto-declined at the deadline and cannot be accepted..." (PDC-15); MSG-01, MSG-04, MSG-05, MSG-07 cover every customer wait and outcome |
| R17 | PASS | states: STA-01 waiting (a paid order stays here until staff answer), STA-04 auto-declined "for an order with no payment taken; nobody moves it out"; Lifecycle: create in, change in, retire out, dependency lost out |
| R18 | PASS | constraints: "Budget (Q3): 3 repos, 1 wave: tiffin-orders, tiffin-common, tiffin-customer-app"; non-goals Later: tablet reminders, console view; Discovered decided by OPQ-01 |
| V1 | PASS | REQ-07: "The same reason wording shows on every surface that shows the order" is a requirement, not a design |
| V2 | N/A | adjacent: "none; docs/prd holds no live PRD" |
| V3 | PASS | REQ-09: "auto-declined as soon as the system can act" is bounded by its own condition; REQ-03 "not changed in this phase (known gap)" names the unchanged behaviour and its decision (PDC-15); no unexplained weak modal or either/or in a result cell |
| V4 | PASS | constraints: "The tablet (tiffin-restaurants) and console (tiffin-console) are not changed" agrees with REQ-03, JRN-03 step 3, actors ("get no new message ... in this phase") and MSG list (no staff message); REQ-12 and CTR-01 agree: "an order with payment taken is never auto-declined" |
| V5 | FAIL (should-fix) | non-goals Discovered (1): "which the brief puts out and the outline assumed away (ASM-05)" cites the outline paper in the prose; no bare Q-number or closed OPQ cited; should-fix, carried to the next revise or promote, no user-visible rule rests on it |
| V6 | PASS | red team ran: rival is the same job (a customer learns within 5 minutes) in 2 repos, 1 wave, and removes the new shared status in tiffin-common (CTR-02); it keeps the core capability |
| H1 | PASS | exposures PDC-06 (customer, restaurant staff, support) hold; states STA-01..STA-04 hold; negative_paths cite REQ-09, REQ-10, REQ-03, REQ-11; assumptions kills_shape ASM-01, ASM-05, ASM-11; success.counted_by actor: REQ-06 counts what the customer sees; data_flows and untrusted_input empty, consistent with nfr Privacy and Security |

Material FAIL rows: 0. Critical: 0. Should-fix: 1 (V5). Handover: **yes**.

Not scored as FAIL, noted: the success figure counts what the product itself shows and is true by construction for unpaid orders; it is the outline's decision (PDC-08), carried with three guardrails that can fail and with paid orders counted against it. If the grounded baseline shows the guardrails cannot fail either, it is a reshape reason.

### Comparison

One candidate; nothing to compare.

### Recommendation

Draft a rival (candidate 2) with /write-prd, then run readiness again. Reasons:
1. Candidate 1 is handover yes alone (all rows PASS except the should-fix V5), so a rival is drafted before promote.
2. Candidate 1 touches 3 repos, so the item is large and has no skip; the rival is drafted within 2 repos and 1 wave, removing the new status in tiffin-common.
The Q9 fold (ASM-14) is applied by candidate 2 and by promote.

## red-team

1. **Why.** If this job did not exist, customers keep waiting and phone support; support phones restaurants. Evidence is assumed: no counts (ASM-01, carried to grounding).
2. **Simplicity.** The no-build job is more support staff at dinner time; it does not scale and leaves the customer without an answer. A smaller build, a wait status only, leaves a silent order silent.
3. **Tradeoff.** Costs: 3 repos; a new status in the shared vocabulary (CTR-02), which every consumer must handle; a paid-order gap (REQ-12) that leaves some silent orders silent; a decline restaurants might have made (kill line 20%).
4. **Assumption.** Assumption: a new auto-declined status is needed, so tiffin-common changes (ASM-04). Evidence: None. Also: restaurants answer within 5 minutes (ASM-11). Evidence: None.
5. **Failure.** Moderate to un-build: auto-declined orders stay final and a shared status, once other repos depend on it, is hard to remove. The deadline outcome itself can be switched off (nfr Rollback).
6. **Alternative path.** Same job in 2 repos (tiffin-orders, tiffin-customer-app): the deadline marks a silent order with no payment taken as rejected, with the reason "no restaurant answer by the deadline" on the order, so there is no new status in tiffin-common and no CTR-02. It removes the third repo and the shared-vocabulary change; it must still tell a silent decline apart from a restaurant's rejection by the reason.
What holds: the shape does the job, the cut protects paid orders, and the guardrails can fail.

## manifest

```json
{
 "id": "INIT-TIF-003",
 "round": 2,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R16",
    "V4",
    "V5"
   ]
  }
 ],
 "escalation": null,
 "read": [
  "docs/prd/INIT-TIF-003/1.md",
  "docs/outline/INIT-TIF-003.md",
  "config/service-catalog-drivestream-lab.yaml",
  "docs/readiness/INIT-TIF-003/questions.md",
  "docs/readiness/INIT-TIF-003/report.md",
  "prayog-skills/skills/run-readiness/SKILL.md",
  "prayog-skills/skills/run-readiness/references/checks.md",
  "prayog-skills/references/question-message.md"
 ],
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-003/1.md",
   "commit": "5f7e0fd4e9ca990f5a3f1efd41d43414a701eaa8",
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
   "effect": "this report scores it as committed; the Q9 answer is folded by the next revise or promote"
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
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A customer who orders food learns soon after ordering whether it is coming, at dinner time too.\"; constraints Budget: \"3 repos, 1 wave\"; Problem evidence: **assumed**"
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
     "quote": "negative-paths: REQ-05 \"Waiting: ... bound 5 minutes, then an order with no payment taken becomes auto-declined (REQ-02)\"; REQ-12 \"Partial: payment taken, deadline passed ... Stays waiting, MSG-07\"; REQ-09, REQ-10, REQ-11 cover unavailable, repeat, partial"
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
     "quote": "assumptions ASM-01..ASM-13 each with evidence, dependent REQs, default if false, confirm by, status; ASM-01, ASM-05 and ASM-11 kill the shape; the unrecorded prepaid-share unknown is settled by Q9 (answer A, fold: new ASM-14, carried to grounding, owner the Tech Lead)"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: OPQ-02 PM, blocking no, required by spec, default \"Left as today\"; OPQ-01 is closed by PDC-10 and no longer cited"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: Won't (payments and refunds ...) and Later (tablet reminders, console view, refusal wording, refund step); \"Adjacent live PRDs: none\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"The order is waiting and has an answer deadline 5 minutes after it was placed\" (no route, store or control named)"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "non-goals Discovered: \"(1) a paid order may need a refund step ... Settled as cut by PDC-10 ... (2) Refusal wording on the tablet and console ... Settled as later by PDC-15\"; nfr Migration: \"orders already waiting at release: OPQ-02\""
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
     "quote": "success-measure: \"This figure alone is not success.\" guardrails: accepted share within 5 points, kill line 20%, support calls at or below baseline (carried, PDC-08); paid orders left waiting count against the 99%"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "REQ-03: \"What the tablet and console show on that refusal is not changed in this phase (known gap)\"; non-goals Later: clearer refusal wording, \"The order was auto-declined at the deadline and cannot be accepted...\" (PDC-15); MSG-01, MSG-04, MSG-05, MSG-07 cover every customer wait and outcome"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "states: STA-01 waiting (a paid order stays here until staff answer), STA-04 auto-declined \"for an order with no payment taken; nobody moves it out\"; Lifecycle: create in, change in, retire out, dependency lost out"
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
     "quote": "REQ-09: \"auto-declined as soon as the system can act\" is bounded by its own condition; REQ-03 \"not changed in this phase (known gap)\" names the unchanged behaviour and its decision (PDC-15); no unexplained weak modal or either/or in a result cell",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "constraints: \"The tablet (tiffin-restaurants) and console (tiffin-console) are not changed\" agrees with REQ-03, JRN-03 step 3, actors (\"get no new message ... in this phase\") and MSG list (no staff message); REQ-12 and CTR-01 agree: \"an order with payment taken is never auto-declined\"",
     "severity": "none"
    },
    "V5": {
     "verdict": "FAIL",
     "quote": "non-goals Discovered (1): \"which the brief puts out and the outline assumed away (ASM-05)\" cites the outline paper in the prose; no bare Q-number or closed OPQ cited; should-fix, carried to the next revise or promote, no user-visible rule rests on it",
     "severity": "should-fix"
    },
    "V6": {
     "verdict": "PASS",
     "quote": "red team ran: rival is the same job (a customer learns within 5 minutes) in 2 repos, 1 wave, and removes the new shared status in tiffin-common (CTR-02); it keeps the core capability",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "exposures PDC-06 (customer, restaurant staff, support) hold; states STA-01..STA-04 hold; negative_paths cite REQ-09, REQ-10, REQ-03, REQ-11; assumptions kills_shape ASM-01, ASM-05, ASM-11; success.counted_by actor: REQ-06 counts what the customer sees; data_flows and untrusted_input empty, consistent with nfr Privacy and Security",
     "severity": "none"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees an auto-decline and its reason that no restaurant staff entered; no new personal data, on the existing order record",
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
     "what": "support sees an auto-declined order and its reason in the console; no new personal data, on the existing order record",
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
 "red_team": {
  "verdict": "RIVAL",
  "rival_shape": "Same job in 2 repos (tiffin-orders, tiffin-customer-app): the deadline marks a silent order with no payment taken as rejected, with the reason \"no restaurant answer by the deadline\" on the order, so no new shared status is added in tiffin-common; the customer sees waiting, then the answer, in neutral words; a paid order stays waiting as in candidate 1.",
  "same_job": true,
  "assumption": "A new auto-declined status is needed in tiffin-common to tell a silent decline from a restaurant's rejection (ASM-04). Evidence: None.",
  "removes_cost": "the new shared order status in tiffin-common and its contract CTR-02, which takes a third repo",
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
    "text": "candidate 1 is handover yes alone (R1 to R18, V1 to V6 and H1 all PASS except the should-fix V5), so a rival is drafted before promote",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "candidate 1 touches 3 repos, so the item is large and has no skip (rival-required); the rival is drafted within 2 repos and 1 wave, removing the new status in tiffin-common (CTR-02)",
    "candidate": 1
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
   "q": "Q9",
   "option": "A",
   "change": "Add assumption ASM-14, kills the shape: most dinner orders have no payment taken at placing, and a card hold counts as payment taken; carried to grounding, owner the Tech Lead, who counts dinner orders by payment state at placing over the last 4 weeks; if more than half have payment taken or a hold, PDC-10 (the cut) reopens before the gate with the refund step's cost; the constraints' known-gap line cites ASM-14.",
   "targets": [
    "REQ-12"
   ],
   "new": [
    "ASM-14"
   ],
   "closes": []
  }
 ]
}
```
