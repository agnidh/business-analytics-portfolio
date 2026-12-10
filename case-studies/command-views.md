# Sales dashboards by role

The Team lead, Seller and Manager dashboards each role in sales opens first thing every working day. Each page is the short list of questions that role asks every morning, one per section, answer first. A team lead sees whether the team will hit target and the stage where its funnel breaks. A seller sees what they will earn at each slab and what each slab needs today. A manager sees which team needs them and who can take more leads. Around them sit the BU1 command centre on live data, an intervention view that tells a team lead where to step in, and a unified view across the three business units. I designed them from calling leads myself, shadowing team leads and business heads, in-person time-and-motion studies on the sales floor and a research review of how sales dashboards are built and read.

`Status: Team lead, Seller and Manager dashboards live since December 2026 · BU1 command centre live since October 2026 · Intervention view experimental since December 2026 · Unified Sales view in preview` · `Users: business heads, managers, team leads, sellers, CBO` · `Stack: Python on Vercel, Postgres, Neon, HTML/JS, statsmodels`

![This month against the same days last month, then whether the pipeline is enough: what the team needs every working day at each stage, and where each seller's funnel breaks.](../assets/screens/team-view-month-compare.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The [sales dashboards](sales-dashboards.md) for each business unit were built as one long table: every seller a row, dozens of columns, flags further down. A business head could find anything in them, given time. A team lead at the start of the day could not quickly see which sellers were behind pace, which customers were waiting, or whether today's commitments covered what the team still needed.

Each unit had also grown its own language. BU1 counted targets in bookings, BU2 and BU3 in revenue. Conversion appeared under half a dozen names, and three different scales decided whether a seller was "on track". The CBO signed in to several sites and reconciled them in their head. Leadership said the three units were running like three separate companies. Managers read every WhatsApp chat to find where to step in.

## The design idea: one question per section, answer first

Every role starts the day with a handful of questions in a fixed order, so each page is that list. The question is the section title, the answer is the first thing under it, and the detail sits one click below. A team lead does not scan a table for the problem: the page names the stage furthest below its threshold, "Funnel breaks at" that stage. Numbers open the leads behind them, so the answer can be checked and acted on in the same place.

## What it does

### Team lead: will we hit target, and where does the funnel break?

- **Where are leads dropping?** The funnel drawn as a funnel, each step coloured against company thresholds, with "Funnel breaks at" naming the weakest stage. The last seven days run day by day and open to sellers.
- **Will we hit target?** Done, should-be-today, target and "will reach" on one pace bar. "Will reach" projects each stage from open leads and recent pace, using how leads at that stage booked by month end in earlier months; the weakest stage decides. Below it, what each stage needs every working day, with the new-lead need capped at what a seller of that tenure gets on a good day, so the rest has to come from the pipeline.
- **Are commits in line?** Commits due today, commits spilled over, booked today, and bookings day by day against the daily need, each opening its deals.
- **What else is wrong?** The top five problems beyond the funnel, each against a stated benchmark: customers waiting over a day, live rule breaks, overloaded sellers, a slow first call or itinerary, or a first quote priced well above what customers in that destination book.
- **Who is responsive, and who is busy?** Productive time against an eight-hour day, and reply and callback times as P75s, on the [BU2 productivity dashboard](productivity-view.md)'s definitions.

### Seller and Manager: what do I earn, and who needs me?

- **Seller**: what I earn now and at 100, 120 and 150% of target, with the bookings and stage counts needed per working day for each; who is waiting for my reply, with a link straight into the chat; where I lose leads.
- **Manager**: which team needs me, whether each destination will hit target, and who can take more leads today, from free task slots.
- **Where to act**: each kind of problem mapped to the tool where it is fixed, from the CRM and DoubleTick to Seller Config and the review tools.

### BU1 command centre: one screen per role on live data

- **Scoped views**: Manager, Team lead or Seller. Each person is locked to their own view; business heads and leadership can pick anyone.
- **Today's plan**: per team lead and seller, booked today coloured against this morning's required run rate, commits for today and still live, and whether the plan is in sync: met, on track, covered by today's commitments, at risk, or no pipeline.
- **Flags and SLA breaches**: the month's rule breaks (a call task closed with no call, overdue in New or Sent, sent without a PDF, Commit with too few PDFs) and the live worklist, each opening its sellers, then their leads.
- **Incentive ladders**: for each team lead, the bookings still needed per day for each team incentive tier; for each seller, what the coming slab needs.
- **Leaderboard**: live seller boards, and a team lead score built from pace, input habits against destination peers, and the share of the team on pace.
- **Business head deep dives**: every metric across periods, each opening a deep dive that blames only what a seller controls (attendance, handling, discount, component mix) and lists the smallest set of sellers who hold most of the gap. Gemini suggests actions; any line with a number not in the data is dropped.

### Intervention view: where a lead needs a team lead

- **Tickets and issues**: serious cases become tickets with one owner and a deadline: a service problem, a customer waiting a day, price push-back from a likely booker, a likely booker gone quiet, an itinerary promised after a call and never sent. The same signals without a deadline are issues, which close when the lead moves on.
- **Limits from our own history**: reply, itinerary and no-contact limits set from what usually happens, and the operations team's split between tickets and escalations.
- **Booking chance**: a logistic regression scores every open lead for its chance of booking within thirty days; the page shows its ranking, its calibration by tenth and the factors that move it.
- **Destination change pilot**: a customer who wants a destination the team does not sell becomes a ticket in the receiving team's queue.
- **Privacy by design**: first name and initial only, no phone numbers, no message text.

### Unified Sales view: one product for three business units

- **Five pages**: Business head, Manager, Team lead, Seller and Leaderboard, across all seven destinations, under one filter bar (day, week or month, compared with up to four earlier periods, by tenure).
- **Worklist first** for managers and team leads: commits due today, hot prospects, new leads waiting, late itineraries, then the tables.
- **A fair leaderboard**: tenure leagues, a winners band instead of a podium, conversion sorted by a conservative lower bound so a lucky small base cannot top it, and input measures kept off public ranking.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-manager-teams.jpg"><img src="../assets/screens/team-view-manager-teams.jpg" alt="A manager's first question: which team needs me. Every team lead's funnel against the thresholds, and whether the destination will hit target."></a><br><sub>A manager's first question: which team needs me. Every team lead's funnel against the thresholds, and whether the destination will hit target.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/team-view-will-we-hit-target.jpg"><img src="../assets/screens/team-view-will-we-hit-target.jpg" alt="Will the team hit target: the pace bar, what the team needs from each stage every working day, and where each seller's funnel breaks."></a><br><sub>Will the team hit target: the pace bar, what the team needs from each stage every working day, and where each seller's funnel breaks.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-who-has-time.jpg"><img src="../assets/screens/team-view-who-has-time.jpg" alt="Who can take more leads today: free task slots by team, one team opened to its sellers, with customers waiting and productive time beside them."></a><br><sub>Who can take more leads today: free task slots by team, one team opened to its sellers, with customers waiting and productive time beside them.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/team-view-who-has-time-clock.jpg"><img src="../assets/screens/team-view-who-has-time-clock.jpg" alt="Who can take more leads today, worked out from each seller's own task load, with one seller's day opened as a clock."></a><br><sub>Who can take more leads today, worked out from each seller's own task load, with one seller's day opened as a clock.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-where-to-act.jpg"><img src="../assets/screens/team-view-where-to-act.jpg" alt="Where to act: each kind of problem mapped to the place it is fixed."></a><br><sub>Where to act: each kind of problem mapped to the place it is fixed.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/team-view-seller-page.jpg"><img src="../assets/screens/team-view-seller-page.jpg" alt="The seller page: what I earn now and at each step up, and what it takes every working day to get there."></a><br><sub>The seller page: what I earn now and at each step up, and what it takes every working day to get there.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/intervention-tickets-team-lead.jpg"><img src="../assets/screens/intervention-tickets-team-lead.jpg" alt="Tickets filtered to one team lead: open, taken, past the deadline and done, where the time limits come from, and what each kind of ticket asks the owner to do."></a><br><sub>Tickets filtered to one team lead: open, taken, past the deadline and done, where the time limits come from, and what each kind of ticket asks the owner to do.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/intervention-issues.jpg"><img src="../assets/screens/intervention-issues.jpg" alt="Issues without a deadline for the team lead's plan, by reason and by team, for one destination."></a><br><sub>Issues without a deadline for the team lead's plan, by reason and by team, for one destination.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/intervention-customer-asks-open.jpg"><img src="../assets/screens/intervention-customer-asks-open.jpg" alt="What customers ask, sorted into the categories Ops uses, with one category opened to its subcategories and an honest check on the sorting."></a><br><sub>What customers ask, sorted into the categories Ops uses, with one category opened to its subcategories and an honest check on the sorting.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/intervention-destination-change.jpg"><img src="../assets/screens/intervention-destination-change.jpg" alt="Raising a destination change on screen, not submitted, with the receiving destinations' queue below."></a><br><sub>Raising a destination change on screen, not submitted, with the receiving destinations' queue below.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/unified-manager-worklist-leads.jpg"><img src="../assets/screens/unified-manager-worklist-leads.jpg" alt="A manager clicks a worklist number and sees the leads behind it, seller by seller."></a><br><sub>A manager clicks a worklist number and sees the leads behind it, seller by seller.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/unified-team-lead-tenure.jpg"><img src="../assets/screens/unified-team-lead-tenure.jpg" alt="The team lead page filtered to tenured sellers: worklist, month standings and the filter bar shared by every page."></a><br><sub>The team lead page filtered to tenured sellers: worklist, month standings and the filter bar shared by every page.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/unified-business-head.jpg"><img src="../assets/screens/unified-business-head.jpg" alt="The unified sales view for a business head: every business unit and destination against target on one page."></a><br><sub>The unified sales view for a business head: every business unit and destination against target on one page.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/unified-leaderboard.jpg"><img src="../assets/screens/unified-leaderboard.jpg" alt="A leaderboard in tenure leagues, so a new seller is ranked against other new sellers."></a><br><sub>A leaderboard in tenure leagues, so a new seller is ranked against other new sellers.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-manager.jpg"><img src="../assets/screens/bu1-view-manager.jpg" alt="Manager tab: the month's flags as boxes, then team leads worst to best with where each stands against target, today's plan with Plan in sync, and incentive."></a><br><sub>Manager tab: the month's flags as boxes, then team leads worst to best with where each stands against target, today's plan with Plan in sync, and incentive.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-commit-popup.jpg"><img src="../assets/screens/bu1-view-commit-popup.jpg" alt="The commit pop-up: every lead in Commit today with its window, seller, team lead and status now."></a><br><sub>The commit pop-up: every lead in Commit today with its window, seller, team lead and status now.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-overdue.jpg"><img src="../assets/screens/bu1-view-overdue.jpg" alt="The Overdue in Sent flag opened to the sellers behind it, each count opening that seller's leads."></a><br><sub>The Overdue in Sent flag opened to the sellers behind it, each count opening that seller's leads.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-team-lead.jpg"><img src="../assets/screens/bu1-view-team-lead.jpg" alt="Team lead tab: pick a team lead and see their flags and every seller's target, pace, commit, Plan in sync and incentive."></a><br><sub>Team lead tab: pick a team lead and see their flags and every seller's target, pace, commit, Plan in sync and incentive.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-seller.jpg"><img src="../assets/screens/bu1-view-seller.jpg" alt="Seller tab: where I stand against target, my incentive slabs with what each still needs, and my input metrics against their thresholds."></a><br><sub>Seller tab: where I stand against target, my incentive slabs with what each still needs, and my input metrics against their thresholds.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-leaderboard.jpg"><img src="../assets/screens/bu1-view-leaderboard.jpg" alt="Leaderboard: team leads scored on target against achievement, input habits and the share of sellers on pace, with title holders below."></a><br><sub>Leaderboard: team leads scored on target against achievement, input habits and the share of sellers on pace, with title holders below.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-month-on-month.jpg"><img src="../assets/screens/bu1-view-month-on-month.jpg" alt="Seller performance month on month for business heads: each seller's stage over past months, who is moving this month and what it takes to stay out of the performance plan."></a><br><sub>Seller performance month on month for business heads: each seller's stage over past months, who is moving this month and what it takes to stay out of the performance plan.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Same engines as the dashboards**: the CRM's stage and task logs, the itinerary builder, Ozonetel and Callyzer call logs, DoubleTick, the monthly roster and targets, and the canonical bookings table.
- **Live where it matters**: the BU1 view runs live through today. A quarter-hourly cron saves the business head's period windows and the last ten days into our own store, so pages open in seconds.
- **Baked and checked**: the role dashboards and the Unified preview are baked from each unit's own engine, then a script opens every page, pop-up and filter combination looking for blank or broken cells.
- **Scoped on the server**: lead-level detail outside a person's scope is removed before it leaves the server, while the numbers stay for the leaderboard. Tickets and destination changes write only to our own store, never the company database.
- **Pace in working days**: Monday to Saturday minus company holidays; required run rate is what is still needed divided by working days left. Funnel rates compare leads at the same age.
- **Capacity from tasks**: a seller's good day is their own P75 of tasks completed over four weeks; free slots divided by the tasks a new lead brings in its first two days gives the leads they can take.

## Hard parts

**Two honest bases on one page.** The first BU1 view summed the roster's sellers, while the Leadership view counted every booking in the destination, so a manager saw two "booked" numbers for one country. Both were right. I put country totals on the Leadership basis, kept team rows on the roster, and added a line for bookings made outside these teams. When a "booked today" cell later disagreed with the day-by-day table, I traced it to one deal first: a CRM confirmation never sold in the itinerary builder. The fix went into the counting rule for every dashboard.

**Three business units, three vocabularies.** For the unified view I listed every metric with more than one name and every name with more than one definition: conversion on six bases, three tag scales, talk time measured two ways, two different customisation SLAs. Some of these are management decisions, not code, so I wrote them up for the CBO rather than quietly picking one.

**Colour that reacts to chance.** The first preview coloured any cell that moved past a small fixed threshold. A seller with a few bookings a month swings further than that by chance alone, so most of the colour was noise. After a research review of CRM vendors, dashboard design and field experiments on sales rankings, a count is now coloured only when the change is bigger than chance (about two standard errors), small bases are greyed out, and target achievement is coloured by working-day pace.

**A model that does not oversell itself.** I used only features known on the snapshot day, trained on earlier weeks, tested on later ones it never saw, and checked calibration as well as ranking. Then I tested each ticket reason against bookings among leads of similar booking chance. Customers left waiting showed no booking difference, so those tickets are framed as a service rule, not a sales lever. A likely booker gone quiet did go with fewer bookings, so that ticket says the call is worth making. I checked the message categories against a hand read and present them as pointers to the chat rather than counts.

## How it evolved

- **October 2026**: my design for a BU1 command screen put on live data inside the BU1 dashboard, then live through today with Leadership-basis country totals, a leaderboard, the seller incentive engine and scoped access for BU1 sellers, team leads and managers.
- **November 2026**: per-metric deep dives and Gemini-suggested actions for the business head; the Team lead and Manager tabs rebuilt on the business head's own "Sales view" design over several rounds of their feedback.
- **November 2026**: the Unified Sales view across all three units, after leadership's point about three separate companies; four rounds in a week took it to a static preview site.
- **December 2026**: a research review of the Unified view, changes in three waves graded by their evidence, and the first wave built.
- **December 2026**: the Team lead, Seller and Manager dashboards for a business review, reconciling the BU1 view's breaches and the BU2 view's productivity. Five review rounds in two days cut them from advice to the issues themselves, top five first.
- **December 2026**: the Intervention view, built after a virtual time-and-motion study, so managers stop reading every chat to find where to step in.

## My role

I scoped each view with the person who asked for it (the BU1 business head, the CBO, the managers), built the data layer and the pages, and checked every number against the dashboard it had to match, seller by seller where the bases differed. I ran the feedback rounds, wrote down the decisions that belonged to management instead of making them silently, and kept access and rosters in step at each monthly rollover.
