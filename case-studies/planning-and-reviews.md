# Planning and monthly reviews

The annual operating plan model in Google Sheets, and the monthly business review deck and next-month plan, rebuilt from data each month for the CBO, the founders and the business heads. Every number traces to the same engines as the dashboards, and every assumption leadership wants to change is a cell they can change.

`Status: Monthly review in use since October 2026 · AOP 2027 model live since December 2026` · `Users: founders, CBO, business heads` · `Stack: Python, Google Sheets and Slides APIs, python-pptx, Postgres, BigQuery mirror, Claude agents for review`

![The plan model and the monthly review pipeline](../assets/screens/diagram-planning.jpg)
*Diagram of how it works.*

## The problem

Every month the CBO runs a business review with the founders and the business heads, then sets next month's targets, roster and lead plan. The numbers sat across several dashboards, each with its own window and basis. Early decks held too many numbers, in analyst language. The CBO could not tell in a few seconds whether a business unit had hit its target or why not, and a challenged number meant "I'll check and come back".

The annual plan had the same need at a larger scale. Leadership's goal table gave, for each destination, the monthly revenue it should reach by the end of 2027, with launch dates for new destinations. It had to become a monthly plan of bookings, leads, sellers, hires and margin, with seasonality and levers leadership could change, and every cell had to hold after someone edited an input.

## The design idea: one engine, and the proof one click away

A review deck fails in two ways: its numbers disagree with the dashboard someone opens to check, or a challenged number has no answer in the room. So the deck, the plan sheet and the AOP read the same engines as the dashboards, slide numbers are written from data rather than typed, and every questionable number links to the page that answers it. The sheets keep logic in formulas and levers in yellow cells.

## What it does

### Plan the year (AOP 2027)

- **From goal to plan**: revenue, bookings for couples and multi-pax trips, leads, margin, sellers and hires, by destination and month from January 2027 to March 2028, grouped under the business heads.
- **Levers leadership can pull**: one Base / Stretch switch drives every tab. Yellow cells per destination (order value, multi-pax share, conversion, margin, revenue per seller) and company-wide (attrition, the December 2026 starting point, the target month).
- **Seasonality by destination**: our couples' booking pattern combined with official traveller arrivals, with a dropdown to see either alone.
- **New destinations** ramp from their launch month to their December 2027 goal on pooled assumptions.
- **Market share**: our share of each destination's market now, against the share the plan needs.
- **Two cases, each in its own sheet**: Seasonal, where revenue dips with the season, and No-dip, where it never falls, each with its assumptions in plain words.

### Review the month (the deck)

- **The answer first**: slide two is the Leadership view's first table for the month just closed against last month in full, colour-coded by the move. Margin by component follows.
- **What went well, what did not**: six points at most each, drawn from slide two and margin, each opening with "target met, yes or no".
- **The drivers**: leads against plan and lead quality, the curated hotel collection's share of quotes and bookings, and NPS as a problem statement, with causes from post-trip calls tagged by issue and owner.
- **Next month on one slide**, read from the plan sheet, then one blank slide per business head to fill in the meeting.
- **Answer pages**: two per destination plus deep dives. A questionable number links to its answer page, and each answer page links back.

### Plan next month (the plan sheet)

- **Roster**: everyone steps up a tenure band and takes its target; leavers come off; joiners count from their first day on leads.
- **Need against capacity**: the leads each destination needs to hit target at the three-month conversion, against the leads the roster can take. The gap between the two is the conversation with marketing.
- **Targets and assumptions**: business targets by destination, with conversion, AOV, flight share and margins in yellow cells that default to the recent blend.
- **Drives the rollover**: the following month's roster change across every dashboard runs straight from this sheet (see [Running the analytics function](analytics-operations.md)).

### Rules every review deck follows

Set with the CBO over several rounds, and checked before every send:

- **The month as a whole**, against the full-month target.
- **Few, big numbers**: one per cell with its change, and one base per slide.
- **A why for every dip**, and only a why the data supports.
- **Misses sized by business impact**: gap to target, margin or NPS, not interest.
- **No person named as a problem's owner**, and nothing outside our control listed as a problem.
- **No ranges on slides**: the proof lives in the answer page or the sheet.

## How it works

- **One engine, many outputs.** The deck and the plan read the [Leadership view](leadership-views.md)'s Business view for revenue, bookings, targets and margin, the NPS view, the CRM lead tables and the supply pipeline.
- **One cut date, one command.** A single setting fixes the window for every script. One refresh runs the pulls in order, reads the plan back from the sheet, writes the slide text's numbers from the data, builds the deck and pushes it.
- **Native slides, same link.** python-pptx builds native shapes and charts, uploaded into the existing Google Slides file so the CBO's link never changes.
- **Edit guard.** If anyone else has edited the deck, the live file is compared with my last upload, shape by shape, and any difference stops the push until the edit is carried into the build. The plan sheet writes only changed cells and keeps other people's roster edits.
- **A Python twin for the AOP.** After each write, a check reads every value back, compares it with the twin under Base, flips to Stretch, compares again and flips back. A separate audit re-derives the identities without the model's code.
- **Model rule.** A live destination's run rate, with seasonality taken out, grows at one steady monthly rate to its December 2027 goal; each month's revenue is that run rate × its season factor.
- **Review before sending.** Claude agents draft sections from the data. Reviewer agents then read the draft as a numbers validator, a sceptical CBO and a reader with no sales background, and every challenged claim is re-checked.

## Hard parts

**Comparisons that mislead.** Leads are not allocated on Sundays or holidays, so a per-working-day plan against a per-calendar-day actual made a small rise look like a big jump. A new form event added a point to every lead's score from mid-month, so the high-score share rose because the scale moved. The NPS form changed mid-quarter and lifted the share of guests answering. I fixed each comparison in code, so every later deck inherits it.

**Never overwriting a human edit.** One early push replaced a slide reorder someone had made directly in Google Slides. I rewrote the push so the comparison runs inside the script and cannot be skipped. The plan sheet had the same risk once the CBO typed assumptions into it, so the builder moved to targeted writes.

**Defining what the goal means.** "Revenue a month by December 2027" is an exit run rate, not an annual total, and the two readings give very different years. An annual reading also broke on destinations already selling above it. I built the model around the exit run rate, so the year's total is an output, and made the target month itself a lever.

**Seasonality with no monthly source.** The outbound-travel research behind the goals holds only yearly numbers. I built each destination's shape from official monthly arrival statistics from India, shifted to booking month by our own booking-to-travel gap. Our couples peak in wedding season, unlike general travellers, so the default combines both patterns, with a few shock-hit spring 2026 months restated out.

## How it evolved

- **October 2026**: the September review deck, matched to the Leadership view. The October deck rebuilt from scratch in the brand, with every definition kept in the builder's code.
- **November 2026**: a guarded push into Google Slides. The November deck and the December plan sheet, built together, then reshaped after the CBO's first read: the Leadership snippet as slide two, answer pages, misses sized by impact. Post-trip calls added as a second feedback source. A one-command refresh.
- **December 2026**: the December rollover run straight from the plan sheet.
- **December 2026**: the AOP 2027 model, with two cases, seasonality by destination, market share, an extension to March 2028 and an assumptions tab, built over two days of reviews with leadership.

## My role

I own the monthly review and the planning models from data to delivery: I agree the questions with the CBO, reconcile the numbers against the dashboards, build the deck and the sheets, and run the review passes. After each meeting I turn the CBO's feedback into rules the builders enforce, so each deck starts where the last one ended.
