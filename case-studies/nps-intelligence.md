# NPS intelligence

A pipeline that turns every post-trip comment into a reason, an owner and the hotel or activity it is really about, so the CBO, the supply team and the business heads know what to fix.

`Status: Live since August 2026` · `Users: CBO, supply team, business heads, leadership` · `Stack: Postgres, Gemini, Python on Vercel with a nightly cron, Neon, vanilla JS`

![Weekly NPS, and a bridge that shows which month dropped out and which came in to move the rolling number.](../assets/screens/nps-pulse-weekly.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

After every trip the couple gets a WhatsApp form. One question asks whether they would recommend us; that gives the NPS (the share of promoters minus the share of detractors). Then each hotel and activity on the trip gets "Loved it", "Liked it" or "Not for me", with an optional reason or comment.

The score was easy. The why was not. When a destination's NPS fell, nobody could say whether it was one hotel, one tour, the on-trip support, or a seller promising something the package never had. The raw answers don't say. Guests type a hotel complaint under the day's tour because that was the only box for that date. Many comments are a single tapped option, and the same text can land twice. Some complaints are about rain or a delayed flight, which no supplier owns. And a rolling three-month NPS jumps when an old month drops out, so a "recovery" can be nothing more than a bad month leaving the window.

Spreadsheets of comments did not scale, and a dashboard of counts by box would have blamed the wrong suppliers. I needed comments read into reasons and owners, pinned to what was actually sold on that deal, and an NPS number that no model ever touches.

## What it does

### Read every comment

- **Reasons and sub-reasons**: Gemini tags each comment with one or more of seven reasons (product quality, service, food and dining, pricing and billing, itinerary planning, coordination and communication, expectation gap) and a sub-reason under each (room size, cleanliness, activity cut short, upsell pressure and so on). On screen the taxonomy always reads "Reason › sub-reason".
- **Owners**: the owner follows the reason. A supplier reason on a hotel or activity belongs to Supply. Coordination, expectation gaps and billing surprises belong to operations. Itinerary planning belongs to sales, because the trip is designed before the sale. Weather and airlines are outside our control. A complaint with no stated reason is "unresolved", not guessed.
- **Attribution to what was sold**: each comment is placed on a line of its own deal, never another deal's. A hotel complaint filed under a tour moves to that night's hotel only when the text gives hotel evidence: the hotel's name (two or more telling words, never a lone city name), or hotel words like room or breakfast. Food stays with the tour unless the text says hotel. A named hotel beats a date guess. On a check-out day, the hotel being left wins.
- **Noise rules**: external causes (weather, flights, luggage, visas) are detected by whole words plus a cause word, and leave supplier scores; if we also handled the problem badly, the comment counts on its card as well. The same text filed twice on one deal within a week counts once. "We skipped this tour" does not count against the tour. Free-day placeholder lines are trip-level, not suppliers.
- **Calibration**: labels are checked against an independent read before anyone acts on them: blind AI reviewers on a fixed test set in September 2026, hand-labelled samples for the call owners later. I ruled on every disagreement, and the rulings went into the prompt and a regression test suite. There is no human-labelled gold set yet, so the dashboard calls its figure "automated cross-check agreement", not accuracy. A read of every distinct comment from November 2026 showed that tapped options carry much of the volume and that the model handled them unevenly. The lesson: a fixed list of options needs a fixed option-to-reason map, not a model, and the model should be kept for typed text. That change is next.

### Quality and NPS tab

- **Destination NPS and health**: NPS on rolling three-month windows with a selectable end month, the response count beside both windows, promoters and detractors, and a "low sample" label instead of a hidden row.
- **Destination story: why NPS is off**: the reasons behind the score for one destination, with a "who owns it" block that adds up to the whole (Supply, operations, sales, unresolved). Further views split what is ours to fix by team, by specific failure and by destination.
- **Supply scorecard**: every hotel and activity card with responses, % negative, bookings, main reasons, a verdict, an owner, the city and the blacklist flag.
- **Decision playbook**: nine lists. Blacklisted but still being sold (including upcoming trips); stop or replace; fix with the property; push harder (well rated on real volume, so sell more); looks bad but too little data (wait before judging); disliked, reason unclear; unresolved, needs a hotel or activity; an action register; a manual review queue. Each property carries a recommended action. Gemini writes it for properties with a real negative signal, and the prompt is told whether we hold a contract or DMC relationship (we can ask for a fix) or only buy through a portal (we can only stop featuring it or swap). A column of upcoming check-ins shows how many couples are about to stay there.
- **Feedback by partner**: who we bought the problem from, and which reasons each partner collects.
- **Outside our control**: by kind and comment by comment. Comments that also had an internal failure are listed here and kept on their card, with a label saying so.
- **Review window and city**: Overall, twelve, six or three months for the reviews (NPS itself stays on the rolling three months), and a city filter on every table.
- **One drill behind every click**: reason → sub-reason → the hotels and activities affected → what guests wrote. Breadcrumb, period and component switches, and the mapping detail (how a comment was placed, with what confidence, which candidates, which rule version) behind a checkbox. Excel and CSV exports carry those provenance columns.

### NPS Pulse tab

- **Destination and period bar**: last week, last month, three, six or twelve months, plus a component switch (hotels, activities, trip-level).
- **Tiles**: trip NPS for the period against the period before; the negative share of hotel and activity ratings; the official rolling three-month NPS, so the two never get confused.
- **Weekly NPS and the bridge**: a weekly chart for the last half year (calendar weeks, a week is the smallest grain that is not noise), and a bridge that shows why the rolling three-month number moved: previous window, the month that dropped out, the month that came in, current window.
- **Pulling NPS down / lifting NPS**: hotels and activities ranked by sales-weighted impact: how many more (or fewer) unhappy guests they produce than an average property on the same sales. A property counts as lifting NPS only if it is better than the destination average on real sales, never just because it has many happy ratings.
- **Will drag us down (owned by Supply)**: weak hotels and activities with bookings checking in over the next 60 days, ranked by the extra unhappy guests those trips are likely to bring. Rates are pulled toward the destination average when the sample is small.
- **Quick fixes and swaps**: a remedy appears only when one complaint dominates. Fix it with the property; swap a hotel whose problem is structural for a same-city hotel that runs clearly better; rework an activity that disappoints. When no better hotel exists in that city, it says "sourcing gap" instead of inventing a swap.
- **Week by week**: ratings, would recommend, would not, weekly NPS.
- **Deal-level view**: click a week (or open the view) for one row per deal: the trip answer, hotels and activities marked "Not for me", what the unhappy ratings said, trip dates and a link to the sold itinerary PDF. A second view lists every rating and comment with the dashboard's own reasons and mapped hotel or activity. Excel and CSV.

### The AI read-out

- **Words only**: the browser sends Gemini the exact facts on screen. The model writes a headline, what pulled NPS down, what lifted it, what will drag, and quick fixes. It never computes.
- **Every number checked**: code checks every number in the reply against the facts. A summary line with a number the facts do not hold is dropped, and the page says how many were dropped. An answer in the Ask box keeps its text but lists any number it could not verify.
- **Only on demand**: nothing calls the model when the dashboard loads. The summary is written when someone opens the Pulse read-out, cached in their browser for those exact facts, and rewritten on request. If the model is down, a computed summary from the same facts stays on screen. Off-topic questions and "add these up" requests are refused.

### A second source: post-trip calls

- **What it is**: the reservations team calls couples after the trip and logs a verdict (positive, mixed or negative), what went well, what to fix and a quote. I found the log in November 2026 and compared it with the form trip by trip.
- **How I connected to it**: the call log lives in the reservations team's own cloud Postgres database, outside the company database, and its port refuses outside addresses. Instead of asking for an address allowlist, I connected through Google's Cloud SQL connector, which signs in with a Google account. The tech team granted my account the database client role, and I read through a read-only login that cannot insert anything. It runs from my laptop for now: the Google sign-in has to be renewed every so often, so each review states the last day of calls it includes.
- **What it showed**: the calls reach trips the form never hears from, and they cover our own service, which the form does not ask about (it asks about hotels and tours). The two sources can tell different stories about the same trip.
- **How it is used**: NPS stays the form's number on every surface, so it stays comparable month to month. The call is a second, named lens: "on the call", never "NPS". Each "what to fix" point gets one owner (trip manager, reservations, itinerary plan, sales promise, DMC, hotel) and an issue code inside it, both from Gemini, checked against a hand-labelled sample before the full run. It is in the monthly review and in per-hotel feedback workbooks. It is not on the dashboards yet, because the hosted pipeline would need its own service account with the same database role; that connection is with the tech team.

### The NPS view for business heads

- **Destination chips and Month / Week / Custom periods**, in a filter bar that stays on screen.
- **Three tiles and three trend graphs**: NPS, the share of hotel ratings marked negative, and the share of activity ratings marked negative. Each tile shows the change, a bar with a marker at the target and the gap to it.
- **Key pointers**: one card each for the overall trip, hotels and activities. Each card has a count line, one sentence built from a fixed template (no AI writes it), and the top reasons with their share. The reasons come from the tags of the [NPS classifier](nps-intelligence.md).
- **Pop-ups**: the hotels or activities to fix first, with their own negative rate, how concentrated a reason is ("one hotel holds most of it"), whether the hotel is already blacklisted in the hotel catalogue (marked as solved), its collection tier, and what guests wrote. Option taps are counted; typed comments are quoted.
- **Splits**: overall, couple vs multi-pax trips, trips with or without a collection hotel, supplier type (DMC, the local ground operator; online portal; or the hotel's own voucher), and DMC. A cell on too few responses shows a dash.
- **Collection hotels tab** (BU2): the share of hotel stays sold in the curated collection, and NPS with vs without one.
- **Tasks**: a tracker per business unit (category, action, metric, timeline, status, outcome, mark done).

### Elsewhere
- **Ask Dory**: leaders can ask NPS questions in Claude through our own MCP tool, which reads the same data and labels.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/nps-destination-story.jpg"><img src="../assets/screens/nps-destination-story.jpg" alt="The reasons behind NPS, each with its share of complaints and its top sub-reasons, with the supplier scorecard below."></a><br><sub>The reasons behind NPS, each with its share of complaints and its top sub-reasons, with the supplier scorecard below.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/nps-reason-drill.jpg"><img src="../assets/screens/nps-reason-drill.jpg" alt="One complaint reason opened: its sub-reasons, how many guests raised each, and what they wrote."></a><br><sub>One complaint reason opened: its sub-reasons, how many guests raised each, and what they wrote.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/nps-reason-drill-hotels.jpg"><img src="../assets/screens/nps-reason-drill-hotels.jpg" alt="The same reason by hotel: which properties carry the complaints, with their tier and whether they are already blacklisted."></a><br><sub>The same reason by hotel: which properties carry the complaints, with their tier and whether they are already blacklisted.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/nps-decision-playbook-stop.jpg"><img src="../assets/screens/nps-decision-playbook-stop.jpg" alt="The decision playbook: hotels and activities to stop selling, fix or keep, ordered by how many upcoming bookings they touch."></a><br><sub>The decision playbook: hotels and activities to stop selling, fix or keep, ordered by how many upcoming bookings they touch.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/supply-quality-nps.jpg"><img src="../assets/screens/supply-quality-nps.jpg" alt="Quality & NPS: post-trip scores by destination, hotel and activity, each with the complaints behind it."></a><br><sub>Quality & NPS: post-trip scores by destination, hotel and activity, each with the complaints behind it.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/leadership-nps-view.jpg"><img src="../assets/screens/leadership-nps-view.jpg" alt="The NPS view: destination and period chips, three scorecards against target, three trend graphs and the month-by-month table."></a><br><sub>The NPS view: destination and period chips, three scorecards against target, three trend graphs and the month-by-month table.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/leadership-nps-hotels-popup.jpg"><img src="../assets/screens/leadership-nps-hotels-popup.jpg" alt="The hotels pop-up: which hotels draw the most negative ratings, the top reasons and how concentrated each one is, which are already solved, and what guests wrote."></a><br><sub>The hotels pop-up: which hotels draw the most negative ratings, the top reasons and how concentrated each one is, which are already solved, and what guests wrote.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Source.** The WhatsApp form's feedback table in Postgres, joined to the deal, its sold itinerary and the supply data (which hotel or activity, from which partner, which city). Post-trip calls come from the reservations team's database, read from the laptop through the Cloud SQL connector and joined on the deal; that log carries no destination, so the destination comes from the deal.

**The NPS itself uses no AI.** Promoters minus detractors on the trip question, computed in SQL. Every rebuild checks that the NPS values are unchanged by any attribution or labelling change.

**One definition of "% negative" at every level.** Negative responses ÷ responses on the card, a response counted once per card. A destination's rate is the sum of its cards, never a different formula. That constraint was set before any of the audit fixes went in.

**Labels.** Each comment is labelled once, keyed by a hash of its text, and stored in our own Neon Postgres with the version of the taxonomy and prompt that wrote it. Changing the taxonomy bumps the version, and the whole backlog is relabelled on the next nightly run. Old labels stay beside the new ones, so a change can be reversed.

**Refresh.** Numbers are recomputed live from Postgres when the page opens (cached for a few minutes). A nightly Vercel cron labels new comments and regenerates recommended actions whose inputs moved: each action is keyed by a signature of the property's verdict, negative count, main reason and contract position, so it is rewritten only when that picture changes.

**Access.** Part of the [Supply dashboard](supply-dashboard.md). The Leadership NPS view sits behind the leadership sign-in, scoped per business unit. Everything is reported in IST, by feedback date.

## Hard parts

- **Moving a comment to the wrong hotel is worse than not moving it.** The first attribution rules matched a hotel on a single word, and city names counted. A tour complaint mentioning a town landed on a hotel in that town; a comment about a boat lunch landed on a hotel because food was "hotel-only". I audited every moved comment, wrote stricter rules (two telling words, named hotel first, food stays with the tour unless the text says hotel, never a guest-arranged placeholder), gave each move a confidence level, and put the evidence in the drill so anyone can check a placement.
- **A rolling window that moves for the wrong reason.** Two back-to-back three-month windows share two months, so the whole difference is one month out and one month in. One reading that a destination had improved was mostly a bad month rolling off. I built the bridge, made the week the working grain, and labelled partial months and small samples instead of suppressing them. The read-out prompt receives the response counts and is told not to call a tiny sample "flawless" or a "collapse".
- **Making the model safe to quote.** Gemini read a fact stored as a negative number and wrote "about minus so-many fewer unhappy guests". Now the sign lives in the field name, never in a value. The number check drops any line with a figure the facts do not hold. A thinking model took too long on the default setting, so the read-out runs with low thinking and a timeout, with the computed summary as the fallback.
- **From a comment dump to a drill.** The first Pulse drill was a wide table of comments with reason pills. It was impossible to read. Every click now lands on a table with counts (reasons, then sub-reasons, then the hotels affected), and raw comments come last. The same drill engine sits behind both tabs, and its counts are checked against the table they came from.
- **Two sources that disagree.** The form and the call can give the same trip opposite answers. Blending them into one score would have broken every month-on-month comparison. I kept them apart, joined them on the deal, and showed the reach gap each time, so the disagreement is information rather than noise.

## How it evolved

- **August 2026**: Gemini labels on comments: what each is about, then the specific failure and owning team for the ones we own. An "Ours to fix" section beside the supplier scorecards. By the end of the month, one two-level taxonomy (seven reasons, sub-reasons) replaced the theme-plus-nature split, which had confused readers.
- **September 2026**: a full audit at the CTO's request: every moved comment and every negative reason read; new attribution, food, external and duplicate rules; a regression test suite. I settled the owner model: the owner follows the reason. Selectable rolling windows, city-level NPS, the review-window toggle, and a redesign that leads with "why NPS is off", matching the root-cause review deck I built for the CBO.
- **October 2026**: NPS Pulse as its own tab. The first version (weekly NPS, the last four complete weeks against the four before, the bridge, top five good and bad, complaint types that grew or eased since the period before, the drag list) was reworked within days into the period-driven tab above, with one structured drill. Comments now sit on a line of their own deal. Labels moved to our own store.
- **November 2026**: the deal-level view with the sold itinerary. The blacklist flag rebuilt on the Trailix API and dated by window. The Leadership NPS view went live. Post-trip calls found, connected read-only through Google's Cloud SQL connector, and compared with the form.
- **December 2026**: a health check of the labels, which found that tapped options should move to a fixed map (next). Hotel categories renamed to Trailix's own labels on the NPS view.

## My role

I designed the taxonomy and the attribution rules, wrote the pipeline and both tabs, and made the definitional calls when the audits raised them. I rule on the samples that calibrate the model, keep the label store versioned, and answer for every number the CBO quotes from it. The post-trip call comparison and its owner model were mine too, end to end.
