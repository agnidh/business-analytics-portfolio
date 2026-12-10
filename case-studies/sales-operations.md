# Sales operations

The operating side of my work, away from the dashboards: training new sellers, piloting new trip offerings by selling them ourselves, keeping the catalogue sellers quote from correct, building and managing a pre-sales calling team until AI calling took over the first call, and the working rules team leads and sellers follow.

`Status: growth vertical, reporting to the CEO, April to November 2025; sales operations, reporting to the CBO, since December 2025` · `Users: sellers, team leads, managers, business heads, the training and quality team, supply, operations` · `Stack: Google Docs, Sheets and Forms; team chat groups; the in-house itinerary builder and CRM; Freshworks CRM; Loom; an LLM prompt for catalogue copy; SQL for lead lists`

![The operating side of sales: training, pilots, the catalogue, pre-sales and AI calling, and the working rules.](../assets/screens/diagram-sales-ops.jpg)
*Diagram of how it works.*

## The problem

The company sells couples' holidays through its own sales team, and every sale leans on things no dashboard shows. The seller has to know the destination. The catalogue of hotels, activities and transfers has to carry the right price and inclusions. And someone has to decide what happens when a couple goes quiet.

When I joined the founder's office in April 2025, in the growth vertical reporting to the CEO, much of this ran on habit. New sellers learned mostly on the floor. The catalogue was one spreadsheet per destination, changed on requests that arrived over chat and email. Maldives was the hardest case: almost every trip is a single resort stay bought through a DMC, offers change often, and a stale row turns straight into a wrong quote.

In December 2025 I moved to revenue and partnerships under the CBO, to set up the sales execution layer. Leads closed as lost were rarely called again. Team leads changed sellers' daily lead counts over direct messages, often after allocation had run. And the company was building its own CRM, so someone from sales had to test each build against how sellers actually work.

## The design idea: do the work, then write the rule

Most of these rules came from doing the job first. I sat in on customer calls to shape the training, sold new offerings to real leads before handing them to sales, ran the catalogue myself before handing it over, and managed the pre-sales callers day to day. Each rule then fixes what must happen and who checks it, and leaves the how to the people doing the work.

## What it does

### Train new sellers

- **Modules and a classroom plan**: destination modules, a day-by-day plan per batch, quizzes and a review of how competitors sell, rewritten after watching sessions run.
- **A checklist, not a script**: the training sets out what a call must cover and audits that, not the order or the words.
- **Batch delivery** with a sales trainer: classroom days, mock calls with feedback, a founder's address and on-the-job tracking once a batch is on the floor.
- **Joiners onto the floor** (since August 2026): each batch goes onto the rosters and dashboards with team leads, sign-ins and targets; an early-month batch gets a partial target, by a rule agreed with the business heads.
- **Video library** (September 2026): short videos on the new CRM, the Ozonetel dialer and DoubleTick, chaptered by workflow.

### Pilot new offerings by selling them

- **Pick, price, sell**: a small growth team I managed picked offerings that might sell, such as an overnight stop in Hoi An on Vietnam trips and Lombok as an add-on to Bali. Supply added them, we priced them, and we sold them ourselves to real leads.
- **Read the pilot from bookings**: for Hoi An I went through the booked itineraries and talked to the sellers who sold it, to see whether the stop helped close the sale or only rode along. An offering that held up went to sales with a handover sheet and an immersion session.
- **What selling taught us**, for product, marketing and supply: couples were more sensitive to price than to product, sellers often couldn't see the ad a couple had clicked, and couples rarely read past the first pages of the itinerary PDF.
- **Sales and marketing handshake** (July 2025): for each live ad, sellers get the ad, its text and a ready "shell" itinerary, so the first plan a couple sees matches the ad that brought them in.

### Keep the catalogue right

- **One request flow**: sales and operations raise changes through forms. The editor drafts the description and inclusions with a shared LLM prompt, edits them by hand, sets cost and markup, updates the itinerary builder and tells the seller the item's exact title.
- **One editor, one checker**: after a dispute over prices changed in the sheet, only the catalogue team edits; supply checks and comments.
- **The copy couples see**: descriptions and inclusions printed on every itinerary PDF, pitch one-pagers for sellers' desks, and the WhatsApp follow-ups for couples who stop replying, worked out with marketing.
- **Handover** (January 2026): to a dedicated catalogue hire, trained on live requests with a written recap after each session.

### Keep Maldives data current

- **Monthly contract refresh**: each month, through supply, the DMC's latest contract and offers for every resort we sell; I updated booking and stay windows, date-wise inclusions and terms.
- **Offers change dates, contracts change inclusions**: when the DMC sends only an offer, the dates change and the inclusions stay. Doubts go back to the DMC before the sheet changes.
- **Every row traceable**: each resort marked checked, pending or removed, with a link to the document behind it, and every update checked by supply.
- **Live price gaps** (April 2026): when the DMC's portal priced above our builder, the rule was to quote the portal price, and I took test cases to tech.

### Build pre-sales, then hand it to AI calling

- **The team I managed**: five pre-sales callers, run day to day: shifts, scripts, call audits, hiring and the hand-back to sellers. Their voice data went into the AI pre-sales bot that later took over first calls.
- **Calling lost leads** (December 2025): a script and process for calling back leads sales had closed as lost, and call audits with written feedback lead by lead (a price promised outside policy, a budget never confirmed). Interested couples went back to a seller.
- **Complaints through QA**: callers raised why couples had dropped off to me and QA, never to the seller, and QA validated each case before the seller's manager saw it. When fewer handed-back leads booked, I had QA review a random sample before changing anything.
- **Move to AI calling** (May to June 2026): an AI voice bot took over the first call on new leads, and the pre-sales team moved to operations, into fulfilment.

### Set the rules and test the builds

- **Lead counts and seller status** (June 2026): one shared sheet and one group, no direct messages, the day's status in before the first allocation run; team leads ask for on and off, managers for lead counts. This later became the [Seller Config](seller-config.md) tool.
- **Scorecard and hygiene** (June 2026): a business head drafted the measures each seller and team lead is judged on, and I built a simpler dashboard mock-up around them. The weekly overdue and stuck-lead checks live in the [weekly review tools](weekly-review.md).
- **Builds tested for sales**: tech's dialer page against its approved mockup, with the gaps listed in order of harm; fixes from the new CRM's seller training (see [the CRM case study](crm-product.md)); the Ozonetel and DoubleTick rollout ([Dialer and WhatsApp API platform rollout](channel-adoption.md)); and itinerary builder issues, each raised to tech with test cases.

## How it works

- **Where it lives.** Docs for training, Sheets for the catalogue and trackers, Forms for requests, SQL for lead lists.
- **Who does what in the catalogue.** Sales and operations raise requests, the catalogue editor makes the change, supply checks it, and tech owns the itinerary builder that reads it.
- **What a pre-sales call is for.** Find out whether the couple still wants the trip, why they dropped off, and when they can talk to a seller.
- **How a complaint is checked.** Against the CRM's own record of stages, calls and the lost reason. In one case a lead moved to customisation the same day with no call, had no logged contact for weeks, then closed as "customer stopped responding" after one short call. The record did not support the reason, and the case went to the manager with the timeline.
- **New joiners.** The training and quality manager, the business heads and I agree team leads, destinations and targets before each batch's first day on the floor.

## Hard parts

- **A script that fights the seller.** The first instinct was one script for everyone. Sitting in on calls showed that experienced sellers won couples in quite different ways, and no single style suited every seller or couple. An audited checklist lets them keep their style while the business still knows every couple heard the essentials.
- **A catalogue with many writers.** Sales, operations and supply could all change the sheets, so prices drifted from what suppliers charged; once a sheet was restored to an older version and the history behind a price disappeared. I separated the roles, put requests through forms so each change has a record, and for Maldives linked every row to its source document.
- **Pre-sales without a blame channel.** Calling lost couples surfaces sellers' mistakes, and early on a caller checked complaints with sellers directly. That puts a caller in a dispute with a colleague and makes sellers wary of the whole team. I routed every complaint through me and QA and sent it to the manager only when the CRM record supported it.
- **Handing work over without losing it.** The catalogue flow lived largely in my head, so I handed it over by working live requests side by side until I was no longer correcting anything. Pre-sales was handed over twice: the first call to an AI voice bot, the people to fulfilment.
- **Rules people route around.** Lead-count changes arrived as direct messages, often after allocation, and nobody could reconstruct who had asked for what. One channel, a cut-off and a clear split between team leads and managers made every change traceable.

## How it evolved

- **April to July 2025**: joined the founder's office in the growth vertical, under the CEO; training modules, a classroom plan and quizzes; the sales and marketing handshake.
- **August to November 2025**: Hoi An and Lombok pilots, and Hoi An handed to sales; the catalogue moved to the growth team; Maldives kept current from DMC documents, monthly from November; an internal award, Rising Star, in September.
- **December 2025 to April 2026**: moved to revenue and partnerships under the CBO; every Maldives resort rechecked with source links; pre-sales calling on lost leads, then hiring and complaints routed through QA; the catalogue handed to a dedicated role.
- **May to June 2026**: the AI voice bot started first calls on new leads, and the pre-sales team moved to operations; the lead-count process and the scorecard.
- **August to December 2026**: the dialer page reviewed against its mockup; the Ozonetel and DoubleTick pilot; the new CRM's training fixes and the video library; each joining batch onto the floor.

## My role

In the growth vertical I wrote and ran the sales training with a sales trainer, managed a small team that piloted new offerings by selling them, ran the catalogue until I handed it over, and kept the Maldives data current with the DMC and supply. Since December 2025, under the CBO, I set up pre-sales and managed its five callers until the first call moved to AI and the team moved to fulfilment, wrote the working rules for team leads and sellers, and tested tech's and vendors' builds on behalf of sales before they reached the floor.
