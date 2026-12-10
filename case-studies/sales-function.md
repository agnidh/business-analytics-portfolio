# Sales dashboards: what the sales function runs on

The sales function at 30 Sundays is nearly 200 sellers, their team leads and managers, the business heads and the CBO (chief business officer). Every one of them runs their working day on dashboards I designed, built and keep running. A seller opens them to see what they will earn and who is waiting for a reply. A team lead opens them to see where the team's funnel is breaking. A manager sees which team needs them, a business head sees productivity and the month, and the CBO sees the company. The numbers people quote in reviews, and the screenshots they pass around, come from here.

`Status: live, used every working day by sellers, team leads and managers in all three business units (sign-in logs)` · `Users: sellers, team leads, managers, business heads, CBO, founders, finance` · `Stack: Python on Vercel, Postgres, Neon, MongoDB, HTML/JS`

![A team lead's morning: will the team hit target, where the funnel breaks against company thresholds, and every seller's stage rates, first-call and itinerary times.](../assets/screens/team-view-funnel.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

A couples-travel sale is long. A lead comes in from an ad, gets a first call, an itinerary, a round of changes, a commitment and a payment, often over weeks. Hundreds of sellers work those leads at once, in three business units that sell different destinations and are measured differently: one counts bookings, the other two count revenue.

Before these dashboards, the answers lived in different places. Targets and incentives sat in workbooks put together by hand. The funnel sat in CRM reports nobody trusted, because each one counted a stage its own way. Response times were invisible, because calls ran through sellers' own phones and chats through personal WhatsApp. A team lead found out a seller was behind at the end of the month. A seller found out what they had earned after payroll. A manager learned which customers had been left waiting by reading chats one by one.

## How they were designed

These were not drawn from a brief. Each one came out of the work itself.

- **I did the calling myself.** I have been on the phones with leads, so I know what a seller's day actually looks like and what they need on screen at nine in the morning.
- **I shadowed team leads and business heads in every business unit.** Their needs differ: one unit runs on bookings and daily commitments, another on revenue, speed of reply and productive time, the long-haul unit on a small team selling expensive trips. The dashboards follow those differences instead of forcing one layout on everyone.
- **Time-and-motion studies, in person.** I sat with sellers and team leads on the floor and timed how the day actually goes: calls, chats, itinerary building, CRM tasks. That showed where time leaks and which stages lose leads, long before most of these dashboards existed, and the findings became their sections: productive time against an eight-hour day, response time, customers left waiting, the funnel stage that breaks.
- **Analysis before layout.** Funnel and conversion analysis set the company thresholds every stage is coloured against. Capacity is measured from task load, because tasks are what fill a seller's day.
- **Product research.** A review of CRM vendors, dashboard design research and field experiments on sales rankings shaped the details: colour only for changes bigger than chance, targets read by working-day pace, rankings that compare like with like.
- **Review rounds with the people who use them.** Business heads, managers and team leads reviewed every version, often several times a week, and the dashboards changed with them.

## A working day on the sales floor

![A working day on the sales floor: what each role opens, and what they decide from it](../assets/screens/diagram-sales-day.jpg)

The day starts with the seller. Before the first call, a seller sees what they have earned so far, what they would earn at the next slabs, and how many bookings and stage moves each slab needs today. Next to it is the list of customers waiting for a reply, each one a click away from the WhatsApp chat. A seller who used to learn their incentive after payroll now plans the day around it ([sales incentives](sales-incentives.md)).

The team lead's first question is whether the team will hit target, and if not, where it is losing leads. Their dashboard answers in one line, "your team will reach this much of target, and the funnel breaks at Customisation", then shows every seller's stage rates against the company thresholds, today's commitments and the flags that open into the leads behind them. Before the morning cutoff, the same team lead asks for capacity changes: a seller on leave switched off, a strong seller given more leads ([sales dashboards by role](command-views.md), [Seller Config](seller-config.md)).

Through the day, a manager looks across teams: which team needs them now, which sellers have free slots for more leads, which customers have waited too long. They approve or reject the team leads' capacity requests in one queue, and the approved ones reach the lead allocator before it runs ([productivity dashboard](productivity-view.md), [lead allocation](lead-allocation.md)).

Every week, the business head runs the seller review from numbers that are already prepared: each seller's month, the hygiene behind it, recorded calls audited against a checklist, and who has been consistent or is heading for a performance plan ([weekly review tools](weekly-review.md)). Between reviews, the business unit's dashboard shows where the month stands, destination by destination, down to each seller ([BU sales dashboards](sales-dashboards.md)).

Every month, the business head presents the Business view to the founders, and the Founder's Review workbook fills itself from the same numbers. The incentives sellers watched all month are paid from them too. No one has to reconcile two versions of the truth in the meeting ([Leadership and Business views](leadership-views.md)).

## How it works

- **One sales computation.** Funnel, bookings, revenue, discount, margin, flags and response times come from one engine shared by every sales dashboard, so a booking, a stage or a reply time means the same thing on every screen.
- **Reconciled before it shipped.** Every dashboard was checked against the bookings source finance trusts, deal by deal until each gap had a reason.
- **Each person sees their own.** A seller sees their own numbers, a team lead their team, a manager their destinations; the server trims the data before it reaches the page.
- **Fresh, and honest about it.** Pages open on a saved snapshot in seconds, then refresh live, with a "data as of" stamp on every feed.
- **Same rules everywhere**: working days for pace, the company thresholds for every stage, Indian time throughout.
- **Kept running every month.** At every month's turn I roll over rosters, targets, incentive slabs, team moves and access on every app, freeze the month that closed, and check the new month against the plan. A new joiner, a seller moving destination, a team lead taking over a team: each is a change in who sees what, done before they sign in the next morning.

## My role

I did the discovery (calling, shadowing, the time-and-motion studies, the funnel analysis and the product research), designed each dashboard with the role that uses it, built the data engine and the pages, reconciled every number, ran the review rounds, rolled them out, and run them month after month.
