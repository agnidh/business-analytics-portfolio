# Sales incentives

The monthly incentive run for every seller and team lead in the three business units, from the scheme rules to the payroll file, with the dashboard views that show each seller where they stand and the quarterly sales awards.

`Status: Live, run every month since mid-2026` · `Users: business heads, CBO, HR (payroll), sellers and team leads through the dashboards` · `Stack: Python (pandas, openpyxl), Postgres, the sales dashboards' pipeline, Google Sheets and Drive APIs, Excel`

![A seller's incentive pop-up: qualifying bookings, the slab reached, the discount deduction and what the next two slabs would need and pay.](../assets/screens/bu1-incentive-popup.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Every seller and team lead in the sales team earns a monthly incentive on top of salary. Each business unit (BU1, BU2 and BU3, our sales teams grouped by destination, each with its own business head) runs its own scheme. BU1 sets targets in bookings and pays per booking. BU2 and BU3 set targets in revenue and pay a share of what was sold. On top sit deductions for discount or margin, separate plans for team leads, and schemes announced for a few days or a new destination.

Sellers watch their incentive on the dashboard all month. The amount paid has to agree with what they saw, or a seller who tracked it daily gets a different number and nobody can say why. The same rule has to reach everyone in the same way, and the file that goes to payroll has to add up to exactly what the business heads approved.

The pieces don't line up on their own. The CRM records who owns a deal, but a colleague often built the itinerary. Operations can re-price a trip after the sale. Payroll knows people by their legal names, the CRM by whatever was typed, the rosters by short names. Rules change from month to month, and decisions arrive by mail and chat. A spreadsheet assembled by hand can't be rerun when a rule changes, and one hand edit can leave a printed total that no longer matches its rows.

## What it does

### Show each seller where they stand

- **Incentive column and pop-up**: on the [BU sales dashboards](sales-dashboards.md), each seller row carries the incentive earned so far. The pop-up shows the qualifying bookings or land value, the slab or band reached, any deduction and its basis, the net amount, and the next two slabs with what each needs and what it pays. Team and destination pop-ups list every seller's line. In a closed month the forward prompts disappear and the pop-up shows what was earned.
- **Ladders on the role views**: the BU1 command centre shows each team lead the bookings still needed per day for each team incentive tier, and each seller their slabs with what the next one needs. The Seller dashboard shows a seller's incentive at three levels of achievement and what each needs per day at every funnel stage. Both are in [Sales dashboards by role](command-views.md).
- **Run rate to the next slab**: on the [weekly review tools](weekly-review.md), clicking the required run rate shows the pace needed for the next slab and the one above. Discount and margin cells turn red at the thresholds the deduction uses, so red on the review means a deduction on the payout.
- **Leaderboard for leadership**: one flat table of every BU1 seller with qualifying bookings, next slab, total and net incentive. It sits behind sign-in and its link appears only for leadership.
- **Who sees amounts**: a seller sees their own incentive in full; other sellers' amounts never reach their browser.

### Apply the rules

- **Bookings-based scheme (BU1)**: a per-booking rate set by tenure slab, applied to every qualifying booking once a slab is reached. A deduction follows on a banded ladder, on discount for one destination and on land margin for the others; the lowest band forfeits the incentive. Team leads earn a per-booking rate set by their team's achievement band on the team's bookings, less a team-level deduction.
- **Revenue-based scheme (BU2, BU3)**: the band comes from achievement against a revenue target, and the payout is a rate on the land package (hotels, activities and add-ons after the seller's discount, flights left out). Team leads earn a rate on their team's land package, set by the team's band.
- **Who is on which plan**: calling team leads are paid on the team plan only, with their own bookings counted inside the team. Managers are on neither plan. A joiner with no target that month earns nothing, but their bookings count for the team. A seller earns on their mapped destination, plus any extra destination the business approved.
- **Schemes for one month**: flash incentives on announced days (a per-booking ladder with a cap, for sellers on pace and under a discount limit); a flat bonus for sellers far above target with a low discount; a qualifying rule for a month when targets rose (qualify on the new target, band on the old one for the same tenure); a flat per-booking amount for the newest joiners.
- **Launch incentive for a new destination**: for its first two months, the new destination's sellers were paid a flat amount per booking of that destination, with no target condition, in place of the usual band. Team leads were not on it. A booking counts on the destination actually sold, not the one in the deal's name. BU3's incentive column and pop-up show it with the bookings counted.

### Compute the month

- **One build for all three units**: after the month closes, a script pulls each unit's dashboard payload for that month and that month's roster, every booking with both sold versions (the seller's and the one operations re-priced), and each deal's owner through the dashboards' own resolver. Sellers are paid by the same engine they watched.
- **Never below what the dashboard showed**: in the revenue-based units each deal takes the higher of the two versions, metric by metric, and each seller's total is floored at their own dashboard figure. A month-end snapshot of every dashboard is kept, and a seller is paid on whichever of month-end and today is kinder to them.
- **One workbook per business head**: a sellers block, a team-leads block, subtotals, a grand total, and a legend that states the bands, exclusions, method and any special scheme. Figures the rule did not apply, kept for reference, sit in a grey column group that collapses.
- **Changes as settings, not hand edits**: any change a business head approves after review goes into that month's build settings with its reason. A rerun gives the same sheet, and a past month replays cell for cell.

### Prove it

- **Independent checker**: a second script recomputes every row from the inputs and must report no problems before a sheet goes out.
- **Booking-level back-check**: for any team, one row per booking with both sold versions, the land build-up after discount, what the dashboard used and which figure the payout took, plus a per-seller summary that ties to the workbook. Everything is in rupees, so any row can be re-added by hand.
- **Google Sheets for sign-off**: each workbook is copied into its business head's Google Sheet with the look intact (number formats, fonts, fills, borders, widths, frozen panes, the collapsible reference group). The sheet is read back and compared with the workbook before anyone sees it.
- **Totals from rows**: subtotals are always summed from the rows, never taken from a printed total cell.

### Pay it

- **Payroll fill**: once the business heads approve, a script fills the payroll tool's bulk-upload sheet. Each person gets one amount: their seller total plus any team-lead amount, across all three workbooks. People are matched by normalised name, then by email for name variants, with namesakes pinned to their employee record. A person who already has a referral payout row gets the incentive added to it and the label extended; everyone else gets a row labelled with the month. Anyone who earned but is missing from the payroll master is listed, never dropped quietly.
- **Reconciliation to zero**: a second script reads the filled payroll file back and compares it with the workbooks per person, per team (team lead plus sellers), per destination and per business unit. Every level must show zero differences before the file goes to HR.

### Watch the cost

- **Incentive against revenue**: incentive as a share of revenue and of net booking value, by destination and month, taken from each month's final approved workbooks. Extra approved payments are counted in the month they were earned and listed apart. Built for the CBO.

### Recognise the best

- **Quarterly sales awards**: awards for target achievement, conversion, land margin, CRM discipline, customer delight (fewest sales-owned complaints on trips travelled in the quarter), the best destination team, emerging team leads and new joiners, plus a leadership award the CBO picks. Scores blend the quarter's three months, never one, and each candidate's numbers are shown next to the result.
- **Top three per award, for the CBO to choose**: from the second round, each award lists its top three with the numbers behind them and a tick box for the CBO's pick. Only people on the current roster can win. Anyone below target in any month of the quarter is not listed, so an award shows fewer than three rather than a filler. Past winners are flagged.
- **Fair comparisons**: the achievement award ranks on achievement, not absolute revenue, so it doesn't turn into an award for the biggest destination. Rate awards need a minimum lead volume in every month. The team award is scored on the destination, because team-lead teams change mid-quarter. The margin award carries each seller's premium over their destination's average beside the plain ranking.
- **What goes out**: a workbook with every candidate and parameter, a short deck the CBO presents, an announcement sheet, and drawn illustrations for each award.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu2-dashboard-incentive.jpg"><img src="../assets/screens/bu2-dashboard-incentive.jpg" alt="A BU2 seller's incentive pop-up: land package sold, the achievement band reached and how much more revenue steps up to the next band."></a><br><sub>A BU2 seller's incentive pop-up: land package sold, the achievement band reached and how much more revenue steps up to the next band.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Data.** The same Postgres pipeline as the sales dashboards: the bookings table, itinerary versions and pricing, the CRM's deal owner, and one roster file per month. Each month's inputs are cached in a dated folder, so a month can be rebuilt and checked later.
- **The monthly cycle.** Dashboards show the live estimate all month. After month-end: build, independent check, Google Sheets to the business heads, approved changes applied as settings, payroll fill, reconciliation, then the file goes to HR, who run the payout.
- **Key definitions.**
  - A booking is paid in the month the CRM first confirmed it. A deal already paid in an earlier month is left out.
  - Credit goes to the CRM deal owner, not the person who built the itinerary. Building a colleague's itinerary is support work, not a data error.
  - Discount and margin are read on the version the seller sold, weighted by deal, with the same calculation the dashboards show.
  - Each month is judged on that month's roster and targets, not today's.
  - Amounts are in rupees; dates are in IST.
- **Access.** Workbooks and sheets go only to the business heads, the CBO and HR. Sellers see their own figure on the dashboards.

## Hard parts

- **Which month a booking belongs to.** A deal confirmed on the last evening of a month was re-sold by operations a few days later, and the bookings mirror re-dated it into the next month. Paid on the wrong month, one seller misses a slab and the deal can be paid twice. I now check every month both ways: each booking's first confirmation falls inside the month, and each confirmation in the month appears among its bookings. A deal moved this way is carried as a named exception, so the next month leaves it out.
- **A floor that puts back what you take out.** The dashboard floor protects sellers. But when an approved change took a deal out of a seller's total, removing it from the per-deal sum changed nothing, because the floor still held it. An excluded deal now comes off the floor, the booking count and the deduction base as well.
- **A rule fixed after the fact.** A pricing fix corrected land margin on one destination, which would have changed deductions for months sellers had already seen on screen. The business chose to pay those months on the margin as shown at the time and use the corrected margin from the next month. The build reads the as-shown margin for those months, checks it equals the dashboard's figure for every seller, and shows the difference in the grey reference columns.
- **Names.** Two sellers share one name, rosters use short names, the CRM full ones, and payroll legal ones. Matching on names alone would have paid the wrong person. Namesakes are split by ID in every pipeline and pinned to employee records in payroll, variants are matched by email, and every unmatched earner is printed.
- **Lost files.** One month's workbooks and inputs lived in a scratch folder that was cleared. I rebuilt them as a proper script from the documented method and checked it against recorded per-person cases before trusting it. Since then every input is cached in a dated folder in the repository, and rerunning an old month reproduces it cell for cell.
- **Google Sheets is not Excel.** Text never spills out of a frozen column, and cells can't be merged across one, so every legend line was cut at the first column's edge. The copier moves long labels past the frozen column, merges them across the table and sets each row's height from its text.

## How it evolved

- **June 2026**: the rules for the revenue-target units written down with the business: achievement bands paid on the land package, team-lead bands, mapped-destination eligibility, flash incentives on announced days.
- **July 2026**: credit set to the CRM deal owner, not the itinerary builder. The run split into one workbook per business head; calling team leads on the team plan only, managers excluded.
- **August 2026**: every incentive figure moved to the version the seller sold. The higher-of-two-versions method, floored at the dashboard, agreed for the revenue-based units.
- **September 2026**: the payroll fill. One month's lost workbooks rebuilt as a script and validated. New BU1 slabs and deduction bands applied to the dashboards' incentive engine. Mark-up deals counted as negative discount at the business's request, and the affected month's sheet reissued. Long haul paid from its own BU3 workbook. The first quarterly sales awards.
- **October 2026**: one build script for all three units, with the land package taken after the seller's discount. The booking-level back-check. The launch incentive for a new destination, shown on BU3.
- **November 2026**: incentive cost against revenue for the CBO. Workbooks written straight into Google Sheets for sign-off. The month-end snapshot floor. One-month schemes added to the build. Payroll reconciled per person, team, destination and unit, at zero differences.
- **December 2026**: the second awards round, top three per award for the CBO's pick.

## My role

I turned each business head's scheme into code, and I build, check and reconcile the payout every month: the workbooks, the independent checker, the Google Sheets copies, the payroll fill and the reconciliation. The business heads approve their sheets, the CBO decides exceptions, and HR runs the payout from the file I fill. I also built the incentive views on the dashboards, the cost analysis for the CBO, and the award and ranking sheets the CBO chooses from.
