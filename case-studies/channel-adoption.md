# Dialer and WhatsApp API platform rollout

The move of the whole sales team onto a company cloud dialer (Ozonetel) and the WhatsApp Business API platform (DoubleTick): dialer agents and WhatsApp accounts built from the roster through the vendors' APIs, missed-call routing and caller ID, and an adoption dashboard that shows, from the whole company down to one seller, whether the switch really happened.

`Status: Adoption dashboard live since September 2026 (two-destination pilot from August 2026)` · `Users: CBO, business heads, managers, team leads` · `Stack: Python on Vercel, Postgres (CRM, dialer and WhatsApp mirrors), Neon snapshot store, Ozonetel exports and API, DoubleTick API`

![Inside one team: who holds the leads still handled on personal WhatsApp, each person's share of the gap and their own adoption.](../assets/screens/adoption-doubletick-gap.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Sellers used to call couples from their own phones, logged by a call-tracking app (Callyzer), and chat with them on personal WhatsApp. The company moved sales calling to one central number on Ozonetel, which records every call, and customer chats to DoubleTick on one company number. Maldives and New Zealand went first in August 2026; every other team followed in September 2026.

Two jobs came before any measuring. The dialer's agent and phone lists were far behind the roster: many sellers had no agent, and some numbers belonged to phones nobody used any more. Almost the whole sales team also needed DoubleTick accounts with the right role, reporting manager and calling licence. By hand in the vendors' screens, either would have taken days and produced mistakes.

Then leadership needed to know, every day, whether teams had really switched and where the gap sat. No single system could say. The CRM records that a call task was closed, not which phone made the call. The dialer, Callyzer and DoubleTick each know their own traffic, and none knows the team structure. Once calls ran through one number, the floor asked new questions: what happens to a missed call, why the sales number shows as unknown or spam on some customers' phones, and why one seller's dials keep failing.

## The design idea: one roster drives set-up and measurement

The month's roster is the source of truth for both halves of the rollout. Accounts on both platforms are built from it through the vendors' APIs, from a plan the business reviews before anything is written. The dashboard reads the same roster's identities and hierarchy, judges each call by the customer it reached rather than the login that made it, and shows the gap at the level of the person who holds it.

## What it does

### Set up the dialer (Ozonetel)

- **Agents and phones from the roster**, with non-sales agents and the pilot destinations untouched. A missing number came from the seller's call-logger records, taking the most recently used number rather than the most used. A change log and a flags sheet went to the business before any upload.
- **Check the dialer log before deactivating anyone**: people missing from the roster looked like leavers, but the log showed most of them calling the day before. They were new joiners.
- **An independent validator**, built from the output files and the roster alone rather than the generator's code. It caught real defects that the first round of checks, which reused the generator, had missed.
- **Phone moves through the API**: a dry run by default, one seller first, a rollback file on every apply, in an order agreed with the business that ends with a test call before go-live.
- **Caller ID with the carriers**: numbers verified and a business display name set with one carrier; registration for business-name display coordinated with another, signed by leadership.

### Route missed calls and fix failing dials

- **Missed-call fallback**: a flow that rings the seller, then their team lead, in turn, until the caller hangs up. Ring times come from survival curves of how fast sellers pick up and how long callers stay on the line, set against the team lead's extra load, and a short deck took the CBO and the business heads through it.
- **Lockout detector**: finds runs of failed dials on the leg that rings the seller's own phone, next to every other seller's failure rate in the same window. If everyone else connects, the fault is that phone. Once it was the sales number blocked on the seller's phone; I drafted the vendor request for a permanent fix and an onboarding step to prevent it.
- **Missed-call coverage**: nearly every call reached the database mirror, but missed inbound calls, stored under a different ID, often did not. The check had to run on that subset, and a live tab read the dialer's API until the dashboard was rebuilt.

### Set up the WhatsApp accounts (DoubleTick)

- **A build plan the business reviews**: a script joins the roster with DoubleTick's member export, the Callyzer employee list and the dialer's agents, and decides per person: create, already exists, or blocked with the reason.
- **Dry run, apply, verify**: the runner writes only after the literal word APPLY, logs every call, runs in hierarchy order (corrections, team leads, sellers, calling licences), and verifies the live team member by member.
- **Additions by default**: existing accounts stay as they are, because operations use them. The few corrections the business approved ran as their own named phase.
- **Follow-on tools**: a batch adder for training batches, and a role migration that moved every sales account to a new seller role by walking the reporting chain down from the sales heads.

### See whether teams switched, and where the gap sits

- **Two tabs, calls and chats**, each with the adoption percentage, how many active people used the channel at all, and a daily chart. In the first days the people count comes first, because who has started matters more than volume.
- **New, all or old leads**: leads allocated after go-live, or the in-flight pipeline still open from before, by stage.
- **Company to person**: destinations first, then managers, team leads and people, so the top view stays short.
- **Where the gap sits**: at team-lead level, the people who hold most of the non-adopted volume, each with their share of the gap and the lift if fixed.
- **Evidence behind every row**: a lead-level drill with the task, when it closed and the nearest personal-phone call, as CSV. Every filter lives in the page address, so any view can be shared.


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

- **Data.** Postgres mirrors of the CRM task log, lead master and stage log, the dialer's call logs, the Callyzer webhook feed and DoubleTick webhook events. A roster file per month carries each person's identities and hierarchy.
- **Ozonetel unit.** A completed call task by a roster person. It counts as Ozonetel if a dialer call to that lead's phone or deal exists within three hours either side of closing, as Callyzer if there is a personal-phone call, else as marked without any call. **Adoption = Ozonetel ÷ (Ozonetel + Callyzer)**; tasks with no call are shown apart.
- **DoubleTick unit.** A lead that reached Itinerary Sent, credited to the person who moved it there. It counts when the business sent at least one DoubleTick message to that customer on or after allocation. Customer-only chats and bot messages do not count.
- **Go-live per destination.** Leads allocated before a team's go-live are kept as the baseline, never discarded. The staggered dates later served as a control group in the [connectivity study](research.md).
- **How a dial works.** Every manual dial first rings the seller's own mobile from the sales number, then the customer. That is why a phone that blocks the sales number locks a seller out.
- **Refresh.** The snapshot rebuilds every half hour from morning to late evening and on demand, stored in our own Neon database.
- **Monthly upkeep.** The agent list is checked against the roster and the dialer's own call log, joiners get agents and phones, and the identity map is rebuilt.

## Hard parts

- **Knowing who someone is.** Each person carries four identities: CRM names, CRM IDs in two ID systems, a dialer login and a WhatsApp phone. An ID attaches only where the pairing has real volume, since a stray task is reassignment residue, and namesakes are pinned by ID, login and phone. When dialer logins moved to a new email domain, active sellers looked like non-adopters, so each month's agent list is now built from the call logs.
- **Definitions that hold still.** Early versions counted any chat event and every closed task. A customer writing in is not the seller using the tool, and a task marked done with no call is a discipline problem, not a channel choice. The people count also shifted as edge cases surfaced. I agreed a final rule with the business, kept the superseded rules for the audit trail, and from then on quoted only the dashboard's own Yesterday button in emails.
- **Vendor tools keyed on phones and names.** DoubleTick identifies every member by phone, and name matching once mapped a seller onto a departed namesake's account. The dialer links a phone row to its agent by an exact match on display name, not agent ID. A name written with an underscore in one file and a space in the other silently broke the link for many people. Now one display name per person goes into both files, the ID column is never rewritten, and every build checks that each phone row has its agent.
- **Timestamps and a late feed.** The WhatsApp mirror stores IST wall-clock time without a zone. I had read it as UTC, which pushed every evening message onto the next day. Send times now come from the message's status stamp, late leads are marked in the drill, and a banner explains any delay.

## How it evolved

- **August 2026**: a pilot board for Maldives and New Zealand, moved onto the Postgres mirror when BigQuery was reported shut. The sales numbers verified with one carrier. A live missed-calls tab from the dialer's API.
- **September 2026**: dialer agents and phones rebuilt from the roster before the company-wide go-live. DoubleTick provisioning for the whole roster, then a training batch and the role migration.
- **September 2026**: the board rebuilt for all three business units the day before go-live, with gap attribution and lead drills. In week one, the adoption and people definitions were tightened and signed off, and a week-one review deck went to the founders' weekly review, presented by the CBO.
- **October 2026**: monthly agent lists from the call logs, feed-lag handling, the snapshot in our own store. The business heads agreed a missed-call fallback was needed. Business-name registration with a second carrier.
- **November 2026**: rosters rebuilt for joiners and the long-haul reorganisation. The call volume behind a carrier purchase order estimated from our own dialer log. The phone-move tool.
- **December 2026**: the December roster and DoubleTick reporting lines. The lockout detector. The fallback flow and its ring times worked out from call data, with a deck for the CBO and the business heads.

## My role

I set up the dialer's agents and phones from the roster, built the tools around it, worked with the carriers on caller ID, and designed the missed-call fallback with the business. I planned the WhatsApp account set-up with the business and wrote and ran the provisioning automation against DoubleTick's API. I designed the adoption definitions with the CBO and the business heads, built the identity matching, pipeline and page, and checked every number against the pilot and the raw logs. I run it monthly: roster, agent list and phone list, plus fixes whenever an identity changes.
