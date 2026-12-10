# Supply CRM: web and phone app

A full CRM, on the web and as an installable phone app, that lets a business head in India run a hotel-contracting manager on the ground in Vietnam: one pipeline, one task list, one record of every visit, offer and follow-up, with our own sales and guest-feedback data on every hotel. I wrote the spec and built it.

`Status: Live since November 2026 (phone app since December 2026)` · `Users: contracting manager, business head, CBO` · `Stack: Neon Postgres, Python on Vercel, vanilla JS installable web app, Vercel Blob, Trailix API`

![The Supply CRM on a laptop and as an installed phone app: the hotel pipeline as a board, and the same stages as tabs you swipe through on the phone.](../assets/screens/supply-crm-app.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Vietnam is a core destination for us, and the business wanted more of its hotels on contract: better rates, rooms held for us, extras for honeymooners. One contracting manager works on the ground in Vietnam. The business head for Bali and Vietnam manages that role from India.

Contracting is a long funnel, from first contact through a visit and a negotiation to a signed contract and its renewal. The business head needed to see where every hotel stood, what had been offered and who had gone quiet. The contracting manager needed one place that showed how much we sell a hotel, what we pay for it and what guests complain about. Our sales CRM is built for customer leads, not hotel suppliers, and a spreadsheet does not do tasks, stage history or reminders.

## The design idea: manage at a distance through the record

A business head in India cannot stand beside someone visiting hotels in Vietnam. The record has to do that job, so the CRM makes it complete by design. Every stage move is dated. A hotel cannot be dropped without a reason. A hotel in talks with no next step is flagged everywhere until someone sets one. A site visit is a structured inspection with photos and room videos, not a line of notes. Then the CRM puts our own numbers on every hotel, so a negotiation starts from what we actually book, what we pay and what guests say.

## What it does

### Run the pipeline

- **Identified to Live, plus Dropped**: every move is dated, so time in stage and outreach-to-signature are measured, not remembered.
- **A reason for every drop**, from a fixed list. The server refuses a drop without one, so "why hotels drop" is real data.
- **Board and list**: each card shows the next action, days in stage, our rate against the public price, contract end and whether the hotel has been inspected.
- **Needs attention**: one filter that gathers overdue follow-ups, hotels in talks with no next action, hotels gone quiet and contracts about to end.
- **Nothing lost**: every write recorded with who and when, and soft deletes only.

### Work from the phone

- **Its own app**: the same link and sign-in install to the home screen as "Supply CRM", with a layout built for working on the move.
- **The pipeline first**: stage tabs to swipe through, a one-tap move to the next stage on every card, and a reason asked for on a drop.
- **Log in two taps**: pick a hotel (overdue ones first), pick the activity, say what happened and set the next follow-up. One save can also move the stage.

### Do the day's work

- **Today**: for each person, overdue and due follow-ups, hotels needing attention with the reason, renewals due and a count per stage.
- **A next step on every hotel in talks**: the next action is the hotel's earliest open task.
- **Tasks anyone can assign**: follow-ups, action points the hotel must fix, internal work.

### Know the hotel before the call

- **Status and scorecard**: the hotel's category and blacklist status from Trailix, our hotel catalogue, and a five-check scorecard (blacklist, star grade, review score, review count, smallest room size).
- **Our performance with it**: bookings, % negative from guest ratings, what we paid a night, the supplier's feed rate on our quotes, and what guests wrote, word for word.
- **Rooms and cost**: every room we sell there, with room nights, cost per night and complaints by room. One click turns a room's complaints into a task for the hotel.
- **Commercial terms**: rates by room, season and meal plan; our net rate against the public OTA rate; contracts with rooms committed, inclusions won, payment and cancellation terms and the signed file.
- **Renewals and inventory**: expiry alerts, and pre-bought room nights used and left with the money at risk.

### Inspect the hotel on site

- **Step by step on the phone**, one full-screen step at a time, with the camera for photos and room videos.
- **Pre-filled where we already know**: rooms from the last inspection or the catalogue, plus the supplier's feed rate and what we paid.
- **Rules checked by the server**: required fields, one base room, a row for every room type, at least one room video. Recommending a hotel that fails a contracting filter needs conditions before we sign.
- **Submit makes the next step**: the inspection locks, the visit is logged, the hotel moves to Site visit done, and the verdict creates the task: change the collection, blacklist, or request a contract.

### Manage the team and the supply side

- **Dashboard**: time to signature, rate advantage, the funnel with hotels stuck too long, why hotels drop, each person's pipeline, and signed hotels by city and star grade against targets the heads set.
- **Supply page**: every Vietnam hotel we sell, in the pipeline or not, with bookings, stays, cost and ratings counted under the category the hotel had on that date.
- **See the CRM as**: the business head, the CBO and the admin can view as one person (their Today page, tasks and hotels), while their edits save under their own name.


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

- **Own store.** Neon Postgres, because the company database is read-only for analytics. Room videos run far past Vercel's request limits, so the browser uploads them straight to private Blob storage with a short-lived signed token, and files are served only after a sign-in check.
- **Nightly pulls.** Bookings, room nights, ratings, rooms and cost from the [Supply dashboard](supply-dashboard.md); category histories from the [Hotels view](hotels-view.md); guest comments from the deal-level feedback feed; Trailix facts and supplier feed rates from a second job. A failed pull keeps the last good copy.
- **Checked equal.** At launch and after each change I compared the CRM's numbers with the Supply page's own functions on the same live data, hotel by hotel and window by window. They were equal.
- **Matching.** A CRM hotel matches the booking data by its normalised name plus the shared alias map, never by catalogue id alone.
- **Starting list.** The Vietnam hotels on our preferred lists plus every hotel with steady bookings in six months. Contracted ones started as Live, blacklisted ones as Dropped, the rest as Identified.
- **Access.** The same sign-in as our sales dashboards, with a separate access list for the CRM. The contracting manager's CRM-only sign-in is refused by every other dashboard, checked one by one.

## Hard parts

- **An id join glued hotels together.** A booked line's catalogue id can belong to a swapped or "or similar" hotel, so joining on id put one hotel's bookings on several others. I match on the normalised name and the alias map only, drop placeholder names like "Hotel booked by guest", and ignore cities in another country.
- **"Quoted" was not what it looked like.** The Supply dashboard's quote panel sums rows per hotel, month, portal and day, so its "deals quoted" for a busy hotel was far above any real deal count. I switched to the Hotels view rule, one per deal and hotel. Then I looked again at what the contracting manager does with it: negotiate on what we actually book. Quote counts came off the CRM in favour of booking data.
- **Room-level cost when rooms have no common name.** Only part of our stays carry a catalogue room; the rest carry whatever the portal called it. I group names that differ only by bed type, meal plan, smoking or word order, treat sea and ocean as one, and fold them into the catalogue room when they match. Room nights stay exact; only the labels are grouped.
- **My first phone version was a list.** It defeated the point of a CRM: where each hotel stands, and moving it on. I rebuilt it around the pipeline, with stage tabs, swipes and one-tap moves. The rule I took from it: a simple view keeps the core loop on the first screen and cuts everything else.

## How it evolved

- **November 2026**: built from my spec and live the same day for the Vietnam contracting role, with the business head and the CBO as heads. A simplicity pass that evening: a two-group menu, one "Needs attention" chip instead of four, a lighter activity form.
- **December 2026**: the contracting manager's own sign-in, with every hotel moved to it; rooms and cost at the CBO's request.
- **December 2026**: the phone app, rebuilt around the pipeline and named "30 Sundays Supply CRM".
- **Later in December 2026**: the hotel card and inspections from the business head's spec, the Supply page, and categories renamed to Trailix's labels.

## My role

I wrote the spec, chose to build it rather than bend the sales CRM, and built the store, the API, the laptop page and the phone app. I wired it to the Supply dashboard and the Hotels view so its numbers match theirs, and checked that they do. I add people, take the business head's and the CBO's changes, and check every change live.
