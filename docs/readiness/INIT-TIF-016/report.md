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

## impact
Candidate 2: tiffin-orders (the 10-minute decline, the one-answer rule, the stored reason, the switch, the words of the late-accept refusal) and tiffin-customer-app (waiting and result wording). The tablet (tiffin-restaurants) and the console (tiffin-console) are not changed (PDC-11, PDC-10).

## grounding
Not done from meta. Catalogue seams only. Carried to grounding: ASM-02, ASM-13, ASM-14; to settle at revise: ASM-03 (size, Tech Lead), ASM-05 (what the refusal says, Tech Lead), ASM-16 (one instance, Release & Ops).

## questions
Round 5 is the loop's last round (max-rounds 5), so its question is the escalation. Q7: extend once (owner, B). The promote question (Q8 on MAN-2815, answered B for the owner by the Product Lead: revise the rival; candidate 1 stays the fallback) could not be written to the log: ask.py refuses any question but an escalation on a capped loop, so the owner confirms it with the next round's questions. The owner decisions of candidate 2 (PDC-11 budget, answered A for the owner on MAN-2813; PDC-12 staff cost; PDC-13 stored reason viewers) and the late-accept wording are asked in the extra round. OPQ-01 (after an outage) is put to the PM at promote.

## eval
Candidate 1 (bd9c5af2e323, unchanged since round 4): material FAILs 0, Critical 0, handover yes; V6 now PASS because the rival ran.

Candidate 2 (5a148dd57518), prd_lint PASS: material FAILs 2 (R8, R16), Critical 1 (V3), should-fix 2 (V4, V5), handover no. Three owner decisions pending (PDC-11, PDC-12, PDC-13).

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Repos / waves | 3 / 1 (about 6 to 6.5 M against 6 M) | 2 / 1 (about 5 to 5.5 M, estimate) |
| Staff told of a decline | yes, order leaves the tablet | only when they tap |
| Stored reason seen by | customer and staff | customer only |
| Handover | yes | no |

### Recommendation
revise (candidate 2), one extra round:
1. candidate 2 is handover no: R8 and R16 FAIL, V3 critical (MSG-07, REQ-03).
2. PDC-11, PDC-12 and PDC-13 are owner decisions not yet folded.
3. the owner extended the loop once (Q7); candidate 1 stays handover yes as the fallback.

## red-team
Run in round 4; kept. The rival is candidate 2: 2 repos (tiffin-orders, tiffin-customer-app), same job, removes the tiffin-restaurants repo, the tablet M and the tablet-feed dependency; costs staff learning of a decline only when they tap.

## manifest

```json
{
  "id": "INIT-TIF-016",
  "round": 5,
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
      "commit": "5a148dd57518",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "both candidates are on the initiative branch, not on the integration branch",
      "effect": "the report may change if either does"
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
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"knows within 11 minutes whether the food is coming\"; constraints \"Budget: 2 repos (tiffin-orders, tiffin-customer-app), 1 wave (PDC-11)\""
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each list REQs; REQ-17 cites CAP-04"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-04: \"Exactly one takes effect: whichever is recorded first; the other is refused\""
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
          "quote": "CTR-01 tiffin-orders -> tiffin-customer-app; \"The tablet ... is not changed (PDC-11): no new boundary there\""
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
          "quote": "data_flows: \"decline reason stored with the order\" who_can_see \"customer\"; nfr Privacy \"Seen by the customer only (PDC-13)\""
        },
        "R8": {
          "verdict": "FAIL",
          "material": true,
          "quote": "ASM-05 \"evidence: none ... status: open\" and ASM-16 \"evidence: none ... open\": checkable facts nobody has put to the Tech Lead with confirmed and refuted as options; ASM-03 \"open\" (an estimate)"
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
          "quote": "actors: \"Staff ... a declined order is not taken off it and staff are not told of the decline until they tap (PDC-12)\"; Later: taking a declined order off the tablet"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: tiffin-orders, tiffin-customer-app, tiffin-restaurants (unchanged), tiffin-console (unchanged)"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 each numbered steps from the actor's trigger to what they see, e.g. JRN-03 \"A staff member taps accept late and sees the existing refusal\""
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: counted \"contacts from customers to support about unanswered orders, per 100 orders placed\"; kill and guardrail carried from PDC-07"
        },
        "R16": {
          "verdict": "FAIL",
          "material": true,
          "quote": "MSG-07: \"The refusal tiffin-orders already returns ... unchanged; it says the order cannot be accepted. Whether it also says the order was declined and not to make it is unchecked (ASM-05)\" - staff are not told what happened or what to do next"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 waiting, STA-02 accepted, STA-03 declined; lifecycle dependency lost in (REQ-15)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "SCP-01..SCP-05 served by CAP-01..CAP-05; discovered PDC-09 bring-in, PDC-10 and PDC-12 later; 2 repos within the budget of PDC-11"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-01..REQ-17 state conditions and results, not designs"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: [] - no live PRD in docs/prd/"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "REQ-03 \"the refusal tiffin-orders already returns for an order that can no longer be accepted (MSG-07, unchanged wording)\": a dangling reference whose words are undefined, and spec would guess what staff see"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "nfr Privacy: \"The reason shown to the customer and existing refusal carries no reason from this change.\" is garbled and repeats the sentence before it"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "summary \"Rival to the three-repo shape\"; constraints \"candidate 1's sizing minus the tablet M\"; PDC-12 Source \"Red team (readiness round 4)\": cites another candidate and a walk-time paper"
        },
        "V6": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "summary \"budget 2 repos ... 1 wave (PDC-11)\" does the same job as candidate 1 and drops the tiffin-restaurants repo"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "manifest budget repos 2 = constraints \"Budget: 2 repos\"; data_flows who_can_see \"customer\" = nfr Privacy \"Seen by the customer only (PDC-13)\"; counted_by actor = success-measure \"contacts from customers to support\""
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
          "quote": "The refusal tiffin-orders already returns for an order that can no longer be accepted, unchanged"
        }
      ],
      "data_checks": [
        {
          "data": "decline reason stored with the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-13",
          "quote": "The stored decline reason is seen by the customer only (staff see the existing refusal, support sees nothing)"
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
      "pending_decisions": [
        {
          "n": 2,
          "decision": "PDC-11",
          "q": "Q7"
        },
        {
          "n": 2,
          "decision": "PDC-12",
          "q": "Q7"
        },
        {
          "n": 2,
          "decision": "PDC-13",
          "q": "Q7"
        }
      ]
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
    "action": "revise",
    "n": 2,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 2 is handover no: R8 and R16 FAIL, V3 critical (MSG-07 and REQ-03 point at refusal words nobody has checked)",
        "candidate": 2
      },
      {
        "id": "2",
        "text": "PDC-11 (budget, answered A for the owner on MAN-2813), PDC-12 and PDC-13 are owner decisions of candidate 2 not yet folded",
        "candidate": 2
      },
      {
        "id": "3",
        "text": "the owner extended the loop once (Q7) and the Product Lead chose to revise the rival (Q8, acting); candidate 1 stays handover yes as the fallback",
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
  "folds": []
}
```
