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

# Readiness — INIT-TIF-007, round 8

## impact

Candidate 2 builds in tiffin-orders only: a response deadline, the cancel at it, the reason, time and any late answer kept on the order, and a switch that is off at release. tiffin-common, tiffin-customer-app, tiffin-restaurants, tiffin-console and tiffin-couriers are not changed. Candidate 1 (auto-timeout) changes tiffin-orders, tiffin-common and tiffin-customer-app and is stale after the reshape.

## grounding

Catalogue seams only: tiffin-couriers and tiffin-restaurants read order events; no payments service is in the catalogue (ASM-30). Nothing is mapped as-built here. ASM-07, ASM-13, ASM-14, ASM-29, ASM-37, ASM-39 and ASM-40 are carried to grounding for the Tech Lead.

## questions

Round 8 judged candidate 2 on the reshaped outline (f3498bd) and the owner's round 7 answers. The loop is past its cap of 5 rounds, so the only question put to the owner was the escalation, Q22; the owner first answered accept, then answered B on the lettered card: extend once (in person). The Product Lead, asked as advice on MAN-2517, answered C on assumption ASM-38 (the silence switch has no payment gate; accepted, with the support lead routing "charged for a cancelled order" contacts to the Product Lead until a payment owner exists, a tripwire that turns the switch off on a real report, and the "will I be charged" contact count reported at the first review after the go). That answer is not a logged answer (a capped loop takes only the owner's in-person answers); it goes to the owner as advice with the packet, and ASM-38 stays open for the owner and the Product Lead at the PRD gate.

## eval

### Judgement of the two things the handoff asked about

- The second guardrail reading (no more than 10% of silence-cancelled orders answered within 10 minutes after the deadline) is weak by the paper's own account (PDC-18): a silence-cancelled order drops off the tablet, so the count reads near zero whatever restaurants do. It is carried word for word from the owner's outline answer (outline Q8 A), so it stays under rule 8 and does not fail R15. My judgement: it is not worth keeping as a guardrail, because a green reading proves nothing; the acceptance-share reading is the one that can fail. Dropping it needs the owner's word, so it is flagged for the Product Lead at the gate, not changed here.
- The kill line ("more than 10 points above the measured dinner-time baseline for 2 weeks") is carried from the owner (outline Q7 A). It detects restaurants answering less than the baseline, not the harm the paper names (cancelling orders restaurants would have made). Noted only: a carried decision I think is weak is a reshape reason, not a re-ask.

### Candidate 1

Stale. `prd_lint` fails it (scope-lost; 31 outline-assumption-lost). R1 FAIL (3 repos against the outline's 1), R8 FAIL, R15 FAIL (kill 20% against the outline's 10 points), R17 FAIL (four states against three), R18 FAIL; V4 critical. Material FAILs 5. Critical 1. Handover: no.

### Candidate 2

`prd_lint` PASS. R15 FAIL: the success measure counts "customer contacts about the outcome of a dinner-time order" (two kinds, including contacts about a silence-cancelled order whatever the question), where the outline counts "customer contacts asking whether their order will be made" (outline thresholds, Q8). Every other row passes with the quotes in the manifest. Material FAILs 1. Critical 0. Handover: no. The owner extended the loop once at the cap (Q22 B); R15 is to be fixed in the revise, not accepted.

### Comparison

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Shape | auto-timeout, new auto-rejected status and new words | cancel on silence, today's cancelled status |
| Budget | 3 repos, 1 wave (outline now 1 repo) | 1 repo, 1 wave |
| Material FAILs | 5 | 1 (R15) |
| Handover | no | no (R15) |

### red-team

Kept from round 3: the rival is candidate 2, which does the same job as candidate 1, removes the new shared status value, the customer app change and its new words, and fits 1 repo and 1 wave.

### Recommendation

Revise candidate 2 (`/write-prd` revise) in the one extra round the owner granted.

1. candidate 2 R15 fails: its success measure counts contacts about the outcome of a dinner-time order, two kinds, where the outline's words count contacts asking whether the order will be made. The fix is to carry the outline's words, or to put the wider count to the owner as one question in the extra round; the PM does not widen it alone.
2. candidate 2 keeps the owner's cycle 1 packet answers (the changed Q5 budget, Q20 words and the rest) only through the reshaped outline: its decisions carry no `source_stage: owner` record of them, so `readiness_lint` reads them as unfolded and asks for a reshape. The outline (f3498bd) already carries them, so a second reshape would only repeat it; the revise adds them as owner decisions, each marked replaced by its outline decision. I judge that check right about the gap and wrong about the remedy.
3. candidate 1 is handover no after the reshape (R1, R8, R15, R17, R18), so the revise goes to candidate 2.

Answers recorded this round and folded by the revise: Q23 B (assumption ASM-38 closes overridden by the owner, with the Product Lead as the named contact for "charged for a cancelled order" reports, recorded in the go checklist of requirement REQ-18); Q24 (the owner does not wait for the baseline: the figures and thresholds stay declared placeholders, re-set after release; the PRD's "the PM does not sign on placeholders alone" no longer holds); Q25 A (ASM-46, ASM-47, ASM-57 and ASM-58 stay open at their defaults).

## manifest
```json
{
 "id": "INIT-TIF-007",
 "round": 8,
 "history": [
  {
   "round": 1,
   "action": "revise",
   "failed": [
    "R5",
    "R8",
    "R12",
    "R17",
    "V3",
    "V4",
    "V5",
    "H1"
   ]
  },
  {
   "round": 2,
   "action": "revise",
   "failed": [
    "R5",
    "R8",
    "R12",
    "R15",
    "R16",
    "R17",
    "V3",
    "V4",
    "V5",
    "H1"
   ]
  },
  {
   "round": 3,
   "action": "draft-rival",
   "failed": []
  },
  {
   "round": 4,
   "action": "revise",
   "failed": [
    "V3",
    "V4",
    "V5",
    "H1"
   ]
  },
  {
   "round": 5,
   "action": "owner-decides",
   "failed": [
    "V5"
   ]
  },
  {
   "round": 6,
   "action": "owner-decides",
   "failed": []
  },
  {
   "round": 7,
   "action": "reshape",
   "failed": [
    "R5",
    "R15",
    "R16"
   ]
  }
 ],
 "escalation": {
  "q": "Q22",
  "choice": "extend",
  "why": "The owner extends once: the failing rows fell to one (R15) and the fix is one decision about the counted thing; the owner answered B on the lettered card.",
  "extra_rounds": 1
 },
 "sources": [
  {
   "artifact": "outline",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/outline/INIT-TIF-007.md",
   "commit": "f3498bd9d1218b836237ae6e4b3fd9764ea1c8c0",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/2.md",
   "commit": "10095504706e682f94ed085cdda26f2df8fd04e0",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "drivestream-lab/tiffin-meta",
   "path": "docs/prd/INIT-TIF-007/1.md",
   "commit": "afa247cdb8a9f97556622e72b69b62316701b592",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "candidates 1 and 2 are unsigned: both are drafts until the PRD gate",
   "effect": "the live PRD is promoted from candidate 2 only after the owner resolves the decision packet"
  },
  {
   "source": "outline",
   "what": "the outline is not signed on the integration branch yet",
   "effect": "if the outline changes, this PRD changes with it"
  },
  {
   "source": "prd-candidate",
   "what": "readiness_lint re-asked: Q12 asks ASM-05 again for candidate 2; its reopens do not list ASM-05 and ASM-06",
   "effect": "lint-only: ASM-05 and ASM-06 are confirmed (Q12; Tech Lead MAN-2493), and prd_lint refuses a reopen of an assumption that is not open (bad-reopen); the Product Lead ruled to ship without them (MAN-2507); Q12 is not asked again; no requirement changes"
  }
 ],
 "read": [
  "config/service-catalog-drivestream-lab.yaml",
  "docs/outline/INIT-TIF-007.md",
  "docs/prd/INIT-TIF-007/1.md",
  "docs/prd/INIT-TIF-007/2.md",
  "docs/readiness/INIT-TIF-007/decisions.md",
  "docs/readiness/INIT-TIF-007/questions.md",
  "docs/readiness/INIT-TIF-007/report.md"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R2": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R6": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R11": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "candidate 1 (3-repo auto-timeout, read blind): the row holds as in round 7; unchanged file at afa247c, no finding from prd_lint on it"
    },
    "R1": {
     "verdict": "FAIL",
     "quote": "constraints: \"Budget: 3 repos (tiffin-orders, tiffin-common, tiffin-customer-app), 1 wave (PDC-03)\"; the outline budget is now \"1 repo (tiffin-orders), 1 wave (Q3)\"",
     "material": true
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "prd_lint outline-assumption-lost: the outline's assumption \"restaurants often fail to answer at dinner time\" is not an ASM (from_outline), and 30 more",
     "material": true
    },
    "R15": {
     "verdict": "FAIL",
     "quote": "\"Kill assumption. Fails if auto-rejections exceed 20% of dinner-time orders for 2 consecutive weeks\"; the outline kill is \"silence-cancels more than 10 points above the measured dinner-time baseline for 2 weeks\"",
     "material": true
    },
    "R17": {
     "verdict": "FAIL",
     "quote": "states \"awaiting-answer, accepted, cancelled, auto-rejected\" (STA-04); the outline carries three states, silence is the cancelled status",
     "material": true
    },
    "R18": {
     "verdict": "FAIL",
     "quote": "prd_lint scope-lost: the outline's scope wait-time and next-step words for the customer (ASM-35, ASM-36), support reopen from the console is not carried",
     "material": true
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V6": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1: no finding; no live PRD, words bounded"
    },
    "V4": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "candidate 1 constraints \"3 repos\" against the outline's \"1 repo\" and its summary \"silence means no, shown as 'restaurant didn't respond'\" against the outline's today's three lines"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "candidate 1 manifest agrees with its own prose (PDC-08, REQ-18): success.counted \"customer contacts asking whether their order will be made\" = success-measure; D1 = nfr Privacy"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or 'restaurant didn't respond' (E1)",
     "holds": true,
     "prose_id": "PDC-07",
     "quote": "PDC-07 E1: the customer sees waiting, then yes or 'restaurant didn't respond' (Legal checks wording)"
    }
   ],
   "data_checks": [
    {
     "data": "order outcome, reason and time, and a late answer (D1)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-08",
     "quote": "Data flow D1: kept on the order in the orders service, retention with the order record, basis contract"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "STA-01 awaiting-answer"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "STA-03 cancelled"
    },
    {
     "id": "STA-04",
     "holds": true,
     "prose_id": "STA-04",
     "quote": "STA-04 auto-rejected"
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
     "quote": "job: \"A customer who has placed an order learns quickly whether the restaurant will make it, at dinner time too (PDC-01)\"; why-now: \"the support lead's count for 1 to 10 Dec 2026 ... about 20% of dinner-time orders unanswered\"; evidence \"Status: assumed (ASM-01, ASM-43, ASM-44)\"; constraints \"Budget: 1 repo (tiffin-orders), 1 wave (PDC-24)\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-04 and CAP-06 each carry a REQ: \"REQ-03 | CAP-01\", \"REQ-09 | CAP-04\", \"REQ-15 | CAP-06\""
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-03: \"when the deadline passes and the restaurant has neither accepted nor rejected, the order becomes cancelled ... outcome, reason (no response) and time are recorded\"; evidence live"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative-paths CAP-01 waiting: \"Silence ends in cancelled at the 5-minute bound (a setting), once the outcome is on\"; CAP-04 waiting: \"The wait ends at the deadline (5 minutes, a setting)\""
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Support staff: not changed in this phase ... the workaround is phoning the restaurant\"; \"Restaurant staff ... they are not shown it and cannot reopen it\""
    },
    "R6": {
     "verdict": "PASS",
     "quote": "contracts: \"N/A: no contract is added or changed ... this shape adds no value to it\""
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: Security, Reliability, Performance, Observability, Privacy, Migration, Rollback, Operations each \"specified\"",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "\"Untrusted input. None beyond what the order already carries: the restaurant's answer comes from the existing tablet path and is only accepted while the order is awaiting-answer (REQ-04).\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "\"Data flow D1. Outcome, reason (no response) and time, and a late answer, are kept on the order in the orders service ... Retention: with the order record ... Basis: contract\""
    },
    "R8": {
     "verdict": "PASS",
     "quote": "assumptions ASM-01 to ASM-58 each with evidence, dependent REQs, default, confirm-by and status; outline items carried as from_outline (prd_lint PASS); \"ASM-38 ... open (this touches a customer's money: the Product Lead confirms before the PRD signs)\""
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None.\" and every guess-point is an ASM or PDC (ids.open_questions is empty)"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals Won't: \"payments and refunds: out of scope in the brief\"; \"Adjacent live PRD lines: none. No live PRD exists in docs/prd\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-07: \"they are environment variables of the orders service\" is the one HOW word; it states what \"without a rebuild\" means and was accepted in round 4 (PDC-29)"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors name customer, restaurant staff, support staff, the orders service and the payment owner; JRN-05 covers orders already waiting at the switch (REQ-16); \"Support staff: not changed ... does not see a silence-cancelled order\""
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: \"Orders service \u2192 tiffin-orders: owns the deadline, the cancel at it and D1\""
    },
    "R14": {
     "verdict": "PASS",
     "quote": "every CAP lists journeys: \"CAP-01 | ... | JRN-01, JRN-02, JRN-05\"; JRN-02 has five numbered steps ending \"the customer sees the cancelled line\""
    },
    "R15": {
     "verdict": "FAIL",
     "quote": "success-measure: \"customer contacts about the outcome of a dinner-time order ... \\\"Contacts about the outcome\\\" means two kinds, both counted ... contacts about an order that was cancelled for silence, whatever the customer asks\"; outline Q8 (thresholds) counts \"customer contacts asking whether their order will be made\" only. The counted thing's words changed from the outline (rule 8). The kill (\"more than 10 points above the measured dinner-time baseline for 2 weeks\") and the guardrail (5 points acceptance share; 10% late answers) carry the outline's words.",
     "material": true
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-01 \"We've sent your order to the restaurant.\", MSG-02 \"The restaurant is making your food.\", MSG-03 \"Your order was cancelled.\"; next-step exception recorded: \"An accepted exception to the next-step bar, recorded in PDC-27\""
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-01 awaiting-answer, STA-02 accepted, STA-03 cancelled, as the outline: \"awaiting-answer, accepted, cancelled; silence is the cancelled status\"; lifecycle \"create in, change in, retire n/a, dependency-lost in (an offline tablet is silence, REQ-05)\""
    },
    "R18": {
     "verdict": "PASS",
     "quote": "scope.in SCP-01, SCP-02; Won't and Later carried: \"wait-time and next-step words for the customer\", \"support reopen from the console\", \"restaurant tablet reminders\", \"console queue and timer for support\"; budget \"1 repo (tiffin-orders), 1 wave\""
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-07 names environment variables only to define \"without a rebuild\"; MSG rows carry words, no component"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "\"Adjacent live PRD lines: none. No live PRD exists in docs/prd\"; no in-flight candidate supersedes anything"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "\"5 minutes (a setting)\", \"within 4 weeks\", \"more than 10 points ... for 2 weeks\": every speed word is bounded in its cell; the \"may\" in success-measure (\"contacts may fall less than under candidate 1\") is a remark, not a threshold"
    },
    "V4": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "summary \"The customer app, the shared status type, the tablet and the console are not touched\" agrees with constraints \"Nothing is built in tiffin-common, tiffin-customer-app, tiffin-restaurants or tiffin-console\" and with contracts \"N/A\""
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "every cited id (REQ-15, JRN-05, MSG-03, ASM-38, PDC-30) exists; no cite of another candidate's file or a walk-time paper"
    },
    "V6": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "no rival is judged in this round; the red team is kept (see red-team)"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "every manifest item agrees with the prose: success.counted_by \"actor\" = REQ-18 counts customer contacts; exposure E1 = REQ-09; D1 = nfr Privacy; STA-01 to STA-03 = states table; budget {1,1} = constraints; scope.later = non-goals Later"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "customer sees waiting, then yes or cancelled, in the app's existing words (E1)",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "REQ-09: a cancelled order shows MSG-03 whoever or whatever ended it; the customer is not told which"
    }
   ],
   "data_checks": [
    {
     "data": "order outcome, reason and time, and a late answer (D1)",
     "to": "server-store",
     "holds": true,
     "prose_id": "PDC-08",
     "quote": "Data flow D1: kept on the order in the orders service, retention with the order record, basis contract"
    }
   ],
   "input_checks": [],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "awaiting-answer: The restaurant has not said yes or no and, with the silence outcome on, the deadline has not passed (today's placed status)"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "STA-02 accepted: The restaurant said yes."
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "cancelled: the restaurant said no, support cancelled, or the deadline passed with no answer"
    }
   ],
   "pending_decisions": []
  }
 ],
 "red_team": {
  "verdict": "RIVAL",
  "why": {
   "text": "Without this job support keeps phoning restaurants and customers keep calling; the support lead's account in the brief says so, but no figures exist (ASM-01, ASM-19)",
   "evidence": "assumed"
  },
  "simplicity": "The no-build version is a support rota at dinner time; the brief says the team cannot keep up, so it does not do the job.",
  "tradeoff": "Costs of candidate 1: a new shared status value other readers must tolerate (ASM-29); a changed customer app with new words that need a Legal check (ASM-25); three repos; a switch held off until the payment owner answers (ASM-30).",
  "assumption": "Customers need 'the restaurant didn't respond' told apart from 'cancelled'. Evidence: None.",
  "failure": "Easy to un-build: the outcome is a setting and turning it off returns to today (REQ-07); the shared status value stays in the type.",
  "alternative": "Rival n=2, cancel on silence: the orders service alone cancels an order whose deadline passes with no answer, using today's cancelled status; the reason (no response), time and any late answer are kept on the order (D1) and the customer app shows its existing cancelled line with no new status, no new words and no change to tiffin-common or the customer app. Same job: every order gets a yes or no within the deadline; the silence outcome stays off in production until the payment owner answers (ASM-30).",
  "removes_cost": "the new shared status value, the customer app change and its new words (two repos and the Legal check on new words)",
  "budget": {
   "repos": 1,
   "waves": 1
  },
  "same_job": true,
  "rival_shape": "cancel on silence: tiffin-orders alone cancels an order whose deadline passes with no answer, using today's cancelled status; no new shared status value, no customer app change"
 },
 "recommend": {
  "action": "revise",
  "n": 2,
  "reasons": [
   {
    "id": "1",
    "text": "candidate 2 R15 fails: its success measure counts contacts about the outcome of a dinner-time order, two kinds, where the outline's words count contacts asking whether the order will be made",
    "candidate": 2
   },
   {
    "id": "2",
    "text": "candidate 2 decisions carry no source_stage owner record of the owner's changed cycle 1 packet answers (PDC-03, PDC-05, PDC-22 replaced by outline decisions), so the revise adds them as replaced owner decisions",
    "candidate": 2
   },
   {
    "id": "3",
    "text": "candidate 1 is handover no after the reshape (R1, R8, R15, R17, R18), so the revise goes to candidate 2",
    "candidate": 1
   }
  ]
 },
 "promote_decision": {
  "q": "Q21",
  "chosen_n": 2,
  "why": "The owner chose candidate 2 in person, taking the recommendation, and gave no reason of their own beyond it.",
  "answers": []
 },
 "red_team_skip": null,
 "handoff": {
  "stage": "run-readiness",
  "outcome": "findings"
 },
 "folds": [
  {
   "q": "Q13",
   "option": "A",
   "change": "ASM-33 is confirmed: the order page shows \"The restaurant is making your food.\" for an accepted order (tiffin-customer-app/app/orders/[id]/page.tsx:7); MSG-02 uses those words",
   "targets": [
    "ASM-33",
    "MSG-02"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q14",
   "option": "A",
   "change": "ASM-34 is confirmed: tiffin-couriers ignores every event but order.ready and tiffin-restaurants clears the order on any event that is not placed",
   "targets": [
    "ASM-34",
    "REQ-03"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q19",
   "option": "A",
   "change": "ASM-35 is accepted-risk, confirm-by the Product Lead at release, shown false if more than 30% of silence-cancelled orders are followed by a customer contact in the 4 weeks after the switch",
   "targets": [
    "ASM-35"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q23",
   "option": "B",
   "change": "ASM-38 closes overridden by the owner with a named contact: until a payment owner is named the support lead sends every contact from a customer charged for a silence-cancelled order to the Product Lead; the go checklist in REQ-18 records the contact and the routing rule; a real report turns the switch off and returns the question to the owner",
   "targets": [
    "ASM-38",
    "REQ-18"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q24",
   "option": "A",
   "change": "The baseline and declared figures (ASM-19 to ASM-24, ASM-43 to ASM-45, ASM-48 to ASM-51) close overridden by the owner: the figures and every threshold stay declared placeholders, re-set from real use after release; the PRD no longer waits for the support lead's data before the gate",
   "targets": [
    "ASM-19",
    "ASM-43",
    "ASM-44"
   ],
   "closes": [],
   "new": []
  },
  {
   "q": "Q25",
   "option": "A",
   "change": "ASM-46, ASM-47, ASM-57 and ASM-58 stay open at their defaults for after release and block nothing",
   "targets": [
    "ASM-46",
    "ASM-47",
    "ASM-57"
   ],
   "closes": [],
   "new": []
  }
 ]
}
```
