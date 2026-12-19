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
