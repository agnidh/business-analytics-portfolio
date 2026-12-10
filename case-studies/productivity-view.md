# Productivity dashboard (BU2)

The dashboard the BU2 business head and team leads run the day on: how fast each seller answers customers, which customers are left waiting, and how much of the working day goes into calls, itineraries and chat, set next to that seller's funnel. It came out of my time-and-motion studies on the sales floor and the BU2 business head's ask to see productivity, not just outcomes.

`Status: Live since November 2026 (labelled beta)` · `Users: BU2 business head, managers, team leads, leadership` · `Stack: Python serverless on Vercel, Postgres, MongoDB, Neon, vanilla HTML/JS`

![The month at a glance: response time, messages and missed calls left unanswered, productive time and the funnel, then the sellers who are both slow and converting low, with a hover tip open on one name.](../assets/screens/bu2-view-tiles-tip.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

BU2 sells Bali and Vietnam. Most of a seller's work with a customer happens on WhatsApp (through DoubleTick), on calls from two dialers, and in the itinerary builder. The sales dashboards showed the outcome of all that, leads and bookings, but not the work behind it. The BU2 head asked two plain questions the dashboards could not answer: who leaves customers waiting, and who is actually busy all day?

The tools that existed each saw one slice. The dashboards' first response time covered only the first call on a new lead, measured in clock hours. Talk time on the dashboard counted only connected calls of 30 seconds or more. Time spent building itineraries was invisible. WhatsApp replies lived in DoubleTick, missed calls in the dialers, and scheduled tasks in the CRM. Nobody had them on one line per seller, next to whether that seller converts.

## What it does

### See the team at a glance

- **Response time tile**: P75 response time in working minutes, pooled over three kinds of response, with each kind shown beside it: WhatsApp reply, missed-call callback, and scheduled task done.
- **Left unanswered**: WhatsApp messages with no reply, and missed calls with no callback, within 24 hours (Sundays and holidays don't count toward that window), each with how many are still open right now. In the live "Today" window these become "waiting for a reply now", since nothing today is a day old yet.
- **Productive time**: talk, itinerary and chat time per seller per working day, as a share of an eight-hour day, drawn as a stacked bar with the talk time split into its four parts. In "Today" the yardstick is the working time elapsed so far, not a full day.
- **Funnel tile**: conversion, leads allocated, share reaching Sent, bookings, PDFs and itinerary versions, all from the BU2 dashboard's own numbers for the same window.

### Find the seller who needs help

- **Slow and converting low**: two short lists of sellers with enough leads to judge. The first holds sellers in both the slowest third on response time and the lowest-converting third. The second holds the least productive third who also sit in the lowest-converting third. Thirds keep the lists short. Hover a name for the seller's team, response time, productive share and conversion.
- **Team lead and seller levels**: one table with response time (all, WhatsApp, callback, tasks), left unanswered (WhatsApp, calls), productive time (share of the day, talk, itinerary, chat, PDFs per day) and the funnel (allocated, Sent, Customisation, Commit, booked, conversion). Team lead level opens each lead's sellers; seller level lists every seller in one sortable table with a total row. Default sort is least productive first.
- **Funnel colours**: each funnel cell is green at or above its destination's rate, yellow a little below, red well below. Rows with too few leads stay uncoloured.
- **Hover tips everywhere**: every number carries its definition in plain words, the same text the code uses.

### Drill into one seller

- **Four rolling weeks**: click a seller for four seven-day weeks ending yesterday: response time by kind, left unanswered, productive share, talk split into its four parts, itinerary time split into builder minutes and screenshot reads, chat, PDFs and versions. Each week shows how many working days it counted and how many were paused.
- **Customer lead list**: every customer who messaged or called the seller in the window, with the channel, time, the last digits of the number and a status: replied in X minutes, replied after X hours, answered on the other channel, waiting, no reply in 24 hours, or "lead Lost, not counted". Unanswered and waiting come first, so a team lead can ring the customer straight away.

### Choose the window and who to count

- **Date chips**: Today (live, so far), Yesterday, Last seven days and Month to date.
- **Destination and team chips**: Bali or Vietnam, then any team, filtering the tiles, the lists and the table together.
- **Active only**: hides sellers who were paused in [Seller Config](seller-config.md) and got no new lead that day. On by default for Today. A seller's paused days are tagged beside their name and left out of their per-day averages.
- **Update data**: forces a live rebuild for managers and team leads.
- **How to read**: a footer that restates the rules and lists data notes for the window, such as the date a call-log feed stopped or the days a company-wide pause did not count as time off.

### Access

Same sign-in as the BU2 dashboard. Admins, leadership and BU2 managers see everyone, a team lead sees their own team, a seller only themselves. A "BU2 productivity" chip on the BU2 dashboard shows it to team leads and up; leadership also get the chip on the BU1 and BU3 dashboards. A beta notice greets every visit, asking people to report what looks wrong.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu2-view-seller-drill.jpg"><img src="../assets/screens/bu2-view-seller-drill.jpg" alt="One seller's last four rolling weeks: response time by kind, unanswered asks, productive time with talk and itinerary time split into their parts, PDFs and versions."></a><br><sub>One seller's last four rolling weeks: response time by kind, unanswered asks, productive time with talk and itinerary time split into their parts, PDFs and versions.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu2-view-today-waiting.jpg"><img src="../assets/screens/bu2-view-today-waiting.jpg" alt="Today, live, active sellers only, at seller level and sorted by who has customers waiting for a reply right now."></a><br><sub>Today, live, active sellers only, at seller level and sorted by who has customers waiting for a reply right now.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Sources.** Postgres for the dialers (Ozonetel and Callyzer), DoubleTick messages and calls, the CRM's leads and task log, and the itinerary builder's versions. MongoDB for the itinerary builder's own event log, which records every minute a seller works in it. Seller Config's change history for who was paused on which day. The funnel is not recomputed: it is the BU2 dashboard's own per-seller numbers for the same window, so the two never disagree.

**Refresh.** One build reads all of this in parallel. Scheduled jobs rebuild Today every quarter of an hour during working hours and the longer windows a few times a day, saving each result in our own Neon database. A page load serves the latest saved copy if it is fresh enough, otherwise builds live. Finished days of builder minutes are stored, so only today is read from MongoDB.

**Definitions in plain words.**
- *Working minutes*: Monday to Saturday, eleven in the morning to eight in the evening IST, company holidays off. A message at ten at night starts the clock at eleven the next working morning.
- *An ask*: a customer's WhatsApp message or missed call. Several messages in a row before a reply are one ask, timed from the first. "Ok", "thanks", a thumbs-up or a tap on a bot button does not open one. If the seller replies on the other channel (calls back a message, or messages after a missed call) the ask is closed with no time recorded. Bot messages never count as a reply.
- *Whose ask*: the seller who owns the customer's lead that day. Asks before the lead was allocated, after it was booked, from test leads and from other units' customers are left out.
- *Response time*: one P75 per seller over all three kinds of response. A team's number is one P75 over the team's pooled responses, not an average of sellers.
- *Talk*: total call time in four parts: connected calls of 30 seconds or more, WhatsApp calls, short connected calls, and ringing time on outbound dials (capped per dial).
- *Itinerary*: minutes in the itinerary builder (a minute with any activity, short gaps filled) plus a fixed allowance per flight or hotel screenshot read in, credited to whoever did the work. Before the builder log existed, a fixed number of minutes per PDF.
- *Chat*: one minute per WhatsApp message the seller sent, PDFs excluded. An estimate, and labelled as one.
- *Productive share*: talk plus itinerary plus chat, over eight hours times the working days in the window. Calls and builder time can overlap; they are added anyway, so a very busy seller can pass a full day.

## Hard parts

**Measuring response time fairly.** A clock-hours measure punishes the seller who gets a message at night. A per-message measure punishes the seller whose customer sends several lines in a row. A naive reply-matcher credits the bot. So I defined an "ask" carefully (consecutive messages are one ask, acknowledgements open nothing, the other channel closes it), ran it on working minutes only, and gave it to the lead's owner. One trap was in the data itself: DoubleTick logs a row for every status of a message, and a read receipt that arrived days later made an old message look new. Messages are now timed by their "sent" status only.

**Talk time counted twice.** Building the view, I found the dashboards' talk time was too high wherever the second call log was live. A dialer call first rings the seller's own phone from our number, then bridges to the customer, and the phone-based call log recorded that first leg as a separate incoming call lasting the whole conversation. Every dialer call was counted twice. I dropped calls to our own numbers here, then fixed the same bug in every other dashboard that summed talk time.

**Who was working that day.** Per-day averages need the right days. Seller Config records when a seller is paused for new leads, so I started by leaving paused days out. Then the business head pointed at a seller who was paused but on calls all morning, and the rule went through several rounds in one day: paused and no work, then paused and under a minimum of work. I settled on the simplest version that held up: a day is off only if the seller was paused and got no new lead that day. A company-wide pause during a holiday week also showed everyone as off on days they were working, so a day when nearly every seller is paused counts as a normal day.

**Customers replying to the bot after their lead was lost.** A manager sent a screenshot of a seller flagged "no reply in 24 hours" on a customer whose lead had been lost months earlier. The bot had written to that customer, sometimes in the seller's name, and the customer replied to the bot. Dropping every ask on a lost lead looked like the fix, but sellers do keep chatting with lost customers, and that would have deleted real, on-time replies. The rule now: an unanswered ask on a lead that is lost at the time, where nobody on our side has messaged or called the customer since the loss, is not counted. It stays in the seller's list tagged "lead Lost, not counted", so a team lead can pick the customer back up.

**Itinerary time, from estimate to measured.** The first version assumed a fixed number of minutes per PDF. Once the itinerary builder started logging events, I measured it: minutes in the builder plus an allowance for each screenshot of a flight or hotel the seller fetched from elsewhere. The trap was credit. The itinerary record names the lead's seller, not the person who built the version, so crediting by that field put team leads' and colleagues' work on the wrong people and pushed some sellers far past a full day. Builder minutes are now credited by the login that did the work.

**When the clock itself is wrong.** On the dashboards beside this view, the P75 time to build an itinerary starts at the last call while the lead is new. When someone on the floor disputed one seller's figure, it was correct by the rule, so I explained it and left the rule alone. The next day another seller's tile read hours for a gap of minutes: the real conversation had been a WhatsApp call, which the rule did not count. That was the rule misreading real work, not the seller. Before changing it I sized it: a large effect on that seller's day, a very small one on team totals. Then connected WhatsApp calls, and later answered inbound dialer calls, started the clock, in every pipeline at once. I keep the two cases apart: a number that is right by the rule gets explained; a rule that misreads the work gets changed, deliberately and everywhere.

## How it evolved

- **November 2026**: launched as a test page for the BU2 head. In its first days: a chip from the BU2 dashboard for team leads and up, team lead and seller levels, the four-week drill, date chips, the beta notice, and the talk-time double count fixed across all dashboards. Then "Active only" from Seller Config history; team leads' access removed for a while; talk time widened to total call time (with ringing, short calls and WhatsApp calls); the off-day rule settled; and a lead-level list under every seller.
- **December 2026**: itinerary time measured from the builder's event log; saved copies and scheduled rebuilds to make the page fast; team leads given access back at the head's request, with their own Update data button; asks on lost leads tagged and not counted. Its definitions were reused for all three units in the Unified Sales view and the Simple Sales view (see [Role-based sales views](command-views.md)).

## My role

The BU2 head asked the questions. I turned them into definitions they could check, settled the rules with them, built the page and its data layer, and validated each measure by hand against raw call, message and task records for named sellers before showing it. In its first weeks I shipped their changes round by round, often the same day.
