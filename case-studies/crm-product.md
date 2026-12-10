# In-house sales CRM: from my mockups to a live CRM

The CRM every seller, team lead and manager now works in. I designed its first screens, shaped its rules so the right selling behaviour is the only path through it, rolled it out to the sales team and moved our dashboards onto it. Tech built and runs it.

`Status: Live for every destination since September 2026; first mockups June 2026` · `Users: sellers, team leads, managers, business heads; CBO, tech and product teams for the design` · `Stack: tech's CRM inside the itinerary builder on Postgres, with the Ozonetel cloud dialer and DoubleTick; my mockups in HTML and JavaScript, analysis in SQL and Python`

![Design direction A: one prioritised call list, missed calls first, then overdue, due now and later today](../assets/screens/crm-mockup-call-list.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Until mid 2026 a seller's day ran across tools that did not talk to each other: leads and call tasks in a bought CRM, itineraries in the itinerary builder, calls from personal phones, chats on personal WhatsApp. No single screen told a seller whom to call next, and the calls themselves happened outside the system. The CRM recorded that a task was closed, not that a call was made.

Our sales dashboards caught the damage after the fact, as flags: a call task closed with no call behind it, a lead marked Itinerary Sent with no itinerary, a lead moved to Customisation after a single PDF, a lead closed as "no response" after too few tries, a lead sitting in a stage with no next task. Every morning, team leads chased those flags seller by seller.

## The design idea: make the right behaviour the only path

A flag measures behaviour after it has gone wrong. A CRM can stop it happening. So the rules I designed for the new CRM turn each flag into a gate. When the CRM restricts the behaviour, the flag falls to zero and stops needing a team lead's attention, and the dashboards can watch outcomes instead of policing process.

| Flag on the dashboards | Rule in the CRM |
| --- | --- |
| Call task closed with no call | A task completes only when a dialer call or a WhatsApp exchange exists for that lead in the task's window |
| Itinerary Sent with no itinerary | A lead reaches Itinerary Sent only with an itinerary; sending the PDF moves it there by itself |
| Customisation after one PDF | The second itinerary moves the lead to Customisation |
| Closed as "no response" too soon | "No response" unlocks only after a set number of real dialer attempts at that stage; the last try closes the lead and sends the customer a WhatsApp |
| Lead with no next task | A morning job creates the day's tasks, in the hour when sellers dial least and customers still answer |
| A time the customer gave, forgotten | A time given on a call or in chat becomes a task at that time |
| Missed first call left alone | A redial within minutes, or a redial task |
| Itinerary built on a lost lead | The builder blocks a PDF on a lost lead |

Each rule went into the business heads' specification with the size of the problem it removes, measured from the CRM's own data. The CBO approved the set that went to the product team.

## What it does

### The first screens

In June 2026, with Claude's help, I made the first mockups for a dialer inside the itinerary builder: the Seller Workbench, a clickable page for one seller's day, in three directions (a prioritised call list, a stage board and a day planner). I sent them to the CBO on 25 June, to the tech lead as the first cut in July, and to a business head. They became the seed of the CRM.

The decisions in them:

- **The home screen is a list of calls, not of deals.** A seller's day is a run of calls, so the first screen answers "who do I call now?", ranked by when each task is due.
- **The customer who calls us comes first.** A missed inbound call outranks every task.
- **Calls start from the task.** Call now dials through the company dialer and opens the outcome form, so every outcome is logged against a real call.
- **The outcome sets the next step.** No response schedules the next attempt; a callback becomes a task at the customer's time; a completed call moves the lead forward.
- **A promise to a customer looks different from a system task.** Callbacks carry their own badge and their own count.
- **Everything for the call sits on the task.** Trip facts, notes, history and past call transcripts open in one drawer, so nobody switches tools before dialling.

The built CRM kept the core of it: the task as the unit of work, the three outcomes, calling from the task, a numbered call cadence that closes a lead after its last no-response, system-made stage moves after a call, and the day planner.

### Testing it before sellers did

- **The dialer in a browser tab**: eight everyday cases (switching leads, closing tabs, idling, refreshing, a second tab, a restart) written as test cases before tech built the page, so every build was checked against the same list.
- **The first build against the mockup**: before the August dialer pilot, the gaps in order of harm: logging a call didn't move the lead, notes and history were missing, and the list was flat instead of a priority queue.
- **The prototype review**: a ranked set of recommendations set against the summer's stage, task and call records, each with its impact as a share of leads. It produced the gates above, a short lost-reason list agreed with the CBO, and passport validity as a field before a lead moves on rather than a lost reason after the work is done.
- **Seller training**: what sellers hit in training went to tech as one list, and what managers needed as another.

### Rollout and adoption

I ran the rollout. Maldives and New Zealand, the two destinations that had piloted the cloud dialer, moved first on 7 September with their history migrated; every other destination followed by mid-September, and Japan started on it at launch. The CRM was tied to WhatsApp: a "no response" logged in the CRM sends the customer a message from the seller, and chats started from the CRM belong to the lead's owner. Adoption is measured on the [adoption dashboard](channel-adoption.md), from the company down to the seller holding the gap.

### Dashboards moved onto it

- **A map before the switch**: every table the new CRM writes, set against what the dashboards read, metric by metric: works as is, needs a rewrite, or needs one change from tech.
- **One clear ask per gap**: revenue, margin and incentives looked blocked on new deals. Tracing it showed the prices flowed and only the pointer to the sold itinerary was empty, so the ask to tech was one line, fixed within a week.
- **No double counting across two CRMs**: the old system for the past, the new one from each destination's cutover, deduplicated on the deal.
- **The CRM's live state on the dashboards**: from October the daily plan's commitments and hot prospects come from the CRM, and every flag goes to the lead's current owner.
- **Closed means closed**: when the old stage log still shows a lead the CRM has closed, the dashboards follow the CRM; ghost copies from a sync are filtered out everywhere.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-stage-board.jpg"><img src="../assets/screens/crm-mockup-stage-board.jpg" alt="Design direction B: the same tasks as a stage board, with value in play per stage"></a><br><sub>Design direction B: the same tasks as a stage board, with value in play per stage</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-day-planner.jpg"><img src="../assets/screens/crm-mockup-day-planner.jpg" alt="Design direction C: a day planner with a live 'now' line"></a><br><sub>Design direction C: a day planner with a live 'now' line</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-task-drawer.jpg"><img src="../assets/screens/crm-mockup-task-drawer.jpg" alt="A task opened: trip details, notes, task history, past call transcripts and one-click calling through the dialer"></a><br><sub>A task opened: trip details, notes, task history, past call transcripts and one-click calling through the dialer</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-log-outcome.jpg"><img src="../assets/screens/crm-mockup-log-outcome.jpg" alt="Logging a call outcome, so the next task and stage follow from what happened on the call"></a><br><sub>Logging a call outcome, so the next task and stage follow from what happened on the call</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Pipeline.** New, Create Itinerary, Itinerary Sent, Customisation, Hot Potential, Commitment, then partial and full payment, or Lost. Each early stage has its own run of call tasks, and lost reasons appear only at the stages where they make sense.
- **Who moves what.** The system makes the moves that follow a call, a PDF or a payment; sellers make the judgement moves further down the funnel.
- **Calls and chats.** Calls go through the Ozonetel dialer, recorded and transcribed. Chats go through DoubleTick on company numbers, with events flowing both ways between the CRM and DoubleTick.
- **Definitions.** A booking is a deal that reaches the partial-payment stage. A connected call lasts 30 seconds or more, as on the dashboards. PDFs made minutes apart count as one.
- **Read only.** The dashboards read the CRM through read-only logins and never write to it.

## Hard parts

- **Automatic labels that hide a person.** "No response (automatic)" looks like the system's doing, but it fires the moment a seller closes the last call task as no response. Read as a seller's action, it showed sellers running out the cadence, which is what the no-response gate now stops.
- **Who owns the lead.** A reassignment shows in the CRM's event log at once but in the stage log only at the next stage move. Flags follow the event log, so a lead moved to another seller stops counting against the first one immediately.
- **Two systems, one lead.** After cutover, a lead closed in the new CRM was reopened in the old one and sat on a seller's list for weeks. The rule now: when the two disagree about a lead the new CRM has closed, it is closed.
- **A spec people can present from.** The business heads needed something to take into a review, so every rule became a few words, the problem it removes and one number for its size. A rule that would have blocked ending a call without a next call time became a prompt, because the customer may be the one ending the call.

## How it evolved

- **June 2026**: the Seller Workbench mockups in three directions, sent to the CBO; the dialer's login tested in everyday browser cases.
- **July 2026**: mockups and test cases to the tech lead as the first cut, and to a business head.
- **August 2026**: the first call-list page checked against the mockup before the dialer pilot; tech's prototype reviewed with ranked recommendations; the lost-reason list cut down with the CBO.
- **September 2026**: Maldives and New Zealand on the new CRM on 7 September, every destination by mid-month; the dashboards' gap map, the asks to tech and the no-response hook to WhatsApp.
- **October 2026**: Japan on the CRM; the daily plan on the CRM's live state; flags credited to the current owner; sync duplicates filtered out of every dashboard.
- **November 2026**: the flag-to-gate rules written into the business heads' specification with a data point behind each, lost reasons by stage, and the CBO's approval of the set handed to product.

## My role

Tech built and runs the CRM. I made its first screens, designed the rules that turn the dashboards' flags into gates, tested every build against real sales data before sellers saw it, rolled it out to the sales team, measured its adoption, and moved our dashboards onto it without double counting.
