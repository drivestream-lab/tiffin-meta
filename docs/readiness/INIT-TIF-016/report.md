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
contributors: [mandate-test-2[bot]]
model: claude-sonnet-5-5
on-behalf-of: 0xbeefdead
---

# Readiness — INIT-TIF-016

Round 8 (round 7 text kept below, updated). Candidate 2 (d92b2490cc36) is judged after the revise that folded Q8 (PDC-14, PDC-12), Q9 (PDC-13, PDC-15), the Tech Lead's checks (ASM-03 confirmed, ASM-05 refuted) and Release & Ops' answer on ASM-16.

## impact
Candidate 2: tiffin-orders (the 10-minute decline, the one-answer rule, the stored reason, the switch, the words of the late-accept refusal), tiffin-restaurants (the tablet's accept route shows staff the refusal) and tiffin-customer-app (waiting and result wording). The console (tiffin-console) is not changed (PDC-10).

## grounding
Not done from meta. Facts checked by their owners and recorded in the candidate: ASM-03 confirmed and ASM-05 refuted (Tech Lead, MAN-2817), ASM-04 (Legal Adviser, MAN-2795, MAN-2819), ASM-07 (Release & Ops, MAN-2796, MAN-2804), ASM-08 (Tech Lead, MAN-2797). Carried to the Tech Lead at grounding: ASM-02, ASM-13, ASM-14, ASM-16 (Release & Ops confirms the instance count before they sign; no go-live otherwise).

## questions
Q8 (promote: candidate 2) and Q9 (OPQ-01: A, declined within 1 minute of recovery) were answered by the owner on cards; Q9 folds into REQ-15 at promote. Earlier text: every finding of round 6 is folded and nothing blocking is open. Q8 and Q9 were answered for the owner by the Product Lead outside the capped log (ask.py refuses non-escalation questions on a capped loop); they reach the owner as decision-packet entries. OPQ-01 (after an outage, non-blocking, default "declined within 1 minute of recovery") and the promote question are put to the PM after the owner has resolved the packet.

## eval
Candidate 1 (bd9c5af2e323, unchanged since round 4): material FAILs 0, Critical 0, handover yes.

Candidate 2 (d92b2490cc36), prd_lint PASS (two unknown-role warnings): material FAILs 0, Critical 0, should-fix 0, handover yes. Round 6's R8, R16, V3, V4 and V5 are cleared: ASM-05 is refuted with its consequence in budget (PDC-14), MSG-07 has words and Legal's rule, REQ-03 no longer points at undefined words, the privacy sentence and the candidate wording are fixed.

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Repos / waves | 3 / 1 (about 6 to 6.5 M against 6 M) | 3 / 1 (about 5.5 to 6 M against 6 M, no slack) |
| Staff told of a decline | the order leaves the tablet | only when they tap accept and read MSG-07 |
| Stored reason seen by | customer and staff | customer only |
| Handover | yes | yes |

The two shapes now differ in one thing: candidate 1 takes a declined order off the tablet (a tablet feed, ASM-16 dependency, about 0.5 to 1 M more), candidate 2 does not and carries the bet that a refusal at tap time is enough (ASM-18).

### Recommendation
promote:
1. candidates 1 and 2 are both handover yes (candidate 2: prd_lint PASS, zero material FAILs, zero Critical).
2. the owner answered all 12 packet entries and each equals its provisional answer (Q1 to Q12), so nothing folds and nothing reshapes; the packet is resolved at cycle 1.

Next: OPQ-01 (after an outage; PM; non-blocking; default "declined within 1 minute of recovery") and the promote question (candidate 1 or 2) go to the PM. PDC-12 to PDC-15 and the choice to revise the rival were answered for the owner by the Product Lead and are not in the packet; the owner confirms them there.

## red-team
Run in round 4; kept. The rival is candidate 2. Drafted at 2 repos; PDC-14 raised it to 3 (the tablet's accept route shows the refusal). It removes the tablet feed and the order leaving the tablet; it costs staff learning of a decline only when they tap.

## manifest

```json
{
  "id": "INIT-TIF-016",
  "round": 8,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R4",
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
        "R8",
        "R12",
        "R16",
        "V3",
        "V4",
        "V5",
        "H1"
      ]
    },
    {
      "round": 3,
      "action": "revise",
      "failed": [
        "R8",
        "V3",
        "V4",
        "H1"
      ]
    },
    {
      "round": 4,
      "action": "draft-rival"
    },
    {
      "round": 5,
      "action": "revise",
      "failed": [
        "R8",
        "R16",
        "V3",
        "V4",
        "V5"
      ]
    },
    {
      "round": 6,
      "action": "revise"
    },
    {
      "round": 7,
      "action": "owner-decides"
    }
  ],
  "escalation": {
    "q": "Q7",
    "choice": "extend",
    "why": "The owner chose to extend once: one more round to fold the answers into candidate 2, judge again, then ask the promote question.",
    "extra_rounds": 1
  },
  "read": [
    "docs/prd/INIT-TIF-016/1.md",
    "docs/prd/INIT-TIF-016/2.md",
    "docs/outline/INIT-TIF-016.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-TIF-016/questions.md"
  ],
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-016/1.md",
      "commit": "bd9c5af2e323",
      "status": "unsigned"
    },
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-016/2.md",
      "commit": "d92b2490cc36",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "both candidates are on the initiative branch, not on the integration branch",
      "effect": "the report may change if either does"
    },
    {
      "source": "prd-candidate",
      "what": "the owner has not yet confirmed the answers given for them (PDC-12, PDC-13, PDC-14, PDC-15 and the promote answer to revise the rival)",
      "effect": "they go to the owner in the decision packet"
    },
    {
      "source": "prd-candidate",
      "what": "the red team's rival was drafted at 2 repos (round 4); the owner's budget answer PDC-14 raised it to 3 repos (the tablet's accept route shows staff the refusal), so it now has candidate 1's budget and differs in not taking the declined order off the tablet",
      "effect": "red_team.budget records the rival as red-teamed; the rival-over-budget rule no longer describes the revised candidate"
    },
    {
      "source": "decision-packet",
      "what": "the owner's answers in decisions.md were recorded without option letters; they were prefixed with the matching letter (A, Q10 B) with the words unchanged, by decision of the Product Lead (MAN-2826)",
      "effect": "each answer equals its provisional answer, so nothing folds"
    },
    {
      "source": "prd-candidate",
      "what": "PDC-12, PDC-13, PDC-14, PDC-15 and the choice to revise the rival were answered for the owner outside the capped log and are not in the packet",
      "effect": "the owner still confirms them with the promote question"
    },
    {
      "source": "question-log",
      "what": "Q8 (promote) and Q9 (OPQ-01) are recorded with kind prd-escalation because the capped loop treats every new question as an escalation; the owner answered both on cards (answered-by: owner)",
      "effect": "Q8 is the promote decision (promote_decision.q)"
    }
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"knows within 11 minutes whether the food is coming\"; budget 3 repos, 1 wave (PDC-02); constraints \"about 6 to 6.5 M against a stated guess of 6 M per wave\" with the Tech Lead cut order (ASM-03)"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each list REQs; REQ-17 cites CAP-04"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-04: \"Exactly one takes effect: whichever is recorded first\" with the window \"at most 1 minute after the 10th minute\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "CAP-05 error: \"Support on a declined order is refused and the order does not change; the console shows no message, as today (PDC-10)\"; waiting bound \"10 minutes plus 1\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support, Operations, Courier (not affected)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders -> tiffin-customer-app; CTR-02 tiffin-orders -> tiffin-restaurants"
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration/compatibility, Rollback, Operations all specified"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Security: \"The decline reason comes from a fixed list; no free text is rendered or stored\"; untrusted_input []"
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows: \"decline reason stored with the order\" who_can_see \"customer, restaurant staff\"; nfr Privacy \"Seen by the customer and restaurant staff only; support sees no reason\""
        },
        "R8": {
          "verdict": "PASS",
          "material": true,
          "quote": "ASM-17 \"1 in 10 (10%) or more of all support contacts in the 4 weeks after switch-on (a proposal, ASM-09)\"; the Later entry and ASM-09 carry the same number; status_note \"will repeat taps\", no weak modal"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01 owner PM, blocking no, required-by spec, default \"Declined within 1 minute of recovery (REQ-15)\""
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't and Later lists; \"Adjacent lines: none; no live PRD exists.\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-17 name conditions and observable results with no control, store or route"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "actors: \"Support: ... The console is not changed: a refused change shows support nothing\"; Later: \"a console message when a change is refused\" (PDC-10, ASM-17)"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-restaurants, tiffin-customer-app, tiffin-console (unchanged) - the services the catalogue names for the three CAP surfaces"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 each numbered steps from the actor's trigger to what they see, e.g. JRN-03 \"A staff member taps accept late and sees ... (MSG-07)\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: counted \"contacts from customers to support about unanswered orders, per 100 orders placed\"; kill and guardrail carried from PDC-07"
        },
        "R16": {
          "verdict": "PASS",
          "quote": "MSG-01..MSG-07, MSG-09..MSG-11 cover customer, staff and operations; support: \"the console shows nothing, as today (PDC-10)\" is a decided, recorded gap"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 waiting, STA-02 accepted, STA-03 declined; lifecycle dependency lost in (REQ-15)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "SCP-01..SCP-05 each served by CAP-01..CAP-05; discovered PDC-09 bring-in 0 repos, PDC-10 later; 3 repos within budget"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-17 state conditions and results, not designs",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: [] - no live PRD in docs/prd/"
        },
        "V3": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "summary, CAP-02, stakeholder line, REQ-03 and the CAP-02 error row say \"an accept after the decline is recorded is refused\"; ASM-17 and Later carry 1 in 10 (10%); only \"Operations may repeat under stress\" (CAP-04 repeat, why cell) remains, a reason not a result"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "ASM-01 \"under 1 in 5 (20%)\" = success-measure Early read = ASM-10; nfr Privacy \"no message goes to customers ... the operations notice (MSG-11) carries no personal data\" agrees with REQ-17; summary \"no room\" = constraints \"no room\"; REQ-06's 11-minute bound inherits REQ-01's \"while the automatic decline is on\", with REQ-11 and REQ-15 stating the exceptions"
        },
        "V5": {
          "verdict": "PASS",
          "quote": "no bare Q{n} or \"readiness\" in PRD prose; PDC sources cite \"Outline Q1\".. as decisions; cited ids MSG-08 and ASM-15 appear only as dropped/refuted",
          "severity": "none"
        },
        "V6": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "red team ran: rival is candidate 2, same job in 2 repos within a budget below candidate 1's 3 repos (removes_cost: the tiffin-restaurants repo)"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "manifest ASM-01 shown_false_by \"or are under 1 in 5 (20%) of all support contacts\" = success-measure Early read; ASM-17 shown_false_by \"1 in 10 (10%) or more\" = Later entry; counted_by actor = success-measure \"contacts from customers to support\""
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "declined result with its reason on the order page",
          "holds": true,
          "prose_id": "REQ-08",
          "quote": "The page shows declined with its reason: MSG-03 only when the stored reason is \"no answer in time\""
        },
        {
          "what": "refused late accept on the tablet",
          "holds": true,
          "prose_id": "MSG-07",
          "quote": "Wording rule: says the order was declined and why"
        }
      ],
      "data_checks": [
        {
          "data": "decline reason stored with the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Seen by the customer and restaurant staff only; support sees no reason because the console is not changed (PDC-10)"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "JRN-01 step 1 sees waiting (STA-01, MSG-01)"
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-01 step 3 sees accepted (STA-02, MSG-02)"
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-02 step 3 the order becomes declined (STA-03)"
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
          "quote": "job: \"knows within 11 minutes whether the food is coming\"; constraints \"Budget: 3 repos (tiffin-orders, tiffin-restaurants, tiffin-customer-app), 1 wave (PDC-14), about 5.5 to 6 M against a stated guess of 6 M per wave\""
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each list REQs; REQ-17 cites CAP-04"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-03: \"the staff member reads on the tablet 'This order was declined and cannot be made.' (MSG-07)\"; REQ-04 \"Exactly one takes effect: whichever is recorded first\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "CAP-01 partial \"The tablet may still show a declined order as new until staff tap, and then they read MSG-07; accepted cost (PDC-12)\"; waiting bound \"10 minutes (+1)\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support, Operations, Courier (not affected)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders -> tiffin-customer-app; CTR-02 tiffin-orders -> tiffin-restaurants \"refused with the words of MSG-07\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration/compatibility, Rollback, Operations all specified"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Security: \"The decline reason comes from a fixed list; no free text is rendered or stored\"; untrusted_input []"
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows decline reason who_can_see \"customer\"; nfr Privacy \"Seen by the customer only (PDC-13) ... erased or exported together with the order; the retention period ... named before switch-on\""
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-05 refuted by the Tech Lead (MAN-2817), ASM-03 confirmed, ASM-15 refuted; ASM-16 \"evidence: none\" carried to grounding with who, stage and if_false, Release & Ops (MAN-2818) cannot confirm and commits to 1 instance; ASM-18 and ASM-19 accepted-risk with shown_false_by",
          "material": true
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01 owner PM, blocking no, required-by spec, default \"Declined within 1 minute of recovery (REQ-15)\""
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't and Later lists; \"Adjacent lines: none; no live PRD exists.\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-17 name conditions and observable results with no control, store or route"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "actors: \"a declined order is not taken off the tablet and staff are not told of the decline until they tap (PDC-12)\"; Later: \"taking a declined order off the tablet, and telling staff before they tap\"; support: \"does not see the stored decline reason (PDC-13)\", Later PDC-15"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-restaurants (accept route), tiffin-customer-app, tiffin-console (unchanged)"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-03 \"3. A staff member taps accept late and reads 'This order was declined and cannot be made.' (MSG-07). The order stays declined.\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: counted \"contacts from customers to support about unanswered orders, per 100 orders placed\"; kill and guardrail carried from PDC-07"
        },
        "R16": {
          "verdict": "PASS",
          "quote": "MSG-07 \"This order was declined and cannot be made.\" tells staff what happened and not to make it; MSG-01..MSG-06, MSG-09, MSG-11; support: \"the console shows nothing, as today (PDC-10)\" is a decided, recorded gap with the script of PDC-13"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 waiting, STA-02 accepted, STA-03 declined; lifecycle \"dependency lost in (service down, REQ-15)\""
        },
        "R18": {
          "verdict": "PASS",
          "quote": "SCP-01..SCP-05 each served by CAP-01..CAP-05; PDC-12, PDC-15, PDC-10 later; PDC-09 outside the build; 3 repos within the budget of PDC-14"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-01..REQ-17 state conditions and results, not designs; MSG-07 states words and a wording rule, no component"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: [] - no live PRD in docs/prd/"
        },
        "V3": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-03 now carries the words (MSG-07); no dangling referent; \"may\" appears only in the stated cost of the shape (summary, CAP-01 partial) and in a reason cell (\"Operations may repeat under stress\"), not in an observable-result cell; 1 minute, 5 minutes, 4 minutes and 11 minutes bound every wait"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "nfr Privacy \"Seen by the customer only (PDC-13). Restaurant staff see only MSG-07 ... support sees no reason\" = actors and PDC-13; 3 repos in summary, constraints, PDC-14 and manifest budget; ASM-03 \"5.5 to 6 M\" = constraints = summary; 1 in 10 in ASM-09, ASM-17 and Later agree"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "no bare Q{n} or \"readiness\" in PRD prose; PDC sources cite \"Outline Q1\"..; no other candidate cited; cited ids all defined (MSG-08, MSG-10, REQ-16 absent and not cited)"
        },
        "V6": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "red team ran: rival does the same job in 2 repos; as revised (PDC-14) it keeps the budget of candidate 1 and differs only in not taking the declined order off the tablet, so it removes the tablet feed cost (the order leaving the tablet) and its dependency"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "manifest budget repos 3 = constraints \"Budget: 3 repos\"; data_flows who_can_see \"customer\" = nfr Privacy \"Seen by the customer only (PDC-13)\"; ASM-17 shown_false_by 1 in 10 = Later entry; counted_by actor = success-measure \"contacts from customers to support\""
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "declined result with its reason on the order page",
          "holds": true,
          "prose_id": "REQ-08",
          "quote": "The page shows declined with its reason: MSG-03 only when the stored reason is \"no answer in time\""
        },
        {
          "what": "refused late accept on the tablet",
          "holds": true,
          "prose_id": "MSG-07",
          "quote": "\"This order was declined and cannot be made.\" Says only that; names no customer, no reason and no blame"
        }
      ],
      "data_checks": [
        {
          "data": "decline reason stored with the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-13",
          "quote": "The stored decline reason is seen by the customer only; support sees nothing and has the script"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "JRN-01 step 1 sees waiting (STA-01, MSG-01)"
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-01 step 3 sees accepted (STA-02, MSG-02)"
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-02 step 3 the order becomes declined (STA-03)"
        }
      ],
      "pending_decisions": []
    }
  ],
  "red_team": {
    "verdict": "RIVAL",
    "rival_shape": "Two repos (tiffin-orders, tiffin-customer-app): the same 10-minute automatic decline, one answer per order, the stored reason, the switch, and the customer's waiting then result with its reason; the restaurants' tablet API (tiffin-restaurants) is not changed, so a late accept is refused with the message tiffin-orders already returns, and the order is not taken off the tablet by a feed.",
    "same_job": true,
    "assumption": "the tablet change (REQ-16, MSG-10, MSG-07 wording) is needed for staff to avoid cooking a declined order, and the tablet feed is connected to order events (ASM-16, evidence none)",
    "removes_cost": "the tiffin-restaurants repo, with the tablet change sized M and the ASM-16 feed dependency",
    "budget": {
      "repos": 2,
      "waves": 1
    }
  },
  "recommend": {
    "action": "promote",
    "n": 2,
    "reasons": [
      {
        "id": "1",
        "text": "candidates 1 and 2 are both handover yes; candidate 2 fits one wave (about 5.5 to 6 M against 6 M) and candidate 1 does not (about 6 to 6.5 M)",
        "candidate": 2
      },
      {
        "id": "2",
        "text": "the owner answered all 12 packet entries and each equals its provisional answer (Q1 to Q12), so nothing folds and nothing reshapes; the packet is resolved at cycle 1",
        "candidate": 2
      }
    ]
  },
  "promote_decision": {
    "q": "Q8",
    "chosen_n": 2,
    "why": "Promote candidate 2: the declined order stays on the tablet and staff are told when they tap accept (message MSG-07).",
    "answers": []
  },
  "red_team_skip": null,
  "handoff": {
    "stage": "run-readiness",
    "outcome": "pass"
  },
  "folds": [
    {
      "q": "Q9",
      "option": "A",
      "change": "OPQ-01 closes: after an outage, orders past their 10th minute are declined within 1 minute of recovery (REQ-15)",
      "targets": [
        "REQ-15"
      ],
      "closes": [
        "OPQ-01"
      ]
    }
  ]
}
```
