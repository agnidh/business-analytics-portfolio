# Supply dashboard

One page for the CBO and the supply team that shows which hotels and activities we quote, sell and buy, through whom, at what margin, and how guests rated them.

`Status: Live since July 2026` · `Users: CBO, supply team, business heads` · `Stack: Postgres, Python on Vercel, vanilla JS, Trailix API, Gemini, Neon, Vercel Blob, Google Sheets API, Excel`

![Hotel stays split by how we actually bought them, read from the booking source rather than guessed.](../assets/screens/supply-hotels-sold-channel.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

A 30 Sundays trip is built from things we buy from someone else: hotel nights, activities, transfers. We buy them from a local ground partner (a DMC, or destination management company), from an online wholesale portal, or now and then from the hotel itself. The CBO owned supply and kept asking the same questions. Which hotels do sellers quote, and which ones sell? Are we using the rates we signed? What do we earn per room night, and through which channel? Which hotels make guests unhappy?

Nothing we had could answer them. The CRM knows deals, not hotel lines. The itinerary builder stores every version of a trip as a block of JSON. Invoices sit in another table, with supplier names typed by hand. The Looker and Metabase reports were built around bookings and revenue, not around a hotel stay.

My first version ran on CSV extracts the CBO pulled by hand. They rolled every activity up to one line per deal, so the activity questions were impossible from the start. The real job was to read every itinerary line from the live database, tie it to what was invoiced and to the hotel catalogue (Trailix), and give the supply team one place to look.

## What it does

### Set the window once

- **Booked / Consumed toggle**: Booked counts by booking date. Consumed counts hotels by check-in, activities by the day they run and deals by trip start, so one trip can split across months. Booked answers "what did we sell?"; Consumed answers "what do we have to deliver, and when?"
- **Date presets and custom range**: year to date, this month, last month, last three months or any range. A range that runs past today says how many of its stays have not happened yet. A From date after the To date is refused with a message and a Revert button.
- **Destination filter**: destination means the country the hotel or activity is in, not the label on the deal. On a Bali plus Maldives trip, the Bali nights count under Bali and the resort nights under Maldives.
- **Exclusion filter**: leave out guest-booked hotels (the couple arranged it themselves, so we hold no price), hand-typed manual entries, or both.
- **Search**: find a deal or a hotel from the top bar. A deal opens with every hotel and activity line, its supplier and its invoice status. The search says when it covers everything rather than the current filter.
- **Refresh and live stamp**: the stamp says whether numbers are live or from the snapshot, and when. Refresh recomputes from the database.
- **Export menu**: a detailed price workbook (average price per room night by check-in month, hotel by room type, city, a deal-level validation sheet and notes), "this section" (every panel on screen, one sheet each) and all line-level data behind the filter. Every panel and every drill also has its own Excel and CSV buttons.
- **Tables that behave the same everywhere**: sort, paging, a definition on every column header, click a row for the lines behind it, keyboard access, and a side list of panels to jump between.

### See what sells (Sold and converted)

- **Hotels and rooms sold**: stays, room nights, selling price, cost, margin and average price per room night, by hotel, city, destination, star, hotel by room type or month. Each sold room shows whether it is mapped to a room in the catalogue, not mapped yet, or at a hotel the catalogue does not hold.
- **Supply channel view**: the same numbers split by how the stay was actually bought: contracted through a DMC; online, at a contracted property; online, at a non-contracted property; online, status unknown; booked with the hotel directly; arranged by the guest; source unknown. It answers "how much of our supply is on contract?" from booking source, not from a guess.
- **Quoted → sold**: how often a quoted hotel ends up in a sold itinerary, for contracted versus non-contracted properties, by destination and by hotel, and whether the sold room matched the quoted one.
- **Load latest quotes**: the quote tables are heavy, so they carry a "Quotes up to" stamp and a button that rebuilds the latest month on demand and re-applies the current filters.

### See what we earn (Margins and pricing)

- **Margin**: by month, destination, hotel, city, the portal the seller priced on, activity, activity vendor and component (hotels, activities and transfers apart). Margin uses the price the couple actually paid after the deal's discount. At the CBO's request there is no "take rate" anywhere: margin in rupees and per room night only.
- **Price bands**: the spread of price per room night by city, destination, city and star, star and hotel, so an outlier rate stands out.
- **Average price by check-in month**: by hotel and room type, hotel, city, destination, star or room type, as a chart or as values. It is the on-screen twin of the price workbook.

### See who we buy from (Supply base)

- **Partners**: quoted, sold and bought per partner, DMCs against portals. A second view, **Sold → booked switch**, compares the portal the seller priced on with the supplier operations actually booked through.
- **Contracts: are we using the rates we signed?**: every stay at a contracted hotel gets a state. Contract used; room not in the contract; contract lists no room; contract expired for these dates; hotel id points at another property; same catalogue room under a different name (review); no contract. Views by property, paid versus contract price, and the full list of signed rates.
- **Activities and transfers, the product base**: one row per activity product code, quoted and sold, with views for private versus SIC (seat-in-coach, a shared tour), half versus full day, transfers and type. Lines that repeat on a deal are flagged for review, split into "across days", "duplicate line" and "no date", and repeats that are normal (a car hired for three days) are left alone.

### See how guests rated it

Two tabs read the post-trip feedback. Their detail is in [NPS intelligence](nps-intelligence.md).

- **Quality and NPS**: destination NPS and health, the reasons behind it, a scorecard for every hotel and activity, a decision playbook (stop, fix, sell more, blacklisted but still sold), feedback by partner, and complaints outside our control.
- **NPS Pulse**: weekly NPS, why the rolling number moved, which hotels and activities pull NPS down or lift it weighted by how much we sell them, Supply's list of weak hotels with trips coming up, quick fixes and swaps, and a deal-level view with the sold itinerary.

### Keep hotel status honest

- **Blacklist badge (⚑)**: every hotel card shows whether the hotel is blacklisted in Trailix. It is read fresh from the Trailix API on each build, across every id the hotel's lines carry, and the latest event in Trailix's change feed wins. In a past window the flag shows only if the hotel was blacklisted at some point inside it ("since August"). Action lists use today's flag.
- **Contracted on the date**: a stay counts as contracted only if the hotel was on contract on the deal's booking date, read from Trailix's change log.
- **Trailix changes tab**: every change to a hotel's status in the catalogue, newest first: contracted, blacklisted, recommended, in the collection, star grade, private or shared transfer. Each row has the date, the field, from and to, who changed it, and how many trips we sold with that hotel lately. A change made at the same moment on several catalogue listings of one hotel is one row. A system job that touched many hotels in an hour sits in its own "System bulk runs" view, so it cannot bury the human edits.
- **Hotel alias and duplicate handling**: the same hotel typed many ways (case, spacing, punctuation, invisible characters, broken encoding) is merged into one canonical name with a mixed-case spelling. Names that look alike but carry conflicting catalogue ids are held for review instead of merged. Package lines that name two resorts are split by the nights in the name, or set aside for review. A "Name as typed" column keeps the original.

### Sheets for the supply team and for suppliers

- **Supply Sheet**: a shared Google Sheet for the supply team with every hotel sold since April 2026, cancelled trips left out. One tab per country lists its cities, then the hotels in each city, with bookings, room nights, total and average cost and selling price per room night, and margin. A stays tab holds one row per stay, and every number on the country tabs is a formula on it, so any figure can be traced to its stays. It uses the dashboard's own stay rows and rules (a hotel counts in the country it sits in, a hotel sits under the city holding most of its room nights). It was checked against a fresh recompute from the sold itineraries, and a read-back script compares every formula result with a Python twin.
- **Supplier cashback statement**: one ground partner pays us cashback on hotel cost for Maldives and Mauritius trips. The statement it receives lists bookings by booking month and trips by travel month, with cancelled ones in their own block outside the totals. Each amount is what that partner invoiced us, or the itinerary's contracted cost marked as an estimate where no invoice exists yet. Selling prices, margins, taxes and other suppliers' costs are left out on purpose, so the statement cannot be used to work out our markup.
- **Cashback summary**: a formula-driven workbook on top of the statement. The cashback rate and the tax rate are inputs, because our data holds no tax split of supplier hotel cost; every total is a formula over the deal-level and invoice-line tabs. It is recalculated in Excel and each stored value compared with the Python result before it is shared.
- **Quarterly sold split**: the internal workbook behind those statements: deals sold per quarter and month for the two destinations, live against cancelled, with deal-level and invoice tabs, a check of the stored taxes, a validation tab and the method. The supplier statement is derived from it, so the two cannot drift apart.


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

**Data.** Postgres for the itinerary versions (each deal's sold version: the seller's converted version, else operations', else the latest), deals, invoice lines (who we actually booked through, and the true check-in date), vouchers and the CRM's booking list (booking date). The signed rate card for contracts. The Trailix API for hotel flags, catalogue rooms and the change log. The WhatsApp feedback table for ratings.

**Two layers.** A Python bake reads everything and writes a snapshot, including the quote tables. A live endpoint on Vercel recomputes sold stays, activities and deals from Postgres on each page load, so the page paints the snapshot at once and swaps in live numbers a few seconds later. Quotes cannot be rebuilt on every load (a full scan runs past the serverless time limit), so a nightly job rebuilds the current month into private Vercel Blob storage, the page opens on that copy, and the button rebuilds on demand.

**Writes.** The company database became read-only for analytics in October 2026. Everything this dashboard stores (the AI labels on feedback, cached lists) lives in our own Neon Postgres.

**Access.** Internal, for the supply team and leadership. The data is supply-side, with no customer contact details.

**Rules worth knowing.**

- A stay's check-in comes from the invoice line, else the voucher, else trip start plus the nights before it. Each line keeps which source it used.
- Room nights are nights times rooms. Price per room night is after the deal's discount.
- Contracted (for the channel split) comes from the booking source: a DMC booking is contracted; online bookings split by the hotel's Trailix contracted flag on the booking date. Matching against the rate card is a separate lens, used only on the Contracts panel.
- Missing star grades and cities are filled from the rate card, the same hotel's other lines, the package hotel tables and the hotel master, each tagged with its source. The page marks filled values.
- Guest-arranged hotels, "to be finalised later" lines and generic resort placeholders stay in deal totals but leave every hotel-level table.
- Test deals are out. Every date is IST, including "today".

## Hard parts

- **One hotel id, many hotels.** When a seller retyped a hotel's name on an itinerary line, the old catalogue id stayed on the line. Some ids ended up on many different hotels. Contract checks, room mapping and the blacklist all keyed on that id, so villas in one town were counted as using another hotel's contract. I added an identity guard (the name must match the contract hotel as well as the id, else the stay shows "hotel id points at another property"), moved matching to names first, and wrote the root cause up for the product team with a fix: clear the id when the name changes.
- **Future trips inside past windows.** The review windows bucketed bookings by check-in date, and a trip booked for next month has a negative "days ago". Every future check-in landed in every past window, so "bookings in the last three months" quietly included trips not yet taken. I split past from upcoming everywhere and turned the upcoming count into its own column: bookings in the next 60 days.
- **Quotes too big for a page load.** Quote tables read every itinerary version anyone made, so they only came from my laptop bake and went stale whenever nobody baked. I built an incremental rebuild that scans only the newest month and merges it onto the stored copy, a nightly job that keeps that copy fresh, and a button. Once, refreshing the snapshot from the live feed emptied the quote tables, because the live feed never carries them. Now the build checks those tables are not empty before it deploys.
- **A badge that disagreed with the catalogue.** A business head sent a screenshot: a hotel blacklisted in Trailix had no flag. The card had kept only its last line's id, which was a portal's own hotel code, and ids typed by hand were never re-read. I rebuilt the check to read every id on every line, accept a catalogue listing only when the names agree word by word, fall back to a name search, and let the latest change-feed event win. When Supply blacklists one duplicate listing of a hotel and leaves the one we sell open, the hotel stays flagged; that was my call after weighing both.
- **Contracted, but on which date?** Hotels move on and off contract. Using today's flag rewrote history: a hotel contracted last week looked contracted all year. Trailix's change log keeps the values of each change only from mid-August 2026, so the rule needs a fallback: the last change on or before the date, else the earliest change's "before" value, else today's flag.
- **Source and deploy copies drifting.** The build copies pipeline files from one folder into the deploy folder. A fix made only in the deploy copy would have been silently reverted by the next build. Now every edit goes to the source and the build is diffed against the committed deploy copy before anything ships.

## How it evolved

- **July 2026**: first version, a nine-tab "control tower" on the CBO's CSV extracts. By the end of the month, rebuilt on live Postgres plus the signed rate card, with sort, Excel and CSV on every table.
- **August 2026**: contracted moved from rate-card matching to booking source. Trailix API added for catalogue rooms and flags. Activity product panel. The feedback section and its Gemini labels. An experimental Bali day planner (is a day's plan realistic given travel time?). The dashboard moved off BigQuery onto Postgres.
- **September 2026**: an end-to-end diagnostic, then two audits worked through issue lists from the CTO. I settled the definitions (consumed basis, aliases, star and city fill, contract states, placeholders, city, region and country) and sent the product team a note on the upstream causes: carried-over ids, package hotels with no id or city, free-day lines on the feedback form, undated activity lines, duplicate submissions.
- **October 2026**: future check-ins split out. NPS Pulse got its own tab. Load latest quotes and the nightly stored copy. The old Hotel choices page was taken offline. AI labels moved to our own store when the company database went read-only. The quarterly sold split for Maldives and Mauritius, then the supplier cashback statement built from it, with a travel-month section and the formula-driven summary added later in the month.
- **November 2026**: margins on the price actually paid under the new pricing engine. Contracted on the deal's date. The Trailix changes tab. Blacklist badge rebuilt on the Trailix API after a business head's report, then dated by window. "Booked with the hotel directly" now means the hotel's own voucher only, so bookings invoiced through our own company no longer pass as direct. The Bali planner was removed.
- **December 2026**: hotel categories renamed to Trailix's own labels across every dashboard; the alias map and held review groups are now written by the pipeline itself. The Supply Sheet for the supply team, hotels sold by country and city.

An overview tab with headline cards was designed early on. It stays unwired and hidden, because placeholder numbers on a supply page get read as real ones.

## My role

I scoped it with the CBO, built the pipeline, the live endpoints and the page, and set every definition after audits I ran on my own numbers. I validate changes against the raw tables and against the other surfaces that show the same hotels (the [Hotels view](hotels-view.md), the [Supply CRM](supply-crm.md), Ask Dory). I deploy it, answer the supply team's and business heads' questions about it, and keep the Trailix and feedback feeds honest. I also built the Supply Sheet and the supplier cashback statements from the same data.
