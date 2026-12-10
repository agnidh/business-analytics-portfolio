# Leadership, Business and NPS views

A live, signed-in site for the founders, the CBO (chief business officer) and the business heads. Its Business view is what a head presents every week: the month against target, leads, conversion and margin for their business unit, drilled down to the team lead and the seller. Around it sit the Leadership page, with every destination against target and margins month on month, and an NPS view of what guests said after the trip.

`Status: Live since August 2026 (Business and NPS views live since November 2026)` · `Users: founders, CBO, business heads, BU managers, finance head` · `Stack: Python on Vercel, Postgres, BigQuery mirror, Neon, HTML/JS`

![The Business view a head presents: leads, target, bookings, revenue, conversion and margin by destination, this month to date beside the same days last month and the four months before.](../assets/screens/leadership-business-months.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The company sells couples' holidays through three business units (BU1 / BU2 / BU3, grouped by destination: Thailand, Maldives and Mauritius; Bali and Vietnam; New Zealand and Japan). Each unit had its own sales dashboard, built for running the floor: one row per seller, follow-up flags, incentive standing. Those dashboards answered "which seller needs help today". They did not answer the question the CBO and the founders asked every day: is the company on pace for the month, where is it behind, and is the margin holding?

That answer lived in a management workbook put together by hand, plus Looker Studio revenue reports on BigQuery. The workbook was a periodic cut, so between cuts it was stale. The sales dashboards valued a deal at the version the seller sold, while the revenue reports used the final booking value, so margin depended on which tool you asked. Leaders signed in to several tools to see one month.

There was a second, recurring cost. The founders review each business unit from a fixed Excel layout (the Founder's Review): targets, efficiency, margin by component and the funnel, by week and by month. Filling it by hand meant re-pulling numbers the dashboards already computed, and risking a different answer each time.

## What it does

### Run a business unit (the Business view)

- **Brief**: one card that adds up from the sections below it, with MTD vs LMTD (the same days last month) headline chips per destination.
- **Seven sections**: Leads, Target vs achievement, Revenue (BU1) or Bookings (BU2 and BU3), Efficiency, Margin and share movement, Funnel, and Plan to close the month.
- **Periods**: till yesterday (default), month to date including today (on request, with a warning that it takes a while), or today only. Toggles add rolling weekly columns and the four previous full months. Custom dates work on the live site.
- **Drill**: country, then team lead, then seller, with LMTD in brackets under each value. Margin %, margin in rupees, margin per seller and discount also drill by team lead and seller.
- **Pace rows**: daily run rate, target till date pro-rated by working days, and a Deficit column (ahead in teal, behind in pink).
- **Leads by quality and timing**: share and conversion for high- vs low-score leads, and by how far away the departure date is.
- **Plan to close the month**: the business head types a planned close per destination. The table recalculates what is needed per working day from here and the planned revenue at the month's AOV, and saves the plan for everyone.
- **How these numbers work**: a collapsed panel with every definition in plain words.

### See where the month stands (the Leadership page, six stacked sections)

- **Revenue target achievement, organisation level**: one card per month with target, revenue, achievement, conversion, AOV (average order value) and ARPS (average revenue per seller) by destination, plus a blended row. A month-to-date side block compares each month cut to the same day, so pace is like for like.
- **Booking target achievement, BU1**: the same layout in bookings for the business unit whose targets are set in bookings rather than revenue.
- **Margins**: metrics as rows, destination × month as columns. Flight, hotel, activity and add-on margin; each component's share of revenue; discounting; net booking value; total margin in rupees and as a percentage; margin per file and per seller. Cells are coloured by the month-on-month move (light within a point, dark beyond it), inverted for discounting and flight share, where a rise is bad. The two absolute rows are never coloured.
- **Margin per seller by tenure**: a caret under margin per seller opens one row per tenure band, with a pill to switch between total, per file and per seller. The band rows add back to the total.
- **Tenurity wise**: for each destination and tenure band, how many sellers sit below, near, or at or above their own target, measured in the unit their target is set in (bookings or revenue), with ARPS per band, an "other / off-roster" line, subtotals and a grand total.
- **Leads**: leads in, required leads from the lead plan, allocated, allocated as a share of required, sellers rostered, sellers without a target, seller capacity rostered and active, and the share of active capacity used. Folded groups add lead score mix and conversion by score, bot-qualified vs not by score band, conversion by days to departure, and the day of allocation after the lead came in.
- **Funnel**: stage rates from New to Sent, Customisation, Hot prospects, Commit and Booked, read at the same lead age; first response time as a P75 (the time within which three in four leads were called) for each call task in the cadence; talk time in total, per seller a day, and by stage.
- **Hover definitions**: every row label in Leads and Funnel carries a definition naming the dashboard rule it copies.

### Slice it any way the meeting needs

- **MTD, Today and Filter** on the revenue, booking and margin sections: month to date, today's bookings live, or any date range.
- **Month and destination multi-selects** on each section, with reset.
- **Day, Week, Month or Custom** on Leads and Funnel, with "Compare with" one to four earlier periods, destination and tenure chips, and a per-section reset. A running month is cut to today's day in every earlier column.
- **Colour against the column to the right**, with counts left uncoloured and response times inverted.
- **Update data** forces a fresh computation. A "Live · generated" stamp turns amber when the numbers are old, and each section shows when it was built.

### See what customers say (the NPS view)

- **Destination chips and Month / Week / Custom periods**, in a filter bar that stays on screen.
- **Three tiles and three trend graphs**: NPS, the share of hotel ratings marked negative, and the share of activity ratings marked negative. Each tile shows the change, a bar with a marker at the target and the gap to it.
- **Key pointers**: one card each for the overall trip, hotels and activities. Each card has a count line, one sentence built from a fixed template (no AI writes it), and the top reasons with their share. The reasons come from the tags of the [NPS classifier](nps-intelligence.md).
- **Pop-ups**: the hotels or activities to fix first, with their own negative rate, how concentrated a reason is ("one hotel holds most of it"), whether the hotel is already blacklisted in the hotel catalogue (marked as solved), its collection tier, and what guests wrote. Option taps are counted; typed comments are quoted.
- **Splits**: overall, couple vs multi-pax trips, trips with or without a collection hotel, supplier type (DMC, the local ground operator; online portal; or the hotel's own voucher), and DMC. A cell on too few responses shows a dash.
- **Collection hotels tab** (BU2): the share of hotel stays sold in the curated collection, and NPS with vs without one.
- **Tasks**: a tracker per business unit (category, action, metric, timeline, status, outcome, mark done).

### Keep the meeting's memory

- **Notes per section**: "Key pointers" and "Support required" on the Business view, "Notes and next actions" on the NPS view, shared by everyone who sees that business unit. A new month starts blank.
- **Note log**: every notes box has a meeting date and time, "Save to note log" and "Open note log". Each save is a new, permanent row. The log filters by business unit and view, and the Leadership page shows every unit the person may see.

### Produce the founders' workbook (the Founder's Review button)

- **One click on the BU1 or BU2 [sales dashboard](sales-dashboards.md)** downloads the approved Excel template, filled. It is visible only to admins and an executive allowlist, checked on the server, and every download is logged.
- **Waterfall sheet**: target vs achievement (target, booked, % achieved, conversion), efficiency (seller count, bookings or revenue per seller, then the same per tenure band), revenue (revenue, AOV, ARPS), margin (discount, total margin, flight / hotel / activity / add-on margin, margin in rupees and per seller), and share movement by component.
- **Funnel sheet**: leads, serviceable leads, targeted leads (score of three or more), allocated leads, the high-score share, stage-to-stage rates, booked, and P75 first response time.
- **Ten columns per block**: four calendar weeks, month to date, the same days last month, and the four previous full months, all through yesterday. One block per destination plus a business-unit total. BU1 runs on bookings, BU2 on revenue.

### Control who sees what

- **Own sign-in**, separate from the sales portals, with a personal password set on first use. Every sign-in is logged.
- **Per-head scoping**: each business head and manager sees only their unit on the Business and NPS views. Founders, the CBO and the finance head see all three. Every data, notes and log endpoint checks the unit on the server.
- **View chips**: Leadership | Business | NPS in the header link the three views. They appear only for people with a unit.
- **Live / preview switch**: one switch gates the two new views, their APIs and the chips. A script flips it, deploys, and checks the live redirect. Static previews per business unit let each head review a view before it goes live.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-business-weekly-bu2.jpg"><img src="../assets/screens/leadership-business-weekly-bu2.jpg" alt="Another business unit's brief with rolling weekly columns, to see which way each country is moving."></a><br><sub>Another business unit's brief with rolling weekly columns, to see which way each country is moving.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-business-target-drill.jpg"><img src="../assets/screens/leadership-business-target-drill.jpg" alt="Target vs achievement drilled from the country behind pace to its team leads and one team's sellers, last month's same days in brackets, with the notes box and Save to note log."></a><br><sub>Target vs achievement drilled from the country behind pace to its team leads and one team's sellers, last month's same days in brackets, with the notes box and Save to note log.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-business-bu3-custom.jpg"><img src="../assets/screens/leadership-business-bu3-custom.jpg" alt="A custom date range shown next to month to date for the long-haul business unit."></a><br><sub>A custom date range shown next to month to date for the long-haul business unit.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-nps-view.jpg"><img src="../assets/screens/leadership-nps-view.jpg" alt="The NPS view: destination and period chips, three scorecards against target, three trend graphs and the month-by-month table."></a><br><sub>The NPS view: destination and period chips, three scorecards against target, three trend graphs and the month-by-month table.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-nps-hotels-popup.jpg"><img src="../assets/screens/leadership-nps-hotels-popup.jpg" alt="The hotels pop-up: which hotels draw the most negative ratings, the top reasons and how concentrated each one is, which are already solved, and what guests wrote."></a><br><sub>The hotels pop-up: which hotels draw the most negative ratings, the top reasons and how concentrated each one is, which are already solved, and what guests wrote.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-revenue-months.jpg"><img src="../assets/screens/leadership-revenue-months.jpg" alt="Revenue target achievement by destination for the running month and three earlier months, each with a month-to-date block cut to the same day."></a><br><sub>Revenue target achievement by destination for the running month and three earlier months, each with a month-to-date block cut to the same day.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-margins-tenure.jpg"><img src="../assets/screens/leadership-margins-tenure.jpg" alt="Margin by component for four destinations over three months, coloured by the move on last month, with margin per seller opened by tenure."></a><br><sub>Margin by component for four destinations over three months, coloured by the move on last month, with margin per seller opened by tenure.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-leads-score-timing.jpg"><img src="../assets/screens/leadership-leads-score-timing.jpg" alt="Lead score mix and conversion by score, and how far away the trip is and how soon leads were allocated, against the month before."></a><br><sub>Lead score mix and conversion by score, and how far away the trip is and how soon leads were allocated, against the month before.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-funnel-frt-weeks.jpg"><img src="../assets/screens/leadership-funnel-frt-weeks.jpg" alt="Week on week first response time for every call in the cadence, then the funnel and talk time, filtered to two destinations and tenured sellers."></a><br><sub>Week on week first response time for every call in the cadence, then the funnel and talk time, filtered to two destinations and tenured sellers.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-filter-margins.jpg"><img src="../assets/screens/leadership-filter-margins.jpg" alt="Filter mode: margins for any date range, computed live."></a><br><sub>Filter mode: margins for any date range, computed live.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-note-log.jpg"><img src="../assets/screens/leadership-note-log.jpg" alt="The note log: every saved meeting note by business unit, view and meeting time, opened to read in full."></a><br><sub>The note log: every saved meeting note by business unit, view and meeting time, opened to read in full.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Data.** Bookings and revenue come from the canonical bookings table that also feeds the Looker Studio revenue dashboards, mirrored into Postgres. The CRM's stage log, task log and leads table give leads, the funnel and response times. Dialer and WhatsApp logs give talk time. The post-trip feedback database gives NPS. Targets and rosters come from the monthly plan. Notes, tasks, the note log and passwords live in our own Neon store, because the company database is read-only for analytics.

**Refresh.** Everything is computed live per request and held for a few minutes per server instance. "Update data" forces a rebuild. Closed months on the Business view are frozen into files, so they open instantly. Workbook months from before the site existed stay frozen on the basis that was circulated at the time.

**Definitions.**
- A booking counts on its booking date, at its booking value, with test deals excluded. Revenue on this site is the booking value; the sales dashboards value deals at the seller's sold version, and the page says so.
- Net booking value is the booking value with GST and TCS taken back out. TCS (tax collected at source) is collected from the customer on overseas packages and passed to the government, so it is not our revenue. The rate depends on destination and booking date. From August 2026 a per-deal flag changed how the flight leg is taxed, so the margin query joins that flag for every deal rather than guessing from the date. Total margin is net booking value less total cost.
- Month-to-date target = the month's target × working days elapsed ÷ working days in the month. Working days are Monday to Saturday, minus company holidays.
- Funnel stages are read at the same lead age in every column, so a young month is not compared with leads that have had longer to convert.
- Sellers = people with a target on the month's roster. Calling team leads count; non-calling team leads do not.
- Every timestamp is shown in IST. The note log keeps the meeting time as IST wall-clock text, never converted.

**Deploy.** One Vercel project serves the pages and the Python API. Page sources are assembled by small build scripts that put in the logo, the note-log block and the shared chips. A local test server writes notes to a throwaway file, so business heads never see test notes.

## Hard parts

**Matching the workbook and Looker to the decimal.** My first margin build summed component prices to get net booking value. Component margins matched the workbook; the total did not, and only Maldives, which carries no TCS on land, tied. Looker unwinds GST and TCS from the booking value instead. I switched to that, then calibrated every margin against the closed months before trusting the live one. Two guards stayed. Any component cost far above the deal's own booking value is dropped and counted, after one bad row in the warehouse would have multiplied a destination's monthly net value many times over. And after an upstream rewrite broke the component margins overnight, I added a banner that appears whenever they stop adding back to the total margin.

**Two honest values for one deal.** The sales dashboards pay incentives on what the seller sold. Leadership reports what the customer finally booked. Both are right for their job. I kept both, labelled the difference on the page, and later made the BU1 view's country totals use the Leadership basis with a "booked outside these teams" line, so the two can be reconciled on screen.

**Fresh enough without being slow.** The bookings mirror runs minutes behind the CRM, so "booked today" under-counted. A live top-up reads the newest confirmations straight from the CRM until the mirror catches up. Later I found the opposite error: a deal confirmed in the CRM but never sold in the itinerary builder counted as booked. Now a confirmation counts only if the deal reached the bookings table or carries a sale time. Closed months on the Business view were taking most of a minute each to compute, so I freeze them after the month ends. The trade-off is written down: a late edit to a closed month shows only after a refreeze.

**Rosters that drift.** Past months quietly showed the current team, because the month roster files never reached the deployed bundle. A bundled roster copy went stale and dropped late joiners' leads. The CRM spells sellers' names in ways the roster does not. I fixed the bundle, built one shared name resolver, and wrote every step into the monthly rollover runbook: refresh the team-lead mapping, freeze the month that just closed, redeploy.

**A pace number people believe.** I moved the month-to-date target from calendar days to working days after a public holiday made a week look bad. When the target was later questioned, I checked it against the rule before changing anything. It was right. It looked high because today counted as a full working day while today's bookings were still coming in, so I explained that rather than bending the rule.

**Filling a fixed template from live data.** The Founder's Review template has merged headers, styles and fixed rows that the founders already read. The export keeps the template untouched and writes values only. The live month's target was missing from the baked file, so it falls back to the month roster. Lead counts read zero after the CRM sync started reloading its table and resetting row timestamps; leads now count by their own creation date. The first template version was checked cell by cell against the approved files from that morning.

## How it evolved

- **July 2026**: a CBO Control Tower, built as a private page for the CBO. It was organised around the CBO's questions, each with a yes / no / mixed verdict: enough leads per seller, fresh and good leads, speed, where the funnel breaks, where value leaks, why leads are lost. It also had a product tab comparing first quotes with what sold, and two views copied from the management workbook (destination-wise target achievement and margins). Baked from Postgres and BigQuery.
- **July 2026**: those workbook views moved into the BU1 and BU2 dashboards as four executive tabs, open only to an allowlist checked on the server. Closed months frozen on the workbook basis, the current month live. Margin corrected to Looker's definition the same week.
- **August 2026**: the first Founder's Review export on both dashboards. The tabs gained Today and Filter modes for day-level questions. Late in the month they left the sales dashboards for a standalone Leadership site with its own sign-in, so org-level views and sales operations were separated.
- **September 2026**: the Founder's Review button fills the founders' approved template (Waterfall and Funnel, ten columns). The month-to-date target became pro-rated by working days. The August flight tax rule went into every margin path.
- **October 2026**: calling team leads counted as sellers. Tenure-wise ARPS added. Passwords moved to our own store when the company database became read-only. Month rosters fixed in the deployed bundle.
- **November 2026**: Leads and Funnel sections added from the Master view work, with the Day / Week / Month bar. The Business and NPS views were built from two page templates, rolled back the same evening, and shared as static previews per business unit. They were reworked after a review meeting with the CBO and the business heads, redesigned on the NPS side after a business head's mock-up, and switched live late in the month with the view chips. Closed months frozen.
- **December 2026**: open pages re-read their periods when a day turns over. Finance head given full access.

## My role

I owned this end to end. I scoped each view with the CBO and the business heads, wrote the queries and the page, and reconciled every number against the management workbook, Looker Studio and the sales dashboards before anyone saw it. I run the access list, the monthly rollover and the fixes, and I decide what gets built next from what leaders actually ask in the review meetings.
