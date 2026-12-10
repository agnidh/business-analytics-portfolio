# Seller Config: the lead management system

The lead management system the sales function runs on. Business heads, managers and team leads use it to decide who gets leads and how many: switch sellers on and off, set each seller's daily lead count, hand out extra leads from the unallocated buffer, pause a team for a holiday and restore it afterwards. Every request goes through maker-checker approval and is written straight to the lead allocator, with a full history of who asked, who approved and what changed.

`Status: Live since September 2026` · `Users: team leads, managers, business heads, founder's office` · `Stack: Python on Vercel, the allocator's read and write API, Neon Postgres, Vercel cron`

![The manager's queue: team-lead requests waiting for approval, ticked to approve or reject together.](../assets/screens/sc-approvals.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The lead allocator, run by the tech team (its output is tracked on the [Lead allocation dashboard](lead-allocation.md)), works from a settings table: one row per seller, Active or Inactive, and a daily lead count for the seller's destination. Only the tech team's internal screen could edit it, and team leads and managers had no access to that screen.

So every morning team leads sent me WhatsApp messages. Mark this seller inactive, they're on leave. Give that one a few more leads. Raise that one to the tenured count. I made the edits by hand. There was no record of who asked or whether a manager agreed. Changes that arrived late landed after the first allocation batch had already gone out on yesterday's settings.

Managers also had no view of their own capacity: who is active today, how many leads a day their teams will take, and how many leads are waiting unallocated. The allocator screen showed the table, not the teams, and its change history was not something a manager could read.

## What it does

### See today's setup (Config & Capacity tab)

- **Summary cards**: active sellers out of all sellers in view, daily capacity of the active sellers, and the live buffer (leads waiting to be allocated) with a chip per destination. All of them follow the filters.
- **Team table**: grouped by destination, then team lead, each group showing active count and leads per day. Each seller row shows status, leads per day, manager and any open request with its state.
- **Filters**: destination, team lead, Active / Inactive, tenure band, and seller search.
- **Warnings**: a banner once the morning cutoff has passed, and a list of roster sellers who have no row in the allocator's table (so they get no leads until the tech team adds them). Those rows show "Not in allocator sheet".

### Raise a change

- **Per-seller actions**: Mark Active / Inactive, Change count, Allocate leads.
- **Bulk bar**: select sellers (or a whole team with one tick) and apply the same action to all of them in one request batch.
- **Effective day**: today or the next working day (Sundays skipped). A same-day request raised after the morning cutoff is flagged late before it is sent.
- **Split sellers**: a seller who takes leads in two destinations gets one count box per destination, and the total is their sum. A seller moved between destinations gets the new destination's box next to the old one, so the count can be moved across.
- **Buffer check on allocations**: asking for more leads than the destination's buffer holds is refused at raise time, with the numbers. A bulk request is checked as a batch.
- **Maker-checker** (one person raises, another approves): a team lead's request waits for the destination manager or business head. A manager's or head's request applies at once.

### Approve and apply (Requests tab)

- **Badge**: the tab shows how many requests need the viewer's attention: pending approvals in their scope, plus failures.
- **Needs your approval**: tick boxes, Approve selected, Reject selected (one reason for all) and Approve all.
- **Approved: queued or failed**: Retry or Try again (with a warning to check the seller's leads first, because a repeated allocation allocates twice), Apply now for a future-dated request, Mark done after a manual edit in the tech team's screen, Reject and Cancel.
- **All requests**: filters for status, request type and date range.
- **Result pop-up**: after every approve, apply or raise, plain lines saying what was applied, what was already in place, what is queued, what failed and what was rejected for lack of buffer.
- **Outage banner**: if the allocator's write endpoint keeps failing, the tab says so and tells managers the one step that clears it.

### Check discipline and attendance

- **Team Capacity tab**: seller working-days for any date range. The same pause history decides which days count as off in the [BU2 productivity view](productivity-view.md). A seller counts as in capacity on a day if they were Active at the afternoon reading. Sundays and non-calling team leads are excluded. View by team lead or by destination, sort any column, and click a row for its sellers, each with a strip of coloured day squares (active, inactive, no data) and the team's count per day.
- **Late-request tracker**: on-time against late requests, where late means raised after the morning cutoff (10:15 IST) on the day the change takes effect, with a detail list of every late request. Team leads see it by team lead; managers and heads can switch to destination; admins can also cut it by manager or by requester. It counts each request on the day it takes effect, so a request raised the evening before belongs to that day's plan. Everyone sees the whole organisation here, by design: late planning is meant to be visible.
- **Sheet Change Log**: every edit to the allocator's table with time, seller, the field's old and new value, who made it, and whether it came through this tool or the tech team's screen. Edits after the cutoff are tagged.

### Admin tools

- **Holiday pause and restore**: a script that switches every active seller off for a company event, keeps a full backup, and later restores exactly the sellers who were active before. It leaves alone anyone whose status someone deliberately changed during the pause.
- **Per-destination rollout switch and a dry mode** for testing, test accounts that mirror a team lead's and a manager's scope, and a one-off route that copied the tool's tables to its own database with verification.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/sc-bulk-bar.jpg"><img src="../assets/screens/sc-bulk-bar.jpg" alt="Who is on today, each team's daily capacity and the live buffer, with three sellers ticked and the bulk bar ready to raise one change for all of them."></a><br><sub>Who is on today, each team's daily capacity and the live buffer, with three sellers ticked and the bulk bar ready to raise one change for all of them.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/sc-request-change-count.jpg"><img src="../assets/screens/sc-request-change-count.jpg" alt="A team lead asks to change a seller's daily lead count from tomorrow, and the form says it goes to the manager for approval."></a><br><sub>A team lead asks to change a seller's daily lead count from tomorrow, and the form says it goes to the manager for approval.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/sc-request-allocate.jpg"><img src="../assets/screens/sc-request-allocate.jpg" alt="A team lead asks for extra leads for one seller, with the destination's buffer shown so the ask stays within what is waiting."></a><br><sub>A team lead asks for extra leads for one seller, with the destination's buffer shown so the ask stays within what is waiting.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/sc-request-mark-inactive.jpg"><img src="../assets/screens/sc-request-mark-inactive.jpg" alt="A manager switches a seller off for the day, and the form warns that the change lands after the morning cutoff."></a><br><sub>A manager switches a seller off for the day, and the form warns that the change lands after the morning cutoff.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/sc-approval-result.jpg"><img src="../assets/screens/sc-approval-result.jpg" alt="After approval the tool says exactly what reached the allocator, what is queued for its day and what was refused for lack of buffer."></a><br><sub>After approval the tool says exactly what reached the allocator, what is queued for its day and what was refused for lack of buffer.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/sc-queued.jpg"><img src="../assets/screens/sc-queued.jpg" alt="Approved changes waiting for their effective day with Apply now, Mark done and Reject, above the full request history with who raised each one and in what role."></a><br><sub>Approved changes waiting for their effective day with Apply now, Mark done and Reject, above the full request history with who raised each one and in what role.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/sc-see-reason.jpg"><img src="../assets/screens/sc-see-reason.jpg" alt="Every rejected request keeps the approver's reason, so the team lead who raised it can see why."></a><br><sub>Every rejected request keeps the approver's reason, so the team lead who raised it can see why.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/sc-team-capacity.jpg"><img src="../assets/screens/sc-team-capacity.jpg" alt="Seller working days by team lead, with one team opened to show each seller's days on and off for allocation."></a><br><sub>Seller working days by team lead, with one team opened to show each seller's days on and off for allocation.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/sc-late-tracker.jpg"><img src="../assets/screens/sc-late-tracker.jpg" alt="Requests raised after the morning cutoff on the day they take effect, by team lead, visible to the whole organisation."></a><br><sub>Requests raised after the morning cutoff on the day they take effect, by team lead, visible to the whole organisation.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/sc-change-log.jpg"><img src="../assets/screens/sc-change-log.jpg" alt="Every edit to the allocator's settings table with the old and new value, who made it, whether it came through the tool and whether it was after the cutoff."></a><br><sub>Every edit to the allocator's settings table with the old and new value, who made it, whether it came through the tool and whether it was after the cutoff.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-seller-config.jpg"><img src="../assets/screens/diagram-seller-config.jpg" alt="How a Seller Config change travels from request to allocator"></a><br><sub>How a Seller Config change travels from request to allocator</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Reads.** The allocator's own settings document (live), with the tech team's change log as a fallback; the monthly roster for team lead, manager and tenure; the allocator's buffer endpoint.
- **Writes.** Status and lead-count changes go to the allocator as one whole document per batch, patched only where the tickets say, under a single write lock. Allocations go to the allocator's manual-allocation endpoint. Every applied change and every full table we write is logged in our own store, because the allocator's log does not record API writes.
- **Timing.** A ticket effective today applies on approval. A future-dated ticket queues and applies at seven in the morning, Monday to Saturday. A scheduled job every three minutes during working hours drains anything still queued, and each page load does a light catch-up.
- **Who sees what.** Sign-in shared with the sales dashboards. A team lead sees their own team, a manager their teams, a business head their destinations, an admin everything. Some managers hold destination-level rights without the business-head role.
- **Storage.** Tickets, the change log and table snapshots live in the tool's own Neon Postgres database, not the company database.
- **Definitions.** *Late* means raised after the morning cutoff for that same day. Advance requests are never late, and allocations are top-ups, so they are left out of the tracker. *Capacity* means the sum of daily lead counts of Active sellers. All times IST.

## Hard parts

- **The write API replaces the whole table.** The allocator's update endpoint takes every row at once. Post a stale copy and you silently revert other people's changes and delete sellers. Every write re-reads the freshest table inside the lock, patches only the intended seller and field (the total and the destination column together), posts the whole document, and checks the result.
- **Two runs, one ticket.** A manager's own submit and a page-load catch-up both picked up the same approved allocations. The lock put the HTTP calls in order, but nothing stopped the second run from processing tickets the first had just finished, so more leads were pushed than the buffer held and one seller was allocated twice. The fix was to claim each ticket atomically inside the lock, never retry an allocation automatically (it is not idempotent), and hold rather than allocate when the buffer count can't be read. The lesson I wrote down: a lock around the side effect is not enough when two runs share a work list.
- **An upstream endpoint that got stuck.** After one aborted allocation, the allocator's write endpoint returned errors on every change until a save through the tech team's screen reset it. Tests with a deliberately meaningless request, and with the current table posted back unchanged, helped narrow down where the fault sat. I shared a dated timeline with the tech team, including our own bug from just before the first failure, and added the outage banner with the workaround so managers weren't stuck in the meantime.
- **Page loads queueing behind the lock.** On a slow afternoon each page load tried to apply queued tickets, waited on the write lock, and a function killed at its time limit left the lock held. Nothing loaded. Page loads now try the lock once and skip, scheduled runs wait briefly, an orphaned lock holder of ours is cleared, and a frequent scheduled job does the heavy work.
- **Rules that the business tried and changed.** An afternoon-only window for extra allocations was added and retired the same day. Raising a seller's daily count whenever they were given extra leads lasted three weeks, until a team meeting decided against it. Both were built as switches, so changing course was a setting, not a rebuild.
- **Pause and restore without losing decisions.** During the holiday pauses, a manager switched whole teams on for a few minutes and back off. The default restore would have treated that as a decision and kept those sellers off. A team-wide toggle during a pause is part of the pause. A single-seller request is a real decision. The restore script now knows the difference and prints who was touched.

## How it evolved

- **September 2026**: launched with live capacity, ticketed requests and manager approval, which I applied by hand. Two weeks later approved tickets wrote straight to the allocator through the tech team's new write APIs. Demo-day fixes followed (no table changes on cold start, locks without open transactions, a "working" toast so nobody clicks approve twice), then buffer checks and the afternoon reading for Team Capacity. Late in the month: the double-apply fix, the outage banner and the three-minute queue job.
- **October 2026**: Japan added. Extra allocations stopped raising the daily lead count after a team meeting. The morning the company database turned read-only for analytics, the tool moved to its own Neon database, with every table copied and verified the same morning.
- **November 2026**: split sellers across two destinations; roster sellers missing from the allocator's table listed; two holiday pauses with restores; a database quota outage, after which I moved the store to a paid plan and made the tool fail loudly instead of falling back to the old copy; scopes updated for the long-haul reorganisation, and destination-level manager rights added.
- **December 2026**: the two-destination split ended at the word of the BU1 head (BU1 is the business unit for Thailand, Maldives and Mauritius); daily lead counts set from the December plan.

## My role

I designed the workflow with the business heads (who raises, who approves, when a change takes effect), built the tool and its integration with the allocator's APIs, and ran the controlled first writes with the tech team. I investigate every incident and write up the cause and the fix. I also run the monthly scope and lead-count updates and the holiday pauses.
