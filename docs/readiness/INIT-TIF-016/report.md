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
tiffin-orders (the 10-minute decline, the one-answer rule, the stored reason, the switch), tiffin-restaurants (late-accept refusal on the tablet), tiffin-customer-app (waiting and result wording). The console (tiffin-console) is not changed (PDC-10).

## grounding
Not done from meta. Catalogue seams only: operations, restaurant staff, support and customers meet tiffin-orders. Carried to the Tech Lead's grounding: ASM-02, ASM-05, ASM-13, ASM-14, ASM-16.

## questions
Round 4 asks none. Every row passes; no answer is pending. OPQ-01 (after an outage) is non-blocking, its default is written in REQ-15, and it is put to the PM at promote (§ Promote question, step 0).

## eval
Candidate 1, round 4 (commit bd9c5af2e323). The five round-3 findings are folded and re-read in the prose: ASM-01 now says under 1 in 5 (20%) in the table, the manifest callout, status note and shown_false_by; ASM-17, its manifest entry and the Later entry carry 1 in 10 (10%), a proposal under ASM-09; nfr Privacy says no message goes to customers and the MSG-11 notice carries no personal data; "no room" is used in the summary and constraints; "an accept after the decline is recorded is refused" is used in the summary, CAP-02, the actors line and the CAP-02 error row. prd_lint passes (two WARNs: unknown-role legal-adviser and release-ops-lead, not findings on the paper).

Material FAILs: 0. Critical: 0. Handover: yes.

One observation, not a FAIL: REQ-06 says a wait ends in an answer within 11 minutes; that bound holds while the automatic decline is on (REQ-01), and REQ-11 and REQ-15 state the two exceptions (switched off; after an outage).

### Recommendation
draft-rival (candidate 2), after the red team below:
1. candidate 1 is handover yes alone: every R, V and H row PASS, lint PASS.
2. candidate 1 is large (3 repos, kill assumption ASM-10 not observed), so the rival cannot be skipped (rival-required).
3. the rival drops the tiffin-restaurants repo and the ASM-16 tablet-feed dependency inside 2 repos and 1 wave, and keeps the job.

## red-team
1. **Why.** If the job did not exist, customers keep waiting and support keeps phoning restaurants at dinner time. Assumed: no count exists (ASM-01, ASM-10); the support lead reported it.
2. **Simplicity.** No-build and a console overdue queue are already priced and refused (PDC-03): neither gives an order an answer without a person phoning. A smaller build exists: the rival below.
3. **Tradeoff.** Costs of candidate 1: a third repo (tiffin-restaurants) and a tablet change sized M, a stored decline reason (a data flow), a dependency on the tablet feed being connected (ASM-16), and a wave with no room (about 6 to 6.5 M against 6 M, ASM-03).
4. **Assumption.** Assumption: [staff need to be told on the tablet, and the order taken off it, to avoid cooking a declined order (REQ-16, MSG-10)]. Evidence: Anecdotal; the tablet screen and feed are unchecked (ASM-05, ASM-16).
5. **Failure.** Easy to un-build: the switch stops new declines within 5 minutes and a declined order is an existing cancelled order with a reason, so no status change stays behind; the stored reason is the only new data.
6. **Alternative path.** Candidate 2: tiffin-orders and tiffin-customer-app only (2 repos, 1 wave): the same automatic decline, one answer per order, stored reason, switch and customer result with its reason; the late accept is refused with the message tiffin-orders already returns and staff are not told by a feed (REQ-16 dropped). It removes the tiffin-restaurants repo, the M tablet change and the ASM-16 feed dependency (`removes_cost`), at the cost of staff learning of a decline only when they tap.

What holds: the 10-minute decline is the only priced shape that gives every order an answer (PDC-03), the one-answer rule and the switch are the brief's hard rules, and the success and kill numbers could fail (PDC-07).

## manifest

```json
{
  "id": "INIT-TIF-016",
  "round": 4,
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
    }
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-TIF-016/1.md",
    "docs/outline/INIT-TIF-016.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-016/1.md",
      "commit": "bd9c5af2e323",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "candidate 1 is on the initiative branch, not on the integration branch",
      "effect": "the report may change if the candidate does"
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
          "verdict": "N/A",
          "severity": "none",
          "quote": "no rival drafted yet; red team named below"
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
    "action": "draft-rival",
    "n": 2,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 is handover yes alone: every R, V and H row PASS, lint PASS, so a red team and a rival are required",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "candidate 1 is large (3 repos, kill assumption ASM-10 not observed), so the rival cannot be skipped (rival-required)",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "the rival drops the tiffin-restaurants repo and the ASM-16 tablet-feed dependency, within a 2 repo, 1 wave budget, and keeps the job (CAP-01..CAP-05 less REQ-16)",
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
      "q": "Q1",
      "option": "A",
      "change": "ASM-10 stays accepted-risk, shown false by contacts falling by less than a quarter after 4 weeks, with the two pre-release tally weeks as an early read (reshape before switch-on)",
      "targets": [
        "ASM-10"
      ],
      "closes": [],
      "new": []
    },
    {
      "q": "Q3",
      "option": "B",
      "change": "ASM-01, ASM-03, ASM-06, ASM-09, ASM-11 and ASM-12 are accepted-risk, each shown false by its own measure; ASM-02 and ASM-13 are carried to the Tech Lead's grounding",
      "targets": [
        "ASM-01",
        "ASM-02",
        "ASM-03",
        "ASM-06",
        "ASM-09",
        "ASM-11",
        "ASM-12",
        "ASM-13"
      ],
      "closes": [],
      "new": []
    },
    {
      "q": "Q4",
      "option": "A",
      "change": "ASM-04 and ASM-07 are confirmed with their conditions written into REQ-08, REQ-09, REQ-11 and nfr operations; ASM-05 and ASM-08 are carried to the Tech Lead",
      "targets": [
        "ASM-04",
        "ASM-05",
        "ASM-07",
        "ASM-08",
        "REQ-08",
        "REQ-09",
        "REQ-11"
      ],
      "closes": [],
      "new": []
    },
    {
      "q": "Q6",
      "option": "A",
      "change": "reshape before switch-on if contacts about unanswered orders are under 1 in 5 (20%) of all support contacts in the two pre-release tally weeks; the line is a proposal under ASM-09",
      "targets": [
        "ASM-01",
        "ASM-09",
        "ASM-10"
      ],
      "closes": [],
      "new": []
    }
  ]
}
```
