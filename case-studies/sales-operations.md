# Sales operations

The operating side of my work at a couples-travel startup, away from the dashboards: how new sellers are trained, how new trip offerings were piloted, how the catalogue sellers build itineraries from is kept correct, how a pre-sales calling team was set up and later handed over to AI calling, and the working rules team leads and sellers follow.

`Status: growth vertical, reporting to the CEO, April to November 2025; sales operations, reporting to the CBO, since December 2025` · `Users: sellers, team leads, managers, business heads, the training and quality team, supply, operations` · `Stack: Google Docs, Sheets and Forms; team chat groups; the in-house itinerary builder and CRM; Freshworks CRM; Loom; an LLM prompt for catalogue copy; SQL for lead lists`

![The operating side of sales: training, pilots, the catalogue, pre-sales and AI calling, and the working rules.](../assets/screens/diagram-sales-ops.jpg)
*Diagram of how it works.*

## The problem

The company sells couples' holidays through its own sales team. A couple fills in a form on an ad, a seller calls them, builds an itinerary in the company's itinerary builder, revises it with them and closes the sale. Every step leans on things no dashboard shows. The seller has to know the destination. The catalogue of hotels, activities and transfers has to carry the right price and the right inclusions. And someone has to decide what happens when a couple goes quiet.

When I joined the founder's office in April 2025, in the growth vertical reporting to the CEO, much of this ran on habit. New sellers learned mostly on the floor. The catalogue was one spreadsheet per destination, and requests to add or change an item came in over chat and email from both sales and operations. (The team calls each bookable item an SKU: one room type, one tour, one transfer.) Maldives was the hardest case. Almost every Maldives trip is a single resort stay bought through a destination management company (DMC), resort offers and inclusions change often, and a stale row turns straight into a wrong quote.

In December 2025 I moved to revenue and partnerships under the CBO, to set up the sales execution layer. The questions changed. Leads closed as lost were rarely called again, so nobody knew how many of those couples still wanted a trip, or why they had dropped off. Team leads and managers changed sellers' daily lead counts over direct messages, often after the day's allocation had run. And the company was building its own CRM and moving calls and chats onto company tools, so someone from sales had to test each build against how sellers actually work before it reached the floor.

This case study covers that operational work. The dashboards and studies that measure it are written up separately.

## What it does

### Train new sellers

- **Modules and a classroom plan**: destination modules (geography, hotels, activities, transfers, how an itinerary fits together), a day-by-day plan for each joining batch, destination quizzes and a review of how competitors sell. I first shared them with the sales head in June 2025 and rewrote them after watching the sessions run.
- **A checklist, not a script**: I sat in on customer calls and found that experienced sellers sold in quite different ways, and no single style worked for every seller or every couple. A fixed script would have taken away what the good ones did well. So the training sets out what a call must cover, and audits whether it was covered, not the order or the words.
- **Visual material**: a map of each destination and printable pitch one-pagers, so a seller can place a couple's route at a glance and keep the pitch in front of them.
- **Batch delivery**: with a sales trainer, each batch gets classroom days, mock calls with feedback, a founder's address and on-the-job tracking after it moves to the floor. I also tried small things for engagement, such as serving a destination's food on the day of its training. I can't separate the effect of those from everything else that changed.
- **New joiners onto the floor** (since August 2026): for each batch the training and quality manager sends the destination split, the business heads name a team lead per joiner, and I put the joiners on the rosters and dashboards with sign-ins and targets. A rule agreed with the business heads in late August 2026 gives a batch that joins early in the month a partial target from the month it reaches the floor, so both monthly batches start on the same footing.
- **Video library for new tools** (September 2026): short videos on the new CRM, the Ozonetel dialer and DoubleTick, each cut into chapters by workflow, so a trainer or seller can jump to the one step they need.

### Pilot new offerings

- **Destination add-ons**: a small growth team, which I managed, picked offerings that might sell, such as an overnight stop in Hoi An on Vietnam trips and Lombok as an add-on to Bali. We had supply add the activities, transfers and hotels, priced them, and sold them ourselves to real leads.
- **Reading a pilot from bookings**: for Hoi An I went through which booked itineraries included it and talked to the sellers who sold it. The question was whether the stop helped close the sale or only rode along with a neighbouring tour.
- **Cheaper versions and other sources**: when an activity was priced too high for sellers to push, we asked supply for a lighter version or a different source, such as an online activity marketplace when it beat the DMC's rate.
- **Handover to sales**: an offering that held up went to the sales teams with a handover sheet and a sales immersion session.
- **Learnings from selling**: selling ourselves gave a list for product, marketing and supply. Couples were more sensitive to price than to product. Sellers often could not see the ad a couple had clicked. Couples rarely read past the first pages of the itinerary PDF. The flight module needed rework, and some suggestions in the PDF pointed to the wrong place.
- **Sales and marketing handshake** (July 2025): for each live ad, sellers get the ad itself, its text (price, places, activities) and a ready "shell" itinerary they can copy, so the first itinerary a couple sees matches the ad that brought them in.

### Keep the catalogue right

- **SKU request flow**: sales and operations each raise additions and changes through their own form. The catalogue editor checks the request against the form (cost, supplier, details), drafts the description and inclusions with a shared LLM prompt and edits them by hand, fills in cost and markup, updates the itinerary builder, tells the seller the item's exact title on the group and marks the request resolved. Supply checks the entry afterwards.
- **One editor, one checker**: after a dispute over prices that had changed in the sheet, supply asked that only the catalogue team edit the sheets. Supply stays on as the checker and comments on rows.
- **Hotel catalogue**: a hotel sheet built from scraped listings mapped to our own hotel list, recommended hotels marked by agreed criteria, and contracted hotels with date-wise prices that flow into the itinerary builder.
- **Handover** (January 2026): when a dedicated catalogue role was hired, I trained them on live requests, sending a written recap after each session, until they were resolving requests without corrections from me.

### Keep Maldives data current

- **Monthly contract refresh**: each month we asked the DMC, through supply, for the latest contract and offers for every resort we sell, and I updated booking windows, stay windows, date-wise inclusions and terms.
- **Supply check**: supply checks every update and comments in the sheet. Doubts go back to the DMC and are cleared on a common group, then the sheet is corrected.
- **Offer-only documents**: when the DMC sends only an offer, the dates change and the earlier inclusions stay. If inclusions have changed, we ask for the full contract before touching them.
- **Source and status per resort**: a status column marks each resort as checked, pending a DMC reply or removed, with a link to the contract or offer behind the row, so anyone can trace a quote back to its document.
- **Live price gaps** (April 2026): the DMC's booking portal sometimes showed a higher price than our itinerary builder. The working rule is to quote the higher portal price. I took test cases to tech so the builder could be corrected.

### Write the copy couples see

- **Descriptions and inclusions**: written for each catalogue item with the shared prompt, edited by hand, and printed on the couple's itinerary PDF.
- **Short copy for common items**: walking tours, shopping stops and early check-in, which turn up in many itineraries.
- **Pitch material**: pitch scripts and one-pagers for sellers' desks.
- **WhatsApp follow-ups** (September 2026): the messages that go to couples who stop replying, worked out with the marketing team.

### Build pre-sales, then hand it to AI calling

- **Script and process** (December 2025): a pre-sales script and process for calling back leads that sales had closed as lost.
- **Which leads to call**: lost leads pulled from the CRM by how they were lost. The first lists were leads closed automatically after a run of unanswered calls, and leads lost after an itinerary had been sent.
- **Back to sales**: when a caller found a couple still interested, they logged it in their own tracker and handed the lead back to a seller. I followed up with the seller from the tracker.
- **Quality**: fixed shift hours, call audits with written feedback lead by lead (a price promised outside policy, a hotel category we don't sell, a budget never confirmed), and hiring for the team in March 2026.
- **Customer complaints**: couples often told a pre-sales caller why they had dropped off. Callers raised these to me and the QA team, never to the seller directly. QA validated each case before it reached the seller's manager.
- **Checking the pilot itself**: when fewer of the handed-back leads were booking, I asked QA to review a random sample (was the couple really interested when handed over, did the seller follow up, and if so why no booking) before changing anything.
- **Move to AI calling** (May to June 2026): an AI voice bot began making the first call on new leads, asking the destination, who is travelling and a good time for a seller to call back. The pre-sales team moved to operations, into fulfilment, in June 2026. Separate bots now call lost leads and make payment-reminder calls.

### Set rules for team leads and sellers

- **Lead counts and seller status** (June 2026): one shared sheet and one group for changing a seller's daily lead count or switching a seller on or off, and no direct messages. The day's status has to arrive before the first allocation run. Team leads may ask for on and off changes; lead-count changes come from managers. This later became the [Seller Config](seller-config.md) tool.
- **Seller and team-lead scorecard** (June 2026): a business head drafted the measures each seller and team lead is judged on, and I built a simpler dashboard mock-up around them.
- **One route for complaints**: every customer complaint, from pre-sales or anywhere else, is checked against the CRM's own history before it goes to the manager.
- **Weekly hygiene**: the overdue-task and stuck-lead checks team leads run each week live in the [weekly review tools](weekly-review.md).

### Run pilots with product, tech and vendors

- **Dialer page in the itinerary builder** (August 2026): I tested tech's build against the approved mockup and listed the gaps in order of harm. Logging a call should move the lead's stage. Notes and past calls should sit next to the task. The list should be a queue sorted by urgency (overdue, due now, soon) rather than a flat table. And the columns should be the ones a seller acts on, not a manager's report. I offered to work live leads on it myself before it went to the team.
- **New CRM** (September 2026): fixes from the seller training sessions, such as allowing a stage change without a call when a remark is given, putting Hot Potential before Sales Commitment, and showing due and overdue tasks. The rest is in [the CRM case study](crm-product.md).
- **Cloud dialer and WhatsApp Business** (August and September 2026): the Ozonetel and DoubleTick pilot and roll-out, written up in [Dialer and WhatsApp API platform rollout](channel-adoption.md).
- **Itinerary builder issues**: wrong hotel links in the PDF, flight fares that jumped when the itinerary was created, and the Maldives price gap, each raised to tech with test cases.

## How it works

- **Where it lives.** Training modules, scripts and process notes in Google Docs. The catalogue, trackers and request logs in Google Sheets. Requests through Google Forms and team groups. Training videos in Loom. Lead lists come from the CRM (Freshworks until September 2026, the in-house CRM after it) with SQL.
- **Who does what in the catalogue.** Sales and operations raise requests. The catalogue editor (the growth team until January 2026, then a dedicated role) makes the change. Supply checks it. Tech owns the itinerary builder that reads the catalogue.
- **Maldives cadence.** Contracts and offers refreshed every month and whenever the DMC sends a new offer. Every change is checked by supply and carries a link to its source document.
- **What a pre-sales call is for.** Find out whether the couple still wants the trip, why they dropped off, and when they can talk to a seller. Interested couples go back to a seller. Complaints go to QA, not to the seller.
- **How a complaint is checked.** Against the CRM's own record: when the itinerary was sent, each stage change, each logged call and its length, and the lost reason. In one case a lead had moved from itinerary sent to customisation on the same day with no call, then had no logged contact for weeks before a short call and a "customer stopped responding" close. The record did not support that reason, and the case went to the manager with the timeline.
- **New joiners.** Joining batches move to the floor on a fixed cycle. At each move the training and quality manager, the business heads and I agree team leads, destinations and targets before the joiners' first day on the floor.

## Hard parts

- **A script that fights the seller.** The first instinct was a standard script for everyone. Many sellers already had years of selling behind them, and they won couples in different ways. I moved the training to a checklist of what a call must cover, with audits against the checklist. Sellers keep their own style, and the business still knows every couple heard the essentials.
- **A catalogue with many writers.** Sales, operations and supply could all change the sheets, so prices drifted from what suppliers charged. Once, the sheet was restored to an older version and the history behind a price disappeared. I separated the roles (one team edits, supply checks), put requests through forms so each change has a record, and for Maldives linked every row to the document it came from.
- **Supplier documents that don't say everything.** The DMC often sends an offer without the contract, and booking windows and stay windows differ, so a resort can look available on dates it isn't. The rule became: offers change dates, only contracts change inclusions, and anything unclear goes back to the DMC before the sheet changes. When the DMC's portal priced above our builder, the rule was to quote the portal price until tech fixed the builder.
- **Pre-sales without a blame channel.** Calling lost couples surfaces sellers' mistakes, and early on a caller started checking complaints with sellers directly. That puts a caller in a dispute with a colleague and makes sellers wary of the whole team. I routed every complaint through me and QA, validated it against the CRM record, and sent it to the manager only when the record supported it. The same discipline applied to the pilot's own numbers: when results dipped, QA reviewed a sample of leads before anyone drew a conclusion.
- **Handing work over without losing it.** The catalogue flow lived largely in my head. I handed it over by working live requests side by side, with a written recap after each session, until I was no longer correcting anything. Pre-sales was handed over twice: the first call on new leads went to an AI voice bot, and the people moved to fulfilment.
- **Rules people route around.** Lead-count changes arrived as direct messages, often after the day's leads were already allocated, and nobody could reconstruct who had asked for what. One channel, a cut-off before the first allocation run, and a clear split between what team leads and managers may ask for made the changes traceable. Later the same rules went into a tool.

## How it evolved

- **April 2025**: joined the founder's office in the growth vertical, reporting to the CEO. Destination training sessions with a DMC.
- **June 2025**: training modules, a classroom plan and destination quizzes shared with the sales head; interviews for a training manager.
- **July 2025**: modules rewritten after watching sessions; pitch one-pagers and a destination map; process videos; the sales and marketing handshake agreed with the CEO; a first list of learnings from selling ourselves.
- **August 2025**: Hoi An and Lombok pilots, with supply adding their activities, transfers and hotels; a sales trainer joined and the training process was reworked.
- **September 2025**: the catalogue moved from supply to the growth team; the first Maldives update from DMC documents, with supply checking; a joining batch trained end to end with mock calls; Hoi An handed to the sales teams. I received an internal award, Rising Star.
- **October 2025**: Hoi An sales immersion; on-the-job tracking for a joining batch.
- **November 2025**: monthly Maldives contract refresh and the offer-only rule; a catalogue price dispute, after which supply asked that only one team edit the sheets.
- **December 2025**: every Maldives resort rechecked against its contract, with source links; moved to revenue and partnerships under the CBO; pre-sales script and process written, and pre-sales calling began on lost leads.
- **January 2026**: catalogue handed to a dedicated role.
- **February 2026**: pre-sales callers began reporting why couples had dropped off; an AI voice-calling vendor approached us about scaling pre-sales.
- **March 2026**: pre-sales hiring; complaints routed through QA; lost-lead lists split by how the lead was lost; a QA review of a sample of handed-back leads.
- **April 2026**: the Maldives portal price gap and the flight fare jump raised with tech.
- **May 2026**: pre-sales call audits with written feedback; the AI voice bot started making first calls on new leads.
- **June 2026**: the pre-sales team moved to operations; the lead-count and seller-status process; the seller and team-lead scorecard with a business head.
- **August 2026**: the dialer page reviewed against its mockup; the joiner target rule agreed late in the month; the Ozonetel and DoubleTick pilot.
- **September 2026**: fixes from the new CRM's seller training; the video library; WhatsApp follow-up copy with marketing. SKU requests now arrive as tickets inside the itinerary builder.
- **October to December 2026**: each joining batch moved onto the floor with team leads, sign-ins and targets in place.

## My role

In the growth vertical I wrote and ran the sales training with a sales trainer, managed a small team that picked, priced and sold new offerings as pilots, ran the catalogue and its request flow until I handed it over, and kept the Maldives resort data current with the DMC and supply. Since December 2025, under the CBO, I set up pre-sales and managed its team until the first call moved to AI and the team moved to fulfilment, wrote the working rules for team leads and sellers, and tested tech's and vendors' builds on behalf of sales before they reached the floor.
