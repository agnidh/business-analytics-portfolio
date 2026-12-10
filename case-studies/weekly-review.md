# Weekly review tools

Two review tools, one for BU1 and one for BU2, that a business head and the team leads use to run the weekly seller review: the numbers prepared per seller, today's plan, sales hygiene, and a structured audit of the seller's calls. They run on the sales dashboards' own numbers, so the meeting talks about the seller, not about whose figure is right.

`Status: Live since July 2026 (BU2 since August 2026)` · `Users: business heads, managers, team leads, leadership` · `Stack: Python serverless on Vercel, Postgres, Neon, vanilla HTML/JS`

![Today's commit, frozen for the day: which leads are still in commit, which dropped out, where they are now and why they were lost.](../assets/screens/review-commit-drill.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Every week the BU1 business head sat with each team and went seller by seller: target against booked, week by week, funnel health, today's plan, discount and margin. The review ran from a hand-filled spreadsheet. Anything filled in by hand drifts from the dashboard sellers look at every day, and then the review argues about the number instead of the seller.

A review also needs what a live dashboard does not give: the month in weeks, with last week's shortfall added to this week's target; the small hygiene counts that explain a bad week; and a record of how the seller actually sounds on a call.

## The design idea: the dashboard's numbers, shaped for a meeting

The tools call the pipeline behind the [BU sales dashboards](sales-dashboards.md) once for each elapsed week and once for the month to date, so discount, margin and bookings match the floor by construction. What the review adds is shape: weeks with carry-over, a plan for today, hygiene counts that explain a number, and a call audit.

## What it does

### Prepare the numbers for the meeting

- **Target against achieved, through yesterday**: business head, country, team lead and seller rows, sellers worst first. The headline stops at yesterday so it does not jump while today's bookings come in.
- **Weekly targets with carry-over**: each week's target is the month's pro-rated by working days, plus whatever the previous week fell short. The carried amount shows under the target, so a seller sees exactly why this week's number is higher.
- **Achievement tags**: banded on the trend figure the row shows, so tag and number never disagree.
- **Health metrics**: first response time, revenue, AOV, discount and margin, which turn red at the incentive's deduction thresholds, so red on the review means a deduction on the payout.
- **Week-by-week deep dive**: leads, first response and stage reach, for the month and every week.

### Plan today

- **Daily plan**: target to date, deficit, required run rate, prospects, commit and booked today, coloured against the run rate, which opens to the pace the next two incentive slabs need.
- **Drill-downs** behind prospects, commit and booked, with CSV export. Commit is frozen for the day and shows which leads dropped out today, and why.

### Check the hygiene behind the numbers

- **Input Metrics**: per team lead, then per seller, worst first: late first calls, leads parked at itinerary creation, P75 time to the first itinerary, leads overdue in Sent, customisation on a single PDF, commits never booked. Every count opens its leads and reconciles with the dashboard's flags.

### Audit the calls

- **Structured call audit**: a team lead or the business head scores a recording on eight parameters, from opening and discovery to objection handling, compliance and CRM hygiene. The lead ID pulls in the live lead, seller and team lead.
- **Follow-ups and red flags**: an audit can require a follow-up with a due date or raise a red flag (over-promising, tone, wrong price or policy, compliance) for the seller's team lead.
- **Audit log**: average score, red flags and follow-ups due, each row opening the full scorecard.

### Keep a record between meetings

- **Actions register (July to August 2026)**: each action tied to metrics, owned by the seller's team lead, with the metric's value stamped when raised, so the next review asked "did it work?" and not only "did you do it?". Since the August rebuild, follow-ups live in the call audit, and the register's data is kept.

### BU2 Review Tool

- **The same tool for Bali and Vietnam**, measured in revenue, with the BU2 dashboard's total margin. Long-haul sellers who open it are sent to BU3.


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

- **Weekly target rule**: the month target pro-rated to the week's working days, rounded up, plus the shortfall from the week before. It runs separately at every level, so a carry always equals the deficit shown the week before.
- **Refresh**: a morning snapshot is served instantly, and the page pulls live data once it is more than half an hour old. Closed months are frozen to their own files at the monthly rollover, so a past month opens at once instead of rebuilding past the host's time limit. Custom date ranges run live, without the weekly columns and the daily plan.
- **Writes**: audits, actions and remarks live in our own Neon database; the company database has been read-only for analytics since October 2026.
- **One setting, two units**: the same code runs in bookings (BU1) or revenue (BU2), behind the dashboards' sign-in, linked for the business head, leadership and that unit's team leads.
- **Shared rules**: working days are Monday to Saturday minus holidays, times are IST, test deals are out, and credit follows the CRM assignee on that month's roster.

## Hard parts

**A target that carries shortfalls.** The first version carried each seller's shortfall forward and summed the sellers for the team. It looked right and wasn't. Rounding each seller up and then adding gave a team lead more than their team's share of the month, and because every carry was floored at zero, an over-achiever could never offset a seller behind. The team's carry never matched the deficit shown the week before. Now the carry runs on each level's own target and deficit, and always equals the visible deficit it came from.

**Rates that came out impossible.** An early commit-to-booking rate paired today's commit snapshot with a week's bookings and showed more bookings than commits. The fix was to state, for every rate, what it is a share of. A cohort rate can never pass the whole; an activity count (commitments made this week, from leads of any age) can. The business head chose the activity basis for Commit, matching the dashboard's booking count.

**The same number as the dashboard.** The BU2 tool started as a fork of BU1's and kept BU1's list of which destinations show discount and which show margin, so every BU2 row read blank for both. I moved both tools onto the dashboard's own functions, took the destination lists from the roster, and ran the same window through dashboard and tool side by side. A later disagreement turned out to be bake time, not formula.

**A flag that blamed the seller for the CRM.** "Task marked, no call" fires when a seller closes a call task with no call near it. One seller was flagged although they had called: the CRM had closed the callback task itself when they moved the lead on, more than an hour after a real conversation. The flag now skips a task closed in the same moment as a stage move when the seller had a connected call with that customer in the day before. Moves to Lost still flag.

## How it evolved

- **July 2026**: first version for the BU1 business head, from their weekly review spreadsheet; within two days, bookings as the target, carry-over weekly targets, a daily plan with drill-downs and an actions register with frozen baselines.
- **August 2026**: a full rebuild on the business head's new template, with the call audit, calendar weeks, "through yesterday", tags and custom ranges. The BU2 Review Tool launched in revenue.
- **September 2026**: Input Metrics; both tools on the dashboards' discount and margin calculation.
- **October 2026**: live refresh at half an hour; Commit frozen for the day; long-haul redirect; writes in our own database.
- **November 2026**: the itinerary-build clock counts connected WhatsApp calls; app-made itineraries no longer count as the seller's PDFs.
- **December 2026**: closed months frozen to files, with a bake that refuses the wrong mode for its tool; "Task marked, no call" stops flagging tasks the CRM closed itself.

## My role

I built both tools from the business heads' own review sheets and iterated with them meeting by meeting, often several rounds in a day. I wired them to the dashboards' pipeline so the review and the floor see the same numbers, designed the call audit from the head's sample tracker, validated the numbers against the BU dashboards, and run the monthly freeze, roster changes and fixes.
