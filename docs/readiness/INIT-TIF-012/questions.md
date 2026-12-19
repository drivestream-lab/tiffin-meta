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

# Questions — INIT-TIF-012

## Q1 — The limit: how long a new order may go unanswered · round 1, 1 of 5

- question: How long may a new order sit unanswered before the system cancels it (open question OPQ-01, requirement REQ-01, message MSG-01)?
- scenario: Shape A (outline Q3) auto-cancels an order the restaurant has not answered. The PRD leaves the value open: requirement REQ-01, message MSG-01's "time they will know by" and the success measure (95% answered inside 10 minutes, product decision PDC-09) all depend on it. Release & Ops has no production answer times and the order carries no timestamp yet (assumption ASM-03, assumption ASM-11), so any value is a guess; it is cheap to change later, but the customer sees it in MSG-01 from day one.
- example: "A new order stays placed for at most 8 minutes. MSG-01 tells the customer the time they will know by (placed time + 8 minutes). If the restaurant has not answered by then and nothing was captured, the order is cancelled with reason 'no answer in time'."
- recommendation: A — It leaves slack inside the 10-minute measure while giving restaurants a realistic dinner-rush window; it is a setting the baseline can later correct (assumption ASM-09).
- rests-on: answer times at dinner time are unknown [none]; the value can be changed after release without rework [assumed]; the 10-minute window was settled [observed: outline Q5]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 8 minutes (PRD default) | Inside the 10-minute success window with margin; customer waits less | Some willing but slow restaurants lose the order; may push the auto-decline share toward the 20% kill line |
| **B** | 5 minutes | Fastest no; customer re-orders elsewhere sooner | Most likely to decline willing restaurants at dinner rush; likely to trip the 20% kill |
| **C** | 10 minutes | Fewest wrongful declines | No margin inside the 10-minute success window; the measure only holds if the decline lands exactly on time |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — 8 minutes (Product Lead on the owner's behalf, MAN-2687; the owner confirms in the decision packet)
- answered-by: acting
- round: 1
- applies-to: 1

## Q2 — Orders with money already captured · round 1, 2 of 5

- question: What happens to an order where money was captured before the restaurant answers (open question OPQ-02, requirement REQ-02, message MSG-06), and does it count in the success measure?
- scenario: Legal's conditions (product decision PDC-10) say no customer is left charged with no way back to their money, so until a refund path exists auto-decline covers only orders where nothing was captured. The PRD default is that a captured order keeps waiting past the limit with MSG-06. Whether customers are charged at order time, what share is prepaid, and whether a refund path exists are unanswered (assumption ASM-07, assumption ASM-12). If the prepaid share is large, those customers get no yes or no from the system and the 95%-in-10-minutes success measure (product decision PDC-09) cannot be reached by design; payments and refunds are out of scope for this item.
- example: "An order where money was captured, or where capture cannot be determined, is never auto-declined. It stays placed after the limit and the customer sees MSG-06. These orders are excluded from the 95% measure and reported separately: how many were captured and unanswered at the limit, per week, for the first 4 weeks. Auto-declining them is a later initiative that depends on a refund path."
- recommendation: B — It keeps Legal's condition and the budget, and stops a design rule from making the headline number unreachable; the separate count keeps the prepaid gap visible and sizes the later payments work.
- rests-on: Legal's conditions and charge message [observed: PDC-10]; whether customers are charged at order time and the prepaid share [none]; a refund path may not exist yet [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Captured orders keep waiting with MSG-06 (PRD default); they stay in the success count | Meets Legal's conditions; no scope growth; measure shows how many customers still get no answer | If prepaid share is high the 95% measure fails and the job is not done for them |
| **B** | Captured orders keep waiting with MSG-06, are excluded from the 95% measure, and are counted separately (captured and unanswered at the limit) | Measure stays about orders the shape can answer; the prepaid gap stays visible | Two numbers to read; the headline can look better than the customer experience |
| **C** | Do not release until a refund path exists, then auto-decline captured orders too, with a refund | Every order gets an answer | Depends on a payments initiative outside the brief; release waits on an unnamed date; larger than the 1-wave budget |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: B — captured orders keep waiting with MSG-06, are excluded from the 95% measure and counted separately. Conditions: capture undeterminable counts as captured; headline and captured-and-unanswered count always reported together, per week for 4 weeks; if captured orders exceed about a fifth of orders say plainly the job is not done for them and auto-decline with refund becomes the next initiative; that is a later initiative depending on a refund path (Product Lead on the owner's behalf, MAN-2688)
- answered-by: acting
- round: 1
- applies-to: 1

## Q3 — The shape rests on "restaurants answer late or never"; what shows it wrong? · round 1, 3 of 5

- question: Assumption ASM-01 ("restaurants answer late or never") is the bet the whole shape rests on. The PRD says it is shown false by "more than 20% of orders auto-declined in any 2 weeks". Which result should show it false?
- scenario: ASM-01 kills the shape if false, and nobody can check it before release: there are no production answer times and orders carry no timestamp (assumption ASM-11), so only real use settles it. The PRD's wording points the wrong way: a high share of auto-declines supports ASM-01. That high share shows a different failure, that the shape declines willing restaurants (the 20% and 10% tried-accept kills from outline Q5 stay as the kill on the shape's behaviour). What would show ASM-01 false is a low share: few orders go unanswered at the limit, so the problem is smaller than the support lead says.
- example: "ASM-01 (restaurants answer late or never) is an accepted risk, settled at release. It is shown false if fewer than 3% of orders reach the limit unanswered over the first 4 weeks after release: then the problem is smaller than assumed and the shape is reopened. More than 20% auto-declined in any 2 weeks, or more than 10% of auto-declined orders that the restaurant then tries to accept, shows the shape wrongly declines willing restaurants and also reopens it."
- recommendation: A — It keeps the carried kill thresholds and adds the missing low-side signal so the bet can actually fail; C is not possible because the timestamp ships with this item.
- rests-on: support's account that restaurants answer late or never [assumed]; no production answer times or timestamp exist [observed: MAN-2682]; 3% is a guess [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk, confirm at release. ASM-01 is shown false if fewer than 3% of orders reach the limit unanswered over the first 4 weeks; the 20% and 10% kills stay as the shape-behaviour kills | Signal can fail in the right direction; both ends watched; no data needed before release | 3% is a guess without a baseline; if false the build is already shipped (small, 1 wave) | accepted-risk |
| **B** | Accepted risk, keep the PRD wording (more than 20% auto-declined shows it false) | No change to carried outline words | The signal contradicts the claim, so the bet cannot be shown false by the case it is about | accepted-risk |
| **C** | Accepted risk, with a pre-release check: Release & Ops adds the timestamp and reports 14 days of answer times before building | The bet is checked before building | The timestamp is part of this item (assumption ASM-11), so it does not exist before the build; adds delay | accepted-risk |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — accepted risk, settled at release; shown false if fewer than 3% of orders reach the limit unanswered over the first 4 weeks; 20% and 10% kills stay as shape-behaviour kills (Product Lead on the owner's behalf, MAN-2689)
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- asm: ASM-01

## Q4 — A willing but slow restaurant loses the order · round 1, 4 of 6

- question: Does the owner accept that a restaurant that would have said yes, but answers after the limit, loses the order (open question OPQ-03, requirement REQ-05, message MSG-05)?
- scenario: At the limit (8 minutes, Q1) the order is cancelled and a late accept is refused (REQ-05; product decision PDC-05 accepted the exposure in outline Q3). Restaurant staff are outside the company: they see the order cancelled as "system" with MSG-05 and may lose a sale they were about to make; the customer is told to order again. The kill threshold (more than 10% of auto-declined orders are ones the restaurant then tries to accept) is how we would notice this is too costly.
- example: "A restaurant that has not answered by the limit loses the order. The order is cancelled by the system with reason 'no answer in time'; an accept after that is refused with MSG-05 and counted. If more than 10% of auto-declined orders are ones the restaurant then tries to accept, the shape is reopened."
- recommendation: A — It is the carried outline decision, the only option inside the budget, and it has a kill signal that tells us if it is too costly; B and C are bigger than this item.
- rests-on: the exposure was accepted [observed: outline Q3]; the tablet client is outside our repos [observed: outline Q2]; how often restaurants answer just after 8 minutes [none]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept: a slow restaurant loses the order; late accept refused (PRD default, outline Q3) | One final answer per order; no new status; customer is not left waiting | Restaurant staff lose sales and may blame the platform; support gets calls from restaurants |
| **B** | Accept, and add a warning to the restaurant tablet before the limit | Fewer wrongful declines | Needs a change to the restaurant tablet client, outside our 4 repos and unsized; breaks the 1-wave budget |
| **C** | Honour a late accept within a short grace period after the limit | Fewer lost orders | A cancelled order the customer was told about could be revived: needs a new status (refused in outline Q4); customer sees no then yes |

- raiser: product-manager
- blocks: false
- kind: exposure
- answer: A — a restaurant that answers after the limit loses the order; late accept refused with MSG-05 and counted; kill if more than 10% of auto-declined orders are tried-accept; the owner confirms restaurants may lose sales to a hard cutoff and that support takes restaurant calls (Product Lead on the owner's behalf, MAN-2690)
- answered-by: acting
- round: 1
- applies-to: 1

## Q5 — The success measure is nearly true by design · round 1, 5 of 6

- question: The measure "95% of new orders get a yes or no within 10 minutes" counts what the system itself does. Do we add a number that counts something a customer does (open question OPQ-04, product decision PDC-09)?
- scenario: With the limit at 8 minutes (Q1), every order where nothing was captured is answered by 8 minutes, by the restaurant or by the system, so the measure passes almost whatever restaurants do. A count of what the product itself does is not a success measure for a person (readiness check R15). The guardrail already names a customer-side number (support contacts about unanswered orders must not rise) but only as "must not get worse", and counting support contacts is unconfirmed (assumption ASM-10). Per Q2, orders with captured money are outside the headline and counted separately. There is no baseline of support contacts, so any threshold is a guess.
- example: "Success: support contacts about an unanswered order, per 100 orders, are at most half of the week before release, counted over the first 4 weeks after release. Working check: at least 95% of orders with nothing captured get a yes or no within 10 minutes. If support contacts cannot be counted, the accepted share alone is the guardrail and the PRD says the customer-side number is not measured."
- recommendation: B — It gives a number that can fail and that a customer's behaviour decides, without dropping the carried measure; the fallback stays honest if contacts cannot be counted.
- rests-on: the headline is nearly true by design [observed: requirement REQ-01 with the 8-minute limit, Q1]; support contacts can be counted [none]; "half" is the right bar [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep as is: 95% in 10 minutes headline, guardrail unchanged | No change to carried outline numbers | Headline cannot fail; says nothing about whether customers are better off |
| **B** | Add a customer-side success number: support contacts about an unanswered order per 100 orders at most half of the week before release, over the first 4 weeks; the 95% stays as a working check; if contacts cannot be counted (ASM-10) the accepted share alone is used and this is said plainly | Counts what the customer does; can fail; matches the support lead's pain | Needs support contacts to be countable (unknown); "half" is a guess |
| **C** | Replace the 95% headline with the customer-side number | One clear number | Drops the carried outline measure; no headline if contacts are not countable |

- raiser: product-manager
- blocks: false
- kind: success
- answer: B — success: support contacts about an unanswered order per 100 orders at most half of the week before release, over the first 4 weeks; 95% in 10 minutes for orders with nothing captured stays as a working check; if contacts cannot be counted (ASM-10) the accepted share alone is the guardrail and the PRD says the customer-side number is not measured; if the baseline week is unrepresentative the bar is re-set once from the first 2 weeks (Product Lead on the owner's behalf, MAN-2691)
- answered-by: acting
- round: 1
- applies-to: 1

## Q6 — The remaining open assumptions · round 1, 6 of 6

- question: How do we close the assumptions still open in the PRD, so it carries none open at the gate?
- scenario: The PRD has assumption ASM-02 and assumptions ASM-03 to ASM-12 open (assumption ASM-01 was settled in Q3). Three kinds, each with a proper close. (1) Only real use settles them, accepted risk checked at release with the number that would show each false: ASM-02 support cannot keep up at dinner time; assumption ASM-08 a late accept is rare (false if more than 10% of auto-declined orders are tried-accept); assumption ASM-09 the numbers suit dinner time. (2) A code fact only the Tech Lead can check, carried to grounding: assumption ASM-04 sizing of about 6 M per wave (budget reopened if false); assumption ASM-06 the real store and broker (a durable store is needed: reshape against the budget); assumption ASM-11 a stored placed and answered timestamp can be added (success cannot be counted: reshape). (3) Facts the Release & Ops Lead owns, already asked on MAN-2682 and committed to within 2 working days of data access: assumption ASM-03 a production count is obtainable; assumption ASM-07 paid orders may exist; assumption ASM-12 prepaid share and refund path; assumption ASM-10 support contacts can be counted; plus assumption ASM-05 (paid-order handling belongs to a later payments initiative; the owner's). These are checkable facts, never accepted risk.
- example: "ASM-02, ASM-08 and ASM-09 are accepted risks checked at release, each with its signal. ASM-04, ASM-06 and ASM-11 are carried to grounding with the Tech Lead. ASM-03, ASM-05, ASM-07, ASM-10 and ASM-12 are facts for the Release & Ops Lead, brought before the PRD gate; until then the PRD defaults hold."
- recommendation: A — It closes each assumption the way its truth can be known and refuses to accept as risk what a teammate can check.
- rests-on: no production numbers exist [observed: MAN-2682 answer]; the platform holds timers in process and a restart loses them [observed: MAN-2682 answer]; the Tech Lead can check store, broker and timestamp at grounding [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Close as grouped: kind 1 accepted-risk at release with signals, kind 2 carried to grounding with the Tech Lead, kind 3 brought by the PM at the gate (waits in the decision packet) | Each assumption closed the way its truth can be known; nothing checkable accepted unchecked | Kind 3 holds the gate until Release & Ops answers | accepted-risk |
| **B** | Go through them one by one in later rounds | Each gets its own decision | Several more rounds for low-stakes items | accepted-risk |
| **C** | Accept kind 3 as risk too, go on without Release & Ops | No wait | Not allowed for checkable facts; a customer could be charged and left waiting if the prepaid fact is wrong | accepted-risk |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — ASM-02, ASM-08, ASM-09 accepted risk checked at release with their signals; ASM-04, ASM-06, ASM-11 carried to grounding with the Tech Lead; ASM-03, ASM-05, ASM-07, ASM-10, ASM-12 are facts for the Release & Ops Lead (asked on MAN-2682, answer due before the gate) and wait in the decision packet, PRD defaults holding meanwhile (Product Lead on the owner's behalf, MAN-2692)
- answered-by: acting
- round: 1
- applies-to: 1
- evidence: assumed
- asm: ASM-02

## Q7 — Does the console and the pause control need change beyond the 4 repos? · round 3, 1 of 3

- question: How do we close assumption ASM-13: that support's refused accept and the mover display (requirement REQ-05, requirement REQ-11), and the pause control with its message to Operations (requirement REQ-13, requirement REQ-14, requirement REQ-17, message MSG-11), need no change beyond the four repos in the budget?
- scenario: The catalogue puts support's accept and view of orders in tiffin-console, which is not one of the four repos (tiffin-orders, tiffin-restaurants, tiffin-common, tiffin-customer-app; budget product decision PDC-02, 1 wave). The PRD asks that support is refused a late accept and sees the mover as system, and that Operations can pause and resume the automatic decline and see MSG-11. If any of that needs a console change, tiffin-console is a fifth repo and the budget is reopened (it kills the shape as priced). Only the Tech Lead can read the code to say. assumption ASM-04, assumption ASM-06 and assumption ASM-11 were carried to grounding the same way (product decision PDC-17).
- example: "ASM-13 is carried to grounding with the Tech Lead: support's refused accept, the mover display, the pause control and MSG-11 need no change beyond the four repos. If false, tiffin-console is a fifth repo and the budget (PDC-02) is reopened."
- recommendation: A — It is a code fact only the Tech Lead can check, and PDC-17 already carries the other three shape-breaking facts the same way. B is better only if you want it settled before the gate; C and D are not recommended without evidence.
- rests-on: the catalogue lists support accept and view in tiffin-console [observed: config/service-catalog-drivestream-lab.yaml]; the four repos are the budget [observed: PDC-02]; whether console or pause need change [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Carry to grounding: the Tech Lead checks it first at /ground-prd. If false: tiffin-console is a fifth repo and the budget (PDC-02) is reopened. | Same treatment as ASM-04, 06, 11; no new wait before the gate | A false answer costs a reshape after the PRD is signed | carried |
| **B** | Ask the Tech Lead now, before the gate, and confirm it: no console change is needed | Settles the biggest budget risk early; confirmed is the first choice for a checkable fact | One more wait; the Tech Lead maps repos at grounding anyway | confirmed |
| **C** | Ask the Tech Lead now and the answer is refuted: the console needs change, so tiffin-console is a fifth repo | A refutation reshapes now, before the gate | Reopens the budget (PDC-02) at once | refuted |
| **D** | Bring the console in now: name tiffin-console as a fifth repo and reopen the budget | No hidden risk | Raises the appetite beyond small (PDC-02) with no evidence it is needed | overridden |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — carried to grounding with the Tech Lead, first check; if false tiffin-console is a fifth repo and the budget (PDC-02) is reopened. The PRD adds the likely reason it holds (the late-accept refusal and the mover label are enforced in tiffin-orders, which the console calls, so the console only shows the result), says the pause control's home is not yet known and the Tech Lead finds it first (a new console screen only makes ASM-13 false), and that a false ASM-13 is a reshape the owner decides (cut the pause control, make it config or API only, or raise the appetite), costing a reshape after signing (Product Lead on the owner's behalf, MAN-2698)
- answered-by: acting
- round: 3
- applies-to: 1
- evidence: none
- asm: ASM-13
- asked-to: tech-lead

## Q8 — Who may pause and resume the automatic decline? · round 3, 2 of 3

- question: How do we close assumption ASM-14 ("only Operations may pause and resume the automatic decline, and every other role is refused"; requirement REQ-13, requirement REQ-17, message MSG-13), now that the Security Engineer has answered?
- scenario: The Security Engineer answered on MAN-2696 (declared on their behalf; they relied on the code and the PRD only, as no written security rules exist in tiffin-meta): they CONFIRM the rule that only Operations may pause and resume, with four conditions. (1) Caller identity: tiffin-orders has no caller identity or role check today (tiffin-orders/app/routes.py), so the pause endpoint must refuse by default when a role is missing or forged; this is Q9. (2) A named Operations role, not general console access, since support shares the console. (3) Audit of who, when and previous state for every pause and resume, and an alert if the decline stays paused too long (suggested 30 minutes, a guess). (4) No second approver; revisit if the pause becomes per-restaurant. MSG-13 wording is fine; the same refusal goes to every non-Operations caller.
- example: "ASM-14 confirmed by the Security Engineer (MAN-2696, on their behalf; relied on tiffin-orders/app/routes.py and the PRD, no written security rules): only a named Operations role may pause and resume; every pause and resume records who, when and the previous state; an alert fires if the decline stays paused for 30 minutes (a guess); no second approver. Caller identity is Q9."
- recommendation: A — A confirmed answer from the owner of access, with conditions, is a close; conditions 2 to 4 are small and fit REQ-13 and REQ-17. C leaves open what has been answered; B contradicts their advice.
- rests-on: the Security Engineer's answer [observed: MAN-2696]; tiffin-orders has no caller identity [observed: MAN-2696, tiffin-orders/app/routes.py as read by the Security Engineer]; the 30-minute alert is a guess [assumed]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed, with conditions 2 to 4 written into the PRD (named Operations role, audit record of every pause and resume, alert after 30 minutes paused, no second approver); condition 1 goes to Q9 | Closes ASM-14 with the owner of access having checked it; audit and alert make a silent pause visible | Adds an audit record and an alert to the PRD (small); ASM-14 then rests on the identity answer in Q9 | confirmed |
| **B** | Refuted: ask the Security Engineer for another rule (another role or a second approver) | Safer if a pause is judged too risky | They already said a second approver only slows an incident; adds a round | refuted |
| **C** | Keep open to the gate | No change now | An open assumption cannot be at the gate; nothing is left to wait for | open |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — ASM-14 confirmed on the rule (only Operations may pause and resume) by the Security Engineer (MAN-2696), with conditions 2 to 4 written into the PRD: a named Operations role, not general console access; an audit record of who, when and the previous state for every pause and resume; an alert after 30 minutes paused (a guess, added to the PRD's guessed thresholds); no second approver, revisited if the pause becomes per-restaurant. Condition 1, caller identity, is not closed here and goes to Q9. The audit record and alert are small and fit the 1-wave appetite; the Tech Lead sizes them at grounding (Product Lead on the owner's behalf, MAN-2699)
- answered-by: acting
- round: 3
- applies-to: 1
- evidence: declared
- declared_by: security-engineer
- asm: ASM-14
- asked-to: security-engineer
- checked-by: Security Engineer, MAN-2696 (read tiffin-orders/app/routes.py and docs/prd/INIT-TIF-012/1.md at 828d547346ba; no written security rules exist)

## Q9 — Caller identity is missing today: cut, later, bring in, or carry? · round 3, 3 of 3

- question: requirement REQ-12 (a customer sees only their own order) and requirement REQ-17 (only Operations may pause and resume) both need the service to know who is calling. The Security Engineer (MAN-2696, declared on their behalf; they read tiffin-orders/app/routes.py and the PRD) says tiffin-orders has no caller identity or role check today: any caller can read any order, and tiffin-console calls the same open endpoints. Is that discovered surface cut, later, brought in, or carried?
- scenario: A caller identity set by a trusted layer, with a refusal by default when the role is missing or forged, is not in the PRD or its budget (4 repos, 1 wave, product decision PDC-02). The Security Engineer rates it critical for release: until it exists REQ-12 and REQ-17 cannot be tested, and a wrongful pause stops every auto-decline for every restaurant. The new charge status makes an unprotected order read more sensitive than today. They say it may exceed the 4-repo budget (assumption ASM-13); the Tech Lead can say where identity lives from the code, and has not looked at this yet.
- example: "ASM-15 (kill assumption, carried to grounding with the Tech Lead): a trusted caller identity and role (customer, restaurant staff, support, Operations), refused by default when missing or forged, can be added within the 4 repos and 1 wave, so REQ-12 and REQ-17 are testable. If false, the owner decides: cut the pause control from this wave, make it a config-only control outside the service, or raise the appetite. Source: Security Engineer, MAN-2696."
- recommendation: A — The job depends on REQ-12 and REQ-17, which are already in the PRD, so this is a feasibility fact for the Tech Lead, not new scope; the Security Engineer says it may fit and only the code settles it. B drops the only rollback lever for a risk not yet sized; C raises the appetite without a number.
- rests-on: tiffin-orders has no caller identity [observed: MAN-2696, tiffin-orders/app/routes.py as read by the Security Engineer]; whether identity fits the 4 repos and 1 wave [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Carry to grounding as a new kill assumption (assumption ASM-15): a trusted caller identity and role can be added within the 4 repos and 1 wave. Tech Lead checks it first. If false the owner decides, with what each adds, costs and defers: cut the pause control from this wave, make it a config-only control outside the service, or raise the appetite | The PRD keeps REQ-12 and REQ-17 as written; same treatment as assumption ASM-04, 06, 11, 13; the facts come from the code | A false answer after signing is a reshape; the pause control and customer privacy ship late or not at all in that case |
| **B** | Cut the pause control (capability CAP-05, requirement REQ-13, requirement REQ-14, REQ-17, message MSG-10, message MSG-11, message MSG-13) from this phase as Later; REQ-12 stays and identity is carried for it alone | Removes the pause-control risk from this release; smaller | Loses the rollback lever (REQ-13, Rollback): a bad limit cannot be paused; REQ-12 still needs identity |
| **C** | Bring identity in now at its stated cost: more work in tiffin-orders and tiffin-console to pass the caller, the budget reopened to the owner before the gate | No hidden risk; REQ-12 and REQ-17 become testable | Appetite raised above small with no sizing yet; the owner set the budget once (PDC-02) |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — carry caller identity to grounding as a new kill assumption ASM-15 with the Tech Lead: a trusted caller identity and role (customer, restaurant staff, support, Operations), refused by default when missing or forged, can be added within the 4 repos and 1 wave, so REQ-12 and REQ-17 are testable. If false the owner decides between cutting the pause control from this wave, making it a config-only control outside the service, or raising the appetite, with what each adds, costs and defers. Overlaps ASM-13 (tiffin-console must pass the caller), so the Tech Lead checks both in one reading of the code. Shown false when the Tech Lead finds no existing trusted layer that can set identity. Identity must exist before release. Provisional; the owner confirms in the decision packet (Product Lead on the owner's behalf, MAN-2700)
- answered-by: acting
- round: 3
- applies-to: 1

## Q10 — Readiness reached its round cap: how does candidate 1 go on? · round 5, 1 of 1

- question: How does candidate 1 go on?
- scenario: Candidate 1 (INIT-TIF-012) passes every row (R1 to R18, V1 to V6, H1) and prd_lint is clean, so the next step would be to draft a rival, but round 5 is the cap (max-rounds 5). The red team ran and named a rival that drops the Operations pause control (capability CAP-05, requirement REQ-13, requirement REQ-14, requirement REQ-17, assumption ASM-13, assumption ASM-15) and the fourth repo tiffin-restaurants (3 repos, 1 wave).
- example: Readiness is accepted at round 5 with candidate 1 handover yes and no failing rows; the red team's rival was considered and not drafted.
- recommendation: A — Nothing fails, and the open items (store, identity, console, baseline) are facts for grounding and Release & Ops, not for another candidate.
- rests-on: all rows PASS on docs/prd/INIT-TIF-012/1.md at commit 65ea2e1 [observed: docs/prd/INIT-TIF-012/1.md, prd_lint PASS]; the rival does the same job more cheaply [assumed]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept: promote candidate 1 | No row fails, so no risk is recorded; the rival is named, not drafted. Pro: ends the loop. | The cheaper 3-repo shape is never compared in a draft. |
| **B** | Extend once: draft the rival as candidate 2 | One more round within 3 repos and 1 wave. Pro: compares a shape without the pause control and the new trusted-identity need. | Another full loop for a candidate that already passes; the pause control is the only rollback lever. |
| **C** | Upstream: reshape the outline | Pro: fits if the budget or scope is wrong. | Throws away four rounds; no finding points at the outline. |
| **D** | Stop | Pro: ends the item. | Nothing is wrong enough to justify it. |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B
- answered-by: owner
- round: 5
- applies-to: 1

## Q11 — Readiness reached its extended cap: how does it go on? · round 6, 1 of 1

- question: How does INIT-TIF-012 go on from the cap?
- scenario: round 6 is the extension the owner granted at Q10 (no second one). Candidate 1 fails no row. Candidate 2 (the rival: config-only switch outside the service, 3 repos, 1 wave) fails row R6 (no contract for the service reading the switch), row R16 (no message to Operations), row V5 (cites candidate 1) and row H1 (assumption ASM-14 should kill the shape), and its decisions PDC-21 to PDC-25 are not yet made by the owner. The Security Engineer (MAN-2709) says the switch needs an alert outside the service after 30 minutes off, a restricted access group, a change record the changer cannot edit and a named owner. The Product Lead (MAN-2708) carries assumption ASM-13, assumption ASM-15 and assumption ASM-16 to grounding.
- example: "The owner promotes candidate 2; its failing rows R6, R16, V5 and H1 are accepted risks and the Security Engineer's conditions are carried into the PRD."
- recommendation: A — Candidate 1 passes every row and the rival's open items would need another round that has no extension left.
- rests-on: candidate 1 passes all rows [observed: docs/prd/INIT-TIF-012/1.md, prd_lint PASS]; the rival fails R6, R16, V5, H1 [observed: docs/prd/INIT-TIF-012/2.md]; Security conditions [declared: MAN-2709]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept: promote candidate 1, refuse the rival | No row fails, no risk accepted | The 3-repo shape is not built |
| **B** | Accept: promote candidate 2 with its failing rows as accepted risks | 3 repos, no new caller identity | R6, R16, V5, H1 become accepted risks; Security conditions to be folded at promote |
| **C** | Upstream: reshape the outline | Fits if the budget or scope is wrong | Throws away six rounds; no finding points at the outline |
| **D** | Stop | Ends the item | Nothing justifies it |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B
- answered-by: owner
- round: 6
- applies-to: 1, 2
