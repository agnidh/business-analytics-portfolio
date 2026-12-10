# BU sales dashboards

Three sales dashboards, one per business unit, that the whole sales function runs on every working day: nearly 200 sellers, with their team leads and managers. They answer where the month stands against target, what should close today, which leads need a follow-up, and what each seller is earning. Team leads and business heads run their reviews from them, and the screenshots passed around the sales floor come from here.

`Status: Live since July 2026 (BU3 since September 2026)` · `Users: sellers, team leads, managers, business heads, CBO, founders` · `Stack: Python serverless on Vercel, Postgres, BigQuery (until August 2026), Neon, vanilla HTML/JS`

![Overall View with one country opened to its team leads and one team opened to its sellers, each row tagged by pace with run rate, commit, booked today, target, achievement, incentive and discount.](../assets/screens/bu1-overall-thailand-drill.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

30 Sundays sells couples' holidays through an in-house sales team, split into business units by destination: BU1 sells Thailand, Maldives and Mauritius, BU2 sells Bali and Vietnam, and BU3 sells long haul (New Zealand, then Japan). Every seller carries a monthly target, in bookings in BU1 and in revenue in BU2 and BU3, and an incentive that depends on it.

In mid-2026 a seller had no quick answer to the simplest question on the floor: how many more bookings do I need, per working day, to make my month? Revenue lived in Looker Studio on BigQuery, lead stages and tasks in the CRM, prices in the itinerary builder, calls in two dialers, rosters and targets in the business heads' spreadsheets. No report joined them, so a team lead could not see a customer sitting in customisation for days with nobody calling.

The numbers that did exist disagreed. A seller's discount on one screen was not the discount used for their incentive, booking counts moved between systems, and the finance margin tile matched nothing else. Review meetings spent their first minutes working out whose number was right.

## The design idea: one engine, one number

Every number a seller is judged on comes out of one Python pipeline. The three dashboards, the [weekly review tools](weekly-review.md), the leaderboard and the monthly incentive run all call it, so bookings, discount and margin read the same on the floor, in the weekly review and in the payout. Definitions are settled once, against finance's bookings table. When a rule changes, I change it in every copy and run the same window through each to check the numbers match.

## What it does

### See where the month stands

- **One table, three levels**: country, team lead and seller rows, each collapsible, with target, achievement, required run rate, deficit, commit, booked today, incentive, discount and margin. Filters for country, team lead, tenure and tag apply at every level.
- **Pace tags**: each row is tagged on its pace against target on the working-day clock, from Rockstar down to Critical, so a manager can pull everyone Critical with one filter.
- **Closed months and custom ranges**: the month before as a closed "review" month with final targets, tags and incentive earned, or any custom range. A banner stops a range that crosses a month boundary, where monthly targets stop meaning anything.
- **Funnel**: leads to Sent, Customisation, Commit and Booked, with a health bar against the parent level, drilling from country to team lead to seller.

### Know what should close today

- **Commit, frozen for the day**: every lead in commit at the start of the day plus every lead moved in since, so a lead lost at noon does not quietly vanish. The pop-up splits still in commit from dropped out today, with the lost reason.
- **Booked today**: each booking tagged on the plan (committed well before it booked) or flagged (booked within two hours of its commit, so never really on the plan).

### Find the leads that need a follow-up

- **Lead journey flags**: per stage, counts that open the leads behind them: first call late, no redial after a missed connect, task marked done with no call, lost too soon, parked at itinerary creation, sent with no PDF, too few PDF versions in customisation, committed but never booked. Live flags show the state now, not the window's history.
- **Real-time monitoring**: connectivity (customers reached on a call of 30 seconds or more), minutes since the last connected call, talk time and PDFs per working day, each opening the calls or files.
- **Lost by stage**: leads lost at each stage as a share of allocated, opening to the leads.

### Money and incentive

- **Incentive**: earned so far, with a pop-up of slabs; how it works is in [Sales incentives](sales-incentives.md).
- **Discount and margin on the version the seller sold**, weighted by deal size. BU1 shows discount for Thailand and land margin for Maldives and Mauritius, because those are what its incentive deducts on; BU2 and BU3 show total margin.
- **Founder's Review button**: one click fills the founders' workbook from these numbers; described in [Leadership and Business views](leadership-views.md).

### Long haul (BU3)

- **Built from the long-haul business head's own spreadsheet**: a Waterfall of funnel, money and speed rows across weekly blocks, month to date and the last four months; Seller Daily Input (first response, tasks, dials, talk, itineraries); and an Itinerary Level grid of hotel and activity value per night.
- **Destination or team basis**: by default every New Zealand or Japan booking counts for its destination, with sub-rows for bookings sold outside the BU3 team.
- **Japan launch incentive**: a flat amount per Japan booking in October and November 2026, shown with the bookings counted.

### Who sees what

- **Scoped on the server**: a seller sees their own row in full and every other team as one aggregate line, so totals still add up. A team lead sees their team, a manager their destinations, business heads and leadership everything. Other sellers' leads and incentives never reach the browser.
- **Admin pages**: an access log, a users page with a "sees as" column per account, and an add-user form.
- **Long-haul redirect**: when New Zealand and Japan moved to BU3, their sellers were sent from BU2 to BU3 on their next visit, even on old sessions.

### Fresh, and honest about it

- **Snapshot first, then live**: the page paints a baked snapshot, then pulls live data; Update data rebuilds for everyone in that window.
- **Staleness guard**: data more than two hours old blocks the page until refreshed. A banner warns when the call-log feed is behind, because any call-based flag after that date is unverified.
- **Speed without changing a number**: independent build steps run in parallel, the slowest reads start early and check their inputs before use, the BU1 view rebuilds every five minutes so Update data is instant, and multi-month windows finish inside the host's time limit.

### The surfaces around them

- **BU1 Leaderboard**: every BU1 seller's target, achievement, slab and net incentive in one flat table, behind sign-in, for leadership's daily snapshot.
- **Sales funnel report**: the org-wide funnel for team leads and up over three rolling months: stage reach and loss, leads reached on a call, P75 first response and itinerary time, handle time, and tasks done without a call, coloured against the destination median. A same-day-of-month switch compares a half-finished month like for like.
- **Daily product quiz**: from September 2026, Thailand, Bali and Vietnam sellers and team leads finished the tech team's daily product quiz before the dashboard opened. Identity came from the session, never the browser; the gate failed open if the quiz app was down, and a low score never locked anyone out. In October it moved to BU3 as an optional button for the Japan team.
- **BU1 view**: a role-based page inside the BU1 app; described in [Role-based sales views](command-views.md).
- **Monthly rollover**: rosters, targets, slabs, month chips, frozen lead counts, sign-in scopes and the long-haul redirect list move together on the first of each month. Since December 2026 one script writes them all from the planning sheet.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-commit-breakdown.jpg"><img src="../assets/screens/bu1-commit-breakdown.jpg" alt="Today's commit for a country, frozen for the day and split into today's, spillover and working-hour commits, with what is still in Commit and what dropped out."></a><br><sub>Today's commit for a country, frozen for the day and split into today's, spillover and working-hour commits, with what is still in Commit and what dropped out.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-commit-deals.jpg"><img src="../assets/screens/bu1-commit-deals.jpg" alt="One level down from the commit breakdown: the deals that dropped out of Commit today, each with its seller, current status and lost reason."></a><br><sub>One level down from the commit breakdown: the deals that dropped out of Commit today, each with its seller, current status and lost reason.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu1-deep-dive-flags.jpg"><img src="../assets/screens/bu1-deep-dive-flags.jpg" alt="Deep Dive for one seller with a follow-up flag opened to the leads stuck in customisation for more than three days."></a><br><sub>Deep Dive for one seller with a follow-up flag opened to the leads stuck in customisation for more than three days.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu1-funnel-tiles.jpg"><img src="../assets/screens/bu1-funnel-tiles.jpg" alt="Funnel tiles per country from first response to booked, each stage coloured with a health bar against its benchmark and a drill into team leads."></a><br><sub>Funnel tiles per country from first response to booked, each stage coloured with a health bar against its benchmark and a drill into team leads.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu2-dashboard-overall-drill.jpg"><img src="../assets/screens/bu2-dashboard-overall-drill.jpg" alt="The BU2 dashboard in revenue terms: run rate, deficit against pace, commit, achievement, discount, overall margin and average order value down to each seller."></a><br><sub>The BU2 dashboard in revenue terms: run rate, deficit against pace, commit, achievement, discount, overall margin and average order value down to each seller.</sub></td>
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

- **Data**: the company Postgres database: CRM leads, stage and task logs, itinerary versions and pricing, Ozonetel and Callyzer call logs, DoubleTick events. Bookings and revenue come from the table that feeds finance's revenue dashboards; when it moved from BigQuery to a Postgres mirror in August 2026, I wrote a small SQL translation layer so the existing queries ran unchanged.
- **One engine, three apps**: a single Python pipeline builds the payload for any date window. BU1, BU2 and BU3 differ only in destinations and in whether the target is bookings or revenue.
- **A roster per month**: seller, team lead, tenure and target in one file per month, so a past month is judged against the team that existed then.
- **Hosting**: Python serverless and static HTML on Vercel, pinned to the database's region (the biggest single speed-up I made), with one build per window shared by everyone asking at the same time. Accounts and the sign-in log live in our own Neon database since the company database became read-only for analytics in October 2026.
- **Booking**: a priced deal (hotels or activities sold, not flight-only, test deals excluded), dated on the CRM's booking date.
- **Revenue** is the version the seller sold. The Leadership view uses the final version after operations changes; the two differ by design, and each says which it uses.
- **Credit** goes to the seller on record. The fallback to the lead's CRM assignee counts only if that person worked the lead's sales tasks. Every time is in IST.

## Hard parts

**Which day a booking belongs to.** The operations timestamp and the CRM's booking date usually agree, but deals entered late carried a sale date months after the CRM booked them. Finance dates bookings by the CRM, so the dashboards do too, or no seller's month would match the finance number. A second trap followed: a half-saved sale re-sold days later overwrote the booking date and moved it into the wrong week. The rule now is the first CRM confirmation date.

**Reading the right price.** The itinerary builder stores prices as JSON in two shapes: flat fields for most destinations, a nested list for Maldives resort pricing. A filter written for the flat shape silently dropped every Maldives booking. And the version marked "converted" sometimes holds only the flight, with the hotels on an earlier version. I read both shapes and take the version that actually carries the hotel and activity price.

**Phantom discounts and real premiums.** One trip sold at list price showed a large negative discount on one screen and a large positive one in the bookings table. The pricing engine had inflated one version's selling side without updating its base, then copied that stale ratio forward. My first rule floored every deal's discount at zero. Two months later the business decided a genuine mark-up should count as a negative discount and offset the others. So mark-up deals keep their negative value inside the sum, every other deal stays floored at zero (where the phantoms live), and the figure on screen never shows below zero.

**A margin gap with Metabase.** Finance's Metabase tile showed a lower total margin than our dashboards for the same month. The CBO's first guess was the tax treatment. I tested denominators, stale costs, version choice and my own reading of the tax rule, and ruled tax out. I was wrong. The Metabase query showed a new rule from August 2026: flights taxed inside the package, flagged per deal in the database. I added it everywhere, gated on that flag, and the numbers lined up. The lesson I keep: when someone names a rule change, find the rule in the data before testing my own idea of it.

**Faster without changing a number.** The risk in a speed pass is a speed-up that quietly changes a count. Every change kept the same queries and arguments, and old and new builds were compared on the same window before shipping. Prefetched reads check their inputs and fall back to the original query. One attempt was faster on my laptop but ran the hosted function out of memory and took a refresh beside it down too, so I reverted it and wrote down why.

## How it evolved

- **June 2026**: a Thailand seller dashboard and the org-wide funnel report. The Thailand pipeline became the shared engine.
- **July 2026**: BU1, then BU2 a week and a half later; load times cut by pinning the region and serving a morning snapshot; the BU1 Leaderboard; sign-in and role scoping in the same week.
- **August 2026**: one lead-counting engine for the funnel report and the dashboards; discount moved to the version the seller sold; bookings moved to the Postgres mirror.
- **September 2026**: BU3 from the long-haul head's sheet; the daily quiz; the Founder's Review button; the August flight-tax rule, closing the gap with Metabase; mark-up deals as negative discount; dashboards and review tools on one discount and margin calculation.
- **October 2026**: Japan added and long haul moved off BU2; Commit frozen for the day; call flags reading both dialers; sign-ins in our own database; a speed pass at month end.
- **November 2026**: "Booked today" counts only real sales; talk time stopped double-counting dialer calls; itinerary-create time counts only PDFs the seller built; multi-month BU2 windows finish inside the host's time limit.
- **December 2026**: the first rollover driven straight from the planning sheet.

## My role

I scoped each dashboard with its business head, usually from a spreadsheet they already kept, and decided what went in and in what order. I built the pipeline, the three apps and the satellite tools, checked every number against the CRM, finance's bookings table and Metabase before it shipped, and ran them afterwards: access, monthly rollovers and every "this number looks wrong" from the floor, traced to the lead.
