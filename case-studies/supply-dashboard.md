# Supply dashboard

One page for the CBO and the supply team that shows which hotels and activities we quote, sell and buy, through whom, at what margin, and how guests rated them.

`Status: Live since July 2026` · `Users: CBO, supply team, business heads` · `Stack: Postgres, Python on Vercel, vanilla JS, Trailix API, Gemini, Neon, Vercel Blob, Google Sheets API, Excel`

![Hotel stays split by how we actually bought them, read from the booking source rather than guessed.](../assets/screens/supply-hotels-sold-channel.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

A 30 Sundays trip is built from things we buy from someone else: hotel nights, activities, transfers. We buy them from a DMC, from an online wholesale portal, or now and then from the hotel itself. The CBO owned supply and kept asking the same questions. Which hotels do sellers quote, and which ones sell? Are we using the rates we signed? What do we earn per room night, and through which channel? Which hotels make guests unhappy?

Nothing we had could answer them. The CRM knows deals, not hotel lines. The itinerary builder stores every version of a trip as a block of JSON. Invoices sit in another table, with supplier names typed by hand. The Looker and Metabase reports were built around bookings and revenue. My first version ran on CSV extracts the CBO pulled by hand, which rolled every activity up to one line per deal.

## The design idea: start from the hotel stay

Revenue reports start from the booking. Supply questions start from a hotel night: who sold it, who we bought it from, on what rate, and how the couple rated it. So the unit of this dashboard is the itinerary line. Every line is read from the live database and tied to what was invoiced, to the hotel catalogue (Trailix) as it stood on the date, and to the guest's rating. Every panel is built up from those lines.

## What it does

### Ask the question once

- **Booked or consumed**: by booking date ("what did we sell?") or by the date the stay or activity happens ("what do we have to deliver, and when?").
- **Destination means where the hotel is**: on a Bali plus Maldives trip, the Bali nights count under Bali and the resort nights under Maldives.
- **Any window, any deal**: presets or a custom range, and a search that opens a deal with every line, its supplier and its invoice status.
- **Take the data**: Excel and CSV from every panel and drill, and a price workbook by check-in month with a deal-level validation sheet.

### See what sells and what we earn

- **Hotels and rooms sold**: stays, room nights, selling price, cost, margin and price per room night, by hotel, city, star, room type or month, with each room's mapping to the catalogue.
- **How the stay was bought**: through a DMC on contract, online at a contracted or non-contracted property, with the hotel directly, or arranged by the guest. It answers "how much of our supply is on contract?" from booking source, not from a guess.
- **Quoted to sold**: how often a quoted hotel ends up in a sold itinerary, contracted against non-contracted, and whether the sold room matched the quoted one.
- **Margin** by month, destination, hotel, partner, activity, vendor and component, on the price the couple paid after the deal's discount. At the CBO's request, margin is shown in rupees and per room night only.
- **Price bands and price by check-in month**, by city, star, hotel and room type.

### See who we buy from, and how guests rated it

- **Partners**: quoted, sold and bought per partner, and the portal the seller priced on against the supplier operations actually booked through.
- **Are we using the rates we signed?** Every stay at a contracted hotel gets a state: contract used, room not in the contract, contract expired for these dates, hotel id pointing at another property, or no contract.
- **The activity product base**: one row per product code, quoted and sold, with repeated lines flagged for review unless the repeat is normal, like a car hired for three days.
- **Quality and NPS and NPS Pulse**, two tabs on post-trip feedback: destination NPS and its reasons, a scorecard and a decision playbook for every hotel and activity, weekly NPS, and Supply's list of weak hotels with trips coming up. Their detail is in [NPS intelligence](nps-intelligence.md).

### Keep hotel status honest

- **Blacklist badge**: read fresh from the Trailix API on each build, across every id a hotel's lines carry. The latest change wins, and a past window flags only hotels blacklisted inside it.
- **Contracted on the date**: a stay counts as contracted only if the hotel was on contract on the deal's booking date.
- **Every catalogue change**, newest first, with who made it and how many trips we sold with that hotel lately. Bulk system jobs sit in their own view, so they cannot bury human edits.
- **One name per hotel**: the same hotel typed many ways is merged into one canonical name. Look-alikes with conflicting catalogue ids are held for review, not merged.

### Sheets for the supply team and suppliers

- **Supply Sheet**: a shared Google Sheet of every hotel sold since April 2026 by country, city and hotel, with room nights, cost and selling per room night, and margin. Every number is a formula on a stays tab, checked against a fresh recompute and a Python twin.
- **Supplier cashback statement**: for the ground partner that pays us cashback on Maldives and Mauritius hotel cost, bookings and trips by month at what that partner invoiced us, or the contracted cost marked as an estimate. Selling prices and margins are left out on purpose, so it cannot reveal our markup.
- **Cashback summary and quarterly split**: formula-driven workbooks behind the statement, recalculated in Excel and checked against Python before sharing. The statement derives from the split, so the two cannot drift apart.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-quoted-to-sold.jpg"><img src="../assets/screens/supply-quoted-to-sold.jpg" alt="How often a quoted hotel ends up in a sold itinerary, by destination, with an on-demand rebuild of the latest quotes."></a><br><sub>How often a quoted hotel ends up in a sold itinerary, by destination, with an on-demand rebuild of the latest quotes.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-price-bands.jpg"><img src="../assets/screens/supply-price-bands.jpg" alt="The spread of price per room night by city, so an outlier rate stands out."></a><br><sub>The spread of price per room night by city, so an outlier rate stands out.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-contracts.jpg"><img src="../assets/screens/supply-contracts.jpg" alt="Every stay at a contracted hotel gets a state: contract used, expired for those dates, or no contract."></a><br><sub>Every stay at a contracted hotel gets a state: contract used, expired for those dates, or no contract.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Data.** Postgres for itinerary versions (each deal's sold version), deals, invoice lines (who we actually booked through, and the true check-in date), vouchers and the CRM's booking list. The signed rate card. The Trailix API for flags, catalogue rooms and the change log. The WhatsApp feedback table for ratings.
- **Two layers.** A Python bake writes a snapshot. A live endpoint on Vercel recomputes stays, activities and deals from Postgres on each load, so the page paints the snapshot at once and swaps in live numbers a few seconds later.
- **Quotes.** Too heavy for a page load, so a nightly job rebuilds the current month into private Vercel Blob storage, and a button rebuilds it on demand.
- **Check-in date.** From the invoice line, else the voucher, else trip start plus the nights before it. Each line keeps which source it used.
- **Filled values are marked.** Missing star grades and cities come from the rate card, the hotel's other lines and the hotel master, each tagged with its source.
- **Placeholders stay out of hotel tables.** Guest-arranged hotels and "to be finalised" lines count in deal totals only. Test deals are out, and every date is IST.
- **Own store.** Since the company database became read-only for analytics in October 2026, AI labels and cached lists live in our own Neon Postgres.

## Hard parts

- **One hotel id, many hotels.** When a seller retyped a hotel's name on an itinerary line, the old catalogue id stayed on the line, so some ids ended up on many different hotels. Contract checks, room mapping and the blacklist all keyed on that id, and villas in one town were counted as using another hotel's contract. I added an identity guard (the name must match as well as the id), moved matching to names first, and wrote the root cause up for the product team with a fix: clear the id when the name changes.
- **Future trips inside past windows.** The review windows bucketed bookings by check-in date, and a trip booked for next month has a negative "days ago". Every future check-in landed in every past window. I split past from upcoming everywhere and gave upcoming its own column: bookings in the coming 60 days.
- **Quotes too big for a page load.** Quote tables read every itinerary version anyone made, so they came only from my laptop bake and went stale. I built an incremental rebuild that scans only the newest month and merges it onto the stored copy, run nightly and on a button, with a check that the tables are not empty before any deploy.
- **A badge that disagreed with the catalogue.** A business head sent a screenshot: a hotel blacklisted in Trailix had no flag. The card had kept only its last line's id, a portal's own hotel code. I rebuilt the check to read every id on every line, accept a catalogue listing only when the names agree word by word, fall back to a name search, and let the latest change win. When Supply blacklists one duplicate listing and leaves the one we sell open, the hotel stays flagged; that was my call after weighing both.
- **Contracted, but on which date?** Using today's flag rewrote history: a hotel contracted last week looked contracted all year. Trailix's change log keeps values only from mid-August 2026, so the rule falls back: the last change on or before the date, else the earliest change's "before" value, else today's flag.

## How it evolved

- **July 2026**: a nine-tab control tower on the CBO's CSV extracts, rebuilt on live Postgres plus the signed rate card by month end.
- **August 2026**: contracted moved from rate-card matching to booking source. The Trailix API, the activity product panel, and the feedback section with Gemini labels. Off BigQuery onto Postgres.
- **September 2026**: an end-to-end diagnostic and two audits of the CTO's issue lists. I settled the definitions and sent the product team a note on the upstream causes.
- **October 2026**: future check-ins split out, NPS Pulse as its own tab, nightly quotes, AI labels in our own store. The quarterly sold split and the supplier cashback statement.
- **November 2026**: margins on the price actually paid, contracted on the deal's date, the Trailix changes tab, and the blacklist badge rebuilt on the API. "Direct" now means the hotel's own voucher only.
- **December 2026**: hotel categories renamed to Trailix's own labels across every dashboard, the alias map written by the pipeline itself, and the Supply Sheet.

## My role

I scoped it with the CBO, built the pipeline, the live endpoints and the page, and set every definition after audits I ran on my own numbers. I validate changes against the raw tables and against the other surfaces that show the same hotels (the [Hotels view](hotels-view.md), the [Supply CRM](supply-crm.md), Ask Dory). I deploy it, answer the supply team's and business heads' questions, and keep the Trailix and feedback feeds honest.
