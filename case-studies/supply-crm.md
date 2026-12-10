# Supply CRM: web and phone app

A full CRM, on the web and as an installable phone app, that lets a business head in India run a hotel-contracting manager working on the ground in Vietnam: one pipeline, one task list, one record of every visit, offer and follow-up, with our own sales and guest-feedback data on every hotel.

**At a glance**

- **A real app, not a dashboard**: sign-in, roles, a pipeline you drag hotels through, tasks with due dates, a log of every call and visit, soft deletes and a change history on every record.
- **Built for a team in another country**: the contracting manager works from the phone in Vietnam; the business head sees the same pipeline from India, can switch to "see the CRM as" that person, and knows who has gone quiet and what is overdue.
- **Inspections from the phone**: a step-by-step site visit with photos and room videos uploaded straight to private storage.
- **Our data inside the CRM**: how much we sell each hotel, what we pay a night, what guests complain about, the catalogue's status and a scorecard, refreshed every night from the Supply dashboard.

`Status: Live since November 2026 (phone app since December 2026)` · `Users: contracting manager, business head, CBO` · `Stack: Neon Postgres, Python on Vercel, vanilla JS installable web app, Vercel Blob, Trailix API`

![The Supply CRM on a laptop and as an installed phone app: the hotel pipeline as a board, and the same stages as tabs you swipe through on the phone.](../assets/screens/supply-crm-app.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Vietnam is a core destination for us, and the business wanted more of its hotels on contract: better rates, rooms held for us, extras for honeymooners. One contracting manager works on the ground in Vietnam. The BU2 business head (BU2 is our Bali and Vietnam business unit) manages that role.

Contracting is a long funnel. Find a hotel, reach the right person, visit, get a proposal, negotiate, sign, go live, and later renew. The business head needed to see where every hotel stood, what had been offered and who had gone quiet, both from the contracting manager's side and from their own. The contracting manager needed one place that showed how much we sell a hotel, what we pay for it and what guests complain about, which is exactly what you want walking into a negotiation.

Our sales CRM is built for customer leads, not hotel suppliers. A spreadsheet does not do tasks, stage history or reminders. I wrote a short spec of what a hotel-contracting funnel needs and built the CRM from it.

## What it does

### Run the pipeline

- **Stages**: Identified → Contacted → In discussion → Site visit done → Proposal received → Negotiating → Agreement signed → Live, plus Dropped. Every move is dated, so time in stage and outreach-to-signature are measured, not remembered.
- **A reason for every drop**: dropping a hotel needs a reason from a fixed list (rates not competitive, no allocation offered, hotel not interested, payment or cancellation terms, quality below our standard, blacklisted by Supply, location doesn't suit our trips, low demand from our guests, chose another hotel, or other with a note). The server refuses a drop without one, so "why hotels drop" is real data.
- **Board and list**: a board with one column per stage, and a sortable list. Cards show city, star grade, SIC or private, priority, days in stage, next action, last touch, rate against the public price, contract end, status chips, the scorecard badge and whether the hotel has been inspected. The list exports to CSV.
- **Filters**: city, star grade and owner up front; priority, category and stage under "More filters"; SIC or private; and one "Needs attention" chip that gathers overdue follow-ups, hotels in talks with no next action, hotels gone quiet, and contracts about to end.
- **Change log and soft deletes**: every write is recorded with who and when, nothing is ever hard-deleted, and each hotel has a History tab.

### On the phone

The same link on a phone opens a layout made for working on the move, and it installs to the home screen as its own app.

- **Bottom bar**: Today, Pipeline, a pink Log button, Tasks, More.
- **Pipeline**: stage tabs with counts; swipe between stages; each card has a one-tap "Move to" the next stage, and a stage sheet for anything else (Dropped asks for the reason). Mine, Needs attention or Everyone's; city; SIC or private; search.
- **Hotel page**: the stage chevrons from the laptop (tap to move; moving back asks first), call or WhatsApp the main contact, log, next action, rooms and cost, guest feedback, and a link to the full record.
- **Log in two taps**: pick a hotel (overdue and due-today ones first), tap one of six activity types, type what happened, optionally move the stage and tick the follow-up done, and pick the next follow-up: tomorrow, in three days or next week.
- **Installs to the home screen**: as "Supply CRM", from the same link and sign-in. An Install button opens the browser's own install dialog, or shows the steps for that browser when it offers none (in-app browsers inside WhatsApp or Gmail cannot install).

### Do the day's work

- **Today page**: per person: overdue follow-ups, follow-ups due today, hotels needing attention with the reason, renewals due, the latest activity, and a pipeline card with a count per stage.
- **Log an activity**: call, email, meeting, site visit, WhatsApp or note. One save can move the stage, close the current next action and set the next one.
- **No hotel in talks without a next step**: the next action is the hotel's earliest open task. A hotel in talks with none is flagged everywhere until someone sets one.
- **Tasks page**: mine or everyone's. Anyone can create and assign a task, with or without a hotel: follow-up, action point (something the hotel must fix) or internal.

### Know the hotel before the call

- **Hotel card**: status chips from Trailix, our hotel catalogue (in the catalogue, Collection, Handpicked, Contracted, Blacklisted, with the Supply dashboard's blacklist flag folded in); SIC or private; area. A five-check "DB scorecard", each against a fixed bar: not blacklisted, star grade, guest review score on a public booking site, number of reviews (a soft check), and the smallest room's size from the last inspection, else the catalogue. Performance: bookings in the last six months and this year, % negative from guest ratings, what we paid a night, the B2B feed rate (the supplier's cost per night on our quotes, with its cheapest and dearest month), and the top complaints. The last inspection's verdict and one-line summary sit on top.
- **Details and contacts**: destination, city and area, star grade, rooms, chain or independent, our category, SIC or private (with whether it came from the hotel master or was set by hand), website and catalogue id. Contacts at the hotel with role, phone, email and who owns the relationship on our side; call or WhatsApp in one tap.
- **Rooms and cost**: every room we sell there (the catalogue room, or the name as sold with "also sold as"), room nights, share, cost per night in US dollars, and guest complaints by room with what guests said. "+ Action point" turns a room's complaints into a pre-filled task for the hotel. Windows: six months, twelve months, overall. A "sold by month" table shows bookings and stays.
- **Quality and NPS**: month by month, guests who rated, "Not for me" and % negative; what guests wrote, word for word, with the room they stayed in; audits with date, auditor, score, issues and photos; open action points.
- **Commercial terms**: rates by room category, season and meal plan, with validity dates; our net rate against the public OTA (online travel agency) rate for the same room, giving a rate advantage. Contracts with type (direct allocation, pre-buy, multi-quarter, static rates), status (draft, sent, signed, expired, terminated), rooms committed, release days, inclusions won (room upgrade, late check-out, honeymoon set-up and the like), payment and cancellation terms, and the signed file or a link.
- **Renewals and inventory**: contract expiry alerts with a lead time the heads set; pre-bought room nights bought, used and left, and the money at risk, per currency.

### Inspect the hotel on site

- **Step by step**: Visit; Hotel and building; Rooms; Breakfast; Location and SIC; Commercials heard; Verdict; Other photos; Review and submit. On a laptop the steps sit on the left. On the phone it is one full-screen step at a time, with the camera for photos and room videos.
- **Pre-filled where we already know**: rooms come from the last inspection, else from the catalogue's room list (the view is read from the room's name, which proved the more dependable source). The supplier's feed rate and what we paid are filled in under Commercials.
- **Rules checked by the server**: required fields, exactly one base room, a row for every room type, at least one room video, the bed type stated on the base room. The contracting filters and the scorecard only warn, but recommending a hotel that fails one needs "conditions before we sign". A second-opinion field records who else saw it.
- **Submit makes the next step**: the inspection locks (a later visit is a new record), a site-visit activity is logged, and the hotel moves to Site visit done if it was earlier. The verdict's action creates a task: add to or remove from the collection; blacklist (a task for the business head, because Supply changes Trailix, not the CRM); or request a contract through a DMC or directly (a task for the hotel's owner with the room category and target price, due in a few days).
- **Tied to the stage**: inspections appear from Site visit done onward, and moving a hotel into that stage opens one.

### See the supply side

- **Supply page**: every Vietnam hotel we sell, not only the ones in the pipeline, from the Supply dashboard's feeds. Sold by booking date or stayed by check-in; three, six or twelve months or overall; city, search and "in the CRM only". Five category cards (Gold, Handpicked, Collection, Not in collection, Blacklisted) count every stay and rating under the category the hotel had on that date. The table shows bookings, stays, room nights, cost a night, ratings and % negative, the category now and "was X until" a date. Click a hotel for its room types; hotels already in the CRM link straight in.

### Manage the pipeline

- **Dashboard**: tiles for hotels in talks, signed, time from outreach to signature, onboarding time, rate advantage and overdue follow-ups; the funnel with conversion from the previous stage, hotels here now with median days, and hotels stuck too long; why hotels drop; each person's pipeline; a coverage grid of signed and live hotels by city and star grade against targets the heads set by clicking a cell; the funnel by city. Every tile can be split SIC or private.
- **Renewals page**: signed contracts, renewals due, contracts that ended without renewal, pre-buy left, money at risk, and the contracts ending soon.
- **Team and settings**: heads add, edit or switch off people, set how many days count as "quiet" or "stuck" and when renewals alert, and pull fresh Supply numbers on demand.

### Who sees what

- **Sign-in**: the same email and password as our sales dashboards. A separate access list decides who can open the CRM. The contracting manager has a CRM-only sign-in that every other dashboard rejects.
- **See the CRM as**: the business head, the CBO and the admin can view as everyone or as one person: that person's Today page, tasks and hotels. Edits still save under their own name.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-overview.jpg"><img src="../assets/screens/supply-crm-hotel-overview.jpg" alt="Everything to know before the call: catalogue status, a five-check scorecard, what we sell and pay, and the next action."></a><br><sub>Everything to know before the call: catalogue status, a five-check scorecard, what we sell and pay, and the next action.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-rooms.jpg"><img src="../assets/screens/supply-crm-hotel-rooms.jpg" alt="Every room we sell at the hotel, its cost per night and the complaints guests made about it."></a><br><sub>Every room we sell at the hotel, its cost per night and the complaints guests made about it.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-quality.jpg"><img src="../assets/screens/supply-crm-hotel-quality.jpg" alt="Guest feedback for one hotel, by window and by room, with a one-click action point for the hotel."></a><br><sub>Guest feedback for one hotel, by window and by room, with a one-click action point for the hotel.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-activity.jpg"><img src="../assets/screens/supply-crm-hotel-activity.jpg" alt="Log a call, email, meeting or site visit and set the next follow-up in the same step."></a><br><sub>Log a call, email, meeting or site visit and set the next follow-up in the same step.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-commercial.jpg"><img src="../assets/screens/supply-crm-hotel-commercial.jpg" alt="Signed contract terms and rates by room and season, against the public online rate for the same room."></a><br><sub>Signed contract terms and rates by room and season, against the public online rate for the same room.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-renewals.jpg"><img src="../assets/screens/supply-crm-hotel-renewals.jpg" alt="When the contract ends, and how many pre-bought room nights are used, left and at risk."></a><br><sub>When the contract ends, and how many pre-bought room nights are used, left and at risk.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-history.jpg"><img src="../assets/screens/supply-crm-hotel-history.jpg" alt="Every edit to a hotel, who made it and when; nothing is ever hard-deleted."></a><br><sub>Every edit to a hotel, who made it and when; nothing is ever hard-deleted.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-hotel-inspection-view.jpg"><img src="../assets/screens/supply-crm-hotel-inspection-view.jpg" alt="A submitted site inspection: verdict, contracting filters and the scorecard at the visit."></a><br><sub>A submitted site inspection: verdict, contracting filters and the scorecard at the visit.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-today.jpg"><img src="../assets/screens/supply-crm-today.jpg" alt="The day's work in one page: overdue follow-ups, hotels needing attention and the latest activity."></a><br><sub>The day's work in one page: overdue follow-ups, hotels needing attention and the latest activity.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-tasks.jpg"><img src="../assets/screens/supply-crm-tasks.jpg" alt="Everyone's open tasks, overdue first, with the ones done recently alongside."></a><br><sub>Everyone's open tasks, overdue first, with the ones done recently alongside.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-dashboard.jpg"><img src="../assets/screens/supply-crm-dashboard.jpg" alt="The contracting funnel, why hotels drop, each person's pipeline and coverage against target."></a><br><sub>The contracting funnel, why hotels drop, each person's pipeline and coverage against target.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-supply.jpg"><img src="../assets/screens/supply-crm-supply.jpg" alt="Every hotel we sell, counted under the category it had on the date, with one hotel opened to its room types."></a><br><sub>Every hotel we sell, counted under the category it had on the date, with one hotel opened to its room types.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-renewals.jpg"><img src="../assets/screens/supply-crm-renewals.jpg" alt="Signed contracts, renewals due and pre-bought rooms with the money at risk."></a><br><sub>Signed contracts, renewals due and pre-bought rooms with the money at risk.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-team.jpg"><img src="../assets/screens/supply-crm-team.jpg" alt="Who can open the CRM and in what role, managed by the heads."></a><br><sub>Who can open the CRM and in what role, managed by the heads.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-phone-today.jpg"><img src="../assets/screens/supply-crm-phone-today.jpg" alt="On the phone: today's follow-ups and the pipeline at a glance, with the pink Log button always in reach."></a><br><sub>On the phone: today's follow-ups and the pipeline at a glance, with the pink Log button always in reach.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-phone-pipeline.jpg"><img src="../assets/screens/supply-crm-phone-pipeline.jpg" alt="Stage tabs with counts; move a hotel on to the next stage in one tap."></a><br><sub>Stage tabs with counts; move a hotel on to the next stage in one tap.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-phone-hotel.jpg"><img src="../assets/screens/supply-crm-phone-hotel.jpg" alt="The hotel page on the phone: stage chevrons, log or inspect, and the hotel card."></a><br><sub>The hotel page on the phone: stage chevrons, log or inspect, and the hotel card.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-phone-log.jpg"><img src="../assets/screens/supply-crm-phone-log.jpg" alt="Log in two taps: pick the activity, say what happened, set the next follow-up."></a><br><sub>Log in two taps: pick the activity, say what happened, set the next follow-up.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-phone-inspection.jpg"><img src="../assets/screens/supply-crm-phone-inspection.jpg" alt="A site inspection read back on the phone, check by check."></a><br><sub>A site inspection read back on the phone, check by check.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/supply-crm-board.jpg"><img src="../assets/screens/supply-crm-board.jpg" alt="The contracting pipeline as a board, filtered to the hotels that need attention: stage, chips, scorecard badge and next step on every card."></a><br><sub>The contracting pipeline as a board, filtered to the hotels that need attention: stage, chips, scorecard badge and next step on every card.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Store.** Our own Neon Postgres, because the company database is read-only for analytics. Soft deletes and a change table on every write. Files go to private Vercel Blob storage and are served only after a sign-in check. Large uploads (room videos) go straight from the browser to storage with a short-lived token; videos play back in small pieces.

**Nightly pulls.** Per hotel: bookings, room nights, guest ratings and % negative from the hotel scorecard on the [Supply dashboard](supply-dashboard.md); rooms and cost from its hotel lines; category histories from the [Hotels view](hotels-view.md); guest comments from the deal-level feedback feed; SIC or private from the itinerary builder's hotel master (a tag set by hand is never overwritten). A second nightly job reads catalogue facts from Trailix and supplier feed rates from our quotes. A failed pull keeps the last good copy. At launch and after each change, I checked the CRM's numbers against the Supply page's own functions on the same live data, hotel by hotel and window by window, and they were equal; room totals add up to the scorecard.

**Matching.** A CRM hotel matches the booking data by its normalised name plus the shared alias map, never by catalogue id alone.

**Starting list.** The pipeline began with the Vietnam hotels on our preferred lists plus every hotel with steady bookings in the last six months. Contracted hotels started as Live, blacklisted ones as Dropped with "Blacklisted by Supply", the rest as Identified.

**Gaps.** The hosted app is not yet connected to Trailix, so catalogue facts stay as of early December 2026 until that connection is added. Reminders by email or WhatsApp are not built; overdue follow-ups show in the app. An AI read-out of each hotel was the lowest priority and is not built.

## Hard parts

- **An id join glued hotels together.** A booked line's catalogue id can belong to a swapped or "or similar" hotel. Joining on id put one hotel's bookings on several others. I match on the normalised name and the alias map only, drop placeholder names like "Hotel booked by guest", and ignore cities in another country.
- **"Quoted" was not what it looked like.** The Supply dashboard's quote panel sums rows per hotel, month, portal and day, so its "deals quoted" for a busy hotel was far above any real deal count. I switched to the Hotels view rule (one per deal and hotel, by PDF date). Then I looked again at what the contracting manager does with it: negotiate on what we actually book, not on what sellers quote. Quote counts came off the card, the phone and the Supply page.
- **Room-level cost when the rooms have no common name.** Only part of our stays carry a catalogue room; the rest have whatever the portal called it ("Deluxe oceanview (breakfast included)"). I group names that differ only by bed type, meal plan, smoking or word order, treat sea and ocean as the same, fold them into the catalogue room when they match, and gather the small leftovers into "other room names". Room nights stay exact; only the labels are grouped.
- **Videos bigger than a function can carry.** Room videos run far past Vercel's request and response limits. The browser now uploads straight to private storage with a short-lived signed token, and playback streams in byte ranges. Finding the one upload header the storage's cross-origin rules refuse took longer than the rest.
- **My first phone version was a list.** I cut the phone layout down to a searchable list with the stage as a small pill. That defeated the point of a CRM: where each hotel stands and moving it on. I rebuilt it around the pipeline (stage tabs, swipe, one-tap moves) and put a pipeline card on Today. The rule I took from it: a simple view keeps the core loop on the first screen and cuts everything else.
- **A sign-in for one app only.** The contracting manager needed to reach the CRM and nothing else. Accounts are shared across our dashboards, so I gave that account a site code that every other login refuses, and checked each one rejects it.

## How it evolved

- **November 2026**: built from my spec and live the same day for the Vietnam contracting role, with the business head and the CBO as heads. A simplicity pass that evening: a two-group menu, one "Needs attention" chip instead of four, panel tabs named after the spec's sections, a lighter activity form. Categories re-tagged when the tier rule changed.
- **December 2026**: the contracting manager's own sign-in replaced the placeholder, and every hotel moved to that account. Rooms and cost plus SIC or private, at the CBO's request. The phone app, then its rebuild around the pipeline, the name "30 Sundays Supply CRM" with its own icon, and an Install button. The hotel card and inspections from the business head's spec, the Supply page, inspections tied to Site visit done, categories renamed to Trailix's labels, and quote counts removed in favour of booking data.

## My role

I wrote the spec, chose to build it rather than bend the sales CRM, and built the store, the API, the laptop page and the phone app. I wired it to the Supply dashboard and the Hotels view so its numbers match theirs, and checked that they do. I add people, take the business head's and the CBO's changes, and deploy and check every change live.
