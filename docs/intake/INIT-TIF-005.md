---
contract-version: 3
skill: triage-item
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/tiffin-meta
intake-digest: sha256:953b87182f95a4636f700f10b47e028820767aecfcc01d1d3b8e42b021bdbe91
context-check: complete
role: product-manager
lane: ops
act: triage
actor: claude-code
actor-type: agent
on-behalf-of: mandate
contributors: none
model: claude-sonnet-5-5
---

## intake

**Title:** Every new order gets a clear yes or no quickly
**Labels:** kind/initiative

Intake from the support lead: Customers place an order and then wait without knowing whether the restaurant will make
it. Some restaurants answer late and some never answer, and the customer finds out only when they call us. Today a new
order shows on the restaurant's tablet and someone there accepts or rejects it. When nobody does, my team spots it in
the console and phones the restaurant. At dinner time we can't keep up. We want every order to get a clear yes or no
quickly.

Intent: a customer knows soon after ordering whether their food is coming, at dinner time too.

In scope: getting an answer for every new order; what happens when the restaurant doesn't answer; what the customer is
told while waiting and once there is an answer; support stepping in from the console.

Out of scope: payments and refunds; choosing or assigning a courier; menus and prices; ratings; anything after the
restaurant starts cooking.

Business goal: by year end, under 0.5% of orders are still unanswered 10 minutes after they were placed (2% today),
and under 1 in 100 orders brings a support contact about an order nobody answered (2.5 today). Contribution stays at
Rs 25 or more per order.

Appetite: 4 weeks. This is worth four weeks of the team's time and no more; if it needs more, cut scope, never the
goal.

Answer window: the restaurant has 8 minutes to accept or reject (partner agreement P2). By 10 minutes after it was
placed, every order has a final answer, given by the restaurant, by support or by Tiffin cancelling it. The
10-minute number is how we count unanswered orders.

<!-- prayog-board: INIT-TIF-005 -->

## context

### objective

Tiffin's goal this year is reliability: every order gets an answer and arrives as promised, while contribution
stays at Rs 25 or more per order. (source: 03-goals-and-numbers.md)

### actors

- Customers: about 60,000 order at least once a month; they need to know quickly whether their food is coming and
  when, and fear paying and then waiting with no answer. (source: 01-who-we-are.md)
- Restaurant partners: about 300 active, mostly single-outlet; about 40 large partners make a third of all orders. They
  need simple tools on a tablet and fairness when things go wrong, and fear being blamed or penalised for things
  outside their control. (source: 01-who-we-are.md)
- Restaurant staff who accept or reject a new order on the tablet. (source: the ask) The person at the restaurant who
  answers is often also cooking or serving at peak.
- Support team: 25 people, 8 on shift at dinner, working in the console, by phone and by chat. (source:
  01-who-we-are.md, 04-how-we-operate.md)
- Partner team: 6 people; tells restaurants about changes and phones the 40 largest partners. (source:
  01-who-we-are.md, 04-how-we-operate.md)
- Operations team: 4 people, one on call during opening hours; changing a setting in production is their job.
  (source: 01-who-we-are.md, 04-how-we-operate.md)
- Couriers: 350 to 450 on shift at dinner; they fear waiting at restaurants for food that is not ready. Assigning them
  is out of scope; they are named because an order's answer decides whether a pickup happens. (source:
  01-who-we-are.md)
- The payment provider takes the customer's payment, outside Tiffin's own services. (source: 02-how-we-make-money.md)

### facts

- Tiffin carries about 4,000 orders a day. (source: 01-who-we-are.md)
- About 2% of orders are still unanswered 10 minutes after they were placed, about 80 orders a day, mostly at dinner;
  the target is under 0.5% by year end. (source: 03-goals-and-numbers.md)
- About 2.5 in every 100 orders bring a support contact about an order nobody answered, 28% of all support contacts
  (support's tally, last quarter); the target is under 1 per 100 by year end. (source: 03-goals-and-numbers.md)
- Support contacts are about 9 per 100 orders; the target is 6 per 100 by year end. (source: 03-goals-and-numbers.md)
- The restaurant accept rate is 94%; the target is 96% by year end. (source: 03-goals-and-numbers.md)
- The median time for a restaurant to accept is 2.5 minutes; the target is 2 minutes by year end. (source:
  03-goals-and-numbers.md)
- The largest single reason customers contact support is "where is my order". (source: 04-how-we-operate.md)
- Opening hours are 11:00 to 23:30 every day; the lunch peak is 12:30 to 14:30; the dinner peak is 19:30 to 22:30,
  with about 55% of all orders. (source: 04-how-we-operate.md)
- The customer is charged when the restaurant accepts. Before that nothing is charged or held, and a declined or
  unanswered order costs the customer nothing. (source: 02-how-we-make-money.md)
- Revenue is about Rs 100 per average order and contribution about Rs 33; support costs about Rs 6 and refunds and
  goodwill about Rs 8 per average order. (source: 02-how-we-make-money.md)
- Reliability gets most of engineering's capacity this year. (source: 03-goals-and-numbers.md)
- Tiffin's year runs from April to March, so "year end" in its targets is 31 March 2027. (source:
  03-goals-and-numbers.md)

### policies

- An order is a request until the restaurant accepts it. (source: legal/customer-terms.md C1)
- The customer is charged on acceptance; nothing is charged or held before; a declined or never-accepted order costs
  nothing. (source: legal/customer-terms.md C2)
- We show the order's status (waiting, accepted, declined, on the way, delivered); each status is true when we show
  it; we do not promise a delivery time we cannot keep. (source: legal/customer-terms.md C3)
- Customers can contact support from the app by chat or phone during opening hours. (source:
  legal/customer-terms.md C5)
- The partner accepts or rejects each order within 8 minutes of receiving it during its opening hours. (source:
  legal/partner-agreement.md P2)
- Tiffin may cancel an order the partner has not answered within a reasonable time. No penalty for a first unanswered
  order in a calendar week; repeated unanswered orders may lead to a review of the listing. (source:
  legal/partner-agreement.md P3)
- Tiffin gives the partner 14 days' written notice before changing how orders reach the partner or how the partner
  must handle them. (source: legal/partner-agreement.md P4)
- Restaurants are told of changes by an announcement in the partner app plus an email; the partner team also phones
  the 40 largest partners. (source: 04-how-we-operate.md)
- The order record keeps its status and the reasons for any change of status; order records are kept 3 years. (source:
  legal/privacy-notice.md R1, R3)
- No marketing message without the customer's consent. (source: legal/privacy-notice.md R6)
- The CEO decides anything that changes a promise to customers, restaurants or couriers; legal counsel decides what
  Tiffin may promise; the Head of Operations decides on production and releases. (source: 05-who-decides.md)
- A message telling the customer about their order's answer is a service message, not marketing.

### glossary

- Order: a customer's request to a restaurant, a request until the restaurant accepts it. (source:
  legal/customer-terms.md C1)
- Waiting, accepted, declined: the order statuses before cooking, as the customer terms list them. (source:
  legal/customer-terms.md C3)
- Unanswered order: an order with no final answer; the number we watch counts one still unanswered 10 minutes after
  it was placed. (source: 03-goals-and-numbers.md)
- Answer: the restaurant's accept or reject of an order. A final answer is an accept, a reject, or Tiffin cancelling
  the order.
- Console: the tool support works orders in. (source: 04-how-we-operate.md, the ask)
- Tablet: the partner tablet or app on which orders reach the restaurant. (source: legal/partner-agreement.md P1)
- Accept rate: the share of orders restaurants accept. (the figure: source:
  03-goals-and-numbers.md)
- Dinner peak: 19:30 to 22:30. (source: 04-how-we-operate.md)
- Year end: 31 March 2027, the end of Tiffin's year, which runs from April to March. (source:
  03-goals-and-numbers.md)
- Contribution: what Tiffin keeps per order after delivery pay, payment fees, refunds and support. (source:
  02-how-we-make-money.md)

## context-check

| part | status |
|---|---|
| objective | given |
| actors | given |
| facts | given |
| policies | given |
| glossary | given |
