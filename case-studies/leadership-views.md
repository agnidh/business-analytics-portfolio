# Leadership and Business views

A live, signed-in site for the founders, the CBO and the business heads. Its Business view is what each business head presents to the founders: the month against target, leads, conversion and margin for their business unit, down to the team lead and the seller. Around it, the Leadership page shows every destination against target and margins month on month, and one button fills the founders' review workbook from the same numbers. Post-trip feedback on the same site is covered in [NPS intelligence](nps-intelligence.md).

`Status: Live since August 2026 (Business view live since November 2026)` · `Users: founders, CBO, business heads, BU managers, finance head` · `Stack: Python on Vercel, Postgres, BigQuery mirror, Neon, HTML/JS`

![The Business view a head presents: leads, target, bookings, revenue, conversion and margin by destination, this month to date beside the same days last month and the four months before.](../assets/screens/leadership-business-months.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The company sells couples' holidays through three business units, grouped by destination: Thailand, Maldives and Mauritius (BU1); Bali and Vietnam (BU2); New Zealand and Japan (BU3). Each had a sales dashboard built to run the floor, answering "which seller needs help today". None answered the question the CBO and the founders asked every day. Is the company on pace for the month, where is it behind, and is the margin holding?

That answer lived in a hand-built management workbook, stale between cuts, and in Looker Studio revenue reports. The sales dashboards valued a deal at the version the seller sold, the revenue reports at the final booking value, so margin depended on which tool you asked. And the founders' fixed Excel review layout (the Founder's Review) was filled by hand, re-pulling numbers the dashboards already had and risking a different answer each time.

## The design idea: one set of numbers in every room

A business head presenting to the founders should never meet a number that disagrees with the CBO's screen or the management workbook. So every view on the site runs on the same engines. Every margin was reconciled against the workbook and Looker to the decimal before it shipped. The founders' workbook is filled from those engines, not by hand. Where two numbers are both right, such as what the seller sold and what the customer finally booked, the page shows both and says why they differ.

## What it does

### Run a business unit (the Business view)

- **A brief that adds up**: one card at the top, built from the sections below it, with month to date against the same days last month for each destination.
- **The month against target**: leads, target vs achievement, revenue or bookings, efficiency, margin and the funnel. Pace rows give the daily run rate, the target till date on working days, and the deficit.
- **Drill to the person**: country, then team lead, then seller, with last month's value under each number. Margin and discount drill the same way.
- **Lead quality and timing**: share and conversion for high- and low-score leads, and by how far away the departure is.
- **A plan to close the month**: the business head types a planned close per destination, and the page works out what is needed per working day from here and saves the plan for everyone.

### See where the company stands (the Leadership page)

- **Target achievement**: revenue by destination for the organisation, and bookings for BU1, whose targets are set in bookings. A month-to-date block cuts every month to the same day, so pace is like for like.
- **Margins month on month**: flight, hotel, activity and add-on margin, each component's share, discounting, net booking value and total margin. Cells are coloured by the move, inverted where a rise is bad.
- **Sellers by tenure**: margin per seller by tenure band, and how many sellers in each band sit below, near or above their own target.
- **Leads and funnel**: leads against the lead plan, seller capacity, lead score mix, stage rates at the same lead age, P75 first response time and talk time, each defined by the dashboard rule it copies.
- **Any slice the meeting asks for**: day, week, month or custom, against up to four earlier periods cut to the same day, by destination and tenure.

### Keep notes and control who sees them

- **Shared notes per section**: key pointers and support required, seen by everyone in that business unit. A new month starts blank.
- **A note log**: each save becomes a permanent row with its meeting date and time, filtered by business unit and view.
- **Scoped per head**: a separate, logged sign-in, and each business head and manager sees only their unit. Founders, the CBO and the finance head see all three. Every data, notes and log endpoint checks the unit on the server.
- **Previews before live**: each head reviews a static preview of their unit before one switch takes a view live.

### Fill the founders' workbook in one click

- **The Founder's Review button** on the BU1 and BU2 [sales dashboard](sales-dashboards.md) downloads the approved Excel template, filled: target vs achievement, efficiency by tenure band, revenue, margin by component, and the funnel.
- **Ten columns per block**: four weeks, month to date, the same days last month and four full months, for each destination plus a unit total.
- **Locked down** to admins and an executive allowlist on the server, with every download logged.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-business-weekly-bu2.jpg"><img src="../assets/screens/leadership-business-weekly-bu2.jpg" alt="Another business unit's brief with rolling weekly columns, to see which way each country is moving."></a><br><sub>Another business unit's brief with rolling weekly columns, to see which way each country is moving.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-business-target-drill.jpg"><img src="../assets/screens/leadership-business-target-drill.jpg" alt="Target vs achievement drilled from the country behind pace to its team leads and one team's sellers, last month's same days in brackets, with the notes box and Save to note log."></a><br><sub>Target vs achievement drilled from the country behind pace to its team leads and one team's sellers, last month's same days in brackets, with the notes box and Save to note log.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-business-bu3-custom.jpg"><img src="../assets/screens/leadership-business-bu3-custom.jpg" alt="A custom date range shown next to month to date for the long-haul business unit."></a><br><sub>A custom date range shown next to month to date for the long-haul business unit.</sub></td>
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

- **Data.** Bookings and revenue come from the canonical bookings table behind the Looker Studio revenue dashboards, mirrored into Postgres. The CRM gives leads, the funnel and response times; dialer and WhatsApp logs give talk time; the monthly plan gives targets and rosters.
- **Own store.** Notes, the note log and passwords live in our own Neon store, because the company database is read-only for analytics.
- **Refresh and deploy.** Computed live per request and held for a few minutes; Update data forces a rebuild. Closed months are frozen into files, so they open instantly. One Vercel project serves the pages and the Python API.
- **Net booking value.** The booking value with GST and tax collected at source taken back out. That tax depends on destination and booking date. From August 2026 a per-deal flag changed how the flight leg is taxed, so the margin query joins that flag for every deal rather than guessing from the date.
- **Pace.** Month-to-date target = the month's target × working days elapsed ÷ working days in the month, Monday to Saturday, minus company holidays.
- **Sellers and time.** Sellers are people with a target on the month's roster; calling team leads count. Every timestamp is in IST.

## Hard parts

**Matching the workbook and Looker to the decimal.** My first margin build summed component prices to get net booking value. Component margins matched the workbook; the total did not, and only Maldives, which carries no tax at source on land, tied. Looker unwinds the taxes from the booking value instead. I switched to that and calibrated every margin against the closed months before trusting the live one. Two guards stayed: a component cost far above the deal's own booking value is dropped and counted, and a banner appears whenever component margins stop adding back to the total.

**Two honest values for one deal.** The sales dashboards pay incentives on what the seller sold. Leadership reports what the customer finally booked. Both are right for their job. I kept both, labelled the difference on the page, and later gave the BU1 view's country totals the Leadership basis with a "booked outside these teams" line, so the two reconcile on screen.

**Fresh enough without being slow.** The bookings mirror runs minutes behind the CRM, so "booked today" under-counted. A live top-up reads the newest confirmations straight from the CRM. Then I found the opposite error: a deal confirmed in the CRM but never sold in the itinerary builder counted as booked. Now a confirmation counts only if the deal reached the bookings table or carries a sale time. Closed months took most of a minute each, so I freeze them.

**A pace number people believe.** I moved the month-to-date target from calendar days to working days after a public holiday made a week look bad. When the target was later questioned, I checked it against the rule before changing anything. It was right. It looked high because today counted as a full working day while today's bookings were still coming in. I explained that instead.

## How it evolved

- **July 2026**: a private Control Tower for the CBO, organised around the CBO's questions. Its workbook views moved into the BU1 and BU2 dashboards as executive tabs, with margin corrected to Looker's definition the same week.
- **August 2026**: the first Founder's Review export. Late in the month the tabs left the sales dashboards for a standalone Leadership site.
- **September 2026**: the button fills the founders' approved template. Month-to-date target on working days. The August flight tax rule in every margin path.
- **October 2026**: calling team leads counted as sellers, tenure-wise ARPS, passwords in our own store.
- **November 2026**: Leads and Funnel sections. The Business and NPS views, previewed per unit, reworked after a review with the CBO and the business heads, and switched live late in the month.
- **December 2026**: finance head given full access.

## My role

I owned this end to end. I scoped each view with the CBO and the business heads, wrote the queries and the page, and reconciled every number against the management workbook, Looker Studio and the sales dashboards before anyone saw it. I run the access list, the monthly rollover and the fixes, and I shape each new section from what leaders ask in the review meetings.
