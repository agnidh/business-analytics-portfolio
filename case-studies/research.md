# Research studies

One-off studies that answer a question a leader asked about sales, calling, leads or customers, each rebuilt from our systems' own records and handed over as a deck or a working sheet.

`Status: August to December 2026; one tool shelved` · `Audience: CBO, business heads, managers, team leads, product team` · `Stack: Postgres, MongoDB, BigQuery (August 2026), dialer and WhatsApp records, Python (pandas, numpy, statsmodels), Gemini for bulk reading, Claude as build partner and reviewer, Google Sheets and Slides`

![How a study runs](../assets/screens/diagram-research.jpg)
*Diagram of how it works.*

Dashboards answer the questions we ask every day. Some questions don't repeat. Is the new dialer hurting us? What does a seller's day really look like? Why do leads get marked lost? For those I run a study: one question from a named role, the raw records behind it, a method picked for that question, and a deck or sheet the asker can take into a meeting.

**How these were made.** These studies were rebuilt from data with Claude's help. Claude wrote and ran most of the analysis code with me, produced the hand-labelled answer keys used to check model labels, and played reviewer (devil's advocate, a non-sales reader, a validator, a mock meeting) before the bigger decks went out. In the time-and-motion study Gemini did the bulk reading of conversations. Nobody sat beside sellers for any of this. Where a section below says a call or chat was read, a model read it. I set the questions, the definitions and the checks, and I decided what went in front of leadership.

**About the findings.** I describe them here as directions only, with no figures. Most rest on one or two months of data and some on small groups. The full numbers, bases and ranges stayed in the decks for the people who asked.

BU1, BU2 and BU3 below are our business units, each a group of destinations.

---

## Understanding our sales team: a virtual time-and-motion study

*December 2026*

**The question.** My own, for the CBO and the business heads. I had already done time-and-motion studies in person on the sales floor, sitting with sellers and team leads; this one asked the same thing at a scale no one can time by hand: if I sat beside every seller, team lead and customer for a month, what would I see? Who are our customers, how does a seller's day really go, where does the time go, and what do the sellers who do well month after month do differently?

**The data.** A month of system traces: every dialer call and its transcript, every WhatsApp message, CRM tasks and stage changes, itinerary versions and PDFs, the itinerary builder's own event log (in MongoDB), and the sign-in log of our dashboards. For customer types, an earlier month's conversations.

**The method.**
- Joined each seller's identity across systems (dialer login, WhatsApp sender, CRM owner) and rebuilt a minute-by-minute seller day. Calls answered by reception or by another seller were marked, so "the seller's first call" really meant the seller's.
- Measured itinerary-building time from the builder's events instead of the fixed minutes-per-PDF assumption the dashboards had used, split by section (flights, hotels, activities), with the time the system spends loading kept apart.
- Read conversations in two passes. Gemini labelled each customer against fixed answer lists and was tuned against an answer key Claude had labelled by hand. The headline classes were still noisy, so a narrow second pass required every "yes" to carry the customer's exact words, and a script kept it only if those words were in the transcript.
- Re-scored first calls blind: the model saw only the first call, never what happened after it.
- Built five customer personas (Newlyweds, Celebrating couples, Ready couples, Family planners, Window-shoppers) from the first conversation only, and four seller styles from first-call behaviour.
- Compared the top and bottom third of sellers on one consistent definition (see the last section), with resampling and shuffle tests.

**What it pointed to.**
- One first-call habit held up like for like: hearing the customer out and proposing a concrete plan, rather than a quick form-fill that ends in "I'll send it on WhatsApp". Customers who got a plan went on to customise more often. Directional, and not proof of cause.
- Flights are the largest single piece of itinerary-building time, mostly repeated searches and flights added by hand.
- A real share of a seller's day is spent listening to dials ring out, which an automatic dialer could take off them.
- Building the itinerary faster did not move bookings in the months studied.
- Several attractive claims did not survive and were dropped: "busy or comparing customers are the real buyers" (they simply talked to us more), "asking the budget early loses sales" (price-focused customers drive both), and a large effect of the first-call pitch score (the model had seen the booking when it scored).

**What it was used for.** A deck for the CBO and business heads: context first (a seller's day, one real hour, itinerary building, seller styles, customer types), then four problems, each with what to do about it. It also wrote down an operating rule: anyone who gives us time gets a plan from us, and no customer type is "parked". The study then led to the Intervention view (see [Role-based sales views](command-views.md)).

**Cautions.**
- Traits a model reads off a conversation mostly mean "we talked more". Test them talk for talk.
- Money talk on the first call is reverse causality until shown otherwise.
- Never let a model score an early step in a prompt where it can see the outcome.
- Seller rankings barely repeat from one month to the next, so a short "top seller" list is mostly noise.
- A dialer login did not always belong to the person on the call, and automatic name-matching from transcripts was unreliable. Only names confirmed one by one were used.
- A timestamp that looked like "itinerary created" turned out to be when a version was opened, not when its PDF was made.
- Untraced minutes are shown by length with no guessed meaning. No "lunch", no "checking sites".

---

## Connectivity: are new leads being reached?

*November 2026*

**The question.** The CBO asked how well we answer and connect with leads across destinations and sellers, and which outliers matter. Follow-ups from my own review: is it the new dialer, where in the chain does a lead wait, and what do the best sellers do differently?

**The data.** Leads and their allocation, dialer calls and sellers' own-phone call logs, calls into the sales number, CRM call tasks, the voice bot's records, lead score events, manual lead moves and monthly rosters.

**The method.**
- Defined "reached" as a call of 30 seconds or more, in either direction, within three working days of allocation (a window that runs over a Sunday gets a day more). Redials within two minutes of the previous call's end count as one try.
- Gave every unreached lead one reason, in order: never dialled, number dead, fewer than three tries, rang three or more tries with no pick-up.
- Built a time chain: lead created, allocated, CRM task created, first dial. Each link has an owner: marketing and routing, the allocator, the CRM's task rules, the seller, the customer.
- Compared each seller with what their lead mix predicts (destination, score band, arrival slot), with false-discovery control so chance outliers were not named.
- Before and after the dialer go-live, with a control group of two destinations that had moved to the dialer earlier in a pilot (go-live dates from the [adoption dashboard](channel-adoption.md)): difference-in-differences with errors clustered by seller.
- Traced leads end to end against raw tables, and Claude read samples of short calls to test whether that cut-off separates conversations from voicemail.

**What it pointed to.**
- Reach moved the same way over several months in every group, the control included, so the dialer was not the main driver of the change.
- Calling fast looked like it paid in bookings, but most of that was lead freshness: fast calls go to fresh leads, and fresh leads book more.
- Leads qualified by the voice bot waited for the allocator's batch runs, not for the time the customer had asked to be called.
- A seller's reach did not predict their bookings, so reach is not a way to rank sellers.

**What it was used for.** A working sheet and a deck for the CBO's meeting, each action with an owner and a measure: hand a lead over as soon as the bot qualifies it, let the customer's chosen time set the first-call task, and seller-level checks for team leads.

**Cautions.**
- Calendar-day windows blame sellers for Sundays. Use working days.
- A dialer status that looks like a dead number usually isn't: many of those numbers answer a later dial.
- Extra tries after a conversation are follow-ups. Count tries before the first reach.
- The CRM has no fourth call task for a new lead. A fix that relies on a step the process doesn't have is not a fix.
- The control group was already falling before the go-live, and the way calls were recorded changed at the same moment (own phones before, dialer after). So the dialer's effect is a range, not a number.
- Clustering errors by seller turned some "clear" effects into "not clear", and the deck said so.
- Seller slides use active sellers only. Several apparent outliers had already left.

---

## Can customers hear us on the cloud dialer?

*December 2026*

**The question.** A sales team said customers couldn't hear them on the cloud dialer, and a team lead's audit found recordings with only one voice. Views differed on whether this happened more than on sellers' own phones, and the answer would weigh on a decision about the dialer, so it had to hold up.

**The data.** Every conversation of 60 seconds or more on the dialer and on sellers' own phones (logged by Callyzer) for the same sellers, over the last weeks both were logged; transcripts; the dialer's stereo recordings; each customer's mobile carrier.

**The method.**
- Full populations, no samples.
- Flags in transcripts: someone saying they can't hear, repeated hellos as the call opens, the line breaking, one side missing.
- A model with seller fixed effects plus week, hour, call length, carrier and whether it was the first conversation with that customer; errors clustered by seller; a seller-by-seller sign test; the tightest pairs (same seller, same customer, both ways).
- A blind read of flagged moments by Claude, with the platform hidden, to check the flags were real.
- Audio per channel: the dialer's recordings are stereo, seller on one channel and customer on the other.
- For any later change: a same-hours daily series, before and after with seller, hour and weekday held equal, a blind read with the month hidden, and WhatsApp calls as a control.

**What it pointed to.**
- A small difference in "can you hear me?" moments as calls opened, mostly brief, inside calls that carried on. Dropped calls and network breaks were no more common than on own phones.
- The "one voice" recordings were stereo files, seller on one channel and customer on the other, so a single earbud plays only one side.
- A later change in calls was checked the same way, against a control, before anyone acted on it.

**What it was used for.** A sheet with the answer, charts and method for the CBO, and a sheet for the vendor carrying call IDs only, with no customer numbers, names or words.

**Cautions.**
- Many short "answered" calls are machines: voicemail, call screening, operator messages.
- Transcripts of very short calls invent speech. Judge them from the audio channels.
- The dialer handles more first conversations. Without that control the gap reads larger.
- Own-phone recordings are mono and only longer calls are transcribed.
- Pick-up per dial is not a fair comparison, because own-phone dials are mostly call-backs.
- No customer audio or transcript was sent to a free-tier model.

---

## How a lead becomes a trip: the journey map

*December 2026 (third edition, after maps in September and October 2026)*

**The question.** Mine, for a leadership review I presented: how does a lead become a trip today, step by step, and what does each automation actually do?

**The data.** The voice bot's call and enrolment records, every WhatsApp bot flow and template (read through the DoubleTick API), CRM tasks and stage changes, dialer records, lead score events, WhatsApp calls, and the reservations desk's tickets for what happens after the sale.

**The method.**
- Pulled every bot flow and template and traced the wiring: which lead source gets which confirmation message, when nurturing starts and stops, what fires when a lead is closed for no response.
- Read the voice bot's rules from its own records: which call plan a lead gets by score and arrival hour, how many calls, in which time slots.
- Counted each step on a month of leads plus the most recent week.
- Counted WhatsApp calls per call, not per event. Routing rings several phones, so event counts overstate misses.
- Tested the "needs correction" button by comparing each returned form with the lead it corrected.
- Four reviewer agents before it went out. Every template's wording went into an appendix.

**What it pointed to.** On review it was kept to two gaps: the lead form's default answers, which many customers then correct, and customer replies that arrive before a seller has the lead (with failed sends not retried). It also traced what happens to low-score leads the voice bot cannot reach, and turned up a handful of wording slips in bot messages.

**What it was used for.** A PDF deck with a companion workbook, and a note of message fixes for the bot's owner.

**Cautions.**
- Time zones differ table by table: some store IST wall-clock time, some true UTC. A query tool that prints a "Z" after naive values makes IST look like UTC.
- Event counts overcount when one call rings several phones.
- "Not tested" is not "no effect". The deck says which.
- The WhatsApp account key could read only the sales templates, so support and ops messages are out of scope.

---

## Lost reasons, stage by stage

*November 2026*

**The question.** Two asks. I wanted a simpler, stage-by-stage list of lost reasons to take to the CBO and the product team. Then a business head asked for the lost reasons by stage, split into automatic and manually marked, for two destinations over two months.

**The data.** The CRM's stage log (the stage a lead was lost from, the reason, who changed it), CRM call tasks, and later bookings matched by phone.

**The method.**
- Checked the "automatic" close lead by lead. It fires the second a person closes the stage's last call task as "no response". So "automatic" means the seller ran out the CRM's call tasks: a human action carrying an automatic label.
- Counted reasons per stage and proposed a rule: a reason is offered at a stage only if sellers use it often enough there.
- Tested whether the old detailed reasons predicted who booked with us later, by phone. Detail was kept only where the next action differs.
- Checked whether the vague "customer denied" was a disguised "couldn't reach". It wasn't: most of those customers had spoken to us or messaged us.
- Reconciled with the funnel report's lost tab and explained every case where the two differ.

**What it pointed to.** The automatic label hides a seller's decision. "Customer denied" was a vagueness problem, not a reach problem. A shorter top-level list, with sub-reasons only where the next action differs, would say more. The proposal became a ladder of four questions the seller answers in order: can we sell to this lead at all, did we reach them, did they book with someone else, is our price the reason. Whatever is left is "not booking now", and the seller must say why.

**What it was used for.** The proposed reason list in the CRM development sheet for the product team, the business head's workbook, and a deck of native, editable slides for the meeting with the CBO.

**Cautions.**
- Always say the base: share of all losses, or share of losses a seller marked. The same reason reads very differently on each.
- The funnel report's lost rate answers a different question (leads allocated in a month, lost any time after). Don't tie the two.
- When a seller marks a lead lost, the CRM closes the open call task in the same second. That close is a consequence, not automation.
- The new CRM's own log missed a few deals on a sync day, so counts come from the complete log.

---

## What goes with a booking

*August 2026*

**The question.** My own, so team leads and managers had a short list of what to watch: which things a seller does on a lead go with that lead booking?

**The data.** Three months of new leads with their calls, itinerary PDFs, CRM stage changes and lead scores, plus one row per seller per month.

**The method.**
- Booking rates for leads with and without each behaviour: reached on a call of 30 seconds or more, how soon contact was made, how many call attempts in the first three days, how soon the first itinerary PDF went out. Each was checked with the lead score held constant.
- Seller-month correlations between process measures (itineraries per lead, share of leads sent an itinerary, overdue tasks, first response time, tasks marked done without a call) and conversion.
- The top and bottom quarter of sellers compared on how often they connected and how often a connected lead got an itinerary.
- Conversion bases reconciled with the funnel report, so any absolute rate in the deck matched the dashboard; relative effects came from the full lead set.

**What it pointed to.**
- Reaching the customer on a real call was the strongest single marker of a booking, and early contact still mattered with lead score held constant.
- The best and the weakest sellers connected with customers about equally. Where they differed was the next step: the best sent an itinerary to far more of the customers they reached.
- At lead level, every hour sooner the first itinerary went out went with a better chance of booking, in most destinations.
- So the lever was the step after the first call, not first-call speed alone.

**What it was used for.** A deck and a statistics workbook, and guidance for team leads and managers on what to focus on. Both measures, reach on a real call and time to the first itinerary, are standing columns on the funnel report today.

**Cautions.**
- Lead-level flags can point the wrong way. "Never dialled" and "marked done without a call" went with more bookings, because the call logger missed some calls and engaged customers create activity of their own. Those were read at seller level only.
- Talk time runs backwards: customers who are about to book talk longer. It was described, not offered as a lever.
- Time to first call is not a straight line: the slowest tail is customers who came back on their own. It was read as "within the hour or not".
- One destination went the other way on itinerary speed; there, early contact was the lever.
- Correlation, not cause. Later studies in this list test levers on a separate window.

---

## Conversion Drivers (shelved)

*October 2026*

**The question.** For the CBO: what moved conversion and bookings this month, per destination, built from first principles so they could walk a meeting through the logic.

**The data.** Leads, allocation, score at allocation, voice-bot status, dialer and own-phone calls, WhatsApp, the CRM stage log, bookings and rosters.

**The method.** A live page, refreshed hourly, with no AI:
- Bookings split exactly into lead volume and conversion.
- A matched-age cohort funnel: each month's leads judged at the same lead age, with steps nested so they multiply to conversion exactly.
- "If lead quality had held": this month's conversion by score applied to last month's score mix.
- Difference-in-differences and a weekly event study around the dialer and WhatsApp go-live, with the pilot destinations as the control (and the reverse for the pilot date).
- An Oaxaca-Blinder bridge (a pooled linear probability model) splitting the month's change into lead mix, calling, tenure and an unexplained part, with seller-bootstrap ranges.
- Within-seller, within-week associations, and a method tab with every reconciliation and a check line on each step.

**Why it was shelved.** At the demo it proved far too much text to use. It wasn't picked up afterwards, and I stopped maintaining it. The site still runs; nothing was taken down. The lesson stuck: a correct model nobody reads is unfinished work. Later decks put context first, then the problems, then what to do, in far fewer words.

**Cautions worth keeping.**
- Never put a channel switch (WhatsApp use) into a composition bridge. A message within a day marks an engaged lead, so the model credited the switch with bookings it didn't make. Measure switches with the go-live comparison.
- "Task closed without a call" is the same trap: an engagement marker, not neglect.
- Pool small groups before an "if X had held" calculation, or one tiny group swings the answer.
- The dialer switch's effect on bookings depended on the specification. Give the range, never one number.
- Seller lead load is not a cause: stronger sellers get more leads.
- Name the base of every percentage. Two "bot-qualified" shares on the page were built on different bases, and the mismatch cost the page trust.

---

## Lead score and conversion, week by week

*December 2026*

**The question.** The CBO wanted November's conversion week by week, by lead score at allocation, with no adjustment, in a sheet they could share.

**The data.** Allocated leads, the lead score event log and the CRM stage log for bookings.

**The method.** Score at allocation is the last score event at or before the allocation. A lead counts as booked if it books within seven days of allocation, and only leads at least seven days old are counted. The sheet has a one-row-per-lead data tab, every table number is a formula on that tab, and native pivots (including one by seller) sit beside it. It was matched to the Lead allocation dashboard, with every difference explained.

**What it pointed to.** Two scoring changes in mid-November (an extra point for confirming the lead form, and higher scores at entry) pushed up the share of high-score leads while conversion stayed flat. The scale moved; the leads didn't get better.

**What it was used for.** The CBO's shared sheet, and a rule that Ask Dory and our previews now follow: score bands are not compared across those change dates.

**Cautions.**
- "Booked so far" by allocation week falls with lead age alone. Read it down a column, never across.
- Seller names in the CRM differ from roster names and need the dashboards' own matching, or many leads fall off the roster.

---

## Issue trees

*November 2026*

**The question.** For a demo of the BU1 view to leadership: what problem does each dashboard solve, and where are the holes?

**The method.** One problem question at the root. Every node splits in two, and nodes are problems, never features. Every leaf names the exact place on a live page (tab, section, row) or says "not there", checked against the page source and the live view. An abridged example:

```
BU1 misses its booking target
├── Too few leads
│   ├── Fewer allocated than planned ...... Business head tab > allocated vs targeted
│   └── Weaker leads ...................... Business head tab > score mix
└── Leads don't convert
    ├── Lead never gets an itinerary
    │   ├── Not reached
    │   │   ├── Called late ............... Manager > first response time
    │   │   └── Called, no answer ......... NOT THERE
    │   └── Reached, no itinerary ......... Manager > new to itinerary sent
    └── Itinerary never closes
        ├── Stalls before commitment ...... Worklist > overdue in sent, long in customisation
        └── Commitment doesn't book ....... Manager > act today
```

**What it was used for.** The demo, and a list of what was missing: pick-up rate was on no live page, leads against plan sat behind an experimental tab, and nothing showed trips about to leave with a hotel or activity guests rate badly. That last one became a proposal for a new supply view.

**Cautions.** My first version was a list of dashboards under headings, which is not a tree. The second tagged leaves with views that didn't exist. Pin every leaf to a place you have checked on the live page.

---

## How I keep studies honest

These rules came from mistakes, mostly mine, caught in review before or after a meeting.

- **Pick on one window, measure on the next.** A group of sellers picked for hitting target will "book more" in the same months by construction. A draft of mine once carried exactly that claim, and it shrank to almost nothing when the group was picked on earlier months and measured on a later one. Behaviours (calls, talk, versions sent) are fair to compare in the same window; bookings are not.
- **No precise sizing on small bases.** "This would add N bookings a month" built on a small base is either too right or too wrong. I show the counts behind each rate, call the gap a direction, and say when a month goes the other way.
- **Full populations, controls, clustered errors.** When a finding could decide a vendor question or overturn a widely held view, I use every row instead of a sample, add the obvious controls, cluster errors by seller, run a seller-by-seller sign test and matched pairs, and lead with the most conservative estimate. One missing control in the dialer study would have overstated the gap.
- **Calibrate model reading on a hand-labelled sample.** Before a model reads thousands of calls or chats, a stratified sample gets an answer key (labelled by Claude), the instructions are tightened until disagreements are genuine judgment calls, and the classes a deck will headline are spot-checked again after the full run. If they are weak, a second pass must quote the exact words and a script checks the quote exists. And no model scores an early step while it can see the outcome.
- **Check the last week or two of any A-against-B study.** A comparison that has to stop at an old date answers the past. The dialer study did, and missed a change that had started a few days before it was run. Now every such study adds a recent-days check of each side on its own and says in its first line which period the conclusion covers.
- **One definition for "top third".** Tenured sellers still on the roster, with a substantial number of leads in every month, who were in the top third in at least two of three months. Month-to-month ranks move a lot, so a habit counts as a lever only if it differs on that cut.
- **Every number with its comparison.** "Most customers reply within three days" means nothing until it sits beside the other time slots. Twice, that check killed a claim.
- **Say what was dropped.** The bigger decks and sheets list the claims that didn't survive, and why.
- **Reviewers before the room.** Big decks go through Claude reviewer agents (a devil's advocate, a non-sales reader, a validator) and a mock meeting, and every challenged claim is re-run in code.
- **Credit honestly.** A study rebuilt from traces is a virtual study made with Claude. It never says "we listened" or "I read" when a model did the reading.

### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-research-ladder.jpg"><img src="../assets/screens/diagram-research-ladder.jpg" alt="Lost reasons: four yes/no questions sort every lost lead into exactly one reason"></a><br><sub>Lost reasons: four yes/no questions sort every lost lead into exactly one reason</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-research-stage-rules.jpg"><img src="../assets/screens/diagram-research-stage-rules.jpg" alt="Each lost reason allowed only at the stages where it can really happen"></a><br><sub>Each lost reason allowed only at the stages where it can really happen</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*
