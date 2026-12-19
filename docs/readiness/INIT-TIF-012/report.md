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

# Readiness report — INIT-TIF-012

## impact

Candidate 1 changes order status handling in tiffin-orders, the shared reason vocabulary in tiffin-common, the order list in tiffin-restaurants and the order view in tiffin-customer-app; its pause control needs a trusted caller identity the service lacks (ASM-15). Candidate 2 (the red team's rival) changes tiffin-orders, tiffin-common and tiffin-customer-app only; it adds a config-only switch outside the service, read by tiffin-orders (ASM-16), and leaves tiffin-restaurants and tiffin-console unchanged (ASM-13). No live PRD is adjacent. Catalogue seams only; as-built mapping is grounding's.

## grounding

Catalogue: tiffin-orders (limit, auto-decline, audit, times, reading the switch), tiffin-restaurants (staff view; candidate 2 leaves it unchanged), tiffin-common (fixed reasons), tiffin-customer-app (waiting, result, charge status), tiffin-console (support view and accept; not in either budget). Carried to the Tech Lead at grounding: store, broker and timestamp (ASM-04, ASM-06, ASM-11); for candidate 2 also the unchanged tablet and console (ASM-13), the customer read's existing ownership rule (ASM-15) and where the switch lives and its change history (ASM-16).

## questions

Round 5 asked only the escalation question Q10; the owner chose to extend once. Round 6 (the extension, no second one) judged the rival, candidate 2, drafted from the red team. Q1 to Q10 stay answered and are not re-asked: the rival carries the same job and answers (PDC-01 to PDC-17).

Q11 (round 6, the cap): the owner chose B in person, promote candidate 2 with R6, R16, V5 and H1 accepted as risks. Facts gathered this round, kept here because a question asked at the cap is an escalation and cannot be logged as an ordinary one: the Security Engineer confirmed ASM-14 with conditions (MAN-2709: restricted access group, change record the changer cannot edit, alert outside the service after 30 minutes off, unreadable switch raises the same alert, named owner with quarterly review); the Product Lead, acting for the owner, carried ASM-13, ASM-15 and ASM-16 to grounding (MAN-2708). ASM-14 should be a kill assumption and PDC-21 to PDC-25 stay for the owner in the decision packet.

Set aside: the check `rival-over-budget` compares the red team's rival (3 repos, 1 wave) with the latest candidate, which is now that rival itself, so it can never pass; the Product Lead ruled it set aside on MAN-2710, red_team.budget is not edited.

## eval

### Candidate 1

Unchanged since the round 5 report (commit 65ea2e1, no diff). Material FAILs: none. Critical: none. Should-fix: none. Handover: yes. Lint: prd_lint PASS. Rows are carried from round 5 with their quotes.

### Candidate 2 (the rival)

Scored alone, same rubric. prd_lint PASS. Material FAILs: R6, R16. Critical: H1. Should-fix: V5. Handover: no. Four owner decisions of an `ask: always` kind (PDC-21 to PDC-25) are not yet made, which alone makes handover no.

- R6: the service reads a switch kept outside it (REQ-17, DF-4) and no contract or "no new boundary" line covers it; only the tablet boundary is explained under contracts.
- R16: Operations meet the switch being off and an unreadable switch (REQ-13, REQ-17) but no message tells them what happened or what to do; round 4 failed candidate 1 on the same gap (MSG-14) and the rival dropped it with the in-service control.
- V5: the text cites "candidate 1" (summary, ASM-13 to ASM-15), which a live PRD cannot.
- H1: ASM-14 is `kills_shape: false` but if it fails "this shape is back to the Operations-pause design"; that is a reshape, so it must be a kill assumption.

What holds: same job and same carried answers; one repo fewer (tiffin-restaurants) and no new caller identity; the late accept is refused in the service's own answer; the rest of the rows pass.

### Comparison

| | Candidate 1 | Candidate 2 (rival) |
|---|---|---|
| Handover | yes | no |
| Repos, waves | 4, 1 | 3, 1 |
| Material FAILs | 0 | 2 (R6, R16) |
| Critical | 0 | 1 (H1) |
| Owner decisions pending | none | 5 (PDC-21 to PDC-25) |
| Security answer | confirmed with conditions (MAN-2696) | must be asked again (ASM-14) |
| Kill assumptions open | ASM-04, 06, 11, 13, 15 (grounding) | ASM-04, 06, 11, 13, 15, 16 (grounding), plus ASM-14 |
| Gives up | nothing | named Operations role, in-service pause audit, 30-minute alert |

## red-team

1. Why: without this job customers keep phoning support and support falls behind at dinner time; evidence assumed (ASM-01, ASM-02), no production numbers.
2. Simplicity: no-build, a better support rota (shape D); insufficient because support already cannot keep up at dinner time.
3. Tradeoff: a slow restaurant loses the order; captured orders keep waiting; needs a trusted caller identity that does not exist today; four repos and a durable timer store.
4. Assumption: restaurants' silence is common enough that automatic decline beats nudging. Evidence: Anecdotal.
5. Failure: Easy to un-build (the pause lever, REQ-13); each auto-declined order stays cancelled (irreversible per order).
6. Alternative path (candidate 2, drafted and judged this round): same job, auto-decline after the limit, with a config-only on/off switch outside the service instead of an Operations pause control, and no change to the restaurant tablet. Removes the trusted caller identity and pause control (CAP-05, ASM-13, ASM-15) and the fourth repo tiffin-restaurants. Budget: 3 repos, 1 wave.

## Recommendation

1. Candidate 1 is handover yes: R1 to R18, V1 to V6 and H1 all PASS, prd_lint clean.
2. Candidate 2 fails R6, R16, V5 and H1 and has five owner decisions pending (PDC-21 to PDC-25).
3. Readiness is at its cap with no second extension; fixing candidate 2 needs a further round, a new Security answer and three unchecked kill assumptions first.

## manifest

```json
{
  "id": "INIT-TIF-012",
  "round": 6,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R8",
        "R15",
        "R16",
        "V4",
        "H1"
      ]
    },
    {
      "round": 2,
      "action": "revise",
      "failed": [
        "R7",
        "R8",
        "R12",
        "R13",
        "R16",
        "V3",
        "V4",
        "H1"
      ]
    },
    {
      "round": 3,
      "action": "revise",
      "failed": [
        "R7",
        "R12",
        "V5"
      ]
    },
    {
      "round": 4,
      "action": "revise",
      "failed": [
        "R16",
        "V4"
      ]
    },
    {
      "round": 5,
      "action": "draft-rival",
      "failed": [],
      "choice": "extend",
      "extra_rounds": 1
    }
  ],
  "escalation": {
    "q": "Q11",
    "choice": "accept",
    "why": "owner chose B on the task card: promote candidate 2 with its failing rows as accepted risks",
    "accepted": [
      {
        "row": "R6",
        "risk": "the service reads a switch outside it with no contract (REQ-17, DF-4); the contract is written at spec or grounding"
      },
      {
        "row": "R16",
        "risk": "Operations get no message when the switch is off or unreadable; the Security alert (MAN-2709) is how they learn"
      },
      {
        "row": "V5",
        "risk": "the text cites candidate 1; fixed when the live PRD is written"
      },
      {
        "row": "H1",
        "risk": "ASM-14 is marked kills_shape false though refuting it returns to the candidate 1 design; treated as a kill assumption by the owner"
      }
    ]
  },
  "read": [
    "docs/prd/INIT-TIF-012/1.md",
    "docs/prd/INIT-TIF-012/2.md",
    "docs/outline/INIT-TIF-012.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-TIF-012/questions.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A customer who has ordered learns soon, even when the restaurant is silent, whether their food is coming.\"; budget: \"4 repos ... 1 wave, small appetite (PDC-02)\""
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-05 each have REQs; REQ-14 and REQ-15 cite CAP-05 and CAP-04"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-01: \"The order becomes cancelled with reason 'no answer in time', moved by system\" evidence live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-01 waiting bound \"the limit (8 minutes, PDC-12)\", a duration; CAP-05 waiting REQ-14"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Customer, Restaurant staff, Support staff, The system, Operations (CAP-05)"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 tiffin-orders to tiffin-customer-app, CTR-02 tiffin-orders to tiffin-restaurants, CTR-03 tiffin-common to tiffin-orders"
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr Security: \"a trusted caller identity and role ... refused by default when missing or forged ... carried to grounding as ASM-15\"; REQ-13 \"every pause and resume is recorded with who, when and the previous state; an alert is raised when the decline has stayed paused for 30 minutes\"; REQ-17 \"no second approver is needed\"",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "\"Untrusted input: none rendered, stored or forwarded; the reason is chosen from a fixed list, never typed.\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "DF-1, DF-2, DF-3 declare data, from, to, who can see, retention and basis; REQ-15 counts are aggregates of DF-1"
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-09 prose \"10 min, 95%, 20%, 10% and 5 points suit dinner-time behaviour\" matches the outline's; ASM-10 dependent REQ-07 in table and manifest; kills_shape true on ASM-04, 06, 11, 13 with default_if_false reshape or budget reopened; ASM-13 asked as Q7 and carried; ASM-14 asked as Q8"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: \"None\"; open_questions []; PDC-12, PDC-13, PDC-15, PDC-16 record the four answers"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Won't and Later with why; \"Adjacent live PRDs: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-15 state conditions and observable results, no storage, route or layout"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "ASM-15 \"a trusted caller identity and role ... can be added within the 4 repos and 1 wave\", kills_shape true, carried to the Tech Lead with ASM-13; PDC-20; seams \"Caller identity ... must exist before release\"",
          "material": true
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: Support tiffin-console \"assumed to need no change beyond the 4 repos (ASM-13)\"; Operations \"its home is not yet known\" (ASM-13)"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-01..JRN-05 numbered, each ends in what the actor sees; every CAP cites a defined JRN"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: \"support contacts about an unanswered order, per 100 orders ... at most half ... first 4 weeks\"; guardrail \"does not fall more than 5 points\"; kill \"more than 20% of orders are auto-declined in any 2 weeks\"; PDC-16"
        },
        "R16": {
          "verdict": "PASS",
          "quote": "MSG-14 \"The decline has stayed paused for 30 minutes | Alert to Operations: says the automatic decline has been paused for 30 minutes, how many orders are now past the limit unanswered, and that they can resume it\"; REQ-13 \"worded as MSG-14\""
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 placed, STA-02 accepted, STA-03 cancelled carried with PDC-08; lifecycle create in, change out, retire n/a, dependency-lost in (REQ-04)"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "scope in SCP-01, SCP-02; later: \"support-console queue and refresh\", \"per-restaurant answer limit\"; four repos match PDC-02"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ text states conditions and results; MSG-01..MSG-11 state words, no component or layout"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "adjacent: none; no live PRD in docs/prd"
        },
        "V3": {
          "verdict": "PASS",
          "quote": "REQ-04 \"the next check, which runs at least once a minute (a guess, ASM-09)\"; success-measure \"unrepresentative when fewer than 200 orders ... or an outage of more than 1 hour\"; \"20 in 100 orders placed in a week (a fifth, a guess)\"; \"if needed\" appears only inside MSG wording rules, not in an observable-result bound",
          "severity": "none"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-07 \"by about\" the placed time plus 9 minutes: the 8-minute limit plus the 1-minute check interval of REQ-04 and nfr Performance; MSG-01 and JRN-01 say the same"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "capabilities CAP-03 row lists \"JRN-01, JRN-02, JRN-03, JRN-05\", matching JRN-05 and the manifest; every cited id exists (prd_lint PASS)"
        },
        "V6": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "rival: auto-decline after the limit with a config-only switch outside the service, no tiffin-restaurants change; same job; removes_cost the pause control and trusted identity (CAP-05, ASM-13, ASM-15) and the fourth repo; budget 3 repos, 1 wave"
        },
        "H1": {
          "verdict": "PASS",
          "quote": "assumptions ASM-04, 06, 11, 13 kills_shape true agree with default_if_false \"reshape\" or \"budget is reopened\"; counted_by actor = support contacts about an unanswered order; exposures and data_flows hold (PDC-05, PDC-06)",
          "severity": "none"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the reason an order was declined automatically and whether the customer was charged",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Exposures: the customer sees the reason, they did not enter it; CTR-01 only the customer who placed the order can read it"
        },
        {
          "what": "orders cancelled automatically with the reason no answer in time, mover system",
          "holds": true,
          "prose_id": "MSG-08",
          "quote": "MSG-08 shows the mover as system and the reason; Exposures: restaurant staff (outside the company) and support (internal)"
        }
      ],
      "data_checks": [
        {
          "data": "placed and answered times on the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-07",
          "quote": "DF-1 Placed and answered times on the order ... programme staff counting the success measure"
        },
        {
          "data": "fixed cancel reason and audit record (time, reason)",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-2 Fixed cancel reason and audit record (time, reason) ... customer, restaurant staff, support"
        },
        {
          "data": "the order's result, reason and whether charged",
          "to": "message",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-3 The order's result, reason and whether charged ... the customer who placed it"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "REQ-02 captured order \"stays placed\"; JRN-03 \"stays STA-01 placed\""
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-02 \"STA-02 accepted\""
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-01 \"STA-03 cancelled, reason 'no answer in time'\"; JRN-05 step 3"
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
          "quote": "job: \"A customer who has ordered learns soon, even when the restaurant is silent, whether their food is coming.\"; constraints: \"3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave, small appetite (PDC-24\""
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-05 has REQ-13, REQ-14, REQ-17; every REQ-01 to REQ-17 cites a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-13: \"While off, no order is auto-declined ... each change is recorded where the switch lives with who, when and the previous value\"; evidence live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "negative_paths CAP-05: error REQ-17, unavailable REQ-17, waiting REQ-14 bound \"while the switch is off\" (the same bound candidate 1 used for its pause); CAP-01 waiting bound \"the limit (8 minutes, PDC-12)\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: \"Operations (release and ops): turn the automatic decline off and on with a switch kept outside the service (CAP-05)\"; whoever holds config access is asked of the Security Engineer (ASM-14)"
        },
        "R6": {
          "verdict": "FAIL",
          "quote": "contracts list only CTR-01 and CTR-03; REQ-17 \"The service cannot read the switch\" and DF-4 show the service reading a switch outside it, a new boundary with no CTR and no \"no new boundary\" line (the paragraph under contracts covers only the tablet boundary)"
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr Security: \"The switch takes no caller input to the service: it is changed outside the service by whoever holds config access, and the change is recorded where the switch lives (REQ-13, DF-4)\"; all eight areas specified",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "\"Untrusted input: none rendered, stored or forwarded; the reason is chosen from a fixed list ... the switch value is set by people with config access\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "DF-4 \"Switch change record (who changed it, when, previous value) ... Operations and Security ... as long as that place keeps its change history (assumed ...) ... legitimate-interest\"; nfr Privacy names it"
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-13 to ASM-16 each carry evidence none, dependent REQ, default if false, confirm-by (Tech Lead grounding; Security Engineer prd-gate) and status open; every outline assumption ASM-01 to ASM-11 carried word for word"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: \"None. The decisions this shape changes are recorded as red-team decisions (PDC-21 to PDC-25) and are asked of the PM by readiness\""
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals Later: \"an Operations pause control inside the service with a named role, a trusted caller identity, an audit record and a paused alert ... wait until the switch proves too blunt (PDC-23)\"; \"Adjacent live PRDs: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-13 \"Operations switch the automatic decline off or on ... each change is recorded where the switch lives\": states what, not a control, layout or store; the switch location is a seam (ASM-16)"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "Operations covered by CAP-05/JRN-05; restaurant staff by REQ-05/JRN-04; support by REQ-11; in-flight orders by nfr Migration \"orders already placed at release are not auto-declined\""
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: \"Order service | tiffin-orders | ... reading the switch\"; tiffin-common and tiffin-customer-app own their CAPs"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "JRN-05 \"1. Operations switch the automatic decline off, outside the service. 2. ... 3. Operations switch it on again ... the customer then sees MSG-03\"; every CAP lists journeys"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: \"support contacts about an unanswered order, per 100 orders (a customer's own behaviour). Threshold: at most half ... Window: the first 4 weeks\"; guardrail \"accepted share ... does not fall more than 5 points\"; kill carried"
        },
        "R16": {
          "verdict": "FAIL",
          "quote": "Operations meets the switch-off state and an unreadable switch (REQ-13, REQ-17) but no MSG-* tells them what happened or what to do; REQ-17 only says \"the inability is counted and readable\" and nfr Observability \"There is no alert for a long off period\"; round 4 failed candidate 1 on the same gap (MSG-14)"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01 to STA-03 carried with movers; lifecycle \"dependency-lost in (SCP-01, PDC-11): a restart or outage does not leave an order unanswered (REQ-04)\"; REQ-17 covers the lost switch"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "scope in SCP-01, SCP-02; later items carried word for word; constraints: 3 repos with PDC-24 as the budget decision (not yet made by the owner, see pending_decisions)"
        },
        "V1": {
          "verdict": "PASS",
          "quote": "MSG-01 to MSG-11 state wording rules, never a component or layout",
          "severity": "none"
        },
        "V2": {
          "verdict": "PASS",
          "quote": "\"Adjacent live PRDs: none; no live PRD exists in docs/prd\"",
          "severity": "none"
        },
        "V3": {
          "verdict": "PASS",
          "quote": "no vague-list hit left unbounded: \"by about\" is bounded in REQ-07 (\"placed time plus 9 minutes\"); \"at least once a minute\" REQ-04; \"right now\" in MSG-10 is bounded by \"while the switch is off\"",
          "severity": "none"
        },
        "V4": {
          "verdict": "PASS",
          "quote": "REQ-07 \"by about\" the placed time plus 9 minutes: the 8-minute limit plus the 1-minute check of REQ-04 and nfr Performance; summary \"3 repos\" agrees with constraints and seams; nfr Observability and REQ-13 agree on the switch record",
          "severity": "none"
        },
        "V5": {
          "verdict": "FAIL",
          "quote": "summary \"the same job as candidate 1\", ASM-13 \"go back to the Operations-pause shape with 4 repos\", ASM-14 \"(candidate 1)\", ASM-15 \"the 4-repo, Operations-pause design (candidate 1)\": a live PRD cannot cite another candidate; the text carries the default of a kill assumption",
          "severity": "should-fix"
        },
        "V6": {
          "verdict": "PASS",
          "quote": "rival: same job, auto-decline after the limit; removes_cost the trusted caller identity, pause control (CAP-05, ASM-13, ASM-15) and the fourth repo tiffin-restaurants; budget 3 repos, 1 wave",
          "severity": "none"
        },
        "H1": {
          "verdict": "FAIL",
          "quote": "assumptions ASM-14 kills_shape false vs prose \"if a named role, record or alert is required inside the service, this shape is back to the Operations-pause design (candidate 1)\": a refuted ASM-14 reshapes, so kills_shape must be true (REQ-13, ASM-14)",
          "severity": "critical"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the reason an order was declined automatically and whether the customer was charged",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Exposures: the customer sees the reason, they did not enter it; CTR-01 only the customer who placed the order can read it"
        },
        {
          "what": "orders cancelled automatically with the reason no answer in time, mover system",
          "holds": true,
          "prose_id": "MSG-08",
          "quote": "MSG-08 shows the mover as system and the reason; Exposures: restaurant staff (outside the company) and support (internal)"
        }
      ],
      "data_checks": [
        {
          "data": "placed and answered times on the order",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-07",
          "quote": "DF-1 Placed and answered times on the order ... programme staff counting the success measure"
        },
        {
          "data": "fixed cancel reason and audit record (time, reason)",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-2 Fixed cancel reason and audit record (time, reason) ... customer, restaurant staff, support"
        },
        {
          "data": "the order's result, reason and whether charged",
          "to": "message",
          "holds": true,
          "prose_id": "PDC-06",
          "quote": "DF-3 The order's result, reason and whether charged ... the customer who placed it"
        },
        {
          "data": "switch change record (who, when, previous value)",
          "to": "log",
          "holds": true,
          "prose_id": "PDC-25",
          "quote": "DF-4 Switch change record (who changed it, when, previous value) ... Operations and Security ... as long as that place keeps its change history"
        }
      ],
      "input_checks": [],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "STA-01",
          "quote": "REQ-02 \"it stays placed past the limit\"; JRN-03 \"stays STA-01 placed\""
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "STA-02",
          "quote": "JRN-02 \"STA-02 accepted\""
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "STA-03",
          "quote": "JRN-01 \"STA-03 cancelled, reason 'no answer in time'\"; JRN-05 step 3"
        }
      ],
      "pending_decisions": []
    }
  ],
  "red_team": {
    "verdict": "RIVAL",
    "rival_shape": "auto-decline after the limit as in candidate 1, but with a config-only on/off switch outside the service instead of an Operations pause control, and no change to the restaurant tablet (the service refuses a late accept in its own answer)",
    "same_job": true,
    "assumption": "restaurants' silence is common enough that automatic decline beats nudging; evidence anecdotal",
    "removes_cost": "the trusted caller identity and pause control (CAP-05, REQ-13, REQ-14, REQ-17, ASM-13, ASM-15) and the fourth repo tiffin-restaurants",
    "budget": {
      "repos": 3,
      "waves": 1
    }
  },
  "recommend": {
    "action": "promote",
    "n": 2,
    "reasons": [
      {
        "id": "1",
        "text": "the owner accepted candidate 2 with its failing rows R6, R16, V5 and H1 as accepted risks at the cap (Q11)",
        "candidate": 2
      },
      {
        "id": "2",
        "text": "candidate 1 is handover yes (R1 to R18, V1 to V6, H1 PASS) and stays the fallback if ASM-13, ASM-15, ASM-16 or ASM-14 prove false",
        "candidate": 1
      }
    ]
  },
  "promote_decision": {
    "q": "Q11",
    "chosen_n": 2,
    "why": "owner chose B at the cap: promote candidate 2 with its failing rows accepted as risks (Q11)",
    "answers": []
  },
  "red_team_skip": null,
  "handoff": {
    "stage": "run-readiness",
    "outcome": "pass"
  },
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-012/1.md",
      "commit": "65ea2e16739afc5d5ba9d9bf4d97c53f87a6f2f5",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/outline/INIT-TIF-012.md",
      "commit": "e6d09d4ce0bbfc8aeef36855cd86989b6065762e",
      "status": "unsigned"
    },
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/tiffin-meta",
      "path": "docs/prd/INIT-TIF-012/2.md",
      "commit": "1bc06e16d4f4699da71645380c82c59d350a3d4e",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "release-ops",
      "what": "baseline, prepaid share and refund path still open (MAN-2682)",
      "effect": "success numbers stay guesses"
    },
    {
      "source": "security",
      "what": "Security Engineer answered ASM-14 with conditions (MAN-2696); no written security rules exist in tiffin-meta",
      "effect": "identity is critical for release; REQ-12 and REQ-17 are untestable until built"
    },
    {
      "source": "outline",
      "what": "the outline is not signed yet",
      "effect": "the report may change if the outline does"
    },
    {
      "source": "prd-candidate",
      "what": "candidate 1 not signed; extended once at the cap (Q10)",
      "effect": "the next round drafts the rival; no further extension"
    },
    {
      "source": "security",
      "what": "Security Engineer (MAN-2709) confirmed ASM-14 with conditions: a small named access group (Operations plus a break-glass owner); a change record the changer cannot edit, with retention confirmed; an alert outside the service to Operations after 30 minutes off, repeating; an unreadable switch keeps the last value and raises the same alert; no second approver; one named owner with a quarterly review. Without the alert the shape falls back to candidate 1",
      "effect": "candidate 2 as written lacks these; they are folded at promote and Platform checks them within ASM-16"
    },
    {
      "source": "product-lead",
      "what": "Product Lead on the owner behalf (MAN-2708): ASM-13, ASM-15, ASM-16 carried to grounding with the Tech Lead, first check, one reading",
      "effect": "if any is false the budget (PDC-24) is reopened and the owner decides"
    }
  ],
  "pending_decisions": [
    {
      "n": 2,
      "decision": "PDC-21",
      "q": "Q11"
    },
    {
      "n": 2,
      "decision": "PDC-22",
      "q": "Q11"
    },
    {
      "n": 2,
      "decision": "PDC-23",
      "q": "Q11"
    },
    {
      "n": 2,
      "decision": "PDC-24",
      "q": "Q11"
    },
    {
      "n": 2,
      "decision": "PDC-25",
      "q": "Q11"
    }
  ]
}
```
