# Hotels view

A page for business heads and the supply team that answers one question: do sellers put our preferred hotels in the first itinerary, and do those hotels survive to the sale?

`Status: Live since October 2026` · `Users: business heads, CBO, supply team` · `Stack: Postgres, Python on Vercel, vanilla JS, Trailix API and change log`

![Are preferred hotels in the first itinerary, and do they sell? Four headline numbers with their monthly trend.](../assets/screens/hotels-view-overview.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The supply team spends real effort on hotels. Some are on contract, some are recommended by Supply, some are in our curated collection. All of that pays off only if sellers put those hotels in front of couples, and the first itinerary (the "first cut") matters most because it frames the whole conversation. Then the hotel has to survive the back and forth: a couple asks for something cheaper or closer to the beach, the seller swaps, and a contracted hotel quietly becomes a portal hotel.

Nobody could see this. Each itinerary version is a block of JSON in the database, mixed with automatic drafts, app copies and post-sale operations versions. The hotel catalogue (Trailix) changes its tags over time, so today's tag can be wrong for a deal made in August. The CRM knows nothing about hotels. An older "Hotel choices" page answered a narrower question about seller picks, on different definitions, and was retired.

Leadership wanted to know, per seller and team lead, whether preferred hotels went in first, held, and sold, and what replaced them when they did not.

## What it does

### Choose what to look at

- **Destination toggle**: Bali, Vietnam and Thailand, remembered per browser. Switching resets the city, team lead and seller but keeps the tier, months and tab.
- **Hotel tier**: Gold (contracted), Handpicked (recommended), Collection, all three together, Not in collection, or Blacklisted (any tier). The choice drives every card and table.
- **First-cut month chips**: pick any months loaded; every month since September 2026 starts selected, and a new month joins on its own.
- **City, team lead and seller filters**, and a reset.

### See the whole picture (Overview)

- **Blacklist banner**: when blacklisted hotels show up in first cuts, a line says what share of first-cut hotels they are, how many of them sit in a preferred tier, and which hotel leads them. It points to the Blacklisted tier to see who quotes them.
- **Four headline cards with monthly sparklines**: the tier in the first cut (share of first cuts), the tier sold (share of bookings made in those months), conversion with the tier and conversion without it.
- **Month on month**: by month or by week, the tier mix of first-cut hotels as stacked columns, and four rate lines: tier in the first cut, held to the end, conversion with the tier from the first cut, and conversion with none. Months not selected stay faint for context. Points with too few hotels are left blank rather than drawn as noise.
- **Tier mix by city**: for first cuts and for sold itineraries, each tier's share per city, adding to the whole in every row, with "of which blacklisted" inside each bucket. Click a city to filter the page to it.

### Find the seller or team (Sellers)

- **Team leads table**: per team lead, first cuts, the tier in the first cut, the tier sold, conversion with and without the tier, and average price per night with and without it. Click a team lead for their sellers.
- **V2 columns**: the same conversion and price numbers with the second PDF treated as the first, since that is the version where hotel swaps tend to happen.
- **Average price per night, with and without the tier**: for booked deals only, on the sold itinerary, after the deal's discount. "With" is the tier's hotels in deals booked with the tier; "without" is hotels in the same cities in deals booked without it. It shows whether a preferred hotel sells at a different price point than the alternative couples end up in.
- **Seller pop-up**: the seller's four headline numbers and every deal: first-cut date, outcome, number of PDFs, what happened to the tier's hotel ("held", "removed by V3", "→ Handpicked by V2"), first-cut hotels and final hotels as chips.
- **Deal pop-up**: the deal's timeline, one row per seller PDF with its date, the hotels in it, each hotel's tier on that date, hotels new since the first cut outlined, and hotels removed struck through. Versions made after the sale are noted but not counted.
- **Team lead by month**: a seller who moved teams inside the selected months is marked with a "team leads ▾" link that opens month, team lead and first cuts.

### Look at one hotel (Hotels)

- **Per hotel**: tier and blacklist flag, city, deals that quoted it in the first cut, held to the end (of those followed up), held and booked, swapped, the tier it was mostly swapped to, removed, the version by which it was usually gone, times sold, and how many of those sales had it from the first cut. Search by name, and "this tier only" or "all tiers".
- **Hotel pop-up**: the hotel's tag history from Trailix's change log (for example "Collection, then Blacklisted from a date in October"), its held and swapped counts, and the hotels that replaced it when it was swapped, each with its tier.

### Check the method and take the data

- **How it's counted**: every definition in plain words, plus a data-quality list that counts what was left out and why, and the build time.
- **Export deals**: a CSV with one row per deal: first-cut date, outcome, booking date, seller, team lead, number of PDFs, first-cut and final hotels with their tags on the right dates, and the tier's counts at each step.
- **Update data**: rebuilds the whole page from Postgres in about a minute. The page also refreshes itself on open when its data is more than half an hour old, and always says "Data as of".
- **Where it shows up**: a "hotels" chip on the BU1, BU2 and BU3 sales dashboards (our business units, grouped by destination), for admins and leadership only. [Ask Dory](ask-dory.md), our MCP tool for leaders in Claude, answers hotel-tier questions from the same data.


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

**Data.** Postgres: every itinerary version with its hotel lines, the deals, the CRM stage log, and the converted-deals booking list for who sold it and when. Monthly team rosters for the team-lead drill. The Trailix API for each hotel's flags, and its change log for what the flags were on a given date.

**Build.** One Python module builds the payload. A local script runs it with the latest Trailix data and the rosters, and deploys. The live "Update data" endpoint on Vercel runs the same module against Postgres, so the button and the deploy can never disagree on logic.

**Access.** Internal, for leadership and the supply and sales heads. It holds deal ids and seller names but no customer names or contact details.

**Definitions.**

- **First cut (V1)**: the first PDF a seller made for that destination's itinerary, dated from the PDF itself in IST. Automatic drafts, customisation copies and app versions do not count. V2, V3 and so on are later seller PDFs in time order.
- **Final**: for a booked deal, the sold version (later operations versions are ignored); for an open deal, the latest seller PDF.
- **Followed up**: a deal that got a second PDF or was booked. A deal with only its first cut has nothing to compare, so it counts in the first-cut mix only.
- **Held, swapped, removed**: held means the same property is in the final; swapped means a different hotel in that city; removed means no hotel in that city. Room, meal or night changes are not swaps.
- **Tiers**: Gold = contracted; Handpicked = recommended in Trailix; Collection = in the collection; everything else is Not in collection. These are Trailix's own labels. Blacklisted is a tag on top of any tier, shown inside each bucket, never added on top.
- **Tags on the date**: each hotel carries the tags it had on the date that matters: the first-cut date for first-cut hotels, each PDF's own date, the booking date for final and sold hotels. Hotel-level tables use today's tags.
- **Conversion with a tier**: booked with a tier hotel in the sold itinerary, divided by first cuts that had a tier hotel in any PDF. Conversion without: booked, divided by first cuts that never had one, in cities where the tier has hotels.
- **Left out**: test deals, training accounts, deals sold as another destination, deals booked before their first cut (old bookings re-entered later), and first cuts with only placeholder hotels. "Hotel booked by guest" is not a hotel.

**Validation.** At launch I rebuilt the numbers along an independent path: a separate SQL extract over all history, a separate tier lookup without the alias map, and a check against the live page. A "data check" line compares the page's bookings with the booking list each month and names the reason for every gap. The price columns match the [Supply dashboard](supply-dashboard.md) deal by deal and hotel by hotel.

## Hard parts

- **What counts as a seller's first cut?** The itinerary tool marked "made by a seller" three different ways over the year. Filtering on the newest convention alone made every older deal that was re-quoted look like a brand-new first cut. I traced all three conventions and excluded the automatic drafts and copies. Two quieter traps came with it: some deals switch destination before they sell, and some were booked before their "first cut" because old bookings were re-entered later. Both are left out and counted on the method tab.
- **Who sold it?** The sold PDF is often made by the team lead, not the seller who closed. Crediting by the PDF would have moved bookings to team leads. The booking seller now comes from the converted-deals list.
- **Tags that change under you.** A hotel blacklisted in October was not blacklisted in August, and a hotel contracted last week was not contracted last quarter. I moved every tag to the deal's date using Trailix's change log. Its values start in mid-August 2026, so earlier dates take the first recorded change's "before" value. A temporary one-day lift of a blacklist counts as still blacklisted. A system job that un-blacklisted a large batch of hotels in one morning is honoured as recorded, because that is what Trailix says. And the catalogue's admin export leaves blacklisted hotels out, so "missing from the export" could mean "blacklisted": every quoted hotel is checked against the API instead.
- **Four numbers read as one funnel.** An early version showed "in first cut", "moved on", "held" and "sold" side by side. They were four different bases, and they were read as one funnel. Every card now carries its unit (deals or hotels) and its base ("first cuts made in October" or "bookings made in October"), every table uses one base, and each funnel step is a subset of the one before, checked in code.
- **What "conversion with Gold" should mean.** Counting any booking whose deal ever had a Gold hotel flattered Gold, because many of those sold without it. The business head's rule: only bookings with Gold in the sold itinerary count. Deals that had Gold and sold without it stay in the denominator, and the page says how many there are.
- **Teams change mid-quarter.** Sellers move between team leads. A first cut counts under the team lead of the month it was made, and a booking under the team lead of its booking month, so the teams always add up to the total.

## How it evolved

- **October 2026**: the old Hotel choices page was taken offline in mid-October. The Hotels view launched for Bali later that month. The first build followed which PDF version a hotel changed in. The real question was about tiers, so I rebuilt it tier-first the same day, validated it end to end, and added live "Update data". Over the next week: a tier funnel, unit and base tags on every card, and seller and team-lead tables cut to the four numbers that matter, with the percentage first.
- **November 2026**: Vietnam beside Bali. Blacklisted became a tag in any tier. Team composition by month. "Conversion with" counts only sales with the tier in the sold itinerary, at the BU2 business head's request. Gold on the deal's date. Average price per night with and without the tier, also for the BU2 business head. Thailand, from the BU1 business head's hotel list with tags from the Trailix API; where that list and Trailix disagreed, I put the differences in a sheet for the business head rather than picking a side. Blacklist tags re-read on every build. Every tag on the deal's date, agreed with the business heads and the CBO. A clean-up with the BU2 business head: the Overview cut to headline cards, month on month and tier mix by city, the outcome filter removed, and the V2 columns added.
- **December 2026**: categories renamed to Trailix's own labels (Gold, Handpicked, Collection) here and on every other dashboard.

## My role

I scoped it, shaped it with the BU2 business head who uses it most, defined first cut, held, swapped and the tier rules, built the pipeline and the page, and validated it along an independent path before anyone used it. I keep it in step with the Supply dashboard and Ask Dory, add destinations as their hotel lists arrive, and sit with its regular user to remove what nobody uses.
