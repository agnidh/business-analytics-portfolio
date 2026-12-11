# One booking number the business can trust

The founders' review, a business head's dashboard and the monthly incentive run all start with the same questions: what did we book, what was it worth, and what margin did we make? I built the reconciliation and calculation rules that let those products give an explainable answer.

**My role:** define the measures, investigate differences deal by deal, implement the calculations and maintain them as source systems and pricing rules change. **For:** founders, CBO, business heads, finance and sales operations.

![Leadership margin view with demo data](../assets/screens/leadership-filter-margins.jpg)
*The real reporting interface with invented names and randomised figures. No production financial results are shown.*

## The problem

A booking did not have one obvious record. The CRM recorded stage changes and booking dates. Operations held the trip and its priced versions. Revenue reports used a final booking value, while seller performance could use the version the seller sold. Costs and components could change after the booking.

A difference between two screens could therefore mean a missing deal, an overwritten date, a later itinerary version, a legitimate difference in valuation, or a calculation error. Until someone traced the deal, the headline total could not settle the question.

## The design idea: explain the difference at the deal

I treated a disagreement as a reconciliation problem before treating it as a dashboard change. Establish the population, compare deal IDs, identify the date and priced version each report uses, then rebuild the monetary components. Where the business needs two different measures, label both rather than force them to agree.

## What I built

### A booking population that can be inspected

Compare the CRM and revenue-report deal sets before comparing their totals. Investigate missing CRM records, moved booking dates, destination mapping and exclusion rules. Keep the selected reporting period attached to the result so a historical month is not silently compared with a live, changing population.

### An explicit value basis

Separate the seller-sold value used by the relevant operating or incentive rule from the later booking value used in revenue reporting. Select the applicable itinerary version and pricing schema. A later operational repricing should not silently rewrite the explanation of what a seller originally sold.

### Margin rebuilt from its components

Reconstruct booking value, applicable tax treatment, component selling values, costs and discount allocation under the historical rule. Recompute aggregate margin from monetary totals. An average of seller or destination margin percentages is not the company's margin.

A concrete example was a component field labelled post-discount that could exceed its list value after a source-system change. The reporting correction rebuilt the affected hotel/activity bases from their share of the discount, rather than describing the resulting inflated component margin as a business improvement. Total margin had a different calculation path and needed to be checked separately.

### The same definitions in the products people use

The calculation work feeds [Leadership and Business views](leadership-views.md), [BU dashboards](sales-dashboards.md), the founders' review workbook and the relevant [incentive calculations](sales-incentives.md). Each retains its stated valuation and time basis. The point is that a presenter can explain a number without maintaining a second hand-built version of it.

## A review someone can actually run

1. Select the business unit, destination and reporting period.
2. Read booking count and value on their stated basis.
3. Inspect component margin, discount and mix before interpreting total margin.
4. Reconcile a disagreement to the underlying deals, dates and versions.
5. Carry the checked measure into the founders' review or the applicable monthly payout workflow.

![Business-head review using the shared definitions](../assets/screens/leadership-business-months.jpg)
*Demo data. This is the reporting surface, not a screenshot of an accounting or bank-reconciliation product.*

## Why this is an achievement

This is the work behind the visible dashboards: connecting finance's reporting basis with sales' operating questions, resolving differences at their source, and maintaining the definitions when the CRM, itinerary pricing or monthly rules change. It lets leaders spend review time on the business decision instead of reconciling competing screenshots.

## Evidence and boundaries

The implementation is documented in `notes/margins_how_to_calculate.md`, the booking-count reconciliation notes, and the sales/leadership calculation pipelines. These are working-tree source locations; private financial records are not published here. Current-month figures can still mature as costs and trip components arrive. An unresolved source or ownership question remains explicit until confirmed. This case does not claim an audited financial close or a measured revenue uplift.

[All case studies](README.md) · [Back to the portfolio](../README.md)
