# Sales incentives

The monthly incentive run for every seller and team lead in the three business units, from the scheme rules to the payroll file, with the dashboard views that show each seller where they stand and the quarterly sales awards.

`Status: Live, run every month since mid-2026` · `Users: business heads, CBO, HR (payroll), sellers and team leads through the dashboards` · `Stack: Python (pandas, openpyxl), Postgres, the sales dashboards' pipeline, Google Sheets and Drive APIs, Excel`

![A seller's incentive pop-up: qualifying bookings, the slab reached, the discount deduction and what the next two slabs would need and pay.](../assets/screens/bu1-incentive-popup.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Every seller and team lead earns a monthly incentive, and each business unit runs its own scheme. BU1 sets targets in bookings and pays per booking; BU2 and BU3 set targets in revenue and pay a share of what was sold. On top sit deductions, team-lead plans, and schemes announced for a few days or a new destination.

Sellers watch their incentive on the dashboard all month, so the amount paid has to agree with what they saw. The pieces don't line up by themselves. Operations can re-price a trip after the sale. Payroll, the CRM and the rosters each spell names their own way. Rules change month to month, and decisions arrive by mail and chat. A hand-built spreadsheet can't be rerun when a rule changes, and one hand edit can leave a total that no longer matches its rows.

## The design idea: pay by the engine sellers watched

The payout is computed by the pipeline that drives the dashboards, on the same month's roster, so the figure a seller tracked all month is the figure they are paid. Nothing is edited by hand. An approved change is a setting with its reason, an independent script recomputes every row, and the payroll file reconciles to zero at every level before it goes to HR.

## What it does

### Show each seller where they stand

- **Incentive pop-up** on the [BU sales dashboards](sales-dashboards.md): qualifying bookings or land value, the slab reached, any deduction and its basis, the net amount, and what the next two slabs need and pay.
- **Ladders on the role views**: per-day bookings for each team tier, and a seller's earnings at three achievement levels, in [Sales dashboards by role](command-views.md).
- **Run rate to the next slab** on the [weekly review tools](weekly-review.md), where red discount and margin cells mean a deduction.
- **Private by default**: a seller sees their own amount and nobody else's; the BU1 leaderboard of incentives is for leadership only.

### Apply each unit's rules

- **Bookings-based (BU1)**: a per-booking rate by tenure slab, less a banded deduction on discount for one destination and land margin for the others; the lowest band forfeits. Team leads earn on the team's bookings at the team's band.
- **Revenue-based (BU2, BU3)**: a band from achievement against a revenue target, paid as a rate on the land package (hotels, activities and add-ons after discount, flights left out).
- **Who is on which plan**: calling team leads on the team plan only; managers on neither; a joiner with no target earns nothing but counts for the team.
- **Schemes for one month**: flash incentives on announced days, a flat bonus for sellers far above target with a low discount, a qualifying rule for a month when targets rose, and a flat per-booking launch incentive for a new destination's first two months, counted on the destination actually sold.

### Compute and prove the month

- **One build for all three units**: each unit's dashboard payload, that month's roster, every booking with both sold versions (the seller's and operations' re-priced one), and each deal's owner by the dashboards' resolver.
- **Never below what the dashboard showed**: in the revenue-based units each deal takes the higher of the two versions, metric by metric, and each seller's total is floored at their own dashboard figure, at month-end or today, whichever is kinder.
- **One workbook per business head**, with a legend of bands, exclusions and method, and a collapsible grey group of reference figures. Each is copied into the head's Google Sheet with its look intact and read back against the workbook.
- **Independent checker and back-check**: a second script recomputes every row, and for any team one row per booking in rupees ties to the workbook, so any figure can be re-added by hand.

### Pay it

- **Payroll fill**: one amount per person across all three workbooks, matched by normalised name, then email, with namesakes split by ID and pinned to employee records. Anyone who earned but is missing from payroll is listed, never dropped quietly.
- **Reconciliation to zero**: the filled file is read back against the workbooks per person, team, destination and business unit.
- **Cost for the CBO**: incentive as a share of revenue and net booking value, by destination and month.

### Recognise the best

- **Quarterly sales awards**: achievement, conversion, land margin, CRM discipline, customer delight, best destination team, emerging team leads and new joiners, plus a leadership award. Scores blend all three months of the quarter.
- **Top three per award for the CBO to choose**, from the current roster only and never anyone below target in any month, so an award may show fewer than three rather than a filler.
- **Fair comparisons**: achievement is ranked on achievement, not revenue, so it doesn't reward the biggest destination; rate awards need minimum volume every month; the team award is scored on the destination, because teams change mid-quarter.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu2-dashboard-incentive.jpg"><img src="../assets/screens/bu2-dashboard-incentive.jpg" alt="A BU2 seller's incentive pop-up: land package sold, the achievement band reached and how much more revenue steps up to the next band."></a><br><sub>A BU2 seller's incentive pop-up: land package sold, the achievement band reached and how much more revenue steps up to the next band.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Data**: the dashboards' Postgres pipeline (bookings, itinerary versions and pricing, the CRM's deal owner) and one roster file per month, with each month's inputs cached in a dated folder.
- **The monthly cycle**: after month-end, build, check, sheets to the business heads, approved changes, payroll fill, reconciliation, then the file to HR, who run the payout.
- **Booking month**: the month the CRM first confirmed it; a deal already paid earlier is left out.
- **Credit**: the CRM deal owner, not whoever built the itinerary. Building a colleague's itinerary is support work, not a data error.
- **Discount and margin**: on the version the seller sold, weighted by deal, as the dashboards show it, on that month's roster and targets.
- **Access**: workbooks go only to the business heads, the CBO and HR. Rupees, IST.

## Hard parts

- **Which month a booking belongs to.** A deal confirmed on the last evening of a month was re-sold by operations days later, and the bookings mirror re-dated it into the following month. On the wrong month a seller misses a slab and the deal can be paid twice. Every month is now checked both ways: each booking's first confirmation falls inside the month, and each confirmation in the month appears among its bookings. A moved deal is carried as a named exception.
- **A floor that puts back what you take out.** The dashboard floor protects sellers. But when an approved change took a deal out of a seller's total, the floor still held it, so removing it changed nothing. An excluded deal now comes off the floor, the booking count and the deduction base too.
- **A rule fixed after the fact.** A pricing fix corrected land margin on one destination, which would have changed deductions for months sellers had already seen. The business chose to pay those months on the margin as shown. The build reads the as-shown margin, checks it equals the dashboard's figure for every seller, and shows the difference in the grey reference columns.
- **Lost files.** One month's workbooks and inputs lived in a scratch folder that was cleared. I rebuilt them as a script from the documented method and checked it against recorded per-person cases. Every input is now cached in a dated folder, and rerunning an old month reproduces it cell for cell.

## How it evolved

- **June 2026**: the revenue-target units' rules written down with the business.
- **July 2026**: credit to the CRM deal owner; one workbook per business head; calling team leads on the team plan only.
- **August 2026**: every figure on the version the seller sold; the higher-of-two-versions method, floored at the dashboard.
- **September 2026**: the payroll fill; a lost month rebuilt as a script; new BU1 slabs; mark-up deals as negative discount, with the affected sheet reissued; the first quarterly awards.
- **October 2026**: one build for all three units; the booking-level back-check; the new-destination launch incentive.
- **November 2026**: cost against revenue for the CBO; workbooks straight into Google Sheets; the month-end snapshot floor; payroll reconciled at zero.
- **December 2026**: the second awards round, top three per award for the CBO's pick.

## My role

I turned each business head's scheme into code, and I build, check and reconcile the payout every month: the workbooks, the independent checker, the Google Sheets copies, the payroll fill and the reconciliation. The business heads approve their sheets, the CBO decides exceptions, and HR runs the payout from the file I fill. I also built the incentive views on the dashboards, the cost analysis for the CBO, and the award and ranking sheets the CBO chooses from.
