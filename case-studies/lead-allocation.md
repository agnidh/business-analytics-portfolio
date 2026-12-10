# Lead allocation dashboard

A day-by-day view of where every new lead went (created, cleared for sale, handed to a seller, booked or lost) and how that compares with the leads each destination asked for, built for the founders, the CBO, business heads and sales managers.

`Status: Live since July 2026` · `Users: founders, CBO, business heads, sales managers` · `Stack: Python on Vercel, Postgres (CRM mirror), the allocator's API, Chart.js, ExcelJS`

![Leads allocated on three chosen days, from creation and the bot's filter through to still in funnel, booked or lost, with how late each was allocated.](../assets/screens/lead-allocation-funnel.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Leads arrive all day, mostly from Instagram and Facebook ads. An automatic allocator, built and run by the tech team, hands them to sellers in batches through the working day. Before a lead reaches anyone it has to pass two gates. It must be serviceable (a destination, a valid number of adults), and a voice bot (an automated qualifying call) must not have disqualified it. Each seller has a daily lead count, and a seller marked inactive gets nothing.

So when a business head said "my team didn't get enough leads yesterday", there were at least four possible answers. Marketing didn't deliver. The bot held leads back. Sellers were switched off. Or leads were sitting unallocated in a buffer. Nobody could tell which, quickly.

The existing tools didn't help. The CRM shows one lead at a time. The allocator's own screen showed a live buffer count and nothing about yesterday. Metabase and Looker Studio counted leads by creation date, but a lead is often allocated a day or two after it is created, so their numbers never matched what sellers saw in their queues. And the monthly plan sets how many leads each destination should receive per working day (the "Asked" number), but nothing set Asked against what was actually deliverable and delivered.

## What it does

### Choose the window

- **Allocation-day filter**: pick single days from a calendar (each becomes a removable chip) or a from-to range. "All days" returns to the current month. Every number on the page follows the leads allocated on those days.
- **Destination toggle**: Overall or one destination at a time.
- **Update data**: rebuilds everything from the database on demand. The page paints its last baked snapshot instantly, then pulls live data on its own when it opens.
- **History**: earlier months are merged in from frozen monthly bakes, so the funnel and the charts can reach back. Cards that depend on that month's seller roster grey out for earlier windows, with a note saying why.

### Read the funnel

- **Allocation funnel**: leads created on those days, then allocatable (serviceable and past the bot) against filtered out, then still being qualified by the bot, then allocated. The allocated box splits roster sellers from everyone else and carries chips for allocation lag (same day, one day, two days, older) and for destination mix. After that: the buffer still waiting from those days, then still in the funnel, booked already and marked lost, and finally lost with the reason "Not a couple lead".
- **Why leads were filtered**: the filtered box lists every not-serviceable reason with its count, plus bot disqualifications, so invalid leads are visible rather than silently missing.

### Understand the allocated leads

Every card below has a Graph / Table switch and its own CSV export. A grey "convert" line shows the share of each bucket that has booked so far. Clicking a bar or a row opens its destination split.

- **Allocation lag**: how long after creation each lead was allocated.
- **Departure date**: how far from allocation the couple plans to travel, from "within a month" to "four months or more", plus leads with no date captured.
- **Lead score at allocation**: the score the lead had when it was allocated, not its score today. Admins only; managers see "Not enabled".
- **Lost reasons**: share of lost leads by reason, with "Not a couple lead" highlighted.
- **Pax mix at allocation** (pax = number of travellers): couples, couples with children, larger groups, odd numbers and solo travellers, as the system knew them at the moment of allocation. The children, odd and solo buckets open a **"why was this allocated?" pop-up** that sorts each such lead into a category: allowed by rule, trusted source (inbound call, referral), customer changed the value after the form, a gate miss on the original form, or Maldives (exempt by design). Each lead is listed by name so a manager can check it in the CRM.
- **Connect attempt tracking**: which call attempt the lead was on when the seller moved it to itinerary creation. A callback counts as its own attempt.
- **When do serviceable leads arrive?**: demand by the hour leads were created, switchable between hourly, three-hour windows and overlapping shifts. The shift view marks the overnight window that no shift covers.

### Check supply against the plan

- **Daily trend**: one row per creation day with Asked (the lead plan), Allocatable, Capacity (the sum of daily lead counts of sellers marked active that evening, read from the history kept by [Seller Config](seller-config.md)), Allocated, Buffer, and "Of allocated: spillover" (leads created in an earlier month). Asked and Capacity are zero on Sundays.
- **Detailed report**: one button builds a multi-tab Excel workbook in the browser. There is a day-wise tab per destination, an overall day-wise tab, an overall by-destination tab, a non-roster allocations tab, a live allocatable snapshot, and a notes tab that defines every column. It follows the selected window, so it always matches the page.
- **Allocatable leads, live**: the allocator's own count of leads waiting right now (not with a seller, serviceable, not disqualified, not held by the voice bot, last enquiry within three weeks), by destination. It matches the buffer chips managers see in the allocator's screen and ignores the day filter.

### Find the person

- **Seller table**: every roster seller with destination, team lead, manager and tenure band; leads allocated, pax mix, still in funnel, lost, "not a couple" and booked. Search by seller, team lead or manager, sort any column, export the filtered view as CSV.
- **Non-roster assignees**: leads that went to managers, team leads or people who have left, with its own CSV.

### Behind the scenes

- **Definitions & methodology**: a collapsed section at the foot of the page that explains each rule in plain words.
- **Admin diagnostics** (read-only): a check of table rows against distinct leads, and a route that rebuilds a past window's cells for history re-bakes.
- **Feed for [Ask Dory](ask-dory.md)**: the same data, read-only, for the leadership question-answering assistant, so "what did Maldives ask for and get this week?" returns the dashboard's numbers, including spillover from last month.
- **Cross-links**: a top bar links to the sales dashboards, the review tools, the funnel report and Seller Config, showing only what each viewer can open.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/lead-allocation-daily-trend.jpg"><img src="../assets/screens/lead-allocation-daily-trend.jpg" alt="Day by day for one destination, the leads asked for against what was deliverable, what active sellers could take and what was allocated, next to the lead score at allocation."></a><br><sub>Day by day for one destination, the leads asked for against what was deliverable, what active sellers could take and what was allocated, next to the lead score at allocation.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/lead-allocation-why-allocated.jpg"><img src="../assets/screens/lead-allocation-why-allocated.jpg" alt="Leads that should not normally reach a seller, each sorted into a reason and listed with its deal ID for a check in the CRM."></a><br><sub>Leads that should not normally reach a seller, each sorted into a reason and listed with its deal ID for a check in the CRM.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/lead-allocation-arrivals.jpg"><img src="../assets/screens/lead-allocation-arrivals.jpg" alt="When serviceable leads arrive, set against the overlapping shifts and the overnight window nobody covers, beside the call attempt each lead moved forward on."></a><br><sub>When serviceable leads arrive, set against the overlapping shifts and the overnight window nobody covers, beside the call attempt each lead moved forward on.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/lead-allocation-sellers.jpg"><img src="../assets/screens/lead-allocation-sellers.jpg" alt="Per seller for one destination, the leads each was given with their pax mix and where they stand now, plus leads that went off the roster and the live buffer."></a><br><sub>Per seller for one destination, the leads each was given with their pax mix and where they stand now, plus leads that went off the roster and the live buffer.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Data.** The Postgres mirror of the CRM (lead master, stage log, task log, lead score events), the allocator's live "allocatable leads" endpoint, Seller Config's history for daily capacity, and the monthly roster for team structure. The lead plan comes from the month's plan Google Sheet, stored as a small file per month.
- **Refresh.** Live rebuild when the page opens and on Update data. A scheduled job rebuilds the fallback snapshot every morning and redeploys it. Python serverless function on Vercel, pinned to the Mumbai region.
- **Access.** The same sign-in as the sales dashboards. Admins (business-head level and up) see everything. A named list of managers can open it without the lead-score card.
- **Definitions in plain words.**
  - *Serviceable* is the CRM's own flag: a destination, valid adults, an even number of adults (Maldives exempt), and since late August 2026 children accepted in every destination. The flag freezes once a lead is allocated and is never re-scored, so each past day keeps the rule that applied that day.
  - *Allocatable (deliverable)* = serviceable, minus bot-disqualified, minus leads the bot is still qualifying.
  - *Booked* = the lead has reached any operations stage. *Lost* = its latest stage is Lost, or the CRM flags it lost.
  - The daily ask is set against allocatable leads, never against leads generated, and never against Seller Config capacity.
  - One row per lead, always. All times IST.

## Hard parts

- **A buffer the dashboard could not compute.** The allocator decides what is "allocatable" partly from voice-bot tables our read-only login cannot see. My first version rebuilt the rule in SQL and overstated the pool badly, so I put the affected card behind a visible "approximations" notice rather than show a confident wrong number. Then I found the allocator's own endpoint and read the count from it. The box now matches the allocator's screen exactly, and if the endpoint is down the box says so instead of guessing.
- **The source table was being reloaded under us.** The CRM sync wipes and reloads the lead table rather than updating it. A bake that ran during a reload saw old and new copies of the same leads, and one month's numbers came out far too high. I first blamed repeat enquiries; a row-level check proved me wrong, and I said so in the notes. The fix was one row per lead on this dashboard and then on every other dashboard that read the table, plus an admin check that reports how many duplicates were dropped. I asked the tech team to make the reload atomic.
- **Rules change; history must not.** When the allocator started accepting children in every destination, the counts needed no change (the flag is historic), but the explanation layer still called those leads exceptions. I found the exact switch-over date in the data and gated the explanations on it. Days before it keep the old categories.
- **Two sellers with the same name.** The CRM writes owner names, and two sellers shared one. Name matching couldn't pick, so both sellers' leads fell into "non-roster". I pinned namesakes by CRM owner ID, in both ID systems the CRM has used, resolved against that month's roster.
- **Capacity history from two logs.** Daily capacity comes from the allocator's settings log. When that log paused in mid-November, capacity froze while sellers kept being switched on and off. Seller Config had been writing its own full snapshots all along. The dashboard now takes the newer of the two for each day.
- **The plan lived in the page.** The monthly lead plan was a constant inside the page's JavaScript, so Ask Dory couldn't read it and once answered with capacity instead of the ask. I moved the plan into a data file served with the payload, added spillover from earlier months, and made the monthly step "copy the plan sheet's column into the file".

## How it evolved

- **July 2026**: first version: an allocation-day funnel with lag, pax, score, lost reasons and a seller table for the July roster, behind the sales sign-in.
- **August 2026**: buffer read live from the allocator, matching its screen; the "approximations" notice removed; August Asked targets added; the detailed Excel export re-enabled with corrected column names; bot stages ("being qualified" against "allocatable") split out.
- **September 2026**: the children rule time-gated in the explanations; daily capacity read from Seller Config; links to Seller Config and the review tools.
- **October 2026**: Japan added; the long-haul business head and named managers given access without the lead-score card; namesake pins; one row per lead; lead score taken at allocation. A conversion-definition change meant for another page landed here by mistake and was reverted within hours. Sign-in accounts moved to our own store.
- **November 2026**: capacity from the newer of two logs; mid-month joiners added to the roster as they came on the floor.
- **December 2026**: the lead plan moved into a data file read from the plan sheet; a spillover column in the daily trend, its CSV and the Excel report; a read-only feed for Ask Dory.

## My role

I scoped it with the CBO and the business heads, worked out the definitions with the tech team's allocator rules, and built the data pipeline, the page and the exports. I validated it against the allocator's own screen and the CRM, and I run it: monthly plan and roster updates, access, and fixes when the source systems change underneath it.
