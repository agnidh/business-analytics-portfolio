# Sales dashboards: what the sales function runs on

The sales function at 30 Sundays is nearly 200 sellers, their team leads and managers, the business heads and the CBO (chief business officer). Every one of them runs their working day on dashboards I designed, built and keep running. A seller opens them to see what they will earn and who is waiting for a reply. A team lead opens them to see where the team's funnel is breaking. A manager sees which team needs them, a business head sees productivity and the month, and the CBO sees the company. The numbers people quote in reviews, and the screenshots they pass around, come from here.

`Status: live, used every working day by sellers, team leads and managers in all three business units (sign-in logs)` · `Users: sellers, team leads, managers, business heads, CBO, founders, finance` · `Stack: Python on Vercel, Postgres, Neon, MongoDB, HTML/JS`

![A team lead's dashboard: will the team hit target, where the funnel breaks, every seller against the company thresholds](../assets/screens/team-view-funnel.jpg)
*Screens use invented data. Every name and number is made up.*

## The problem

A couples-travel sale is long. A lead comes in from an ad, gets a first call, an itinerary, a round of changes, a commitment and a payment, often over weeks. Hundreds of sellers work those leads at once, in three business units that sell different destinations and are measured differently: one counts bookings, the other two count revenue.

Before these dashboards, the answers lived in different places. Targets and incentives sat in workbooks put together by hand. The funnel sat in CRM reports nobody trusted, because each one counted a stage its own way. Response times were invisible, because calls ran through sellers' own phones and chats through personal WhatsApp. A team lead found out a seller was behind at the end of the month. A seller found out what they had earned after payroll. A manager learned which customers had been left waiting by reading chats one by one.

## How they were designed

These were not drawn from a brief. Each one came out of the work itself.

- **I did the calling myself.** I have been on the phones with leads, so I know what a seller's day actually looks like and what they need on screen at nine in the morning.
- **I shadowed team leads and business heads in every business unit.** Their needs differ: one unit runs on bookings and daily commitments, another on revenue, speed of reply and productive time, the long-haul unit on a small team selling expensive trips. The dashboards follow those differences instead of forcing one layout on everyone.
- **Time-and-motion studies, in person.** I sat with sellers and team leads on the floor and timed how the day actually goes: calls, chats, itinerary building, CRM tasks. That showed where time leaks and which stages lose leads, long before most of these dashboards existed, and the findings became their sections: productive time against an eight-hour day, response time, customers left waiting, the funnel stage that breaks.
- **Analysis before layout.** Funnel and conversion analysis set the company thresholds every stage is coloured against. Capacity is measured from task load, because tasks are what fill a seller's day.
- **Product research.** A review of CRM vendors, dashboard design research and field experiments on sales rankings shaped the details: colour only for changes bigger than chance, leagues by tenure instead of one company leaderboard, targets read by working-day pace.
- **Review rounds with the people who use them.** Business heads, managers and team leads reviewed every version, often several times a week, and the dashboards changed with them.

## Who uses them, and for what

### Seller

Their question: what will I earn, what do I need to do today, and who is waiting for me?

- **My incentive, now and at each slab**: what I have earned so far and what I would earn at 100, 120 and 150% of target, with the bookings and the stage counts I need every working day to get there ([sales dashboards by role](command-views.md), [incentives](sales-incentives.md)).
- **Who is waiting for my reply**: every customer waiting over an hour or over a day, with a link straight into the WhatsApp Business chat.
- **My funnel and my month**: where I lose leads, and my month against the same days last month.
- **My standing**: my place on the leaderboard, and my incentive pop-up on the business unit's dashboard ([BU sales dashboards](sales-dashboards.md)).

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/screens/team-view-seller-page.jpg" alt="Seller dashboard"><br><sub>What I earn now and at each slab, and what each slab needs per day.</sub></td>
<td width="50%" valign="top"><img src="../assets/screens/bu1-incentive-popup.jpg" alt="Incentive pop-up"><br><sub>A seller's incentive pop-up: this slab, the deduction, and the next two slabs.</sub></td>
</tr>
</table>

### Team lead

Their question: will my team hit target, where is the funnel breaking, and what do I do today?

- **Where the funnel breaks**: the team's funnel drawn as a funnel, every stage against the company threshold, and every seller's stage rates, first-call time and itinerary time beside it.
- **Will we hit target**: done, should-be-today and will-reach on one pace bar, and what the team needs every working day at each stage.
- **Today's plan**: commitments due today, commitments that spilled over, bookings today, and whether today's plan covers what is still needed ([BU sales dashboards](sales-dashboards.md)).
- **What is going wrong**: flags for calls marked done without a call, leads overdue in a stage, itineraries sent without a PDF, and live service-rule breaks, each opening its sellers and then its leads.
- **The weekly review**: each seller's numbers prepared for the meeting, sales hygiene, and a structured audit of recorded calls ([weekly review tools](weekly-review.md)).
- **Capacity**: requests to switch a seller's leads on or off or change their daily count, sent for approval ([Seller Config](seller-config.md)).

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/screens/team-view-month-compare.jpg" alt="Team lead dashboard"><br><sub>This month against last, and whether the pipeline is enough to hit target.</sub></td>
<td width="50%" valign="top"><img src="../assets/screens/bu1-overall-thailand-drill.jpg" alt="BU sales dashboard"><br><sub>The business unit's dashboard: a destination opened to its team leads and sellers.</sub></td>
</tr>
</table>

### Manager

Their question: which team needs me, will my destination hit target, and who can take more leads?

- **Which team needs me**: every team lead's funnel against the thresholds, worst first.
- **Who can take more leads today**: free task slots per seller, from their own good day against today's load.
- **Approvals**: team leads' capacity requests, approved or rejected in one queue before the morning allocation ([Seller Config](seller-config.md)).
- **Productivity**: how fast each seller replies and calls back, who is left waiting, and how much of the day goes into calls, itineraries and chat ([productivity dashboard](productivity-view.md)).

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/screens/team-view-manager-teams.jpg" alt="Manager dashboard"><br><sub>Which team needs me: every team lead's funnel against the thresholds.</sub></td>
<td width="50%" valign="top"><img src="../assets/screens/bu2-view-tiles-tip.jpg" alt="Productivity dashboard"><br><sub>Response time, customers left waiting and productive time, set against the funnel.</sub></td>
</tr>
</table>

### Business head

Their question: where does my business unit stand, who needs help, and what do I tell the founders?

- **The month by destination**: target, bookings or revenue, conversion, margin and discount, from the unit down to the seller ([BU sales dashboards](sales-dashboards.md)).
- **The Business view they present**: a brief that adds up from its sections, with the same days last month and the previous four months ([Leadership, Business and NPS views](leadership-views.md)).
- **Who is heading for a performance plan**: each seller's month-by-month record against target and conversion.
- **The Founder's Review in one click**: the founders' fixed workbook filled from the dashboard's own numbers.

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/screens/leadership-business-months.jpg" alt="Business view"><br><sub>The Business view a head presents, month to date beside the previous months.</sub></td>
<td width="50%" valign="top"><img src="../assets/screens/bu1-view-month-on-month.jpg" alt="Seller performance month on month"><br><sub>Seller performance month on month: who is consistent, who needs a push, who is heading for a plan.</sub></td>
</tr>
</table>

### CBO and founders

Their question: is the company on pace, are leads going where they should, and did the new tools land?

- **The company against target**, margins month on month and post-trip feedback ([Leadership views](leadership-views.md)).
- **Where every lead went**, day by day, against what each destination asked for ([lead allocation](lead-allocation.md)).
- **Whether the sales team really moved** to the company dialer and WhatsApp Business, down to the person holding the gap ([calling and WhatsApp rollout](channel-adoption.md)).

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/screens/lead-allocation-funnel.jpg" alt="Lead allocation dashboard"><br><sub>Every lead from creation to a seller, against what each destination asked for.</sub></td>
<td width="50%" valign="top"><img src="../assets/screens/adoption-doubletick-gap.jpg" alt="Calling and WhatsApp rollout"><br><sub>Where the WhatsApp Business gap sits, person by person.</sub></td>
</tr>
</table>

## One engine underneath

- **One sales computation.** Funnel, bookings, revenue, discount, margin, flags and response times come from one engine shared by every sales dashboard, so a booking, a stage or a reply time means the same thing on every screen.
- **Reconciled before it shipped.** Every dashboard was checked against the bookings source finance trusts, deal by deal until each gap had a reason.
- **Each person sees their own.** A seller sees their own numbers, a team lead their team, a manager their destinations; the server trims the data before it reaches the page.
- **Fresh, and honest about it.** Pages open on a saved snapshot in seconds, then refresh live, with a "data as of" stamp on every feed.
- **Same rules everywhere**: working days for pace, the company thresholds for every stage, Indian time throughout.

## Keeping them running

The sales function changes every month, so the dashboards do too. At every month's turn I roll over rosters, targets, incentive slabs, team moves and access on every app, freeze the month that closed, and check the new month's numbers against the plan. New joiners, sellers moving destination, a team lead taking over a team: each one is a change in who sees what, and each is done before they sign in the next morning.

## My role

I did the discovery (calling, shadowing, the time-and-motion and funnel analysis, the product research), designed each dashboard with the role that uses it, built the data engine and the pages, reconciled every number, ran the review rounds, rolled them out, and run them month after month.

## The dashboards

- [Sales dashboards by role](command-views.md): one dashboard each for the team lead, the seller and the manager, plus the BU1 command centre, tickets for where to step in, and a unified view across units.
- [BU sales dashboards](sales-dashboards.md): one per business unit, the month, today's plan and the follow-ups, from destination to seller.
- [Productivity dashboard](productivity-view.md): reply speed, customers left waiting and productive time, beside the funnel.
- [Weekly review tools](weekly-review.md): the weekly seller review and call audits.
- [Incentives](sales-incentives.md): the monthly incentive run, from scheme to payroll.
- [Lead allocation](lead-allocation.md) and [Seller Config](seller-config.md): where leads go, and who gets how many.
- [Calling and WhatsApp rollout](channel-adoption.md): the move to the company dialer and WhatsApp Business.
- [Leadership, Business and NPS views](leadership-views.md): the founders' and business heads' view of the company.
