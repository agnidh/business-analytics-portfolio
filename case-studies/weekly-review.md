# Weekly seller review tools

Two review tools, one for BU1 and one for BU2, that a business head and the team leads use to run the weekly seller review: the numbers prepared per seller, today's plan, sales hygiene, and a structured audit of the seller's calls.

`Status: Live since July 2026 (BU2 since August 2026)` · `Users: business heads, managers, team leads, leadership` · `Stack: Python serverless on Vercel, Postgres, Neon, vanilla HTML/JS`

![Today's commit, frozen for the day: which leads are still in commit, which dropped out, where they are now and why they were lost.](../assets/screens/review-commit-drill.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Every week the BU1 business head sat down with each team and went seller by seller: target against what was booked, week by week, whether the funnel was healthy, what the seller planned to close today, discount and margin. The review ran from a spreadsheet with a fixed layout, filled in by hand. Anything filled in by hand can drift from the dashboard the sellers look at every day, and then the review argues about the number instead of the seller.

The sales dashboards answer "where is the month right now". A review needs more than that. It needs the month broken into weeks, with last week's shortfall added to this week's target. It needs the small hygiene counts (leads parked too long at a stage, tasks closed without a call) that explain a bad week. And it needs a record: what was agreed with a seller, whether the number moved afterwards, and how the seller actually sounds on a call.

## What it does

### Prepare the numbers for the meeting

- **Overview**: business head, country, team lead and seller rows. Clicking a team lead opens their sellers, sorted worst achievement first, so the conversation starts where it is needed. Every column header sorts.
- **Target vs achieved (through yesterday)**: target, booked, achievement, trend and trend as a share of target. The headline stops at yesterday so it does not jump while today's bookings come in. Colour sits on the trend alone, in six bands from zero to well ahead.
- **Weekly targets with carry-over**: each week's target is the month's target pro-rated by the week's working days, plus whatever the previous week fell short. The carried amount shows under the target, so a seller sees exactly why this week's number is higher.
- **Achievement tags**: Rockstar, Ahead, On track, Need help, Critical, banded on the same trend figure the row shows, so the tag never disagrees with the number next to it. A tag filter pulls everyone in one band.
- **Last seven days**: bookings (or revenue) per day for the past week. A day with nothing reads as a red dash, not a zero, so gaps stand out.
- **Team efficiency**: for each team lead and country, how many sellers sit in each trend band.
- **Health metrics**: first response time, revenue, AOV, discount and margin. Discount and margin turn red at the same thresholds the incentive deducts on, so a red cell on the review means a deduction on the payout.
- **Funnel view** (toggle): leads and the share reaching Sent, Customisation and Commit, plus conversion, coloured red, yellow or green against the parent level.
- **Filters**: team lead, destination, tenure, tag and a free-text box that matches a seller or team lead. Header and filter bar stay pinned while the tables scroll.

### Plan today

- **Daily Plan (today only)**: target to date, deficit, RRR (required run rate per working day), prospects, commit and booked today. Click the RRR to reveal the run rates needed for the next incentive slab and one above it.
- **Prospects, Commit and Booked drill-downs**: each opens the leads behind it, with lead name, seller and team lead, and exports to CSV. Prospects shows when each lead turned hot and the last contact. Commit is frozen for the day and shows which leads are still in commit, which dropped out today, their current status and lost reason. Booked tags each booking as a morning commit or a working-hours booking.
- **Booked today against RRR**: green when today's bookings meet the run rate, yellow when close, red otherwise.

### See the trend week by week

- **Deep Dive**: leads, first response time and the share reaching Sent, Customisation and Commit, plus conversion, each for the month and for every week, at every level. Weeks are Monday-to-Sunday calendar weeks folded into four, so each month always shows the same four columns.

### Check the hygiene behind the numbers

- **Input Metrics**: a manager tab with one row per team lead (open for sellers, worst hygiene first). It counts, per stage: new leads allocated, first calls made more than half an hour late, leads still waiting on an overdue first call, average talk time on new leads, leads parked at "create itinerary" for more than two hours, P75 time to build the first itinerary, leads overdue in Sent (BU1) or marked lost too soon (BU2), leads with several PDFs sent but still in Sent, leads in customisation, hot or commit for more than three days, leads that reached customisation on a single PDF, and leads committed but never booked. Columns marked "live" are a right-now snapshot. Every count opens the leads behind it, and the counts reconcile with the dashboard's deep-dive flags.

### Audit the calls

- **New call audit**: a team lead or the business head listens to a recording and scores it. Typing the lead ID pulls the live lead (customer, current stage, owner) and fills in the seller, team lead and destination; it warns when the owner is not on that BU's roster. Eight parameters (opening and rapport, discovery, pitch, objection handling, urgency and next step, compliance, tone, CRM hygiene), each rated N/A, Weak, Average or Good. A live gauge shows the score as you go, leaving N/A out of the base.
- **Follow-up and red flags**: an audit can require a follow-up with a due date, or raise a red flag with one or more types (over-promising, tone, wrong price or policy, compliance, other) and a note for the seller's team lead. Coaching feedback goes in its own box.
- **Audit log**: counts of audits, average score, red flags and follow-ups due; filters by destination, team lead, seller, call dates and red flags only; each row expands to the full scorecard; follow-ups are marked resolved; CSV export.

### Keep a record between meetings

- **Actions register (July to August 2026)**: an action was raised against a seller and tied to one or more metrics, with the seller's team lead as owner. The metric's value was stamped at that moment, so the next review could ask "did it work?" and not only "did you do it?". Open actions rolled forward into every later week with a week-by-week trail. Owners added remarks as an append-only thread, so nobody's earlier note was lost. Actions were closed or dropped, never deleted.
- When the business head rebuilt the review on their new template in August 2026, they asked for the register to come off the screen. Its data and the code behind it are kept. Today the follow-ups recorded in the tool are the call audit's.

### Months, ranges and freshness

- **Month chips**: the live month, and each closed month marked "(review)", a fixed full-month view with the daily plan switched off.
- **Custom date range**: any start and end date, run live. The per-week columns and the daily plan drop away, because they don't mean anything for an arbitrary range.
- **Update data**: rebuilds the live month. The page also refreshes itself when the morning snapshot is more than half an hour old. The header shows working days done and left.

### BU2 Review Tool

The same tool for Bali and Vietnam, measured in revenue: target, achievement, trend, run rate, deficit and the last-seven-days strip are in revenue, while leads, prospects and commits stay counts. Its discount and margin are the BU2 dashboard's (total margin, not BU1's land margin).

### Access

Both tools sit behind the same sign-in as the dashboards. The link appears on the BU dashboard for a named list: the business head, leadership and that BU's team leads. Long-haul sellers who open the BU2 tool are sent to BU3, as on the BU2 dashboard.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/review-overview-team-open.jpg"><img src="../assets/screens/review-overview-team-open.jpg" alt="Overview: click a team lead and their sellers open below, worst achievement first, with target, trend and the last seven days."></a><br><sub>Overview: click a team lead and their sellers open below, worst achievement first, with target, trend and the last seven days.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/review-input-metrics-drill.jpg"><img src="../assets/screens/review-input-metrics-drill.jpg" alt="Input Metrics: every hygiene count opens to the leads behind it, here the leads parked at create itinerary for over two hours."></a><br><sub>Input Metrics: every hygiene count opens to the leads behind it, here the leads parked at create itinerary for over two hours.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/review-deep-dive-review-month.jpg"><img src="../assets/screens/review-deep-dive-review-month.jpg" alt="Deep Dive on a closed month in review mode: leads, first response time and each funnel step for the month and for every week, at every level."></a><br><sub>Deep Dive on a closed month in review mode: leads, first response time and each funnel step for the month and for every week, at every level.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/review-audit-new.jpg"><img src="../assets/screens/review-audit-new.jpg" alt="A new call audit, filled in but not saved: eight parameters rated, a live score gauge, a red flag with its type and coaching feedback."></a><br><sub>A new call audit, filled in but not saved: eight parameters rated, a live score gauge, a red flag with its type and coaching feedback.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/review-audit-detail.jpg"><img src="../assets/screens/review-audit-detail.jpg" alt="The audit log with its summary strip and filters; a flagged audit opened to its full scorecard."></a><br><sub>The audit log with its summary strip and filters; a flagged audit opened to its full scorecard.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu2-review-deep-dive.jpg"><img src="../assets/screens/bu2-review-deep-dive.jpg" alt="The BU2 review tool's Deep Dive, with one team lead opened to their sellers."></a><br><sub>The BU2 review tool's Deep Dive, with one team lead opened to their sellers.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**The dashboards' own pipeline.** The tools call the pipeline behind the [BU sales dashboards](sales-dashboards.md) once for each elapsed week and once for the month to date, then shape the result into business head, country, team lead and seller levels. Discount and margin come out of the same functions as the dashboards, so they are identical by construction. A single setting switches the code between bookings (BU1) and revenue (BU2).

**Refresh.** A snapshot is baked every morning and served instantly. When it is older than half an hour the page pulls live data, built inside the request and cached briefly. Closed months are frozen to their own files at the monthly rollover, so opening one is instant.

**Weekly target rule.** Week N's target is the month target pro-rated to the week's working days, rounded up, plus the shortfall carried from week N minus one. It runs separately at every level, so a team lead's target is their team's own pro-rated target and the carry always equals the deficit shown the week before.

**Writes.** Call audits, actions and remarks are saved in our own Neon database. The company database has been read-only for analytics since October 2026.

**Rules shared with the dashboards.** Working days are Monday to Saturday minus company holidays. Times are IST. Test deals are excluded. Credit follows the CRM assignee, judged against the roster of the month being reviewed.

## Hard parts

**A target that carries shortfalls.** The first version carried each seller's shortfall forward and summed the sellers to get the team. It looked right and wasn't. Rounding up each seller and then adding gave a team lead a bigger target than their team's own share of the month. And because every seller's carry was floored at zero, an over-achiever could never offset a seller behind, so the carry on a team row never matched the deficit shown the week before. I moved the carry to run on each level's own target and deficit. Now every carry equals the visible deficit it came from.

**Rates that came out impossible.** An early commit-to-booking rate paired today's commit snapshot with a whole week's bookings and showed more bookings than commits. The fix was to say, for every rate, what it is a share of. A cohort rate (of the leads allocated this week, how many committed) can never pass the whole. An activity count (commitments made this week, from leads of any age) can, and the business head chose that basis for Commit so the review matches the dashboard's booking count. Putting one basis over the other in a single ratio is what produced the nonsense.

**The same number as the dashboard.** The BU2 tool started as a fork of BU1's. It kept BU1's list of which destinations show discount and which show margin, so every BU2 row read blank for both while the BU2 dashboard showed real figures. I moved both tools onto the dashboard's own discount and margin functions, took the destination lists from the roster, and checked them by running the same window through the dashboard and the tool side by side. When the two later disagreed, it was a difference in bake time, not in formula.

**A number that "never changes".** A manager said a figure on the review never moved during the day. They were right: the tool only refreshed when the morning bake was a full day old, so the morning numbers stayed on screen until evening. It now pulls live data whenever the snapshot is more than half an hour old.

**Closed months that timed out.** The "(review)" chips for past months rebuilt the whole month inside one request, and under load that ran past Vercel's five-minute limit and failed. Around the same time, a one-off deploy baked the BU2 tool in bookings mode, so it opened with the BU1 label. I now freeze each closed month to its own file at the rollover, the bake script refuses to write a file whose mode doesn't match its tool, and the header label follows the data on screen.

**A flag that blamed the seller for the CRM.** "Task marked, no call" fires when a seller closes a call task with no call of their own near it. One seller was flagged although they had called. The CRM had closed their callback task automatically when they moved the lead to the next stage, more than an hour after a real conversation. The flag now skips a task closed in the same moment as a stage move, when the seller had a connected call with that customer in the day before. Moves to Lost still flag, and so does skipping a scheduled call.

## How it evolved

- **July 2026**: first version for the BU1 business head, built from their weekly review spreadsheet. Several rounds of their feedback in the first two days: bookings instead of revenue as the target, colour only on the trend, weekly targets that carry shortfalls, a daily plan with commit and booked drill-downs, and an actions register with frozen baselines.
- **August 2026**: run rate against an internal stretch target. Review link opened to BU1 team leads. Action form reworked (team lead as owner, seller search, several metrics at once). Then a full rebuild on the business head's new template: Overview, Deep Dive and Call Audit; calendar weeks; "through yesterday"; achievement tags; custom date ranges; the actions register taken off the screen. The BU2 Review Tool launched the same month, in revenue, for the BU2 head and their team leads.
- **September 2026**: Input Metrics tab, matching the dashboards' deep-dive flags. Both tools moved onto the dashboards' discount and margin calculation, fixing the blank BU2 columns.
- **October 2026**: live refresh when the snapshot is half an hour old. "Overdue in Sent" column for BU1. Commit frozen for the day with the dropped-out split, as on the dashboards. Long-haul sellers redirected to BU3. Audits, actions and remarks moved to our own database.
- **November 2026**: the itinerary-build clock counts connected WhatsApp calls; app-made itineraries no longer count as the seller's PDFs.
- **December 2026**: closed months frozen to files; header follows the data; "Task marked, no call" stops flagging tasks the CRM closed itself.

## My role

I built both tools from the business heads' own review sheets and iterated with them meeting by meeting, often several rounds in a day. I wired them to the dashboards' pipeline so the review and the floor see the same numbers, designed the call audit from the head's sample tracker, validated the numbers against the BU dashboards, and run the monthly freeze, roster changes and fixes.
