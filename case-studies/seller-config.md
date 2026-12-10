# Seller Config: the lead management system

The lead management system the sales function runs on. Business heads, managers and team leads use it to decide who gets leads and how many: switch sellers on and off, set each seller's daily lead count, hand out extra leads from the unallocated buffer, pause a team for a holiday and restore it afterwards. Every request goes through maker-checker approval and is written straight to the lead allocator, with a full history of who asked, who approved and what changed.

`Status: Live since September 2026` · `Users: team leads, managers, business heads, founder's office` · `Stack: Python on Vercel, the allocator's read and write API, Neon Postgres, Vercel cron`

![The manager's queue: team-lead requests waiting for approval, ticked to approve or reject together.](../assets/screens/sc-approvals.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The lead allocator, run by the tech team (its output is tracked on the [Lead allocation dashboard](lead-allocation.md)), works from a settings table: one row per seller, Active or Inactive, and a daily lead count per destination. Only the tech team's internal screen could edit it.

So every morning team leads sent me WhatsApp messages. Mark this seller inactive, they're on leave. Give that one a few more leads. I made the edits by hand, with no record of who asked or whether a manager agreed, and late changes landed after the first batch had gone out. Managers could not see their own capacity.

## The design idea: one approved route for every lead change

Every change to who gets leads travels one route: a ticket raised by the person who wants it, approved by the person accountable for it, and written straight to the allocator. The history is complete, approval is enforced, and timing is part of the request: each change names its day, and a same-day change after the morning cutoff shows as late.

## What it does

### See capacity

- **Today's setup**: active sellers, daily capacity and the live buffer by destination, then each team lead's sellers with status, count and any open request.
- **Gaps flagged**: roster sellers missing from the allocator's table, and a banner once the cutoff has passed.

### Request a change

- **Per seller or in bulk**: mark active or inactive, change the daily count, or allocate extra leads from the buffer, for one seller or a team at once.
- **Effective day**: today or the next working day; a same-day request after the cutoff is flagged late before it is sent.
- **Buffer check**: a request for more leads than the destination's buffer holds is refused at raise time, with the numbers.

### Approve and apply

- **Maker-checker**: a team lead's request waits for the destination manager or business head; a manager's or head's request applies at once.
- **Clear results**: approve in bulk and see, in plain lines, what was applied, queued, failed or refused.
- **Failures in the open**: retry with a warning (a repeated allocation allocates twice), or mark done after a manual edit; an outage banner tells managers the one step that clears a stuck allocator.

### Hold the team to its plan

- **Late-request tracker**: on-time against late requests (after the 10:15 IST cutoff on the day the change takes effect), by team lead, destination or requester. Everyone sees the whole organisation here, by design: late planning is meant to be visible.
- **Team Capacity**: seller working-days for any range. The same history decides off days in the [BU2 productivity view](productivity-view.md).
- **Change log**: every edit to the allocator's table, who made it, and whether through this tool or the tech team's screen.
- **Holiday pause and restore**: every active seller switched off for a company event, with a full backup, then exactly those sellers restored.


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

- **Reads and writes**: the allocator's settings are read live; changes go back as one whole document per batch under a single write lock, allocations to its manual-allocation endpoint. Every applied change is logged in our own store, because the allocator's log does not record API writes.
- **Timing**: today's tickets apply on approval; future-dated ones apply at seven in the morning, Monday to Saturday, and a job every three minutes in working hours drains the queue.
- **Scope**: the sales dashboards' sign-in; a team lead sees their team, a manager their teams, a business head their destinations.
- **Storage**: tickets, change log and snapshots in the tool's own Neon Postgres database.
- **Definitions**: advance requests are never late; allocations are top-ups and stay out of the tracker. Capacity is the sum of Active sellers' daily counts. IST throughout.

## Hard parts

- **The write API replaces the whole table.** The allocator's update endpoint takes every row at once, so posting a stale copy silently reverts other people's changes and deletes sellers. Every write re-reads the freshest table inside the lock, patches only the intended seller and field, posts the whole document and checks the result.
- **Two runs, one ticket.** A manager's submit and a page-load catch-up both picked up the same approved allocations. The lock ordered the HTTP calls but not the work list, so more leads went out than the buffer held and one seller was allocated twice. Each ticket is now claimed atomically inside the lock, an allocation is never retried automatically (it is not idempotent), and the tool holds when the buffer can't be read. My note on it: a lock around the side effect is not enough when two runs share a work list.
- **An upstream endpoint that got stuck.** After one aborted allocation, the allocator's write endpoint failed on every change until a save through the tech team's screen reset it. Test requests narrowed down the fault. I shared a dated timeline with the tech team, including our own bug from just before the first failure, and added the outage banner meanwhile.
- **Pause and restore without losing decisions.** During a holiday pause, a manager switched whole teams on for a few minutes and back off, which a plain restore would have read as a decision. A team-wide toggle during a pause is part of the pause; a single-seller request is a real decision. The restore script knows the difference and prints who was touched.

## How it evolved

- **September 2026**: launched with tickets and manager approval, applied by hand; two weeks later, approved tickets wrote straight to the allocator through the tech team's new write APIs; then buffer checks, the double-apply fix and the outage banner.
- **October 2026**: Japan added; moved to its own Neon database the morning the company database turned read-only, every table copied and verified.
- **November 2026**: sellers split across two destinations; two holiday pauses with restores; a database quota outage, after which the tool fails loudly.
- **December 2026**: the split ended at the BU1 head's word; daily counts set from the December plan.

## My role

I designed the workflow with the business heads (who raises, who approves, when a change takes effect), built the tool and its integration with the allocator's APIs, and ran the controlled first writes with the tech team. I investigate every incident and write up the cause and the fix. I also run the monthly scope and lead-count updates and the holiday pauses.
