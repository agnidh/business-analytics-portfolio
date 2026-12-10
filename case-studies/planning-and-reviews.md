# Planning and monthly reviews

The annual operating plan model in Google Sheets, and the monthly business review deck and next-month plan, rebuilt from data each month for the CBO, the founders and the business heads.

`Status: Monthly review in use since October 2026 · AOP 2027 model live since December 2026` · `Users: founders, CBO, business heads` · `Stack: Python, Google Sheets and Slides APIs, python-pptx, Postgres, BigQuery mirror, Claude agents for review`

![The plan model and the monthly review pipeline](../assets/screens/diagram-planning.jpg)
*Diagram of how it works.*

## The problem

Every month the CBO runs a business review with the founders and the business heads, then sets next month's targets, roster and lead plan. The numbers for that meeting sit across several dashboards, each with its own window and basis, so a slide could easily disagree with the dashboard the CBO opened to check it. Next month's plan needs the same numbers again, plus assumptions (conversion, order value, seller capacity) that the CBO wants to see and change directly.

The deck also had a reading problem. Early versions held too many numbers, in analyst language, and the CBO could not tell in a few seconds whether a business unit had hit its target or why it had not. In the meeting, a challenged number meant "I'll check and come back".

The annual plan had the same need at a larger scale. Leadership's goal table gave, for each destination, the monthly revenue it should reach by the end of 2027, with launch dates for new destinations. It had to become a monthly plan of bookings, leads, sellers, hires and margin, with seasonality, a mix of couples and larger groups, and levers leadership could change. That only works if every cell still holds after someone edits an input.

## What it does

### Plan the year (AOP 2027)

- **AOP tab**: revenue, bookings (couples and multi-pax trips separately), leads, margin, sellers and hires, by destination and month from January 2027 to March 2028, with 2027 and financial-year totals. Rows group destinations under their business heads.
- **Scenario switch**: Base or Stretch, one cell at the top. Every number on every tab follows it.
- **Inputs tab**: yellow cells for each lever. Per destination: couple order value, multi-pax share, multi-pax order value as a ratio of the couple value, conversion, margin and revenue per seller. Company-wide: attrition, the December 2026 starting point, whether a few shock-hit months of 2026 are restated or kept as booked, growth after December 2027, whether the target is reached by December 2027 or March 2028, and how much of the growth to apply.
- **New destinations**: each ramps from its launch month to its December 2027 goal, borrowing pooled short-haul or long-haul assumptions until it has its own history.
- **Seasonality tab**: a monthly shape per destination, with a dropdown to choose the basis: our couples' own booking pattern combined with that destination's traveller pattern (default), travellers only, or our bookings only.
- **Market share tab**: each destination's market (estimated leisure trips from India, grown at a blend of the country's own growth and all-India leisure growth), our share now, and the share the plan needs. It shows which goals ask for a far larger slice of the market than others.
- **Two cases**: a Seasonal case, where revenue dips where the season dips, and a No-dip case, where revenue never falls and low-season months take only part of the month's growth. Each lives in its own sheet.
- **Assumptions tab**: every assumption per destination in plain words, written so it can be pasted into an email.
- **Charts and Workings**: trend charts by destination and the month-by-month workings behind each number. Lead rows are hidden on request but still drive the sheet.

### Review the month (the deck)

- **Slide two**: a snippet of the Leadership view's first table (target, revenue, achievement, leads, bookings, conversion, sellers, AOV or average order value, ARPS or average revenue per seller) for the month just closed against last month in full, colour-coded by the month-on-month move.
- **Margin profile**: margin by component and flight share, straight after slide two.
- **What went well, what did not**: at most six points each, drawn only from slide two and margin. Each point first answers "target met, yes or no", then gives the percentage change, then the values.
- **Leads**: leads against the lead plan by week, lead quality as the high-score share, and conversion by lead score and by months to departure.
- **Supply**: for the curated hotel collection, the share of quotes, the share of bookings, and conversion from first quote to booking, in every destination.
- **NPS**: month-on-month NPS framed as a problem statement, with its cause taken from post-trip calls: each call note is tagged with a fixed issue code and an owner (on trip, before the trip, plan, reservations, DMC or local ground operator, hotel).
- **Next month's plan**: one slide that reads its numbers straight from the plan sheet, then one blank "month done / month next" slide per business head to fill in the meeting.
- **Appendix of answer pages**: two per destination (month by month; week by week and day by day), plus deep dives. Questionable numbers on the main slides carry a small "detail" link that jumps to the page holding the answer, and every answer page has "Back to slide N".

### Plan next month (the plan sheet)

- **Roster tab**: next month's sellers. Everyone steps up a tenure band and takes that band's target; leavers come off; new joiners count from the day they start taking leads, not their joining date.
- **Leads plan (what we need)**: the leads each destination needs to hit its target at the three-month blended conversion.
- **Capacity plan (what we can take)**: the leads the roster can take at a fixed number of leads per seller per day for each tenure band. The gap between the two plans is the conversation for marketing.
- **Business targets**: by destination, at the sellers' own targets and at the capacity plan's leads × the assumptions.
- **Assumptions tab**: yellow cells for conversion, AOV, flight share and margins, defaulting to the recent blend and editable by the CBO. Everything else is a formula, so a changed input or roster row flows through.
- **Trends tab**: month-by-month evolution of each assumption with charts.
- **Drives the rollover**: the following month's roster change across every dashboard is run straight from this sheet (see [Running the analytics function](analytics-operations.md)).

### Rules every review deck follows

These were set over several rounds with the CBO, and each is now a check I run before sending:

- **Review first.** The plan's detail lives in the sheet; the deck carries one plan slide read from it.
- **The month as a whole.** Read at month end, against the full-month target, never "to date" or "with a day to go".
- **Few, big numbers.** One number per cell with its change in brackets. Cut columns rather than shrink the type.
- **A why for every dip.** Nothing "fell" without a stated reason, and the reason has to be one the data supports.
- **Misses sized by business impact.** A miss earns a place by its gap to target, margin or NPS, not because it is interesting. Small operational points stay off the main slides.
- **One base per slide.** Never several overlapping totals on one page.
- **No person named as a problem's owner, no team-lead names**, and nothing listed as a problem that was outside our control.
- **Plain mechanism words.** "Leads came in batches", not "more leads than sellers could take". Every percentage defined on the slide where it appears.
- **No error bars or ranges on slides.** The proof lives in the linked answer page or the sheet.
- **Links only to answer pages.** None from "what went well", none between main slides.

## How it works

**One engine, many outputs.** The deck and the plan read the same engines as the dashboards: the [Leadership view](leadership-views.md)'s Business view for revenue, bookings, targets and margin; the NPS view for feedback; the CRM lead tables for leads and conversion by lead destination; the supply pipeline for quotes and stays. So a number on a slide matches the dashboard the CBO opens to check it.

**One cut date.** A single setting fixes the review window for every script. One refresh command runs the pulls in order (Leadership numbers, leads, bookings, NPS, supply), reads the plan back from the sheet, writes the numbers in the slide text from the data so none is typed by hand, builds the deck and pushes it. Post-trip calls can be refreshed separately once the next morning's digest lands.

**Native slides, same link.** The deck is built with python-pptx as native shapes, never pasted pictures, and charts are drawn as shapes, because Google's import turns chart objects into low-resolution images and drops their number formats. It is uploaded into the existing Google Slides file, so the link the CBO has never changes, and a PDF export is checked page by page.

**Edit guard.** After each upload I keep the deck as Google stored it. Before the next upload, if anyone else has edited the file, the live deck is exported and compared with that copy: slide order, every shape's text, position, size and formatting. Any difference stops the push until the edit is carried into the build.

**The plan sheet keeps other people's edits.** The builder compares the live roster with its last write and re-applies anyone else's changes by seller, writes only the cells whose values changed, and never touches tabs the CBO added.

**The AOP has a twin.** The sheet is written as formulas over three data tabs, so every number traces back to bookings. A Python model computes the same plan independently. After each write, a check script reads every value back from the sheet, compares it with the twin for Base, flips the scenario cell to Stretch, compares again and flips it back. A separate audit re-derives the identities (bookings × order value = revenue, months add to years) and compares the data tabs with the dashboards, without using the model's code. A lever test flips each switch and reruns the twin with the same settings.

**Model rules (AOP).** A live destination's underlying run rate, with seasonality taken out, grows at one steady monthly rate from where it starts to its December 2027 goal; each month's revenue is that run rate × the month's season factor, so December 2027 lands on the goal. Blended order value weights the couple value and the multi-pax value by the multi-pax share. Bookings = revenue ÷ blended order value; leads = bookings ÷ conversion; sellers = run rate ÷ revenue per seller; hires = net additions + attrition.

**Review before sending.** For the big monthly deck, separate Claude agents first write up destinations, supply, NPS and the roster from the data, then reviewer agents read the draft as a numbers validator, as a sceptical CBO, and as a reader with no sales background. Every challenged claim is re-checked before the push.

## Hard parts

**Comparisons that mislead.** Several traps would have put the wrong story on a slide. Leads are not allocated on Sundays or holidays, so comparing a per-working-day plan with a per-calendar-day actual made the next month look like a big jump when it was a small one. A new form event added a point to every lead's score from a date mid-month, so the high-score share rose because the scale moved, not because leads got better. More leads were allocated late in one month, so their bookings fell outside the window; without a separate timing term, conversion would have taken the blame. The NPS form changed mid-quarter and lifted the share of guests answering the NPS question, so I compared like for like. For each, I fixed the comparison in code, so the next month's deck inherits it.

**Never overwriting a human edit.** One early push replaced a slide reorder someone had made directly in Google Slides. I rewrote the push so the comparison runs inside the script and cannot be skipped. The plan sheet had the same risk once the CBO typed conversion assumptions into it, so the builder moved to targeted writes and carries other people's edits forward by seller.

**Links that survive a re-upload.** The CBO asked for every questionable number to link to its proof. Links are collected while building and resolved at the end, when every target slide exists. I first made them open the answer in a new tab, as asked; in the live slideshow that closed the presentation, so they became in-deck jumps with a "Back to slide N" on each answer page. One more trap: comments in Google Slides anchor to page IDs, so inserting slides moved an old comment onto a different page.

**Defining what the goal means.** "Revenue a month by December 2027" is an exit run rate, not an annual total, and the two readings give very different years. An annual reading also broke on destinations already selling above it. I built the model around the exit run rate, so the year's total is an output, and made the target month itself a lever.

**Seasonality with no monthly source.** Seasonality had to be by destination, and the outbound-travel research sheet behind the goals holds only yearly numbers. I built each destination's shape from official monthly arrival statistics from India, shifted from travel month to booking month by our own booking-to-travel gap. Our couples, though, peak in wedding season, unlike general travellers, so the default combines both patterns and a dropdown shows each one alone. A few spring 2026 months, when an external shock cut conversion, were restated out of our own pattern.

**Spreadsheet formulas that fail silently.** In Google Sheets, a conditional sum given a list of criteria counts only the first item, with no error. A pooled margin came out as one destination's value. Month labels typed as text turned into dates and matched only by accident. A chart request with one bad axis fails the whole batch, formats included. The fix was helper columns, text month labels with a month-number column, and building chart requests separately.

## How it evolved

- **October 2026**: the September review deck, its numbers matched to the Leadership view. Then the October deck, rebuilt from scratch in the brand (Poppins, the website's colours, native shapes), with every definition kept in the builder's code rather than in footnotes.
- **November 2026**: a guarded push into Google Slides, after an early upload overwrote a manual reorder. The November review deck and the December plan sheet, built together. After the CBO's first read: the Leadership snippet as slide two, an appendix of answer pages per destination, answer links, misses sized by business impact, the month read as a whole against its full target. Post-trip calls added as a second source of guest feedback beside the form. A one-command full-month refresh.
- **December 2026**: the December rollover run straight from the plan sheet. The AOP 2027 model: two cases, seasonality by destination from arrival statistics, a market-share tab, an extension to March 2028, a December 2026 starting point and an assumptions tab, added over two days of reviews with leadership.

## My role

I own the monthly review and the planning models from data to delivery. I agree the questions with the CBO, pull and reconcile the numbers against the dashboards, build the deck and the sheets, run the review passes, and present or hand them over. After each meeting I turn the CBO's feedback into rules the builders enforce, so the next deck starts where the last one ended.
