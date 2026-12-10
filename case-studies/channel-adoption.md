# Dialer and WhatsApp API platform rollout

The move of the whole sales team onto a company cloud dialer (Ozonetel) and the WhatsApp Business API platform (DoubleTick): dialer agents and WhatsApp accounts built from the roster through the vendors' APIs, missed-call routing and caller ID, and an adoption dashboard that shows, from the whole company down to one seller, whether the switch really happened.

`Status: Adoption dashboard live since September 2026 (two-destination pilot from August 2026) · missed-call fallback designed, on hold` · `Users: CBO, business heads, managers, team leads` · `Stack: Python on Vercel, Postgres (CRM, dialer and WhatsApp mirrors), Neon snapshot store, Ozonetel exports and API, DoubleTick API`

![Inside one team: who holds the leads still handled on personal WhatsApp, each person's share of the gap and their own adoption.](../assets/screens/adoption-doubletick-gap.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Sellers used to call couples from their own phones (logged by Callyzer, a call-tracking app) and chat with them on personal WhatsApp. The company moved sales calling to one central number on Ozonetel, a cloud dialer that records every call, and customer chats to DoubleTick, a WhatsApp Business tool on one company number. Maldives and New Zealand went first in August 2026; every other team followed in September 2026. The old outgoing channels were to be switched off at the end of that month.

Leadership needed to know, every day, whether teams had really switched, and where the gap sat: which destination, which team lead, which seller. No single system could say. The CRM records that a call task was closed, not which phone made the call. The dialer knows its own calls, Callyzer knows personal calls, DoubleTick knows its messages, and none of them knows the team structure.

There were steps before measurement, too. The dialer's agent and phone lists were far behind the roster: many sellers had no agent at all, some numbers belonged to phones nobody used any more, and the vendor's bulk import could not set everything its screens could. Almost the whole sales team also needed DoubleTick accounts with the right role, the right reporting manager and a calling licence. Doing either by hand in the vendor's screens would have taken days and produced mistakes.

Once calls ran through one company number, new questions came from the floor. What happens to a customer's call when the seller misses it? Why does the sales number show as unknown or spam on some customers' phones? And why do one seller's dials keep failing while everyone else's connect?

## What it does

### Set up the dialer (Ozonetel)

- **Agents and phones from the roster**: the dialer's agent list and phone list rebuilt from the month's roster, with non-sales agents and the two pilot destinations carried over untouched. Where the dialer had no number for a seller, it came from their call-logger records, taking the most recently used number rather than the most used one (the most used can be a phone they have since stopped using). A change log and a flags sheet went to the business before anything was uploaded.
- **Never deactivate on roster absence**: people missing from the roster looked like leavers, but the dialer's own log showed most of them calling right up to the day before; they were new joiners. The rule since: check the dialer log before deactivating anyone.
- **An independent check before upload**: a validator built from the output files and the roster alone, not from the generator's code, looks for lost agent IDs, duplicate agents, names or numbers, and numbers with no recent calls. It caught real defects that the first round of checks, which reused the generator, had missed.
- **Bulk-import files and login sheets**: the vendor's import templates are shaped differently from its exports, so they are generated from the finished files and can't disagree with them. Agent settings copy a live agent's configuration rather than the template's sample row, whose defaults were wrong. The import cannot set status, skills or deletions, so those go to the person doing the upload as a short list of portal steps. Each team got a reference sheet of logins and phones.
- **Phone moves through the API**: a tool that points sellers' dialer phone rows at new numbers (official phones to personal ones) through the dialer's phone API. It is a dry run by default, can be applied to one seller first, and writes a rollback file every time it applies a change. The order was agreed with the business: the business head confirms each number, the dialer mapping changes, the WhatsApp vendor moves the account, and a test call in a room comes before go-live.
- **Caller ID with the carriers**: how the sales number shows on a customer's phone. With one mobile carrier, the numbers were verified and a business display name set; with another, I coordinated the registration for whitelisting and business-name display, which leadership signed. A carrier's caller-display report and the call volume behind a carrier purchase order were both checked against our own dialer log before anyone relied on them.

### Route missed calls

- **Fallback flow**: today, when a seller misses a customer's call into the sales number, the dialer rings the same seller again. The proposed flow rings the seller, then their team lead, in turn, until the caller hangs up. Ring times come from the calls themselves: survival curves for how fast sellers pick up and how long callers stay on the line (so calls cut short still count fairly), and the team lead's extra load at each ring time. Ending on a recorded message was ruled out, because it would answer fewer calls than today. A short deck for the CBO and the business heads covers why, the flow and the ring times. Status: designed and on hold; not live.
- **Lockout detector**: when one seller's dials fail with a generic error, a query finds runs of failures in a row on the leg that rings the seller's own phone, next to every other seller's failure rate in the same window. If everyone else connects, the fault is that phone, not the platform or the network; once it was traced to the sales number being blocked on the seller's phone. I drafted the request to the vendor for a permanent fix (ring sellers from a number customers never see, or use a browser softphone) and an onboarding step (save the sales number as a contact and allow it in spam filters).
- **Missed-call coverage**: nearly every call reached the database mirror, but the missed inbound calls, a small subset stored under a different ID, often did not. The check had to be made on that subset, not on all calls. A live missed-calls tab read the dialer's API instead until the dashboard was rebuilt, and tech was asked for a webhook.

### Set up the WhatsApp accounts (DoubleTick provisioning)

- **Build plan and review workbook**: a script joins the month's roster with DoubleTick's member export, the Callyzer employee list and the dialer's agent list, and decides per person: create, already exists, or blocked (with the reason). It writes a plan file and an Excel workbook with Plan, Summary and Flags sheets for the business to review before anything is written.
- **Dry run, apply, verify**: the runner shows the plan without a key, writes only after the literal word APPLY, and logs every call. It runs in phases in hierarchy order: corrections, then team leads (so managers exist), then sellers under their team leads, then calling licences. Verify compares the live team with the plan, member by member.
- **Additions by default**: the business asked that existing accounts stay as they were, because operations use them. The runner refuses to create a phone number DoubleTick already has, and the few role and manager corrections the business did approve ran as their own named phase.
- **What stays manual**: DoubleTick's API cannot change a member's name, email or phone, buy more seats or issue the API key, so those land on the Flags sheet for someone to do in the vendor's screen.
- **Follow-on tools**: a batch adder for training batches (a CSV in, accounts under the named manager out) and a role-migration tool that moved every sales account to a new seller role by walking the reporting chain down from the sales heads, leaving owners and non-sales teams alone.

### See whether teams switched

- **Two tabs**: Ozonetel calls and DoubleTick chats.
- **Headline**: the adoption percentage for the current filters, a people block (how many active people used the channel at all, with a used / worked without it / no activity bar) and a daily bar chart with each day's adoption on the bar. For Today and Yesterday the people block comes first, because "who has started" matters more than volume in the first days.
- **Leads toggle**: New (allocated on or after the team's go-live date), All, or Old (live): leads allocated before go-live that are still open, the in-flight pipeline that also had to move. Old (live) adds a stage selector (New, Create Itinerary, Customization, Itinerary Sent, Hot Potential, Sales Commitment).
- **Conversations initiated**: from the call and message logs rather than tasks. Outbound dialer calls against Callyzer calls to the selected leads, by destination, team lead or person. On the DoubleTick tab, leads messaged and people messaging, split into called and messaged against called with no message.

### Find where the gap sits

- **Progressive disclosure**: the company level shows destinations. Choosing a manager adds their team leads. A destination shows its team leads and people. A team lead shows the gap panel and their people. The top view stays short.
- **Where the gap sits**: at team-lead level, the people who hold most of the non-adopted volume, each with their **share of the gap** and the **lift if fixed** (how much the team's adoption would rise if that person switched fully).
- **Share of gap and lift columns** on every destination, team-lead and person table.
- **Person tags**: "no Ozonetel login", "no message today · last used <date>", or "never" only when there has been no use since go-live. While the WhatsApp feed is running late, tags read "no message received yet" instead.

### Check the evidence

- **Lead-level drill-down** from any row: lead name first (deal ID underneath), the task, when it was closed, and the nearest Callyzer call. Download as CSV. The modal says "showing newest N of M" when a long list is capped; counts always come from the full aggregates.
- **Filters**: destination, manager, team lead and a typeable person box; Today, Yesterday, last seven days, month to date, since go-live, or a custom range; date basis by activity date or, for new leads, by lead created; an opt-in switch to include team leads' own work; Reset scope and Reset all.
- **Shareable views**: every filter lives in the page address, so a manager can send a link to exactly the view they mean.
- **Freshness**: a "data as of" badge that flags itself when the data is old, an Update data button, a go-live banner before the company-wide go-live, and a banner when the WhatsApp feed is running behind.
- **How this is measured**: a collapsed footer with scope, every definition, data sources, people working leads who are on no roster, and task owners the matcher could not resolve.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/adoption-ozonetel.jpg"><img src="../assets/screens/adoption-ozonetel.jpg" alt="Ozonetel adoption on new leads since go-live, who in the org has started using it, the daily trend and each destination's share of the gap."></a><br><sub>Ozonetel adoption on new leads since go-live, who in the org has started using it, the daily trend and each destination's share of the gap.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/adoption-drill.jpg"><img src="../assets/screens/adoption-drill.jpg" alt="The leads behind any number, with the task, lead name and deal ID, ready to download as a CSV and check one by one."></a><br><sub>The leads behind any number, with the task, lead name and deal ID, ready to download as a CSV and check one by one.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/adoption-doubletick.jpg"><img src="../assets/screens/adoption-doubletick.jpg" alt="The DoubleTick tab: leads that reached Itinerary Sent and whether the customer got a DoubleTick message, by destination with share of gap and lift if fixed."></a><br><sub>The DoubleTick tab: leads that reached Itinerary Sent and whether the customer got a DoubleTick message, by destination with share of gap and lift if fixed.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-adoption.jpg"><img src="../assets/screens/diagram-adoption.jpg" alt="How adoption is measured, from a single call task to the person holding the gap"></a><br><sub>How adoption is measured, from a single call task to the person holding the gap</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Data.** Postgres mirrors of the CRM task log, lead master and stage log, the dialer's call logs, the Callyzer webhook feed and the DoubleTick webhook events. A roster file per month carries each person's identities and hierarchy.
- **Refresh.** The snapshot rebuilds every half hour from morning to late evening and on Update data, and is stored in our own Neon database so a page load serves it in seconds. Lead-level rows stay on the server and load only when someone opens a drill.
- **Access.** Shared within the sales organisation, from the CBO to team leads, the people who coach those sellers.
- **How a dial works.** Every manual dial first rings the seller's own mobile from the sales number, then dials the customer. That is why a seller's phone that blocks the sales number locks the seller out, and why a carrier's counts for the sales number can include calls to our own staff.
- **Monthly dialer upkeep.** Each month the agent list is checked against the roster and the dialer's own call log, joiners get agents and phones, and the identity map the dashboard uses is rebuilt.
- **Ozonetel unit.** A completed call task by a roster person (tasks the voice bot closed are left out). It counts as *Ozonetel used* if a dialer call to that lead's phone or deal exists within three hours either side of the task being closed (any agent: the customer join decides, not the agent handle). Otherwise it counts as *Callyzer* if there is a personal-phone call, and otherwise as *marked without any call*. **Adoption = Ozonetel calls ÷ (Ozonetel + Callyzer)**: tasks marked done with no call are shown separately and kept out of the percentage.
- **DoubleTick unit.** A lead that reached Itinerary Sent, credited to the person who moved it there. It counts when the business sent at least one DoubleTick message to that customer's number on or after allocation. Customer-only chats and automated bot messages do not count.
- **Go-live per destination.** Maldives and New Zealand in August 2026, every other destination in September 2026. Leads allocated before a team's go-live are kept as the baseline, never discarded. The staggered dates later served as a control group in the [connectivity study](research.md).
- **People counts.** Denominator: people who closed a call task or used either channel in the window. Numerator: at least one call on the dialer, or one message from their own DoubleTick number. Identical on both tabs and independent of the Leads toggle. Windows default to activity date, so "Yesterday" stops changing once the day ends.

## Hard parts

- **Knowing who someone is.** Each person carries four identities: CRM names, CRM IDs (in two ID systems the CRM has used), a dialer login and a WhatsApp phone. A single stray task under someone else's ID is reassignment residue, not identity, so an ID attaches only where the pairing has real volume. Namesakes are pinned by ID, login and phone. When dialer logins moved to a new email domain, active sellers looked like non-adopters. Each month's agent list is now built from the call logs, not from a stale export.
- **Deciding what "adopted" means.** Early versions counted any chat event and every closed task. A customer writing in is not the seller using the tool, and a task marked done with no call is a discipline problem, not a channel choice. Both rules were tightened within the first days, and the footer says exactly what counts.
- **A people count that holds still.** The "how many people used it" number changed definition several times in the first two days as we found edge cases: calls only to old leads, non-calling team leads, a window that kept growing after midnight. I agreed a final rule with the business, recorded the superseded rules for the audit trail, and from then on quoted only the dashboard's own Yesterday button in emails.
- **Timestamps and a late feed.** The WhatsApp mirror stores IST wall-clock time without a zone. I had treated it as UTC, which pushed every evening message onto the next day. The feed also ran late at times. Send times now come from the message's status stamp, late leads are marked in the drill, and a banner explains the delay.
- **Vendor tools keyed on phones and names.** DoubleTick identifies every member by phone, not by name or email. Name matching mapped one seller onto a departed namesake's account. The dialer and DoubleTick also held different numbers for the same person. The provisioning plan matches on phone, pins namesakes by hand, prefers an existing DoubleTick account's number, and takes the newest Callyzer export by file date rather than the first file found. The dialer has the opposite trap: it links a phone row to its agent by an exact match on the display name, not the agent ID. A name written with an underscore in one file and a space in the other silently broke the link for many people, and rewriting the ID column to follow an email change would have created duplicate agents while leaving the old ones live. Now one display name per person goes into both files, the ID column is never rewritten, and every build checks that each phone row has its agent.
- **Fast queries on a shared mirror.** Looking up a long list of IDs with an "any of this array" filter sometimes made the database scan row by row, and a lookup that took seconds took over a minute. Joining against the unnested list fixed it reliably.

## How it evolved

- **August 2026**: a pilot board for Maldives and New Zealand when they went live; moved onto the Postgres mirror when BigQuery was reported shut. The sales numbers verified with one carrier and a business display name set. A live missed-calls tab read from the dialer's API, after a check showed missed inbound calls dropping out of the mirror.
- **September 2026**: the dialer's agent and phone lists rebuilt from the roster ahead of the company-wide go-live, with bulk-import files, an independent check and a login sheet per team. DoubleTick provisioning for the whole roster (team leads, then sellers, then calling licences), with a training batch and the role migration later in the month. The board was rebuilt for all three business units the day before the company-wide go-live, with gap attribution, lead drills and a Before / After toggle. In the first week: adoption stopped counting no-call tasks; the Before toggle became New / All / Old (live) with a stage selector, so the in-flight pipeline could be tracked; the conversations block was added; the missed-calls tab was removed; WhatsApp timestamps and bot messages were fixed; people counts were signed off. A week-one review deck was built from the dashboard for the founders' weekly review, which the CBO presented.
- **October 2026**: monthly agent lists built from the call logs; feed-lag handling; "never messaged" now shows the last date used, after someone on the sales team pointed out it only ever meant "not in these dates"; the snapshot moved to our own store. The business heads agreed a missed-call fallback was needed. Registration for business-name display with a second carrier.
- **November 2026**: a lead moved to Itinerary Sent and reassigned in the same edit now goes to the new owner; roster rebuilt as joiners came on the floor and after the long-haul reorganisation, including a new team lead's team moved on DoubleTick. The call volume behind a carrier purchase order estimated from our own dialer log. The phone-move tool, for a team switching from official to personal phones.
- **December 2026**: December roster; leavers removed. DoubleTick reporting lines mapped to the December roster, and recent joiners moved to the seller channel role so they could call. The lockout detector and the request for a permanent fix. The fallback flow and its ring times worked out from call data, with a deck for the CBO and the business heads. A carrier's caller-display report checked against our dialer log.

## My role

I set up the dialer's agents and phones from the roster, built the tools around it (import files, the independent check, the phone-move tool, the lockout detector), worked with the carriers on caller ID, and designed the missed-call fallback with the business. I planned the WhatsApp account set-up with the business and wrote and ran the provisioning automation against DoubleTick's API. I designed the adoption definitions with the CBO and the business heads, built the identity matching, pipeline and page, and checked every number against the pilot and the raw logs. I run it monthly: roster, agent list and phone list, plus fixes whenever an identity changes.
