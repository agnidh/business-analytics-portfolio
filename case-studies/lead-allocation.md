# Lead allocation dashboard

A day-by-day view of where every new lead went (created, cleared for sale, handed to a seller, booked or lost) and how that compares with the leads each destination asked for, built for the founders, the CBO, business heads and sales managers.

`Status: Live since July 2026` · `Users: founders, CBO, business heads, sales managers` · `Stack: Python on Vercel, Postgres (CRM mirror), the allocator's API, Chart.js, ExcelJS`

![Leads allocated on three chosen days, from creation and the bot's filter through to still in funnel, booked or lost, with how late each was allocated.](../assets/screens/lead-allocation-funnel.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Leads arrive all day, mostly from Instagram and Facebook ads, and an allocator run by the tech team hands them to sellers in batches. A lead must first be serviceable (a destination, a valid number of adults) and not disqualified by a qualifying voice bot. Each seller has a daily lead count; an inactive seller gets nothing.

So when a business head said "my team didn't get enough leads yesterday", there were at least four possible answers: marketing didn't deliver, the bot held leads back, sellers were switched off, or leads sat unallocated in a buffer. Nobody could tell which, quickly: the allocator's screen showed a live buffer and nothing about yesterday. Metabase and Looker Studio counted by creation date, which never matched sellers' queues, because a lead is often allocated a day or two later. And nothing set the monthly plan's "Asked" number per destination against what was deliverable and delivered.

## The design idea: count by the day a lead was allocated

Every number follows the leads allocated on the chosen days, which is what sellers see in their queues. The plan's Asked is set against allocatable leads, never leads generated or seller capacity. Side by side, those numbers place each shortfall where it belongs: marketing, the bot, switched-off sellers, or a buffer still waiting.

## What it does

### Read the funnel

- **Allocation funnel**: created, allocatable against filtered out, still with the bot, allocated, then the buffer, still in the funnel, booked and lost. The allocated box splits roster sellers from everyone else, with chips for allocation lag and destination mix.
- **Why leads were filtered**: every not-serviceable reason and bot disqualification, counted, so invalid leads are visible rather than missing.
- **Any window**: single days or a range, Overall or one destination, earlier months merged from frozen monthly bakes.

### Understand the allocated leads

- **Lag, departure date, lead score and lost reasons**, each with the share of the bucket booked so far. Lead score is the score at allocation, for admins only.
- **Pax mix with a "why was this allocated?" pop-up**: children, odd-number and solo leads sorted into allowed by rule, trusted source, value changed after the form, a gate miss, or Maldives (exempt by design), each named so a manager can check it in the CRM.
- **Connect attempts and arrival hours**: the call attempt on which a lead moved to itinerary creation, and demand by hour against shift cover.

### Check supply against the plan

- **Daily trend**: Asked, Allocatable, Capacity (active sellers' daily counts, from [Seller Config](seller-config.md)'s history), Allocated, Buffer and spillover from earlier months, one row per day.
- **Allocatable leads, live**: the allocator's own count of leads waiting now, by destination, matching its screen.
- **Detailed report**: a multi-tab Excel workbook for the selected window, every column defined.

### Find the person

- **Seller table**: every roster seller with team lead, manager and tenure, and their allocated, in-funnel, lost and booked counts, searchable and exportable. Leads that went to managers, team leads or leavers sit in their own table.
- **Feed for [Ask Dory](ask-dory.md)**: the same data, read-only, for the leadership question-answering assistant, so "what did Maldives ask for and get?" returns the dashboard's numbers.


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

- **Data**: the Postgres mirror of the CRM (leads, stage and task logs, lead score events), the allocator's live endpoint, Seller Config's history, the monthly roster and the month's lead plan.
- **Refresh**: a live rebuild on open and on Update data; a morning job redeploys the fallback snapshot.
- **Access**: the sales dashboards' sign-in; business-head level and up see everything, named managers all but the lead-score card.
- **Serviceable** is the CRM's own flag. It freezes once a lead is allocated, so each past day keeps the rule that applied that day.
- **Allocatable** is serviceable, minus bot-disqualified, minus leads the bot is still qualifying. **Booked** means the lead reached any operations stage. One row per lead, all times IST.

## Hard parts

- **A buffer the dashboard could not compute.** The allocator decides what is allocatable partly from voice-bot tables our read-only login cannot see. My first version rebuilt the rule in SQL and overstated the pool badly, so I put the card behind a visible "approximations" notice rather than show a confident wrong number. Then I found the allocator's own endpoint and read the count from it. The box now matches the allocator's screen exactly, and says so when the endpoint is down.
- **A source table reloaded under us.** The CRM sync wipes and reloads the lead table. A bake during a reload saw old and new copies of the same leads, and one month came out far too high. I first blamed repeat enquiries; a row-level check proved me wrong, and I said so in the notes. The fix was one row per lead here and on every dashboard that read the table, plus an admin check that reports duplicates dropped, and I asked the tech team to make the reload atomic.
- **Rules change; history must not.** When the allocator started accepting children in every destination, the counts needed no change, because the flag is historic, but the explanations still called those leads exceptions. I found the switch-over date in the data and gated the explanations on it.
- **Capacity history from two logs.** Daily capacity came from the allocator's settings log. When that log paused in mid-November, capacity froze while sellers kept being switched on and off. Seller Config had been writing full snapshots all along, so each day now takes the newer of the two.

## How it evolved

- **July 2026**: an allocation-day funnel with lag, pax, score, lost reasons and a seller table, behind the sales sign-in.
- **August 2026**: the buffer read live from the allocator; Asked targets; the Excel export; bot stages split out.
- **September 2026**: the children rule time-gated in the explanations; daily capacity from Seller Config.
- **October 2026**: Japan added; access for named managers; namesakes pinned by CRM owner ID; one row per lead; lead score at allocation.
- **November 2026**: capacity from the newer of two logs; mid-month joiners added as they came on the floor.
- **December 2026**: the lead plan moved from the page's code into a data file, after Ask Dory once answered with capacity instead of the ask; a spillover column; the Ask Dory feed.

## My role

I scoped it with the CBO and the business heads, worked out the definitions with the tech team's allocator rules, and built the data pipeline, the page and the exports. I validated it against the allocator's own screen and the CRM, and I run it: monthly plan and roster updates, access, and fixes when the source systems change underneath it.
