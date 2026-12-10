# Research studies

One-off studies that answer a question a leader asked about sales, calling, leads or customers, each rebuilt from our systems' own records and handed over as a deck or a working sheet.

`Status: August to December 2026` · `Audience: CBO, business heads, managers, team leads, product team` · `Stack: Postgres, MongoDB, BigQuery (August 2026), dialer and WhatsApp records, Python (pandas, numpy, statsmodels), Gemini for bulk reading, Claude as build partner and reviewer, Google Sheets and Slides`

![How a study runs](../assets/screens/diagram-research.jpg)
*Diagram of how it works.*

Dashboards answer the questions we ask every day. Some questions don't repeat. Is the new dialer hurting us? What does a seller's day really look like? Why do leads get marked lost? For those I run a study: one question from a named role, the raw records behind it, a method picked for that question, and a deck or sheet the asker can take into a meeting.

**How these were made.** Each study starts from my own fieldwork: calling leads myself, shadowing team leads and business heads, and time-and-motion studies on the sales floor. I set the questions, the definitions and the checks, then rebuilt the answer at full scale from system records. Claude wrote much of the analysis code with me and played reviewer (devil's advocate, a non-sales reader, a validator, a mock meeting) before the bigger decks went out; Gemini did the bulk reading of calls and chats, checked against a human-labelled gold set. I decided what went in front of leadership.

**About the findings.** I describe them here as directions, with no figures. Most rest on one or two months of data, some on small groups; the full numbers and bases stayed in the decks. BU1, BU2 and BU3 are our business units, each a group of destinations.

---

## Understanding our sales team: a virtual time-and-motion study

*December 2026*

**The question.** My own, for the CBO and the business heads. I had already done time-and-motion studies in person on the sales floor, sitting with sellers and team leads. This one asked the same thing at a scale no one can time by hand: if I sat beside every seller, team lead and customer for a month, what would I see, and what do the sellers who do well month after month do differently?

**How.** A month of system traces (calls and transcripts, WhatsApp, CRM tasks, the itinerary builder's event log) joined into a minute-by-minute day per seller. Conversations were read by Gemini against a gold set, with a second pass that had to quote the customer's exact words, and first calls were re-scored blind to the outcome.

**What I found.**
- One first-call habit held up like for like: hearing the customer out and proposing a concrete plan, rather than a quick form-fill that ends in "I'll send it on WhatsApp". Directional, not proof of cause.
- Flights are the largest single piece of itinerary-building time, mostly repeated searches. A real share of a seller's day goes on listening to dials ring out. Building itineraries faster did not move bookings.
- Several attractive claims did not survive, and the deck says so: "busy customers are the real buyers" (they simply talked to us more), "asking the budget early loses sales" (price-focused customers drive both), and a large first-call pitch effect (the model had seen the booking when it scored).

**What changed.** A deck for the CBO and business heads with five customer personas, four seller styles and four problems, each with what to do. It set an operating rule: anyone who gives us time gets a plan from us, and no customer type is "parked". It also led to the Intervention view (see [Role-based sales views](command-views.md)).

---

## Connectivity: are new leads being reached?

*November 2026*

**The question.** The CBO asked how well we connect with leads across destinations and sellers, and which outliers matter. My follow-ups: is it the new dialer, and where in the chain does a lead wait?

**How.** "Reached" meant a call of 30 seconds or more within three working days of allocation, since calendar days blame sellers for Sundays. A time chain from lead created to first dial gave each link an owner, and a before-and-after on the dialer go-live used two pilot destinations as the control, with errors clustered by seller.

**What I found.**
- Reach moved the same way in every group, the control included, so the dialer was not the main driver.
- Fast calling looked like it paid in bookings, but mostly through freshness: fast calls go to fresh leads, and fresh leads book more.
- Leads qualified by the voice bot waited for the allocator's batch runs, not for the time the customer had asked to be called.
- A seller's reach did not predict their bookings, so reach is no way to rank sellers.

**What changed.** A working sheet and a deck for the CBO's meeting, each action with an owner and a measure: hand a lead over as soon as the bot qualifies it, let the customer's chosen time set the first-call task, and seller-level checks for team leads.

---

## Can customers hear us on the cloud dialer?

*December 2026*

**The question.** A sales team said customers couldn't hear them on the cloud dialer, and a team lead's audit found recordings with only one voice. The answer would weigh on a decision about the dialer, so it had to hold up.

**How.** Every conversation of 60 seconds or more on the dialer and on sellers' own phones, same sellers, same weeks. Transcript flags were modelled with seller fixed effects and controls, then checked with a seller-by-seller sign test, matched pairs and a blind read with the platform hidden.

**What I found.**
- A small difference in "can you hear me?" moments as calls opened, mostly brief, inside calls that carried on. Dropped calls and network breaks were no more common than on own phones.
- The "one voice" recordings were stereo, seller on one channel and customer on the other, so a single earbud plays only one side.
- The dialer handles more first conversations; without that control the gap reads larger.

**What changed.** A sheet with the answer, charts and method for the CBO, and one for the vendor carrying call IDs only. A later change in calls was checked the same way, against a control, before anyone acted on it.

---

## How a lead becomes a trip: the journey map

*December 2026 (third edition, after maps in September and October 2026)*

**The question.** Mine, for a leadership review I presented: how does a lead become a trip today, step by step, and what does each automation actually do?

**How.** Every bot flow and template pulled and its wiring traced, the voice bot's rules read from its own records, each step counted on a month of leads plus the latest week, and four reviewer agents before it went out.

**What I found.** On review it came down to two gaps: the lead form's default answers, which many customers then correct, and customer replies that arrive before a seller has the lead (with failed sends not retried). It also traced what happens to low-score leads the voice bot cannot reach, and turned up a handful of wording slips in bot messages.

**What changed.** A PDF deck and a companion workbook with every message's words, and a note of message fixes for the bots' owner.

---

## Lost reasons, stage by stage

*November 2026*

**The question.** I wanted a simpler, stage-by-stage list of lost reasons for the CBO and the product team. Then a business head asked for lost reasons by stage, automatic against manual, for two destinations over two months.

**How.** The CRM's stage log checked lead by lead, the old reasons tested against who later booked with us (matched by phone), and every difference with the funnel report's lost tab explained.

**What I found.**
- The "automatic" close fires the second a person closes the stage's last call task as "no response". It is a seller's decision carrying an automatic label.
- "Customer denied" was a vagueness problem, not a reach problem: most of those customers had spoken to us or messaged us.
- Detailed reasons earned their place only where the next action differs.

**What changed.** I turned the list into a ladder of four questions the seller answers in order: can we sell to this lead at all, did we reach them, did they book with someone else, is our price the reason. Whatever is left is "not booking now", and the seller must say why. It went into the CRM development sheet for the product team, with a workbook for the business head and a deck for the CBO.

---

## What goes with a booking

*August 2026*

**The question.** My own, so team leads and managers had a short list of what to watch: which things a seller does on a lead go with that lead booking?

**How.** Three months of new leads, booking rates with and without each behaviour at the same lead score, seller-month correlations, and the top and bottom quarter of sellers compared, with bases reconciled to the funnel report.

**What I found.**
- Reaching the customer on a real call was the strongest single marker of a booking, and early contact still mattered with lead score held constant.
- The best and the weakest sellers connected about equally. The best sent an itinerary to far more of the customers they reached, and in most destinations the sooner the first itinerary went out, the better the chance of booking.
- So the lever was the step after the first call, not first-call speed alone. Some lead-level flags pointed the wrong way ("never dialled" went with more bookings, because the call logger missed calls), so those were read at seller level only.

**What changed.** Guidance for team leads and managers on what to focus on, and two standing columns on the funnel report: reach on a real call and time to the first itinerary.

---

## Conversion Drivers

*October 2026*

**The question.** For the CBO: what moved conversion and bookings this month, per destination, built from first principles so they could walk a meeting through the logic.

**How.** A live page, refreshed hourly, with no AI: bookings split exactly into volume and conversion, a matched-age cohort funnel, difference-in-differences and an event study around the dialer go-live, and an Oaxaca-Blinder bridge with seller-bootstrap ranges.

**What I found.** At the demo it proved far too much text to use, and I stopped maintaining it. The lesson stuck: a correct model nobody reads is unfinished work. One modelling trap is worth keeping: a channel switch such as WhatsApp use does not belong in a composition bridge, because a message within a day marks an engaged lead, and the model credited the switch with bookings it didn't make.

**What changed.** Later decks put context first, then the problems, then what to do, in far fewer words.

---

## Lead score and conversion, week by week

*December 2026*

**The question.** The CBO wanted November's conversion week by week, by lead score at allocation, with no adjustment, in a sheet they could share.

**How.** Score at allocation, bookings within seven days on leads at least seven days old, one row per lead with every table number a formula on it, matched to the Lead allocation dashboard.

**What I found.** Two scoring changes in mid-November pushed up the share of high-score leads while conversion stayed flat. The scale moved; the leads didn't get better.

**What changed.** The CBO's shared sheet, and a rule that Ask Dory and our previews now follow: score bands are not compared across those change dates.

---

## Issue trees

*November 2026*

**The question.** For a demo of the BU1 view to leadership: what problem does each dashboard solve, and where are the holes?

**How.** One problem question at the root, every node split in two, nodes always problems and never features, and every leaf pinned to an exact place on a live page or marked "not there". My first version was a list of dashboards under headings, which is not a tree. An abridged example:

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

**What I found.** Pick-up rate was on no live page, leads against plan sat behind an experimental tab, and nothing showed trips about to leave with a hotel or activity guests rate badly.

**What changed.** The tree framed the BU1 demo for leadership, with each hole named.

---

## How I keep studies honest

These rules came from mistakes, mostly mine, caught in review before or after a meeting.

- **Pick on one window, measure on the next.** Sellers picked for hitting target will "book more" in the same months by construction. A claim in one of my drafts shrank to almost nothing when tested that way.
- **No precise sizing on small bases.** I show the counts behind each rate and call the gap a direction.
- **Full populations, controls, clustered errors** when a finding could decide a vendor question or overturn a widely held view, leading with the most conservative estimate.
- **Calibrate model reading on a gold set**, and never let a model score an early step while it can see the outcome.
- **Check the last week or two of any A-against-B study.** The dialer study had to stop at an old date and missed a change that started days before it ran.
- **Every number with its comparison, and say what was dropped.** Twice, setting a number beside its comparison killed a claim.
- **Credit honestly.** A study rebuilt from traces is a virtual study made with Claude. It never says "we listened" or "I read" when a model did the reading.

### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-research-ladder.jpg"><img src="../assets/screens/diagram-research-ladder.jpg" alt="Lost reasons: four yes/no questions sort every lost lead into exactly one reason"></a><br><sub>Lost reasons: four yes/no questions sort every lost lead into exactly one reason</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-research-stage-rules.jpg"><img src="../assets/screens/diagram-research-stage-rules.jpg" alt="Each lost reason allowed only at the stages where it can really happen"></a><br><sub>Each lost reason allowed only at the stages where it can really happen</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*
