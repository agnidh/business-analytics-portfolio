# Productivity dashboard

The dashboard the BU2 business head and team leads run the day on: how fast each seller answers customers, which customers are left waiting, and how much of the working day goes into calls, itineraries and chat, set next to that seller's funnel. It came out of my time-and-motion studies on the sales floor and the BU2 business head's ask to see productivity, not just outcomes.

`Status: Live since November 2026 (labelled beta)` · `Users: BU2 business head, managers, team leads, leadership` · `Stack: Python serverless on Vercel, Postgres, MongoDB, Neon, vanilla HTML/JS`

![The month at a glance: response time, messages and missed calls left unanswered, productive time and the funnel, then the sellers who are both slow and converting low, with a hover tip open on one name.](../assets/screens/bu2-view-tiles-tip.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

BU2 sells Bali and Vietnam. A seller's work happens on WhatsApp through DoubleTick, on calls from two dialers, and in the itinerary builder. The sales dashboards showed the outcome, leads and bookings, but not the work behind it. The BU2 head asked two plain questions they could not answer: who leaves customers waiting, and who is actually busy all day?

Each existing tool saw one slice. First response time covered only the first call on a new lead, in clock hours. Talk time counted only connected calls of 30 seconds or more. Itinerary building was invisible. Nothing put responsiveness and workload on one line next to conversion.

## The design idea: measure the work the way it happens

A speed or effort number only helps a team lead if the seller would accept it as fair. So every measure follows how the work actually runs, in working minutes, credited to whoever owned the lead that day. Each sits beside the seller's funnel from the BU2 dashboard itself, so a slow or idle seller is read against whether they convert. Every number carries its definition in plain words, the same text the code uses.

## What it does

### See the team at a glance

- **Response time**: P75 in working minutes, pooled over WhatsApp replies, missed-call callbacks and scheduled tasks done, with each kind beside it. A team's is one P75 over its pooled responses, not an average of sellers.
- **Left unanswered**: messages with no reply and missed calls with no callback within 24 hours (Sundays and holidays not counted), and how many are open now.
- **Productive time**: talk, itinerary and chat per working day as a share of an eight-hour day (in the live Today window, of the working time so far). Calls and builder time can overlap, so a very busy seller can pass a full day.
- **Funnel**: conversion, allocated, Sent, bookings and PDFs, from the BU2 dashboard for the same window.

### Find the seller who needs help

- **Slow and converting low**: sellers in both the slowest third on response time and the lowest-converting third, and the least productive third who also convert lowest, among sellers with enough leads to judge.
- **Team lead and seller tables**: response, unanswered, productive time and funnel on one row, least productive first, with funnel cells coloured against the destination's rate.

### Drill into one seller

- **Four rolling weeks** of every measure, with talk and itinerary time split into their parts.
- **Customer list**: every customer who messaged or called, with a status (replied in so many minutes, answered on the other channel, waiting, no reply in 24 hours). Unanswered and waiting come first, so a team lead can ring the customer straight away.

### Count the right days and people

- **Active only**: hides sellers paused in [Seller Config](seller-config.md) who got no new lead that day. The same off-day rule keeps per-day averages honest; I settled it with the business head after a paused seller turned out to be on calls all morning. A day when nearly everyone is paused, such as a company-wide holiday pause, counts as normal.
- **Windows**: Today (live), Yesterday, Last seven days or Month to date, by destination and team.
- **Access**: the BU2 dashboard's sign-in. Admins, leadership and BU2 managers see everyone, a team lead their own team, a seller only themselves.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/bu2-view-seller-drill.jpg"><img src="../assets/screens/bu2-view-seller-drill.jpg" alt="One seller's last four rolling weeks: response time by kind, unanswered asks, productive time with talk and itinerary time split into their parts, PDFs and versions."></a><br><sub>One seller's last four rolling weeks: response time by kind, unanswered asks, productive time with talk and itinerary time split into their parts, PDFs and versions.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/bu2-view-today-waiting.jpg"><img src="../assets/screens/bu2-view-today-waiting.jpg" alt="Today, live, active sellers only, at seller level and sorted by who has customers waiting for a reply right now."></a><br><sub>Today, live, active sellers only, at seller level and sorted by who has customers waiting for a reply right now.</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Sources**: Postgres for the Ozonetel and Callyzer call logs, DoubleTick, the CRM's leads and task log and the itinerary versions; MongoDB for the itinerary builder's event log; Seller Config's history for pauses.
- **Refresh**: scheduled jobs rebuild Today every quarter hour in working hours and longer windows a few times a day, saved to our own Neon database.
- **Working minutes**: Monday to Saturday, eleven in the morning to eight in the evening IST, company holidays off. A message at ten at night starts the clock at eleven the next working morning.
- **An ask**: a customer's WhatsApp message or missed call. Consecutive messages are one ask, timed from the first; "ok", thanks or a bot button tap opens none; a reply on the other channel closes it with no time recorded; bot messages never count as a reply.
- **Talk**: total call time: connected calls of 30 seconds or more, WhatsApp calls, short connected calls, and capped ringing on outbound dials.
- **Itinerary and chat**: builder minutes plus an allowance per screenshot read in, credited to the login that did the work; chat is one minute per message sent, labelled as an estimate.

## Hard parts

**Measuring response time fairly.** A clock-hours measure punishes the seller who gets a message at night. A per-message measure punishes the seller whose customer sends several lines in a row. A naive reply-matcher credits the bot. So I defined the ask carefully, ran it on working minutes and gave it to the lead's owner. One trap sat in the data: DoubleTick logs a row per message status, and a read receipt arriving days later made an old message look new, so messages are timed by their "sent" status only.

**Talk time counted twice.** A dialer call first rings the seller's own phone from our number, then bridges to the customer. The phone-based call log recorded that first leg as a separate call, so every dialer call counted twice. I dropped calls to our own numbers here, then fixed the same bug in every dashboard that summed talk time.

**Customers replying to the bot after their lead was lost.** A manager flagged a seller marked "no reply in 24 hours" on a lead lost months earlier: the bot had written to the customer, sometimes in the seller's name, and the customer replied to it. Dropping every ask on a lost lead would have deleted real replies, since sellers do keep chatting with lost customers. So an unanswered ask on a lost lead nobody on our side has contacted since is not counted; it stays in the seller's list, tagged, for a team lead to pick back up.

**Right by the rule, or a rule that misreads the work.** The dashboards' P75 time to build an itinerary starts at the last call while the lead is new. One disputed figure was correct by the rule, so I explained it and left the rule alone. The next day another tile read hours for a gap of minutes, because the real conversation had been a WhatsApp call. I sized it, then made connected WhatsApp calls, and later answered inbound dialer calls, start the clock in every pipeline at once.

## How it evolved

- **November 2026**: launched as a test page for the BU2 head; within days team lead and seller levels, the four-week drill, and the talk-time double count fixed across all dashboards.
- **November 2026**: Active only and the off-day rule; talk widened to total call time; a lead-level list under every seller.
- **December 2026**: itinerary time measured from the builder's event log; scheduled rebuilds; asks on lost leads tagged and not counted.
- **December 2026**: its definitions reused for all three units in the Unified Sales view and the Simple Sales view (see [Role-based sales views](command-views.md)).

## My role

The BU2 head asked the questions. I turned them into definitions they could check, settled the rules with them, built the page and its data layer, and validated each measure by hand against raw call, message and task records for named sellers before showing it. In its first weeks I shipped their changes round by round, often the same day.
