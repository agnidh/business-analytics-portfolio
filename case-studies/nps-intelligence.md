# NPS intelligence

A pipeline that turns every post-trip comment into a reason, an owner and the hotel or activity it is really about, so the CBO, the supply team and the business heads know what to fix.

`Status: Live since August 2026` · `Users: CBO, supply team, business heads, leadership` · `Stack: Postgres, Gemini, Python on Vercel with a nightly cron, Neon, vanilla JS`

![Weekly NPS, and a bridge that shows which month dropped out and which came in to move the rolling number.](../assets/screens/nps-pulse-weekly.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

After every trip the couple gets a WhatsApp form: would they recommend us, which gives the NPS, then "Loved it", "Liked it" or "Not for me" on each hotel and activity, with an optional comment.

The score was easy. The why was not. When a destination's NPS fell, nobody could say whether it was one hotel, one tour, the on-trip support or a seller's promise. Guests type a hotel complaint under the day's tour because that was the only box for that date. Some complaints are about rain or a delayed flight. And a rolling three-month NPS jumps when an old month drops out, so a "recovery" can be a bad month leaving the window. A dashboard of counts by box would have blamed the wrong suppliers.

## The design idea: the score stays pure, the words get read

The NPS is promoters minus detractors, computed in SQL, and no model ever touches it. Every rebuild checks that no labelling change has moved it. The model's job is the words: read each comment into a reason and an owner, and pin it to what was actually sold on that deal. When the model writes a summary, it writes words only, and code checks every number in it against the facts.

## What it does

### Read every comment

- **Reason and owner**: Gemini tags each comment with one or more of seven reasons, each with a sub-reason such as room size or upsell pressure. The owner follows the reason: supplier reasons go to Supply, coordination and billing to operations, itinerary planning to sales, weather and airlines outside our control. No stated reason means "unresolved", never guessed.
- **Pinned to what was sold**: each comment sits on a line of its own deal. A hotel complaint filed under a tour moves to that night's hotel only when the text gives hotel evidence, and a named hotel beats a date guess.
- **Noise out**: external causes leave supplier scores, the same text filed twice on one deal counts once, and "we skipped this tour" does not count against the tour.
- **Calibration**: labels are checked against a human-labelled gold set and a blind independent review before anyone acts on them. I ruled on every disagreement, and the rulings went into the prompt and a regression test suite. A read of every distinct comment from November 2026 set one design rule: a fixed list of options maps to reasons through a fixed table, and the model is kept for typed text.

### Decide what to fix (Quality and NPS)

- **Why NPS is off**, per destination: the reasons behind the score, with a "who owns it" block that adds up to the whole.
- **A scorecard for every hotel and activity**: responses, % negative, bookings, main reasons, a verdict, an owner and the blacklist flag.
- **A decision playbook**: stop or replace, fix with the property, sell more of what rates well on real volume, wait where data is thin, and blacklisted hotels still being sold. Gemini writes each action knowing whether we can ask for a fix (a contract or DMC relationship) or can only stop featuring or swap (a portal).
- **One drill behind every click**: reason, then sub-reason, then the hotels and activities affected, then what guests wrote, with how each comment was placed one checkbox away.

### See what moved this week (NPS Pulse)

- **Weekly NPS and the bridge**: a weekly chart, and a bridge that shows why the rolling three-month number moved: the month that dropped out and the month that came in.
- **Ranked by sales-weighted impact**: hotels and activities that pull NPS down or lift it, by how many more or fewer unhappy guests they produce than an average property on the same sales.
- **Will drag us down**: weak properties with check-ins in the coming 60 days, ranked by the extra unhappy guests those trips are likely to bring.
- **Quick fixes and swaps**: a remedy only when one complaint dominates, and a swap only for a same-city hotel that runs clearly better. Where none exists, it says "sourcing gap".
- **Deal-level view**: one row per deal with the trip answer, the "Not for me" ratings, what guests wrote and the sold itinerary PDF.

### Write the read-out, safely

- **Words only**: Gemini gets the exact facts on screen and writes the headline, drags and fixes. It never computes.
- **Every number checked**: a summary line with a figure the facts do not hold is dropped, and the page says how many.
- **On demand**: written when someone opens it, with a computed summary on screen if the model is down.

### A second source: post-trip calls

- **What it is**: the reservations team calls couples after the trip and logs a verdict, what went well, what to fix and a quote. I found the log in November 2026 and compared it with the form trip by trip.
- **Connected read-only**: it lives in the reservations team's own cloud Postgres, which refuses outside addresses. I connected through Google's Cloud SQL connector with a read-only login, and each review states the last day of calls it includes.
- **What it showed**: the calls reach trips the form never hears from, and they cover our own service, which the form does not ask about.
- **How it is used**: NPS stays the form's number everywhere; the call is a second, named lens, "on the call", never "NPS". Gemini gives each fix point an owner and an issue code, checked against a hand-labelled sample first. It feeds the monthly review and per-hotel feedback workbooks.

### The NPS view for business heads

- **NPS and the negative share of hotel and activity ratings**, as tiles against target with three trend graphs, by destination and by month, week or custom period.
- **Key pointers**: one card each for the trip, hotels and activities, with one sentence from a fixed template (no AI writes it) and the top reasons with their share.
- **What to fix first**: the hotels or activities behind a reason, how concentrated it is, whether a hotel is already blacklisted, and what guests wrote.
- **Splits**: couple vs multi-pax trips, with or without a collection hotel, supplier type and DMC. A cell on too few responses shows a dash.
- **A task tracker** per business unit.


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

- **Source.** The WhatsApp form's feedback table in Postgres, joined to the deal, its sold itinerary and the supply data. Post-trip calls are joined on the deal, which also gives them their destination.
- **One "% negative" at every level.** Negative responses ÷ responses on the card. A destination's rate is the sum of its cards, never a different formula.
- **Versioned labels.** Each comment is labelled once, keyed by a hash of its text, and stored in our own Neon Postgres with the taxonomy and prompt version that wrote it. A taxonomy change relabels the backlog overnight, and old labels stay, so a change can be reversed.
- **Refresh.** Numbers are recomputed live from Postgres. A nightly Vercel cron labels new comments and rewrites a recommended action only when its property's picture changes.
- **Access.** Both tabs sit in the [Supply dashboard](supply-dashboard.md). The Leadership NPS view sits behind the leadership sign-in, scoped per business unit. Leaders can also ask NPS questions in Claude through Ask Dory, our own MCP tool, on the same data and labels.

## Hard parts

- **Moving a comment to the wrong hotel is worse than not moving it.** The first attribution rules matched a hotel on a single word, and city names counted, so a tour complaint mentioning a town landed on a hotel in that town. I audited every moved comment, wrote stricter rules (two telling words, named hotel first, food stays with the tour unless the text says hotel), gave each move a confidence level, and put the evidence in the drill.
- **A rolling window that moves for the wrong reason.** Two back-to-back three-month windows share two months, so the whole difference is one month out and one month in. One reading that a destination had improved was mostly a bad month rolling off. I built the bridge, made the week the working grain, and labelled small samples instead of hiding them.
- **Making the model safe to quote.** Gemini read a fact stored as a negative number and wrote "about minus so-many fewer unhappy guests". Now the sign lives in the field name, never in a value, and the number check drops any line with a figure the facts do not hold.
- **Two sources that disagree.** The form and the call can give the same trip opposite answers, and blending them would have broken every month-on-month comparison. I kept them apart, joined them on the deal, and showed the reach gap each time, so the disagreement became information.

## How it evolved

- **August 2026**: Gemini labels on comments. By month end, one two-level taxonomy replaced a theme-plus-nature split that had confused readers.
- **September 2026**: a full audit at the CTO's request, new attribution rules and a regression suite, the owner model settled, and a redesign that leads with "why NPS is off".
- **October 2026**: NPS Pulse as its own tab, reworked within days into a period-driven tab with one structured drill. Comments on a line of their own deal. Labels moved to our own store.
- **November 2026**: the deal-level view. The blacklist flag rebuilt on the Trailix API. The Leadership NPS view live. Post-trip calls found, connected read-only and compared with the form.
- **December 2026**: a health check of the labels, which set the fixed-map rule for tapped options. Hotel categories renamed to Trailix's own labels.

## My role

I designed the taxonomy and the attribution rules, wrote the pipeline and both tabs, and made the definitional calls when the audits raised them. I rule on the samples that calibrate the model, keep the label store versioned, and answer for every number the CBO quotes from it. The post-trip call comparison and its owner model were mine too, end to end.
