# Hotels view

A page for business heads and the supply team that answers one question: do sellers put our preferred hotels in the first itinerary, and do those hotels survive to the sale?

`Status: Live since October 2026` · `Users: business heads, CBO, supply team` · `Stack: Postgres, Python on Vercel, vanilla JS, Trailix API and change log`

![Are preferred hotels in the first itinerary, and do they sell? Four headline numbers with their monthly trend.](../assets/screens/hotels-view-overview.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The supply team spends real effort on hotels: some on contract, some recommended, some in our curated collection. That pays off only if sellers put those hotels in front of couples, and the first itinerary, the "first cut", matters most because it frames the conversation. Then the hotel has to survive the back and forth. A couple asks for something cheaper or closer to the beach, the seller swaps, and a contracted hotel quietly becomes a portal hotel.

Nobody could see this. Each itinerary version is a block of JSON, mixed with automatic drafts, app copies and post-sale operations versions. The hotel catalogue (Trailix) changes its tags over time, so today's tag can be wrong for a deal made in August. Leadership wanted to know, per seller and team lead, whether preferred hotels went in first, held and sold, and what replaced them when they did not.

## The design idea: one question, on the date it was decided

Every number answers that one question. Each step of the funnel, from first cut to held to sold, is a subset of the one before, checked in code, and each card names its unit and its base. Every hotel carries the tag it had on the day that mattered: the first-cut date for the first cut, the booking date for the sale.

## What it does

### See the whole picture

- **Destination and tier**: Bali, Vietnam and Thailand; Gold (contracted), Handpicked (recommended), Collection, all three, Not in collection, or Blacklisted. The tier drives every card and table.
- **First-cut months, city, team lead and seller**, with each new month joining on its own.
- **Four headline numbers with monthly trends**: the tier's share of first cuts, its share of bookings, and conversion with and without it.
- **Month on month**: the tier mix of first-cut hotels and the held and conversion rates, with thin points left blank rather than drawn as noise.
- **Tier mix by city**, for first cuts and for sales, with blacklisted hotels shown inside each bucket.
- **A blacklist banner** when blacklisted hotels show up in first cuts, with their share and the hotel that leads them.

### Find the seller, team or hotel

- **Team leads and sellers**: the tier in the first cut and sold, conversion with and without it, and average price per night with and without it on booked deals, which shows whether a preferred hotel sells at a different price point.
- **Second-PDF view**: the same numbers with the second PDF treated as the first, since that is where hotel swaps tend to happen.
- **Seller and deal pop-ups**: what happened to the tier's hotel on every deal ("held", "removed by V3", "→ Handpicked by V2"), and a timeline of each PDF with each hotel's tier on that date.
- **Teams by month**: a first cut counts under the team lead of the month it was made, so teams always add up to the total.
- **One hotel's journey**: deals that quoted it first, held, held and booked, swapped and to which tier, removed and by which version.
- **A hotel's tag history** from Trailix's change log, and the hotels that replaced it, each with its tier.

### Show the method

- **How it's counted**: every definition in plain words, and a count of what was left out and why.
- **Deal export and Update data**, a rebuild from Postgres in about a minute.
- **Where it shows up**: a chip on the BU1, BU2 and BU3 sales dashboards for admins and leadership. [Ask Dory](ask-dory.md) answers hotel-tier questions from the same data.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/hotels-view-month-on-month.jpg"><img src="../assets/screens/hotels-view-month-on-month.jpg" alt="The tier mix of first-cut hotels by month, next to how often the preferred tier holds to the sale."></a><br><sub>The tier mix of first-cut hotels by month, next to how often the preferred tier holds to the sale.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/hotels-view-sellers-v2.jpg"><img src="../assets/screens/hotels-view-sellers-v2.jpg" alt="One team lead's sellers, with conversion and price per night with and without the tier, and the same again from the second PDF."></a><br><sub>One team lead's sellers, with conversion and price per night with and without the tier, and the same again from the second PDF.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/hotels-view-seller-popup.jpg"><img src="../assets/screens/hotels-view-seller-popup.jpg" alt="A seller's deals: first-cut and final hotels as chips, and what happened to the preferred one."></a><br><sub>A seller's deals: first-cut and final hotels as chips, and what happened to the preferred one.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/hotels-view-deal-timeline.jpg"><img src="../assets/screens/hotels-view-deal-timeline.jpg" alt="A deal's timeline: every seller PDF, the hotels that came and went, and each hotel's tier on that date."></a><br><sub>A deal's timeline: every seller PDF, the hotels that came and went, and each hotel's tier on that date.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/hotels-view-hotel-tags.jpg"><img src="../assets/screens/hotels-view-hotel-tags.jpg" alt="One hotel's tag history from the catalogue's change log, how often it holds, and what replaced it."></a><br><sub>One hotel's tag history from the catalogue's change log, how often it holds, and what replaced it.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/hotels-view-method.jpg"><img src="../assets/screens/hotels-view-method.jpg" alt="Every definition in plain words, so anyone can check how a number was counted."></a><br><sub>Every definition in plain words, so anyone can check how a number was counted.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Data.** Every itinerary version with its hotel lines, the deals, the CRM stage log and the converted-deals booking list in Postgres; monthly team rosters; the Trailix API and its change log.
- **One module, two callers.** The same Python module builds the payload for the deploy and for the live Update data endpoint, so they can never disagree on logic.
- **First cut (V1).** The first PDF a seller made for that destination's itinerary, dated from the PDF in IST. Automatic drafts, customisation copies and app versions do not count.
- **Final.** The sold version for a booked deal, the latest seller PDF for an open one.
- **Held, swapped, removed.** The same property in the final; a different hotel in that city; no hotel in that city. Room, meal or night changes are not swaps.
- **Validation.** At launch I rebuilt the numbers on an independent path: separate SQL over all history and a separate tier lookup without the alias map. A monthly data check names the reason for every gap with the booking list, and prices match the [Supply dashboard](supply-dashboard.md) deal by deal.
- **Access.** Internal. Deal ids and seller names, no customer names or contact details.

## Hard parts

- **What counts as a seller's first cut?** The itinerary tool marked "made by a seller" three different ways over the year. Filtering on the newest convention alone made every older re-quoted deal look like a brand-new first cut. I traced all three conventions and excluded automatic drafts and copies. Deals that switch destination before they sell, or that were booked before their first cut because old bookings were re-entered later, are left out and counted.
- **Who sold it?** The sold PDF is often made by the team lead, not the seller who closed. Crediting by the PDF would have moved bookings to team leads, so the booking seller comes from the converted-deals list.
- **Tags that change under you.** A hotel blacklisted in October was not blacklisted in August, so I moved every tag to the deal's date using Trailix's change log. Its values start in mid-August 2026, so earlier dates take the first recorded change's "before" value. The catalogue's admin export leaves blacklisted hotels out, so "missing from the export" could mean "blacklisted"; every quoted hotel is checked against the API instead.
- **What "conversion with Gold" should mean.** Counting any booking whose deal ever had a Gold hotel flattered Gold, because many of those sold without it. The business head's rule: only bookings with Gold in the sold itinerary count. Deals that had Gold and sold without it stay in the denominator, and the page counts them.

## How it evolved

- **October 2026**: launched for Bali after the older Hotel choices page was retired. The first build followed which PDF version a hotel changed in; the real question was about tiers, so I rebuilt it tier-first the same day and validated it end to end.
- **October 2026**: within a week, a tier funnel, unit and base on every card, and seller tables cut to four numbers.
- **November 2026**: Vietnam, then Thailand from the BU1 business head's hotel list. Where that list and Trailix disagreed, I put the differences in a sheet for the business head rather than picking a side.
- **November 2026**: "conversion with" and price with and without the tier for the BU2 business head, and a clean-up with them. Every tag on the deal's date, agreed with the business heads and the CBO.
- **December 2026**: categories renamed to Trailix's own labels here and on every other dashboard.

## My role

I scoped it, shaped it with the BU2 business head who uses it most, defined first cut, held, swapped and the tier rules, built the pipeline and the page, and validated it along an independent path before anyone used it. I keep it in step with the Supply dashboard and Ask Dory, add destinations as their hotel lists arrive, and sit with its regular user to remove what nobody uses.
