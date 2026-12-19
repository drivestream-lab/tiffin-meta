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
contributors: [mandate-test-2[bot]]
---

# Readiness — INIT-TIF-016

## impact
tiffin-orders (the 10-minute decline, the one-answer rule, the stored reason, the switch), tiffin-restaurants (late-accept refusal on the tablet), tiffin-customer-app (waiting and result wording). The console (tiffin-console) is not changed (PDC-10).

## grounding
Not done from meta. Catalogue seams only: operations, restaurant staff, support and customers meet tiffin-orders. Carried to the Tech Lead's grounding: ASM-02, ASM-05, ASM-13, ASM-14, ASM-16.

## questions
Round 3 asks none. Every failing row is a correction to the paper or a proposal under ASM-09 that the owner may change at the decision packet. OPQ-01 is non-blocking and is asked at promote.

## eval
Candidate 1, round 3: the round-2 findings are folded (console promise removed, early read numbered, REQ-04 bounded, ASM-07/08/15/16 updated, bare Q citations gone). Scored blind again, four things remain.

- R8 FAIL: ASM-17 and the Later entry say "a visible share of contacts" with no number. Fix: a proposed line (for example 1 in 10, 10%, of all support contacts in the 4 weeks after switch-on), a proposal under ASM-09; drop "may" in the status note.
- V4 critical and H1 critical: ASM-01 (assumptions table, manifest callout, manifest shown_false_by) says "shown false if ... 1 in 5 (20%) or more"; the success-measure and ASM-10 say reshape if under 1 in 5. Make ASM-01 agree: under 1 in 5.
- V4: nfr Privacy "no message (push, SMS, email) is sent" contradicts REQ-17's written notice to operations; say no message goes to customers and the operations notice (MSG-11) carries no personal data. Summary "thin room" vs constraints "no room": use one wording, "no room".
- V3 should-fix: "late accept is refused" (summary, CAP-02) while REQ-04 lets an accept up to 1 minute after the 10th minute win; say "an accept after the decline is recorded is refused".
- Lint: prd_lint passes with one WARN (unknown-role release-ops-lead, not a finding on the paper).

Material FAILs: 1 (R8). Critical: 2 (V4, H1). Handover: no.

### Recommendation
revise candidate 1 (`/write-prd` revise):
1. candidate 1 is handover no: R8 FAIL, V4 and H1 critical.
2. ASM-01 early-read line is inverted against the success-measure and ASM-10.
3. REQ-17 and nfr Privacy contradict on messages sent.

## manifest

```json
{
  "id": "INIT-TIF-016",
  "round": 3,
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
      "commit": "6b031a969462",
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
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"knows within 11 minutes whether the food is coming\"; budget 3 repos, 1 wave (PDC-02); constraints \"about 6 to 6.5 M against a stated guess of 6 M\" with the Tech Lead cut order (ASM-03)"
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
          "verdict": "FAIL",
          "quote": "ASM-17 default \"If a visible share of contacts, bring the console message ... in first\" and shown_false_by \"in a visible share of contacts\": no threshold, so the accepted-risk bet cannot be shown false (checkable-accepted)"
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
          "verdict": "FAIL",
          "quote": "ASM-17 and Later \"a visible share of contacts\" has no number; ASM-17 status_note \"support may repeat taps\" (weak modal); \"late accept is refused\" (summary, CAP-02) vs REQ-04 where an accept up to 1 minute after the 10th minute can win",
          "severity": "should-fix"
        },
        "V4": {
          "verdict": "FAIL",
          "quote": "ASM-01 \"shown false if contacts ... are 1 in 5 (20%) or more\" vs success-measure Early read and ASM-10 \"under 1 in 5 (20%)\": the line is inverted; nfr Privacy \"no message (push, SMS, email) is sent\" vs REQ-17 \"written notice\" to the operations contact; summary \"thin room\" vs constraints \"no room\" for 6 to 6.5 M against 6 M",
          "severity": "critical"
        },
        "V5": {
          "verdict": "PASS",
          "quote": "no bare Q{n} or \"readiness\" in PRD prose; PDC sources cite \"Outline Q1\".. as decisions; cited ids MSG-08 and ASM-15 appear only as dropped/refuted",
          "severity": "none"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no rival yet: red_team null"
        },
        "H1": {
          "verdict": "FAIL",
          "quote": "manifest assumptions ASM-01 shown_false_by \"or are 1 in 5 (20%) or more of all support contacts\" contradicts success-measure \"Early read: ... under 1 in 5 (20%) ... reshape\" and ASM-10 status_note",
          "severity": "critical"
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
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 is handover no: R8 FAIL (ASM-17 has no threshold), V4 and H1 critical (ASM-01 early-read line inverted)",
        "candidate": 1
      },
      {
        "id": "2",
        "text": "ASM-01 and its manifest entry must say under 1 in 5 (20%), as the success-measure and ASM-10 do",
        "candidate": 1
      },
      {
        "id": "3",
        "text": "REQ-17 and nfr Privacy must agree: no message to customers, a written notice to the operations contact (MSG-11)",
        "candidate": 1
      }
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {
    "stage": "run-readiness",
    "outcome": "findings"
  }
}
```
