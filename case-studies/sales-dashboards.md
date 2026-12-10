# BU sales dashboards

Three sales dashboards, one per business unit, that every seller, team lead and manager opens every working day: where the month stands against target, what should close today, which leads need a follow-up, and what each seller is earning. Team leads and business heads run their reviews from them, and the screenshots passed around the sales floor come from here.

`Status: Live since July 2026 (BU3 since September 2026)` · `Users: sellers, team leads, managers, business heads, CBO, founders` · `Stack: Python serverless on Vercel, Postgres, BigQuery (until August 2026), Neon, vanilla HTML/JS`

![Overall View with one country opened to its team leads and one team opened to its sellers, each row tagged by pace with run rate, commit, booked today, target, achievement, incentive and discount.](../assets/screens/bu1-overall-thailand-drill.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

30 Sundays sells honeymoons and couples' holidays through an in-house sales team. The team is split into business units by destination: BU1 sells Thailand, Maldives and Mauritius, BU2 sells Bali and Vietnam, and BU3 sells long haul (New Zealand, then Japan). Every seller carries a monthly target, counted in bookings in BU1 and in revenue in BU2 and BU3, and an incentive that depends on it.

In mid-2026 a seller had no quick answer to the simplest question on the floor: how many more bookings do I need, per working day, to make my month? Revenue lived in Looker Studio dashboards built on BigQuery. Lead stages and tasks lived in the CRM. Prices lived in the itinerary builder, calls in two dialers, and rosters and targets in the business heads' spreadsheets. No report joined them, so a team lead could not see that a customer had sat in customisation for days with nobody calling.

The numbers that did exist disagreed. A seller's discount on one screen was not the discount used for their incentive. Booking counts moved between systems. Margin on the finance tile did not match margin anywhere else. Review meetings spent their first minutes working out whose number was right.

## What it does

### See where the month stands

- **Overall View**: country, team lead and seller rows in one table, each level collapsible. Columns: tag, RRR (required run rate: bookings or revenue still needed per working day), deficit (BU2 and BU3), commit, booked today, last booked, month target, achievement to date, incentive, discount and margin (plus AOV on BU2 and BU3). Every column sorts.
- **Pace tags**: each row gets a tag from its pace against target on the working-day clock, from Rockstar and On track down to Need a push, Need help, Need attention and Critical. A manager can pull everyone marked Critical with one filter.
- **Filters**: country, team lead, tenure, tag, seller and a name search, on every level at once.
- **Month chips and custom dates**: the live month to date, the month before as a closed "review" month (final target, achievement, tags and incentive earned, with the forward-looking RRR and commit hidden), or any custom range. A red banner stops a range that crosses a month boundary, because monthly targets no longer mean anything there.
- **Funnel**: leads, Sent, Customisation, Commit and Booked as boxes with the share of leads at each step and a health bar against the parent level. Breadcrumbs and drill buttons move from country to team lead to seller.

### Know what should close today

- **Commit**: the leads a seller has moved to commitment, frozen for the day. It holds every lead that was in commit at the start of the day plus every lead moved in since, so a lead that is lost at noon does not quietly vanish. The pop-up splits the day by slot (morning, spillover, working hours) and into "still in commit" and "dropped out today", with each lead's current status and lost reason.
- **Booked today**: today's bookings, each tagged as planned (committed well before it booked) or flagged (booked within two hours of its commit, so it was never really on the plan). Click a flag to see both timestamps.
- **Last booked**: how long since the seller's last booking, sortable, so a dry spell shows up before the month is lost.

### Find the leads that need a follow-up

- **Deep Dive**: the same data cut by country, team lead or seller, with a picker and search. Ribbon cards for target, achievement, RRR and discount or margin, then the funnel and a **Lost by stage** strip (leads lost at each stage as a share of allocated; click for the leads).
- **All leads or Live**: one toggle switches every count to leads still in the funnel, dropping those already lost or booked.
- **Real-time monitoring**: connectivity (share of customers called who were reached on a call of 30 seconds or more), minutes since the last connected call, talk time and seller-made PDFs per working day. Each opens the underlying calls or files.
- **Lead journey flags**: for each stage, a headline breakpoint and a set of follow-up flags, each a count that opens the leads behind it, with the lead name. New leads: first call more than half an hour after the task deadline, still waiting past that, no redial after a missed connect, task marked done with no call, marked lost too soon, no next task set. Sent: parked at "create itinerary" for more than two hours, connected but not moved on, sent with no PDF, several PDFs but still in Sent. Customisation: fewer than two PDF versions, in customisation more than three days, PDFs built while the lead was marked Lost. Commit: committed but never booked, in commit more than three days. Flags marked "live" show the state right now, not the window's history.

### Money and incentive

- **Incentive pop-up**: per seller, the qualifying bookings (BU1) or land value (BU2), the slab or band reached, any deduction and its basis, and the net amount. Below it, the next two slabs: how many more bookings each needs and what it would pay. Team and destination pop-ups list every seller's line. In a closed month the forward prompts disappear and the pop-up shows what was earned. How the payout itself is computed, checked and paid is in [Sales incentives and recognition](sales-incentives.md).
- **Discount and margin**: discount measured on the itinerary version the seller actually sold, weighted by deal size. BU1 shows discount for Thailand and land margin for Maldives and Mauritius, because those are what its incentive deducts on. BU2 and BU3 show total margin.
- **Founder's Review button**: for admins and leadership, one click fills the approved Founder's Review workbook (waterfall and funnel, by destination, for recent weeks, month to date, the same point last month and the last four months) with data through any day they choose. BU3 has its own version. The export itself is described in [Leadership view](leadership-views.md).

### Long haul (BU3)

BU3 was built from the long-haul business head's own spreadsheet, so it opens on three grids from that spreadsheet before the shared views.

- **Waterfall**: funnel, money, and conversion-and-speed rows across the current seven-day block, the six before it, month to date, the same point last month and the last four full months. Team or any one seller. Every count opens to its leads. Headers and section titles stay pinned while you scroll.
- **Count by destination or team**: the default credits every New Zealand or Japan booking to its destination, whoever sold it, with sub-rows showing how much came from people outside the BU3 team. The team view shows only the roster's own work. A destination filter narrows all three grids.
- **Seller Daily Input**: per seller for yesterday, week to date, month to date and last month: leads, first response time (average and P75), tasks set and completed, dials, connected calls, talk time, handle time, itineraries built, and P75 time to the first itinerary sent.
- **Itinerary Level**: per seller, itineraries built, average hotel and activity value, average nights, and cost per night for hotels and for activities.

### Who sees what

- **Sign-in and role scoping**: email and password. A seller sees their own row in full and every other team only as one aggregate line, so totals still add up. A team lead sees their team, a manager their destinations, a business head and leadership everything. The filtering happens on the server: other sellers' lead lists and incentives never reach the browser.
- **Long-haul redirect**: when New Zealand and Japan moved to BU3, their sellers were bounced from BU2 to BU3 on their next visit, even on old sessions.
- **Cross-links**: chips to the review tools, the leaderboard, the funnel report, the Lead allocation dashboard, Seller Config, BU3 and the BU2 productivity view, each shown only to people who can open the target.
- **Admin pages**: an access log (sign-ins, data updates, last seen, active days, CSV export), a users page with a roles grid and a "sees as" column per account, and an add-user form.

### Fresh, and honest about it

- **Snapshot first, then live**: the page paints a snapshot baked at deploy (each morning, until December 2026), then pulls live data. **Update data** forces a rebuild for everyone in that window.
- **Staleness guard**: if the data on screen is more than two hours old, a pop-up blocks the page until it is refreshed. A banner warns when the call-log feed is behind, because any call-based flag after that date is unverified.
- **Builds that run side by side**: each build runs its independent database steps (journey and live flags, both funnels, margins, call and PDF metrics, pending tasks) in parallel, each on its own connection. Old and new builds were compared on the same window before the switch, with the same results.
- **Slow reads started early**: the slowest reads in the base build (the bookings scan, itinerary versions, the task log and the call logs) start in the background as soon as their inputs are final. Before a result is used, the code checks that the inputs still match; on any difference or error it runs the original query in place, so the numbers cannot change. On BU1 so far.
- **Update data without the wait (BU1 view)**: the server rebuilds the current month every five minutes in working hours, so Update data shows a copy a few minutes old at once, then swaps in a fresh build when it lands.
- **Long windows that finish**: a multi-month custom window on BU2 ran into the host's time limit. A check that compared every pair of calls on a deal became a search over sorted call times (tested for identical answers on random cases), repeated name clean-ups were cached, and page loads arriving together now share one build per window instead of each starting its own.

### Daily product quiz

- **What it is**: the tech team's quiz app, a short daily quiz on the product, run inside the dashboards. From September 2026, a Thailand, Bali or Vietnam seller or team lead had to finish the day's quiz before the dashboard opened.
- **Server-side proxy**: the dashboard's server calls the quiz app with its own key. Identity comes from the signed-in session and destination from the roster, never from the browser, so nobody can take the quiz as someone else.
- **One pop-up, five question formats**: multiple choice, true or false, pick several, put in order, and match pairs. It submits, shows the score and an explanation for each question, then lets the seller into the dashboard. A low score never locks anyone out.
- **Fail-open**: if the quiz app is down or slow, there is no gate. Time limits were tuned after a tight submit limit reported a failure on a quiz that had in fact been saved.
- **Who is gated**: sellers and team leads on those three desks. Managers, leadership and admins are exempt, and a destination with no question bank is never gated.
- **Compliance tab**: a Quiz tab for team leads and up, scoped like the dashboard (a team lead sees their team, a manager their destinations), read live from the quiz app. No copy of results is kept on our side.
- **Safe to ship**: the code stayed inert until its keys were set, and was switched on only after an end-to-end test against the real quiz app and a browser test of every question format.
- **Moved to Japan**: in October 2026 the gate was switched off on BU1 and BU2 with one setting, keys kept in place, and the quiz moved to BU3 for the Japan team only: a button they press when they choose, not a gate, with a completion list for the Japan team lead and admins. Each person always goes in under one canonical ID, because a blank or second ID would create junk records or split someone's history in the quiz app. When a finished quiz showed as pending, I traced it to the quiz app's test mode, where a retake replaces the finished attempt, and passed the fix to its owner.

### The surfaces around them

- **BU1 Leaderboard (Incentives View)**: one flat table per BU1 seller with team lead, country, status, target, booked, achievement, trend, bucket, qualifying bookings, next slab, total incentive, discount or margin and net incentive. Filters in every column header, a grand total that ignores filters, fit-to-screen and zoom, month chips and CSV export. It shows payout amounts, so it sits behind sign-in and its link appears only for a named leadership list. Leadership use it for a daily snapshot of where every seller stands.
- **Sales funnel report**: the org-wide funnel for team leads and up, every destination. Five tabs: Seller Details, Team Lead Roll-Up, Destination (monthly), Destination (weekly) and Lost Disposition. For each of a rolling three months: allocated leads, the share reaching each stage, the share lost at each stage, leads reached on a call of 30 seconds or more, leads not redialled, P75 first response time, P75 time to create an itinerary, average handle time by stage, tasks marked done without a call and tasks completed late. Chips switch column groups (funnel, lost, calling, tasks). A "full month" switch swaps to the same day-of-month window in every month, so a half-finished month is compared like for like. Cells are coloured against the destination median, rows filter and export to CSV, and a warning appears if the daily rebuild has failed.
- **Japan launch incentive**: for the first two months of Japan sales (October and November 2026), Japan sellers were paid a flat amount per Japan booking with no target condition, in place of the usual achievement band. BU3's incentive column and pop-up show it and list the bookings counted. A booking counts on the destination actually sold, not the destination in the deal's name.
- **BU1 view**: a role-based page inside the BU1 app for business heads, managers and team leads, built on the same payload; described in [Role-based sales views](command-views.md).
- **Monthly rollover**: on the first of each month the new roster, targets, incentive slabs, month chips, review months, frozen lead counts, sign-in scopes and the long-haul redirect list all move together. Since December 2026 one script reads the month's plan straight from the planning sheet and writes every one of them.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-incentive-popup.jpg"><img src="../assets/screens/bu1-incentive-popup.jpg" alt="A seller's incentive pop-up: qualifying bookings, the slab reached, the discount deduction and what the next two slabs would need and pay."></a><br><sub>A seller's incentive pop-up: qualifying bookings, the slab reached, the discount deduction and what the next two slabs would need and pay.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-commit-breakdown.jpg"><img src="../assets/screens/bu1-commit-breakdown.jpg" alt="Today's commit for a country, frozen for the day and split into today's, spillover and working-hour commits, with what is still in Commit and what dropped out."></a><br><sub>Today's commit for a country, frozen for the day and split into today's, spillover and working-hour commits, with what is still in Commit and what dropped out.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-commit-deals.jpg"><img src="../assets/screens/bu1-commit-deals.jpg" alt="One level down from the commit breakdown: the deals that dropped out of Commit today, each with its seller, current status and lost reason."></a><br><sub>One level down from the commit breakdown: the deals that dropped out of Commit today, each with its seller, current status and lost reason.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-deep-dive-flags.jpg"><img src="../assets/screens/bu1-deep-dive-flags.jpg" alt="Deep Dive for one seller with a follow-up flag opened to the leads stuck in customisation for more than three days."></a><br><sub>Deep Dive for one seller with a follow-up flag opened to the leads stuck in customisation for more than three days.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-funnel-tiles.jpg"><img src="../assets/screens/bu1-funnel-tiles.jpg" alt="Funnel tiles per country from first response to booked, each stage coloured with a health bar against its benchmark and a drill into team leads."></a><br><sub>Funnel tiles per country from first response to booked, each stage coloured with a health bar against its benchmark and a drill into team leads.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu2-dashboard-overall-drill.jpg"><img src="../assets/screens/bu2-dashboard-overall-drill.jpg" alt="The BU2 dashboard in revenue terms: run rate, deficit against pace, commit, achievement, discount, overall margin and average order value down to each seller."></a><br><sub>The BU2 dashboard in revenue terms: run rate, deficit against pace, commit, achievement, discount, overall margin and average order value down to each seller.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu2-dashboard-incentive.jpg"><img src="../assets/screens/bu2-dashboard-incentive.jpg" alt="A BU2 seller's incentive pop-up: land package sold, the achievement band reached and how much more revenue steps up to the next band."></a><br><sub>A BU2 seller's incentive pop-up: land package sold, the achievement band reached and how much more revenue steps up to the next band.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu3-dashboard-overall.jpg"><img src="../assets/screens/bu3-dashboard-overall.jpg" alt="The BU3 long-haul dashboard's Overall View, counted by destination, with one team opened to its sellers."></a><br><sub>The BU3 long-haul dashboard's Overall View, counted by destination, with one team opened to its sellers.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/funnel-report-seller-details.jpg"><img src="../assets/screens/funnel-report-seller-details.jpg" alt="Funnel report, Seller Details: three months side by side for every seller, showing only the funnel and calling column groups, each cell coloured against the destination median."></a><br><sub>Funnel report, Seller Details: three months side by side for every seller, showing only the funnel and calling column groups, each cell coloured against the destination median.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/funnel-report-team-lead-rollup.jpg"><img src="../assets/screens/funnel-report-team-lead-rollup.jpg" alt="Team Lead Roll-Up: every team's allocated leads and stage conversion for three months, coloured against the destination median."></a><br><sub>Team Lead Roll-Up: every team's allocated leads and stage conversion for three months, coloured against the destination median.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/funnel-report-destination-monthly.jpg"><img src="../assets/screens/funnel-report-destination-monthly.jpg" alt="Destination Detail by month: allocated leads, stage conversion and loss rates per destination across three months."></a><br><sub>Destination Detail by month: allocated leads, stage conversion and loss rates per destination across three months.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/funnel-report-destination-weekly.jpg"><img src="../assets/screens/funnel-report-destination-weekly.jpg" alt="Destination Detail by week: each destination's funnel, loss, calling and task measures week by week, coloured against its own weekly median."></a><br><sub>Destination Detail by week: each destination's funnel, loss, calling and task measures week by week, coloured against its own weekly median.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/funnel-report-lost-disposition.jpg"><img src="../assets/screens/funnel-report-lost-disposition.jpg" alt="Lost Disposition: the share of lost leads by reason for each month, coloured within each month."></a><br><sub>Lost Disposition: the share of lost leads by reason for each month, coloured within each month.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-leaderboard.jpg"><img src="../assets/screens/bu1-leaderboard.jpg" alt="The BU1 Leaderboard: one row per seller with target, booked, achievement, next slab, incentive and discount or margin, with a filter under every column header."></a><br><sub>The BU1 Leaderboard: one row per seller with target, booked, achievement, next slab, incentive and discount or margin, with a filter under every column header.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Data.** Everything reads the company Postgres database: the CRM's leads, stage log and task log, the itinerary builder's versions and pricing, Ozonetel and Callyzer call logs, and DoubleTick message and call events. Bookings and revenue come from the same bookings table that feeds finance's revenue dashboards. That table lived in BigQuery until August 2026; when the tech team mirrored it into Postgres, I wrote a small SQL translation layer so the existing BigQuery queries ran unchanged against the mirror. Rosters are one file per month (seller, team lead, tenure, target), so a past month is always judged against the team that existed then.

**One engine, many apps.** A single Python pipeline builds the payload for any date window. BU1, BU2 and BU3 are three apps on the same code, differing in destinations and in whether the target is bookings or revenue. The [weekly review tools](weekly-review.md) and the leaderboard call the same pipeline, which is how they show the same discount and margin. When I change a rule, I change it in every copy and run the same window through each to check the numbers match.

**Refresh and deploy.** Python serverless functions and static HTML on Vercel, pinned to the same region as the database (the biggest single speed-up I made). A snapshot is baked at each deploy (and every morning until December 2026); live data is cached for a few minutes per server, and one build per window is shared by everyone who asks for it at the same time. Accounts and the sign-in log live in our own Neon database, because in October 2026 the company database became read-only for analytics.

**Key definitions.**
- A *booking* is a priced deal: hotels or activities sold, not flight-only, test deals excluded. It is dated on the CRM's booking date, not the operations timestamp.
- *Revenue* on these dashboards is the version the seller sold. The Leadership view uses the final version after operations changes. The two differ by design, and each says which it uses.
- *Working days* are Monday to Saturday minus company holidays. RRR is what is left of the target divided by working days left.
- *Credit* for a booking goes to the seller on record. The fallback to the lead's CRM assignee counts only if that person worked the lead's sales tasks. Commit and follow-up flags go to the CRM assignee. Every month is judged against that month's roster.
- Every time is shown in IST.

## Hard parts

**Which day a booking belongs to.** The operations timestamp and the CRM's booking date usually agree, but not for deals entered late: some carried a sale date months after the CRM booked them. Finance's dashboards date bookings by the CRM, so the sales dashboards do too, or no seller's month would ever match the finance number. Later a second trap appeared: when a sale was half-saved and re-sold days later, the re-sale overwrote the booking date and moved it into the wrong week. The rule now is the first CRM confirmation date.

**Reading the right price.** The itinerary builder stores prices as JSON in two shapes. Most destinations use flat fields for hotels, activities and flights; Maldives resort pricing uses a nested list. A filter written for the flat shape silently dropped every Maldives booking. Worse, the version marked as "converted" is not always the one with prices on it: sometimes it holds only the flight, and the hotels sit on an earlier version. I read both shapes and take the version that actually carries the hotel and activity price.

**Phantom discounts and real premiums.** A seller once showed a large negative discount on one screen and a large positive one in the bookings table, for a trip sold at list price. The cause: the pricing engine had inflated the selling side of one version without updating its base, then copied that stale ratio forward into every later version. My first rule floored every deal's discount at zero. Two months later the business decided that a deal genuinely sold above base (a mark-up) should count as a negative discount and offset the others. So the rule became: mark-up deals keep their negative value inside the sum, every other deal stays floored at zero (where the phantoms live), and the figure on screen is never shown below zero.

**A margin gap with Metabase.** The finance tile in Metabase showed a lower total margin than our dashboards for the same month. The CBO's first guess was the tax treatment. I tested denominators, stale costs, version choice and my own reading of the tax rule, and ruled tax out. I was wrong. Once I had the Metabase query, the gap turned out to be a new rule from August 2026: flights are now taxed inside the package, flagged per deal in the database. I added the rule everywhere, gated on that flag, and the numbers lined up. The lesson I keep: when someone names a rule change, find the rule in the data before testing my own idea of it.

**Two clocks.** Postgres stores IST wall-clock times without a zone, while the database server's own clock runs in UTC, and so does MongoDB. Python happily compares the two and is wrong by five and a half hours without an error. One early audit counted far fewer leads stuck at a stage than there really were, because it measured dwell against the server's clock. Every pipeline now converts both sides to time-zone-aware IST before any comparison, and all day boundaries come from Python, not the database.

**Faster without changing a number.** When I set out to make the pages faster, the risk was a speed-up that quietly changed a count. Every change kept the same queries and arguments, and old and new builds were compared on the same window before it shipped. Prefetched reads check their inputs before use and fall back to the original query. One attempt, starting the window steps alongside the base build, was faster on my laptop but ran the hosted function out of memory and took a refresh running beside it down too, so I reverted it and wrote down why.

**The first of the month.** A rollover touches a dozen surfaces: rosters in every app, targets, slabs, holiday lists, month chips, frozen lead counts, sign-in scopes. Each month I found a new one that had been missed, such as a new destination absent from a hard-coded list, or a rolling window still pointing at last month. I kept a written runbook per month and then replaced most of it with one driver script fed from the planning sheet.

## How it evolved

- **June 2026**: a Thailand seller dashboard and the org-wide funnel report. The Thailand pipeline became the shared engine.
- **July 2026**: BU1 dashboard, then BU2 a week and a half later. Load times cut by pinning the region and serving a morning snapshot. BU1 Leaderboard built from a performance spreadsheet the team already used. Sign-in, then role scoping (seller, team lead, manager), went live in the same week, with the leaderboard behind the same sign-in.
- **August 2026**: one lead-counting engine shared by the funnel report and the dashboards, so the same lead counts the same way everywhere. Discount moved to the version the seller sold. Bookings moved from BigQuery to the Postgres mirror.
- **September 2026**: BU3 Long Haul built from the long-haul head's sheet. Daily quiz added for Thailand, Bali and Vietnam sellers. Founder's Review button. The August flight-tax rule added, which closed the gap with Metabase. Mark-up deals counted as negative discount, at the business's request. Dashboards and review tools moved onto one discount and margin calculation.
- **October 2026**: Japan added. Long haul moved off BU2 entirely, with the redirect. Commit frozen for the day with a live and dropped-out split, after committed leads were found dropping out of view the moment they were lost or booked. Call flags read both dialers, after one flag turned out to be mostly false because it read only one. Quiz moved to the Japan team on BU3. Japan launch incentive. Destination or team basis on BU3. Sign-ins moved to our own database. At the end of the month, a speed pass: independent build steps run in parallel, the slowest reads start early, and the BU1 view rebuilds on the server every five minutes so Update data is instant.
- **November 2026**: "Booked today" counts only real sales, after a CRM confirmation without a saved sale was counted. Talk time stopped double-counting dialer calls (the dialer rings the seller's own phone first, and the second call log saw that leg too). P75 itinerary-create time counts only PDFs the seller built, not the bot's quick plan. Multi-month windows on BU2 made to finish inside the host's time limit, after the business head's three-month view timed out.
- **December 2026**: the first rollover driven straight from the planning sheet.

## My role

I scoped each dashboard with its business head, usually from a spreadsheet they already kept, and decided what went in and in what order. I built the pipeline, the three apps and the satellite tools, checked every number against the CRM, finance's bookings table and Metabase before it shipped, and ran them afterwards: access, monthly rollovers and every "this number looks wrong" from the floor, traced to the lead.
