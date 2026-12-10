# Running the analytics function

How I take in requests, commit to dates and track the work, keep the live dashboards correct from one month to the next, and keep the whole setup recoverable: the program-management side of revenue analytics at a seed-stage travel company.

`Status: Live (requests app since August 2026, tracker since October 2026, data architecture reference since December 2026)` · `Users: CBO, business heads, managers, team leads, supply team` · `Stack: Next.js, Prisma and Neon (requests app); Python and the Google Drive, Sheets and Slides APIs; git and Vercel; Postgres, BigQuery, MongoDB`

![How the work runs](../assets/screens/diagram-operations-loop.jpg)
*Diagram of how it works.*

## The problem

I own revenue analytics end to end from the founder's office. Requests from the CBO, the heads of BU1, BU2 and BU3 (our business units, grouped by destination), their managers and team leads and the supply team came in on WhatsApp, in meetings and in passing in the corridor. Nobody could see what was queued, what had been promised or what had quietly slipped, me included.

The work also runs on a monthly cycle. Almost every dashboard depends on that month's roster, targets, lead plan and holidays, and on the first of each month those values change in many places at once. Anything missed shows up as a wrong number in front of a business head. Underneath sit four data systems that disagree, and things change without warning: in July 2026 a laptop migration lost the notes, the git history and, for a while, a service-account key; in October 2026 the company database became read-only for analytics overnight.

## The design idea: commit to dates, script the month, reconcile before shipping

A committed date answers a requester more clearly than a priority label, so every request carries the business's date, my date and, when the CBO wants, a deadline, and a promise that will slip is flagged the day I make it. Every monthly change runs from one script and a written runbook, so the first of the month doesn't depend on memory. And every number is reproduced against the dashboard people already trust before it ships.

## What it does

### Take requests in one place

- **Structured intake**: eight categories, from data issue to access request, with the business context, a priority as a signal and a needed-by date.
- **Three dates side by side**: the business's Needed, my Committed date with an effort size and status, and a CBO deadline. Any request whose committed date is later than either is flagged.
- **Meetings**: a request can be flagged for a meeting, tracked on a board for me and the CBO, with the notes posted back as updates.
- **History and an ad hoc log**: an append-only history of every change, plus a log of work that never had a ticket, so the unplanned and after-hours load is visible too.
- **Roles enforced on the server**: business users see their own requests, business heads their function's, the CBO and I everything. Only I commit dates; only the CBO sets a deadline.

### Track the work

- **A shared tracker**: a dashboard inventory, a weekly Gantt of lines tagged Launched, New, Change, Fix or Access, issue logs for tech and the two vendors, and a pending list.
- **A working sheet for the CBO**: a dashboard map down to each section, with a "Reviewed by the CBO" tick box and a remarks column.
- **Clear ownership of cells**: an AI assistant appends the week's lines through a script but never edits past weeks, my statuses or the CBO's columns. A status it thinks has changed gets a suggestion beside it.

### Roll the dashboards over every month

- **One driver per month**: a script reads the month's plan (since December 2026, straight from the plan Google Sheet in [Planning and monthly reviews](planning-and-reviews.md)) and writes every roster artefact in one run, with a report of CRM-name mismatches and accounts to create.
- **A written runbook** of every surface (the [sales dashboards](sales-dashboards.md) and everything around them) and every hard-coded month constant, extended each month with whatever the last rollover missed.
- **Access moves with the roster**: joiners get accounts with a forced first password, leavers are deactivated, and anyone who changes team or destination has their scope moved in every app.

### Get the numbers right, and write them down

- **Reconcile against what people already trust**: before a number ships, I find the SQL behind the dashboard it will be compared with and reproduce it.
- **A numbered log of traps**, now hundreds of entries, each with the symptom, the cause, the fix and the rule it set.
- **Agreed definitions where sources can't match**: the app's clickstream is the source for anything joined to customers, GA4 the figure business people quote. Rather than force them equal, I apply agreed parity filters and alert only when the gap leaves an agreed band.
- **Fix it everywhere, then report**: a wrong number is fixed at the source in every dashboard that carries it, redeployed, then reported as what was wrong (with an example), what changed and the effect.
- **A data architecture reference**: where the data lives, how a lead becomes a deal, how IDs join across the CRM, builder, WhatsApp and dialer, and what each app reads and writes. Its table reference is generated from the database's system catalogue and its open questions checked with aggregates only, so no customer data reaches it.

### Ship safely

- **Deploy, then check live**: every change is deployed right away and checked on the live site, unless the business says hold. Every production deploy starts with fetch and merge.
- **Snapshot first, then live**: most dashboards open on a baked snapshot and refresh in the background, so a slow database never shows an empty page.
- **Shared files protected**: a deck push replaces a Google Slides deck in place, but stops and saves the other version if anyone has edited it since my last upload.
- **Our own write store**: sign-in accounts, review actions, NPS labels and every other table our dashboards write live in a separate Neon Postgres store, never in the company database.
- **One sign-in, scoped per person**: a role, a business-unit grant and a scope (a seller sees their own row, a team lead their team, a business head their teams), with lockouts, a sign-in log, and incentive amounts shown only to leadership.

### Stay recoverable

- **Migration runbook**: every location, secret and absolute path that breaks on a new machine, and how to regenerate each secret.
- **Backup bundles**: a portable bundle of code, notes, git and assistant memory, and a separate secrets bundle.
- **Source and archive**: every live dashboard's code in git, and a dated private archive of the workspace and every AI session, read back after each refresh.

## How it works

- **Request flow.** Business raises, I commit a date, the CBO watches the list. The app shares the dashboards' sign-in without writing to their account table.
- **Weekly rhythm.** Each week's launches, changes, fixes and access changes go into the tracker; the issue logs carry only issues I raised, each with its latest update dated.
- **Monthly rhythm.** Driver run, then rebakes and deploys of every roster-based app, then checks: live month chips, the frozen closed month, movers' scopes, the lead plan.
- **Deploys.** Each app goes to Vercel after re-baking its snapshot. I check the build output, syntax-check page scripts and parse changed SQL, then check again after a short wait, because the first refresh can still hit the previous instance.
- **Access model.** A signed session carries each person's grants, so page views never touch the database. Scopes come from a roster file read on every request, so a fix takes effect without anyone signing in again.
- **Timezone rule.** Everything is reported in IST. Postgres stores IST wall-clock time without a zone and MongoDB true UTC, so both sides become zone-aware before any comparison.

## Hard parts

- **Month constants scattered across the code.** Company holidays were a literal repeated in more than ten files, so a missed copy gave one review tool a month with one working day too many. A funnel check hard-coded to one month copied live rates into an older column for weeks; a review tool with no frozen copy of the closed month rebuilt it on every click and hit the hosting time limit. Each became a runbook line and, where possible, a guard in code: the bake script now refuses to write a payload whose mode doesn't match its folder.
- **Two sources of truth that drift.** Reproducing the Looker revenue numbers from Postgres undercounted or misfiled bookings for four separate reasons: two pricing JSON formats (one destination's hid every booking from a naive filter), a per-version destination that differed from the CRM's, the wrong itinerary version holding the prices, and a booking date that comes from the CRM. After all four fixes a small residual remained, traced to missing or overwritten CRM rows; I documented it rather than patch around it. When BigQuery was reported shut down, I wrote a translator that ran each dashboard's BigQuery SQL unchanged on the Postgres mirror, then found BigQuery still running and drifting from it. Since then every reconciliation is pinned to a closed date range.
- **The CRM writing things that never happened.** A sync created ghost duplicate deals that surfaced as overdue tasks on leads the CRM showed as lost. Rather than patch each dashboard, I added one read-only rewrite at the database-connection level that removes them from every query, and fails open if anything goes wrong.
- **Write rights gone overnight.** One morning our login could still read the company database but no longer write to it, and password changes, the sign-in log and Seller Config all broke. I set up a separate Neon store and copied each table with verification (row count, highest key and a hash of every row, ordered the same way on both servers despite different collations). Two weeks later the store hit its free-plan compute quota, and the apps' silent fallback made it look like the original fault. I moved the store to a paid plan and made Seller Config, where a stale read does the most harm, fail loudly instead of falling back.
- **A coincidence that looked like an answer.** A reported gap between two dashboards happened to match a difference in the month-to-date view, and I first explained it away as "by design". The real gap, with a genuine bug behind it, was in the "Booked today" tile. Now, for any "X and Y don't match", I find the tile whose gap equals the reported amount before explaining anything.

## How it evolved

- **May and June 2026**: first dashboards and analyses on BigQuery, built one request at a time; a first Thailand seller dashboard whose pipeline became the sales dashboards' engine.
- **July 2026**: the lossy laptop move; a migration runbook, backup bundles and the deployed source recovered from Vercel into git; the BU1 sales dashboard and the lead allocation dashboard launched.
- **August 2026**: dashboards moved onto the Postgres mirror through the BigQuery-to-Postgres translator; the Analytics Requests app built, then reworked the same day from priority overrides to a date-driven flow.
- **September and October 2026**: a monthly rollover across every dashboard, then one driver script per rollover; the move to our own write store; the tracker; the deploy-and-verify rules.
- **November 2026**: the CBO's working sheet; the rollover runbook extended; the store quota incident and the move to a paid plan; deck pushes rebuilt to stop on anyone else's edits, after a push of mine overwrote a reviewer's slide order.
- **December 2026**: the rollover run straight from the plan Google Sheet; just-closed months frozen for the review tools; a full private archive with a read-back check; the data architecture reference.

## My role

I set up this operating layer myself: how requests come in, how work is committed and tracked, how a month turns over, how numbers are checked, how the data is documented, and how the dashboards are deployed and backed up. I agreed the request process and the reporting rhythm with the CBO and the business heads, and I run all of it week to week.
