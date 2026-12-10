# Sales dashboards by role

The dashboards each role in sales opens first thing every working day. A team lead sees whether the team will hit target and the stage where its funnel breaks. A seller sees what they will earn at each slab and what each slab needs today. A manager sees which team needs them and who can take more leads. Around them sit the BU1 command centre on live data, tickets that tell a team lead where to step in, and a unified dashboard across the three business units. They were designed from calling leads myself, shadowing team leads and business heads in each unit, time-and-motion studies on the sales floor and a research review of how sales dashboards are built and read.

`Status: Team lead, Seller and Manager dashboards live since December 2026 · BU1 command centre live since October 2026 · Intervention view experimental since December 2026 · Unified Sales view in preview · Master view folded into the Leadership view` · `Users: business heads, managers, team leads, sellers, CBO` · `Stack: Python on Vercel, Postgres, Neon, HTML/JS, statsmodels`

![A team lead's morning: will the team hit target, where the funnel breaks against company thresholds, and every seller's stage rates, first-call and itinerary times.](../assets/screens/team-view-funnel.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The [sales dashboards](sales-dashboards.md) for each business unit (BU1 / BU2 / BU3, grouped by destination) were built as one long table: every seller as a row, dozens of columns, flags in a deep dive further down. A business head could find anything in them, given time. A team lead at the start of the working day could not quickly see which of their sellers was behind pace, which customers were waiting, or whether today's commitments would cover what the team still needed.

Each unit had grown its own version. BU1 counted targets in bookings; BU2 and BU3 counted revenue. Conversion appeared under half a dozen names on different bases, and three different scales decided whether a seller was "on track". The CBO had to sign in to several sites and reconcile them in their head. Managers read every WhatsApp chat to find where to step in.

The asks came from several directions. I drew a command screen for BU1 and put it on live data for the business heads; the BU1 business head later sent their own redesign of its manager screens. The CBO wanted one view instead of several sign-ins, and later asked for the breaches view and the productivity view to be reconciled into one. Leadership pointed out that the three units were running like three separate companies. Managers wanted to stop reading chats. Each dashboard below answers one of those asks, and each changed how I built the next.

## What it does

### Team lead, Seller and Manager dashboards: one question per section, answer first

- **Three dashboards**: Team lead, Seller and Manager, each a list of the questions that role asks every morning, answered in order. They reconcile the BU1 command centre (rule breaks) and the [BU2 productivity dashboard](productivity-view.md) (reply speed and productive time) into one page per role, for every business unit.
- **Where are leads dropping?**: the funnel drawn as a funnel, each step coloured against company thresholds, and "Funnel breaks at" naming the stage furthest below its threshold. Last seven days day by day, expandable to sellers.
- **How does this month compare?**: yesterday, month to date and the same days last month for new leads, Sent, Customisation, Commit, bookings and revenue.
- **Will we hit target?**: done, should-be-today, target and "will reach" on one pace bar. "Will reach" projects each stage from open leads and the recent pace, using how leads at that stage actually booked by month end in earlier months; the weakest stage decides. Below it, what is needed every working day at each stage. The new-lead need is capped at what a seller of that tenure gets on a good day, so the rest has to come from leads already in the pipeline.
- **Are commits in line?**: needed per day, commits due today, commits spilled over, booked today, and bookings day by day against the daily need. Every number clicks through to its deals, with whether each booking came from a commit.
- **What else is wrong?**: the top five problems beyond the funnel, each against a stated benchmark (customers waiting over a day, live rule breaks, sellers overloaded, slow first call, slow itinerary, reach, and a first quote priced well above what customers in that destination book). Each clicks through team lead, seller, lead.
- **Seller productivity and response time**: productive time against an eight-hour day (talk, itinerary building, chat), WhatsApp reply and missed-call callback times as P75s against a half-hour threshold, and chats left unanswered for a day.
- **Seller page**: what I earn now and at 100, 120 and 150% of target, with the bookings and stage counts needed per working day for each; my month against last month; who is waiting for my reply (all, over an hour, over a day), each with an "Open in DoubleTick" link; where I lose leads.
- **Manager page**: which team needs me; will each destination hit target; who can take more leads today, from free task slots.
- **Where to act**: a pop-up mapping each kind of problem to the place it is fixed (the CRM, DoubleTick, this view, Seller Config, Ask Dory, the supply and hotel views, or the weekly review tools).
- **Date filter**: today, yesterday or month to date. A section menu follows the scroll.

### BU1 command centre: one screen per role on live data

- **View as**: Manager, Team lead or Seller, with a name box that filters as you type. Sellers, team leads and managers are locked to their own view; business heads and leadership can pick anyone.
- **Manager and Team lead tabs (the Sales view)**: one table per team lead or seller with sections for Revenue, Where I stand (target, booked, pace, tag), Today's plan (booked today, Commit for today, Commit still live, required run rate, "Plan in sync" status) and Incentive (current earning, next slab, potential earning, discount or land margin against its threshold).
- **Plan in sync**: Met, On track (run rate covers what is still needed per day), In sync (run rate plus today's commitments covers it), At risk, or No pipeline.
- **Booked today**: coloured against this morning's required run rate, from dark red at zero to bright green above it.
- **Flags this month**: a strip of boxes (call task closed with no call made, overdue in New, itinerary sent without a PDF, more than one PDF still in Sent, overdue in Sent, Commit with too few PDFs). Each opens its sellers, then their leads.
- **Commit pop-up**: the leads in Commit with a column for today's commit, spillover or working-hour commit, then hot prospects by team lead and seller. A seller with no Commit but live hot prospects gets a red box that opens them.
- **Input metrics**: average leads per seller per day, first response time and itinerary creation time (each as a P75, the time within which three in four cases are done), funnel steps and discount or margin, each against its threshold.
- **SLA breaches** (broken service-level rules): the live worklist with the same rules as the BU1 dashboard (new lead pending too long, itinerary not created in time, sent without a PDF, customisation or Commit running too long, hot prospects ageing). A number's box is coloured when it breaches.
- **Last ten days, day by day**: bookings and revenue per day for each team lead and seller, Sundays shaded, collapsed until opened.
- **Destination pop-up**: clicking a country opens its live funnel (leads sitting in each stage now) and its weekly funnel movement over four rolling weeks.
- **Seller deep dive**: the same two blocks for one seller.
- **Daily drive**: for each team lead, the bookings still needed per day for each team incentive tier, then Commit, booked today, booked yesterday, Plan in sync and the hot-prospect funnel.
- **Seller tab**: where I stand, my incentive slabs with what each next slab needs, my input metrics against my destination, my worklist with the biggest bucket first.
- **Leaderboard**: live seller boards (bookings, target achievement, conversion above a minimum number of leads, land margin, AOV or average order value) with the gap to the next rank, and a team lead score built from three weighted parts: pace against target, input habits compared with destination peers (first response time, itinerary time and funnel steps, as distance from the destination median), and the share of the team's sellers on pace.
- **Business head tab (experimental)**: periods across the page (today, yesterday, month to date, last month to date, rolling weeks, previous months), one grid of every metric, coloured against each column's comparison period. One click opens a deep dive per metric that blames only what a seller controls (attendance, handling, discount, component mix), places each seller against destination peers, and lists the smallest set of sellers who hold most of the gap. An "Actions" button asks Gemini for suggestions and drops any line containing a number that is not in the data.
- **Seller performance, month on month**: for the business head and above only. Each seller's month-by-month record against target and conversion, set against the destination's own conversion.
- **Update data**: re-runs every feed, with a "data as of" stamp per feed and a short quote card while it works.

### Intervention view: tickets for where a lead needs a team lead

- **Tickets**: serious cases with one owner (the team lead, or the manager for complaints) and a deadline. Kinds: a service problem, a customer waiting a day, a seller not on the roster, ready to book, price push-back on a likely booker, a likely booker dropping out, wants another destination, an itinerary promised after a call but never sent, a customer waiting four hours, a likely booker gone quiet. The owner clicks "Take it", then "Mark done" with a one-line note.
- **Issues**: the same signals without a deadline. They close when the lead moves on.
- **Time limits from our own history**: reply time, itinerary after a real call, and gaps with no contact, set from what usually happens, plus the operations team's split between tickets and escalations.
- **Filters**: business unit, destination, team lead, and role (team lead, manager, everyone). "Past the deadline" stands out.
- **What customers ask**: one category and subcategory per lead from the customer's last messages (price, ready to pay, service problem, dropping out, wants another destination, not sorted), with a link to the chat.
- **Destination change pilot**: a team lead raises a ticket when a customer wants a destination their team does not sell. It lands in the receiving destination's queue, where that team lead clicks "Take it" and allocates the lead in the CRM.
- **Booking chance**: every open lead scored for its chance of booking. The tab shows how well the model ranks leads (ROC curve), predicted against actual booking rate by tenth, the check at each stage, the factors that move the chance, and whether each ticket reason goes with fewer bookings among similar leads.
- **Privacy by design**: customer names cut to a first name and an initial, no phone numbers, no message text.

### Unified Sales view (preview): one product for three business units

- **Five tabs**: Business head, Manager, Team lead, Seller, Leaderboard, covering all seven destinations.
- **Business head**: company, unit and destination chips; headline tiles; one period grid across Leads, Target vs achievement, Revenue and efficiency, Margin, Funnel, Speed, Productivity, Calling and tools, and Rule breaks, with pop-ups for lead score, margin by component, calls by attempt and the dialer and WhatsApp split.
- **Manager and Team lead**: the worklist first (commits due today, spilled commits, hot prospects, new leads waiting, itinerary late, sent without a PDF, customisation or Commit too long), then team or seller tables with a last-seven-days strip, inputs, productivity and live SLA breaches.
- **Seller**: an "Act now" strip, my numbers day by day, me against my destination, incentive on my unit's own scheme, my rank in my league, my leads by stage.
- **Leaderboard**: tenure leagues instead of one company board, a winners band instead of a podium, conversion sorted by a conservative lower bound so a lucky small base cannot top it, and input measures kept off public ranking.
- **Filter bar on every page**: Day, Week or Month, compare with one to four earlier periods, tenure.

### Master view (plan)

- **Data-point sheet**: the CBO ticked each candidate data point as main view, collapsible or out, in a Google Sheet. No row was allowed that another row or a filter already gives.
- **What got built**: two new sections on the Leadership page (Leads and Funnel), with the Day / Week / Month bar and compare columns. The rest of the "one link" idea moved into the Unified Sales view.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-month-compare.jpg"><img src="../assets/screens/team-view-month-compare.jpg" alt="This month against the same days last month, then whether the pipeline is enough: what the team needs every working day at each stage, and where each seller's funnel breaks."></a><br><sub>This month against the same days last month, then whether the pipeline is enough: what the team needs every working day at each stage, and where each seller's funnel breaks.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/team-view-manager-teams.jpg"><img src="../assets/screens/team-view-manager-teams.jpg" alt="A manager's first question: which team needs me. Every team lead's funnel against the thresholds, and whether the destination will hit target."></a><br><sub>A manager's first question: which team needs me. Every team lead's funnel against the thresholds, and whether the destination will hit target.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-will-we-hit-target.jpg"><img src="../assets/screens/team-view-will-we-hit-target.jpg" alt="Will the team hit target: the pace bar, what the team needs from each stage every working day, and where each seller's funnel breaks."></a><br><sub>Will the team hit target: the pace bar, what the team needs from each stage every working day, and where each seller's funnel breaks.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/team-view-who-has-time.jpg"><img src="../assets/screens/team-view-who-has-time.jpg" alt="Who can take more leads today: free task slots by team, one team opened to its sellers, with customers waiting and productive time beside them."></a><br><sub>Who can take more leads today: free task slots by team, one team opened to its sellers, with customers waiting and productive time beside them.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-who-has-time-clock.jpg"><img src="../assets/screens/team-view-who-has-time-clock.jpg" alt="Who can take more leads today, worked out from each seller's own task load, with one seller's day opened as a clock."></a><br><sub>Who can take more leads today, worked out from each seller's own task load, with one seller's day opened as a clock.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/team-view-where-to-act.jpg"><img src="../assets/screens/team-view-where-to-act.jpg" alt="Where to act: each kind of problem mapped to the place it is fixed."></a><br><sub>Where to act: each kind of problem mapped to the place it is fixed.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/team-view-seller-page.jpg"><img src="../assets/screens/team-view-seller-page.jpg" alt="The seller page: what I earn now and at each step up, and what it takes every working day to get there."></a><br><sub>The seller page: what I earn now and at each step up, and what it takes every working day to get there.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/intervention-tickets-team-lead.jpg"><img src="../assets/screens/intervention-tickets-team-lead.jpg" alt="Tickets filtered to one team lead: open, taken, past the deadline and done, where the time limits come from, and what each kind of ticket asks the owner to do."></a><br><sub>Tickets filtered to one team lead: open, taken, past the deadline and done, where the time limits come from, and what each kind of ticket asks the owner to do.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/intervention-issues.jpg"><img src="../assets/screens/intervention-issues.jpg" alt="Issues without a deadline for the team lead's plan, by reason and by team, for one destination."></a><br><sub>Issues without a deadline for the team lead's plan, by reason and by team, for one destination.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/intervention-customer-asks-open.jpg"><img src="../assets/screens/intervention-customer-asks-open.jpg" alt="What customers ask, sorted into the categories Ops uses, with one category opened to its subcategories and an honest check on the sorting."></a><br><sub>What customers ask, sorted into the categories Ops uses, with one category opened to its subcategories and an honest check on the sorting.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/intervention-destination-change.jpg"><img src="../assets/screens/intervention-destination-change.jpg" alt="Raising a destination change on screen, not submitted, with the receiving destinations' queue below."></a><br><sub>Raising a destination change on screen, not submitted, with the receiving destinations' queue below.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/unified-manager-worklist-leads.jpg"><img src="../assets/screens/unified-manager-worklist-leads.jpg" alt="A manager clicks a worklist number and sees the leads behind it, seller by seller."></a><br><sub>A manager clicks a worklist number and sees the leads behind it, seller by seller.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/unified-team-lead-tenure.jpg"><img src="../assets/screens/unified-team-lead-tenure.jpg" alt="The team lead page filtered to tenured sellers: worklist, month standings and the filter bar shared by every page."></a><br><sub>The team lead page filtered to tenured sellers: worklist, month standings and the filter bar shared by every page.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/unified-business-head.jpg"><img src="../assets/screens/unified-business-head.jpg" alt="The unified sales view for a business head: every business unit and destination against target on one page."></a><br><sub>The unified sales view for a business head: every business unit and destination against target on one page.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/unified-leaderboard.jpg"><img src="../assets/screens/unified-leaderboard.jpg" alt="A leaderboard in tenure leagues, so a new seller is ranked against other new sellers."></a><br><sub>A leaderboard in tenure leagues, so a new seller is ranked against other new sellers.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-manager.jpg"><img src="../assets/screens/bu1-view-manager.jpg" alt="Manager tab: the month's flags as boxes, then team leads worst to best with where each stands against target, today's plan with Plan in sync, and incentive."></a><br><sub>Manager tab: the month's flags as boxes, then team leads worst to best with where each stands against target, today's plan with Plan in sync, and incentive.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-commit-popup.jpg"><img src="../assets/screens/bu1-view-commit-popup.jpg" alt="The commit pop-up: every lead in Commit today with its window, seller, team lead and status now."></a><br><sub>The commit pop-up: every lead in Commit today with its window, seller, team lead and status now.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-overdue.jpg"><img src="../assets/screens/bu1-view-overdue.jpg" alt="The Overdue in Sent flag opened to the sellers behind it, each count opening that seller's leads."></a><br><sub>The Overdue in Sent flag opened to the sellers behind it, each count opening that seller's leads.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-team-lead.jpg"><img src="../assets/screens/bu1-view-team-lead.jpg" alt="Team lead tab: pick a team lead and see their flags and every seller's target, pace, commit, Plan in sync and incentive."></a><br><sub>Team lead tab: pick a team lead and see their flags and every seller's target, pace, commit, Plan in sync and incentive.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-seller.jpg"><img src="../assets/screens/bu1-view-seller.jpg" alt="Seller tab: where I stand against target, my incentive slabs with what each still needs, and my input metrics against their thresholds."></a><br><sub>Seller tab: where I stand against target, my incentive slabs with what each still needs, and my input metrics against their thresholds.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-leaderboard.jpg"><img src="../assets/screens/bu1-view-leaderboard.jpg" alt="Leaderboard: team leads scored on target against achievement, input habits and the share of sellers on pace, with title holders below."></a><br><sub>Leaderboard: team leads scored on target against achievement, input habits and the share of sellers on pace, with title holders below.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-view-month-on-month.jpg"><img src="../assets/screens/bu1-view-month-on-month.jpg" alt="Seller performance month on month for business heads: each seller's stage over past months, who is moving this month and what it takes to stay out of the performance plan."></a><br><sub>Seller performance month on month for business heads: each seller's stage over past months, who is moving this month and what it takes to stay out of the performance plan.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Data.** Every view reads the same engines as the sales dashboards: the CRM's stage log and task log, the leads table, the itinerary builder, the Ozonetel and Callyzer call logs, DoubleTick messages and calls, the monthly roster and targets, and the canonical bookings table. Country totals on the BU1 view use the Leadership view's bookings count, with team rows on the roster and a line for bookings made outside these teams.

**Refresh.** The BU1 view runs live through today, with a quarter-hourly cron that saves the business head's period windows and the last ten days into our own store so pages open in seconds. The Simple Sales view and the Unified preview are static: numbers are baked from each unit's own engine, bundled into the page, and checked by a script that opens every page, pop-up and filter combination looking for blank or broken cells. The Intervention view is rebuilt by a chain of scripts (pull, features, model, classify, tickets) and redeployed.

**Who sees what.** The BU1 view uses the BU1 dashboard's sign-in. Business heads of the other units get a session that opens only this page. Sellers, team leads and managers are scoped on the server: lead-level detail outside their scope is removed, while the numbers stay for the leaderboard. The Simple Sales view, the Intervention view and the Unified preview are shared internally; tickets and destination changes write only to our own store, never the company database.

**Key rules.**
- Pace is measured in working days (Monday to Saturday, minus company holidays). Required run rate = what is still needed ÷ working days left.
- Funnel rates compare leads at the same age, so a young month is not set against older leads.
- Capacity comes from task slots, not replies: a seller's "good day" is their own P75 of tasks completed a day over the last four weeks; today's plate is tasks done plus tasks still due, overdue included; free slots ÷ the tasks a new lead brings in its first two days = leads they can take.
- Booking chance: a snapshot of every open lead every few days, from allocation until it books or is lost. The label is "booked within thirty days of the snapshot". Features are only what was known that day: stage and stage moves, lead source fields, dial attempts and real conversations, WhatsApp in and out, itinerary PDFs sent, and the seller's record the month before. A logistic regression is trained on earlier snapshots and tested on later ones it never saw, then checked for calibration by tenth and stage by stage.
- Message categories use keyword rules on the customer's last six messages. Dropping out and service problems win anywhere in that window; otherwise the latest price or payment point decides. Unmatched real text is "not sorted", never "nothing pending".
- IST everywhere.

## Hard parts

**Two honest bases on one page.** The first BU1 view summed the roster's sellers, while the Leadership view counted every booking in the destination, so a manager saw two different "booked" numbers for one country. Both were right. I put country totals on the Leadership basis, kept team rows on the roster, and added a line showing the bookings made outside these teams. When a "booked today" cell later disagreed with the day-by-day table, I traced it to one deal before changing anything: a CRM confirmation that was never sold in the itinerary builder. The fix went into the counting rule for every dashboard, not the page.

**Three business units, three vocabularies.** Building the unified preview, I listed every metric that had more than one name and every name that had more than one definition: conversion on six bases, three tag scales, talk time as connected calls on one screen and total call time on another, a customisation SLA of three days in one place and five in another. Some of these are management decisions, not code, so I kept them as a written list of open decisions for the CBO rather than quietly picking one.

**Colour that reacts to chance.** The first preview coloured any cell that moved past a small fixed threshold. A seller with only a few bookings a month swings further than that by chance alone, so most colour was noise. After a research review of CRM vendors, dashboard design and field experiments on sales rankings, the preview now colours a count only when the change is bigger than chance (about two standard errors), tests shares against their own bases, greys out small bases, and colours target achievement by working-day pace. Below-pace tags read as a path ("needs this much in these days") and are visible only to the seller and the team lead upward.

**Capacity people can check.** "Who has time" started as pending replies. I moved it to task load, because tasks are what fill a seller's day and the CRM records every one. The first review asked why so many free slots meant so few extra leads, so each number now opens a clock of the seller's day (done, still due, free, over) with the sum written out.

**A model that does not oversell itself.** I only used features known on the snapshot day, tested on later weeks, and checked calibration as well as ranking. Then I tested each ticket reason against bookings among leads of similar booking chance. Customers left waiting showed no booking difference, so those tickets are framed as a service rule, not a sales lever. A likely booker gone quiet did go with fewer bookings, so that ticket says it is worth a call. The message categories did not agree with a hand read closely enough to report as counts, so the page calls them pointers to the chat.

**Names that do not join.** The CRM spells sellers differently from the roster ("first name only", a doubled surname, a missing middle name, two people with the same name). An exact join created a wave of false "seller not on the roster" tickets. A resolver now tries exact, same words, roster name as prefix, first and last word, then a unique first name within the destination, and splits namesakes by their CRM user ID.

## How it evolved

- **October 2026**: my design for a BU1 command screen put on live data inside the BU1 dashboard, with Business head, Manager, Team lead and Seller views. Within days: lead plan targets, the unit's own thresholds and tiers, Update data, Monday-to-Sunday weeks. I took the business head view out so the page opened on Manager, and renamed it "BU1 view". Then it went live through today with Leadership-basis country totals, a leaderboard, the seller incentive engine, and access for BU1 sellers, team leads and managers, each scoped to themselves.
- **November 2026**: the business head tab returned as an experimental "Head View" with per-metric deep dives and Gemini-suggested actions. A month-on-month seller performance tab for the business head. The Team lead and Manager tabs were replaced by the business head's own "Sales view" design, with every drill as a pop-up, then reworked over several rounds of their feedback (booked-today colours, last ten days, destination funnel pop-up).
- **November 2026**: the CBO asked for one view instead of several sign-ins. A data-point sheet for the CBO, then a first mock-up that was set aside because it redrew a page that already worked. Two new sections went onto the Leadership page instead.
- **November 2026**: the Unified Sales view mock-up across all three units, after leadership's point that the units were running like separate companies. Four rounds in a week: real numbers, a desktop-only dense layout, the worklist first, the Leadership filter bar, a static preview site.
- **December 2026**: a research review of the Unified Sales view (a list of changes in three waves, each graded by the kind of evidence behind it), and the first wave built into the preview.
- **December 2026**: the Simple Sales view for a business review, reconciling the BU1 view (breaches) and the [BU2 productivity view](productivity-view.md) into one question-led page per role. Five review rounds in two days cut it from advice to the issues themselves, top five first, then it went out to the team leads and managers for the business review.
- **December 2026**: the Intervention view, built after a virtual time-and-motion study of the sales team, so managers stop reading every chat to find where to step in.

## My role

I scoped each view with the person who asked for it (the BU1 business head, the CBO, the managers), built the data layer and the pages, and checked every number against the dashboard it had to match, seller by seller where the bases differed. I ran the feedback rounds, wrote down the decisions that belonged to management instead of making them silently, and kept access and rosters in step at each monthly rollover.
