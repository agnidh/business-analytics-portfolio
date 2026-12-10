# Analytics and internal products at 30 Sundays

I'm Agnidh Ghosh. I work in the founder's office at 30 Sundays, a couples-travel startup in Gurgaon backed by Info Edge and Bessemer Venture Partners. I own revenue analytics and program management end to end, and I build the internal tools the business runs on.

Leaders, sales teams and supply teams bring me problems. I decide what gets built and in what order, build it, prove every number against the source the business already trusts, ship it, and keep it running month after month. This repository holds 21 case studies of that work, each with the business problem, every feature, how it works, the hard parts and how it changed over time.

> **About the screenshots.** Every screen shows demo data. Names of people and hotels are invented and every number is randomised, so nothing you see is a real company figure. The layouts, features and workflows are the real ones.

## Internal tools I built and run

<table>
<tr>
<td width="50%" valign="top"><a href="case-studies/supply-crm.md"><img src="assets/cards/supply-crm-app.jpg" alt="Supply CRM: web and phone app"></a><br><b><a href="case-studies/supply-crm.md">Supply CRM: web and phone app</a></b><br>A full CRM that lets a business head in India run a hotel-contracting manager on the ground in Vietnam.<ul><li>Pipeline, tasks, call and visit log, renewals, roles and a change history on every record</li><li>Installable phone app with one-tap stage moves and step-by-step site inspections with photos and room videos</li><li>Our own sales, cost and guest-feedback data on every hotel, refreshed nightly</li></ul></td>
<td width="50%" valign="top"><a href="case-studies/crm-product.md"><img src="assets/cards/crm-mockup-call-list.jpg" alt="In-house sales CRM: from my mockups to a live CRM"></a><br><b><a href="case-studies/crm-product.md">In-house sales CRM: from my mockups to a live CRM</a></b><br>I designed the first mockups of the seller workbench and dialer in IB; they became the seed of the in-house CRM tech built on our Postgres.<ul><li>Three design directions: a prioritised call list, a stage board and a day planner, with one-click calling and call outcomes</li><li>Specification sheets with the problem, feature and execution rule for every stage, plus dialer test cases</li><li>Ran its rollout and adoption, and moved the sales dashboards onto it</li></ul></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/seller-config.md"><img src="assets/cards/sc-approvals.jpg" alt="Seller Config: maker-checker for lead capacity"></a><br><b><a href="case-studies/seller-config.md">Seller Config: maker-checker for lead capacity</a></b><br>Team leads request changes to who gets leads and how many; managers approve; approved changes are written to the lead allocator.<ul><li>Bulk requests, lead counts, manual allocation of buffer leads, holiday pauses with restore</li><li>Approval queue, a 07:00 apply queue, results shown back to whoever asked</li><li>A full request history and a log of every change to the allocator's settings</li></ul></td>
<td width="50%" valign="top"><a href="case-studies/ai-workbench.md"><img src="assets/cards/diagram-ai-workbench.jpg" alt="My Claude and MCP workbench"></a><br><b><a href="case-studies/ai-workbench.md">My Claude and MCP workbench</a></b><br>How one person builds and runs this much: Claude connected to every data source through MCP, with guardrails.<ul><li>Read-only connections to Postgres, MongoDB, BigQuery, Metabase and WhatsApp Business</li><li>An operating manual, a numbered knowledge base of traps and standing rules that carry across sessions</li><li>Reviewer and audit agents before anything big ships, and every deploy checked live in a browser</li></ul></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/whatsapp-automation.md"><img src="assets/cards/diagram-bot-lead-confirmation.jpg" alt="WhatsApp automation on DoubleTick"></a><br><b><a href="case-studies/whatsapp-automation.md">WhatsApp automation on DoubleTick</a></b><br>The bots that move a lead from its first message to a seller: one built, one fixed through MCP, all of them mapped and monitored.<ul><li>Built the missed-call reply bot; traced and fixed the chat-assignment bot through MCP, test bot first, with a rollback</li><li>Seller accounts set up from the roster with dry-run, apply and verify; failed sends and bot runs tracked</li><li>Every bot, template and follow-up mapped end to end, with the gaps and owners</li></ul></td>
<td width="50%" valign="top"><a href="case-studies/ask-dory.md"><img src="assets/cards/ask-dory-inbox.jpg" alt="Ask Dory: an MCP server for Claude"></a><br><b><a href="case-studies/ask-dory.md">Ask Dory: an MCP server for Claude</a></b><br>Leaders ask business questions in their own Claude and get answers built from the dashboards' numbers, checked.<ul><li>Rules, glossary and read-only look-ups into every dashboard feed</li><li>Every number and quote in a draft traced back before the answer is shown</li><li>A control room for corrections, approved answers and the gaps that decide what to connect next</li></ul></td>
</tr>
</table>

## Dashboards and views

<table>
<tr>
<td width="50%" valign="top"><a href="case-studies/leadership-views.md"><img src="assets/cards/leadership-business-months.jpg" alt="Leadership, Business and NPS views"></a><br><b><a href="case-studies/leadership-views.md">Leadership, Business and NPS views</a></b><br>What founders and business heads review: the month against target, the Business view a head presents, margins month on month and customer feedback.</td>
<td width="50%" valign="top"><a href="case-studies/sales-dashboards.md"><img src="assets/cards/bu1-overall-thailand-drill.jpg" alt="BU sales dashboards"></a><br><b><a href="case-studies/sales-dashboards.md">BU sales dashboards</a></b><br>Where the month stands, what should close today and which leads need a follow-up, from country down to seller.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/command-views.md"><img src="assets/cards/bu1-view-manager.jpg" alt="Role-based sales views"></a><br><b><a href="case-studies/command-views.md">Role-based sales views</a></b><br>One screen per role, from "will my team hit target" to "which customer should I call first", plus tickets for where to step in.</td>
<td width="50%" valign="top"><a href="case-studies/weekly-review.md"><img src="assets/cards/review-commit-drill.jpg" alt="Weekly seller review tools"></a><br><b><a href="case-studies/weekly-review.md">Weekly seller review tools</a></b><br>The numbers prepared per seller, today's plan, sales hygiene and a structured audit of recorded calls.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/productivity-view.md"><img src="assets/cards/bu2-view-tiles-tip.jpg" alt="Productivity view"></a><br><b><a href="case-studies/productivity-view.md">Productivity view</a></b><br>How fast each seller answers customers, who is left waiting, and where the working day goes.</td>
<td width="50%" valign="top"><a href="case-studies/lead-allocation.md"><img src="assets/cards/lead-allocation-funnel.jpg" alt="Lead allocation"></a><br><b><a href="case-studies/lead-allocation.md">Lead allocation</a></b><br>Where every new lead went, day by day, against what each destination asked for.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/channel-adoption.md"><img src="assets/cards/adoption-doubletick-gap.jpg" alt="Calling and WhatsApp rollout"></a><br><b><a href="case-studies/channel-adoption.md">Calling and WhatsApp rollout</a></b><br>Whether calls go through the dialer and chats through WhatsApp Business, down to the person holding the gap.</td>
<td width="50%" valign="top"><a href="case-studies/supply-dashboard.md"><img src="assets/cards/supply-hotels-sold-channel.jpg" alt="Supply dashboard"></a><br><b><a href="case-studies/supply-dashboard.md">Supply dashboard</a></b><br>Which hotels and activities we quote, sell and buy, through whom, at what margin, and how guests rated them.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/nps-intelligence.md"><img src="assets/cards/nps-pulse-weekly.jpg" alt="NPS intelligence"></a><br><b><a href="case-studies/nps-intelligence.md">NPS intelligence</a></b><br>Every post-trip comment turned into a reason, an owner and the hotel or activity it is really about.</td>
<td width="50%" valign="top"><a href="case-studies/hotels-view.md"><img src="assets/cards/hotels-view-overview.jpg" alt="Hotels view"></a><br><b><a href="case-studies/hotels-view.md">Hotels view</a></b><br>Do sellers put our preferred hotels in the first itinerary, and do those hotels survive to the sale?</td>
</tr>
</table>

## Product, planning, research and how the work runs

<table>
<tr>
<td width="50%" valign="top"><b><a href="case-studies/sales-operations.md">Sales operations: pre-sales, training and SOPs</a></b><br>The operating side of sales: a pre-sales function built from scratch, a training programme, and the SOPs and metrics team leads and sellers work to.</td>
<td width="50%" valign="top"><b><a href="case-studies/sales-incentives.md">Monthly sales incentives</a></b><br>Incentive workbooks for three business units, filled from the same numbers as the dashboards and reconciled to payroll.</td>
<td width="50%" valign="top"><a href="case-studies/planning-and-reviews.md"><img src="assets/cards/diagram-planning.jpg" alt="Planning and monthly reviews"></a><br><b><a href="case-studies/planning-and-reviews.md">Planning and monthly reviews</a></b><br>An annual plan model leaders can argue with, and a review deck that rebuilds itself without overwriting edits.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="case-studies/research.md"><img src="assets/cards/diagram-research.jpg" alt="Research studies"></a><br><b><a href="case-studies/research.md">Research studies</a></b><br>Sales time, calling, leads and lost reasons, rebuilt from system records and challenged before anyone saw a slide.</td>
<td width="50%" valign="top"><a href="case-studies/analytics-operations.md"><img src="assets/cards/diagram-operations-loop.jpg" alt="Running the analytics function"></a><br><b><a href="case-studies/analytics-operations.md">Running the analytics function</a></b><br>Intake, priorities, monthly rollovers, access, deploys and a knowledge base of traps: the program-management side.</td>
</tr>
</table>

## How it fits together

![How the pieces fit together: data sources, engines that hold one set of definitions, the products built on them and the people who use them](assets/screens/diagram-system-map.jpg)

## What runs through all of it

- **One definition per number.** A booking, a reply, a working minute or a hotel's tier on a given date means the same thing on every screen, and the definition is written next to the number.
- **Numbers proven before they ship.** Each product was reconciled against the source the business already trusted (finance views, the CRM, the dialer, the hotel catalogue), deal by deal until every gap had a reason.
- **Built around the person who decides.** Founders get the month and the plan. A team lead gets the seller who needs help today. A contracting manager gets the hotel to call next.
- **Run, not just shipped.** Monthly rollovers, rosters, access, fixes and adoption are part of the job, and the case studies say what broke and what I changed.
- **Honest analysis.** Controls and out-of-sample checks, AI reading calibrated on a hand-checked sample, and no precise sizing on small bases.

## Stack

SQL on Postgres, BigQuery and MongoDB · Python (pandas, numpy) · HTML, CSS and JavaScript · installable web apps · Vercel serverless functions and cron · Neon Postgres and Vercel Blob · Google Sheets and Slides APIs · Gemini for reading text · MCP servers and Claude · DoubleTick (WhatsApp Business), Ozonetel, Freshworks CRM and Trailix integrations.

## Contact

[LinkedIn](https://www.linkedin.com/in/agnidh-ghosh-a439551b7/) · [Email](mailto:agnidh@gmail.com)

Published with the company's permission. No credentials, customer records, employee records or real company figures are included.
